# HomeForge 3D 🏠

Un petit logiciel pour **concevoir et visualiser une maison en 3D**, directement dans le navigateur.
Tu places des murs aux vraies dimensions (en mètres), tu ajoutes des fenêtres et des portes à la taille que tu veux, tu meubles les pièces, et tu regardes le résultat en 3D ou en plan vu du dessus.

Projet créé par Léo-Paul, avec l'aide de Jarvis.

## Fonctionnalités

- **Murs réglables** : longueur, hauteur, angle et couleur, en mètres.
- **Fenêtres et portes** posées sur les murs, avec de vrais trous dans le mur : largeur, hauteur et position réglables.
- **10 meubles** à placer et déplacer : canapé, table, chaise, lit, armoire, bureau, meuble TV, cuisine, baignoire, plante.
- **Toit** à deux pentes, qu'on peut afficher ou cacher.
- **Deux vues** : 3D (on tourne autour de la maison) et Plan (vu du dessus, pratique pour placer les meubles).
- **Maison d'exemple** chargée au démarrage pour tester tout de suite.
- **Sauvegarde** dans le navigateur (bouton « Sauvegarder ») : ton projet est rechargé à la prochaine visite.
- **Export JSON** du plan, pour garder ou partager ta maison.
- Fonctionne sur **PC et mobile** (tactile : glisser pour tourner, pincer pour zoomer).

## Comment lancer

### Option 1 : GitHub Pages (le plus simple)

1. Sur GitHub, ouvre les **Settings** du dépôt.
2. Clique sur **Pages** dans le menu de gauche.
3. Dans « Build and deployment », choisis la branche **main** et le dossier **/ (root)**, puis **Save**.
4. Attends une minute, puis ouvre l'adresse indiquée (du type `https://utashigamer-bot.github.io/Home-forge-3D/`).

### Option 2 : en local

Télécharge le fichier `index.html` et ouvre-le avec ton navigateur (double-clic).
Il faut une connexion internet la première fois, car la librairie 3D (Three.js) est chargée depuis un CDN.

## Comment utiliser

1. **Tourner la caméra** : glisse sur le fond. **Zoomer** : molette de la souris, ou pincer sur mobile.
2. **Ajouter un mur** : bouton « + Mur », puis glisse-le à sa place. Clique dessus pour régler sa longueur, sa hauteur, son angle et sa couleur avec les curseurs.
3. **Ajouter une fenêtre ou une porte** : sélectionne d'abord le mur (clique dessus), puis bouton « + Fenêtre » ou « + Porte ». Règle ensuite la largeur, la hauteur et la position sur le mur.
4. **Ajouter un meuble** : clique sur son nom dans le catalogue, puis glisse-le à sa place. Clique dessus pour le faire pivoter.
5. **Toit et vue** : boutons « Toit » et « Vue » pour afficher le toit ou passer en plan vu du dessus.
6. **Supprimer** un élément : clique dessus, puis bouton « Supprimer » dans le panneau Sélection.
7. **Sauvegarder** : bouton « Sauvegarder » (dans le navigateur) ou « Exporter JSON » (télécharge un fichier).
8. **Recommencer** : « Maison d'exemple » recharge la maison de départ, « Tout effacer » part d'un terrain vide.

Astuce : la grille au sol fait **1 carreau = 1 mètre**, pratique pour vérifier les dimensions.

## Technique

- Un seul fichier `index.html` : HTML + CSS + JavaScript.
- Rendu 3D avec [Three.js](https://threejs.org/) chargé via CDN.
- Aucune installation, aucun serveur nécessaire.

## Idées d'améliorations

- Tracer les murs en deux clics (point de départ, point d'arrivée) comme dans les vrais logiciels.
- Plusieurs étages et un escalier.
- Plus de meubles, et des textures (parquet, carrelage, brique).
- Mesures affichées directement sur les murs en 3D.
- Importer un plan JSON exporté.
- Mode visite à la première personne (se promener dans la maison).
- Calcul automatique de la surface de chaque pièce.
