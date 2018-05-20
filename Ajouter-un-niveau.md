## Contexte
Création d'un niveau appelé 'Bourg Palette'.

## Javascript
### La classe du niveau
1. Créer le fichier Javascript `/scripts/levels/BourgPalette.js` et créer une classe `BourgPalette extends Level` à l'intérieur de ce fichier.
2. Puis, créer le constructeur prenant en paramètre la classe `Game.js` sous le champ `game`, ainsi que la liste des tiles du jeu sous forme d'un tableau sous le champ `tilesArray` et utiliser le mot clé `super(game, tilesArray, "BourgPalette")` à l'intérieur.

**Ce qui donnerait donc** :
```javascript
class BourgPalette extends Level {
    constructor(game, tilesArray) {
        super(game, tilesArray, "BourgPalette");
    }
}
```

### Référencer le niveau
* Dans le fichier `/script/LevelContainer.js`, ajouter une ligne dans l'objet `levels` du constructeur (**ne pas oublier** de rajouter une virgule a la fin de la ligne précédente).
* Le fichier sera donc :
```javascript
class LevelContainer {
    constructor(game) {
        // [...]
        this.levels = {
            // [...] **,**
            "BOURG_PALETTE" : new BourgPalette(game, this.tiles)
        };
    }

    // [...]
}
```


## HTML
* Dans le fichier `/index.html`, ajouter une ligne après la déclaration du script `/script/levels/Level.js` en faisant référence au script `/script/levels/BourgPalette.js`.
* Le fichier sera donc sous la forme :
```html
<html>
    <head>
        <!-- [...] -->
    </head>

    <body onload="launchGame();">
        <!-- [...] -->

        <script src="/script/levels/Level.js"></script>
        <script src="/script/levels/BourgPalette.js"></script>
    </body>
</html>
```

## Créer le fichier JSON
* Créer le fichier `/conf/levels/BourgPalette.json` (**Attention :** le fichier doit avoir le même nom que celui donné en paramètres dans `BourgPalette.js` via le mot clé `super()`).
* Le fichier DOIT se présenter sous la forme :
```json
{
    "height" : "h avec h le nombre de tiles de hauteur",
    "width"  : "w avec w le nombre de tiles de largeur",
    "entities" : {
        "player" : {
            "x" : "x avec x position par défaut en x du joueur",
            "y" : "y avec y position par défaut en y du joueur"
        },
        "npc" : {}
    },
    "tiles" : {
        "0" : [
            "nom de la première tile en partant de la gauche à afficher",
            "[...]" : "[...]",
            "nom de la dernière tile (w - 1) en partant de la gauche à afficher"
        ],
        "[...]" : "[...]",
        "h - 1" : [
            "nom de la première tile en partant de la gauche à afficher",
            "[...]" : "[...]",
            "nom de la dernière tile (w - 1) en partant de la gauche à afficher"
        ]
    }
}
```

## Fin
* Le niveau vient donc bien d'être ajouté.
* Il ne reste plus qu'à attendre qu'un développeur code le moment où ce niveau doit s'afficher.