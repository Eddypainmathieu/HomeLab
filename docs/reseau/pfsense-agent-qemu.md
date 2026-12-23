# pfSense (VM 100) : agent QEMU et console en AZERTY

**Fait le 23/09/2026.** pfSense CE 2.8.1 (FreeBSD 15, système de fichiers **UFS**) sur la VM 100,
Proxmox VE 9.2.18. Cette note règle le point d'attention n°1 de la procédure du disque USB (§4).

## Pourquoi l'agent QEMU

Sans l'agent, Proxmox ne voit pas l'intérieur de la VM :

- les sauvegardes sont seulement « cohérentes au crash » ;
- les adresses IP de la VM ne s'affichent pas ;
- l'arrêt depuis Proxmox est brutal.

## Installation sans la console

L'accès à la console ne fonctionnait pas (clavier en QWERTY, voir plus bas). Tout s'est donc fait
depuis l'interface web : `Diagnostics` → **Command Prompt** → *Execute Shell Command*, une commande à la fois.

```sh
pkg install -y qemu-guest-agent
echo 'qemu_guest_agent_enable="YES"' >> /etc/rc.conf.local
echo 'qemu_guest_agent_flags="-d -v -l /var/log/qemu-ga.log"' >> /etc/rc.conf.local
cp /usr/local/etc/rc.d/qemu-guest-agent /usr/local/etc/rc.d/qemu-guest-agent.sh
```

La copie en `.sh` est indispensable : au démarrage, pfSense ne lance que les scripts `*.sh` de
`/usr/local/etc/rc.d/`.

## Côté Proxmox

1. VM 100 → `Options` → **QEMU Guest Agent** → *Utiliser l'agent QEMU* ✅.
   *Geler/dégeler les systèmes de fichiers* reste décoché.
2. Faire **Arrêter** puis **Démarrer** la VM. Un redémarrage depuis pfSense ne suffit pas, car il faut
   que Proxmox recrée la VM avec le port virtio-serial. Cela coupe Internet pendant environ 1 minute.

## Vérification

```bash
qm agent 100 ping && echo "Agent OK"
qm agent 100 network-get-interfaces | grep ip-address
```

Juste après le démarrage, `ping` peut renvoyer `QEMU guest agent is not running` : il faut laisser
pfSense finir de démarrer.

| Interface | Adresse |
|---|---|
| WAN (vtnet0) | 192.168.1.88/24 |
| LAN (vtnet1) | 192.168.2.1/24 |
| LABO (vtnet2) | 192.168.50.1/24 |
| MULLVAD | <IP_TUNNEL> |

## Console en AZERTY

La console Proxmox transmet les touches physiques, et c'est pfSense qui les interprète, en QWERTY par
défaut. C'est ce qui faisait échouer la connexion à la console : un mot de passe tapé en AZERTY mais
lu en QWERTY ne correspond jamais.

```sh
kbdcontrol -l fr < /dev/ttyv0                     # effet immédiat
printf '#!/bin/sh\n/usr/sbin/kbdcontrol -l fr < /dev/ttyv0\n' > /usr/local/etc/rc.d/keymap-fr.sh
chmod +x /usr/local/etc/rc.d/keymap-fr.sh          # conservé après redémarrage
```

## Mémoire : Proxmox affiche ~100 %, pfSense 18 %

Relevé du 24/09 : le tableau de bord pfSense indique **18 % de 1991 Mio** et 0 % de swap. La
consommation réelle est donc faible.

Proxmox, lui, affiche environ 100 % : il voit la RAM que la VM a touchée au moins une fois, pas ce
que FreeBSD utilise réellement. Il n'y a rien à corriger, et 2 Go suffisent largement.

*(Une note précédente attribuait cet écart au cache ZFS. C'est faux : pfSense est installé en UFS.)*

## DNS de pfSense

Dans `Système` → `Configuration générale`, la liste des serveurs DNS est **vide, et c'est voulu** :

- *Allow DNS server list to be overridden by DHCP/PPP on WAN* est coché : pfSense récupère le DNS de la Bbox (`192.168.1.254`) ;
- *Use local DNS (127.0.0.1)* : c'est le résolveur Unbound qui répond en premier.

Ne pas y mettre dns01 (`192.168.1.156`), au risque de créer une boucle de résolution.

## À vérifier après chaque mise à jour de pfSense

Une mise à jour peut supprimer le paquet de l'agent ou le script du clavier. Dans ce cas, refaire les étapes ci-dessus.

1. `qm agent 100 ping` doit afficher « Agent OK ».
2. Le clavier de la console doit être en AZERTY.
3. Le tunnel MULLVAD doit être actif (`VPN` → `WireGuard` → *Status*), et la VM Kali doit sortir par le VPN.
4. Le tableau de bord doit afficher la nouvelle version et une durée de fonctionnement remise à zéro.
