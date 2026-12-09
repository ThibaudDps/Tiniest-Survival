# Tiniest Survival

Jeu de survie cozy en pixel art, vue de dessus, jouable sur mobile au doigt.
Un héros de 8 pixels qui se prend pour un conquérant de jeu de survie, dans un monde minuscule et tout doux.

**Jouer :** ouvrir `Tiniest_Survival.html` dans un navigateur (aucune installation, un seul fichier).

## Le dépôt

| Fichier | Rôle |
|---|---|
| `Tiniest_Survival.html` | Le jeu complet (code, sprites, sons générés, textes FR/EN). |
| `index.html` | Redirige vers le jeu, pour le publier avec GitHub Pages. |
| `docs/GDD.md` | Game design : vision, DA, systèmes, décisions prises. |
| `docs/REPLIQUES.md` | Ton du héros et règles d'écriture des répliques. |
| `docs/BACKLOG.md` | Ce qui reste à faire, idées en attente, pistes abandonnées. |

## Ajouter des répliques

Dans `Tiniest_Survival.html`, cherche `RÉPLIQUES DU HÉROS` : c'est le carnet `SAY_LINES`.
Le mode d'emploi est en commentaire juste au-dessus. Les règles de ton sont dans `docs/REPLIQUES.md`.

## Publier en ligne (GitHub Pages)

Settings → Pages → Branch `main`, dossier `/ (root)`. Le jeu sera accessible à `https://<ton-compte>.github.io/<nom-du-depot>/`.

## Sauvegardes

Pendant le développement, chaque nouvelle version (`CFG.BUILD`) efface la sauvegarde (`RESET_ON_UPDATE: true`).
À passer à `false` avant une vraie sortie.
