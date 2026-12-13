# Rapport de TP – Service DNS avec BIND9 : cache, zones, secondaire et sécurisation

**Étudiant :** Mamoudou Talibé Diallo – L3 GLSI, DGI-ESP/UCAD  
**Cours :** Services Réseaux Avancés – Dr GUEYE – 2026-2027  
**Date :** 10 et 13 décembre 2026

## 1. Objectif

Mettre en place un service **DNS** complet avec **BIND9** pour le domaine `moud.lab`, puis le faire travailler avec les autres services déjà montés dans les TP précédents (SSH, noVNC, DHCP Kea). Le sujet demande six choses :

1. **Cache récursif** : installer BIND9 sur `ns1` avec des redirecteurs (*forwarders*) et une ACL limitée au LAN ; lancer deux fois le même `dig` et comparer le `Query time` ;
2. **Zone directe** : SOA, NS, A (toutes les machines), CNAME (`ssh`, `novnc` vers `srv-web`), MX et TXT ; valider avec `named-checkzone`, tester avec `dig`, puis se connecter par nom en SSH et noVNC ;
3. **Zone inverse** : enregistrements PTR des machines fixes, testés avec `dig -x` ;
4. **Intégration Kea** : distribuer les serveurs DNS et le nom de domaine par DHCP, vérifier sur `client1`, puis `ping srv-web` (nom court) ;
5. **Serveur secondaire** : `ns2` en secondaire avec `allow-transfer` et `notify` ; modifier la zone avec un numéro de série incrémenté et vérifier la propagation ; tenter un AXFR depuis le client ; arrêter `ns1` et vérifier que la résolution continue ;
6. **Sécurisation** : clé **TSIG** pour le transfert de zone, version de BIND masquée, filtrage du port 53 (TCP et UDP), analyse des journaux.

Avant ces six parties, une première séance (le 10 décembre, démonstration de l'enseignant) avait déjà permis d'installer BIND9 et de monter une zone `glsi.local` avec sa zone inverse : elle est décrite à la section 4 et sert de base à la suite.

## 2. Rappels utiles

### 2.1 Le DNS en deux mots

Le DNS est l'annuaire d'Internet : il traduit un **nom** (`srv-web.moud.lab`) en **adresse IP** (`192.168.50.20`) et inversement. Il est **hiérarchique** : la racine (`.`) connaît les serveurs des domaines de premier niveau (`.sn`), qui connaissent ceux des domaines inférieurs (`esp.sn`), et ainsi de suite. Un serveur peut jouer deux rôles différents, qu'il ne faut pas confondre :

| Rôle | Ce qu'il fait | Dans le TP |
|---|---|---|
| **Faisant autorité** (*authoritative*) | Détient la zone et répond avec certitude (drapeau `aa` dans la réponse) | `ns1` et `ns2` pour `moud.lab` |
| **Récursif** (*resolver*, cache) | Cherche la réponse pour le compte du client, chez d'autres serveurs, et la garde en mémoire | `ns1`, via ses redirecteurs `8.8.8.8` et `1.1.1.1` |

### 2.2 Les enregistrements de ressources utilisés

| Type | Rôle | Exemple du TP |
|---|---|---|
| `SOA` | Début d'autorité : serveur principal, contact, numéro de série et minuteries | `ns1.moud.lab. admin.moud.lab. 2026121301 …` |
| `NS` | Serveurs de noms de la zone | `ns1`, `ns2` |
| `A` | Nom vers adresse IPv4 | `srv-web  →  192.168.50.20` |
| `CNAME` | Alias vers un autre nom | `ssh`, `novnc  →  srv-web` |
| `MX` | Serveur de courrier (avec priorité) | `10 mail.moud.lab.` |
| `TXT` | Texte libre (ici une politique SPF) | `"v=spf1 mx -all"` |
| `PTR` | Adresse vers nom (zone inverse) | `20  →  srv-web.moud.lab.` |

### 2.3 Les champs du SOA

| Champ | Valeur du TP | Signification |
|---|---|---|
| serial | `2026121301` | numéro de version de la zone (format `AAAAMMJJNN`) ; **il faut l'augmenter à chaque modification**, sinon le secondaire ne recopie rien |
| refresh | 3600 s | tous les combien de temps le secondaire demande s'il y a du nouveau |
| retry | 900 s | délai avant de réessayer si le primaire ne répond pas |
| expire | 604800 s (7 jours) | durée pendant laquelle le secondaire continue de répondre si le primaire reste muet |
| minimum | 86400 s | durée de mise en cache des réponses négatives (`NXDOMAIN`) |

### 2.4 Zone inverse, transfert de zone, TSIG

- La **zone inverse** sert à retrouver un nom à partir d'une adresse. Les octets de l'adresse sont écrits à l'envers sous `in-addr.arpa` : `192.168.50.20` devient `20.50.168.192.in-addr.arpa`. La zone du TP s'appelle donc `50.168.192.in-addr.arpa`.
- Un **transfert de zone** (AXFR) est la copie complète d'une zone du primaire vers le secondaire. Sans protection, n'importe qui peut en demander une et dresser la carte de tout le réseau. Le primaire prévient le secondaire d'un changement avec un message **NOTIFY**.
- **TSIG** (*Transaction SIGnature*) authentifie les échanges entre serveurs avec un **secret partagé** : chaque message est signé (HMAC-SHA256) et daté. Une adresse IP se falsifie facilement, une signature ne se falsifie pas sans la clé.

## 3. Environnement et architecture

Le sujet prévoit un binôme et plusieurs machines. Le TP a été fait **seul**, avec une seule VM serveur existante, et une seconde VM créée au cours du TP (un clone). Les rôles ont donc été regroupés.

| Rôle du sujet | Machine réelle | Adresse | Remarque |
|---|---|---|---|
| `ns1` (primaire) | VM « UBUNTU » (Ubuntu 25.10, BIND 9.20.11) | **192.168.50.10** | alias IP sur `enp0s3` |
| `dhcp` (Kea) | même VM « UBUNTU » | **192.168.50.254** | adresse déjà utilisée au TP Kea (le sujet suggère `.5`) |
| `srv-web` (SSH + noVNC) | même VM « UBUNTU » | **192.168.50.20** | alias IP sur `enp0s3` |
| `ns2` (secondaire) **et** `client1` | clone lié « ns2-client1 » | **192.168.50.11** | réservation Kea sur sa MAC `08:00:27:6e:63:6d` |
| Poste d'administration | PC hôte Windows 11 | 192.168.50.1 (adresse secondaire ajoutée) | sert de client supplémentaire |

Sur la VM « UBUNTU », `enp0s3` porte trois adresses (`.254`, `.10`, `.20`) et `enp0s8` (accès par pont) porte `192.168.1.56`, utilisée pour le SSH d'administration.

```
               PC hôte Windows 11 (VirtualBox)
                       192.168.50.1
   ┌────────── Réseau privé hôte 192.168.50.0/24 ───────────┐
   │                                                        │
┌──┴────────────────────────┐                  ┌────────────┴─────────┐
│ VM « UBUNTU »             │   NOTIFY / AXFR  │ Clone « ns2-client1 »│
│ ns1      192.168.50.10    │◄────(TSIG)──────►│ ns2 / client1        │
│ srv-web  192.168.50.20    │                  │ 192.168.50.11 (DHCP, │
│ dhcp     192.168.50.254   │   DHCP + DNS     │ réservation par MAC) │
│ BIND9 · Kea · SSH · noVNC │─────────────────►│ BIND9 (secondaire)   │
│ enp0s8 : 192.168.1.56 (SSH)│                 └──────────────────────┘
└───────────────────────────┘
```

Le clone est un **clone lié** (il partage le disque de « UBUNTU » à partir d'un instantané) parce qu'un clone complet a échoué faute de place (voir 9.2). Il a ses propres adresses MAC, ce qui est indispensable pour la réservation Kea.

### Plan d'adressage

| Adresse | Nom | Usage |
|---|---|---|
| 192.168.50.1 | – | PC hôte (adaptateur « VirtualBox Host-Only ») |
| 192.168.50.10 | `ns1.moud.lab` | DNS primaire |
| 192.168.50.11 | `ns2.moud.lab`, `client1.moud.lab` | DNS secondaire et poste client |
| 192.168.50.20 | `srv-web.moud.lab`, `mail`, `www`, alias `ssh`, `novnc` | SSH, noVNC |
| 192.168.50.254 | `dhcp.moud.lab` | serveur DHCP Kea, passerelle distribuée |
| 192.168.50.100 – .200 | – | pool DHCP de Kea |

## 4. Travail préalable : séance du 10 décembre (zone `glsi.local`)

Cette première séance, faite en suivant la démonstration de l'enseignant, a posé les bases : observation de la hiérarchie DNS, installation de BIND9, première zone directe `glsi.local` et zone inverse `1.168.192.in-addr.arpa`, serveur à l'adresse `192.168.1.56`.

### 4.1 Observer la hiérarchie DNS depuis le poste Windows

Avant de configurer quoi que ce soit, on regarde comment la résolution est organisée, du sommet vers le bas, avec `nslookup` et `Resolve-DnsName` depuis le PC :

| Niveau | Commande | Ce qu'on observe |
|---|---|---|
| Racine | `nslookup -type=NS .` | les treize serveurs de la racine (`a` à `m.root-servers.net`) |
| `.sn` | `Resolve-DnsName -Name "sn." -type NS -Server 8.8.8.8` | le domaine `.sn` est confié à plusieurs serveurs (`ns-pch.nic.sn`, `ns1.sonatel.sn`, `ns.ucad.sn`…) |
| `esp.sn` | `Resolve-DnsName -Name "esp.sn" -type NS` | la zone est déléguée à `dns.ucad.sn` et `ns.ucad.sn` ; l'adresse de ce dernier (`196.1.95.1`) arrive en information complémentaire (*glue*) |
| SOA | `Resolve-DnsName -Name "www.esp.sn" -type NS -Server 8.8.8.8` | dans la section *Authority* : serveur principal `ns.esp.sn`, administrateur `admin.ucad.sn`, série `2026120400` |
| Cache | `nslookup esp.sn 8.8.8.8` | la réponse est marquée « ne faisant pas autorité » : `8.8.8.8` est un cache, pas le serveur qui détient la zone |

![Figure 1](dns-figure01.jpg)

*Figure 1 – Les serveurs de noms de `esp.sn` (délégation vers `ucad.sn`) et l'adresse de `ns.ucad.sn`.*

### 4.2 Installation de BIND9 et état du service

```bash
sudo apt install bind9 bind9utils bind9-doc -y
sudo systemctl status named
sudo ss -tulpn | grep :53
```

BIND9 était déjà à la dernière version disponible (`1:9.20.11-1ubuntu2.4`). Le service `named` est `enabled` et `active (running)`, et il écoute sur le port 53 en TCP et UDP (`127.0.0.1`, `::1` et des adresses IPv6 de la VM). On remarque qu'aucune ligne n'affiche encore `192.168.1.56` : le serveur n'écoute pas sur l'adresse du réseau, ce que règle la directive `listen-on` (4.4). Les lignes `avahi-daemon` sur le port 5353 sont une autre chose : le DNS multicast (mDNS).

![Figure 2](dns-figure02.jpg)

*Figure 2 – `systemctl status named` : service actif et activé au démarrage. Les lignes « verify failed due to bad signature » viennent de la validation DNSSEC avec une horloge de VM décalée (voir 13.6).*

### 4.3 Sauvegarde de la configuration d'origine

Avant toute modification, les fichiers de configuration sont copiés (`named.conf.local.old`, `named.conf.options.old`), ce qui permet de revenir en arrière :

```bash
cd /etc/bind
sudo cp named.conf.local named.conf.local.old
sudo cp named.conf.options named.conf.options.old
```

### 4.4 Configuration du serveur (première version)

`/etc/bind/named.conf.options` limite les écoutes et les requêtes au réseau `192.168.1.0/24`, active la récursivité et ajoute des redirecteurs :

```
options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.168.1.56; };
    allow-query { localhost; 192.168.1.0/24; };
    recursion yes;
    allow-recursion { localhost; 192.168.1.0/24; };
    forwarders { 8.8.8.8; 1.1.1.1; };
    dnssec-validation auto;
};
```

Première erreur : l'adresse a d'abord été tapée **`192.168.1.65`** au lieu de **`192.168.1.56`** dans `listen-on`. Le serveur n'aurait donc pas écouté sur sa vraie adresse et n'aurait pas répondu aux requêtes envoyées à `192.168.1.56` (voir le détail en 13.1).

![Figure 3](dns-figure03.jpg)

*Figure 3 – `named.conf.options` en cours d'édition : `listen-on` contient `192.168.1.65` (faute de frappe, à corriger en `.56`).*

### 4.5 La zone directe `glsi.local`

La zone est déclarée dans `named.conf.local`, avec son fichier dans `/etc/bind/zones/db.glsi` :

```
zone "glsi.local" {
    type master;
    file "/etc/bind/zones/db.glsi";
};
```

Après correction (adresse `.56`, enregistrement `@ IN A` ajouté qui manquait), la zone est validée et le service redémarré, puis testée avec `nslookup` en désignant le serveur `192.168.1.56` :

```bash
sudo named-checkzone glsi.local /etc/bind/zones/db.glsi
sudo systemctl restart named
nslookup glsi.local 192.168.1.56
nslookup web.glsi.local 192.168.1.56
nslookup -type=mx glsi.local 192.168.1.56
```

`named-checkzone` répond `loaded serial 3` puis `OK`. `glsi.local` se résout en `192.168.1.56`, `web.glsi.local` est un alias (*canonical name*) de `www.glsi.local` (`192.168.1.64`), et le MX est `10 mail.glsi.local.`.

![Figure 4](dns-figure04.jpg)

*Figure 4 – Validation de la zone `glsi.local` et premiers `nslookup`.*

### 4.6 La zone inverse `1.168.192.in-addr.arpa`

La zone inverse est déclarée à la suite, avec son fichier `db.inv` :

```
zone "1.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.inv";
};
```

`named-checkconf` ne renvoie rien (aucune erreur) et `named-checkzone` charge la zone (`loaded serial 2`, `OK`) :

![Figure 5](dns-figure05.jpg)

*Figure 5 – Validation de la configuration et de la zone inverse.*

### 4.7 Tests avec `dig`

`dig` donne plus de détails que `nslookup`. Pour `www.glsi.local`, la réponse est `NOERROR`, avec le drapeau **`aa`** (réponse faisant autorité) et l'adresse `192.168.1.64`. Pour le MX, la réponse indique `10 mail.glsi.local.` et fournit l'adresse de `mail` (`192.168.1.63`) dans la section *Additional*. `dig` avertit que `.local` est réservé au DNS multicast (mDNS) : c'est une raison de plus pour utiliser `moud.lab` dans la suite.

![Figure 6](dns-figure06.jpg)

*Figure 6 – `dig www.glsi.local` : réponse faisant autorité (`aa`), `192.168.1.64`.*

Cette séance a donc permis de valider les bases : installation, ACL, redirecteurs, une zone directe, une zone inverse et les tests avec `nslookup` et `dig`. Le travail du 13 décembre les reprend dans un contexte plus complet (deux serveurs, DHCP, sécurisation), avec un domaine à soi : **`moud.lab`**.

## 5. Préparation de la maquette du 13 décembre

### 5.1 Trois adresses sur la même interface

Pour que la VM unique joue `ns1`, `dhcp` et `srv-web` avec les adresses du sujet, deux **alias** sont ajoutés à `enp0s3` (qui portait déjà `192.168.50.254`) dans `/etc/netplan/00-installer-config.yaml` (sauvegarde dans `/root/00-installer-config.yaml.bak2`) :

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: no
      addresses:
        - 192.168.50.254/24
        - 192.168.50.10/24
        - 192.168.50.20/24
    enps08:
      dhcp4: true
```

(La section `enps08`, avec sa faute de frappe, date des TP précédents et n'a pas été touchée.) Après `netplan generate` (« YAML OK ») et `netplan apply`, `named` et `kea-dhcp4-server` sont redémarrés : les deux sont `active`.

### 5.2 Le PC Windows doit voir le réseau privé hôte

Pour tester depuis Windows, il faut que le PC soit sur le même réseau que la VM. Trois réglages ont été nécessaires :

1. une **adresse secondaire** sur l'adaptateur « VirtualBox Host-Only Ethernet Adapter » (nommé `Ethernet 5`), qui n'avait que `192.168.38.1` :
   ```powershell
   New-NetIPAddress -InterfaceAlias "Ethernet 5" -IPAddress 192.168.50.1 -PrefixLength 24
   ```
2. une règle **NRPT** qui envoie uniquement les noms en `.moud.lab` au serveur `192.168.50.10`, sans toucher au reste de la résolution du PC :
   ```powershell
   Add-DnsClientNrptRule -Namespace ".moud.lab" -NameServers "192.168.50.10"
   ```
3. le passage de l'adaptateur 1 de la VM du mode « Réseau interne » au mode « Réseau privé hôte » (voir 13.2), sans l'éteindre :
   ```powershell
   & "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe" controlvm "UBUNTU" nic1 hostonly "VirtualBox Host-Only Ethernet Adapter"
   ```

Une fois ces réglages faits, les `ping` vers `.254`, `.10` et `.20` répondent, et `arp -a` montre les trois adresses avec **la même adresse MAC** (`08-00-27-3f-94-b7`) : c'est bien une seule machine qui répond pour les trois.

## 6. Partie 1 : cache récursif avec redirecteurs et ACL

### 6.1 Configuration

Sur `ns1`, `/etc/bind/named.conf.options` (sauvegarde `.bak` faite avant) définit une **ACL nommée `lan`**, limite les requêtes et la récursivité à cette ACL, et ajoute les redirecteurs `8.8.8.8` et `1.1.1.1` :

```
acl "lan" { 127.0.0.1; 192.168.1.0/24; 192.168.50.0/24; };

options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.168.1.56; 192.168.50.10; 192.168.50.254; };

    recursion yes;
    allow-query     { lan; };
    allow-recursion { lan; };

    forwarders { 8.8.8.8; 1.1.1.1; };
    dnssec-validation auto;
};
```

| Directive | Rôle |
|---|---|
| `acl "lan"` | regroupe les réseaux de confiance : le bouclage, le réseau domestique (`192.168.1.0/24`, accès SSH) et le réseau du TP (`192.168.50.0/24`) |
| `allow-query { lan; }` | seuls ces réseaux peuvent poser des questions |
| `allow-recursion { lan; }` | seuls ces réseaux peuvent demander au serveur d'aller chercher une réponse ailleurs : un **résolveur ouvert** à tout Internet serait détourné pour des attaques par amplification |
| `forwarders` | le serveur ne parcourt pas lui-même la hiérarchie : il confie la recherche à `8.8.8.8` et `1.1.1.1` |
| `listen-on` | adresses sur lesquelles `named` écoute |

### 6.2 Test : la même requête deux fois

```bash
dig @192.168.1.56 www.ucad.sn | grep -E "status|Query time"
dig @192.168.1.56 www.ucad.sn | grep -E "status|Query time"
```

![Figure 7](dns-figure07.jpg)

*Figure 7 – Première requête : 73 ms ; deuxième requête : 3 ms. Les deux réponses sont `NOERROR`.*

| Requête | `Query time` | Explication |
|---|---|---|
| 1re | **73 ms** | le serveur n'a pas la réponse : il interroge ses redirecteurs, attend, puis mémorise |
| 2e | **3 ms** | la réponse est dans le **cache** de `named` : aucune requête vers l'extérieur |

La seconde réponse est environ **24 fois plus rapide**. Le cache est la raison d'être d'un résolveur local : tous les clients du réseau profitent des recherches des autres, tant que le TTL de l'enregistrement n'est pas écoulé.

## 7. Partie 2 : zone directe `moud.lab`

### 7.1 Déclaration de la zone

Dans `/etc/bind/named.conf.local` :

```
zone "moud.lab" {
    type primary;
    file "/etc/bind/zones/db.moud";
};
```

(Le mot-clé `type primary;` est la forme actuelle de `type master;`, utilisé à la séance du 10 décembre : BIND 9.20 accepte les deux.)

### 7.2 Le fichier de zone

`/etc/bind/zones/db.moud` rassemble toutes les consignes du sujet : SOA, NS, A pour chaque machine, CNAME `ssh` et `novnc` vers `srv-web`, MX et TXT.

![Figure 8](dns-figure08.jpg)

*Figure 8 – `/etc/bind/zones/db.moud` (version initiale, série `2026121301`).*

Quelques choix :

- `$ORIGIN moud.lab.` : les noms sans point final sont complétés avec ce domaine (`ns1` signifie `ns1.moud.lab.`). Les noms **avec** point final (`ns1.moud.lab.`) sont absolus : l'oubli du point final est une faute classique, qui donne `ns1.moud.lab.moud.lab.`.
- Le numéro de série suit la convention `AAAAMMJJNN` (année, mois, jour, numéro de révision du jour) : `2026121301`.
- `client1` et `ns2` ont **la même adresse** (`192.168.50.11`) parce que le clone joue les deux rôles ; de même `srv-web` et `mail` partagent `192.168.50.20`.
- Le MX pointe vers un **nom** (`mail.moud.lab.`), jamais vers une adresse, et ce nom doit avoir un enregistrement A.

### 7.3 Validation avant rechargement

```bash
sudo named-checkconf; echo "named-checkconf : code $?"
sudo named-checkzone moud.lab /etc/bind/zones/db.moud
sudo systemctl restart named
```

`named-checkconf` rend le code **0** (aucune erreur) et `named-checkzone` charge la zone avec la série `2026121301` et répond `OK`. Toujours valider avant de redémarrer : une zone invalide empêche BIND de la charger et fait disparaître le domaine.

### 7.4 Tests avec `dig`

```bash
dig @192.168.50.10 srv-web.moud.lab +noall +comments +answer
dig @192.168.50.10 ssh.moud.lab     +noall +answer
dig @192.168.50.10 novnc.moud.lab   +noall +answer
dig @192.168.50.10 MX  moud.lab     +noall +answer
dig @192.168.50.10 TXT moud.lab     +noall +answer
dig @192.168.50.10 SOA moud.lab     +noall +answer
dig @192.168.50.10 NS  moud.lab     +noall +answer
```

![Figure 9](dns-figure09.jpg)

*Figure 9 – Résultats : A, CNAME, MX, TXT, SOA et NS de `moud.lab`.*

La première réponse est `NOERROR` avec les drapeaux **`qr aa rd ra`** : `aa` confirme que `ns1` répond **avec autorité** pour la zone. Les alias `ssh` et `novnc` renvoient d'abord le CNAME vers `srv-web.moud.lab.`, puis l'adresse `192.168.50.20`.

### 7.5 Depuis le poste Windows

Le PC résout les noms en `.moud.lab` grâce à la règle NRPT (section 5.2). On utilise `Resolve-DnsName`, qui respecte cette règle, alors que `nslookup` l'ignore et interroge le DNS par défaut du PC :

```powershell
Resolve-DnsName srv-web.moud.lab
Resolve-DnsName ssh.moud.lab
```

```
PS> Resolve-DnsName srv-web.moud.lab

Name                 Type   TTL   Section    IPAddress
----                 ----   ---   -------    ---------
srv-web.moud.lab     A      3600  Answer     192.168.50.20

PS> Resolve-DnsName ssh.moud.lab

Name                 Type   TTL   Section    NameHost
----                 ----   ---   -------    --------
ssh.moud.lab         CNAME  3600  Answer     srv-web.moud.lab

Name       : srv-web.moud.lab
QueryType  : A
TTL        : 3600
Section    : Answer
IP4Address : 192.168.50.20

Name                   : moud.lab
QueryType              : SOA
TTL                    : 3600
Section                : Authority
NameAdministrator      : admin.moud.lab
SerialNumber           : 2026121301
TimeToZoneRefresh      : 3600
TimeToZoneFailureRetry : 900
TimeToExpiration       : 604800
DefaultTTL             : 86400
```

Le PC reçoit l'alias, puis l'adresse du nom canonique, puis le SOA de la zone en section *Authority*.

### 7.6 Connexion par nom : SSH

```powershell
ssh mahmoud-talibe@ssh.moud.lab
```

Le client affiche `The authenticity of host 'ssh.moud.lab (192.168.50.20)'` : le nom a bien été résolu en `192.168.50.20` avant la connexion. Après avoir accepté l'empreinte de la clé (`yes`), la session s'ouvre.

![Figure 10](dns-figure10.jpg)

*Figure 10 – `ssh mahmoud-talibe@ssh.moud.lab` : connexion par le nom d'alias.*

### 7.7 Connexion par nom : noVNC

Le service noVNC du TP précédent n'écoute que sur `localhost:6080` de la VM. On l'atteint par un **tunnel SSH**, ouvert vers l'alias `novnc.moud.lab` :

```powershell
ssh -L 6080:localhost:6080 mahmoud-talibe@novnc.moud.lab
```

Le client résout l'alias (`The authenticity of host 'novnc.moud.lab (192.168.50.20)' can't be established`), puis la session s'ouvre ; le message `Last login … from 192.168.50.1` montre que le PC arrive bien par le réseau privé hôte. Tant que cette fenêtre reste ouverte, la page `http://localhost:6080/vnc.html` affiche le bureau de la VM :

![Figure 11](dns-figure11.jpg)

*Figure 11 – Le bureau XFCE de la VM, via noVNC (`localhost:6080/vnc.html`), atteint grâce à `novnc.moud.lab`.*

## 8. Partie 3 : zone inverse `50.168.192.in-addr.arpa`

### 8.1 Fichier de zone et déclaration

`/etc/bind/zones/db.moud.inv` :

```
$TTL 3600
@       IN  SOA ns1.moud.lab. admin.moud.lab. (
                2026121301  ; serial (AAAAMMJJNN)
                3600        ; refresh
                900         ; retry
                604800      ; expire
                86400 )     ; minimum

; --- Serveurs de noms ---
@       IN  NS  ns1.moud.lab.
@       IN  NS  ns2.moud.lab.

; --- Enregistrements PTR (dernier octet de l'adresse) ---
10      IN  PTR ns1.moud.lab.
11      IN  PTR ns2.moud.lab.
20      IN  PTR srv-web.moud.lab.
254     IN  PTR dhcp.moud.lab.
```

Dans ce fichier, la valeur à gauche d'un `PTR` est le **dernier octet** de l'adresse (`10`, `11`, `20`, `254`) : le reste de l'adresse est déjà dans le nom de la zone. La zone est déclarée à la suite de `named.conf.local` :

```
zone "50.168.192.in-addr.arpa" {
    type primary;
    file "/etc/bind/zones/db.moud.inv";
};
```

Elle est validée (`named-checkconf` : code 0 ; `named-checkzone 50.168.192.in-addr.arpa … : OK`, série `2026121301`) avant le redémarrage de `named`.

### 8.2 Tests avec `dig -x`

```bash
dig @192.168.50.10 -x 192.168.50.10  +noall +comments +answer
dig @192.168.50.10 -x 192.168.50.11  +noall +answer
dig @192.168.50.10 -x 192.168.50.20  +noall +answer
dig @192.168.50.10 -x 192.168.50.254 +noall +answer
dig @192.168.50.10 -x 192.168.50.99  +noall +comments
```

![Figure 12](dns-figure12.jpg)

*Figure 12 – Résolution inverse : quatre PTR trouvés, et `NXDOMAIN` pour l'adresse sans enregistrement.*

| Adresse | Réponse |
|---|---|
| `192.168.50.10` | `ns1.moud.lab.` (statut `NOERROR`, drapeau `aa`) |
| `192.168.50.11` | `ns2.moud.lab.` |
| `192.168.50.20` | `srv-web.moud.lab.` |
| `192.168.50.254` | `dhcp.moud.lab.` |
| `192.168.50.99` | **`NXDOMAIN`** (avec `aa` : le serveur affirme que ce PTR n'existe pas) |

Dans la réponse `NXDOMAIN`, la section *Authority* contient le SOA de la zone, ce qui permet de mettre ce résultat négatif en cache pendant la durée du champ `minimum`.

## 9. Partie 4 : intégration avec Kea (DHCP)

### 9.1 Faire distribuer le DNS et le domaine par Kea

Jusqu'ici Kea distribuait des DNS publics (`1.1.1.1, 8.8.8.8`) et le domaine `lab.local` (TP Kea). Il doit maintenant distribuer **les DNS du TP** et le domaine `moud.lab`. Trois options sont concernées dans `/etc/kea/kea-dhcp4.conf` :

| Option DHCP | Valeur | Rôle |
|---|---|---|
| `domain-name-servers` (6) | `192.168.50.10, 192.168.50.11` | les serveurs DNS que le client doit interroger (`ns1` puis `ns2`) |
| `domain-name` (15) | `moud.lab` | le domaine du client |
| `domain-search` (119) | `moud.lab` | le **domaine de recherche** : il permet de taper `srv-web` au lieu de `srv-web.moud.lab` |

L'option 119 n'existait pas dans la configuration précédente : c'est elle qui rend possible le `ping srv-web` en nom court demandé par le sujet.

```bash
sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.bak-dns
sudo sed -i '44s/.*/          { "name": "domain-name-servers", "data": "192.168.50.10, 192.168.50.11" },/' /etc/kea/kea-dhcp4.conf
sudo sed -i '45s/.*/          { "name": "domain-name", "data": "moud.lab" },\n          { "name": "domain-search", "data": "moud.lab" }/' /etc/kea/kea-dhcp4.conf
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf; echo "kea-dhcp4 -t : code $?"
sudo systemctl restart kea-dhcp4-server
systemctl is-active kea-dhcp4-server
```

Les lignes à modifier (44 et 45) ont d'abord été repérées avec `grep -n`, pour ne pas casser le JSON. Résultat :

![Figure 13](dns-figure13.jpg)

*Figure 13 – Bloc `option-data` de Kea après modification (la virgule suit `domain-name`, pas `domain-search`, dernier élément).*

`kea-dhcp4 -t` renvoie **code 0** (le sous-réseau `192.168.50.0/24` est bien chargé) et le service est `active`.

### 9.2 Création du client : un clone lié

Le sujet demande un `client1` obtenant son adresse par DHCP. Il n'y avait plus de seconde VM (le clone du TP Kea avait été supprimé). Il faut donc en recréer une, et c'est le même clone qui servira de `ns2` à la partie suivante.

**Premier essai : clone complet.** Le serveur est éteint (VirtualBox ne clone pas une VM allumée), puis :

```powershell
$vb = "C:\Program Files\Oracle\VirtualBox\VBoxManage.exe"
& $vb clonevm "UBUNTU" --name "ns2-client1" --mode machine --register
```

```
0%...10%...20%...30%...40%...50%...60%...70%...80%...VBOX_E_FILE_ERROR
VBoxManage.exe: error: Could not create the clone medium '...\ns2-client1.vdi' (VERR_DISK_FULL)
```

Le disque `C:` du PC (22,8 Go libres) ne peut pas contenir une seconde copie complète du disque de la VM : la copie échoue à 80 %. Aucune VM n'est créée.

**Solution : un clone lié.** Il ne copie pas le disque : il le partage avec la VM d'origine, à partir d'un **instantané**, et ne stocke que ses propres différences. Il reste une machine à part entière, avec ses propres adresses MAC, son système et son nom.

```powershell
& $vb snapshot "UBUNTU" take "base-dns" --description "Etat avant clone ns2-client1"
& $vb clonevm "UBUNTU" --snapshot "base-dns" --options link --name "ns2-client1" --mode machine --register
& $vb modifyvm "ns2-client1" --nic1 intnet --intnet1 isolee --nic2 none
```

La dernière commande est essentielle : elle met le clone, **pour son premier démarrage**, sur un réseau interne isolé (`isolee`), et supprime son adaptateur 2. La raison est expliquée en 9.3. L'instantané `base-dns` ne doit pas être supprimé tant que le clone existe.

### 9.3 Premier démarrage : le clone se prend pour le serveur

Un clone est une photocopie : il a hérité de la configuration réseau du serveur, y compris ses **adresses statiques**. Au premier démarrage, `ip a` montre `192.168.50.254`, `192.168.50.10` et `192.168.50.20` sur son `enp0s3`, ainsi que la MAC propre au clone `08:00:27:6e:63:6d` :

![Figure 14](dns-figure14.jpg)

*Figure 14 – Le clone vient de démarrer : il porte les trois adresses du serveur. Seule sa MAC (`08:00:27:6e:63:6d`) est nouvelle.*

Branché sur le même réseau que le serveur, il aurait créé des conflits d'adresses. C'est pourquoi il démarre isolé. On le corrige depuis sa console :

```bash
sudo hostnamectl set-hostname ns2
sudo systemctl disable --now kea-dhcp4-server kea-ctrl-agent mariadb named
sudo sed -i 's/dhcp4: no/dhcp4: true/; /192.168.50/d; /addresses:/d' /etc/netplan/00-installer-config.yaml
sudo cat /etc/netplan/00-installer-config.yaml
sudo netplan apply
ip -br a
```

| Commande | But |
|---|---|
| `hostnamectl set-hostname ns2` | le clone s'appelait comme le serveur |
| `systemctl disable --now …` | arrêter et désactiver Kea, MariaDB et `named` : ils ne doivent tourner que sur le serveur, `named` sera reconfiguré en secondaire à la partie suivante |
| `sed … netplan` | supprimer les trois adresses fixes et passer `enp0s3` en DHCP |

Après `netplan apply`, `enp0s3` est en DHCP et ne porte plus que son adresse IPv6 locale (`fe80::a00:27ff:fe6e:636d/64`) : isolé, il n'a aucune adresse IPv4, ce qui est voulu.

```yaml
# /etc/netplan/00-installer-config.yaml (clone, après correction)
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true

    enps08:
      dhcp4: true
```

Deux fautes de frappe sans conséquence ont eu lieu pendant cette séance : `isc-dhcp=server` au lieu de `isc-dhcp-server` (l'arrêt de cette unité a échoué, mais les messages `Removed …` montrent que `kea-dhcp4-server`, `kea-ctrl-agent`, `mariadb` et `named` ont bien été désactivés), et une première commande `sed` mal écrite (`option inconnue pour « s »`), refaite correctement.

### 9.4 Réservation par MAC, puis rebranchement

Pour que le clone ait toujours `192.168.50.11` (l'adresse de `ns2` dans la zone), la réservation du TP Kea est modifiée : elle visait l'ancien clone supprimé (`08:00:27:8c:a7:6c`, `192.168.50.50`). Sur le **serveur** :

```bash
sudo sed -i 's/08:00:27:8c:a7:6c/08:00:27:6e:63:6d/; s/192\.168\.50\.50/192.168.50.11/; s/client-reserve/client1/' /etc/kea/kea-dhcp4.conf
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
```

La réservation devient :

```json
"reservations": [
  {
    "hw-address": "08:00:27:6e:63:6d",
    "ip-address": "192.168.50.11",
    "hostname": "client1"
  }
]
```

Puis le clone est rebranché sur le réseau privé hôte, **sans l'éteindre**, depuis PowerShell :

```powershell
& $vb controlvm "ns2-client1" nic1 hostonly "VirtualBox Host-Only Ethernet Adapter"
```

Dans la console du clone, `sudo netplan apply` relance la demande DHCP. L'adresse `192.168.50.11` est hors du pool (`.100` à `.200`) : seule la **réservation** peut la lui donner, ce qui prouve qu'elle fonctionne.

### 9.5 Vérification sur le client

Connecté en SSH au clone (`ssh mahmoud-talibe@192.168.50.11`) :

```bash
hostname
ip -br a show enp0s3
nmcli -f DHCP4.OPTION device show enp0s3 | grep -E 'ip_address|domain_name|domain_search|routers'
```

Résultat : `ns2`, `192.168.50.11/24`, et les options reçues de Kea :

```
domain_name         = moud.lab
domain_name_servers = 192.168.50.10 192.168.50.11
domain_search       = moud.lab
ip_address          = 192.168.50.11
routers             = 192.168.50.254
```

Les options sont donc bien distribuées. Mais le test final du sujet échoue d'abord :

![Figure 15](dns-figure15.jpg)

*Figure 15 – Les options DHCP sont bonnes, mais `ping srv-web` répond « Nom ou service inconnu » alors que `dig -x 192.168.50.20` fonctionne.*

**Diagnostic.** NetworkManager avait bien reçu les bons DNS (`nmcli device show` : `IP4.DNS` = `.10` et `.11`, `IP4.DOMAIN` = `moud.lab`). Mais `/etc/resolv.conf`, le fichier réellement lu par les programmes, était un **fichier ordinaire figé**, hérité de la VM d'origine (séance du 10 décembre) :

```
nameserver 192.168.1.56
search glsi.local
options edns0 trust-ad
```

Le domaine de recherche était donc `glsi.local`, et `srv-web` devenait `srv-web.glsi.local`, qui n'existe pas. Le nom complet `srv-web.moud.lab` fonctionnait, puisqu'il ne dépend pas du domaine de recherche. (Le serveur `192.168.1.56` répondait quand même, probablement parce que le clone l'atteint par sa passerelle `192.168.50.254`, qui est le serveur lui-même.)

**Première tentative (échec instructif).** Ce fichier est mis de côté et NetworkManager redémarré, pour qu'il écrive le sien :

```bash
sudo mv /etc/resolv.conf /root/resolv.conf.bak
sudo systemctl restart NetworkManager
```

Il ne recrée rien. Son fichier de travail `/run/NetworkManager/resolv.conf` contient `nameserver 127.0.0.53` : NetworkManager est configuré (`/usr/lib/NetworkManager/conf.d/10-dns-resolved.conf`) pour passer par `systemd-resolved`, **qui n'est pas actif** sur cette machine (`systemctl is-active` répond `inactive`, et `resolvectl` se plaint de `dbus-org.freedesktop.resolve1.service` introuvable). Personne n'écoute en `127.0.0.53`.

**Correction.** Le clone n'ayant pas accès à Internet, on évite d'installer quoi que ce soit : on demande à NetworkManager d'écrire lui-même les DNS reçus de Kea.

```bash
printf '[main]\ndns=default\n' | sudo tee /etc/NetworkManager/conf.d/90-dns-default.conf
sudo systemctl restart NetworkManager
sudo ln -sf /run/NetworkManager/resolv.conf /etc/resolv.conf
sudo nmcli general reload dns-full
cat /etc/resolv.conf
```

```
# Generated by NetworkManager
search moud.lab
nameserver 192.168.50.10
nameserver 192.168.50.11
```

Le `ping srv-web` fonctionne alors, mais `dig` répond **`parse of /etc/resolv.conf failed`** (voir 13.8) : il n'accepte pas ce fichier lorsqu'il est un lien. Le lien est donc remplacé par une copie ordinaire du même contenu :

```bash
sudo cp --remove-destination /run/NetworkManager/resolv.conf /etc/resolv.conf
```

![Figure 16](dns-figure16.jpg)

*Figure 16 – Résultat final : `ns2`, `192.168.50.11/24`, options DHCP, `resolv.conf` correct, `ping srv-web` (nom court) répond depuis `192.168.50.20`, `dig +search` et `dig -x` fonctionnent.*

```
PING srv-web.moud.lab (192.168.50.20) 56(84) bytes of data.
64 bytes from srv-web.moud.lab (192.168.50.20): icmp_seq=1 ttl=64 time=6.79 ms
64 bytes from srv-web.moud.lab (192.168.50.20): icmp_seq=2 ttl=64 time=5.41 ms
```

Le `ping` affiche le nom complet `srv-web.moud.lab` : le domaine de recherche distribué par Kea a bien été appliqué. La partie 4 est validée.

## 10. Partie 5 : serveur secondaire `ns2`

### 10.1 Principe

```
   ns1 (primaire)                                   ns2 (secondaire)
   192.168.50.10                                    192.168.50.11
┌────────────────────┐   1. NOTIFY  (« j'ai changé ») ┌─────────────────────┐
│ type primary       │───────────────────────────────►│ type secondary      │
│ notify yes         │   2. SOA ? (série plus grande ?)│ primaries { .10; }  │
│ also-notify { .11 }│◄───────────────────────────────│                     │
│ allow-transfer     │   3. AXFR (copie de la zone)   │ file « …/db.moud »  │
│  { .11 }           │───────────────────────────────►│ (copie dans le cache)│
└────────────────────┘                                └─────────────────────┘
```

### 10.2 Configuration

**Sur ns1**, chaque zone `primary` reçoit trois lignes (insérées après `type primary;`) : `allow-transfer` (qui peut copier la zone), `also-notify` (qui prévenir à chaque changement) et `notify yes;` :

```bash
sudo cp /etc/bind/named.conf.local /etc/bind/named.conf.local.bak-p5
sudo sed -i '/type primary;/a\    allow-transfer { 192.168.50.11; };\n    also-notify { 192.168.50.11; };\n    notify yes;' /etc/bind/named.conf.local
sudo named-checkconf; echo "named-checkconf : code $?"
sudo systemctl restart named
```

**Sur ns2**, on remplace les fichiers hérités du serveur : `named.conf.options` (écoute sur `.11`, pas de récursivité, requêtes limitées au LAN) et `named.conf.local` (deux zones `secondary`, copiées depuis `192.168.50.10`) :

```
# /etc/bind/named.conf.options  (ns2)
acl "lan" { 127.0.0.1; 192.168.1.0/24; 192.168.50.0/24; };
options {
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.168.50.11; };
    recursion no;
    allow-query { lan; };
    dnssec-validation auto;
};
```

```
# /etc/bind/named.conf.local  (ns2)
zone "moud.lab" {
    type secondary;
    primaries { 192.168.50.10; };
    file "/var/cache/bind/db.moud";
};

zone "50.168.192.in-addr.arpa" {
    type secondary;
    primaries { 192.168.50.10; };
    file "/var/cache/bind/db.moud.inv";
};
```

Le secondaire n'a **aucun fichier de zone écrit à la main** : il reçoit la zone et l'enregistre dans `/var/cache/bind/`, dossier où `named` a le droit d'écrire (AppArmor). Puis :

```bash
sudo named-checkconf; echo "named-checkconf : code $?"
sudo systemctl enable --now named
systemctl is-active named
```

### 10.3 Premier transfert

Dans le journal de `ns2`, les deux zones sont transférées à 17:04:59 :

```
zone moud.lab/IN: Transfer started.
transfer of 'moud.lab/IN' from 192.168.50.10#53: connected using 192.168.50.10#53
zone moud.lab/IN: transferred serial 2026121301
transfer of 'moud.lab/IN' from 192.168.50.10#53: Transfer status: success
transfer of 'moud.lab/IN' … Transfer completed: 1 messages, 15 records, 403 bytes, 0.022 secs (serial 2026121301)
zone 50.168.192.in-addr.arpa/IN: transferred serial 2026121301
transfer of '50.168.192.in-addr.arpa/IN' … Transfer status: success
transfer of '50.168.192.in-addr.arpa/IN' … Transfer completed: 1 messages, 8 records, 256 bytes (serial 2026121301)
zone moud.lab/IN: sending notifies (serial 2026121301)
```

Les deux fichiers `db.moud` (663 octets) et `db.moud.inv` (460 octets) sont apparus dans `/var/cache/bind/`. Interrogé directement, `ns2` répond avec le drapeau **`aa`** (il fait autorité) et la série `2026121301`. Le nom `www.moud.lab`, pas encore créé, renvoie `NXDOMAIN` : c'est l'état « avant » de l'expérience suivante.

![Figure 17](dns-figure17.jpg)

*Figure 17 – `ns2` : fichiers de zone reçus, SOA `2026121301` avec `aa`, `www.moud.lab` inconnu (`NXDOMAIN`).*

### 10.4 Modifier la zone et vérifier la propagation

Sur `ns1`, on ajoute l'enregistrement `www`, et surtout on **incrémente le numéro de série** (`2026121301` devient `2026121302`) : sans cela, `ns2` considère que la zone n'a pas changé.

```bash
sudo sed -i 's/2026121301/2026121302/' /etc/bind/zones/db.moud
printf '\nwww     IN  A   192.168.50.20\n' | sudo tee -a /etc/bind/zones/db.moud
sudo named-checkzone moud.lab /etc/bind/zones/db.moud
sudo rndc reload moud.lab
dig @192.168.50.10 moud.lab SOA +short
```

`named-checkzone` valide (`OK`, série `2026121302`), `rndc reload` répond `zone reload queued`, et `ns1` annonce bien la série `2026121302`.

**Incident : la propagation n'a pas eu lieu.** Interrogé juste après, `ns2` renvoyait encore la série `…01` et `www.moud.lab` en `NXDOMAIN`. Son journal en donne la raison :

```
17:08:21  client 192.168.50.254#35860: received notify for zone 'moud.lab'
17:08:21  zone moud.lab/IN: refused notify from non-primary: 192.168.50.254#35860
```

`ns1` a bien envoyé le NOTIFY, mais **depuis `192.168.50.254`**. La VM porte trois adresses sur `enp0s3`, et BIND a choisi la première comme adresse source. Or `ns2` n'accepte de notifications que de son primaire déclaré, `192.168.50.10`, et a donc refusé celle-ci.

**Correction.** On impose à `ns1` d'envoyer ses notifications depuis la bonne adresse, avec `notify-source` dans `named.conf.options` (après `options {`) :

```bash
sudo sed -i '/^options {/a\    notify-source 192.168.50.10;' /etc/bind/named.conf.options
sudo named-checkconf; echo "named-checkconf : code $?"
sudo systemctl restart named
sudo rndc notify moud.lab
sudo rndc notify 50.168.192.in-addr.arpa
```

Les deux `rndc notify` répondent `zone notify queued`. Cette fois, le journal de `ns2` montre la chaîne complète :

```
17:10:50  client 192.168.50.10#36609: received notify for zone 'moud.lab'
17:10:50  zone moud.lab/IN: notify from 192.168.50.10#36609: serial 2026121302
17:10:50  zone moud.lab/IN: transferred serial 2026121302
17:10:50  transfer of 'moud.lab/IN' from 192.168.50.10#53: Transfer status: success
17:10:50  zone 50.168.192.in-addr.arpa/IN: notify from 192.168.50.10#50027: zone is up to date
```

(La zone inverse, elle, n'avait pas changé : « zone is up to date ».)

![Figure 18](dns-figure18.jpg)

*Figure 18 – Journal de `ns2` : NOTIFY refusé depuis `.254` (17:08:21), puis NOTIFY accepté depuis `.10` et transfert de la série `2026121302` (17:10:50). En haut : SOA `2026121302` et `www.moud.lab → 192.168.50.20` avec `aa`.*

La propagation est démontrée : `ns2` sert la nouvelle série et le nouvel enregistrement `www`, sans intervention sur `ns2`.

### 10.5 Tentatives de transfert de zone (AXFR)

**Depuis `ns2`** (adresse autorisée à ce stade, `192.168.50.11`) : le transfert réussit et affiche toute la zone, dont le nouvel enregistrement `www`, encadrée par le SOA (série `2026121302`) au début et à la fin, comme le veut le protocole.

```bash
dig @192.168.50.10 moud.lab AXFR +noall +answer
```

![Figure 19](dns-figure19.jpg)

*Figure 19 – AXFR de `moud.lab` depuis `ns2` : la zone complète (SOA, MX, TXT, NS, A, CNAME…).*

**Depuis une adresse non autorisée.** Le « client » du sujet est ici le clone, qui est aussi `ns2` : il est donc autorisé. Pour simuler un client quelconque, la requête est lancée depuis le serveur avec une **adresse source qui n'est pas dans `allow-transfer`**, `192.168.50.20` (`-b`) :

```bash
dig -b 192.168.50.20 @192.168.50.10 moud.lab AXFR
```

```
; Transfer failed.
```

Le serveur refuse : sans autorisation, un client ne peut pas copier la zone. La trace côté serveur est détaillée en 11.4.

### 10.6 Arrêt de `ns1` : la résolution continue-t-elle ?

Sur le serveur, `ns1` est arrêté :

```bash
sudo systemctl stop named
systemctl is-active named        # inactive
```

Depuis `ns2` / `client1` :

```bash
dig @192.168.50.10 srv-web.moud.lab +time=2 +tries=1 | grep -iE 'refused|timed out|no servers|connection'
dig @192.168.50.11 srv-web.moud.lab +noall +comments +answer
ping -c 2 srv-web
dig +search srv-web +short
```

```
;; communications error to 192.168.50.10#53: connection refused
;; no servers could be reached
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 48606
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
srv-web.moud.lab.       3600    IN      A       192.168.50.20

PING srv-web.moud.lab (192.168.50.20) 56(84) bytes of data.
64 bytes from srv-web.moud.lab (192.168.50.20): icmp_seq=1 ttl=64 time=3.24 ms
64 bytes from srv-web.moud.lab (192.168.50.20): icmp_seq=2 ttl=64 time=1.51 ms
2 packets transmitted, 2 received, 0% packet loss

;; communications error to 192.168.50.10#53: connection refused
;; communications error to 192.168.50.10#53: timed out
;; communications error to 192.168.50.10#53: connection refused
192.168.50.20
```

| Observation | Explication |
|---|---|
| `ns1` ne répond plus (`connection refused`) | il est bien arrêté |
| `ns2` répond `NOERROR` avec **`aa`** | il détient une copie complète de la zone et fait autorité, sans avoir besoin de `ns1` |
| `ping srv-web` et `dig +search` réussissent | le client connaît les deux DNS (`resolv.conf`, fournis par Kea) : il essaie `ns1`, échoue, puis passe à `ns2`. Les lignes `communications error` du dernier `dig` sont ces tentatives ratées sur `ns1` |

C'est tout l'intérêt d'un secondaire : tant que `expire` (7 jours dans le SOA) n'est pas écoulé, `ns2` continue de répondre même si `ns1` reste hors service. `ns1` est ensuite relancé (`sudo systemctl start named`).

## 11. Partie 6 : sécurisation

### 11.1 Protéger le transfert de zone avec une clé TSIG

Jusqu'ici `ns1` autorisait le transfert **par adresse IP** (`allow-transfer { 192.168.50.11; }`). Or une adresse IP se usurpe facilement. On remplace cette règle par une **clé secrète partagée** : seul qui connaît la clé peut obtenir la zone.

**Sur ns1 : créer la clé et exiger sa présence.**

```bash
sudo tsig-keygen -a hmac-sha256 moud-transfer-key | sudo tee /etc/bind/transfer.key > /dev/null
sudo chown root:bind /etc/bind/transfer.key
sudo chmod 640 /etc/bind/transfer.key
sudo cp /etc/bind/named.conf.local /etc/bind/named.conf.local.bak-tsig
sudo sed -i '1i include "/etc/bind/transfer.key";' /etc/bind/named.conf.local
sudo sed -i 's/allow-transfer { 192.168.50.11; };/allow-transfer { key moud-transfer-key; };/' /etc/bind/named.conf.local
sudo named-checkconf; echo "named-checkconf : code $?"
sudo systemctl restart named
```

Le fichier de clé (le secret est masqué ici) :

```
key "moud-transfer-key" {
        algorithm hmac-sha256;
        secret "********";
};
```

Il appartient à `root:bind` avec les droits `640` (`-rw-r-----`) : `named` peut le lire, les autres utilisateurs non. La clé est ensuite copiée vers `ns2` (`scp`, mot de passe de `ns2`).

![Figure 20](dns-figure20.jpg)

*Figure 20 – Clé TSIG (secret masqué) et `named.conf.local` de `ns1` : `include` de la clé, `allow-transfer { key moud-transfer-key; }` dans les deux zones, `named-checkconf` code 0, service actif, copie de la clé vers `ns2`.*

(Le même fichier contient encore les zones des TP précédents : `moud.sn`, `ucad.sn`, `esp.sn`, `glsi.local` et `1.168.192.in-addr.arpa`. Elles ne concernent pas ce TP ; voir 11.2 pour leur protection.)

**Sur ns2 : installer la clé et l'utiliser avec ns1.**

```bash
sudo install -m 640 -o root -g bind /tmp/transfer.key /etc/bind/transfer.key
sudo rm /tmp/transfer.key
sudo cp /etc/bind/named.conf.local /etc/bind/named.conf.local.bak-tsig
sudo sed -i '1i include "/etc/bind/transfer.key";' /etc/bind/named.conf.local
sudo tee -a /etc/bind/named.conf.local > /dev/null <<'EOF'

server 192.168.50.10 {
    keys { moud-transfer-key; };
};
EOF
sudo named-checkconf; echo "named-checkconf : code $?"
sudo systemctl restart named
sudo rndc retransfer moud.lab
```

Le bloc `server 192.168.50.10 { keys { … }; }` dit à `ns2` : « quand tu parles à ce serveur, signe tes requêtes avec cette clé ». `named-checkconf` rend le code 0.

**Incident : le transfert échoue à cause de l'heure** (voir 13.6). Après `rndc retransfer`, `ns2` n'affichait **aucune ligne de transfert**. Les journaux ont donné la cause, des deux côtés :

```
# ns1 (serveur) :
request has invalid signature: TSIG moud-transfer-key: tsig verify failure (BADTIME)
# ns2 :
zone moud.lab/IN: refresh: failure trying primary 192.168.50.10#53 (source 0.0.0.0#0): clocks are unsynchronized
```

Une signature TSIG contient l'heure. Elle est refusée au-delà de **5 minutes** d'écart (`BADTIME`) : c'est ce qui empêche de rejouer une ancienne requête interceptée. Or l'horloge de la VM serveur affichait `17:12:39` quand celle de `ns2` affichait `17:25:05`, soit **12 minutes de retard**. La clé et la configuration étaient correctes : seul l'horloge posait problème. Une fois l'heure du serveur recalée (`sudo date -s "…"`, puis redémarrage de `named`), le transfert réussit :

```
zone moud.lab/IN: Transfer started.
transfer of 'moud.lab/IN' from 192.168.50.10#53: connected using 192.168.50.10#53 TSIG moud-transfer-key
zone moud.lab/IN: transferred serial 2026121302: TSIG 'moud-transfer-key'
transfer of 'moud.lab/IN' from 192.168.50.10#53: Transfer status: success
transfer of 'moud.lab/IN' from 192.168.50.10#53: Transfer completed: 1 messages, 16 records, 513 bytes, 0.019 secs (serial 2026121302)
zone moud.lab/IN: sending notifies (serial 2026121302)
```

La mention **`TSIG moud-transfer-key`** montre que le transfert est maintenant authentifié par la clé.

**Preuve que c'est la clé, et non l'adresse IP, qui autorise.** Depuis le serveur :

```bash
dig @192.168.50.10 moud.lab AXFR                        # sans clé
dig @192.168.50.10 moud.lab AXFR -k ~/transfer.key      # avec clé (copie lisible du fichier)
```

```
; Transfer failed.                                      ← sans clé : refusé
moud.lab.   3600  IN  SOA  ns1.moud.lab. admin.moud.lab. 2026121302 3600 900 604800 86400
moud.lab.   3600  IN  MX   10 mail.moud.lab.            ← avec clé : la zone arrive
moud.lab.   3600  IN  TXT  "v=spf1 mx -all"
moud.lab.   3600  IN  TXT  "TP DNS - moud.lab - L3 GLSI ESP/UCAD"
moud.lab.   3600  IN  NS   ns1.moud.lab.
moud.lab.   3600  IN  NS   ns2.moud.lab.
```

(`dig` n'a pas pu lire directement `/etc/bind/transfer.key` : « Couldn't read key … permission denied », même avec `sudo`. Voir 13.10 : on lui a donné une copie temporaire, supprimée juste après.) La même machine, avec la même adresse IP, est donc refusée sans la clé et acceptée avec elle.

### 11.2 Masquer la version de BIND

Par défaut, `named` révèle sa version à quiconque la demande (classe `CHAOS`, nom `version.bind`). Un attaquant peut alors chercher les failles connues de cette version précise.

```bash
dig @192.168.50.10 version.bind chaos txt +short       # avant
sudo sed -i '/^options {/a\    version "none";\n    allow-transfer { none; };' /etc/bind/named.conf.options
sudo named-checkconf; echo "named-checkconf : code $?"
sudo systemctl restart named
dig @192.168.50.10 version.bind chaos txt +short       # après
```

| | `ns1` (192.168.50.10) | `ns2` (192.168.50.11) |
|---|---|---|
| Avant | `"9.20.11-1ubuntu2.4-Ubuntu"` | `"9.20.11-1ubuntu2.4-Ubuntu"` |
| Après | **`"none"`** | **`"none"`** |

Le même `sed` a ajouté `allow-transfer { none; };` **au niveau global**, sur `ns1`. Cette règle s'applique à toute zone qui n'a pas la sienne : sans elle, les anciennes zones des TP précédents (`ucad.sn`, `esp.sn`, `glsi.local`…) autorisaient le transfert à n'importe qui, puisque la valeur par défaut de BIND est « tout le monde ». Les zones `moud.lab` et `50.168.192.in-addr.arpa`, elles, gardent leur règle propre (la clé TSIG).

### 11.3 Filtrer le port 53 (TCP et UDP) avec `ufw`

Le DNS utilise le port **53 en UDP** pour les requêtes courantes, et **en TCP** pour les transferts de zone et les grosses réponses : il faut filtrer les deux. Le pare-feu `ufw` est configuré sur `ns1` : on autorise d'abord ce qui doit passer, puis on active, pour ne pas se couper de la machine.

```bash
sudo ufw allow from 192.168.1.0/24  to any port 22 proto tcp     # SSH depuis le réseau domestique
sudo ufw allow from 192.168.50.0/24 to any port 22 proto tcp     # SSH depuis le réseau du TP
sudo ufw allow from 192.168.1.0/24  to any port 53 proto tcp
sudo ufw allow from 192.168.1.0/24  to any port 53 proto udp
sudo ufw allow from 192.168.50.0/24 to any port 53 proto tcp
sudo ufw allow from 192.168.50.0/24 to any port 53 proto udp
sudo ufw allow 67/udp                                            # DHCP (Kea)
sudo ufw logging on
sudo ufw --force enable
```

Le pare-feu est actif et lancé au démarrage. Le port 67 est laissé ouvert pour ne pas couper Kea.

**Découverte : le port 53 était déjà ouvert à tout le monde.** `ufw status numbered` montrait des règles héritées des TP précédents, dont **`[1] 53 ALLOW IN Anywhere`** (et sa version IPv6), qui annulait l'effet des règles « réseau local seulement » : toute adresse pouvait joindre le port 53. S'y ajoutaient `80`, `Apache` et `Nginx Full`, laissés tels quels car sans rapport avec ce TP.

**Test : un paquet filtré est jeté en silence.** Une règle de refus temporaire vise `ns2` (`192.168.50.11`) :

```bash
sudo ufw insert 1 deny from 192.168.50.11 to any port 53
```

Depuis `ns2` :

```
$ dig @192.168.50.10 srv-web.moud.lab +time=2 +tries=1
;; communications error to 192.168.50.10#53: timed out
;; no servers could be reached
```

C'est la différence avec un refus de `named` (`REFUSED`, vu en 10.5) : ici le serveur **ne répond rien**, la requête n'arrive même pas jusqu'à lui.

**Nettoyage et résultat.** La règle de test est supprimée, ainsi que la règle `53 ALLOW Anywhere` en IPv4 et IPv6 :

```bash
sudo ufw --force delete 1
sudo ufw delete allow 53
sudo ufw status numbered
```

```
[ 1] 80                         ALLOW IN    Anywhere
[ 2] Apache                     ALLOW IN    Anywhere
[ 3] Nginx Full                 ALLOW IN    Anywhere
[ 4] 22/tcp                     ALLOW IN    192.168.1.0/24
[ 5] 22/tcp                     ALLOW IN    192.168.50.0/24
[ 6] 53/tcp                     ALLOW IN    192.168.1.0/24
[ 7] 53/udp                     ALLOW IN    192.168.1.0/24
[ 8] 53/tcp                     ALLOW IN    192.168.50.0/24
[ 9] 53/udp                     ALLOW IN    192.168.50.0/24
[10] 67/udp                     ALLOW IN    Anywhere
 …  (même chose en IPv6 pour 80, Apache, Nginx Full et 67/udp)
```

Le port 53 n'est donc plus accessible qu'à `192.168.1.0/24` et `192.168.50.0/24`. Vérification : depuis `ns2` (réseau autorisé), `dig @192.168.50.10 srv-web.moud.lab +short` renvoie `192.168.50.20` et le SOA indique `2026121302`. Côté serveur, `ss -lntup | grep ':53 '` montre `named` en écoute, **TCP et UDP**, sur `192.168.50.10`, `192.168.50.254`, `192.168.1.56`, `127.0.0.1` et `::1`.

Ce pare-feu protège `ns1` ; `ns2` n'a pas été filtré (limite du TP, voir la section 15).

### 11.4 Analyser les journaux

Par défaut, `named` écrit dans le journal du système. On ajoute un fichier dédié `/var/log/named/named.log` (rotation sur 3 fichiers de 5 Mo) qui reçoit les requêtes, les notifications, les transferts sortants et les événements de sécurité :

```
logging {
    channel named_file {
        file "/var/log/named/named.log" versions 3 size 5m;
        severity info;
        print-time yes;
        print-severity yes;
        print-category yes;
    };
    category default  { named_file; default_syslog; };
    category queries  { named_file; };
    category xfer-out { named_file; };
    category notify   { named_file; };
    category security { named_file; };
};
```

```bash
sudo mkdir -p /var/log/named
sudo chown bind:bind /var/log/named
sudo named-checkconf; echo "named-checkconf : code $?"      # code 0
sudo systemctl restart named
sudo rndc querylog on
dig @192.168.50.10 srv-web.moud.lab +short
dig @192.168.50.10 ssh.moud.lab +short
dig -b 192.168.50.20 @192.168.50.10 moud.lab AXFR
sudo tail -15 /var/log/named/named.log
```

Le fichier `named.log` (propriétaire `bind`) apparaît. Extrait pertinent :

```
13-Dec-2026 17:37:12.178 general: info: received control channel command 'querylog on'
13-Dec-2026 17:37:12.216 queries: info: client @0x7a76f8d39000 192.168.50.254#52884 (srv-web.moud.lab): query: srv-web.moud.lab IN A +E(0)K (192.168.50.10)
13-Dec-2026 17:37:12.258 queries: info: client @0x7a76f7c2a000 192.168.50.254#36350 (ssh.moud.lab): query: ssh.moud.lab IN A +E(0)K (192.168.50.10)
13-Dec-2026 17:37:12.309 queries: info: client @0x7a76f8d3ac00 192.168.50.20#36553 (moud.lab): query: moud.lab IN AXFR -E(0)TK (192.168.50.10)
13-Dec-2026 17:37:12.309 security: error: client @0x7a76f8d3ac00 192.168.50.20#36553 (moud.lab): zone transfer 'moud.lab/AXFR/IN' denied
```

**Comment lire une ligne de requête** : date et heure ; **catégorie** (`queries`, `security`) ; niveau ; **adresse et port du client** (`192.168.50.254#52884`) ; nom demandé ; classe et **type** (`IN A`, `IN AXFR`) ; drapeaux (`+` : récursivité demandée, `E(0)` : EDNS, `T` : TCP, `K` : cookie DNS) ; adresse du serveur interrogé entre parenthèses. L'AXFR passe en **TCP** (`T`) et provient de `192.168.50.20`, une adresse non autorisée : la ligne `security: error … denied` en est la conséquence directe.

Le journal contient aussi du « bruit » sans gravité : des lignes `lame-servers: network unreachable resolving './NS/IN': 2001:…` (le serveur essaie de joindre des serveurs racine en IPv6, et la VM n'a pas de route IPv6 vers Internet) et `managed-keys-zone: Key … is now trusted` (mise à jour des clés DNSSEC de la racine).

Les journaux ont aussi servi à **diagnostiquer** les incidents du TP :

| Message | Où | Ce qu'il révèle |
|---|---|---|
| `refused notify from non-primary: 192.168.50.254` | `ns2` | le NOTIFY venait de la mauvaise adresse source (13.9) |
| `tsig verify failure (BADTIME)` | `ns1` | horloges décalées de plus de 5 min (13.6) |
| `clocks are unsynchronized` | `ns2` | même cause, vue du secondaire |
| `zone transfer 'moud.lab/AXFR/IN' denied` | `ns1` (`security`) | un AXFR a été demandé sans autorisation |
| `AXFR started: TSIG moud-transfer-key` puis `AXFR ended: 1 messages, 16 records, 541 bytes` | `ns1` | un transfert autorisé par la clé, avec le nombre d'enregistrements envoyés |
| `Transfer status: success` | `ns2` | le secondaire a bien reçu la zone |

## 12. Récapitulatif des vérifications

| Consigne du sujet | Preuve | Figure |
|---|---|---|
| 1. Cache récursif, redirecteurs, ACL | `Query time` 73 ms puis 3 ms ; ACL `lan` et `forwarders` (section 6.1) | 7 |
| 2. Zone directe SOA, NS, A, CNAME, MX, TXT | `named-checkzone` OK ; `dig` de tous les types, drapeau `aa` | 8, 9 |
| 2. Connexion SSH et noVNC par le nom | `ssh …@ssh.moud.lab`, tunnel vers `novnc.moud.lab`, bureau affiché | 10, 11 |
| 3. Zone inverse, `dig -x` | 4 PTR corrects, `NXDOMAIN` pour `.99` | 12 |
| 4. Kea : DNS et domaine, `ping srv-web` | options 6, 15 et 119 ; `ip_address 192.168.50.11` par réservation ; `ping srv-web` réussi | 13, 16 |
| 5. Secondaire, transfert, notify | transfert `success` (série `…01`), puis propagation de la série `…02` et de `www` | 17, 18 |
| 5. AXFR depuis le client | autorisé depuis `ns2`, `Transfer failed` depuis une adresse non autorisée | 19 |
| 5. `ns1` arrêté | `ns2` répond avec `aa`, `ping srv-web` réussit | section 10.6 |
| 6. TSIG | transfert avec `TSIG moud-transfer-key` ; AXFR refusé sans clé, accepté avec | 20, section 11.1 |
| 6. Version masquée | `"none"` sur `ns1` et `ns2` | section 11.2 |
| 6. Port 53 TCP/UDP | règles `ufw` ; paquet jeté en silence (`timed out`) ; port 53 limité au LAN | section 11.3 |
| 6. Journaux | `named.log` : requêtes, `denied`, `AXFR started: TSIG` | section 11.4 |

## 13. Problèmes rencontrés

### 13.1 Adresse tapée `.65` au lieu de `.56`, enregistrement `@ IN A` manquant (10 décembre)

La directive `listen-on` avait été écrite avec `192.168.1.65` (figure 3) : `named` n'écoute alors pas sur l'adresse réelle du serveur, `192.168.1.56`. Corrigé en `.56`. Dans la zone `glsi.local`, il manquait aussi l'enregistrement `@ IN A` : sans lui, le nom de la zone seul (`glsi.local`) ne se résout pas. Une fois ajouté, `nslookup glsi.local 192.168.1.56` répond `192.168.1.56` (figure 4).

### 13.2 Adaptateur 1 de la VM en « Réseau interne » : le PC ne la voit pas

Les `ping` du PC vers `192.168.50.10`, `.20` et `.254` échouaient (« Impossible de joindre l'hôte de destination » ou délai dépassé), et `arp -a` ne montrait aucune des trois adresses. Deux causes se cumulaient :

1. le PC n'avait aucune adresse en `192.168.50.x` sur son adaptateur « VirtualBox Host-Only » (il n'avait que `192.168.38.1`) : ajout de `192.168.50.1/24` ;
2. `VBoxManage showvminfo "UBUNTU" --machinereadable` indiquait **`nic1="intnet"`** : l'adaptateur 1 était en « Réseau interne », un réseau qui **exclut** le PC hôte, au lieu de « Réseau privé hôte ».

Correction à chaud, sans éteindre la VM, avec `VBoxManage controlvm "UBUNTU" nic1 hostonly "VirtualBox Host-Only Ethernet Adapter"` ; `showvminfo` indique alors `nic1="hostonly"` et les `ping` répondent.

### 13.3 `netplan apply` : adresses absentes un instant

Juste après `netplan apply`, `ip -br a` n'affichait pas encore les adresses de `enp0s3` (seule `enp0s8` apparaissait) : NetworkManager mettait quelques secondes à les appliquer. Quelques secondes plus tard, les trois adresses (`.254`, `.10`, `.20`) étaient là et Kea écoutait sur les trois (port 67). En cas de doute : `sudo nmcli connection up netplan-enp0s3`.

### 13.4 Clone complet impossible : disque plein

`VBoxManage clonevm` s'arrête à 80 % avec `VERR_DISK_FULL` (22,8 Go libres sur `C:`). Solution : un **clone lié** à partir d'un instantané (9.2). Contrepartie : le clone dépend du disque de la VM d'origine, et l'instantané `base-dns` ne doit pas être supprimé.

### 13.5 Le clone se prend pour le serveur (adresses IP dupliquées)

Voir 9.3 : le clone a hérité des adresses statiques `.254`, `.10` et `.20`. Il a donc été démarré **isolé** (réseau interne `isolee`), corrigé (DHCP, nom `ns2`, services du serveur désactivés), puis rebranché.

### 13.6 Horloge de la VM serveur décalée

L'horloge de la VM n'était pas à l'heure, à deux reprises :

- **10 décembre** : les sorties de la VM affichent le **3 décembre** (`systemctl status named` : « since Thu 2026-12-03 », `dig` : « WHEN: Thu Dec 03 »). Conséquence visible : des messages DNSSEC `verify failed due to bad signature … RRSIG validity period …` dans le journal (figure 2), car la validité des signatures DNSSEC se juge par rapport à l'heure.
- **13 décembre** : 12 minutes de retard sur `ns2`. Conséquence : transferts TSIG refusés (`BADTIME`, 11.1).

Correction : `sudo date -s "…"` à partir de l'heure de `ns2`, puis redémarrage de `named`. Cette correction est temporaire : sans synchronisation permanente, l'horloge peut dériver à nouveau. En production on utilise NTP (`systemd-timesyncd` ou `chrony`) ; ici le clone n'a pas accès à Internet.

### 13.7 `ping srv-web` échoue : `/etc/resolv.conf` figé et `systemd-resolved` inactif

Voir 9.5. Deux couches à comprendre : (1) le fichier hérité de la VM d'origine (`search glsi.local`, `nameserver 192.168.1.56`) n'était pas géré par NetworkManager ; (2) NetworkManager était réglé pour passer par `systemd-resolved`, absent. Réglage : `dns=default` dans `/etc/NetworkManager/conf.d/90-dns-default.conf`.

### 13.8 `dig` : « parse of /etc/resolv.conf failed »

Avec `/etc/resolv.conf` en lien symbolique vers `/run/NetworkManager/resolv.conf`, `ping` et les autres programmes fonctionnaient, mais `dig` refusait de lire le fichier. En le remplaçant par une copie ordinaire (`cp --remove-destination`), `dig` fonctionne. Contrepartie : ce fichier n'est plus mis à jour automatiquement si les DNS changent.

### 13.9 NOTIFY refusé : mauvaise adresse source

Voir 10.4. `ns1` a trois adresses ; BIND a envoyé le NOTIFY depuis `192.168.50.254`, que `ns2` a refusé (`refused notify from non-primary`). Correction : `notify-source 192.168.50.10;`. Même principe pour les transferts : sur une machine à plusieurs adresses, il faut préciser l'adresse source (`notify-source`, `transfer-source`) quand l'autre côté filtre par adresse.

### 13.10 `dig -k` : « Couldn't read key … permission denied »

Le fichier de clé est en `root:bind 640`. Même avec `sudo dig`, `dig` n'a pas pu l'ouvrir (le message `permission denied` s'affiche). Contournement : une copie temporaire lisible dans le dossier de l'utilisateur, créée par `sudo install -m 600 -o "$(whoami)" /etc/bind/transfer.key ~/transfer.key`, utilisée avec `-k`, puis supprimée (`rm`).

### 13.11 Une règle `ufw` ouvrait déjà le port 53 à tout le monde

Voir 11.3 : la règle `53 ALLOW IN Anywhere`, héritée d'un TP précédent, annulait le filtrage voulu. Elle a été supprimée en IPv4 et IPv6. Moralité : avant d'ajouter des règles, on lit celles qui existent.

## 14. Différences avec le sujet

| Point | Sujet | Ce TP | Raison |
|---|---|---|---|
| Domaine | `groupeX.lab` | `moud.lab` | pas de numéro de groupe ; travail individuel |
| Réseau | `192.168.X.0/24` | `192.168.50.0/24` | réseau privé hôte déjà utilisé au TP Kea |
| Serveur DHCP | `192.168.X.5` | `192.168.50.254` | adresse déjà configurée au TP Kea |
| Machines | une VM par rôle (ns1, ns2, dhcp, srv-web, client1) | `ns1`, `dhcp` et `srv-web` sur la même VM (alias IP) ; `ns2` et `client1` sur un même clone | une seule VM disponible, un seul étudiant |
| Clone | – | clone **lié**, sur réseau isolé au premier démarrage | disque plein pour un clone complet |
| Réservation Kea | – | `08:00:27:6e:63:6d` → `192.168.50.11` | donne au clone l'adresse de `ns2` dans la zone |
| `type master` / `slave` | termes anciens | `type primary` / `secondary` | vocabulaire de BIND 9.20 |
| AXFR « depuis le client » | – | depuis `ns2` (autorisé) et depuis `192.168.50.20` (non autorisé) | le client est aussi le secondaire |
| Pare-feu | « filtrer le port 53 » | `ufw` sur `ns1` uniquement | choix de périmètre |
| Version de BIND | – | 9.20.11 (Ubuntu 25.10) | version fournie par la distribution |

## 15. Sécurité

- **Les mots de passe du TP** (`passer`) sont trop faibles pour autre chose qu'une maquette.
- **Le secret TSIG** n'apparaît pas dans ce rapport (remplacé par `********`) : une clé publiée est une clé à changer. Le fichier est en `640 root:bind`. Une clé se **renouvelle** régulièrement (nouvelle clé, mise à jour des deux serveurs, retrait de l'ancienne).
- **Cacher la version** (`version "none"`) ne protège pas à elle seule : c'est de la discrétion, pas de la sécurité. Le vrai remède reste la mise à jour de BIND.
- **Récursivité limitée au LAN** (`allow-recursion { lan; }`) : un résolveur ouvert sert à des attaques par amplification.
- **`allow-transfer { none; }` en global** : protège aussi les zones oubliées (`ucad.sn`, `esp.sn`, `glsi.local`…).
- **L'heure compte** : TSIG et DNSSEC en dépendent. Un serveur DNS doit être synchronisé (NTP).
- **Limites de ce TP** : `ns2` n'a pas de pare-feu ; les règles `80`, `Apache` et `Nginx Full` héritées des TP précédents restent ouvertes ; `/etc/resolv.conf` du clone est une copie statique ; un NOTIFY et un transfert ne sont pas chiffrés (TSIG authentifie, il ne chiffre pas) ; DNSSEC n'est pas déployé pour la zone `moud.lab`.
- **Nettoyage du poste Windows** à la fin du TP : la règle NRPT et l'adresse `192.168.50.1` ajoutées au PC (annexe F).

## 16. Conclusion

Le TP a permis de bâtir un service DNS complet autour du domaine `moud.lab`. `ns1` est à la fois résolveur avec cache (73 ms puis 3 ms) et serveur faisant autorité pour une zone directe et une zone inverse ; les machines sont joignables par leur nom, y compris pour le SSH et noVNC. Kea distribue automatiquement les DNS et le domaine de recherche, si bien que `ping srv-web` fonctionne sans taper le domaine complet. `ns2` reçoit la zone par transfert, suit les changements grâce au numéro de série et au NOTIFY, et continue de répondre quand `ns1` est arrêté. Enfin, le transfert est protégé par une clé TSIG, la version de BIND est masquée, le port 53 est limité au réseau local et les journaux permettent de comprendre ce qui se passe.

Les incidents rencontrés (réseau VirtualBox, disque plein, adresse source du NOTIFY, horloge, `resolv.conf`, règle de pare-feu héritée) ont tous la même leçon : un service « actif » ne prouve pas qu'il fonctionne de bout en bout. Chaque fois, ce sont les **journaux** et les **tests concrets** (`dig`, `ping`, `ss`, `journalctl`) qui ont montré la vraie cause.

---

## Annexe A – `/etc/bind/named.conf.options` de `ns1` (état final, reconstitué à partir des modifications successives)

```
acl "lan" {
    127.0.0.1;
    192.168.1.0/24;
    192.168.50.0/24;
};

options {
    version "none";
    allow-transfer { none; };
    notify-source 192.168.50.10;
    directory "/var/cache/bind";

    listen-on { 127.0.0.1; 192.168.1.56; 192.168.50.10; 192.168.50.254; };

    recursion yes;
    allow-query     { lan; };
    allow-recursion { lan; };

    forwarders { 8.8.8.8; 1.1.1.1; };
    dnssec-validation auto;
};

logging {
    channel named_file {
        file "/var/log/named/named.log" versions 3 size 5m;
        severity info;
        print-time yes;
        print-severity yes;
        print-category yes;
    };
    category default  { named_file; default_syslog; };
    category queries  { named_file; };
    category xfer-out { named_file; };
    category notify   { named_file; };
    category security { named_file; };
};
```

## Annexe B – `/etc/bind/named.conf.local` de `ns1` (parties du TP)

```
include "/etc/bind/transfer.key";

zone "moud.lab" {
    type primary;
    allow-transfer { key moud-transfer-key; };
    also-notify { 192.168.50.11; };
    notify yes;
    file "/etc/bind/zones/db.moud";
};

zone "50.168.192.in-addr.arpa" {
    type primary;
    allow-transfer { key moud-transfer-key; };
    also-notify { 192.168.50.11; };
    notify yes;
    file "/etc/bind/zones/db.moud.inv";
};
```

(Le fichier contient aussi les zones des TP précédents, non reproduites ici : `moud.sn`, `ucad.sn`, `esp.sn`, `glsi.local`, `1.168.192.in-addr.arpa`.)

## Annexe C – `/etc/bind/zones/db.moud` (série `2026121302`)

```
$TTL 3600
$ORIGIN moud.lab.
@       IN  SOA ns1.moud.lab. admin.moud.lab. (
                2026121302  ; serial (AAAAMMJJNN)
                3600        ; refresh
                900         ; retry
                604800      ; expire
                86400 )     ; minimum

; --- Serveurs de noms ---
@       IN  NS  ns1.moud.lab.
@       IN  NS  ns2.moud.lab.

; --- Machines (A) ---
ns1     IN  A   192.168.50.10
ns2     IN  A   192.168.50.11
dhcp    IN  A   192.168.50.254
srv-web IN  A   192.168.50.20
client1 IN  A   192.168.50.11
mail    IN  A   192.168.50.20

; --- Alias (CNAME) ---
ssh     IN  CNAME srv-web.moud.lab.
novnc   IN  CNAME srv-web.moud.lab.

; --- Courrier et texte ---
@       IN  MX  10 mail.moud.lab.
@       IN  TXT "v=spf1 mx -all"
@       IN  TXT "TP DNS - moud.lab - L3 GLSI ESP/UCAD"

www     IN  A   192.168.50.20
```

## Annexe D – Configuration de `ns2`

```
# /etc/bind/named.conf.options
acl "lan" { 127.0.0.1; 192.168.1.0/24; 192.168.50.0/24; };
options {
    version "none";
    directory "/var/cache/bind";
    listen-on { 127.0.0.1; 192.168.50.11; };
    recursion no;
    allow-query { lan; };
    dnssec-validation auto;
};
```

```
# /etc/bind/named.conf.local
include "/etc/bind/transfer.key";

zone "moud.lab" {
    type secondary;
    primaries { 192.168.50.10; };
    file "/var/cache/bind/db.moud";
};

zone "50.168.192.in-addr.arpa" {
    type secondary;
    primaries { 192.168.50.10; };
    file "/var/cache/bind/db.moud.inv";
};

server 192.168.50.10 {
    keys { moud-transfer-key; };
};
```

## Annexe E – Options DHCP et réservation dans `/etc/kea/kea-dhcp4.conf`

```json
"option-data": [
  { "name": "routers", "data": "192.168.50.254" },
  { "name": "domain-name-servers", "data": "192.168.50.10, 192.168.50.11" },
  { "name": "domain-name", "data": "moud.lab" },
  { "name": "domain-search", "data": "moud.lab" }
],

"reservations": [
  {
    "hw-address": "08:00:27:6e:63:6d",
    "ip-address": "192.168.50.11",
    "hostname": "client1"
  }
]
```

## Annexe F – Commandes utiles et nettoyage

```bash
sudo named-checkconf                              # valider la configuration
sudo named-checkzone moud.lab /etc/bind/zones/db.moud    # valider une zone
sudo rndc reload moud.lab                         # recharger une zone
sudo rndc notify moud.lab                         # relancer un NOTIFY
sudo rndc retransfer moud.lab                     # (secondaire) forcer un transfert
sudo rndc zonestatus moud.lab                     # série, prochain rafraîchissement
dig @192.168.50.10 moud.lab SOA +short            # série de la zone
dig @192.168.50.10 moud.lab AXFR                  # transfert (refusé sans clé)
dig @192.168.50.10 version.bind chaos txt +short  # version annoncée
sudo journalctl -u named --since "10 minutes ago" --no-pager
sudo tail -f /var/log/named/named.log
sudo ufw status numbered
sudo ss -lntup | grep ':53 '
```

**Nettoyage du PC Windows** (PowerShell en administrateur), à faire à la fin du TP :

```powershell
Get-DnsClientNrptRule | Where-Object Namespace -eq ".moud.lab" | Remove-DnsClientNrptRule -Force
Remove-NetIPAddress -InterfaceAlias "Ethernet 5" -IPAddress 192.168.50.1 -Confirm:$false
```
