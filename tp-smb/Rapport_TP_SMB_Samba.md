# Rapport de TP – SMB/CIFS et Samba : partage de fichiers entre Windows 11 et Ubuntu

**Étudiant :** Mamoudou Talibé Diallo – L3 GLSI, DGI-ESP/UCAD  
**Enseignant :** Dr GUEYE – Services Réseaux Avancés, 2026-2027  
**Travail réalisé le :** 17 décembre 2026 (partage et comptes sous Windows) ; suite et fin le 23 décembre 2026

---

## 1. Objectif

Faire communiquer un PC Windows 11 et une VM Ubuntu par le protocole SMB, dans les deux sens, puis durcir la configuration. Le sujet comporte quatre parties :

1. configurer le PC Windows comme serveur de fichiers : profil réseau, pare-feu, désactivation de SMBv1, partage, groupe et comptes locaux, permissions de partage et permissions NTFS ;
2. accéder à ce partage depuis Linux (`smbclient`, `mount -t cifs`) avec des identifiants protégés ;
3. publier un partage Linux vers Windows avec Samba ;
4. durcir les deux côtés (SMB 3, signature, chiffrement, moindre privilège) et vérifier l'effet par des mesures.

## 2. Rappels

- **SMB** (*Server Message Block*) est le protocole de partage de fichiers de Windows. **CIFS** désigne la version 1.0, historique et dangereuse : la vulnérabilité EternalBlue (MS17-010) de SMBv1 a servi à propager le rançongiciel WannaCry en 2017. Le mot « CIFS » survit dans les outils Linux (`mount -t cifs`, paquet `cifs-utils`), même lorsqu'ils parlent SMB 3.
- **Versions.** SMB 2.0/2.1 est acceptable ; SMB 3.0/3.02 apporte le chiffrement AES et le multicanal ; **SMB 3.1.1** ajoute l'intégrité de pré-authentification et AES-GCM : c'est la cible du TP.
- **Ports.** SMB moderne passe directement par **TCP 445**. Les anciennes implémentations utilisaient NetBIOS : 137/UDP, 138/UDP et 139/TCP, à éviter et à filtrer.
- **Samba** est l'implémentation libre de SMB pour Linux : le démon `smbd` offre des partages à des postes Windows, et `smbclient` est un client en espace utilisateur. Le noyau Linux contient son propre client SMB (`cifs.ko`), utilisé par `mount -t cifs`.
- **Profils réseau de Windows.** Public (poste invisible, partage impossible par défaut), Privé (poste visible, partage possible), Domaine (géré par un contrôleur de domaine).
- **Deux niveaux de permissions** s'appliquent à un partage Windows : les permissions de **partage** (accès par le réseau) et les permissions **NTFS** (accès au système de fichiers, y compris en local). L'accès effectif par le réseau est l'**intersection** des deux : la plus restrictive s'applique.

## 3. Environnement

| Élément | Valeur |
|---|---|
| Serveur SMB / client | PC Windows 11 (machine physique), nom `Talibe_Laptop`, PowerShell 5.1 en administrateur |
| Client CIFS / serveur Samba | VM Ubuntu 25.10 sous VirtualBox, nom `mahmoud-talibe-VirtualBox`, utilisateur `mahmoud-talibe` |
| Réseau | Wi-Fi, réseau `192.168.1.0/24`, passerelle `192.168.1.1` |
| Adresse du PC le 23 décembre | `192.168.1.9/24` (DHCP de la box) |
| Adresse de la VM le 23 décembre | `192.168.1.200/24` sur `enp0s8` (mode pont sur la carte Wi-Fi) |
| Logiciels de la VM | `smbclient` 4.22.3, `cifs-utils`, `nmap` 7.95, `samba` 4.22.3 |
| Partage Windows | `Projets` (dossier `C:\Partages\Projets`) |
| Partage Samba | `partage` (dossier `/srv/samba/partage`) |
| Comptes Windows | `Diallo` et `Moudma`, membres du groupe local `GRP_Etudiants` |
| Compte Samba | `diallo`, membre du groupe Linux `glsi` |

La VM est la même que celle des TP SSH, DNS et DHCP : elle garde ses cartes `192.168.50.x` (réseau host-only). Pour ce TP, seule la carte en pont `enp0s8` compte, car elle place la VM dans le même réseau que le PC.

Les adresses du TP changent d'une séance à l'autre (DHCP de la box, changement de Wi-Fi). Elles sont relevées au début de chaque séance.

## 4. Partie 1 – Le PC Windows comme serveur de fichiers

### 4.1 Profil réseau et pare-feu

Le sujet signale que Windows classe très souvent un Wi-Fi en **Public** : le partage est alors impossible, c'est la première chose à vérifier. Au début du TP, la commande `Get-NetConnectionProfile` montrait bien `NetworkCategory : Public` pour l'interface `Wi-Fi` :

```text
PS> Get-NetConnectionProfile

Name                     : (nom du Wi-Fi masqué)
InterfaceAlias           : Wi-Fi
InterfaceIndex           : 11
NetworkCategory          : Public
DomainAuthenticationKind : None
IPv4Connectivity         : Internet
IPv6Connectivity         : NoTraffic
```

Le réseau est passé en **Privé** (un réseau de confiance : le profil Privé ne doit jamais être choisi sur un Wi-Fi public), puis le groupe de règles « Partage de fichiers et d'imprimantes » du pare-feu a été activé pour le profil privé. Ce groupe porte un nom différent selon la langue de Windows ; le sujet le désigne par son identifiant interne, valable partout :

```powershell
Set-NetConnectionProfile -InterfaceAlias "Wi-Fi" -NetworkCategory Private
Get-NetConnectionProfile

$grp = "@FirewallAPI.dll,-28502"
Get-NetFirewallRule -Group $grp | Where-Object { $_.Profile -match "Private" } | Enable-NetFirewallRule
```

![Figure 1](smb-figure01.jpg)

*Figure 1 – Le profil du Wi-Fi est passé en `Private` (le nom du réseau est masqué).*

### 4.2 Service Serveur, port 445 et SMBv1

Trois vérifications sur le PC :

```powershell
Get-Service LanmanServer
Get-NetTCPConnection -LocalPort 445 -State Listen
Get-WindowsOptionalFeature -Online -FeatureName SMB1Protocol | Select-Object FeatureName, State
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol, EnableSMB2Protocol
```

![Figure 2](smb-figure02.jpg)

*Figure 2 – Le port 445 écoute (`Listen`) ; la fonctionnalité `SMB1Protocol` est `Disabled` ; `EnableSMB1Protocol` vaut `False` et `EnableSMB2Protocol` vaut `True` ; création du dossier `C:\Partages\Projets` le 17 décembre.*

Le service `LanmanServer` (« Serveur ») était à l'état `Running` (sortie de `Get-Service`). **SMBv1 est absent** : la vérification reste obligatoire sur un poste, car un poste migré depuis Windows 7 ou 8 peut l'avoir encore. `EnableSMB2Protocol` couvre SMB 2 **et** SMB 3 : il ne faut jamais le désactiver.

### 4.3 Création du partage

Le dossier est créé, puis partagé en PowerShell (reproductible) :

```powershell
New-Item -Path "C:\Partages\Projets" -ItemType Directory

New-SmbShare -Name "Projets" -Path "C:\Partages\Projets" `
  -Description "Partage TP L3 GLSI" `
  -FullAccess "$env:COMPUTERNAME\$env:USERNAME" `
  -FolderEnumerationMode AccessBased
```

![Figure 3](smb-figure03.jpg)

*Figure 3 – `New-SmbShare` puis `Get-SmbShare` : en plus des partages administratifs `ADMIN$`, `C$` et `IPC$`, le partage `Projets` pointe sur `C:\Partages\Projets`.*

| Option | Rôle |
|---|---|
| `-Name "Projets"` | nom du partage, celui que les clients saisissent (`\\serveur\Projets`) |
| `-Path` | dossier réel partagé : un dossier dédié, jamais un lecteur entier comme `C:\` |
| `-FullAccess "$env:COMPUTERNAME\$env:USERNAME"` | à ce stade, seul le compte administrateur courant a accès ; le groupe sera ajouté en 4.5 |
| `-FolderEnumerationMode AccessBased` | un utilisateur ne voit dans le partage que les éléments auxquels il a accès (question Q2) |

### 4.4 Groupe et comptes locaux

Un groupe local `GRP_Etudiants` et deux comptes locaux sont créés. Les comptes utilisés depuis Linux doivent être des **comptes locaux avec mot de passe** : un compte Microsoft (adresse e-mail) ou un compte sans mot de passe échoue en accès réseau (`NT_STATUS_LOGON_FAILURE`).

```powershell
New-LocalGroup -Name "GRP_Etudiants" -Description "Etudiants L3 GLSI - acces au partage Projets"
Get-LocalGroup GRP_Etudiants

# premier compte : version de démonstration du sujet (le mot de passe est visible dans l'historique)
$password = ConvertTo-SecureString "********" -AsPlainText -Force
New-LocalUser -Name "Moudma" -Password $password -FullName "Etudiant L3 GLSI" -Description "Compte TP SMB"

# second compte : version recommandée, saisie masquée
$password = Read-Host "Mot de passe" -AsSecureString
New-LocalUser -Name "Diallo" -Password $password -FullName "Etudiant L3 GLSI"

Add-LocalGroupMember -Group "GRP_Etudiants" -Member "Moudma", "Diallo"
Get-LocalGroupMember -Group "GRP_Etudiants"
```

![Figure 4](smb-figure04.jpg)

*Figure 4 – Création du groupe, des deux comptes (le mot de passe de démonstration est masqué) et ajout au groupe.*

```text
PS> Get-LocalGroupMember -Group "GRP_Etudiants"

ObjectClass Name                 PrincipalSource
----------- ----                 ---------------
Utilisateur Talibe_Laptop\Diallo Local
Utilisateur Talibe_Laptop\Moudma Local
```

Pour le TP uniquement, l'expiration des mots de passe est désactivée, puis le compte est vérifié :

```powershell
Set-LocalUser -Name "Moudma" -PasswordNeverExpires $true
Set-LocalUser -Name "Diallo" -PasswordNeverExpires $true
Get-LocalUser Diallo | Select-Object Name, Enabled, PasswordExpires, LastLogon
net user Diallo
```

```text
Name   Enabled PasswordExpires LastLogon
----   ------- --------------- ---------
Diallo    True
```

`PasswordExpires` est vide : le mot de passe n'expire plus.

![Figure 5](smb-figure05.jpg)

*Figure 5 – `net user Diallo` : compte actif, membre du groupe local `*GRP_Etudiants`. La capture date d'avant `-PasswordNeverExpires` (la ligne « Le mot de passe expire » affiche encore une date).*

### 4.5 Permissions de partage et permissions NTFS

**Permission de partage.** Le groupe reçoit « Modifier » (`Change`) :

```powershell
Grant-SmbShareAccess -Name "Projets" -AccountName "Talibe_Laptop\GRP_Etudiants" -AccessRight Change -Force
```

![Figure 6](smb-figure06.jpg)

*Figure 6 – `Get-SmbShareAccess` (affiché par `Grant-SmbShareAccess`) : `TALIBE_LAPTOP\delha` a `Full`, `Talibe_Laptop\GRP_Etudiants` a `Change`.*

**Permission NTFS.** Le second niveau est accordé au groupe, avec héritage sur les fichiers (`OI`, *Object Inherit*) et les sous-dossiers (`CI`, *Container Inherit*) ; `M` signifie *Modify* :

```powershell
icacls "C:\Partages\Projets" /grant "$env:COMPUTERNAME\GRP_Etudiants:(OI)(CI)M"
(Get-Acl "C:\Partages\Projets").Access | Format-Table IdentityReference, FileSystemRights, IsInherited
```

```text
fichier traité : C:\Partages\Projets
1 fichiers correctement traités ; échec du traitement de 0 fichiers

IdentityReference                                FileSystemRights IsInherited
-----------------                                ---------------- -----------
Talibe_Laptop\GRP_Etudiants                   Modify, Synchronize       False
BUILTIN\Administrateurs                               FullControl        True
AUTORITE NT\Système                                   FullControl        True
BUILTIN\Utilisateurs                  ReadAndExecute, Synchronize        True
AUTORITE NT\Utilisateurs authentifiés         Modify, Synchronize        True
AUTORITE NT\Utilisateurs authentifiés                  -536805376        True
```

La ligne du groupe (`IsInherited False`) est la permission posée ici. Les autres lignes sont héritées de `C:\` : on note que le groupe « Utilisateurs authentifiés » avait déjà `Modify` par héritage. L'ajout explicite du groupe applique malgré tout le moindre privilège voulu par le sujet.

## 5. Partie 2 – Accès au partage Windows depuis Linux

### 5.1 Outils

```bash
sudo apt install -y cifs-utils smbclient netcat-openbsd nmap
```

![Figure 7](smb-figure07.jpg)

*Figure 7 – Installation de `cifs-utils`, `smbclient` et `nmap` et de leurs dépendances (`netcat-openbsd` était déjà à jour).*

### 5.2 Le port SMB est-il joignable, et quelles versions parle le serveur ?

```bash
ping -c 2 192.168.1.9
nc -zv 192.168.1.9 445
nmap -Pn -p 139,445 192.168.1.9
nmap -Pn -p 445 --script smb-protocols,smb2-security-mode 192.168.1.9
```

Le `ping` répond (la VM atteint le PC) et `nc` répond `succeeded!` (voir la figure 28).

![Figure 8](smb-figure08.jpg)

*Figure 8 – `nmap` : 445 est `open` (et 139 aussi : NetBIOS reste actif sur Windows, voir la section 10). Dialectes proposés : 2.0.2, 2.1.0, 3.0.0, 3.0.2 et 3.1.1, **aucun SMB1** ; `smb2-security-mode` : « Message signing enabled and required ».*

### 5.3 Lister les partages

```bash
smbclient -L //192.168.1.9 -U Diallo -W Talibe_Laptop
```

![Figure 9](smb-figure09.jpg)

*Figure 9 – Les partages de Windows : `ADMIN$`, `C$`, `IPC$` et `Projets` (« Partage TP L3 GLSI »). Le message final « SMB1 disabled -- no workgroup available » confirme que le client n'utilise plus SMB1.*

| Élément | Signification |
|---|---|
| `-L` | lister les partages du serveur |
| `//192.168.1.9` | adresse du serveur Windows |
| `-U Diallo` | compte utilisé |
| `-W Talibe_Laptop` | « domaine » : le nom de la machine Windows, car le compte est local |

### 5.4 Accès interactif et écriture

```bash
echo "Rapport depuis Linux" > ~/rapport.txt
smbclient //192.168.1.9/Projets -U Diallo -W Talibe_Laptop -m SMB3
```

L'option `-m SMB3` limite la connexion aux dialectes SMB 3. Dans l'invite `smb: \>` : `ls`, `put rapport.txt`, `ls`, `exit`.

![Figure 10](smb-figure10.jpg)

*Figure 10 – Le partage est vide, `put rapport.txt` envoie le fichier, et le second `ls` montre `rapport.txt` (21 octets).*

Vérification côté Windows :

![Figure 11](smb-figure11.jpg)

*Figure 11 – `Get-ChildItem C:\Partages\Projets` et `Get-Content` : le fichier envoyé depuis Linux est bien là.*

L'écriture réussit : les deux niveaux de permission (partage `Change` et NTFS `Modify`) sont accordés (question Q3).

### 5.5 Montage sécurisé (identifiants hors ligne de commande)

Un mot de passe ne doit apparaître ni dans la ligne de commande (historique), ni dans `/etc/fstab` (fichier lisible par tous). Les identifiants sont placés dans un fichier que **seul `root` peut lire**.

```bash
sudo mkdir -p /mnt/partage_win
sudo nano /root/.smbcred-win
```

Contenu du fichier (le mot de passe n'est pas reproduit) :

```text
username=Diallo
password=********
domain=Talibe_Laptop
```

```bash
sudo chown root:root /root/.smbcred-win
sudo chmod 600 /root/.smbcred-win
sudo ls -l /root/.smbcred-win

sudo mount -t cifs //192.168.1.9/Projets /mnt/partage_win \
  -o credentials=/root/.smbcred-win,vers=3.1.1,uid=$(id -u),gid=$(id -g),file_mode=0664,dir_mode=0775

mount | grep cifs
df -hT /mnt/partage_win
ls -l /mnt/partage_win
cp ~/rapport.txt /mnt/partage_win/rapport2.txt && echo "Ajout" >> /mnt/partage_win/rapport2.txt
ls -l /mnt/partage_win
```

![Figure 12](smb-figure12.jpg)

*Figure 12 – Le fichier d'identifiants est en `-rw-------` (`root root`) ; le montage est de type `cifs` avec `vers=3.1.1` ; `df` montre le partage ; `rapport2.txt` est créé dans le partage.*

| Option de `mount` | Rôle |
|---|---|
| `-t cifs` | type de système de fichiers : client SMB du noyau |
| `credentials=/root/.smbcred-win` | fichier d'identifiants, hors ligne de commande |
| `vers=3.1.1` | impose le dialecte SMB 3.1.1 |
| `uid=$(id -u),gid=$(id -g)` | les fichiers montés appartiennent à l'utilisateur courant (`$(id -u)` est évalué avant `sudo`) |
| `file_mode=0664,dir_mode=0775` | permissions affichées pour les fichiers et dossiers |

Vérification sous Windows :

![Figure 13](smb-figure13.jpg)

*Figure 13 – `Get-SmbSession` : session de `Talibe_Laptop\Diallo` venue de `192.168.1.200` (la VM) en dialecte `3.1.1` ; `rapport2.txt` (27 octets) contient « Rapport depuis Linux » puis « Ajout ».*

## 6. Partie 3 – Le partage Linux vers Windows : Samba

### 6.1 Installation

```bash
sudo apt install -y samba
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.orig
smbd -V
```

![Figure 14](smb-figure14.jpg)

*Figure 14 – Installation du paquet `samba` (4.22.3) : les services `smbd` et `nmbd` sont activés.*

La copie `smb.conf.orig` garde la configuration d'origine, avant que le fichier du sujet ne la remplace.

### 6.2 Groupe, utilisateur et mot de passe Samba

Samba utilise sa propre base de mots de passe (`tdbsam`). Un utilisateur doit exister **comme compte Linux et comme compte Samba**. Le compte n'a pas besoin de shell :

```bash
sudo groupadd glsi
sudo useradd -M -s /usr/sbin/nologin -G glsi diallo
sudo smbpasswd -a diallo
sudo pdbedit -L
```

![Figure 15](smb-figure15.jpg)

*Figure 15 – Création du groupe `glsi` et du compte `diallo`, mot de passe Samba défini (saisie masquée), `pdbedit -L` liste `diallo:1001`.*

| Commande | Rôle |
|---|---|
| `useradd -M` | ne pas créer de dossier personnel |
| `-s /usr/sbin/nologin` | aucun shell de connexion : le compte ne sert qu'à Samba |
| `-G glsi` | ajouter le compte au groupe secondaire `glsi` |
| `smbpasswd -a diallo` | ajouter l'utilisateur à la base Samba et définir son mot de passe |
| `pdbedit -L` | lister la base d'utilisateurs Samba |

### 6.3 Dossier de partage

```bash
sudo mkdir -p /srv/samba/partage
sudo chown root:glsi /srv/samba/partage
sudo chmod 2770 /srv/samba/partage
ls -ld /srv/samba/partage
```

![Figure 16](smb-figure16.jpg)

*Figure 16 – `drwxrws--- root glsi` : le dossier appartient au groupe `glsi`.*

Le `2` de `2770` est le bit **setgid** : les nouveaux fichiers créés dans le dossier héritent du groupe `glsi`. Le `770` donne tous les droits au propriétaire et au groupe, et rien aux autres.

### 6.4 Configuration : `/etc/samba/smb.conf`

Le fichier du sujet remplace celui d'origine. Il est reproduit en annexe A.

![Figure 17](smb-figure17.jpg)

*Figure 17 – Écriture du `smb.conf` avec `sudo tee`.*

| Paramètre | Rôle |
|---|---|
| `workgroup = WORKGROUP` | nom du groupe de travail |
| `server role = standalone server` | serveur autonome (pas de domaine) |
| `security = user` | authentification par nom d'utilisateur et mot de passe Samba |
| `map to guest = Never` | aucune connexion invité, même pour un utilisateur inconnu |
| `server min protocol = SMB2_10` | refuse SMB1 : version minimale SMB 2.1 |
| `load printers = no`, `printcap name = /dev/null`, `disable spoolss = yes` | pas de partage d'imprimantes |
| `log file`, `max log size` | journal par machine cliente (`%m`), 1000 Ko au maximum |
| `[partage]`, `path` | nom du partage et dossier réel |
| `browseable = yes`, `read only = no` | partage visible et en lecture-écriture |
| `valid users = @glsi` | seuls les membres du groupe Linux `glsi` peuvent se connecter |
| `force group = glsi` | les fichiers créés appartiennent au groupe `glsi` (travail collaboratif) |
| `create mask = 0660`, `directory mask = 2770` | permissions maximales des fichiers et des dossiers créés |

### 6.5 Vérification et démarrage

```bash
testparm -s
sudo systemctl restart smbd
sudo ss -tlnp | grep smbd
smbclient -L //localhost -U diallo
echo "Depose depuis Linux" > /tmp/test-linux.txt
smbclient //localhost/partage -U diallo -c "put /tmp/test-linux.txt test-linux.txt; ls"
```

![Figure 18](smb-figure18.jpg)

*Figure 18 – `smbd` écoute sur les ports 445 et 139 (IPv4 et IPv6) ; `smbclient -L //localhost` liste `partage` et `IPC$` ; `put` dépose `test-linux.txt` (20 octets).*

### 6.6 Accès depuis Windows

Dans l'Explorateur, le chemin `\\192.168.1.200\partage` est saisi dans la **barre d'adresse** ; Windows demande alors les identifiants de l'utilisateur Samba `diallo`.

![Figure 19](smb-figure19.jpg)

*Figure 19 – Fenêtre « Entrer les informations d'identification réseau » pour `192.168.1.200`.*

![Figure 20](smb-figure20.jpg)

*Figure 20 – Le partage Samba dans l'Explorateur (`Réseau` > `192.168.1.200` > `partage`) : `depuis-windows.txt` et `test-linux.txt`.*

Le même accès en PowerShell, avec un lecteur réseau :

```powershell
net use S: "\\192.168.1.200\partage" /user:diallo *
Set-Content -Path S:\depuis-windows.txt -Value "Cree depuis Windows"
Get-ChildItem S:\
Get-SmbConnection | Format-Table ServerName, ShareName, Dialect, Signed, Encrypted
```

![Figure 21](smb-figure21.jpg)

*Figure 21 – Le lecteur `S:` est monté, le fichier est créé depuis Windows ; `Get-SmbConnection` : dialecte `3.1.1`, `Signed True`, **`Encrypted False`** (état avant le durcissement).*

### 6.7 Vérification d'un fichier créé sur Windows

```bash
sudo ls -l /srv/samba/partage
ls -ld /srv/samba/partage
id diallo
```

![Figure 22](smb-figure22.jpg)

*Figure 22 – `depuis-windows.txt` appartient à `diallo` et au groupe **`glsi`** (`-rw-rw----`) ; le dossier est en `drwxrws---` (`root glsi`) ; `id diallo` : groupe principal `diallo` (1002) et groupe secondaire `glsi` (1001).*

Le compte `mahmoud-talibe`, qui n'est pas dans le groupe `glsi`, n'a pas le droit de lister ce dossier (`Permission denied` avec `ls` sans `sudo`) : c'est l'effet voulu du mode `2770`.

Côté serveur, `smbstatus` donne la session avant durcissement :

```text
PID     Username     Group        Machine                                   Protocol Version  Encryption           Signing
7045    diallo       diallo       192.168.1.9 (ipv4:192.168.1.9:49778)      SMB3_11           -                    AES-128-GMAC
```

La colonne `Encryption` vaut `-` : la session est signée, mais le contenu n'est pas chiffré.

## 7. Partie 4 – Durcissement et mesures

### 7.1 Samba : signature obligatoire et chiffrement exigé

La configuration actuelle est sauvegardée, puis deux directives sont ajoutées dans `[global]` :

```bash
sudo cp /etc/samba/smb.conf /etc/samba/smb.conf.avant-durcissement
sudo sed -i '/^\[global\]/a\   server signing = mandatory\n   server smb encrypt = required' /etc/samba/smb.conf
testparm -s 2>/dev/null | grep -E "signing|encrypt|min protocol"
sudo systemctl restart smbd
sudo systemctl is-active smbd
sudo smbstatus
```

![Figure 23](smb-figure23.jpg)

*Figure 23 – `testparm` : `server min protocol = SMB2`, `server signing = required` (Samba traduit `mandatory`) et `server smb encrypt = required` ; `smbd` est `active` ; `smbstatus` : `Encryption AES-128-GCM`, `Signing AES-128-GMAC`.*

Reconnexion de Windows pour mesurer l'effet :

```powershell
net use * /delete /y
net use S: "\\192.168.1.200\partage" /user:diallo *
Get-ChildItem S:\
Get-SmbConnection | Format-Table ServerName, ShareName, Dialect, Signed, Encrypted
```

![Figure 24](smb-figure24.jpg)

*Figure 24 – Après le durcissement : dialecte `3.1.1`, `Signed False`, **`Encrypted True`**.*

`Signed False` ne veut pas dire que l'intégrité n'est plus protégée : en SMB 3, le chiffrement (AES-GCM) garantit déjà l'authenticité et l'intégrité des paquets, donc Windows ne signe pas en plus une session chiffrée. La directive `server signing = mandatory` reste active dans `smb.conf`.

### 7.2 Windows : signature et chiffrement du partage `Projets`

```powershell
Set-SmbServerConfiguration -RequireSecuritySignature $true -Force
Set-SmbShare -Name "Projets" -EncryptData $true -Force
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol, EnableSMB2Protocol, RequireSecuritySignature
Get-SmbShare -Name "Projets" | Format-List Name, EncryptData
```

![Figure 25](smb-figure25.jpg)

*Figure 25 – `EnableSMB1Protocol False`, `EnableSMB2Protocol True`, `RequireSecuritySignature True`.*

![Figure 26](smb-figure26.jpg)

*Figure 26 – `Get-SmbShare -Name "Projets" | Format-List Name, EncryptData` : `EncryptData : True`.*

Côté Linux, le partage Windows est remonté avec l'option `seal` (chiffrement SMB 3) :

```bash
sudo umount /mnt/partage_win
sudo mount -t cifs //192.168.1.9/Projets /mnt/partage_win \
  -o credentials=/root/.smbcred-win,vers=3.1.1,seal,uid=$(id -u),gid=$(id -g),file_mode=0664,dir_mode=0775
mount | grep cifs
ls -l /mnt/partage_win
nmap -Pn -p 445 --script smb2-security-mode 192.168.1.9
```

![Figure 27](smb-figure27.jpg)

*Figure 27 – Le montage accepté par Windows porte `seal` ; les fichiers `rapport.txt` et `rapport2.txt` sont lisibles ; `smb2-security-mode` : « Message signing enabled and required ».*

La figure 8 montrait déjà « signing enabled and required » avant cette étape : la signature était donc déjà exigée par la configuration par défaut de ce Windows. La commande `Set-SmbServerConfiguration` l'impose explicitement dans la configuration.

### 7.3 Contrôles finaux

```bash
nc -zv 192.168.1.9 445
nmap -Pn -p 139,445 192.168.1.9
nmap -Pn -p 445 --script smb-protocols,smb2-security-mode 192.168.1.9
smbclient -L //192.168.1.9 -U Diallo -W Talibe_Laptop
df -hT /mnt/partage_win
```

![Figure 28](smb-figure28.jpg)

*Figure 28 – `nc` : « succeeded! » sur le port 445 ; dialectes 2.0.2 à 3.1.1, sans SMB1 ; signature « enabled and required ».*

![Figure 29](smb-figure29.jpg)

*Figure 29 – `smbclient -L` liste toujours `Projets` après le durcissement ; `df -hT` : le partage `//192.168.1.9/Projets` est monté en `cifs`.*

### 7.4 Tableau avant / après

| Mesure | Avant | Après |
|---|---|---|
| Windows → Samba (`Get-SmbConnection`) | dialecte 3.1.1, `Signed True`, `Encrypted False` | dialecte 3.1.1, `Signed False`, **`Encrypted True`** |
| Samba (`smbstatus`, colonne `Encryption`) | `-` | `AES-128-GCM` |
| Directives de `smb.conf` | `server min protocol = SMB2_10` | + `server signing = mandatory`, + `server smb encrypt = required` |
| Windows : signature | « enabled and required » déjà observé (figure 8) | `RequireSecuritySignature True` |
| Windows : chiffrement du partage `Projets` | non exigé | `EncryptData True` |
| Linux → Windows (`mount`) | `vers=3.1.1` | `vers=3.1.1,seal` |
| SMBv1 | absent des deux côtés | absent des deux côtés |

## 8. Problèmes rencontrés

### 8.1 Réseau classé en Public (17 décembre)

Au départ, le Wi-Fi était en profil Public : le partage n'aurait pas été accessible. La commande `Set-NetConnectionProfile -NetworkCategory Private` et l'activation des règles du pare-feu l'ont résolu (4.1). Les règles du groupe s'appliquent aux profils indiqués : si l'interface repasse en Public, le partage redevient inaccessible, comportement attendu.

### 8.2 Fautes de frappe en PowerShell

Plusieurs commandes ont échoué à cause de fautes de frappe, signalées par PowerShell : `NewLocalGroup` (le tiret de `New-LocalGroup` manquait), `-Nane` au lieu de `-Name`, `-AccoountName` et `-AcessRight` pour `Grant-SmbShareAccess`. Une dernière erreur portait sur le nom : `-Name "Projects"` en anglais au lieu de `Projets`, d'où le message « Aucun objet MSFT_SMBShare avec la propriété Name égale à Projects n'a été trouvé ». Chaque message pointe le paramètre fautif ; la commande corrigée (4.5) a réussi.

### 8.3 `NT_STATUS_LOGON_FAILURE` (23 décembre)

Les deux premières connexions de `smbclient` ont répondu :

```text
$ smbclient -L //192.168.1.9 -U Diallo -W Talibe_Laptop
Password for [TALIBE_LAPTOP\Diallo]:
session setup failed: NT_STATUS_LOGON_FAILURE
```

Ce message veut dire que le serveur est joignable mais refuse l'identité : le mot de passe saisi était incorrect. Une fois le bon mot de passe tapé, la connexion a réussi (5.3). Le compte étant local avec mot de passe, c'est le cas prévu par le sujet.

### 8.4 La VM ne résout plus les noms (23 décembre)

Le `ping` de la VM vers le PC répondait, mais `apt update` affichait « Erreur temporaire de résolution de `sn.archive.ubuntu.com` ». La commande `ping -c 2 8.8.8.8` répondait : Internet fonctionnait, seul le DNS était en cause.

```text
$ ip -br a
enp0s8  UP  192.168.1.200/24 ...
$ cat /etc/resolv.conf
nameserver 192.168.1.56
search glsi.local
```

Le fichier `/etc/resolv.conf` pointait vers `192.168.1.56`, l'ancienne adresse de la VM sur le Wi-Fi d'une séance précédente ; sur ce nouveau réseau, la carte pont a l'adresse `192.168.1.200`. Correction temporaire, avec sauvegarde de l'ancien fichier :

```bash
sudo cp -L /etc/resolv.conf /root/resolv.conf.sauvegarde
printf 'nameserver 8.8.8.8\nnameserver 1.1.1.1\nsearch glsi.local\n' | sudo tee /etc/resolv.conf
```

Après cela, `apt update` et `apt install` ont fonctionné. La configuration de BIND, de Kea et des autres services n'a pas été modifiée. Pour remettre l'ancien état : `sudo cp /root/resolv.conf.sauvegarde /etc/resolv.conf`.

### 8.5 `Permission denied` sur `/srv/samba/partage`

Un `ls -l /srv/samba/partage` lancé sans `sudo` a répondu `Permission denied` : le dossier est en `2770`, propriété de `root` et du groupe `glsi`, et le compte `mahmoud-talibe` n'est pas dans ce groupe. Ce n'est pas une panne mais l'effet attendu du moindre privilège ; avec `sudo`, le contenu s'affiche (figure 22).

### 8.6 Chemin saisi au mauvais endroit dans l'Explorateur

Le chemin `\\192.168.1.200\partage` a d'abord été saisi dans la **zone de recherche** de l'Explorateur : « Aucun élément ne correspond à votre recherche ». Il se saisit dans la **barre d'adresse** (touche `Ctrl+L`), ou dans la fenêtre « Exécuter » (`Win+R`) ; l'accès a alors fonctionné (figure 20).

### 8.7 Adresses qui changent

Le PC et la VM reçoivent leur adresse de la box : elles ne sont pas les mêmes d'une séance à l'autre (la VM était en `192.168.1.56` le 16 décembre, elle est en `192.168.1.200` le 23). Toutes les commandes de ce rapport utilisent les adresses du 23 décembre. Pour un montage permanent (`/etc/fstab`), le sujet recommande une réservation DHCP dans la box.

## 9. Différences avec le sujet

| Point | Sujet | Réalisation | Raison |
|---|---|---|---|
| Système de la VM | Ubuntu 24.04 | Ubuntu 25.10 | VM déjà utilisée pour les TP précédents |
| Version de Samba | 4.15.13 | 4.22.3 | version du dépôt Ubuntu 25.10 |
| Comptes Windows | `khouma`, `tine` | `Diallo`, `Moudma` | comptes de l'étudiant |
| Compte Samba | `khouma` | `diallo` | même compte que le compte Windows de test |
| « Domaine » (`-W`, `domain=`) | nom de la machine Windows (`Keba`) | `Talibe_Laptop` | nom du PC de l'étudiant |
| Adresses | `192.168.1.20` et `192.168.1.35` (exemples) | `192.168.1.9` (PC), `192.168.1.200` (VM) | adresses réelles du Wi-Fi |
| `server min protocol` | `SMB2_10` | `SMB2_10` (affiché `SMB2` par `testparm`) | `testparm` normalise la valeur |
| Pare-feu de Windows | règles du groupe « Partage de fichiers » | identique, profil privé | — |
| Nom du fichier d'identifiants | `/root/.smbcred-win` | `/root/.smbcred-win` | — |
| Partage supplémentaire sur la VM | — | aucun | le `smb.conf` ne contient que `[global]` et `[partage]` |
| Montage dans `/etc/fstab` | recommandé avec `_netdev,nofail` | non fait (montage manuel) | un montage permanent exigerait une adresse fixe |

## 10. Questions de compréhension

**Q1. Pourquoi un même poste peut-il être à la fois client et serveur SMB ? Quels composants jouent chaque rôle ?**  
SMB est un protocole requête-réponse : chaque machine peut ouvrir ou accepter des connexions, ce sont deux fonctions logicielles indépendantes. Sous Windows, le **serveur** est le service « Serveur » (`LanmanServer`, qui écoute sur le port 445) et le **client** est le service « Station de travail » (`LanmanWorkstation`), utilisé par l'Explorateur et `net use`. Sous Linux, le **serveur** est le démon Samba `smbd`, et le **client** est le module du noyau `cifs.ko` (`mount -t cifs`) ou l'outil `smbclient`. Dans ce TP, le PC joue les deux rôles : serveur pour `Projets` (`Get-SmbSession`) et client pour `partage` (`Get-SmbConnection`). La VM aussi : client CIFS puis serveur Samba.

**Q2. Que montre `Get-SmbShareAccess -Name Projets` ? Pourquoi `-FolderEnumerationMode AccessBased` améliore-t-il la confidentialité ?**  
La commande affiche la liste de contrôle d'accès du **partage** : qui a quel droit. Ici, `TALIBE_LAPTOP\delha` a `Full` et `Talibe_Laptop\GRP_Etudiants` a `Change` (figure 6). Avec `AccessBased`, Windows ne montre à un utilisateur que les fichiers et dossiers auxquels il a accès : il ne voit ni les noms ni l'existence des éléments qu'il n'a pas le droit d'ouvrir, ce qui évite de divulguer des informations par la seule énumération.

**Q3. La connexion réussit mais l'écriture est refusée, alors que le partage accorde « Modifier » au groupe. Quel est le second niveau de permission qui bloque ?**  
Ce sont les permissions **NTFS** du dossier. L'accès effectif par le réseau est l'intersection du partage et du NTFS : si le NTFS n'accorde que la lecture, l'écriture est refusée malgré « Modifier » sur le partage. La correction est de donner `Modify` au groupe en NTFS : `icacls "C:\Partages\Projets" /grant "...\GRP_Etudiants:(OI)(CI)M"` (4.5). Dans ce TP, le groupe « Utilisateurs authentifiés » avait déjà `Modify` par héritage de `C:\` : l'écriture fonctionnait donc, et l'ajout du groupe applique explicitement le moindre privilège.

**Q4. Pourquoi `depuis-windows.txt` appartient-il au groupe `glsi` et non au groupe principal de l'utilisateur ? Que se passerait-il sans `force group` ni bit setgid si un second utilisateur voulait le modifier ?**  
Deux réglages imposent le groupe : `force group = glsi` dans `smb.conf` et le bit setgid (le `2` de `2770`) sur le dossier, qui fait hériter du groupe du dossier. Le groupe principal de `diallo` est `diallo` (gid 1002), alors que le fichier est en `diallo glsi` (figure 22). Sans ces deux réglages, le fichier serait créé en `diallo:diallo` avec `create mask = 0660`, soit `rw-rw----` : un second utilisateur, même membre de `glsi`, n'aurait **aucun droit** (ni propriétaire, ni dans le groupe `diallo`) et recevrait `NT_STATUS_ACCESS_DENIED`. Le travail collaboratif serait impossible.

**Pourquoi désactiver SMBv1 ?**  
SMBv1 est le protocole le plus ancien et le plus bavard, sans signature ni chiffrement modernes. La vulnérabilité EternalBlue (MS17-010) a permis la propagation de WannaCry en 2017. Ici `SMB1Protocol` est `Disabled` sous Windows, `server min protocol = SMB2_10` sous Samba, et `nmap` ne liste aucun dialecte inférieur à 2.0.2 (figure 8).

**Quelle différence entre permissions de partage et permissions NTFS ?**  
Les premières s'appliquent seulement aux accès par le réseau ; les secondes au système de fichiers, y compris en local. L'accès effectif par le réseau est l'intersection : la plus restrictive gagne (par exemple partage « Contrôle total » et NTFS « Lecture » donnent « Lecture »). La pratique courante est de donner des permissions de partage larges au groupe et de régler finement en NTFS.

**Pourquoi un fichier d'identifiants plutôt que `password=` sur la ligne de commande ?**  
Une ligne de commande reste dans l'historique du shell et est visible dans la liste des processus, et `/etc/fstab` est lisible par tous. Le fichier `/root/.smbcred-win` est en `600` : seul `root` peut le lire (figure 12).

**Que veulent dire `AES-128-GCM` et `AES-128-GMAC` dans `smbstatus` ?**  
GCM est le mode de chiffrement authentifié des données (colonne `Encryption`) ; GMAC est l'algorithme de signature (colonne `Signing`). Avant le durcissement, `Encryption` valait `-` : la session était seulement signée.

**À quoi servent `valid users = @glsi` et `map to guest = Never` ?**  
`valid users = @glsi` limite l'accès aux membres du groupe Linux `glsi` (le `@` désigne un groupe). `map to guest = Never` interdit toute connexion invité : un utilisateur inconnu est refusé au lieu d'être rattaché à un compte anonyme.

## 11. Sécurité

| Menace | Contre-mesure appliquée dans ce TP |
|---|---|
| Exploitation de SMBv1 | SMBv1 absent côté Windows, `server min protocol = SMB2_10` côté Samba |
| Partage trop permissif | partage d'un dossier dédié (`C:\Partages\Projets`), droits donnés à un groupe, partage et NTFS combinés ; dossier Samba en `2770` |
| Identifiants en clair | fichier `/root/.smbcred-win` en `600`, aucun `password=` dans une commande ni dans `/etc/fstab`, saisie masquée (`Read-Host`, `smbpasswd`) |
| Accès invité ou anonyme | `map to guest = Never`, comptes locaux avec mot de passe |
| Interception et altération | signature obligatoire (`server signing = mandatory`, `RequireSecuritySignature`) et chiffrement SMB 3 (`server smb encrypt = required`, `EncryptData`, option `seal`) |
| Énumération | `-FolderEnumerationMode AccessBased` |
| Exposition des ports | le réseau est de profil Privé, réseau de confiance ; les ports 445 et 139 ne doivent jamais être ouverts sur Internet |

Points à noter :

- Le port 139 (NetBIOS) répond encore sur le PC (figures 8 et 28). Le sujet recommande de filtrer les ports NetBIOS ; ce TP ne les a pas fermés.
- Les mots de passe des comptes du TP sont des mots de passe de maquette. Ils ne figurent ni dans ce rapport, ni dans les captures, ni dans les fichiers de configuration du dépôt. La commande de démonstration du sujet (mot de passe en clair dans l'historique) n'a servi que pour le premier compte, et la capture correspondante est masquée (figure 4) ; le second compte a été créé avec la saisie masquée.
- Le nom du réseau Wi-Fi est masqué sur la figure 1.

## 12. Conclusion

Le TP a mis en place le partage de fichiers dans les deux sens entre un PC Windows 11 et une VM Ubuntu. Côté Windows, le profil réseau Privé, le pare-feu, le partage `Projets`, le groupe `GRP_Etudiants` et les deux niveaux de permissions ouvrent l'accès à la VM, qui le monte en CIFS avec des identifiants protégés. Côté Linux, Samba publie `partage` pour le groupe `glsi`, avec `force group` et le bit setgid pour le travail collaboratif. Le durcissement a ensuite été mesuré : la connexion de Windows vers Samba est passée de « signée, non chiffrée » à « chiffrée » (`AES-128-GCM`), SMBv1 est absent des deux côtés, et le montage Linux vers Windows utilise `seal`. Les difficultés rencontrées (profil Public, fautes de frappe, mot de passe refusé, DNS périmé de la VM) sont toutes des erreurs de configuration lisibles dans les messages, et leur correction est documentée.

---

## Annexe A – `/etc/samba/smb.conf` (version finale)

```ini
[global]
   server signing = mandatory
   server smb encrypt = required
   workgroup = WORKGROUP
   server string = Serveur Samba L3 GLSI
   server role = standalone server
   security = user
   map to guest = Never
   server min protocol = SMB2_10
   log file = /var/log/samba/log.%m
   max log size = 1000
   load printers = no
   printcap name = /dev/null
   disable spoolss = yes

[partage]
   comment = Partage Linux pour postes Windows
   path = /srv/samba/partage
   browseable = yes
   read only = no
   valid users = @glsi
   force group = glsi
   create mask = 0660
   directory mask = 2770
```

Les deux premières directives ont été ajoutées par le durcissement (7.1). Les copies `smb.conf.orig` (fichier d'origine) et `smb.conf.avant-durcissement` permettent de revenir en arrière.

## Annexe B – Fichier d'identifiants `/root/.smbcred-win`

```text
username=Diallo
password=********
domain=Talibe_Laptop
```

Droits : `-rw------- root root`. Le mot de passe réel n'est reproduit nulle part.

## Annexe C – Commandes utiles

| Action | Windows | Linux |
|---|---|---|
| Lister les partages locaux | `Get-SmbShare` | `testparm -s` |
| Lister les partages distants | `net view \\192.168.1.200` | `smbclient -L //192.168.1.9 -U Diallo -W Talibe_Laptop` |
| Se connecter | `net use S: \\192.168.1.200\partage /user:diallo *` | `smbclient //192.168.1.9/Projets -U Diallo -W Talibe_Laptop -m SMB3` |
| Monter | `New-SmbMapping -LocalPath S: -RemotePath \\192.168.1.200\partage` | `mount -t cifs //192.168.1.9/Projets /mnt/partage_win -o credentials=...` |
| Sessions côté serveur | `Get-SmbSession` | `smbstatus` |
| Connexions côté client | `Get-SmbConnection` | `mount \| grep cifs` |
| Droits d'un partage | `Get-SmbShareAccess -Name Projets` | `testparm -s` |
| Droits d'un dossier | `icacls C:\Partages\Projets` | `ls -ld /srv/samba/partage` |
| Utilisateur | `New-LocalUser` | `useradd` + `smbpasswd -a` |
| Tester le port 445 | `Test-NetConnection 192.168.1.200 -Port 445` | `nc -zv 192.168.1.9 445` |
| Purger les connexions | `net use * /delete /y` | `sudo umount /mnt/partage_win` |

## Annexe D – Remise en état après le TP

Le TP laisse le PC et la VM dans un état de test. Pour revenir en arrière (commandes non exécutées pendant ce TP) :

| Où | Action |
|---|---|
| Windows | `net use * /delete /y` ; `Remove-SmbShare -Name Projets -Force` ; `Remove-LocalUser -Name Moudma` et `Diallo` ; `Remove-LocalGroup -Name GRP_Etudiants` ; `Set-NetConnectionProfile -InterfaceAlias "Wi-Fi" -NetworkCategory Public` |
| VM, client | `sudo umount /mnt/partage_win` ; `sudo rm /root/.smbcred-win` ; `sudo cp /root/resolv.conf.sauvegarde /etc/resolv.conf` |
| VM, serveur Samba | `sudo systemctl disable --now smbd nmbd` ; `sudo cp /etc/samba/smb.conf.orig /etc/samba/smb.conf` ; `sudo smbpasswd -x diallo` ; `sudo userdel diallo` ; `sudo groupdel glsi` |
