## Contexte
Imaginons que nous voulions créer une tile solide appelée 'Mur'.

## Javascript
1. * Créer le fichier Javascript `/scripts/tiles/Mur.js` et créer une classe `Mur extends Tile` à l'intérieur de ce fichier.
   * Puis, créer le constructeur prenant en paramètre la classe `Game.js` sous le champ `game`, et utiliser le mot clé `super(game, "mur", zIndex)` à l'intérieur. Le paramètres `zIndex` peut être 0 (_une tile de background_), 1 (_une tile de background supérieure_) ou 200 (_tile au dessus des entités_).
   * Enfin, appeler la fonction `this.setSolid()` pour définir la Tile comme un bloc solide que les entités ne pourront pas traverser.

**Ce qui donnerait donc** :
    `class Mur extends Tile {
        constructor(game) {
            super(game, "mur", 200);
            this.setSolid();
        }
    }`


2. 


## HTML

## Textures