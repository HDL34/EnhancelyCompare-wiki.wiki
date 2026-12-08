
<h1 align="center"><b>EnhancelyCompare - Manuel utilisateur</b></h1>

**Comparez deux images avec un curseur avant/après, zoomez au pixel près et partagez le résultat avec un simple lien.**

Application en ligne : <https://enhancelycompare.pages.dev/> 
- Auteur: Harald de Luca

EnhancelyCompare est un outil web léger et intuitif pour comparer deux images côte à côte. Il permet une analyse visuelle précise grâce au zoom, propose des thèmes clair et sombre, et fonctionne aussi bien sur PC que sur smartphone et tablette. Je l'ai développé avec l'aide de Google Gemini et ensuite avec Claude Sonnet.

---

## Sommaire

1. [Premiers pas en 1 minute](#1-premiers-pas-en-1-minute)
2. [Découvrir l'écran](#2-découvrir-lécran)
3. [Ajouter vos deux images](#3-ajouter-vos-deux-images)
4. [Donner un titre (traduit automatiquement)](#4-donner-un-titre-traduit-automatiquement)
5. [Afficher la comparaison](#5-afficher-la-comparaison)
6. [Zoomer et se déplacer](#6-zoomer-et-se-déplacer)
7. [Le panneau d'ajustement de l'image AVANT](#7-le-panneau-dajustement-de-limage-avant)
8. [Plein écran](#8-plein-écran)
9. [Partager votre comparaison](#9-partager-votre-comparaison)
10. [L'historique (barre latérale)](#10-lhistorique-barre-latérale)
11. [Sauvegarder et restaurer votre historique](#11-sauvegarder-et-restaurer-votre-historique)
12. [Langue et thème](#12-langue-et-thème)
13. [Questions fréquentes et dépannage](#13-questions-fréquentes-et-dépannage)
14. [Aide-mémoire des gestes](#14-aide-mémoire-des-gestes)

---

# ✨ **Fonctionnalités**

## 1. Premiers pas en 1 minute

1. Ouvrez l'application dans votre navigateur (PC, smartphone ou tablette).

<img src="https://github.com/user-attachments/assets/f7600fcc-1491-48d8-aacc-dc612cf19785" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/a5ed8e1b-5535-43e6-9e7b-993ae31dec5f" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/5facfc5d-73fb-41bf-b134-9931bfc70aee" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/0cca1969-9788-40f9-9a56-a1c8b41409ff" alt="image" style="max-width: 100%; height: auto;">

2. Cliquez sur **Parcourir (AVANT)** et choisissez votre première image, puis **Parcourir (APRÈS)** pour la seconde.
3. Cliquez sur **Valider le transfert**.
4. Faites glisser le curseur blanc au milieu de l'image pour comparer.
5. Cliquez sur **Copier le lien de partage** pour envoyer la comparaison à quelqu'un.

C'est tout. Le reste de ce manuel détaille chaque fonction.

> Vidéo : un tutoriel montre comment récupérer des liens directs depuis les hébergeurs d'images : <https://www.youtube.com/watch?v=KWQblJgHV18>

[↑ Retour au sommaire](#sommaire)

---

## 2. Découvrir l'écran

| Zone | Rôle |
| --- | --- |
| **En-tête** (en haut) | Nom de l'application (cliquer = retour à l'accueil), lien de don PayPal, choix de la langue, bascule thème clair/sombre |
| **Barre latérale** (à gauche, repliée) | Votre historique de comparaisons. Ouvrez-la avec la flèche au milieu du bord gauche |
| **Panneau de création** (en haut de la page) | Titres, choix du mode d'import, champs AVANT/APRÈS, boutons de génération et de partage |
| **Zone de comparaison** (au centre) | Les deux images, le curseur, les boutons de zoom et de plein écran |
| **Pied de page** | Lien vers le wiki GitHub, crédits, compteur de visites |

> Quand vous ouvrez un **lien partagé**, seule la comparaison s'affiche : la barre latérale, le panneau de création et le panneau d'ajustement sont masqués.

[↑ Retour au sommaire](#sommaire)

---

## 3. Ajouter vos deux images

Le menu **Mode** du panneau de création propose deux façons d'ajouter vos images.

### Mode 1 - Envoyer un fichier (par défaut)

1. Cliquez sur **Parcourir (AVANT)** ou **glissez-déposez** un fichier sur le bouton.

<img src="https://github.com/user-attachments/assets/031baa2b-485b-482c-8049-915a42dbb286" alt="image" style="max-width: 100%; height: auto;">

2. Faites de même pour **APRÈS**.

<img src="https://github.com/user-attachments/assets/dfc30fc6-2bc2-4b6d-8c4f-e42eeb2ead52" alt="image" style="max-width: 100%; height: auto;">

3. Le nom du fichier apparaît dans une pastille. La croix rouge **x** annule le choix. Si le nom est trop long, il est coupé par "..." : survolez-le (souris) ou touchez-le (écran tactile) pour le lire en entier.

<img src="https://github.com/user-attachments/assets/611c4f70-d3ec-43dc-982b-b8dba0827f77" alt="image" style="max-width: 100%; height: auto;">

4. Cliquez sur **Valider le transfert**. L'image est compressée en WebP puis envoyée sur l'hébergeur ImgBB. Une barre de progression s'affiche au moment de la compression et au moment de l'envoie sur l'hébergeur.

À savoir:

- Formats acceptés : JPEG, PNG, WebP, GIF, AVIF.
- Taille maximale par fichier : **60 Mo**. L'image est compressée avant l'envoi, un gros PNG devient bien plus léger.
- Les deux fichiers ne sont pas obligatoires en même temps : vous pouvez n'envoyer que l'un des deux et garder le lien existant de l'autre.
- Si l'aperçu de comparaison ne s'affiche pas, pas la peine de renvoyer les fichiers. Les liens sont déjà créés. Il suffit alors de passer dans le mode 2 - Coller des liens (URL). Vous verrez les liens directe. Il suffit alors que cliquer sur Générer la vue pour faire apparaître la comparaison.

### Mode 2 - Coller des liens (URL)

Si vos images sont déjà en ligne, passez le menu sur **Coller des liens URL**, puis collez un lien dans chaque champ.

- Utilisez des **liens directs**, c'est-à-dire qui finissent par l'extension de l'image (`.png`, `.jpg`, `.jpeg`, `.webp`...).
- Les hébergeurs conseillés sont proposés sous forme de logos (Zupimages, Freeimage, Goopics, Imgur, Postimages, ImgBB). Cliquez sur un logo pour ouvrir le site, envoyez-y votre image, puis copiez le lien direct.
- Les liens **Google Drive** (partage public) et les pages **Imgur** sont aussi reconnus et convertis automatiquement. Sans lien direct, la comparaison ne peut pas se générer.

À savoir:

Vous pouvez combiner le Mode 1 et le Mode 2. Par exemple, si vous avez déjà une image au format webp, (le renvoyer en webp peut dégrader un peu la qualité car c'est un format déjà compressé. Et le recompressé abime comme n'importe quel format de compression avec perte.) créé un lien depuis votre hébergeur et collé dans le champ lien du Mode 2 et revenais ensuite dans le Mode 1 et uploadais votre 2ème image. Et valider le transfert. L'inverse fonctionne également. car chaque upload fait depuis le Mode 1 génère le lien de l'image dans le Mode 2.

### Inverser AVANT et APRÈS

Le bouton à double flèche entre les deux champs échange les deux images en un clic.

Pas besoin de tout refaire en cas d'erreur d'ordre : la comparaison est mise à jour automatiquement.

<img src="https://github.com/user-attachments/assets/ed846584-a88c-4661-9d21-a64449698b17" alt="image" style="max-width: 100%; height: auto;">

<br>

La comparaison est de nouveau dans le bon sens.

<img src="https://github.com/user-attachments/assets/77e1c352-f08e-4132-abc9-41c5902e8224" alt="image" style="max-width: 100%; height: auto;">

[↑ Retour au sommaire](#sommaire)

---

## 4. Donner un titre (traduit automatiquement)

Cinq champs de titre existent : français, anglais, allemand, italien, espagnol.

- Écrivez votre titre dans **un seul** champ : au bout de moins d'une seconde, les quatre autres sont **traduits automatiquement** (traduction DeepL).
- Chaque personne voit le titre dans **sa** langue.
- Attention : si vous modifiez un champ plus tard, les quatre autres sont **réécrits** par la nouvelle traduction, même si vous les aviez personnalisés.
- Un mot isolé est parfois mal traduit : préférez une courte phrase.
- Sans titre, un titre par défaut est affiché ("Comparaison d'image").

[↑ Retour au sommaire](#sommaire)

---

## 5. Afficher la comparaison

Cliquez sur **Générer la vue** (ou **Valider le transfert** en mode fichier). Un cercle de chargement apparaît, puis la comparaison s'affiche et une nouvelle entrée est ajoutée à l'historique.

Dans la zone de comparaison:

- L'étiquette **Avant** est à gauche, **Après** à droite.
- **Faites glisser le cercle blanc** (le curseur) vers la gauche ou la droite pour révéler l'une ou l'autre image.
- Vous pouvez l'attraper n'importe où sur sa barre verticale, à la souris comme au doigt.

Bon à savoir : l'image AVANT est affichée **pixel par pixel** (utile pour juger la basse résolution), tandis que l'image APRÈS est **lissée** pour un rendu net, même à fort zoom.

[↑ Retour au sommaire](#sommaire)

---

## 6. Zoomer et se déplacer

Le zoom s'applique aux **deux images à la fois**, pour comparer exactement la même zone. Il va de x1 à **x40**.

| Action | PC (souris) | Smartphone / tablette |
| --- | --- | --- |
| Zoomer / dézoomer | Molette, ou boutons **+** et **-** | Pincer avec deux doigts, ou boutons **+** et **-** |
| Zoom continu | Maintenir un bouton **+** ou **-** | Maintenir un bouton **+** ou **-** |
| Se déplacer | Glisser avec le bouton gauche | Glisser avec un doigt |
| Zoom x10 rapide | Double-clic sur un point (re-double-clic = retour x1) | Double-tap sur un point (re-double-tap = retour x1) |
| Tout remettre | Bouton **Réinitialiser la vue** (apparaît quand vous avez zoomé ou déplacé) | idem |

- Un simple clic sur **+** ou **-** zoome de 50 %. Maintenu plus d'un quart de seconde, le zoom devient continu et fluide.

[zoom continu.webm](https://github.com/user-attachments/assets/3b0a320a-1d8d-4643-a0cc-fe3cca1ba2c1)

- zoom x10 rapide

<img src="https://github.com/user-attachments/assets/9fd48258-11de-4d1e-988f-cddd47875523"
     alt="image"
     width="100%"
     height="auto">

[↑ Retour au sommaire](#sommaire)

---

## 7. Le panneau d'ajustement de l'image AVANT

Quand vos deux images ne sont pas parfaitement superposées (cadrage ou taille légèrement différents), ce panneau permet de **recaler l'image AVANT** sur l'image APRÈS.

**Ouvrir** : cliquez sur la **roue crantée** à droite de la zone de comparaison. 

<img src="https://github.com/user-attachments/assets/57820644-f6e5-4886-b52d-7c6b98280731" alt="image" style="max-width: 100%; height: auto;">

<br>
<br>

<img src="https://github.com/user-attachments/assets/05fc16bb-5558-458b-aba1-abd4b4ccd464" alt="image" style="max-width: 100%; height: auto;">

<br>
<br>

Cliquez à nouveau dessus (ou ailleurs sur la page) pour refermer.

**À quoi ça sert ?** C'est le mode "Format-agnostique (Omni-format ou Poly-format)" : il permet de comparer des images aux **proportions différentes**, par exemple une photo originale et une version agrandie avec plus de matière générée par une IA, ou un recadrage différent. Quatre curseurs règlent l'image de gauche par rapport à celle de droite.

### Les quatre réglages

| Réglage | Effet | Plage |
| --- | --- | --- |
| **Zoom** | Agrandit ou réduit l'image AVANT | -100 à +100 |
| **Opacité** | Rend l'image AVANT transparente (pratique pour superposer) | 0 à 100 |
| **Horizontale** | Décale l'image AVANT vers la gauche/droite | -100 à +100 |
| **Verticale** | Décale l'image AVANT vers le haut/bas | -100 à +100 |

- Déplacez le **curseur** de chaque réglage, ou **cliquez sur le nombre** pour taper une valeur précise. Dans ce champ, les petites flèches haut/bas ajustent au centième près; maintenez-les pour un défilement rapide.

<img src="https://github.com/user-attachments/assets/581a8eb8-765b-4f58-bf9b-6417481e3ae9" alt="image" style="max-width: 200%; height: auto;">

- La flèche circulaire ↺ à droite d'un réglage le remet à zéro. **Réinitialiser toutes les valeurs** remet tout à zéro.
- **Astuce précision**: tirez le **bord gauche** du panneau pour l'élargir. Plus le curseur est long, plus le réglage est fin. Sur smartphone en portrait, les libellés réapparaissent dès que le panneau est assez large.

<img src="https://github.com/user-attachments/assets/6618c805-9ddd-48aa-8fb8-367e1f034170"
     alt="image"
     width="55%"
     height="auto">

- Vos réglages sont **enregistrés automatiquement** dans l'entrée d'historique, et **inclus dans le lien de partage**.
- Les flèches du clavier permettent un réglage plus précis.

Vous pouvez régler les valeurs en mode fenêtré

<img src="https://github.com/user-attachments/assets/be9dffbf-2c51-46a1-87b8-ef883c034983" alt="image" style="max-width: 100%; height: auto;">

ou en plein écran.

<img src="https://github.com/user-attachments/assets/e016e94a-5a2f-4c97-9307-98d4c5f5387e" alt="image" style="max-width: 100%; height: auto;">

Les valeurs s'ajustent automatiquement entre les deux modes: le plein écran utilise un ratio 16/9, tandis que le mode fenêtré suit le ratio final de l'image de droite.

Compatible smartphone et tablette, rotation de l'écran comprise (y compris en plein écran).

### Ajustement direct (à la souris ou au doigt)

Juste sous le titre du panneau se trouve un petit **verrou** (une glissière). Par défaut il est **verrouillé**. Quand vous le **déverrouillez** (glissière vers la gauche), vous pouvez régler l'image AVANT directement, **uniquement dans la partie à gauche du curseur** :

<img src="https://github.com/user-attachments/assets/23333195-f31a-4c28-a172-cd451a19e5c9" alt="image" style="max-width: 100%; height: auto;">

<br>
<br>

| Geste | Effet |
| --- | --- |
| Glisser | Déplace l'image AVANT |
| Molette | Zoome l'image AVANT, centré sur le pointeur |
| Clic droit maintenu + mouvement vertical (PC) | Zoom fin: vers le haut = zoom, vers le bas = dézoom |
| Pincer à deux doigts (tactile) | Zoome et déplace l'image AVANT |

À droite du curseur, le zoom et le déplacement restent ceux de la comparaison entière. Le verrou **se remet seul sur "verrouillé"** quand vous fermez le panneau, pour éviter les déplacements par erreur si vous oublier de le reverrouiller. Survolez le verrou pour lire son état.

[Test du nouveau bouton de verrouillage.webm](https://github.com/user-attachments/assets/1c77f8f9-e54f-48dc-ba90-ade0e633f2db)

Méthode conseillée: dégrossissez avec l'ajustement direct, puis affinez avec les curseurs et les valeurs tapées.

[↑ Retour au sommaire](#sommaire)

---

## 8. Plein écran

Le bouton carré en bas à droite de la zone de comparaison passe en **plein écran** (et en sort). Vous pouvez aussi sortir avec la touche **Échap**.

<img src="https://github.com/user-attachments/assets/c2f70539-6400-4a7e-864a-57ac4ac5a578" alt="image" style="max-width: 100%; height: auto;">

- Le zoom et la position sont conservés pendant la transition.
- Vos réglages d'ajustement sont convertis automatiquement pour garder l'alignement entre fenêtré et plein écran, même si les proportions de l'écran diffèrent.
- Sur smartphone, vous pouvez tourner l'écran : la zone zoomée reste en place.
- Si le panneau d'ajustement ouvert recouvre le bouton, celui-ci passe en bas à gauche.

  <img src="https://github.com/user-attachments/assets/b2d2bc9b-d45a-48b1-9837-4362d2255c1f"
       alt="image"
       width="50%"
       height="auto">

[↑ Retour au sommaire](#sommaire)

---

## 9. Partager votre comparaison

1. Vérifiez que les champs AVANT et APRÈS sont remplis (liens ou fichiers déjà envoyés).
2. Cliquez sur **Copier le lien de partage**. Le message "Lien copié !" confirme la copie.
3. Collez le lien dans un message, un e-mail, un réseau social...

Le lien obtenu est **court** (de la forme `.../s/abcd1234`) et ouvre directement la comparaison. Il contient vos images, vos titres dans les 5 langues et vos réglages d'ajustement. Les aperçus (Discord, réseaux sociaux...) affichent la vignette de l'application.

Vos destinataires:

- voient la comparaison avec le curseur, le zoom et le plein écran, dans leur propre langue ;
- n'ont accès ni à votre historique ni à vos réglages de création.

> Les images doivent rester en ligne à leur adresse : si l'hébergeur les supprime, le lien ne les affichera plus.

[↑ Retour au sommaire](#sommaire)

---

## 10. L'historique (barre latérale)

Ouvrez la barre latérale avec la flèche sur le bord gauche. Chaque comparaison générée y est enregistrée **automatiquement**, **uniquement dans votre navigateur**.

<img src="https://github.com/user-attachments/assets/d9a11381-99ca-4a16-b29a-a369e4088e72" alt="image" style="max-width: 100%; height: auto;">

<br>

<img src="https://github.com/user-attachments/assets/2fd37d2a-03c4-4bb8-b328-9bc1c84d10ad" alt="image" style="max-width: 100%; height: auto;">

<br>

### Ce que montre chaque carte

Miniature, titre (dans votre langue), date de prise de vue de la photo (si elle est dans ses métadonnées EXIF), résolution, format et poids de chaque image, date de création (avec la mention "modifiée" si vous l'avez éditée).

### Actions

| Action | Comment |
| --- | --- |
| **Ouvrir** une comparaison | Cliquer sur la carte |
| **Épingler** (reste en haut de la liste) | Survoler la carte puis cliquer sur l'épingle |
| **Dupliquer** | Icône de copie : crée une copie juste sous l'original |
| **Supprimer** | Icône de corbeille |
| **Tout supprimer** | Bouton rouge en haut de la barre (avec confirmation) |

<img src="https://github.com/user-attachments/assets/47516349-383a-4818-9f01-3fd0433b10b6" alt="image" style="max-width: 100%; height: auto;">

<br>

Lorsque vous cliquais sur le bouton de copie, la carte copiée aura la mention (copie) afin de la différencier de l'originale.

<img src="https://github.com/user-attachments/assets/73e5fe36-7a94-43f9-a756-ff50565ce139" alt="image" style="max-width: 100%; height: auto;">

### Mode édition

Ouvrir une carte vous place en **mode édition** : tout changement de titre, de lien ou de réglage est enregistré directement dans cette entrée. Le bouton vert **Quitter le mode édition** vous ramène à ce que vous aviez avant, sans modifier l'entrée.

<img src="https://github.com/user-attachments/assets/4850a981-c020-4606-b866-d34d136494d4" alt="image" style="max-width: 100%; height: auto;">

* Dans ce mode, vous pouvez éditer les titres, inverser les 2 images et éditer les liens. Soit depuis le Mode 1 ou depuis le Mode 2.

### Sélection multiple et réorganisation

- **Appui long** (environ 2 seconde) sur une carte : active la sélection multiple. Des cases à cocher apparaissent.

<img src="https://github.com/user-attachments/assets/a1f19b9e-5b79-43a4-9b28-daf34075f3fc" alt="image" style="max-width: 100%; height: auto;">

- Sélectionnez ensuite une ou plusieurs entrées à exporter ou supprimer. Exemple:

<img src="https://github.com/user-attachments/assets/df129131-535c-406c-b6bf-51ff5cb3b575" alt="image" style="max-width: 100%; height: auto;">

- Une petite barre propose : **tout sélectionner**, **supprimer la sélection**, **annuler**. Le bouton **Exporter** n'exporte alors que la sélection.

<img src="https://github.com/user-attachments/assets/ff6967c0-674e-4fa6-9844-87f6e7194fad" alt="image" style="max-width: 100%; height: auto;">

- **Tout sélectionner** coche toutes les entrées d'un clic (pratique pour en décocher ensuite quelques-unes).

<img src="https://github.com/user-attachments/assets/8caf3b2f-1dba-4eef-aeb8-7a7d5c46aeec" alt="image" style="max-width: 100%; height: auto;">

- Le troisième bouton quitte simplement le mode sélection.

<img src="https://github.com/user-attachments/assets/00e91e82-a848-4457-b007-c8e19e98ef96" alt="image" style="max-width: 100%; height: auto;">

### Réorganisation des entrées de l’historique

En mode sélection, **glissez-déposez** une carte (ou tout un groupe sélectionné) pour la déplacer dans la liste. Un cadre pointillé montre où elle atterrira, et la liste défile toute seule près des bords.

<img src="https://github.com/user-attachments/assets/ef6f8ec8-6751-42a6-847a-75d50ddcab9a"
     alt="image"
     width="300"
     height="auto">

[↑ Retour au sommaire](#sommaire)

---

## 11. Sauvegarder et restaurer votre historique

Votre historique est stocké **dans votre navigateur**. Il disparaît si vous videz les données du site ou changez d'appareil. **Exportez-le régulièrement.**

- **Exporter** : télécharge un fichier `enhancely-history-AAAA-MM-JJ.json` contenant tout l'historique.
- **Importer** : sélectionnez un ou plusieurs fichiers `.json` exportés. Les nouvelles entrées s'ajoutent à la suite.
- Si une entrée existe déjà (mêmes images AVANT/APRÈS), une fenêtre propose :
  - **Remplacer** : l'import écrase l'entrée existante ;
  - **Ajouter une copie** : garde les deux, la copie est placée sous l'original ;
  - **Annuler** (ou la croix) : arrête tout l'import.
- L'interrupteur **"Appliquer à tout le lot"** transforme les boutons en **Remplacer tout** / **Annuler tout** pour ne plus être interrogé.

<img src="https://github.com/user-attachments/assets/fc3bb4ef-5f0e-4cba-a950-07f2af3ac0ae" alt="image" style="max-width: 100%; height: auto;">
<img src="https://github.com/user-attachments/assets/7d9c447d-f607-4479-8992-2b95bd974569" alt="image" style="max-width: 100%; height: auto;">

Astuce : l'export/import sert aussi à transférer votre historique d'un PC vers un smartphone.

[↑ Retour au sommaire](#sommaire)

---

## 12. Langue et thème

- **Langue** : menu à drapeaux dans l'en-tête (français, anglais, allemand, italien, espagnol). La langue de votre navigateur est choisie au départ. La molette de la souris sur le bouton fait défiler les langues.

- **Thème** : bouton **Mode clair / Mode sombre** (soleil ou lune sur petit écran). Votre choix est mémorisé. À la première visite, le thème suit celui de votre navigateur ou de votre système, et la langue de l'interface suit celle de votre navigateur (anglais si elle n'est pas disponible).

### Autres éléments graphiques

  - Compteur de visites en bas de page, à droite des crédits (non visible si un bloqueur de publicités est activé).
  - Lien GitHub vers la documentation du comparateur d'images, à gauche des crédits.

[↑ Retour au sommaire](#sommaire)

---

## 13. 🛠️ Questions fréquentes et dépannage

- **"Erreur : lien invalide ou image lourde"**
Le lien n'est pas direct, l'image n'existe plus, ou l'hébergeur la refuse. Ouvrez le lien dans un nouvel onglet : vous devez voir l'image seule, sans page autour.

- **L'envoi d'un fichier échoue**
Vérifiez le format (JPEG, PNG, WebP, GIF, AVIF) et le poids (60 Mo maximum). Réessayez, ou envoyez l'image vous-même sur un hébergeur puis utilisez le mode URL.

- **"Trop de requêtes, réessayez dans quelques minutes"**
Une limite protège le service (environ 150 requêtes toutes les 10 minutes par connexion). Patientez quelques minutes.

- **Mon historique a disparu**
L'historique dépend de votre navigateur (données du site effacées, navigation privée, autre navigateur). Importez votre dernière sauvegarde `.json`.

- **Les deux images ne se superposent pas bien**
Utilisez le panneau d'ajustement (section 7).

- **Le lien partagé n'affiche plus les images**
L'hébergeur les a probablement supprimées. Renvoyez-les et générez un nouveau lien.

- **Une image très lourde (plus de 100 millions de pixels) paraît moins nette sur mon téléphone**
Certains appareils limitent la mémoire graphique : l'image y est réduite automatiquement. Sur PC et tablette récente, la pleine résolution est conservée.

- **Mes images sont-elles privées?**
Elles sont hébergées publiquement chez l'hébergeur (ImgBB) ou celui que vous choisissez: toute personne ayant le lien peut les voir. N'envoyez pas d'image confidentielle. L'application n'utilise pas de cookies.

---

## 📺 Tutoriel vidéo

Une vidéo présente l'outil pas à pas : récupérer des **liens directs** chez les hébergeurs compatibles (Zupimages, Freeimage.host, ImgBB, Postimages, Imgur), modifier les titres dans les cinq langues, utiliser le plein écran et générer un lien de partage : 

![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)

<p align="center">

<a href="https://www.youtube.com/watch?v=KWQblJgHV18">

<img src="https://img.youtube.com/vi/KWQblJgHV18/maxresdefault.jpg" alt="Tutoriel Comparateur d'images" width="100%">

[↑ Retour au sommaire](#sommaire)

---

## 14. Aide-mémoire des gestes

| Je veux... | PC | Mobile |
| --- | --- | --- |
| Comparer | Glisser le curseur blanc | Glisser le curseur blanc |
| Zoomer | Molette ou **+** / **-** | Pincer ou **+** / **-** |
| Zoomer vite sur un point | Double-clic | Double-tap |
| Me déplacer (zoomé) | Glisser | Glisser |
| Recaler l'image AVANT | Roue crantée > déverrouiller > glisser / molette / clic droit | Roue crantée > déverrouiller > glisser / pincer |
| Plein écran | Bouton carré ou **Échap** pour sortir | Bouton carré |
| Partager | **Copier le lien de partage** | idem |
| Sélection multiple | Appui long sur une carte | Appui long sur une carte |

---

[↑ Retour au sommaire](#sommaire)

*EnhancelyCompare - Créé par Harald de Luca. Soutenir le projet : <https://paypal.me/HaraldDL>*