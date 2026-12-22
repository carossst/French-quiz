# Test Your French (dailyfrench.testyourfrench.com) : fiche de passation

État au 22 décembre 2026. Dernier commit `a935c40` du 27 août. Pas de tests GitHub. Ce jour : syntaxe des fichiers JavaScript et validité des fichiers JSON vérifiées ; suite de tests non lancée (elle demande une installation).

## Par où commencer

`README.md`, `config.js` (réglages), `metadata.json` (thèmes et quiz), `redeem-worker/README.md`.

## Lancer

```bash
python3 -m http.server 8000
```

## Tester

```bash
npm install
npm test && npm run format:check
```

## Mettre en ligne

GitHub Pages, domaine dans `CNAME`. Augmenter `APP_VERSION` dans `sw.js` à chaque gros déploiement, sinon les joueurs gardent l'ancien cache.

## Ce qui reste

- La vérification des codes côté serveur est préparée (`redeem-worker/`) mais pas activée : `apiBaseUrl` est vide dans `config.js`.

## Ce qui tourne sans IA

Tout le jeu (statique, hors ligne), le paiement par lien Stripe, les statistiques.

## Pièges

- `style.css` est compilé par Tailwind à partir de `input.css`. Tailwind n'est pas déclaré dans `package.json` : ne pas régénérer le fichier sans comparer le résultat.
- Un nouveau quiz doit être ajouté à `metadata.json`.

## Travailler avec un agent moins fort (local ou Codex)

- Partir de `main` à jour (`git pull`). La propriétaire et d'autres sessions modifient aussi le dépôt.
- Une seule petite tâche à la fois, sur une branche à part, avec une pull request. La propriétaire fusionne.
- Lancer les vérifications avant et après. Si un test casse, annuler le changement plutôt que modifier le test.
- Demander avant tout ce qui dépense, met en ligne, envoie un message ou touche aux données des joueurs.
- Jamais de clé, de mot de passe ou de donnée personnelle dans Git.
