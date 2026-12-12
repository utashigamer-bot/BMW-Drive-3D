# HomeForge 3D 🏠

Un logiciel pour **concevoir une maison** directement dans le navigateur, comme les pros :
tu **dessines le plan** (vu du dessus), puis tu **regardes le résultat en 3D**.

> **Le principe : on modifie en Plan, on regarde en 3D.**
> En ouvrant le logiciel, tu arrives directement sur le plan de ta maison.

Projet créé par Léo-Paul, avec l'aide de Jarvis.

## Fonctionnalités

### 📐 Vue Plan (pour modifier)
- **Tracer des murs** : touche le point de départ, puis le point d'arrivée.
  La longueur s'affiche **en direct, en mètres**, et les murs s'enchaînent.
- **Accrochage intelligent** : les murs s'accrochent à la grille (0,25 m)
  et aux extrémités des autres murs, pour des coins parfaits.
- **Hauteur des murs** réglable (pour chaque mur ou pour les nouveaux).
- **Fenêtres et portes** : touche un mur pour les poser, puis règle leur
  **largeur, hauteur et position**. Glisse-les le long du mur pour les déplacer.
- **12 meubles** à poser et déplacer : canapé, table, chaise, lit, armoire,
  bureau, meuble TV, cuisine, frigo, baignoire, lavabo, plante.
  Pivoter, dupliquer, supprimer en un tap.
- **La base (le terrain)** : largeur, profondeur et sol au choix
  (herbe, béton, bois, carrelage, sable, ardoise).
- **Grille 1 carreau = 1 mètre**, cotes affichées sur chaque mur et sur la base.
- **Annuler / refaire**, suppression de l'élément sélectionné.
- **Sauvegarde automatique** dans le navigateur : tu retrouves ta maison à la prochaine visite.
- **Export / import JSON** pour garder ou partager ton plan.

### 🏠 Vue 3D (pour regarder)
- La maison en 3D avec de **vrais trous** pour les fenêtres (vitres) et les portes,
  les meubles, les ombres et un **toit à deux pentes** qu'on peut afficher ou cacher.
- Tourne autour avec le doigt ou la souris, zoome en pinçant ou avec la molette.
- **Photo PNG** de ta maison à télécharger.

Fonctionne sur **PC et mobile** (iPhone inclus, tout est tactile).

## Comment lancer

### Option 1 : GitHub Pages (le plus simple)
1. Sur GitHub, ouvre les **Settings** du dépôt.
2. Clique sur **Pages** dans le menu de gauche.
3. Dans « Build and deployment », choisis la branche **main** et le dossier **/ (root)**, puis **Save**.
4. Attends une minute, puis ouvre l'adresse indiquée
   (du type `https://utashigamer-bot.github.io/Home-forge-3D/`).

### Option 2 : en local
Télécharge le fichier `index.html` et ouvre-le avec ton navigateur (double-clic).
Il faut une connexion internet, car la librairie 3D (Three.js) est chargée depuis un CDN.

## Comment utiliser

1. **Tu arrives sur le Plan** avec une maison d'exemple. Le bouton **Plan / 3D** en haut
   permet de basculer à tout moment.
2. **Tracer un mur** : outil **🧱 Mur**, touche le départ, touche l'arrivée.
   Recommence pour enchaîner, puis **« ✓ Terminer le mur »**.
3. **Fenêtre / porte** : outil **🪟 Fenêtre** ou **🚪 Porte**, puis touche le mur
   à l'endroit voulu. Règle la taille avec les curseurs du panneau.
4. **Meubles** : outil **🛋️ Meubles**, choisis un meuble, touche le plan pour le poser.
   Ensuite glisse-le pour le déplacer, ou touche-le pour le pivoter / dupliquer / supprimer.
5. **Base et hauteur** : outil **⬜ Base** pour la taille du terrain, le sol,
   la hauteur des murs et le toit.
6. **Sélection** : outil **👆 Sélection**, touche un élément pour le déplacer
   ou changer ses réglages. Les points orange aux bouts d'un mur permettent
   de changer sa longueur. Glisse le fond pour déplacer la vue, pince pour zoomer.
7. **Voir en 3D** : bouton **🏠 3D** en haut. Glisse pour tourner autour de la maison.
8. **Projet** : outil **📁 Projet** pour exporter/importer ton plan en JSON,
   recharger la maison d'exemple ou tout effacer.

Astuce : la grille fait **1 carreau = 1 mètre**, parfait pour vérifier les dimensions.

## Technique

- Un seul fichier `index.html` : HTML + CSS + JavaScript, aucune installation.
- Plan 2D dessiné en canvas, rendu 3D avec [Three.js](https://threejs.org/) via CDN.
- Sauvegarde locale (`localStorage`), export/import JSON.

## Idées d'améliorations

- Pièces reconnues automatiquement avec leur surface (salon, chambre…)
- Étage supplémentaire et escalier
- Couleurs de peinture par pièce, textures de sol
- Mode « visite » à hauteur d'yeux dans la maison
- Partage du plan par un simple lien
