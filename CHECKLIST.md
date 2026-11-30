# Checklist des exigences du sujet

Extraite de [Sujet.md](Sujet.md). Un point n'est coché que lorsqu'un fichier du dépôt y répond. Les points « partiel » ou « non traité » sont signalés comme tels.

## Livrables et modalités

| Exigence | Source dans le sujet | Fichier(s) qui y répondent |
|---|---|---|
| [x] Code source des algorithmes | « implémenter » | [src/structures/](src/structures/), [src/core/](src/core/) |
| [x] Analyse de performance écrite (rapport) | « analyser la performance », « comparer » | [docs/RAPPORT.md](docs/RAPPORT.md) |
| [x] Format du rendu | Non précisé : dépôt Git avec code, tests, README, rapport Markdown | [README.md](README.md), [docs/ANALYSE_SUJET.md](docs/ANALYSE_SUJET.md) § 5 |
| [x] Langage imposé | Non précisé : TypeScript retenu et justifié | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) § 1 |
| [ ] Date de rendu | Non précisée par le sujet | Marqueur `[À COMPLÉTER]` dans [README.md](README.md) et [docs/RAPPORT.md](docs/RAPPORT.md) |
| [x] Barème | Non fourni : barème déduit | [docs/ANALYSE_SUJET.md](docs/ANALYSE_SUJET.md) § 3 |

## Fonctionnalités

| Exigence | Fichier(s) qui y répondent |
|---|---|
| [x] Monde 2D avec un grand nombre d'objets statiques ou mobiles | [src/core/World.ts](src/core/World.ts), [src/core/scenario.ts](src/core/scenario.ts) |
| [x] Trouver tous les objets dans une zone rectangulaire | `queryRect` de chaque structure, [src/core/SpatialIndex.ts](src/core/SpatialIndex.ts) |
| [x] Trouver tous les objets dans une zone circulaire | `queryCircle` de chaque structure |
| [x] Trouver les k objets les plus proches d'un point | `nearest` de chaque structure, [src/core/heaps.ts](src/core/heaps.ts) |
| [x] Détecter toutes les paires d'objets en collision | `collisions` de chaque structure |
| [x] Mettre à jour la structure lorsque les objets se déplacent | `update` de chaque structure, testé dans [tests/structures.test.ts](tests/structures.test.ts) |

## Algorithmes

| Exigence | Fichier(s) qui y répondent |
|---|---|
| [x] Approche naïve (force brute) de référence | [src/structures/BruteForce.ts](src/structures/BruteForce.ts) |
| [x] Grille uniforme ou spatial hashing | [src/structures/UniformGrid.ts](src/structures/UniformGrid.ts) et [src/structures/SpatialHash.ts](src/structures/SpatialHash.ts) (les deux) |
| [x] Structure arborescente : quadtree, kd-tree ou BVH | [src/structures/LooseQuadtree.ts](src/structures/LooseQuadtree.ts), [src/structures/KdTree.ts](src/structures/KdTree.ts) et [src/structures/DynamicBVH.ts](src/structures/DynamicBVH.ts) (les trois) |
| [x] Bonus : Sweep and Prune | [src/structures/SweepAndPrune.ts](src/structures/SweepAndPrune.ts) |
| [x] Bonus : BVH dynamique | [src/structures/DynamicBVH.ts](src/structures/DynamicBVH.ts) |
| [ ] Bonus : version parallélisée | Non traité, discuté en perspective dans [docs/RAPPORT.md](docs/RAPPORT.md) § 7 |
| [ ] Bonus : monde 3D | Non traité, discuté en perspective dans [docs/RAPPORT.md](docs/RAPPORT.md) § 7 |

## Protocole expérimental

| Exigence | Fichier(s) qui y répondent |
|---|---|
| [x] Faire varier le nombre d'objets (centaines à dizaines de milliers) | 500 à 50 000 : [bench/run.ts](bench/run.ts), [docs/RAPPORT.md](docs/RAPPORT.md) § 3.1 |
| [x] Faire varier la répartition (uniforme / amas) | [src/core/scenario.ts](src/core/scenario.ts), quatre panneaux de chaque figure |
| [x] Faire varier la taille des objets (homogène / très variable) | [src/core/scenario.ts](src/core/scenario.ts) (rapport 32 entre extrêmes) |
| [x] Faire varier le caractère statique / dynamique de la scène | Phases statique et dynamique de [bench/run.ts](bench/run.ts), expérience de mobilité 0 / 10 / 50 / 100 % ([docs/RAPPORT.md](docs/RAPPORT.md) § 4.5) |
| [x] Mesurer le temps de construction | [docs/figures/build.svg](docs/figures/build.svg), [docs/RAPPORT.md](docs/RAPPORT.md) § 4.2 |
| [x] Mesurer le temps de requête | [docs/figures/query-rect.svg](docs/figures/query-rect.svg), [query-circle.svg](docs/figures/query-circle.svg), [query-knn.svg](docs/figures/query-knn.svg), § 4.3 |
| [x] Mesurer le coût de mise à jour | [docs/figures/update.svg](docs/figures/update.svg), [frame.svg](docs/figures/frame.svg), [mobility.svg](docs/figures/mobility.svg), § 4.5 |
| [x] Mesurer l'occupation mémoire | Estimation et mesure du tas : [docs/figures/memory.svg](docs/figures/memory.svg), § 4.6 |

## Analyse

| Exigence | Fichier(s) qui y répondent |
|---|---|
| [x] Complexité théorique des opérations pour chaque algorithme | [docs/RAPPORT.md](docs/RAPPORT.md) § 2, [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) § 4, en-tête de chaque fichier de [src/structures/](src/structures/) |
| [x] Confrontation complexité théorique / mesures | Pentes log-log : [docs/RAPPORT.md](docs/RAPPORT.md) § 5, [results/summary.md](results/summary.md) |
| [x] Conclusion : algorithme le plus adapté selon le type de jeu ou de scène, justifiée | [docs/RAPPORT.md](docs/RAPPORT.md) § 6 et § 8 |
| [x] Visualisation des structures et des collisions détectées (appréciée) | Interactive : [viz/](viz/) (`npm run viz`) ; statique : [docs/figures/structures.svg](docs/figures/structures.svg) |
| [x] Références bibliographiques du sujet exploitées | Les cinq articles cités et utilisés dans [docs/RAPPORT.md](docs/RAPPORT.md) (Karras 2012 en perspective seulement) |

## Exigences de la demande (hors sujet)

| Exigence | Fichier(s) qui y répondent |
|---|---|
| [x] Document d'architecture (choix, algorithmes, structures, complexités, organisation) | [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) |
| [x] Tests unitaires et tests de performance | 97 tests : [tests/](tests/) ; banc de performance : [bench/](bench/) |
| [x] README : présentation, installation, utilisation, architecture, résultats | [README.md](README.md) |
| [x] Écrits conformes à la skill redaction | [docs/RAPPORT.md](docs/RAPPORT.md), [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) (relecture des formules interdites faite) |
| [x] Éléments non renseignables marqués `[À COMPLÉTER : …]` | [README.md](README.md), [docs/RAPPORT.md](docs/RAPPORT.md) (en-têtes) |
| [x] Commits réguliers sur le dépôt temporaire | Historique Git |
