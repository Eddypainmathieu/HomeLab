# Jellyfin — lecture saccadée : diagnostic et corrections (25/09/2026)

CT 103 Mediaserver. Symptôme : les vidéos chargent longtemps, que ce soit au lancement, en cours de lecture ou au changement d'épisode.

## Diagnostic

- Tableau de bord Jellyfin → session active → **Lecture directe** : pas de transcodage, et le CPU du CT est à 3 %.
- Grafana *Trafic réseau* : Mediaserver envoie environ 18 Mbit/s vers le téléphone, normal.
- qBittorrent : **6 torrents « En vérification » à 0 %**, environ 220 Gio. Une vérification relit le fichier entier sur le
  disque unique et SMR du NAS, et Jellyfin doit attendre son tour pour lire.
- **Test décisif** : torrents en vérification mis en pause → lecture fluide.

Règle à retenir : en *Lecture directe*, une lecture saccadée vient du disque ou du réseau, pas du processeur.

## Corrections

- Torrents en vérification mis en pause. Ceux déjà importés par Radarr sont à supprimer de qBittorrent,
  **sans** supprimer les fichiers.
- qBittorrent : *Torrents actifs max en vérification* = 1, *Revérifier les torrents à la fin* décoché, préallocation activée.
- **ClamAV retiré.** Le script `/usr/local/bin/scan-download.sh`, lancé à la fin de chaque téléchargement, n'analysait
  pas les vidéos : `MaxFileSize 25M` fait que 26 Gio étaient « analysés » en 1,9 s. Le script est désactivé
  dans qBittorrent, puis :
  `systemctl disable --now clamav-daemon.socket clamav-daemon clamav-freshclam`. Environ 0,9 Go de swap ont été libérés.
  C'est réversible avec `enable --now`.
- Remplacé par qBittorrent → Téléchargements → **Noms de fichiers exclus** :
  `*.exe *.scr *.bat *.cmd *.com *.lnk *.vbs *.js *.msi *.ps1 *.pif` (une extension par ligne).
- `pct set 103 -cores 4` : passage de 2 à 4 cœurs.
