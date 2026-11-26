# Rapport de TP – Bureau à distance (RDP)

**Étudiant :** Mamoudou Talibé Diallo – L3 GLSI, DGI-ESP/UCAD  
**Cours :** Services Réseaux Avancés – Dr GUEYE – 2026-2027  
**Date :** 24 novembre 2026

## 1. Objectif et principe

Le TP consiste à prendre le contrôle à distance d'un bureau graphique avec le protocole RDP (Remote Desktop Protocol, Microsoft), qui utilise le port 3389 en TCP (et UDP). On met en place un serveur RDP sur Windows, on s'y connecte depuis Ubuntu avec Remmina, puis on teste le serveur RDP intégré à VirtualBox (VRDE) pour accéder à la machine virtuelle Ubuntu depuis Windows avec mstsc.

## 2. Environnement

- PC hôte : Windows 11 Professionnel (version 25H2, build 26200.9974), nom Talibe_Laptop, IP 192.168.1.25 – l'édition Pro est nécessaire pour activer le serveur RDP.
- Machine virtuelle : Ubuntu 25.10 sous VirtualBox 7.2.4, client Remmina 1.4.40.
- Un seul PC Windows était disponible : la partie 2 du sujet (connexion entre deux Windows) n'a pas été réalisée ; mstsc a été utilisé dans la partie 4.

<p align="center"><img src="rdp-figure01.jpg" alt="Figure 1"><br><em>Figure 1 – Informations système : Windows 11 Professionnel 25H2.</em></p>

## 3. Partie 1 – Serveur RDP sur Windows

Le Bureau à distance a été activé dans les paramètres Windows. Le port d'écoute 3389 a été vérifié en PowerShell, ainsi que la règle de pare-feu associée :

```powershell
Get-NetTCPConnection -LocalPort 3389
netstat -an | findstr 3389
```

Le compte Microsoft de l'utilisateur ne convient pas bien à RDP (mot de passe en ligne, verrouillage). Un compte local dédié **rdptest** (nom affiché « Test RDP ») a donc été créé et autorisé à se connecter par Bureau à distance. La stratégie de verrouillage (`net accounts`) est de 10 tentatives.

<p align="center"><img src="rdp-figure02.jpg" alt="Figure 2"><br><em>Figure 2 – Utilisateurs autorisés du Bureau à distance : rdptest.</em></p>

## 4. Partie 3 – Client Remmina sous Ubuntu

Remmina a été installé depuis la VM Ubuntu (`sudo apt install remmina remmina-plugin-rdp`, après résolution d'un verrou dpkg avec `dpkg --configure -a`).

<p align="center"><img src="rdp-figure03.jpg" alt="Figure 3"><br><em>Figure 3 – Installation de Remmina.</em></p>

Le profil de connexion utilise le protocole RDP, le serveur **192.168.1.25** (IP du PC Windows, et non celle de la VM), l'utilisateur rdptest et son mot de passe.

<p align="center"><img src="rdp-figure04.jpg" alt="Figure 4"><br><em>Figure 4 – Configuration de la connexion dans Remmina.</em></p>
<p align="center"><img src="rdp-figure05.jpg" alt="Figure 5"><br><em>Figure 5 – Options de la connexion.</em></p>

Une première tentative avec le compte Microsoft a abouti à un message **Account locked out** (verrouillage après des mots de passe incorrects) ; le passage au compte local rdptest a résolu le problème.

<p align="center"><img src="rdp-figure06.jpg" alt="Figure 6"><br><em>Figure 6 – Message « Account locked out » avec le compte Microsoft.</em></p>

La connexion a ensuite réussi : le bureau Windows s'affiche dans la fenêtre Remmina depuis Ubuntu, connecté en tant que « Test RDP ».

<p align="center"><img src="rdp-figure07.jpg" alt="Figure 7"><br><em>Figure 7 – Bureau Windows affiché dans Remmina (utilisateur Test RDP).</em></p>

Côté Windows, `netstat` montre la connexion établie sur le port 3389 entre le PC et la VM :

<p align="center"><img src="rdp-figure08.jpg" alt="Figure 8"><br><em>Figure 8 – netstat : connexion ESTABLISHED sur le port 3389.</em></p>

Sur Windows Pro, une seule session interactive est possible à la fois : se connecter à distance verrouille la session locale (vérifié avec `query user`) : Windows demande confirmation avant de déconnecter l'autre utilisateur.

<p align="center"><img src="rdp-figure09.jpg" alt="Figure 9"><br><em>Figure 9 – Message « Un autre utilisateur est actuellement connecté ».</em></p>

## 5. Partie 4 – Serveur RDP de VirtualBox (VRDE)

VirtualBox offre un serveur RDP intégré pour afficher une VM à distance. Il nécessite l'**Extension Pack** de la même version que VirtualBox (7.2.4). Comme le port 3389 est déjà pris par Windows, le port **3390** a été choisi dans Affichage → Écran distant de la VM UBUNTU (authentification « Null », uniquement pour le test).

<p align="center"><img src="rdp-figure10.jpg" alt="Figure 10"><br><em>Figure 10 – Configuration de l'affichage à distance de VirtualBox (port 3390, authentification Aucune).</em></p>

Le serveur n'écoutait pas au premier essai ; il a fallu le redémarrer :

```powershell
VBoxManage controlvm "UBUNTU" vrde off
VBoxManage controlvm "UBUNTU" vrde on
netstat -an | findstr 3390   # LISTENING
```

Depuis Windows, la commande `mstsc` avec l'adresse **192.168.1.25:3390** affiche le bureau de la VM Ubuntu (mstsc a été utilisé en mode fenêtré pour permettre les captures).

<p align="center"><img src="rdp-figure11.jpg" alt="Figure 11"><br><em>Figure 11 – mstsc : avertissement sur l'identité de l'ordinateur distant (certificat non vérifiable).</em></p>
<p align="center"><img src="rdp-figure12.jpg" alt="Figure 12"><br><em>Figure 12 – mstsc : bureau de la VM Ubuntu via VRDE (192.168.1.25:3390).</em></p>

## 6. Problèmes rencontrés

1. **Verrou dpkg** à l'installation de Remmina : `sudo dpkg --configure -a` après avoir attendu la fin des mises à jour automatiques.
2. **Mauvaise IP** dans Remmina (celle de la VM) : corrigée par 192.168.1.25.
3. **Compte Microsoft verrouillé** : création du compte local rdptest.
4. **VRDE actif mais non à l'écoute** : `vrde off` puis `vrde on`.
5. **Plein écran mstsc** bloquant les captures : mode fenêtré.

## 7. Sécurité

RDP est une cible fréquente d'attaques par force brute : il faut des mots de passe robustes, une stratégie de verrouillage, limiter l'accès au réseau local (`-RemoteAddress LocalSubnet` sur la règle de pare-feu), ne jamais exposer le port 3389 sur Internet (préférer un VPN ou un tunnel SSH) et désactiver l'authentification « Null » de VRDE hors test.

## 8. Remise en état

Après les tests : VRDE désactivé, Bureau à distance désactivé sur le PC, compte de test supprimé.

## 9. Conclusion

Le TP a permis de déployer RDP dans les deux sens : Windows vers Ubuntu (Remmina) et VM Ubuntu vers Windows (VRDE + mstsc). Les points clés sont le port 3389/3390, l'édition Windows Pro, l'usage d'un compte local dédié et les précautions de sécurité. Seule la partie 2 (deux PC Windows) n'a pas été faite, faute de second ordinateur.
