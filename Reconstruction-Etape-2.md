# Reconstruction — Étape 2

## Créer le thème graphique de Lunalasta

Dans l'étape 1, nous avons créé la base LÖVE2D :

```text
lunalasta_incremental_tuto/
├── main.lua
└── conf.lua
```

Nous avons aussi appris le rôle de :

```lua
love.load()
love.update(dt)
love.draw()
```

Dans cette deuxième étape, nous allons commencer à donner une **identité visuelle** au jeu.

Notre objectif est de passer progressivement de :

```text
fond noir
texte blanc
```

à une ambiance :

```text
bleu nuit
lune
glace
cristaux
interface fantasy
```

Nous ne créerons pas encore les panneaux complets de combat. Ce sera l'étape 3.

---

## 📌 Sommaire

- [Objectifs](#-objectifs)
- [1. Pourquoi créer un thème](#1-pourquoi-créer-un-thème)
- [2. Créer le dossier `src`](#2-créer-le-dossier-src)
- [3. Créer `theme.lua`](#3-créer-themelua)
- [4. Comprendre les tables Lua](#4-comprendre-les-tables-lua)
- [5. Comprendre `require()`](#5-comprendre-require)
- [6. Utiliser le thème dans `main.lua`](#6-utiliser-le-thème-dans-mainlua)
- [7. Changer la couleur de fond](#7-changer-la-couleur-de-fond)
- [8. Ajouter plusieurs couleurs](#8-ajouter-plusieurs-couleurs)
- [9. Dessiner le premier titre](#9-dessiner-le-premier-titre)
- [10. Ajouter un sous-titre](#10-ajouter-un-sous-titre)
- [11. Créer un premier panneau simple](#11-créer-un-premier-panneau-simple)
- [12. Comprendre `love.graphics.rectangle()`](#12-comprendre-lovegraphicsrectangle)
- [13. Ajouter une bordure](#13-ajouter-une-bordure)
- [14. Ajouter une première lune](#14-ajouter-une-première-lune)
- [15. Exercices](#15-exercices)
- [16. Arborescence finale](#16-arborescence-finale)
- [17. Ce qu'il faut retenir](#17-ce-quil-faut-retenir)
- [18. Validation](#18-validation-de-létape-2)
- [Étape suivante](#-étape-suivante)

---

## 🎯 Objectifs

À la fin de cette étape, tu sauras :

- créer un dossier `src/` ;
- créer un module Lua séparé ;
- comprendre les tables Lua ;
- utiliser `require()` ;
- centraliser les couleurs ;
- utiliser `love.graphics.setBackgroundColor()` ;
- utiliser `love.graphics.setColor()` ;
- utiliser `love.graphics.rectangle()` ;
- commencer une identité graphique cohérente.

> [!NOTE]
> L'objectif principal n'est pas encore de faire quelque chose de magnifique.
>
> L'objectif est de construire une base graphique **propre et réutilisable**.

---

# 1. Pourquoi créer un thème

Nous pourrions écrire directement dans `main.lua` :

```lua
love.graphics.setColor(0.2, 0.6, 1.0)
```

puis ailleurs :

```lua
love.graphics.setColor(0.05, 0.10, 0.20)
```

et encore ailleurs :

```lua
love.graphics.setColor(0.8, 0.9, 1.0)
```

Cela fonctionne.

Mais très vite, notre jeu aura beaucoup de couleurs :

```text
fond
panneaux
bordures
texte
mana
PV
bouclier
ennemis
buffs
debuffs
```

Si les couleurs sont écrites partout, modifier le design devient compliqué.

Nous allons donc créer un fichier dédié :

```text
theme.lua
```

Il contiendra toutes les couleurs du jeu.

---

# 2. Créer le dossier `src`

Notre projet est actuellement :

```text
lunalasta_incremental_tuto/
├── main.lua
└── conf.lua
```

Crée maintenant un dossier :

```text
src
```

Résultat :

```text
lunalasta_incremental_tuto/
│
├── main.lua
├── conf.lua
│
└── src/
```

Ce dossier contiendra progressivement le code du jeu.

Pour le moment, ajoute :

```text
src/theme.lua
```

---

# 3. Créer `theme.lua`

Crée :

```text
src/theme.lua
```

Et ajoute :

```lua
local Theme = {}

Theme.colors = {
    background = {0.03, 0.05, 0.12},
    text = {0.92, 0.96, 1.00},
    blue = {0.25, 0.55, 1.00}
}

return Theme
```

---

# 4. Comprendre les tables Lua

Regardons :

```lua
local Theme = {}
```

Les accolades :

```lua
{}
```

créent une **table Lua**.

Une table peut être imaginée comme une boîte contenant plusieurs informations.

Exemple :

```lua
local player = {
    name = "Lunalasta",
    mana = 100,
    level = 1
}
```

Nous pouvons ensuite lire :

```lua
player.name
```

qui donne :

```text
Lunalasta
```

ou :

```lua
player.mana
```

qui donne :

```text
100
```

## Une table dans une table

Dans `theme.lua` :

```lua
Theme.colors = {
    background = {0.03, 0.05, 0.12},
    text = {0.92, 0.96, 1.00},
    blue = {0.25, 0.55, 1.00}
}
```

Nous avons :

```text
Theme
└── colors
    ├── background
    ├── text
    └── blue
```

Nous pouvons donc lire :

```lua
Theme.colors.background
```

ou :

```lua
Theme.colors.text
```

## Les couleurs LÖVE2D

Une couleur est représentée par :

```lua
{rouge, vert, bleu}
```

Chaque valeur va généralement de `0` à `1`.

Exemples :

```lua
{1, 0, 0} -- rouge
{0, 1, 0} -- vert
{0, 0, 1} -- bleu
{1, 1, 1} -- blanc
{0, 0, 0} -- noir
```

Notre fond :

```lua
{0.03, 0.05, 0.12}
```

est donc un bleu très sombre.

---

# 5. Comprendre `require()`

À la fin de `theme.lua` :

```lua
return Theme
```

Cela permet à un autre fichier de récupérer cette table.

Dans `main.lua` :

```lua
local Theme = require("src.theme")
```

`require()` signifie :

> charge ce module Lua et récupère ce qu'il retourne.

Le fichier :

```text
src/theme.lua
```

devient :

```lua
require("src.theme")
```

> [!IMPORTANT]
> Avec `require()`, on n'ajoute généralement pas l'extension `.lua`.

---

# 6. Utiliser le thème dans `main.lua`

Ajoute au début de `main.lua` :

```lua
local Theme = require("src.theme")
```

Par exemple :

```lua
local Theme = require("src.theme")

local timer = 0
local mana = 100
```

Nous pouvons désormais accéder à :

```lua
Theme.colors.background
Theme.colors.text
Theme.colors.blue
```

---

# 7. Changer la couleur de fond

Dans `love.load()` :

```lua
local background = Theme.colors.background

love.graphics.setBackgroundColor(
    background[1],
    background[2],
    background[3]
)
```

Le bloc complet :

```lua
function love.load()

    love.window.setTitle("Lunalasta - Incremental")

    local background = Theme.colors.background

    love.graphics.setBackgroundColor(
        background[1],
        background[2],
        background[3]
    )

end
```

Relance le jeu.

Le fond noir doit devenir bleu nuit.

## Pourquoi `[1]`, `[2]`, `[3]` ?

Notre couleur :

```lua
background = {0.03, 0.05, 0.12}
```

contient trois valeurs.

Lua numérote les listes à partir de `1`.

Donc :

```lua
background[1] -- 0.03
background[2] -- 0.05
background[3] -- 0.12
```

---

# 8. Ajouter plusieurs couleurs

Remplace `theme.lua` par :

```lua
local Theme = {}

Theme.colors = {

    background = {0.03, 0.05, 0.12},

    panel = {0.05, 0.09, 0.17},

    border = {0.30, 0.62, 0.95},

    text = {0.92, 0.96, 1.00},

    muted = {0.58, 0.68, 0.82},

    blue = {0.25, 0.55, 1.00},

    cyan = {0.30, 0.82, 1.00},

    green = {0.35, 0.92, 0.62},

    red = {0.92, 0.28, 0.35}

}

return Theme
```

| Nom | Usage futur |
|---|---|
| `background` | fond du jeu |
| `panel` | panneaux UI |
| `border` | contours |
| `text` | texte principal |
| `muted` | texte secondaire |
| `blue` | mana / magie |
| `cyan` | accents lunaires |
| `green` | soins / PV |
| `red` | dégâts / danger |

> [!TIP]
> Le nom d'une couleur doit idéalement décrire son rôle dans l'interface.

---

# 9. Dessiner le premier titre

Dans `love.draw()` :

```lua
local textColor = Theme.colors.text

love.graphics.setColor(
    textColor[1],
    textColor[2],
    textColor[3]
)

love.graphics.print(
    "LUNALASTA",
    50,
    50
)
```

---

# 10. Ajouter un sous-titre

Ajoute :

```lua
local mutedColor = Theme.colors.muted

love.graphics.setColor(
    mutedColor[1],
    mutedColor[2],
    mutedColor[3]
)

love.graphics.print(
    "Sanctuaire gele",
    50,
    80
)
```

Nous avons déjà deux niveaux visuels :

```text
LUNALASTA
Sanctuaire gele
```

---

# 11. Créer un premier panneau simple

Ajoute :

```lua
local panelColor = Theme.colors.panel

love.graphics.setColor(
    panelColor[1],
    panelColor[2],
    panelColor[3]
)

love.graphics.rectangle(
    "fill",
    50,
    130,
    400,
    200
)
```

---

# 12. Comprendre `love.graphics.rectangle()`

La forme générale :

```lua
love.graphics.rectangle(
    mode,
    x,
    y,
    largeur,
    hauteur
)
```

Notre exemple :

```lua
love.graphics.rectangle(
    "fill",
    50,
    130,
    400,
    200
)
```

signifie :

```text
mode    = fill
x       = 50
y       = 130
largeur = 400
hauteur = 200
```

`"fill"` signifie : remplir le rectangle.

---

# 13. Ajouter une bordure

Après le panneau :

```lua
local borderColor = Theme.colors.border

love.graphics.setColor(
    borderColor[1],
    borderColor[2],
    borderColor[3]
)

love.graphics.rectangle(
    "line",
    50,
    130,
    400,
    200
)
```

`"line"` dessine uniquement le contour.

Nous avons maintenant :

```text
fond
  ↓
panneau sombre
  ↓
bordure bleutée
```

---

# 14. Ajouter une première lune

Ajoute :

```lua
local moonColor = Theme.colors.cyan

love.graphics.setColor(
    moonColor[1],
    moonColor[2],
    moonColor[3]
)

love.graphics.circle(
    "fill",
    1100,
    100,
    35
)
```

La forme générale :

```lua
love.graphics.circle(
    mode,
    x,
    y,
    rayon
)
```

Ici :

```text
x = 1100
y = 100
rayon = 35
```

> [!NOTE]
> Pour le moment, la lune est volontairement simple. Le décor sera enrichi plus tard.

---

# 15. Exercices

## Exercice 1 — Changer l'ambiance

Dans `theme.lua`, remplace temporairement :

```lua
background = {0.03, 0.05, 0.12}
```

par :

```lua
background = {0.05, 0.02, 0.10}
```

Observe la différence.

## Exercice 2 — Agrandir le panneau

Passe la largeur de `400` à `500`.

## Exercice 3 — Déplacer la lune

Teste :

```lua
love.graphics.circle(
    "fill",
    1000,
    150,
    50
)
```

## Exercice 4 — Ajouter une couleur `gold`

Dans `theme.lua` :

```lua
gold = {0.85, 0.72, 0.42}
```

Puis récupère-la avec :

```lua
Theme.colors.gold
```

et utilise-la pour le titre `LUNALASTA`.

---

# 16. Arborescence finale

```text
lunalasta_incremental_tuto/
│
├── main.lua
├── conf.lua
│
└── src/
    └── theme.lua
```

Nous avons ajouté notre premier vrai module.

---

# 17. Ce qu'il faut retenir

| Notion | Exemple | Rôle |
|---|---|---|
| Table Lua | `{}` | regrouper des données |
| Module | `return Theme` | rendre une table réutilisable |
| `require()` | `require("src.theme")` | charger un module |
| Couleur | `{0.25, 0.55, 1}` | RGB entre 0 et 1 |
| Fond | `setBackgroundColor()` | changer le fond |
| Couleur active | `setColor()` | définir la couleur suivante |
| Rectangle | `rectangle()` | dessiner un panneau |
| Cercle | `circle()` | dessiner une lune ou un effet |

---

# 18. Validation de l'étape 2

Avant de continuer :

- [ ] le dossier `src/` existe ;
- [ ] `src/theme.lua` existe ;
- [ ] `main.lua` utilise `require("src.theme")` ;
- [ ] le fond est bleu nuit ;
- [ ] le titre `LUNALASTA` apparaît ;
- [ ] le sous-titre apparaît ;
- [ ] un panneau sombre est visible ;
- [ ] le panneau possède une bordure ;
- [ ] une lune simple apparaît à l'écran.

![alt text](image-1.png)

> [!TIP]
> Si tous ces points fonctionnent, **Reconstruction — Étape 2 est terminée**.

---

# Exemple de `main.lua` complet

```lua
local Theme = require("src.theme")

local timer = 0
local mana = 100


function love.load()

    love.window.setTitle("Lunalasta - Incremental")

    local background = Theme.colors.background

    love.graphics.setBackgroundColor(
        background[1],
        background[2],
        background[3]
    )

end


function love.update(dt)

    timer = timer + dt

end


function love.draw()

    -- Panneau
    local panelColor = Theme.colors.panel

    love.graphics.setColor(
        panelColor[1],
        panelColor[2],
        panelColor[3]
    )

    love.graphics.rectangle(
        "fill",
        50,
        130,
        400,
        200
    )


    -- Bordure
    local borderColor = Theme.colors.border

    love.graphics.setColor(
        borderColor[1],
        borderColor[2],
        borderColor[3]
    )

    love.graphics.rectangle(
        "line",
        50,
        130,
        400,
        200
    )


    -- Titre
    local textColor = Theme.colors.text

    love.graphics.setColor(
        textColor[1],
        textColor[2],
        textColor[3]
    )

    love.graphics.print(
        "LUNALASTA",
        50,
        50
    )


    -- Sous-titre
    local mutedColor = Theme.colors.muted

    love.graphics.setColor(
        mutedColor[1],
        mutedColor[2],
        mutedColor[3]
    )

    love.graphics.print(
        "Sanctuaire gele",
        50,
        80
    )


    -- Timer
    love.graphics.print(
        "Temps : " .. math.floor(timer),
        70,
        160
    )


    love.graphics.print(
        "Mana : " .. mana,
        70,
        190
    )


    -- Lune
    local moonColor = Theme.colors.cyan

    love.graphics.setColor(
        moonColor[1],
        moonColor[2],
        moonColor[3]
    )

    love.graphics.circle(
        "fill",
        1100,
        100,
        35
    )

end
```

---

# 🔜 Étape suivante

## Reconstruction — Étape 3 : créer les premiers composants UI

Nous créerons :

```text
src/
├── theme.lua
└── ui.lua
```

L'objectif sera de ne plus répéter partout :

```lua
love.graphics.rectangle(...)
```

Nous construirons des fonctions réutilisables :

```lua
UI.panel(...)
UI.bar(...)
UI.separator(...)
```

Puis nous préparerons :

```text
barre de vie
barre de mana
panneau compagnon
panneau ennemi
panneau Lunalasta
```

---

⬅️ [[Étape précédente|Reconstruction-Etape-1]]

🏠 [[Accueil|Home]]
