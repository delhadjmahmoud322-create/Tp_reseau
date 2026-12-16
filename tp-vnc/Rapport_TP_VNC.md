# Rapport de TP – VNC : prise de contrôle distante sécurisée par tunnel SSH

**Étudiant :** Mamoudou Talibé Diallo – L3 GLSI, DGI-ESP/UCAD  
**Enseignant :** Dr GUEYE – Services Réseaux Avancés, 2026-2027  
**Travail réalisé le :** 19 novembre 2026 (installation, connexion, tunnel) ; vérification du chiffrement complétée le 16 décembre 2026

---

## 1. Objectif

Configurer un serveur VNC sur une machine Linux pour en prendre le contrôle à distance, depuis une machine cliente, de façon sécurisée. Le sujet comporte trois parties :

1. installer et configurer le serveur VNC (TigerVNC) et un bureau léger (XFCE) ;
2. se connecter depuis une machine cliente avec un client VNC ;
3. sécuriser la connexion avec un tunnel SSH, puis vérifier que la connexion passe bien par SSH.

La suite du sujet (noVNC, accès par navigateur) fait l'objet d'un rapport séparé : `tp-novnc/Rapport_TP_noVNC.md`.

## 2. Rappels

- **VNC** (*Virtual Network Computing*) partage l'écran d'une machine. Le serveur envoie l'image de son écran, et le client renvoie les mouvements de la souris et les touches du clavier. Le protocole s'appelle **RFB** (*Remote Framebuffer*) et ne dépend pas du système d'exploitation.
- **Numéro de port.** Un serveur VNC écoute sur le port **5900 + numéro d'affichage** : l'affichage `:1` utilise le port 5901, l'affichage `:2` le port 5902.
- **Sécurité.** Le mot de passe VNC (méthode `VncAuth`) est faible, et les données échangées ne sont pas chiffrées. Il faut donc faire passer VNC dans un canal chiffré : le **tunnel SSH**.
- **Tunnel SSH.** `ssh -L port_local:hôte:port_distant utilisateur@serveur` redirige un port de la machine locale vers un service de la machine distante, à l'intérieur d'une connexion SSH chiffrée. Seul le port 22 est utilisé sur le réseau.
- **TigerVNC** fournit le serveur `Xtigervnc` : un serveur X virtuel, qui affiche le bureau dans une session propre, sans écran physique. **XFCE** est l'environnement de bureau léger lancé dans cette session.

## 3. Environnement

| Élément | Valeur |
|---|---|
| Serveur VNC | VM Ubuntu 25.10 sous VirtualBox, nom `mahmoud-talibe-VirtualBox`, utilisateur `mahmoud-talibe` |
| Adresse de la VM | `192.168.1.90` le 19 novembre (mode pont) ; `192.168.1.56` le 16 décembre |
| Client | PC Windows (`Talibe_Laptop`), PowerShell 5.1 avec le client OpenSSH |
| Client VNC | TigerVNC Viewer 1.16.2 |
| Logiciels du serveur | `tigervnc-standalone-server`, `tigervnc-common`, XFCE (`xfce4`) |
| Session VNC | affichage `:2`, port **5902** |

## 4. Partie 1 – Installation et configuration du serveur

### 4.1 Mise à jour et installation de TigerVNC

Commandes du sujet :

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install tigervnc-standalone-server -y
```

Sur la VM, le paquet installé est `tigervnc-standalone-server` avec `tigervnc-common`. L'installation a d'abord été bloquée par le verrou d'`apt` (voir 7.1). La mise à jour de l'index s'est ensuite déroulée normalement :

```text
$ sudo apt update
Atteint : 1 http://sn.archive.ubuntu.com/ubuntu questing InRelease
Atteint : 2 http://sn.archive.ubuntu.com/ubuntu questing-updates InRelease
Atteint : 3 http://sn.archive.ubuntu.com/ubuntu questing-backports InRelease
Atteint : 4 http://security.ubuntu.com/ubuntu questing-security InRelease
189 paquets peuvent être mis à jour. Exécutez « apt list --upgradable » pour les voir.
```

### 4.2 Environnement de bureau

Le sujet demande d'installer un bureau léger si la machine n'en a pas :

```bash
sudo apt install xfce4 xfce4-goodies -y
```

XFCE est présent sur la VM et fonctionne dans la session VNC (voir 4.4 et la figure 3).

### 4.3 Première session : test du serveur seul

Sur Ubuntu 25.10, la commande s'appelle `tigervncserver` (le sujet écrit `vncserver`). Pour vérifier le serveur VNC indépendamment du bureau, une première session a été lancée avec un simple terminal `xterm` à la place de XFCE :

```bash
tigervncserver :2 -localhost yes -geometry 1280x720 -depth 24 -xstartup /usr/bin/xterm
tigervncserver -list
```

```text
New Xtigervnc server 'mahmoud-talibe-VirtualBox:2 (mahmoud-talibe)' on port 5902 for display :2.
Use xtigervncviewer -SecurityTypes VncAuth -passwd /home/mahmoud-talibe/.config/tigervnc/passwd :2 to connect to the VNC server.

TigerVNC server sessions:

X DISPLAY #     RFB PORT #      RFB UNIX PATH   PROCESS ID #    SERVER
2               5902                            4760            Xtigervnc
```

Le serveur affiche le port associé à l'affichage `:2` : **5902** (5900 + 2). L'option `-localhost yes` limite l'écoute à l'interface locale de la VM : le serveur n'accepte donc que des connexions venues de la VM elle-même, c'est-à-dire du tunnel SSH. Le mot de passe VNC est enregistré dans `~/.config/tigervnc/passwd` (droits `600`).

### 4.4 Test de XFCE dans la session

Avant de modifier la configuration, XFCE a été lancé à la main dans la session `:2`, en gardant la sortie dans un fichier :

```bash
DISPLAY=:2 timeout 20 dbus-run-session -- startxfce4 > ~/xfce-test.log 2>&1
tail -n 40 ~/xfce-test.log
```

Le journal montre que le panneau et les services de XFCE démarrent. Les avertissements affichés sont sans gravité pour le TP (par exemple `Your compositor does not support the wlr_foreign_toplevel_manager_v1 protocol`, ou `light-locker : Is LightDM running?`, car il n'y a pas de gestionnaire de connexion dans une session VNC).

### 4.5 Fichier `xstartup`

Le fichier `~/.vnc/xstartup` décrit ce que la session VNC lance au démarrage. Le sujet propose trois lignes (`xrdb`, `startxfce4 &`). Le fichier utilisé ici est plus complet (annexe A) :

```sh
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
unset WAYLAND_DISPLAY
export GDK_BACKEND=x11
export QT_QPA_PLATFORM=xcb
export XDG_SESSION_TYPE=x11
export XDG_CURRENT_DESKTOP=XFCE
exec dbus-run-session -- startxfce4 > $HOME/.vnc/xfce-erreurs.log 2>&1
```

| Ligne | Rôle |
|---|---|
| `unset SESSION_MANAGER`, `unset DBUS_SESSION_BUS_ADDRESS` | ne pas réutiliser le gestionnaire de session ni le bus D-Bus d'une autre session |
| `unset WAYLAND_DISPLAY`, `GDK_BACKEND=x11`, `QT_QPA_PLATFORM=xcb`, `XDG_SESSION_TYPE=x11` | forcer X11 : `Xtigervnc` est un serveur X, et non un compositeur Wayland |
| `XDG_CURRENT_DESKTOP=XFCE` | indiquer aux applications que le bureau est XFCE |
| `exec dbus-run-session -- startxfce4` | lancer XFCE avec son propre bus D-Bus ; `exec` remplace le script, la session s'arrête avec XFCE |
| `> $HOME/.vnc/xfce-erreurs.log 2>&1` | garder les messages et les erreurs dans un fichier, pour le diagnostic |

Le script est exécutable (`-rwxrwxr-x`), comme le demande le sujet (`chmod +x ~/.vnc/xstartup`).

Le fichier `~/.vnc/config` donne les options par défaut des sessions (annexe B) :

```text
session=xfce
localhost=yes
geometry=1920x1080
depth=24
```

### 4.6 Session finale

La session `:2` est relancée avec ces fichiers. La commande `tigervncserver -list` et le test d'écoute du port montrent la session active, et que le port 5902 n'écoute **que sur l'adresse locale** (`127.0.0.1` et `::1`) :

![Figure 1](vnc-figure01.jpg)

*Figure 1 – Session TigerVNC `:2` (processus `Xtigervnc`, port 5902) ; `ss -ltn` : le port 5902 n'écoute que sur 127.0.0.1 et [::1].*

## 5. Partie 2 – Connexion depuis la machine cliente

### 5.1 Installation du client

Le client est **TigerVNC Viewer**, de la même famille que le serveur (version 1.16.2, 64 bits). Il se télécharge depuis SourceForge, où la page propose les fichiers `tigervnc64-1.16.2.exe` et ses variantes :

![Figure 2](vnc-figure02.jpg)

*Figure 2 – Page de téléchargement de TigerVNC Viewer 1.16.2 (SourceForge).*

### 5.2 Connexion et test

Le sujet demande d'entrer l'adresse IP du serveur suivie du numéro d'affichage (par exemple `192.168.1.168:1`). Ici, le serveur n'écoute que sur son adresse locale (voir 4.6) : la connexion directe par l'adresse IP de la VM n'est pas possible, et le client passe par le tunnel de la partie 3 en se connectant à `localhost:5902`. Après la saisie du mot de passe VNC, le bureau de la VM s'affiche dans la fenêtre du client :

![Figure 3](vnc-figure03.jpg)

*Figure 3 – TigerVNC Viewer connecté à `mahmoud-talibe-VirtualBox:2` : le bureau XFCE de la VM (panneau Applications, dock, icônes) s'affiche sur le PC Windows.*

Le titre de la fenêtre (`mahmoud-talibe-VirtualBox:2 (mahmoud-talibe)`) est celui de la session `:2` ; l'horloge du bureau (2026-11-19, 11:02) est celle de la VM. Le curseur de la souris est visible sur le dock : la souris est bien transmise au serveur.

## 6. Partie 3 – Sécurisation avec un tunnel SSH

### 6.1 Création du tunnel

Sur le PC Windows, dans PowerShell :

```powershell
ssh -L 5902:localhost:5902 mahmoud-talibe@192.168.1.90
```

![Figure 4](vnc-figure04.jpg)

*Figure 4 – Tunnel SSH ouvert depuis PowerShell : `ssh -L 5902:localhost:5902 mahmoud-talibe@192.168.1.90`, puis l'invite de la VM.*

Lecture de la commande :

| Élément | Signification |
|---|---|
| `-L` | redirection de port locale (*Local forward*) |
| `5902` (1er) | port ouvert sur le PC, sur `localhost` |
| `localhost:5902` | destination, **vue depuis le serveur** : le port 5902 de la VM |
| `mahmoud-talibe@192.168.1.90` | compte et adresse du serveur SSH |

La fenêtre doit rester ouverte tant que le tunnel sert. Le sujet utilise le port 5901 ; ici la session est `:2`, donc 5902 des deux côtés.

### 6.2 Connexion à travers le tunnel

Dans TigerVNC Viewer, l'adresse saisie est `localhost:5902` et non l'adresse de la VM. Le client parle au port local du PC, que SSH transporte, chiffré, jusqu'au port 5902 de la VM (figure 3).

### 6.3 Vérification du chiffrement

Le sujet propose de consulter les journaux SSH du serveur ou d'analyser le trafic. Cette vérification a été faite le 16 décembre 2026, avec le tunnel ouvert et la visionneuse connectée. À cette date, la VM avait l'adresse `192.168.1.56` et le PC `192.168.1.103`.

**Connexions établies sur le serveur :**

```bash
sudo ss -tnp | grep -E '5902|:22 '
```

```text
ESTAB 0 36  192.168.1.56:22   192.168.1.103:58709 users:(("sshd-session",pid=6929,fd=9),("sshd-session",pid=6867,fd=9))
ESTAB 0 0     127.0.0.1:5902      127.0.0.1:48062 users:(("Xtigervnc",pid=1919,fd=18))
ESTAB 0 0     127.0.0.1:48062     127.0.0.1:5902  users:(("sshd-session",pid=7312,fd=13))
ESTAB 0 0   192.168.1.56:22   192.168.1.103:62014 users:(("sshd-session",pid=7312,fd=9),("sshd-session",pid=7274,fd=9))
```

**Journal SSH :**

```bash
sudo journalctl -u ssh --since "today" --no-pager | grep -E 'Accepted|session opened' | tail -3
```

```text
déc. 16 22:02:21 ... sshd-session[6867]: pam_unix(sshd:session): session opened for user mahmoud-talibe(uid=1000) by mahmoud-talibe(uid=0)
déc. 16 22:06:36 ... sshd-session[7274]: Accepted publickey for mahmoud-talibe from 192.168.1.103 port 62014 ssh2: RSA SHA256:epbX4+iv...
déc. 16 22:06:36 ... sshd-session[7274]: pam_unix(sshd:session): session opened for user mahmoud-talibe(uid=1000) by mahmoud-talibe(uid=0)
```

**Lecture des résultats :**

- Le serveur VNC (`Xtigervnc`, PID 1919) n'a qu'**une seule connexion**, sur `127.0.0.1:5902`. Son interlocuteur est le processus **`sshd-session` de PID 7312** : le trafic VNC lui arrive de SSH, pas du réseau.
- Ce même PID 7312 porte la connexion SSH venue du PC (`192.168.1.103:62014`). Le journal confirme ce port : `Accepted publickey ... from 192.168.1.103 port 62014`. C'est donc bien le **tunnel** qui transporte VNC.
- Aucune connexion ne va directement de `192.168.1.103` vers le port 5902 : sur le réseau, il ne circule que du trafic SSH (port 22), donc chiffré.
- L'autre ligne du port 22 (`192.168.1.103:58709`, session ouverte à 22:02) est une deuxième session SSH, ouverte pour taper les commandes de vérification.

## 7. Problèmes rencontrés

### 7.1 Verrou d'`apt` pendant l'installation (19 novembre)

L'installation de TigerVNC affichait en boucle `Impossible d'obtenir le verrou /var/lib/dpkg/lock-frontend`, tenu par le processus `unattended-upgrade` (PID 6085). La commande `ps -p 6085 -o pid,cmd` puis `sudo fuser /var/lib/dpkg/lock-frontend` ont identifié le processus. Ce processus est la mise à jour automatique d'Ubuntu : tant qu'il travaille, il garde le verrou d'`apt`. Une fois le verrou libéré, `sudo apt update` puis `sudo apt install -y tigervnc-standalone-server tigervnc-common` ont pu être relancés, et le serveur est bien installé (la session `:2` fonctionne).

### 7.2 Un bureau qui doit tourner sous X11

Le journal de XFCE (4.4) mentionne des protocoles Wayland que le serveur VNC ne fournit pas. Par précaution, le fichier `xstartup` force X11 (`GDK_BACKEND`, `QT_QPA_PLATFORM`, `XDG_SESSION_TYPE`) et efface les variables héritées d'une autre session. Il garde aussi les erreurs dans `~/.vnc/xfce-erreurs.log`, ce qui permet de diagnostiquer un bureau qui ne démarre pas.

### 7.3 Adresse de la VM qui change

Le 19 novembre, la VM avait `192.168.1.90` (mode pont). Le 16 décembre, elle a `192.168.1.56` (et `192.168.50.10` sur le réseau host-only du TP DNS). Le tunnel utilise l'adresse du moment : la commande `ssh -L` reste la même, seule l'adresse change.

### 7.4 Mot de passe VNC oublié (16 décembre)

Le mot de passe VNC a été oublié. Il se réinitialise avec `vncpasswd` (question « view-only password » : `n`), puis on redémarre la session pour qu'elle soit prise en compte :

```bash
vncpasswd
systemctl --user restart vnc.service novnc.service
tigervncserver -list
```

Les services `vnc.service` et `novnc.service` sont ceux créés dans le TP noVNC (rapport `tp-novnc`, section 9). Après le redémarrage, la connexion avec le nouveau mot de passe fonctionne.

## 8. Différences avec le sujet

| Point | Sujet | Réalisation | Raison |
|---|---|---|---|
| Commande du serveur | `vncserver :1` | `tigervncserver :2` | nom de la commande sous Ubuntu 25.10 ; affichage `:2` |
| Port | 5901 | 5902 | port = 5900 + numéro d'affichage |
| `xstartup` | 3 lignes (`xrdb`, `startxfce4 &`) | script complet, X11 forcé, journal d'erreurs | bureau fiable dans la session (7.2) |
| Écoute du serveur | non précisée (connexion directe par IP) | `localhost=yes` : loopback uniquement | le port VNC n'est pas exposé au réseau |
| Partie 2 | connexion directe `IP:1` | connexion par le tunnel, `localhost:5902` | conséquence de l'écoute locale |
| Client | RealVNC Viewer | TigerVNC Viewer 1.16.2 | même famille que le serveur |
| Fichier du mot de passe | `~/.vnc/passwd` | `~/.config/tigervnc/passwd` | emplacement des versions récentes de TigerVNC |
| Compte | `root` (captures du sujet) | utilisateur `mahmoud-talibe` | une session de bureau ne se lance pas en `root` |

## 9. Questions de compréhension

**Pourquoi le port est-il 5902 ?**  
VNC écoute sur 5900 plus le numéro d'affichage. La session est `:2`, donc 5902.

**Pourquoi un tunnel SSH ?**  
Le protocole VNC ne chiffre pas les données, et le mot de passe VNC est faible. Le tunnel enveloppe tout le trafic dans une connexion SSH chiffrée, et le serveur VNC n'a pas besoin d'être joignable depuis le réseau.

**Que fait `localhost=yes` (ou `-localhost yes`) ?**  
Le serveur n'écoute que sur 127.0.0.1 et ::1. Une machine du réseau ne peut pas atteindre le port 5902 directement : le seul chemin est le tunnel SSH, qui aboutit sur la VM elle-même (figure 1 et vérification 6.3).

**Pourquoi RealVNC affiche-t-il « Unencrypted connection » avec le tunnel ?**  
Le message concerne le protocole VNC lui-même, qui n'est pas chiffré. Le client ne voit pas le tunnel : il se connecte en clair à `localhost:5902`. Le chiffrement est assuré par SSH entre le PC et la VM.

**Différence entre VNC, SSH et RDP ?**  
SSH donne un terminal chiffré. VNC transmet l'image de l'écran, quel que soit le système, mais sans chiffrement. RDP est le bureau à distance de Windows : plus rapide, chiffré, et réservé aux machines Windows (ou à un serveur compatible).

**À quoi sert `xstartup` ?**  
C'est le script lancé quand la session VNC démarre. Il choisit le bureau (XFCE) et prépare l'environnement.

## 10. Sécurité

- Le mot de passe VNC (`VncAuth`) est tronqué à 8 caractères et protégé par un chiffrement faible : on ne s'appuie pas sur lui pour la confidentialité, c'est le tunnel SSH qui protège le trafic.
- Le port 5902 n'est pas exposé : le serveur n'écoute que sur l'adresse locale. Le seul port ouvert vers le réseau est le port 22 de SSH.
- Le fichier `~/.config/tigervnc/passwd` est en droits `600` (lisible seulement par son propriétaire) et n'est jamais versionné dans le dépôt Git.
- La connexion SSH se fait par clé publique (journal : `Accepted publickey`), ce qui évite d'envoyer un mot de passe sur le réseau.
- Le mot de passe VNC du TP est un mot de passe de maquette : il ne figure ni dans ce rapport, ni dans les captures, ni dans le dépôt.

## 11. Conclusion

Le TP a mis en place un accès graphique à une VM Linux : TigerVNC fournit la session `:2` avec le bureau XFCE, TigerVNC Viewer s'y connecte depuis Windows, et un tunnel SSH chiffre la liaison. La vérification montre que le seul trafic réseau est du SSH et que le serveur VNC ne reçoit ses connexions que par le tunnel. Les difficultés rencontrées (verrou d'`apt`, bureau sous X11, mot de passe oublié) ont conduit à un `xstartup` robuste et à une session lancée comme service, réutilisée pour le TP noVNC.

---

## Annexe A – `~/.vnc/xstartup`

```sh
#!/bin/sh
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
unset WAYLAND_DISPLAY
export GDK_BACKEND=x11
export QT_QPA_PLATFORM=xcb
export XDG_SESSION_TYPE=x11
export XDG_CURRENT_DESKTOP=XFCE
exec dbus-run-session -- startxfce4 > $HOME/.vnc/xfce-erreurs.log 2>&1
```

## Annexe B – `~/.vnc/config`

```text
session=xfce
localhost=yes
geometry=1920x1080
depth=24
```

## Annexe C – Commandes utiles

| Action | Commande |
|---|---|
| Lancer une session | `tigervncserver :2 -localhost yes -geometry 1280x720 -depth 24` |
| Lister les sessions | `tigervncserver -list` |
| Arrêter une session | `tigervncserver -kill :2` |
| Changer le mot de passe VNC | `vncpasswd` |
| Vérifier l'écoute du port | `ss -ltn \| grep 5902` |
| Ouvrir le tunnel (PC Windows) | `ssh -L 5902:localhost:5902 utilisateur@adresse_vm` |
| Se connecter (client) | TigerVNC Viewer, adresse `localhost:5902` |
| Voir les connexions et leur processus | `sudo ss -tnp \| grep -E '5902\|:22 '` |
| Journal des connexions SSH | `sudo journalctl -u ssh --since "today"` |
| Journal d'erreurs de XFCE | `tail -n 30 ~/.vnc/xfce-erreurs.log` |
