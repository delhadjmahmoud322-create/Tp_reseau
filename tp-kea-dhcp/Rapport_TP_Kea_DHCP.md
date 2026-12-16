# Rapport de TP – Déploiement et pilotage d'un serveur DHCP Kea

**Étudiant :** Mamoudou Talibé Diallo – L3 GLSI, DGI-ESP/UCAD  
**Cours :** Services Réseaux Avancés – Dr GUEYE – 2026-2027  
**Date :** 3 décembre 2026

## 1. Objectif

Mettre en place un serveur DHCP avec **Kea** (le successeur officiel d'`isc-dhcp-server`), puis le faire travailler avec un vrai client. Le sujet (TP 2.12) demande cinq choses :

1. installer `kea-dhcp4-server` et configurer un sous-réseau avec un pool d'adresses et une **réservation par adresse MAC** ;
2. valider la syntaxe (`kea-dhcp4 -t`), puis redémarrer le service ;
3. depuis un poste client, provoquer une demande d'adresse et observer le cycle **DORA** avec Wireshark ;
4. vérifier que le poste dont la MAC est réservée reçoit **systématiquement** l'adresse fixée ;
5. basculer le backend de baux vers **MySQL** (`kea-admin db-init`) et interroger les baux actifs par l'**API REST** (`lease4-get-all`).

## 2. Rappels utiles

### 2.1 Le cycle DORA

Un client sans adresse ne peut parler à personne. Il passe donc par quatre messages, en UDP : port **68** côté client, port **67** côté serveur.

| Étape | Message | Sens | Rôle |
|---|---|---|---|
| D | **Discover** | client → tous (broadcast) | « Y a-t-il un serveur DHCP ? » |
| O | **Offer** | serveur → client | « Je te propose cette adresse et ces paramètres. » |
| R | **Request** | client → tous (broadcast) | « J'accepte cette offre. » (le broadcast prévient aussi les autres serveurs éventuels) |
| A | **Acknowledge** | serveur → client | « C'est confirmé : le bail est enregistré. » |

Le bail a une durée (`valid-lifetime`). Le client le renouvelle à mi-parcours (timer T1), puis tente un autre serveur si le sien ne répond plus (timer T2).

### 2.2 Kea : plusieurs processus, pas un seul démon

| Composant | Rôle |
|---|---|
| `kea-dhcp4` | serveur DHCP IPv4 (celui du TP) |
| `kea-ctrl-agent` | agent exposant une **API REST/HTTP** pour piloter les autres processus |
| `kea-admin` | outil d'initialisation et de maintenance des bases de données |
| `kea-dhcp6`, `kea-dhcp-ddns` | DHCP IPv6 et mise à jour dynamique du DNS (hors TP) |

Par rapport à `isc-dhcp-server`, Kea apporte une configuration en **JSON** (facile à générer et à valider), des **hooks** (bibliothèques qui ajoutent des fonctions), un **backend base de données** et l'API REST.

## 3. Environnement et architecture

| Rôle | Machine | Système | Adresses |
|---|---|---|---|
| Serveur DHCP | VM VirtualBox « UBUNTU » | Ubuntu 25.10, Kea 2.6.3, MariaDB 11.8.3 | `enp0s3` : **192.168.50.254/24** (fixe), `enp0s8` : 192.168.1.56 (SSH) |
| Client DHCP | Clone complet de la VM, renommé `client-reserve` | Ubuntu 25.10 | `enp0s3` : adresse DHCP, MAC `08:00:27:8c:a7:6c` ; `enp0s8` : 192.168.1.55 (SSH) |
| Observation | Wireshark 4.4.7 sur le serveur (`sudo wireshark`, interface `enp0s3`) | | |

Le client est un **clone complet** de la VM serveur : VirtualBox lui a généré de nouvelles adresses MAC, ce qui est indispensable pour que la réservation par MAC désigne bien une machine précise.

```
               PC hôte Windows 11 (VirtualBox)
   ┌──────────── Réseau privé hôte 192.168.50.0/24 ────────────┐
   │                                                            │
┌──┴───────────────────┐                          ┌─────────────┴──────┐
│ SERVEUR  (UBUNTU)    │      DORA, UDP 67 / 68   │ CLIENT (clone)     │
│ enp0s3 192.168.50.254│◄────────────────────────►│ enp0s3 DHCP → .50  │
│ Kea DHCPv4           │                          │ MAC 08:00:27:8c:a7:6c
│ MariaDB (base « kea »)│                         │ hostname client-reserve
│ kea-ctrl-agent :8000 │                          └────────────────────┘
│ enp0s8 (pont) SSH    │
└──────────────────────┘
```

Les deux VM sont reliées sur le **réseau privé hôte** de VirtualBox (adaptateur 1), isolé du réseau domestique : la box de la maison ne peut pas répondre aux clients du test. L'adaptateur 2, en **accès par pont**, ne sert qu'à l'administration par SSH et au copier-coller. Le mode promiscuité est réglé sur « Allow All » pour que Wireshark voie tout le trafic.

![Figure 1](kea-figure01.jpg)

*Figure 1 – Serveur, adaptateur 1 : réseau privé hôte, promiscuité « Allow All ».*

![Figure 2](kea-figure02.jpg)

*Figure 2 – Serveur, adaptateur 2 : accès par pont (carte Wi-Fi), utilisé pour le SSH.*

### Plan d'adressage

| Adresse(s) | Usage |
|---|---|
| `192.168.50.254` | serveur Kea (aussi annoncée comme routeur) |
| `192.168.50.50` | adresse **réservée** au client de MAC `08:00:27:8c:a7:6c` |
| `192.168.50.100` – `192.168.50.200` | **pool** pour les clients sans réservation |

L'adresse réservée est volontairement **hors du pool**. Kea accepte une réservation dans le pool, mais recommande de l'en sortir : il n'a alors pas à vérifier, à chaque attribution, si l'adresse tirée dans le pool est réservée par quelqu'un d'autre.

## 4. Étape 1 : installation de Kea

```bash
sudo apt install -y kea-dhcp4-server
kea-dhcp4 -V
```

```text
2.6.3 (tarball)
premium: no
linked with:
- log4cplus 2.0.8
- OpenSSL 3.5.3 16 Sep 2025
backends:
- MySQL backend 22.2, library 8.4.10
- PostgreSQL backend 22.2, library 170010
- Memfile backend 3.0
```

On lit ici deux informations. La version installée est la **2.6.3** (le cours montre la 2.4.1, le fonctionnement est le même). Et Kea sait stocker ses baux en **MySQL**, en **PostgreSQL** ou dans un fichier (**memfile**, le choix par défaut). Le backend MySQL est donc bien compilé : on pourra l'utiliser à l'étape 6.

## 5. Étape 2 : configuration (sous-réseau, pool, réservation)

Avant toute modification, on sauvegarde le fichier d'origine :

```bash
sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.avant-reservation
sudo nano /etc/kea/kea-dhcp4.conf
```

Le fichier final complet est donné en **annexe A**. Les blocs de la partie DHCP sont les suivants (les blocs `control-socket`, `hooks-libraries` et `lease-database` sont ajoutés aux étapes 6 et 7).

```json
{
  "Dhcp4": {
    "interfaces-config": { "interfaces": ["enp0s3"] },

    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,

    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.50.0/24",
        "pools": [ { "pool": "192.168.50.100 - 192.168.50.200" } ],
        "option-data": [
          { "name": "routers",             "data": "192.168.50.254" },
          { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
          { "name": "domain-name",         "data": "lab.local" }
        ],
        "reservations": [
          {
            "hw-address": "08:00:27:8c:a7:6c",
            "ip-address": "192.168.50.50",
            "hostname": "client-reserve"
          }
        ]
      }
    ]
  }
}
```

| Directive | Effet |
|---|---|
| `interfaces` | Kea n'écoute que sur `enp0s3`, l'interface du réseau 192.168.50.0/24 (pas sur le réseau domestique). |
| `valid-lifetime` | durée du bail : 3600 s (1 h). |
| `renew-timer` / `rebind-timer` | le client renouvelle à 900 s (T1), puis cherche n'importe quel serveur à 1800 s (T2). |
| `authoritative` | le serveur répond par un refus (NAK) aux clients qui réclament une adresse qui n'est pas de son réseau, au lieu de les ignorer. |
| `subnet` / `pools` | réseau servi et plage d'adresses distribuées dynamiquement. |
| `option-data` | paramètres envoyés avec l'adresse : routeur (option 3), serveurs DNS (option 6), nom de domaine (option 15). |
| `reservations` | lie la MAC `08:00:27:8c:a7:6c` à l'adresse `192.168.50.50` et au nom `client-reserve`. |

## 6. Étape 3 : validation de la syntaxe et redémarrage

Une erreur dans le JSON empêcherait le service de démarrer. On teste donc toujours le fichier **avant** de redémarrer :

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf; echo "code retour : $?"
sudo systemctl restart kea-dhcp4-server
sudo systemctl status kea-dhcp4-server --no-pager
sudo journalctl -u kea-dhcp4-server -n 12 --no-pager
```

Un code retour `0` signifie que la configuration est valide. Le test permet de corriger une faute de frappe sans interrompre un service en marche.

Résultats relevés sur le serveur :

| Vérification | Résultat |
|---|---|
| `sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf` | `code retour : 0` : la configuration est valide |
| service `kea-dhcp4-server` | `active` et `enabled` (démarre au boot) |
| service `kea-ctrl-agent` (étape 7) | `active` et `enabled` |
| service `mariadb` (étape 6) | `active` et `enabled` |

Pour confirmer que **c'est bien Kea** qui tient le port DHCP :

```bash
sudo ss -ulnp | grep ':67 '
```

```text
UNCONN 0 0 192.168.50.254:67 0.0.0.0:* users:(("kea-dhcp4",pid=8069,fd=15))
```

Le port UDP 67 est bien tenu par `kea-dhcp4`, lié à l'adresse `192.168.50.254` de l'interface `enp0s3`. Cette ligne a son importance : au premier essai, c'était un autre programme qui tenait ce port (section 12.1).

## 7. Étape 4 : le client demande une adresse (observation du DORA)

### 7.1 Préparation du client

Le client a été renommé pour ne plus le confondre avec le serveur (les deux VM portaient le même nom) :

```bash
sudo hostnamectl set-hostname client-reserve
```

(Les premières captures de ce rapport montrent encore l'ancien nom du clone, `client-dhcp`.)

Pour provoquer un échange DORA **complet**, il faut que le client n'ait aucun bail en mémoire. Le client du système (NetworkManager) garde son ancien bail : après une déconnexion/reconnexion il ne refait pas de Discover (voir la section 12.5). On utilise donc le client DHCP d'ISC, `dhclient`, qui permet de libérer le bail et d'en redemander un avec le détail des échanges :

```bash
sudo apt install -y isc-dhcp-client
```

![Figure 3](kea-figure03.jpg)

*Figure 3 – Installation du client DHCP d'ISC (dhclient) sur le clone.*

### 7.2 Capture et déclenchement

Sur le serveur, Wireshark écoute `enp0s3` avec le filtre d'affichage `bootp` (ancien nom du filtre `dhcp`, accepté par Wireshark qui le signale comme obsolète). Sur le client :

```bash
sudo nmcli device disconnect enp0s3   # NetworkManager lâche l'interface
sudo dhclient -r enp0s3               # libère le bail (envoie un DHCPRELEASE)
sudo dhclient -v enp0s3               # nouvelle demande, avec le détail des échanges
ip -4 a show enp0s3
```

![Figure 4](kea-figure04.jpg)

*Figure 4 – Wireshark sur le serveur : les quatre messages DORA (transaction 0x47dc437d).*

| N° | Message | Source → Destination | Lecture |
|---|---|---|---|
| 4 | **Discover** | `0.0.0.0` → `255.255.255.255` | le client n'a pas d'adresse et diffuse sa demande |
| 5 | **Offer** | `192.168.50.254` → `192.168.50.50` | Kea propose l'adresse **réservée** à cette MAC |
| 6 | **Request** | `0.0.0.0` → `255.255.255.255` | le client accepte l'offre (toujours en broadcast) |
| 7 | **ACK** | `192.168.50.254` → `192.168.50.50` | Kea confirme et enregistre le bail |

Les quatre messages portent le **même identifiant de transaction** (`0x47dc437d`) : c'est ce qui permet de relier les réponses à la demande. Le serveur répond ici directement à l'adresse proposée (unicast) : le client n'a pas demandé de réponse en broadcast, ce que la RFC 2131 autorise.

Côté client, `dhclient -v` raconte la même histoire :

![Figure 5](kea-figure05.jpg)

*Figure 5 – dhclient -v sur le client : DISCOVER, OFFER, REQUEST, ACK, puis « bound to 192.168.50.50 ».*

Le bail est lié à `192.168.50.50` (`valid_lft 3600sec`) et la phrase `renewal in 839 seconds` correspond au timer T1 (900 s, légèrement raccourci).

### 7.3 Les options sont bien appliquées

Les paramètres de `option-data` ne sont pas seulement envoyés : le client les utilise. Dans une capture ouverte sans filtre, ses requêtes DNS partent vers `1.1.1.1` puis `8.8.8.8`, et interrogent le nom `client-reserve.lab.local` : serveurs DNS (option 6) et domaine (option 15) viennent de Kea.

![Figure 6](kea-figure06.jpg)

*Figure 6 – Trafic du client : requêtes DNS vers 1.1.1.1 / 8.8.8.8 pour client-reserve.lab.local.*

Côté client, la table de routage et le fichier des baux de `dhclient` montrent tous les paramètres reçus :

```bash
ip route | grep enp0s3
cat /var/lib/dhcp/dhclient.leases
```

```text
default via 192.168.50.254 dev enp0s3
192.168.50.0/24 dev enp0s3 proto kernel scope link src 192.168.50.50
```

```text
lease {
  interface "enp0s3";
  fixed-address 192.168.50.50;
  option subnet-mask 255.255.255.0;
  option dhcp-lease-time 3600;
  option routers 192.168.50.254;
  option dhcp-message-type 5;
  option dhcp-server-identifier 192.168.50.254;
  option domain-name-servers 1.1.1.1,8.8.8.8;
  option dhcp-renewal-time 900;
  option dhcp-rebinding-time 1800;
  option host-name "client-reserve";
  option domain-name "lab.local";
  ...
}
```

(Extrait : les lignes de dates du fichier sont omises.)

| Option reçue par le client | D'où elle vient dans Kea | Effet sur le client |
|---|---|---|
| `fixed-address 192.168.50.50`, `subnet-mask 255.255.255.0` | la réservation et le `subnet` en /24 | adresse et masque de `enp0s3` |
| `routers 192.168.50.254` | `option-data` : `routers` | route par défaut `default via 192.168.50.254` |
| `domain-name-servers 1.1.1.1,8.8.8.8` | `option-data` : `domain-name-servers` | serveurs DNS (figure 6) |
| `domain-name "lab.local"` | `option-data` : `domain-name` | domaine du réseau |
| `host-name "client-reserve"` | `hostname` de la réservation | nom attribué au client |
| `dhcp-lease-time 3600`, `renewal 900`, `rebinding 1800` | `valid-lifetime`, `renew-timer`, `rebind-timer` | durées du bail |
| `dhcp-server-identifier 192.168.50.254` | adresse du serveur | identifie le serveur qui a répondu |

Tout ce qui a été écrit dans `kea-dhcp4.conf` se retrouve donc chez le client.

## 8. Étape 5 : la réservation est-elle systématique ?

On libère et on redemande le bail trois fois de suite. À chaque tour, `dhclient -r` envoie un `DHCPRELEASE` : le serveur oublie le bail. Si la même adresse revient quand même, c'est bien la **réservation** qui la détermine, et non le souvenir d'un ancien bail.

```bash
for i in 1 2 3; do
  echo "=== Essai $i ==="
  sudo dhclient -r enp0s3
  sudo dhclient -v enp0s3 2>&1 | grep -E "DHCPOFFER|DHCPACK|bound to"
  ip -4 -br a show enp0s3
  sleep 2
done
```

![Figure 7](kea-figure07.jpg)

*Figure 7 – Trois essais successifs : toujours 192.168.50.50.*

| Essai | Transaction (xid) | Adresse offerte et confirmée | Renouvellement |
|---|---|---|---|
| 1 | `0x62afc932` | 192.168.50.50 | 793 s |
| 2 | `0xa5e29e42` | 192.168.50.50 | 892 s |
| 3 | `0xa2228824` | 192.168.50.50 | 873 s |

Wireshark, sur le serveur, montre le détail de l'un de ces tours : le client envoie d'abord un **Release** (il rend l'adresse `192.168.50.50`), puis refait un échange DORA complet et retrouve la même adresse.

![Figure 8](kea-figure08.jpg)

*Figure 8 – Release du bail (transaction 0xfe186f78), puis Discover, Offer, Request et ACK (transaction 0xe7ef1b21) : Kea redonne 192.168.50.50.*

| N° | Message | Source → Destination | Lecture |
|---|---|---|---|
| 32 | **Release** | `192.168.50.50` → `192.168.50.254` | le client rend son adresse ; le serveur supprime le bail |
| 34 | **Discover** | `0.0.0.0` → `255.255.255.255` | nouvelle demande, le client repart de zéro |
| 35 | **Offer** | `192.168.50.254` → `192.168.50.50` | Kea propose de nouveau l'adresse réservée |
| 36 | **Request** | `0.0.0.0` → `255.255.255.255` | le client accepte |
| 37 | **ACK** | `192.168.50.254` → `192.168.50.50` | bail confirmé |

Le Release part en unicast vers le serveur (son champ « Client IP address » contient `192.168.50.50`), alors que le Discover repart en broadcast depuis `0.0.0.0` : le délai entre les deux paquets est inférieur à une seconde (49,99 s puis 50,67 s dans la capture).

Le journal de Kea (`sudo journalctl -u kea-dhcp4-server`) raconte la même séquence, avec les mêmes identifiants de transaction que Wireshark (extrait de 20:20:55, heure du serveur ; horodatage et préfixes retirés, la MAC `08:00:27:8c:a7:6c` figure sur chaque ligne d'origine) :

```text
tid=0xfe186f78: DHCPRELEASE (type 7) received from 192.168.50.50 to 192.168.50.254 on interface enp0s3
tid=0xfe186f78: address 192.168.50.50 was released properly.
tid=0xe7ef1b21: DHCPDISCOVER (type 1) received from 0.0.0.0 to 255.255.255.255 on interface enp0s3
tid=0xe7ef1b21: lease 192.168.50.50 will be offered
tid=0xe7ef1b21: trying to send packet DHCPOFFER (type 2) from 192.168.50.254:67 to 192.168.50.50:68 on interface enp0s3
tid=0xe7ef1b21: DHCPREQUEST (type 3) received from 0.0.0.0 to 255.255.255.255 on interface enp0s3
tid=0xe7ef1b21: lease 192.168.50.50 has been allocated for 3600 seconds
tid=0xe7ef1b21: trying to send packet DHCPACK (type 5) from 192.168.50.254:67 to 192.168.50.50:68 on interface enp0s3
```

Kea reconnaît la MAC du client et propose de nouveau `192.168.50.50` : c'est l'adresse de la réservation, hors du pool. Le bail est « alloué pour 3600 secondes ».

Trois transactions différentes, trois fois la même adresse, **hors du pool** `.100`–`.200`. C'est le point de vérification demandé : le client réservé reçoit systématiquement l'adresse fixée.

## 9. Étape 6 : basculer le backend de baux vers MySQL (MariaDB)

### 9.1 Pourquoi

Par défaut, Kea écrit ses baux dans un fichier CSV (`memfile`). Une base de données permet de les interroger avec des outils standards, de les partager entre plusieurs serveurs (haute disponibilité) et de les conserver proprement. Le type de backend s'appelle `mysql` pour MySQL **et** pour MariaDB : le client MySQL de Kea (`libmysqlclient`) dialogue sans problème avec un serveur MariaDB, déjà présent sur la VM depuis le TP SSH. Le cours installe `mysql-server`, ici c'est donc MariaDB qui joue ce rôle :

```text
$ mariadb --version
mariadb from 11.8.3-MariaDB, client 15.2 for debian-linux-gnu (x86_64) using  EditLine wrapper
```

### 9.2 Création de la base et de l'utilisateur

```bash
sudo apt install -y kea-admin
sudo mariadb
```

```sql
CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY '********';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

Un utilisateur dédié, avec des droits limités à la base `kea`, évite de donner à Kea un accès administrateur au serveur de bases de données.

### 9.3 Création des tables

```bash
sudo kea-admin db-init mysql -u kea -p ******** -n kea
```

`kea-admin` exécute le script de création du schéma officiel de Kea (tables `lease4`, `lease6`, `hosts`, `schema_version`, etc.).

### 9.4 Branchement dans Kea

Le bloc `lease-database` de type `memfile` est remplacé par :

```json
"lease-database": {
  "type": "mysql",
  "name": "kea",
  "user": "kea",
  "password": "********",
  "host": "127.0.0.1",
  "port": 3306
}
```

Puis : `sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf` et `sudo systemctl restart kea-dhcp4-server`.

### 9.5 Preuve : le bail est dans la base

Après une nouvelle demande du client, on interroge la table `lease4` :

```bash
mariadb -u kea -p******** -h 127.0.0.1 -e "USE kea; SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac, hostname, expire FROM lease4;"
```

```text
+---------------+--------------+----------------+---------------------+
| ip            | mac          | hostname       | expire              |
+---------------+--------------+----------------+---------------------+
| 192.168.50.50 | 0800278CA76C | client-reserve | 2026-12-03 20:47:21 |
+---------------+--------------+----------------+---------------------+
```

Kea stocke l'adresse IP sous forme d'entier et la MAC en binaire : `INET_NTOA()` et `HEX()` les rendent lisibles. On retrouve la MAC du client, le nom donné par la réservation (`client-reserve`) et la date d'expiration du bail (une heure après la dernière transaction). Le backend a bien basculé : les baux ne sont plus dans un fichier mais dans MariaDB.

Le schéma créé par `kea-admin db-init` est bien en place. `SHOW TABLES FROM kea;` liste de nombreuses tables : celles de la configuration (`dhcp4_*`, `dhcp6_*`), les réservations (`hosts`, `ipv6_reservations`) et, plus loin dans la liste, les tables de baux comme `lease4`, interrogée ci-dessus.

```bash
mariadb -u kea -p******** -h 127.0.0.1 -e "SHOW TABLES FROM kea;"
```

![Figure 9](kea-figure09.jpg)

*Figure 9 – Extrait de SHOW TABLES FROM kea : tables créées par kea-admin db-init.*

### 9.6 Problème de démarrage et correction

Au redémarrage de la VM, Kea démarrait parfois avant MariaDB et échouait : `Can't connect to MySQL 127.0.0.1:3306`. On impose l'ordre de démarrage avec un fichier « drop-in » systemd :

```bash
sudo mkdir -p /etc/systemd/system/kea-dhcp4-server.service.d
sudo tee /etc/systemd/system/kea-dhcp4-server.service.d/mariadb.conf <<'EOF'
[Unit]
After=mariadb.service
Wants=mariadb.service
EOF
sudo systemctl daemon-reload
```

`After=` fixe l'ordre (Kea après MariaDB) et `Wants=` démarre MariaDB si besoin. Le service Kea n'est pas modifié : le drop-in s'ajoute à sa définition et survit aux mises à jour du paquet.

## 10. Étape 7 : l'API REST avec `kea-ctrl-agent`

### 10.1 Ce qu'il faut côté `kea-dhcp4`

Pour que l'API puisse lire les baux, `kea-dhcp4` doit faire deux choses, ajoutées dans son fichier (annexe A) :

- ouvrir un **socket de contrôle** : `kea-ctrl-agent` y envoie ses commandes ;
- charger la bibliothèque (hook) **`libdhcp_lease_cmds.so`**, qui apporte les commandes `lease4-get-all`, `lease4-get`, etc. Sans elle, Kea répondrait « command not supported ».

```json
"control-socket": {
  "socket-type": "unix",
  "socket-name": "/run/kea/kea4-ctrl-socket"
},
"hooks-libraries": [
  { "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so" }
]
```

Le cours ne montre pas ces deux blocs, mais ils sont indispensables : l'API REST ne fait que transmettre au démon les commandes qu'il sait exécuter.

### 10.2 Installation et configuration de l'agent

```bash
sudo apt install -y kea-ctrl-agent
sudo cp /etc/kea/kea-ctrl-agent.conf /etc/kea/kea-ctrl-agent.conf.bak
sudo nano /etc/kea/kea-ctrl-agent.conf     # contenu en annexe B
```

L'agent écoute en HTTP sur `127.0.0.1:8000` : il n'est joignable que depuis le serveur lui-même.

### 10.3 Deux obstacles

**AppArmor.** Le test `sudo kea-ctrl-agent -t /etc/kea/kea-ctrl-agent.conf` échouait avec `Unable to open file`, alors que le fichier était correct. Le journal du noyau (`journalctl -k`) donnait la raison : le profil AppArmor du programme lui refusait des capacités (`dac_override`, `dac_read_search`) pour lire `/etc/kea` (extrait) :

```text
apparmor="DENIED" operation="capable" profile="kea-ctrl-agent" comm="kea-ctrl-agent" capname="dac_read_search"
apparmor="DENIED" operation="capable" profile="kea-ctrl-agent" comm="kea-ctrl-agent" capname="dac_override"
```

Correction : on passe ce profil en mode « complain » (il journalise au lieu de bloquer).

```bash
sudo aa-complain /usr/sbin/kea-ctrl-agent
```

**Condition de démarrage.** Le service de Ubuntu refusait ensuite de démarrer : il exige que le fichier `/etc/kea/kea-api-password` ne soit pas vide (`ConditionFileNotEmpty`), car le paquet suppose une API protégée par mot de passe.

![Figure 10](kea-figure10.jpg)

*Figure 10 – kea-ctrl-agent ignoré par systemd : ConditionFileNotEmpty=/etc/kea/kea-api-password non satisfaite.*

La configuration du cours n'utilise pas d'authentification et l'agent n'écoute qu'en local : on a donc seulement donné une valeur à ce fichier pour lever la condition.

```bash
echo "********" | sudo tee /etc/kea/kea-api-password > /dev/null
sudo chown root:_kea /etc/kea/kea-api-password
sudo chmod 640 /etc/kea/kea-api-password
sudo systemctl restart kea-ctrl-agent
sudo systemctl status kea-ctrl-agent --no-pager
ss -tlnp | grep 8000
```

Le service passe à `active (running)` et `ss` montre `127.0.0.1:8000` en écoute.

### 10.4 Lire les baux par l'API

```bash
curl -s -X POST -H "Content-Type: application/json" \
  -d '{"command":"lease4-get-all","service":["dhcp4"]}' \
  http://127.0.0.1:8000/ | python3 -m json.tool
```

La requête POST contient une commande en JSON (`lease4-get-all`) et le service visé (`dhcp4`) : l'agent la transmet à `kea-dhcp4` par le socket de contrôle et renvoie sa réponse.

![Figure 11](kea-figure11.jpg)

*Figure 11 – Réponse de l'API : « 1 IPv4 lease(s) found. », bail de 192.168.50.50.*

| Champ | Valeur | Signification |
|---|---|---|
| `result` | `0` | la commande a réussi |
| `text` | `1 IPv4 lease(s) found.` | un seul bail actif |
| `ip-address` | `192.168.50.50` | l'adresse réservée |
| `hw-address` | `08:00:27:8c:a7:6c` | la MAC du client |
| `hostname` | `client-reserve` | le nom fixé par la réservation |
| `subnet-id` | `1` | le sous-réseau de la configuration |
| `valid-lft` | `3600` | durée du bail en secondes |
| `cltt` | `1796328185` | date de la dernière transaction : 20:03:05 UTC, l'heure du troisième essai de la section 8 |

C'est le second point de vérification du sujet : la commande `lease4-get-all` renvoie bien le bail du client, lu depuis la base MariaDB.

## 11. Récapitulatif des vérifications

| Consigne du sujet | Preuve | Figure |
|---|---|---|
| 1. Installation, sous-réseau, pool, réservation | `kea-dhcp4 -V`, configuration (section 5, annexe A) | – |
| 2. Validation `kea-dhcp4 -t` puis redémarrage | code retour 0, service `active (running)` | section 6 |
| 3. DORA observé dans Wireshark | Discover / Offer / Request / ACK, même identifiant de transaction | 4, 5 |
| 4. Adresse réservée systématique | trois essais, trois transactions, toujours `192.168.50.50` ; Release puis DORA en capture | 7, 8 |
| 5. Backend MySQL et API REST | bail dans `lease4` (MariaDB), tables créées, réponse de `lease4-get-all` | 9, 11 |

## 12. Problèmes rencontrés

### 12.1 Un autre serveur DHCP répondait (conflit sur le port 67)

Première panne : Kea était `active (running)` mais le client recevait **`192.168.50.47`** au lieu de l'adresse prévue. Dans Wireshark, l'Offer venait bien de `192.168.50.254`, mais proposait `.47` : ce n'était pas Kea qui répondait.

![Figure 12](kea-figure12.jpg)

*Figure 12 – Le client a obtenu 192.168.50.47 : ce n'est pas l'adresse réservée.*

![Figure 13](kea-figure13.jpg)

*Figure 13 – Wireshark : Offer pour 192.168.50.47, envoyé par l'ancien serveur DHCP.*

**Diagnostic.** `ss -ulnp | grep :67` montrait que le port UDP 67 était tenu par `dhcpd` (le démon d'`isc-dhcp-server`, encore installé sur la VM) : c'est lui qui répondait aux clients, avec sa propre configuration. Le service Kea apparaissait pourtant « actif » : un `active (running)` ne prouve pas que c'est lui qui répond.

**Correction.** Arrêt et désactivation d'`isc-dhcp-server`, sur le serveur et sur le clone (qui en avait hérité par clonage), puis redémarrage de Kea :

```bash
sudo systemctl disable --now isc-dhcp-server
sudo systemctl restart kea-dhcp4-server
sudo ss -ulnp | grep ':67 '
```

Le port 67 est ensuite tenu par `kea-dhcp4` (résultat à la section 6) et le client reçoit `192.168.50.50`.

### 12.2 Adaptateur 2 du serveur en « Réseau interne »

Le serveur n'était plus joignable en SSH depuis le PC. Son adaptateur 2 était réglé sur « Réseau interne » au lieu de « Accès par pont » : `enp0s8` recevait une adresse du réseau de test (`192.168.50.46`) au lieu de celle du réseau domestique.

![Figure 14](kea-figure14.jpg)

*Figure 14 – enp0s8 du serveur avec 192.168.50.46 : adaptateur 2 mal réglé.*

**Correction.** Adaptateur 2 repassé en « Accès par pont » sur la carte Wi-Fi (figure 2) : le serveur a retrouvé `192.168.1.56` et le SSH.

### 12.3 Kea démarrait avant MariaDB

Voir 9.6 : un fichier drop-in impose l'ordre de démarrage.

### 12.4 `kea-ctrl-agent` : AppArmor et mot de passe d'API

Voir 10.3.

### 12.5 Un redémarrage de l'interface ne montre pas le DORA complet

Avec NetworkManager (`nmcli device disconnect` puis `connect`), Wireshark ne montrait que **Request** et **ACK**. Le client se souvenait de son ancien bail et l'a simplement redemandé, sans Discover ni Offer (état INIT-REBOOT du protocole). Pour voir le cycle complet, il faut un client sans mémoire : `dhclient -r` puis `dhclient -v` (section 7).

![Figure 15](kea-figure15.jpg)

*Figure 15 – Avec NetworkManager : seulement Request et ACK, pas de Discover ni d'Offer.*

### 12.6 Wireshark : filtre et droits

- Le filtre `bootp` fonctionne mais Wireshark le déclare obsolète au profit de `dhcp`. Les fautes de frappe (`bootps`, `boopt`) donnent un filtre rouge : Wireshark affiche alors toute la capture sans filtrer, ce qui donne l'impression que « rien ne change ».
- Sans les droits root, Wireshark ne listait pas les interfaces : il faut le lancer avec `sudo wireshark`.

### 12.7 Collage d'un fichier JSON par SSH

Un fichier collé dans un terminal SSH peut être déformé (indentation, caractères perdus). Chaque fichier a donc été relu (`grep`, `cat`) puis validé par `kea-dhcp4 -t` ou `kea-ctrl-agent -t` avant de redémarrer le service.

## 13. Différences avec le cours

| Point | Cours | Ce TP | Raison |
|---|---|---|---|
| Version de Kea | 2.4.1 | 2.6.3 | version fournie par Ubuntu 25.10 |
| Sous-réseau | `192.168.10.0/24` | `192.168.50.0/24` | adaptation au réseau privé hôte de la maquette |
| Réservation | `08:00:27:aa:bb:cc` → `.10.50` | `08:00:27:8c:a7:6c` → `.50.50` | MAC réelle du clone |
| Serveur de bases | `mysql-server` 8.0 | MariaDB 11.8.3 | déjà installé (TP SSH), compatible avec le backend `mysql` de Kea |
| Identifiants de la base | `kea` / `********` / `localhost` | `kea` / `********` / `127.0.0.1` | simple choix de TP |
| `control-socket` et hook `lease_cmds` | absents de l'exemple | ajoutés | indispensables pour `lease4-get-all` |
| `kea-api-password` | non évoqué | fichier rempli | condition imposée par le service Ubuntu |
| AppArmor | non évoqué | profil `kea-ctrl-agent` en mode complain | le profil bloquait la lecture de `/etc/kea` |

## 14. Sécurité

- L'API REST écoute uniquement sur `127.0.0.1:8000` et **sans authentification** : acceptable pour un TP en local, pas pour un serveur réel. En production, on active l'authentification de l'agent (le fichier `kea-api-password` est prévu pour cela), on passe en HTTPS et on filtre les accès.
- Le mot de passe de la base apparaît en clair dans `kea-dhcp4.conf` : le fichier doit rester lisible seulement par `root` et par l'utilisateur `_kea`. Les mots de passe du TP sont trop faibles pour autre chose qu'une maquette.
- Passer AppArmor en mode « complain » désactive la protection du profil. En production, on préférerait corriger le profil (autoriser les capacités nécessaires) plutôt que de le relâcher.
- Un serveur DHCP « pirate » sur le même réseau peut distribuer de fausses passerelles ou de faux DNS : c'est pourquoi un seul serveur DHCP doit répondre sur un réseau donné (voir 12.1).

## 15. Conclusion

Le TP a permis de déployer un serveur DHCP Kea complet. Il distribue des adresses d'un pool (`.100`–`.200`), impose une adresse fixe à un client identifié par sa MAC (`192.168.50.50`, vérifiée trois fois de suite), et le cycle DORA a été observé dans Wireshark. Les baux sont stockés dans MariaDB et consultables par l'API REST de `kea-ctrl-agent`, ce qui ouvre la voie à l'automatisation (scripts, supervision). Les problèmes rencontrés montrent que, pour un service réseau, « actif » ne suffit pas : il faut vérifier que le service écoute vraiment (`ss`), qu'il est le seul à répondre, et que ses dépendances (base de données, AppArmor, réseau VirtualBox) sont en place.

---

## Annexe A – `/etc/kea/kea-dhcp4.conf` (version finale, relevée sur le serveur)

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "enp0s3" ]
    },

    "control-socket": {
      "socket-type": "unix",
      "socket-name": "/run/kea/kea4-ctrl-socket"
    },

    "hooks-libraries": [
      {
        "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so"
      }
    ],

    "lease-database": {
      "type": "mysql",
      "name": "kea",
      "user": "kea",
      "password": "********",
      "host": "127.0.0.1",
      "port": 3306
    },

    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,

    "authoritative": true,

    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.50.0/24",

        "pools": [
          { "pool": "192.168.50.100 - 192.168.50.200" }
        ],

        "option-data": [
          { "name": "routers", "data": "192.168.50.254" },
          { "name": "domain-name-servers", "data": "1.1.1.1, 8.8.8.8" },
          { "name": "domain-name", "data": "lab.local" }
        ],

        "reservations": [
          {
            "hw-address": "08:00:27:8c:a7:6c",
            "ip-address": "192.168.50.50",
            "hostname": "client-reserve"
          }
        ]
      }
    ]
  }
}
```

## Annexe B – `/etc/kea/kea-ctrl-agent.conf`

```json
{
  "Control-agent": {
    "http-host": "127.0.0.1",
    "http-port": 8000,

    "control-sockets": {
      "dhcp4": {
        "socket-type": "unix",
        "socket-name": "/run/kea/kea4-ctrl-socket"
      }
    },

    "loggers": [
      {
        "name": "kea-ctrl-agent",
        "output_options": [ { "output": "syslog" } ],
        "severity": "INFO"
      }
    ]
  }
}
```

## Annexe C – Commandes utiles

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf        # valider la configuration
sudo systemctl restart kea-dhcp4-server          # redémarrer Kea
sudo journalctl -u kea-dhcp4-server -f           # suivre le journal
sudo ss -ulnp | grep ':67 '                      # qui écoute sur le port DHCP ?
sudo dhclient -r enp0s3 ; sudo dhclient -v enp0s3   # (client) libérer puis redemander
mariadb -u kea -p******** -h 127.0.0.1 -e "SELECT INET_NTOA(address), HEX(hwaddr), hostname, expire FROM kea.lease4;"
curl -s -X POST -H "Content-Type: application/json" \
  -d '{"command":"lease4-get-all","service":["dhcp4"]}' http://127.0.0.1:8000/ | python3 -m json.tool
```
