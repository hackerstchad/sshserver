# README — Configuration SSH sur BlackArch et connexion depuis Windows

## 1. Objectif du projet

Ce guide explique comment configurer un serveur SSH sur BlackArch Linux afin de permettre à un autre ordinateur, notamment Windows, de s'y connecter à distance avec un nom d'utilisateur et un mot de passe.

SSH (*Secure Shell*) est un protocole qui permet de contrôler un ordinateur à distance de manière sécurisée.

## 2. Installer OpenSSH sur BlackArch

Ouvrir le terminal de BlackArch et exécuter :

```bash
sudo pacman -S openssh
```

**Explication :**
- `sudo` : exécute une commande avec les privilèges administrateur.
- `pacman` : gestionnaire de paquets d'Arch Linux.
- `-S` : installe un paquet.
- `openssh` : fournit le serveur et le client SSH.

## 3. Démarrer le serveur SSH

```bash
sudo systemctl enable --now sshd
```

**Explication :**
- `systemctl` : permet de gérer les services Linux.
- `enable` : active le démarrage automatique.
- `--now` : démarre immédiatement le service.
- `sshd` : service du serveur SSH.

Vérifier son état :

```bash
sudo systemctl status sshd
```

Le résultat doit indiquer :

```text
Active: active (running)
```

## 4. Comprendre le fichier sshd_config

Le fichier principal de configuration SSH est :

```text
/etc/ssh/sshd_config
```

Il contient les paramètres qui déterminent comment le serveur accepte les connexions.

Pour le modifier :

```bash
sudo nano /etc/ssh/sshd_config
```

### 4.1 Les paramètres importants

Dans la section globale du fichier, avant toute directive `Match`, configure les paramètres suivants :

```text
Port 22
UsePAM yes
PasswordAuthentication yes
PubkeyAuthentication yes
```

**Explication de chaque paramètre :**

### Port 22

```text
Port 22
```

Le serveur SSH écoute normalement sur le port TCP 22.

### UsePAM yes

```text
UsePAM yes
```

Active l'intégration de PAM (*Pluggable Authentication Modules*), qui permet à Linux de gérer les mécanismes d'authentification.

### PasswordAuthentication yes

```text
PasswordAuthentication yes
```

Autorise l'authentification SSH avec le mot de passe du compte Linux.

Attention : `PasswordAuthentication yes` et `#PasswordAuthentication yes` ne signifient pas la même chose. Le symbole `#` transforme la ligne en commentaire : elle n'est pas appliquée.

### PubkeyAuthentication yes

```text
PubkeyAuthentication yes
```

Autorise l'authentification avec une paire de clés SSH : une clé privée et une clé publique.

## 5. Comprendre le symbole #

Exemple :

```text
#PasswordAuthentication yes
```

Le symbole `#` indique que la ligne est commentée.

Pour activer le paramètre, il faut écrire :

```text
PasswordAuthentication yes
```

Ne laisse pas plusieurs paramètres contradictoires dans la configuration.

**Attention aux fichiers inclus :** si `/etc/ssh/sshd_config` contient une directive `Include`, d'autres fichiers peuvent aussi définir les paramètres SSH. OpenSSH utilise généralement la première valeur rencontrée pour un paramètre. Il faut donc vérifier l'ordre des directives et les fichiers inclus avant de modifier la configuration.

Pour rechercher les paramètres :

```bash
sudo grep -RniE 'PasswordAuthentication|UsePAM|Include|Match' /etc/ssh/
```

## 6. Vérifier la configuration SSH

Avant de redémarrer le serveur :

```bash
sudo sshd -t
```

Cette commande vérifie la syntaxe de la configuration.

- Si aucune erreur ne s'affiche, la syntaxe est valide.
- Si une erreur apparaît, corrige-la avant de redémarrer le service.

Pour afficher les paramètres réellement appliqués :

```bash
sudo sshd -T | grep -E '^(port|usepam|passwordauthentication|pubkeyauthentication)'
```

Résultat attendu :

```text
port 22
usepam yes
passwordauthentication yes
pubkeyauthentication yes
```

Important : `sshd -t` vérifie la syntaxe, tandis que `sshd -T` affiche la configuration effective.

## 7. Redémarrer le serveur SSH

Après avoir vérifié la configuration :

```bash
sudo systemctl restart sshd
```

Puis :

```bash
sudo systemctl status sshd
```

Vérifier que le port SSH écoute :

```bash
sudo ss -tlnp | grep ':22'
```

## 8. Vérifier le nom d'utilisateur Linux

Sur BlackArch :

```bash
whoami
```

Cette commande affiche le nom du compte Linux.

Exemple fictif :

```text
toumai
```

Ce nom sera utilisé depuis Windows pour se connecter.

## 9. Modifier le mot de passe du serveur

Pour changer le mot de passe du compte actuellement connecté :

```bash
passwd
```

Pour modifier le mot de passe d'un autre compte :

```bash
sudo passwd NOM_UTILISATEUR
```

Le terminal demande le nouveau mot de passe deux fois.

Important : aucun caractère ne s'affiche lorsque tu tapes ton mot de passe. C'est normal.

Le mot de passe utilisé pour SSH est celui du compte Linux distant, pas celui de Windows.

## 10. Connexion depuis Windows

Ouvrir PowerShell sur Windows.

Vérifier que le client SSH est disponible :

```powershell
ssh -V
```

Pour se connecter au serveur :

```powershell
ssh NOM_UTILISATEUR@ADRESSE_DU_SERVEUR
```

Remplacer :
- `NOM_UTILISATEUR` par le résultat de `whoami`.
- `ADRESSE_DU_SERVEUR` par l'adresse accessible du serveur.

Si une demande de confirmation apparaît lors de la première connexion, vérifier que l'empreinte de la clé du serveur est correcte avant de l'accepter.

Entrer ensuite le mot de passe du compte Linux.

## 11. Utiliser Tailscale pour une connexion à distance

Tailscale permet de connecter deux ordinateurs à travers un réseau privé, même s'ils utilisent des réseaux Wi-Fi différents.

Sur BlackArch :

```bash
sudo pacman -S tailscale
sudo systemctl enable --now tailscaled
sudo tailscale up
```

Afficher l'adresse Tailscale :

```bash
tailscale ip -4
```

Sur Windows :
1. Installer Tailscale depuis https://tailscale.com/download/windows
2. Se connecter avec le même compte Tailscale.
3. Vérifier que les deux appareils apparaissent dans le réseau.

Tester la connexion depuis PowerShell :

```powershell
tailscale status
```

Puis :

```powershell
Test-NetConnection ADRESSE_TAILSCALE -Port 22
```

Si le test réussit, essayer :

```powershell
ssh NOM_UTILISATEUR@ADRESSE_TAILSCALE
```

Ne publie pas ton adresse privée Tailscale ou tes informations de connexion.

## 12. Comprendre les erreurs courantes

### Erreur : Permission denied, please try again.

Cela signifie que le serveur refuse l'authentification.

Causes possibles :
- Nom d'utilisateur incorrect.
- Mot de passe incorrect.
- Compte Linux verrouillé.
- Authentification par mot de passe désactivée.
- Compte soumis à une règle SSH particulière.

Vérifications :

```bash
whoami
sudo sshd -T | grep -E 'passwordauthentication|usepam'
```

### Erreur : Connection timed out

Cela signifie que l'ordinateur Windows n'arrive pas à joindre le serveur sur le réseau.

Vérifier :
- Que Tailscale fonctionne sur les deux ordinateurs.
- Que le serveur SSH est démarré.
- Que le port TCP 22 est accessible.
- Que le pare-feu autorise la connexion.

### Erreur : Connection refused

Cela signifie généralement que l'adresse est joignable, mais que le service SSH n'accepte pas la connexion sur le port demandé.

Vérifier :

```bash
sudo systemctl status sshd
sudo ss -tlnp | grep ':22'
```

## 13. Commandes essentielles à retenir

| Commande | Fonction |
|---|---|
| `whoami` | Afficher l'utilisateur actuel |
| `passwd` | Changer son mot de passe |
| `sudo pacman -S openssh` | Installer OpenSSH |
| `sudo systemctl start sshd` | Démarrer SSH |
| `sudo systemctl enable sshd` | Activer le démarrage automatique |
| `sudo systemctl restart sshd` | Redémarrer SSH |
| `sudo systemctl status sshd` | Vérifier l'état du service |
| `sudo sshd -t` | Vérifier la syntaxe |
| `sudo sshd -T` | Afficher la configuration effective |
| `tailscale status` | Afficher les appareils Tailscale |
| `ssh utilisateur@serveur` | Se connecter à distance |

## 14. Règles de sécurité importantes

- Utiliser un mot de passe long et unique.
- Préférer l'authentification par clé SSH pour une utilisation régulière.
- Ne jamais partager sa clé privée.
- Ne pas autoriser inutilement la connexion SSH du compte root.
- Ne pas exposer directement le port 22 sur Internet sans protection adaptée.
- Garder le serveur et OpenSSH à jour.
- Conserver une session administrateur ouverte pendant les modifications SSH afin de pouvoir corriger une erreur.

## Conclusion

À travers ce projet, tu apprends à installer et administrer un serveur Linux, comprendre le fonctionnement de SSH, gérer les comptes et les mots de passe, configurer PAM, contrôler les services avec systemd, analyser les ports réseau et connecter Windows à BlackArch avec Tailscale.

Ces compétences constituent une base importante pour l'administration système, les réseaux informatiques et la cybersécurité.
