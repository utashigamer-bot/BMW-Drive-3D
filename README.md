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
géométrique et découpage des meshes de roues fusionnés, sans changer l'aspect). La portière conducteur de la M2, M3, M4, M4 Competition, M5, M8, X5 M et iX
s'ouvre vraiment (pièces d'origine du modèle mises sur pivot,
rien d'ajouté) ; sur les autres modèles détaillés, elle ne
s'ouvre pas et le bouton Portes n'apparaît pas ; la couleur
ne s'applique pas au X7 (matériau unique texturé), et les boutons
non applicables sont grisés. Les feux allumés sont ceux du modèle
d'origine, repérés par nom, position et couleur : rien n'est ajouté
sur la carrosserie. Si aucun feu n'est identifiable sur un modèle
(cas du modèle en un seul bloc texturé), aucun feu n'est ajouté.

## Fonctionnalités

- 🏎️ **11 modèles M** à choisir en un tap, fiche technique à l'écran
- 🎨 **12 couleurs de carrosserie** métallisées, **4 couleurs de jantes**, **3 teintes de vitres**
- 🔄 **Rotation libre** tactile ou souris, zoom pincement/molette, rotation automatique
- 📷 **Vues prédéfinies** : 3/4 avant, avant, profil, arrière, dessus, intérieur
- 💡 **Phares et feux arrière d'origine allumables** (émission douce,
  stop rouge franc au freinage sur la petite partie rouge d'origine, éclairage de la route sans faisceau visible)
- 🚪 **Portière conducteur ouvrante** sur la M2, M3, M4, M4 Competition, M5, M8, X5 M et iX (visualiseur et animation F sortir/rentrer avec geste du personnage, fondu et enfoncement au siège) ; X6 M, XM et i4 : portière fusionnée à la carrosserie dans le modèle 3D, elle ne s'ouvre pas ; portes animées sur la version stylisée de secours
- 📸 **Photo PNG** du rendu à télécharger
- 🏁 Studio propre : podium, anneau lumineux, ombres, reflets sobres
  (sans clone-reflet coûteux). Le bouton **🏁 Conduire** est en grand
  **en haut à droite**, et le bouton **🙈 Masquer l'interface** cache
  toute l'interface du visualiseur (titre, modèles, fiche et panneau
  du bas) pour voir la voiture en plein écran — Conduire reste
  visible, **👁 Afficher l'interface** la fait revenir
- 🎮 **Mode jeu** : le bouton **Conduire** fait apparaître la voiture choisie
  (avec sa couleur) dans un **downtown de 880 m de côté** à échelle réaliste —
  boulevard central avec terre-plein planté, avenues de 4 voies, rues
  secondaires, rocade périphérique, gratte-ciel au centre (jusqu'à ~145 m)
  qui décroissent vers les bords, parc, place avec fontaine et obélisque,
  parkings, front de mer au sud, feux de circulation fonctionnels, voitures
  garées, enseignes de commerces fictives — et tu roules librement, avec
  compteur de vitesse, caméra de poursuite (6 vues dont verrouillée proche et libre souris), quartiers résidentiels avec maisons et jardins où l'on peut entrer, boîte manuelle à embrayage, collisions qui glissent le long des murs et dérive
  au frein à main. Ville **originale construite en code**, inspirée de
  l'ambiance d'un centre-ville type GTA : aucun asset, aucune texture et
  aucune carte de GTA/Rockstar n'est copiée.
  **Campagne détaillée (version 2026.12.13-1)** : map de **1 760 m de
  côté** — autour de la ville (nord, est, ouest ; la mer reste au sud),
  **relief roulable** (collines et vallons que la voiture monte et
  descend pour de vrai, suspension par roue), **chemins de terre
  courbes** avec ornières, bords herbeux et cailloux, champs avec
  sillons, rangées de cultures, blé et prairies fleuries, clôtures
  en bois, haies, buissons, rochers, herbes hautes et fleurs,
  8 fermes détaillées (grange à porte en croix, maison, silo,
  enclos, tracteur garé, caisses et tonneaux), un **ruisseau au
  nord franchi par des ponts en bois**, poteaux électriques avec
  fils, panneaux directionnels, un moulin à vent et un étang.
  **Routes de campagne** asphaltées en prolongeant le boulevard vers
  le nord et l'avenue centrale vers l'est/ouest ; les chemins de
  terre bouclent autour de la ville (adhérence réduite, poussière
  légère) et des pistes rejoignent les fermes. La mini-carte montre
  champs, ruisseau, chemins, fermes et la limite de map (haie au
  bord, pas de chute dans le vide). Géométries fusionnées/instanciées
  pour rester fluide sur petit PC et téléphone.
  **Caméra collines (version 2026.12.13-2)** : toutes les vues de
  poursuite (loin, proche, haute, verrouillée, libre) suivent la
  hauteur réelle de la voiture et restent toujours au-dessus du
  terrain, montée rapide et descente douce dans les pentes — fini
  la caméra qui passait sous les collines. Vue capot inchangée.
  **Plongée de freinage réaliste (version 2026.12.13-2)** : petite
  plongée ferme façon sport au freinage (et léger cabrage au gaz,
  roulis contenu en virage), roues toujours posées sur leur sol,
  jamais sous le terrain, même en pente.
  **Maisons détaillées (version 2026.12.13-3)** : les maisons des
  quartiers résidentiels et les maisons de ferme sont refaites en
  code très détaillé (pas de modèle externe ajouté, pour garder le
  chargement léger) : murs texturés crépi/brique/pierre, toit en
  tuiles avec débord, faîtière, gouttières et lucarnes, fenêtres à
  cadres et croisillons avec volets colorés et jardinières fleuries,
  porte avec porche sur poteaux et lanterne, garage rainuré à
  hublots, haies, fleurs, boîte aux lettres, fenêtres éclairées la
  nuit. Portails ouverts et entrée en voiture inchangés, immeubles
  de la ville inchangés.
  **Rétroviseurs rabattables (version 2026.12.13-4)** : éteindre le
  moteur avec R verrouille la voiture comme une vraie : les
  rétroviseurs DÉJÀ présents dans le modèle se rabattent en douceur
  contre la porte (environ 0,8 s), petit bruit de verrouillage et
  un flash orange des optiques existantes. Redémarrer avec R les
  déploie avec un double flash. Aucun rétroviseur n'est ajouté sur
  la carrosserie : sur les modèles détaillés, les triangles
  existants du rétro sont découpés des meshes fusionnés et mis sur
  un pivot à sa base (vérifié sur les 11 modèles : géométrie
  déployée identique, aucun triangle perdu). Au spawn moteur
  allumé et à la sortie du mode Conduire, rétros déployés.
  **Pneus réalistes + manette (version 2026.12.13-5)** : chaque roue
  tourne à la vitesse réelle de son pneu (vitesse au sol au point de
  contact, lacet et braquage compris, divisée par son rayon) —
  patinage arrière au démarrage/turbo, quasi-blocage au frein à main,
  début de blocage contenu par l'ABS au freinage très fort, sens
  correct en marche arrière, roues avant en géométrie d'Ackermann
  (l'intérieure braque plus que l'extérieure). Dans les collines de
  la campagne, la caisse suit le relief de près et le débattement de
  chaque roue est résolu exactement : les pneus restent posés sur
  leur sol et alignés avec la voiture, ils ne se lèvent plus.
  **Petite fumée de pneus** discrète et plafonnée (opacité faible,
  dissipation rapide, nombre de particules limité) uniquement au
  freinage très fort, au patinage fort, au frein à main et en drift
  franc — rien en conduite normale, jamais de mur de fumée.
  **Manette** (Gamepad API, en plus du clavier et du tactile qui ne
  changent pas) : stick gauche direction analogique, **RT** gaz,
  **LT** frein, **A** turbo/embrayage, **B** frein à main, **X/Y**
  ou **LB/RB** rapports −/+, **LB+RB** cycle boîte
  auto/manuel/semi-auto, **Start** pause, **Back** respawn, **R3**
  caméra, **L3** regarder derrière, **croix haut** moteur (maintenir
  = démarreur), **croix bas** klaxon, **croix gauche/droite**
  clignotants, **stick droit** caméra libre (vue 6). En manuel,
  **A maintenu** = embrayage, puis **X/Y** ou **LB/RB** rapports.
  Dans le visualiseur : A/Start conduit, stick orbite, RT/LT zoom.
  Message à la connexion, vibrations légères (choc, calage) si la
  manette les supporte.
  **Corrections ciblées (version 2026.12.13-6)** : en boîte
  manuelle à la manette, **A maintenu** (embrayage) + **X/Y** ou
  **LB/RB** passe enfin les rapports ; pendant l'écran de
  chargement, la conduite est **gelée** (clavier, tactile et
  manette, plus d'accélération à l'aveugle) ; les **troncs
  d'arbres sont solides** en ville et en campagne (collider
  circulaire au vrai rayon du tronc, on glisse le long, aucun
  blocage invisible plus large que l'arbre — lampadaires, feux,
  bancs et voitures de parking restent traversables) ; plein
  d'essence seulement **vraiment arrêté** dans la zone jaune et
  message station seulement arrêté ou dans la zone ; turbo qui ne
  se vide plus au freinage et ne se recharge plus moteur éteint ;
  **fondu météo/ciel** au lieu de changements brutaux, pluie et
  neige qui suivent la voiture après un long trajet ; visualiseur
  qui ne reste plus sombre après une session de nuit ; étiquettes
  Pause/Rotation auto/Masquer l'interface synchronisées ; réglages
  exacts (seul Ultra repart en Auto au redémarrage, reflets
  sauvegardés jusqu'à 100 %, Échap ferme les réglages dans le
  visualiseur) ; aide manette complète (croix gauche/droite,
  stick droit caméra libre) ; message manette connectée en bleu
  (plus en rouge d'erreur) ; braquage visuel plein angle à
  l'arrêt ; moins d'allocations par image dans l'environnement.
  **Missions taxi, signalisation, parkings, toits (version
  2026.12.13-7)** : touche **G** ou bouton **🚕 Taxi** pour démarrer
  / annuler les missions. Un client attend en ville ou en campagne
  (marqueur jaune sur la minimap, flèche + distance en haut de
  l'écran) : arrête-toi à côté, il monte, dépose-le au marqueur
  vert avant la fin du chrono. Récompense selon distance et rapidité,
  argent total sauvegardé,
  missions enchaînées. **Signalisation** : 128 panneaux **STOP**
  aux intersections sans feux et panneaux de **limitation**
  (30 rues, 50 avenues/boulevard, 70 rocade, 80 routes de
  campagne, 30 chemins de terre), limite actuelle affichée en bas
  à droite. **Aucune amende** (retirées en version 2026.12.13-8
  à la demande de Léo-Paul, même en mission) : la signalisation
  est décorative, et les **feux de circulation** ont été refaits
  bien visibles (gros boîtier noir face aux voitures, lampes
  franches, plaque claire) ainsi que les **panneaux STOP et de
  limitation**, plus grands et lumineux. **Menu ℹ️ Info**
  (touche **I**) : toutes les commandes clavier/manette/tactile et
  les règles des missions ; le rappel en bas à gauche est minimal
  et masquable dans Réglages → Affichage. **Vraies places de
  parking** : rangées de places 2,7 × 5,4 m marquées au sol
  (lignes blanches, places handicapées bleues avec symbole,
  flèches de sens et hachures jaunes dans les allées, contours de
  places le long des rues), voitures garées alignées dans leur
  place et solides. **Toits des maisons corrigés** : les triangles
  du toit étaient enroulés à l'envers (normales vers le bas, pans
  invisibles) ; géométrie refaite, tuiles en rangées régulières,
  sous-face de débord et planches de rive propres. Immeubles non
  touchés.
  **Argent, maisons, GPS, frein à main, échappement (version
  2026.12.13-9)** : **porte-monnaie** sauvegardé affiché sous la
  minimap (900 € de départ la première fois). Gains : petit gain
  en **roulant** (14 €/km), missions **taxi** (G), **livraisons
  de colis** fermes ↔ ville (J, mieux payées), **défis** drift /
  200 km/h / lieux découverts. Dépenses : **plein payant** à la
  pompe au prix affiché de la station (plein partiel si pas assez
  d'argent, jamais bloqué définitivement) et **achat de maisons**.
  Certaines maisons résidentielles ont un panneau **À VENDRE**
  avec le prix (environ 1 700 à 7 100 €) : arrêté devant, touche
  **Entrée** ou bouton 🏠 Maison pour acheter (sauvegardé). Maison à
  toi : marqueur 🏠 sur la minimap et au-dessus du toit, **garage
  sectionnel qui s'ouvre tout seul** quand tu te mets devant
  (voiture rentrable dedans, il se referme quand tu t'éloignes),
  et **Entrée devant la porte d'entrée** pour visiter l'**intérieur
  détaillé à pied** (salon, cuisine, chambre, salle de bain,
  bureau, meubles et lumières ; ZQSD marcher, souris regarder,
  Entrée/Échap ressortir ; intérieur chargé seulement pour une maison
  achetée proche). **GPS de mission** : itinéraire restant tracé en
  couleur sur la minimap suivant les routes et chemins, le trait
  déjà parcouru disparaît derrière la voiture comme un vrai GPS,
  prochaine direction + distance en haut de l'écran, recalcul si
  détour, pour le client/colis puis la destination. **Frein à main
  réaliste** : maintenu à l'arrêt avec gaz à fond, la voiture
  n'avance pas (arrière bloqué, moteur qui force, calage possible
  en manuel réaliste sans gaz) ; en roulant il reste l'outil du
  drift. **Échappement visible** : petite fumée aux vraies
  sorties du modèle (plus visible à froid et en forte
  accélération, discrète au ralenti chaud), flammes brèves
  bleu/orange au relâcher/rétrogradage à haut régime sur les
  thermiques sport, rien sur les électriques. **Toits finis** :
  pignons en mur (plus de tuiles sur le triangle), faîtière
  arrondie, bandeaux de rive sous les égouts.
  **Corrections (version 2026.12.13-10)** : fumée et flammes
  d'échappement recalées sur les **vraies sorties mesurées de
  chaque modèle** (la M4 émettait à côté de ses pots, la M3
  depuis ses silencieux) ; maison acheter/rentrer/sortir sur
  **Entrée** au lieu de E, qui reste aux rapports ; mode
  développeur provisoire : solde porté à **1 000 000 €** (migration
  une seule fois, dépenses ensuite conservées, pas de reset) pour
  tester l'achat des maisons ; GPS qui ne
  dessine plus que l'itinéraire restant devant la voiture.
  **Clignotants et touches (version 2026.12.13-11)** : **W**
  clignotant gauche (W ne fait plus avancer, Z reste avancer),
  **C** clignotant droit, **X** warnings, **H** changer de vue,
  **K** klaxon. Les optiques orange existantes du modèle clignotent
  (rien ajouté sur la carrosserie ; pièces « signal » d'origine
  quand le modèle en a, sinon optiques avant/arrière du côté),
  voyants flèches au combiné, tic-tac léger, arrêt auto après le
  virage ou au réappui ; boutons tactiles 🟠◀ ▶🟠 ⚠️ et croix
  gauche/droite de la manette. Exception : le XM, modèle en un
  seul bloc sans optique identifiable, n'a que les voyants du
  combiné et le tic-tac.
  **Carte en grand (version 2026.12.13-12, accès refait en
  2026.12.14-3)** : **depuis le téléphone uniquement** (flèche
  haut → appli **Carte / GPS** ; la touche virgule à côté du N
  n'ouvre plus la carte, plus de bouton carte dans le HUD) — ville,
  campagne et mer en plein écran, 🏷️ maisons à vendre avec prix,
  🏠 maisons achetées, ⛽ stations, flèche de ta voiture. Clique ou
  touche n'importe quel endroit : un **point GPS 📍** est posé,
  itinéraire violet sur la minimap (trait parcouru effacé, recalcul
  si détour, guidage en haut de l'écran), bouton **Effacer le
  point**, Échap referme, jeu en pause carte ouverte.
  **Zoom carte, achat depuis la carte, tic-tac (version
  2026.12.13-13)** : sur la grande carte, **molette** zoom centré
  curseur, **glisser** pour déplacer, **pincement** tactile,
  **double-clic/tap** zoom, boutons **+/−/⌂**, icônes lisibles à
  tous les zooms, clic point GPS précis après zoom. Cliquer une
  maison 🏷️ ouvre un **panneau d'achat** (prix, solde, bouton
  Acheter, bouton GPS vers la maison) ; l'achat depuis la carte
  déduit et sauvegarde comme devant la maison avec Entrée. Maison
  déjà achetée : panneau « Ta maison » + GPS. Le **tic-tac des
  clignotants** est rendu clairement audible (clic dès l'appui,
  volume réglable et touche M respectés).
  **Personnage à pied, garage et maison façon GTA (version
  2026.12.13-14)** : touche **F** (ou bouton 🚶 Sortir, bouton
  tactile, **Y** à la manette en auto à l'arrêt) pour **sortir de
  la voiture** à l'arrêt et y rentrer quand tu es à côté ; le
  plein écran passe sur **O**. Tu incarnes un homme en **costume
  cravate et lunettes de soleil** (comme Jarvis en mode pro, sans
  casque), articulations complètes (hanches, genoux, chevilles,
  épaules, coudes, cou), **marche fluide** bras en opposition,
  **Shift pour courir**, respiration au repos, caméra troisième
  personne douce à la souris/au doigt/au stick droit, collisions
  bâtiments/arbres/voitures, trottoirs et collines suivis.
  **Version 2026.12.13-15** : le personnage en code est remplacé
  par un **vrai modèle humain animé** (MakeHuman, licence CC0,
  tenue bleu nuit, cheveux, lunettes de soleil et cravate
  ajoutés ; marche en capture de mouvement CMU, course et repos
  animés, ~35 000 triangles, chargé en arrière-plan). Correctifs
  crash/perf près des maisons : l'intérieur n'est plus construit
  ni affiché en approchant en voiture (seulement pendant le fondu
  d'entrée), et ses lumières ponctuelles sont supprimées (elles
  forçaient la recompilation de tous les shaders = freeze).
  Les portes des vrais modèles 3D n'étant pas séparables, rien
  n'est ajouté ni découpé sur la carrosserie : le personnage
  descend à côté de la voiture (porte animée seulement sur le
  modèle stylisé de secours). **Garage** : rentre doucement dans
  le garage de ta maison achetée, **petite cinématique** (la
  voiture se gare, la porte se referme, fondu), puis tu es **à
  pied dans le garage** : sors à pied (la porte s'ouvre quand tu
  approches) ou reprends la voiture avec F. **Maison façon
  GTA** : **Entrée** devant la porte (ou depuis le garage) =
  fondu vers un **intérieur séparé** (la map extérieure est
  déchargée de l'affichage), salon, cuisine, chambre, salle de
  bain, bureau et garage meublés, à visiter avec le personnage
  en troisième personne ; **Entrée/Échap** ressort à pied devant
  la porte, map extérieure rechargée, **voiture retrouvée où tu
  l'as garée**. Achat de maison possible aussi à pied.
  **Version 2026.12.13-16 (correctif crash sortie de voiture)** :
  en -14/-15, sortir de la voiture (F) figeait/crashait l'onglet
  dès la première image de marche. Cause exacte : dans la
  recherche des collisions du personnage, la borne de boucle
  était `iz<=iz+1` (toujours vraie) au lieu de `iz<=gz+1` —
  boucle infinie. Corrigée (+ garde positions non finies) ;
  scénario complet re-testé en simulation du code réel : sortie
  F, marche, rentrée F, achat maison, intérieur, sortie, garage.
  Le HUD conduite affiche aussi la bonne version (v2026.12.13-16).
  **Version 2026.12.13-17 (personnage et maison refaits)** :
  nouveau personnage **Business Man de Quaternius** (Ultimate
  Modular Men, **CC0**) : vrai costume, cravate, cheveux,
  lunettes de soleil ajoutées, seulement ~6 600 triangles et
  1,5 Mo (4x plus léger que l'ancien). Locomotion refaite
  selon les méthodes pro : **blend idle/marche/course par la
  vitesse**, **animation synchronisée au sol** (vitesse
  naturelle des clips mesurée : marche 1,26 m/s, course
  2,44 m/s ; timeScale = vitesse réelle / vitesse du clip,
  les pieds ne patinent plus), accélération/décélération
  limitées, virages en arc, caméra indépendante du framerate.
  Maison : **textures procédurales** (parquet, carrelage,
  béton, tapis), plinthes, plafonniers, cadres, plantes et
  détails de finition fusionnés par matériau, **éclairage
  intérieur chaud** sans nouvelle lumière (aucun shader
  recompilé), intérieur toujours construit seulement pendant
  le fondu d'entrée.
  **Version 2026.12.13-18 (test réel corrigé + maison première
  personne)** : personnage **pieds posés au sol** (semelles
  mesurées sur le modèle, ombre de contact), **foulée
  synchronisée à la distance** avec marche/course en phase
  (bras qui balancent, plus de glissement ni de jambes droites),
  sortie/rentrée voiture sans tête à travers le toit ;
  **portrait téléphone** plein écran réel (zone visible suivie,
  minimap toujours visible, HUD sans chevauchement) ; **GPS
  cohérent** (distance totale le long de la route, manœuvre
  jamais supérieure au total, « fais demi-tour » quand la route
  part derrière) ; **météo et heure adoucies** (cycle jour/nuit
  d'environ 24 minutes, météo auto toutes les 4 à 7 minutes
  surtout soleil/nuages, brouillard moins opaque, réglages
  Jour/Soleil appliqués immédiatement) ; **piliers de portail
  hors de l'allée du garage** (ouverture centrée sur l'allée).
  Maison : **première personne** (souris/doigt regarder, ZQSD
  marcher), **meubles réorganisés par pièce et solides**,
  **vraies fenêtres** avec vitres transparentes sur jardin,
  arbres et ciel jour/nuit, **lit utilisable** : près du lit,
  Entrée pour **dormir jusqu'au matin** (réveil dans la
  chambre, réglages d'heure forcés respectés).
  **Version 2026.12.13-19 (garage visible porte ouverte)** :
  le « cadre » de la porte de garage des maisons à vendre
  était un panneau plein derrière les lames animées — porte
  ouverte, il restait un mur et on ne voyait pas la voiture
  garée dedans. Remplacé par de vrais montants + linteau,
  soubassement segmenté autour de l'ouverture, et coque du
  garage (cloisons + dalle alignées sur l'intérieur) toujours
  dessinée : porte ouverte, on voit l'intérieur du garage et
  la voiture depuis l'allée ; porte fermée, fermée proprement,
  animation et collisions inchangées.
  **Version 2026.12.14-25 (Lots 2B + 3A)** :
  panneaux d'autoroute et enseignes des bâtiments
  utiles à 75 % de résolution (mémoire GPU
  allégée, texte net à distance normale) ;
  intérieurs des maisons : échelle de texture par
  mètre (parquet, carrelage, béton, enduit des
  murs et du plafond à échelle cohérente),
  chambranles de portes décalés (fin des
  vibrations), porte d'entrée à vraie ouverture
  vitrée avec cadre, plinthes recalées et corniche
  blanche, petits recalages (tapis, chaises,
  plaid, carrelage bain, tablettes garage).
  Voitures jouables et obstacles intérieurs non
  touchés.
  **Version 2026.12.14-24 (Lots 1b + 2A)** :
  priorités d'affichage affinées (champs, chemins,
  routes de campagne, raccords et gravier de
  l'autoroute), marche et niveleur de l'entrepôt et
  bandeau lumineux de l'hôtel recalés ; textures
  partagées pour les panneaux d'autoroute
  « limit »/« entry », les enseignes des bâtiments
  utiles et le marqueur 🏠 des maisons achetées
  (moins de mémoire, rendu identique). Voitures
  jouables non touchées.
  **Version 2026.12.14-23 (Lot 1 : fin des plaques
  qui vibrent)** : priorités d'affichage
  (`polygonOffset`) sur bordures, dalle du parking,
  sol lointain, tablier/bretelles/gravier de
  l'autoroute, raccords du Pont de la Mer, champs,
  chemins et routes de campagne, marquages du port ;
  place 432 du parking réparée (symbole handicapé
  sorti de l'atlas des numéros dans sa propre
  texture) ; vitre et poignée de la porte d'entrée
  des maisons décalées de 5 mm. Hauteurs de conduite
  inchangées, voitures jouables non touchées.
  **Version 2026.12.14-22 (correction urgente monde
  blanc)** : les coques du port ajoutées en -19
  (cargo et voiliers, `ExtrudeGeometry` non indexées)
  faisaient planter la fusion des géométries
  (`g.index.count` sur null) : le monde ne se générait
  plus et le mode conduite refusait de démarrer.
  `batchAdd` indexe maintenant toute géométrie non
  indexée (et garantit normales/UV), au centre, pour
  toutes les zones. Rien d'autre changé.
  **Version 2026.12.14-21 (autoroute périphérique en
  hauteur)** : grosse autoroute **A1 sur piliers** autour
  des extrémités de la ville (axe à ±485 m, tablier à
  12 m, coins arrondis R=95 m, environ 2,75 km), ouverte
  côté mer : les deux extrémités sud descendent en pente
  douce (6,4 % max) et se raccordent au sol à la rocade
  sud avant le front de mer, d'où les avenues vers le
  Pont de la Mer et le Port — **rien sur l'eau**.
  **2×2 voies** de 3,5 m, bande d'arrêt d'urgence de
  2,6 m, terre-plein central béton de 2,6 m, glissières
  de rive, marquages à échelle réelle (rives, pointillés
  6 m, chevrons de bouche, flèches, joints de dilatation,
  réflecteurs, bornes kilométriques), lampadaires double
  bras émissifs, piliers centraux à chevêtre ancrés au
  terrain (jamais dans une route au sol). **Échangeurs**
  à bretelles d'insertion/sortie à droite avec voies
  d'accélération/décélération parallèles (pente max
  8,2 %, raccords sans marche) : Sortie 1 ouest, Sortie 2
  nord, Sortie 3 est, Sortie 4 Circuit Dôme (demi-
  échangeur : sortie sud, entrée nord qui passe au-dessus
  des bretelles de l'échangeur ouest), Sortie 5 Port /
  Pont de la Mer aux terminus. **Gros panneaux bleus**
  détaillés : 10 portiques au-dessus des chaussées
  (destinations, distances, flèches, cartouche de
  sortie), panneaux latéraux de confirmation, panneaux
  d'entrée d'autoroute et limitations **130** (70 sur
  bretelles, limite HUD raccordée), textures canvas
  nettes, cadres, dos et supports ancrés, émissif nuit
  sans lumière ponctuelle. Hauteur physique = hauteur
  dessinée partout (étage choisi par la hauteur de
  caisse : sous le tablier on reste au sol), glissières
  et terre-plein solides datés en hauteur, pas de chute,
  pas de face-à-face. **GPS orienté** : deux chaînes de
  nœuds dans le bon sens, bretelles orientées, poids
  temps réel pour préférer l'autoroute sur les longs
  trajets ; tracé bleu sur minimap et grande carte,
  découverte +40 €. Emprise auditée en simulation Node
  sur le code extrait : zéro bâtiment/maison dans
  l'emprise, végétation et mobilier retirés du couloir,
  tour complet et chaque bretelle roulés sans marche ni
  collision, caméra en repère de pente vérifiée sur les
  rampes. Limites honnêtes : pas de capture WebGL
  réelle, pas de circulation IA sur l'autoroute (la
  circulation existante n'est pas touchée), rendu à
  confirmer en jeu.
  **Version 2026.12.14-20 (finitions + audit final)** :
  passe de finition sur les 6 bâtiments, le pont et le
  dôme, sans nouveauté de gameplay. **Enseignes ancrées** :
  cadre complet pour l'enseigne de toit de l'hôtel (avant,
  poteaux au centre et enseignes à 15 m en l'air),
  poteaux de l'enseigne parking posés sur la dalle du
  toit avec bras, linteaux de portail casse/entrepôt,
  poteaux pleine hauteur du panneau CRÉNEAU, panneau
  consignes auto-école relevé (bas enterré de 0,8 m),
  consoles des enseignes extérieures du dôme, bannières
  intérieures câblées au mur, enseigne des stands sur
  poteaux. **Alignements** : places des deux rangées de
  l'hôtel peintes en grille de 6,5 m, voitures centrées
  et axe d'entrée libéré ; camions de l'entrepôt face
  aux portes de quai, hors de la voie peinte, et bureau
  déplacé au coin sud-ouest (avant, en plein portail) ;
  places auto-école en grille de 7 m, troisième rangée
  de la casse marquée en cases de 8 m. **Textures** :
  dessus du parvis de l'hôtel, de la piste auto-école,
  de l'accès port et de l'allée casse à échelle réelle
  (avant étirées en bandes), anisotropie 4 → 8 sur les
  surfaces roulées (routes, intersections, trottoirs,
  parkings, piste et béton du dôme, tablier du pont,
  dalles et rampes du parking ; herbe et champs restent
  à 4 pour la performance). Petits éléments flottants
  ou enfoncés corrigés (palettes, roues du chariot, de
  la dépanneuse et des grues, piles de pneus, banc).
  **Audit final en simulation Node** (code extrait) :
  zéro ancien élément dans les 6 emplacements, le
  couloir du pont et l'ellipse du dôme ; accès roulés
  sans collision (hôtel, auto-école et parcours complet,
  port, casse, entrepôt, montée et descente complètes
  du parking, pont, piste du dôme de 778 m) ; fonctions
  vérifiées (suite hôtel 4 500 €, livraisons
  port/entrepôt ×1,5, remorquage vers la casse, défi
  auto-école). Limite honnête : pas de capture WebGL
  réelle, le rendu reste à confirmer en jeu.
  **Version 2026.12.14-19 (port, entrepôt et casse détaillés)** :
  les trois sites de l'est sont redétaillés, sans toucher à
  la physique, aux collisions ni aux missions (livraisons
  port/entrepôt ×1,5, remorquage casse). **Port** : quai
  béton texturé à échelle réelle, zones de conteneurs
  marquées et numérotées au sol, bord de quai rayé de
  danger, conteneurs texturés (ondulations, portes à
  crémones, logos et numéros de compagnies fictives, toit
  nervuré — UV remappées par face), grues portiques avec
  flèche au-dessus de la mer, mât en A, haubans, cabine
  vitrée, contreventements, bogies sur rails à traverses,
  cargo **Atlantique** à coque profilée (proue, carène
  rouge, ligne de flottaison, nom sur la coque, château
  arrière étagé à passerelle vitrée, cheminée, mât radar,
  canot de sauvetage, guindeau, amarres vers les bollards,
  passerelle d'embarquement), voiliers à coque profilée,
  cabine, bôme, grand-voile et foc triangulaires.
  **Entrepôt** : hall en bardage texturé (nervures,
  soubassement, lanterneaux, descentes d'eau), portes
  sectionnelles à lamelles et hublots avec encadrements,
  rails, niveleurs et seuils rayés, auvent sur consoles,
  conteneurs texturés, chariot élévateur complet (roues,
  cage, gyrophare, palette), cour asphaltée texturée.
  **Casse** : clôture en tôle ondulée texturée rouillée,
  épaves écrasées détaillées (habitacle vitré, feux,
  roues, pare-chocs, rouille), rangées d'épaves en cases
  peintes numérotées, grue à flèche treillis avec élingues
  4 points, dépanneuse complète (cabine vitrée, bras de
  remorquage, gyrophare, vraies roues), grande porte
  d'atelier sectionnelle. Marquages relevés de 3 à 4 cm
  avec polygonOffset (anti z-fighting de la -17), plaques
  écartées de 12 à 15 cm. Vérifié en simulation Node sur
  le code extrait : accès roulés aller-retour port,
  entrepôt et casse sans blocage, colliders -17 alignés
  sur les emprises dessinées, géométries finies et UV des
  conteneurs par face. Limite honnête : pas de capture
  WebGL réelle, le rendu reste à confirmer en jeu.
  **Version 2026.12.14-18 (parking à étages refait)** :
  le parking nord-est est entièrement redétaillé, sans
  toucher à la physique ni aux collisions. Textures
  béton/asphalte à échelle réelle (dalles à joints tous
  les 3 m, rampes rainurées antidérapantes, plafonds à
  panneaux + poutres, piliers béton), voies de circulation
  peintes avec bordures jaunes, lignes discontinues et
  flèches de sens à chaque palier et dans les rampes
  (montée/descente séparées), 32 places numérotées par
  niveau (101 à 432, butées de roue) dont 2 places
  handicapées bleues près de l'escalier, voitures garées
  réalignées sur les places (22 au lieu de 11, niveau 2
  garni lui aussi, colliders par niveau conservés),
  panneaux niveau/montée/sortie sur poteaux aux quatre
  coins de chaque niveau, néons en rangées sous dalle et
  dans les rampes (émissif seulement, aucune lumière
  ajoutée), piliers avec bande de couleur par niveau et
  protections basses, garde-corps à barreaux (muret bas +
  lisses, inclinés le long des rampes) au lieu des murs
  pleins effet bunker, entrée complétée (enseigne ENTRÉE,
  borne ticket, tarif, ralentisseur). Marquages relevés
  de 3 à 5 cm avec polygonOffset (anti z-fighting de la
  -17). Vérifié en simulation Node sur le code extrait :
  montée rez-de-chaussée → toit et descente complète à
  2, 5 et 9 m/s (353 m, tangage max 3,05° = pente des
  rampes, aucun saut de dalle), boucle de circulation à
  chaque niveau, alignement des 22 voitures sur les
  places. Limite honnête : pas de capture WebGL réelle,
  le rendu reste à confirmer en jeu.
  **Version 2026.12.14-17 (fondations invisibles)** :
  audit qualité, trois corrections sans nouveauté visible.
  1) Voitures traversables : les 42 voitures garées des
  nouveaux bâtiments (hôtel 9, auto-école 3, casse 16,
  parking 11, entrepôt 3) ont maintenant des collisions
  alignées, avec hauteur : celles du parking ne bloquent
  que leur niveau (on roule et on marche dessous/dessus
  sans mur invisible). Idem épaves écrasées, grue et
  dépanneuse de la casse (on passe sous la voiture
  suspendue), conteneurs et chariot de l'entrepôt, bureau
  de l'entrepôt. 2) Plaques qui vibrent (z-fighting) :
  marquages au sol relevés de 3-4 cm avec polygonOffset,
  plaques murales écartées de 12-15 cm (façade entrepôt
  refaite couche par couche, numéros de quai suspendus à
  l'auvent), caméra resserrée en conduite (near 0,3 /
  far 1600 au lieu de 0,05/1900 ; capot et intérieurs
  gardent un near de 0,08, visualiseur inchangé).
  3) Panneaux STOP (128) et limitations (153) : socle
  béton, poteau plus épais jusqu'à 3,60 m, panneau
  extrudé de 8 cm avec dos/cadre, pattes de fixation et
  boulons, toujours instanciés aux mêmes positions.
  Vérifié en simulation Node sur le code extrait, deux
  fois : 42 colliders présents et testés en conduite et
  à pied, niveaux du parking non bloqués, écarts mesurés.
  Limite honnête : pas de capture WebGL réelle, le rendu
  reste à confirmer en jeu.
  **Version 2026.12.14-16 (nettoyage des 6 bâtiments)** :
  retour de test : les anciens bâtiments étaient mélangés aux
  nouveaux. Cause : le nettoyage des emplacements filtrait par
  centre et ratait des listes entières — les 8 maisons, clôtures
  et allées de l'îlot résidentiel dans l'entrepôt, les arbres/
  lampadaires/bancs en tableaux (jamais retirés), les flèches de
  l'ancien parking sous l'auto-école et le parking à étages, les
  voitures garées en travers des portails casse/auto-école.
  Nettoyage refait par chevauchement réel de toutes les listes,
  sol d'îlot neutre, corridors de portail dégagés, promenade du
  front de mer interrompue à l'accès du port. Parking à étages :
  roues désalignées corrigées (une roue dépassant le mur sur un
  palier retombait sur le trottoir, chute de 3,2 m ; dalle pleine
  qui fermait les trémies de rampes retirée, poutres de rive à la
  place). Finitions ajoutées partout : marches/bornes/haies de
  l'hôtel, flèches et piles de pneus de l'auto-école,
  cheminement piéton et bouées du port, panneaux PNEUS/MOTEURS
  de la casse, bandes de niveau colorées et cage d'escalier du
  parking, numéros de quai et voies peintes de l'entrepôt
  (conteneurs superposés au même endroit corrigés). Vérifié en
  simulation, deux fois : intersections anciens éléments = 0 sur
  les 6 emplacements, montée/descente complète du parking à
  3/6/10 m/s sans saut de roue, accès tous libres. Note : il
  reste 11 maisons à vendre (les 2 de l'ancien îlot de
  l'entrepôt ont disparu avec lui).
  **Version 2026.12.14-15 (Entrepôt logistique)** : sixième
  et dernier bâtiment utile de la liste, à l'est de la ville :
  grand hall avec bandeau bleu et enseigne, 5 quais de
  chargement à portes sectionnelles, cour asphaltée,
  camions aux quais, conteneurs, palettes, chariot
  élévateur, bureau vitré, clôture et portail livraisons.
  Les **livraisons (J)** partent et arrivent souvent ici,
  **payées 1,5 fois plus** comme au port ; arrêté dans la
  cour, **Entrée** lance directement une livraison. Icône
  🏭 carte/GPS, lieu découvert.
  **Version 2026.12.14-14 (Parking à étages)** : cinquième
  bâtiment utile, au nord-est de la ville : **4 niveaux
  roulables superposés** (rez-de-chaussée, niveau 1, niveau 2,
  toit à 9,8 m avec vue), entrée au sud-ouest sous barrière
  levée, rampes ouest/est/ouest enchaînées, places marquées
  et voitures garées à chaque niveau, piliers, garde-corps
  entre rampes et dalles, panneaux de niveau, éclairage
  émissif sous dalles, caméra plafonnée sous la dalle du
  dessus. La hauteur physique choisit le niveau selon la
  hauteur de la caisse : on roule sous les dalles, sur les
  rampes et sur le toit sans traverser. Icône 🅿️ carte/GPS,
  lieu découvert.
  **Version 2026.12.14-13 (Casse / Remorquage)** : quatrième
  bâtiment utile, à l'est de la ville : cour clôturée avec
  portail, atelier, rangées d'épaves (voitures du quotidien),
  voitures écrasées empilées, piles de pneus, grue tenant une
  épave, dépanneuse garée. **Missions de remorquage** :
  arrêté devant le portail, **Entrée** (ou téléphone →
  Missions → Remorquage) envoie chercher une voiture en
  panne au bord d'une route ; arrêté à côté, elle s'accroche
  et te suit derrière jusqu'à la cour de la casse, contre de
  l'argent selon la distance. Icône 🪝 carte/GPS, lieu
  découvert. Les abords des entrées des bâtiments utiles
  sont libérés des voitures garées génériques.
  **Version 2026.12.14-12 (Port)** : troisième bâtiment utile,
  au sud-est au bord de la mer, accès en prolongeant la
  rocade est vers le sud (limite sud de la map ouverte dans
  le couloir du port, pas de barrière invisible) : grand quai
  béton roulable, conteneurs empilés, deux grues portiques
  sur rails avec conteneur suspendu, cargo à quai chargé de
  conteneurs, voiliers, bureau du port, bollards,
  garde-corps sur les bords (pas de chute dans l'eau),
  lampadaires. Les **livraisons (J)** passent souvent par le
  port et sont **payées 1,5 fois plus** ; arrêté sur le quai,
  **Entrée** lance directement une livraison. Icône ⚓
  carte/GPS, lieu découvert.
  **Version 2026.12.14-11 (Auto-école)** : deuxième bâtiment
  utile, au sud-ouest de la ville sur l'ancien parking :
  bâtiment avec enseigne, piste d'exercices clôturée
  (ouvertures à l'est et au sud), plots de slalom orange,
  case de créneau marquée, panneau des consignes, voitures
  école garées devant. Arrêté en voiture devant le bâtiment,
  **Entrée** lance le **défi chronométré** : anneaux verts à
  suivre, slalom entre les plots (plot touché = +3 s),
  arrêt dans la case du créneau, retour à l'arrivée,
  récompense en argent selon le temps. Icône 🎓 carte/GPS,
  lieu découvert, clients taxi possibles devant.
  **Version 2026.12.14-10 (pneus du pont + Hôtel Panoramique)** :
  le petit problème de pneus sur le pont venait de l'effet
  bordure : sur la pente du tablier (~12 %), la montée
  régulière des roues dépassait le seuil bordure, donc ça
  secouait, freinait et soulevait la caisse en permanence en
  montée. Seul l'excès brutal par rapport à la montée
  attendue de la pente compte maintenant, et l'amortissement
  de caisse est relatif à cette montée (retard caisse/tablier
  mesuré : 0,16 m → 0,015 m à 100 km/h). Premier des gros
  bâtiments utiles choisis : **🏨 Hôtel Panoramique**, grande
  tour vitrée près du boulevard au centre de la ville, parvis
  avec parking, entrée sous auvent, icône carte/GPS et lieu
  découvert. Arrêté devant, **Entrée** achète la **suite
  panoramique** du dernier étage (4 500 €, sauvegardée) puis
  monte dedans en première personne (souris verrouillée au
  clic) : baie vitrée tout autour, vue sur toute la ville,
  grand lit pour dormir jusqu'au matin, canapé, bureau,
  salle de bain ; Échap redescend sur le parvis.
  **Version 2026.12.14-9 (caméra en repère de pente + pont
  refait aux jonctions)** : la -8 n'avait rien changé au
  ressenti parce qu'elle ne corrigeait que le retard de
  lissage, pas le repère : la caméra restait positionnée en
  hauteur absolue, donc à 4,6 m au-dessus du tablier en
  montée contre 2,55 m en descente (vue 1), visée
  horizontale, route qui monte dans l'image puis tombe
  dessous. Refonte : caméra et visée définies dans le repère
  de la pente sous la voiture (distance le long de la pente
  et hauteur au-dessus de la surface constantes, visée qui
  suit la pente) sur toutes les vues de poursuite, la vue
  verrouillée, la vue libre et la visée capot — cadrage de
  montée/descente identique au plat, pont, rampe et piste du
  dôme, collines. **Pont refait aux jonctions** : l'axe passe
  en sin², tangente horizontale aux extrémités, arrivée
  perpendiculaire aux avenues en jonction en T propre
  (avant : diagonale à 35°) ; tablier marqué entre les
  bouches, dalles de jonction plain-pied sans marquage en
  travers de l'avenue, ailes de culée béton, rails inclinés
  selon la pente sur poteaux posés sur le tablier (avant :
  rails horizontaux flottant ~0,9 m en pente), lampadaires
  posés sur le tablier, piles avec chevêtre jointif sous le
  tablier, haubans ancrés au bord du tablier.
  **Version 2026.12.14-8 (caméra des pentes + jonctions du pont)** :
  la caméra de poursuite ne se colle plus à la voiture en
  montée et ne remonte plus trop en descente (lissage
  asymétrique sans anticipation remplacé par un lissage
  symétrique qui anticipe la vitesse de la voiture ; hauteur
  et distance relatives stables sur le pont, la rampe du
  dôme, la piste et les collines, plancher calculé sur la
  vraie surface). **Jonctions du Pont de la Mer** refaites
  propres : les disques blancs sur les voies (piles qui
  dépassaient à travers le tablier encore bas aux extrémités)
  sont enlevés, tablier arrêté aux avenues avec dalle de
  jonction en asphalte uni et culée béton, promenade du
  front de mer interrompue au droit du pont au lieu de
  traverser la chaussée.
  **Version 2026.12.14-7 (barrières invisibles enlevées)** :
  la limite sud de la map (z = 452) fermait l'accès au
  **Pont de la Mer** : elle suit maintenant le tablier dans
  le couloir du pont, on peut enfin rouler dessus d'une
  avenue à l'autre. À l'entrée du dôme, les colliders des
  parapets de rampe continuaient 6 m après la fin des
  parapets dessinés et fermaient la bouche de la rampe :
  alignés sur le visuel, on peut tourner sur la piste à
  gauche comme à droite. Colliders du mur du dôme et des
  barrières du pont alignés sur l'ouverture du portail et
  les rails dessinés.
  **Version 2026.12.14-6 (dôme lisible + accès propre)** :
  intérieur du dôme **plus cramé blanc** (les matériaux du
  circuit prenaient les reflets studio à fond) : **piste en
  asphalte foncé**, dégagements gris moyen, sol béton clair
  mais pas blanc, marquages et vibreurs nets, éclairage
  intérieur équilibré jour et nuit, brouillard repoussé dans
  le dôme. **Route d'accès** : marquages à échelle réelle
  (rives 15 cm, pointillés, ligne d'arrêt), jonction avec la
  rocade en asphalte uni sans passage piéton géant qui se
  chevauche, dalle resserrée, **panneau directionnel bleu
  lisible des deux côtés**, lampadaires alignés des deux
  côtés, plus de poteau électrique planté au hasard, anneau
  béton étroit au pied du dôme au lieu du grand disque gris.
  **Paroi extérieure du dôme détaillée** : panneaux à joints,
  contreforts béton, soubassement, grande enseigne, texture
  non étirée. **🌉 Pont de la Mer** : énorme pont haubané au
  sud, de l'avenue ouest à l'avenue est au-dessus de l'eau,
  tablier jusqu'à 26 m, piles dans l'eau, barrières,
  lampadaires, icône carte et GPS. **Voitures garées et taxi
  plus détaillés** : modèles du quotidien façon françaises
  (sans logo), peinture vernie, feux/calandre/rétros/jantes/
  plaques instanciés, taxi berline blanche détaillée avec
  bandeau jaune et enseigne lumineuse.
  **Version 2026.12.14-5 (personnage fluide + lunettes)** :
  à pied, les **ombres et l'environnement sont recalculés à
  chaque image** comme avant l'optimisation anti micro-lags
  (en conduite, le gain est conservé) : l'ombre du personnage
  n'avance plus par à-coups une image sur deux. **Lunettes de
  soleil redessinées** à la bonne taille (verres galbés,
  branches jusqu'aux oreilles, avant dégagé du visage) et
  incluses dans le fondu d'entrée/sortie de la voiture.
  **Version 2026.12.14-4 (circuit tout béton, colline enlevée)** :
  la **colline de terre est enlevée** dans le dôme et sur
  l'accès. Le sol du dôme est **à plat** (hauteur de la ville),
  l'accès depuis la rocade est une **dalle de béton** bordée de
  murs de soutènement et de bordures en béton, et la rampe
  d'entrée est une **dalle en béton sur piliers** avec parapets.
  **Piste entièrement refaite, clean** : ~778 m, dénivelé max
  **6,5 m** (avant 16 m), parties surélevées en dalles béton
  sur piliers avec poutres de rive, dessous ouvert, sol
  intérieur en béton texturé. Droite sud, courbe rapide est,
  épingle nord-est, esses, descente ouest, chicane, vibreurs,
  barrières, tribune, stands inchangés dans l'esprit. Aucune
  marche de l'accès à la piste, hauteur physique = hauteur
  dessinée.
  **Version 2026.12.14-2 (circuit sous dôme + téléphone +
  anti micro-lags + lunettes)** : **Circuit Dôme** à l'ouest de
  la campagne — énorme bâtiment elliptique (300 × 256 m) avec
  dôme, bande vitrée, portail à enseigne et rampe d'entrée
  éclairée depuis la route de la rocade ouest ; dedans, circuit
  fermé de **640 m** (dénivelé 0–13 m, banking léger, épingles,
  esses, courbes rapides), vibreurs rouge/blanc, barrières avec
  glissement, tribune, stands/paddock, portique de départ,
  éclairage intérieur émissif sans lumière ponctuelle ajoutée ;
  sol physique suivant le tracé roue par roue, icône 🏁 minimap
  et grande carte, GPS jusqu'à l'entrée. **Téléphone** (flèche
  haut ou bouton 📱, navigation flèches + Entrée, flèche gauche
  pour fermer) : **taxi IA** qui vient chercher le personnage
  en suivant les routes et l'emmène au point GPS (course payée
  à l'arrivée), **livraison de voiture** au choix du modèle,
  carte. **Anti micro-lags** : géométries fusionnées et
  instances découpées par régions de 440 m avec frustum culling
  (avant : toute la carte dessinée à chaque image), index
  spatiaux pour la physique des pneus, zéro allocation par image
  dans la boucle pneus, environnement recalculé 10 fois/s,
  carte d'ombres une image sur deux, qualité auto à hystérésis
  renforcée. **Bug lunettes corrigé** : l'armature du personnage
  est en centimètres (échelle 100), les lunettes faisaient 8,5 m
  de large — le gros rectangle noir signalé ; réduites à la
  bonne échelle sur le visage.
  **Version 2026.12.14-3 (circuit et accès refaits, carte via
  téléphone, nouvelles applis)** : la **piste transparente** venait
  de l'ordre des triangles du ruban (normales vers le bas, face
  invisible d'en haut) — winding corrigé, **asphalte texturé
  100 % opaque**, dégagements béton texturés, jupes latérales
  jusqu'au sol du dôme. **Circuit allongé à ~820 m** (dôme
  agrandi à 324 × 276 m, dénivelé 16 m) avec plus de variations :
  longue droite sud, kink rapide, courbe relevée, épingle
  nord-est, esses en crête, descente ouest, chicane. **Route
  d'accès refaite en remblai** : profil unique partagé par le
  terrain (talus/dune de terre des deux côtés), le dessin (ruban
  dense tous les 4 m) et la physique des roues — départ à
  hauteur de la rocade, montée régulière (11 % max), rampe
  intérieure alignée jusqu'à la piste, **aucune marche ni vide
  sous la route** de la ville à la piste. **Carte** : la touche
  **virgule** n'ouvre plus rien et le bouton carte du HUD est
  retiré ; la grande carte s'ouvre **depuis le téléphone**
  (flèche haut → **Carte / GPS**, zoom/point GPS/achat maison
  inchangés). **Nouvelles applis téléphone** : **Missions**
  (taxi/livraison), **Météo** (auto/soleil/nuageux/pluie/
  brouillard/neige), **Heure** (jour/nuit/auto), **Banque**
  (solde, maisons, carburant, derniers mouvements), **Photo**
  (capture PNG), en plus de Carte, taxi IA et livraison de
  voiture.
  **Version 2026.12.14-1 (portes intérieures automatiques +
  souris verrouillée)** : dans la maison, les **portes des
  pièces** (chambre, salle de bain, bureau, couloir/garage)
  existent maintenant pour de vrai — panneau, cadre et poignée
  sur charnières — et **s'ouvrent automatiquement quand on
  arrive devant**, puis se referment quand on s'éloigne.
  Vue première personne : un **clic verrouille la souris**
  (Pointer Lock), la bouger bouge la vue sans maintenir le
  clic gauche ; **Échap libère la souris**, Échap à nouveau
  pour ressortir. Mobile/tactile inchangé (glisser), et hors
  maison le comportement de la souris ne change pas.
  **Version 2026.12.13-21 (portière tous modèles + animation fluide)** :
  animation portière conducteur étendue à la M2, M3, M5, M8, X5 M
  et iX (composants d'origine repérés par connexité, aucun triangle
  perdu, voiture identique portière fermée ; vitre M2 découpée au
  montant B). X6 M, XM et i4 : carrosserie fusionnée en un seul
  composant dans le modèle 3D, portière non séparable proprement,
  comportement inchangé. Entrée/sortie du personnage adoucie :
  fondu d'apparition et enfoncement au siège (il se lève/s'assoit
  au lieu d'apparaître d'un coup), trajectoire et cap continus
  (Catmull-Rom), porte et geste en smootherstep, approche en
  courbe, foulée lissée.
  **Version 2026.12.13-20 (TEST portière M4 / M4 Competition)** :
  la portière conducteur existe déjà en pièces séparées dans ces
  deux modèles (peau, vitre, poignée, panneau intérieur, joints),
  fusionnées par matériau : composants d'origine repérés par
  connexité géométrique et mis sur un pivot aux charnières avant,
  rétroviseur conducteur solidaire, aucun triangle ajouté ni
  perdu, voiture identique portière fermée. F : le personnage
  ouvre la portière, descend/s'assoit, la referme avec le geste
  du bras (clip Interact du modèle), claquement de serrure ;
  bouton 🚪 Portes dans le visualiseur pour ces deux modèles.
  Autres modèles inchangés. Réversible en un commit si le test
  ne plaît pas.
  **Écran de chargement (versions 2026.12.12-18 et -19)** : au premier
  chargement et à l'entrée en mode Conduire, un écran plein écran
  « BMW Drive 3D » (logo original dessiné en SVG, pas de logo
  officiel) avec barre de progression et étapes en français
  (voiture, ville, campagne, prêt) masque la génération de la map
  et les bugs visuels transitoires, puis disparaît en fondu.
  Durée minimale d'affichage : environ 1,8 s au premier chargement
  et 2,8 s à l'entrée en mode Conduire, barre qui avance
  régulièrement pendant ce temps (le jeu lui-même n'est pas ralenti).
  Garde-fou : il se retire tout seul avec un message après 20 s
  si quelque chose bloque, jamais d'écran figé.
  Les **roues tournent et braquent** et la caisse bouge sur ses amortisseurs
  (plongée au freinage, roulis en virage) sur 10 modèles sur 11 ; seul le XM
  (modèle 3D en un seul bloc texturé) roule sans roues animées.
  **Physique des pneus par roue** (version 2026.12.12-8) : chaque pneu
  suit la hauteur réelle du sol sous lui — **les roues montent sur les
  trottoirs** au lieu de les traverser, la caisse se penche quand un
  côté monte, la suspension absorbe la bordure (plus dure si tu la
  prends vite, sans bloquer la voiture). L'adhérence dépend de la
  surface : route sèche au maximum, trottoir/allée légèrement moins,
  **pelouse nettement moins** (ça patine, freinage plus long, virages
  plus glissants). Transfert de charge visible, écrasement léger des
  pneus, roues arrière qui patinent au démarrage et se bloquent au
  frein à main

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
5. Allume les **phares**, puis prends une **photo PNG**
6. Clique sur **🏁 Conduire** pour rouler en ville avec la voiture choisie

## Mode jeu : les commandes

| Action | PC (clavier) | Mobile |
|---|---|---|
| Accélérer | `Z` (`↑` ouvre le téléphone) | bouton **Gaz** |
| Freiner / marche arrière | `S` / `↓` | bouton **Frein** |
| Tourner | `Q` `D` / `A` `D` / `←` `→` | boutons **◀ ▶** |
| Frein à main (dérive) | `Espace` | bouton **Frein à main** |
| **Turbo** 🔥 (boost + flammes, auto et semi-auto) | `Shift` | bouton **🔥 Turbo** |
| **Boîte Auto → Manuel → Semi-auto** ⚙️ | `N` ou bouton ⚙️ | bouton **Auto/Manuel/Semi-auto** |
| **Embrayage** (manuel, maintenir) | `Shift` | bouton **Embrayage** |
| **Rapport supérieur / inférieur** | manuel : `Shift+E` / `Shift+A` (embrayage appuyé) · semi-auto : `E` / `A` palettes sans embrayage | boutons **Rapport + / −** |
| **Démarrer / éteindre le moteur** 🔑 | `R` ou bouton 🔑 | bouton 🔑 **Moteur** |
| **Phares** 💡 (allumés par défaut en jeu) | `L` ou bouton 💡 | bouton 💡 **Phares** |
| Couper le son | `M` ou bouton 🔊 | — (pas de bouton son sur petit écran) |
| Changer de caméra (loin / proche / capot / haute / **verrouillée proche** / **libre souris**) | `H`, `1` à `6` ou bouton 📷 ; vue libre : glisser la souris | — (pas de bouton caméra sur petit écran) ; vue libre : glisser le doigt si elle était active |
| Regarder derrière (maintenir) | `B` | — |
| **Clignotants** 🟠 gauche / droit | `W` / `C` (réappui = arrêt, arrêt auto après virage) | boutons 🟠◀ ▶🟠 **Cligno** |
| **Warnings** ⚠️ | `X` | bouton ⚠️ **Warnings** |
| Klaxon 📯 | `K` | bouton 📯 **Klaxon** |
| Pause ⏸ | `P` ou bouton ⏸ | bouton ⏸ |
| **Sortir / rentrer voiture** 🚶 | `F` arrêté, ou bouton 🚶 Sortir (manette : `Y` en auto à l'arrêt) | bouton 🚶 **Sortir** |
| Marcher / courir à pied | `ZQSD` / flèches, `Shift` courir, souris caméra | boutons direction + Gaz/Frein, glisser caméra |
| Plein écran | `O` | — |
| Respawn | `T` ou bouton ↺ | — (pas de bouton respawn sur petit écran) |
| **Missions taxi** 🚕 | `G` ou bouton 🚕 Taxi | bouton 🚕 Taxi |
| **Livraisons colis** 📦 | `J` ou bouton 📦 Livraison | bouton 📦 Livraison |
| **Acheter / rentrer / sortir maison** 🏠 | `Entrée` arrêté devant ou à pied, ou bouton 🏠 Maison | bouton 🏠 Maison |
| **Menu Info** ℹ️ | `I` ou bouton ℹ️ Info | bouton ℹ️ Info |
| **Téléphone** 📱 (Carte/GPS, taxi, voiture, missions, météo, heure, banque, photo) | `↑` ou bouton 📱, puis `↑`/`↓` + `Entrée`, `←` retour/fermer | bouton 📱 **Tél.**, toucher les applis |
| **Carte en grand** 🗺️ (zoom molette/glisser, point GPS ou achat maison au clic) | depuis le téléphone : `↑` → **Carte / GPS** (la virgule ne l'ouvre plus) | depuis le téléphone 📱, pincement pour zoomer |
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
  spatial. **Démarrage à froid M4 / M4 Competition refait après
  recherche** (version 2026.12.12-15), d'après le vrai S58 : démarreur
  très bref, **aboiement initial grave** (bark, ~1 880 tr/min M4 /
  ~2 050 M4 Competition), puis **ralenti haut de chauffe catalyseur**
  rauque (~1 320 / ~1 420 tr/min) qui **redescend progressivement**
  vers le ralenti chaud, avec crépitements courts et léger cliquetis
  wastegate ; la phase froide réelle (~20 s à 1 min) est compressée
  en ~3 s de jeu, et un coup de gaz rend la main au son normal.
  **Version 2026.12.12-16** : démarrage M4 / M4 Competition un peu
  plus fort, et **fondu enchaîné** entre la fin du démarrage et le
  son moteur normal (régime continu, plus de coupure audible), y
  compris au coup de gaz pendant la chauffe et au maintien de `R`.
  Le compte-tours suit la séquence ;
  les autres thermiques ont le même principe avec leur caractère
  (V8 plus grave). Au spawn, avec `R` et au redémarrage après calage
  (signal « prêt » doux pour les électriques). Synthèse WebAudio,
  pas un enregistrement BMW. Pour tous : ralenti vivant, admission et échappement séparés,
  souffle turbo qui monte avec la charge, décharge turbo et pops au
  passage de rapport et quand on relâche l'accélérateur, crissement de
  pneus en drift proportionnel au glissement, vent et bruit de roulement
  qui montent avec la vitesse, souffle du boost, choc contre les
  bâtiments selon la violence, et mixage avec compresseur pour ne jamais
  saturer. Touche `M` ou bouton 🔊 pour couper le son ; rapport et régime
  sont affichés à côté du compteur. ⚠️ Ce sont des sons **synthétisés**,
  pas de vrais enregistrements de moteurs BMW (ceux-là sont protégés)
- 🔑 **Touche `R` : démarrer / éteindre le moteur** (bouton 🔑 **Moteur**
  maintenu aussi, sur PC comme au tactile). Au spawn, le moteur démarre
  tout seul (démarreur + explosion initiale, surtout sur M4). Moteur
  allumé : un appui éteint, maintenir ne fait rien de plus. Moteur
  éteint : **appui court = démarrage normal** ; **maintenir `R` = le
  démarreur continue, le régime et le bruit montent** (jauge à l'écran,
  zone rouge après 2,2 s, grincement de démarreur qui force) ;
  **relâcher avant 2,8 s = démarrage réussi**, retombée au ralenti ;
  **maintenir 2,8 s ou plus = grincement puis moteur coupé**
  (« Démarreur forcé trop longtemps — moteur éteint, R pour
  redémarrer »), sans casse définitive. Éteint : plus de son moteur,
  plus d'accélération ni de turbo, la voiture roule en roue libre et
  s'arrête. Électriques : signal « prêt », le maintien ne change rien
  (version 2026.12.12-15)
- 🔥 **Turbo** : `Shift` donne un coup de pouce net mais raisonnable
  (+32 % d'accélération, vitesse max +12 %, flammes aux échappements,
  champ de vision légèrement élargi). La jauge se vide en ~5 s et se
  recharge en ~8 s
- 🎛️ **Combiné d'instruments** en bas à droite, style sobre sans logo :
  cadran de vitesse à aiguille + **km/h numérique**, compte-tours,
  rapport, jauge turbo et **voyants fonctionnels** (moteur, phares,
  mode de boîte AUTO/MANUEL/SEMI-AUTO, embrayage, frein à main). **Moteur éteint = combiné éteint** : aiguilles
  au repos, aucune indication de vitesse ni de rapport, comme un vrai
  tableau de bord. Compact sur mobile, au-dessus des pédales tactiles
- 🗺️ **Minimap ronde** en haut à gauche, plus petite : elle **tourne avec la voiture** (flèche fixe vers le haut), lettres **N / E / S / O** sur les côtés qui tournent avec la carte, **zoomée à faible vitesse et dézoomée quand tu accélères**
- 🛞 **Conduite arcade simple et cohérente** : un seul modèle facile à
  comprendre — accélération franche (M4 Competition : 0-100 en ~3,4 s
  en simulation), freinage fort et stable (100→0 en ~26 m, 180→0 en
  ~83 m), direction efficace à toutes les vitesses avec diminution
  douce, adhérence unique, frein moteur léger (roue libre 100→87 km/h
  en 5 s), vitesse max égale à celle de la fiche, drift au frein à
  main contrôlable et récupérable, marche arrière limitée à ~20 km/h.
  Version 2026.12.12-7 : **adhérence latérale relevée et virages plus
  francs** (cap gagné en 1 s plein braquage en simulation : ~41° à
  50 km/h, ~36° à 100, ~32° à 150, presque sans crabe), et **feux
  stop** : la petite partie rouge d'origine des feux arrière s'allume
  en rouge franc dès que tu freines, même à l'arrêt (rien d'ajouté sur
  la carrosserie ; sur les modèles où phares et feux arrière sont
  fusionnés en un seul mesh, les triangles arrière existants sont
  séparés des triangles avant pour les allumer séparément). Seul le
  XM (modèle en un seul bloc texturé) n'a aucun feu identifiable,
  immobilité parfaite à l'arrêt, collisions en 2 cercles (avant +
  arrière) à la taille de la voiture. Les SUV sont un peu moins vifs,
  les électriques ont le couple immédiat. Pas un simulateur : une
  conduite fun et prévisible au clavier comme au tactile
- ⚙️ **Menu Réglages** (bouton dans le visualiseur et en jeu) : qualité
  graphique **Auto / Très faible / Faible / Moyen / Haut / Ultra**
  (résolution, ombres, distance d'affichage), **heure Jour / Nuit /
  Auto**, **météo Auto ou Manuel (soleil, nuageux, pluie,
  brouillard, neige)**, **embrayage réaliste Oui/Non**, **reflets réglables en %** et **volume en %**. Tes choix sont
  sauvegardés sur l'appareil ; en Auto, on démarre léger et la qualité
  monte seulement si le FPS suit (jamais jusqu'en Ultra tout seul).
  Ton choix de qualité est sauvegardé ; seul **Ultra** repart en
  Auto au redémarrage (il ne s'applique que s'il est re-choisi dans
  la session, pour éviter tout écran blanc). La version est
  affichée en haut du visualiseur et dans le HUD du jeu
  (ex. `version 2026.12.13-7`) : si tu ne la vois pas, recharge la
  page ou ajoute `?v=20261213-7` à l'adresse pour contourner le
  cache du navigateur.
  **Reflets sobres par défaut (35 %)** pour garder une image lisible ;
  le curseur permet de les remonter jusqu'à 100 %, et ce choix est
  sauvegardé tel quel
- 📷 **6 caméras** (`H` ou `1` à `6`) : loin, proche, capot, haute,
  **verrouillée proche** (collée à la voiture, distance fixe, elle ne
  s'éloigne pas quand tu accélères) et **libre** (glisse la souris ou le
  doigt pour regarder devant, les côtés et derrière en conduisant)
- 🏡 **Quartiers résidentiels** sur les côtés de la map : maisons avec
  toits en pente, jardins clôturés et **portails ouverts sur des allées —
  tu peux entrer en voiture** dans les jardins (murs et clôtures solides)
- ⚙️ **Boîte 3 modes** (`N` en cycle : **Automatique → Manuel →
  Semi-automatique**, version 2026.12.13-2) : en manuel,
  **`Shift` = embrayage** (maintenu, le gaz fait monter le régime dans le
  vide avec un long bruit, la voiture n'avance pas), **`Shift+E`** rapport
  supérieur, **`Shift+A`** rapport inférieur, uniquement embrayage appuyé.
  En **semi-automatique**, pas d'embrayage : **`E`** rapport supérieur,
  **`A`** rapport inférieur comme des palettes (en semi-auto, `A` ne
  tourne plus à gauche, utilise `Q` ou les flèches), **aucun calage**,
  arrêt en prise sans problème, la boîte redescend toute seule en 1ère
  à l'arrêt, marche arrière en descendant les rapports jusqu'à `R` à
  l'arrêt (refusée en roulant, comme un rétrogradage incompatible).
  Le turbo `Shift` marche en automatique et en semi-automatique.
  Voyants AUTO / MANUEL / SEMI-AUTO et EMBRAYAGE au combiné. Sur
  mobile : bouton de mode, Rapport +/− en manuel et semi-auto,
  bouton Embrayage seulement en manuel.
  **Embrayage réaliste strict** (versions 2026.12.12-12/-13, dans
  **⚙️ Réglages → Conduite**, désactivé par défaut) : point de
  patinage avec démarrage progressif (la voiture avance doucement au
  ralenti en 1ère), régime qui chute
  au point de friction, moteur qui **broute** sur un rapport trop haut
  à basse vitesse puis **cale** si tu insistes, et **calage** si tu
  démarres en **2e sans gaz ni patinage soigné** (en 2e avec gaz et
  patinage en douceur, ça passe ; en **4e et plus, départ
  impossible, calage direct** même gaz à fond), si tu **freines
  jusqu'à l'arrêt en prise sans embrayer**, et la boîte **refuse
  les rapports gaz à fond** (lève le pied pour changer). En
  **1ère et marche arrière, pas de calage au démarrage** : au clavier
  on ne peut pas relâcher doucement en accélérant, donc relâcher
  d'un coup donne juste un petit à-coup, puis la voiture part au
  ralenti ou avec un peu de gaz. Message
  « Moteur calé », redémarrage avec `R` au point mort ou embrayage
  appuyé. Rétrograder sur un rapport incompatible avec la vitesse est
  refusé avec un grincement. Désactivé : conduite simple et
  tolérante, aucun calage. Sans effet en automatique ni en semi-automatique
- ⛽ **Stations-service détaillées et jauge d'essence**
  (version 2026.12.12-11) : 4 stations réparties dans la ville
  (icône orange ⛽ sur la minimap, enseignes et **prix fictifs
  affichés**, auvent éclairé la nuit, **vraies pompes** avec écran
  prix, clavier, pistolet et tuyau, boutique). La jauge est dans le
  combiné en bas à droite ; la consommation dépend de ta conduite
  (gaz, régime, turbo, gaz à l'embrayage), avertissement en réserve,
  moteur qui tousse puis cale à sec. **Gare-toi dans la zone jaune
  peinte au sol à côté d'une pompe** et arrête-toi : le plein se
  fait tout seul et la jauge remonte. Mal garé = message clair,
  pas de plein. Électriques
  (i4/iX) : c'est la charge
  batterie 🔋, rechargée à la station. Respawn `T` = dépannage
  (un fond d'essence)
- 🌙 **Mode nuit** : dans **⚙️ Réglages → Heure** : **Jour**, **Nuit**
  ou **Auto** (cycle jour/nuit tout seul). La nuit, les phares
  éclairent vraiment la route, les lampadaires, fenêtres, vitrines
  et enseignes s'allument, ciel étoilé et lune, combiné lisible
- 🌦️ **Météo réglable** : dans **⚙️ Réglages → Météo** : **Auto**
  (elle change toute seule de temps en temps, avec un petit message)
  ou **Manuel** puis **Soleil / Nuageux / Pluie / Brouillard /
  Neige**. Pluie : gouttes, route mouillée qui reflète, essuie-glaces,
  adhérence réduite (freinage plus long, virages plus glissants).
  Neige : flocons et adhérence encore plus faible. Brouillard :
  visibilité réduite. Tes choix sont sauvegardés sur l'appareil
- 🛑 **Frein moteur au rétrogradage** : en manuel, rétrograder
  ralentit la voiture comme en vrai, plus fort sur les rapports
  courts, régime qui monte et son cohérent ; embrayage appuyé ou
  point mort = roue libre. En automatique, frein moteur léger
  quand tu relâches l'accélérateur
- 🎨 **Peinture M3/M4 corrigée** (version 2026.12.12-11) : les
  modèles paraissaient cabossés à cause des matériaux (vraie
  peinture M3 non recolorée, reflets miroir sur géométrie facettée
  M4) ; peinture unifiée et reflets doux, carrosserie propre dans
  le menu comme en jeu
- 🌤️ **Graphismes allégés et lisibles** : jour clair et neutre, aucun
  post-traitement (rendu direct uniquement), pas de vignette gênante, reflets
  sobres, façades à échelle réaliste (fenêtres plus petites), routes
  neutres, arbres et buissons simples, passages piétons à bonne
  échelle, enseignes et vitrines calmes. Ville de 880 m conservée,
  fusion des géométries statiques, instancing, grille spatiale pour
  les collisions, résolution plafonnée et ombres moyennes par défaut :
  la fluidité d'abord, sur iPhone 11 comme sur PC modeste.
  ⚠️ Honnêtement : ce n'est pas GTA 5 (un jeu de 100 Go fait par des
  centaines de personnes, impossible dans un fichier web sur téléphone)

## Technique

- Un seul fichier `index.html` autonome
- [Three.js](https://threejs.org/) (CDN, modules ES) pour la 3D : GLTFLoader +
  décodeur Meshopt pour les vrais modèles GLB, matériaux physiques PBR,
  ombres douces, environnement PMREM ; **rendu direct uniquement**
  (le post-traitement a été retiré : combiné à d'anciens réglages
  Ultra sauvegardés et au cache navigateur, il produisait un écran
  blanc). Migration des anciens réglages au démarrage, message de
  diagnostic clair en français en cas d'erreur au lieu de boutons
  muets ;
  voitures stylisées construites en code en secours
- Ville procédurale déterministe (plan généré en données, puis rendu) :
  ~250 bâtiments, 100 feux, ~300 voitures garées et ~900 arbres/palmiers/
  lampadaires pour seulement ~75 draw calls grâce à la fusion de géométries
  et à l'instancing
- Conduite : modèle arcade unique testé en Node (0-100, freinages
  100→0 et 180→0, virages à 50/100/150 km/h, drift et récupération,
  immobilité, roue libre, collisions avant/arrière, aucun NaN sur
  entrées aléatoires)
- Sons 100 % synthèse WebAudio grave (impulsions d'échappement,
  harmoniques basses, bruits filtrés, pops, souffle turbo, pneus, vent)
  avec un profil sonore par véhicule et compresseur de mixage ; aucun
  fichier audio externe. Touche `R` pour démarrer/éteindre le moteur
- Interface en français, pensée pour mobile et PC

## Idées d'améliorations

- [ ] Plus de modèles (M3 Touring, M5 Touring, i5 M60, X3 M…)
- [ ] Choix du décor (ville de nuit, montagne, circuit)
- [ ] Intérieur plus détaillé avec choix de sellerie
- [x] Mode « conduite » : la voiture roule en ville (fait !)
- [ ] Comparateur de deux modèles côte à côte

- Version simple et propre : barre de feux ajoutée retirée (feux d'origine seulement), HUD épuré, conduite arcade unique et cohérente, graphismes allégés en jour clair, performance légère par défaut (Auto qui démarre bas, plus de clone-reflet du podium, photo PNG sans buffer permanent).

<!-- Redéploiement Pages 2026.12.13-14 (échec transitoire du déploiement précédent) -->
