# Seerr / Radarr / Sonarr — obtenir les films et séries en français

**Rédigé le 23/09/2026.** CT 103 Mediaserver. Services : Seerr `:5055`, Radarr `:7878`,
Sonarr `:8989`, Prowlarr `:9696`, qBittorrent `:8080` (URL `http://mediaserver.local:<port>`).

## Principe

Seerr ne choisit pas la langue. Il transmet la demande à **Radarr** (films) ou **Sonarr** (séries)
avec un **profil de qualité**. C'est ce profil qui décide quelle version est téléchargée.

```
Seerr (demande) → Radarr / Sonarr (profil « VF ») → Prowlarr (indexeurs) → qBittorrent
```

## 1. Radarr — Custom Format « VF / MULTI »

`Settings` → `Custom Formats` → **+** → nom : `VF / MULTI`

| Condition | Valeur | Required |
|---|---|---|
| Language | `French` | ❌ |
| Release Title | `\b(MULTI\|VFF\|VFQ\|VFI\|VF2\|TRUEFRENCH\|FRENCH)\b` | ❌ |

Aucune des deux conditions n'est « Required » : le format est reconnu dès que l'une correspond.

**Indexeurs** : `Settings` → `Indexers` → ouvrir chaque indexeur → **Multi Languages** = `French`.
Radarr interprète alors une release « MULTI » comme contenant la VF.

## 2. Radarr — profil de qualité « VF »

`Settings` → `Profiles` → dupliquer le profil actuel → nom `VF` :

| Réglage | Valeur |
|---|---|
| Language | `French` (VF stricte) ou `Any` (VO acceptée à défaut) |
| Score du format `VF / MULTI` | `100` |
| Minimum Custom Format Score | `100` = VF obligatoire · `0` = VF préférée sans refuser le reste |

## 3. Sonarr — même principe

Sonarr v4 n'a plus de réglage « Language » dans les profils. On passe uniquement par le
Custom Format :

1. Créer le même Custom Format `VF / MULTI`.
2. Lui donner le score **100** dans le profil voulu, et régler le *Minimum Custom Format Score* comme ci-dessus.
3. Régler **Multi Languages** = `French` sur les indexeurs si l'option est proposée.

## 4. Seerr — utiliser ces profils

- `Paramètres` → `Services` → serveur Radarr → **Profil de qualité** = `VF`. Même chose pour Sonarr.
- `Paramètres` → `Général` → **Langue d'affichage** = Français, **Région de découverte** = France.
  Les titres et résumés s'affichent alors en français.

## 5. Jellyfin — lancer la VF par défaut

Avatar → `Paramètres` → `Lecture` → **Langue audio préférée** = Français. Un fichier MULTI se lance
alors directement en VF. Réglage **par utilisateur** : à faire sur chaque compte.

## Mettre à niveau les films déjà présents en VO

Les fichiers existants ne changent pas automatiquement :

1. Radarr → `Movies` → *Select* → cocher les films.
2. **Edit** → profil `VF`.
3. **Search** pour lancer la recherche des versions françaises.

## Vérifier

Radarr → un film → *Search* (recherche interactive). La colonne *Custom Formats* doit afficher
`VF / MULTI` sur les releases françaises, et leur score doit apparaître. Si aucune release n'est reconnue,
vérifier le réglage *Multi Languages* des indexeurs.
