# 🌳 project-quadtree

Jeu 2D développé en **Go**, dont le terrain est géré par des **quadtrees**.

> Projet universitaire — SAÉ S1.02 « Implémentation des besoins client », année 2024-2025.
> Réalisé par **MONNIN Damien** et **HEBERT Artus** (groupe 2).

---

##  Présentation

Ce projet est un jeu en 2D dans lequel un personnage se déplace sur un terrain. La base fournie par l'énoncé se limitait aux déplacements simples du personnage dans une zone de 10 × 10 cases.

Notre mission : **donner vie à ce jeu** en lui ajoutant de nouvelles fonctionnalités, tout en respectant le principe des quadtrees : téléportation, animation du décor, génération aléatoire du terrain, etc.

Les fonctions `readFloorFromFile`, `updateFromFileFloor`, `MakeFromArray` et `GetContent` ont également été complétées (Artus et Damien).

##  Lancer le jeu

1. Cloner le dépôt :
   ```bash
   git clone <url-du-depot>
   ```
2. Ouvrir le dossier `cmd`.
3. **Exécuter le fichier `cmd.exe`** pour lancer le jeu.

Le comportement du jeu (extensions, taille du terrain, caméra…) se règle dans le fichier de configuration **`cmd.json`**, expliqué ci-dessous.

##  Configuration

Toutes les extensions se pilotent depuis `cmd.json`. Chacune ajoute au moins une ligne dans ce fichier ainsi que dans la structure `Configuration` (fichier `configuration.go`, package `configuration`).

**Prérequis pour que les extensions fonctionnent :**

- utiliser les quadtrees : `FloorKind` = `2` ;
- avoir une caméra mouvante : `CameraMode` = `1`.



##  Extensions

| N° | Extension | Champ JSON |
|----|-----------|------------|
| 0 | Coordonnées initiales | `CoInit` |
| 1 | Génération aléatoire de terrain | `RandomFixe` |
| 2 | Enregistrement d'un terrain | `SaveName` |
| 3 | Animation des décors | `Animation` | 
| 4 | Téléporteurs | `TPactive` | 
| 5 | Interdiction de marcher sur l'eau | `ForbiddenFloor` |
| 6 | Caméra bloquée aux bords du terrain | `CamBloque` |
| 11 | La terre est ronde | `RoundEarth` | 
| 12 | Zoom | `Zomm` |
| 13 | Génération de terrain à la volée | `InfinitRandom` | 

### n°0 — Coordonnées initiales

Remplir `CoInit` avec un tableau de 2 entiers `[x, y]` : les coordonnées de départ du joueur. Les entiers doivent être strictement positifs et inférieurs à la taille du terrain. Sinon (tableau vide, ou ne contenant pas exactement 2 entiers), le joueur apparaît en `(0, 0)`.

### n°1 — Génération aléatoire de terrain

Remplir `RandomFixe` avec un tableau de 2 entiers `[largeur, hauteur]` du terrain à générer. Si le tableau est vide ou ne contient pas exactement 2 entiers strictement positifs, l'extension est inactive.

### n°2 — Enregistrement d'un terrain

Remplir `SaveName` avec une chaîne de caractères : le nom du fichier de sauvegarde du terrain, enregistré dans le dossier `floor-files`.

- Si un fichier du même nom existe déjà, **il est écrasé**.
- Si la chaîne est vide, l'extension est inactive.

### n°3 — Animation des décors

Remplir `Animation` avec `1` pour voir les animations en jeu. Avec `0`, l'extension est inactive.

### n°4 — Téléporteurs

Remplir `TPactive` avec `1`. En jeu :

- **`T`** : place un portail sous le joueur ;
- **`R`** : supprime le ou les portails.

Il faut 2 portails pour pouvoir se téléporter (de l'un à l'autre en marchant dessus), et il ne peut pas y en avoir plus de 2. Après une téléportation ou la pose d'un portail, le joueur doit quitter la case avant de pouvoir se téléporter à nouveau. Avec `0`, l'extension est inactive.

### n°5 — Interdiction de marcher sur l'eau

Remplir `ForbiddenFloor` avec l'entier correspondant au type de sol rendu bloquant (voir le code ou l'image `floor.png` pour les correspondances). Avec `-1`, l'extension est inactive.

### n°6 — Caméra bloquée aux bords du terrain

Remplir `CamBloque` avec `1`. Près des bords, la caméra se bloque avant de laisser apparaître du vide : le joueur n'est alors plus au centre de l'écran, et le redevient en s'éloignant du bord. Le joueur ne peut pas sortir du terrain. Avec `0`, l'extension est inactive.

> ⚠️ La caméra doit être plus petite que le terrain. Avec l'extension Zoom, il ne faut pas dézoomer au-delà de la taille du terrain, au risque de faire bugger l'extension.

### n°11 — La terre est ronde

Remplir `RoundEarth` avec `1`. Active l'extension « Caméra bloquée aux bords du terrain ». Si le joueur est sur un bord et avance vers le vide, il est téléporté sur le bord opposé. Les recommandations sur la taille de la caméra et le dézoom de l'extension n°6 s'appliquent aussi. Avec `0`, l'extension est inactive.

### n°12 — Zoom

Remplir `Zomm` avec `1`. En jeu :

- **`E`** : zoom d'une case (le terrain affiché perd une case en largeur et en hauteur) ;
- **`F`** : dézoom d'une case (le terrain affiché gagne une case en largeur et en hauteur).

Le zoom est impossible si une dimension atteint 3 : le terrain affiché minimal est donc de 3 × 3. Avec `0`, l'extension est inactive.

### n°13 — Génération de terrain à la volée

Remplir `InfinitRandom` avec un tableau de 2 entiers `[largeur, hauteur]` du terrain initial. Quand la caméra sort de la zone déjà générée, un nouveau terrain de même taille est généré dans la direction du déplacement, à l'infini et dans les 4 directions.

- Le terrain généré ne peut pas être sauvegardé avec l'extension n°2.
- Au lancement, le joueur est placé au centre du terrain initial (`CoInit` est ignoré).
- La taille de la caméra est celle du terrain initial (`NumTileX` et `NumTileY` sont ignorés).
- Cette extension n'est active que si les extensions « Caméra bloquée aux bords », « La terre est ronde » et « Zoom » sont **désactivées**.
- Si le tableau est vide ou ne contient pas exactement 2 entiers strictement positifs, l'extension est inactive.

##  Où trouver le code de chaque extension

| N° | Fichiers concernés |
|----|--------------------|
| 0 | **Game** : `init.go` |
| 1 | **Floor** : `init.go`, `random.go` |
| 2 | **Floor** : `init.go`, `save.go` |
| 3 | **Floor** : `init.go`, `update.go`, `animation.go`, `draw.go` |
| 4 | **Game** : `portail_teleport.go`, `update.go` — **Character** : `init.go`, `character.go` |
| 5 | **Floor** : `blocking.go` |
| 6 | **Floor** : `bloquage_cam.go` — **Game** : `update.go` |
| 11 | **Game** : `round.go`, `update.go` — **Character** : `update.go`, `init.go` |
| 12 | **Game** : `zoom.go`, `update.go` |
| 13 | **Game** : `update.go`, `infinit.go`, `init.go` — **Configuration** : `configuration.go` — **Floor** : `init.go`, `draw.go` — **Quadtree** : `quadtree.go`, `get.go` |

Remarques :

- Certaines extensions réutilisent des fonctions ou méthodes déjà codées.
- Le fichier `quadtree/modifquad.go` est utilisé par plusieurs extensions et n'est attribué à aucune en particulier.

##  Auteurs

- **MONNIN Damien**
- **HEBERT Artus**

Groupe 2 — SAÉ S1.02, 2024-2025.
