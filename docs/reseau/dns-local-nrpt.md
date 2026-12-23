# Poste Windows — résoudre les noms locaux sans rien reconfigurer

**Mis en place le 14/08/2026** sur le PC d’administration (192.168.1.147, Wi-Fi).

## Le problème

Windows stocke les serveurs DNS **par carte réseau**, pas par réseau. Une seule carte Wi-Fi
= un seul réglage, qu'on soit à la maison ou au bureau. Résultat : il fallait ressaisir
manuellement `192.168.1.156` à chaque retour à la maison, et le retirer avant de repartir.

Le DHCP de la Bbox ne permet pas de modifier le DNS annoncé aux clients — la
solution devait donc être côté poste.

## La solution — NRPT

La *Name Resolution Policy Table* de Windows permet de router **certains domaines** vers un
DNS précis, indépendamment du DNS de la carte réseau.

Le DNS de la carte reste en **automatique** partout ; seuls les domaines locaux sont
détournés vers Technitium (CT 106, `192.168.1.156`).

### Mise en place

PowerShell **en administrateur** :

```powershell
Add-DnsClientNrptRule -Namespace ".local"           -NameServers "192.168.1.156"
Add-DnsClientNrptRule -Namespace ".hrux.lan"        -NameServers "192.168.1.156"
Add-DnsClientNrptRule -Namespace ".horux.lan"       -NameServers "192.168.1.156"
Add-DnsClientNrptRule -Namespace "mabox.exemple"  -NameServers "192.168.1.156"
```

Puis remettre la carte Wi-Fi sur **« Obtenir les adresses des serveurs DNS
automatiquement »** et vider le cache :

```powershell
ipconfig /flushdns
```

### Vérification

```powershell
Get-DnsClientNrptRule | Format-Table Namespace, NameServers -AutoSize

Resolve-DnsName mediaserver.local     # → 192.168.2.153
Resolve-DnsName trilium.local         # → 192.168.1.201
Resolve-DnsName mabox.exemple       # → 192.168.1.254
Resolve-DnsName kali.org              # → résolution internet normale

ipconfig /all | Select-String "Serveurs DNS"   # → 192.168.1.254 (Bbox)
```

> ⚠️ **Ne jamais tester avec `nslookup`.** Cet outil interroge directement le serveur DNS
> de la carte et **contourne complètement le NRPT** : les noms locaux échoueront alors que
> tout fonctionne. Utiliser `Resolve-DnsName` ou `ping`, qui passent par le service client
> DNS de Windows.

> La dernière commande affiche l'adresse de la Bbox et **non** `192.168.1.156` : c'est
> normal et voulu. Les règles NRPT agissent en amont et n'apparaissent pas dans `ipconfig`.

### Suppression / réinitialisation

```powershell
Get-DnsClientNrptRule | Remove-DnsClientNrptRule -Force
```

## Persistance

Les règles sont stockées dans le registre (`HKLM\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient\DnsPolicyConfig`)
et appliquées par le service *Client DNS*.

Elles **survivent aux redémarrages**, aux changements de réseau, aux mises en veille et aux
mises à jour de Windows. Rien à refaire — c'est tout l'intérêt par rapport à la saisie
manuelle.

Les seuls cas nécessitant de les recréer : réinstallation de Windows, nouveau profil
machine, ou suppression explicite. Une stratégie de groupe d'entreprise pourrait aussi les
écraser sur un poste géré par un domaine.

## Comportement selon le contexte

| Contexte | Domaines locaux | Internet |
|---|---|---|
| À la maison | Technitium `192.168.1.156` ✅ | DNS de la Bbox |
| Au travail / autre réseau | tentative puis échec (sans conséquence) | DNS du réseau ✅ |
| Tunnel WireGuard actif | `DNS =` du fichier `.conf` (Technitium) | selon `AllowedIPs` |

Au bureau, une requête vers un nom `.local` part vers `192.168.1.156`, injoignable, et
échoue après un court délai. Sans conséquence : ces noms ne sont pas utilisés là-bas.

## Limite à connaître

Seuls les **domaines listés** passent par Technitium. Les domaines publics continuent
d'utiliser le DNS du réseau courant — donc pas de filtrage Technitium sur le trafic
internet à la maison.

Pour que **tout** passe par Technitium à la maison, il faudrait une bascule automatique
complète : script PowerShell déclenché par une tâche planifiée sur l'événement `10000` du
journal `Microsoft-Windows-NetworkProfile/Operational` (connexion réseau), qui applique un
DNS statique si le SSID correspond, et `-ResetServerAddresses` sinon. Non retenu ici : le
besoin réel était de joindre les services par leur nom.

## Cas du tunnel WireGuard

Pour l'accès distant, le bon endroit n'est ni le NRPT ni un script, mais **la configuration
du client WireGuard** :

```ini
[Interface]
DNS = 192.168.1.156

[Peer]
AllowedIPs = 0.0.0.0/0        # ou 10.0.0.0/24, 192.168.1.0/24, 192.168.2.0/24
```

Windows bascule alors toutes les requêtes vers Technitium pendant que le tunnel est actif,
et **restaure le réglage précédent à la déconnexion**.

⚠️ `AllowedIPs` doit impérativement couvrir `192.168.1.0/24`, sinon `192.168.1.156` est
injoignable à travers le tunnel et la ligne `DNS =` casse toute résolution.

## À noter

Les domaines locaux ne sont pas homogènes : `.local` pour les services (trilium.local,
mediaserver.local…), `.hrux.lan` pour pfSense, `.horux.lan` pour Proxmox. Les trois sont
couverts par des règles distinctes.

`.local` est en principe réservé au mDNS. Le NRPT prend le dessus dans la pratique, mais en
cas de comportement erratique, la solution propre serait de renommer les services en
`.lan`.
