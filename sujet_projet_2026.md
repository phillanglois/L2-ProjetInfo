# Projet : Les transformations d’image modifient-elles sa compressibilité ?

## Objectif
Explorer expérimentalement l’effet de transformations géométriques et d’un traitement de contours sur la compressibilité d’images avec votre mini-JPEG.

Vous disposez des outils développés pendant les séances de TD.

Votre travail consiste à programmer deux nouvelles transformations, concevoir des expériences et produire une galerie d’images accompagnée d’une analyse de l'effet de ces transformations la compression (mini-)JPEG .

## 1. Programmer un cisaillement

Définir et programmer un [cisaillement](https://fr.wikipedia.org/wiki/Transvection), horizontal par exemple :
$$
x'=x+sy,\qquad y'=y,
$$
où $s$ est un paramètre réel. 

Pour créer l’image transformée, utiliser le _mapping_ inverse et l’interpolation disponible dans vos notebooks. 
Documenter le choix de méthode d’interpolation et le traitement des pixels situés hors de l’image.

## 2. Programmer une détection de contours Sobel

Pour effectuer une détection de contours par [filtrage de Sobel](https://fr.wikipedia.org/wiki/Filtre_de_Sobel),  programmer les deux filtres de Sobel (mentionnés en séance 4), calculer les réponses horizontale et verticale puis la magnitude :
$$
G=\sqrt{G_x^2+G_y^2}.
$$

Documenter le choix de méthodes de conversion en image de cette magnitude (normalisation, seuil éventuel, plage de valeurs).

## 3. Étudier l’effet sur la compressibilité

À partir d’images sources _pertinentes_, faire varier les paramètres du cisaillement et du filtrage de Sobel, et comparer les résultats obtenus avec votre mini-JPEG. 

Vous pouvez également inclure des transformations déjà programmées (rotation, redimensionnement) comme points de comparaison.

Pour chaque expérience :

- préciser l’image source, les paramètres, l’interpolation et les règles de bord ;
- garder les réglages mini-JPEG constants entre les images comparées ;
- définir et utiliser un indicateur de compressibilité caractéristique de votre chaîne mini-jpeg (*);
- afficher les images avant/après traitements et les reconstructions mini-JPEG ;
- interpréter les résultats. 
  
(*) Vous pourrez comparer cet indicateur simplifié avec celui mesurable sur la taille des fichiers sources et compressés par un JPEG _complet_.

## 4. Construire une galerie commentée

Construire une galerie lisible de variantes d’images : source, cisaillements, Sobel (magnitude et/ou seuillage), et éventuellement rotations ou redimensionnements.

La galerie devra comporter :

- des titres qui indiquent les paramètres ;
- des images sources variées (par exemple photographie, texture, image géométrique) ;
- les mesures associées, avec les paramètres expérimentaux ;
- des commentaires qui décrivent les effets visuels et numériques ;
- une conclusion répondant à la problématique, en précisant les limites de vos expériences.

## Livrables

1. Un notebook Jupyter exécutable et organisé, contenant les fonctions et leurs tests, les expériences documentées, les tableaux/mesures pertinent/e/s et une galerie significative.
2. Une analyse finale argumentée : ce que vous observez, les tendances éventuelles, les cas qui contredisent ces tendances et les limites de votre indicateur.
3. Un retour (feedback) sur ce travail de projet organisé en quatre sections -- comme pour les rapports intermédiaires : 

- en _quelques phrases_, qu'avez-vous appris ?
- quelles difficultés avez-vous éventuellement rencontrées ?
- qu'avez vous aimé ou moins aimé dans cette série de séances ?
- et des notes et commentaires libres.

