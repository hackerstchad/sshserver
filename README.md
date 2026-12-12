# sshserver

# README — Configuration d'un serveur SSH BlackArch accessible depuis Windows avec Tailscale

## 1. Objectif du projet

Ce projet consiste à transformer un ordinateur BlackArch Linux en serveur SSH accessible à distance depuis un ordinateur Windows 11, même lorsque les deux ordinateurs utilisent des réseaux Wi-Fi différents.

Technologies utilisées :
- BlackArch Linux : serveur SSH.
- Windows 11 : client SSH.
- OpenSSH : connexion distante sécurisée.
- Tailscale : réseau privé virtuel permettant de connecter les deux ordinateurs.
- SSHFS : accès aux fichiers distants comme s'ils étaient locaux.

## 2. Architecture du système

```text
        ORDINATEUR WINDOWS 11
              CLIENT SSH
                  |
                  |
             INTERNET
                  |
              TAILSCALE
                  |
                  |
          BLACKARCH LINUX
              SERVEUR SSH
                  |
               PORT 22
                  |
             FICHIERS
```

Les deux ordinateurs peuvent être connectés à des réseaux différents.

## 3. Configuration du serveur BlackArch

### 3.1. Installer OpenSSH

```bash
sudo pacman -S openssh
```

### 3.2. Activer le serveur SSH

```bash
sudo systemctl enable --now sshd
```

### 3.3. Vérifier le service

```bash
sudo systemctl status sshd
```

Résultat attendu :

```text
Active: active (running)
```

### 3.4. Vérifier le port SSH

```bash
sudo ss -tlnp | grep ':22'
```

Le serveur doit écouter sur le port TCP 22.

## 4. Configuration de l'authentification SSH

Ouvrir le fichier de configuration :

```bash
sudo nano /etc/ssh/sshd_config
```

Vérifier les paramètres :

```text
PubkeyAuthentication yes
PasswordAuthentication yes
UsePAM yes
```

Attention : ces paramètres dépendent de la configuration du système. Vérifier également les fichiers inclus dans `/etc/ssh/sshd_config.d/`.

Tester la configuration :

```bash
sudo sshd -t
```

Afficher les paramètres effectifs :

```bash
sudo sshd -T | grep -E 'usepam|passwordauthentication|pubkeyauthentication'
```

Redémarrer SSH :

```bash
sudo systemctl restart sshd
```

## 5. Installer et configurer Tailscale sur BlackArch

### 5.1. Installation

```bash
sudo pacman -S tailscale
```

### 5.2. Démarrer le service

```bash
sudo systemctl enable --now tailscaled
```

### 5.3. Connecter BlackArch au réseau Tailscale

```bash
sudo tailscale up
```

Ouvrir le lien d'authentification fourni et connecter l'ordinateur à ton compte Tailscale.

### 5.4. Récupérer l'adresse Tailscale

```bash
tailscale ip -4
```

Cette commande affiche l'adresse privée Tailscale du serveur.

Ne pas confondre cette adresse avec l'adresse IP locale du réseau Wi-Fi.

## 6. Installer Tailscale sur Windows 11

1. Télécharger Tailscale :
   https://tailscale.com/download/windows

2. Installer le logiciel.

3. Se connecter avec le même compte Tailscale utilisé sur BlackArch.

4. Vérifier que les deux ordinateurs apparaissent dans le réseau Tailscale.

## 7. Tester la communication entre les ordinateurs

### 7.1. Depuis Windows PowerShell

Vérifier les appareils connectés :

```powershell
tailscale status
```

Tester la communication avec BlackArch :

```powershell
tailscale ping ADRESSE_TAILSCALE
```

Remplacer `ADRESSE_TAILSCALE` par l'adresse attribuée au serveur.

### 7.2. Tester le port SSH

```powershell
Test-NetConnection ADRESSE_TAILSCALE -Port 22
```

Résultat attendu :

```text
TcpTestSucceeded : True
```

## 8. Se connecter depuis Windows à BlackArch

Dans PowerShell :

```powershell
ssh UTILISATEUR@ADRESSE_TAILSCALE
```

Remplacer :
- `UTILISATEUR` par le nom du compte BlackArch.
- `ADRESSE_TAILSCALE` par l'adresse Tailscale du serveur.

Entrer le mot de passe du compte BlackArch si demandé.

## 9. Configurer une authentification par clé SSH

### 9.1. Générer une clé sur Windows

Dans PowerShell :

```powershell
ssh-keygen -t ed25519
```

Accepter l'emplacement proposé et définir une phrase secrète si souhaité.

### 9.2. Afficher la clé publique

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
```

### 9.3. Installer la clé publique sur BlackArch

Sur BlackArch :

```bash
mkdir -p ~/.ssh
nano ~/.ssh/authorized_keys
```

Coller la clé publique provenant de Windows sur une seule ligne.

Configurer les permissions :

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Tester depuis Windows :

```powershell
ssh UTILISATEUR@ADRESSE_TAILSCALE
```

Ne jamais transmettre la clé privée `id_ed25519`.

## 10. Utiliser SSHFS pour accéder aux fichiers BlackArch

Sur Windows, SSHFS nécessite une solution compatible Windows, par exemple WinFsp avec SSHFS-Win.

Sur BlackArch, créer un dossier de partage :

```bash
mkdir -p ~/partage
```

Créer un fichier de test :

```bash
echo "Bonjour depuis BlackArch" > ~/partage/test.txt
```

Depuis un client Linux, installer SSHFS :

```bash
sudo pacman -S sshfs
```

Créer un point de montage :

```bash
mkdir -p ~/remote
```

Monter le dossier distant :

```bash
sshfs UTILISATEUR@ADRESSE_TAILSCALE:/home/UTILISATEUR/partage ~/remote
```

Vérifier :

```bash
ls -la ~/remote
```

Démonter :

```bash
fusermount3 -u ~/remote
```

## 11. Diagnostic des erreurs

### Erreur : Connection timed out

Vérifier Tailscale :

```bash
tailscale status
```

Tester depuis Windows :

```powershell
tailscale ping ADRESSE_TAILSCALE
```

### Erreur : Connection refused

Vérifier le serveur :

```bash
sudo systemctl status sshd
```

Vérifier le port :

```bash
sudo ss -tlnp | grep ':22'
```

### Erreur : Permission denied

Vérifier le nom d'utilisateur :

```bash
whoami
```

Réinitialiser le mot de passe si nécessaire :

```bash
sudo passwd UTILISATEUR
```

Vérifier également les permissions du fichier `authorized_keys`.

### Vérifier le pare-feu

```bash
sudo ufw status
```

Si UFW est actif, autoriser SSH uniquement depuis l'interface Tailscale :

```bash
sudo ufw allow in on tailscale0 to any port 22 proto tcp
```

Ne pas ouvrir SSH à tout Internet sans nécessité.

## 12. Sécurité du serveur

- Utiliser des clés SSH Ed25519.
- Protéger la clé privée.
- Utiliser un mot de passe robuste pour le compte Linux.
- Limiter l'accès aux appareils autorisés dans Tailscale.
- Maintenir BlackArch et OpenSSH à jour.
- Ne pas désactiver l'authentification par mot de passe avant d'avoir vérifié que les clés fonctionnent.
- Ne pas exposer inutilement le port SSH directement sur Internet.

## 13. Commandes essentielles à retenir

| Commande | Fonction |
|---|---|
| `systemctl status sshd` | Vérifier SSH |
| `systemctl restart sshd` | Redémarrer SSH |
| `ss -tlnp` | Vérifier les ports en écoute |
| `tailscale status` | Voir les appareils Tailscale |
| `tailscale ip -4` | Afficher l'adresse Tailscale |
| `tailscale ping` | Tester la communication |
| `ssh utilisateur@IP` | Se connecter à distance |
| `ssh-keygen -t ed25519` | Générer une paire de clés |
| `sshfs` | Monter un dossier distant |
| `fusermount3 -u` | Démonter un dossier distant |

## 14. Résultat final

À la fin de ce projet, tu dois être capable de :

1. Transformer BlackArch en serveur SSH.
2. Connecter BlackArch et Windows à un réseau Tailscale.
3. Accéder à BlackArch depuis Windows en dehors du réseau Wi-Fi local.
4. Utiliser une authentification par clé SSH.
5. Administrer un ordinateur Linux à distance.
6. Accéder aux fichiers distants avec SSHFS.

**Projet : Administration distante de BlackArch Linux avec OpenSSH, Tailscale et SSHFS.**

