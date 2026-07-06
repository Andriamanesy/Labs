# 🏗️ Programmation Orientée Objet (POO) en C++ - Programme d'Apprentissage

## Vue d'ensemble

Programme complet de **50 exercices** en C++ focalisé sur la **conception orientée objet** et les **patterns de conception**.

- **Langage** : C++11 (Module 1-3), C++17 (Module 4)
- **Format** : Classes, Makefiles, Google Test, valgrind validation
- **Progression** : Du débutant à architecte logiciel
- **Durée Estimée** : 8-12 semaines (4-6 ex/semaine, 3-4h par exercice)
- **Prérequis** : Pointeurs C++, références, gestion mémoire basique

---

## ⚙️ C++ Setup Obligatoire

### Compiler Standards par Module
```makefile
# Module 1-3 : C++11
CXX = g++ -std=c++11 -Wall -Wextra -Werror -Wno-unused-parameter

# Module 4 : C++17 (Modern C++)
CXX = g++ -std=c++17 -Wall -Wextra -Werror -Wconversion \
      -Wcast-qual -Wnon-virtual-dtor -Wreorder \
      -Wsign-conversion -Wdouble-promotion

# ALWAYS inclure :
-fno-common -fstack-protector-strong -D_FORTIFY_SOURCE=2
```

### Testing Framework Obligatoire (Module 2+)
```bash
# Installer Google Test
sudo apt-get install libgtest-dev
# Compiler : g++ ... -lgtest -lgtest_main -pthread test.cpp

# Template test
#include <gtest/gtest.h>
TEST(ClassName, MethodName) {
    ClassName obj;
    EXPECT_EQ(obj.method(), expected_value);
}
```

### Memory Debugging Obligatoire
```bash
# Valgrind (memory leaks) - 0 errors accepté
valgrind --leak-check=full --show-leak-kinds=all ./exe

# Address Sanitizer (runtime checks) - ajout au Makefile
CXXFLAGS += -fsanitize=address -g

# Compile et run
g++ ... -fsanitize=address test.cpp && ./a.out
```

---

## 🚨 Modern C++ Best Practices par Module

### **Module 1 : Fondations (Essentiels)**
```cpp
// ✅ GOOD : Utiliser std::vector au lieu raw array
std::vector<int> data(10);

// ❌ BAD : Raw arrays
int data[10];  // Taille fixe, pas de bounds checking

// ✅ GOOD : RAII (Resource Acquisition Is Initialization)
class Resource {
    int* ptr;
public:
    Resource() : ptr(new int[1000]) {}  // Acquisition
    ~Resource() { delete[] ptr; }       // Release GARANTI
};

// ✅ GOOD : Const correctness
int getValue() const { return value; }

// ❌ BAD : Mutable when should be const
int getValue() { return value; }
```

### **Module 2 : Concepts (Smart Pointers)**
```cpp
// ✅ GOOD : unique_ptr pour ownership exclusif
std::unique_ptr<Animal> pet(new Dog());  // ou make_unique<Dog>()

// ✅ GOOD : shared_ptr seulement si nécessaire
std::shared_ptr<Logger> logger;

// ❌ BAD : Raw pointers pour ownership
Dog* pet = new Dog();  // Qui delete ?

// ✅ GOOD : Pass references, not pointers
void process(const Data& data);

// ❌ BAD : Pass pointers (nullable when shouldn't)
void process(Data* data);  // Qu'est-ce qui se passe si nullptr ?
```

### **Module 3 : SOLID (Architecture)**
```cpp
// ✅ GOOD : Dependency Injection
class Database {};
class UserService {
    Database& db;  // Injected
public:
    UserService(Database& db) : db(db) {}
};

// ❌ BAD : Tight coupling
class UserService {
    Database db;  // Created internally - hard to test
};

// ✅ GOOD : Interface segregation
class ILogger { virtual void log(const std::string&) = 0; };

// ❌ BAD : Fat interface
class IComponent {
    virtual void save() = 0;
    virtual void load() = 0;
    virtual void render() = 0;  // Not all need this
};
```

### **Module 4 : Patterns (C++17+)**
```cpp
// ✅ GOOD : Structured bindings (C++17)
auto [x, y] = getPoint();  // Clean tuple unpacking

// ✅ GOOD : std::optional (C++17)
std::optional<User> findUser(int id);  // Better than nullptr

// ✅ GOOD : Move semantics
std::vector<std::string> getNames() { ... }  // RVO + move

// ✅ GOOD : Copy elision + move (C++17)
auto vec = std::vector<int>{1,2,3,4,5};  // 0 allocations

// ❌ BAD : Manual new/delete with move
auto vec = std::make_shared<std::vector<int>>();  // Over-complication
```

---

## 🔴 Anti-Patterns à ÉVITER Absolument

### **Destructeur Non-Virtual**
```cpp
// ❌ CATASTROPHE : Memory leak en polymorphisme
class Base { public: ~Base() {} };           // Non-virtual !
class Derived : public Base { 
    int* data = new int[1000];
    ~Derived() { delete[] data; }
};

int main() {
    Base* ptr = new Derived();
    delete ptr;  // Appelle Base::~, pas Derived::~
}  // LEAK : 4000 octets perdus !

// ✅ FIX : Toujours virtual
class Base { public: virtual ~Base() = default; };
```

### **Shared Ptr Cycles**
```cpp
// ❌ LEAK : Cycle = memory leak indétectable
struct Node {
    std::shared_ptr<Node> parent;
    std::shared_ptr<Node> child;
};

auto n1 = std::make_shared<Node>();
auto n2 = std::make_shared<Node>();
n1->child = n2;
n2->parent = n1;  // CYCLE ! Both retained forever

// ✅ FIX : Utiliser weak_ptr pour back-pointers
struct Node {
    std::shared_ptr<Node> child;
    std::weak_ptr<Node> parent;  // Doesn't increment refcount
};
```

### **Raw Pointer Ownership**
```cpp
// ❌ BAD : Qui est responsable de delete ?
class Container {
    std::vector<Item*> items;  // Raw pointers = undefined
public:
    void add(Item* item) { items.push_back(item); }
};

// ✅ GOOD : Smart pointers avec sémantique claire
class Container {
    std::vector<std::unique_ptr<Item>> items;  // Owned by container
};
```

---

## ✅ Checklist Validation par Exercice

```
☐ Compile sans warnings : g++ -Wall -Wextra -Werror
☐ Valgrind clean : valgrind --leak-check=full ./exe (0 errors)
☐ Tests unitaires : 5+ test cases via Google Test
☐ Couverture edge cases (null, empty, limits)
☐ Destructor fonctionne proprement
☐ Copy/move constructors implémentés (if needed)
☐ Const-correctness partout
☐ No raw pointers ownership (utilisez smart pointers)
☐ RAII respecté complètement
☐ Code formaté (clang-format ou manual)
☐ Documenté avec Doxygen style comments
☐ Prêt pour exercice suivant
```

---

## 📊 Répartition des 50 exercices

| Module | Focus | Exercices | Compétences clés |
|--------|-------|-----------|-----------------|
| **1 - Fondations** | Classes, mémoire, opérateurs | 15 | Encapsulation, cycle de vie |
| **2 - Concepts** | Héritage, polymorphisme, interfaces | 15 | Dynamisme, hiérarchies |
| **3 - SOLID** | Refactoring, principes | 10 | Architecture, découplage |
| **4 - Patterns** | Design patterns + projet synthèse | 10 | Réutilisabilité, flexibilité |

---

## 🟥 Module 1 : Les Fondations (15 exercices)

### Maîtriser l'anatomie des classes et la gestion mémoire

#### Exercice 1 : Modélisation basique (Point2D)
- **Objectif** : Comprendre structure d'une classe simple
- **Consigne** : Créer classe `Point2D` (attributs privés x, y)
  - Constructeur par défaut (0,0)
  - Constructeur paramétré
  - Getters/setters
  - Méthode `afficher()`
- **Concepts** : Encapsulation, types privés/publics

#### Exercice 2 : Gardien des données (CompteBancaire)
- **Objectif** : Maîtriser validation & encapsulation
- **Consigne** : Classe `CompteBancaire` (solde, titulaire)
  - Impossible de modifier solde directement
  - `deposer(montant)` & `retirer(montant)`
  - Interdire retrait sans solde suffisant
- **Concepts** : Invariants, assertions métier

#### Exercice 3 : Logique métier interne (Chronometre)
- **Objectif** : Gérer états internes cachés
- **Consigne** : Classe `Chronometre`
  - Attributs privés (heures, minutes, secondes)
  - Méthode `tic()` avance d'une seconde
  - Gestion correcte des dépassements (59s → 0s, incrémente min)
- **Concepts** : États complexes, invariants

#### Exercice 4 : Contraintes métier (Duree)
- **Objectif** : Conversion automatique format interne
- **Consigne** : Classe `Duree` convertissant secondes brutes en h/m/s
  - `Duree(3665)` → stocke 1h 1m 5s
  - Constructeur valide les entrées
- **Concepts** : Validation d'entrée, transformation de données

#### Exercice 5 : Tableaux d'objets (RegistreEtudiants)
- **Objectif** : Manipuler collections d'instances
- **Consigne** : 
  - Classe `Etudiant` (nom, note)
  - Classe `Classe` (max 10 étudiants)
  - Ajouter étudiant, calculer moyenne, trouver meilleur
- **Concepts** : Composition, agrégation

#### Exercice 6 : Allocation dynamique simple (DynamicInteger)
- **Objectif** : Comprendre cycle de vie avec pointeurs
- **Consigne** : Classe avec `int* ptr`
  - Constructeur alloue avec `new int`
  - Destructeur libère avec `delete`
  - Valider l'absence de fuites mémoire
- **Concepts** : Cycle vie, RAII (Resource Acquisition Is Initialization)

#### Exercice 7 : Piège de la copie superficielle (TableauSecurise)
- **Objectif** : Constater les bugs de shallow copy
- **Consigne** : Classe avec `int* donnes` et taille
  - Allouer tableau en constructeur
  - **NE PAS** implémenter copy constructor
  - Créer `B = A` dans main → modifier B → observer corruption de A
- **Concepts** : Shallow copy, partage de pointeurs

#### Exercice 8 : Copie profonde (TableauSecurise V2)
- **Objectif** : Implémenter constructeur par copie
- **Consigne** : Reprendre ex7, ajouter constructeur par copie
  - Allouer nouveau tableau indépendant
  - Copier **valeurs**, pas pointeurs
  - Tester à nouveau : modification B n'impacte plus A
- **Concepts** : Deep copy, indépendance mémoire

#### Exercice 9 : Trinité du C++ (TableauSecurise V3)
- **Objectif** : Implémenter `operator=` complet
- **Consigne** : Reprendre ex8, ajouter `operator=`
  - Vérifier auto-affectation (`this == &autre`)
  - Libérer ancienne mémoire
  - Copier profondément
- **Concepts** : Opérateur d'affectation, "Rule of Three"

#### Exercice 10 : Surcharge d'opérateurs (Vecteur3D)
- **Objectif** : Rendre objets intuitifs
- **Consigne** : Classe `Vecteur3D` (x, y, z)
  - Surcharger `operator+` (addition vectorielle)
  - Surcharger `operator==` (égalité)
  - Surcharger `operator<<` (affichage, fonction amie)
- **Concepts** : Operator overloading, friend functions

#### Exercice 11 : Surcharge avancée (Vecteur3D V2)
- **Objectif** : Opérateurs mathématiques
- **Consigne** : Ajouter à ex10 :
  - `operator*` (produit scalaire → double)
  - `operator*` alternatif (scalaire * vecteur → Vecteur3D)
  - `operator+=` (modification in-place)
- **Concepts** : Multiples signatures, opérateurs composés

#### Exercice 12 : Amitié & accès restreint (Matrice2D & Vecteur2D)
- **Objectif** : Contrôle fin de l'accès
- **Consigne** : 
  - Classes `Vecteur2D` & `Matrice2D` (attributs strictly privés)
  - Déclarer amitié (`friend`)
  - Implémenter fonction `multiplier(Matrice2D, Vecteur2D)` → Vecteur2D
- **Concepts** : `friend`, accès contrôlé, ségrégation logique

#### Exercice 13 : Auto-référence & chaînage (Calculatrice)
- **Objectif** : Fluent interface pattern
- **Consigne** : Classe `Calculatrice` (valeur double)
  - Méthodes `ajouter()`, `soustraire()`, `multiplier()`
  - Chacune retourne `*this` (référence à soi-même)
  - Permettre : `calc.ajouter(5).multiplier(2).soustraire(3).afficher();`
- **Concepts** : `this`, return `*this`, méthode chaînage

#### Exercice 14 : Mini-Projet Inventaire
- **Objectif** : Synthèse encapsulation + collections
- **Consigne** :
  - Classe `Article` (nom, prix, quantité)
  - Classe `Inventaire` (tableau dynamique d'Articles)
  - Ajouter article (ou incrémenter si existe)
  - Retirer / vendre article
  - Calculer valeur totale
- **Concepts** : Composition, gestion dynamique, invariants métier

#### Exercice 15 : Mini-Projet Annuaire Persistant
- **Objectif** : Synthèse POO + I/O fichiers
- **Consigne** :
  - Classe `Contact` (nom, téléphone, email)
  - Classe `Annuaire` (collection)
  - Charger depuis fichier texte au démarrage
  - Ajouter/supprimer contacts
  - Sauvegarder dans fichier à la fermeture (destructeur)
- **Concepts** : Cycle de vie, persistance, RAII pour fichiers

---

## 🟧 Module 2 : Les Concepts Fondamentaux (15 exercices)

### Faire interagir les classes via héritage & polymorphisme

#### Exercice 16 : Héritage simple (Humain & Etudiant)
- **Objectif** : Syntaxe & transmission du constructeur
- **Consigne** :
  - Classe `Humain` (attributs protégés nom, age)
  - Classe `Etudiant : public Humain` (attribut privé login)
  - Constructeur d'Etudiant appelle parent via initializer list
  - Méthode `sePresenter()` dans les deux
- **Concepts** : Héritage public, `protected`, initializer list

#### Exercice 17 : Composition vs Héritage (Ordinateur)
- **Objectif** : Distinguer "est un" de "a un"
- **Consigne** :
  - Classe `Processeur` (modèle, fréquence)
  - Classe `RAM` (capacité)
  - Classe `Ordinateur` **contient** Processeur & RAM (composition)
  - Méthode affichant configuration complète
- **Concepts** : Composition, agrégation, délégation

#### Exercice 18 : Masquage & appel parent (Vehicule)
- **Objectif** : Redéfinition & chaînage de méthode
- **Consigne** :
  - Classe `Vehicule` avec `demarrer()`
  - Classe `Voiture : public Vehicule` redéfinit `demarrer()`
  - Voiture appelle `Vehicule::demarrer()` explicitement
- **Concepts** : Virtual override, appel parent

#### Exercice 19 : Destructeur virtuel OBLIGATOIRE
- **Objectif** : Comprendre pourquoi c'est critique en C++
- **Consigne** :
  - Classe `Parent` avec destructeur non-virtuel (destructeur affichant message)
  - Classe `Enfant` qui alloue tableau dans constructeur, libère dans destructeur
  - Code main : `Parent* ptr = new Enfant();` → `delete ptr;`
  - Observer quel destructeur est appelé
  - Ajouter `virtual` au destructeur Parent, constater la correction
- **Concepts** : Fuite mémoire sans virtual, risques polymorphisme

#### Exercice 20 : Polymorphisme basique (Zoo)
- **Objectif** : Exécuter du code différent selon type réel
- **Consigne** :
  - Classe `Animal` avec `virtual void crier() const`
  - Classes `Chien` & `Chat` redéfinissent `crier()`
  - Array `Animal* zoo[2]` contenant Chien et Chat
  - Boucle sur zoo, appelle `crier()` de chacun
- **Concepts** : Virtual methods, polymorphisme d'inclusion, vtable

#### Exercice 21 : Keyword `override` & sécurité du C++11
- **Objectif** : Utiliser garde-fou moderne
- **Consigne** :
  - Reprendre ex20
  - Modifier signature enfant (ex: oublier `const`)
  - Ajouter mot-clé `override` dans enfant
  - Observer erreur compilation (signature mismatch)
  - Corriger l'erreur
- **Concepts** : `override`, `final`, static analysis

#### Exercice 22 : Classes abstraites (FormeGeometrique)
- **Objectif** : Concevoir contrat strict avec méthodes pures
- **Consigne** :
  - Classe abstraite `FormeGeometrique` (ne peut pas être instanciée)
  - Méthodes virtuelles pures `calculerAire()` & `calculerPerimetre()`
  - Classes `Cercle` & `Rectangle` implémentent obligatoirement
- **Concepts** : Interfaces, méthodes pures, polymorphisme forcé

#### Exercice 23 : Héritage multiple simple (IdO)
- **Objectif** : Découvrir puissance (et risques) du C++
- **Consigne** :
  - Classe `AppareilPhoto` (méthode `prendrePhoto()`)
  - Classe `Telephone` (méthode `passerAppel()`)
  - Classe `Smartphone : public AppareilPhoto, public Telephone`
  - Instancier Smartphone, appeler les deux méthodes
- **Concepts** : Multiple inheritance, combinaison de responsabilités

#### Exercice 24 : Problème du diamant & héritage virtuel
- **Objectif** : Résoudre l'ambiguïté classique du C++
- **Consigne** :
  - Classe `Composant` (base)
  - Classes `Clavier` & `Ecran : public Composant`
  - Classe `OrdinateurPortable : public Clavier, public Ecran`
  - Tenter de compiler → erreur d'ambiguïté
  - Ajouter `virtual public Composant` dans héritage
- **Concepts** : Diamant, héritage virtuel, résolution d'ambiguïté

#### Exercice 25 : Mini-Projet Moteur de Combat RPG
- **Objectif** : Synthèse polymorphisme + composition
- **Consigne** :
  1. Classe abstraite `Combattant` (nom, PV, force, `virtual attaquer()`)
  2. Classe `Guerrier` (dégâts = force)
  3. Classe `Magicien` (mana, dégâts magiques)
  4. Classe `Equipe` (tableau dynamique de `Combattant*`)
  5. Simuler combat au tour par tour (deux équipes)
- **Concepts** : Polymorphisme complet, composition, orchestration

#### Exercice 26 : Transtypage dynamique (`dynamic_cast`)
- **Objectif** : Redescendre hiérarchie de manière sécurisée
- **Consigne** :
  - Reprendre ex20 (Zoo)
  - Ajouter méthode spécifique `faireLeBeau()` dans Chien seulement
  - Main reçoit `Animal* ptr` générique
  - Utiliser `dynamic_cast<Chien*>(ptr)` pour vérifier et appeler
  - Si cast échoue → afficher message
- **Concepts** : RTTI (Run-Time Type Information), downcasting sécurisé

#### Exercice 27 : Abstraction de Persistance (ILogger)
- **Objectif** : Découpler logique métier de l'infrastructure
- **Consigne** :
  - Interface pure `ILogger` avec `virtual void log(const std::string&) = 0`
  - Implémentation `ConsoleLogger` (stdout)
  - Implémentation `FileLogger` (fichier)
  - Classe `Application` avec `ILogger*` injectée
  - Montrer qu'en changeant le logger, comportement diffère sans modifier Application
- **Concepts** : Injection de dépendances, inversion de contrôle, Dependency Inversion

#### Exercice 28 : Tableau polymorphe hétérogène (Système Fichiers)
- **Objectif** : Modéliser structure arborescente (Composite Pattern)
- **Consigne** :
  - Classe abstraite `Element` (nom, `virtual afficher()`)
  - Classe `Fichier : public Element` (affiche simplement son nom)
  - Classe `Dossier : public Element` (contient `std::vector<Element*>`)
  - `Dossier::afficher()` affiche nom + boucle sur enfants
  - Pouvoir mettre Fichiers ET Dossiers à l'intérieur d'un Dossier
- **Concepts** : Composite pattern, structures récursives, hétérogénéité polymorphe

#### Exercice 29 : Templates + Polymorphisme (Depot Générique)
- **Objectif** : Combiner programmation générique et POO
- **Consigne** :
  - Template générique `Depot<T>` (T = classe abstraite)
  - Stocke pointeur vers T
  - Appelle méthode virtuelle de T
  - Montrer compatibilité T = FormeGeometrique ou Combattant
- **Concepts** : Templates, specialization, polymorphisme paramétrée

#### Exercice 30 : Mini-Projet Routeur Réseau Simulé
- **Objectif** : Architecture réseau POO réaliste
- **Consigne** :
  1. Classe `Paquet` (ipSource, ipDest, data, priorité)
  2. Classe abstraite `EquipementReseau` (nom, `virtual traiterPaquet()`)
  3. Classe `Commutateur` (transfer paquet)
  4. Classe `PareFeu` (vérifier liste noire, bloquer si match)
  5. Classe `Routeur` (contient autres EquipementReseau*, distribue paquets)
  6. Main : topologie mini-réseau, circulation de paquets
- **Concepts** : Architecture complète, composition, polymorphisme appliqué

---

## 🟨 Module 3 : La Conception SOLID (10 exercices)

### Refactoring & principes architecture

#### Exercice 31 : Single Responsibility (RapportManager)
- **Code initial (mauvais)** : Une classe fait tout (génération, sauvegarde, affichage)
- **Votre travail** : Scinder en 3 classes
  - `Rapport` (données)
  - `RapportSaver` (persistance)
  - `RapportViewer` (présentation)
- **Concept** : Chaque classe = une raison de changer

#### Exercice 32 : Single Responsibility II (Utilisateur)
- **Code initial** : `Utilisateur` gère profil + authentification + notifications
- **Refactoring** :
  - `Utilisateur` = données seulement
  - `ServiceAuthentification` = vérification mot de passe
  - `ServiceNotification` = envoi emails
- **Concept** : Séparation concerns, réutilisabilité

#### Exercice 33 : Open/Closed (ProcesseurPaiement)
- **Code initial** : Gros `if-switch` sur type de paiement (Carte/PayPal/Crypto)
- **Refactoring** :
  - Interface `MethodePaiement` (méthode `payer()`)
  - Classes concrètes CarteBancaire, PayPal, Crypto
  - `ProcesseurPaiement` utilise `MethodePaiement*`
  - Ajouter nouvelle méthode sans modifier ProcesseurPaiement
- **Concept** : Ouvert à l'extension, fermé à la modification

#### Exercice 34 : Open/Closed II (CalculateurAire)
- **Code initial** : Méthode unique gérant Rectangle, Cercle, etc. avec if/else
- **Refactoring** :
  - Interface `Forme` avec `virtual aire()`
  - Chaque forme implémente son calcul
  - `CalculateurAire` travaille avec `std::vector<Forme*>`
- **Concept** : Polymorphisme comme alternative aux conditionnels

#### Exercice 35 : Liskov Substitution (Carre ≠ Rectangle)
- **Bug classique** : `Carre extends Rectangle`, modifie setLargeur() pour aussi changer hauteur
- **Problème** : Code testant Rectangle casse avec Carre
- **Refactoring** : Briser relation d'héritage, utiliser composition ou interface commune
- **Concept** : Sous-classe doit respecter contrat parent

#### Exercice 36 : Liskov Substitution II (Oiseau)
- **Bug** : `Autruche extends Oiseau`, `voler()` lève exception
- **Refactoring** : Créer `OiseauVolant` & `OiseauNonVolant`
- **Concept** : Respecter expectations du polymorphisme

#### Exercice 37 : Interface Segregation (Imprimante)
- **Code initial** : Interface unique `IImprimante` force print/scan/fax
- **Refactoring** : Découper en `IImprimable`, `IScannable`, `IFaxable`
- **Concept** : Clients ne doivent pas dépendre de méthodes inutilisées

#### Exercice 38 : Interface Segregation II (Travailleur)
- **Code initial** : Interface `ITravailleur` force `travailler()` & `prendrePauseDejeuner()`
- **Refactoring** : `ITravail` & `IMangeable` séparées
- **Concept** : Robot implémente ITravail mais pas IMangeable

#### Exercice 39 : Dependency Inversion (SystemeMagasin)
- **Code initial** : `SystemeMagasin` crée directement `MySQLDatabase`
- **Refactoring** :
  - Interface `IDatabase` (abstraite)
  - `MySQLDatabase` implémente IDatabase
  - `SystemeMagasin` reçoit `IDatabase*` en constructeur (injection)
- **Concept** : Inverser dépendances vers abstractions

#### Exercice 40 : Dependency Inversion II (Interrupteur)
- **Code initial** : `Interrupteur` est "soudé" à `AmpouleConcrete`
- **Refactoring** :
  - Interface `IAppareilUnite` (méthodes allumer/eteindre)
  - `Ampoule` & `Ventilateur` implémentent interface
  - `Interrupteur` travaille avec interface
- **Concept** : Découplage via abstraction

---

## 🟦 Module 4 : Design Patterns (10 exercices)

### Solutions architecturales réutilisables

#### Exercice 41 : Singleton (ConfigurationSysteme)
- **Objectif** : Garantir instance unique
- **Consigne** :
  - Constructeur & destructeur copie = `private`
  - Méthode statique `getInstance()` (lazy init)
  - Charger config depuis fichier
  - Démontrer que deux appels getInstance() retournent même mémoire
- **Pattern** : Creational

#### Exercice 42 : Factory Method (CreationMonstres)
- **Objectif** : Déléguer création sans connaître classes concrètes
- **Consigne** :
  - Classe abstraite `Monstre` (interface métier)
  - Classes concrètes `Zombie`, `Squelette`
  - Classe abstraite `CreateurMonstre` avec `virtual creerMonstre()`
  - Implémentations `FabriqueZombie`, `FabriqueSquelette`
  - Programme utilise uniquement pointeurs `CreateurMonstre*` & `Monstre*`
- **Pattern** : Creational

#### Exercice 43 : Adapter (ConversionImprimantes)
- **Objectif** : Convertir interface existante en interface attendue
- **Consigne** :
  - Ancienne classe `AncienSystemeImpression` (non modifiable)
  - Interface moderne `IImprimanteNouvelle`
  - Classe `AdaptateurImpression : public IImprimanteNouvelle` encapsule ancien système
  - Adapter traduit appels modernes en anciens
- **Pattern** : Structural

#### Exercice 44 : Decorator (BoissonPersonnalisee)
- **Objectif** : Ajouter comportements dynamiquement sans héritage
- **Consigne** :
  - Interface `Boisson` (getDescription, calculerPrix)
  - Classe concrète `CafeBasique` (prix 2€)
  - Classe abstraite `DecorateurIngredient : public Boisson`
  - Implémentations `OptionLait` (+0.5€), `OptionChocolat` (+0.7€)
  - Pouvoir composer : `new OptionChocolat(new OptionLait(new CafeBasique()))`
- **Pattern** : Structural

#### Exercice 45 : Strategy (ContexteTri)
- **Objectif** : Interchanger algorithmes à l'exécution
- **Consigne** :
  - Interface `StrategieTri` (méthode `trier(vector<int>&)`)
  - Implémentations `TriBulle`, `TriRapide`
  - Classe `ContexteTri` avec pointeur `StrategieTri*`
  - Main change stratégie selon taille array
- **Pattern** : Behavioral

#### Exercice 46 : Observer (SystemeMeteo)
- **Objectif** : Notifier observateurs automatiquement
- **Consigne** :
  - Interface `Observateur` (méthode `actualiser(double temperature)`)
  - Classe `StationMeteo` (Sujet)
    - Maintient liste `std::vector<Observateur*>`
    - Méthodes `enregistrer()`, `notifier()`
  - Observateurs concrets `AffichageConsole`, `ApplicationMobile`
  - Dès que température change → tous notifiés
- **Pattern** : Behavioral

#### Exercice 47 : Projet Synthèse - Shell POO (Part 1 : Cœur Extensible)
- **Objectif** : Débuter architecture d'un interpréteur de commandes
- **Consigne** :
  - Interface `Commande` (`virtual executer()`)
  - Classes `CmdLs`, `CmdCd`, `CmdPwd`
  - Classe `Parseur` (lit input, associe commande, exécute)
  - Open/Closed : ajouter nouvelle commande sans modifier Parseur
- **Patterns** : Command, Factory

#### Exercice 48 : Projet Synthèse - Shell POO (Part 2 : Historique & Undo)
- **Objectif** : Ajouter capacité de retour en arrière
- **Consigne** :
  - Pattern Memento : sauvegarder état environnement (répertoire courant, variables)
  - Classe `Snapshot` (état sauvegardé)
  - Classe `Historique` gère stack de snapshots
  - Commande `undo` restaure l'état précédent
- **Patterns** : Memento, Command (extended)

#### Exercice 49 : Projet Synthèse - Shell POO (Part 3 : Système Fichiers Virtuel)
- **Objectif** : Intégrer système de fichiers polymorphe
- **Consigne** :
  - Réutiliser ex28 : classes `Fichier` & `Dossier` (Element polymorphe)
  - Commandes `CmdLs`, `CmdCd` naviguent dans ce système virtuel
  - Plus d'interaction avec système d'exploitation réel
- **Patterns** : Composite

#### Exercice 50 : Projet Synthèse - Shell POO (Part 4 : Finition & Logging)
- **Objectif** : Centraliser journalisation & nettoyer mémoire
- **Consigne** :
  1. Injector `Singleton Logger` (voir ex41) dans système
  2. Chaque commande exécutée → log dans fichier historique
  3. Cleanup complet en destructeurs (RAII)
  4. Compiler avec `-Wall -Wextra -Werror`
  5. Tester avec script bash orchestrant commandes
- **Patterns** : Singleton, Dependency Injection, RAII

---

## 📚 Récapitulatif Pédagogique

### **Module 1 : Fondations (15 ex)**

Après ces exercices, vous saurez :
- ✅ Créer classes avec encapsulation stricte
- ✅ Gérer mémoire dynamique sans fuites
- ✅ Implémenter Rule of Three/Five/Zero
- ✅ Surcharger opérateurs intuitivement
- ✅ Modéliser domaines métier simples

**Piège courant** : Négliger destructeurs ou copie de constructeurs.

---

### **Module 2 : Concepts (15 ex)**

Après ces exercices, vous saurez :
- ✅ Concevoir hiérarchies de classes
- ✅ Utiliser polymorphisme d'inclusion
- ✅ Implémenter interfaces pures
- ✅ Orchestrer comportements polymorphes
- ✅ Modéliser domaines complexes

**Piège courant** : Oublier `virtual` sur destructeur parent = fuite mémoire.

---

### **Module 3 : SOLID (10 ex)**

Après ces exercices, vous saurez :
- ✅ Découpler code via abstractions
- ✅ Respecter contrats de substitution
- ✅ Injecter dépendances correctement
- ✅ Refactoriser code existant
- ✅ Anticiper extensions futures

**Piège courant** : Appliquer SOLID "à la lettre" = over-engineering.

---

### **Module 4 : Patterns (10 ex)**

Après ces exercices, vous saurez :
- ✅ Reconnaître patterns dans problèmes
- ✅ Implémenter Singleton, Factory, Decorator, Strategy, Observer
- ✅ Architecs application scalable
- ✅ Réutiliser solutions éprouvées
- ✅ Communiquer architecture en langage commun

**Piège courant** : Forcer un pattern où il ne s'applique pas = complexité injustifiée.

---

## 🎓 Conseils Pratiques

### **Avant de Coder**

1. **Lisez** l'énoncé entièrement
2. **Dessinez** la hiérarchie de classes
3. **Listez** les responsabilités de chaque classe
4. **Identifiez** les abstractions

### **Pendant le Codage**

1. Compilez **fréquemment** avec `-Wall -Wextra -Werror`
2. **Testez** chaque feature immédiatement
3. **Nettoyez** la mémoire proprement

### **Après Chaque Exercice**

1. Vérifiez **absence de fuites** (valgrind ou asan)
2. Refactorisez pour meilleure **clarté**
3. Documentez les choix de design

---

## 🏆 Objectif Final & Progression

À l'issue de ces **50 exercices**, vous saurez :

✅ Architecturer des systèmes logiciels robustes en C++  
✅ Appliquer SOLID sans dogmatisme  
✅ Implémenter des patterns de conception réels  
✅ Gérer mémoire correctement (RAII, smart pointers)  
✅ Communiquer design via interfaces claires  
✅ Refactoriser du code legacy vers moderne  
✅ Écrire du code production-quality (0 warnings, tests, docs)  
✅ Déboguer memory issues avec Valgrind  
✅ Anticiper extensibilité & maintenabilité  

---

## 📚 Ressources Officielles

### Livres de Référence (Obligatoires)
- **"Effective C++"** (Scott Meyers) - C++11 idiomatique
- **"Effective Modern C++"** (Scott Meyers) - C++14/17 modern
- **"Design Patterns"** (Gang of Four) - Architecture classique
- **"Clean Code"** (Robert Martin) - Principes universels
- **"The C++ Programming Language"** (Bjarne Stroustrup) - Bible C++

### Sites & Documentation
- **cppreference.com** - Standard library complète
- **isocpp.org** - C++ standards committee
- **google-styleguide.readthedocs.io** - Google C++ style (best practices)
- **github.com/isocpp/CppCoreGuidelines** - Core guidelines modernes

### Outils Indispensables
```bash
# Formatting
clang-format -i file.cpp  # Formatage auto

# Linting
clang-tidy file.cpp -- -std=c++17  # Warnings avancés

# Testing
g++ -std=c++17 test.cpp -lgtest -lpthread && ./a.out

# Memory validation
valgrind --leak-check=full ./exe
```

---

## 🚀 Progression Réaliste par Module

| Module | Exercices | Semaines | Difficulté | Prérequis |
|--------|-----------|----------|-----------|-----------|
| **1 - Fondations** | 15 | 2-3 | ⭐ Facile | Pointeurs C |
| **2 - Concepts** | 15 | 2.5-3.5 | ⭐⭐ Modéré | Héritage, polymorphe |
| **3 - SOLID** | 10 | 1.5-2 | ⭐⭐⭐ Durci | Refactoring experience |
| **4 - Patterns** | 10 | 2-2.5 | ⭐⭐⭐⭐ Très dur | Architecture |

**Total : 8-12 semaines intense**

---

## 💡 Strategy Réussite Garantie

### **Pour chaque exercice :**
1. **Lisez** énoncé 2 fois (60% erreurs = lecture rapide)
2. **Dessinez** UML ou sketch sur papier
3. **Écrivez** test cases AVANT le code
4. **Implémentez** minimalement d'abord
5. **Compilez** avec tous flags stricts
6. **Testez** exhaustivement
7. **Refactorisez** pour lisibilité
8. **Validerez** avec Valgrind & Clang-Tidy
9. **Documentez** Doxygen style
10. **Comparez** avec solutions en ligne (après!)

### **Red Flags = Relire le Code**
- ❌ Compilation warnings (even 1)
- ❌ Code > 100 lignes pour simple classe
- ❌ Memory leaks détectés valgrind
- ❌ Variables non-initialized
- ❌ Raw pointers `new/delete` (modern C++?)
- ❌ Constructor sans `explicit`
- ❌ Pas de `const` sur getters

### **Quand Vous Bloquez**
1. Relire énoncé soigneusement (90% des cas)
2. Vérifier compilation est OK
3. Tester cas simple à main
4. Ajouter logging `std::cout` pour debug
5. Lire hints donnés
6. Googleur le concept (pas copier solution!)

---

## 🎯 Roadmap Après Completion

**Ensuite, selon vos objectifs :**

### **Si Embedded/Systems**
→ Apprendre C++ templates avancés (SFINAE, variadic templates)  
→ Compiler avec `-O3` et profiling  
→ Lire "Effective STL"  

### **Si Web/Backend**
→ Apprendre frameworks (Boost, asio, REST)  
→ Lire design patterns modernes  
→ Contribuer open source  

### **Si Game Dev**
→ Apprendre entity-component systems (ECS)  
→ SIMD optimizations  
→ Graphics API (OpenGL, Vulkan)  

### **Si Interview Préparation**
→ Refaire 10 exercices hardest SANS hints  
→ Expliquer votre code à quelqu'un d'autre  
→ Coder sous timelimit (1h max par problem)  

---

## 🏅 Certification Complétude

```
╔════════════════════════════════════════╗
║  CERTIFICAT MAÎTRISE C++ POO           ║
╠════════════════════════════════════════╣
║  ✓ 50 exercices complétés              ║
║  ✓ 0 memory leaks (Valgrind)           ║
║  ✓ 0 compiler warnings                 ║
║  ✓ Tous patterns implémentés           ║
║  ✓ Code production-quality             ║
║  ✓ Prêt pour professionnel             ║
║                                        ║
║  Niveau : ARCHITECTE C++               ║
║  Date : [votre completion date]        ║
╚════════════════════════════════════════╝
```

---

**Vous êtes maintenant prêt(e) pour projets C++ sérieux ! 🚀**

**Bon code et bonne chance !** 💪
