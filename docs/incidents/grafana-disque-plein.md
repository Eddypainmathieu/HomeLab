# Grafana injoignable — « Internal Server Error » à la connexion (disque plein)

**Survenu et corrigé le 27/10/2026.** CT 104 Monitoring (`192.168.1.204`), Grafana 13.1.0,
Proxmox VE 7.0.14-16.

## Le symptôme

Page de connexion Grafana :

```
Login failed
Internal Server Error
```

Le piège est là. Ce n'est **pas** « Invalid username or password ». Grafana n'a pas rejeté
les identifiants : il a échoué avant de pouvoir les vérifier. Toute tentative de
réinitialiser le mot de passe aurait été du temps perdu.

> **Règle générale.** Sur un formulaire de connexion, distinguer toujours un refus
> d'authentification (message métier) d'une erreur 500 (le serveur a planté). Les deux
> ressemblent à « mon mot de passe ne marche pas » et n'ont rien à voir.

## Le diagnostic

```bash
pct exec 104 -- journalctl -u grafana-server -n 50 --no-pager
```

```
error="database or disk is full (13)"
logger=login_attempt  "Failed to lock and execute cleanup of old login attempts"
logger=auth           "Failed to lock and execute cleanup of expired auth token"
logger=ngalert.state.manager.persist  "Failed to save alert rule state"
```

**`13` est le code `SQLITE_FULL`.** À chaque connexion, Grafana écrit un jeton de session
dans sa base SQLite. Écriture impossible → erreur 500.

### La portée réelle de la panne

Bien plus large que l'accès. `ngalert.state.manager.persist` n'arrivait plus à enregistrer
l'état des règles d'alerte. Le moteur continuait d'évaluer et d'envoyer
(`Sending alerts to local notifier count=1`), mais sans mémoire fiable d'une évaluation à
la suivante : pas de transition propre `Normal → Pending → Alerting`, donc notifications
incohérentes et `Resolved` manquants.

**La supervision était aveugle, pas seulement inaccessible.**

## La cause — pas une fuite, un sous-dimensionnement

```bash
pct exec 104 -- df -h /        # 9.8G  9.3G utilisés  0 dispo  100%
pct exec 104 -- df -i /        # 8% d'inodes — ce n'était pas ça
pct exec 104 -- du -xh --max-depth=1 / | sort -h | tail -15
```

| Poste | Taille |
|---|---|
| `/var` (dont `/var/lib/prometheus` = 5,1 Go) | 6,6 Go |
| `/usr` | 2,2 Go |
| `/root` | 398 Mo |
| **Total** | **9,3 Go sur 9,8** |

La rétention Prometheus **était déjà correctement configurée** :

```bash
pct exec 104 -- systemctl cat prometheus | head -30
# ExecStart=/usr/local/bin/prometheus … --storage.tsdb.retention.time=30d
```

5,1 Go pour 30 jours de métriques sur sept machines est une valeur normale. Aucune fuite,
aucun processus fautif : **le volume de 10 Go était simplement trop petit pour ce qu'on lui
demandait**. Conclusion plus rassurante qu'une fuite, mais qui implique que le même
scénario se reproduira à mesure que la supervision grossit.

> `df -i` n'est pas superflu : un disque peut être « plein » faute d'inodes alors que
> `df -h` affiche de la place. Ici 8 %, donc hors de cause.

## Le correctif

### 1. Dégager de l'air immédiatement

```bash
pct exec 104 -- journalctl --vacuum-size=50M     # ~1 Go récupéré
pct exec 104 -- apt-get clean
```

Sans risque, et suffisant pour que SQLite respire le temps de traiter le fond.

### 2. Agrandir le volume

```bash
pct resize 104 rootfs +8G
```

À chaud, le système de fichiers suit tout seul (`resize2fs` est appelé automatiquement).
Résultat : 18 Go, 7,5 Go utilisés, **45 %**.

### 3. Redémarrer

```bash
pct exec 104 -- df -h /
pct exec 104 -- systemctl restart grafana-server
```

Connexion rétablie avec le mot de passe existant. Aucune réinitialisation nécessaire.

### Ne pas faire

- **Ne jamais supprimer à la main dans `/var/lib/prometheus`** : ça casse les index. La
  rétention et la compaction s'en chargent.
- **Ne pas lancer `grafana-cli` en root** : ça laisse des fichiers (`grafana.db-wal`,
  `grafana.db-shm`) appartenant à root que le service, qui tourne sous l'utilisateur
  `grafana`, ne peut plus écrire — on remplace une panne par une autre. Si une remise à
  zéro du mot de passe est un jour nécessaire :

  ```bash
  pct exec 104 -- sudo -u grafana grafana-cli \
    --homepath /usr/share/grafana --config /etc/grafana/grafana.ini \
    admin reset-admin-password 'MotDePasse'
  ```

## Ce que la panne a révélé

### 1. Le pool thin n'est pas protégé — risque supérieur à la panne d'origine

Avertissements affichés par `pct resize` :

```
WARNING: You have not turned on protection against thin pools running out of space.
WARNING: Size of all thin volumes (150.00 GiB) exceeds the size of thin pool
         pve/data and the amount of free space in volume group (16.00 GiB)
```

150 Gio promis aux conteneurs sur un pool qui ne peut pas tous les honorer. C'est le
principe du thin provisioning, mais **si le pool sature, toutes les machines tombent
ensemble et les écritures en cours peuvent corrompre les systèmes de fichiers.**

```bash
lvs -o lv_name,lv_size,data_percent,metadata_percent pve
```

Dans `/etc/lvm/lvm.conf` — la valeur par défaut `100` **désactive** le mécanisme :

```
thin_pool_autoextend_threshold = 80
thin_pool_autoextend_percent   = 20
```

```bash
systemctl restart lvm2-monitor
```

### 2. Un instantané oublié

`snap_vm-104-disk-0_avant_maj_2309`, pris avant une mise à jour en septembre. Il consomme
de l'espace dans le pool à mesure que le conteneur diverge.

```bash
pct listsnapshot 104
pct delsnapshot 104 avant_maj_2309
```

Passer par `pct` et non `lvremove` : ça nettoie aussi la référence dans
`/etc/pve/lxc/104.conf`.

### 3. La règle `Disque Critique` existait — pourquoi n'a-t-elle pas prévenu ?

**Point ouvert au 27/10.** Le dossier `Horux` contient bien une règle
« espace disque sous 10 % sur `{{ $labels.mountpoint }}` ». Deux hypothèses :

- **La plus probable** — l'alerte « disque plein » est celle qui ne peut pas fonctionner
  quand le disque est plein, puisque Grafana persiste l'état de ses règles dans la base
  SQLite saturée. Évaluation correcte, mais pas de transition d'état durable, donc pas de
  notification.
- **À écarter** — le filtre `fstype` / `mountpoint` de la requête exclut peut-être le
  rootfs des conteneurs. Vérification : `Disque Critique` → onglet *Instances* → chercher
  `192.168.1.204:9100` avec `mountpoint="/"`. S'il est absent, l'angle mort concerne
  **les sept machines**.

À trancher, et à consigner ici une fois établi.

> **La leçon de fond** : le jeu de règles était complet (NAS, USB, SMART, VPN, DNS,
> sauvegardes, CPU, RAM, disque). Ce qui manquait, c'est que **le superviseur lui-même
> n'était supervisé par personne** — et qu'un superviseur en panne ne signale pas sa propre
> panne.

## Surveillance de suivi

- [ ] Trancher l'hypothèse de la règle `Disque Critique` (ci-dessus)
- [ ] Activer `thin_pool_autoextend_threshold = 80`
- [ ] Supprimer l'instantané `avant_maj_2309`
- [ ] Regarder ce que contiennent les 398 Mo de `/root`
- [ ] Revoir `df -h /` sur le CT 104 dans trois mois : 5,1 Go de Prometheus pour 30 jours
      de rétention fixent le plancher ; 18 Go laissent de la marge, pas l'éternité
