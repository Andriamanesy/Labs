# 📊 Structures de Données & Algorithmes (DSA) - Programme d'Apprentissage

## Vue d'ensemble

Programme complet de **200 exercices** structurés en **5 niveaux progressifs**.

**Approche** : Du débutant absolu à expert capable de résoudre les problèmes "Hard" en entretien technique.

**Durée Estimée** : 12-16 semaines (20-25 exercices/semaine, ~2-3h par exercice)

---

## 🔑 Patterns & Techniques Clés à Maîtriser

| Technique | Niveaux | Cas d'Utilisation |
|-----------|---------|-------------------|
| **Two Pointers** | 1-3 | Arrays triés, palindromes, fenêtres |
| **Sliding Window** | 1-3 | Sous-arrays, sous-strings, optimisation |
| **Binary Search** | 2-4 | Recherche triée, optimisation O(log n) |
| **Hash Map/Set** | 2-5 | Déduplication, recherche O(1) |
| **BFS/DFS** | 3-5 | Graphes, arbres, paths |
| **Backtracking** | 4-5 | Combinaisons, permutations, puzzles |
| **Dynamic Programming** | 4-5 | Optimisation, état mémorisé |
| **Divide & Conquer** | 4-5 | Tri, problèmes récursifs |

---

## 📈 Répartition des 200 exercices

| Niveau | Focus Principal | Exercices | % |
|--------|-----------------|-----------|-----|
| **1 - Fondations** | Arrays, Strings, Récursion, Big O | 30 | 15% |
| **2 - Structures Linéaires** | Listes chaînées, Piles, Files | 35 | 17.5% |
| **3 - Non-Linéaire** | Hash Maps, Arbres, Heaps | **55** | **27.5%** ⭐ |
| **4 - Algorithmes Avancés** | Graphes, Tris, Plus court chemin | 45 | 22.5% |
| **5 - Expert** | DP, Backtracking, Tries | 35 | 17.5% |

---

## ⚙️ Setup & Environnement

### Langages Recommandés
- **Python** (Recommandé) : Rapide à prototyper, parfait pour apprentissage
- **C++** : Pour optimisation, entretiens FAANG
- **Java** : Alternative, légèrement plus verbeux

### Outils Essentiels
- **IDE** : VS Code, PyCharm, CLion
- **Testing** : pytest (Python), GoogleTest (C++)
- **Visualisation** : visualgo.net, leetcode.com/playround
- **Timing** : `time` command pour mesurer perf

---

## ✅ Checklist Complétude par Exercice

```
Avant de valider un exercice :
☐ Code exécutable sans erreurs
☐ Tous les cas limites testés
☐ Complexité temps/espace validée
☐ Pas de hardcoding des cas limite
☐ Code lisible et commenté
☐ Performance répond aux contraintes
☐ Exercice suivant peut commencer
```

---

## 🟥 Niveau 1 : Les Fondations (30 exercices)

### 🧱 Bloc A : Complexité & Tableaux Basiques (Ex 1-10)

#### Exercice 1 : Inverser un tableau In-Place
- **Énoncé** : Inverser ordre des éléments sans créer nouveau tableau
- **Contrainte** : $O(n)$ temps, $O(1)$ espace
- **Temps Estimé** : 15 min
- **Technique** : Deux pointeurs convergeant vers le milieu
- **Indice** : Swap à chaque étape
- **Cas Limites à Tester** :
  - `[]` → `[]` (array vide)
  - `[1]` → `[1]` (single element)
  - `[1,2]` → `[2,1]` (deux éléments)
  - `[1,2,3,4,5]` → `[5,4,3,2,1]` (normal)

#### Exercice 2 : Max et Min en un seul passage
- **Énoncé** : Trouver max et min simultanément
- **Contrainte** : Une seule boucle for
- **Technique** : Initialiser avec premier élément, comparer à chaque itération

#### Exercice 3 : Palindrome (Ignorer espaces & casse)
- **Énoncé** : Vérifier si chaîne = palindrome
- **Contrainte** : $O(n)$ temps, $O(1)$ espace
- **Technique** : Deux pointeurs + filtrage caractères

#### Exercice 4 : Rotation d'un tableau (Right Rotation)
- **Énoncé** : Tourner de $k$ étapes vers la droite
- **Exemple** : `[1,2,3,4,5]`, $k=2$ → `[4,5,1,2,3]`
- **Contrainte** : $O(n)$ temps
- **Astuce** : Trois inversions (tout → invers k premiers → invers reste)

#### Exercice 5 : Fusionner deux tableaux triés
- **Énoncé** : Fusionner deux arrays triés en un seul
- **Contrainte** : $O(n + m)$ temps
- **Technique** : Deux pointeurs, comparer et avancer

#### Exercice 6 : Suite de Fibonacci (Récursion basique)
- **Énoncé** : Calculer $F(n)$ où $F(n) = F(n-1) + F(n-2)$
- **Base** : $F(0)=0$, $F(1)=1$
- **Note** : Complexité $O(2^n)$ (sera optimisée au niveau 5)

#### Exercice 7 : Factorielle (Récursion)
- **Énoncé** : $n! = n \times (n-1) \times \dots \times 1$
- **Contrainte** : $O(n)$ temps
- **Cas de base** : $0! = 1$ ou $1! = 1$

#### Exercice 8 : Compter les chiffres d'un nombre
- **Énoncé** : `compter_chiffres(2026)` → `4`
- **Contrainte** : Sans conversion string, que des maths
- **Indice** : Division par 10 enlève le dernier chiffre

#### Exercice 9 : Somme des éléments d'un tableau
- **Énoncé** : Sum(array) avec uniquement la récursion
- **Contrainte** : Interdiction de boucles
- **Formule** : `sum = premier_elem + sum(reste_array)`

#### Exercice 10 : Inverser une chaîne récursivement
- **Énoncé** : `reverse("abc")` → `"cba"`
- **Formule** : `reverse(s) = reverse(s[1:]) + s[0]`
- **Contrainte** : $O(n)$ temps

---

### 🔄 Bloc B : Avancer avec les Tableaux (Ex 11-20)

#### Exercice 11 : Supprimer doublons d'un tableau trié (In-Place)
- **Énoncé** : Array trié, garder éléments uniques, retourner $k$ (taille finale)
- **Contrainte** : $O(n)$ temps, $O(1)$ espace
- **Technique** : Deux pointeurs (écriture & lecture)

#### Exercice 12 : Two Sum (Tableau Trié)
- **Énoncé** : Trouver indices de deux nombres additionnés = target
- **Contrainte** : $O(n)$ temps, $O(1)$ espace
- **Technique** : Pointeur début & fin, ajuster en fonction somme

#### Exercice 13 : Somme maximale d'un sous-tableau de taille K (Sliding Window)
- **Énoncé** : Max sum d'une fenêtre contiguë de taille exactement $k$
- **Contrainte** : $O(n)$ (éviter $O(n \times k)$)
- **Technique** : Fenêtre glissante (add nouveau, remove ancien)

#### Exercice 14 : Déplacer tous les zéros à la fin
- **Énoncé** : Move all 0s to end, garder ordre des non-zéros
- **Contrainte** : In-place, $O(n)$ temps
- **Technique** : Pointeur d'écriture avançant sur éléments non-nuls

#### Exercice 15 : Élément majoritaire (Boyer-Moore)
- **Énoncé** : Élément apparaissant > $\lfloor n/2 \rfloor$ fois
- **Contrainte** : $O(n)$ temps, $O(1)$ espace
- **Algo** : Vote de Boyer-Moore (candidat + compteur)

#### Exercice 16 : Recherche Binaire (Binary Search)
- **Énoncé** : Trouver target dans array trié
- **Contrainte** : $O(\log n)$ obligatoire
- **Indice** : `mid = low + (high - low) / 2`, ajuster bounds

#### Exercice 17 : Racine carrée entière
- **Énoncé** : $\lfloor\sqrt{x}\rfloor$ sans `sqrt()`
- **Contrainte** : $O(\log x)$
- **Note** : Recherche binaire déguisée cherchant $m$ où $m^2 \le x$

#### Exercice 18 : Première mauvaise version (First Bad Version)
- **Énoncé** : Versions [1..n], si mauvaise → reste mauvaises
- **Constraint** : $O(\log n)$, minimiser appels API
- **Technique** : Recherche binaire sur le point bascule

#### Exercice 19 : Plus long commun préfixe
- **Énoncé** : Common prefix string dans array
- **Exemple** : `["fleur", "flux", "fleuve"]` → `"fl"`
- **Technique** : Comparer char par char avec première chaîne

#### Exercice 20 : Plus grand profit (Buy & Sell Stock)
- **Énoncé** : Acheter jour $i$, vendre jour $j > i$ → max profit
- **Contrainte** : $O(n)$ (pas de double boucle)
- **Indice** : Garder track du min price, calculer profit chaque jour

---

### 📐 Bloc C : Sous-tableaux, Tris & Matrices (Ex 21-30)

#### Exercice 21 : Sous-tableau Maximum (Kadane's Algorithm)
- **Énoncé** : Max sum d'une sous-suite contiguë
- **Exemple** : `[-2,1,-3,4,-1,2,1,-5,4]` → sous-suite `[4,-1,2,1]` sum=6
- **Contrainte** : $O(n)$ temps, $O(1)$ espace
- **Indice** : À chaque elem, décider d'ajouter ou recommencer

#### Exercice 22 : Tri à Bulles (Bubble Sort)
- **Énoncé** : Implémenter manuellement
- **Contrainte** : $O(n^2)$ pire cas
- **Optimisation** : Flag `swapped` pour s'arrêter si déjà trié

#### Exercice 23 : Tri par Insertion (Insertion Sort)
- **Énoncé** : Trier comme des cartes dans la main
- **Contrainte** : $O(n^2)$
- **Technique** : Insérer chaque élément à sa place parmi le trié

#### Exercice 24 : Élément manquant
- **Énoncé** : Array [0..n] contient $n$ éléments, un manque
- **Contrainte** : $O(n)$ temps, $O(1)$ espace
- **Formule** : Sum théorique ($\frac{n(n+1)}{2}$) - sum réelle = manquant

#### Exercice 25 : Intersection de deux tableaux
- **Énoncé** : Éléments communs, résultat unique
- **Contrainte** : $O(n \log n + m \log m)$ avec tri
- **Technique** : Trier + pointeurs sur chaque array

#### Exercice 26 : Transposée d'une matrice carrée
- **Énoncé** : Échanger lignes/colonnes in-place
- **Contrainte** : $O(n^2)$ temps, $O(1)$ espace
- **Indice** : Swap `[i][j]` ↔ `[j][i]`, démarrer j=i

#### Exercice 27 : Somme des diagonales
- **Énoncé** : Sum diagonale principale + diagonale secondaire
- **Attention** : Ne compter le centre qu'une fois si $n$ impair
- **Diagonale princ** : `[i][i]`; **Diag sec** : `[i][n-1-i]`

#### Exercice 28 : Somme par ligne (Row-Sum)
- **Énoncé** : Pour matrice $m \times n$, calculer sum de chaque ligne
- **Contrainte** : $O(m \times n)$
- **Indice** : Reset compteur début de chaque ligne

#### Exercice 29 : Rechercher dans Matrice 2D Triée
- **Énoncé** : Chaque ligne triée, premier de ligne > dernier précédente
- **Contrainte** : $O(\log(m \times n))$
- **Astuce** : Traiter comme un grand array plat trié, convertir indices

#### Exercice 30 : Zéro Matrix (Set Row/Col to Zero)
- **Énoncé** : Si `matrix[i][j] = 0`, mettre toute ligne & colonne à 0
- **Contrainte** : Minimiser mémoire supplémentaire
- **Attention** : Pas mettre à 0 en marchant (utiliser marqueurs)

---

## 🟧 Niveau 2 : Structures Linéaires Dynamiques (35 exercices)

### 🔗 Bloc A : Listes Chaînées (Ex 31-40)

#### Exercice 31 : Inverser une Liste Chaînée
- **Énoncé** : Reverse linked list in-place
- **Contrainte** : $O(n)$ temps, $O(1)$ espace
- **Technique** : 3 pointeurs (prev, curr, next)

#### Exercice 32 : Détecter un Cycle
- **Énoncé** : Y a-t-il une boucle infinie ?
- **Contrainte** : $O(n)$ temps, $O(1)$ espace
- **Algo** : Lièvre & Tortue (Floyd)

#### Exercice 33 : Trouver le nœud du milieu
- **Énoncé** : Middle node d'une liste
- **Contrainte** : Un seul parcours
- **Technique** : Lent (n étapes) & rapide (2n étapes)

#### Exercice 34 : Fusionner deux Listes Triées
- **Énoncé** : Merge deux sorted lists en une
- **Contrainte** : $O(n + m)$, réutiliser nœuds
- **Technique** : Nœud fictif (dummy node)

#### Exercice 35 : Vérification des Parenthèses Valides
- **Énoncé** : `({[]})` valide ? Chaîne contenant `()`, `{}`, `[]`
- **Contrainte** : $O(n)$ temps, $O(n)$ espace
- **Technique** : Pile (stack)

#### Exercice 36 : Implémenter une File (Queue) avec deux Piles
- **Énoncé** : FIFO usando seulement deux Stacks
- **Contrainte** : Opération pop/peek amortie $O(1)$
- **Technique** : stack_in (insertion) & stack_out (extraction)

#### Exercice 37 : Évaluation Notation Postfixée (Reverse Polish)
- **Énoncé** : Calculer `["2","1","+","3","*"]` → 9
- **Contrainte** : $O(n)$
- **Technique** : Pile pour nombres, pop et appliquer opérateur

#### Exercice 38 : Recherche dans Tableau Rotaté
- **Énoncé** : Array trié puis rotaté, trouver target
- **Contrainte** : $O(\log n)$
- **Technique** : Recherche binaire adaptée (une moitié toujours triée)

#### Exercice 39 : Première et dernière position (First & Last Position)
- **Énoncé** : Trouver indices [début, fin] d'une valeur dans array trié
- **Exemple** : `[5,7,7,8,8,10]`, target=8 → `[3,4]`
- **Contrainte** : $O(\log n)$
- **Indice** : Deux recherches binaires (pour borne gauche & droite)

#### Exercice 40 : Élément unique dans doublons
- **Énoncé** : Array trié où chaque elem apparaît 2x sauf 1
- **Contrainte** : $O(\log n)$, $O(1)$ espace
- **Technique** : Recherche binaire sur pattern de paires

---

### 📚 Bloc B : Listes Chaînées Avancées & Piles/Files (Ex 41-65)

#### Exercice 41 : Supprimer le N-ième nœud depuis la fin
- **Énoncé** : Remove $n$-th node from end (liste chaînée)
- **Contrainte** : Un seul parcours
- **Technique** : Deux pointeurs avec décalage de $n$ étapes

#### Exercice 42 : Listes Doublement Chaînées (Insert & Delete)
- **Énoncé** : Implémenter doubly linked list
- **Gestion** : 4 pointeurs à mettre à jour (prev/next de 2 nœuds)

#### Exercice 43 : Détecte & trouve point d'entrée de cycle
- **Énoncé** : Retourner le nœud exact où cycle commence
- **Contrainte** : $O(n)$ temps, $O(1)$ espace
- **Algo** : Floyd trouvé rencontre → replace lièvre à start → avancent ensemble

#### Exercice 44 : Palindrome d'une Liste Chaînée
- **Énoncé** : Is linked list palindrome ?
- **Contrainte** : $O(n)$ temps, $O(1)$ espace
- **Technique** : Trouver milieu → inverser 2e moitié → comparer

#### Exercice 45 : Pile avec fonction Min en O(1)
- **Énoncé** : Stack avec `push`, `pop`, `top`, **`getMin()`** en $O(1)$
- **Technique** : Stack auxiliaire pour tracking des minimums

#### Exercice 46 : Simplifier Chemin Absolu (Simplify Path)
- **Énoncé** : `/home//foo/../bar/` → `/home/bar`
- **Cas** : `.` (current), `..` (parent), `//` (multiple slashes)
- **Technique** : Pile + parsing par `/`

#### Exercice 47 : Implémenter Pile avec Files
- **Énoncé** : LIFO usando seulement Queues
- **Technique** : Queue unique avec re-insertion lors push

#### Exercice 48 : Next Greater Element
- **Énoncé** : Pour chaque elem, trouver le plus grand à sa droite
- **Exemple** : `[2,1,2,4,3]` → `[4,2,4,-1,-1]`
- **Contrainte** : $O(n)$
- **Technique** : Pile monotone décroissante

#### Exercice 49 : File Circulaire (Circular Queue)
- **Énoncé** : File à taille fixe avec wraparound
- **Contrainte** : Toutes opérations $O(1)$
- **Technique** : Tableau + `modulo %` pour indices

#### Exercice 50 : Premier caractère unique d'un flux
- **Énoncé** : First non-repeating character
- **Contrainte** : Un seul passage
- **Technique** : File + frequency map

#### Exercice 51 : Tri Fusion d'une Liste Chaînée
- **Énoncé** : Merge sort sur linked list
- **Contrainte** : $O(n \log n)$ temps, $O(\log n)$ espace
- **Technique** : Diviser par milieu (deux pointeurs lent/rapide)

#### Exercice 52 : Partition d'une Liste autour d'une valeur
- **Énoncé** : Tous les < x avant, ≥ x après (ordre relatif conservé)
- **Contrainte** : $O(n)$ temps, $O(1)$ espace
- **Technique** : Deux listes fictives (before_head & after_head)

#### Exercice 53 : Retirer doublons d'une liste non triée
- **Énoncé** : Chaque elem unique
- **Contrainte** : $O(n)$ avec set, ou $O(n^2)$ sans mémoire extra
- **Technique** : Hash set ou double boucle

#### Exercice 54 : Additionner deux nombres (Listes Chaînées)
- **Énoncé** : `(2→4→3)` + `(5→6→4)` = `7→0→8` (ordre inverse)
- **Contrainte** : $O(\max(n,m))$
- **Technique** : Parcours simultané avec gestion retenue

#### Exercice 55 : Plus grand rectangle dans histogramme
- **Énoncé** : Max area rectangle dans histogramme
- **Contrainte** : $O(n)$
- **Technique** : Pile monotone croissante

#### Exercice 56 : Températures journalières (Daily Temperatures)
- **Énoncé** : Jours avant température plus chaude
- **Exemple** : `[73,74,75,71,69,72]` → `[1,1,0,2,1,0]`
- **Contrainte** : $O(n)$
- **Technique** : Pile pour indices

#### Exercice 57 : Valider Séquences de Pile
- **Énoncé** : Peut-on obtenir `popped` via push/pop de `pushed` ?
- **Contrainte** : $O(n)$
- **Technique** : Simuler la pile réellement

#### Exercice 58 : Supprimer les étoiles d'une chaîne
- **Énoncé** : `a*b*c` → `c` (chaque `*` supprime char à gauche)
- **Contrainte** : $O(n)$
- **Technique** : Pile

#### Exercice 59 : Voitures identiques (Car Fleet)
- **Énoncé** : Nombre de "convois" formés par voitures
- **Contrainte** : $O(n \log n)$ (tri initial)
- **Technique** : Trier par position, calculer temps ETA

#### Exercice 60 : Compteur d'appels récents (Recent Counter)
- **Énoncé** : `ping(t)` retourne nb pings dernières 3000ms
- **Contrainte** : Chaque appel $O(1)$ amorti
- **Technique** : File avec filtering

#### Exercice 61 : Deque (Double-Ended Queue)
- **Énoncé** : Insérer/supprimer des deux côtés en $O(1)$
- **Technique** : Tableau circulaire avec deux pointers

#### Exercice 62 : Intersection de deux listes chaînées
- **Énoncé** : Nœud exact où deux listes se rejoignent
- **Contrainte** : $O(n+m)$ temps, $O(1)$ espace
- **Technique** : Redirigez pointeurs au bout

#### Exercice 63 : Intercaler une Liste (Reorder List)
- **Énoncé** : $L_0 → L_n → L_1 → L_{n-1}$ ...
- **Technique** : Couper milieu → inverser 2e moitié → intercaler

#### Exercice 64 : Supprimer nœuds de valeur donnée
- **Énoncé** : Delete nodes avec valeur `val`
- **Gestion** : Cas où head doit être supprimée
- **Technique** : Nœud fictif

#### Exercice 65 : Retirer doublons (Liste Triée II)
- **Énoncé** : Garder au max une occurrence de chaque valeur
- **Exemple** : `[1,1,1,2,3,3]` → `[1,2,3]`

---

## 🟨 Niveau 3 : Structures Non-Linéaires (55 exercices)

### 🗺️ Bloc A : Tables de Hachage (Ex 66-80)

#### Exercice 66 : Two Sum (Version HashMap)
- **Énoncé** : Trouver indices de deux nombres = target
- **Contrainte** : $O(n)$ temps, $O(n)$ espace
- **Technique** : Hash map pour tracking

#### Exercice 67 : Contient un doublon ?
- **Énoncé** : Does array contain duplicates ?
- **Contrainte** : $O(n)$ temps
- **Technique** : Set ou hash map

#### Exercice 68 : Intersection de deux tableaux
- **Énoncé** : Common elements (résultat unique)
- **Technique** : Hash set de l'un, check l'autre

#### Exercice 69 : Comptage de fréquences
- **Énoncé** : `Word` apparaît combien de fois ?
- **Technique** : Map avec incrémentation

#### Exercice 70 : Anagramme ?
- **Énoncé** : Two strings are anagrams ?
- **Technique** : Frequency maps identiques

#### Exercice 71 : Groupe d'anagrammes
- **Énoncé** : Group words by anagrams
- **Exemple** : `["eat","tea","ate","bat"]` → `[["eat","tea","ate"],["bat"]]`
- **Technique** : Sorted string as key

#### Exercice 72 : Validité de Sudoku
- **Énoncé** : Is partially filled board valid ?
- **Technique** : 3 hash sets (rows, cols, 3x3 boxes)

#### Exercice 73 : Pattern d'une chaîne
- **Énoncé** : `"baab"` suit pattern `"xyxx"` ?
- **Technique** : Bijection de mapping

#### Exercice 74 : Rangée de mot dans texte
- **Énoncé** : Concatenated words appearance
- **Technique** : Sliding window + hash

#### Exercice 75 : Sous-tableau avec somme K
- **Énoncé** : Subarray sum equals K
- **Technique** : Prefix sum + hash map

#### Exercice 76 : Sous-array somme maximale
- **Énoncé** : Max sum subarray
- **Technique** : Prefix sum optimization

#### Exercice 77 : Plus longue sous-chaîne sans répétition
- **Énoncé** : Longest substring without repeating chars
- **Exemple** : `"abcabcbb"` → `"abc"` (length 3)
- **Contrainte** : $O(n)$
- **Technique** : Sliding window + hash map

#### Exercice 78 : Toutes les permutations uniques
- **Énoncé** : Unique permutations of a string
- **Technique** : Backtracking + set

#### Exercice 79 : Chemin existant dans labyrinthe
- **Énoncé** : Path exists from start to end ?
- **Technique** : Hash set pour tracking visités

#### Exercice 80 : Nombre d'îles
- **Énoncé** : Count distinct islands in 2D grid
- **Technique** : DFS/BFS + set de visités

---

### 🌳 Bloc B : Arbres Binaires (Ex 81-105)

#### Exercice 81 : Inorder Traversal (DFS)
- **Énoncé** : Parcourir arbre en ordre: gauche → nœud → droite
- **Technique** : Récursion ou Stack + itération

#### Exercice 82 : Preorder & Postorder Traversal
- **Énoncé** : Preorder: nœud → gauche → droite
- **Énoncé** : Postorder: gauche → droite → nœud

#### Exercice 83 : Level Order Traversal (BFS)
- **Énoncé** : Parcourir par niveaux
- **Technique** : Queue

#### Exercice 84 : Inverser un Arbre Binaire
- **Énoncé** : Mirror binary tree
- **Technique** : Swap left/right récursivement

#### Exercice 85 : Hauteur d'un Arbre
- **Énoncé** : Max depth / height
- **Formula** : 1 + max(height(left), height(right))

#### Exercice 86 : Équilibré ?
- **Énoncé** : Is tree balanced (diff hauteur ≤ 1) ?
- **Technique** : Récursion avec vérification balance

#### Exercice 87 : Valider Arbre de Recherche Binaire (BST)
- **Énoncé** : Is valid BST ?
- **Technique** : Inorder devrait être croissant
- **Alternative** : Vérifier ranges min/max

#### Exercice 88 : Chemin racine → feuille avec somme donnée
- **Énoncé** : Sum of path equals target
- **Technique** : DFS avec accumulation

#### Exercice 89 : Ancêtre commun le plus bas (LCA)
- **Énoncé** : Lowest common ancestor de deux nœuds
- **Technique** : Post-order traversal

#### Exercice 90 : Sérialiser & Désérialiser Arbre
- **Énoncé** : Convert tree ↔ string representation
- **Technique** : Pre-order + null markers

#### Exercice 91 : Chemin de somme maximale (Kadane sur arbre)
- **Énoncé** : Max path sum (peut passer par n'importe quel nœud)
- **Technique** : DFS retournant (maxEndingHere, maxSoFar)

#### Exercice 92 : Construire arbre à partir de Preorder & Inorder
- **Énoncé** : Reconstruct binary tree
- **Technique** : Preorder donne racine, inorder donne split

#### Exercice 93 : Construire à partir de Postorder & Inorder
- **Énoncé** : Similar mais postorder

#### Exercice 94 : Arbre parfait complet
- **Énoncé** : Is complete binary tree ?
- **Technique** : Count nodes et vérifier structure

#### Exercice 95 : Diamètre d'un Arbre
- **Énoncé** : Longest path entre deux nœuds
- **Technique** : DFS retournant (diamètre, hauteur)

#### Exercice 96 : Droit/Gauche des feuilles uniquement
- **Énoncé** : Return leaves in bottom-up order
- **Technique** : DFS post-order

#### Exercice 97 : Distance entre deux nœuds
- **Énoncé** : Shortest distance (en termes d'edges)
- **Technique** : LCA + distances

#### Exercice 98 : Zig-Zag Level Order
- **Énoncé** : Level-order alternant direction
- **Exemple** : Niveau 1 (→), niveau 2 (←), niveau 3 (→)
- **Technique** : Queue + flag pour direction

#### Exercice 99 : Vues d'un Arbre (Top, Bottom, Left, Right)
- **Énoncé** : Nœuds visibles de différentes directions
- **Technique** : DFS avec tracking colonne & niveau

#### Exercice 100 : Arbre Binaire de Recherche Équilibré (AVL)
- **Énoncé** : Implémenter ou valider AVL
- **Concepts** : Rotations, balance factor

#### Exercice 101 : Nœud successeur dans BST (In-order)
- **Énoncé** : Next node in in-order traversal
- **Technique** : Casquette gauche du child droit, ou remonter

#### Exercice 102 : Mot dans une arborescence (Trie - voir section Tries)
- **Redirection** : Voir section Tries ci-dessous

#### Exercice 103 : Arbre Binaire - Parcours Spirale
- **Énoncé** : Spiral/Diagonal traversal
- **Technique** : Queue + niveau + direction

#### Exercice 104 : Arbre Binaire Cloner
- **Énoncé** : Deep copy of tree
- **Technique** : DFS simple

#### Exercice 105 : Afficher tous les chemins
- **Énoncé** : All root-to-leaf paths

---

### 📦 Bloc C : Heaps & Files de Priorité (Ex 106-120)

#### Exercice 106 : Implémenter un Min-Heap
- **Énoncé** : Priority queue (min)
- **Opérations** : insert, deleteMin, heapify
- **Technique** : Array + indices calculés

#### Exercice 107 : K Plus Grands Éléments
- **Énoncé** : Top K elements (frequency-based)
- **Technique** : Min-heap de taille K

#### Exercice 108 : Médiane de flux de nombres
- **Énoncé** : Find median as stream adds numbers
- **Technique** : Max-heap (petits) + min-heap (grands)

#### Exercice 109 : K Éléments les plus proches
- **Énoncé** : Closest K points to origin
- **Technique** : Max-heap par distance

#### Exercice 110 : Fusionner K listes triées
- **Énoncé** : Merge K sorted lists (output une seule liste triée)
- **Technique** : Min-heap de heads

#### Exercice 111 : Trouver K-ième plus grand
- **Énoncé** : K-th largest element
- **Technique** : Min-heap taille K

#### Exercice 112 : Connecter cordes (Huffman-like)
- **Énoncé** : Connect ropes with minimum cost
- **Technique** : Min-heap

#### Exercice 113 : Réorganiser chaîne
- **Énoncé** : Reorganize string (no adjacent chars same)
- **Technique** : Max-heap par frequency

#### Exercice 114 : Temps requis pour toutes les tâches
- **Énoncé** : Least time to complete all tasks
- **Technique** : Max-heap + greedy

#### Exercice 115 : Skyline problem
- **Énoncé** : Outline of buildings (hard)
- **Technique** : Heap + sweep line

#### Exercice 116 : Trouver K pairs avec plus petites sommes
- **Énoncé** : K pairs with smallest sums
- **Technique** : Min-heap

#### Exercice 117 : Valider Max-Heap
- **Énoncé** : Is array a valid max heap ?
- **Technique** : Vérifier propriété parent >= enfants

#### Exercice 118 : Tri par Heap (HeapSort)
- **Énoncé** : Sort array using heap
- **Contrainte** : $O(n \log n)$
- **Technique** : Build heap + extract all

#### Exercice 119 : Nœud suivant dans binary tree complet
- **Énoncé** : Find next node (in-order successor)

#### Exercice 120 : Trouver le mode dans BST
- **Énoncé** : Most frequent values in BST
- **Technique** : In-order traversal + map

---

## 🟩 Niveau 4 : Algorithmes Avancés (45 exercices)

### 🔴 Bloc A : Graphes (Ex 121-145)

#### Exercice 121 : Représentation de Graphe
- **Énoncé** : Implémenter adjacency list ou matrix
- **Technique** : Map/Array de vecteurs ou 2D array

#### Exercice 122 : Parcours en Profondeur (DFS)
- **Énoncé** : Traverse graph DFS
- **Technique** : Récursion ou Stack

#### Exercice 123 : Parcours en Largeur (BFS)
- **Énoncé** : Traverse graph BFS
- **Technique** : Queue

#### Exercice 124 : Détection de Cycle (Graphe Non-Orienté)
- **Énoncé** : Is there a cycle ?
- **Technique** : DFS avec parent tracking

#### Exercice 125 : Détection de Cycle (Graphe Orienté)
- **Énoncé** : Cycle detection in directed graph
- **Technique** : DFS avec states (white/gray/black)

#### Exercice 126 : Composantes Fortement Connexes (SCC)
- **Énoncé** : Find SCCs
- **Algo** : Kosaraju ou Tarjan

#### Exercice 127 : Nombre d'îles (Revisit avec graphe)
- **Énoncé** : Count distinct islands
- **Technique** : DFS/BFS sur grille

#### Exercice 128 : Plus court chemin (Non-pondéré)
- **Énoncé** : Shortest path from A to B
- **Technique** : BFS

#### Exercice 129 : Plus court chemin (Pondéré Positif - Dijkstra)
- **Énoncé** : Shortest path with weights
- **Algo** : Dijkstra
- **Technique** : Min-heap

#### Exercice 130 : Plus court chemin (Poids négatifs - Bellman-Ford)
- **Énoncé** : Shortest path (peut avoir poids négatifs)
- **Algo** : Bellman-Ford
- **Détection** : Cycles négatifs

#### Exercice 131 : Floyd-Warshall (All-Pairs Shortest)
- **Énoncé** : Distance entre tous les paires
- **Algo** : Floyd-Warshall
- **Contrainte** : $O(n^3)$

#### Exercice 132 : Topological Sorting
- **Énoncé** : Linear ordering des vertices (DAG)
- **Technique** : DFS post-order ou Kahn's algorithm

#### Exercice 133 : Tri topologique (Kahn's Algorithm)
- **Énoncé** : Same as ex132 avec in-degree

#### Exercice 134 : Cours et Prérequis (Détection Cycle)
- **Énoncé** : Can finish all courses ? (Cycle detection)
- **Technique** : Topological sort validité

#### Exercice 135 : Ordre Prérequis de Cours
- **Énoncé** : Return valid course order
- **Technique** : Topological sort + output

#### Exercice 136 : Pont dans un Graphe
- **Énoncé** : Find critical edges (bridges)
- **Algo** : Tarjan's bridge finding
- **Indice** : DFS avec low-link values

#### Exercice 137 : Point d'articulation
- **Énoncé** : Critical vertices (cut vertices)
- **Technique** : Similar aux bridges

#### Exercice 138 : Graphe bipartite ?
- **Énoncé** : Can color with 2 colors ?
- **Technique** : BFS/DFS avec coloring

#### Exercice 139 : Arbre couvrant minimal (MST - Kruskal)
- **Énoncé** : Minimum spanning tree
- **Algo** : Kruskal (trier edges + union-find)

#### Exercice 140 : Arbre couvrant minimal (MST - Prim)
- **Énoncé** : MST with Prim's algorithm
- **Algo** : Prim
- **Technique** : Min-heap

#### Exercice 141 : Chemin Eulérien
- **Énoncé** : Path visiting every edge once
- **Algo** : Hiérholzer's algorithm

#### Exercice 142 : Chemin Hamiltonien
- **Énoncé** : Path visiting every vertex once (NP-hard)
- **Technique** : Backtracking ou dynamic programming

#### Exercice 143 : Voyageur de commerce (TSP)
- **Énoncé** : Shortest cycle visiting all cities
- **Technique** : DP bitmask (pour petit n)

#### Exercice 144 : Flux maximal (Max Flow)
- **Énoncé** : Maximum flow from source to sink
- **Algo** : Ford-Fulkerson ou Dinic's

#### Exercice 145 : Couplage Maximal Bipartite
- **Énoncé** : Maximum matching in bipartite graph

---

## 🟦 Niveau 5 : Expert & Optimisations (35 exercices)

### 🎯 Bloc A : Programmation Dynamique (Ex 146-165)

#### Exercice 146 : Fibonacci Optimisé (Mémoïsation)
- **Énoncé** : Fibonacci avec DP
- **De** : $O(2^n)$ → $O(n)$
- **Technique** : Memoization (top-down)

#### Exercice 147 : Fibonacci Optimisé (Tabulation)
- **Énoncé** : Same avec bottom-up (tabulation)
- **Technique** : Array dp[]

#### Exercice 148 : Fibonacci Space Optimized
- **Énoncé** : Fibonacci en $O(1)$ espace
- **Technique** : Garder seulement 2 derniers values

#### Exercice 149 : Problème du Sac à Dos (0/1 Knapsack)
- **Énoncé** : Max value items fitting dans capacity
- **Contrainte** : $O(n \times W)$ temps, $O(n \times W)$ espace
- **Technique** : 2D DP table

#### Exercice 150 : Knapsack Space Optimized
- **Énoncé** : Knapsack en $O(W)$ espace
- **Technique** : Reverse iteration

#### Exercice 151 : Unbounded Knapsack
- **Énoncé** : Items illimités (chaque peut être pris plusieurs fois)
- **Technique** : Forward iteration au lieu reverse

#### Exercice 152 : Plus longue sous-séquence croissante (LIS)
- **Énoncé** : Longest increasing subsequence
- **Contrainte** : $O(n^2)$ classique, $O(n \log n)$ optimisé
- **Technique** : Binary search sur DP array

#### Exercice 153 : Plus longue sous-séquence commune (LCS)
- **Énoncé** : LCS de deux strings
- **Technique** : 2D DP

#### Exercice 154 : Édition Distance (Levenshtein)
- **Énoncé** : Min operations to convert str1 → str2
- **Opérations** : insert, delete, replace
- **Technique** : 2D DP

#### Exercice 155 : Partition égale de sous-ensemble
- **Énoncé** : Can split array en deux subsets de somme égale ?
- **Technique** : Subset sum DP

#### Exercice 156 : Nombre de sous-ensembles avec somme donnée
- **Énoncé** : Count subsets avec sum = target
- **Technique** : DP 1D

#### Exercice 157 : Pièces Minimum (Coin Change)
- **Énoncé** : Min coins to make amount
- **Technique** : DP 1D

#### Exercice 158 : Nombre de façons (Coin Change II)
- **Énoncé** : Number of ways to make amount
- **Technique** : DP 1D (order different)

#### Exercice 159 : Escaliers (Climbing Stairs)
- **Énoncé** : Ways to climb $n$ stairs (1 ou 2 steps)
- **Formula** : $f(n) = f(n-1) + f(n-2)$ (similaire Fibonacci)

#### Exercice 160 : Maison Cambioleur (House Robber)
- **Énoncé** : Max sum non-adjacent elements
- **Technique** : DP 1D (two pointers mental model)

#### Exercice 161 : Maison Cambioleur II (Circulaire)
- **Énoncé** : Houses arranged in circle
- **Technique** : Two cases (include/exclude first)

#### Exercice 162 : Saut de Jeu
- **Énoncé** : Can reach end of array (jump up to max value)
- **Technique** : DP greedy optimization

#### Exercice 163 : Plus grand carré dans matrice
- **Énoncé** : Largest square submatrix of 1s
- **Technique** : 2D DP

#### Exercice 164 : Unique Paths dans grille
- **Énoncé** : Nombre de chemins distinct (right ou down)
- **Technique** : 2D DP ou combinatoire

#### Exercice 165 : Unique Paths II (avec obstacles)
- **Énoncé** : Same mais avec obstacles

---

### 🌳 Bloc B : Backtracking (Ex 166-175)

#### Exercice 166 : Générer Combinaisons
- **Énoncé** : All combinations of $k$ from $n$
- **Technique** : Backtracking avec index

#### Exercice 167 : Générer Permutations
- **Énoncé** : All permutations of string/array
- **Technique** : Backtracking avec used array

#### Exercice 168 : Générateur de Sous-ensembles (Power Set)
- **Énoncé** : All subsets
- **Technique** : Backtracking ou bit manipulation

#### Exercice 169 : Problème des N-Reines
- **Énoncé** : Place $n$ queens on $n \times n$ board
- **Technique** : Backtracking avec conflict checking

#### Exercice 170 : Sudoku Solver
- **Énoncé** : Solve sudoku puzzle
- **Technique** : Backtracking avec validation

#### Exercice 171 : Mots dans un Carré de Lettres (Word Search)
- **Énoncé** : Trouver mot dans 2D grid (DFS + backtracking)

#### Exercice 172 : Tous les chemins (Graph ou Tree)
- **Énoncé** : All paths from source to destination

#### Exercice 173 : Partition d'une Chaîne en Palindromes
- **Énoncé** : All ways to partition string into palindromes
- **Technique** : Backtracking + memoized palindrome check

#### Exercice 174 : Combinaisons avec Somme Donnée
- **Énoncé** : Combinations that sum to target

#### Exercice 175 : Exprès Arithmétiques Valides
- **Énoncé** : Add operators dans string de chiffres pour = target

---

### 🔤 Bloc C : Tries & Autres Structures (Ex 176-200)

#### Exercice 176 : Implémenter un Trie
- **Énoncé** : Trie data structure (prefix tree)
- **Opérations** : insert, search, startsWith

#### Exercice 177 : Dictionnaire avec Autocomplete
- **Énoncé** : Words with given prefix
- **Technique** : Trie + DFS

#### Exercice 178 : Remplacer des mots dans Texte
- **Énoncé** : Replace words using Trie

#### Exercice 179 : Motifs Possibles (Word Pattern)
- **Énoncé** : Match word pattern dans texte avec Trie

#### Exercice 180 : Recherche Booléenne (Wildcard)
- **Énoncé** : Pattern matching avec `?` et `*`
- **Technique** : DP ou Trie

#### Exercice 181 : Regex Matching
- **Énoncé** : Pattern matching avec `.` et `*`
- **Technique** : DP 2D

#### Exercice 182 : Transformer en Mots Valides
- **Énoncé** : Word break (can split into dictionary words)
- **Technique** : DP + Trie

#### Exercice 183 : Tous les word breaks
- **Énoncé** : All ways to word break
- **Technique** : Backtracking + DP

#### Exercice 184 : Mot le plus Fréquent
- **Énoncé** : Top K frequent words
- **Technique** : Heap + map

#### Exercice 185 : Chemin Racine → Feuille Nécessaire (Générique)
- **Redirection** : Variation d'exercices antérieurs

#### Exercice 186 : Chaîne Codée Décodée
- **Énoncé** : Decode string (nested brackets)
- **Technique** : Stack ou récursion

#### Exercice 187 : Nombre de Chemins Uniques
- **Énoncé** : Unique paths variants (obstacles, jump, etc.)

#### Exercice 188 : Best Time to Buy/Sell (K transactions)
- **Énoncé** : Max profit avec jusqu'à K transactions
- **Technique** : DP 3D → optimisé 2D

#### Exercice 189 : Trouver tous les doublons
- **Énoncé** : Missing and duplicate numbers
- **Technique** : Math ou in-place marking

#### Exercice 190 : Karaté Circulaire
- **Énoncé** : Steal houses en arranement circulaire (House Robber III)

#### Exercice 191 : Plus grand histogramme Rectangle
- **Redirection** : Voir ex55 (Histogramme)

#### Exercice 192 : Matrice Carrée Riche
- **Énoncé** : Maximum rectangle en 2D matrix of 1s
- **Technique** : Histogramme approach

#### Exercice 193 : Intervalle Union
- **Énoncé** : Merge overlapping intervals
- **Technique** : Sort + merge

#### Exercice 194 : Tâches Planification
- **Énoncé** : Task scheduling (min time, cooldown)
- **Technique** : Greedy ou simulation

#### Exercice 195 : Calendrier : Meeting Rooms
- **Énoncé** : Min meeting rooms needed
- **Technique** : Sweep line + sort

#### Exercice 196 : Reconstruct Itinerary
- **Énoncé** : Eulerian path dans directed graph
- **Technique** : DFS backtracking

#### Exercice 197 : Trappes d'Eau (Water Trapping)
- **Énoncé** : Max water trapped entre elevations
- **Technique** : Two pointers ou DP

#### Exercice 198 : Rotting Oranges
- **Énoncé** : Time for all oranges to rot (multi-source BFS)

#### Exercice 199 : Première Unique Character (Revisit avec Trie)
- **Redirection** : Voir ex50/exercice 50

#### Exercice 200 : Grand Projet Synthèse
- **Énoncé** : Combinez minimum 3 concepts avancés (DP + Graphe + Backtracking ou autre)
- **Exemple** : Word ladder, solving mazes, game strategies

---

## 💡 Conseils de Progression

### **Ratio 60/30/10**

À chaque niveau, distribuez votre temps ainsi :

| Difficulty | % | But |
|-----------|---|-----|
| **Easy** | 60% | Verrouiller syntaxe & compréhension |
| **Medium** | 30% | Muscler logique de résolution |
| **Hard** | 10% | Pousser les limites |

### **Ne Codez Pas Seul(e)**

1. **Lisez** l'énoncé 2x avant de coder
2. **Dessinez** votre approche sur papier
3. **Codez** en silence, pas de "brute force" d'emblée
4. **Validez** avec exemples edge cases
5. **Refactorisez** pour optimiser

### **Erreurs Communes à Éviter**

❌ Sauter des exercices "faciles"  
❌ Mémoriser au lieu de comprendre  
❌ Ignorer la complexité spatiale  
❌ Coder sans plan d'attaque  
❌ Ignorer les edge cases

---

## 🎓 Objectif Final & Ressources

À l'issue de ces **200 exercices**, vous saurez :

✅ Écrire du code efficace & sans fuites mémoire  
✅ Analyser complexité temps/espace (Big O notation)  
✅ Implémenter structures classiques from scratch  
✅ Résoudre problèmes "Hard" en entretien technique  
✅ Optimiser itérativement code existant  
✅ Déboguer systématiquement  

---

## 📚 Ressources Officielles & Références

### Sites de Pratique
- **LeetCode** : leetcode.com (500+ problèmes DSA)
- **HackerRank** : hackerrank.com (tutoriels excellents)
- **GeeksforGeeks** : geeksforgeeks.org (explications détaillées)
- **Visualgo** : visualgo.net (animations algorithms)
- **Big-O Cheat Sheet** : bigocheatsheet.com

### Livres Recommandés
- **"Introduction to Algorithms"** (CLRS) - Bible DSA
- **"Cracking the Coding Interview"** (McDowell) - Entretiens
- **"Algorithm Design Manual"** (Skiena) - Pratique
- **"Elements of Programming Interviews"** - Problèmes réels

### Outils Debug
- **Python** : `cProfile` (timing), `memory_profiler` (RAM)
- **C++** : `valgrind`, `gprof`, Address Sanitizer
- **Tous** : IDE debugger intégré

---

## 🚀 Timeline Réaliste par Niveau

| Niveau | Exercices | Semaines | Effort/Semaine |
|--------|-----------|----------|-----------------|
| **1** | 30 | 1.5-2 | Light (fondations faciles) |
| **2** | 35 | 2-2.5 | Moderate (structures linéaires) |
| **3** | 55 | 3-4 | **CRITICAL** (arbres + graphs = durci) |
| **4** | 45 | 2.5-3 | Heavy (algorithmes avancés) |
| **5** | 35 | 2.5-3 | Very Heavy (DP + optimization) |
| **Total** | 200 | 12-16 | ~2-3h/jour |

---

## 💡 Conseils Avancés pour Réussite

### **Strategy Complète**
1. **Lisez** l'énoncé 2 fois avant de coder
2. **Sketch** solution sur papier (ne codez pas immédiatement)
3. **Implantez** brute force d'abord
4. **Testez** tous les cas limites systématiquement
5. **Optimisez** itérativement (ne rush pas)
6. **Comparez** votre solution avec editorials (après résolution)
7. **Refactor** pour lisibilité avant validation

### **Red Flags = Relire Code**
- ❌ Solution trop longue (>50 lignes pour problème simple)
- ❌ Pas de cas limite testés
- ❌ Complexité ne correspond pas à contrainte
- ❌ Code dupliqué
- ❌ Variable/fonction noms peu clairs

### **Quand Vous Bloquez**
1. Relire énoncé soigneusement (60% erreurs viennent d'ici)
2. Tester sur petit exemple à main (10 min max)
3. Relire hints donnés
4. Regarder Editorial BRIÈVEMENT (pas copier)
5. Impléanter du scratch basé sur hints

### **Eviter These Pièges**
- ⚠️ Oublier cas limites (empty, single, duplicates, negatives)
- ⚠️ Off-by-one errors dans boucles
- ⚠️ Integer overflow (utiliser long long si nécessaire)
- ⚠️ Modifier input sans permission
- ⚠️ Créer copies inutiles (coûteux en mémoire)

---

## 🏆 Progression Tracker

```
Après 30 exercices → Confident avec arrays & strings
Après 65 exercices → Capable listes + stacks/queues
Après 120 exercices → Maître hash maps & arbres
Après 165 exercices → Comfortable graphes & tris
Après 200 exercices → EXPERT prêt entretiens FAANG ✨
```

---

## 🎯 Prochaines Étapes

**Après Completion** :
1. Refaire 10 problèmes "Hard" sans hints (validation)
2. Coder optimisé en C++ pour passer tests speed
3. Expliquer votre solution à quelqu'un d'autre
4. Participer compétitions (Codeforces, Atcoder)
5. Apprendre sujets avancés (DP optimization, Segment Trees, etc.)

---

## 🎓 Attestation de Complétude

```
📜 CERTIFICAT DE MAÎTRISE DSA
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✓ 200 exercices complétés
✓ Tous cas limites validés
✓ Complexité optimale atteinte
✓ Code readable & maintainable
✓ Prêt pour Tech Interview

Vous êtes maintenant un ALGORITHMER ! 🚀
```

**Bon courage, vous avez ceci ! 💪**
