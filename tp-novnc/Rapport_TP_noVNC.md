# Rapport de TP – Accès noVNC (contrôle à distance par navigateur)

**Étudiant :** Mamoudou Talibé Diallo – L3 GLSI, DGI-ESP/UCAD  
**Cours :** Services Réseaux Avancés – Dr GUEYE – 2026-2027  
**Date :** 3 décembre 2026

## 1. Objectif

Donner accès au bureau graphique d'une machine Linux depuis un simple navigateur web, sans installer de client VNC. Pour cela, on combine un serveur VNC (TigerVNC), le client web noVNC, le proxy websockify et un tunnel SSH pour sécuriser la liaison.

## 2. Environnement

| Rôle | Machine | Système | Adresse IP |
|------|---------|---------|------------|
| Serveur VNC + noVNC | VM VirtualBox (accès par pont) | Ubuntu 25.10, XFCE, TigerVNC | 192.168.1.90 |
| Client | PC hôte Windows (navigateur + PowerShell) | Windows 11 | 192.168.1.5 |

La session VNC existante de la machine utilise l'affichage `:2`, donc le port **5902** (le sujet prend `:1` et 5901). Le serveur TigerVNC et XFCE étaient déjà installés lors du TP VNC.

## 3. Étape 1 : installation de noVNC et de websockify

```bash
sudo apt update
sudo apt install -y git websockify
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
ls /opt/noVNC
```

Le sujet installe websockify avec `pip3`. Sur Ubuntu 25.10, `pip3 install` est bloqué (environnement Python géré par le système) : le paquet `websockify` d'`apt` joue le même rôle. Le dépôt noVNC contient notamment `vnc.html` et le script `utils/novnc_proxy`.

## 4. Étape 2 : session VNC

La session VNC est lancée en local uniquement (`-localhost yes`), avec le script `~/.vnc/xstartup` qui démarre XFCE :

```bash
tigervncserver :2 -localhost yes -geometry 1280x720 -depth 24 -xstartup ~/.vnc/xstartup
```

Contenu du fichier `~/.vnc/xstartup` :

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

## 5. Étape 3 : lancer le proxy noVNC

```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5902
```

websockify écoute sur le port 6080 et relaie vers le serveur VNC `localhost:5902`. La page d'accueil de noVNC est alors servie à l'adresse `http://localhost:6080/vnc.html`.

## 6. Étape 4 : tunnel SSH

Pour que le trafic soit chiffré, on crée un tunnel SSH depuis le PC Windows. Le port 6080 du PC est redirigé vers le port 6080 de la VM :

```powershell
ssh -L 6080:localhost:6080 mahmoud-talibe@192.168.1.90
```

Cette fenêtre doit rester ouverte pendant toute l'utilisation. On ouvre ensuite `http://localhost:6080/vnc.html` dans le navigateur.

<p align="center"><img src="novnc-figure01.jpg" alt="Figure 1"><br><em>Figure 1 – Page d'accueil noVNC avec le bouton « Connecteur » (via le tunnel SSH).</em></p>

## 7. Problème rencontré : « Échec de connexion au serveur »

Au premier essai, un clic sur **Connecteur** affichait « Échec de connexion au serveur ». Le terminal du proxy montrait l'erreur `Failed to connect to localhost:5902: [Errno 111] Connection refused` : le proxy et le tunnel fonctionnaient, mais plus rien n'écoutait sur le port 5902.

<p align="center"><img src="novnc-figure02.jpg" alt="Figure 2"><br><em>Figure 2 – Le proxy ne peut pas joindre localhost:5902 (Connection refused).</em></p>

<p align="center"><img src="novnc-figure03.jpg" alt="Figure 3"><br><em>Figure 3 – Message d'erreur affiché par noVNC.</em></p>

**Diagnostic.** `tigervncserver -list` ne montrait aucune session : la session `:2` s'était arrêtée. Son journal indiquait `Trace/breakpoint trap (core dumped)`, puis `Killing Xtigervnc`.

**Correction.** La session a été relancée en imposant explicitement le script `xstartup` (option `-xstartup ~/.vnc/xstartup`). On a vérifié ensuite :

```bash
tigervncserver -list
ss -tlnp | grep 5902
```

`Xtigervnc` écoute alors sur `127.0.0.1:5902` et la connexion par noVNC aboutit.

## 8. Étape 5 : accès au bureau et tests

Après un clic sur **Connecteur** et la saisie du mot de passe VNC, le bureau XFCE de la VM s'affiche dans le navigateur.

<p align="center"><img src="novnc-figure04.jpg" alt="Figure 4"><br><em>Figure 4 – Bureau XFCE de la VM affiché dans le navigateur (localhost:6080).</em></p>

Un terminal ouvert dans ce bureau permet de tester les interactions (clavier, souris, lancement d'applications) :

```bash
cd /opt/noVNC
ls
```

<p align="center"><img src="novnc-figure05.jpg" alt="Figure 5"><br><em>Figure 5 – Terminal dans le bureau noVNC : contenu de /opt/noVNC.</em></p>

## 9. Étape 6 : stabilité du service (démarrage automatique)

Le problème de la section 7 montre qu'une session lancée à la main ne tient pas dans le temps. Le sujet demande aussi de vérifier que VNC et noVNC redémarrent seuls après un redémarrage de la machine. Deux services `systemd` utilisateur ont donc été créés.

`~/.config/systemd/user/vnc.service` :

```ini
[Unit]
Description=Session TigerVNC :2
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/tigervncserver :2 -fg -localhost yes -geometry 1280x720 -depth 24 -xstartup %h/.vnc/xstartup
ExecStop=/usr/bin/tigervncserver -kill :2
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
```

`~/.config/systemd/user/novnc.service` :

```ini
[Unit]
Description=Proxy noVNC (websockify)
After=vnc.service
Requires=vnc.service

[Service]
Type=simple
ExecStart=/opt/noVNC/utils/novnc_proxy --vnc localhost:5902 --listen localhost:6080
Restart=on-failure
RestartSec=5

[Install]
WantedBy=default.target
```

Activation :

```bash
sudo loginctl enable-linger mahmoud-talibe
systemctl --user daemon-reload
systemctl --user enable --now vnc.service novnc.service
```

`enable-linger` permet aux services de démarrer au boot sans qu'une session soit ouverte. Les deux services sont `enabled` et `active (running)`.

<p align="center"><img src="novnc-figure06.jpg" alt="Figure 6"><br><em>Figure 6 – État des services vnc et novnc : active (running), ports 5902 et 6080 en écoute.</em></p>

**Test de redémarrage.** La VM a été redémarrée avec `sudo reboot`, sans ouvrir de session. Après le redémarrage, le tunnel SSH a été relancé depuis Windows, puis :

```bash
systemctl --user is-active vnc.service novnc.service
ss -tlnp | grep -E "5902|6080"
```

Les deux services sont `active` et les ports 6080 et 5902 sont en écoute, avec de nouveaux numéros de processus : ils ont bien été relancés seuls. La connexion par le navigateur fonctionne sans aucune commande manuelle.

<p align="center"><img src="novnc-figure07.jpg" alt="Figure 7"><br><em>Figure 7 – Après redémarrage de la VM : services actifs et ports en écoute.</em></p>

## 10. Questions de réflexion

**Quelle est l'utilité de websockify dans l'architecture de noVNC ?**  
Un navigateur ne peut pas ouvrir de connexion TCP brute, alors que le serveur VNC parle le protocole RFB sur un socket TCP. websockify fait le pont : il accepte les connexions WebSocket du navigateur et les relaie en TCP vers le serveur VNC (ici `localhost:5902`). Dans ce TP, il sert aussi de serveur web pour les fichiers de noVNC (`vnc.html`).

**Quelles sont les différences entre noVNC et les autres clients VNC standards ?**  
noVNC est un client écrit en HTML5/JavaScript : il s'exécute dans le navigateur, sans installation, et communique en WebSocket par l'intermédiaire de websockify. Un client standard (RealVNC Viewer, TigerVNC Viewer, Remmina) est une application native qui parle directement RFB en TCP, sans proxy.

**Quels sont les avantages et inconvénients de noVNC par rapport à une application VNC native ?**

| | noVNC | Application native |
|---|---|---|
| Installation | Aucune : un navigateur suffit | Un logiciel à installer sur chaque poste |
| Plateformes | Tout appareil avec un navigateur moderne | Dépend du logiciel disponible |
| Architecture | Une brique de plus (websockify) à installer et à maintenir | Connexion directe au serveur VNC |
| Performances | Un peu moins bonnes (JavaScript, WebSocket) | Meilleures, plus de fonctions (presse-papier, transfert, qualité réglable) |
| Sécurité | Chiffrement à ajouter soi-même (tunnel SSH ou TLS) | Idem pour VNC classique, chiffrement possible selon le client |

## 11. Sécurité

- Le serveur VNC n'écoute que sur `127.0.0.1` (`-localhost yes`) et le proxy noVNC aussi (`--listen localhost:6080`) : rien n'est accessible directement depuis le réseau.
- L'accès passe uniquement par le tunnel SSH, qui chiffre le trafic ; sans lui, noVNC sans TLS transmettrait les données en clair.
- Le mot de passe VNC protège la session ; il doit être robuste.

## 12. Conclusion

Le TP a permis de mettre en place un accès au bureau d'une VM Linux depuis un navigateur : TigerVNC fournit la session, websockify fait le pont WebSocket/TCP, noVNC fournit le client web, et le tunnel SSH chiffre la liaison. La panne rencontrée (session VNC arrêtée) a conduit à créer deux services `systemd`, qui démarrent automatiquement au boot, ce qui a été vérifié par un redémarrage de la machine.
