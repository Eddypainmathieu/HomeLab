# Jellyfin — liens de menu vers les services, réservés à l'administrateur

**Mis en place le 17/08/2026** — Jellyfin 10.11.11, CT 103 Mediaserver (192.168.2.153).
**Mis à jour le 23/09/2026** : les sauvegardes de `config.json` ont été renommées (voir la section « Sauvegardes »).

## Objectif

Afficher **Seerr** dans le menu latéral pour tous les utilisateurs, et **qBittorrent, Sonarr,
Radarr, Prowlarr** pour le seul compte d'administration.

## Pourquoi il faut deux mécanismes

Le réglage `menuLinks` de Jellyfin est **global au client web** : il ne sait pas distinguer
les utilisateurs. Les liens sont donc tous déclarés, puis masqués par CSS global et
réaffichés par CSS utilisateur sur le compte admin.

> ⚠️ **Ce montage est cosmétique, pas un contrôle d'accès.** Un utilisateur peut voir les
> liens masqués via les outils de développement du navigateur, et rien ne l'empêche de taper
> l'URL directement. La protection réelle repose sur l'authentification de chaque service et
> sur le filtrage réseau (alias `ADMIN_HOSTS` dans pfSense).

## 1. Les liens — `config.json`

Chemin confirmé par le tableau de bord Jellyfin (*Chemins* → *Web*) :
`/usr/share/jellyfin/web/config.json`

```bash
pct exec 103 -- nano /usr/share/jellyfin/web/config.json
```

```json
"menuLinks": [
    { "name": "Seerr",       "icon": "live_tv",  "url": "http://mediaserver.local:5055" },
    { "name": "qBittorrent", "icon": "download", "url": "http://mediaserver.local:8080" },
    { "name": "Sonarr",      "icon": "tv",       "url": "http://mediaserver.local:8989" },
    { "name": "Radarr",      "icon": "movie",    "url": "http://mediaserver.local:7878" },
    { "name": "Prowlarr",    "icon": "search",   "url": "http://mediaserver.local:9696" }
],
```

Valider le JSON, puis redémarrer Jellyfin :

```bash
pct exec 103 -- python3 -c "import json;json.load(open('/usr/share/jellyfin/web/config.json'));print('JSON valide')"
pct exec 103 -- systemctl restart jellyfin
```

Le champ `icon` attend un nom d'icône Material Design, par exemple `live_tv` avec un tiret bas.

**Les URL utilisent le nom `mediaserver.local`**, pas l'adresse IP. C'est le navigateur du client qui
ouvre le lien. Grâce aux règles NRPT du poste (voir la procédure correspondante), le nom se résout
aussi bien à la maison qu'en déplacement via le tunnel.

## 2. Masquage global — page « Slogan »

⚠️ Dans l'interface **française**, la page *Branding* s'appelle **« Slogan »**
(`Dashboard` → section *Serveur* → **Slogan**). Dans le champ **CSS personnalisé** :

```css
.mainDrawer a[href*=":8080"],
.mainDrawer a[href*=":8989"],
.mainDrawer a[href*=":7878"],
.mainDrawer a[href*=":9696"] { display: none !important; }
```

Seerr n'est pas dans la liste : il reste visible pour tout le monde.

Les liens sont ciblés par le **port** présent dans l'attribut `href`, pas par leur position dans le menu.
Ajouter ou réordonner un lien plus tard ne casse donc pas la règle.

## 3. Réaffichage pour l'administrateur

Connecté avec le compte admin : avatar en haut à droite → `Paramètres` → `Affichage` →
champ **CSS personnalisé** :

```css
.mainDrawer a[href*=":8080"],
.mainDrawer a[href*=":8989"],
.mainDrawer a[href*=":7878"],
.mainDrawer a[href*=":9696"] { display: flex !important; }
```

Le CSS utilisateur est injecté après le CSS global : c'est donc lui qui l'emporte.

## 4. Vérification

Vider le cache du navigateur (`Ctrl+F5`). `config.json` est mis en cache très longtemps, et c'est la
cause n°1 des « ça ne marche pas ».

Ouvrir ensuite **une fenêtre de navigation privée et se connecter avec un compte non
administrateur** : seul Seerr doit apparaître. C'est le seul test qui valide vraiment le
résultat. *(Validé le 17/08/2026.)*

## Sauvegardes de `config.json` — ⚠️ attention au nom des fichiers

Le 23/09/2026, on s'est aperçu que `/root/config.json.bak` contenait la version **d'origine**, avec
`"menuLinks": []`, et **pas** la version avec les liens. Le restaurer aurait donc **effacé** les liens.

Les fichiers de référence ont été renommés :

```bash
pct exec 103 -- mv /root/config.json.bak /root/config.json.origine          # version d'usine, menuLinks vide
pct exec 103 -- cp /usr/share/jellyfin/web/config.json /root/config.json.liens   # version de référence AVEC les liens
```

## ⚠️ À contrôler après chaque mise à jour de Jellyfin

Le fichier `config.json` appartient au paquet `jellyfin-web`. **Une mise à jour peut l'écraser**, et
les liens disparaissent alors sans message. Le CSS, lui, est stocké en base et survit aux mises à jour.

```bash
pct exec 103 -- grep -c mediaserver.local /usr/share/jellyfin/web/config.json   # doit afficher 5
```

S'il affiche `0`, restaurer la version avec les liens :

```bash
pct exec 103 -- cp /root/config.json.liens /usr/share/jellyfin/web/config.json
pct exec 103 -- systemctl restart jellyfin
```

La mise à jour du 23/09/2026 n'a **pas** écrasé le fichier : les 5 liens étaient toujours présents.

## Piste d'évolution

Plutôt que de masquer des liens d'administration dans une interface destinée aux
utilisateurs, la solution propre est de séparer les usages :

- **Jellyfin** ne garde que le lien **Seerr**, destiné aux utilisateurs.
- **Les outils d'administration** vont sur un tableau de bord dédié (Homepage, Homarr ou
  Heimdall en conteneur), accessible seulement à l'alias `ADMIN_HOSTS` grâce à une règle pfSense.

Bénéfices :

- une interface propre pour les utilisateurs ;
- un point d'entrée unique pour l'administration ;
- un vrai cloisonnement, et pas seulement un masquage ;
- plus de CSS à maintenir à chaque mise à jour.
