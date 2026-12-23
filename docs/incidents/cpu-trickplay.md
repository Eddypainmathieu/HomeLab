# Jellyfin — le trickplay saturait le CPU du Mediaserver

**Diagnostiqué et corrigé le 26/08/2026.** CT 103 Mediaserver (`192.168.2.153`), Jellyfin
10.11.11, Proxmox VE 9.2.4.

## Le symptôme

Alertes Grafana `CPU Elevé` répétées sur la seule instance `192.168.2.153:9100`, les six
autres cibles restant vertes. Épisodes anormalement longs :

| Début | Fin | Durée |
|---|---|---|
| 24/08 23:17 | 25/08 00:28 | 1 h 10 |
| 25/08 00:39 | 01:20 | 40 min |
| 25/08 01:24 | 23:03 | **21 h 40** |
| 25/08 23:11 | 26/08 11:26 | 12 h |

Une charge qui dure vingt-deux heures n'est pas un pic : c'est un travail de fond.

## Le diagnostic — la méthode

### 1. Ne pas se fier à l'onglet *Historique* pour lire la charge

Grafana n'y enregistre que les **changements d'état**. Les valeurs affichées sont donc
toujours proches du seuil (celles du passage au-dessus, puis en dessous). Elles ne disent
rien de la ligne de base. Pour ça, il faut le graphe dans *Explorer*.

### 2. Ne pas se fier à la colonne `%CPU` de `ps`

```bash
pct exec 103 -- ps -eo pcpu,etime,pid,user,args --sort=-pcpu | head -15
```

Cette commande a montré un conteneur parfaitement calme (`qbittorrent-nox` à 4,4 %). C'est
un piège : **`ps` affiche une moyenne sur toute la vie du processus**, pas une mesure
instantanée. Sur un service démarré depuis 43 heures, le chiffre ne veut rien dire.

L'instantané se lit avec `top`, `pidstat`, ou deux lectures espacées de `/proc`.

### 3. Regarder depuis l'hôte

```bash
top -b -n1 | head -20
```

```
PID 788504  USER 100105  NI 10  %CPU 190.9  TIME+ 74:39  ffmpeg
%Cpu(s): 1.1 us, 1.1 sy, 25.0 ni, 71.6 id
```

L'UID `100105` est la signature d'un conteneur non privilégié : décalage `100000` + uid
`105` interne.

### 4. Faire le calcul décisif

```bash
pct config 103 | grep -E 'cores|memory|swap'   # cores: 2
nproc                                          # 8 sur l'hôte
```

**190,9 % sur 2 cœurs alloués = 95,4 %.** L'alerte affichait `A=95.08`. Même processus.

Et côté hôte : 190,9 / 800 = 23,9 %, ce qui correspond aux 25 % `ni` du `top`. L'hôte
restait à 71,6 % d'inactivité — **l'hyperviseur n'était pas en souffrance, seul le plafond
de 2 cœurs du CT 103 l'était.**

### 5. Identifier le processus sans ambiguïté

```bash
cat /proc/788504/cgroup                    # 0::/lxc/103/ns/system.slice/jellyfin.service
tr '\0' ' ' < /proc/788504/cmdline; echo
```

## La cause

```
/usr/lib/jellyfin-ffmpeg/ffmpeg -i file:/mnt/nas/FILMS/…Bluray-2160p.mkv
  -an -sn
  -vf fps=0.1,…,scale=…320…
  -c:v mjpeg -qscale:v 4
  -f image2 /tmp/jellyfin/27eb153a…/%08d.jpg
```

Ce n'est **pas** du transcodage de lecture. C'est la génération des **images trickplay** —
les vignettes d'aperçu affichées au survol de la barre de progression.

Le coût est disproportionné : pour produire une vignette de 320 px, ffmpeg décode dix
secondes de flux HEVC 2160p. À 24 im/s, il jette 239 images sur 240. Il décode donc
l'intégralité d'un remux Bluray 4K pour en conserver 0,4 %.

Sur 2 cœurs, un seul film prend des heures — et Jellyfin enchaîne toute la bibliothèque.

## Le correctif appliqué — désactivation du trickplay

L'arbitrage retenu : sur une bibliothèque de remux 4K servie par un conteneur à 2 cœurs,
ces vignettes ne valent pas leur prix.

### 1. Couper la source — trois endroits

Le mot « trickplay » n'est pas traduit dans l'interface française, chercher ce terme.

- **Par bibliothèque** — `Tableau de bord` → `Bibliothèques` → éditer **chaque**
  bibliothèque → décocher l'extraction d'images trickplay. C'est l'interrupteur réel, et
  il n'est pas global.
- **Global** — `Tableau de bord` → `Lecture` → section *Trickplay* → comportement
  d'analyse sur *désactivé*.
- **Tâche planifiée** — `Tableau de bord` → `Tâches planifiées` → *Extraction d'images
  Trickplay* → supprimer son déclencheur, sinon une analyse de bibliothèque la relance.

### 2. Tuer le travail en cours

Désactiver le réglage n'interrompt pas le ffmpeg déjà lancé.

```bash
pct exec 103 -- systemctl restart jellyfin
```

> ⚠️ Coupe aussi toute lecture en cours — à faire quand personne ne regarde.

### 3. Vérifier

```bash
ps -eo pcpu,args --sort=-pcpu | head -5      # depuis l'hôte, plus aucun ffmpeg
```

Si un nouveau ffmpeg redémarre dans la minute, une bibliothèque a été oubliée à l'étape 1.

### 4. Récupérer l'espace

```bash
pct exec 103 -- du -sh /tmp/jellyfin
pct exec 103 -- rm -rf /tmp/jellyfin/*
```

Pour les vignettes déjà produites — **lister avant de supprimer**, `/mnt/nas` est le bind
mount des médias :

```bash
pct exec 103 -- find /mnt/nas -maxdepth 4 -type d -name '*.trickplay' | head -20
pct exec 103 -- du -sh /var/lib/jellyfin/data/trickplay 2>/dev/null
```

## Résultat

Alerte repassée en `Normal` le 26/08 à 11:26, `A=86.16`, notification `[RESOLVED]` reçue
sur Discord.

## Les alternatives écartées

| Option | Pourquoi écartée |
|---|---|
| Décodage matériel pour le trickplay (case dédiée dans la section *Trickplay*) | Suppose un iGPU passé dans le CT via `/dev/dri`. La bonne réponse si le matériel s'y prête — à réévaluer. |
| Allonger l'intervalle entre images (10 s → 30 s) | Allège l'encodage mais pas le décodage, qui est l'essentiel du coût. |
| `pct set 103 -cores 4` | Ferait taire l'alerte mécaniquement (190 % sur 4 cœurs = 47 %) sans traiter la cause. Pansement. |

## Ce qui reste à surveiller

- **2 cœurs pour un CT qui sert du 4K reste fragile.** Un vrai transcodage de lecture
  ramènera la machine à 95 %, et l'alerte repartira — à raison cette fois. L'hôte a 8 cœurs
  et 71 % d'inactivité : passer le CT 103 à 4 cœurs (`pct set 103 -cores 4`, à chaud) est
  raisonnable.
- **Période en attente de la règle `CPU Elevé` : 1 min.** Trop court pour une machine média.
  10 minutes évitent de notifier un transcodage de lecture légitime.
- **4 Go de swap utilisés sur l'hôte** avec seulement 1,5 Go de RAM libre (relevé du 26/08).
  Sans rapport avec cet incident, mais à regarder sur un serveur à 16 Go.
- **`clamav` tourne dans le CT 103** (`clamd` + `freshclam`). `clamd` réserve typiquement
  ~1 Go de RAM en permanence. À questionner.
