# Reconstruction — Étape 3

## Créer `src/ui.lua` et nos premiers composants d'interface

À la fin de l'étape 2, notre projet contient :

```text
lunalasta_incremental_tuto/
│
├── main.lua
├── conf.lua
│
└── src/
    └── theme.lua
```

Nous avons déjà un fond bleu nuit, un titre, un sous-titre, un panneau et une première lune.

Dans cette étape, nous allons arrêter de dessiner toute l'interface directement dans `main.lua` et créer un module dédié :

```text
src/ui.lua
```

L'objectif est de pouvoir écrire plus tard :

```lua
UI.panel(...)
UI.bar(...)
UI.separator(...)
```

au lieu de répéter plusieurs appels `love.graphics.*` partout.

---

## 🎯 Objectifs

À la fin de cette étape, tu sauras :

- créer `src/ui.lua` ;
- créer un module Lua réutilisable ;
- passer des paramètres à une fonction ;
- créer `UI.panel()` ;
- créer `UI.separator()` ;
- créer `UI.bar()` ;
- calculer un ratio ;
- afficher une barre de mana, de PV ou d'ennemi avec la même fonction.

> [!IMPORTANT]
> Nous créons des **briques d'interface génériques**. Nous ne créons pas encore les véritables personnages ni le combat.

---

# 1. Pourquoi créer `ui.lua` ?

À l'étape 2, un simple panneau demandait plusieurs lignes :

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

Puis il fallait encore dessiner sa bordure.

Pour un seul panneau, ce n'est pas gênant.

Mais notre interface devra ensuite contenir :

```text
Lunalasta
plusieurs alliées
plusieurs ennemis
barres de vie
barre de mana
boucliers
sorts
améliorations
```

Nous voulons pouvoir remplacer tout cela par une instruction simple :

```lua
UI.panel(50, 130, 400, 200)
```

---

# 2. Créer `src/ui.lua`

Crée :

```text
src/ui.lua
```

L'arborescence devient :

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

Dans `ui.lua`, commence par :

```lua
local UI = {}

return UI
```

C'est le même principe que pour `Theme`.

---

# 3. Importer le thème

Notre UI doit réutiliser les couleurs définies dans `theme.lua`.

Ajoute en haut :

```lua
local Theme = require("src.theme")

local C = Theme.colors

local UI = {}

return UI
```

Nous créons :

```lua
local C = Theme.colors
```

pour pouvoir écrire :

```lua
C.panel
C.border
C.green
```

au lieu de :

```lua
Theme.colors.panel
Theme.colors.border
Theme.colors.green
```

---

# 4. Créer une fonction `setColor()`

Nous répétons souvent :

```lua
love.graphics.setColor(
    color[1],
    color[2],
    color[3]
)
```

Créons une petite fonction interne :

```lua
local function setColor(color)

    love.graphics.setColor(
        color[1],
        color[2],
        color[3]
    )

end
```

Le mot `local` signifie que cette fonction reste interne à `ui.lua`.

---

# 5. Créer `UI.panel()`

Ajoute :

```lua
function UI.panel(x, y, width, height)

    setColor(C.panel)

    love.graphics.rectangle(
        "fill",
        x,
        y,
        width,
        height,
        12,
        12
    )

    setColor(C.border)

    love.graphics.rectangle(
        "line",
        x,
        y,
        width,
        height,
        12,
        12
    )

end
```

La fonction reçoit :

```text
x       = position horizontale
y       = position verticale
width   = largeur
height  = hauteur
```

Nous pouvons donc dessiner plusieurs panneaux :

```lua
UI.panel(50, 130, 400, 200)
UI.panel(500, 130, 300, 200)
```

Les deux derniers `12` de `love.graphics.rectangle()` donnent des coins arrondis.

---

# 6. Utiliser `UI.panel()` dans `main.lua`

En haut de `main.lua`, ajoute :

```lua
local Theme = require("src.theme")
local UI = require("src.ui")
```

Supprime le dessin manuel du panneau et remplace-le par :

```lua
UI.panel(
    50,
    130,
    400,
    200
)
```

Relance le jeu.

Le résultat visuel doit être proche de celui de l'étape 2, mais le code de `main.lua` est plus simple.

---

# 7. Créer `UI.separator()`

Ajoutons une ligne horizontale réutilisable :

```lua
function UI.separator(x1, y, x2)

    setColor(C.border)

    love.graphics.line(
        x1,
        y,
        x2,
        y
    )

end
```

Puis dans `main.lua` :

```lua
UI.separator(
    70,
    230,
    430
)
```

Cette fonction servira plus tard pour séparer les sections de panneaux.

---

# 8. Créer `UI.bar()`

Nous allons maintenant créer un composant essentiel du futur jeu.

Nous aurons besoin de barres pour :

```text
PV des alliées
PV des ennemis
mana de Lunalasta
boucliers
boss
```

Créons une seule fonction générique :

```lua
function UI.bar(
    x,
    y,
    width,
    height,
    current,
    maximum,
    fillColor
)

end
```

---

# 9. Comprendre le ratio

Supposons :

```text
Mana actuel   = 75
Mana maximum  = 100
```

Nous calculons :

```lua
local ratio = current / maximum
```

Donc :

```text
75 / 100 = 0.75
```

La barre doit être remplie à `75 %`.

Si sa largeur est de 200 pixels :

```text
200 × 0.75 = 150 pixels
```

La largeur remplie sera donc :

```lua
width * ratio
```

---

# 10. Écrire `UI.bar()`

Ajoute dans `ui.lua` :

```lua
function UI.bar(
    x,
    y,
    width,
    height,
    current,
    maximum,
    fillColor
)

    local ratio = current / maximum

    -- Fond de la barre
    setColor(C.background)

    love.graphics.rectangle(
        "fill",
        x,
        y,
        width,
        height,
        6,
        6
    )

    -- Partie remplie
    setColor(fillColor)

    love.graphics.rectangle(
        "fill",
        x,
        y,
        width * ratio,
        height,
        6,
        6
    )

    -- Bordure
    setColor(C.border)

    love.graphics.rectangle(
        "line",
        x,
        y,
        width,
        height,
        6,
        6
    )

end
```

---

# 11. Afficher une première barre de mana

Dans `main.lua` :

```lua
local mana = 60
local maxMana = 100
```

Puis dans `love.draw()` :

```lua
UI.bar(
    70,
    270,
    300,
    20,
    mana,
    maxMana,
    Theme.colors.blue
)
```

La barre doit être remplie à environ 60 %.

Teste ensuite :

```lua
local mana = 25
```

puis :

```lua
local mana = 90
```

---

# 12. Tester une barre de vie

Ajoute :

```lua
local hp = 75
local maxHp = 100
```

Puis :

```lua
UI.bar(
    70,
    320,
    300,
    20,
    hp,
    maxHp,
    Theme.colors.green
)
```

Le même composant affiche maintenant une barre de PV.

---

# 13. Tester une barre ennemie

Ajoute :

```lua
local enemyHp = 40
local enemyMaxHp = 100
```

Puis :

```lua
UI.bar(
    520,
    180,
    250,
    18,
    enemyHp,
    enemyMaxHp,
    Theme.colors.red
)
```

Le même `UI.bar()` peut donc être utilisé pour :

```text
mana → bleu
PV allié → vert
PV ennemi → rouge
```

---

# 14. Pourquoi rendre la barre générique ?

Nous aurions pu créer :

```lua
UI.healthBar()
UI.manaBar()
UI.enemyBar()
```

Mais les trois feraient presque la même chose.

Avec :

```lua
UI.bar(...)
```

nous changeons simplement la couleur et les valeurs.

C'est plus facile à maintenir.

---

# 15. Préparer le futur terrain

Le gameplay prévu contiendra plus tard :

```text
ALLIÉES                         ENNEMIS

Lysséa      ───────────────►    Ennemi 1
Alliée 2    ───────────────►    Ennemi 2
Alliée 3    ───────────────►    Ennemi 3

Lunalasta
présente sur le terrain
mais non ciblable
```

Nous ne programmons pas encore cette logique.

Mais les composants créés aujourd'hui doivent pouvoir servir à tous ces éléments.

Ainsi :

```lua
UI.panel(...)
```

pourra afficher un panneau d'alliée, d'ennemi, de sort ou d'amélioration.

Et :

```lua
UI.bar(...)
```

pourra afficher les PV de n'importe quelle entité ou le mana de Lunalasta.

---

# 16. Exercices

## Exercice 1 — Deux panneaux

Ajoute :

```lua
UI.panel(
    500,
    130,
    300,
    220
)
```

Imagine temporairement :

```text
panneau gauche = groupe
panneau droit  = ennemis
```

## Exercice 2 — Ajouter une séparation au deuxième panneau

```lua
UI.separator(
    520,
    230,
    780
)
```

## Exercice 3 — Changer les coins

Dans `UI.panel()`, remplace :

```lua
12
```

par :

```lua
20
```

Observe le résultat.

## Exercice 4 — Modifier les valeurs

Teste :

```lua
mana = 35
hp = 50
enemyHp = 80
```

Les trois barres doivent se mettre à jour visuellement.

---

# 17. Arborescence finale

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

Nous avons maintenant une vraie séparation :

```text
main.lua   = boucle principale

theme.lua  = couleurs / identité graphique

ui.lua     = composants visuels réutilisables
```

---

# 18. Code final `src/ui.lua`

```lua
local Theme = require("src.theme")

local C = Theme.colors

local UI = {}


local function setColor(color)

    love.graphics.setColor(
        color[1],
        color[2],
        color[3]
    )

end


function UI.panel(x, y, width, height)

    setColor(C.panel)

    love.graphics.rectangle(
        "fill",
        x,
        y,
        width,
        height,
        12,
        12
    )

    setColor(C.border)

    love.graphics.rectangle(
        "line",
        x,
        y,
        width,
        height,
        12,
        12
    )

end


function UI.separator(x1, y, x2)

    setColor(C.border)

    love.graphics.line(
        x1,
        y,
        x2,
        y
    )

end


function UI.bar(
    x,
    y,
    width,
    height,
    current,
    maximum,
    fillColor
)

    local ratio = current / maximum

    setColor(C.background)

    love.graphics.rectangle(
        "fill",
        x,
        y,
        width,
        height,
        6,
        6
    )

    setColor(fillColor)

    love.graphics.rectangle(
        "fill",
        x,
        y,
        width * ratio,
        height,
        6,
        6
    )

    setColor(C.border)

    love.graphics.rectangle(
        "line",
        x,
        y,
        width,
        height,
        6,
        6
    )

end


return UI
```

---

# 19. Exemple de `main.lua`

```lua
local Theme = require("src.theme")
local UI = require("src.ui")

local timer = 0

local mana = 60
local maxMana = 100

local hp = 75
local maxHp = 100

local enemyHp = 40
local enemyMaxHp = 100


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

    UI.panel(
        50,
        130,
        400,
        220
    )

    UI.separator(
        70,
        230,
        430
    )

    UI.panel(
        500,
        130,
        300,
        220
    )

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

    love.graphics.print(
        "Temps : " .. math.floor(timer),
        70,
        160
    )

    love.graphics.print("Mana", 70, 250)

    UI.bar(
        70,
        270,
        300,
        20,
        mana,
        maxMana,
        Theme.colors.blue
    )

    love.graphics.print("PV", 70, 300)

    UI.bar(
        70,
        320,
        300,
        20,
        hp,
        maxHp,
        Theme.colors.green
    )

    love.graphics.print(
        "Ennemi test",
        520,
        155
    )

    UI.bar(
        520,
        180,
        250,
        18,
        enemyHp,
        enemyMaxHp,
        Theme.colors.red
    )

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

> [!NOTE]
> Le deuxième panneau et l'ennemi sont uniquement des éléments de test. Aucun véritable combat n'est encore créé.

---

# 20. Validation de l'étape 3

Avant de continuer :

- [ ] `src/ui.lua` existe ;
- [ ] `main.lua` contient `require("src.ui")` ;
- [ ] `UI.panel()` fonctionne ;
- [ ] les panneaux ont des coins arrondis ;
- [ ] `UI.separator()` fonctionne ;
- [ ] `UI.bar()` fonctionne ;
- [ ] une barre de mana bleue est visible ;
- [ ] une barre de PV verte est visible ;
- [ ] une barre ennemie rouge est visible ;
- [ ] modifier `mana`, `hp` ou `enemyHp` modifie la largeur des barres.

![alt text](image-2.png)

> [!TIP]
> Si tous ces points fonctionnent, **Reconstruction — Étape 3 est terminée**.

---

# 🧠 Ce que nous venons réellement d'apprendre

Notre architecture commence à devenir :

```text
              main.lua
              /      \
             /        \
            ▼          ▼
       theme.lua     ui.lua
                       │
                       ▼
                  theme.lua
```

`main.lua` dit désormais :

```lua
UI.panel(...)
```

sans avoir besoin de connaître chaque détail du dessin du panneau.

C'est un premier exemple de **séparation des responsabilités**.

---

# 🔜 Étape suivante

## Reconstruction — Étape 4 : créer la première entité de terrain

La prochaine étape tiendra compte du nouveau gameplay.

Nous ne partirons pas sur un duel `Lysséa contre un seul ennemi`.

Nous commencerons à préparer une vraie entité présente sur le terrain avec des propriétés comme :

```lua
name
x
y
hp
maxHp
```

Puis, progressivement, nous arriverons à :

```text
PARTY
├── Lunalasta
├── Lysséa
├── alliée 2
└── alliée 3

ENNEMIS
├── ennemi 1
├── ennemi 2
└── ennemi 3
```

Lunalasta sera présente sur le terrain mais non ciblable. La logique de down et d'IA viendra ensuite, étape par étape.

---

⬅️ [[Étape précédente|Reconstruction-Etape-2]]

🏠 [[Accueil|Home]]
