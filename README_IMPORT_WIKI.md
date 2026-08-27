# Installer ces pages dans un GitHub Wiki

GitHub Wiki utilise des fichiers Markdown.

## Méthode simple depuis l'interface GitHub

1. Ouvre ton dépôt GitHub.
2. Clique sur **Wiki**.
3. Crée la première page si le Wiki n'existe pas encore.
4. Copie le contenu de `Home.md` dans la page d'accueil.
5. Crée une nouvelle page nommée `Reconstruction-Etape-1`.
6. Copie le contenu de `Reconstruction-Etape-1.md`.
7. Pour la sidebar, utilise `_Sidebar.md` si tu clones le dépôt Wiki localement.

## Méthode Git

Un Wiki GitHub possède son propre dépôt Git :

```text
https://github.com/UTILISATEUR/DEPOT.wiki.git
```

Exemple :

```powershell
git clone https://github.com/UTILISATEUR/DEPOT.wiki.git
cd DEPOT.wiki
```

Copie ensuite :

```text
Home.md
Reconstruction-Etape-1.md
_Sidebar.md
```

Puis :

```powershell
git add .
git commit -m "docs: add Lunalasta reconstruction step 1"
git push
```

## Convention recommandée pour la suite

```text
Home.md
_Sidebar.md
Reconstruction-Etape-1.md
Reconstruction-Etape-2.md
Reconstruction-Etape-3.md
...
```

Cela permettra de transformer progressivement toute la reconstruction de Lunalasta en documentation GitHub Wiki.
