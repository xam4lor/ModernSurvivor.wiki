## Contexte
Création d'une tile solide appelée 'Mur'.

## Javascript
### La classe de la Tile
1. Créer le fichier Javascript `/scripts/tiles/Mur.js` et créer une classe `Mur extends Tile` à l'intérieur de ce fichier.
2. Puis, créer le constructeur prenant en paramètre la classe `Game.js` sous le champ `game`, et utiliser le mot clé `super(game, "mur", zIndex)` à l'intérieur. Le paramètres `zIndex` peut être 0 (_une tile de background_), 1 (_une tile de background supérieure_) ou 200 (_tile au dessus des entités_).
3. Enfin, appeler la fonction `this.setSolid()` pour définir la Tile comme un bloc solide que les entités ne pourront pas traverser.

**Ce qui donnerait donc** :
```javascript
class Mur extends Tile {
    constructor(game) {
        super(game, "mur", 200);
        this.setSolid();
    }
}
```

### Référencer la Tile
* Dans le fichier `/script/Tiles.js`, ajouter une ligne dans le constructeur comme `this.mur = new Mur(game);`.
* Le fichier sera donc :
```javascript
class Tiles {
    constructor(game) {
        // [...]

        this.mur = new Mur(game);
    }
}
```


## HTML
* Dans le fichier `/index.html`, ajouter une ligne après la déclaration du script `/script/tiles/Tile.js` en faisant référence au script `/script/tiles/Mur.js`.
* Le fichier sera donc sous la forme :
```html
<html>
    <head>
        <!-- [...] -->
    </head>

    <body onload="launchGame();">
        <!-- [...] -->

        <script src="/script/tiles/Tile.js"></script>
        <script src="/script/tiles/Mur.js"></script>
    </body>
</html>
```

## Textures
* Ajouter l'image au format `PNG` dans le fichier `/img/sprite/`, sous la forme `/img/sprite/mur.png`.
* **Attention :**
   * Le nom du fichier doit être **exactement** le même que le nom passé par la fonction `super()` dans le nom passé par la fonction `super()` dans le constructeur de `Mur.js`.
   * La texture doit avoir une hauteur et une longueur d'un même multiple de 8 pixels (8x8, 16x16, 32x32, 64x64 sont les formats conseillés).

## Fin
* La tile vient donc bien d'être ajoutée.
* Il ne reste plus qu'à attendre qu'un développeur code le niveau dans lequel elle doit s'afficher.