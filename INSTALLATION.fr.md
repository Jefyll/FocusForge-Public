## Français · [English](INSTALLATION.md)

# Installation de StackingForge

Merci de votre intérêt pour StackingForge !

Ce guide explique comment télécharger, installer et démarrer StackingForge sous Windows, ainsi que les procédures à suivre lorsque les protections de sécurité de Windows empêchent son lancement.

## 1. Configuration requise

### Système d'exploitation
- Windows 10 ou Windows 11 (64 bits).

### Mémoire vive (RAM)
- **Minimum : 8 Go**
- **Recommandé : 16 Go ou plus**

Une quantité de mémoire supérieure est conseillée pour travailler avec des séries comportant de nombreuses photographies, notamment en haute résolution.

### Espace disque
- Espace suffisant pour l'application.
- Espace supplémentaire pour les photographies sources, les résultats et les fichiers temporaires générés pendant le traitement.

Un SSD est recommandé pour améliorer le confort de travail avec les séries volumineuses.

## 2. Télécharger StackingForge

Téléchargez la version souhaitée depuis la section officielle des publications GitHub :

[**Télécharger StackingForge – Releases**](https://github.com/Jefyll/StackingForge-Public/releases)

Privilégiez toujours les fichiers distribués dans les publications officielles du dépôt.

Si le téléchargement est proposé au format ZIP :

1. Téléchargez l'archive.
2. Faites un clic droit sur le fichier ZIP.
3. Sélectionnez **Extraire tout**.
4. Choisissez un dossier de destination.
5. Ouvrez le dossier extrait.

Ne lancez pas directement l'application depuis l'archive ZIP.

## 3. Premier lancement : Microsoft Defender SmartScreen

Lors du premier lancement, Windows peut afficher un avertissement intitulé :

**« Windows a protégé votre ordinateur »**

Ce message peut apparaître parce que StackingForge est une application distribuée indépendamment, qui ne dispose pas actuellement d'une signature numérique reconnue par Windows ou d'une réputation suffisante.

Si vous avez téléchargé l'application depuis le dépôt officiel, voici comment procéder.

### Procédure

1. Lancez le fichier exécutable de StackingForge.
2. Lorsque l'avertissement SmartScreen apparaît, cliquez sur **Informations complémentaires**.
3. Vérifiez le nom de l'application et les informations relatives à l'éditeur.
4. Si vous avez vérifié l'origine du fichier, cliquez sur **Exécuter quand même**.

Windows autorisera alors le lancement de l'application.

**Attention :** si le bouton « Exécuter quand même » n'est pas disponible, ne cherchez pas à contourner une éventuelle stratégie de sécurité imposée par votre organisation. Vérifiez également que le message provient bien de SmartScreen et non de Smart App Control.

## 4. Microsoft Defender Smart App Control (SAC)

Smart App Control est une protection supplémentaire disponible sur certaines installations de Windows 11.

Contrairement à SmartScreen, cette fonctionnalité peut empêcher complètement l'exécution d'une application considérée comme non fiable.

Dans ce cas, Windows peut bloquer StackingForge sans proposer de bouton permettant de poursuivre le lancement.

### Comment savoir si Smart App Control est activé ?

1. Ouvrez les **Paramètres Windows**.
2. Accédez à **Confidentialité et sécurité**.
3. Ouvrez **Sécurité Windows**.
4. Sélectionnez **Contrôle des applications et du navigateur**.
5. Consultez les paramètres de **Contrôle intelligent des applications (Smart App Control)**.

Vous pouvez rencontrer trois états :

- **Évaluation :** Windows évalue les applications sans appliquer le blocage de SAC.
- **Activé :** Smart App Control contrôle les applications et peut bloquer celles qu'il considère comme non fiables.
- **Désactivé :** Smart App Control n'applique plus cette protection.

### Comment lancer StackingForge si Smart App Control le bloque ?

Smart App Control ne propose pas de liste d'exceptions permettant d'autoriser individuellement une application.

Si cette protection bloque StackingForge, il n'existe donc pas de possibilité de forcer uniquement son exécution.

StackingForge étant un projet gratuit, développé et distribué indépendamment, sans certificat de signature numérique payant, ce type de blocage peut se produire sur certains ordinateurs Windows 11.

**La seule possibilité de lancer l'application dans cette situation consiste à désactiver Smart App Control.**

Pour cela :

1. Ouvrez les **Paramètres Windows**.
2. Accédez à **Confidentialité et sécurité**.
3. Ouvrez **Sécurité Windows**.
4. Sélectionnez **Contrôle des applications et du navigateur**.
5. Cliquez sur **Paramètres du contrôle intelligent des applications**.
6. Sélectionnez **Désactivé**.
7. Confirmez votre choix si Windows le demande.
8. Redémarrez votre ordinateur si nécessaire, puis essayez de lancer StackingForge.

**Important :**
- Désactiver Smart App Control réduit le niveau de protection de Windows contre les applications non fiables.
- Selon votre version de Windows, la réactivation de cette fonctionnalité peut nécessiter une réinitialisation ou une réinstallation de Windows.
- Nous ne recommandons pas de désactiver cette protection uniquement pour utiliser StackingForge. Cette décision vous appartient et doit être prise en connaissance de cause.

Si vous préférez conserver Smart App Control activé, vous ne pourrez malheureusement pas utiliser StackingForge tant que cette protection en bloque l'exécution.

## 5. Antivirus et autres protections

D'autres logiciels antivirus peuvent également signaler ou bloquer une application récemment publiée.

En cas d'alerte :

- Vérifiez que vous avez téléchargé StackingForge depuis le dépôt officiel.
- Vérifiez que le fichier correspond bien à la publication souhaitée.
- Consultez les détails de l'alerte dans votre logiciel de sécurité.
- Ne désactivez pas votre antivirus pour contourner une alerte.
- Ne restaurez pas un fichier mis en quarantaine sans avoir vérifié son origine et sa fiabilité.

## 6. Démarrer StackingForge

Une fois les éventuels avertissements de sécurité traités :

1. Ouvrez le dossier contenant StackingForge.
2. Lancez le fichier exécutable de l'application.
3. Attendez le chargement de l'interface.

Aucune installation supplémentaire n'est nécessaire si la version téléchargée est distribuée sous forme d'application autonome.

## 7. Signaler un problème

Si StackingForge ne démarre toujours pas ou si vous rencontrez un problème lors de l'installation, vous pouvez le signaler dans la section **Issues** du dépôt GitHub.

[**Signaler un problème – GitHub Issues**](https://github.com/Jefyll/StackingForge-Public/issues)

## 8. À propos de StackingForge

StackingForge est un projet développé initialement pour un usage personnel et partagé librement avec la communauté.

Il est proposé gratuitement, sans garantie de disponibilité, de compatibilité universelle ou de support.

Les améliorations, corrections et nouvelles fonctionnalités sont réalisées sur le temps libre du développeur, en fonction du temps et des possibilités disponibles.

Merci de votre intérêt et de votre contribution à l'amélioration de StackingForge !

