# Installer Assistant Montage sur Mac (bêta)

> [!WARNING]
> **Version Mac expérimentale.** Le moteur (import, copie vérifiée, proxies, synchronisation, rangement) a été testé sur macOS ;
> **l'intégration avec Premiere Pro sur Mac reste à valider**. Merci de signaler tout problème dans les Issues.

## 1. Télécharger la bonne version

| Votre Mac | Lien (toujours la dernière version) |
|---|---|
| **Apple Silicon** (M1, M2, M3, M4…) | https://github.com/adammkfr/assistant-montage-releases/releases/latest/download/AssistantMontage-osx-arm64-Setup.pkg |
| **Intel** | https://github.com/adammkfr/assistant-montage-releases/releases/latest/download/AssistantMontage-osx-x64-Setup.pkg |

Pour savoir lequel vous avez : menu  › **À propos de ce Mac**. La ligne « Puce » (Apple M…) indique Apple Silicon ;
« Processeur » (Intel…) indique Intel. macOS 12 Monterey ou plus récent est nécessaire.

Rien d'autre à installer : Node.js, FFmpeg et FFprobe sont fournis avec l'application.

## 2. Ouvrir l'installateur (Gatekeeper)

La bêta n'est pas signée par un compte développeur Apple (payant). macOS la bloque donc au premier lancement,
**sans que rien ne soit désactivé** :

1. Double-cliquez sur le fichier `.pkg` téléchargé. macOS affiche « … n'a pas été ouvert » : cliquez sur **Terminé**
   (pas sur « Placer dans la corbeille »).
2. Ouvrez **Réglages Système › Confidentialité et sécurité**. En bas, à côté du message sur l'installateur,
   cliquez sur **Ouvrir quand même**, puis confirmez avec votre mot de passe ou Touch ID.
3. L'installateur s'ouvre : suivez-le. Assistant Montage est placé dans **Applications**.

Si macOS affiche le même message au premier lancement de l'application, refaites l'étape 2 pour « Assistant Montage ».
Ne désactivez jamais Gatekeeper (commande `spctl --master-disable`) : ce n'est pas nécessaire.

## 3. Autorisations demandées par macOS

macOS demande votre accord la première fois qu'Assistant Montage en a besoin. Répondez **Autoriser** :

| Message | Quand | Pourquoi |
|---|---|---|
| « …souhaite accéder aux fichiers d'un volume amovible » | première carte SD ou disque externe | lire et copier les rushs |
| « …souhaite accéder aux fichiers de votre dossier Téléchargements » (ou Bureau, Documents) | ouverture de ce dossier dans « Fichiers locaux » | afficher et importer ces médias |

Assistant Montage ne demande **jamais** l'accès complet au disque, l'« Accessibilité » ni le contrôle d'autres
applications. Vos réponses se changent dans **Réglages Système › Confidentialité et sécurité › Fichiers et dossiers**.
Pendant la bêta, macOS peut reposer ces questions après une mise à jour (l'application n'a pas de signature Apple
permanente) : répondez de nouveau **Autoriser**.

## 4. Premiere Pro

Le panneau « Assistant Montage » s'installe depuis l'application (Paramètres › Premiere Pro), avec l'outil officiel
d'Adobe : l'application **Creative Cloud** doit être ouverte. Dans Premiere : **Fenêtre › Extensions UXP › Assistant Montage**.

Sur Mac, Assistant Montage ne peut pas savoir quels projets sont ouverts dans Premiere sans l'autorisation
« Accessibilité », qu'il ne demande pas. Par sécurité, **fermez Premiere Pro** avant de déplacer un projet, de l'envoyer
à la Corbeille ou d'annuler un import : sinon l'opération est refusée et rien n'est modifié.

## 5. Mises à jour

Comme sur Windows : quand une nouvelle version est publiée, Assistant Montage la propose dans l'application. Elle est
vérifiée (signature de l'éditeur, taille, SHA-256) avant d'être installée, et seulement quand vous le demandez.
Vos données restent dans `~/Library/Application Support/Assistant Montage` et ne sont pas touchées par une mise à jour.

## 6. Désinstaller

Quittez Assistant Montage, puis glissez **Applications › Assistant Montage** dans la Corbeille. Vos réglages et votre
base restent dans `~/Library/Application Support/Assistant Montage` (à supprimer vous-même si vous le souhaitez) ;
vos projets et vos rushs ne sont jamais touchés.

## 7. Un problème ?

Le journal de démarrage est dans `~/Library/Application Support/Assistant Montage/ouverture.log`. Envoyez-le avec la
version de macOS et le type de Mac (Apple Silicon / Intel).
