# LEON Studio — univers 3D

**Voir la page en ligne : https://lolodfed.github.io/leon-studio/**

Prototype d'intention pour le site de **LEON Studio**, mon studio de création digitale
(direction artistique, identité de marque, sites web, design UX/UI, motion design).

L'idée : la page d'accueil est une route qui monte vers le studio. En faisant défiler,
on avance dans une scène 3D facettée, du jour à la nuit. Quatre bornes lumineuses
s'allument au passage, une par étape de la méthode (Écouter, Définir, Créer, Livrer).
On entre ensuite dans l'écran du studio pour faire tourner les projets.

## Ce qu'il y a dedans

- **Scène 3D en code**, avec [Three.js](https://threejs.org/) : relief, route, studio vitré, ruban chrome, et un buste sculpté d'après mon portrait.
- **Défilement qui pilote la caméra** et la lumière (ciel du jour vers la nuit).
- **Identité LEON** : noir, blanc, bleu #0033cc, bandes diagonales à 22°, typographie Inter.
- **Accessibilité** : si l'appareil demande moins d'animations, la page reste lisible sans mouvement ;
  sans WebGL, un fond simple prend le relais.
- Un seul fichier HTML, sans outil de construction.

## Lancer en local

Ouvrir `index.html` via un petit serveur local, par exemple :

```bash
npx serve .
```

## État

C'est un **prototype** : la scène est générée en code et la sélection de projets est provisoire.
Le site final de LEON Studio est en cours de conception.

## Droits

© 2026 Loïs Rouberol — LEON Studio. Tous droits réservés (code, textes et images).
