# Lunalasta Incremental — Wiki de reconstruction

Bienvenue dans le wiki de reconstruction de **Lunalasta Incremental** sous **Lua + LÖVE2D**.

---

## 📚 Partie 1 — Fondations

1. [[Reconstruction - Étape 1|Reconstruction-Etape-1]] — Projet LÖVE2D minimal
2. [[Reconstruction - Étape 2|Reconstruction-Etape-2]] — Thème graphique
3. [[Reconstruction - Étape 3|Reconstruction-Etape-3]] — Composants UI
4. [[Reconstruction - Étape 4|Reconstruction-Etape-4]] — Première entité 2D : Lyséria
5. Reconstruction - Étape 5 — Groupe et positions *(à venir)*

---

## 🎨 Direction graphique

Les personnages et ennemis utilisent des **sprites 2D** issus de spritesheets amenées à évoluer.

L'étape 4 commence avec une seule frame statique via un `Quad`.

Les animations seront ajoutées progressivement dans des étapes dédiées.

---

## ⚔️ Direction du gameplay

```text
ALLIÉES                         ENNEMIS

front                           front
middle                          middle
back                            back

Lyséria : middle/back

Lunalasta :
support
visible
non ciblable
```

La défaite arrivera lorsque toutes les autres alliées seront down.

---

## 🚀 Continuer

➡️ [[Étape 4 — Première entité 2D : Lyséria|Reconstruction-Etape-4]]
