# Projet L2 — Traitement géométrique des images et compression JPEG

## Démarche

Pour ce projet informatique sur le _traitement géométrique des images et la compression jpeg_, vous êtes guidé par 7 notebooks jupyter.

Chaque notebook, un par semaine, introduit de façon succincte quelques notions importantes, des exercices simples pour les assimiler puis définit du travail personnel d'approfondissement -- travail qui correspond à environ 2 heures hebdomadaire supplémentaires.  
La démarche attendue est une recherche (par exemple via [wikipedia](fr.wikipedia.org)) des compléments nécessaires à une compréhension suffisante pour réaliser le travail personnel d'approfondissement.

Les notions abordées chaque semaine constituent une "étape" du projet global. 
Un "livrable" d'étape est défini dans chaque notebook.
Un sujet de projet sont proposés en fin du dernier notebook.
Vous disposez de {del}`deux` quatre semaines en autonomie pour réaliser ce projet.

## Contrôle de connaissance 

_actualisé le 2 décembre 2026_

En fin de semestre, votre travail est évaluée en deux temps :

- **15 janvier 2027** : oral _individuel_ dont les modalités pratiques (durée, support, horaire de passage) seront précisées en fin de séquence (mi décembre) ; 
- par relecture du code de votre projet.

**Dead-line de dépôt de votre projet :** lundi 11 janvier 2027, 8h00.

### Oral individuel : objectifs

Pendant cet oral, vous ferez brièvement la démonstration de vos résultats.
Vous mentionnerez les faiblesses ou problèmes non résolus de votre code. 
Puis vous serez interrogés sur le code rendu.
Cet échange permettra _d'évaluer_ : 

* à quel point vous avez compris le sujet ;
* jusqu'où vous avez abordé le sujet ;
* si vous êtes capables de commenter vos choix et de les analyser ;
* si vous êtes bien approprié le code rendu ;
* si les contributions dans le binôme sont équilibrées.

### Le code du projet : relecture 

Le code de votre projet (votre notebook) sera ensuite relu (sans vous). 
Le correcteur évaluera les points suivants.

Votre notebook :

* s'exécute sans erreur sur la démonstration proposée,
* s'exécute sans erreur sur un autre cas choisi par le correcteur,
* intègre des tests pour l'intégralité des étapes du traitement,
* permet de charger une situation initiale différente de celle de la démontration,
* permet de trouver une solution.

Le code est clair, bien structuré et documenté :

* nommage clair des fonctions et variables,
* bon découpage des fonctions pour éviter la duplication de code,
* pas de fonctions trop longues,
* pas de lignes de code trop longues,
* des spécifications claires explicitées dans le 'docstring', 
* des commentaires utiles et courts tout au long du code.

### Votre notebook projet

Votre travail de projet est _un_ notebook. 

**Ce notebook doit pouvoir être excuté entièrement sans erreur, ni intervention de l'utilisateur ("Redemmarage du noyau et exécution de la totalité des cellules").**
Le résultat de cette exécution sera la première démonstration possible de oral.

Se rapporter au sujet de projet pour les _livrables_ attendus.

**Rappel.** 
Il se terminera par un "retour" (feedback) organisé en quatre sections -- comme pour les rapports intermédiaires : 

- en _quelques phrases_, qu'avez-vous appris ?
- quelles difficultés avez-vous éventuellement rencontrées ?
- qu'avez vous aimé ou moins aimé dans cette série de séances ?
- et des notes et commentaires libres.

## Progression pédagogique

1. Représentation et inspection d’images
2. Transformations affines et composition
3. Interpolation et transformation inverse
4. Convolution et filtrage
5. DCT
6. Quantification et compression
8. Finalisation et restitution

Durée : 8 séances de 3 h, avec environ 2 h de travail personnel hebdomadaire.

## Supports

- `seance_00.ipynb` : compléments utiles
- `seance_01.ipynb` : images numériques et tableaux
- `seance_02.ipynb` : transformations affines
- `seance_03.ipynb` : rééchantillonnage et interpolation
- `seance_04.ipynb` : convolution et filtrage
- `seance_05.ipynb` : DCT
- `seance_06.ipynb` : quantification et compression
- `sujet_projet.ipynb` : sujet de projet

## Installation et lancement de jupyter

### A utiliser : moodle et anaconda

- Les notebooks hebdomadaires (seance_0x.ipynb) ainsi que les ressources nécessaires sont disponibles ici et sur l'espace moodle de cette UE. 
- Sur les machines de l'UPVD, python et jupyter (lab) sont accesibles par le navigateur anaconda.

### Optionnel : github et uv

- cloner le dépôt github dans un répertoire de votre choix :
```bash
git clone https://github.com/phillanglois/L2-ProjetInfo.git
```
- vérifier que le fichier `pyproject.toml` est présent dans ce répertoire (de travail). Ce fichier  définit la configuration pour le gestionnaire d'environnement `uv`
- le premier lancement de `uv run` créera automatiquement l'environnement python avec les ressources nécessaires au projet. Un fichier `uv.lock` et des répertoires `.venv` et `src` seront ajoutés à votre répertoire de travail. Ne vous en occupez pas.
- il est utile de travailler avec `jupyter`, ce qui s'obtient en exécutant :
```bash
uv run --with jupyter jupyter lab
``` 
Ainsi votre session jupyter a accès à l'ensemble des ressources de l'environnement.

Bon travail.
