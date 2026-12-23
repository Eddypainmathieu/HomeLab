# Analyser les résultats de l'audit réseau sur Kali

**Rédigé le 02/10/2026.** Suite de la procédure *Audit réseau de l'infrastructure depuis Kali*.
Résultats dans `~/Audit/audit-2026-10-02/` sur Kali (VM 110).

But : passer d'une liste de ports à une **liste d'actions classées par priorité**.

> L'analyse se fait hors ligne, sur les fichiers. La règle pfSense `TEMP AUDIT` doit être
> **désactivée** avant de commencer.

---

## 1. Comprendre les fichiers

Chaque scan a produit trois fichiers (option `-oA`) :

| Extension | Contenu | Sert à |
|---|---|---|
| `.nmap` | Sortie texte, comme à l'écran | Lire |
| `.gnmap` | Une ligne par machine | Filtrer avec `grep` |
| `.xml` | Format structuré | Rapport HTML, Zenmap, searchsploit |

| Fichier | Question à laquelle il répond |
|---|---|
| `01-decouverte` | Quelles machines sont allumées ? |
| `02-services` | Quels services tournent sur chacune ? |
| `03-complet-*` | Y a-t-il des ports cachés sur les machines clés ? |
| `04-UDP` | DNS, SNMP, NTP, UPnP exposés ? |
| `05-tls-*` | Le chiffrement HTTPS est-il correct ? |
| `06-vue-internet` | Que voit un inconnu depuis Internet ? |

### Lire une ligne nmap

```
PORT     STATE    SERVICE  VERSION
22/tcp   open     ssh      OpenSSH 9.2p1 Debian
443/tcp  filtered https
8080/tcp closed   http-proxy
```

| État | Signification |
|---|---|
| `open` | Un service répond → **à analyser** |
| `closed` | La machine répond mais rien n'écoute → sans risque |
| `filtered` | Un pare-feu bloque → bon signe |

---

## 2. Préparation

```bash
cd ~/Audit/audit-2026-10-02
sudo apt install -y xsltproc zenmap
```

Générer un rapport HTML pour chaque scan :

```bash
for f in *.xml; do xsltproc "$f" -o "${f%.xml}.html"; done
ls *.html
```

Ouvrir dans le navigateur :

```bash
firefox 02-services.html &
```

---

## 3. Étape A — Inventaire (qui est sur le réseau ?)

```bash
grep "Nmap scan report" 01-decouverte.nmap
grep -c "Nmap scan report" 01-decouverte.nmap     # nombre de machines
```

Remplir le tableau :

| IP | Nom | Rôle | Connue ? |
|---|---|---|---|
| 192.168.1.254 | Bbox | Routeur FAI | ✅ |
| 192.168.1.18 | pve | Proxmox | ✅ |
| 192.168.1.88 | pfSense | Pare-feu (WAN) | ✅ |
| 192.168.1.147 | PC d’administration | Poste | ✅ |
| 192.168.1.156 | Technitium | DNS | ✅ |
| 192.168.1.201 | Trilium | Notes | ✅ |
| 192.168.2.153 | Mediaserver | Jellyfin | ✅ |
| … | | | |

**Toute IP sans nom = constat n°1.** Pour l'identifier : fabricant de la carte réseau
(`MAC Address` dans le `.nmap`), ports ouverts, liste des appareils dans l'interface de la Bbox.

> Les adresses MAC n'apparaissent que pour les machines du même segment. Depuis LABO, à
> travers pfSense, elles sont absentes : c'est normal.

---

## 4. Étape B — Services (qu'est-ce qui écoute ?)

### Vue d'ensemble

Tous les ports ouverts, par machine :

```bash
grep "Ports:" 02-services.gnmap | sed 's/Ports: /\n  /; s/, /\n  /g' | grep -E "Host:|open"
```

Classement des ports les plus fréquents :

```bash
grep -oE "[0-9]+/open/[a-z]+//[^/]*" 02-services.gnmap | sort | uniq -c | sort -rn
```

### Recherches ciblées

```bash
# Services en clair (pas de chiffrement)
grep -E "(21|23|80|110|143|8080)/open" 02-services.gnmap

# Interfaces d'administration
grep -E "(22|<PORT_SSH>|8006|81|5000|5001|9090|3000)/open" 02-services.gnmap

# Partages de fichiers
grep -E "(139|445|2049|111)/open" 02-services.gnmap

# Bases de données exposées
grep -E "(3306|5432|6379|27017|9200)/open" 02-services.gnmap
```

### Pour chaque port ouvert, trois questions

1. **Est-ce que j'utilise ce service ?** Non → le couper.
2. **Qui a besoin d'y accéder ?** Seulement moi → restreindre par pare-feu.
3. **Est-il chiffré et à jour ?** Non → corriger.

### Scans complets (`03-complet-*`)

Comparer avec le scan standard pour repérer les ports « cachés » :

```bash
grep "open" 03-complet-proxmox.nmap
grep "open" 03-complet-nas.nmap
```

Un port ouvert ici mais absent de `02-services` est un service sur un port inhabituel
(ex. SSH sur <PORT_SSH>) : vérifier qu'il est voulu.

---

## 5. Étape C — UDP

```bash
grep -E "open " 04-UDP.nmap        # "open" seul, pas "open|filtered"
```

| Port | Service | À vérifier |
|---|---|---|
| 53 | DNS | Normal sur Technitium/pfSense/Bbox uniquement |
| 161 | SNMP | Communauté `public` = fuite d'informations |
| 1900 | UPnP | Actif sur la Bbox = des appareils peuvent ouvrir des ports seuls |
| 123 | NTP | Normal |
| 5353 | mDNS | Normal en local |

> `open|filtered` en UDP signifie « pas de réponse » : nmap ne sait pas trancher. Seul `open`
> est une certitude.

---

## 6. Étape D — Chiffrement (testssl)

```bash
grep -iE "NOT ok|VULNERABLE|WARN" 05-tls-npm.txt
grep -iE "NOT ok|VULNERABLE|WARN" 05-tls-proxmox.txt
grep -E "TLS 1|SSLv" 05-tls-npm.txt
```

| Ligne | Attendu |
|---|---|
| SSLv2, SSLv3, TLS 1.0, TLS 1.1 | `not offered` |
| TLS 1.2, TLS 1.3 | `offered` |
| Vulnérabilités (Heartbleed, POODLE…) | `not vulnerable (OK)` |
| Certificat | Auto-signé en local = acceptable, à noter |

---

## 7. Étape E — Vue depuis Internet ⭐

```bash
grep "open" 06-vue-internet.nmap
```

**Chaque port ouvert ici est accessible au monde entier.** Pour chacun :

- Est-ce une redirection que j'ai créée dans la Bbox ? (WireGuard <PORT_WG> est en UDP et
  n'apparaît pas)
- Est-ce l'interface d'administration de la Bbox exposée à distance ? → la désactiver
- Aucun port TCP ouvert = résultat idéal

---

## 8. Étape F — Failles connues

```bash
searchsploit --nmap 02-services.xml 2>/dev/null | tee 07-searchsploit.txt
```

Compare chaque version détectée à la base Exploit-DB. **Lecture seule**, rien n'est lancé.

> Beaucoup de faux positifs : un résultat ne compte que si la **version exacte** correspond.
> Les distributions (Debian, Synology) corrigent les failles sans changer le numéro de version.

---

## 9. Explorer graphiquement avec Zenmap

```bash
zenmap &
```

*Scan* → *Open Scan* → choisir `02-services.xml` (répéter pour ajouter les autres).

| Onglet | Utilité |
|---|---|
| **Ports / Hosts** | Ports d'une machine sélectionnée |
| **Services** (à gauche) | Toutes les machines offrant un service donné |
| **Topology** | Carte du réseau |
| **Host Details** | Système détecté, état |

---

## 10. Classer les constats

| Constat | Gravité |
|---|---|
| Port TCP ouvert sur l'IP publique, non voulu | 🔴 Critique |
| Interface d'admin joignable sans restriction | 🔴 Haute |
| Service en clair : Telnet, FTP, HTTP d'admin, SMBv1 | 🔴 Haute |
| Base de données exposée sur le réseau | 🔴 Haute |
| Machine inconnue | 🟠 Haute |
| SNMP v1/v2 communauté `public` | 🟠 Moyenne |
| Version obsolète avec faille confirmée | 🟠 Moyenne |
| UPnP actif sur la Bbox | 🟡 Moyenne |
| TLS 1.0/1.1 | 🟡 Faible |
| Service inutile qui écoute | 🟡 Faible |

### Modèle de fiche

```
Constat n° :
Machine    : IP / nom
Port       : xx/tcp — service — version
Gravité    : 🔴 / 🟠 / 🟡
Risque     : ce qu'un attaquant pourrait faire
Correction : action précise
Statut     : à faire / fait le __/__
```

Créer le fichier de synthèse :

```bash
mousepad ~/Audit/audit-2026-10-02/00-constats.md &
```

---

## 11. Après les corrections

Relancer le scan concerné dans un nouveau dossier, puis comparer :

```bash
ndiff ~/Audit/audit-2026-10-02/02-services.xml ~/Audit/audit-AAAA-MM-JJ/02-services.xml
```

Les lignes `-` ont disparu, les lignes `+` sont nouvelles.

---

## Checklist

- [ ] Rapports HTML générés
- [ ] Inventaire rempli, aucune machine inconnue non expliquée
- [ ] Chaque port ouvert justifié (utilisé / qui y accède / chiffré)
- [ ] UDP : SNMP et UPnP vérifiés
- [ ] TLS : aucun protocole obsolète
- [ ] Vue Internet : chaque port ouvert expliqué
- [ ] `searchsploit` relu, faux positifs écartés
- [ ] Constats classés dans `00-constats.md`
