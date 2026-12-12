# BMW Drive 3D 🚗

Un visualiseur de voitures 3D dans le navigateur, façon configurateur de salon automobile :
tu choisis ton modèle **BMW M**, tu changes les couleurs, et tu tournes autour de la voiture
pour la regarder sous tous les angles.

> ⚠️ **Projet de fan, non affilié à BMW.** Les modèles 3D sont **stylisés et non officiels**
> (aucun fichier ni logo BMW n'est utilisé). Les noms de modèles et les caractéristiques
> sont donnés à titre d'information, d'après les données publiques du constructeur pour des
> versions récentes ; ils peuvent varier selon l'année, le marché et les options.

## Les modèles

| Modèle | Carrosserie | Puissance | 0 à 100 km/h | Vitesse max |
|---|---|---|---|---|
| BMW M2 (G87) | Coupé | 480 ch | 4,0 s | 250 km/h (285 pack M Driver) |
| BMW M3 (G80) | Berline | 480 ch | 4,2 s | 250 km/h |
| BMW M4 (G82) | Coupé | 480 ch | 4,2 s | 250 km/h |
| BMW M4 Competition M xDrive (G82) | Coupé | 530 ch | 3,5 s | 250 km/h (290 pack M Driver) |
| BMW M5 (G90) | Berline hybride | 727 ch | 3,5 s | 250 km/h (305 pack M Driver) |
| BMW M8 Competition (F92) | Coupé | 625 ch | 3,2 s | 250 km/h (305 pack M Driver) |
| BMW X5 M Competition (F95) | SUV | 625 ch | 3,9 s | 250 km/h (285 pack M Driver) |
| BMW X6 M Competition (F96) | SUV coupé | 625 ch | 3,9 s | 250 km/h (285 pack M Driver) |
| BMW XM Label (G09) | SUV hybride | 748 ch | 3,8 s | 250 km/h (290 pack M Driver) |
| BMW i4 M50 | Gran Coupé électrique | 544 ch | 3,9 s | 225 km/h |
| BMW iX M60 | SUV électrique | 619 ch | 3,8 s | 250 km/h |

Chaque modèle a sa propre silhouette 3D (coupé, berline, SUV, SUV coupé, électrique)
et sa fiche technique affichée dans l'application.

## Fonctionnalités

- 🏎️ **11 modèles M** à choisir en un tap, fiche technique à l'écran
- 🎨 **12 couleurs de carrosserie** métallisées, **4 couleurs de jantes**, **3 teintes de vitres**
- 🔄 **Rotation libre** tactile ou souris, zoom pincement/molette, rotation automatique
- 📷 **Vues prédéfinies** : 3/4 avant, avant, profil, arrière, dessus, intérieur
- 💡 **Phares allumables** avec vrais faisceaux lumineux
- 🚪 **Portes ouvrantes** animées
- 📸 **Photo PNG** du rendu à télécharger
- 🏁 Studio propre : podium, anneau lumineux, ombres, reflets

## Comment lancer

### Option 1 : GitHub Pages (recommandé)

1. Va dans l'onglet **Settings** du dépôt
2. Clique sur **Pages** dans le menu de gauche
3. Dans **Branch**, choisis `main` puis clique sur **Save**
4. Après une minute, le site est en ligne à l'adresse indiquée par GitHub

### Option 2 : en local

Télécharge `index.html` et ouvre-le dans ton navigateur. C'est tout :
un seul fichier, aucune installation (connexion internet requise pour la librairie 3D).

## Mode d'emploi

1. **Choisis un modèle** dans la barre en haut (M2, M4 Competition, XM…)
2. **Glisse** sur l'écran pour tourner autour, **pince** ou **molette** pour zoomer
3. **Change la couleur** de la carrosserie, des jantes et des vitres en bas
4. Essaie les **vues** toutes prêtes, dont la vue **Intérieur**
5. Allume les **phares**, ouvre les **portes**, puis prends une **photo PNG**

## Technique

- Un seul fichier `index.html` autonome
- [Three.js](https://threejs.org/) (CDN) pour la 3D, voitures construites en code
  (profils extrudés, matériaux physiques, ombres douces)
- Interface en français, pensée pour mobile et PC

## Idées d'améliorations

- [ ] Plus de modèles (M3 Touring, M5 Touring, i5 M60, X3 M…)
- [ ] Choix du décor (ville de nuit, montagne, circuit)
- [ ] Intérieur plus détaillé avec choix de sellerie
- [ ] Mode « conduite » : la voiture roule sur une route
- [ ] Comparateur de deux modèles côte à côte
