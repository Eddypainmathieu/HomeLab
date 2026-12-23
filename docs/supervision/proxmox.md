# Supervision de Proxmox — pve-exporter + Prometheus + Grafana

**Vérifié le 23/09/2026.** L'hôte `pve` (192.168.1.18) est supervisé par le CT 104 Monitoring.

## Choix : pve-exporter plutôt que le « Serveur de métriques » Proxmox

Le menu *Centre de données → Serveur de métriques* ne sait pousser les métriques que vers
**InfluxDB** ou **Graphite**. Le CT 104 utilise déjà Prometheus et les alertes Grafana. On garde donc
une seule base et on fait interroger l'API Proxmox par `prometheus-pve-exporter`.

## Ce qui est en place

| Élément | Détail |
|---|---|
| Compte Proxmox | `prometheus@pve`, rôle **PVEAuditor** sur `/` (lecture seule) |
| Token API utilisé | `prometheus@pve!monitoring`, privsep 0 |
| Config de l'exportateur | CT 104 : `/etc/prometheus/pve.yml` (600, propriétaire `prometheus`) |
| Service | CT 104 : `pve-exporter.service`, écoute sur `0.0.0.0:9221` |
| Job Prometheus | `metrics_path: /pve`, cible `192.168.1.18`, `cluster=1`, `node=1`, relabel vers `127.0.0.1:9221` |

`/etc/prometheus/pve.yml` :

```yaml
default:
  user: prometheus@pve
  token_name: monitoring
  token_value: <secret>
  verify_ssl: false
```

Extrait de `prometheus.yml` :

```yaml
    static_configs:
      - targets: ['192.168.1.18']
    metrics_path: /pve
    params:
      module: [default]
      cluster: ['1']
      node: ['1']
    relabel_configs:
      - source_labels: [__address__]
        target_label: __param_target
      - source_labels: [__param_target]
        target_label: instance
      - target_label: __address__
        replacement: 127.0.0.1:9221
```

## Vérification

```bash
pct exec 104 -- curl -s "http://127.0.0.1:9221/pve?target=192.168.1.18&cluster=1&node=1" | grep '^pve_up'
pct exec 104 -- curl -s 'http://127.0.0.1:9090/api/v1/query?query=count(pve_up)'
```

Résultat du 23/09 : **14 séries**, soit le nœud, 8 invités et 5 stockages. Tout est à `1`, sauf `qemu/110`
(VM éteinte). Les stockages remontés sont `vms-storage`, `local-lvm`, `StockageUSB-4To`, `local` et
`nas_backup`.

## Grafana

Tableau de bord **Proxmox via Prometheus**, ID **10347** : `Tableaux de bord` → `Nouveau` → `Importer`,
source Prometheus, dossier `Horux` (à côté de *Node Exporter Full*).

## Alerte utile : invité éteint

```
pve_up{id=~"(lxc|qemu)/.*", id!="qemu/110"} == 0
```

La VM 110 est exclue parce qu'elle est normalement éteinte. Sans cette exclusion, l'alerte serait
déclenchée en permanence. Cette alerte repère aussi une machine qui n'a pas redémarré après une coupure
de courant.
