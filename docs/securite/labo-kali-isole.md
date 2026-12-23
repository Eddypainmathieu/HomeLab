# Labo Kali — Réseau isolé + VPN Mullvad permanent

**Réalisé le 14/08/2026.** Serveur `pve` — Proxmox VE 9.2.4 — pfSense 2.8.1-RELEASE.
**Mis à jour le 01/10/2026** : réinitialisation du mot de passe Kali (§9), **fuite du kill switch
corrigée par un blocage par tag (§5)**, changement de serveur Mullvad → `fr-par-wg-001` (§7).

VM Kali Linux dans un réseau cloisonné, dont tout le trafic sort obligatoirement par un
tunnel WireGuard Mullvad, avec kill switch. Kali ne voit ni le LAN, ni le NAS, ni
l'hyperviseur.

Chaque étape est donnée en **interface graphique** puis en **ligne de commande** quand
l'équivalent existe.

---

## 1. Architecture

```
Bbox (192.168.1.254)
   │
   └─ vmbr0 ── pfSense WAN   192.168.1.88
               pfSense LAN   192.168.2.1   ── vmbr1 ── Mediaserver, Nginx, Trilium…
               pfSense LABO  192.168.50.1  ── vmbr2 ── Kali (VM 110)
                  │
                  └─ tun_wg0 / MULLVAD  <IP_TUNNEL>
                        └─ MULLVAD_GW (10.64.0.1)
                              └─ Internet, sous IP Mullvad
```

### Plan d'adressage

| Réseau | Sous-réseau | Passerelle | Bridge | Usage |
|---|---|---|---|---|
| WAN | 192.168.1.0/24 | 192.168.1.254 | vmbr0 | Sortie internet |
| LAN | 192.168.2.0/24 | 192.168.2.1 | vmbr1 | Services de production |
| **LABO** | **192.168.50.0/24** | **192.168.50.1** | **vmbr2** | **Kali, isolé + VPN** |
| Tunnel | <IP_TUNNEL>/32 | 10.64.0.1 | tun_wg0 | WireGuard Mullvad |

### Principe de sécurité

Trois barrières indépendantes :

1. **`vmbr2` n'a aucun port physique et aucune IP sur l'hôte.** Le réseau ne peut pas
   sortir du serveur autrement que par pfSense, et l'hyperviseur est injoignable depuis
   Kali — même si la VM est compromise.
2. **Une règle de blocage vers l'alias `RFC1918`** interdit tout accès aux réseaux privés :
   LAN, réseau Bbox, NAS, clients du VPN nomade, et pfSense lui-même.
3. **La règle de sortie internet est liée à la passerelle `MULLVAD_GW`.** Sans route de
   repli, un tunnel tombé = trafic jeté, pas de fuite.

---

## 2. Côté Proxmox

### 2.1 Créer le bridge isolé `vmbr2`

**Interface graphique** — `pve` → `System` → **Network** → **Create** → **Linux Bridge**

| Champ | Valeur |
|---|---|
| Name | `vmbr2` |
| IPv4/CIDR | *(vide)* |
| Gateway | *(vide)* |
| Bridge ports | *(vide)* |
| Autostart | ✅ |

Puis **Apply Configuration**.

**Ligne de commande** — ajouter dans `/etc/network/interfaces` :

```
auto vmbr2
iface vmbr2 inet manual
        bridge-ports none
        bridge-stp off
        bridge-fd 0
```

```bash
ifreload -a
ip -br link show vmbr2
```

> Les deux champs vides sont le cœur de l'isolation : pas de carte physique (le réseau ne
> sort pas du serveur) et pas d'IP sur l'hôte (Proxmox est invisible depuis ce segment).

### 2.2 Ajouter une interface à pfSense

**Interface graphique** — `VM 100` → **Hardware** → **Add** → **Network Device** :
Bridge `vmbr2`, Model `VirtIO`, Firewall décoché.

**Ligne de commande** :

```bash
qm set 100 -net2 virtio,bridge=vmbr2
qm config 100 | grep -E '^net'
```

> **Redémarrage complet de pfSense obligatoire** (Shutdown puis Start). FreeBSD ne détecte
> pas une carte VirtIO ajoutée à chaud. Coupure internet de 1 à 2 minutes.

### 2.3 Créer la VM Kali

**Interface graphique** — **Create VM**, onglet par onglet :

| Onglet | Champ | Valeur |
|---|---|---|
| General | VM ID / Name | `110` / `kali-labo` |
| General | Start at boot | ❌ |
| OS | ISO | `kali-linux-2026.2-installer-amd64.iso` |
| OS | Type / Version | `Linux` / `6.x - 2.6 Kernel` |
| System | Machine / BIOS | `q35` / `OVMF (UEFI)` |
| System | **Pre-Enroll keys** | ❌ **décoché** |
| System | SCSI Controller | `VirtIO SCSI single` |
| System | Qemu Agent | ✅ |
| Disks | Bus / Storage / Size | `SCSI` / `vms-storage` / `60` Go |
| Disks | Discard / IO thread | ✅ / ✅ |
| CPU | Sockets / Cores / Type | `1` / `2` / `host` |
| Memory | Max / Min / Ballooning | `4096` / `2048` / ✅ |
| Network | Bridge / Model | **`vmbr2`** / `VirtIO` |

**Ligne de commande** :

```bash
qm create 110 --name kali-labo --machine q35 --bios ovmf \
  --cpu host --sockets 1 --cores 2 \
  --memory 4096 --balloon 2048 \
  --scsihw virtio-scsi-single \
  --efidisk0 vms-storage:1,efitype=4m,pre-enrolled-keys=0 \
  --scsi0 vms-storage:60,discard=on,iothread=1 \
  --net0 virtio,bridge=vmbr2 \
  --ide2 StockageUSB-4To:iso/kali-linux-2026.2-installer-amd64.iso,media=cdrom \
  --boot order='scsi0;ide2' --agent 1 --ostype l26

qm start 110
```

> **`pre-enrolled-keys=0` est indispensable.** Avec les clés Microsoft pré-installées, le
> Secure Boot empêche l'installeur Kali de démarrer.

### 2.4 Installation de Kali

| Écran | Choix |
|---|---|
| Langue / Pays / Clavier | Français / France / Français |
| Nom de machine | `kali-labo` |
| Domaine | `labo.hrux.lan` |
| Réseau | **DHCP automatique** — doit obtenir une adresse en `192.168.50.1xx` |
| Utilisateur | `utilisateur` (compte non-root, `sudo`) |
| Partitionnement | Assisté, disque entier, une seule partition, sans chiffrement |
| **Logiciels** | Desktop environment + **Xfce** + **`kali-linux-large`** |
| GRUB | Oui, sur `/dev/sda` |

> **L'écran réseau est le point de contrôle.** Si le DHCP fonctionne, le bridge,
> l'interface LABO et le serveur DHCP sont corrects. En cas d'échec, inutile de continuer.

Après installation, dans Kali :

```bash
sudo apt update
sudo apt install -y qemu-guest-agent
sudo systemctl enable --now qemu-guest-agent
```

> L'agent QEMU n'est pas qu'un confort : c'est lui qui permet de réinitialiser le mot de
> passe depuis Proxmox (§9).

### Choix du métapaquet

Tailles officielles (XFCE) : `kali-linux-core` 3,7 Go · `kali-linux-default` 13 Go ·
**`kali-linux-large` 20 Go** · `kali-linux-everything` 34 Go.

Le métapaquet n'influe que sur le **disque**, pas sur la RAM — un outil installé mais non
lancé ne consomme rien. `large` couvre la quasi-totalité des usages ; le reste s'ajoute à
la demande :

```bash
apt install kali-tools-web kali-tools-wireless kali-tools-passwords \
            kali-tools-forensics kali-tools-reverse-engineering
```

---

## 3. Côté pfSense — le réseau LABO

### 3.1 Assigner l'interface

`Interfaces` → **Assignments** → sélectionner `vtnet2` → **Add** → cliquer sur `OPT1` :

| Champ | Valeur |
|---|---|
| Enable | ✅ |
| Description | `LABO` |
| IPv4 Configuration Type | `Static IPv4` |
| IPv6 Configuration Type | `None` |
| IPv4 Address | `192.168.50.1` / `24` |
| **IPv4 Upstream gateway** | **`None`** |

> **Upstream gateway sur `None`** : une passerelle amont ne se définit que sur une
> interface WAN. Ici pfSense *est* la passerelle du segment.

### 3.2 Serveur DHCP

`Services` → **DHCP Server** → onglet `LABO`

| Champ | Valeur |
|---|---|
| Enable | ✅ |
| Address Pool Range | `192.168.50.100` → `192.168.50.150` |
| **DNS Servers** | **`10.64.0.1`** *(résolveur Mullvad — voir §5)* |
| Gateway | *(vide — pfSense annonce automatiquement 192.168.50.1)* |
| Domain name | `labo.hrux.lan` |

> Ne jamais remplir le champ **Gateway** avec autre chose : vide, pfSense annonce
> l'adresse de l'interface. C'est l'erreur classique qui casse le routage.

### 3.3 Alias des réseaux privés

`Firewall` → **Aliases** → onglet **IP** → **Add**

| Champ | Valeur |
|---|---|
| Name | `RFC1918` |
| Type | `Network(s)` |
| Entrées | `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` |

Un seul alias couvre tous les réseaux privés — et couvrira automatiquement tout réseau
ajouté plus tard.

---

## 4. Côté pfSense — le tunnel Mullvad

### 4.1 Générer la configuration

Sur **https://mullvad.net/fr/account/wireguard-config** : plateforme `Linux`,
**Générer une clé**, choisir un serveur, télécharger le `.conf`.

⚠️ Ne pas activer les options de blocage de contenu : sur une machine d'audit, il faut
voir le trafic réel.

Le fichier contient les cinq valeurs nécessaires :

```ini
[Interface]
PrivateKey = <clé privée>          → Tunnel : Interface Keys
Address    = <IP_TUNNEL>/32       → Tunnel : Interface Addresses
DNS        = 10.64.0.1             → DHCP LABO : DNS Servers

[Peer]
PublicKey  = <clé du serveur>      → Peer : Public Key
Endpoint   = <IP_SERVEUR_VPN>:51820   → Peer : Endpoint (port <PORT_WG>, voir §7)
```

### 4.2 Installer et activer le paquet

`System` → **Package Manager** → **Available Packages** → `WireGuard` → **Install**

Puis `VPN` → `WireGuard` → onglet **Settings** :

| Champ | Valeur |
|---|---|
| **Enable WireGuard** | ✅ |
| Interface Group Membership | `All Tunnels` |

> Le paquet s'installe **désactivé**. Sans cette case, l'onglet Status affiche
> *« The WireGuard service is not running »* et aucun tunnel ne peut être créé.

### 4.3 Créer le tunnel

`VPN` → `WireGuard` → **Tunnels** → **Add Tunnel**

| Champ | Valeur |
|---|---|
| Enable | ✅ |
| Description | `Mullvad-Labo` |
| Listen Port | *(vide → 51820 par défaut)* |
| Interface Keys — Private Key | la `PrivateKey` du `.conf` |
| Interface Addresses | `<IP_TUNNEL>` / `32` |

**Contrôle** : la clé publique dérivée affichée par pfSense doit être **identique** à celle
de l'appareil créé sur la page *Mes appareils* de Mullvad. Si elle diffère, la clé privée
a été mal recopiée.

### 4.4 Créer le peer

Onglet **Peers** → **Add Peer**

| Champ | Valeur |
|---|---|
| Enable | ✅ |
| Tunnel | `tun_wg0 (Mullvad-Labo)` |
| Dynamic Endpoint | ❌ |
| Endpoint / Port | `<IP_SERVEUR_VPN>` / `<PORT_WG>` *(fr-par-wg-001)* |
| **Pre-shared Key** | **VIDE — impératif** |
| Public Key | la `PublicKey` du bloc `[Peer]` |
| Allowed IPs | `0.0.0.0/0` |
| Keep Alive | `25` |

> ⚠️ **Ne jamais générer de clé pré-partagée.** Mullvad n'en utilise pas. Voir §7 — c'est
> le piège qui a coûté le plus de temps.

> **`Allowed IPs = 0.0.0.0/0`** ne crée pas de route par défaut sur pfSense. C'est le
> pare-feu qui décide *qui* emprunte le tunnel — d'où la possibilité de n'y router que Kali.

### 4.5 Règle WAN pour le trafic de retour

**Indispensable.** L'implémentation WireGuard de pfSense n'ouvre pas d'état de connexion
pour ses paquets sortants : les réponses sont vues comme du trafic entrant non sollicité et
tombent sur la règle *Default deny*.

`Firewall` → `Rules` → **WAN** → **Add** (en premier)

| Champ | Valeur |
|---|---|
| Action | `Pass` |
| Protocol | `UDP` |
| Source | `Single host or alias` → `<IP_SERVEUR_VPN>` |
| Destination | `WAN address` |
| Destination Port Range | `51820` → `51820` |
| Description | `Retour WireGuard Mullvad` |

> Le port de destination est le **Listen Port local** (51820), pas le port du serveur
> Mullvad (<PORT_WG>). Restreindre la source à l'IP du serveur évite d'exposer le port.

### 4.6 Assigner l'interface du tunnel

`Interfaces` → **Assignments** → `tun_wg0` → **Add** → `OPT2` :

| Champ | Valeur |
|---|---|
| Enable | ✅ |
| Description | `MULLVAD` |
| IPv4 Configuration Type | `Static IPv4` |
| IPv6 Configuration Type | `None` |
| MTU | `1420` |
| IPv4 Address | `<IP_TUNNEL>` / `32` |

### 4.7 Créer la passerelle

`System` → `Routing` → **Gateways** → **Add**

| Champ | Valeur |
|---|---|
| Interface | `MULLVAD` |
| Address Family | `IPv4` |
| Name | `MULLVAD_GW` |
| Gateway | `10.64.0.1` |
| **Default gateway** | ❌ **décoché** |
| *Display Advanced* → **Use non-local gateway** | ✅ |
| *Display Advanced* → Monitor IP | `10.64.0.1` |

> **`Default gateway` décoché** : coché, *tout* le réseau (LAN, Mediaserver, Nginx)
> basculerait dans le tunnel.
>
> **`Use non-local gateway` coché** : `10.64.0.1` n'appartient pas au `/32` de l'interface,
> pfSense refuse la configuration sans cette option.

Vérification : `Status` → **Gateways** → `MULLVAD_GW` doit être **Online**.

### 4.8 NAT sortant

`Firewall` → `NAT` → **Outbound** → mode **Hybrid Outbound NAT** → **Save**

> Mode **Hybrid** et non *Manual* : il conserve toutes les règles automatiques existantes.

**Add** :

| Champ | Valeur |
|---|---|
| Interface | `MULLVAD` |
| Address Family | `IPv4` |
| Protocol | `Any` |
| Source | `Network or Alias` → `192.168.50.0/24` |
| Destination | `Any` |
| **Translation — Address** | **`MULLVAD address`** *(= Interface Address)* |
| Port or Range | *(vide)* |
| Description | `NAT LABO vers Mullvad` |

> Sans cette règle, les paquets entreraient dans le tunnel avec leur adresse source
> `192.168.50.x`, que Mullvad ne sait pas router.

---

## 5. Les règles LABO — l'ordre fait tout

pfSense lit les règles de haut en bas et **s'arrête à la première correspondance**.

`Firewall` → `Rules` → onglet **LABO**

| # | Action | Proto | Source | Destination | Port | Gateway | Tag | Description |
|---|---|---|---|---|---|---|---|---|
| 1 | Pass | TCP/UDP | LABO net | `10.64.0.1` | 53 | * | | DNS Mullvad via tunnel |
| 2 | Pass | TCP/UDP | LABO net | LABO address | 53 | * | | DNS vers pfSense |
| 3 | **Block** | any | LABO net | **RFC1918** | * | * | | Blocage réseaux privés *(log activé)* |
| 4 | Pass | any | LABO net | any | * | **MULLVAD_GW** | **`NO_WAN_EGRESS`** | Sortie internet via VPN |

> La règle 1 n'a pas besoin de passerelle : pfSense crée automatiquement une route statique
> vers l'IP de supervision `10.64.0.1` par `tun_wg0`.

### Déroulé des décisions

```
Kali → 10.64.0.1:53      →  règle 1 : PASS  ✅  DNS dans le tunnel
Kali → 192.168.2.15      →  règle 2 : BLOCK ❌  Mediaserver
Kali → 192.168.50.1:443  →  règle 2 : BLOCK ❌  interface pfSense
Kali → 8.8.8.8           →  règle 3 : PASS  ✅  via MULLVAD_GW uniquement
```

### Trois points essentiels

**La règle DNS doit précéder le blocage.** `10.64.0.1` appartient à `10.0.0.0/8`, donc à
l'alias `RFC1918`. Placée après, le DNS serait bloqué et Kali n'aurait plus aucune
résolution.

**Le blocage doit viser `RFC1918`, pas `any`.** Une règle *Block* avec destination `any`
placée avant une règle *Pass* rend cette dernière inutile — erreur la plus fréquente et la
plus difficile à diagnostiquer, parce que la liste semble correcte.

**La passerelle seule ne suffit PAS comme kill switch.** ⚠️ Constaté le 01/10/2026 : quand
`MULLVAD_GW` passe *Offline*, pfSense recrée la règle **sans** son `route-to` (la macro
`$GWMULLVAD_GW` devient vide) et le trafic de Kali sort **en clair par la Bbox** avec l'IP
publique du domicile. L'option *Ne pas créer de règles quand la passerelle ne fonctionne pas*
était activée et n'a pas empêché la fuite.

### Kill switch par tag (solution retenue)

Le trafic de Kali est marqué ; tout paquet marqué qui tente de sortir par le WAN est bloqué,
quel que soit l'état de la passerelle.

1. Règle 4 LABO → *Options avancées* → **Marque** (*Tag*) = `NO_WAN_EGRESS`
2. `Pare-feu` → `Règles` → **Flottant(e)** → Ajouter :

| Champ | Valeur |
|---|---|
| Action | **Bloquer** |
| Rapide (*Quick*) | ✅ |
| Interface | **WAN** |
| Direction | **out** |
| Famille / Protocole | IPv4 / Tout |
| Source / Destination | any / any |
| Journaliser | ✅ |
| Description | `Kill switch LABO` |
| *Options avancées* → **Marqué** (*Tagged*) | `NO_WAN_EGRESS` |

> ⚠️ En français, **Marque** (= *Tag*, à poser) et **Marqué** (= *Tagged*, à tester) ne diffèrent
> que d'une lettre. Marque → règle LABO ; Marqué → règle flottante.

Vérification (`Diagnostics` → `Invite de commande`) :

```
grep -n "NO_WAN_EGRESS" /tmp/rules.debug
# block out log quick on { vtnet0 } ... tagged "NO_WAN_EGRESS" ... "Kill switch LABO"
# pass in quick on $LABO $GWMULLVAD_GW ... tag "NO_WAN_EGRESS" ...
```

En complément (défense en profondeur), `Système` → `Avancé` → **Divers** → *Supervision de
passerelle* :
- **Ne pas créer de règles quand la passerelle ne fonctionne pas** : ✅
- **Etat stoppé sur échec de la passerelle** : *Kill states for all gateways which are down*

### Fuite DNS

Par défaut, pfSense résout via son interface WAN. Même avec tout le trafic de Kali dans le
tunnel, **les requêtes DNS sortiraient en clair par la Bbox** — le fournisseur d'accès
verrait tous les domaines interrogés.

La solution retenue : le DHCP de LABO distribue directement `10.64.0.1`, le résolveur
Mullvad joignable uniquement dans le tunnel, et la règle 1 l'autorise via `MULLVAD_GW`.
Le trafic DNS emprunte donc le même chemin chiffré que le reste.

---

## 6. Tests de validation

### Isolation (avant le VPN)

```bash
ip a                        # adresse en 192.168.50.1xx
ip r                        # passerelle par défaut 192.168.50.1
ping -c2 192.168.2.1        # ❌ doit ÉCHOUER — LAN
ping -c2 192.168.1.254      # ❌ doit ÉCHOUER — Bbox
ping -c2 192.168.50.1       # ❌ doit ÉCHOUER — pfSense (routage ≠ accès)
ping -c2 1.1.1.1            # ✅ doit RÉUSSIR
sudo nmap -sn 192.168.2.0/24    # ❌ ne doit rien trouver
```

Vérifier ensuite `Status` → `System Logs` → **Firewall** : les paquets bloqués y
apparaissent, preuve visuelle que l'isolation fonctionne.

### VPN

```bash
sudo systemctl restart NetworkManager         # Kali n'a pas dhclient
cat /etc/resolv.conf                          # 10.64.0.1
curl -s https://am.i.mullvad.net/connected    # "You are connected to Mullvad (server fr-par-wg-001)"
curl -s ifconfig.me                           # IP Mullvad — obtenu le 01/10 : <IP_SERVEUR_VPN>
```

> Si l'IP affichée est celle du domicile (`<IP_PUBLIQUE>`) : **fuite**, voir §5 kill switch.

### Kill switch

⚠️ Désactiver le tunnel **ne simule pas** une vraie panne : l'interface disparaît et le
comportement diffère d'un serveur Mullvad qui ne répond plus. Test réaliste :

1. pfSense → `VPN` → `WireGuard` → `Peers` → remplacer l'Endpoint par une IP muette
   (ex. `192.0.2.1`) → Apply
2. Attendre que `MULLVAD_GW` passe **Offline** (`État` → `Passerelles`, ~30 s)
3. `Diagnostics` → `États` → **Réinitialiser les états**
4. Kali → `curl -s --max-time 10 ifconfig.me` → **aucune réponse**
5. `État` → `Journaux système` → `Pare-feu` → blocages « Kill switch LABO »
6. Remettre l'Endpoint `<IP_SERVEUR_VPN>` → Apply

### Diagnostic en cas de problème

```
# pfSense — Diagnostics → Command Prompt
wg show all              # handshake, transfer, présence d'une PSK

# pfSense — Diagnostics → Packet Capture
Interface WAN, Protocol UDP, Host = <IP endpoint Mullvad>
```

Lecture d'une capture WireGuard :

| Taille | Signification |
|---|---|
| 148 octets | *handshake initiation* (sortant) |
| 92 octets | *handshake response* (entrant) |
| 32 octets | keepalive |

---

## 7. Problèmes rencontrés et solutions

### 01/10/2026 — Tunnel muet et fuite par la Bbox

**Symptômes** : `apt update` en échec (« Erreur temporaire de résolution »), ping `1.1.1.1` OK,
DNS `10.64.0.1` en timeout, `am.i.mullvad.net` → *not connected*, IP du domicile visible.

**Diagnostic** :
- `État` → `Passerelles` : `MULLVAD_GW` **Offline (packet loss)**
- `wg show all` : **aucune ligne `latest handshake`**, `0 B received`
- Capture WAN : uniquement des paquets **sortants de 148 octets**, aucune réponse
- Compte Mullvad actif, mais l'appareil pfSense (« appareil précédent ») a fini par être supprimé

**Causes** : clé pfSense plus reconnue par Mullvad (Mullvad ignore silencieusement une clé
inconnue) + kill switch inopérant (voir §5).

**Corrections** :
1. Kill switch par tag `NO_WAN_EGRESS` + règle flottante (§5)
2. Nouvelle config Mullvad générée : nouvelle clé privée dans le tunnel, serveur
   **fr-par-wg-001** (`<IP_SERVEUR_VPN>`, clé `<CLE_PUBLIQUE_SERVEUR>`),
   port <PORT_WG>, règle WAN de retour mise à jour
3. Si l'`Address` du nouveau `.conf` diffère : la reporter dans le tunnel **et** dans
   `Interfaces` → `MULLVAD`

> **À retenir** : un DNS Mullvad qui ne répond pas alors qu'internet fonctionne = tunnel mort
> et trafic qui fuit. Ne jamais tester le DNS Mullvad avec `ping` (ICMP bloqué par la règle
> RFC1918) : utiliser `dig @10.64.0.1 kali.org`.

### La clé pré-partagée fantôme

**Symptôme** : la capture montre un échange parfait (148 sortant / 92 entrant, toutes les
5 s), le serveur répond — et pourtant `wg show` affiche `latest handshake: never` et
`0 B received`. Aucune ligne dans les logs du pare-feu.

**Cause** : pfSense avait généré une **clé pré-partagée** sur le peer. Mullvad n'en utilise
pas. La PSK n'intervient qu'au traitement de la *réponse* : le serveur valide la demande et
répond normalement, puis pfSense tente de valider cette réponse en y intégrant la PSK. Les
calculs divergent, la vérification échoue, le paquet est **silencieusement jeté** — après
le pare-feu, donc sans aucune trace.

**Solution** : vider entièrement le champ **Pre-shared Key** du peer.

**À retenir** : `wg show all` révèle la ligne `preshared key: (hidden)`. C'est le seul
endroit où le problème est visible.

### Les réponses arrivent mais WireGuard ne les voit pas

**Cause** : pas de règle WAN autorisant le retour (§4.5).
**Repérage** : capture montrant les paquets entrants, mais règle WAN à `0/0 B`.

### Port bloqué par la Bbox

Le port UDP 51820 sortant ne passe pas sur cette Bbox. Mullvad accepte WireGuard
sur une large plage de ports : le **<PORT_WG>** fonctionne.

**Repérage** : capture ne montrant que des paquets sortants, aucun retour.

> Ce port <PORT_WG> est aussi celui du serveur WireGuard personnel hébergé sur Proxmox
> (`192.168.1.18`, redirigé depuis la Bbox). **Il n'y a pas de conflit** : la redirection
> concerne le trafic *entrant* vers le port <PORT_WG> de la Bbox, alors que pfSense *initie*
> une connexion sortante dont les réponses reviennent sur un port source dynamique.

### Interface non détectée par pfSense

FreeBSD ne prend pas en charge l'ajout à chaud d'une carte VirtIO. Un **redémarrage complet**
de la VM pfSense est nécessaire pour voir apparaître `vtnetX`.

---

## 8. Effet de bord — accès à la Bbox

Après mise en service du serveur DNS Technitium (CT 106), l'interface de la Bbox devenait
inaccessible : `mabox.exemple` était auparavant résolu par la Bbox elle-même vers
`192.168.1.254`, et partait désormais vers les résolveurs publics de.

**Contournement** : accéder à `http://192.168.1.254`.

**Correction (Technitium)** : `Zones` → **Add Zone** → `mabox.exemple`, type
`Primary Zone` → **Add Record** : Name `@`, Type `A`, IPv4 `192.168.1.254`.
Puis `ipconfig /flushdns` sur le poste.

> ⚠️ **Ne pas créer de zone `exemple-fai.fr`** : pfSense deviendrait autoritaire pour tout le
> domaine de et leurs autres services cesseraient de se résoudre. La zone doit
> porter le nom complet et rien de plus. C'est la technique du *split-horizon DNS*.

---

## 9. Exploitation

### Ressources

| Poste | Valeur |
|---|---|
| RAM allouée à Kali | 4 Go max / 2 Go min (ballooning actif) |
| RAM disponible, Kali allumé | ~5,7 Gi sur 15 Gi |
| Disque | ~22 Go réellement occupés sur 60 Go déclarés (`vms-storage`, NVMe) |

Kali n'est **pas** en démarrage automatique : une VM d'audit ne tourne que lorsqu'on en a
besoin. Surveiller `free -h` après démarrage — sous 1,5 Gi d'`available`, éteindre Kali.

### Sauvegardes

Kali est **exclu de la sauvegarde quotidienne vers le NAS** (`Selection mode` →
*Exclude selected VMs* → `110`), et conservé dans la sauvegarde hebdomadaire vers
`StockageUSB-4To`. Une VM de labo change peu et se réinstalle ; une copie hebdomadaire
suffit.

### Mot de passe Kali perdu — réinitialisation

**Vécu le 01/10/2026.** Inutile de réinstaller : la configuration pfSense (LABO, Mullvad,
kill switch) est indépendante de la VM, et le mot de passe se réinitialise en une minute.

**Méthode 1 — QEMU Guest Agent (la plus rapide).** La VM doit être démarrée (écran de
connexion suffisant). Dans le shell de `pve` :

```bash
qm agent 110 ping                  # aucune sortie = l'agent répond
qm guest exec 110 -- ls /home      # → "utilisateur"
qm guest passwd 110 utilisateur           # saisir deux fois le nouveau mot de passe
```

> Message `passwords do not match` : les deux saisies diffèrent (fréquent, la saisie est
> masquée). Relancer la commande.

Variante sans saisie masquée :

```bash
qm guest exec 110 -- bash -c "echo 'utilisateur:NouveauMdp' | chpasswd"   # exitcode 0 = OK
history -c                                                          # effacer le mdp de l'historique
```

**Méthode 2 — GRUB (si l'agent ne répond pas).** Console de la VM 110 → redémarrer →
menu GRUB → **`e`** → sur la ligne `linux`, remplacer `ro quiet splash` par
`rw init=/bin/bash` → **Ctrl+X**. Puis :

```bash
passwd utilisateur
sync
exec /sbin/init
```

> Dans la console noVNC, le clavier peut passer en QWERTY : `=` → touche `-`,
> `/` → touche `!`, `<` → touche `;`.

**Après coup** : enregistrer le mot de passe dans un gestionnaire (Bitwarden, KeePass…).

### Ne pas confondre avec le VPN personnel

L'hôte Proxmox héberge un **serveur** WireGuard distinct (`wg0`, `10.0.0.1/24`, port <PORT_WG>,
fichiers dans `/etc/wireguard/` : `wg0.conf`, `server_*.key`, `phone.conf`, `pc_*.key`)
qui sert aux accès nomades depuis l'extérieur. Rien à voir avec Mullvad — ne pas y toucher.

Le réseau `10.0.0.0/24` de ce VPN est couvert par l'alias `RFC1918` : Kali ne peut donc
pas atteindre les clients nomades.

---

## 10. Checklist de remise en service

- [ ] `vmbr2` présent et actif (`ip -br link show vmbr2`)
- [ ] Interface `LABO` en 192.168.50.1/24, DHCP actif, DNS distribué = `10.64.0.1`
- [ ] Alias `RFC1918` contenant les trois plages
- [ ] Règles LABO dans l'ordre : DNS Mullvad → DNS pfSense → Block RFC1918 → Pass via MULLVAD_GW (tag `NO_WAN_EGRESS`)
- [ ] Règle flottante « Kill switch LABO » : Block out WAN, Tagged `NO_WAN_EGRESS`
- [ ] Règle WAN de retour WireGuard présente
- [ ] Tunnel `tun_wg0` : handshake récent, **aucune** clé pré-partagée
- [ ] `MULLVAD_GW` **Online** dans `Status` → Gateways
- [ ] NAT sortant : `192.168.50.0/24` → `MULLVAD address` sur interface MULLVAD
- [ ] Test `curl https://am.i.mullvad.net/connected` depuis Kali → connecté
- [ ] Test kill switch réaliste (§6) : passerelle Offline → aucune sortie internet
- [ ] Appareil pfSense toujours présent dans *Mes appareils* sur mullvad.net
