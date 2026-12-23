# Homelab Proxmox : rapport d'infrastructure

> État établi à partir des notes rédigées entre août et fin octobre 2026.
> Les adresses publiques, secrets, clés et identifiants matériels sont volontairement omis.

## Compétences mises en pratique

- **Virtualisation** : Proxmox VE, VM et conteneurs LXC, stockage, sauvegarde et restauration.
- **Réseau** : pfSense, segmentation, NAT, DNS, VPN WireGuard.
- **Supervision** : Prometheus, Grafana, SNMP, alertes.
- **Sécurité** : labo isolé, kill switch, audit nmap et testssl.
- **Dépannage** : diagnostic d’incidents et documentation.

## Documentation

- [Sauvegardes VZDump, rétention, restauration](docs/proxmox/sauvegardes-disque-usb.md)
- [Agent QEMU et clavier AZERTY sur pfSense](docs/reseau/pfsense-agent-qemu.md)
- [Résolution DNS locale sous Windows (NRPT)](docs/reseau/dns-local-nrpt.md)
- [Reverse proxy et certificat wildcard (conception)](docs/reseau/reverse-proxy-wildcard.md)
- [Publication via Tailscale Funnel (conception)](docs/reseau/tailscale-funnel.md)
- [Labo Kali isolé, VPN et kill switch](docs/securite/labo-kali-isole.md)
- [Méthode d’audit réseau](docs/securite/audit-reseau.md)
- [Analyse des résultats d’audit](docs/securite/analyse-audit.md)
- [Supervision de Proxmox](docs/supervision/proxmox.md)
- [Supervision du NAS en SNMP](docs/supervision/nas-snmp.md)
- [Supervision du disque de sauvegarde](docs/supervision/disque-usb.md)
- [Tableau de bord du trafic réseau](docs/supervision/trafic-reseau.md)
- [Liens de services dans Jellyfin](docs/services/jellyfin-menu.md)
- [Médias en français](docs/services/medias-en-francais.md)
- [CPU saturé par le trickplay](docs/incidents/cpu-trickplay.md)
- [NFS non monté après une coupure](docs/incidents/nfs-apres-coupure.md)
- [Lecture saccadée et disque SMR](docs/incidents/lecture-saccadee.md)
- [Grafana en panne : disque plein](docs/incidents/grafana-disque-plein.md)

## Sommaire

1. [Vue d'ensemble](#1-vue-densemble)
2. [Inventaire](#2-inventaire)
3. [Réseau et DNS](#3-réseau-et-dns)
4. [Stockage et sauvegardes](#4-stockage-et-sauvegardes)
5. [Services média](#5-services-média)
6. [Supervision](#6-supervision)
7. [Laboratoire Kali](#7-laboratoire-kali)
8. [Accès distant et reverse proxy](#8-accès-distant-et-reverse-proxy)
9. [Incidents et retours d'expérience](#9-incidents-et-retours-dexpérience)
10. [Sécurité](#10-sécurité)
11. [Feuille de route](#11-feuille-de-route)

## 1. Vue d'ensemble

Un serveur Proxmox VE 9.2 (16 Go de RAM, NVMe), un NAS Synology, un pare-feu pfSense virtualisé et un labo de sécurité isolé.

```mermaid
flowchart TD
    I((Internet)) --- B[Box FAI]
    B --- L1["Réseau box 192.168.1.0/24"]
    L1 --- PVE[Proxmox VE]
    L1 --- NAS[NAS Synology]
    L1 --- SVC["DNS, Trilium, Supervision"]
    L1 --- PF[pfSense]
    PF --- LAN["LAN 192.168.2.0/24<br/>Mediaserver, Reverse proxy"]
    PF --- LAB["LABO 192.168.50.0/24<br/>Kali"]
    PF -. WireGuard .-> VPN((Mullvad))
```

## 2. Inventaire

| ID | Nom | Type | Rôle | Réseau |
|---|---|---|---|---|
| 100 | pfSense 2.8.1 | VM | Pare-feu, routeur | WAN, LAN, LABO |
| 101 | Trilium | LXC | Prise de notes | box |
| 102 | Factorio | LXC | Serveur de jeu | non documenté |
| 103 | Mediaserver | LXC | Jellyfin et outils média | LAN |
| 104 | Monitoring | LXC | Prometheus, Grafana, ntfy | box |
| 105 | Nginx-proxy | LXC | Nginx Proxy Manager (Docker) | LAN |
| 106 | dns01 | LXC | DNS Technitium | box |
| 110 | kali-labo | VM | Audit et tests | LABO |

### Ordre de démarrage recommandé

pfSense, puis DNS, puis reverse proxy, puis les autres. Le Mediaserver attend 180 s pour laisser le NAS démarrer. L'application de ces réglages reste à confirmer.

### Gestion des 16 Go de RAM

- LXC privilégié aux VM.
- Pas de ZFS (consommation du cache ARC) : ext4 et LVM-Thin.
- Kali n'est démarrée qu'à la demande.

## 3. Réseau et DNS

### pfSense

- Agent QEMU installé (système de fichiers UFS), avec un script de démarrage en `.sh`.
- Console configurée en AZERTY (`kbdcontrol -l fr`).
- DNS : résolveur Unbound local, avec les serveurs de la box.
- Après chaque mise à jour, vérifier l'agent, le clavier et le tunnel VPN.

### Résolution locale

Technitium résout les noms locaux (`.local`, `.lan`). Sur le poste Windows, des règles NRPT n'envoient que ces domaines vers Technitium, sans changer le DNS de la carte réseau :

```powershell
Add-DnsClientNrptRule -Namespace ".local" -NameServers "192.168.1.156"
```

Tester avec `Resolve-DnsName`, pas avec `nslookup`, qui contourne le NRPT.

## 4. Stockage et sauvegardes

| Support | Usage |
|---|---|
| NVMe | Disques des VM et conteneurs |
| NAS (NFS) | Médias et sauvegardes quotidiennes |
| Disque USB 4 To (SMR, ext4) | Sauvegardes hebdomadaires, ISO, templates |

| Tâche VZDump | Planification | Rétention |
|---|---|---|
| Vers le NAS (sans Kali) | tous les jours, 23:00 | 3 quotidiennes, 1 mensuelle |
| Vers le disque USB | samedi, 03:00 | 4 hebdomadaires, 6 mensuelles |

Points clés :

- `is_mountpoint 1` sur le stockage USB évite de remplir le disque système si le disque n'est pas monté.
- `usbcore.autosuspend=-1` désactive la mise en veille USB.
- La restauration d'un conteneur a été testée avec succès le 14/08/2026.
- Le nettoyage de la rétention a fait passer les sauvegardes du NAS de 169 Go à 47 Go.
- Les médias ne sont pas inclus dans VZDump (bind mount).

## 5. Services média

CT 103 : Jellyfin, Seerr, Radarr, Sonarr, Prowlarr, qBittorrent (via Mullvad). Les médias sont montés en NFS sur l'hôte, puis transmis au conteneur par bind mount.

- **Français par défaut** : Custom Format `VF / MULTI` (score 100) dans Radarr et Sonarr, profil `VF` dans Seerr.
- **Menu Jellyfin** : liens vers les services. Les outils d'administration sont masqués en CSS. C'est cosmétique, pas un contrôle d'accès.
- **Après une mise à jour** : vérifier que `config.json` contient toujours les liens.

## 6. Supervision

| Source | Collecte |
|---|---|
| Machines Linux | node_exporter |
| Proxmox | prometheus-pve-exporter (compte en lecture seule) |
| NAS | snmp_exporter |
| Disque USB | script maison (présence et santé SMART), toutes les 15 min |

- Grafana avec alertes vers Discord, rétention Prometheus de 30 jours.
- Alertes : services arrêtés, CPU, disque, NAS (saturation, température, santé, secteurs), disque USB (disponibilité, SMART, espace).
- Tableaux de bord : Node Exporter Full, Proxmox via Prometheus (10347), Trafic réseau par machine.

Pièges rencontrés :

- SNMP sur le Synology : `max_repetitions: 10`, `retries: 1`, `timeout: 10s`.
- Le disque USB ne répond à SMART qu'avec `smartctl -d scsi`.
- cron a un `PATH` réduit : le définir dans le script.

## 7. Laboratoire Kali

VM isolée sur un bridge sans port physique ni IP sur l'hôte. Tout son trafic Internet passe par Mullvad.

1. Bridge `vmbr2` isolé.
2. Règle pfSense bloquant les réseaux privés (RFC1918).
3. Sortie uniquement par la passerelle VPN.
4. **Kill switch par tag** : le trafic du labo est marqué, et une règle flottante bloque tout paquet marqué qui sort par le WAN.

> La passerelle VPN seule ne suffisait pas : quand elle tombait, pfSense laissait sortir le trafic en clair. Constaté et corrigé le 01/10/2026.

À retenir aussi : ne pas générer de clé pré-partagée avec Mullvad, et ajouter une règle WAN pour le trafic de retour.

Un audit du réseau (nmap, testssl) a été réalisé le 02/10/2026 avec un accès temporaire, à refermer après usage.

## 8. Accès distant et reverse proxy

| Élément | État |
|---|---|
| VPN WireGuard personnel sur Proxmox | En service |
| Nginx Proxy Manager | Installé |
| Noms propres, certificat wildcard, split-horizon DNS | Procédure rédigée, domaine à acquérir |
| Trilium via Tailscale Funnel, Basic Auth et TOTP | Procédure rédigée, déploiement à confirmer |

## 9. Incidents et retours d'expérience

| Incident | Cause | Correction |
|---|---|---|
| CPU du Mediaserver saturé (jusqu'à 21 h) | Génération des vignettes trickplay sur des fichiers 4K | Trickplay désactivé |
| Vidéos illisibles après une coupure | NFS monté avant que le NAS soit prêt | Options `fstab` avec réessais, démarrage différé |
| Lecture saccadée | Vérifications de torrents saturant le disque SMR | Une seule vérification à la fois, préallocation |
| Antivirus inefficace et gourmand | ClamAV ignorait les gros fichiers | Retiré, extensions exclues dans qBittorrent |
| Tunnel VPN muet et fuite | Clé non reconnue et kill switch inopérant | Nouvelle clé, blocage par tag |
| Grafana en erreur 500 | Disque du conteneur plein | Volume agrandi de 10 à 18 Go |

## 10. Sécurité

Principes appliqués :

- Cloisonnement du labo et kill switch.
- Compte de supervision en lecture seule.
- Sauvegardes sur deux supports.

Axes d'amélioration :

- Déplacer les services derrière pfSense.
- Renforcer les pare-feu et l'authentification des services internes.
- Généraliser HTTPS.

Le détail des résultats d'audit n'est pas publié.

## 11. Feuille de route

- [ ] Appliquer le plan d'action de l'audit
- [ ] Protéger le pool LVM-thin (`thin_pool_autoextend_threshold = 80`)
- [ ] Supprimer l'ancien instantané du CT 104
- [ ] Vérifier la règle d'alerte « Disque Critique »
- [ ] Ajouter un second disque NAS (CMR) pour la redondance
- [ ] Ajouter un onduleur
- [ ] Mettre en place le reverse proxy avec un nom de domaine
- [ ] Refaire un test de restauration tous les 6 mois
- [ ] Migrer les conteneurs Debian 12 vers Debian 13
