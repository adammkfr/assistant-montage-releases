# Assistant Montage

**Préparez vos projets de montage en quelques clics** : import des cartes mémoire, rangement des rushs, proxies, synchronisation du son et projet Adobe Premiere Pro prêt à monter (chutiers, séquences de dérushage).

> Version bêta, gratuite.

## ⬇️ Télécharger

| Système | Téléchargement (toujours la dernière version) | Taille |
|---|---|---|
| 🪟 **Windows** 10 (2004 ou plus récent) et 11, 64 bits | **[Assistant Montage pour Windows](https://github.com/adammkfr/assistant-montage-releases/releases/latest/download/AssistantMontage-win-Setup.exe)** | ~160 Mo |
| 🍎 **Mac Apple Silicon** (puce M1, M2, M3, M4…) — *expérimental* | **[Assistant Montage pour Mac Apple Silicon](https://github.com/adammkfr/assistant-montage-releases/releases/latest/download/AssistantMontage-osx-arm64-Setup.pkg)** | ~70 Mo |
| 🍎 **Mac Intel** — *expérimental* | **[Assistant Montage pour Mac Intel](https://github.com/adammkfr/assistant-montage-releases/releases/latest/download/AssistantMontage-osx-x64-Setup.pkg)** | ~75 Mo |

Quel Mac avez-vous ? Menu  › **À propos de ce Mac** : « Puce Apple M… » = Apple Silicon ; « Processeur Intel… » = Intel. macOS 12 Monterey ou plus récent.

Notes de chaque version : [Versions](https://github.com/adammkfr/assistant-montage-releases/releases).

> [!WARNING]
> **Versions Mac expérimentales.** Le moteur (import, copie vérifiée, proxies, synchronisation, rangement) a été testé sur macOS, mais
> **l'intégration avec Premiere Pro sur Mac reste à valider** (installation du panneau, création du projet, chutiers et séquences).
> Merci de signaler tout problème (voir plus bas). La version Windows est la version de référence.

## Installation sur Windows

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

Guide complet du bêta-testeur Windows : [GUIDE-BETA.md](GUIDE-BETA.md).

## Installation sur Mac (expérimental)

1. Ouvrez le fichier `.pkg` téléchargé. macOS affiche « … n'a pas été ouvert » : cliquez sur **Terminé** (pas sur « Placer dans la corbeille »).
2. **Gatekeeper** : la bêta n'est pas signée par un compte développeur Apple. Ouvrez **Réglages Système › Confidentialité et sécurité** et, tout en bas, cliquez sur **Ouvrir quand même**, puis confirmez avec votre mot de passe ou Touch ID.
   - C'est le fonctionnement normal de macOS pour une application non notarisée : **ne désactivez jamais Gatekeeper**, ce n'est pas nécessaire.
   - Si le même message apparaît au premier lancement de l'application, refaites cette étape pour « Assistant Montage ».
3. Suivez l'installateur : Assistant Montage est placé dans **Applications**. Node.js, FFmpeg et FFprobe sont inclus : rien d'autre à installer.
4. macOS vous demandera d'**autoriser** l'accès aux volumes amovibles (cartes SD, disques externes) et, si vous les ouvrez dans l'application, aux dossiers Téléchargements, Bureau ou Documents. Pendant la bêta, il peut reposer ces questions après une mise à jour.
5. Premiere Pro : panneau à installer depuis l'application (**Paramètres › Premiere Pro**, Creative Cloud ouvert). **Fermez Premiere Pro** avant de déplacer un projet, de l'envoyer à la Corbeille ou d'annuler un import : sur Mac, l'application refuse ces opérations tant que Premiere est ouvert, par sécurité.

Guide complet Mac : [GUIDE-MAC.md](GUIDE-MAC.md).

## Mises à jour

Quand une nouvelle version est publiée ici, l'application la propose : **Installer et redémarrer**.
- Chaque système reçoit **sa propre** mise à jour (Windows, Mac Apple Silicon, Mac Intel), chacune avec son flux.
- Chaque mise à jour est **signée** : l'application refuse toute version dont la signature Ed25519 ne correspond pas à celle de l'éditeur.
- Le fichier téléchargé est contrôlé avec son empreinte SHA-256.
- Vos projets, modèles et réglages sont conservés.

## Confidentialité

- Tout reste sur votre ordinateur : pas de compte, pas de statistiques, pas de télémétrie.
- Les seules connexions sont la vérification des mises à jour sur cette page et la lecture de l'agenda que vous choisissez de connecter (Google, Outlook, Apple, Notion).

## Désinstaller

- **Windows** : **Paramètres › Applications › Assistant Montage › Désinstaller**. Vos projets et vos données (`%LOCALAPPDATA%\Assistant Montage`) ne sont pas supprimés.
- **Mac** : quittez Assistant Montage, puis glissez **Applications › Assistant Montage** dans la Corbeille. Vos projets et vos données (`~/Library/Application Support/Assistant Montage`) ne sont pas supprimés.

## Licences

- Assistant Montage est un logiciel gratuit en version bêta, dont le code n'est pas public.
- Il inclut **Node.js** (licence MIT) et **FFmpeg** (licence LGPL v3 ; sur Mac, compilé depuis le code source sans composant GPL). Les textes de licence et l'origine exacte de chaque composant sont installés avec le programme (`LICENCES-TIERS.txt`, dossier `runtime`).
- Adobe, Premiere Pro et Creative Cloud sont des marques d'Adobe. Apple, Mac et macOS sont des marques d'Apple. Assistant Montage n'est affilié ni à Adobe ni à Apple.

## Signaler un problème

Ouvrez un ticket dans [Issues](https://github.com/adammkfr/assistant-montage-releases/issues). Indiquez le système (Windows, Mac Apple Silicon ou Intel), la version, ce que vous avez fait et ce qui s'est passé.
- Joignez si possible les journaux, **après les avoir relus** (ils contiennent les noms de vos dossiers de projet) :
  - Windows : `classeur.log` et `service.log`, dans `%LOCALAPPDATA%\Assistant Montage` ;
  - Mac : `ouverture.log` et `service.log`, dans `~/Library/Application Support/Assistant Montage`.
