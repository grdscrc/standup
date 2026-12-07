# Stand-upper Simulator

Jeu servi par GitHub Pages sur https://grdscrc.github.io/standup/

- `index.html` : la page du jeu
- `_sass/stand-upper.scss` : la feuille de style, en Sass ; GitHub Pages la compile en `css/style.css` (via `css/style.scss`), sans étape de build
- `js/` : le moteur (`stand-upper-simulator.js`) et un fichier par mini-jeu
- `icons/` : favicon et icône d'écran d'accueil iPhone
- `tests/` : tests unitaires, lancés par `npm test` (`node --test`)

Après une modification des scripts ou de la feuille de style, changer le suffixe `?v=AAAA-MM-JJx` dans `index.html` pour forcer Safari à recharger.

Pour jouer en local, compiler d'abord la feuille de style : `npm run css` (le CSS produit n'est pas versionné).
