# Analyse du sujet

Document de cadrage rédigé avant le développement, en suivant la démarche de la skill `check-instructions`. Il sert de référence pour la checklist ([CHECKLIST.md](../CHECKLIST.md)) et pour la vérification finale.

## 1. Fichiers lus

| Fichier | Catégorie | État |
|---|---|---|
| `Sujet.md` | Consigne du projet | Lu en entier |
| `.skills/check-instructions.md` | Méthode d'analyse de consigne | Lu en entier |
| `.skills/redaction-etudiant.md` | Règles de rédaction des écrits | Lu en entier |
| Dépôt Git | Aucun commit, aucun code existant | Vérifié |

Remarque : l'état Git initial mentionnait un `Sujet.pdf` non suivi. Ce fichier n'existe plus dans le dossier ; seul `Sujet.md` est présent, c'est lui qui fait foi.

## 2. Ce qui est demandé

Implémenter puis comparer plusieurs algorithmes de partitionnement spatial dans un monde 2D peuplé d'objets statiques ou mobiles. Le système doit répondre à quatre besoins : requête de zone (rectangle ou cercle), k plus proches voisins d'un point, détection de toutes les paires en collision, mise à jour lors des déplacements.

Les verbes de consigne sont « implémenter », « analyser la performance », « comparer », « mesurer », « indiquer la complexité théorique », « confronter », « conclure en justifiant ». Le livrable attendu est donc à la fois un code fonctionnel et une analyse expérimentale argumentée.

## 3. Barème

Le sujet ne fournit pas de barème. Barème déduit de la consigne (pondérations indicatives, non officielles) :

| Critère déduit | Poids estimé | Ce qu'il faut démontrer |
|---|---|---|
| Fonctionnalités (zone, kNN, collisions, mise à jour) | élevé | Les 4 opérations existent pour chaque structure et donnent le même résultat que la force brute |
| Algorithmes minimum (naïf, grille/hash, arbre) | élevé | Les trois familles sont implémentées proprement |
| Protocole expérimental (N, répartition, taille, statique/dynamique) | élevé | Les 4 axes de variation sont couverts, mesures reproductibles |
| Mesures (construction, requête, mise à jour, mémoire) | élevé | Les 4 métriques sont mesurées pour chaque algorithme |
| Complexités théoriques et confrontation aux mesures | moyen | Tableau des complexités, pentes log-log comparées |
| Conclusion par type de jeu, justifiée | moyen | Recommandations argumentées à partir des mesures |
| Bonus (SAP, BVH dynamique, parallélisme, 3D) | bonus | Au moins un bonus réalisé |
| Visualisation | bonus (« appréciée ») | Affichage des structures et des collisions |
| Qualité du code, tests, README | implicite | Code structuré, tests automatisés, instructions de lancement |

## 4. Contraintes clés

| Point | Contenu du sujet |
|---|---|
| Langage | Non imposé |
| Dimension | 2D obligatoire, 3D en bonus |
| Taille des scènes | De quelques centaines à plusieurs dizaines de milliers d'objets |
| Format du rendu | Non précisé |
| Longueur du rapport | Non précisée |
| Date de rendu | Non précisée |
| Travail individuel ou en groupe | Non précisé |
| Références fournies | Bentley 1975, Finkel & Bentley 1974, Cohen et al. 1995, Teschner et al. 2003, Karras 2012 |

## 5. Ambiguïtés et interprétation retenue

| Ambiguïté | Interprétation retenue par défaut |
|---|---|
| Langage libre | TypeScript sur Node.js : même langage pour les algorithmes, les benchmarks et la visualisation web ; le JIT V8 sur tableaux typés donne des temps exploitables jusqu'à 50 000 objets |
| Forme des objets | Disques (centre + rayon), forme courante pour les entités de jeu ; la boîte englobante sert aux structures |
| Distance du kNN | Distance euclidienne entre le point et le centre de l'objet |
| « Objets dans une zone » | Objets dont le disque intersecte la zone (pas seulement le centre) |
| Collision | Deux disques en contact ou en recouvrement (distance des centres ≤ somme des rayons) |
| Variation de N | Densité constante : la taille du monde croît avec N, pour que le nombre de collisions reste proportionnel à N et que les pentes mesurées reflètent la structure, pas l'explosion du nombre de paires |
| Format des livrables | Dépôt Git avec code, tests, README, document d'architecture, rapport Markdown avec figures |
| Mesure mémoire | Estimation analytique par structure, recoupée par une mesure du tas V8 (`heapUsed`) |
| Bonus | Sweep and Prune et BVH dynamique ; parallélisation et 3D non traitées (perspectives) |

## 6. Solution proposée

Sept index spatiaux partageant une même interface `SpatialIndex` :

1. force brute (référence) ;
2. grille uniforme bornée ;
3. spatial hashing au sens de Teschner et al. (table de hachage de taille fixe, monde non borné) ;
4. quadtree « lâche » (loose quadtree, facteur 2) avec découpage selon la capacité et fusion des nœuds sous-peuplés ;
5. kd-tree statique de Bentley, découpage à la médiane, reconstruit à chaque image ;
6. BVH dynamique (arbre AABB incrémental avec boîtes élargies et rotations d'équilibrage) ;
7. Sweep and Prune avec tri par insertion qui exploite la cohérence temporelle (I-COLLIDE).

Une campagne de benchmarks fait varier N, la répartition, la taille et la dynamique, mesure les quatre métriques, vérifie au passage que chaque structure trouve exactement les mêmes collisions que la force brute, et produit des courbes SVG. Une visualisation web interactive affiche chaque structure, les collisions et les requêtes.

## 7. Plan de réalisation

| Étape | Critères couverts | Fichiers |
|---|---|---|
| Socle : géométrie, monde, générateur de scènes, interface | Fonctionnalités | `src/core/*` |
| Force brute, grille, spatial hash | Algorithmes minimum | `src/structures/*` |
| Quadtree, kd-tree, BVH dynamique, SAP | Arbre + bonus | `src/structures/*` |
| Tests de conformité contre la force brute | Qualité, correction | `tests/*` |
| Banc de mesure et génération des figures | Protocole, mesures | `bench/*`, `results/*`, `docs/figures/*` |
| Visualisation web | Visualisation | `viz/*` |
| Architecture, rapport, README | Complexités, conclusion | `docs/*`, `README.md` |
| Vérification finale | Tous | `CHECKLIST.md` |

## 8. Risques

| Risque | Parade |
|---|---|
| Force brute trop lente à 50 000 objets (1,25 milliard de paires) | Budget de temps par mesure, nombre de répétitions adaptatif |
| Bruit des mesures en JavaScript (JIT, ramasse-miettes) | Échauffement, médiane de plusieurs répétitions, GC forcé entre les mesures |
| Mesure mémoire imprécise sous V8 | Double approche : estimation analytique et delta de tas, écarts discutés |
| Informations administratives absentes (noms, groupe, date) | Marqueurs `[À COMPLÉTER : …]` |
