# FIXES

## 1. Les marges de la page sont nulles.

- Cause: Le reset du menu.css surcharge les `margin` et `padding` de la page
- Fix: Suppression de la règle `*` dans le CSS menu.css

## 2. Tous les lien sont de la mauvaise couleur et ont un soulignement.

- Cause: La règle `a` du menu.css écrase le style de tous les liens.
- Fix: Suppression de la règle `a` dans le CSS menu.css

## 3. Le style du titre de la section Features n'a pas la bonne couleur ni police.

- Cause: La règle `h2` du menu.css n'est pas assez spécifique et écrase le style du titre.
- Fix: Report des propriétés de la règle `h2` dans le CSS menu.css dans la règle `.menu h2`
