# Tiniest Survival — Game Design Document

*Document vivant. Les décisions marquées ✅ sont validées et codées, 🟡 validées mais pas encore codées.*

## 1. Vision

Un jeu de survie cozy qui **tourne en dérision le genre survie lui-même**.
Le joueur incarne un héros cliché (le gros dur à la Schwarzenegger qui débarque pour tout couper, tout manger, tout brûler), mais il mesure 8 pixels dans un monde minuscule et doux. L'humour vient de cet écart.

- **Pilier 1 — Le héros.** Ses répliques sont la vraie plus-value du jeu. Le joueur ne l'incarne pas complètement : il prend du recul et vit l'aventure *à côté de lui*. Le héros réagit au jeu comme le joueur pourrait le faire (dissociation voulue).
- **Pilier 2 — Le cozy / ASMR.** Un monde pixel art vivant et sonore qu'on peut juste regarder tourner.
- **Pilier 3 — La survie sans punition.** On progresse sans jamais se retrouver démuni (pas d'usure façon Minecraft sur l'essentiel).

**Inspirations :** Minecraft, Stardew Valley, Terraria, The Forest, Stranded Deep, Animal Crossing. Pour le ton : un jeu rétro parodie de Metal Gear (gags, dialogues détournés).

## 2. Direction artistique

- Pixel art **ultra minimaliste**, éléments et personnages très petits, DA colorée.
- Vue **top-down**, zoom **entier uniquement** ✅.
- **Tilt-shift réaliste** façon photo (impression de voir de très loin), en contraste volontaire avec le pixel art. Pas de dégradé qui scintille au mouvement ✅.
- Héros : grosse tête, contour sombre, petit corps (refonte en 8×8 envisagée 🟡).
- Particules **dorées** discrètes (≠ lucioles) pour tout ce qui est « amélioré » ✅.

## 3. Contrôles et interface

- **100 % tactile.** Joystick flottant qui apparaît sous le doigt ✅.
- L'écran est une fenêtre : plus de monde visible en paysage ou en portrait ✅.
- **Interactions par proximité** : l'action n'apparaît que s'il y a quelque chose à faire, avec un indicateur sur l'objet ciblé ✅.
- **Tuto diégétique** : messages courts en haut de l'écran, une seule fois (« Drag to move », « Tap to fish »…) ✅.
- **Un seul qui parle à la fois** ✅ : le texte en haut = le geste ; le héros = l'envie ou la piste, jamais le geste. Quand il parle, le texte s'efface et reprend après.
- **Nudges** ✅ : objet verrouillé = bulle de l'outil (sans ingrédients). Aucun badge : une icône pulse quand il y a quelque chose à faire (sac : objet reçu ou plein ; marteau : un craft devient possible). Si le joueur insiste, le héros glisse un indice (backseat). Pas de bannière d'objectifs.
- **Mode cinématique** : après 12 s sans rien faire, l'ATH s'efface et la caméra tourne lentement autour du héros. Tout toucher ramène l'ATH ✅.

## 4. Boucle de jeu

Récolter → fabriquer → construire → cultiver / pêcher / cuisiner → explorer. Cycle jour/nuit, météo (pluie), besoins (faim, chaleur, énergie), mini système RPG (XP par compétence), recettes à découvrir.

## 5. Systèmes

### 5.1 Bois ✅
- **Sans hache** : seuls les **troncs au sol** se ramassent (1–2 bois). Ils sont nombreux, surtout près du départ.
- **Arbres et souches** demandent la hache. Sans elle, le héros refuse avec une réplique.
- Avec hache : 3–4 bois par arbre.

### 5.1 bis Premier feu ✅
- **Aucun feu ni lit dans la nature.** La première étape du jeu est de fabriquer son feu.
- Dès que le sac contient de quoi le faire (2 bois, 3 pierres), la recette sort du marteau, qui pulse, et le héros parle du marteau.
- Un feu fabriqué **s'allume dès qu'il est posé**, sans bois en plus. Éteint, il se rallume avec 1 bois.
- Le premier feu révèle l'établi.
- Tant qu'il n'y a pas de lit, un **lit fantôme** apparaît à côté du feu dès qu'il y a du blé dans le sac. Le toucher avec 3 blés et 2 bois le construit.
- Pas de feu sous un toit. Un abri réchauffe comme en plein jour et protège de la pluie.

### 5.2 Outils et améliorations ✅
**Règle :** les outils de base (hache, pioche, houe, canne) ne s'usent **jamais** et ne prennent pas de place dans le sac (râtelier à part). Les **améliorations** se posent par-dessus et **s'usent à l'usage** (pas avec le temps : un jeu cozy ne doit pas presser). Usées, on revient automatiquement à l'outil de base.

**Une amélioration se fabrique toujours avec ce que l'outil de base permet d'obtenir** (sinon blocage).

| Outil | Base | Amélioration (recette, établi) | Effet |
|---|---|---|---|
| Hache | coupe | Hache en silex (2 silex, 1 corde) | 3 coups au lieu de 2, +1–2 bois |
| Pioche | pierre, minerai pauvre | Pioche renforcée (3 silex, 2 cordes) | double dégâts, +1 pierre, silex 80 %, minerai de fer |
| Houe | parcelle | Houe en silex (1 silex, 2 pierres, 2 fibres) | parcelle **riche** : pousse ×1,35, +1 récolte (scintille doré) |
| Canne | pêche | Canne fine (2 coquillages, 2 fibres) | touche plus rapide, 2–3 poissons |

### 5.3 Minerais 🟡
- Pioche de base : pierre, minerai pauvre. Pioche améliorée : **métal et or**. **Pas de diamant** (rester loin de Minecraft).
- Usage du métal et de l'or **à décider** : crafts élaborés, maisons plus solides, peut-être des armes.

### 5.4 Pêche ✅
- Point de pêche visible par une **grappe de bulles** qui éclatent en ronds (style Animal Crossing), placé à distance du héros.
- Pas de pêche à travers un plancher : les effets d'eau (bulles, ronds, reflets, sillage) sont masqués sous le bois.
- 🟡 Canne améliorée : remonte parfois une **bouteille avec un fragment de carte** menant à un spot de plongée (la pêche nourrit l'exploration, les trésors restent sous l'eau).

### 5.5 Construction ✅
Plancher (y compris sur pilotis au-dessus de l'eau), murs, portes, toit, clôture, coffre, lit, établi, feu de camp, escaliers.

### 5.6 Ferme ✅
Labourer, semer, arroser (seau), récolter. La pluie arrose.

## 6. Le héros

### 6.1 Fiche personnage 🟡
- **Un mec lambda qui n'a pas demandé à être là.** Il a l'allure du héros de survie (carrure, voix grave à la Reacher), mais c'est un costume qu'on lui a collé en l'envoyant dans un énième jeu de survie.
- **Bas du front en surface, intelligent en dessous.** Second degré, ironie, sarcasme amusé. Il voit très bien que le joueur est coincé dans le même genre de jeu que lui.
- **Ambivalence.** Par moments, une sensibilité inattendue lui échappe, comme une épiphanie qu'il ne s'explique pas (« Il pleut sur mon île comme il pleut sur mon cœur »). Ce n'est **pas** la brute de Gears of War : pas ce lexique-là.
- **Une compassion pour les choses**, même inanimées, qui surgit sans prévenir. À doser : c'est une facette, pas un registre permanent.
- **Huit pixels, une personnalité.** Il est minuscule et n'a presque pas d'animation : tout passe par les mots. Le pari du jeu, c'est qu'on s'attache à une bouillie de 8 pixels uniquement par ce qu'il dit.
- **Réutilisable.** Le personnage doit pouvoir exister ailleurs (autre jeu, autre support) et rester reconnaissable.
- **Famille de référence :** *The Stanley Parable* (parodie de jeu, 4ᵉ mur, une voix qui commente le jeu en train de se jouer).

### 6.2 L'arc du héros 🟡 (textes à affiner ensemble)

**Principe.** Le vrai tuto, c'est le personnage. Les mécaniques, le joueur les connaît déjà (on a tous joué à Minecraft) : il suffit de « glisser pour bouger » et « toucher pour agir ». Le jeu prend le joueur à contre-pied de ses **réflexes appris** : il tape les arbres par habitude, et c'est là que le héros lui parle. Il commente le joueur, pas le jeu. Comme un pote sur le canapé à côté de toi, sauf que lui est dans le jeu.

**L'esprit du premier contact : une première rencontre.** Le joueur arrive en héros tout-puissant, sûr de lui : il connaît ce genre de jeu par cœur, il en existe des millions. Le héros l'observe avec une petite appréhension, comme quand on voit quelqu'un agir pour la première fois, puis il lui fait comprendre : *ici, ça marche pas comme ça. Et puis moi, je suis là.*
- Jamais agressif : malin. Des remarques qu'on pourrait faire à un ami, avec des références qui arrivent de biais (Nemo, la Petite Sirène…), pas des vannes frontales.

**1. Le silence.** Aucune réplique au début, même pas les refus. Le joueur croit jouer à un jeu de survie générique.

**2. Le premier contact.** Une seule fois par partie, au premier déclencheur qui arrive. Deux formats :
- **Obstination** (le joueur répète un geste en peu de temps) : le héros enchaîne sur « Bon, je me permets d'intervenir. »
- **Surprise** (un moment qui sort de nulle part) : un commentaire lambda, une pause, la caméra se recadre sur lui, puis « Bah ouais, tu pensais que t'étais tout seul ? » ou « Ah oui, je parle. Tu t'attendais à quoi ? »

Ensuite, une ligne de cadrage : « C'est quand même ma vie qui est en jeu. »

| Déclencheur | Seuil | Format | Première réplique (brouillon) |
|---|---|---|---|
| Arbre à mains nues | 8–10 coups en 20 s | obstination | réflexe Minecraft démasqué |
| Taper partout dans le décor | plusieurs objets en peu de temps | obstination | « Tu me dis s'il te plaît pour que j'y aille ? Et accessoirement, t'as un joystick si tu glisses le doigt. » |
| Toucher le héros | plusieurs fois de suite | obstination | « Quoi ? Ça fait plusieurs fois que tu me tapes. Qu'est-ce qui se passe ? » |
| Sac ouvert pour rien | plusieurs ouvertures sans rien ramasser | obstination | « Tu as perdu quelque chose ? » |
| Menus ouverts/fermés en boucle | plusieurs fois en peu de temps | obstination | « Arrête, j'ai le vertige. » |
| Carte ouverte | première ouverture | surprise | « Tu t'es perdu ? » |
| Sac plein | première fois | surprise | « Bon, là, ça commence à devenir lourd. » |
| Premier feu de camp, rapide | peu d'actions avant | surprise | « Eh ben dis donc, t'as été rapide. » |
| Premier feu de camp, long | beaucoup d'actions ou de temps | surprise | « J'ai cru que tu y arriverais pas. » |
| Cinématique | 2–3 min d'immobilité | surprise | « Ouais, c'est vrai que c'est beau, hein. » |
| Détresse | feu sans camp, 1–2 nuits, faim et fatigue basses | obstination | à écrire |
| Large en mer | nage loin vers le large (ou évite l'ombre sous l'eau) | surprise | « Tu penses qu'on va aller où comme ça ? » puis une réf : « T'es parti chercher Nemo ? » / « Tu te prends pour la Petite Sirène ? » |
| Requin (l'ombre sous l'eau) | après une **mort** et réapparition | obstination | « Je me permets d'intervenir. Je viens de me faire grailler en sushi par un requin. » |
| Filet de sécurité | ≈ 6 min sans aucun autre déclencheur (à confirmer) | surprise | « Tu te débrouilles bien, en fait. J'osais pas te déranger. » |

**Écartés :** nager dès le début (il laisse faire), pêcher sans canne (impossible), tourner en rond (inutile), dormir sans lit (impossible).
**Requin :** c'est l'ombre sous l'eau déjà présente (créature volontairement floue).

**3. Le duo.** Les punchlines s'activent. Il réagit aux gestes du joueur comme s'il l'entendait, sans jamais afficher de choix de dialogue : on n'a pas l'impression de *pouvoir* dialoguer, on a l'impression *qu'il y a quelqu'un*. Un déclencheur ne rejoue jamais deux fois la même phrase.

### 6.3 Répliques ✅

**Retour en 3 temps (24 déc. 2026) :** 1) dès le début, seulement les refus et leurs indices ; 2) une réplique par étape de l'île 1, une seule fois (`STEP_LINES`) ; 3) l'ambiance à partir du matin du jour 2 (`SAY_RULES.chatDay`). Le premier contact scénarisé (6.2) reste en pause (`CONTACT_ON`).

Voir `REPLIQUES.md` pour le ton et les règles. Les textes vivent dans le carnet `SAY_LINES` du jeu.

- Affichage : texte qui s'écrit lettre par lettre au-dessus du héros, même police que le tuto, petit son de voix grave.
- Fréquence : **au plus 1 action sur 3**, jamais deux répliques à moins de 20 s. Un même refus (pas d'outil) ne reparle pas avant 25 s (sac plein : 20 s) ; la bulle d'outil prend le relais.
- Lisibilité : répliques et messages de tuto ont un **contour** sombre (lisible sur sable et fonds clairs) ✅.
- Personnages récurrents : le lapin s'appelle **Daxter** (rare : Pikachu).

## 7. Narration (en cours) 🟡
Pas d'histoire classique : le récit, c'est le héros qui commente son propre jeu de survie (voir 6.2). Ton décalé, autodérision, références détournées aux grands jeux du genre, 4ᵉ mur cassé avec parcimonie.

## 8. Technique
- Un seul fichier HTML, sans dépendance. Canvas 2D + passe WebGL (tilt-shift).
- Sons entièrement synthétisés (WebAudio).
- FR / EN (choix dans le menu, sinon langue du téléphone).
- Sauvegarde locale (localStorage), effacée à chaque build pendant le développement.

## Poules (ajouté le 12 déc. 2026, BUILD -05)

- Pas de blé, pas d'œuf : une poule affamée montre une bulle blé ; 1 blé = 2 œufs environ 45 s plus tard. Aucune punition.
- Une poule nourrie est apprivoisée (sauvegardée), suit le héros jusqu'à la ponte (seulement si on l'a nourrie ; pas de rebelle).
- Enclos fermé (clôtures + porte) : elle s'y installe. La porte s'ouvre et se ferme au toucher et pulse tant qu'elle est ouverte avec une poule apprivoisée à côté.
- Déplacer un objet placé : maintenir le doigt dessus, ou n'importe où quand il a le focus.
