# Supervision du disque USB de sauvegarde (StockageUSB-4To)

**Mis en place le 24/09/2026.** Disque Seagate *Game Drive for Xbox* 4 To (SMR), branché en USB sur
l'hôte `pve`, n° de série `<NUMERO_SERIE>`. Voir aussi « Disque 4 To USB — Configuration Proxmox ».

Ce disque contient le **seul autre exemplaire** des sauvegardes. Celles du NAS reposent sur un disque unique.

## Ce qui est surveillé

| Risque | Mesure | Source |
|---|---|---|
| Disque débranché | `usb_disk_present` | script maison, lu par node_exporter |
| Stockage non monté ou inactif dans Proxmox | `pve_up{id="storage/pve/StockageUSB-4To"}` | pve-exporter |
| Santé SMART dégradée | `usb_disk_smart_healthy` | script maison |
| Disque presque plein | `pve_disk_usage_bytes` / `pve_disk_size_bytes` | pve-exporter |

## Pourquoi un script maison

- Le script SMART existant (paquet Debian `prometheus-node-exporter-collectors`, lancé par un timer
  dans `/lib/systemd/system`) ne surveille que `nvme0` et `nvme1`.
- Le boîtier USB bloque les commandes SMART classiques : `smartctl -H` et `-d sat` échouent
  (`Read Device Identity failed`). **Seul `-d scsi` fonctionne** (`SMART Health Status: OK`).
- La mesure d'espace disque de node_exporter ne remonte pas pour `/mnt/pve/StockageUSB-4To`. On utilise
  celle de pve-exporter à la place.

## Le script — `/usr/local/bin/usb-disk-smart.sh`

```sh
#!/bin/sh
PATH=/usr/sbin:/usr/bin:/sbin:/bin
# Santé SMART du disque USB de sauvegarde, pour node_exporter
DEV=/dev/disk/by-id/usb-Seagate_Game_Drive_Xbox_<NUMERO_SERIE>-0:0
OUT=/var/lib/prometheus/node-exporter/usb_disk.prom

if [ ! -e "$DEV" ]; then
  PRESENT=0; HEALTHY=0
elif smartctl -d scsi -H "$DEV" 2>/dev/null | grep -q "SMART Health Status: OK"; then
  PRESENT=1; HEALTHY=1
else
  PRESENT=1; HEALTHY=0
fi

cat > "$OUT.tmp" <<METRICS
# HELP usb_disk_present Disque USB de sauvegarde branché (1 = oui)
# TYPE usb_disk_present gauge
usb_disk_present{disk="StockageUSB-4To"} $PRESENT
# HELP usb_disk_smart_healthy Santé SMART du disque USB (1 = OK)
# TYPE usb_disk_smart_healthy gauge
usb_disk_smart_healthy{disk="StockageUSB-4To"} $HEALTHY
METRICS
mv "$OUT.tmp" "$OUT"
```

- Le disque est désigné par son chemin **`/dev/disk/by-id/…`**, qui reste stable. `/dev/sda` peut changer si
  un autre périphérique USB est branché.
- Le fichier est écrit en `.tmp` puis renommé : node_exporter ne lit jamais un fichier à moitié écrit.

### Lancement automatique — `/etc/cron.d/usb-disk-smart`

```
*/15 * * * * root /usr/local/bin/usb-disk-smart.sh
```

### ⚠️ Piège rencontré : le PATH de cron

La première version, sans la ligne `PATH=`, fonctionnait à la main mais écrivait `usb_disk_smart_healthy 0`
lorsqu'elle était lancée par cron. cron démarre avec un `PATH` minimal (`/usr/bin:/bin`) qui **ne contient
pas `/usr/sbin`**, où se trouve `smartctl`. C'est l'alerte « USB - Santé SMART » qui l'a révélé.

Pour tester un script comme cron le lance :

```bash
env -i /usr/local/bin/usb-disk-smart.sh
grep -v '#' /var/lib/prometheus/node-exporter/usb_disk.prom
```

## Alertes Grafana (dossier Horux, groupe `horux-checks`, contact Discord Horux)

| Règle | Requête | Condition | Attente |
|---|---|---|---|
| USB - Disque indisponible | `min(usb_disk_present) * min(pve_up{id="storage/pve/StockageUSB-4To"})` | < 1 | 10m |
| USB - Santé SMART | `usb_disk_smart_healthy` | < 1 | 30m |
| USB - Espace disque | `100 * pve_disk_usage_bytes{id="storage/pve/StockageUSB-4To"} / pve_disk_size_bytes{id="storage/pve/StockageUSB-4To"}` | > 85 | 1h |

Dans la première règle, la multiplication sert de « ET » : le résultat ne vaut 1 que si le disque est
branché **et** monté dans Proxmox.

Relevé du 24/09 : occupation à **2,3 %**.
