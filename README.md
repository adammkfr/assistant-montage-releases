# Assistant Montage

**Préparez vos projets de montage en quelques clics** : import des cartes mémoire, rangement des rushs, proxies, synchronisation du son et projet Adobe Premiere Pro prêt à monter (chutiers, séquences de dérushage, séquence de synchronisation).

> Version bêta, gratuite. Pour Windows 10 (version 2004 ou plus récente) et Windows 11, 64 bits.

## ⬇️ Télécharger

**[Télécharger Assistant Montage pour Windows](https://github.com/adammkfr/assistant-montage-releases/releases/latest/download/AssistantMontage-win-Setup.exe)**, la dernière version, environ 160 Mo.

Ce lien donne toujours la version la plus récente. Notes de chaque version : [Versions](https://github.com/adammkfr/assistant-montage-releases/releases).

## Installation

1. Ouvrez le fichier téléchargé `AssistantMontage-win-Setup.exe`.
2. **Avertissement Windows** : la bêta n'a pas encore de signature de code payante. Windows SmartScreen peut donc afficher « Windows a protégé votre ordinateur ».
   - Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.
   - L'avertissement vient de ce que le programme est récent et non signé, pas d'un virus détecté.
   - Si Windows bloque l'installation **sans** proposer « Exécuter quand même », le *Contrôle intelligent des applications* est actif. Ne le désactivez pas : écrivez-nous (voir plus bas).
3. L'installation se fait pour votre compte, **sans droits d'administrateur**. Elle crée un raccourci sur le Bureau et dans le menu Démarrer, puis ouvre l'application.
4. Le guide de démarrage vous demande trois choses :
   - où ranger les projets ;
   - les modèles de projet à utiliser ;
   - la connexion à Premiere Pro (bouton **Installer le panneau**, avec l'application **Creative Cloud ouverte**).

   Ensuite, dans Premiere : **Fenêtre › Extensions UXP › Assistant Montage**.

Guide complet du bêta-testeur : [GUIDE-BETA.md](GUIDE-BETA.md).

## Mises à jour

Quand une nouvelle version est publiée ici, l'application la propose en bas à droite : **Installer et redémarrer**.
- Chaque mise à jour est **signée** : l'application refuse toute version dont la signature Ed25519 ne correspond pas à celle de l'éditeur.
- Le fichier téléchargé est contrôlé avec son empreinte SHA-256.
- Vos projets, modèles et réglages sont conservés.

## Confidentialité

- Tout reste sur votre ordinateur : pas de compte, pas de statistiques, pas de télémétrie.
- Les seules connexions sont la vérification des mises à jour sur cette page et la lecture de l'agenda que vous choisissez de connecter (Google, Outlook, Apple, Notion).

## Désinstaller

Ouvrez **Paramètres Windows › Applications › Assistant Montage › Désinstaller**. Vos projets et vos données (`%LOCALAPPDATA%\Assistant Montage`) ne sont pas supprimés.

## Licences

- Assistant Montage est un logiciel gratuit en version bêta, dont le code n'est pas public.
- Il inclut **Node.js** (licence MIT) et **FFmpeg** (licence LGPL v3, sans modification). Les textes de licence et l'origine exacte de chaque composant sont installés avec le programme (`LICENCES-TIERS.txt`, dossier `runtime`).
- Adobe, Premiere Pro et Creative Cloud sont des marques d'Adobe. Assistant Montage n'est pas affilié à Adobe.

## Signaler un problème

Ouvrez un ticket dans [Issues](https://github.com/adammkfr/assistant-montage-releases/issues). Indiquez la version, ce que vous avez fait et ce qui s'est passé.
- Joignez si possible `classeur.log` et `service.log`, à prendre dans `%LOCALAPPDATA%\Assistant Montage`.
- **Relisez-les avant** : ils contiennent les noms de vos dossiers de projet.
