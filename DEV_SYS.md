\_# 🖥️ Système d'Exploitation Linux - Programme d'Apprentissage

## Vue d'ensemble

Programme complet de **250 exercices** en C/Bash pour maîtriser le système Linux de A à Z.

- **Format** : C pur + Makefile strict (-Wall -Wextra -Werror) + scripts Bash + modules kernel
- **Structure** : `ex01/` à `ex250/` organisés en 6 modules progressifs
- **Progression** :
  - **40 ex** I/O → **40 ex** Processus → **40 ex** IPC/Threads → **40 ex** Sockets → **30 ex** Admin/Bash → **60 ex** Kernel
- **Durée Estimée** : 24-30 semaines (8-10 ex/semaine, effort élevé)
- **Prérequis** : C basics (pointeurs, structures, malloc/free), Bash basics

---

## ⚙️ Setup Initial & Outils Essentiels

### Installation Obligatoire

```bash
# Linux (Debian/Ubuntu)
sudo apt-get install build-essential linux-headers-$(uname -r)
sudo apt-get install valgrind strace gdb git

# macOS
brew install gcc linux-headers valgrind

# Tools de debug essentiels
valgrind        # Détecte memory leaks
strace          # Tracer syscalls
ltrace          # Tracer library calls
gdb             # Debugger
perf            # Performance profiling
```

### Makefile Template (Obligatoire pour tous)

```makefile
CC = gcc
CFLAGS = -Wall -Wextra -Werror -D_POSIX_C_SOURCE=200809L -pthread
LDFLAGS = -lpthread -lrt

# Compiler avec : make ex01
# Tester avec   : make test
# Valider avec  : make check (valgrind)
```

---

## 🔍 Debugging & Common Pitfalls par Module

### **Module 1 (I/O) - Common Pitfalls**

- ❌ Oublier fermer fichiers → file descriptor leak
- ❌ Gérer EOF avec `read()` retournant 0 (pas -1)
- ❌ Buffer trop petit → truncation de données
- ❌ Permissions fichier restrictives (0600 vs 0644)
- ✅ **Fix** : Utiliser `valgrind --track-fds=yes` pour FD leaks

### **Module 2 (Processus) - Common Pitfalls**

- ❌ Oublier `signal(SIGPIPE, SIG_IGN)` → crash sur pipe fermé
- ❌ Destructeur non-virtuel → memory leak en polymorphisme
- ❌ Zombie processes → oublier `wait()` ou `waitpid()`
- ❌ Race conditions dans signaux → utiliser `sigaction()` vs `signal()`
- ✅ **Fix** : `ps aux | grep Z` pour identifier zombies

### **Module 3 (IPC/Threads) - Common Pitfalls**

- ❌ Mutex/semaphore deadlock → ordre acquisition inconsistent
- ❌ Données partagées sans synchronisation → race condition
- ❌ Signal pendant `sem_wait()` → comportement imprévu
- ❌ Memory leak IPC → oublier `shmctl(IPC_RMID)`, `semctl(IPC_RMID)`
- ✅ **Fix** : `helgrind` pour détecter data races, `ipcs` pour inspecteur

### **Module 4 (Sockets) - Common Pitfalls**

- ❌ Port déjà utilisé → `SO_REUSEADDR` manquant
- ❌ Descriptor fermé → future `send()` → EPIPE
- ❌ Timeout socket mal configuré → blocage infini
- ❌ Buffer réseau trop petit → fragmenté messages
- ✅ **Fix** : `netstat -tulnp` vérifier ports, `tcpdump` inspecter trafic

### **Module 5 (Admin/Bash) - Common Pitfalls**

- ❌ Scripts non-idempotents → relancer 2 fois = problèmes
- ❌ Chemin hardcodé → `/tmp/file` vs répertoires variables
- ❌ Pas de gestion erreur → `set -e` obligatoire
- ❌ Droits fichier de config → permissions ouvertes = sécurité
- ✅ **Fix** : `shellcheck script.sh`, `set -euo pipefail`

### **Module 6 (Kernel) - Common Pitfalls**

- ❌ Compiler sans kernel headers → `undefined reference`
- ❌ Oublier `MODULE_LICENSE("GPL")` → warning déploiement
- ❌ Spinlock en context sleeping → crash noyau
- ❌ Memory allocation GFP_ATOMIC sans GFP_KERNEL → allocation échoue
- ✅ **Fix** : `dmesg | tail -50` inspecter kernel log, `insmod -v` verbose

---

## ✅ Checklist Validation par Exercice

```
☐ Code compile : gcc -Wall -Wextra -Werror -o ex <file.c>
☐ Valgrind clean : valgrind --leak-check=full ./ex (0 errors)
☐ Cas normaux testés
☐ Cas limite testés (EOF, null, vide, max, min)
☐ Performances attendues (timing < 1s pour I/O simple)
☐ Pas de warnings à l'édition
☐ Code commented pour parties délicates
☐ test.sh automatisé fonctionne
☐ Documenté dans README si complexe
☐ Prêt pour exercice suivant
```

---

## 📊 Vue d'ensemble des Modules

| Module              | Focus                              | Exercices | Durée   |
| ------------------- | ---------------------------------- | --------- | ------- |
| **1 - I/O**         | Disque, fichiers, mmap             | 1-40      | 4-6 sem |
| **2 - Processus**   | fork, signals, isolation           | 41-80     | 4-6 sem |
| **3 - IPC/Threads** | Tuyaux, mémoire partagée, pthreads | 81-120    | 3-4 sem |
| **4 - Sockets**     | TCP/UDP, réseau, DNS               | 121-160   | 4-5 sem |
| **5 - Admin/Bash**  | Scripts, logs, monitoring          | 161-190   | 2-3 sem |
| **6 - Kernel**      | Modules, drivers, eBPF             | 191-250   | 6-8 sem |

---

## 📖 Module 1 : Entrées/Sorties (I/O) - Exercices 1-40

### 🔹 Bloc A : I/O Basiques sur le Disque (Ex 1-10)

#### Exercice 1 : Hello Linux en Syscall Pur

- **Objectif** : S'affranchir complètement de la bibliothèque standard (stdio.h)
- **Consigne** : Affichage "Hello Linux\n" sur stdout avec uniquement `write()`
- **Concepts** : `write()`, descripteur de fichier (fd=1)
- **Indice** : Utiliser `STDOUT_FILENO` de `<unistd.h>`

#### Exercice 2 : Clone de `cat` rudimentaire

- **Objectif** : Maîtriser la lecture séquentielle avec buffer
- **Consigne** : Lire un fichier et l'afficher avec buffer de 42 octets
- **Concepts** : `open()`, `read()`, `write()`, `close()`
- **Indice** : Boucle jusqu'à EOF, gérer le dernier bloc incomplet

#### Exercice 3 : Copie sécurisée (Clone de `cp`)

- **Objectif** : Manipuler création de fichiers et permissions
- **Consigne** : Copier source → destination avec droits 0600 si nouvelle
- **Concepts** : `O_RDONLY`, `O_WRONLY`, `O_CREAT`, `O_TRUNC`, `S_IRUSR`, `S_IWUSR`
- **Flags** : Gestion précise des flags d'ouverture

#### Exercice 4 : Saut dans le temps (`lseek`)

- **Objectif** : Déplacer la tête de lecture/écriture
- **Consigne** : Lire les 10 derniers octets sans charger le fichier entier
- **Concepts** : `lseek()`, `SEEK_END`, `SEEK_CUR`

#### Exercice 5 : Écriture à trous (Sparse Files)

- **Objectif** : Comprendre l'espace disque et les fichiers clairsemés
- **Consigne** : "DEBUT" → sauter 10 Mo → "FIN" (vérifier avec `du -sh`)
- **Concepts** : Sparse files, `lseek()` pour créer des trous

#### Exercice 6 : Inspecteur de métadonnées (Mini-`stat`)

- **Objectif** : Extraire les informations d'Inode
- **Consigne** : Afficher taille, UID propriétaire, type de fichier
- **Concepts** : `stat()`, `struct stat`, `S_ISREG()`, `S_ISDIR()`, `S_ISLNK()`

#### Exercice 7 : Modificateur de droits (Mini-`chmod`)

- **Objectif** : Modifier dynamiquement les permissions
- **Consigne** : Prendre en argument un chemin et un mode en octal
- **Concepts** : `chmod()`, conversion octal (`strtol()`)

#### Exercice 8 : Gestionnaire de liens

- **Objectif** : Manipuler liens physiques vs liens symboliques
- **Consigne** : Créer `lien_dur.txt` et `lien_souple.txt`
- **Concepts** : `link()`, `symlink()`, `unlink()`
- **Validation** : Modifier lien_dur doit affecter source.txt

#### Exercice 9 : Créateur d'arborescence (Mini-`mkdir -p`)

- **Objectif** : Créer toute une hiérarchie de répertoires
- **Consigne** : Créer `testdir/sub/deep/` avec droits 0755
- **Concepts** : `mkdir()`, parsing de chemins, gestion EEXIST

#### Exercice 10 : Nettoyeur automatique (Sauvegarde & Rotation)

- **Objectif** : Combiner lecture, écriture, métadonnées, suppression
- **Consigne** :
  1. Si `import.log` n'existe pas ou = 0 octets → quitter (code 0)
  2. Si > 1000 octets → renommer en `import.log.old`
  3. Créer nouveau `import.log` vide
- **Concepts** : `stat()`, `rename()`, `unlink()`, `open()` avec `O_CREAT`

---

### 🔹 Bloc B : I/O Avancées (Ex 11-20)

#### Exercice 11 : Clone de `tail -n 10`

- **Objectif** : Lecture inversée et repérage des sauts de ligne
- **Consigne** : Afficher les 10 dernières lignes sans charger le fichier entier
- **Contrainte** : $O(1)$ mémoire, lecture depuis la fin
- **Concepts** : `lseek()` inversé, comptage de `\n`

#### Exercice 12 : Duplicateur de descripteurs (`fcntl`)

- **Objectif** : Modifier les propriétés d'un descripteur ouvert
- **Consigne** : Ouvrir en lecture, ajouter `O_NONBLOCK` avec `fcntl()`
- **Concepts** : `fcntl()`, `F_GETFL`, `F_SETFL`, `O_NONBLOCK`

#### Exercice 13 : Verrou de fichier (Anti-Race Condition)

- **Objectif** : Empêcher deux instances d'écrire simultanément
- **Consigne** : Poser verrou exclusif → écrire → attendre 5s → relâcher
- **Concepts** : `struct flock`, `F_SETLKW`
- **Validation** : Lancer deux instances, vérifier le blocage

#### Exercice 14 : Synchronisation matérielle (`fsync`)

- **Objectif** : Garantir la persistance physique des données
- **Consigne** : Écrire → appeler `fsync()` pour forcer sur disque
- **Concepts** : `fsync()`, `fdatasync()`, cache noyau

#### Exercice 15 : Écriture atomique par vecteur (`writev`)

- **Objectif** : Regrouper écritures de zones disjointes en une seule syscall
- **Consigne** : Écrire 3 blocs disjoints (structure + message + entier) en une fois
- **Concepts** : `<sys/uio.h>`, `struct iovec`, `writev()`

#### Exercice 16 : Lecture par vecteur (`readv`)

- **Objectif** : Inverse du Scatter-Gather I/O
- **Consigne** : Lire fichier et distribuer dans 3 variables distinctes
- **Concepts** : `readv()`, inverse du `writev()`

#### Exercice 17 : Espion de répertoire (Mini-`ls`)

- **Objectif** : Parcourir et inspecter entrées d'un dossier
- **Consigne** : Afficher nom et numéro d'Inode pour chaque entrée
- **Concepts** : `opendir()`, `readdir()`, `closedir()`, `struct dirent`

#### Exercice 18 : Créateur de tubes nommés (FIFO)

- **Objectif** : Créer un fichier spécial de communication IPC
- **Consigne** : Créer FIFO `my_pipe` avec permissions 0666
- **Concepts** : `mkfifo()`
- **Validation** : Vérifier avec `ls -l` que le premier caractère est `p`

#### Exercice 19 : Troncature chirurgicale (`ftruncate`)

- **Objectif** : Ajuster la taille d'un fichier à la hausse ou baisse
- **Consigne** :
  - Mode 1 : Réduire à 512 octets
  - Mode 2 : Agrandir à 4 Ko (sparse file)
- **Concepts** : `truncate()`, `ftruncate()`

#### Exercice 20 : Nettoyeur d'Inodes (`unlink`)

- **Objectif** : Comprendre le cycle de vie d'un fichier
- **Consigne** : Créer `temp.txt` → `unlink()` immédiatement → écrire dedans → sleep(5)
- **But** : Constater que le fichier disparaît visuellement mais reste accessible
- **Concepts** : `unlink()`, lien d'Inode

---

### 🔹 Bloc C : I/O Expertes (Ex 21-30)

#### Exercice 21 : Projection mémoire (`mmap` en lecture)

- **Objectif** : Mapper un fichier directement en mémoire
- **Consigne** : Mapper fichier volumineux, compter les 'a' sans read()
- **Concepts** : `mmap()`, `munmap()`, `PROT_READ`, `MAP_SHARED`

#### Exercice 22 : Modification de fichier par projection (`mmap` en écriture)

- **Objectif** : Modifier fichier via mémoire
- **Consigne** : Mapper en lecture/écriture → remplacer premier char par 'X' → `msync()`
- **Concepts** : `msync()`, `MAP_SHARED`, `PROT_WRITE`

#### Exercice 23 : Espion d'événements (`inotify`)

- **Objectif** : Surveiller modifications de fichiers en temps réel
- **Consigne** : Écouter création et suppression de fichiers dans le répertoire courant
- **Concepts** : `inotify_init()`, `inotify_add_watch()`, `struct inotify_event`
- **Validation** : Lancer en arrière-plan, faire `touch` et `rm`, capturer événements

#### Exercice 24 : E/S asynchrone (`aio_write`)

- **Objectif** : Lancer écriture sans bloquer
- **Consigne** : Écrire 10 000 octets asynchronement, afficher messages pendant ce temps
- **Concepts** : `struct aiocb`, `aio_write()`, `aio_error()`, `aio_return()`
- **Compilation** : `-lrt`

#### Exercice 25 : Préallocation d'espace (`posix_fallocate`)

- **Objectif** : Réserver espace disque d'avance
- **Consigne** : Préallouer 5 Mo avant toute écriture
- **Concepts** : `posix_fallocate()`
- **Validation** : `du -sh` doit montrer 5 Mo immédiatement

#### Exercice 26 : Clone de `touch` (Horodatages)

- **Objectif** : Modifier atime et mtime d'un fichier
- **Consigne** : Changer timestamps à une date passée (ex: 1er janvier 2000)
- **Concepts** : `futimens()`, `utimensat()`, `struct timespec`

#### Exercice 27 : Conseiller de cache noyau (`posix_fadvise`)

- **Objectif** : Optimiser le cache interne Linux
- **Consigne** :
  - Mode 1 : `POSIX_FADV_SEQUENTIAL` (read-ahead)
  - Mode 2 : `POSIX_FADV_DONTNEED` (libérer RAM)
- **Concepts** : `posix_fadvise()`, Page Cache

#### Exercice 28 : Interrogateur de Système de Fichiers (`statvfs`)

- **Objectif** : Lire métadonnées globales d'une partition
- **Consigne** : Afficher espace total, libre, et nombre d'Inodes pour `/` ou `/home`
- **Concepts** : `statvfs()`, `struct statvfs`

#### Exercice 29 : Créateur de fichiers temporaires sécurisés (`mkstemp`)

- **Objectif** : Créer fichier temporaire unique sans collision
- **Consigne** : Utiliser template `/tmp/mytmpdir_XXXXXX`
- **Concepts** : `mkstemp()`, génération de noms uniques

#### Exercice 30 : Grand nettoyage synchrone (`sync`)

- **Objectif** : Forcer synchronisation globale du système de fichiers
- **Consigne** : Ouvrir 3 fichiers → écrire → appeler `sync()` global
- **Concepts** : `sync()` - vide tous les buffers disque

---

### 🔹 Bloc D : I/O Avancées & Système de Fichiers (Ex 31-40)

#### Exercice 31 : I/O Directe sans Cache (`O_DIRECT`)

- **Objectif** : Court-circuiter le Page Cache du noyau
- **Consigne** : Ouvrir avec `O_DIRECT`, allouer buffer aligné avec `posix_memalign()`
- **Concepts** : `O_DIRECT`, `posix_memalign()`, alignement mémoire (512 ou 4096 octets)

#### Exercice 32 : Scanner d'Arborescence Récursif (`nftw`)

- **Objectif** : Parcourir arbre de répertoires efficacement
- **Consigne** : Afficher chaque fichier, taille, accumule taille totale (équivalent `du -sb`)
- **Concepts** : `nftw()`, fonctions de callback

#### Exercice 33 : Gestionnaire d'Attributs Étendus (`xattr`)

- **Objectif** : Stocker métadonnées personnalisées dans l'Inode
- **Consigne** :
  - Mode 1 : Ajouter attribut `user.checksum` avec valeur
  - Mode 2 : Lire cet attribut
- **Concepts** : `setxattr()`, `getxattr()`, `listxattr()`

#### Exercice 34 : Inversion de Fichier par Bloc

- **Objectif** : Inverser fichier de 1 Mo octet par octet (efficacement)
- **Consigne** : Lire depuis la fin par blocs de 4 Ko, inverser bloc, écrire
- **Concepts** : Optimisation de `lseek()`, gestion de buffers inverses

#### Exercice 35 : Générateur de Fichiers de Verrou Atomique (`O_EXCL`)

- **Objectif** : Créer mécanisme de verrous par fichier atomique
- **Consigne** : Créer `lock.pid` de manière exclusive → échoue si existe déjà → écrire PID → sleep(5)
- **Concepts** : `O_CREAT | O_EXCL`

#### Exercice 36 : Chiffreur XOR par Flux

- **Objectif** : Implémenter transformation d'octets en flux
- **Consigne** : Lire par blocs de 256 octets → XOR avec clé 0x5A → écrire chiffré
- **Note** : Appliquer 2 fois redonne l'original
- **Concepts** : Algorithmes de flux, masques d'octets

#### Exercice 37 : Inspecteur de Liens Symboliques (`readlink`)

- **Objectif** : Lire cible d'un lien symbolique sans ouvrir fichier final
- **Consigne** : Extraire et afficher le chemin pointé par le symlink
- **Concepts** : `readlink()`, manipulation de chaînes

#### Exercice 38 : Testeur de Limites de Descripteurs (`getrlimit`)

- **Objectif** : Connaître et modifier nombre maximal de fichiers ouverts
- **Consigne** : Afficher limites soft/hard → augmenter soft → ouvrir beaucoup de fichiers
- **Concepts** : `getrlimit()`, `setrlimit()`, `RLIMIT_NOFILE`

#### Exercice 39 : Clone de `head -c`

- **Objectif** : Extraire N octets exactement sans déborder
- **Consigne** : Lire exactement N premiers octets d'un fichier
- **Concepts** : Gestion rigoureuse des compteurs résiduels

#### Exercice 40 : Moniteur de Débit I/O (Mini-`iostat`)

- **Objectif** : Mesurer vitesse de lecture sur disque
- **Consigne** : Lire fichier de 100 Mo, chronomètrer, afficher débit en Mo/s
- **Concepts** : `gettimeofday()`, `clock_gettime()`, calculs de performance

---

## 📖 Module 2 : Processus & Signaux - Exercices 41-80

### 🔹 Bloc A : Gestion Basique des Processus (Ex 41-50)

#### Exercice 41 : La duplication de soi-même (`fork`)

- **Objectif** : Comprendre création de processus et espaces mémoire isolés
- **Consigne** :
  - Père : modifie variable à 100 → affiche PID et variable
  - Fils : sleep(1) → affiche PID, PPID, variable (restera à 42)
- **Concepts** : `fork()`, `getpid()`, `getppid()`, `pid_t`
- **But** : Prouver l'isolation mémoire

#### Exercice 42 : Contrôle de la descendance (`wait`)

- **Objectif** : Synchroniser et récupérer statut d'un enfant
- **Consigne** : Père crée fils → fils affiche message, sleep(2), exit(42) → père wait() et affiche code retour
- **Concepts** : `wait()`, `WIFEXITED()`, `WEXITSTATUS()`

#### Exercice 43 : Chasse aux Zombies (Évitement)

- **Objectif** : Comprendre processus Zombie
- **Consigne** : Père crée fils qui exit(0) immédiatement → père sleep(10) sans wait()
- **Validation** : `ps aux | grep Z` doit montrer processus [zombie]

#### Exercice 44 : Adoption par init/systemd (Orphelins)

- **Objectif** : Observer reparentage automatique
- **Consigne** : Fils sleep(5), père exit(0) immédiatement → fils affiche PPID au début et à la fin
- **But** : Constater que PPID change de père à init/systemd

#### Exercice 45 : Ciblage chirurgical (`waitpid`)

- **Objectif** : Gérer plusieurs fils de manière non-bloquante
- **Consigne** : 3 fils (1→3s, 2→1s, 3→2s) → père attend fin dans ordre de mort (2, 3, 1)
- **Concepts** : `waitpid()`, boucles de surveillance

#### Exercice 46 : La métamorphose (`execve`)

- **Objectif** : Remplacer espace d'adressage par autre binaire
- **Consigne** : fork → fils execve(`/bin/ls -l -h`) → père wait()
- **Concepts** : `execve()`, tableau argv/envp terminé par NULL

#### Exercice 47 : Redirection des flux (`dup2`)

- **Objectif** : Manipuler table de descripteurs
- **Consigne** : Ouvrir/créer `output.txt` → dup2 vers STDOUT → execve(`/bin/date`)
- **Validation** : Rien sur terminal, `output.txt` contient date

#### Exercice 48 : Interception élémentaire (Signaux)

- **Objectif** : Capturer interruption utilisateur
- **Consigne** : Boucle infinie affichant messages → Ctrl+C ne tue pas, affiche "Signal SIGINT reçu !"
- **Concepts** : `sigaction()`, `struct sigaction`

#### Exercice 49 : Communication par signal (`kill`)

- **Objectif** : Envoyer instruction asynchrone
- **Consigne** : Père crée fils → sleep(3) → envoie SIGKILL → wait()
- **Concepts** : `kill(pid_t pid, int sig)`

#### Exercice 50 : Réveil à heure fixe (`alarm` & `SIGALRM`)

- **Objectif** : Utiliser temporisateur du noyau
- **Consigne** : Configurer alarme 4s → intercepter SIGALRM → afficher "Bip Bip !" → exit(0)
- **Concepts** : `alarm()`, gestion asynchrone du temps

---

### 🔹 Bloc B : Masquage & Synchronisation de Signaux (Ex 51-60)

#### Exercice 51 : Coffre-fort à signaux (Masquage temporaire)

- **Objectif** : Bloquer temporairement certains signaux
- **Consigne** : Bloquer SIGINT → phase critique 5s → débloquer SIGINT
- **Validation** : Ctrl+C pendant critique = ignoré, après critique = reçu
- **Concepts** : `sigprocmask()`, `sigset_t`, `SIG_BLOCK`, `SIG_UNBLOCK`

#### Exercice 52 : Espion de signaux en attente (`sigpending`)

- **Objectif** : Détecter signaux bloqués en attente
- **Consigne** : Bloquer SIGINT → vérifier avec `sigpending()` si signal en attente
- **Concepts** : `sigpending()`

#### Exercice 53 : Transmission de données par Signal (`sigqueue`)

- **Objectif** : Envoyer signal avec données numériques
- **Consigne** : Fils configure handler avec `SA_SIGINFO` → père envoie SIGUSR1 avec valeur 1337 → fils affiche valeur
- **Concepts** : `sigqueue()`, `union sigval`, `struct siginfo_t`

#### Exercice 54 : Attente atomique et sécurisée (`sigsuspend`)

- **Objectif** : Mettre processus en sommeil jusqu'à signal spécifique
- **Consigne** : Bloquer SIGUSR1 → opérations → `sigsuspend()` attend SIGUSR1 → continue
- **Concepts** : `sigsuspend()`, synchronisation sans race condition

#### Exercice 55 : Créateur de Démon Système (`daemonize`)

- **Objectif** : Transformer programme en véritable démon
- **Consigne** :
  1. fork() + laisser père mourir
  2. `setsid()` - nouvelle session
  3. chdir("/")
  4. Fermer/rediriger 0,1,2 → /dev/null
  5. Écrire toutes les 2s dans `/tmp/my_daemon.log`
- **Concepts** : `setsid()`, détachement de terminal

#### Exercice 56 : Clone d'arborescence de Processus

- **Objectif** : Générer hiérarchie précise
- **Consigne** : Racine crée 2 fils → chacun crée 2 sous-fils (total 7 processus)
- **Concepts** : Algorithmique de duplication, synchronisation de groupes

#### Exercice 57 : Gestionnaire de fin de vie propre (`atexit`)

- **Objectif** : Enregistrer nettoyage automatique
- **Consigne** : Ouvrir fichier temp → `atexit()` pour nettoyer → même si exit() ailleurs, fichier supprimé
- **Concepts** : `atexit()`, cycle de terminaison

#### Exercice 58 : Exécution conditionnelle (Mini-`system`)

- **Objectif** : Recoder fonction `system()`
- **Consigne** : `int my_system(const char *cmd)` → fork → execve(`/bin/sh -c <cmd>`) → return code
- **Concepts** : Encapsulation fork/execve/waitpid

#### Exercice 59 : Saut d'espace d'exécution non-local (`setjmp`/`longjmp`)

- **Objectif** : Restaurer contexte de pile en cas de signal
- **Consigne** : `setjmp()` sauvegarde état → gestionnaire SIGFPE/SIGSEGV → `longjmp()` revient au point de sauvegarde
- **Concepts** : `<setjmp.h>`, `sigsetjmp()`, `siglongjmp()`

#### Exercice 60 : Changement d'identité de Processus (`setuid`)

- **Objectif** : Manipuler privilèges utilisateur
- **Consigne** : Exécuté en root → affiche UID effectif → `setuid()` vers UID 1000 → prouve perte privilèges
- **Concepts** : `setuid()`, `setgid()`, Real UID vs Effective UID

---

### 🔹 Bloc C : Groupes, Priorités & Signaux Temps Réel (Ex 61-70)

#### Exercice 61 : Maître du Temps et Priorité (`nice`)

- **Objectif** : Modifier priorité d'ordonnancement
- **Consigne** : Père et fils lancent calcul $10^9$ itérations → fils abaisse priority à 19 → mesurer temps CPU consommé
- **Concepts** : `nice()`, `getpriority()`, `setpriority()`, scheduler Linux

#### Exercice 62 : Isolation par Groupe de Processus (`setpgid`)

- **Objectif** : Regrouper processus pour signaux collectifs
- **Consigne** : 2 fils → deuxième `setpgid()` devient leader nouveau groupe
- **Validation** : Envoyer SIGINT au groupe initial → seul premier fils impacté
- **Concepts** : `setpgid()`, `getpgid()`, Process Group ID

#### Exercice 63 : Clone de `killall` (Recherche par nom)

- **Objectif** : Cibler processus par nom sans connaître PID
- **Consigne** : Parcourir `/proc`, lire `/proc/[PID]/stat` ou `/proc/[PID]/comm` → kill par nom
- **Concepts** : Parsing `/proc`, `opendir()`, `readdir()`, `kill()`

#### Exercice 64 : Moniteur d'utilisation (`getrusage`)

- **Objectif** : Extraire statistiques ultra-précises
- **Consigne** : Père crée fils avec I/O et calcul → wait() → `getrusage(RUSAGE_CHILDREN)` → affiche temps CPU et context switches
- **Concepts** : `getrusage()`, `struct rusage`

#### Exercice 65 : Signaux Temps Réel (Fiabilité)

- **Objectif** : Découvrir signaux POSIX RT fiables (queue)
- **Consigne** : Bloquer SIGRTMIN → envoyer 3 fois depuis Bash → débloquer
- **But** : Handler exécuté 3 fois (vs signaux standards qui fusionneraient)
- **Concepts** : `SIGRTMIN`, signaux en file d'attente (queued signals)

#### Exercice 66 : Interruption de Syscalls (`SA_RESTART`)

- **Objectif** : Gérer appels système bloquants avec signaux
- **Consigne** : read() bloquant → envoyer SIGUSR1 →
  - Config 1 : `read()` échoue avec EINTR
  - Config 2 : `read()` relancé automatiquement (SA_RESTART)
- **Concepts** : `SA_RESTART`, gestion EINTR

#### Exercice 67 : Affinité CPU (`sched_setaffinity`)

- **Objectif** : Forcer exécution sur cœur spécifique
- **Consigne** : `sched_setaffinity()` isoler sur cœur 0 → lancer calcul → vérifier pas migration vers autre cœur
- **Concepts** : `sched_setaffinity()`, `cpu_set_t`, `CPU_ZERO()`, `CPU_SET()`

#### Exercice 68 : Notification de Mort du Parent (`prctl`)

- **Objectif** : S'assurer qu'un fils meurt si père disparaît
- **Consigne** : Fils appelle `prctl(PR_SET_PDEATHSIG, SIGKILL)` → boucle infinie → tuer père
- **Validation** : Fils foudroyé instantanément
- **Concepts** : `prctl()`, `PR_SET_PDEATHSIG`

#### Exercice 69 : Pile de Signal Alternative (`sigaltstack`)

- **Objectif** : Intercepter débordement de pile
- **Consigne** : Allouer pile de secours avec `malloc()` → `sigaltstack()` → `SA_ONSTACK` → provoque récursion infinie
- **But** : Affiche message propre au lieu de crasher
- **Concepts** : `sigaltstack()`, `struct stack_t`, `SA_ONSTACK`

#### Exercice 70 : Gestionnaire de Contexte Fin (`ucontext_t`)

- **Objectif** : Inspecter registres CPU au moment du signal
- **Consigne** : `SA_SIGINFO` pour SIGSEGV → transtypez en `ucontext_t` → affiche REG_RIP (adresse crash sur x86_64)
- **Concepts** : `ucontext_t`, registres machine, débogage post-mortem

---

### 🔹 Bloc D : Isolation Avancée & Limites Système (Ex 71-80)

#### Exercice 71 : Cloisonnement de répertoire (`chroot`)

- **Objectif** : Modifier répertoire racine virtuel
- **Consigne** : Exécuté en root → chroot(`/tmp/jail`) → chdir("/") → tenter ouvrir /etc/passwd
- **But** : Constater l'emprisonnement dans jail
- **Concepts** : `chroot()`, `chdir()`, isolation système de fichiers

#### Exercice 72 : Espion d'état (`/proc/[pid]/stat`)

- **Objectif** : Parser manuellement infos brutes du noyau
- **Consigne** : Lire `/proc/self/stat` → extraire PID, comm, état (R/S/Z/etc.)
- **Concepts** : Système de fichiers `/proc`, parsing texte

#### Exercice 73 : Namespace de Processus (`clone + CLONE_NEWPID`)

- **Objectif** : Créer espace de PID isolé
- **Consigne** : `clone(CLONE_NEWPID)` → fils getpid() retourne 1 (dans son namespace), père voit vrai PID
- **Concepts** : `clone()`, `CLONE_NEWPID`, Namespaces Linux

#### Exercice 74 : Clone de `pgrep` (Filtrage UID)

- **Objectif** : Lister processus par UID utilisateur
- **Consigne** : Parcourir `/proc` → lire `/proc/[PID]/status` (ligne Uid:) → affiche PIDs pour UID cible
- **Concepts** : Parsing `/proc/*/status`

#### Exercice 75 : Attente non-bloquante de signaux (`sigtimedwait`)

- **Objectif** : Récupérer signal de manière synchrone avec timeout
- **Consigne** : Bloquer SIGUSR1 → `sigtimedwait()` 3s timeout → si pas signal → "Temps écoulé"
- **Concepts** : `sigtimedwait()`, `struct timespec`

#### Exercice 76 : Gestion Fils via `pthread_atfork`

- **Objectif** : Sécuriser état pendant fork multithread
- **Consigne** : `pthread_atfork(prepare, parent, child)` → fork() → affiche ordre exécution
- **Concepts** : `pthread_atfork()`, préparation post-duplication

#### Exercice 77 : Limiteur d'enfants (Gestion EAGAIN)

- **Objectif** : Gérer saturation table processus
- **Consigne** : fork() en boucle infinie → intercepter EAGAIN → nettoyer tous enfants
- **Concepts** : `errno`, `EAGAIN`, `RLIMIT_NPROC`

#### Exercice 78 : Changement de Namespace réseau (`unshare`)

- **Objectif** : Isoler pile réseau d'un processus
- **Consigne** : `unshare(CLONE_NEWNET)` → system(`ip link`) → ne voir que lo
- **Validation** : Plus d'accès aux interfaces eth0/wlan0
- **Concepts** : `unshare()`, `CLONE_NEWNET`

#### Exercice 79 : Exécuteur sécurisé avec limites (`prlimit`)

- **Objectif** : Exécuter sous-programme avec limite CPU
- **Consigne** : `prlimit()` → limite 1s CPU → execve(boucle_infinie)
- **Validation** : Processus tué par SIGXCPU après 1s
- **Concepts** : `prlimit()`, `RLIMIT_CPU`, `SIGXCPU`

#### Exercice 80 : Faucheur d'orphelins (`PR_SET_CHILD_SUBREAPER`)

- **Objectif** : Devenir parent adoptif des orphelins de descendance
- **Consigne** : Grand-Père `prctl(PR_SET_CHILD_SUBREAPER, 1)` → crée Père → Père crée Fils → Père meurt → Fils affiche PPID
- **But** : Fils adopté par Grand-Père (pas PID 1 global)
- **Concepts** : `PR_SET_CHILD_SUBREAPER`, architecture avancée

---

## 📖 Module 3 : Communication Inter-Processus (IPC) & Threads - Exercices 81-120

### 🔹 Bloc A : Tubes Anonymes & Nommés (Ex 81-90)

#### Exercice 81 : Tube anonyme basique (`pipe`)

- **Objectif** : Créer canal de communication unidirectionnel
- **Consigne** : Père → écrit "HELLO" dans tube → fils → lit et affiche
- **Concepts** : `pipe()`, `fork()`, fermeture côté inutile

#### Exercice 82 : Bidirectionnelle avec deux tubes

- **Objectif** : Père et fils dialoguent (ping-pong)
- **Consigne** : Père envoie "PING" → fils répond "PONG" → répète 3 fois
- **Concepts** : 2 tubes (père→fils, fils→père), synchronisation

#### Exercice 83 : Redirection tube vers programme

- **Objectif** : Tube vers `grep` ou autre filtre
- **Consigne** : Père pipe → `wc -l`, affiche nombre de mots d'un texte
- **Concepts** : Pipeline Unix, `dup2()` + `execve()`

#### Exercice 84 : FIFO persistante (Tube nommé)

- **Objectif** : Communication entre processus indépendants
- **Consigne** : Lecteur bloque sur `mkfifo("mypipe")` → writer ouvre mypipe → écrit → lecteur affiche
- **Concepts** : `mkfifo()`, `O_NONBLOCK` optionnel

#### Exercice 85 : Serveur FIFO simplifié

- **Objectif** : Serveur mono-client via FIFO
- **Consigne** : Serveur lit commandes (ex: ADD 5 3) → calcule → écrit résultat dans FIFO réponse
- **Concepts** : Parsing de commandes, FIFO duplex (2 tuyaux)

#### Exercice 86 : Perte de données dans tube

- **Objectif** : Comprendre limite de buffer pipe (64 Ko typiquement)
- **Consigne** : Écrire 1 Mo sans lecteur → observe EAGAIN ou blocage
- **Concepts** : Sémantique pipe, buffer fini

#### Exercice 87 : Tube non-bloquant

- **Objectif** : Vérifier disponibilité données sans bloquer
- **Consigne** : `fcntl(O_NONBLOCK)` sur tube → lecture retourne -1 si rien
- **Concepts** : Polling, `select()` préparatoire

#### Exercice 88 : Partage FIFO entre 3 processus

- **Objectif** : Orchestrer plusieurs lecteurs/écrivains
- **Consigne** : Écrivain → FIFO partagée → 2 lecteurs traitent
- **Concepts** : Race conditions, ordre de traitement

#### Exercice 89 : Clone de `tee` (Duplication de flux)

- **Objectif** : Lire tube et écrire simultanément stdout + fichier
- **Consigne** : Implémente tee (divise flux en 2)
- **Concepts** : `dup2()`, redirection multiple

#### Exercice 90 : Gestion de SIGPIPE

- **Objectif** : Écrire dans tube fermé ne crashe pas le programme
- **Consigne** : Ignorer SIGPIPE → écrire dans tube sans lecteur → `write()` retourne -1
- **Concepts** : `signal(SIGPIPE, SIG_IGN)`

---

### 🔹 Bloc B : Mémoire Partagée & Sémaphores (Ex 91-100)

#### Exercice 91 : Mémoire partagée basique (`shmget`)

- **Objectif** : Allouer segment mémoire IPC persistant
- **Consigne** : Créer 4 Ko → attacher → écrire "SHARED" → afficher depuis autre processus
- **Concepts** : `shmget()`, `shmat()`, `shmdt()`, clés IPC

#### Exercice 92 : Producteur-Consommateur via shmem

- **Objectif** : Deux processus synchronisés sur mémoire partagée
- **Consigne** : Producteur → écrit 10 valeurs en boucle → Consommateur → lit → calcule somme
- **Concepts** : Partage mémoire, synchronisation primitives

#### Exercice 93 : Sémaphore binaire (Mutex)

- **Objectif** : Protéger accès exclusif à ressource
- **Consigne** : 2 processus ajoutent 1000 fois +1 à counter (shmem) → avec/sans sémaphore → observer différence
- **Concepts** : `semget()`, `semop()`, `struct sembuf`

#### Exercice 94 : Sémaphore compteur (Ressource pooling)

- **Objectif** : 3 ressources, 5 demandeurs
- **Consigne** : `semctl()` initialise à 3 → processus demandent ressource (P) → utilisent → relâchent (V)
- **Concepts** : Sémaphore compteur, P/V, pooling

#### Exercice 95 : Sémaphore avec timeout (`semtimedop`)

- **Objectif** : Attendre sans bloquer indéfiniment
- **Consigne** : Processo A → wait 3s pour sémaphore → timeout → abandon
- **Concepts** : `semtimedop()`, `EAGAIN`

#### Exercice 96 : Détection deadlock mémoire

- **Objectif** : Identifier et démontrer interblocage
- **Consigne** : 2 processus → chacun veut 2 ressources dans ordre inverse → deadlock
- **Validation** : `ipcs` montre sémaphores bloquées, `ipcrm` nettoie
- **Concepts** : Conditions deadlock, prévention

#### Exercice 97 : Barrière de synchronisation

- **Objectif** : 5 threads attendent tous avant d'avancer
- **Consigne** : Simuler avec sémaphores : 5 arrivent → attendu=5 → tous repartent
- **Concepts** : Synchronisation N-vers-N, barriers

#### Exercice 98 : Clone de `ipcs`

- **Objectif** : Lire fichiers `/proc/sysvipc/` pour status IPC
- **Consigne** : Parser `/proc/sysvipc/shm` → afficher segments, taille, owner
- **Concepts** : `/proc/sysvipc/`, parsing, introspection

#### Exercice 99 : Nettoyage IPC sécurisé

- **Objectif** : Implémenter routine de nettoyage post-utilisation
- **Consigne** : Fonctions `cleanup_shmem()`, `cleanup_semaphore()` → `shmctl(IPC_RMID)`, `semctl(IPC_RMID)`
- **Concepts** : Gestion ressources, prévention fuite IPC

#### Exercice 100 : Partage mémoire avec mmap sur fichier

- **Objectif** : Alternative SysV IPC : utiliser fichier partagé
- **Consigne** : 2 processus `mmap()` même fichier → modifie via mmap → MSYNc → autre lit
- **Concepts** : `mmap()` de fichier, `msync()`, alternative à shmem

---

### 🔹 Bloc C : Pthreads (Ex 101-110)

#### Exercice 101 : Création et jointure thread

- **Objectif** : Paralléliser avec threads légers
- **Consigne** : Main crée 2 threads → affichent "Hello" + TID → main `pthread_join()`
- **Concepts** : `pthread_create()`, `pthread_join()`, `pthread_self()`
- **Compilation** : `-lpthread`

#### Exercice 102 : Argument et retour thread

- **Objectif** : Passer paramètres et récupérer résultat
- **Consigne** : Main crée thread avec arg=42 → thread calcule 42² → retourne via pointeur
- **Concepts** : `void* arg`, `void* retval`, passage par casting

#### Exercice 103 : Mutex pour section critique

- **Objectif** : Protéger accès partagé
- **Consigne** : 10 threads +1 sur compteur global 1000 fois → avec mutex pas de race → sans mutex résultat ≠ 10000
- **Concepts** : `pthread_mutex_t`, `pthread_mutex_lock()`, `pthread_mutex_unlock()`

#### Exercice 104 : Variable condition (Signalisation)

- **Objectif** : Thread producteur signale données prêtes
- **Consigne** : Thread A produit 5 valeurs → Thread B sleep() → `pthread_cond_signal()` → Thread B affiche
- **Concepts** : `pthread_cond_t`, `pthread_cond_wait()`, `pthread_cond_signal()`

#### Exercice 105 : Barrière threads

- **Objectif** : N threads attendent au même point
- **Consigne** : 5 threads avancent indépendamment → barrière → sync → ensemble passent barrière
- **Concepts** : `pthread_barrier_t`, `pthread_barrier_init()`, `pthread_barrier_wait()`

#### Exercice 106 : Détection deadlock threads

- **Objectif** : Démontrer interblocage
- **Consigne** : Thread A prend mutex1 → attend mutex2; Thread B prend mutex2 → attend mutex1
- **Validation** : Tous deux bloqués
- **Concepts** : Ordre d'acquisition, prévention

#### Exercice 107 : Lecteur-Rédacteur (`pthread_rwlock`)

- **Objectif** : Permettre lectures parallèles, écritures exclusives
- **Consigne** : 10 lecteurs + 1 rédacteur → lectures en parallèle, écriture exclusive
- **Concepts** : `pthread_rwlock_t`, rédaction vs lecture

#### Exercice 108 : Annulation de thread (`pthread_cancel`)

- **Objectif** : Arrêter thread de manière contrôlée
- **Consigne** : Thread A loop → après 3s main appelle `pthread_cancel()` → cleanup via cleanup handler
- **Concepts** : `pthread_cancel()`, `pthread_cleanup_push()`, points d'annulation

#### Exercice 109 : Thread-local storage

- **Objectif** : Données privées à chaque thread
- **Consigne** : 3 threads → chacun a sa variable locale (via `__thread`) → modifient indépendamment
- **Concepts** : `__thread`, stockage par thread

#### Exercice 110 : Piscine de threads (Pool)

- **Objectif** : Réutiliser threads pour tâches
- **Consigne** : 3 workers → file d'attente de 10 tâches → distribue et exécute
- **Concepts** : Structure de worker, queue thread-safe, gestion tâches

---

### 🔹 Bloc D : Queue & Sockets basiques (Ex 111-120)

#### Exercice 111 : Message Queue SysV (`msgget`)

- **Objectif** : File de messages entre processus
- **Consigne** : Émetteur envoie 5 messages (type=1) → Récepteur les lit dans l'ordre
- **Concepts** : `msgget()`, `msgsnd()`, `msgrcv()`

#### Exercice 112 : Filtrage par type de message

- **Objectif** : Récupérer messages sélectif par type
- **Consigne** : Envoyer messages type 1,2,3 → recevoir uniquement type 2
- **Concepts** : Masquage messages

#### Exercice 113 : Socket Unix domaine (`AF_UNIX`)

- **Objectif** : Communication entre processus via socket local
- **Consigne** : Serveur bind() → listen() → Client connect() → échange données → close()
- **Concepts** : `socket(AF_UNIX, SOCK_STREAM)`, bind, listen, accept, connect

#### Exercice 114 : Serveur UDP Unix

- **Objectif** : Socket datagram non-connecté
- **Consigne** : Serveur recvfrom() → Client sendto() → échange datagrams
- **Concepts** : `SOCK_DGRAM`, `recvfrom()`, `sendto()`

#### Exercice 115 : Passage de descripteur FD via socket Unix

- **Objectif** : Envoyer descripteur ouvert entre processus
- **Consigne** : Process A ouvre fichier → envoie FD via socket → Process B écrit via FD reçu
- **Concepts** : `sendmsg()`, `recvmsg()`, `CMSG_*` macros, descripteur passing

#### Exercice 116 : Mode non-bloquant socket

- **Objectif** : Socket n'attend pas données
- **Consigne** : `fcntl(O_NONBLOCK)` → `recvfrom()` retourne -1 si rien
- **Concepts** : I/O non-bloquante

#### Exercice 117 : `select()` sur multiples sockets

- **Objectif** : Multiplexer plusieurs connexions
- **Consigne** : Serveur accepte 3 clients → utilise `select()` pour traiter leur données
- **Concepts** : `select()`, `fd_set`, `FD_ZERO()`, `FD_SET()`

#### Exercice 118 : `poll()` comme alternative à select

- **Objectif** : Multiplexing avec poll scalable
- **Consigne** : Même serveur 3 clients → utilise `poll()` au lieu de select
- **Concepts** : `poll()`, `struct pollfd`, meilleure scalabilité

#### Exercice 119 : Mise en file d'attente acceptation (`listen`)

- **Objectif** : Gérer plusieurs connexions en attente
- **Consigne** : `listen(backlog=5)` → 10 clients tentent connexion → serveur accepte graduellement
- **Concepts** : Backlog queue, gestion acceptations

#### Exercice 120 : Serveur concurrent (Multi-client avec fork)

- **Objectif** : Serveur gère clients en parallèle
- **Consigne** : Serveur → `accept()` → `fork()` → fils traite client → père continue accepter
- **Concepts** : Server fork-per-client, gestion signaux SIGCHLD

---

## 📖 Module 4 : Programmation Réseau (Sockets) - Exercices 121-160

### 🔹 Bloc A : Sockets TCP/IP Basiques (Ex 121-135)

#### Exercice 121 : Client TCP simple

- **Objectif** : Se connecter à serveur distant
- **Consigne** : `socket(AF_INET, SOCK_STREAM)` → `connect()` vers 127.0.0.1:9999 → envoi "HELLO"
- **Concepts** : `struct sockaddr_in`, adresses réseau, `htons()`

#### Exercice 122 : Serveur TCP simple

- **Objectif** : Écouter et répondre aux clients
- **Consigne** : Bind 0.0.0.0:9999 → listen → accept → read → send réponse
- **Concepts** : `bind()`, `listen()`, `accept()`, `recv()`

#### Exercice 123 : Echo serveur TCP

- **Objectif** : Rebond fidèle de données client
- **Consigne** : Serveur lit client → renvoie exactement ce qu'il a reçu
- **Concepts** : Boucle read/write, `strlen()`

#### Exercice 124 : Multiplexing TCP avec select

- **Objectif** : Serveur gère multiples clients
- **Consigne** : Serveur main + 2 clients en shell → envoient commands → serveur répond
- **Validation** : Tester avec `nc` ou `telnet`
- **Concepts** : `select()` sur listen socket + client sockets

#### Exercice 125 : Client avec reconnexion automatique

- **Objectif** : Gérer déconnexions
- **Consigne** : Client tente `connect()` → sur -1 retry après 1s → max 5 tentatives
- **Concepts** : Boucle retry, délai exponentiel (optionnel)

#### Exercice 126 : Keepalive TCP

- **Objectif** : Détecter liens morts
- **Consigne** : `setsockopt(SO_KEEPALIVE)` → client maintien lien inactif → vérifier pas timeout réseau
- **Concepts** : `SO_KEEPALIVE`, socket options

#### Exercice 127 : Timeout de socket (`setsockopt` avec timeval)

- **Objectif** : Appels réseau ne bloquent pas indéfiniment
- **Consigne** : `SO_RCVTIMEO` 2s → `recv()` timeout → EAGAIN
- **Concepts** : `struct timeval`, timeouts socket

#### Exercice 128 : Gestion fermeture propre (`shutdown`)

- **Objectif** : Fermer un côté du lien TCP
- **Consigne** : Client → `shutdown(SHUT_WR)` → peut encore lire réponse → `close()`
- **Concepts** : `shutdown()`, SHUT_RD/SHUT_WR/SHUT_RDWR

#### Exercice 129 : Détection Lost Connection

- **Objectif** : Remarquer rupture lien et adapter
- **Consigne** : Server → client se tue → Server tente `send()` → EPIPE → cleanup
- **Concepts** : Gestion SIGPIPE ou vérification retour `send()`

#### Exercice 130 : Buffer circulaire pour serveur

- **Objectif** : Stocker données arrivant en vrac
- **Consigne** : Implémenter ringbuffer → serveur accumule jusqu'à \n → envoie
- **Concepts** : Gestion buffer, parsing ligne

#### Exercice 131 : Protocole simple (Framing)

- **Objectif** : Délimiter messages dans flux TCP
- **Consigne** : Format `[4bytes=length][payload]` → serveur parse et affiche
- **Concepts** : Framing, little-endian/big-endian, `htonl()`

#### Exercice 132 : Compression de données (gzip)

- **Objectif** : Réduire bande passante
- **Consigne** : Client compresse avec zlib → serveur décompresse
- **Compilation** : `-lz`
- **Concepts** : Compression réseau, zlib

#### Exercice 133 : Chiffrement simple (XOR stream)

- **Objectif** : Données non lisibles en clair
- **Consigne** : Client/serveur conviennent clé partagée → XOR avant envoi → déchiffre réception
- **Concepts** : Crypto basique, symétrique

#### Exercice 134 : MITM vulnérable (Challenge pédagogique)

- **Objectif** : Montrer risques sans chiffrement
- **Consigne** : Client → Proxy → Serveur → Proxy affiche messages en clair
- **But** : Sensibiliser à SSL/TLS
- **Concepts** : Proxy transparent, MITM

#### Exercice 135 : Benchmark bande passante

- **Objectif** : Mesurer débit TCP
- **Consigne** : Client envoie 100 MB de données → serveur mesure temps → affiche Mo/s
- **Concepts** : Performance réseau, mesure débit

---

### 🔹 Bloc B : UDP & Datagram (Ex 136-145)

#### Exercice 136 : Client UDP simple

- **Objectif** : Datagram non-connecté
- **Consigne** : Client `sendto()` "HELLO" → Serveur `recvfrom()` → répond
- **Concepts** : `SOCK_DGRAM`, `sendto()`, `recvfrom()`, perte possible

#### Exercice 137 : Broadcast UDP

- **Objectif** : Message à tous sur réseau local
- **Consigne** : `SO_BROADCAST` → `sendto()` vers 255.255.255.255:9999
- **Validation** : Plusieurs serveurs reçoivent
- **Concepts** : Broadcast, adresse spéciale

#### Exercice 138 : Multicast UDP

- **Objectif** : Messages à groupe d'intéressés
- **Consigne** : `IP_ADD_MEMBERSHIP` groupe 224.0.0.1 → envoyer/recevoir multicast
- **Concepts** : `ip_mreq`, multicast groups

#### Exercice 139 : Gestion fragmentation UDP

- **Objectif** : Comprendre limites datagram (< 512B typiquement)
- **Consigne** : Envoyer datagram 1500 bytes → observer fragmentation ou refus
- **Concepts** : MTU, fragmentation IP

#### Exercice 140 : Serveur stateless UDP

- **Objectif** : Serveur DNS-like sans état
- **Consigne** : Reçoit query → calcule réponse → envoie → pas besoin connexion persistante
- **Concepts** : Stateless, scalabilité

#### Exercice 141 : Heartbeat UDP

- **Objectif** : Ping/pong pour vérifier disponibilité
- **Consigne** : Client envoie "PING" chaque 1s → Serveur répond "PONG" → Client détecte absence
- **Concepts** : Keepalive UDP, timeouts

#### Exercice 142 : Protégé contre réordonnnancement UDP

- **Objectif** : UDP n'ordonne pas → ajouter numéro de séquence
- **Consigne** : Client envoie 10 messages numérotés → Serveur détecte dés-ordre
- **Concepts** : Séquencing, préservation ordre

#### Exercice 143 : Détection perte UDP

- **Objectif** : Trouver messages manquants
- **Consigne** : Numéros séquence → serveur voit trou → rapport perte
- **Concepts** : Numérotation, holes detection

#### Exercice 144 : Transmission fiable sur UDP (mini-ARQ)

- **Objectif** : Ajouter acquittement et retry
- **Consigne** : Client envoie → Server ack → Client timeout → retry
- **Concepts** : ARQ, timeout/retry, reliabilité UDP

#### Exercice 145 : Serveur SNTP (Simple NTP)

- **Objectif** : Serveur horaire UDP basique
- **Consigne** : Client demande heure → Serveur envoie timestamp
- **Concepts** : SNTP, conversions temps réseau

---

### 🔹 Bloc C : DNS & Noms (Ex 146-155)

#### Exercice 146 : Résolution DNS synchrone

- **Objectif** : Convertir nom en IP
- **Consigne** : `gethostbyname("google.com")` → affiche IP
- **Concepts** : `struct hostent`, DNS queries
- **Compilation** : `-ldl` éventuellement

#### Exercice 147 : Résolution inverse (IP → Nom)

- **Objectif** : Retrouver nom à partir IP
- **Consigne** : `gethostbyaddr()` sur 8.8.8.8 → affiche "dns.google"
- **Concepts** : Reverse DNS, `gethostbyaddr()`

#### Exercice 148 : `getaddrinfo()` moderne

- **Objectif** : Remplacer gethostby\* déprécié
- **Consigne** : `getaddrinfo("example.com", "80")` → parcourt results → `connect()` première IPv4/IPv6
- **Concepts** : IPv6 support, `struct addrinfo`, portabilité

#### Exercice 149 : Client DNS custom (UDPquery)

- **Objectif** : Parser protocole DNS
- **Consigne** : Construire requête DNS → envoyer vers 8.8.8.8:53 → parser réponse
- **Concepts** : Protocole DNS, byte packing

#### Exercice 150 : Serveur DNS autorité minimale

- **Objectif** : Répondre authorativement pour domaine fictif
- **Consigne** : Query pour "test.local" → répond avec IP 127.0.0.1
- **Concepts** : Records DNS, autorité

#### Exercice 151 : Caching DNS local

- **Objectif** : Mémoriser réponses pour éviter requêtes
- **Consigne** : Client → local cache → lookup → hit → direct return
- **Concepts** : TTL, cache éviction

#### Exercice 152 : `getservbyname()`

- **Objectif** : Convertir nom service en port
- **Consigne** : "http" → 80, "https" → 443
- **Concepts** : Services database, `/etc/services`

#### Exercice 153 : Traduction protocole

- **Objectif** : Convertir nom protocole en numéro
- **Consigne** : `getprotobyname("tcp")` → 6
- **Concepts** : Protocoles, `/etc/protocols`

#### Exercice 154 : Format d'adresse IPv4/IPv6

- **Objectif** : Convertir string ↔ adresse binaire
- **Consigne** : `inet_pton()` "192.168.1.1" → binaire; `inet_ntop()` inverse
- **Concepts** : Network byte order, `inet_pton()`, `inet_ntop()`

#### Exercice 155 : Adressage IPv6

- **Objectif** : Travailler avec IPv6
- **Consigne** : Socket `AF_INET6` → `connect()` vers ::1 (localhost IPv6) → échange données
- **Concepts** : `struct sockaddr_in6`, IPv6 adresses

---

### 🔹 Bloc D : Avancée Réseau (Ex 156-160)

#### Exercice 156 : Raw socket (Niveau IP)

- **Objectif** : Créer paquets IP custom
- **Consigne** : `socket(AF_INET, SOCK_RAW, IPPROTO_TCP)` → construire header TCP → envoyer
- **Remarque** : Nécessite root
- **Concepts** : Raw sockets, headers personnalisés

#### Exercice 157 : Packet sniffer (`SOCK_RAW`)

- **Objectif** : Capturer paquets réseau
- **Consigne** : Raw socket → boucle `recvfrom()` → parser header Ethernet/IP/TCP → afficher
- **Concepts** : Promiscuous mode, packet capture

#### Exercice 158 : Port scanning TCP (Mini-nmap)

- **Objectif** : Vérifier ports ouverts
- **Consigne** : Pour ports 1-1024 → `connect()` timeout court → afficher "OPEN" si connecté
- **Concepts** : Connect scan, timeouts

#### Exercice 159 : Load balancer simple (Round Robin)

- **Objectif** : Distribuer clients entre servers
- **Consigne** : LB accept client → forward vers server1/2/3 alternativement
- **Concepts** : Load balancing, proxy, distribution

#### Exercice 160 : Tunnel TCP (Port forwarding)

- **Objectif** : Rediriger trafic local vers serveur distant
- **Consigne** : Localhost:8888 → forward vers remotehost:80 → client voir réponses comme locales
- **Concepts** : Tunneling, forwarding bidirectionnel

---

## 📖 Module 5 : Administration Système & Bash - Exercices 161-190

### 🔹 Bloc A : Scripts Bash Avancés (Ex 161-175)

#### Exercice 161 : Parser /proc et générer rapport

- **Objectif** : Lire pseudofichiersystème pour stats
- **Consigne** : Afficher CPU usage, mémoire, processus top 3 par CPU
- **Concepts** : Parsing `/proc/stat`, `/proc/meminfo`, manipulation `awk/grep`

#### Exercice 162 : Moniteur de processus

- **Objectif** : Tracker un processus et alerter si disparaît
- **Consigne** : `while true; do ps aux | grep <pid>;` si pas trouvé → email alert / log
- **Concepts** : Polling, alertes, `ps` parsing

#### Exercice 163 : Backup incrémental scriptisé

- **Objectif** : Sauvegarder fichiers modifiés récemment
- **Consigne** : `find . -mtime -1` → tar → gzip → horodater archive
- **Concepts** : `find` options temps, tarball, compression

#### Exercice 164 : Rotation de logs

- **Objectif** : Gérer logs qui grandissent
- **Consigne** : Si `app.log` > 10 MB → mv en `app.log.1`, créer nouveau `app.log`, `gzip app.log.1`
- **Concepts** : Logrotate logic, gestion espace

#### Exercice 165 : Monitoreur charge CPU/RAM

- **Objectif** : Alerter si seuil dépassé
- **Consigne** : Boucle → lire `/proc/loadavg` → si > 2.0 → syslog + email admin
- **Concepts** : `/proc/loadavg`, syslog, alertes

#### Exercice 166 : Gestionnaire de quota disque

- **Objectif** : Vérifier usage quotas par utilisateur
- **Consigne** : Pour chaque home → `du -sh` → comparer quota → warn si dépassé
- **Concepts** : `du`, quotas, alertes

#### Exercice 167 : Orchestrateur de démarrage (Mini-systemd)

- **Objectif** : Lancer services dans ordre de dépendance
- **Consigne** : Service A (dépend B) → Service B → Script lance B d'abord → A après
- **Concepts** : Dépendances, ordering, coordination

#### Exercice 168 : Clone de `cron` simple

- **Objectif** : Planificateur de tâches
- **Consigne** : Lire config `09:00 ./script.sh` → à 9h exécuter script
- **Concepts** : Scheduling, event loop, `at` ou `cron`

#### Exercice 169 : Sync bidirectionnelle (Mini-rsync)

- **Objectif** : Maintenir deux répertoires identiques
- **Consigne** : Comparer listes fichiers → copier manquants/différents de A→B et B→A
- **Concepts** : Rsync logic, checksums, `md5sum`

#### Exercice 170 : Configuration auto-reload

- **Objectif** : Service relue config si fichier change
- **Consigne** : `inotify` sur `app.conf` → si change → HUP signal au processus
- **Concepts** : Config hot reload, inotify + signaux

#### Exercice 171 : Proxy DNS (Forwarder)

- **Objectif** : Serveur DNS local qui forwarde
- **Consigne** : Requête localhost:53 → forwarde 8.8.8.8 → cache → retourne
- **Concepts** : DNS proxy, caching, forwarding

#### Exercice 172 : Firewall iptables scriptisé

- **Objectif** : Automatiser règles pare-feu
- **Consigne** : Script rempli `iptables` rules → `iptables -A INPUT -p tcp --dport 22 -j ACCEPT`, etc.
- **Concepts** : iptables, rules, stateful filtering

#### Exercice 173 : Migration données sécurisée (`rsync` + vérif)

- **Objectif** : Copier données avec vérification checksum
- **Consigne** : `rsync -av --checksum` source → dest → `md5deep` vérif
- **Concepts** : Intégrité données, vérification

#### Exercice 174 : Gestionnaire de secrets (Vault simplifié)

- **Objectif** : Stocker passwords de manière chiffrée
- **Consigne** : Fichier `.secrets` chiffré GPG → script charge et exporte variables
- **Concepts** : GPG, chiffrement, gestion secrets

#### Exercice 175 : Orchestrateur d'upgrades système

- **Objectif** : Appliquer patchs de sécurité automatiquement
- **Consigne** : `apt update && apt upgrade -y && reboot` avec pré-checks et logs
- **Concepts** : Package management, system updates, automation

---

### 🔹 Bloc B : Administration Système C (Ex 176-190)

#### Exercice 176 : Rebooter système (`reboot` syscall)

- **Objectif** : Exécuter reboot depuis C
- **Consigne** : `syscall(SYS_reboot, LINUX_REBOOT_CMD_RESTART)` → système redémarre
- **Remarque** : Nécessite `CAP_SYS_BOOT` capability
- **Concepts** : `reboot()`, capabilities

#### Exercice 177 : Swapspace manager

- **Objectif** : Activer/désactiver swap
- **Consigne** : `swapon("/swapfile")`, `swapoff()` → vérifier via `/proc/swaps`
- **Concepts** : Swap, memory management

#### Exercice 178 : Module kernel loader (`insmod`)

- **Objectif** : Charger module noyau
- **Consigne** : `init_module()` charge `.ko` → `rmmod()` décharge
- **Remarque** : Nécessite root
- **Concepts** : Kernel modules, LKM

#### Exercice 179 : Sys-level cgroups (Resource control)

- **Objectif** : Limiter ressources processus
- **Consigne** : Groupe cgroups v2 → limite CPU 50%, RAM 256MB → process respecte
- **Concepts** : cgroups, resource limits, isolation

#### Exercice 180 : Inspecteur de capabilities (`getcap`)

- **Objectif** : Vérifier permissions fines processus
- **Consigne** : `cap_get_proc()` affiche capabilities actifs
- **Concepts** : Linux capabilities, `CAP_NET_ADMIN`, etc.

#### Exercice 181 : Gestion d'usernamespacesbasique

- **Objectif** : Isoler UIDs entre containers
- **Consigne** : `unshare(CLONE_NEWUSER)` → UID 0 dans namespace != UID global
- **Concepts** : User namespaces, container isolation

#### Exercice 182 : Inspecteur de montages

- **Objectif** : Lire table mountage (/etc/mtab ou /proc/mounts)
- **Consigne** : Parser `/proc/mounts` → afficher tous mounts avec taille
- **Concepts** : `/proc/mounts`, parsing

#### Exercice 183 : Mount/Unmount dynamique

- **Objectif** : Attacher/détacher système fichiers
- **Consigne** : `mount()` tmpfs → créer fichiers → `umount()` → disparaissent
- **Concepts** : `mount()`, `umount()`, virtual filesystems

#### Exercice 184 : Inspecteur de journée kernel (`dmesg`)

- **Objectif** : Lire ring buffer kernel
- **Consigne** : `syslog(SYSLOG_ACTION_READ_ALL)` → affiche dmesg
- **Concepts** : Kernel ring buffer, `dmesg`

#### Exercice 185 : Sysctl dynamic tuning

- **Objectif** : Modifier kernel parameters
- **Consigne** : `/proc/sys/net/ipv4/tcp_max_tw_buckets` modifié via sysctl
- **Concepts** : `/proc/sys`, kernel tuning

#### Exercice 186 : Inspecteur de fichiers ouvert globaux

- **Objectif** : Voir tous FDs du système
- **Consigne** : Scanner `/proc/*/fd` → affiche qui ouvre quoi
- **Concepts** : `/proc/*/fd`, introspection système

#### Exercice 187 : Gestion de CPU affinity système

- **Objectif** : Isoler processus sur cœurs spécifiques
- **Consigne** : Processus A cœur 0, B cœur 1 → vérifier via `numactl` ou `/proc/*/stat`
- **Concepts** : CPU affinity, NUMA, performance

#### Exercice 188 : Journal syslog structuré

- **Objectif** : Envoyer logs vers syslog daemon
- **Consigne** : `openlog()` → `syslog(LOG_INFO, "message")` → log dans `/var/log/syslog`
- **Concepts** : `syslog()`, facilities, severity

#### Exercice 189 : Audit kernel (`auditd`)

- **Objectif** : Logger appels système suspects
- **Consigne** : Configure audit rule → monitore `open()` calls → log dans journal audit
- **Concepts** : Linux Audit Framework, syscall tracing

#### Exercice 190 : Sauveteur de données corrompu (fsck-like)

- **Objectif** : Lire et récupérer fichiers partiels
- **Consigne** : Filesystem endommagé → parcourt inode table → récupère contenus fichiers intacts
- **Concepts** : Structures inode, data recovery

---

## 📖 Module 6 : Programmation Noyau Linux - Exercices 191-250

### 🔹 Bloc A : Introductions Modules Noyau (Ex 191-210)

#### Exercice 191 : Hello World kernel module

- **Objectif** : Premier module chargeable
- **Consigne** : Module simple `init_module()` affiche "Hello Kernel" via `pr_info()` → `insmod`
- **Concepts** : Module basics, `printk()`, dmesg
- **Build** : Makefile avec kernel headers

#### Exercice 192 : Module paramétrable

- **Objectif** : Passer arguments au chargement
- **Consigne** : `module_param(count, int)` → `insmod mod.ko count=42`
- **Concepts** : `module_param()`, modinfo

#### Exercice 193 : Opérations fichier (/dev/mymodule)

- **Objectif** : Interface caractère aux utilisateurs
- **Consigne** : Créer `/dev/mymodule` → `open()`, `read()`, `write()` depuis userspace
- **Concepts** : Character devices, `/dev` interaction

#### Exercice 194 : Handler d'interruption (IRQ)

- **Objectif** : Capturer interruptions matériel
- **Consigne** : `request_irq()` IRQ 1 (keyboard) → handler affiche "Interrupt!"
- **Remarque** : Simulé ou sur vrai matériel lab
- **Concepts** : IRQ handlers, interrupt context

#### Exercice 195 : Timer du noyau (`hrtimer`)

- **Objectif** : Programmer callback périodique
- **Consigne** : Timer 1 seconde → callback affiche "Tick" → après 5 ticks cancel
- **Concepts** : High-resolution timers, kernel callbacks

#### Exercice 196 : Work queue (Deferred work)

- **Objectif** : Lancer code asynchrone du handler
- **Consigne** : IRQ handler → schedule work → work queue affiche message plus tard
- **Concepts** : Work queues, bottom half deferral

#### Exercice 197 : Tasklet

- **Objectif** : Mini-travail sans contexte sommeil
- **Consigne** : `tasklet_schedule()` depuis handler → tasklet s'exécute ASAP
- **Concepts** : Tasklets, atomic context

#### Exercice 198 : Semaphore noyau

- **Objectif** : Synchronisation entre handlers
- **Consigne** : Deux handlers attendez même sémaphore → première signal → 2ème avance
- **Concepts** : Kernel semaphores, synchronization

#### Exercice 199 : Spinlock

- **Objectif** : Protection contre preemption
- **Consigne** : Deux CPUs modifient counter protégé par spinlock
- **Concepts** : Spinlocks, non-sleeping locks

#### Exercice 200 : Read-Write lock

- **Objectif** : Lectures parallèles, écritures exclusives
- **Consigne** : Multiples lecteurs + un écrivain → comportement attendu
- **Concepts** : `rwlock_t`, reader-writer synchronization

#### Exercice 201 : Mutex noyau

- **Objectif** : Lock dormant
- **Consigne** : 2 handlers veulent même mutex → un sleep → autre avance
- **Concepts** : Kernel mutexes, contention

#### Exercice 202 : Allocateur slab cache

- **Objectif** : Allouer mémoire efficacement
- **Consigne** : `kmalloc(256, GFP_KERNEL)` → utiliser → `kfree()` → pas fragmentation
- **Concepts** : Kernel memory allocation, slab allocator

#### Exercice 203 : Klist (Kernel linked list)

- **Objectif** : Structures de données du noyau
- **Consigne** : Créer liste d'éléments via `list_add()` → parcourir avec `list_for_each()`
- **Concepts** : Kernel containers, linked lists

#### Exercice 204 : Hashtable noyau

- **Objectif** : Accès rapide aux données
- **Consigne** : Hash table → inserter/lookup/remove → performances correctes
- **Concepts** : Kernel hash structures

#### Exercice 205 : Device driver simple (platform device)

- **Objectif** : Driver minimal pour device virtuel
- **Consigne** : `platform_driver_register()` → probe/remove callbacks → test via `/dev`
- **Concepts** : Platform drivers, probe model

#### Exercice 206 : PCI device driver

- **Objectif** : Accéder device PCI
- **Consigne** : `pci_register_driver()` → détecte device → map BAR regions
- **Remarque** : Émulé ou lab physique
- **Concepts** : PCI subsystem, BAR, device discovery

#### Exercice 207 : USB device driver

- **Objectif** : Communiquer device USB
- **Consigne** : Module USB driver → `usb_register()` → handle device attached
- **Concepts** : USB subsystem, endpoints

#### Exercice 208 : Sysfs attributes

- **Objectif** : Exposer données kernel dans `/sys`
- **Consigne** : Créer `/sys/module/mymod/parameters/` → lire/écrire depuis userspace
- **Concepts** : Sysfs, ABI kernel, `attribute_group`

#### Exercice 209 : Debugfs pour débogage

- **Objectif** : Interface débogage sans API publique
- **Consigne** : Créer fichier dans `/sys/kernel/debug/` → exposer stats internes
- **Concepts** : Debugfs, admin-friendly debugging

#### Exercice 210 : Uevent notifier (Hotplug)

- **Objectif** : Signaler userspace de changement device
- **Consigne** : Module envoie uevent → udev script réagit
- **Concepts** : Hotplug, uevent, device management

---

### 🔹 Bloc B : Système de Fichiers Noyau (Ex 211-225)

#### Exercice 211 : Inode structures en noyau

- **Objectif** : Comprendre représentation interne
- **Consigne** : Module énumère inode actifs via `iget()` → affiche ino, ref count
- **Concepts** : Inode cache, dentry cache

#### Exercice 212 : VFS (Virtual FileSystem)

- **Objectif** : Abstraction filesystem unifié
- **Consigne** : Module accède fichier via VFS abstractly → même code marche ext4, btrfs, etc.
- **Concepts** : VFS layer, filesystem independence

#### Exercice 213 : Ramfs simple

- **Objectif** : Filesystem en RAM minimal
- **Consigne** : Implémenter FS très simple → créer fichiers → `/proc` les énumère
- **Concepts** : Custom filesystem, inode ops

#### Exercice 214 : Superblock operations

- **Objectif** : Gérer mount/unmount
- **Consigne** : Callbacks pour mount filesystem → init structures → remount → cleanup
- **Concepts** : Superblock ops, mount points

#### Exercice 215 : Inode operations

- **Objectif** : Créer/supprimer/lister entrées
- **Consigne** : `create()`, `unlink()`, `readdir()` implémentés
- **Concepts** : Inode ops, directory operations

#### Exercice 216 : File operations

- **Objectif** : Open/read/write/release
- **Consigne** : `open()`, `read()`, `write()`, `release()` callbacks
- **Concepts** : File ops, userspace I/O

#### Exercice 217 : Buffering et caching

- **Objectif** : Travailler avec page cache
- **Consigne** : Module intègre avec page cache → données persistent
- **Concepts** : Page cache, `address_space`

#### Exercice 218 : Directory entry cache (Dentry)

- **Objectif** : Optimiser path lookup
- **Consigne** : Accès répétés même fichier → dentry hits → rapide
- **Concepts** : Dentry cache, negative dentries

#### Exercice 219 : Quotas de disque

- **Objectif** : Limiter espace par utilisateur
- **Consigne** : Filesystem respecte quotas → write échoue si dépassé
- **Concepts** : Quota system, enforcement

#### Exercice 220 : Extents (Allocation efficace)

- **Objectif** : Allouer blocs contiguës
- **Consigne** : Fichier utilise extents au lieu fragments → meilleure perf
- **Concepts** : Extents, fragmentation, seek performance

#### Exercice 221 : ACLs (Access Control Lists)

- **Objectif** : Permissions fines au-delà Unix triples
- **Consigne** : Filesystem supporte ACLs → `setfacl` fonctionne
- **Concepts** : ACLs, filesystem options

#### Exercice 222 : Journaling (Recovery)

- **Objectif** : Récupération de crash
- **Consigne** : Crash filesystem → journal replay → récupère données
- **Concepts** : Journaling, crash recovery

#### Exercice 223 : Transparent compression

- **Objectif** : Fichiers compressés automatiquement
- **Consigne** : Filesystem compresse writes → transparence utilisateur
- **Concepts** : Compression, tiering

#### Exercice 224 : Encryption (FSCRYPT)

- **Objectif** : Fichiers chiffrés
- **Consigne** : Filesystem intègre avec FSCRYPT → fichiers chiffrés au repos
- **Concepts** : Filesystem encryption, key management

#### Exercice 225 : Clone/Snapshot (CoW)

- **Objectif** : Copy-on-Write efficace
- **Consigne** : Snapshot crée copie logique → modifications indépendantes
- **Concepts** : CoW, snapshots, efficiency

---

### 🔹 Bloc C : Processus & Mémoire Noyau (Ex 226-240)

#### Exercice 226 : Task struct exploration

- **Objectif** : Inspecteur processus du noyau
- **Consigne** : Module enumerate tous `struct task_struct` → affiche PID, comm, state
- **Concepts** : Task structures, process list

#### Exercice 227 : Process état transitions

- **Objectif** : Tracker état exécution
- **Consigne** : Processus RUNNING → INTERRUPTIBLE → STOPPED → monitor via module
- **Concepts** : Process states, scheduler interaction

#### Exercice 228 : Page table walkers

- **Objectif** : Parcourir tables pagination processus
- **Consigne** : Pour processus donné → énumère pages physiques mappées
- **Concepts** : Page tables, MMU, virtual memory

#### Exercice 229 : Memory zones (NUMA aware)

- **Objectif** : Allocation NUMA-aware
- **Consigne** : `alloc_pages_node()` alloue mémoire proche CPU spécifique
- **Concepts** : NUMA, memory topology, `node_to_cpumask`

#### Exercice 230 : Swap analysis

- **Objectif** : Pages en swap vs RAM
- **Consigne** : Module affiche combien pages swappées vs résidentes
- **Concepts** : Swap subsystem, page flags

#### Exercice 231 : Virtual address cohabitation

- **Objectif** : Partage d'espace virtuel
- **Consigne** : Parent/enfant partagent pages de librairie → économie RAM
- **Concepts** : Shared libraries, COW pages

#### Exercice 232 : Hugetlb pages

- **Objectif** : Pages géantes pour perf
- **Consigne** : Alloue 2 MB pages → applications accèdent → TLB misses réduits
- **Concepts** : Hugetlbfs, TLB optimization

#### Exercice 233 : Transparent huge pages (THP)

- **Objectif** : Automatic coalescing
- **Consigne** : Kernel coalisce automatiquement 4 KB pages en 2 MB → perf boost
- **Concepts** : THP, khugepaged, transparent optimization

#### Exercice 234 : Memcg (Memory cgroup) enforcement

- **Objectif** : Limiter RAM par groupe
- **Consigne** : Cgroup limité 256 MB → allocation échoue si dépasse
- **Concepts** : Memory cgroups, memory limits

#### Exercice 235 : OOM killer behavior

- **Objectif** : Contrôler victim selection
- **Consigne** : Système quasi OOM → module prédit victim → intervient
- **Concepts** : OOM killer, oom_score, oom_adj

#### Exercice 236 : Memory hot-add (Hotplug)

- **Objectif** : Ajouter RAM sans reboot
- **Consigne** : Kernel accepte nouvelle RAM zone → module registre nouveau zone
- **Concepts** : Memory hotplug, dynamic memory

#### Exercice 237 : Prefault handling

- **Objectif** : Gérer page faults
- **Consigne** : Page fault → handler décide: alloue, charge swap, ou kill
- **Concepts** : Page faults, fault handlers

#### Exercice 238 : Reverse mapping (rmap)

- **Objectif** : Trouver qui utilise page
- **Consigne** : Page physique donnée → enumere tous processus la mappant
- **Concepts** : Reverse mapping, page_vma_mapped

#### Exercice 239 : KSM (Kernel Samepage Merging)

- **Objectif** : Fusionner pages identiques
- **Consigne** : 10 VMs identiques → KSM détecte pages dup → merge
- **Concepts** : KSM, content-based dedup

#### Exercice 240 : Memory barriers & ordering

- **Objectif** : Synchronisation mémoire multi-CPU
- **Consigne** : Deux CPUs modifient shared data → barriers garantissent order
- **Concepts** : Memory barriers, `smp_wmb()`, `smp_rmb()`

---

### 🔹 Bloc D : Networking & Avancé Noyau (Ex 241-250)

#### Exercice 241 : Network namespace module

- **Objectif** : Créer espace réseau isolé
- **Consigne** : Module crée namespace → isolé interfaces → test via ip netns
- **Concepts** : Network namespaces, netlink

#### Exercice 242 : Custom packet filter (netfilter)

- **Objectif** : Hook packet processing
- **Consigne** : Netfilter hook PREROUTING → log/drop certains paquets
- **Concepts** : Netfilter, packet hooks, iptables integration

#### Exercice 243 : Network socket creation hook

- **Objectif** : Intercepter création socket
- **Consigne** : Hook socket creation → log tout connect attempt
- **Concepts** : Network hooks, LSM

#### Exercice 244 : TCP congestion control module

- **Objectif** : Algorithme custom congestion
- **Consigne** : Module fournit `tcp_cong_ops` custom → kernel utilise
- **Concepts** : TCP congestion, qdisc, algorithm registration

#### Exercice 245 : XDP (eXpress Data Path)

- **Objectif** : Packet processing near hardware
- **Consigne** : XDP program drop paquets UDP port 53 (DNS) → hardware bypass
- **Concepts** : XDP, eBPF, kernel bypass

#### Exercice 246 : eBPF program (via bcc)

- **Objectif** : Efficient in-kernel probes
- **Consigne** : eBPF trace all `open()` syscalls → display
- **Concepts** : eBPF, kprobes, tracepoints

#### Exercice 247 : LSM (Linux Security Module) hook

- **Objectif** : Enforcer politique sécurité
- **Consigne** : LSM hook deny certain capabilities → audit log
- **Concepts** : LSM, security policy, AppArmor/SELinux

#### Exercice 248 : Ftrace tracing

- **Objectif** : Kernel function tracing
- **Consigne** : Trace `vfs_read()` → log appels → analyze performance
- **Concepts** : Ftrace, function graph, latency analysis

#### Exercice 249 : Perf event sampling

- **Objectif** : Performance counter analysis
- **Consigne** : Sample CPU cycles → profile bottleneck function
- **Concepts** : Perf, PMU, sampling

#### Exercice 250 : Synthesis Project - Custom Kernel Module

- **Objectif** : Combiner toutes compétences
- **Consigne** :
  1. Module expose `/dev/myapp` character device
  2. Implémente read/write operations
  3. Déférés travail via work queue
  4. Synchronise avec mutex
  5. Expose stats dans sysfs
  6. Gère hotplug via uevent
  7. Compile avec `-Wall -Wextra -Werror`
  8. `make && insmod myapp.ko && ./test.sh`
- **Validation** : Tout fonctionne, pas WARNING dmesg
- **Concepts** : Module architecture complet, production-ready patterns

---

## 🎓 Organisation & Progression Complète

### **Structure Recommandée**

```
Partie1_IO_40ex/
  ex01/ → ex40/ (chaque dossier: main.c, Makefile, test.sh)

Partie2_Processus_40ex/
  ex41/ → ex80/

Partie3_IPC_Threads_40ex/
  ex81/ → ex120/

Partie4_Sockets_40ex/
  ex121/ → ex160/

Partie5_Admin_Bash_30ex/
  ex161/ → ex190/

Partie6_Kernel_60ex/
  ex191/ → ex250/
```

### **Checkpoints Clés**

| Étape | Exercices | Compétences Acquises         | Durée Est.   |
| ----- | --------- | ---------------------------- | ------------ |
| **1** | 1-40      | I/O Basiques → Avancées      | 4-6 semaines |
| **2** | 41-80     | Processus → Signaux complets | 4-6 semaines |
| **3** | 81-120    | IPC/Threads synchronisés     | 3-4 semaines |
| **4** | 121-160   | Réseau TCP/UDP/DNS           | 4-5 semaines |
| **5** | 161-190   | Bash/Admin système           | 2-3 semaines |
| **6** | 191-250   | Kernel modules avancés       | 6-8 semaines |

**Total estimé** : 6 mois de travail continu (20-25h/semaine)

---

## 📚 Conseils par Module

### **Module 1 (Ex 1-40) : I/O**

- ✅ Débutez sans pression sur les concepts kernel
- ⚠️ Les exercices 21-30 demandent `man` pour syscalls exotiques
- 💡 Créez script test.sh automatisé pour chaque exercice

### **Module 2 (Ex 41-80) : Processus & Signaux**

- ✅ Les signaux (ex48-70) sont le point clé du cours
- ⚠️ Les exercices 71-80 nécessitent souvent `sudo` ou root
- 💡 Testez deadlocks (ex77) en observant `ps aux | grep Z`

### **Module 3 (Ex 81-120) : IPC & Threads**

- ✅ Maîtrisez mutex/semaphore AVANT pthreads
- ⚠️ Race conditions visibles = debugging compliqué
- 💡 Utilisez `valgrind --tool=helgrind` pour détecter races
- 🔍 Ipcrm/ipcs pour inspecter ressources IPC

### **Module 4 (Ex 121-160) : Sockets**

- ✅ Testez avec `nc` (netcat) au lieu de clients custom
- ⚠️ Les firewalls peuvent bloquer ports < 1024 sans root
- 💡 `tcpdump -i lo` pour déboguer protocoles

### **Module 5 (Ex 161-190) : Admin & Bash**

- ✅ Scripts bash doivent être idempotents
- ⚠️ Testez toujours dans VM avant de toucher `/proc/sys`
- 💡 `shellcheck script.sh` pour valider bash

### **Module 6 (Ex 191-250) : Kernel**

- ✅ Compilez avec kernel headers installés
- ⚠️ Les modules mal compilés peuvent planter kernel
- 💡 Testez dans QEMU avant vraie machine
- 🔍 `dmesg | tail -50` pour déboguer modules

---

## 🏆 Objectif Final (Ex 1-250)

À la fin de ce programme de **250 exercices**, vous serez capable de :

✅ **I/O Mastery** : Manipuler fichiers, buffers, mmap, inotify sans abstraction  
✅ **Processus Architecture** : fork(), exec(), signaux, isolation complète  
✅ **Concurrence Fiable** : Pthreads, mutexes, semaphores, deadlock-free  
✅ **Réseau Professionnel** : TCP/UDP/DNS, multiplexing, tunneling  
✅ **Admin System** : Scripts Bash robustes, backups, monitoring  
✅ **Kernel Programming** : Modules, device drivers, hooks système

**Vous êtes maintenant un Expert Linux/Unix !** 🚀

---

## 📖 Ressources Essentielles

- **Man pages** : `man 2 syscall` pour chaque appel système
- **POSIX Standard** : pubs.opengroup.org/onlinepubs/9699919799/
- **Linux Kernel Docs** : kernel.org/doc/html/latest/
- **Advanced Programming in the UNIX Environment** (Stevens/Rago)
- **The Linux Programming Interface** (Michael Kerrisk)
- **Linux Kernel Development** (Robert Love)

---

## 🎯 Bonne chance et bon code !

**N'abandonnez pas sur les modules 3-4, c'est là que ça devient excitant !** 💪
