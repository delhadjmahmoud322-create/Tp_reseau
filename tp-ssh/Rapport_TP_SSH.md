# Rapport de TP : Mise en place du protocole SSH

Cours : Services Réseaux Avancés · Enseignant : Dr. GUEYE

## 1. Objectif

Comprendre comment utiliser SSH pour sécuriser l'accès à une machine distante : installation du serveur, connexion d'un client, authentification par clés et tunnel SSH pour faire transiter d'autres protocoles (HTTP, MariaDB).

## 2. Environnement de travail

| Rôle           | Machine                                  | Système      | Adresse IP   | Utilisateur    |
|----------------|------------------------------------------|--------------|--------------|----------------|
| Serveur SSH    | VM VirtualBox (accès par pont)           | Ubuntu 25.10 | 192.168.1.90 | mahmoud-talibe |
| Client Windows | PC hôte                                  | Windows      | 192.168.1.5  | delha          |
| Client Linux   | Ubuntu 26.04 sous WSL2 (réseau mirrored) | Ubuntu       | 192.168.1.5  | delha          |

## 3. Étape 1 : installation du serveur SSH

Sur la machine serveur :

sudo apt update  
sudo apt install -y openssh-server  
sudo systemctl enable ssh  
sudo systemctl start ssh

Vérifications :

apt policy openssh-server  
sudo systemctl status ssh  
sudo apt install -y net-tools  
sudo netstat -anp \| grep -w 22

Le service est active (running) et le port 22 est en écoute (LISTEN) sur 0.0.0.0:22 et :::22.

![capture 1](01-systemctl-status.png)

## 4. Étape 2 : connexion depuis le client

Adresse du serveur relevée avec ip a : 192.168.1.90. Depuis le client Windows (PowerShell) :

ssh mahmoud-talibe@192.168.1.90

Au premier accès, le client affiche l'empreinte de la clé du serveur et demande confirmation (yes). Elle est ensuite enregistrée dans known_hosts. La session s'ouvre sur le serveur.

Remarque : une clé du PC Windows était déjà installée sur le serveur, la connexion s'effectue donc par clé publique. Le mot de passe peut être forcé avec ssh -o PubkeyAuthentication=no mahmoud-talibe@192.168.1.90.

![capture 2](02-connexion-ssh-windows.png)

\[Capture à insérer : ip a du serveur avec 192.168.1.90\]

## 5. Étape 3 : configuration des clés SSH

### 5.1 Génération de la paire de clés sur le serveur

ssh-keygen -t ed25519  
ls -a ~ \| grep .ssh  
ls ~/.ssh  
cat ~/.ssh/id_ed25519.pub

Le dossier ~/.ssh contient id_ed25519 (clé privée, qui ne doit jamais être partagée) et id_ed25519.pub (clé publique).

![capture 3](03-ssh-keygen-serveur.png)

### 5.2 Authentification par clé avec le client Linux

Le sujet prévoit d'envoyer la clé publique du serveur vers le client Linux. Le client Linux utilisé est un Ubuntu sous WSL2, installé sur le PC hôte. Depuis la VM serveur, les connexions vers ce client expiraient (Connection timed out sur le port 22, y compris avec le pare-feu Windows désactivé temporairement). La cause exacte n'a pas été identifiée.

Les rôles ont donc été inversés pour démontrer le même principe. Sur le client WSL :

ssh-keygen -t ed25519  
ssh-copy-id mahmoud-talibe@192.168.1.90  
ssh mahmoud-talibe@192.168.1.90

ssh-copy-id ajoute la clé publique du client dans ~/.ssh/authorized_keys du serveur (Number of key(s) added: 1). La dernière commande ouvre la session sur le serveur **sans demander de mot de passe**.

![capture 4](04-ssh-keygen-copy-id-wsl.png)

## 6. Étape 4 : tunnel SSH

### 6.1 Principe

Un tunnel SSH fait passer d'autres protocoles (HTTP, MariaDB) à l'intérieur d'une connexion SSH chiffrée, en n'utilisant que le port 22. Avec l'option -L port_local:hôte:port_distant, un port de la machine locale est redirigé vers un service de la machine distante.

### 6.2 Installation des services sur le serveur

sudo apt install -y apache2 mariadb-server  
sudo systemctl enable --now apache2 mariadb  
curl -I http://127.0.0.1

Un serveur nginx déjà installé occupait le port 80 et empêchait le démarrage d'Apache. Il a été désactivé :

sudo systemctl disable --now nginx  
sudo systemctl start apache2

### 6.3 Tunnel vers le serveur web

Depuis le client Windows :

ssh -L 1024:127.0.0.1:80 mahmoud-talibe@192.168.1.90

Le navigateur du client accède à la page d'accueil d'Apache sur http://localhost:1024. La requête passe par le tunnel SSH jusqu'au port 80 du serveur.

![capture 5](05-tunnel-commande.png)

\[Capture à insérer : commande du tunnel\]

![capture 6](06-curl-apache.png)

![capture 7](07-page-apache-localhost-1024.png)

### 6.4 Tunnel vers MariaDB

Un compte de test est créé sur le serveur :

sudo mariadb -e "CREATE USER 'tp'@'localhost' IDENTIFIED BY '********'; GRANT ALL ON \*.\* TO 'tp'@'localhost'; FLUSH PRIVILEGES;"

Tunnel depuis le client (port local 3307) :

ssh -L 3307:127.0.0.1:3306 mahmoud-talibe@192.168.1.90

Requête depuis le client WSL, à travers le tunnel :

sudo apt install -y mariadb-client  
mysql -h 127.0.0.1 -P 3307 -u tp -p******** -e "SHOW DATABASES;"

La liste des bases du serveur s'affiche. Après le test, le compte temporaire est supprimé :

sudo mariadb -e "DROP USER 'tp'@'localhost';"

![capture 8](08-show-databases.png)

## 7. Difficultés rencontrées

| Problème                                                                    | Résolution                                                                                                |
|-----------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------|
| Le clone de la VM ne démarrait pas (No bootable option or device was found) | Cause probable : le clone n'avait pas d'entrée de démarrage UEFI. Remplacé par un client Ubuntu sous WSL. |
| Le serveur ne pouvait pas joindre le client WSL (timeout sur le port 22)    | Cause non identifiée. Rôles inversés pour l'étape 3 : clé du client installée sur le serveur.             |
| Apache ne démarrait pas                                                     | Le port 80 était occupé par nginx, qui a été désactivé.                                                   |

## 8. Conclusion

Ce TP a permis de mettre en place un serveur SSH, de s'y connecter depuis un client, de configurer une authentification par clé publique sans mot de passe, puis d'utiliser un tunnel SSH pour accéder de façon chiffrée à un serveur web et à une base de données MariaDB. L'authentification par clé évite la saisie et la transmission du mot de passe, et le tunnel permet de réutiliser le seul port 22 pour d'autres services.
