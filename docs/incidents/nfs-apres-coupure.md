# Jellyfin — « Playback failed / loading failed » après une coupure de courant

**Diagnostiqué et corrigé le 23/09/2026.** CT 103 Mediaserver, Proxmox VE 9.2.18.

## Symptôme

Après une coupure de courant (redémarrage du 21/09 vers 17:09), plus aucune vidéo ne se lit dans
Jellyfin : `Playback failed with error "loading failed". Retry with transcode?`
Dans le journal Jellyfin : `FFmpeg exited with code 254`. La bibliothèque est toujours affichée.

## Cause

Les médias viennent du NAS Synology, qui est monté **sur l'hôte**, puis partagé avec le CT 103 par un bind mount :

```
fstab hôte : 192.168.1.26:/volume1/video  /mnt/nas-video  nfs ...
CT 103     : /mnt/nas-video (hôte)  →  /mnt/nas (conteneur)
```

Au redémarrage, Proxmox a été prêt avant le NAS :

```
mount.nfs: requested NFS version or transport protocol is not supported for /mnt/nas-video
mnt-nas\x2dvideo.mount: Failed with result 'exit-code'.
```

Ce message veut dire que le service NFS du Synology ne répondait pas encore. systemd ne réessaie
pas. Le CT 103 a donc démarré sur un `/mnt/nas-video` **vide, situé sur le disque système**
(`df` dans le CT affichait `/dev/mapper/pve-root` pour `/mnt/nas`).

## Diagnostic rapide

```bash
pct exec 103 -- df -h /mnt/nas     # doit afficher 192.168.1.26:/volume1/video, PAS pve-root
systemctl list-units --type=mount | grep -i nas   # mnt-nas\x2dvideo.mount doit être "active mounted"
```

## Correction immédiate

```bash
ls -A /mnt/nas-video      # doit être vide avant de monter
mount /mnt/nas-video
ls /mnt/nas-video         # ANIMES, FILMS, SERIE...
pct reboot 103            # le conteneur doit redémarrer pour voir le montage
pct exec 103 -- ls /mnt/nas/FILMS | head
```

## Correction durable

1. **fstab** : attendre le réseau et réessayer pendant plusieurs minutes plutôt qu'échouer tout de suite :

   ```
   192.168.1.26:/volume1/video /mnt/nas-video nfs vers=3,rw,hard,_netdev,nofail,retry=10,x-systemd.mount-timeout=10min 0 0
   ```

   Puis lancer `systemctl daemon-reload`.

2. **Délai de démarrage du CT 103** : `Options` → *Start/Shutdown order* → **Startup delay = 180 s**.
   Un Synology met plusieurs minutes à redémarrer après une coupure.

3. **Voir aussi** la procédure du disque USB (§3) : l'ordre de démarrage de toutes les machines
   n'était pas encore configuré.

## À savoir

- Le bouton « Retry with transcode » ne sert à rien dans ce cas : le fichier est introuvable, et le format n'y est pour rien.
- Tant que le montage manque, tout ce qui écrit dans `/mnt/nas` depuis le CT (qBittorrent, par exemple)
  remplit le **disque système de l'hôte** (68 Go). Vérifier `ls -A /mnt/nas-video` avant chaque `mount`.
- Un onduleur éviterait le problème à la source.
