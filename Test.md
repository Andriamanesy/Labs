# 🧪 Tests, Automatisation & Qualité Logicielle - L'Écosystème Exhaustif

## 📊 Vue d'ensemble des Modules Multi-Langages

| Module | Types de Tests Couverts | Langages & Focus | Exercices |
| --- | --- | --- | --- |
| **1 - Tests Unitaires & Structurels** | Unitaires, Mutation, Couverture de code, Linters | C, C++, Python, TS | 1 - 30 |
| **2 - Tests de Liaison & Flux** | Intégration, API, Fonctionnels, Contrats | C++, Python, JS/TS | 31 - 60 |
| **3 - Tests d'Environnement & UI** | End-to-End (E2E), Régression, Fumée (Smoke), Boîte Noire | JS/TS (Web) | 61 - 90 |
| **4 - Tests de Charge & Robustesse** | Stress, Endurance, Charge (Load), Robustesse, Fuzzing | C/C++ (Bas niveau), Python | 91 - 120 |
| **5 - Tests de Sécurité & Validation** | SAST, DAST, Pénétration, Idempotence, Accessibilité | Bash, Python, Docker | 121 - 150 |

---

## 🔍 Répartition Technique des Types de Tests

### 🛠️ Module 1 : Tests Unitaires & Qualité Structurelle (Ex 1-30)

*Le but est d'isoler la plus petite partie de code (une fonction, une méthode, une classe) pour en vérifier la validité.*

* **Tests Unitaires (Unit Testing)** :
* *C/C++* : Écriture d'un framework d'assertions maison (`ASSERT_EQ`).
* *Python / TS* : Utilisation de `unittest` / `Jest` pour tester la logique pure de traitement de données.


* **Tests de Mutation (Mutation Testing)** :
* *Python/TS* : Utilisation d'outils (comme `MutPy` ou `Stryker`) qui insèrent volontairement des bugs dans ton propre code source pour vérifier si tes tests unitaires existants sont assez solides pour les détecter.


* **Analyse de Couverture (Code Coverage)** :
* *C/C++* : Utilisation de `gcov`/`lcov` pour forcer le code à s'exécuter dans toutes les branches de tes conditions (`if/else`) et atteindre $100\%$ de couverture structurelle.


* **Analyse Statique (Linting)** :
* Vérification syntaxique et de style sans exécution (`cppcheck`, `eslint`, `flake8`).



### 🔗 Module 2 : Tests d'Intégration & de Protocoles (Ex 31-60)

*Le but est de tester l'interaction entre plusieurs modules, services ou bases de données.*

* **Tests d'Intégration (Integration Testing)** :
* Vérifier que ton serveur Web C++ écrit correctement dans ta base de données SQL.


* **Tests d'API / Composants (Component Testing)** :
* *Python/JS* : Envoyer de vraies requêtes HTTP (`GET`, `POST`) sur tes routes d'API et valider les codes de statut HTTP (`200 OK`, `400 Bad Request`) ainsi que la structure JSON reçue.


* **Tests de Contrat (Contract Testing)** :
* S'assurer que le format de données échangé entre ton frontend (JS/TS) et ton backend (C++ ou Python) respecte une structure stricte (ex: schéma OpenAPI/Swagger) afin qu'une modification du backend ne brise pas le frontend.



### 🌐 Module 3 : Tests Système & End-to-End (E2E) (Ex 61-90)

*Tester l'application complète du point de vue de l'utilisateur final.*

* **Tests de Bout en Bout (End-to-End / E2E Testing)** :
* *JS/TS* : Écrire des scripts (via `Playwright` ou `Puppeteer`) pour simuler un utilisateur qui ouvre le navigateur, tape ses identifiants, clique sur "Se connecter" et téléverse un fichier sur ton Drive.


* **Tests de Non-Régression (Regression Testing)** :
* Exécuter l'intégralité de ta suite de tests après chaque modification pour s'assurer qu'aucune ancienne fonctionnalité n'a été cassée par le nouveau code.


* **Tests de Fumée (Smoke Testing / Sanity Check)** :
* Une suite de tests ultra-rapide (moins de 2 minutes) lancée immédiatement après un déploiement pour vérifier si l'application basique démarre correctement (est-ce que la page d'accueil répond ?).



### 💣 Module 4 : Tests de Performance & Fuzzing Bas Niveau (Ex 91-120)

*Pousser le système dans ses derniers retranchements en termes de ressources (CPU, RAM, Réseau).*

* **Tests de Charge (Load Testing)** :
* Simuler l'accès simultané de 500 utilisateurs normaux sur ton serveur Web pour analyser l'évolution du temps de réponse.


* **Tests de Stress / Robustesse (Stress Testing)** :
* Bombarder le serveur avec un nombre de requêtes disproportionné (ex: 50 000 requêtes/seconde via `wrk`) jusqu'à ce que le système crache, afin d'observer comment il échoue (Fail-safe ou Crash complet).


* **Tests d'Endurance (Soak / Endurance Testing)** :
* Faire tourner ton infrastructure sous une charge moyenne pendant 48 heures consécutives pour détecter les fuites de mémoire à long terme (`memory leaks`) ou la saturation des disques.


* **Tests de Fuzzing (Fuzz Testing)** :
* *Bas niveau C/C++* : Utiliser un outil (comme `AFL++` ou `libFuzzer`) pour injecter des millions de données binaires aléatoires ou malformées dans tes parsers réseau afin de provoquer des *Segmentation Faults* ou des failles de sécurité.



### 🛡️ Module 5 : Tests de Sécurité & Validation DevSecOps (Ex 121-150)

*S'assurer que l'application est imperméable aux attaques et automatisable.*

* **Tests de Sécurité Statiques (SAST)** :
* Scanner le code source à la recherche de fonctions dangereuses (comme `strcpy` en C ou des injections SQL directes).


* **Tests de Sécurité Dynamiques (DAST) & Pénétration** :
* Exécuter des scripts automatiques qui attaquent ton serveur web actif (ex: tentatives de Cross-Site Scripting (XSS), injections de payloads).


* **Tests d'Idempotence** :
* Vérifier que tes scripts de déploiement Ansible ou Docker peuvent être lancés plusieurs fois d'affilée sans altérer ou corrompre l'état final de la machine.


* **Tests d'Accessibilité (a11y Testing)** :
* *Web JS/TS* : Valider automatiquement que ton interface web respecte les normes d'accessibilité (contraste des couleurs, balises pour lecteurs d'écran).



---

## ✅ Checklist de Validation pour le Fichier `tests.md`

```
☐ [UNIT] La fonction est testée de manière isolée avec ses cas limites.
☐ [MUTATION] Les tests survivent à l'injection volontaire de fautes.
☐ [INTEGRATION] La communication entre le binaire C++ et la base de données est validée.
☐ [E2E] Le scénario utilisateur complet (Connexion -> Upload -> Logout) fonctionne en JS/TS.
☐ [FUZZ] Le parser C/C++ a résisté à 10 000 payloads malformés sans SegFault.
☐ [STRESS] Le percentiles 99% (p99) reste sous la barre des 200ms lors des pics de charge.
☐ [SANITY] Le Smoke Test passe avec succès en moins de 10 secondes après le build.

```