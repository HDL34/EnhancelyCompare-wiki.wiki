
<h1 align="center"><b>EnhancelyCompare</b></h1>

Le EnhancelyCompare est un outil web léger et intuitif conçu pour comparer deux images côte à côte via des liens directs. Développé avec l'aide de Google Gemini et Claude Sonnet 4.6 et dernièrement Sonnet 5 pour l'ajout du panneau d'ajustement multi-ratio. Cet outil permet une analyse visuelle précise grâce à ses fonctions de zoom. Il est doté de thèmes personnalisables (clair/sombre) ainsi que son mode permettant d'alterner entre les champs liens et le mode parcourir pour uploader directement depuis l'interface.

<img src="https://github.com/user-attachments/assets/79fe6c7c-5469-4997-a4e2-83e34f91464d" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/0375b7ea-1cca-4f99-87ed-1438db07d7b0" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/cd54ce45-8bf3-4169-9958-cfd5cca7358e" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/95ab2b7c-4fbd-445d-9bf1-8ea6041ba672" alt="image" style="max-width: 100%; height: auto;">

# ✨ **Fonctionnalités**

### **Comparaison multimode :**

Affichez deux images simultanément pour détecter les moindres différences.

### **Zoom interactif et réinitialisation :**

Explorez les détails grâce à la fonction de zoom intégrée. Un bouton « Réinitialiser » apparaît automatiquement pour revenir à l'affichage initial.

<img src="https://github.com/user-attachments/assets/5ad49620-738d-4128-bb18-a9c5a1b3eed8" alt="image" style="max-width: 100%; height: auto;">

### **Multi-ratio:**

Ce mode permet de comparer des images ayant des ratios différents. Utile par exemple pour comparer l'image finale qui serai une version étendue avec plus de matière comme par exemple avec de l'IA. Ou une photo également étendu pour avoir un cadre différent. 
<br>
Pour se faire, j'ai créé un panneau avec 4 sliders pour ajuster avec précision l'image de gauche par rapport à la droite.

<img src="https://github.com/user-attachments/assets/77363360-3b6f-4cfe-a087-68ac1c26fbda" alt="image" style="max-width: 100%; height: auto;">

Vous pouvez régler les valeurs soit depuis windowed

<img src="https://github.com/user-attachments/assets/d2c51c91-de2b-4e61-b8b2-af4559ec758b" alt="image" style="max-width: 100%; height: auto;">

Soit depuis le plein écran

<img src="https://github.com/user-attachments/assets/1ab045de-daab-4174-8935-814299f561f0" alt="image" style="max-width: 100%; height: auto;">

En fonction de l'image, les valeurs se mettront à jour entre le plein écran et le windowed. Logique car en plein écran on est sur du 16/9 et en windowed, c'est suivant le ratio final de l'image de droite.

Tous les sliders (saut l'opacité qui va de 0 à 100%) vont de -100 à 100. Vous avez également les flèches pour être plus précis. 
Vous pouvez réinitialiser tous les sliders à leurs valeurs par défaut via le gros bouton "Réinitialiser toutes les valeurs" ou faire un par un via les icônes à côté de chaque slider.

Fonctionne également sur smartphone et tablette avec compatibilité pour la rotation de l'écran (plein écran compris).

### **Historique:**

Rechercher et modifier vos comparaison grâce à l'historique depuis la barre latérale.

<img src="https://github.com/user-attachments/assets/4043b06d-4422-4bda-a724-3fd6cf699ee6" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/9bfc13b4-edda-481a-a744-42a95d0958f2" alt="image" style="max-width: 100%; height: auto;">

<br>

Vous pouvez supprimer ou épingler individuellement chaque comparaison. Ou tout supprimer via le bouton rouge "Tout supprimer". Tout la liste sera supprimé. Vous pouvez également importer et exporter toute la liste de l'historique au format json.

<img src="https://github.com/user-attachments/assets/5283848a-6c2e-4e01-8090-2eb7980a882b" alt="image" style="max-width: 100%; height: auto;">

<br>

Si vous importer l'historique alors que vous avez des entrées identiques au fichier json, une fenêtre contextuelle va s'afficher pour vous demander si vous voulez "remplacer", "Ajouter une copie" ou tout simplement "Annuler".

<img src="https://github.com/user-attachments/assets/c616f2c2-f253-4bea-b2c7-bf04947bc8f8" alt="image" style="max-width: 100%; height: auto;">

<br>

Si vous voulez exporter ou supprimer une partie de l'historique en 1 ou 2 clics, vous pouvez faire un appui long (+/- 2 secondes) sur une des entrées et elles passeront toutes en mode sélections.

<img src="https://github.com/user-attachments/assets/f44066e3-0506-468a-8624-06b61d44861b" alt="image" style="max-width: 100%; height: auto;">

Vous pouvez ensuite sélectionner une ou plusieurs entrées que vous souhaitez exporter ou supprimer. Exemple:

<img src="https://github.com/user-attachments/assets/4de6d94a-b2da-44cd-817c-c1cf438fc4aa" alt="image" style="max-width: 100%; height: auto;">

Bien sûr, vous avez le bouton "Tout sélectionner" pour sélectionner toutes les entrées. Idéal si vous voulez soustraire quelques entrées (ex: 2 ou 3) parmi un grand nombre d'entrées de l'historique.

<img src="https://github.com/user-attachments/assets/61aebe07-c4b7-4767-8cc1-281f56a4e688" alt="image" style="max-width: 100%; height: auto;">

Et le 3ème bouton permet simplement d'annuler en quittant le mode sélection.

<img src="https://github.com/user-attachments/assets/3393bbd3-214b-4213-af63-3c735ae6235a" alt="image" style="max-width: 100%; height: auto;">

### **Inversion des liens:**

Si vous vous êtes trompé en inversant les liens ou les images, pas de panique ! Pas besoin de tout refaire. Un bouton d’inversion est là pour corriger les liens ou les images inversés et met automatiquement à jour le viewport après avoir été cliqué.

<img src="https://github.com/user-attachments/assets/0c520466-f5d2-4ee7-b34e-82dcdf01ba89" alt="image" style="max-width: 100%; height: auto;">

<br>

La comparaison d'image est à nouveau dans le bon sens.

<img src="https://github.com/user-attachments/assets/ec6e4f3e-0be3-4a4a-9a3a-2b0b79af59de" alt="image" style="max-width: 100%; height: auto;">

<br>

### **Compatibilité étendue :**

Fonctionne avec les liens Google Drive, mais aussi avec tout service d'hébergement d'images externe. Fonctionne parfaitement sur les appareils tactiles tels que les smartphones et les tablettes.

### **Interface personnalisable :**

* Basculez entre le mode sombre et le mode clair selon vos préférences.
* Contrôle intelligent du thème en fonction du thème par défaut du navigateur.

### **Multilingue :**

* Prise en charge intégrée pour changer la langue de l'interface en un clic. Cinq langue disponible.
    - Français
    - Anglais
    - Allemand
    - Italien
    - Espagnol
* Contrôle intelligent de la langue par défaut en fonction de la langue choisi du navigateur. Si la langue par défaut du navigateur n'est pas dispo dans mon comparateur, celui-ci basculera par défaut sur l'anglais.

</a>
</p>

### **Autre élémént graphique :**

* Ajout d'un compteur de visite en bas de la page à droite des crédits (attention: si des bloqueurs de pub sont activé, il ne sera pas visible)
* ajout du lien GitHub vers la doc du comparateur d'image à gauche des crédits.

# 🚀 **Comment l'utiliser ?**

### **Récupérer vos liens si mode "Coller des liens URL" est activé:**

Copiez l'URL de vos images (Google Drive, Imgur ou autre).

### **Configurer l'affichage :**

Collez les liens dans les champs correspondants et ajoutez un titre à chaque image.

### **Utilsé les boutons "Parcourir" si mode "Uploader via ImgBB" est activé:**

Naviguer vers le dossier de vos images à importer.

### **Générer :**

Cliquez sur le bouton « Générer l'affichage » pour afficher la comparaison.

### **Analyser :**

Utilisez la souris pour zoomer sur des zones spécifiques si nécessaire.

<img src="https://github.com/user-attachments/assets/e89c5f4e-e6e0-40ec-b178-ce627195d0a9" alt="image" style="max-width: 100%; height: auto;">

### **Copie du lien :**

Ensuite cliquez sur "Copier le lien GitHub" pour générer un lien de partage. 

## 📺 Tutoriel : Comment utiliser l'outil de comparaison

Apprenez à intégrer vos images et à générer un affichage comparatif en quelques clics. Cette vidéo vous montre comment récupérer des **liens directs** depuis différents services d'hébergement d'images compatibles.

![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)

<p align="center">

<a href="https://www.youtube.com/watch?v=KWQblJgHV18">

<img src="https://img.youtube.com/vi/KWQblJgHV18/maxresdefault.jpg" alt="Tutoriel Comparateur d'images" width="100%">

</a>
</p>

### 🛠️ Points clés abordés :
* **Hébergement d'images :** Utilisation de Zupimages, Freeimage.host, ImgBB, PostImage et Imgur.
* **Extraction de liens directs :** Comment récupérer l'URL se terminant par `.jpg`, `.png` ou `.webp` (indispensable pour l'affichage).
* **Personnalisation :** Modification des titres (FR, EN, IT, ES, DE) et gestion du mode plein écran.
* **Partage :** Génération d’un lien unique via GitHub pour partager votre comparaison. J'ai ajouté l'API de TinyURL pour réduire le lien de partage. Donc une nouvelle fenêtre va s'afficher mais vous pouvez cliquer sur la zone de preview pour accéder directement à la comparaison d'images.
* **Résolution :** Prise en charge des images haute résolution. Veuillez noter que le chargement des images peut prendre un peu plus de temps avant leur affichage.

## 🚀 Prochaines étapes (Roadmap)


<br>
<hr size="10">
<br>

## 📜 Liste des mises à jour de EnhancelyCompare: 

22/03/2026:

* Création du comparateur d'image
* Renommage de index en index.html
* Mise à jour du titre et optimisation des liens de comparaison d'images
* Mise à jour du titre et optimisation du rendu des images
* Mise à jour du titre et correction des problèmes d'affichage des images
* Refonte de la structure et du style HTML pour le comparateur d'images
* Mise à jour du HTML pour le thème et les fonctionnalités de l'Édition Sombre
* Passage à la version 17 avec prise en charge du thème clair
* Mise à jour du titre dans index.html
* Ajout du lien favicon à index.html
* Mise à jour du lien favicon dans index.html
* Mise à jour du lien favicon avec le paramètre de requête de version
* Mise à jour de index.html
* Révision des crédits et des traductions du pied de page
* Amélioration de la visibilité et du centrage des masques et poignées
* Refonte du CSS pour les éléments before-mask et handle
* Amélioration de la visibilité et du centrage des poignées

23/03/2026:

* Refactoriser la logique de calcul et de mise à jour de la taille de la fenêtre d'affichage
* Ajout d'un bouton de réinitialisation et amélioration de la fonction zoom
* Ajouter des commandes flottantes et améliorer la gestion de la mise en page
* Refactoriser la structure HTML et améliorer le style
* Corriger la traduction italienne et optimiser le texte de l'URL
* Supprimer la prise en charge des langues italienne et espagnole
* Ajouter des options de langue italienne et espagnole
* Refactoriser les styles pour une meilleure mise en page et une meilleure réactivité
* Amélioration de l'interaction tactile et des performances dans index.html
* Optimiser la structure et le style HTML du comparateur d'images
* Mise à jour index.html
* Mise à jour index.html
* Mise à jour index.html
* Mise à jour index.html
* Mise à jour index.html

24/03/2026:

* 27 correctifs d'améliorations.

25/03/2026:

* 5 correctifs d'améliorations.

26/03/2026:

* 7 correctifs d'améliorations.

27/03/2026:

* 4 correctifs d'améliorations.

28/03/2026:

* 20 correctifs d'améliorations.

29/03/2026:

* 9 correctifs d'améliorations.

30/03/2026:

* 7 correctifs d'améliorations.

31/03/2026:

* 13 correctifs d'améliorations.

03/04/2026:

* 4 correctifs d'améliorations.

05/04/2026:

* 8 correctifs d'améliorations.

08/04/2026:

* 16 correctifs d'améliorations.

09/04/2026:

* 2 correctifs d'améliorations.

10/04/2026:

* 1 correctifs d'améliorations.

12/04/2026:

* 4 correctifs d'améliorations.

24/04/2026:

* Mettre à jour le lien Freeimage pour qu'il pointe vers la page de téléchargement

25/04/2026: 

* Changez de service d'upload : Freeimage.host vers ImgBB.
* Améliorer la structure et le style HTML

26/04/2026: 

* Changement de place du bouton menu déroulant des langues anciennement en bas à gauche pour le mettre en haut à droite à côté du bouton des thèmes.
* Ajustement du menue déroulant pour basculer entre le mode coller les liens dans les champs textes et le mode uploader via ImgBB. 
Maintenant, en ouvrant l'interface, on a d'abord le mode "Uploader via ImgBB" par défaut. Les boutons des hébergeurs sont cachés dans ce mode là.

28/04/2026:

* Mise à jour du viewport pour minimiser le décalage entre le mode normal et le mode plein écran.
* Amélioration du style et des fonctionnalités du bouton de téléchargement
    - Ajout de styles de survol pour les boutons de téléchargement et amélioration de la fonctionnalité de téléchargement avec prise en charge du glisser-déposer.
    - Ajouter une barre de progression de téléchargement et des conteneurs de boutons.
    - Mettre à jour le style de la barre de progression et des boutons pendant le chargement

29/04/2026:

* Amélioration de la logique de rendu et de transformation des images
    - Refactoriser la fonction de rendu pour une meilleure gestion et transformation des images.
* Amélioration de la logique de redimensionnement de la fenêtre et des commentaires
    - Remanier les commentaires et améliorer la logique de recalibrage du zoom.

30/04/2026:

* Mettre à jour le style de la barre de progression et des boutons pendant le chargement.
    - Ajout d'un pourcentage de progression.
* Mettre à jour le comportement de la barre de progression pendant le chargement.
    - Mise à jour mineur. Récupération de la barre de nettoyage validant le chargement.
* Mise à jour des messages d'alerte de copie dans plusieurs langues.
* Amélioration des effets de survol et d'activation des boutons
    - Ajout d'effets de survol et d'activation pour les boutons afin d'améliorer la cohérence de l'interface utilisateur.
* Ajout de la détection de la langue et de la traduction initiale.
    - Permet d'avoir la bonne langue par défaut en fonction de la langue du navigateur.

01/05/2026:

* Refactorisation de la détection de la langue et de l'initialisation du thème
    - Ajout de l'automatisation du changement entre le thème sombre et clair en fonction du thème par défaut du navigateur. 
    - Ajout d'un écouteur des changements de thème du système en temps réel.

02/05/2026:

* Ajout de fonctionnalités de prévisualisation automatique et de validation des fichiers pour les téléchargements d'images, y compris des éléments d'interface utilisateur pour l'affichage des fichiers sélectionnés et des barres de progression.
    - Mettre en place un système de prévisualisation automatique et de validation des fichiers téléchargés.
* Remplacez l'ancien compteur par celui de hitwebcounter
    - L'ancien compteur de freecounterstat.com semble mort.

03/05/2026:

* Mise à jour à jour les balises méta title et viewport dans index.html.
    - Automatisation de la génération du viewport. 
    - Automatisation en temps réel de l'actualisation du titre lors du remplissage de chaque champ titre.
    - Changement du titre du programme "Simple comparateur d'image" par "Bienvenue sur EnhancelyCompare"
    - Changement de "Copier le lien GitHub" par "Copier le lien de partage <img src="https://img.icons8.com/material-outlined/24/FFFFFF/share.png" width="16" height="16" style="vertical-align: middle; position: relative; top: -1px; margin-left: 2px;">"
    - Mise à jour le titre de la balise title avec le nom « EnhancelyCompare » pour l'aperçu dans l'ongelt du navigateur.
* Ajout d'une page d'en-tête et du style du thème
    - Refonte du style de l'en-tête et des commandes, mise à jour des couleurs du thème.
    - Mise à jour du style du bouton d'accueil et ajout de la mise en page de l'en-tête.
* Réajustement de position du bouton d'effacement de fichier.

04/05/2026:

* Barre d'en-tête fixée et rendre le nom sélectionnable.
    - Correction de la barre d'en-tête flottante pour la rendre fixe
* Empêcher la sélection de texte dans la zone d'affichage du slider.
    - La propriété user-select a été modifiée pour empêcher la sélection de texte et webkit-user-select a été ajouté pour assurer la compatibilité.
* Mettre à jour le lien du pied de page vers le wiki GitHub.
* suppression du retour automatique de la barre de slide du viewport lorsqu'on le lâche et ajoutdu recentrage de la barre à chaque rafraichissement du viewport.
* Ajouter des styles adaptatifs pour les petits écrans
* Améliorer les styles d'en-tête pour l'alignement et le remplissage.
    - Ajout de styles à l'en-tête pour un meilleur alignement et un remplissage plus précis.

05/05/2026:

* Remplacer le bouton d'accueil par un nom de marque cliquable.
* Ajuster les styles et la requête média pour le titre principal.
    - Ajustement de la hauteur du titre principale en mode portrait pour les smartphones.

06/05/2026:

* Refactorisation de la logique de changement de langue et nettoyage du CSS
    - Mise à jour du lien wiki en fonction de la langue sélectionnée dans la fonction changeLang et suppression des déclarations !important inutiles.
* Refactoriser les styles d'en-tête pour les petits écrans
* Réviser les messages d'assistance de l'hôte pour plus de clarté.
    - Mise à jour du texte d'aide pour l'importation de liens d'images dans plusieurs langues.

07/05/2026:

* Ajout de la fonctionnalité de compression WebP et mises à jour de l'interface utilisateur.
* Implémentez le changement de langue avec prise en charge de la molette de la souris
    - Fonctionnalité de changement de langue ajoutée grâce aux événements de la molette de la souris.
* Mise à jour des espaces réservés aux champs de saisie pour la prise en charge multilingue.
    - Mise à jour des espaces réservés pour les champs de saisie en plusieurs langues.

08/05/226:

* Ajouter un écouteur d'événements de molette pour la sélection du mode.
    - Il est désormé possible de scroller sur le bouton des modes.
* Corrigez l'indentation et réorganisez le paragraphe host-help-text.

10/05/2026:

* Ajout d'une barre latérale d'historique comparatif.
    - Ajout d'une nouvelle fonctionnalité avec une barre latérale de type `LocalStorage` permettant de récupérer des comparaisons afin de les modifier éventuellement. ça peux être des liens comme les titres. La modification se mettra à jour dans l'historique. On peut également supprimer chaque comparaion indépendamment ou tout supprimer en une fois. Bien sûr comme c'est du `LocalStorage`, si vous supprimer l'historique de votre navigateur, vous perdrais tous vos comparaisons.

* Implémentation de la génération de vignettes et mise à jour de la comparaison des enregistrements.
  - Ajout d'une fonction permettant de générer une miniature 40x40 à partir d'une URL d'image, avec une solution de repli en cas de problème CORS. Mise à jour de la fonction saveComparison pour utiliser la miniature générée.
* Implémenter la détection du mode de partage dans index.html.
    - Ajout d'une détection synchrone du mode de partage pour éviter le clignotement de la barre latérale.
* ajout d'animation de reflet sur les boutons au survol de la souris.

11/05/2026:

* Ajuster la position et l'index z de la barre latérale.
    - Ajustement de la hauteur de la barre latérale pour être réglé juste en dessous du header.
* Implémenter un basculement plein écran avec conservation du centre.
    - Ajout d'une fonctionnalité de basculement plein écran avec conservation du centre.
* Ajout d'un bouton d'échange pour les champs de saisie.
    - Un bouton d'échange a été ajouté pour permettre la permutation des champs de saisie, et les styles ont été mis à jour.

13/05/2026:

* Amélioration du style de la barre latérale avec le pseudo-élément « before ».
    - Ajout d'un pseudo-élément à la barre latérale pour un ajustement visuel.

14/05/2026:

* Améliorer les effets de transition SVG du bouton d'échange.
    - Ajouter des effets de transition fluides pour le SVG du bouton d'échange.

15/05/2026:

* Ajouter un effet de rotation au survol du bouton d'échange.
    - L'icône svg tourne à présent de 180° au survol de la souris.

16/05/2026:

* Mise à jour du fichier index.html avec diverses modifications de style et d'affichage.
    - Ajout de l'effet de reflet sur les boutons interne du viewport. Et petit ajustement du spinner et de son conteneur.
* Refactoriser la mise en page et les styles de sélection du mode.
    - Recentrage du bouton des modes pour un alignement vertical parfait entre les champs titres et les boutons "Parcourir".

02/06/2026:

* Ajouter des événements Google Analytics pour les interactions avec la barre latérale.

03/06/2026:

* Mettre en place le suivi Google Analytics pour les actions de la barre latérale.
    - Ajout du suivi des événements Google Analytics pour les modifications et l'épinglage dans la barre latérale.

05/06/2026:

* Ajout des infos de format et de résolution des images dans les entrées de l'historique.
* Mise à jour des traductions pour les entrées de l'historique et correction de la mise en forme dans index.html

08/06/2026:

* Refactorisez les boutons de la barre latérale et importez les styles modaux
    - Modification du bouton "Tout supprimer" de la sidebar et ajout de 2 nouveaux boutons pour importer est exporter les le contenue des entrées de la sidebar.
* Augmenter la taille des miniatures dans les entrées de l'historique.

09/06/2026:

* Fixed a bug in new history entries.
    - When adding a new comparison, the resolution and format info was not displayed on the first try. You had to click on the entry for the acualization to be done. Now it's fixed.

10/06/2026:

* Ajuster le style des icônes des entrées d'historique de la sidebar.
    - Désormais, les icônes des entrées de la sidebar sont parfaitement transparentes et sont alignées verticalement au lieu de horizontalement.
* Implémenter un mode de sélection multiple avec barre d'action.
    - ajout de la possibilité de sélectionner une ou plusieurs entrées afin de pourvoir exporter ou supprimer la sélection. Pour ce faire, un appuie de 2 seconde suffit à déclencher le système. 2 nouveaux boutons vont apparaître. Une corbeille🗑 et une croix❌. Le premiers pour supprimer la sélection, et le deuxième pour annuler la sélection.

11/06/2026:

* Ajouter un bouton et une fonctionnalité de sélection complète
* Amélioration de la fonctionnalité de zoom et ajout d'un masque adaptatif en fonction du thème sous l'image de gauche.
    - Ajout d'un arrière-plan au conteneur de zoom et mise à jour des dimensions de zoomerB.

12/06/2026:

* Bug fix: impossible de régénérer l'entrée de la comparaison si celle-ci est supprimée.
    - Si on créé une comparaison et que l'on supprime l'entrée de l'historique, on peut maintenant régénérer l'entrée. 

13/06/2026:

* Supprimez la clé API et mettre à jour le point de terminaison de téléchargement (Nouvelle clé API générée).
    - Transfert de "enhancelycompare" vers CloudFlare et masquage de la clé API.
* Mettre à jour les liens GitHub vers le nouveau dépôt.
* Mise à jour de l'URL de base pour le protocole de fichier.

14/06/2026:

* Amélioration de la gestion des entrées et des mises à jour du stockage local.
    - Refonte du gestionnaire d'événements d'entrée pour une gestion plus efficace des mises à jour du stockage local et une séparation correcte des nouvelles entrées.
* Refactoriser les sélecteurs d'éléments d'historique dans index.html
    - 2 petites corrections mineures. Changement de l'ordre d'enregistrement des entrées par ordre décroissant vers l'ordre croissant plus logique et correction des titre non mis à jour en temps réel lorsque l'on modifie une entrée de l'historique.
* Messages de confirmation de mise à jour et textes d'erreur d'importation. 
    - Ajout du message d'alert "❌ Fichier JSON invalide." dans les 5 langue de l'interface.

15/06/2026:

* Refonte de la gestion des dates dans les entrées d'historique.
* Mettez à jour le titre et ajoutez une méta-description dans index.html.
* Amélioration du fichier index.html avec les balises méta Open Graph.
    - Ajout de balises méta Open Graph pour un meilleur partage sur les réseaux sociaux.

16/06/2026:

* Amélioration de la gestion du stockage local pour les entrées d'échange.
    - Ajout d'une fonctionnalité permettant d'enregistrer les détails des échanges dans le stockage local et de mettre à jour l'état de modification des entrées.

17/06/2026:

* Ajout des balises méta Open Graph et Twitter à index.html.
    - Ajout de ligne meta pour afficher une miniature sous le lien une fois celui posté sur d'autre site et réseaux sociaux.
* Ajouter la balise méta Open Graph du nom du site.

18/06/2026:

* Mettre à jour la méta-description et les balises Open Graph.

19/06/2026:

* Ajout d'un style de bouton d'avertissement pour l'action Supprimer.
    - Remplacement de l'icône de la corbeille 🗑 des entrées d'historiques par une version SVG utilisé sur les autres boutons.

20/06/2026:

* Ajouter une section de don adaptative et des traductions.

21/06/2026:

* Ajouter un menu déroulant de langue personnalisé avec des drapeaux.
    - Ajout de drapeau à gauche de chaque langue dans le menu déroulant des langues. Celà permet de compresser l'espace en mode portrait car juste le drapeau sera visible. Si on clique sur le bouton, il y aura toujours les noms à côté dans le menu déroulant.

23/06/2026:

* Ajouter un bouton de basculement de thème avec fonctionnalité d'info-bulle.
    - Amélioration du bouton de thème avec icône soleil et lune uniquement sur mobile et tablette pour un petit gain de place.

24/06/2026:

* Correction de la visibilité des icônes du thème et de la logique des étiquettes des boutons.
    - Inversion de la logique des icônes et des noms des thèmes clair et sombre.

26/06/2026:

* Intégrer la fonctionnalité de téléchargement de Freeimages
    - Ajout de la prise en charge du module de téléchargement Freeimage via API dans le fichier HTML, incluant de nouveaux boutons et fonctionnalités pour la gestion des téléchargements via Freeimage.
* Intégrer le SDK Freeimage pour le téléchargement d'images et mise à jour des boutons d'upload.
    - Intégration du SDK Freeimage et mise à jour des fonctionnalités des boutons d'upload.
* Refactoriser la logique de téléchargement d'images et nettoyer le HTML.
    - Suppression des balises div contenteditable inutilisées et ajustement des attributs du bouton pour la fonctionnalité de téléchargement d'images. Mise à jour de la logique du point de terminaison de téléchargement et nettoyage du code par la suppression de la fonction initPupObserver.

27/06/2026:

* Refonte de la logique de chargement des images et d’enregistrement de la résolution.
* Ajoutez une logique de comparaison d'URL dans la fonction saveAndInit.
* Correction de la condition de mise à jour de localStorage dans l'événement d'entrée.

28/06/2026:

* Refactorisation de la gestion des identifiants pour la sauvegarde des entrées de la sidebar.
    - Avant, lorsqu’on créait une nouvelle comparaison par-dessus la précédente sans rafraîchir la page, l’entrée déjà présente dans la barre latérale était écrasée par la nouvelle. Il fallait alors rafraîchir la page pour contourner le problème. J’ai corrigé ce souci : désormais, plus besoin de recharger la page pour effectuer une nouvelle comparaison, et les nouvelles n’écraseront plus les précédentes dans la barre latérale.

29/06/2026:

* Activer l'importation de plusieurs fichiers dans la fonction importHistory et inversion lors de l'importation.
    - On peut désormais importer plusieurs fichiers en une fois plus une petite correction du sens d'importation. Avant, les fichiers importé ce placé au-dessus des précédents. Maintenant ils se placerons en dessous. Ce qui est plus logique.

30/06/2026:

* Amélioration de la gestion de la taille des fichiers et de la sauvegarde de la résolution.
    - Ajout d'une fonctionnalité d'affichage de la taille des fichiers et amélioration de la logique de sauvegarde de la résolution.

01/07/2026:

* Refonte de la logique de résolution d'images dans index.html.
    - Refonte de la gestion de la résolution d'images pour utiliser targetId et ajouter des vérifications de taille avant de récupérer les tailles de fichier. Concrètement, cela permet de mettre à jour les anciennes entrées de la barre latérale qui ne contiennent pas les nouvelles informations de taille de fichier ajoutées suite à la mise à jour du comparateur d'images. Il suffira de cliquer sur chaque entrée de la barre latéral pour mettre à jour avec les nouvelles infos de poids des images.

04/07/2026:

* Modification des critères de validation des images dans index.html.
    - Mise à jour des types d'images autorisés et augmentation de la taille maximale des fichiers.

07/07/2026:

* Ajouter la balise méta de vérification de site Google

09/07/2026:

* Ajout d'un panneau d'ajustement multi ratio pour l'image de gauche

    - Ajout d'un panneau d'ajustement si le ratio de l'image de gauche et différent du ratio de l'image de droite au moyen de 4 sliders. 
      - Un slider pour le zoom
      - Un slider pour l'opacité
      - Un slider pour l'horizontale
      - Un slider pour la verticale.

10/07/2026:

* Ajout d'une logique d'analyse des ajustements et de gestion des URL.
    - Ajout de l'enregistrement des valeurs du panneau d'ajustement multi-ratio dans l'URL de partage.

11/07/2026:

* Mettre à jour la balise meta viewport pour une conception adaptative.

12/07/2026:

* Améliorer la gestion des transitions en plein écran
    - Refactorer la logique de transition plein écran pour gérer correctement les transitions authentiques...

14/07/2026:

* Amélioration de la largeur et de l’alignement des champs de saisie pour les grands écrans.
    - Ajout d’une requête média pour des champs de saisie plus larges sur les grands écrans et ajustement des propriétés flex pour l’alignement.

15/07/2026:

* Modification de la largeur du champ de saisie et gestion de l'ID cible.
    - Largeur du champ de saisie améliorée pour une meilleure visibilité et logique d'enregistrement de l'ID cible ajustée.

17/07/2026:

* Correction du nom "EnhancelyCompare" légèrement coupé sur le bouton Home en mode portrait sur mobile.
* Mettre en œuvre la détection et le stockage des thèmes.
    - Ajout de la détection synchrone des thèmes et de la prise en charge de localStorage pour les thèmes clairs et sombres.
* Amélioration des styles du thème clair et de la fonctionnalité de basculement.
    - Mise à jour des styles du thème clair et suppression de la classe anti-flash après le changement de thème.
* Correction du Chips de fichier décalées au changement de mode upload.
    - En mode upload, après avoir sélectionné un fichier (chip visible), basculer de "ImgBB" vers "Freeimage.host" (ou vice versa) faisait descendre les chips .file-preview vers le bas — le bouton Parcourir réapparaissait au-dessus du chip au lieu d'être masqué. Ce problème est maintenant résolu.

18/07/2026:

* Amélioration du chargement des logos des hébergeurs.
* amélioration du chargement des miniatures de la sidebar.
* amélioration du chargement des drapeaux pour les différentes langues.
* Amélioration du chargement du compteur de visite.
* Amélioration du fichier index.html avec la préconnexion et le chargement différé.
    - Ajout de liens de préconnexion pour optimiser les performances et mise à jour des images des options de langue pour utiliser le chargement différé.
* Réduction du CORS dans les 3 fichiers js (upload.js, upload-freeimage.js et filesize.js).
* Améliorez l'accessibilité grâce aux attributs aria-labels en HTML.
    - Les boutons et les listes déroulantes ont été mis à jour avec des attributs aria-labels pour une meilleure accessibilité.

19/07/2026:

* Ajoutez l'attribut aria-label au sélecteur de langue pour l'accessibilité.
* Ajout d'un fichier "robots.txt"
    - Ajout d'un fichier "robots.txt" pour une meilleure indexation.
* Ajout d'un llms.txt pour l'inférence.
    - Permet de fournir des informations permettant aux LLM d’utiliser un site web au moment de l’inférence.

20/07/2026:

* Refactoriser les styles pour la mise en page mobile et l'espacement de l'en-tête.

21/07/2026:

* Supprimer le suivi Google Analytics du fichier index.html.
    - Suppression des scripts et appels de suivi d'événements Google Analytics de la barre latérale au profit de la version intégrée de CloudFlare.

24/07/2026 :

* Refonte de la gestion des événements pour une sécurité renforcée.
    - Suppression des gestionnaires d'événements intégrés et ajout d'écouteurs d'événements pour une meilleure conformité à la politique de sécurité du contenu (CSP).
* Mise à jour des en-têtes de sécurité et ajout de l'en-tête Content-Security-Policy.
* Mettez à jour les en-têtes de sécurité dans le fichier _headers.
    - Politique de sécurité du contenu mise à jour et ajout d'une source de connexion supplémentaire.

25/07/2026:

* Supprimer le lien de préconnexion à freeimage.host.
    - Retrait du SDK Freeimage qui n'était pas utilisé.
    - Mise à jour de ontent-Security-Policy avec le retrait du SDK Freeimage.host dans le _headers.

26/07/2026:

* Correction du gestionnaire d'événements du clic sur le bouton de validation pour appeler une fonction.
* Refonte de la logique d'ajustement du mode plein écran.
    - Refonte de la gestion de l'ajustement du mode plein écran afin d'assurer une conversion symétrique des valeurs en temps réel lors de l'entrée et de la sortie, remplaçant ainsi la méthode de restauration par instantané précédente.

29/07/2026:

* Refonte de la gestion de la rotation plein écran et des écouteurs de redimensionnement.
    - Fusion des écouteurs de redimensionnement distincts pour la gestion de la rotation plein écran afin de garantir un ordre de rendu correct et d'éviter les sauts de mise en page.

31/07/2026:

* Implémentation de la limitation du débit par adresse IP dans l'API filesize.js.
    - Ajout de la limitation du débit par adresse IP à la fonction onRequestGet et refactorisation du code pour plus de clarté.
* Implémentation de la limitation du débit et de la vérification de la taille des images dans le fichier upload-freeimage.js.
    - Ajout de la limitation du débit et de la validation de la taille des images à la fonction upload.
* Implémentation de la limitation du débit et de la vérification de la taille des images dans le fichier upload.js.
    - Ajout de la limitation du débit par adresse IP et de la validation de la taille des images.

02/08/2026 :

* Suppression de l'option Freeimage et mise à jour du mode de sélection.
    - Freeimage.host a été retiré du menu déroulant. Ce service était devenu inopérant suite à une erreur HTTP 400 et au message d'erreur suivant : "Vous n'êtes pas autorisé à utiliser ce site web.". Il semble que ce service n'accepte plus les requêtes de Cloudflare.

10/08/2026:

* Ajouter des traductions pour "createdOn" et améliorer la gestion des données EXIF.
    - Ajout de la traduction de "createdOn" pour plusieurs langues et mise à jour de la gestion de l'extraction des dates EXIF ​​pour les fichiers téléchargés.

Exemple:

<img src="https://github.com/user-attachments/assets/bb7c5cde-adba-4426-937f-ffabf6c1768c" alt="image" style="max-width: 100%; height: auto;">

<br>
<br>

11/08/2026:

* Corriger la traduction française et espagnole de "modifié" et modifier l'emplacement de (modifiée) vers le bas.
* Mettre à jour les liens wiki pour qu'ils pointent vers les fichiers Markdown.

12/08/2026:

* Améliorer la conception réactive et mettre à jour l’image du compteur de visites.
    - Ajout d’une requête média pour les écrans plus petits et mise à jour des propriétés d’image du compteur de visites.
* Mettre à jour les attributs de l'image et corriger la structure HTML.
* Ajuster la taille de l'image du compteur de visites pour l'affichage mobile.

14/08/2026:

* Amélioration de la compression d'images et ajout de la traduction automatique.
    - Amélioration de la qualité de compression d'images de 0,75 à 0,85. 
    -Ajout d'une fonctionnalité de traduction automatique multilingue via l'API DeepL.
* Refonte de l'API de traduction pour utiliser le format JSON.
    - Mise à jour de l'API de traduction pour utiliser le format JSON pour les requêtes et les réponses, améliorant ainsi la compatibilité avec l'API DeepL.

15/08/2026:

* Implémentation de la logique de remplissage des traductions de titres manquantes.
    - Ajout d'une fonction pour compléter les traductions de titres manquantes à partir des entrées existantes. Mise à jour de la logique de traduction pour déclencher des événements de saisie après la définition des valeurs.
* Refonte de la gestion des événements de saisie pour la traduction automatique.
    - Mise à jour de l'écouteur d'événements pour ignorer les déclenchements programmatiques et gérer correctement les entrées préremplies.

16/08/2026:

* Refonte de la gestion des événements de saisie pour la traduction.
    - Refonte de la gestion des événements de saisie pour les champs de traduction afin d'améliorer la clarté et la fonctionnalité. Intégration de la mise à jour automatique des champs de titre.


<img src="https://github.com/user-attachments/assets/986d0ba9-0dfb-4c3a-847f-9bdd76da7946"
     alt="image"
     width="100%"
     height="auto">


[mise à jour des titres des entrées de la side bar via l'auto update des champs titres.webm](https://github.com/user-attachments/assets/ceb3f342-dbd6-49fb-a988-e0ca4d6a10b9)


17/08/2026:

* Augmentation de la limite de requêtes à 150 par adresse IP dans le fichier exifdate.js.
    - Augmentation du nombre de requêtes pour couvrir 20 comparaisons rapprochées avec une marge de sécurité : seuil fixé à 150 sur une période de 10 minutes.
* Augmentation de la limite de requêtes IP dans le fichier filesize.js.
    - Mise à jour de la limite de requêtes de 20 à 150 par adresse IP et par période.
    - Augmentation du nombre de requêtes pour couvrir 20 comparaisons rapprochées avec une marge de sécurité : seuil fixé à 150 sur une période de 10 minutes.
* Augmentation de la limite de requêtes pour l'API de traduction dans le fichier translate.js.
    - Mise à jour de la limite de requêtes pour autoriser 80 requêtes par adresse IP et par période afin de couvrir 20 comparaisons rapprochées avec une marge de sécurité sur une période de 10 minutes.
* Si vous dépasser la limite, la traduction auto des autres champs titres cessera de fonctionner pendant 10 minutes avec cette erreur console:

<img src="https://github.com/user-attachments/assets/becacf19-103c-4b01-ad3c-74bbc7290bfc" alt="image" style="max-width: 100%; height: auto;">

<img src="https://github.com/user-attachments/assets/9e372809-917c-439e-8cab-82b0f5f772f4" alt="image" style="max-width: 100%; height: auto;">

* J'utilise un compte gratuit Deepl pour l'API. Donc j'ai droit à 500 000 caractères par mois. Donc si à un moment la traduction auto ne fonctionne plus à un moment donné, c'est que le quota est épuisé pour le mois.
* Augmentation de la limite de requêtes pour le chargement d'images dans le fichier upload.js.
    - Mise à jour de la limite de débit pour autoriser 150 requêtes par adresse IP et par fenêtre afin de couvrir 20 comparaisons rapprochées avec une marge de sécurité sur une période de 10 minutes.