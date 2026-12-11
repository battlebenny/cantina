# FIXES

```text
Problèmes rencontrés et corrections apportées depuis le commit `a25399d` (initial commit).
```

## 1. Les marges de la page sont nulles.

- Cause: Le reset du menu.css surcharge les `margin` et `padding` de la page
- Fix: Suppression de la règle `*` dans le CSS menu.css

## 2. Tous les lien sont de la mauvaise couleur et ont un soulignement.

- Cause: La règle `a` du menu.css écrase le style de tous les liens.
- Fix: Suppression de la règle `a` dans le CSS menu.css

## 3. Le style du titre de la section Features n'a pas la bonne couleur ni police.

- Cause: La règle `h2` du menu.css n'est pas assez spécifique et écrase le style du titre.
- Fix: Report des propriétés de la règle `h2` dans le CSS menu.css dans la règle `.menu h2`

```text
Problèmes rencontrés et corrections apportées depuis le commit `4484cd5` (feat: add features section).
```

## 4. Dégradé de fond qui ne couvre pas toute la page

- **File :** `index.html` (`<body>` et `<div>` racine)
- **Cause :** la classe `min-h-screen` était appliquée au `<body>`, alors que le dégradé est porté par le `<div>` enfant. Le dégradé s'arrêtait donc à la hauteur du contenu au lieu de couvrir toute la fenêtre.
- **Fix :** `min-h-screen` est déplacé sur le `<div>` qui porte le dégradé. Le `<body>` ne garde que `bg-slate-950`.

## 5. Header sans séparation visuelle avec le contenu

- **File :** `index.html` (`<header>`)
- **Cause :** le header est collant (`sticky`) mais rien ne le distingue du contenu qui défile dessous.
- **Fix :** ajout de la classe `shadow-md`.

## 6. Espacement du logo trop large

- **File :** `index.html` (`<strong>` et badge « M »)
- **Problème :** le `<strong>` avait un padding gauche et droit (`px-3`), et le badge « M » avait une marge droite trop importante (`mr-4`). Le logo paraissait décalé vers la droite et l'écart avec le nom était trop grand.
- **Fix :** `px-3` remplacé par `pr-3` sur le `<strong>`, et `mr-4` remplacé par `mr-2` sur le badge.

## 7. Bouton « See live music » aussi visible que le bouton principal

- **File :** `index.html` (section héro, second bouton)
- **Cause :** le bouton secondaire avait le même fond plein (`bg-slate-700`) que le bouton principal « Reserve a booth ». Il n'y avait donc pas de hiérarchie entre les deux actions.
- **Fix :** fond passé en `bg-transparent` (bouton « fantôme ») et survol ajusté de `hover:bg-slate-800` à `hover:bg-slate-900`.
