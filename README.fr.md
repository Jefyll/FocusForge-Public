# Français · [English](README.md)

<h1 align="center">
  <p align="center">
    <picture>
      <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)"
        srcset="assets/brand/stackingforge-horizontal-dark.svg">
      <source media="(prefers-reduced-motion: reduce)"
        srcset="assets/brand/stackingforge-horizontal-light.svg">
      <source media="(prefers-color-scheme: dark)"
        srcset="assets/brand/StackingForge-Animation-dark.gif">
      <img
        src="assets/brand/StackingForge-Animation-light.gif"
        alt="StackingForge"
        width="600">
    </picture>
  </p>
</h1>

**Logiciel gratuit de focus stacking pour Windows.**

StackingForge est une application conçue pour combiner plusieurs photographies prises à différentes distances de mise au point afin de produire une image avec une profondeur de champ étendue.

Elle est destinée à la macrophotographie, à la photographie de produit et au paysage, ainsi qu'à toute autre situation où le focus stacking peut être utile.

---

## À propos du projet

StackingForge est à l'origine un projet personnel, développé pour répondre à mes propres besoins en matière de focus stacking photographique.

Au fil de son évolution, j'ai décidé de le partager gratuitement avec d'autres photographes susceptibles d'y trouver un intérêt.

Il s'agit d'un projet indépendant, développé par une seule personne durant son temps libre. Ce n'est ni un produit commercial ni un projet de développement logiciel professionnel.

Je partage StackingForge dans l'espoir que d'autres photographes apprécieront de l'utiliser et pourront éventuellement y trouver une utilité dans leur propre pratique.

Il n'y a aucune entreprise ni équipe de développement derrière ce projet. Le développement, la maintenance et l'assistance dépendent entièrement du temps dont je dispose et de mes possibilités personnelles.

Les remarques, suggestions et signalements de problèmes sont les bienvenus. Il faut toutefois comprendre que :

- Je ne peux pas garantir de répondre à toutes les questions ou demandes.
- Toutes les suggestions ou demandes de fonctionnalités ne pourront pas nécessairement être mises en œuvre.
- Tous les problèmes signalés ne pourront pas forcément être résolus.
- La compatibilité avec tous les appareils photo, objectifs, ordinateurs ou configurations matérielles ne peut pas être garantie.
- Il n'existe aucun calendrier de développement garanti ni engagement de publication de mises à jour.

Le projet évoluera en fonction du temps, des possibilités et des retours reçus.

## Fonctionnalités

StackingForge propose notamment les fonctionnalités suivantes :

### Focus stacking

Quatre méthodes de fusion sont disponibles, chacune reposant sur une approche différente :

- **Hybride** – associe la préservation des détails à un rendu plus homogène dans les zones peu texturées.
- **Carte de profondeur** – utilise les informations de mise au point pour déterminer la contribution de chaque image source.
- **Pyramide multi-échelle** – vise à préserver les détails fins et les textures.
- **Moyenne pondérée** – produit des transitions douces entre les images.

### Alignement et retouche des images

- Alignement automatique des images, avec correction des petits décalages, rotations, différences d'exposition et effets de respiration de l'objectif.
- Retouche à partir de n'importe quelle image source alignée.
- Sélection de l'image source la plus nette à l'aide d'un outil de sélection.
- Comparaison entre les méthodes de fusion et les images sources alignées.
- Annulation des opérations de retouche.

### Traitement

- Aperçu rapide à résolution réduite.
- Réutilisation de l'alignement entre plusieurs rendus.
- Traitement des piles volumineuses en flux, avec mise en cache automatique sur disque.

### Formats d'image pris en charge

- TIFF et PNG (8 et 16 bits).
- JPEG et WebP.
- Prise en charge des fichiers RAW via LibRaw, avec conversion en TIFF/PNG (16 bits) ou JPEG.

### Prise de vue et appareils photo

- Pilotage par USB des appareils photo Canon EOS.
- Prise en charge Nikon expérimentale.
- Planification du nombre de photographies nécessaires à une série, notamment en macro, photographie de produit et paysage.

### Autres fonctionnalités

- Interface en français et en anglais.
- Prise en charge des caractères accentués dans les chemins de fichiers.
- Préréglages au format JSON.
- Traitement en ligne de commande pour les opérations par lots.

Les fonctionnalités et la compatibilité avec les appareils photo peuvent varier selon la version et le matériel utilisé.

## Versions et téléchargements

Ce dépôt public permet de partager les différentes versions de StackingForge, qu'il s'agisse de versions stables ou de versions bêta.

Les versions stables sont destinées à une utilisation courante. Les versions bêta permettent de tester des évolutions, de nouvelles fonctionnalités ou des corrections avant leur éventuelle intégration dans une version stable.

Les versions bêta peuvent contenir des bugs, des fonctionnalités incomplètes ou des comportements inattendus.

Les téléchargements sont disponibles dans [GitHub Releases](../../releases).

## [Guide d'installation](./INSTALLATION.fr.md) 

Veuillez consulter les notes de version avant d'installer une nouvelle version afin de prendre connaissance des évolutions, corrections et éventuelles limitations.

## Retours et discussions

Les retours des utilisateurs sont utiles pour faire évoluer StackingForge.

Qu'il s'agisse de signaler un problème, de suggérer une amélioration, de proposer une fonctionnalité ou simplement de partager une expérience d'utilisation, les contributions sont les bienvenues.

Vous pouvez utiliser :

- [GitHub Issues](../../issues) pour signaler des bugs ou des problèmes techniques.
- [GitHub Discussions](../../discussions) pour échanger, partager vos expériences ou proposer des améliorations.

L'objectif est avant tout d'améliorer progressivement le logiciel, de corriger les problèmes identifiés et, dans la mesure du possible, d'apporter de nouvelles fonctionnalités.

Lors du signalement d'un problème, les informations suivantes peuvent être utiles :

- Version de StackingForge.
- Version de Windows.
- Appareil photo et objectif, si pertinent.
- Nombre et format des images sources.
- Étapes permettant de reproduire le problème.
- Résultat attendu et résultat obtenu.
- Captures d'écran ou messages d'erreur, si disponibles.

Évitez de publier des photographies privées ou des fichiers RAW, sauf s'ils sont réellement nécessaires et que vous acceptez de les partager.

Les retours et l'assistance sont traités à titre bénévole. Une réponse, une correction ou la mise en œuvre d'une suggestion ne peuvent pas être garanties.

## Langues

L'application est disponible en français et en anglais.

## Dépôt du projet

Ce dépôt public est consacré à la distribution des versions stables et bêta de StackingForge, aux informations destinées aux utilisateurs et aux échanges avec la communauté.

Il ne contient pas le code source privé du développement.

---

**StackingForge – Un projet personnel partagé avec la communauté photographique.**

