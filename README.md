# Bunpo Quest (PWA)

Fichiers : `index.html`, `manifest.webmanifest`, `sw.js`, 4 icônes PNG et `mascot.png`. Rien à compiler.

## Publier sur GitHub Pages
1. Sur github.com : **New repository** → nom `bunpo-quest` → Public → Create.
2. **Add file → Upload files** : glisse TOUS les fichiers de ce dossier (à la racine du dépôt) → Commit.
3. **Settings → Pages** → Source : *Deploy from a branch* → Branch : `main` / `/ (root)` → Save.
4. Après 1 à 2 minutes : `https://TON-PSEUDO.github.io/bunpo-quest/`

## Installer sur iPad / iPhone
Ouvre l’adresse dans **Safari** → Partager → **Sur l’écran d’accueil**.
Android / Chrome : menu ⋮ → **Installer l’application**.

## Hors-ligne
Ouvre l’app une fois avec du réseau (elle met l’app et la bibliothèque Excel en cache). Ensuite elle marche sans connexion.

## Mettre à jour
Remplace `index.html` sur GitHub, puis change `bunpo-quest-v2` en `bunpo-quest-v3` dans `sw.js`. Sinon les appareils gardent l’ancienne version.

## Données
Tes points et ta progression sont dans le localStorage de l’appareil : ils ne sont pas partagés entre iPad et téléphone. Utilise « Données » pour copier une sauvegarde.
