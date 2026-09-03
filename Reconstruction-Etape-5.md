# Reconstruction — Étape 5

## Créer le groupe et les positions de terrain

À la fin de l'étape 4, nous avons réussi à afficher **Lyséria** comme une vraie entité 2D.

Notre projet contient maintenant :

```text
lunalasta_incremental_tuto/
│
├── main.lua
├── conf.lua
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

Lyséria possède déjà :

```text
nom
position x / y
PV
équipe
position tactique
targetable
sprite 2D
```

Nous allons maintenant passer de :

```text
une seule entité
```

à :

```text
un groupe d'entités
```

Notre première formation contiendra :

```text
Lyséria
+
Lunalasta
```

Lunalasta sera **visible sur le terrain**, mais elle ne pourra jamais être ciblée par les ennemis.

---

## 🎯 Objectifs

À la fin de cette étape, tu sauras :

- créer une liste d'entités ;
- comprendre `table.insert()` ;
- parcourir une liste avec `ipairs()` ;
- centraliser les positions du terrain ;
- distinguer une position tactique d'une position graphique ;
- afficher plusieurs sprites 2D ;
- afficher Lunalasta sur le terrain ;
- rendre Lunalasta non ciblable ;
- préparer plusieurs emplacements `front`, `middle`, `back`, `support` ;
- préparer proprement la future règle de défaite.

> [!IMPORTANT]
> Il n'y a toujours **aucune attaque** dans cette étape. Nous construisons d'abord le terrain et les règles structurelles du groupe.

---

# 1. Pourquoi créer un groupe

Actuellement, nous avons :

```lua
local lyseria
```

Cela fonctionne avec un seul personnage. Mais notre jeu devra bientôt contenir :

```text
Lunalasta
Lyséria
alliée 2
alliée 3
```

Nous allons donc créer :

```lua
local party = {}
```

Cette table contiendra tout le groupe.

---

# 2. Créer `party`

Dans `main.lua`, ajoute :

```lua
local party = {}
```

Par exemple :

```lua
local timer = 0

local party = {}

local lyseria
local lunalasta
```

Pour le moment, `party` est une table vide.

---

# 3. Comprendre une liste Lua

Une table Lua peut être utilisée comme une liste :

```lua
local names = {
    "Lunalasta",
    "Lyséria",
    "Auréline"
}
```

Lua les numérote :

```text
1 → Lunalasta
2 → Lyséria
3 → Auréline
```

Notre `party` fonctionnera de la même manière, mais avec des objets `Entity`.

---

# 4. Utiliser `table.insert()`

Pour ajouter une valeur dans une liste :

```lua
table.insert(party, lyseria)
```

Puis :

```lua
table.insert(party, lunalasta)
```

Nous obtenons :

```text
party
│
├── [1] Lyséria
└── [2] Lunalasta
```

---

# 5. Créer une formation de terrain

Nous allons utiliser quatre grandes lignes tactiques :

```text
FRONT
MIDDLE
BACK
SUPPORT
```

Mais `slot = "middle"` ne représente pas directement une coordonnée. C'est une **catégorie tactique**.

Dans `main.lua`, ajoute :

```lua
local formation = {

    support = {
        {x = 220, y = 470}
    },

    back = {
        {x = 310, y = 330},
        {x = 310, y = 455}
    },

    middle = {
        {x = 430, y = 330},
        {x = 430, y = 455}
    },

    front = {
        {x = 560, y = 390}
    }

}
```

Cela correspond approximativement à :

```text
                     ENNEMIS
                        →

SUPPORT      BACK       MIDDLE      FRONT

Lunalasta      •        Lyséria        •
               •           •
```

Pour le moment :

```text
Lyséria → middle / emplacement 1
Lunalasta → support / emplacement 1
```

---

# 6. Préparer plusieurs emplacements

Pourquoi utiliser :

```lua
middle = {
    {x = 430, y = 330},
    {x = 430, y = 455}
}
```

au lieu d'un seul couple `x/y` ?

Parce que plusieurs personnages pourront partager la même ligne tactique.

Nous avons donc :

```text
middle[1]
middle[2]
```

---

# 7. Créer `getFormationPosition()`

Ajoute dans `main.lua` :

```lua
local function getFormationPosition(slot, index)

    local slotPositions = formation[slot]

    if not slotPositions then
        return nil
    end

    return slotPositions[index or 1]

end
```

Exemple :

```lua
local position = getFormationPosition("middle", 1)
```

Puis :

```lua
position.x
position.y
```

---

# 8. Faire évoluer `Entity`

Dans `src/entities/entity.lua`, nous allons ajouter :

```lua
self.slotIndex = data.slotIndex or 1
```

et une propriété dédiée à la future condition de défaite :

```lua
self.countsForDefeat
```

---

# 9. Ajouter `slotIndex`

Après :

```lua
self.slot = data.slot
```

ajoute :

```lua
self.slotIndex = data.slotIndex or 1
```

Cela permettra plus tard :

```text
Lyséria
slot = middle
slotIndex = 1
```

et :

```text
alliée 2
slot = middle
slotIndex = 2
```

---

# 10. Préparer la condition de défaite

La règle prévue est :

> La partie est perdue lorsque toutes les alliées combattantes sont down.

Lunalasta ne doit pas compter dans cette condition.

Nous ne voulons pas utiliser `targetable` pour cela, car ce serait mélanger deux concepts différents.

Ajoute dans `Entity.new()` :

```lua
if data.countsForDefeat == nil then
    self.countsForDefeat = true
else
    self.countsForDefeat = data.countsForDefeat
end
```

Ainsi :

```text
Lyséria
countsForDefeat = true

Lunalasta
countsForDefeat = false
```

---

# 11. Ajouter la spritesheet de Lunalasta

Ajoute le sprite dans :

```text
assets/sprites/lunalasta.png
```

Nous obtenons :

```text
assets/
└── sprites/
    ├── lyseria.png
    └── lunalasta.png
```

Comme pour Lyséria, nous utiliserons d'abord une seule frame de la spritesheet.

---

# 12. Créer Lyséria

Dans `love.load()` :

```lua
local lyseriaPosition = getFormationPosition("middle", 1)
```

Puis :

```lua
lyseria = Entity.new({
    name = "Lyséria",

    x = lyseriaPosition.x,
    y = lyseriaPosition.y,

    maxHp = 120,

    team = "ally",

    targetable = true,
    countsForDefeat = true,

    slot = "middle",
    slotIndex = 1,

    spritePath = "assets/sprites/lyseria.png",

    frameX = 0,
    frameY = 0,

    frameWidth = 160,
    frameHeight = 220,

    scale = 0.8
})
```

> [!NOTE]
> Garde les dimensions de frame que tu as réellement déterminées à l'étape 4.

---

# 13. Créer Lunalasta

Récupère sa position :

```lua
local lunalastaPosition = getFormationPosition("support", 1)
```

Puis :

```lua
lunalasta = Entity.new({
    name = "Lunalasta",

    x = lunalastaPosition.x,
    y = lunalastaPosition.y,

    maxHp = 1,

    team = "ally",

    targetable = false,
    countsForDefeat = false,

    slot = "support",
    slotIndex = 1,

    spritePath = "assets/sprites/lunalasta.png",

    frameX = 0,
    frameY = 0,

    frameWidth = 160,
    frameHeight = 220,

    scale = 0.8
})
```

Les deux propriétés essentielles sont :

```lua
targetable = false
countsForDefeat = false
```

---

# 14. Ajouter les deux personnages à `party`

Après leur création :

```lua
table.insert(party, lyseria)
table.insert(party, lunalasta)
```

Notre groupe est maintenant :

```text
party
├── Lyséria
└── Lunalasta
```

---

# 15. Parcourir le groupe avec `ipairs()`

Lua fournit :

```lua
ipairs()
```

Exemple :

```lua
for index, member in ipairs(party) do
    print(index, member.name)
end
```

Résultat conceptuel :

```text
1 Lyséria
2 Lunalasta
```

Si l'index n'est pas utile :

```lua
for _, member in ipairs(party) do
end
```

---

# 16. Dessiner tout le groupe

Au lieu de :

```lua
lyseria:draw()
lunalasta:draw()
```

écris :

```lua
for _, member in ipairs(party) do
    member:draw()
end
```

Ainsi, une future alliée ajoutée à `party` sera automatiquement dessinée.

---

# 17. Dessiner les noms et les PV

```lua
for _, member in ipairs(party) do

    member:draw()

    love.graphics.setColor(
        Theme.colors.text[1],
        Theme.colors.text[2],
        Theme.colors.text[3]
    )

    love.graphics.print(
        member.name,
        member.x - 35,
        member.y - 210
    )

    if member.countsForDefeat then

        UI.bar(
            member.x - 70,
            member.y + 15,
            140,
            14,
            member.hp,
            member.maxHp,
            Theme.colors.green
        )

    end

end
```

Nous choisissons de ne pas afficher de barre de PV pour Lunalasta pour le moment. Plus tard, nous afficherons surtout sa **barre de mana**.

---

# 18. Pourquoi Lunalasta reste visible mais non ciblable

Notre structure contient maintenant :

```text
Lunalasta
├── Entity
├── sprite 2D
├── x / y
├── team = ally
├── slot = support
├── targetable = false
└── countsForDefeat = false
```

Une future IA ennemie pourra filtrer ses cibles avec :

```lua
if member.targetable and member:isAlive() then
```

Lunalasta sera automatiquement ignorée.

---

# 19. Tester la future condition de défaite

Ajoute dans `main.lua` :

```lua
local function isPartyDefeated()

    for _, member in ipairs(party) do

        if member.countsForDefeat
        and member:isAlive() then

            return false

        end

    end

    return true

end
```

Si au moins une alliée combattante est vivante :

```lua
false
```

Sinon :

```lua
true
```

Test temporaire dans `love.draw()` :

```lua
if isPartyDefeated() then
    love.graphics.print("DEFAITE", 600, 650)
end
```

Avec Lyséria vivante, rien ne doit apparaître.

Teste ensuite :

```lua
lyseria.hp = 0
```

Même si Lunalasta est toujours présente, `DEFAITE` doit apparaître.

---

# 20. Exercices

## Exercice 1 — Inverser les positions

Place temporairement Lyséria en :

```lua
slot = "back"
slotIndex = 1
```

et utilise :

```lua
getFormationPosition("back", 1)
```

## Exercice 2 — Utiliser le second emplacement `middle`

Teste :

```lua
getFormationPosition("middle", 2)
```

## Exercice 3 — Afficher les informations du groupe

```lua
local debugY = 610

for _, member in ipairs(party) do

    love.graphics.print(
        member.name
        .. " | "
        .. member.slot
        .. " | ciblable="
        .. tostring(member.targetable),
        50,
        debugY
    )

    debugY = debugY + 20

end
```

Résultat attendu :

```text
Lyséria | middle | ciblable=true
Lunalasta | support | ciblable=false
```

## Exercice 4 — Tester la défaite

Mets :

```lua
lyseria.hp = 0
```

et vérifie `isPartyDefeated()`.

## Exercice 5 — Ajouter une alliée logique temporaire

```lua
local testAlly = Entity.new({
    name = "Alliée test",
    x = 0,
    y = 0,
    maxHp = 80,
    team = "ally",
    targetable = true,
    countsForDefeat = true,
    slot = "back",
    slotIndex = 1
})

table.insert(party, testAlly)
```

Si Lyséria est down mais `testAlly` est vivante, la partie ne doit pas être considérée comme perdue.

---

# 21. Arborescence finale

```text
lunalasta_incremental_tuto/
│
├── main.lua
├── conf.lua
├── assets/
│   └── sprites/
│       ├── lyseria.png
│       └── lunalasta.png
│
└── src/
    ├── theme.lua
    ├── ui.lua
    │
    └── entities/
        └── entity.lua
```

---

# 22. Modification finale de `entity.lua`

Ajoute principalement :

```lua
self.slotIndex = data.slotIndex or 1
```

et :

```lua
if data.countsForDefeat == nil then
    self.countsForDefeat = true
else
    self.countsForDefeat = data.countsForDefeat
end
```

Le reste du fichier reste identique à l'étape 4.

---

# 23. Exemple complet de `main.lua`

```lua
local Theme = require("src.theme")
local UI = require("src.ui")
local Entity = require("src.entities.entity")

local timer = 0

local party = {}

local lyseria
local lunalasta

local formation = {
    support = {
        {x = 220, y = 470}
    },

    back = {
        {x = 310, y = 330},
        {x = 310, y = 455}
    },

    middle = {
        {x = 430, y = 330},
        {x = 430, y = 455}
    },

    front = {
        {x = 560, y = 390}
    }
}

local function getFormationPosition(slot, index)
    local slotPositions = formation[slot]

    if not slotPositions then
        return nil
    end

    return slotPositions[index or 1]
end

local function isPartyDefeated()
    for _, member in ipairs(party) do
        if member.countsForDefeat
        and member:isAlive() then
            return false
        end
    end

    return true
end

function love.load()
    love.window.setTitle("Lunalasta - Incremental")

    local background = Theme.colors.background

    love.graphics.setBackgroundColor(
        background[1],
        background[2],
        background[3]
    )

    local lyseriaPosition = getFormationPosition("middle", 1)

    lyseria = Entity.new({
        name = "Lyséria",
        x = lyseriaPosition.x,
        y = lyseriaPosition.y,
        maxHp = 120,
        team = "ally",
        targetable = true,
        countsForDefeat = true,
        slot = "middle",
        slotIndex = 1,
        spritePath = "assets/sprites/lyseria.png",
        frameX = 0,
        frameY = 0,
        frameWidth = 160,
        frameHeight = 220,
        scale = 0.8
    })

    local lunalastaPosition = getFormationPosition("support", 1)

    lunalasta = Entity.new({
        name = "Lunalasta",
        x = lunalastaPosition.x,
        y = lunalastaPosition.y,
        maxHp = 1,
        team = "ally",
        targetable = false,
        countsForDefeat = false,
        slot = "support",
        slotIndex = 1,
        spritePath = "assets/sprites/lunalasta.png",
        frameX = 0,
        frameY = 0,
        frameWidth = 160,
        frameHeight = 220,
        scale = 0.8
    })

    table.insert(party, lyseria)
    table.insert(party, lunalasta)
end

function love.update(dt)
    timer = timer + dt
end

function love.draw()
    love.graphics.setColor(
        Theme.colors.text[1],
        Theme.colors.text[2],
        Theme.colors.text[3]
    )

    love.graphics.print("LUNALASTA", 50, 50)

    UI.panel(100, 120, 850, 450)

    for _, member in ipairs(party) do
        member:draw()

        love.graphics.setColor(
            Theme.colors.text[1],
            Theme.colors.text[2],
            Theme.colors.text[3]
        )

        love.graphics.print(
            member.name,
            member.x - 35,
            member.y - 210
        )

        if member.countsForDefeat then
            UI.bar(
                member.x - 70,
                member.y + 15,
                140,
                14,
                member.hp,
                member.maxHp,
                Theme.colors.green
            )
        end
    end

    local debugY = 610

    for _, member in ipairs(party) do
        love.graphics.setColor(
            Theme.colors.cyan[1],
            Theme.colors.cyan[2],
            Theme.colors.cyan[3]
        )

        love.graphics.print(
            member.name
            .. " | "
            .. member.slot
            .. " | ciblable="
            .. tostring(member.targetable),
            50,
            debugY
        )

        debugY = debugY + 20
    end

    if isPartyDefeated() then
        love.graphics.setColor(
            Theme.colors.red[1],
            Theme.colors.red[2],
            Theme.colors.red[3]
        )

        love.graphics.print("DEFAITE", 600, 650)
    end
end
```

---

# 24. Validation de l'étape 5

Avant de continuer :

- [ ] `local party = {}` existe ;
- [ ] Lyséria est ajoutée dans `party` ;
- [ ] Lunalasta est ajoutée dans `party` ;
- [ ] les deux personnages sont visibles simultanément ;
- [ ] Lyséria utilise `slot = "middle"` ;
- [ ] Lunalasta utilise `slot = "support"` ;
- [ ] la formation contient plusieurs emplacements ;
- [ ] `getFormationPosition()` fonctionne ;
- [ ] `table.insert()` est compris ;
- [ ] `ipairs()` permet de parcourir le groupe ;
- [ ] le groupe entier est dessiné avec une boucle ;
- [ ] Lyséria est `targetable = true` ;
- [ ] Lunalasta est `targetable = false` ;
- [ ] Lyséria utilise `countsForDefeat = true` ;
- [ ] Lunalasta utilise `countsForDefeat = false` ;
- [ ] mettre Lyséria à `0 HP` déclenche le test de défaite ;
- [ ] Lunalasta vivante n'empêche pas cette défaite.

> [!TIP]
> Si ces points sont validés, **Reconstruction — Étape 5 est terminée**.

---

# 🧠 Ce que nous venons de construire

```text
party
│
├── Lyséria
│   ├── middle
│   ├── ciblable
│   └── compte pour la défaite
│
└── Lunalasta
    ├── support
    ├── non ciblable
    └── ne compte pas pour la défaite
```

Et un système de positions extensible :

```text
formation
├── support
├── back
├── middle
└── front
```

Nous sommes donc prêts à ajouter le camp adverse.

---

# 🔜 Étape suivante

## Reconstruction — Étape 6 : créer plusieurs ennemis sur le terrain

Nous introduirons :

```lua
local enemies = {}
```

Une vague pourra contenir :

```text
ENNEMIS

ennemi 1
ennemi 2
ennemi 3
```

Nous préparerons :

- leurs positions sur le côté droit ;
- leurs PV ;
- plusieurs ennemis simultanément ;
- leur état vivant / down ;
- une première structure de vague.

Nous garderons l'IA et les attaques automatiques pour les étapes suivantes.

---

⬅️ [[Étape précédente|Reconstruction-Etape-4]]

🏠 [[Accueil|Home]]
