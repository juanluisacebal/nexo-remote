---
lang: fr
doc: soporte
title: "Assistance Nexo Remote"
description: "Nexo Remote connecte votre Mac à des serveurs distants et les affiche dans le Finder."
---

# Assistance Nexo Remote

Nexo Remote connecte votre Mac à des serveurs distants et les affiche dans le Finder.

## Contact

Écrivez à **soporte@juanluisacebal.com**. Indiquez votre version de macOS, la version de Nexo Remote, le type de connexion (SFTP, WebDAV, S3…) et le message d’erreur éventuel. **N’envoyez jamais de mots de passe ni de clés.**

## Premiers pas

1. Ouvrez Nexo Remote et cliquez sur **+** pour créer une connexion.
2. Choisissez le type, puis saisissez le serveur, le nom d’utilisateur et le mot de passe (ou importez votre clé SSH).
3. Cliquez sur **Tester la connexion**.
4. Enregistrez la connexion et cliquez sur **Ajouter au Finder**. Elle apparaît dans la barre latérale du Finder, sous **Emplacements**. Si le Finder affiche un bouton **Activer** la première fois, cliquez dessus.

## Questions fréquentes

### La connexion n’apparaît pas dans le Finder.

Ouvrez **Réglages Système → Général → Ouverture et extensions** et vérifiez que l’extension de Nexo Remote est activée.

### macOS demande l’autorisation d’accéder au réseau local.

Acceptez si votre serveur se trouve sur votre réseau (un NAS ou un autre ordinateur). Vous pouvez modifier ce choix dans **Réglages Système → Confidentialité et sécurité → Réseau local**.

### Nexo Remote indique que l’empreinte SSH du serveur a changé.

Nexo Remote mémorise l’identité de chaque serveur SSH. Un changement peut être dû à une réinstallation du serveur ou à une attaque. Si vous êtes sûr que le changement est légitime, supprimez la connexion et recréez-la.

### Je ne vois pas les modifications faites ailleurs sur le serveur.

Nexo Remote recherche les modifications toutes les 2 minutes. Pour les voir tout de suite, cliquez sur **Actualiser** dans l’app.

### Comment un dossier SMB, AFP ou NFS est-il monté ?

Nexo Remote le confie à macOS, qui le monte avec sa prise en charge intégrée. Pour les dossiers SMB, macOS vous demande le mot de passe.

### Comment ouvrir le bureau à distance ?

VNC s’ouvre avec **Partage d’écran** de macOS. RDP nécessite un client, par exemple Windows App de Microsoft. Si un bureau à distance est configuré pour un serveur de fichiers, **Ouvrir le bureau à distance** apparaît dans le menu contextuel du Finder.

### Où sont mes mots de passe ?

Dans le trousseau de macOS. Nexo Remote ne les utilise que pour se connecter à vos serveurs. Consultez la [Politique de confidentialité](privacidad.html).

## Limites connues

- FTP avec TLS (FTPS) n’est pas encore pris en charge. Utilisez SFTP si votre serveur le permet.
- Amazon S3 et Cloudflare R2 : 5 Go maximum par fichier.
- AFP n’est disponible que jusqu’à macOS 26. Apple l’a supprimé dans macOS 27.
- NFS n’est disponible que sous macOS 26 ou version ultérieure.
