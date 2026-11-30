Algorithmes pour les jeux - partitionnement spatial (detection de plus proches voisins / IA)

L'objectif de ce projet est d'implémenter et d'analyser la performance de plusieurs algorithmes de partitionnement spatial utilisés dans les jeux vidéo, notamment pour identifier les objets proches d'une position ou présents dans une région donnée. Ces algorithmes sont au cœur de la détection de collision, mais servent aussi pour l'IA (ennemis à portée), le rendu (objets visibles) ou les simulations de particules.

Vous travaillerez dans un monde 2D (ou 3D en bonus) contenant un grand nombre d'objets, statiques ou en mouvement.

Votre système devra permettre de :

Trouver tous les objets présents dans une zone donnée (rectangle ou cercle)
Trouver le ou les k objets les plus proches d'un point
Détecter toutes les paires d'objets en collision
Mettre à jour la structure lorsque les objets se déplacent

Vous devrez implémenter au minimum :

Une approche naïve (force brute) servant de référence
Une grille uniforme ou un spatial hashing
Une structure arborescente parmi : quadtree, kd-tree, BVH

Les plus motivés pourront ajouter Sweep and Prune, un BVH dynamique ou une version parallélisée.

Vous comparerez ces algorithmes en faisant varier les conditions :

Le nombre d'objets (de quelques centaines à plusieurs dizaines de milliers)
La répartition des objets (uniforme ou regroupés en amas)
La taille des objets (homogène ou très variable)
Le caractère statique ou dynamique de la scène

Pour chaque algorithme, vous mesurerez le temps de construction, le temps de requête, le coût de mise à jour et l'occupation mémoire. Vous indiquerez la complexité théorique des opérations et la confronterez à vos mesures.

Vous devrez enfin conclure sur l'algorithme le plus adapté selon le type de jeu ou de scène, en justifiant vos choix. Une visualisation (même simple) des structures et des collisions détectées sera appréciée.

Bentley (1975), Multidimensional binary search trees used for associative searching : l'article original du kd-tree, très accessible.
Finkel & Bentley (1974), Quad trees: a data structure for retrieval on composite keys : l'origine du quadtree.
Cohen et al. (1995), I-COLLIDE : introduit Sweep and Prune avec exploitation de la cohérence temporelle.
Teschner et al. (2003), Optimized Spatial Hashing for Collision Detection of Deformable Objects : le spatial hashing appliqué à la collision.
Karras (2012), Maximizing Parallelism in the Construction of BVHs, Octrees, and k-d Trees : plus avancé, pour les motivés (construction sur GPU).