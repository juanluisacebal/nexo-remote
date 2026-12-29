---
lang: fr
doc: privacidad
title: "Politique de confidentialité de Nexo Remote"
description: "Nexo Remote ne collecte, ne transmet et ne vend aucune de vos données."
---

# Politique de confidentialité de Nexo Remote

*Dernière mise à jour : 29 décembre 2026*

Nexo Remote est une app macOS qui connecte votre Mac aux serveurs que vous configurez (SFTP, FTP, WebDAV, Amazon S3 ou compatibles, Cloudflare R2, SMB, AFP, NFS, VNC et RDP) et les affiche dans le Finder.

## En bref

**Nexo Remote ne collecte, ne transmet et ne vend aucune de vos données.** L’app n’a ni comptes utilisateur, ni outils d’analyse, ni publicité, ni suivi, ni serveurs propres. Tout ce que vous configurez reste sur votre Mac.

## Ce que Nexo Remote enregistre et où

Tout est enregistré **uniquement sur votre Mac** :

| Donnée | Où | Pourquoi |
|---|---|---|
| Liste des connexions (nom, type, serveur, port, nom d’utilisateur, chemin) | Conteneur protégé de l’app | Mémoriser vos connexions |
| Mots de passe, clés privées SSH et clés secrètes S3 et R2 | Trousseau de macOS, chiffré par le système | Se connecter sans redemander le mot de passe à chaque fois |
| Empreintes des serveurs SSH | Conteneur protégé de l’app | Vous avertir si l’identité d’un serveur change |
| Copies locales des fichiers que vous ouvrez | Dossier géré par macOS pour le Finder | Vous permettre de les ouvrir et de les modifier |

Vous pouvez supprimer une connexion dans l’app à tout moment ; ses secrets sont alors supprimés du trousseau. Si vous désinstallez Nexo Remote, macOS supprime son conteneur.

## À qui Nexo Remote se connecte

Nexo Remote se connecte **uniquement** aux serveurs que vous ajoutez, et seulement pour lister, télécharger, envoyer, déplacer ou supprimer des fichiers lorsque vous (ou le Finder en votre nom) le demandez. Ces serveurs vous appartiennent ou appartiennent aux fournisseurs que vous choisissez, et leurs propres politiques de confidentialité s’appliquent.

Nexo Remote ne se connecte à aucun serveur du développeur ni de tiers. L’achat « Nexo Remote complet » est géré par l’App Store d’Apple : Nexo Remote demande seulement à macOS si ce compte Apple le possède, et le développeur ne reçoit ni vos données de paiement ni votre identité (seulement les chiffres de vente agrégés qu’Apple fournit à tous les développeurs).

Pour le bureau à distance, Nexo Remote ouvre **Partage d’écran** de macOS ou le client RDP que vous avez installé, qui ont leurs propres politiques.

## Réseau local

macOS peut demander l’autorisation pour que Nexo Remote accède au réseau local. Cet accès sert uniquement à se connecter aux serveurs de votre réseau (NAS, autres ordinateurs) que vous configurez.

## Enfants

Nexo Remote ne s’adresse pas aux enfants et ne collecte de données sur personne.

## Modifications

Si cette politique change, elle sera publiée ici avec une nouvelle date de mise à jour.

## Contact

Pour toute question sur la confidentialité : **soporte@juanluisacebal.com**.
