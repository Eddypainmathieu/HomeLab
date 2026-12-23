# Trilium accessible depuis internet — Tailscale Funnel devant Nginx Proxy Manager

**Rédigé le 22/09/2026.** Serveur `pve` — Proxmox VE 9.2.4 — pfSense 2.8.1 —
CT 105 `Nginx-proxy` (NPM dans Docker) — CT 101 `Trilium`.

**Le besoin :** joindre Trilium depuis n'importe quel navigateur, y compris sur une machine
où il est impossible d’installer ni WireGuard ni client Tailscale. **Sans acheter de domaine, sans
ouvrir un seul port sur la Bbox, et en gardant le reverse proxy comme point d'entrée
unique.**

Cette procédure est **autonome** : elle ne dépend d'aucune étape de
`procedure-reverse-proxy-npm-wildcard.md` (ni domaine, ni certificat wildcard, ni NAT).
Elle s'y raccorde proprement le jour où `exemple.fr` sera acheté — voir §10.

---

## 1. Ce qu'on obtient

```
                     Internet (navigateur quelconque)
                           │
                           │  TLS terminé sur LE nœud — les relais
                           │  Tailscale ne transportent qu'un flux chiffré
                           ▼
                    ┌──────────────────────────┐
                    │  CT 105  192.168.2.155   │
                    │  tailscaled  (tag:pub)   │  ct105.<TAILNET>.ts.net
                    │        ↓ 127.0.0.1:80    │
                    │  Nginx Proxy Manager     │  ← Basic Auth, logs, anti-exploits
                    └──────────┬───────────────┘
                               │ traverse pfSense (validé le 25/08)
                               ▼
                    CT 101  192.168.1.201:8080   Trilium
```

| Avant | Après |
|---|---|
| Trilium joignable seulement en LAN ou par WireGuard | `https://ct105.<TAILNET>.ts.net` depuis n'importe où |
| Aucun accès possible sans installer un client VPN | Un navigateur suffit |
| — | Aucun port ouvert sur la Bbox, IP publique jamais exposée |
| — | Certificat Let's Encrypt valide, renouvelé automatiquement |
| — | Deux mots de passe successifs : Basic Auth puis Trilium + TOTP |

### Pourquoi le CT 105 et pas le CT 101

Le nœud Tailscale est installé **dans le conteneur du reverse proxy**, pas dans celui de
Trilium. Trois raisons :

1. **Segmentation.** Le CT 101 est sur `192.168.1.x` — le même plan plat que `pve`, le PC d’administration,
   Technitium et le monitoring. Y placer le processus qui parle à internet revient à poser
   la porte d'entrée dans le salon. Le CT 105 est derrière pfSense en `192.168.2.155`.
2. **Point d'entrée unique**, principe du §1 de la procédure reverse proxy. On conserve
   les journaux `/data/logs/`, `Block Common Exploits`, et plus tard CrowdSec — sur le seul
   service réellement public.
3. **Réversibilité.** Le jour où `exemple.fr` existe, on ajoute le vrai nom dans NPM et on
   coupes le funnel. Rien à toucher côté Trilium.

### Ce que ce montage ne remplace pas

WireGuard reste le mode d'administration. Sonarr, qBittorrent, Proxmox, Prometheus et
l'interface NPM (port 81) **ne sont pas concernés et ne doivent jamais l'être**. Le funnel
publie **une seule chose : Trilium**.

---

## 2. Pré-requis

| # | Point | Vérification |
|---|---|---|
| 1 | Compte Tailscale gratuit (plan Personal) | Funnel est inclus dans tous les plans |
| 2 | NPM administrable | `http://192.168.2.155:81`, mot de passe **changé**, `admin@example.com` supprimé |
| 3 | Le proxy joint Trilium | `pct exec 105 -- curl -s -o /dev/null -w '%{http_code}\n' http://192.168.1.201:8080/` → `302` *(validé le 25/08)* |
| 4 | Sortie internet du CT 105 | `pct exec 105 -- curl -s -o /dev/null -w '%{http_code}\n' https://controlplane.tailscale.com/` |

> Le CT 105 est derrière deux NAT (pfSense puis Bbox). Tailscale s'en accommode : à défaut
> de connexion directe, il relaie par un serveur DERP. Un peu de latence en plus, sans
> aucune importance pour des notes.

---

## 3. Le compte Tailscale et la politique d'accès

C'est **l'étape la plus importante de toute la procédure**, et celle que presque tout le
monde saute.

Par défaut, tous les nœuds d'un tailnet peuvent se joindre entre eux. Le nœud exposé à
internet serait donc, s'il tombait, une tête de pont vers tous les autres. On le **tague**
et on ne lui accorde **aucune destination**.

### 3.1 La politique d'accès

Console Tailscale → `Access controls` → remplacer le contenu par :

```json
{
  "tagOwners": {
    "tag:pub": ["autogroup:admin"]
  },
  "acls": [
    { "action": "accept", "src": ["autogroup:member"], "dst": ["*:*"] }
  ],
  "nodeAttrs": [
    { "target": ["tag:pub"], "attr": ["funnel"] }
  ]
}
```

Ce qu'il faut lire dans ce fichier :

- `tag:pub` **n'apparaît nulle part en `src`** : le nœud ne peut initier aucune connexion
  vers le reste du tailnet. C'est toute la protection.
- `nodeAttrs` n'autorise le funnel **que** pour `tag:pub`. La configuration par défaut de
  Tailscale accorde `funnel` à `autogroup:member`, c'est-à-dire à tous les futurs appareils
  — **il faut la retirer**, sinon n'importe quelle machine du tailnet pourra publier sur
  internet d'une seule commande.

### 3.2 Les options du tailnet

`DNS` → activer **MagicDNS**, puis **HTTPS Certificates**. Sans ces deux options, aucun
certificat ne peut être délivré et le funnel refusera de démarrer.

> ⚠️ **Choisis le nom de la machine avec soin — il sera public et permanent.**
> Tailscale obtient un certificat Let's Encrypt pour `ct105.<TAILNET>.ts.net`, et **tout
> certificat est publié dans les journaux de Certificate Transparency**, un registre public
> et non effaçable. La documentation Tailscale l'écrit noir sur blanc : *« n'activez pas
> HTTPS si vos noms de machine contiennent des informations sensibles »*.
>
> Donc : `ct105`, pas `trilium-notes-utilisateur`. Et voir §9 : pars du principe que l'adresse
> sera trouvée.

### 3.3 La clé d'authentification

`Settings` → `Keys` → **Generate auth key**

| Champ | Valeur |
|---|---|
| Description | `CT105 funnel` |
| Reusable | ❌ |
| Ephemeral | ❌ |
| **Tags** | `tag:pub` |

> Le tag doit être posé **à l'inscription**. Un nœud enregistré sans tag appartiendrait à
> l’utilisateur, hériterait de `autogroup:member` et pourrait joindre tout le tailnet —
> exactement ce qu'on cherche à éviter. Bénéfice secondaire : **les nœuds taggés n'expirent
> pas**, donc pas de coupure surprise dans six mois.

---

## 4. Préparer le CT 105

Le conteneur est non privilégié : il faut lui donner `/dev/net/tun`. Depuis l'hôte `pve` :

```bash
pct stop 105
cat >> /etc/pve/lxc/105.conf <<'EOF'
lxc.cgroup2.devices.allow: c 10:200 rwm
lxc.mount.entry: /dev/net/tun dev/net/tun none bind,create=file
EOF
pct start 105
pct exec 105 -- ls -l /dev/net/tun     # doit exister
```

Installation et inscription :

```bash
pct exec 105 -- bash -c 'curl -fsSL https://tailscale.com/install.sh | sh'
pct exec 105 -- tailscale up \
    --hostname=ct105 \
    --advertise-tags=tag:pub \
    --ssh=false \
    --authkey=tskey-auth-XXXXXXXX
pct exec 105 -- tailscale status
```

Noter le nom complet affiché : `ct105.<TAILNET>.ts.net`. C'est **l'URL finale**, elle sert
au §5.

> Si `/dev/net/tun` est absent malgré tout, `tailscaled` bascule automatiquement en mode
> *userspace networking*. Le funnel fonctionne quand même — c'est une solution de repli
> acceptable, pas une raison de ne pas corriger le montage.

---

## 5. L'hôte proxy dans NPM

**À faire avant le funnel.** On veut que le service soit correct *avant* d'être public.

### 5.1 Fermer la porte par défaut

`Settings` → `Default Site` → **404 Page**

Sans ça, toute requête portant un nom inconnu affiche la page « Congratulations » de NPM,
qui annonce au monde entier quel logiciel tourne. Trente secondes, à faire une fois.

### 5.2 L'Access List — le vrai second facteur

`Access Lists` → **Add Access List**

| Onglet | Réglage |
|---|---|
| Details | Nom : `Funnel-Trilium` — **`Satisfy Any` DÉCOCHÉ** |
| Authorization | un utilisateur + un mot de passe long, **différents de ceux de Trilium** |
| Access | **laisser vide** |

Un visiteur reçoit alors un `401` avant même que sa requête n'atteigne Trilium. C'est une
barrière que l'application n'a pas à défendre, et qui arrête la totalité des scanners
automatiques.

> ⚠️ **`Satisfy Any` doit rester décoché, et l'onglet Access vide.** Coché, il suffit de
> satisfaire *une* des deux conditions. Or **tout le trafic funnel arrive de `127.0.0.1`** :
> une seule règle `allow` sur une IP locale suffirait à contourner le mot de passe.
>
> Pour la même raison, **le filtrage par IP est inopérant ici** — n'y compte pas, ni dans
> NPM, ni dans un futur fail2ban. Tous les visiteurs, du monde entier, se présentent avec
> la même adresse.

### 5.3 L'hôte proxy

`Hosts` → `Proxy Hosts` → **Add Proxy Host**

**Onglet Details**

| Champ | Valeur |
|---|---|
| Domain Names | `ct105.<TAILNET>.ts.net` |
| Scheme | `http` |
| Forward Hostname / IP | `192.168.1.201` |
| Forward Port | `8080` |
| Block Common Exploits | ✅ |
| **Websockets Support** | ✅ *(Trilium en a besoin pour la synchronisation en direct)* |
| Cache Assets | ❌ |
| Access List | `Funnel-Trilium` |

**Onglet SSL**

| Champ | Valeur |
|---|---|
| SSL Certificate | **None** |
| **Force SSL** | **❌ désactivé** |
| HSTS | ❌ |

> ⚠️ **Les deux réglages contre-intuitifs de toute la procédure.** Tailscale termine déjà
> le TLS sur le nœud et transmet du HTTP en clair sur `127.0.0.1:80`. Activer
> `Force SSL` déclencherait une boucle de redirection infinie ; demander un certificat à
> NPM serait redondant et échouerait, faute de pouvoir valider le domaine.

---

## 6. Activer le funnel

```bash
pct exec 105 -- tailscale funnel --bg --https=443 localhost:80
pct exec 105 -- tailscale funnel status
```

`funnel status` doit afficher la correspondance `https://ct105.<TAILNET>.ts.net` →
`http://127.0.0.1:80`. La première génération du certificat prend quelques dizaines de
secondes.

Pour couper, à tout moment :

```bash
pct exec 105 -- tailscale funnel --https=443 off
```

> Funnel n'écoute que sur les ports **443, 8443 et 10000**. On reste sur 443 : c'est le
> seul qui donne une URL sans numéro de port, donc utilisable depuis un poste verrouillé
> derrière un proxy d'entreprise.

---

## 7. Trilium — les réglages obligatoires

### 7.1 Faire connaître le reverse proxy

Localiser le fichier de configuration (le chemin dépend du mode d'installation) :

```bash
pct exec 101 -- find / -name config.ini -path '*trilium*' 2>/dev/null
```

Dans la section `[Network]` :

```ini
[Network]
trustedReverseProxy=192.168.1.88
```

> **Pourquoi cette adresse et pas `true`.** Le CT 105 est sur `192.168.2.x` et Trilium sur
> `192.168.1.x` : le trafic sort par le WAN de pfSense, **qui le masque derrière
> `192.168.1.88`**. C'est donc cette adresse que Trilium voit se connecter, et c'est elle
> qu'il doit considérer comme un proxy de confiance. `true` fonctionne aussi mais fait
> confiance à n'importe quelle source — inutilement large.
>
> Sans ce réglage, Trilium ignore `X-Forwarded-Proto`, se croit en HTTP simple, et les
> cookies de session se comportent mal au moment de la connexion.
>
> Si Trilium tourne en conteneur Docker, l'équivalent est la variable d'environnement
> `TRILIUM_NETWORK_TRUSTEDREVERSEPROXY`.

Redémarrer :

```bash
pct exec 101 -- systemctl list-units | grep -i trilium   # confirmer le nom de l'unité
pct exec 101 -- systemctl restart trilium
```

### 7.2 Le mot de passe et la double authentification

**Non négociable avant d'activer le funnel du §6.** Ce sont des notes personnelles derrière
un unique champ de mot de passe.

1. Mot de passe long et unique — pas une variante d'un mot de passe utilisé ailleurs.
2. `Options` → `Password & Auth` → *Sign-in with* : **Local password**.
3. Section *Two-factor authentication* → **Set up** → scanner le QR code.
4. Saisir le code de vérification → *Verify & continue*.
5. **Conserver les 8 codes de récupération hors du serveur** (gestionnaire de mots de
   passe, ou papier). Ils sont à usage unique et ce sont les seuls à pouvoir sortir
   d'une perte de téléphone.
6. Se reconnecter.

> Les codes de récupération peuvent être régénérés à tout moment via
> `Options` → `Password & Auth` → *Regenerate recovery codes*, ce qui invalide les
> précédents.

---

## 8. Vérification depuis l'extérieur

Depuis un téléphone **en 4G, WireGuard et Tailscale désactivés** — ou mieux, depuis un
navigateur sur une machine tierce, puisque c'est le scénario réel.

| Test | Résultat attendu |
|---|---|
| `https://ct105.<TAILNET>.ts.net` | 🔐 Demande de mot de passe (Basic Auth), puis Trilium, puis TOTP — cadenas valide |
| Mauvais mot de passe Basic Auth | `401`, **sans jamais afficher Trilium** |
| `https://<IP_publique_Bbox>` | ❌ échec — aucun port n'a été ouvert |
| `http://<TAILNET>.ts.net:81` et `https://ct105.<TAILNET>.ts.net:81` | ❌ échec — l'admin NPM n'est pas publiée |
| `https://ct105.<TAILNET>.ts.net/` avec un autre `Host` | ❌ `404` (grâce au §5.1) |

**Les quatre dernières lignes comptent autant que la première.** Une exposition réussie se
vérifie surtout par ce qui ne répond pas.

Contrôler enfin ce que NPM journalise réellement :

```bash
pct exec 105 -- docker ps --format '{{.Names}}'
pct exec 105 -- docker exec <nom_du_conteneur> tail -n 20 /data/logs/proxy-host-*_access.log
```

On doit y voir `127.0.0.1` comme adresse cliente pour toutes les requêtes. **C'est
normal et c'est la confirmation du §5.2** : aucune information d'IP source ne remonte.

---

## 9. Ce que ce montage ne protège pas

Trois limites à connaître, parce qu'elles changent la façon dont il faut l'exploiter.

**L'adresse n'est pas secrète.** Les certificats `*.ts.net` sont publiés dans les journaux
de Certificate Transparency, et des scans systématiques de ces journaux existent — une
enquête publiée en 2023 a récolté par ce biais des Home Assistant, des Plex et des nginx
par défaut, avec « de fortes vibrations de 5 minutes jusqu'au root ». **Ne compte jamais
sur l'obscurité de l'URL.** Le Basic Auth du §5.2 et le TOTP du §7.2 ne sont pas des
ceintures de sécurité supplémentaires : ce sont *les* protections.

**Aucun filtrage ni bannissement par IP n'est possible.** Tous les visiteurs arrivent en
`127.0.0.1` (l'option PROXY protocol de Tailscale, qui préserverait l'IP source, n'existe
qu'en mode TCP brut, incompatible avec un reverse proxy HTTP). Conséquence : le limiteur de
débit de Trilium et un éventuel fail2ban travaillent sur un seau unique et global. Un
attaquant acharné peut donc, au pire, en bloquer l’accès au propriétaire — une gêne, pas une
compromission.

**La bande passante est bridée** et non configurable. Sans importance pour des notes ;
rédhibitoire pour des pièces jointes volumineuses, et **hors de question pour Jellyfin**,
qui devra passer par la voie normale du §7 de la procédure reverse proxy.

---

## 10. Exploitation

**Sauvegarde.** L'état du nœud vit dans `/var/lib/tailscale` du CT 105 ; la configuration
NPM dans ses volumes Docker. La sauvegarde VZDump quotidienne du CT 105 couvre déjà les
deux. Rien de spécifique à faire — mais garder en tête qu'une restauration du CT 105
restaure aussi l'inscription Tailscale.

**Mises à jour.** `pct exec 105 -- tailscale set --auto-update` garde le client à jour sans
intervention. Trilium reste à mettre à jour manuellement, et ça devient une vraie priorité
dès lors qu'il est public.

**Couper l'accès en urgence.** Une commande, effet immédiat, sans rien toucher d'autre :

```bash
pct exec 105 -- tailscale funnel --https=443 off
```

**Le jour où `exemple.fr` est acheté.** Reprendre la procédure reverse proxy à partir de son
§3. Trilium y figure déjà, en `192.168.1.201:8080` : il suffira d'ajouter l'hôte
`trilium.exemple.fr` avec le certificat wildcard, de vérifier qu'il répond, puis de couper le
funnel et de supprimer l'hôte proxy `ct105.<TAILNET>.ts.net`. Le réglage
`trustedReverseProxy` du §7.1 reste valable tel quel, et l'Access List `Funnel-Trilium`
peut être conservée sur le nouvel hôte — c'est une bonne idée.

---

## 11. Ordre de mise en œuvre

Chaque étape se valide seule. Ne pas passer à la suivante avant que la précédente soit
vérifiée.

| # | Étape | Test de validation |
|---|---|---|
| 1 | Trilium : mot de passe fort + TOTP + codes de récupération conservés (§7.2) | Une reconnexion réclame bien un code à 6 chiffres |
| 2 | `trustedReverseProxy` + redémarrage (§7.1) | Trilium répond toujours sur `192.168.1.201:8080` |
| 3 | ACL Tailscale, MagicDNS + HTTPS, clé taggée (§3) | La politique est enregistrée sans erreur de syntaxe |
| 4 | `/dev/net/tun` + `tailscale up` dans le CT 105 (§4) | `tailscale status` affiche `ct105`, **avec le tag `tag:pub`** |
| 5 | Default Site `404` + Access List + hôte proxy (§5) | Depuis le LAN : `curl -H 'Host: ct105.<TAILNET>.ts.net' http://192.168.2.155/` → `401` |
| 6 | `tailscale funnel --bg --https=443 localhost:80` (§6) | `funnel status` affiche la correspondance |
| 7 | Les cinq tests depuis l'extérieur (§8) | Les cinq, pas seulement le premier |

> **L'étape 5 est le point de bascule.** Si le `401` tombe correctement depuis le LAN, tout
> le reste est acquis : le funnel ne fait que transporter cette même requête depuis
> internet. Si elle échoue, le problème est dans NPM — jamais dans Tailscale.
