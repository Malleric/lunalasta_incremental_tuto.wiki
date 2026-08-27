# Reconstruction — Étape 1

## Créer le projet LÖVE2D minimal

Bienvenue dans la reconstruction de **Lunalasta Incremental v0.3**.

Cette fois, l'objectif n'est pas de récupérer tout le jeu déjà terminé. Nous allons repartir d'un dossier presque vide et reconstruire progressivement le projet, en comprenant ce que fait chaque fichier.

À la fin de cette étape, tu auras simplement une fenêtre LÖVE2D avec le titre **Lunalasta** et un premier texte affiché à l'écran.

---

## 📌 Sommaire

- [Objectifs](#-objectifs)
- [1. Créer le dossier du projet](#1-créer-le-dossier-du-projet)
- [2. Créer `main.lua`](#2-créer-mainlua)
- [3. Comprendre `love.load()`](#3-comprendre-loveload)
- [4. Comprendre `love.update(dt)`](#4-comprendre-loveupdatedt)
- [5. Comprendre `dt`](#5-que-représente-dt)
- [6. Comprendre `love.draw()`](#6-comprendre-lovedraw)
- [7. Comprendre `love.graphics.print()`](#7-comprendre-lovegraphicsprint)
- [8. Premier lancement](#8-premier-lancement)
- [9. Ajouter `conf.lua`](#9-ajouter-conflua)
- [10. Comprendre `conf.lua`](#10-comprendre-conflua)
- [11. Tester `love.update()` avec un timer](#11-tester-loveupdate-avec-un-timer)
- [12. Exercices](#12-exercices)
- [13. Arborescence finale](#13-arborescence-finale)
- [14. À retenir](#14-ce-quil-faut-retenir)
- [15. Validation](#15-validation-de-létape-1)
- [Étape suivante](#-étape-suivante)

---

## 🎯 Objectifs

À la fin de cette étape, tu sauras :

- créer un projet LÖVE2D ;
- créer `main.lua` ;
- créer `conf.lua` ;
- comprendre `love.load()` ;
- comprendre `love.update(dt)` ;
- comprendre `love.draw()` ;
- lancer ton jeu depuis PowerShell.

> [!NOTE]
> Nous ne faisons **aucun combat pour le moment**. C'est volontaire : nous construisons d'abord la fondation du jeu.

### Notre progression

```text
Étape 1
Projet LÖVE2D minimal
        ↓
Étape 2
Thème graphique
        ↓
Étape 3
Premiers éléments UI
        ↓
Étape 4
Création de Lysséa
        ↓
Étape 5
Combat automatique
        ↓
...
```

---

# 1. Créer le dossier du projet

Crée par exemple :

```text
E:\developpement\lua\lunalasta_incremental_tuto
```

Pour cette reconstruction, ne modifie pas directement la v0.3.

Nous aurons deux projets :

```text
lunalasta_incremental_v03
```

Cette version reste notre **référence finale**.

Et :

```text
lunalasta_incremental_tuto
```

C'est le projet que nous reconstruisons ensemble.

### PowerShell

```powershell
mkdir E:\developpement\lua\lunalasta_incremental_tuto
cd E:\developpement\lua\lunalasta_incremental_tuto
```

Pour le moment, le dossier est vide :

```text
lunalasta_incremental_tuto/
```

> [!TIP]
> Garder une version finale séparée est très pratique : tu peux comparer ton code au résultat attendu sans risquer de casser la version fonctionnelle.

---

# 2. Créer `main.lua`

Crée :

```text
lunalasta_incremental_tuto/
└── main.lua
```

Dans VS Code, ajoute :

```lua
function love.load()
    love.window.setTitle("Lunalasta - Incremental")
end

function love.update(dt)

end

function love.draw()
    love.graphics.print(
        "Bienvenue dans Lunalasta",
        50,
        50
    )
end
```

C'est déjà un programme LÖVE2D fonctionnel.

---

# 3. Comprendre `love.load()`

```lua
function love.load()

end
```

`love.load()` est appelée **une seule fois lorsque le jeu démarre**.

```text
Lancement du jeu
       ↓
love.load()
       ↓
Initialisation
```

Nous l'utiliserons plus tard pour créer ou charger :

- les personnages ;
- les images ;
- les sons ;
- les polices ;
- les ennemis ;
- les boutons ;
- les variables du jeu.

Pour l'instant :

```lua
function love.load()
    love.window.setTitle("Lunalasta - Incremental")
end
```

`love.window.setTitle()` change le titre de la fenêtre.

Résultat :

```text
Lunalasta - Incremental
```

---

# 4. Comprendre `love.update(dt)`

```lua
function love.update(dt)

end
```

Cette fonction est appelée continuellement par LÖVE.

Elle servira à calculer :

- les déplacements ;
- les attaques ;
- les cooldowns ;
- la régénération de mana ;
- l'IA ;
- les animations ;
- les effets temporaires.

Exemples futurs :

```lua
mana = mana + manaRegen * dt
```

ou :

```lua
attackTimer = attackTimer + dt
```

---

# 5. Que représente `dt` ?

`dt` signifie :

```text
delta time
```

C'est le temps écoulé depuis la dernière image.

À environ 60 FPS :

```text
dt ≈ 0.016 seconde
```

Supposons que nous voulions régénérer :

```text
10 mana / seconde
```

Cette version est incorrecte :

```lua
mana = mana + 10
```

Elle ajoute 10 points **à chaque frame**.

À 60 FPS :

```text
10 × 60 = 600 mana/seconde
```

La bonne version est :

```lua
mana = mana + 10 * dt
```

Si :

```text
dt = 0.016
```

alors :

```text
10 × 0.016 = 0.16
```

Environ 60 fois par seconde :

```text
0.16 × 60 ≈ 10
```

Nous obtenons donc bien environ :

```text
10 mana/seconde
```

> [!IMPORTANT]
> `dt` sera une notion centrale du jeu : attaques automatiques, cooldowns, buffs, debuffs, animations et régénération utilisent tous cette logique.

---

# 6. Comprendre `love.draw()`

```lua
function love.draw()

end
```

Cette fonction sert à **dessiner le jeu**.

La boucle générale ressemble à :

```text
update
 ↓
draw
 ↓
update
 ↓
draw
 ↓
update
 ↓
draw
```

Notre premier affichage :

```lua
function love.draw()
    love.graphics.print(
        "Bienvenue dans Lunalasta",
        50,
        50
    )
end
```

---

# 7. Comprendre `love.graphics.print()`

La fonction :

```lua
love.graphics.print()
```

permet d'afficher du texte.

Sa forme simple :

```lua
love.graphics.print(
    texte,
    x,
    y
)
```

Exemple :

```lua
love.graphics.print(
    "Bienvenue dans Lunalasta",
    50,
    50
)
```

Cela signifie :

```text
texte = Bienvenue dans Lunalasta
x = 50 pixels depuis la gauche
y = 50 pixels depuis le haut
```

### Repère LÖVE2D

```text
(0,0)
┌────────────────────────────────────► X
│
│
│
│
│
▼
Y
```

Donc :

```text
X augmente → vers la droite
Y augmente → vers le bas
```

---

# 8. Premier lancement

Dans PowerShell :

```powershell
cd E:\developpement\lua\lunalasta_incremental_tuto
```

Puis :

```powershell
& "C:\Program Files\LOVE\love.exe" .
```

Le `.` final signifie :

> Lance LÖVE2D en utilisant le dossier courant comme projet.

### Résultat attendu

```text
┌──────────────────────────────────────────────┐
│ Lunalasta - Incremental                      │
├──────────────────────────────────────────────┤
│                                              │
│    Bienvenue dans Lunalasta                  │
│                                              │
│                                              │
└──────────────────────────────────────────────┘
```

Le fond noir est normal à ce stade.

---

# 9. Ajouter `conf.lua`

Crée :

```text
lunalasta_incremental_tuto/
├── main.lua
└── conf.lua
```

Contenu :

```lua
function love.conf(t)

    t.identity = "lunalasta_incremental_tuto"

    t.version = "11.5"

    t.window.title = "Lunalasta - Incremental"

    t.window.width = 1280
    t.window.height = 720

    t.window.resizable = true

    t.window.minwidth = 960
    t.window.minheight = 540

    t.window.vsync = 1

end
```

---

# 10. Comprendre `conf.lua`

`conf.lua` est lu avant le démarrage réel du jeu.

```text
Lancement
   ↓
conf.lua
   ↓
configuration
   ↓
main.lua
   ↓
love.load()
   ↓
jeu
```

## Résolution

```lua
t.window.width = 1280
t.window.height = 720
```

Nous utilisons :

```text
1280 × 720
```

soit un format :

```text
16:9
```

Cette résolution servira de référence pour notre future interface.

## Fenêtre redimensionnable

```lua
t.window.resizable = true
```

Avec une taille minimale :

```lua
t.window.minwidth = 960
t.window.minheight = 540
```

## Identity

```lua
t.identity = "lunalasta_incremental_tuto"
```

Cette valeur servira plus tard pour les sauvegardes de :

- progression ;
- éclats lunaires ;
- niveaux ;
- améliorations ;
- paramètres.

## Version

```lua
t.version = "11.5"
```

Nous indiquons la version de LÖVE ciblée.

## VSync

```lua
t.window.vsync = 1
```

Pour le moment, retiens simplement :

> VSync = affichage généralement plus propre.

---

# 11. Tester `love.update()` avec un timer

Ajoute tout en haut de `main.lua` :

```lua
local timer = 0
```

Puis :

```lua
function love.update(dt)
    timer = timer + dt
end
```

Dans `love.draw()` :

```lua
love.graphics.print(
    "Temps : " .. math.floor(timer),
    50,
    110
)
```

### `main.lua` complet

```lua
local timer = 0


function love.load()

    love.window.setTitle("Lunalasta - Incremental")

end


function love.update(dt)

    timer = timer + dt

end


function love.draw()

    love.graphics.print(
        "Lunalasta",
        50,
        50
    )

    love.graphics.print(
        "Prototype incremental",
        50,
        80
    )

    love.graphics.print(
        "Temps : " .. math.floor(timer),
        50,
        110
    )

end
```

### Pourquoi ce timer est important

Plus tard :

```lua
attackTimer = attackTimer + dt
```

permettra de gérer les attaques.

```lua
cooldown = cooldown - dt
```

gérera les sorts.

```lua
blessingTimer = blessingTimer - dt
```

gérera la Bénédiction.

```lua
frostTimer = frostTimer - dt
```

gérera le Gel.

Le timer de cette étape est donc déjà une vraie notion de game development.

---

# 12. Exercices

## Exercice 1 — Déplacer le timer

Essaie :

```lua
love.graphics.print(
    "Temps : " .. math.floor(timer),
    500,
    300
)
```

Objectif :

```text
X = horizontal
Y = vertical
```

---

## Exercice 2 — Ajouter du mana

Ajoute :

```lua
local mana = 100
```

Puis :

```lua
love.graphics.print(
    "Mana : " .. mana,
    50,
    140
)
```

Résultat attendu :

```text
Lunalasta
Prototype incremental

Temps : 12
Mana : 100
```

> [!WARNING]
> Ne fais pas encore évoluer le mana. Nous le construirons proprement dans une étape dédiée.

---

# 13. Arborescence finale

À la fin de cette étape :

```text
lunalasta_incremental_tuto/
│
├── main.lua
│
└── conf.lua
```

Nous n'avons pas encore besoin de :

```text
src/
data/
assets/
```

Ils seront ajoutés progressivement lorsqu'ils deviendront utiles.

---

# 14. Ce qu'il faut retenir

| Élément | Rôle |
|---|---|
| `love.load()` | Initialisation, appelée une seule fois |
| `love.update(dt)` | Logique du jeu, appelée continuellement |
| `love.draw()` | Affichage, appelé continuellement |
| `dt` | Temps écoulé depuis la frame précédente |
| `conf.lua` | Configuration du projet et de la fenêtre |

### Boucle générale

```text
          Lancement du jeu
                 │
                 ▼
             conf.lua
                 │
                 ▼
           configuration
                 │
                 ▼
            love.load()
                 │
                 ▼
       ┌───────────────────┐
       │                   │
       ▼                   │
 love.update(dt)           │
       │                   │
       ▼                   │
   love.draw()             │
       │                   │
       └───────────────────┘
```

---

# 15. Validation de l'étape 1

Avant de continuer :

- [ ] la fenêtre LÖVE2D s'ouvre ;
- [ ] son titre est `Lunalasta - Incremental` ;
- [ ] `Lunalasta` apparaît à l'écran ;
- [ ] le compteur `Temps` augmente chaque seconde.

![alt text](image.png)

> [!TIP]
> Si ces quatre points sont validés, **Reconstruction — Étape 1 est terminée**.

---

# 🔜 Étape suivante

## Reconstruction — Étape 2 : créer le thème graphique de Lunalasta

Nous créerons :

```text
src/
└── theme.lua
```

Puis :

```lua
Theme.colors = {
    background = {...},
    panel = {...},
    text = {...},
    blue = {...},
    green = {...}
}
```

Nous verrons notamment :

- les tables Lua ;
- `require()` ;
- la centralisation des couleurs ;
- `love.graphics.setBackgroundColor()` ;
- la première identité visuelle lunaire et glacée du projet.

---

⬅️ [[Retour à l'accueil|Home]]
