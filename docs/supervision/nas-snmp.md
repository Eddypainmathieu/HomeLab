# Supervision du NAS Synology — SNMP + snmp_exporter + Prometheus

**Mis en place le 24/09/2026.** NAS Synology `Serveur-NAS` `192.168.1.26` (DSM 7.3, mis à jour le 24/09),
supervisé par le CT 104 Monitoring (`192.168.1.204`). Complète la note « Supervision Proxmox — pve-exporter ».

## Architecture

```
NAS (SNMP v2c, UDP 161) ← snmp_exporter (CT 104, 127.0.0.1:9116) ← Prometheus (job synology) → Grafana → Discord
```

## 1. NAS — DSM

`Panneau de configuration` → **Terminal & SNMP** → onglet **SNMP** : service activé, SNMPv1/v2c,
communauté personnalisée (pas `public`).

## 2. CT 104 — snmp_exporter 0.30.1

- Binaire : `/usr/local/bin/snmp_exporter` (version téléchargée depuis GitHub releases)
- Configuration : `/etc/prometheus/snmp.yml` (celle fournie avec la release). Copie d'origine : `snmp.yml.bak`.
- Service : `snmp-exporter.service`, utilisateur `snmp-exporter`, écoute sur `127.0.0.1:9116`

Communauté ajoutée dans la section `auths:` :

```yaml
auths:
  snmp_v2:
    community: <communauté>
    version: 2
```

### ⚠️ Réglage indispensable : des paquets plus petits

Avec les réglages par défaut (25 valeurs par paquet, délai de 5 s, 3 essais), le NAS ignorait une
partie des requêtes : `request timeout (after 3 retries)`, et 60 à 70 s pour un seul relevé.
Correction : ajouter les trois lignes suivantes **directement sous chaque module**, au même niveau que
`walk:`. Ne **pas** les mettre dans un bloc `walk_params:` : c'est la syntaxe du *générateur*, et elle
rend `snmp.yml` invalide (le service ne démarre plus).

```yaml
  if_mib:
    max_repetitions: 10
    retries: 1
    timeout: 10s
    walk:
  ...
  synology:
    max_repetitions: 10
    retries: 1
    timeout: 10s
    walk:
```

Toujours tester le fichier avant de redémarrer le service :

```bash
/usr/local/bin/snmp_exporter --config.file=/etc/prometheus/snmp.yml --dry-run && systemctl restart snmp-exporter
```

Durée d'un relevé : 15 à 27 s avant la mise à jour DSM, **3,5 s** après (le disque n'est plus saturé).

## 3. Prometheus — job `synology`

```yaml
  - job_name: 'synology'
    scrape_interval: 60s
    scrape_timeout: 50s
    static_configs:
      - targets: ['192.168.1.26']
    metrics_path: /snmp
    params:
      auth: [snmp_v2]
      module: [if_mib, synology]
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:9116
```

- `promtool` n'est pas dans le PATH du conteneur : `/usr/local/bin/promtool check config /etc/prometheus/prometheus.yml`.
- Conservation des données : `--storage.tsdb.retention.time=30d`.

## 4. Interroger Prometheus depuis l'hôte `pve`

`curl` interprète les `{ }` d'une requête PromQL comme un motif et échoue sans rien afficher.
Il faut encoder la requête. Raccourci à coller dans le shell de `pve` :

```bash
q() { pct exec 104 -- curl -s -G http://127.0.0.1:9090/api/v1/query --data-urlencode "query=$1" | python3 -c 'import json,sys
for r in json.load(sys.stdin)["data"]["result"]: print(r["metric"], "=>", r["value"][1])'; }

q 'up{job="synology"}'
```

## 5. État du NAS (relevés du 24/09/2026)

| Mesure | Valeur | Lecture |
|---|---|---|
| Disque | **un seul** : Seagate BarraCuda **ST8000DM004**, 8 To | ⚠️ aucune redondance ; disque **de bureau** et **SMR** |
| Volume 1 | 5,3 To utilisés sur 7,3 To (73 %) | sain |
| Santé disque / secteurs défectueux | 1 / 0 | sain |
| Température du disque | 45 °C | limite haute de l'idéal |
| Température système | 59-61 °C | normal pour la carte mère d'un Synology |
| Charge du disque (`storageIOLA15`) | **87 %** avant la mise à jour DSM → **13 %** après | la saturation a disparu avec le redémarrage |

### Pourquoi le disque a été saturé

Le ST8000DM004 est un disque **SMR**. Il gère très bien les grosses écritures continues, mais très mal
les petites écritures dispersées, justement celles d'un client torrent. Pour les réduire, cocher dans qBittorrent :
`Options` → `Téléchargements` → **Pré-allouer l'espace disque pour tous les fichiers** (fait le 24/09).

### Risque principal : un disque unique

Une panne de ce disque ferait perdre les médias **et** les sauvegardes Proxmox quotidiennes
(`nas_backup`). Il ne resterait que les sauvegardes hebdomadaires du disque USB.
**À terme, ajouter un 2e disque NAS en technologie CMR** (Seagate IronWolf, WD Red *Plus* ; attention, le WD Red « tout
court » est SMR) et monter les deux en SHR/RAID 1.

## 6. Alertes Grafana (dossier Horux, groupe `horux-checks`, contact Discord Horux)

| Règle | Requête | Condition | Attente |
|---|---|---|---|
| Service Down *(existante, couvre aussi le NAS)* | `up` | < 1 | **2m** (auparavant 1m) |
| NAS - Disque saturé | `storageIOLA15{job="synology"}` | > 90 | 1h |
| NAS - Température | `diskTemperature{job="synology"}` | > 50 | 15m |
| NAS - Santé disque | `diskHealthStatus{job="synology"}` | > 1 | 5m |
| NAS - Secteurs défectueux | `diskBadSector{job="synology"}` | > 0 | aucune |

**Règle de construction :** la requête **récupère** la valeur, le bloc Threshold **décide** si c'est
grave (entrée = `A`). Ne jamais mettre `> 50` dans la requête elle-même : sinon, tant que tout va bien,
elle ne renvoie aucune donnée, et l'Aperçu affiche une erreur.

### Ce que déclenche un redémarrage du NAS (normal)

D'abord `Service Down` avec `request timeout`, puis `connection refused` (DSM démarre, mais le service SNMP
n'est pas encore lancé), puis rétablissement. Sur Proxmox, le montage NFS `hard` attend le retour du NAS :
les commandes qui touchent `/mnt/nas-video` peuvent sembler figées quelques minutes.
