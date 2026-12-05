# Rapport de TP : Configuration et utilisation de Remote Desktop Protocol (RDP)

**Établissement :** DGI-ESP, année 2026-2027
**Classe :** L3GLSI
**Cours :** Services Réseaux Avancés
**Enseignant :** Dr. GUEYE
**Étudiante :** Ndeye
**Date :** _à compléter_

---

## 1. Introduction

Le protocole RDP (Remote Desktop Protocol) permet de prendre le contrôle d'un ordinateur à distance et d'en afficher le bureau complet, comme si l'on était physiquement devant la machine. Il fonctionne par défaut sur le port TCP 3389 et assure l'authentification ainsi que le chiffrement des échanges entre le client et le serveur.

Ce rapport décrit la configuration d'un serveur RDP sous Windows, la connexion depuis un client Windows puis depuis un client Linux, et enfin l'activation de l'accès distant à une machine virtuelle sous VirtualBox.

## 2. Objectifs

- Activer et configurer le Bureau à distance sur un serveur Windows.
- Autoriser des utilisateurs et vérifier les règles du pare-feu.
- Se connecter au serveur depuis un client Windows et depuis un client Linux.
- Activer le serveur RDP intégré de VirtualBox pour accéder à une machine virtuelle.

## 3. Environnement de travail

- **Serveur RDP :** Windows _(édition à compléter)_, adresse IP _à compléter_, nom de la machine _à compléter_.
- **Client Windows :** _à compléter_.
- **Client Linux :** _à compléter_ (client Remmina).
- **Machine virtuelle :** _à compléter_, hébergée sous VirtualBox.

Prérequis : une édition Windows Pro, Enterprise ou Education pour le serveur (l'édition Famille ne peut pas jouer ce rôle) et un accès administrateur sur la machine serveur.

## 4. Partie 1 : Activation du Bureau à distance sur le serveur Windows

### 4.1 Vérification de la version de Windows

La version de Windows a été vérifiée dans Paramètres > Système > Informations système. L'édition relevée est _à compléter_, ce qui est compatible avec le rôle de serveur RDP.

![Version de Windows](captures/01-version-windows.png)

### 4.2 Activation du Bureau à distance

Le Bureau à distance a été activé dans Paramètres > Système > Bureau à distance. Le nom du PC est _à compléter_ et son adresse IP, relevée avec la commande `ipconfig`, est _à compléter_.

![Bureau à distance activé](captures/02-bureau-distance-active.png)

### 4.3 Configuration de l'accès des utilisateurs

Par défaut, seuls les administrateurs peuvent se connecter. L'utilisateur _à compléter_ a été ajouté depuis la rubrique « Sélectionner les utilisateurs pouvant utiliser le Bureau à distance ».

![Utilisateurs du Bureau à distance](captures/03-utilisateurs-rdp.png)

### 4.4 Vérification du pare-feu

Dans le Pare-feu Windows Defender, les règles Bureau à distance (TCP-In et UDP-In) ont été vérifiées. Résultat : _à compléter_.

![Règles du pare-feu](captures/04-pare-feu.png)

## 5. Partie 2 : Connexion depuis un client Windows

L'outil Connexion Bureau à distance a été lancé avec la commande `mstsc`. L'adresse IP du serveur a été saisie dans le champ Ordinateur, puis le nom d'utilisateur et le mot de passe d'un compte autorisé ont été fournis. Résultat de la connexion : _à compléter_.

![Connexion RDP depuis Windows](captures/05-client-windows.png)

Les options de connexion ont ensuite été explorées : affichage (résolution et profondeur de couleur), ressources locales (son, presse-papiers, lecteurs) et expérience (qualité selon la bande passante).

## 6. Partie 3 : Connexion depuis un client Linux

Le client Remmina a été installé avec les commandes suivantes :

```bash
sudo apt update
sudo apt install remmina remmina-plugin-rdp
```

Une nouvelle connexion a été créée avec le protocole RDP, l'adresse du serveur et les identifiants du compte autorisé. Le certificat présenté par le serveur a été accepté lors de la première connexion. Résultat : _à compléter_.

![Connexion RDP depuis Remmina](captures/06-client-linux.png)

## 7. Partie 4 : Activation du RDP sous VirtualBox

VirtualBox peut offrir un accès distant aux machines virtuelles via RDP. Cette fonction nécessite l'Extension Pack de VirtualBox. Dans les paramètres de la machine virtuelle, rubrique Affichage > Bureau à distance, le serveur a été activé sur le port 3389. L'adresse IP de la machine physique est _à compléter_.

![Paramètres VirtualBox](captures/07-virtualbox.png)

La connexion à la machine virtuelle a ensuite été testée depuis le client Bureau à distance de Windows, en saisissant l'adresse IP de la machine physique. Résultat : _à compléter_.

![Connexion à la machine virtuelle](captures/08-connexion-vm.png)

## 8. Difficultés rencontrées

_À compléter._

## 9. Conclusion

_À compléter après les manipulations : bilan de ce qui a été réalisé, intérêt de RDP et points de vigilance en matière de sécurité (mots de passe, accès limité aux utilisateurs autorisés, pare-feu)._
