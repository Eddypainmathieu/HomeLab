# Grafana — tableau de bord « Trafic réseau » par machine

**Créé le 24/09/2026.** Tableau de bord `Trafic réseau`, dossier Horux. Source : pve-exporter (job `pve`),
qui mesure depuis Proxmox les cartes réseau de **toutes** les VM et CT, qu'elles soient derrière pfSense ou non.

## Panneaux

| Panneau | Type | Requête |
|---|---|---|
| Trafic reçu par machine | Time series | `rate(pve_network_receive_bytes{id=~"lxc/.*\|qemu/.*"}[5m]) * 8 * on(id) group_left(name) pve_guest_info` |
| Trafic envoyé par machine | Time series | même requête avec `transmit` |
| Débit reçu / envoyé actuel | Stat | mêmes requêtes |
| Volume reçu sur 24 h | Bar gauge, requête *Instant* | `increase(pve_network_receive_bytes{id=~"lxc/.*\|qemu/.*"}[24h]) * on(id) group_left(name) pve_guest_info` |

- Légende : `{{name}}`. La jointure `* on(id) group_left(name) pve_guest_info` remplace `lxc/103` par le nom
  de la machine. `pve_guest_info` vaut toujours 1, donc la valeur n'est pas modifiée.
- Unités : **bits/sec(SI)** pour les débits (d'où le `* 8`), **bytes(SI)** pour les volumes (pas de `* 8`).

## Pièges rencontrés

- **⚠ « metric might not be a counter »** : simple info. pve-exporter ne suffixe pas ses compteurs par
  `_total`. À ignorer.
- **Seuils par défaut 60 / 80 en mode Pourcentage** : ils colorent en rouge ou jaune les machines au trafic
  régulier et tracent des lignes horizontales sur les graphiques. Les supprimer sur **chaque nouveau panneau**.
- **Stack series** : désactiver sur les graphiques, sinon les courbes s'additionnent et la ligne du haut
  devient un total trompeur.
- Ne pas ajouter d'expression *Threshold* (B) dans un panneau : c'est réservé aux règles d'alerte.
- Le bouton « + » en haut à gauche de l'éditeur peut créer une **variable** par erreur. Pour ajouter un panneau,
  utiliser le « + » bleu de la barre de droite, puis *Panel*.

## Lecture (24/09/2026)

- Mediaserver a reçu **20 à 60 Mbit/s de 9 h 15 à 12 h 45** (qBittorrent, recherches VF de Radarr) et
  renvoyait 5 à 12 Mbit/s (partage torrent). Cette période coïncide avec le disque SMR du NAS à 100 % :
  **c'était la cause de la saturation**, pas la mise à jour DSM.
- pfSense reproduit la courbe de Mediaserver : tout le trafic du réseau `192.168.2.x` le traverse.
- Trilium et Factorio envoient un flux **constant** d'environ 12 kbit/s (Tailscale, serveur de jeu) : c'est le bruit de fond normal.
- Volume reçu sur 24 h : Mediaserver ≈ 329 Go, pfSense ≈ 375 Go, les autres machines moins de 2 Go.

## Limite

Ce tableau de bord montre **combien** chaque machine échange, pas **avec qui**. Pour voir les destinations,
il faudrait ntopng sur pfSense, qui ne voit de toute façon que Mediaserver et Nginx-proxy : les autres CT
sont directement sur la Bbox (`192.168.1.x`).
