# BMW Drive 3D 🚗

Un visualiseur de voitures 3D dans le navigateur, façon configurateur de salon automobile :
tu choisis ton modèle **BMW M**, tu changes les couleurs, tu tournes autour de la voiture
pour la regarder sous tous les angles… puis tu cliques sur **🏁 Conduire** et tu pars
rouler avec dans une petite ville en 3D !

> ⚠️ **Projet de fan, non affilié à BMW.** Les voitures sont de **vrais modèles 3D
> détaillés** créés par des artistes indépendants et partagés sous licence **CC BY 4.0**
> (voir crédits ci-dessous) — ce ne sont pas des fichiers officiels BMW. Les noms de
> modèles et les caractéristiques sont donnés à titre d'information, d'après les données
> publiques du constructeur pour des versions récentes ; ils peuvent varier selon
> l'année, le marché et les options.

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

Chaque modèle affiche un vrai modèle 3D détaillé (fichier GLB) et sa fiche technique.
Quand le modèle exact n'existe pas en licence libre, le modèle BMW le plus proche est
utilisé et c'est indiqué dans l'application et dans le tableau des crédits ci-dessous.
Si un fichier ne charge pas (connexion, CDN), une version stylisée construite en code
s'affiche à la place, le temps du chargement ou en secours.

## Crédits des modèles 3D (CC BY 4.0)

Tous les modèles sont sous licence
[Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) :
réutilisation et redistribution autorisées avec attribution. Merci aux auteurs !

| Emplacement | Modèle 3D affiché | Auteur | Source |
|---|---|---|---|
| M2 | BMW M2 | Manuel Contento | [Sketchfab](https://sketchfab.com/3d-models/none-394feedd0a0742c595917c7b0f6edcad) |
| M3 | BMW M3 Competition Touring G81 | Black Snow | [Sketchfab](https://sketchfab.com/3d-models/e2a4d608b2034e639c7eb6a2ef8dbfa1) |
| M4 | BMW M4 G82 | vecarz | [Sketchfab](https://sketchfab.com/3d-models/none-bdea1df6c22e4efd9b01a52034789fd7) |
| M4 Competition | BMW M4 Competition M Package | SRT Performance | [Sketchfab](https://sketchfab.com/3d-models/bmw-m4-competition-m-package-5c0a2dafb1ad408d9fc9eeef9aee531b) |
| M5 | BMW M5 CS F90 | fvrenbld | Sketchfab (via le dépôt 5krm/m5cs) |
| M8 Competition | BMW M6 Gran Coupé (le plus proche) | Black Snow | [Sketchfab](https://sketchfab.com/3d-models/none-f132152d91dd41bda8ae806ad6e4a5d2) |
| X5 M Competition | BMW X5 M Competition 2020 | David_Holiday | [Sketchfab](https://sketchfab.com/3d-models/9b211d525797457e988c903f67d0b753) |
| X6 M Competition | BMW X6 M Competition | vecarz | [Sketchfab](https://sketchfab.com/3d-models/none-3979a908081948e0971f5a5380b60a0f) |
| XM Label | BMW X7 M60i (grand SUV le plus proche) | Nazh Design | [Sketchfab](https://sketchfab.com/3d-models/05fe5fcdec714aa7b23b226c0aec51ad) |
| i4 M50 | BMW i8 (électrique BMW le plus proche) | vecarz | [Sketchfab](https://sketchfab.com/3d-models/b7108d20560c43e2b0a2d1473b311cfb) |
| iX M60 | BMW X3 2020 (SUV BMW le plus proche) | tonielpro520 | [Sketchfab](https://sketchfab.com/3d-models/5142078aebec406688e19401985050ec) |

Les fichiers GLB sont chargés depuis des CDN publics (jsDelivr / GitHub) qui
redistribuent ces modèles sous la même licence, notamment la bibliothèque
[carros](https://github.com/pedrosoandre/carros) (modèles CC BY uniquement).
**Voitures garées** : citadine, berline, SUV familial, van et utilitaire
léger du **Car Kit de [Kenney](https://kenney.nl/assets/car-kit)**, licence
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) (domaine
public, attribution non requise mais donnée ici par merci). Modèles légers
(~170-240 Ko) instanciés par type avec teintes variées ; repli sur des
voitures simples construites en code si le chargement échoue.

Modifications : mise à l'échelle, recentrage, teinte de carrosserie/jantes/vitres,
éclairage de studio, roues mises sur pivots pour le mode jeu (détection
géométrique et découpage des meshes de roues fusionnés, sans changer l'aspect). Les portes des modèles détaillés ne s'ouvrent pas ; la couleur
ne s'applique pas au X7 (matériau unique texturé).

## Fonctionnalités

- 🏎️ **11 modèles M** à choisir en un tap, fiche technique à l'écran
- 🎨 **12 couleurs de carrosserie** métallisées, **4 couleurs de jantes**, **3 teintes de vitres**
- 🔄 **Rotation libre** tactile ou souris, zoom pincement/molette, rotation automatique
- 📷 **Vues prédéfinies** : 3/4 avant, avant, profil, arrière, dessus, intérieur
- 💡 **Phares allumables** avec vrais faisceaux lumineux
- 🚪 **Portes ouvrantes** animées sur la version stylisée de secours
- 📸 **Photo PNG** du rendu à télécharger
- 🏁 Studio propre : podium, anneau lumineux, ombres, reflets
- 🎮 **Mode jeu** : le bouton **Conduire** fait apparaître la voiture choisie
  (avec sa couleur) dans un **downtown de 880 m de côté** à échelle réaliste —
  boulevard central avec terre-plein planté, avenues de 4 voies, rues
  secondaires, rocade périphérique, gratte-ciel au centre (jusqu'à ~145 m)
  qui décroissent vers les bords, parc, place avec fontaine et obélisque,
  parkings, front de mer au sud, feux de circulation fonctionnels, voitures
  garées, enseignes de commerces fictives — et tu roules librement, avec
  compteur de vitesse, caméra de poursuite (3 vues), collisions et dérive
  au frein à main. Ville **originale construite en code**, inspirée de
  l'ambiance d'un centre-ville type GTA : aucun asset, aucune texture et
  aucune carte de GTA/Rockstar n'est copiée.
  Les **roues tournent et braquent** et la caisse bouge sur ses amortisseurs
  (plongée au freinage, roulis en virage) sur 10 modèles sur 11 ; seul le XM
  (modèle 3D en un seul bloc texturé) roule sans roues animées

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
6. Clique sur **🏁 Conduire** pour rouler en ville avec la voiture choisie

## Mode jeu : les commandes

| Action | PC (clavier) | Mobile |
|---|---|---|
| Accélérer | `Z` / `W` / `↑` | bouton **Gaz** |
| Freiner / marche arrière | `S` / `↓` | bouton **Frein** |
| Tourner | `Q` `D` / `A` `D` / `←` `→` | boutons **◀ ▶** |
| Frein à main (dérive) | `Espace` | bouton **Frein à main** |
| **Turbo** 🔥 (boost + flammes) | `Shift` | bouton **🔥 Turbo** |
| **Démarrer / éteindre le moteur** 🔑 | `E` ou bouton 🔑 | bouton 🔑 **Moteur** |
| **Phares** 💡 (allumés par défaut en jeu) | `L` ou bouton 💡 | bouton 💡 **Phares** |
| Couper le son | `M` ou bouton 🔊 | bouton 🔊 |
| Changer de caméra | `C` ou bouton 📷 | bouton 📷 |
| Respawn | `R` ou bouton ↺ | bouton ↺ |
| Retour au visualiseur | `Échap` ou bouton ✕ | bouton ✕ |

En jeu, tu as aussi :

- 🔊 **Son moteur GRAVE et plein, différent pour chaque véhicule**
  (refait après le retour « on dirait un moucheron » : train d'impulsions
  d'échappement à la fréquence d'allumage, harmoniques basses dominantes,
  filtre plafonné, bruit d'échappement grave, turbo en souffle d'air —
  plus aucun sifflement aigu. Aucun fichier audio, aucun enregistrement :
  tout est généré en direct par WebAudio, inspiré du moteur réel de
  chaque modèle). **M2** : 6 cylindres
  S58 compact et rageur. **M3 / M4** : même S58 avec **boîte manuelle
  6 rapports** (les autres thermiques ont 8 rapports). **M4 Competition** :
  le plus agressif, pops d'échappement à la décélération. **M5** : V8
  hybride, grondement grave + assistance électrique discrète. **M8** : V8
  grave et noble. **X5 M** : V8 de SUV très grave et massif. **X6 M** :
  V8 de SUV coupé plus sportif. **XM** : V8 hybride rechargeable très
  grave, assistance électrique plus présente. **i4 M50** : électrique
  grave et futuriste. **iX M60** : électrique encore plus grave et
  spatial. Pour tous : démarreur au spawn (signal « prêt » doux pour les
  électriques), ralenti vivant, admission et échappement séparés,
  souffle turbo qui monte avec la charge, décharge turbo et pops au
  passage de rapport et quand on relâche l'accélérateur, crissement de
  pneus en drift proportionnel au glissement, vent et bruit de roulement
  qui montent avec la vitesse, souffle du boost, choc contre les
  bâtiments selon la violence, et mixage avec compresseur pour ne jamais
  saturer. Touche `M` ou bouton 🔊 pour couper le son ; rapport et régime
  sont affichés à côté du compteur. ⚠️ Ce sont des sons **synthétisés**,
  pas de vrais enregistrements de moteurs BMW (ceux-là sont protégés)
- 🔑 **Touche `E` : démarrer / éteindre le moteur** (bouton 🔑 **Moteur**
  sur mobile). Au spawn, le moteur est déjà démarré. Éteint : plus de son
  moteur, plus d'accélération ni de turbo, la voiture roule en roue libre
  et s'arrête ; le compteur affiche « 🔴 Moteur éteint — E pour
  démarrer ». En réappuyant sur `E`, le démarreur tourne puis le moteur
  prend (signal « prêt » pour les électriques)
- 🔥 **Turbo** : `Shift` donne un gros coup de puissance (accélération et
  vitesse max relevées, flammes aux échappements, champ de vision élargi).
  La jauge se vide en ~3,5 s et se recharge en ~7 s
- 🗺️ **Minimap** en haut à gauche : routes, bâtiments et ta position en direct
- 🛞 **Physique des pneus refaite (v2)** : modèle bicyclette dynamique +
  **Magic Formula de Pacejka complète** (B-C-D-E, rigidité de dérive par
  essieu, pic d'adhérence puis décrochage progressif), **cercle de
  friction** par essieu (accélérer/freiner et tourner se partagent la même
  adhérence), **transfert de charge** longitudinal et latéral avec
  sensibilité à la charge, **longueur de relaxation** du pneu, direction
  **direction arcade-assistée généreuse à toutes les vitesses** (la voiture
  tourne franchement même à 150 km/h) avec retour au centre, intégration à
  pas fixe 240 Hz indépendante du FPS. **Immobilité totale à l'arrêt**
  (zone morte statique, maintien de frein, aucun creep), arrêt franc au
  freinage, accroche nette en virage à vitesse normale, décrochage
  seulement aux limites (trop de gaz, turbo, frein à main) et récupérable.
  Chaque véhicule a ses réglages : un SUV est plus lourd et plus haut, une
  électrique a le couple immédiat et un centre de gravité bas. Une aide
  douce (façon ESP) garde la conduite fun et contrôlable au clavier et au
  tactile, sans forcer la trajectoire
- ⚙️ **Menu Réglages** (bouton dans le visualiseur et en jeu) : qualité
  graphique **Auto / Très faible / Faible / Moyen / Haut / Ultra**
  (résolution, ombres, bloom/FXAA, distance d'affichage), **reflets
  réglables en %** (0 à 100 %) et **volume en %**. Tes choix sont
  sauvegardés sur l'appareil ; en Auto, la qualité s'adapte toute seule
  au FPS. **Reflets sobres par défaut (35 %)** pour garder une image
  lisible ; le curseur permet de les remonter si tu veux
- 📷 **Caméra de poursuite stable** en virage, avec un léger recul et un
  champ de vision qui s'élargit avec la vitesse et le turbo
- 🌤️ **Graphismes lisibles** : lumière de jour douce, longues ombres,
  ciel dégradé, brouillard léger, **post-traitement discret** — bloom
  léger, antialiasing FXAA, étalonnage sobre et tone mapping ACES.
  Matériaux PBR : tours vitrées peu miroir, asphalte fissuré,
  trottoirs en relief, mer et fontaines animées avec reflets, vitrines
  lumineuses, enseignes qui brillent, nuages qui dérivent, oiseaux
  lointains. Sur la voiture : reflets d'environnement renforcés, **feux
  stop qui s'illuminent au freinage**, **fumée de pneus et traces au sol**
  en drift / frein à main / burnout turbo. Le visualiseur profite du même
  soin (podium et sol très réfléchissants, anneau lumineux).
  Côté technique, comme dans un vrai jeu : **fusion des géométries
  statiques** par matériau, **instancing** (arbres, lampadaires, feux,
  voitures garées…), textures canvas détaillées et partagées (façades avec stores et
  salissures, asphalte avec traces de pneus et fissures, trottoirs,
  herbe, toits, parkings avec taches d'huile, écorce, feuillage, bois,
  pierre, métal — avec relief), **grille spatiale** pour les collisions
  et **qualité adaptative** (mode Auto du menu Réglages) :
  si le FPS chute, le jeu coupe d'abord le bloom, puis réduit les ombres
  et la résolution, et remonte tout seul quand ça va mieux — pensé pour
  rester fluide sur iPhone 11 comme sur PC modeste.
  ⚠️ Honnêtement : ce n'est pas GTA 5 (un jeu de 100 Go fait par des
  centaines de personnes, impossible dans un fichier web sur téléphone),
  mais c'est le maximum de ce que le navigateur et ton appareil permettent
  sans ramer

## Technique

- Un seul fichier `index.html` autonome
- [Three.js](https://threejs.org/) (CDN, modules ES) pour la 3D : GLTFLoader +
  décodeur Meshopt pour les vrais modèles GLB, matériaux physiques PBR,
  ombres douces, environnement PMREM, post-traitement (EffectComposer,
  UnrealBloom, FXAA, étalonnage maison) avec repli en rendu direct si un
  module CDN échoue ;
  voitures stylisées construites en code en secours
- Ville procédurale déterministe (plan généré en données, puis rendu) :
  ~250 bâtiments, 100 feux, ~300 voitures garées et ~900 arbres/palmiers/
  lampadaires pour seulement ~75 draw calls grâce à la fusion de géométries
  et à l'instancing
- Physique des pneus : modèle bicyclette dynamique + Magic Formula de
  Pacejka (B-C-D-E), cercle de friction par essieu, transfert de charge
  longitudinal/latéral, longueur de relaxation, pas fixe 240 Hz —
  références : Pacejka *Tyre and Vehicle Dynamics*, Gillespie
  *Fundamentals of Vehicle Dynamics*, Milliken & Milliken
  *Race Car Vehicle Dynamics*. Testée en Node : immobilité parfaite à
  l'arrêt (déplacement 0,0000 m en 10 s), 0-100 en ~3,2 s (coupé),
  freinage 100→0 en ~35 m, virage à 50 km/h à ~0,98 g sans glisse
  parasite, drift au frein à main contrôlé et récupérable
- Sons 100 % synthèse WebAudio grave (impulsions d'échappement,
  harmoniques basses, bruits filtrés, pops, souffle turbo, pneus, vent)
  avec un profil sonore par véhicule et compresseur de mixage ; aucun
  fichier audio externe. Touche `E` pour démarrer/éteindre le moteur
- Interface en français, pensée pour mobile et PC

## Idées d'améliorations

- [ ] Plus de modèles (M3 Touring, M5 Touring, i5 M60, X3 M…)
- [ ] Choix du décor (ville de nuit, montagne, circuit)
- [ ] Intérieur plus détaillé avec choix de sellerie
- [x] Mode « conduite » : la voiture roule en ville (fait !)
- [ ] Comparateur de deux modèles côte à côte

- Conduite arcade renforcée : freinage très puissant, direction franche à toutes les vitesses, feux arrière rouges (stop renforcé au freinage), phares sans faisceau visible, optimisations de fluidité (minimap 15 i/s, pools réduits, qualité adaptative plus réactive).
