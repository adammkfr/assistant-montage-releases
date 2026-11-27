# Assistant Montage — guide du bêta-testeur (version 0.1.0-beta)

Merci de tester Assistant Montage ! Il prépare vos projets de montage : il importe les cartes mémoire, range les rushs, crée les proxies, synchronise le son et prépare le projet Premiere Pro.
Tout reste sur votre ordinateur. Assistant Montage n'envoie aucune donnée, sauf la lecture de l'agenda que vous choisissez de connecter. Il vérifie aussi de temps en temps s'il existe une nouvelle version.

## 1. Avant de commencer
- Windows 10 (version 2004 ou plus récente) ou Windows 11, 64 bits.
- Adobe Premiere Pro, à jour, installé avec Creative Cloud. Le panneau Premiere en a besoin.
- Environ 500 Mo libres pour le programme, plus la place de vos projets.
- **Travaillez sur des copies de test**, pas sur un projet client en cours. C'est une bêta.

## 2. Installer
1. Téléchargez `AssistantMontage-win-Setup.exe` depuis https://github.com/adammkfr/assistant-montage-releases (lien « Télécharger »).
2. Double-cliquez dessus. Windows peut afficher **« Windows a protégé votre ordinateur »**, parce que la bêta n'est pas encore signée.
   - Cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.
   - Si Windows bloque l'installation sans proposer ce choix, c'est que le **Contrôle intelligent des applications** est actif. Ne le désactivez pas : prévenez-nous, nous chercherons une solution avec vous.
3. L'installation ne demande pas de droits d'administrateur. Elle crée un raccourci **Assistant Montage** sur le Bureau et dans le menu Démarrer, puis ouvre l'application.

## 3. Premier lancement : trois réglages
Le guide de démarrage s'ouvre tout seul :
1. **Où ranger les projets** : par défaut `Vidéos\Assistant Montage`. Choisissez plutôt votre disque de travail si vous en avez un.
2. **Modèles de projet** : gardez les modèles fournis (recommandé), ou importez votre propre arborescence.
3. **Connexion à Premiere Pro** : cliquez sur **Installer le panneau**. L'installeur officiel d'Adobe s'en charge.
   - Redémarrez ensuite Premiere Pro.
   - Ouvrez **Fenêtre › Extensions UXP › Assistant Montage** et laissez le panneau ancré.
   - Cliquez sur **Vérifier la connexion**.

Vous pouvez aussi connecter un agenda (Google, Outlook, Apple ou Notion) dans **Réglages › Fichiers et agendas**, pour que les projets du jour soient reconnus.

## 4. Ce qu'on vous demande de tester
- Importer une carte mémoire, ou des fichiers glissés dans la fenêtre, dans un nouveau projet.
- La création du dossier du projet et du projet Premiere, avec ses chutiers et ses séquences de dérushage.
- Les proxies et la synchronisation du son, si vous filmez avec un enregistreur séparé.
- Ajouter des rushs à un projet existant, puis déplacer un projet.

Notez à chaque fois ce que vous avez fait, ce qui s'est passé et ce que vous attendiez.

## 5. Mises à jour
Quand une nouvelle version existe, une carte **« Assistant Montage x.y est disponible »** apparaît en bas à droite.
- Cliquez sur **Installer et redémarrer**.
- Vos projets, modèles et réglages sont conservés.
- La mise à jour attend la fin d'une copie ou de la création de proxies.

## 6. Signaler un problème
Ouvrez un ticket dans « Issues » sur https://github.com/adammkfr/assistant-montage-releases, avec :
- une description et, si possible, une capture d'écran ;
- le numéro de version (Réglages) ;
- les journaux : tapez `%LOCALAPPDATA%\Assistant Montage` dans la barre d'adresse de l'Explorateur, puis joignez `classeur.log` et `service.log`.

Ces journaux contiennent les noms de vos dossiers de projet : relisez-les avant de les envoyer.

## 7. Désinstaller
Ouvrez **Paramètres › Applications › Applications installées › Assistant Montage › Désinstaller**. Le panneau se retire dans Creative Cloud › Plug-ins.
Vos données (`%LOCALAPPDATA%\Assistant Montage`) et vos projets ne sont **pas** supprimés : effacez-les vous-même si vous le souhaitez.
