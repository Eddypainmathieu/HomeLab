# Disque 4 To USB (StockageUSB-4To) — Configuration Proxmox

**Statut : opérationnel depuis le 14/08/2026. Sauvegardes testées et restauration validée.**
Serveur `pve` — Proxmox VE 9.2.4 — 16 Go de RAM.

---

## 1. Configuration en place

### Matériel

| Élément | Valeur |
|---|---|
| Modèle | Seagate `Game_Drive_Xbox` (2,5", auto-alimenté USB) |
| Numéro de série | `<NUMERO_SERIE>` |
| Périphérique | `/dev/sda` → partition `/dev/sda1` |
| Capacité | 4,00 To |
| Technologie | **SMR** — bon en séquentiel, mauvais en écriture aléatoire soutenue |

### Système de fichiers

| Élément | Valeur |
|---|---|
| Format | ext4 |
| UUID | `<UUID>` |
| Point de montage | `/mnt/pve/StockageUSB-4To` |
| Montage | unité systemd créée par Proxmox, référencée par UUID |

### Stockage Proxmox

```
dir: StockageUSB-4To
        path /mnt/pve/StockageUSB-4To
        content snippets,backup,images,iso,vztmpl
        is_mountpoint 1
        nodes pve
```

> **`is_mountpoint 1` est essentiel.** Sans cette option, si le disque USB n'est pas monté
> au démarrage, Proxmox écrirait dans un dossier vide situé sur le NVMe système de 256 Go
> et le remplirait à la première sauvegarde. Avec l'option, le stockage est simplement
> marqué inactif.

### Veille USB désactivée

`/etc/default/grub` :

```
GRUB_CMDLINE_LINUX_DEFAULT="quiet usbcore.autosuspend=-1"
```

Appliqué par `update-grub` + redémarrage. Vérification :

```bash
cat /sys/module/usbcore/parameters/autosuspend   # doit renvoyer -1
```

Sans ce réglage, le noyau met le disque en veille après quelques minutes d'inactivité.
Un réveil trop lent lors d'une écriture est interprété comme une déconnexion : le
périphérique disparaît en pleine sauvegarde et l'archive est corrompue.

---

## 2. Rôle du disque

Réservé au stockage **froid et séquentiel** — ce que le SMR sait faire :

- ✅ Sauvegardes VZDump
- ✅ Images ISO
- ✅ Templates de conteneurs
- ✅ VMs de laboratoire (tests ponctuels, éteintes la plupart du temps)
- ❌ **Pas de VM en production** — elles restent sur `vms-storage` (NVMe)
- ❌ **Pas de conteneurs LXC** — ils restent sur `local-lvm` (NVMe)

---

## 3. Inventaire des machines

| ID | Nom | Type | Rôle |
|---|---|---|---|
| 100 | pfsense | VM | Pare-feu / routeur |
| 101 | Trilium | LXC | Notes |
| 102 | Factorio | LXC | Serveur de jeu |
| 103 | Mediaserver | LXC | Médias (bind mount `/mnt/nas`) |
| 104 | Monitoring | LXC | Supervision |
| 105 | Nginx-proxy | LXC | Reverse proxy |
| 106 | dns01 | LXC | DNS local |

> Les ID `qemu/106` et `qemu/107` ont désigné d'anciennes VMs supprimées depuis.
> L'ID 106 est aujourd'hui réutilisé par le conteneur `dns01` — attention à ne pas
> confondre `vzdump-qemu-106` (ancienne VM) et `vzdump-lxc-106` (dns01 actuel).

### Ordre de démarrage

À configurer sur chaque machine : `Options` → **Start at boot** = `Yes`, puis
**Start/Shutdown order**.

| Machine | Order | Startup delay |
|---|---|---|
| 100 pfsense | 1 | 30 s |
| 106 dns01 | 2 | 15 s |
| 105 Nginx-proxy | 3 | 5 s |
| 101–104 | 4 | 0 |

Sans cela, un redémarrage du serveur laisse tout éteint.

---

## 4. Sauvegardes

Deux tâches, sur deux supports distincts (règle 3-2-1). Le NAS assure le **recul court**,
le disque USB le **recul long**.

### Tâche 1 — quotidienne vers le NAS

| Champ | Valeur |
|---|---|
| Storage | `nas_backup` (NFS, Synology `192.168.1.26:/volume1/ProxMox-backup`) |
| Schedule | `23:00` |
| Selection | All |
| Mode | Snapshot |
| Compression | ZSTD |
| Rétention | `keep-daily=3, keep-monthly=1` |

### Tâche 2 — hebdomadaire vers le disque USB

| Champ | Valeur |
|---|---|
| Storage | `StockageUSB-4To` |
| Schedule | `sat 03:00` |
| Selection | All |
| Mode | Snapshot |
| Compression | ZSTD |
| Rétention | `keep-weekly=4, keep-monthly=6` |

Les deux tâches sont décalées (23:00 / samedi 03:00) : deux sauvegardes simultanées avec
16 Go de RAM sont à éviter.

### Rétention — les deux endroits à configurer

La rétention se règle à **deux niveaux**, et les deux doivent concorder :

- **La tâche de sauvegarde** (`Datacenter` → `Backup` → Edit → onglet *Retention*) —
  c'est elle qui s'applique lors des exécutions automatiques.
- **Le stockage** (`Datacenter` → `Storage` → Edit → onglet *Backup Retention*) —
  utilisée lors des prune manuels.

En ligne de commande, pour le stockage :

```bash
pvesm set nas_backup --prune-backups keep-daily=3,keep-monthly=1
grep -A5 'nfs: nas_backup' /etc/pve/storage.cfg    # vérification
```

### Résultats du premier passage vers l'USB (14/08/2026)

Job complet en **2 min 56 s**, `TASK OK`.

| ID | Machine | Durée | Archive |
|---|---|---|---|
| 100 | pfsense | 14 s | 1,15 Go (20 Go dont 85 % de zéros) |
| 101 | Trilium | 34 s | 2,83 Go |
| 102 | Factorio | 8 s | 446 Mo |
| 103 | Mediaserver | 58 s | 3,57 Go |
| 104 | Monitoring | 29 s | 2,23 Go |
| 105 | Nginx-proxy | 26 s | 1,31 Go |
| 106 | dns01 | 7 s | 294 Mo |

Débit d'écriture observé : **120 à 204 Mio/s**. Le SMR ne pénalise pas ce type d'écriture
séquentielle. Volume total ≈ 11,9 Go par passage — le disque de 4 To est très largement
dimensionné.

### Points d'attention relevés dans le log

1. **VM 100 (pfsense)** — `skipping guest filesystem freeze - disabled in VM options`.
   La sauvegarde est cohérente au crash, pas au niveau applicatif. Pour améliorer :
   installer `qemu-guest-agent` dans pfsense, puis activer `Options → QEMU Guest Agent`
   sur la VM.
2. **VM 100** — `snapshots found (not included into backup)` : les snapshots existants ne
   sont pas inclus dans l'archive.
3. **CT 103 (Mediaserver)** — le bind mount `/mnt/nas` est exclu (comportement normal).
   Les médias ne sont donc **pas** protégés par cette sauvegarde ; c'est le NAS qui doit
   s'en charger.

---

## 5. Nettoyage du NAS (14/08/2026)

Le stockage `nas_backup` était configuré avec `prune-backups keep-all=1` : **aucune
suppression automatique** depuis la mise en service.

| Mesure | Avant | Après |
|---|---|---|
| Taille de `dump` | 169 Go | **47 Go** |
| Nombre d'archives | 79 | **28** (7 machines × 4) |
| Groupes | 9 (dont 2 orphelins) | 7 |

Répartition avant nettoyage : lxc-101 (38), lxc-102 (37), lxc-103 (33), lxc-104 (30),
lxc-105 (30), lxc-106 (24), qemu-100 (33), **qemu-106 (12)**, **qemu-107 (9)**.

### Procédure appliquée

**1. Simulation** — aucune suppression, sortie `keep` / `remove` par archive :

```bash
pvesm prune-backups nas_backup --dry-run --keep-daily 3 --keep-monthly 1
```

**2. Application** :

```bash
pvesm prune-backups nas_backup --keep-daily 3 --keep-monthly 1
```

**3. Suppression des groupes orphelins.** `prune-backups` traite chaque groupe séparément
et conserve **toujours la plus récente** — y compris pour des machines qui n'existent
plus. Les archives des anciennes VMs 106 et 107 ont donc dû être effacées manuellement :

```bash
# vérifier la liste AVANT de supprimer — aucun vzdump-lxc-106 ne doit apparaître
ls -1 /mnt/pve/nas_backup/dump/vzdump-qemu-106-* /mnt/pve/nas_backup/dump/vzdump-qemu-107-*

rm -f /mnt/pve/nas_backup/dump/vzdump-qemu-106-* /mnt/pve/nas_backup/dump/vzdump-qemu-107-*
```

**4. Rétention rendue permanente** sur la tâche de sauvegarde **et** sur le stockage
(voir §4).

### Commandes d'inventaire utiles

```bash
df -h /mnt/pve/nas_backup
du -sh /mnt/pve/nas_backup/dump
ls -1 /mnt/pve/nas_backup/dump/*.zst | wc -l

# nombre d'archives par machine — révèle aussi les groupes orphelins
ls -1 /mnt/pve/nas_backup/dump/ | grep -oP 'vzdump-(qemu|lxc)-\d+' | sort | uniq -c
```

---

## 6. Restauration — procédure validée le 14/08/2026

Test effectué : restauration de `CT 101 Trilium` sous l'ID `202` depuis `nas_backup`.
**Résultat : `OK`.** Les sauvegardes sont exploitables.

### Marche à suivre

1. `Datacenter` → stockage (`nas_backup` ou `StockageUSB-4To`) → onglet **Backups**
2. Sélectionner l'archive → **Restore**
   - **Storage** : `local-lvm` (pour un LXC) ou `vms-storage` (pour une VM)
   - **CT/VM ID** : un ID libre (ex. `202`)
   - **Start after restore** : ❌ **décoché**
3. **Changer l'IP avant de démarrer** : `Network` → `net0` → Edit → DHCP ou une IP libre.
   La machine restaurée porte l'adresse de l'originale, qui tourne encore → conflit IP.
4. Démarrer, vérifier dans la console que le système monte et que les données sont là.
5. Nettoyer : `pct stop <id> && pct destroy <id>`

En ligne de commande :

```bash
ls /mnt/pve/nas_backup/dump/vzdump-lxc-101-*.tar.zst
pct restore 202 /mnt/pve/nas_backup/dump/vzdump-lxc-101-<date>.tar.zst --storage local-lvm
pct set 202 --net0 name=eth0,bridge=vmbr0,ip=dhcp
pct start 202
pct exec 202 -- df -h
pct stop 202 && pct destroy 202
```

### Débloquer un conteneur verrouillé

Une restauration interrompue laisse un verrou `create` : le conteneur devient
insupprimable et `Start` renvoie `Error: CT is locked (create)`.

```bash
pct unlock <id>
pct destroy <id>
# si le disque n'a jamais été créé complètement
pct destroy <id> --force 1

# vérifier qu'aucun volume orphelin ne subsiste
lvs | grep <id>
ls /etc/pve/lxc/
lvremove pve/vm-<id>-disk-0     # si nécessaire
```

---

## 7. À faire / à surveiller

- [x] Disque formaté, monté, ajouté comme stockage
- [x] `is_mountpoint 1` activé
- [x] Veille USB désactivée
- [x] Deux tâches de sauvegarde configurées avec rétention
- [x] Nettoyage du NAS (169 Go → 47 Go)
- [x] **Test de restauration réussi**
- [ ] Configurer `Start at boot` + ordre de démarrage sur les 7 machines
- [x] Installer `qemu-guest-agent` dans pfsense
- [ ] Après quelques semaines : `dmesg -T | grep -i usb` — des messages
      `reset high-speed USB device` ou `device disconnected` signaleraient un problème de
      câble ou d'alimentation
- [ ] Refaire un test de restauration tous les 6 mois environ

---

## 8. Gérer les 16 Go de RAM

C'est la vraie limite du serveur, pas l'espace disque.

| Poste | RAM |
|---|---|
| Hyperviseur Proxmox | ~1,5 à 2 Go |
| Marge de sécurité | ~1 Go |
| **Disponible pour les invités** | **~13 Go** |

**Ordres de grandeur :**

| Invité | RAM |
|---|---|
| Conteneur LXC (service simple) | 256 – 512 Mo |
| VM Linux serveur, sans interface graphique | 1 – 2 Go |
| VM Linux avec bureau | 4 Go |
| VM Windows Server | 4 Go minimum |
| VM Windows 11 | 6 – 8 Go |

**Règles :**

1. **Privilégier LXC.** Un service tourne en conteneur pour 5 à 10 fois moins de RAM
   qu'en VM. Réserver les VMs aux cas qui l'exigent : Windows, noyau spécifique,
   isolation forte.
2. **Ne pas utiliser ZFS.** Le cache ARC consomme 4 à 8 Go. Rester sur ext4 / LVM-Thin.
3. **Activer le ballooning** sur les VMs Linux (mémoire minimum < mémoire max).
   Peu efficace sous Windows : y allouer une valeur fixe.
4. **Surveiller le swap.** Un nœud qui swappe régulièrement signale qu'il faut réduire
   les allocations ou passer à 32 Go.
5. **Ne pas sur-allouer au-delà de ~1,5×** la RAM physique en cumulé.
6. Ne pas planifier deux sauvegardes simultanées — d'où le décalage 23:00 / samedi 03:00.
7. Une restauration de test consomme aussi de la RAM : la faire quand le serveur est
   peu chargé.

---

## Annexe — Procédure d'installation (référence)

### Formatage et montage, via l'interface

1. `Datacenter` → nœud `pve` → **Disks** → sélectionner le disque (ligne parente, pas la
   partition) → **Wipe Disk**
2. `Disks` → **Directory** → **Create: Directory**
   - Disk : le disque de 4 To
   - Filesystem : `ext4`
   - Name : `StockageUSB-4To`
   - Add Storage : ✅

Proxmox crée la partition GPT, le système de fichiers ext4, le monte sous
`/mnt/pve/<nom>` via une unité systemd liée à l'UUID, et déclare le stockage.

### Variante en ligne de commande

```bash
lsblk -o NAME,SIZE,FSTYPE,LABEL,MODEL,SERIAL   # identifier le disque
wipefs -a /dev/sdX
sgdisk --zap-all /dev/sdX
sgdisk -n1:0:0 -t1:8300 /dev/sdX
mkfs.ext4 -m 0 -L STOCKAGE4TO /dev/sdX1        # -m 0 récupère ~200 Go réservés à root
```

Montage persistant par UUID dans `/etc/fstab` (`blkid /dev/sdX1` pour l'obtenir) :

```
UUID=xxxx  /mnt/stockage-4to  ext4  defaults,noatime,nofail,x-systemd.device-timeout=10  0  2
```

L'option **`nofail`** est indispensable : sans elle, un disque USB absent au démarrage
bloque le serveur en mode urgence.

Puis :

```bash
pvesm add dir StockageUSB-4To --path /mnt/stockage-4to \
  --content images,iso,vztmpl,backup,snippets --is_mountpoint 1
```

### Déplacer un disque de VM vers ce stockage

Interface : `VM` → **Hardware** → disque → **Disk Action** → **Move Storage** →
cocher *Delete source*.

```bash
qm move-disk <vmid> scsi0 StockageUSB-4To --delete 1
```

### Rappel — pourquoi ne pas formater depuis Windows

ext4 est un système de fichiers Linux ; l'outil de formatage Windows ne propose que NTFS,
exFAT et FAT32. Le formatage se fait depuis Proxmox.
