# Reverse proxy — mettre le CT 105 au travail (noms propres, HTTPS, exposition maîtrisée)

**Rédigé le 25/08/2026.** Serveur `pve` — Proxmox VE 9.2.4 — pfSense 2.8.1 —
CT 105 `Nginx-proxy` (Nginx Proxy Manager).

Aujourd'hui tous les services sont joints en direct : `mediaserver.local:8096`,
`:8989`, `:7878`, `:8080`… Le reverse proxy est installé mais inutilisé. Cette procédure
lui donne son rôle : **un seul point d'entrée, des noms lisibles, du HTTPS valide partout,
et trois services publiés vers l'extérieur — trois seulement.**

---

## 1. Ce qu'on obtient

```
                        Internet
                           │
                    Bbox 192.168.1.254        ← DNS public Cloudflare (grey cloud)
                           │  NAT 80/443
                    pfSense WAN 192.168.1.88
                           │
                    ┌──────┴──────┐
                    │   CT 105    │  Nginx Proxy Manager
                    │192.168.2.155│  ← unique service exposé
                    └──────┬──────┘
       ┌──────────┬────────┼────────┬──────────┐
   Jellyfin    Seerr    Sonarr   qBittorrent  Trilium  …
```

| Avant | Après |
|---|---|
| `http://mediaserver.local:8096` | `https://jellyfin.exemple.fr` |
| `http://mediaserver.local:8989` | `https://sonarr.exemple.fr` *(interne uniquement)* |
| Avertissement de certificat | Certificat Let's Encrypt valide, y compris en interne |
| Un port à retenir par service | Un nom par service |
| Accès distant : VPN obligatoire | VPN pour l'administration, accès direct pour Jellyfin / Seerr / Trilium |

**Le principe central : le même nom, la même URL, le même certificat — à la maison comme
dehors.** C'est le *split-horizon DNS*, la technique déjà employée pour `mabox.exemple`
(voir la procédure Kali, §8). En interne, Technitium répond avec l'IP du proxy ; en externe,
Cloudflare répond avec l'IP publique de la Bbox. Aucun aller-retour par internet depuis la
maison, et pas besoin de NAT reflection sur pfSense.

---

## 2. Inventaire à confirmer avant de commencer

**Relevé effectué le 25/08/2026.** L'infrastructure est **à cheval sur deux segments** —
ce n'était explicite dans aucun des documents précédents, et c'est le fait déterminant de
toute la suite.

| CT | Nom | Adresse | Segment |
|---|---|---|---|
| 101 | Trilium | `192.168.1.201` | Bbox (`vmbr0`) |
| 103 | Mediaserver | `192.168.2.153` | **LAN pfSense** (`vmbr1`) |
| 104 | Monitoring | `192.168.1.204` | Bbox (`vmbr0`) |
| **105** | **Nginx-proxy** | **`192.168.2.155`** | **LAN pfSense** (`vmbr1`) |
| 106 | dns01 (Technitium) | `192.168.1.156` | Bbox (`vmbr0`) |

NPM tourne **dans Docker à l'intérieur du CT 105** — `docker-proxy` écoute sur 80, 81 et
443, en IPv4 comme en IPv6. Administration : `http://192.168.2.155:81`.

> La procédure Kali décrivait `vmbr1` comme portant « Mediaserver, Nginx, Trilium ». C'est
> vrai pour les deux premiers, faux pour Trilium. **Cette procédure fait foi sur le plan
> d'adressage.**

### Trois conséquences

**1. La double redirection est obligatoire.** Le proxy étant derrière pfSense, un paquet
venu d'internet traverse `Bbox → pfSense → CT 105`. Les deux NAT du §7.3 sont à faire, pas
un seul.

**2. Le proxy devra franchir pfSense pour joindre Trilium et Monitoring.** Ils sont sur
`192.168.1.x`, lui sur `192.168.2.x` : le trafic sort par le WAN de pfSense, qui le masque
derrière `192.168.1.88`. Ça fonctionne avec la règle LAN par défaut — mais ça se vérifie,
ça ne se suppose pas.

**3. Le PC d’administration est sur le segment Bbox** (`192.168.1.147`), pas sur le LAN pfSense. Il joint
déjà `192.168.2.153` aujourd'hui, donc la route existe ; reste à confirmer qu'elle vaut
aussi pour `.155`.

### 2.1 Les vérifications préalables

**Effectuées et validées le 25/08/2026.**

```bash
pct exec 101 -- ss -tlnp | grep LISTEN     # Trilium
pct exec 104 -- ss -tlnp | grep LISTEN     # Monitoring
```

Le CT 104 n'héberge pas « un » service de supervision mais **quatre** :

| Port | Service | Authentification native |
|---|---|---|
| `3000` | Grafana | ✅ oui |
| `9090` | Prometheus | ❌ **aucune** |
| `9221` | pve_exporter | ❌ aucune |
| `80` | **ntfy** | ⚠️ ouverte par défaut |
| `9100` | node_exporter *(aussi sur le CT 101)* | ❌ aucune |

Trilium est bien sur `8080`, comme supposé.

Traversée de pfSense par le proxy :

```bash
pct exec 105 -- curl -s -o /dev/null -w 'jellyfin %{http_code}\n' http://192.168.2.153:8096/
pct exec 105 -- curl -s -o /dev/null -w 'seerr    %{http_code}\n' http://192.168.2.153:5055/
pct exec 105 -- curl -s -o /dev/null -w 'trilium  %{http_code}\n' http://192.168.1.201:8080/
```

Résultats : `302`, `307`, `302`. Tout code de retour vaut succès — il prouve que la
connexion TCP aboutit ; seul `000` signale un problème. **La ligne `trilium` est la plus
importante : elle valide que le proxy franchit pfSense pour atteindre le segment Bbox.**
Aucune règle de pare-feu supplémentaire n'est donc nécessaire côté LAN.

Reste à confirmer, depuis le PC :

```powershell
ping 192.168.2.155
```

| Variable | Valeur |
|---|---|
| `<DOMAINE>` | *à choisir — §3* |

L'interface d'administration est sur le **port 81** : `http://192.168.2.155:81`.
Identifiants par défaut à la première connexion : `admin@example.com` / `changeme` —
**s'ils fonctionnent encore, c'est le premier problème à régler.**

> **Version.** La dernière version stable de Nginx Proxy Manager est la **2.15.1
> (juin 2024)** ; le rythme de publication du projet est très ralenti depuis. Ce n'est pas
> bloquant — la fonctionnalité visée est mature — mais si un jour NPM pose problème, le
> fork **NPMplus** est activement maintenu et reprend la même base de données.

---

## 3. Le domaine public

Un certificat Let's Encrypt valide exige un **nom de domaine public**, y compris pour des
services qui ne sortiront jamais du réseau. Le domaine ne coûte que son prix de registrar ;
il n'oblige à rien exposer.

### Choix du registrar

L'important n'est pas le prix mais **l'existence d'une API DNS** : c'est elle qui permet la
validation *DNS-01*, seule méthode qui délivre un **certificat wildcard** `*.exemple.fr` — un
seul certificat pour tous les services, renouvelé automatiquement, sans jamais ouvrir le
port 80 vers l'extérieur.

| Option | Coût annuel indicatif | Remarque |
|---|---|---|
| **Cloudflare Registrar** *(recommandé)* | prix coûtant, ≈ 10 $ pour un `.com` | Aucune marge appliquée. La zone est automatiquement chez Cloudflare, jeton API en deux clics. Vérifier la disponibilité du TLD voulu. |
| **OVH** + délégation NS vers Cloudflare | ≈ 9 € pour un `.fr` | Pour garder un `.fr` : acheter chez OVH, puis pointer les serveurs de noms vers Cloudflare pour bénéficier de la même API. |
| OVH seul | idem | L'API OVH fonctionne aussi avec NPM, mais la génération des clés est nettement plus pénible que le jeton Cloudflare. |

> Le nom choisi n'a pas à ressembler aux noms internes. `hrux.lan` (pfSense) et
> `horux.lan` (Proxmox) restent en place et continuent de fonctionner : on **ajoute** un
> domaine, on n'en remplace aucun.

### Mise en place chez Cloudflare

1. Créer un compte, ajouter le domaine (plan **Free**), suivre l'activation de la zone.
2. `Mon profil` → `Jetons d'API` → **Créer un jeton** → modèle **Modifier la zone DNS**.

| Champ | Valeur |
|---|---|
| Autorisations | `Zone` · `DNS` · `Modifier` |
| Ressources de zone | `Inclure` · `Zone spécifique` · `<DOMAINE>` |
| Filtrage par IP | *(optionnel)* l'IP publique de la Bbox |
| TTL | *(laisser vide)* |

> ⚠️ **Ne jamais utiliser la « Global API Key ».** Elle donne accès à l'intégralité du
> compte Cloudflare. Le jeton scopé ci-dessus ne peut modifier que les enregistrements DNS
> d'une seule zone — c'est exactement ce dont NPM a besoin, et rien de plus.

Noter le jeton : il ne sera plus jamais affiché.

---

## 4. Le certificat wildcard dans NPM

`http://192.168.2.155:81` → `SSL Certificates` → **Add SSL Certificate** → **Let's Encrypt**

| Champ | Valeur |
|---|---|
| Domain Names | `<DOMAINE>` **et** `*.<DOMAINE>` *(les deux, valider chaque saisie par Entrée)* |
| Email Address | adresse de contact |
| **Use a DNS Challenge** | ✅ |
| DNS Provider | `Cloudflare` |
| Credentials File Content | `dns_cloudflare_api_token = <le jeton>` |
| Propagation Seconds | `60` |
| I Agree to the Let's Encrypt TOS | ✅ |

**Save**, puis patienter — la première génération prend une à deux minutes.

### Les trois pièges

**Le wildcard ne couvre qu'un niveau.** `*.exemple.fr` couvre `jellyfin.exemple.fr` mais **pas**
`a.b.exemple.fr`. Garder des noms à un seul niveau.

**Renseigner le domaine nu en plus du wildcard.** `*.exemple.fr` ne couvre pas `exemple.fr`.
D'où les deux entrées dans le champ *Domain Names*.

**Le fichier d'identifiants prend une seule ligne**, sans guillemets autour du jeton.
Si la génération échoue, le message utile est dans le conteneur :

```bash
pct exec 105 -- tail -n 50 /var/log/letsencrypt/letsencrypt.log
```

> **Aucun port n'a besoin d'être ouvert à ce stade.** La validation DNS-01 se fait
> entièrement par l'API Cloudflare : Let's Encrypt lit un enregistrement `TXT`, il ne
> contacte jamais le serveur. C'est ce qui permet d'obtenir un certificat valide pour
> `sonarr.exemple.fr` alors que ce service ne sera jamais joignable depuis internet.

Le renouvellement est automatique (tous les 60 jours), sans intervention.

---

## 5. Les hôtes proxy

`Hosts` → `Proxy Hosts` → **Add Proxy Host**, un par service.

### Réglages communs

Onglet **Details** :

| Champ | Valeur |
|---|---|
| Scheme | `http` |
| Block Common Exploits | ✅ |
| Websockets Support | ✅ |
| Cache Assets | ❌ |

Onglet **SSL** :

| Champ | Valeur |
|---|---|
| SSL Certificate | le wildcard `*.<DOMAINE>` |
| Force SSL | ✅ |
| HTTP/2 Support | ✅ |
| HSTS Enabled | ✅ *(voir l'avertissement plus bas)* |

### Le tableau des services

Tous les ports ci-dessous sont **confirmés** par le relevé du 25/08.

| Nom de domaine | Forward vers | Port | Public ? |
|---|---|---|---|
| `jellyfin.<DOMAINE>` | `192.168.2.153` | `8096` | 🌍 **oui** |
| `seerr.<DOMAINE>` | `192.168.2.153` | `5055` | 🌍 **oui** |
| `trilium.<DOMAINE>` | `192.168.1.201` | `8080` | 🌍 **oui** |
| `sonarr.<DOMAINE>` | `192.168.2.153` | `8989` | 🏠 interne |
| `radarr.<DOMAINE>` | `192.168.2.153` | `7878` | 🏠 interne |
| `prowlarr.<DOMAINE>` | `192.168.2.153` | `9696` | 🏠 interne |
| `qbit.<DOMAINE>` | `192.168.2.153` | `8080` | 🏠 interne |
| `proxmox.<DOMAINE>` | IP de `pve` | `8006` | 🏠 interne |
| `grafana.<DOMAINE>` | `192.168.1.204` | `3000` | 🏠 interne |
| `prometheus.<DOMAINE>` | `192.168.1.204` | `9090` | 🏠 **interne, impérativement** |
| `ntfy.<DOMAINE>` | `192.168.1.204` | `80` | ⏸️ *voir ci-dessous* |

**Ne pas proxifier** `node_exporter` (9100) ni `pve_exporter` (9221) : ce sont des cibles de
collecte pour Prometheus, qui les interroge directement. Leur donner un nom public n'a aucun
intérêt et élargit la surface d'attaque.

> ⚠️ **Trilium et qBittorrent écoutent tous les deux sur 8080**, sur des machines
> *et des segments* différents (`192.168.1.201` et `192.168.2.153`). Ce n'est pas un
> conflit — c'est justement ce que le proxy résout — mais c'est la source d'erreur la plus
> probable au moment de remplir les formulaires. Vérifier l'adresse de destination autant
> que le port.
>
> Les hôtes pointant vers `192.168.1.x` (Trilium, Monitoring) traversent pfSense. Si l'un
> d'eux renvoie `502 Bad Gateway` alors que ceux en `192.168.2.x` fonctionnent, le problème
> est dans le pare-feu, pas dans NPM.

### Les cas particuliers

**Proxmox (8006)** est en HTTPS auto-signé : mettre `Scheme` = **`https`**, et dans
l'onglet **Advanced** :

```nginx
proxy_ssl_verify off;
```

Sans quoi NPM refuse le certificat auto-signé de Proxmox et renvoie `502 Bad Gateway`.

**Jellyfin** a besoin qu'on lui dise sous quelle URL il est publié, sinon les clients TV et
mobiles construisent de mauvaises adresses de flux :
`Tableau de bord` → `Réseau` → **URL du serveur publiée** → `https://jellyfin.<DOMAINE>`.

**Grafana** doit connaître son URL externe, faute de quoi les redirections de connexion
renvoient vers `localhost:3000`. Dans `/etc/grafana/grafana.ini` du CT 104 :

```ini
[server]
domain = grafana.<DOMAINE>
root_url = https://grafana.<DOMAINE>/
```

```bash
pct exec 104 -- systemctl restart grafana-server
```

Websockets activés côté NPM pour que les tableaux de bord en direct fonctionnent.

**Prometheus (9090) n'a aucune authentification.** Son interface donne accès à toutes les
métriques de l'infrastructure et à un formulaire d'exécution de requêtes. L'Access List du
§8 n'est pas une précaution ici, c'est **la seule chose qui le protège**. Même remarque, en
plus discret, pour `pve_exporter` : il expose la configuration des VM.

**ntfy (port 80)** est le cas à trancher séparément. C'est un service de notifications
push : son intérêt suppose qu'il soit joignable depuis l'extérieur, sinon le téléphone ne
reçoit rien hors du réseau.

> ⚠️ **Un ntfy auto-hébergé est ouvert par défaut** : sans configuration, n'importe qui
> connaissant — ou devinant — le nom d'un *topic* peut le lire **et y publier**. Exposé tel
> quel, il devient un relais de spam ouvert et une fuite des alertes.
>
> Avant tout enregistrement DNS public, dans `/etc/ntfy/server.yml` :
>
> ```yaml
> auth-default-access: "deny-all"
> base-url: "https://ntfy.<DOMAINE>"
> behind-proxy: true
> ```
>
> puis créer un utilisateur (`ntfy user add`) et lui accorder les droits sur les topics
> voulus (`ntfy access`). Tant que ce n'est pas fait : **hôte proxy en 🏠 interne**, comme
> le reste.

> **HSTS : à activer en dernier, une fois que tout marche.** L'en-tête ordonne au navigateur
> de refuser le HTTP sur ce domaine **et tous ses sous-domaines**, pendant des mois, sans
> possibilité de passer outre. Activé trop tôt sur un service mal configuré, il rend le
> diagnostic très pénible.

---

## 6. Split-horizon — la résolution interne

Sans cette étape, `jellyfin.exemple.fr` tapé à la maison partirait sur internet pour revenir
par la Bbox. Avec elle, la requête ne quitte jamais le réseau.

**Technitium (CT 106, `192.168.1.156`)** → `Zones` → **Add Zone**

| Champ | Valeur |
|---|---|
| Zone | `<DOMAINE>` |
| Type | `Primary Zone` |

Puis **Add Record**, une fois :

| Champ | Valeur |
|---|---|
| Name | `*` |
| Type | `A` |
| IPv4 | `192.168.2.155` |
| TTL | `3600` |

Un seul enregistrement wildcard suffit : tout nouveau service ajouté dans NPM sera
immédiatement résolu, sans retoucher au DNS.

> ⚠️ **Le même piège que pour `exemple-fai.fr`.** Créer la zone `<DOMAINE>` rend Technitium
> **autoritaire pour tout le domaine**. Si un jour le domaine héberge autre chose sur ce domaine
> (un site chez un hébergeur, une adresse e-mail, un enregistrement `MX`), il faudra
> recréer ces enregistrements ici aussi, sinon ils cesseront de se résoudre à la maison.
> Tant que le domaine ne sert qu'à ça, aucun risque.

Sur le poste, la règle NRPT existante ne couvre que `.local`, `.hrux.lan`, `.horux.lan` :
**il faut en ajouter une** (PowerShell administrateur) :

```powershell
Add-DnsClientNrptRule -Namespace ".<DOMAINE>" -NameServers "192.168.1.156"
ipconfig /flushdns
Resolve-DnsName jellyfin.<DOMAINE>      # doit renvoyer 192.168.2.155
```

> Rappel de la procédure NRPT : **ne pas tester avec `nslookup`**, qui contourne le NRPT et
> renverra l'IP publique. Utiliser `Resolve-DnsName` ou `ping`.

---

## 7. L'exposition publique — le strict minimum

### 7.1 Enregistrements DNS chez Cloudflare

Créer **trois** enregistrements `A`, un par service publié. Pas de wildcard public : un
wildcard exposerait `sonarr`, `qbit` et `proxmox` au monde entier à la première faute de
frappe.

| Nom | Type | Contenu | Proxy |
|---|---|---|---|
| `jellyfin` | `A` | IP publique de la Bbox | **DNS only** (nuage gris) |
| `seerr` | `A` | idem | **DNS only** |
| `trilium` | `A` | idem | **DNS only** |

> ⚠️ **Nuage gris obligatoire pour Jellyfin.** Les conditions d'utilisation de Cloudflare
> interdisent toujours de diffuser de la vidéo hébergée ailleurs que chez eux à travers
> leur CDN — la refonte de 2023 a supprimé la vieille distinction « HTML / non-HTML », mais
> a maintenu la restriction sur les gros fichiers et la vidéo tierce. S'y ajoute la limite
> de 100 Mo par requête du plan gratuit. Le nuage orange masquerait aussi l’IP au prix
> d'une latence et d'un risque de coupure. **Cloudflare sert ici de registrar et de DNS,
> pas de CDN.**

### 7.2 IP dynamique — DDNS

L'IP de la Bbox change. pfSense sait mettre Cloudflare à jour tout seul :

`Services` → **Dynamic DNS** → **Add**, un par enregistrement

| Champ | Valeur |
|---|---|
| Service Type | `Cloudflare` |
| Interface to monitor | `WAN` |
| Hostname | `jellyfin` + `<DOMAINE>` |
| Username | e-mail du compte Cloudflare |
| Password | le jeton API |
| **Verify SSL Peer** | ✅ |

> Le WAN de pfSense porte une adresse **privée** (`192.168.1.88`) puisqu'il est derrière la
> Bbox. Dans *Advanced* → **Check IP Service**, laisser le service externe par défaut :
> c'est lui qui découvre la vraie IP publique. Sans cela, pfSense publierait `192.168.1.88`
> dans le DNS.

### 7.3 Redirections de ports

**Sur la Bbox** (`http://192.168.1.254` — l'interface, pas `mabox.exemple`) :
`Réseau` → `NAT/PAT`

| Port externe | Vers | Port interne | Protocole |
|---|---|---|---|
| `80` | `192.168.1.88` *(WAN pfSense)* | `80` | TCP |
| `443` | `192.168.1.88` | `443` | TCP |

**Sur pfSense** — indispensable, le CT 105 étant sur le LAN `192.168.2.0/24` :
`Firewall` → `NAT` → **Port Forward** → **Add**

| Champ | Valeur |
|---|---|
| Interface | `WAN` |
| Protocol | `TCP` |
| Destination | `WAN address` |
| Destination port range | `HTTP` → `HTTPS` |
| Redirect target IP | `192.168.2.155` |
| Redirect target port | `HTTP` |
| Description | `Reverse proxy NPM` |

Cocher **Filter rule association → Add associated filter rule** pour que la règle WAN soit
créée en même temps.

> ⚠️ **Le piège du double NAT : « Block private networks ».** L'interface WAN de pfSense
> porte l'option `Block private networks and loopback addresses`, active par défaut. Or ici
> le trafic redirigé par la Bbox arrive **avec une adresse source privée** (`192.168.1.x`) :
> si l'option est cochée, la redirection est muette — les paquets sont jetés avant même
> d'atteindre la règle NAT. `Interfaces` → `WAN` → décocher `Block private networks`.
>
> Étant donné que le PC en `192.168.1.147` joint déjà `192.168.2.153`, l'option est
> vraisemblablement **déjà décochée**. À confirmer d'un coup d'œil plutôt qu'à supposer :
> c'est trente secondes contre une heure de diagnostic.

> Le port **81** (administration NPM) ne doit **jamais** apparaître dans une redirection.
> Il n'y a aucune raison d'administrer le proxy depuis l'extérieur : le VPN WireGuard est là
> pour ça.

### 7.4 Vérification depuis l'extérieur

Depuis un téléphone **en 4G, VPN désactivé** :

```
https://jellyfin.<DOMAINE>     ✅ doit s'ouvrir, cadenas valide
https://sonarr.<DOMAINE>       ❌ doit échouer (NXDOMAIN)
http://<IP_publique>:81        ❌ doit échouer
https://proxmox.<DOMAINE>      ❌ doit échouer
```

**Les quatre lignes comptent autant l'une que l'autre.** Une exposition réussie se vérifie
surtout par ce qui *ne répond pas*.

---

## 8. Durcissement

### Access Lists — verrouiller les services internes

Même sans enregistrement DNS public, un service interne reste joignable par quiconque
atteint le proxy et connaît le nom. NPM sait filtrer par IP source :

`Access Lists` → **Add Access List** → nom `Interne`, onglet **Access** :

| Directive | Valeur |
|---|---|
| `allow` | `192.168.1.0/24` |
| `allow` | `192.168.2.0/24` |
| `allow` | `10.0.0.0/24` *(clients WireGuard nomades)* |
| `deny` | `all` |

Appliquer cette liste à **tous** les hôtes marqués 🏠 dans le tableau du §5.

> `10.0.0.0/24` est indispensable : sans lui, on perdrait l’accès à Sonarr & co. depuis
> l'extérieur *via le VPN*, ce qui est précisément le mode d'administration voulu.

### Avant d'exposer quoi que ce soit

Reprendre les points de la procédure Jellyfin, qui deviennent critiques dès qu'un service
est public :

- [ ] **qBittorrent** — désactiver « contourner l'authentification pour les clients du
      réseau local ». Un service accessible sans mot de passe derrière un proxy public est
      une porte ouverte.
- [ ] **Sonarr / Radarr / Prowlarr** — authentification activée, formulaire obligatoire.
- [ ] **Jellyfin** — mot de passe administrateur solide, création de comptes désactivée,
      *Quick Connect* désactivé si inutilisé.
- [ ] **Trilium** — c'est le plus sensible des trois publiés : des notes personnelles
      derrière un simple mot de passe. Envisager de le laisser en 🏠 interne et de n'y
      accéder que par le VPN, ou d'y ajouter une Access List restreinte aux IP connues.
- [ ] **NPM** — mot de passe administrateur changé, `admin@example.com` supprimé.
- [ ] **Prometheus / pve_exporter** — aucune authentification native : Access List
      obligatoire, sans exception.
- [ ] **ntfy** — `auth-default-access: deny-all` avant toute exposition (§5).

### Journalisation et bannissement

NPM écrit ses accès dans `/data/logs/`. Pour bannir automatiquement les tentatives
répétées, **CrowdSec** est aujourd'hui le choix le plus simple à greffer sur NPM ; à défaut,
`fail2ban` sur les logs `proxy-host-*_access.log` fait le travail. À traiter dans un second
temps — mais à traiter.

### Sauvegarde

Toute la configuration de NPM (hôtes, certificats, clés privées, listes d'accès) tient dans
les volumes Docker `/data` et `/etc/letsencrypt`, montés depuis le système de fichiers du
CT 105. La sauvegarde VZDump quotidienne du conteneur les couvre donc déjà — c'est vérifié
dans le journal du 14/08 (1,31 Go). **Rien de spécifique à faire**, mais garder en tête
qu'une restauration du CT 105 restaure aussi les certificats.

Localiser les volumes, une fois, pour savoir où regarder en cas de pépin :

```bash
pct exec 105 -- docker inspect -f '{{range .Mounts}}{{.Source}} → {{.Destination}}{{"\n"}}{{end}}' $(pct exec 105 -- docker ps -q)
```

---

## 9. Retombées sur l'existant

### Les liens du menu Jellyfin

Le `config.json` du CT 103 (voir la procédure dédiée) peut passer aux nouveaux noms :

```json
"menuLinks": [
    { "name": "Seerr",       "icon": "live_tv",  "url": "https://seerr.<DOMAINE>" },
    { "name": "qBittorrent", "icon": "download", "url": "https://qbit.<DOMAINE>" },
    { "name": "Sonarr",      "icon": "tv",       "url": "https://sonarr.<DOMAINE>" },
    { "name": "Radarr",      "icon": "movie",    "url": "https://radarr.<DOMAINE>" },
    { "name": "Prowlarr",    "icon": "search",   "url": "https://prowlarr.<DOMAINE>" }
],
```

> ⚠️ **Le masquage CSS cible les ports** (`a[href*=":8080"]`). Avec des URL en `https://`
> sans port, **les quatre règles cessent de fonctionner et les liens d'administration
> deviennent visibles pour tous les utilisateurs.** Il faut réécrire les sélecteurs sur le
> nom d'hôte au moment du changement, dans les deux CSS (global et utilisateur) :

```css
.mainDrawer a[href*="qbit."],
.mainDrawer a[href*="sonarr."],
.mainDrawer a[href*="radarr."],
.mainDrawer a[href*="prowlarr."] { display: none !important; }
```

Ne pas oublier `Ctrl+F5` : `config.json` est agressivement mis en cache.

### Ce que le proxy débloque

- Le **tableau de bord d'administration** évoqué comme piste d'évolution (Homepage,
  Homarr) devient naturel : un hôte proxy de plus, `dash.<DOMAINE>`, protégé par
  l'Access List `Interne`. Plus de CSS à maintenir à chaque mise à jour de Jellyfin.
- Les noms `.local` restent valides : la migration peut se faire service par service.

---

## 10. Ordre de mise en œuvre

Chaque étape est vérifiable seule. Ne pas passer à la suivante avant que la précédente soit
validée — c'est ce qui évite de chercher une erreur dans quatre couches à la fois.

| # | Étape | Test de validation |
|---|---|---|
| 1 | ✅ **Fait le 25/08** — inventaire, ports, traversée pfSense validés. | `changeme` refusé sur `http://192.168.2.155:81` |
| 2 | Domaine acheté, zone Cloudflare active, jeton API créé | La zone est *Active* chez Cloudflare |
| 3 | Certificat wildcard généré | Il apparaît dans `SSL Certificates`, sans erreur |
| 4 | Zone `<DOMAINE>` + wildcard `A` dans Technitium, règle NRPT | `Resolve-DnsName jellyfin.<DOMAINE>` → `192.168.2.155` |
| 5 | **Un seul** hôte proxy : `jellyfin.<DOMAINE>` | S'ouvre en HTTPS depuis le LAN, cadenas valide |
| 6 | Les autres hôtes proxy + Access List `Interne` | Chaque nom répond ; testé une fois depuis le VPN |
| 7 | Durcissement des services (§8) | qBittorrent demande un mot de passe |
| 8 | DDNS pfSense | L'enregistrement Cloudflare porte la vraie IP publique |
| 9 | Redirections Bbox (+ pfSense) | Les 4 tests du §7.4 depuis la 4G |
| 10 | HSTS, puis liens Jellyfin et CSS (§9) | Navigation privée, compte non-admin : seul Seerr visible |

> **L'étape 5 est le point de bascule.** Si un seul service fonctionne de bout en bout en
> HTTPS depuis le LAN, tout le reste n'est que du remplissage de formulaire. Si elle
> échoue, le problème est dans le DNS interne ou le certificat — jamais ailleurs.
