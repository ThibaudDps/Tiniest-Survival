# Le héros — ton et répliques

Les répliques sont stockées dans le jeu (`SAY_LINES`, chercher `RÉPLIQUES DU HÉROS`). Ce document fixe **comment** les écrire.

## Le personnage
- Le **cliché du héros de survie** : gros dur, voix à la Schwarzenegger, persuadé d'être un conquérant.
- Il mesure 8 pixels dans un monde cozy. **Le monde ne lui répond jamais** : l'arbre, le poisson, la poule restent muets. Ce silence rend ses grandes déclarations ridicules.
- Il est parfois lucide sur le fait d'être dans un jeu (4ᵉ mur).

## La voix (règle principale)
Il ne corrige jamais le joueur : il est dans la même galère, et il dit des choses sorties de leur contexte, drôles par l'absurde.

1. La vanne vise lui-même ou le monde, **jamais le joueur**. Pas de reproche.
2. Il dit « je » ou « on » (« On est pas dans Minecraft »), pas « tu ».
3. Quand quelque chose bloque, il y a **toujours un petit indice** (hache, pioche, établi), compréhensible même si la blague tombe à plat.
4. On met sur la piste, on n'explique pas tout : la logique du genre (ressources → établi → outils) est déjà connue.
5. Si le joueur bloque encore, il blague moins et aide plus.

Formule récurrente : **l'horoscope** (« L'horoscope me dit : [chose à faire]. Typique des Poissons, ça. »), le signe peut changer.

Trois gestes, à alterner : **la théorie absurde** (« Si c'est pas une table ouija… »), **le faux souvenir** (« Mamie mentait. »), **la tendresse qui lui échappe** (« Désolé, l'arbre. »).

## Le ton
- **Bas du front mais réfléchi.** Jamais vulgaire. Pas de gros mots : des faux jurons (« zut ») ou une fin coupée (« une flèche dans le c… »).
- **Références détournées, jamais citées telles quelles.** On commence comme l'original, on finit autrement (« Impossible de dormir, il y a un monstre dans le coin. Moi. »).
- Références : Minecraft, Zelda, Dark Souls, Skyrim, Stardew Valley, The Forest, Don't Starve, Subnautica, Terminator, Pokémon, Jak and Daxter… Garder les plus iconiques ; une référence trop pointue vieillit mal.
- Dosage : environ **1 réplique sur 6** en référence, **1 sur 5** qui casse le 4ᵉ mur. Au-delà, ça devient un recueil de mèmes.

## Règles d'écriture
- **32 caractères max par ligne, 2 lignes max.** Sinon le jeu passe en police plus petite (repli, pas une règle).
- ≤ 6 mots : une seule ligne. Au-delà, coupure automatique, de préférence après un point ou une virgule.
- `|` force le retour à la ligne.
- `!` en tête : réplique **rare** (≈ 1 fois sur 8).
- `{n}` : numéro du jour (situation `dawn`).
- Toujours écrire la version **FR et EN**. L'anglais n'est pas une traduction mot à mot : il garde la blague.

## Répliques d'étape (île 1, `STEP_LINES`)
Une fois par partie. Deux phrases = tirage au sort.

| Moment | Réplique |
|---|---|
| Nouvelle partie | Haaan… Où suis-je ? puis J’avoue, j’ai passé la cinématique… / Ça m’apprendra à m’endormir sur une bouée. / Et c’est reparti pour un nouveau let’s play ! (seulement s’il y a déjà eu une partie avant) |
| Bois + pierres en poche (recette du feu) | Soit le marteau a une idée, soit il est hanté. |
| Feu éteint touché sans bois | Un feu sans bois, c’est comme une pizza sans ananas. |
| Premier feu posé (il s’allume tout seul) | Ne pas. Tout. Brûler. / Du feu. L’humanité avance. |
| Premier poisson cuit | Un poisson pas cuit, c’est un sushi. |
| Premier établi | Une table sans chaises. On fera des outils, du coup. / Et paf, sans regarder la notice. |
| Premier coup de hache | Rien de personnel, l’arbre. |
| Premières planches | (rien, volontairement) |
| La nuit tombe, pas de lit (1 partie sur 3) | Il va faire tout noir ! |
| Nuit noire, toujours pas de lit | T’aurais pas vu un magasin de literie dans le coin ? |

## Nouvelle recette (`recipe`)
Dès le premier jour, quand l'encart de recette sort du marteau, au plus une fois par minute. Les répliques d'étape passent avant.

- Tiens ? J’ai le marteau qui vibre. (seulement si le marteau pulse)
- J’ai appris quelque chose !
- Je pensais pas que ces trucs iraient ensemble.
- Une nouvelle entrée dans mon bouquin de recettes !
- Ah ? Un nouveau truc à crafter.

## Autour du feu
Pour montrer l'importance du feu sans donner de consigne. Dès le premier jour (`early: 1`).

| Moment | Réplique |
|---|---|
| Immobile près du feu (`spotFire`) | Le feu. La première télé de l’humanité. / D’abord le feu. Puis la roue. Puis les réunions. / Le crépitement. L’ASMR des vrais. / Je regarde le feu. Le feu me regarde. |
| Feu allumé le soir, avec un lit (`fireBed`) | Allez, un feu et au lit. |

## Modes de déclenchement
| Mode | Quand |
|---|---|
| `refus` | À chaque fois (le joueur a besoin du retour). |
| `action` | 1 action sur 3 max, 12 s entre deux répliques, ~90 s avant de reparler de la même action. |
| `situation` | Quand elle arrive, avec une pause propre (`cd`, en secondes). |
| `chance: 0.6` | Ne parle que 6 fois sur 10. |

## Situations branchées
Refus : arbre, souche, sac plein · Actions : couper, miner, pêcher, feu, craft, construire, labourer, parcelle riche, cuisiner, baies, noix de coco, coquillage, blé · Situations : nouvel objet, nuit, pluie, froid, nage, apnée, faim, coucher, réveil, lapin, poule, nouveau jour, bord de carte, longue marche, inactivité, nouvelle partie, évanouissement, moments calmes (selon le lieu), cinématique.

**Dans le carnet, pas encore branché :** grottes, cascades (ces lieux n'existent pas encore).

## Écartées (à ne pas réintroduire)
- Références à « Inachevés » (Orelsan/Gringe) : c'était un test.
- « Je suis un survivant, pas un spéléologue », « Règle n°1 : ne jamais creuser tout droit », Lunker, Fallout 4, références Dark Souls en trop (mimic, « VOUS ÊTES MORT »).

## Besoins : répliques validées (12 déc. 2026, pas encore dans le jeu)

| Besoin | Alerte | Critique |
|---|---|---|
| Faim | J’ai un petit creux. On se fait un resto ? / Mon ventre propose une réunion. | Miam, un arbre. / Ce caillou a l’air trop appétissant. |
| Froid | Mes orteils demandent leur mutation. / Fait pas chaud. Un feu, ça se tente ? | Pas loin d’être un glaçon. / Je suis actuellement au rayon surgelés. Il me faut un feu. |
| Chaud | On laisse dorer à feu doux. Thermostat 6. / J’ai soif. Genre, très soif. | Je cuis. Littéralement. / Ça sent bon le cochon grillé. Ah, c’est moi. |
| Fatigue | Je ferais bien une sieste. / On couperait pas le jeu pour aller se pieuter ? | J’ai le marchand de sable au tél. Il veut me voir maintenant. / Ça va être tout noir ! |
