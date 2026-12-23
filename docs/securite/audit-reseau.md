# Audit réseau de l'infrastructure depuis Kali

**Préparé le 01/10/2026** pour l'audit du 02/10/2026.
Kali (VM 110, `192.168.50.100`) sur le réseau LABO isolé — voir la doc *Labo Kali*.

Objectif : inventorier ce qui tourne sur le réseau, ce qui est exposé, et en tirer une liste
d'améliorations classées par priorité.

---

## 0. Avant de commencer (5 min)

- [ ] Kali démarrée, console Proxmox ouverte
- [ ] VPN actif : `curl -s https://am.i.mullvad.net/connected` → *You are connected*
- [ ] Personne n'utilise Jellyfin pendant l'audit
- [ ] Noter l'IP publique du domicile (depuis le PC, pas Kali) : https://ifconfig.me
  → dernière connue : `<IP_PUBLIQUE>`

### Périmètre

| Réseau | Contenu | Inclus |
|---|---|---|
| `192.168.1.0/24` | Bbox, Proxmox, pfSense WAN, Technitium (.156), Trilium (.201), WireGuard (.18), PC (.147), NAS | ✅ |
| `192.168.2.0/24` | LAN pfSense : Mediaserver (.153), Nginx/NPM… | ✅ |
| `192.168.50.0/24` | LABO (Kali seule) | ❌ |
| `10.0.0.0/24` | Clients WireGuard nomades | ❌ |
| IP publique | Vue depuis Internet | ✅ |

---

## 1. Ouvrir l'accès temporaire (pfSense)

Kali est bloquée vers tous les réseaux privés (règle RFC1918). On ouvre un passage le temps
de l'audit.

### 1.1 Alias des cibles

`Pare-feu` → `Alias` → onglet **IP** → **Ajouter**

| Champ | Valeur |
|---|---|
| Nom | `AUDIT_CIBLES` |
| Type | Réseau(x) |
| Entrées | `192.168.1.0/24` et `192.168.2.0/24` |

### 1.2 Règle temporaire

`Pare-feu` → `Règles` → **LABO** → **Ajouter** (flèche vers le haut)

| Champ | Valeur |
|---|---|
| Action | **Passer** |
| Protocole | Tout |
| Source | Hôte unique → `192.168.50.100` |
| Destination | Alias → `AUDIT_CIBLES` |
| Passerelle | **par défaut** (pas MULLVAD_GW) |
| Marque | **vide** — sinon le kill switch bloque |
| Description | `TEMP AUDIT — à désactiver` |

**Glisser la règle au-dessus de « Bloquer acces aux reseaux prives »** → Enregistrer →
**Appliquer les modifications**.

Ordre attendu :

```
1. DNS Mullvad via tunnel
2. Autoriser DNS vers pfSense
3. TEMP AUDIT — à désactiver        ← nouvelle
4. Bloquer acces aux reseaux prives
5. Sortie internet (MULLVAD_GW, tag NO_WAN_EGRESS)
```

### 1.3 Vérification dans Kali

```bash
ping -c2 192.168.2.1        # ✅ doit répondre maintenant
ping -c2 192.168.1.254      # ✅ Bbox
curl -s https://am.i.mullvad.net/connected   # ✅ internet toujours via Mullvad
```

> Les machines du réseau `192.168.1.x` verront les scans arriver depuis **pfSense
> (`192.168.1.88`)** à cause du NAT, pas depuis Kali. C'est normal.

---

## 2. Les scans

Tout se fait dans un dossier daté :

```bash
mkdir -p ~/audit-2026-10-02 && cd ~/audit-2026-10-02
```

> **Règle d'or : rester en `-T3`.** Plus agressif peut faire planter la Bbox ou ralentir le NAS.

### Étape 1 — Découverte des machines (~2 min)

```bash
sudo nmap -sn 192.168.1.0/24 192.168.2.0/24 -oA 01-decouverte
grep "Nmap scan report" 01-decouverte.nmap
```

→ Comparer avec l'inventaire connu. **Toute machine inconnue est le premier point à éclaircir.**

### Étape 2 — Ports et services (~15-30 min)

```bash
sudo nmap -sS -sV -sC --top-ports 1000 -T3 \
  192.168.1.0/24 192.168.2.0/24 -oA 02-services
```

### Étape 3 — Scan complet des machines clés (~10 min chacune)

```bash
sudo nmap -sS -sV -p- -T3 192.168.1.XX -oA 03-complet-proxmox
sudo nmap -sS -sV -p- -T3 192.168.2.1  -oA 03-complet-pfsense-lan
sudo nmap -sS -sV -p- -T3 192.168.2.153 -oA 03-complet-mediaserver
sudo nmap -sS -sV -p- -T3 <IP NAS>      -oA 03-complet-nas
sudo nmap -sS -sV -p- -T3 <IP NPM>      -oA 03-complet-npm
```

### Étape 4 — UDP sur les services réseau (~5 min)

```bash
sudo nmap -sU --top-ports 50 -T3 192.168.1.254 192.168.1.156 192.168.2.1 <IP NAS> -oA 04-udp
```

(DNS, DHCP, SNMP, NTP, UPnP…)

### Étape 5 — Chiffrement des interfaces web

```bash
testssl --quiet --color 0 <IP NPM>:443 > 05-tls-npm.txt
testssl --quiet --color 0 192.168.1.XX:8006 > 05-tls-proxmox.txt
testssl --quiet --color 0 192.168.2.1:443 > 05-tls-pfsense.txt
```

### Étape 6 — Vue depuis Internet ⭐ la plus importante

Kali sort par Mullvad : elle voit l'IP publique **exactement comme un inconnu sur Internet**.

```bash
sudo nmap -sS -sV -Pn --top-ports 1000 -T3 <IP_PUBLIQUE> -oA 06-vue-internet
```

> Le port UDP <PORT_WG> (WireGuard) n'apparaîtra pas : WireGuard ne répond jamais à un scan,
> c'est voulu. Tout port TCP ouvert ici est **exposé au monde entier**.

---

## 3. Interdits

- ❌ Pas de `--script vuln`, Metasploit, hydra, brute force sur la **Bbox** ou le **NAS**
  (fragiles, risque de blocage de compte ou de plantage)
- ❌ Pas de scan du réseau `10.0.0.0/24` (VPN nomade)
- ❌ Pas de `-T4` / `-T5`

---

## 4. Refermer l'accès (obligatoire)

`Pare-feu` → `Règles` → **LABO** → icône ⊘ sur **TEMP AUDIT** → **Appliquer**

On la **désactive** (sans la supprimer) pour le prochain audit.

Vérification dans Kali :

```bash
ping -c2 -W2 192.168.2.1     # ❌ doit de nouveau ÉCHOUER
```

---

## 5. Récupérer les résultats

```bash
cd ~ && tar czf audit-2026-10-02.tgz audit-2026-10-02/
ls ~/audit-2026-10-02/*.nmap
```

Les fichiers à analyser : `01-decouverte.nmap`, `02-services.nmap`, `03-complet-*.nmap`,
`04-udp.nmap`, `05-tls-*.txt`, `06-vue-internet.nmap`.

Pour les sortir de Kali (isolée) : copier le contenu affiché par `cat` depuis la console, ou
via le Proxmox :

```bash
# sur pve
qm guest exec 110 -- cat /home/utilisateur/audit-2026-10-02/02-services.nmap
```

---

## 6. Grille d'analyse (pour le rapport)

| Constat | Gravité |
|---|---|
| Port TCP ouvert sur l'IP publique (hors service voulu) | 🔴 Critique |
| Interface d'admin (Proxmox 8006, pfSense, NAS, Bbox) joignable sans restriction | 🔴 Haute |
| Service en clair : Telnet, FTP, HTTP d'admin, SMBv1 | 🔴 Haute |
| Machine inconnue sur le réseau | 🟠 Haute |
| SNMP v1/v2 avec communauté `public` | 🟠 Moyenne |
| Versions logicielles obsolètes | 🟠 Moyenne |
| TLS 1.0/1.1, certificats auto-signés | 🟡 Faible |
| UPnP actif sur la Bbox | 🟡 Moyenne |
| Services inutiles qui écoutent | 🟡 Faible |

---

## Checklist du jour

- [ ] VPN Kali OK
- [ ] Alias `AUDIT_CIBLES` créé
- [ ] Règle `TEMP AUDIT` au-dessus du blocage RFC1918, appliquée
- [ ] Étapes 1 à 6 terminées, fichiers dans `~/audit-2026-10-02/`
- [ ] **Règle `TEMP AUDIT` désactivée**, ping LAN de nouveau en échec
- [ ] Résultats envoyés pour analyse et rédaction du rapport
