# Reconstruction — Étape 4

## Créer la première entité de terrain : Lyséria en sprite 2D

À la fin de l'étape 3, notre projet possède déjà :

```text
lunalasta_incremental_tuto/
│
├── main.lua
├── conf.lua
│
└── src/
    ├── theme.lua
    └── ui.lua
```

Nous savons créer :

```lua
UI.panel(...)
UI.separator(...)
UI.bar(...)
```

Nous allons maintenant commencer le **terrain de combat**.

Cette fois, nous ne représenterons pas le personnage par un simple cercle.

Notre première entité sera :

```text
Lyséria
```

et elle sera affichée à partir d'une **spritesheet 2D**.

---

## 📌 Nouvelle direction graphique

Les personnages et ennemis seront affichés sous forme de :

```text
sprites 2D
```

stockés dans des spritesheets.

Une même spritesheet pourra progressivement contenir :

```text
idle
déplacement
attaque
sort
hit
down
effets
```

Dans cette étape, nous ne gérons **qu'une seule frame statique**.

L'animation viendra plus tard.

> [!IMPORTANT]
> La spritesheet de Lyséria est amenée à évoluer.
>
> Nous allons donc éviter de construire un système dépendant d'une grille fixe dès maintenant.

---

## 📌 Sommaire

- [Objectifs](#-objectifs)
- [1. Qu'est-ce qu'une entité de terrain ?](#1-quest-ce-quune-entité-de-terrain)
- [2. Nouvelle arborescence](#2-nouvelle-arborescence)
- [3. Ajouter la spritesheet de Lyséria](#3-ajouter-la-spritesheet-de-lyséria)
- [4. Créer `entity.lua`](#4-créer-entitylua)
- [5. Créer le constructeur](#5-créer-le-constructeur)
- [6. Comprendre `setmetatable()` et `__index`](#6-comprendre-setmetatable-et-__index)
- [7. Ajouter les données de terrain](#7-ajouter-les-données-de-terrain)
- [8. Ajouter `team`, `targetable` et `slot`](#8-ajouter-team-targetable-et-slot)
- [9. Préparer la spritesheet](#9-préparer-la-spritesheet)
- [10. Comprendre `Quad`](#10-comprendre-quad)
- [11. Charger le sprite](#11-charger-le-sprite)
- [12. Créer `Entity:draw()`](#12-créer-entitydraw)
- [13. Créer `isAlive()`](#13-créer-isalive)
- [14. Instancier Lyséria](#14-instancier-lyséria)
- [15. Afficher Lyséria sur le terrain](#15-afficher-lyséria-sur-le-terrain)
- [16. Afficher les PV de Lyséria](#16-afficher-les-pv-de-lyséria)
- [17. Pourquoi Lyséria est middle/back](#17-pourquoi-lyséria-est-middleback)
- [18. Préparer Lunalasta](#18-préparer-lunalasta)
- [19. Pourquoi nous ne créons pas encore l'animation](#19-pourquoi-nous-ne-créons-pas-encore-lanimation)
- [20. Exercices](#20-exercices)
- [21. Arborescence finale](#21-arborescence-finale)
- [22. Code final `entity.lua`](#22-code-final-entitylua)
- [23. Exemple de `main.lua`](#23-exemple-de-mainlua)
- [24. Validation](#24-validation-de-létape-4)
- [Étape suivante](#-étape-suivante)

---

## 🎯 Objectifs

À la fin de cette étape, tu sauras :

- créer `src/entities/entity.lua` ;
- créer une entité réutilisable ;
- comprendre le rôle d'un constructeur ;
- découvrir `setmetatable()` et `__index` ;
- charger une image avec `love.graphics.newImage()` ;
- utiliser `love.graphics.newQuad()` ;
- afficher une zone précise d'une spritesheet ;
- stocker une position de terrain ;
- stocker `hp` et `maxHp` ;
- distinguer alliées et ennemis ;
- définir une entité ciblable ou non ;
- préparer une position tactique `front`, `middle`, `back` ou `support`.

---

# 1. Qu'est-ce qu'une entité de terrain ?

Une entité représente quelque chose de présent physiquement sur le terrain.

Dans notre jeu, cela pourra être :

```text
Lunalasta
Lyséria
autres alliées

slime
loup
mage
boss
```

Toutes ces entités partagent des informations communes :

```text
nom
position X
position Y
PV
PV max
équipe
ciblable ou non
position tactique
sprite
```

Nous allons donc créer un modèle commun :

```text
Entity
```

---

# 2. Nouvelle arborescence

Crée deux nouveaux dossiers :

```text
src/entities/
assets/sprites/
```

Notre projet devient :

```text
lunalasta_incremental_tuto/
│
├── main.lua
├── conf.lua
│
├── assets/
│   └── sprites/
│
└── src/
    ├── theme.lua
    ├── ui.lua
    │
    └── entities/
        └── entity.lua
```

---

# 3. Ajouter la spritesheet de Lyséria

Place ta spritesheet dans :

```text
assets/sprites/lyseria.png
```

Nous aurons donc :

```text
assets/
└── sprites/
    └── lyseria.png
```

> [!NOTE]
> Le nom du fichier peut être différent.
>
> Si tu utilises un autre nom, adapte simplement le chemin dans le code.

---

## Pourquoi ne pas découper toute la spritesheet aujourd'hui ?

Parce qu'elle est amenée à évoluer.

Nous allons commencer avec :

```text
une seule zone de l'image
```

correspondant à une pose idle.

Plus tard, nous créerons des listes de frames :

```text
idle
attack
hit
down
```

sans devoir réécrire toute l'entité.

---

# 4. Créer `entity.lua`

Crée :

```text
src/entities/entity.lua
```

Et commence par :

```lua
local Entity = {}

Entity.__index = Entity

return Entity
```

---

# 5. Créer le constructeur

Nous voulons pouvoir écrire :

```lua
local lyseria = Entity.new({
    ...
})
```

Ajoute :

```lua
function Entity.new(data)

    local self = setmetatable({}, Entity)

    return self

end
```

Le fichier devient :

```lua
local Entity = {}

Entity.__index = Entity


function Entity.new(data)

    local self = setmetatable({}, Entity)

    return self

end


return Entity
```

---

# 6. Comprendre `setmetatable()` et `__index`

Cette partie sert à permettre à notre objet d'utiliser des méthodes définies dans :

```text
Entity
```

On peut imaginer :

```text
Entity
=
modèle

Lyséria
=
objet créé à partir du modèle
```

Grâce à :

```lua
Entity.__index = Entity
```

et :

```lua
setmetatable({}, Entity)
```

nous pourrons ensuite écrire :

```lua
lyseria:isAlive()
```

ou :

```lua
lyseria:draw()
```

> [!NOTE]
> Il n'est pas nécessaire de maîtriser toutes les subtilités des metatables aujourd'hui.
>
> Pour le moment, retiens surtout qu'elles nous permettent de construire des objets réutilisables.

---

# 7. Ajouter les données de terrain

Ajoute dans le constructeur :

```lua
self.name = data.name

self.x = data.x
self.y = data.y

self.maxHp = data.maxHp
self.hp = data.maxHp
```

Nous obtenons :

```lua
function Entity.new(data)

    local self = setmetatable({}, Entity)

    self.name = data.name

    self.x = data.x
    self.y = data.y

    self.maxHp = data.maxHp
    self.hp = data.maxHp

    return self

end
```

---

# 8. Ajouter `team`, `targetable` et `slot`

Ajoute :

```lua
self.team = data.team
self.slot = data.slot
```

Puis gérons `targetable`.

```lua
if data.targetable == nil then

    self.targetable = true

else

    self.targetable = data.targetable

end
```

Le but sera plus tard :

```text
Lyséria
targetable = true

Lunalasta
targetable = false
```

---

## Les positions tactiques

Nous utiliserons progressivement :

```text
front
middle
back
support
```

Lyséria sera plutôt :

```lua
slot = "middle"
```

ou éventuellement :

```lua
slot = "back"
```

selon la composition finale du groupe.

Pour le tutoriel, nous allons commencer avec :

```lua
slot = "middle"
```

---

# 9. Préparer la spritesheet

Ajoutons maintenant les informations graphiques.

Dans le constructeur :

```lua
self.spritePath = data.spritePath

self.frameX = data.frameX or 0
self.frameY = data.frameY or 0

self.frameWidth = data.frameWidth
self.frameHeight = data.frameHeight

self.scale = data.scale or 1
```

Pourquoi stocker :

```text
frameX
frameY
frameWidth
frameHeight
```

?

Parce que notre spritesheet peut contenir plusieurs images dans un seul fichier.

Nous devons donc dire à LÖVE :

> affiche uniquement cette zone.

---

# 10. Comprendre `Quad`

Une spritesheet ressemble conceptuellement à :

```text
┌─────────────────────────────────────┐
│                                     │
│   [idle] [idle] [idle]              │
│                                     │
│   [run]  [run]  [run]               │
│                                     │
│   [attack] [attack] [attack]        │
│                                     │
└─────────────────────────────────────┘
```

Nous ne voulons pas afficher toute l'image.

Nous voulons par exemple afficher uniquement :

```text
[idle]
```

LÖVE utilise pour cela un :

```text
Quad
```

Un Quad représente une zone rectangulaire d'une image.

---

## Exemple

```lua
love.graphics.newQuad(
    0,
    0,
    160,
    220,
    imageWidth,
    imageHeight
)
```

signifie :

```text
frameX      = 0
frameY      = 0
frameWidth  = 160
frameHeight = 220
```

> [!IMPORTANT]
> Les valeurs `160 × 220` sont uniquement un exemple.
>
> Ta spritesheet actuelle peut nécessiter d'autres coordonnées.
>
> Nous utiliserons des coordonnées explicites justement parce que la spritesheet est amenée à évoluer.

---

# 11. Charger le sprite

Ajoute dans `Entity.new()` :

```lua
self.spriteSheet = nil
self.quad = nil
```

Puis :

```lua
if self.spritePath
and self.frameWidth
and self.frameHeight
and love.filesystem.getInfo(self.spritePath) then

    self.spriteSheet =
        love.graphics.newImage(self.spritePath)


    local imageWidth,
          imageHeight =
        self.spriteSheet:getDimensions()


    self.quad =
        love.graphics.newQuad(
            self.frameX,
            self.frameY,

            self.frameWidth,
            self.frameHeight,

            imageWidth,
            imageHeight
        )

end
```

---

## Pourquoi `love.filesystem.getInfo()` ?

Cette fonction vérifie que le fichier existe.

Ainsi, si le sprite n'est pas encore présent, le jeu ne plante pas immédiatement.

---

# 12. Créer `Entity:draw()`

Ajoute une méthode :

```lua
function Entity:draw()

end
```

Puis :

```lua
function Entity:draw()

    if self.spriteSheet and self.quad then

        love.graphics.setColor(
            1,
            1,
            1,
            1
        )


        love.graphics.draw(
            self.spriteSheet,
            self.quad,

            self.x,
            self.y,

            0,

            self.scale,
            self.scale,

            self.frameWidth / 2,
            self.frameHeight
        )

    end

end
```

---

## Pourquoi ces deux derniers paramètres ?

Nous avons :

```lua
self.frameWidth / 2
```

et :

```lua
self.frameHeight
```

Ils définissent le point d'origine du sprite.

Nous décidons ici que :

```text
x / y
```

représente :

> les pieds du personnage sur le terrain.

C'est très pratique pour un jeu de combat.

Visuellement :

```text
       personnage
           │
           │
           ▼
          👣
          x,y
```

Ainsi, changer :

```lua
entity.x
entity.y
```

déplace naturellement le personnage sur le terrain.

---

# 13. Créer `isAlive()`

Ajoute :

```lua
function Entity:isAlive()

    return self.hp > 0

end
```

Nous pourrons plus tard écrire :

```lua
if lyseria:isAlive() then
```

---

# 14. Instancier Lyséria

Dans `main.lua`, ajoute :

```lua
local Entity =
    require("src.entities.entity")
```

Puis :

```lua
local lyseria
```

Dans :

```lua
love.load()
```

ajoute :

```lua
lyseria = Entity.new({

    name = "Lyséria",

    x = 400,
    y = 430,

    maxHp = 120,

    team = "ally",

    targetable = true,

    slot = "middle",

    spritePath =
        "assets/sprites/lyseria.png",

    frameX = 0,
    frameY = 0,

    frameWidth = 160,
    frameHeight = 220,

    scale = 0.8
})
```

---

## Attention aux dimensions de frame

Ces valeurs :

```lua
frameWidth = 160
frameHeight = 220
```

sont des exemples.

Tu devras probablement les ajuster en fonction de ta spritesheet.

La bonne zone dépend de :

```text
la taille réelle de l'image
la position de la pose idle
la taille du personnage dans cette zone
```

---

# 15. Afficher Lyséria sur le terrain

Dans :

```lua
love.draw()
```

nous pouvons maintenant écrire simplement :

```lua
lyseria:draw()
```

Le dessin du sprite n'est plus géré directement dans `main.lua`.

C'est l'entité elle-même qui sait comment s'afficher.

---

## Afficher le nom

Ajoute :

```lua
love.graphics.setColor(
    Theme.colors.text[1],
    Theme.colors.text[2],
    Theme.colors.text[3]
)

love.graphics.print(
    lyseria.name,

    lyseria.x - 30,
    lyseria.y - 210
)
```

La hauteur devra être ajustée selon la taille finale du sprite.

---

# 16. Afficher les PV de Lyséria

Nous réutilisons :

```lua
UI.bar()
```

Ajoute :

```lua
UI.bar(
    lyseria.x - 70,
    lyseria.y + 15,

    140,
    14,

    lyseria.hp,
    lyseria.maxHp,

    Theme.colors.green
)
```

La barre de vie est positionnée sous les pieds du personnage.

---

# 17. Pourquoi Lyséria est middle/back

Lyséria n'est pas pensée comme un tank de première ligne.

Nous allons donc préparer son rôle comme :

```text
middle
```

ou :

```text
back
```

Dans cette reconstruction, nous utilisons :

```lua
slot = "middle"
```

Cela servira plus tard à l'IA.

Par exemple :

```text
Lyséria
→ vise une cible depuis l'arrière / milieu

alliée tank
→ cible en priorité la ligne avant

archère / mage
→ choisit éventuellement une autre cible
```

Nous ne codons pas encore ce comportement.

---

# 18. Préparer Lunalasta

Notre système peut déjà représenter Lunalasta.

Plus tard :

```lua
lunalasta = Entity.new({

    name = "Lunalasta",

    x = 220,
    y = 470,

    maxHp = 1,

    team = "ally",

    targetable = false,

    slot = "support",

    spritePath =
        "assets/sprites/lunalasta.png",

    ...
})
```

Le point important est :

```lua
targetable = false
```

Lunalasta sera donc :

```text
visible
présente sur le terrain
```

mais :

```text
jamais sélectionnée comme cible ennemie
```

---

## Condition de défaite future

La défaite ne dépendra pas de Lunalasta.

Elle dépendra uniquement des alliées combattantes.

Conceptuellement :

```text
si toutes les alliées ciblables sont down
    ↓
défaite
```

Nous construirons cette logique plus tard.

---

# 19. Pourquoi nous ne créons pas encore l'animation

Nous avons maintenant :

```lua
frameX
frameY
frameWidth
frameHeight
quad
```

Cela suffit pour afficher :

```text
une frame
```

Plus tard, une animation pourra devenir :

```lua
idle = {
    frame1,
    frame2,
    frame3
}
```

Puis :

```lua
attack = {
    frame1,
    frame2,
    frame3,
    frame4
}
```

Notre entité pourra alors stocker :

```lua
currentAnimation
currentFrame
frameTimer
```

Mais ce sera une étape dédiée.

Cela nous permettra aussi de modifier la spritesheet sans mélanger :

```text
gestion des personnages
```

et :

```text
gestion des animations
```

trop tôt.

---

# 20. Exercices

## Exercice 1 — Trouver la bonne frame

Modifie :

```lua
frameX
frameY
frameWidth
frameHeight
```

jusqu'à afficher correctement une pose idle de Lyséria.

Par exemple :

```lua
frameX = 10
frameY = 5
frameWidth = 145
frameHeight = 195
```

Les valeurs dépendront de ta spritesheet.

---

## Exercice 2 — Modifier l'échelle

Teste :

```lua
scale = 0.5
```

puis :

```lua
scale = 1.0
```

Observe la différence.

---

## Exercice 3 — Déplacer Lyséria

Teste :

```lua
x = 500
y = 400
```

Le sprite doit se déplacer sans modifier le code de :

```lua
Entity:draw()
```

---

## Exercice 4 — Modifier ses PV

Après la création de Lyséria :

```lua
lyseria.hp = 60
```

Si :

```lua
maxHp = 120
```

la barre doit être remplie à :

```text
50 %
```

---

## Exercice 5 — Tester `isAlive()`

Ajoute temporairement :

```lua
if lyseria:isAlive() then

    love.graphics.print(
        "Lyséria est active",
        50,
        620
    )

end
```

Puis teste :

```lua
lyseria.hp = 0
```

---

# 21. Arborescence finale

À la fin de l'étape :

```text
lunalasta_incremental_tuto/
│
├── main.lua
├── conf.lua
│
├── assets/
│   └── sprites/
│       └── lyseria.png
│
└── src/
    ├── theme.lua
    ├── ui.lua
    │
    └── entities/
        └── entity.lua
```

---

# 22. Code final `entity.lua`

```lua
local Entity = {}

Entity.__index = Entity


function Entity.new(data)

    local self =
        setmetatable({}, Entity)


    self.name = data.name


    self.x = data.x
    self.y = data.y


    self.maxHp = data.maxHp
    self.hp = data.maxHp


    self.team = data.team

    self.slot = data.slot


    if data.targetable == nil then

        self.targetable = true

    else

        self.targetable =
            data.targetable

    end


    self.spritePath =
        data.spritePath


    self.frameX =
        data.frameX or 0

    self.frameY =
        data.frameY or 0


    self.frameWidth =
        data.frameWidth

    self.frameHeight =
        data.frameHeight


    self.scale =
        data.scale or 1


    self.spriteSheet = nil

    self.quad = nil


    if self.spritePath
    and self.frameWidth
    and self.frameHeight
    and love.filesystem.getInfo(
        self.spritePath
    ) then

        self.spriteSheet =
            love.graphics.newImage(
                self.spritePath
            )


        local imageWidth,
              imageHeight =
            self.spriteSheet:
                getDimensions()


        self.quad =
            love.graphics.newQuad(

                self.frameX,
                self.frameY,

                self.frameWidth,
                self.frameHeight,

                imageWidth,
                imageHeight
            )

    end


    return self

end


function Entity:isAlive()

    return self.hp > 0

end


function Entity:draw()

    if self.spriteSheet
    and self.quad then

        love.graphics.setColor(
            1,
            1,
            1,
            1
        )


        love.graphics.draw(

            self.spriteSheet,
            self.quad,

            self.x,
            self.y,

            0,

            self.scale,
            self.scale,

            self.frameWidth / 2,
            self.frameHeight
        )

    end

end


return Entity
```

---

# 23. Exemple de `main.lua`

```lua
local Theme =
    require("src.theme")

local UI =
    require("src.ui")

local Entity =
    require("src.entities.entity")


local timer = 0

local lyseria


function love.load()

    love.window.setTitle(
        "Lunalasta - Incremental"
    )


    local background =
        Theme.colors.background


    love.graphics.setBackgroundColor(
        background[1],
        background[2],
        background[3]
    )


    lyseria = Entity.new({

        name = "Lyséria",

        x = 400,
        y = 430,

        maxHp = 120,

        team = "ally",

        targetable = true,

        slot = "middle",

        spritePath =
            "assets/sprites/lyseria.png",

        frameX = 0,
        frameY = 0,

        frameWidth = 160,
        frameHeight = 220,

        scale = 0.8
    })

end


function love.update(dt)

    timer = timer + dt

end


function love.draw()

    -- Titre
    love.graphics.setColor(
        Theme.colors.text[1],
        Theme.colors.text[2],
        Theme.colors.text[3]
    )


    love.graphics.print(
        "LUNALASTA",
        50,
        50
    )


    -- Terrain
    UI.panel(
        100,
        120,
        850,
        450
    )


    -- Lyséria
    lyseria:draw()


    -- Nom
    love.graphics.setColor(
        Theme.colors.text[1],
        Theme.colors.text[2],
        Theme.colors.text[3]
    )


    love.graphics.print(
        lyseria.name,

        lyseria.x - 30,
        lyseria.y - 210
    )


    -- PV
    UI.bar(
        lyseria.x - 70,
        lyseria.y + 15,

        140,
        14,

        lyseria.hp,
        lyseria.maxHp,

        Theme.colors.green
    )


    -- Debug
    love.graphics.print(
        "Equipe : "
        .. lyseria.team,

        50,
        610
    )


    love.graphics.print(
        "Position : "
        .. lyseria.slot,

        50,
        635
    )


    love.graphics.print(
        "Ciblable : "
        .. tostring(
            lyseria.targetable
        ),

        50,
        660
    )

end
```

---

# 24. Validation de l'étape 4

Avant de continuer :

- [ ] `src/entities/entity.lua` existe ;
- [ ] `assets/sprites/lyseria.png` existe ;
- [ ] `Entity.new()` fonctionne ;
- [ ] Lyséria est créée depuis `Entity.new()` ;
- [ ] Lyséria utilise `slot = "middle"` ;
- [ ] Lyséria possède `targetable = true` ;
- [ ] sa spritesheet est chargée ;
- [ ] un `Quad` affiche une zone précise de la spritesheet ;
- [ ] Lyséria apparaît sur le terrain ;
- [ ] son point `x / y` correspond approximativement à ses pieds ;
- [ ] sa barre de vie est visible ;
- [ ] changer `hp` modifie la barre ;
- [ ] `isAlive()` fonctionne ;
- [ ] changer les coordonnées de frame permet de choisir une autre pose.

> [!TIP]
> Si ces points sont validés, **Reconstruction — Étape 4 est terminée**.

---

# 🧠 Ce que nous avons réellement construit

Notre entité possède désormais deux dimensions.

## Données de gameplay

```text
Entity
├── name
├── x
├── y
├── hp
├── maxHp
├── team
├── targetable
└── slot
```

## Données graphiques

```text
Entity
├── spritePath
├── spriteSheet
├── frameX
├── frameY
├── frameWidth
├── frameHeight
├── quad
└── scale
```

Nous avons donc commencé à séparer correctement :

```text
qui est le personnage
```

et :

```text
comment il est affiché
```

sans encore créer tout le système d'animation.

---

# 🔜 Étape suivante

## Reconstruction — Étape 5 : créer le groupe et les positions de terrain

Nous passerons de :

```text
Lyséria seule
```

à une vraie équipe visible sur le terrain.

Nous introduirons notamment :

```lua
local party = {}
```

et plusieurs positions :

```text
front
middle
back
support
```

Lunalasta sera créée comme une vraie entité affichée sur le terrain :

```lua
targetable = false
```

Nous commencerons ainsi à obtenir :

```text
           TERRAIN ALLIÉ

             front

           middle
          Lyséria

             back

          support
         Lunalasta
```

Puis les étapes suivantes ajouteront :

```text
plusieurs ennemis
vagues
attaques automatiques
IA de ciblage
```

---

⬅️ [[Étape précédente|Reconstruction-Etape-3]]

🏠 [[Accueil|Home]]
