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
- **Mode cinématique** : après 12 s sans rien faire, l'ATH s'efface et la caméra tourne lentement autour du héros. Tout toucher ramène l'ATH ✅.

## 4. Boucle de jeu

Récolter → fabriquer → construire → cultiver / pêcher / cuisiner → explorer. Cycle jour/nuit, météo (pluie), besoins (faim, chaleur, énergie), mini système RPG (XP par compétence), recettes à découvrir.

## 5. Systèmes

### 5.1 Bois ✅
- **Sans hache** : seuls les **troncs au sol** se ramassent (1–2 bois). Ils sont nombreux, surtout près du départ.
- **Arbres et souches** demandent la hache. Sans elle, le héros refuse avec une réplique.
- Avec hache : 3–4 bois par arbre.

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

## 6. Le héros et ses répliques ✅

Voir `REPLIQUES.md` pour le ton et les règles. Les textes vivent dans le carnet `SAY_LINES` du jeu.

- Affichage : texte qui s'écrit lettre par lettre au-dessus du héros, même police que le tuto, petit son de voix grave.
- Fréquence : **au plus 1 action sur 3**, jamais deux répliques à moins de 12 s. Les refus (pas d'outil, sac plein) parlent à chaque fois.
- Personnages récurrents : le lapin s'appelle **Daxter** (rare : Pikachu).

## 7. Narration (en cours) 🟡
Pas d'histoire classique : le récit, c'est le héros qui commente son propre jeu de survie. Ton décalé, autodérision, références détournées aux grands jeux du genre, 4ᵉ mur cassé avec parcimonie.

## 8. Technique
- Un seul fichier HTML, sans dépendance. Canvas 2D + passe WebGL (tilt-shift).
- Sons entièrement synthétisés (WebAudio).
- FR / EN (choix dans le menu, sinon langue du téléphone).
- Sauvegarde locale (localStorage), effacée à chaque build pendant le développement.
