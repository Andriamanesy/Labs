# 🔧 Architecture Informatique & Assembleur - Programme Expert

## Vue d'ensemble

Programme complet de **100 exercices** pour maîtriser **architecture CPU, mémoire, et compilation bas-niveau**.

- **Format** : Assembleur x86-64, C inline assembly, Makefile, debugging tools
- **Progression** : Débutant → Expert hardware optimization
- **Durée Estimée** : 12-16 semaines (20-25 ex/semaine)
- **Prérequis** : C solide, pointeurs, bitwise operations

---

## ⚙️ Setup & Outils Essentiels

### Installation Obligatoire
```bash
# Assembleur & debugging
sudo apt-get install nasm gdb binutils
sudo apt-get install intel-vtune-profiler llvm

# Performance analysis
sudo apt-get install linux-tools-generic
sudo apt-get install perf

# Disassembly tools
sudo apt-get install objdump readelf

# Visualization
pip install roofline-toolkit
```

### Key Performance Tools
```bash
# Voir les instructions CPU générées
objdump -d ./a.out | grep -A 20 main

# Mesurer cycles précis
perf stat ./exe

# Tracer appels système & instructions
strace -c ./exe
ltrace -c ./exe

# Cache misses
perf stat -e cache-references,cache-misses ./exe

# Flamegraph génération
perf record --call-graph=dwarf ./exe
perf script | stackcollapse-perf.pl > out.folded
flamegraph.pl out.folded > graph.svg
```

---

## 🔴 Common Pitfalls par Domaine

### **Assembleur x86-64**
- ❌ Confusion AT&T vs Intel syntax → erreurs compilation
- ❌ Oublier caller-saved vs callee-saved registers → corruption
- ❌ Misalign stack (doit être 16-byte) → crash mystérieux
- ❌ Inline assembly sans constraints → compiler reorder instructions
- ✅ **Fix** : Utiliser `-masm=intel`, consulter ABI AMD64

### **Cache Optimization**
- ❌ Accès mémoire random → cache thrashing
- ❌ False sharing → multiple CPUs sur mêmes 64-byte lines
- ❌ Ignorer L1/L2/L3 sizes → mauvaise strategy
- ✅ **Fix** : `perf stat -e LLC-load-misses` pour détecter

### **Branch Prediction**
- ❌ Branches imprévisibles → pipeline flush coûteux
- ❌ Ignorer locality → long jumps loin du code
- ✅ **Fix** : `perf stat -e branch-misses`

### **Memory Model**
- ❌ Oublier instruction barriers → race conditions subtiles
- ❌ Aliasing violations → compiler optimizes away critical code
- ✅ **Fix** : Utiliser `std::atomic` ou `volatile` consciemment

---

## ✅ Checklist Validation par Exercice

```
☐ Code compile sans warnings : gcc -Wall -Wextra -O2
☐ Pas de instructions inutiles : objdump verification
☐ Performance mesurée : perf stat
☐ Cache efficiency validée : perf cache-misses < 5%
☐ Pas de false sharing (multithread)
☐ Branch misses < 2% (perf stat)
☐ Memory alignment correct (16-byte stack)
☐ ABI AMD64 respected (argument passing)
☐ Documenté avec explications
☐ Comparé version C vs assembleur
```

---

## 🟥 Module 1 : Bits & Numbers (Exercices 1-15)

### Exercice 1 : Bit Manipulation Basique
- **Objectif** : Manipuler bits individuels
- **Consigne** : Set/clear/toggle/test bit n dans entier
- **Temps Est.** : 20 min
- **Concepts** : Bitwise ops, shifts, masks
- **Cas Limites** : n=0, n=31 (32-bit), n=63 (64-bit)

### Exercice 2 : Population Count (Hamming Weight)
- **Objectif** : Compter bits à 1 dans nombre
- **Consigne** : `popcount(0b101101)` → 4
- **Contraint** : Optimisé en O(1) ou O(log n)
- **Techniques** : 
  - Brute force O(n)
  - Brian Kernighan O(k) où k=nombre bits
  - Lookup table O(1)
  - SIMD instructions

### Exercice 3 : Reverse Bits
- **Objectif** : Inverser ordre bits
- **Consigne** : `0b1001` → `0b1001` (palindrome), `0b10` → `0b01`
- **Optimisé** : O(log n) avec bit manipulation

### Exercice 4 : Detect Power of Two
- **Objectif** : Vérifier si nombre = 2^k
- **Consigne** : 8 → true, 6 → false
- **Astuce** : `n & (n-1) == 0` pour n > 0

### Exercice 5 : Find Single Number (XOR trick)
- **Objectif** : Array avec doublons sauf un, le trouver
- **Consigne** : `[1,1,2,2,3]` → 3
- **Technique** : XOR properties (a^a=0, a^0=a)

### Exercice 6 : Bit Reversal avec Lookup Table
- **Objectif** : Accélérer reverse bits avec cache
- **Consigne** : Precompute 256 entries, use pour 64-bit
- **Performance** : <10 cycles vs brute force 40+ cycles

### Exercice 7 : Gray Code
- **Objectif** : Binary ↔ Gray code conversion
- **Consigne** : `gray(7) = 6 (0b111 → 0b101)`
- **Application** : Error detection, rotary encoders

### Exercice 8 : Find Highest Set Bit
- **Objectif** : Position du bit 1 le plus haut
- **Consigne** : `0b1000` → position 3
- **Optimisé** : O(log n) ou une instruction CPU

### Exercice 9 : Bitwise Rotation
- **Objectif** : Rotate left/right d'un nombre
- **Consigne** : `rotl(0b0011, 2) → 0b1100`
- **Cpu** : Utiliser `rol`, `ror` instructions

### Exercice 10 : Parity Check
- **Objectif** : Déterminer parité (XOR tous bits)
- **Consigne** : `0b1110` → odd (3 bits), `0b1100` → even
- **Usage** : Error detection, checksums

### Exercice 11 : Byte Order (Endianness)
- **Objectif** : Convertir little-endian ↔ big-endian
- **Consigne** : `0x12345678` → `0x78563412`
- **Détection** : Comment savoir système endianness ?

### Exercice 12 : Hamming Distance
- **Objectif** : Nombre de bits différents entre deux nombres
- **Consigne** : Hamming(1, 4) = 2 (`0b001` vs `0b100`)
- **Technique** : XOR puis popcount

### Exercice 13 : Find Missing Number
- **Objectif** : Array 0..n-1 avec un manquant
- **Consigne** : `[0,1,3]` → 2 manquant
- **Contraint** : O(1) space
- **Technique** : XOR ou somme

### Exercice 14 : Two Sum with Bitmask
- **Objectif** : Trouver deux nombres avec sum=target
- **Consigne** : Array = [2,5,5,11], target=10 → indices [1,2]
- **Optimisé** : Bitmask DP pour petit range

### Exercice 15 : Majority Element
- **Objectif** : Élément apparaissant > n/2 fois
- **Consigne** : `[3,2,3]` → 3
- **Technique** : Boyer-Moore majority vote

---

## 🟧 Module 2 : x86-64 Assembleur (Exercices 16-40)

### Exercice 16 : Hello World en Assembleur Pur
- **Objectif** : First assembly program
- **Consigne** : Imprimer "Hello" avec syscall write
- **Syntax** : AT&T ou Intel (préférer Intel)
- **Assemble** : `nasm -f elf64 hello.asm -o hello.o`

### Exercice 17 : Calling Convention (System V AMD64 ABI)
- **Objectif** : Respecter convention d'appel
- **Consigne** : 
  - Arguments : RDI, RSI, RDX, RCX, R8, R9 (puis stack)
  - Return : RAX, RDX (64-bit pair)
  - Preserved : RBP, RBX, R12-R15, RSP

### Exercice 18 : Function Prologue & Epilogue
- **Objectif** : Entry/exit function correct
- **Consigne** :
  ```asm
  push rbp           ; Save old base pointer
  mov rbp, rsp       ; New base pointer
  sub rsp, 16        ; Allocate local variables
  ; ... function body ...
  add rsp, 16        ; Deallocate
  pop rbp            ; Restore
  ret
  ```

### Exercice 19 : Simple Addition Function
- **Objectif** : `int add(int a, int b)` en assembleur
- **Consigne** : RDI + RSI, retourner RAX
- **Test** : From C, appeler fonction asm

### Exercice 20 : Loop & Counter
- **Objectif** : Boucle de 0 à 99
- **Consigne** : Somme des carrés
- **Technique** : RCX counter, loop instruction

### Exercice 21 : Conditional Jumps (cmp & jne)
- **Objectif** : Branching conditionnel
- **Consigne** : Compare deux arguments, retourner max
- **Flags** : CF, ZF, OF, SF utilisés par cmp

### Exercice 22 : SIMD Intrinsics (SSE/AVX)
- **Objectif** : Vectorized operations
- **Consigne** : `_mm256_add_epi32()` ajouter 8 ints parallèles
- **Perf** : 8x accélération vs scalar

### Exercice 23 : Inline Assembly en C
- **Objectif** : Inline `__asm__` dans C
- **Consigne** :
  ```c
  int result;
  __asm__("add %2, %0" : "=r"(result) : "0"(a), "r"(b));
  ```
- **Constraints** : "r" (register), "m" (memory), "=r" (output)

### Exercice 24 : Memory Addressing Modes
- **Objectif** : Toutes formes d'adressage
- **Modes** :
  - Direct : `mov eax, [0x1000]`
  - Register indirect : `mov eax, [rdi]`
  - Indexed : `mov eax, [rdi + 8]`
  - Scaled : `mov eax, [rdi + rsi*4]`
  - RIP-relative : `mov eax, [rel symbol]`

### Exercice 25 : Array Access Optimization
- **Objectif** : Summing array en assembleur rapide
- **Consigne** : Minimiser instructions, prefetch
- **Technique** : Loop unrolling, SIMD

### Exercice 26 : Branch Prediction Friendly Loop
- **Objectif** : Éviter mispredictions
- **Consigne** : Boucle prédictible vs imprévisible
- **Mesure** : perf stat -e branch-misses

### Exercice 27 : Cache-Oblivious Transpose
- **Objectif** : Transposer matrice sans cache thrashing
- **Consigne** : Accès memory-local vs random
- **Technique** : Divide-and-conquer recursion

### Exercice 28 : Cache Line Alignment
- **Objectif** : Aligner data sur 64-byte boundaries
- **Consigne** : `__attribute__((aligned(64)))`
- **Bénéfice** : Éviter false sharing multithread

### Exercice 29 : Atomic Operations
- **Objectif** : lock prefix pour atomicité
- **Consigne** : `lock add [rsi], rax`
- **Garantie** : Opération indivisible

### Exercice 30 : Memory Barriers
- **Objectif** : Synchronisation multi-CPU
- **Consigne** : `mfence`, `lfence`, `sfence`
- **Usage** : Guarantee memory ordering

### Exercice 31-40 : Advanced (Floating Point, CPUID, Performance Counters)

---

## 🟨 Module 3 : Memory Hierarchy (Exercices 41-60)

### Exercice 41 : Measure Cache Latency
- **Objectif** : Empiriquement déterminer L1/L2/L3 latencies
- **Technique** : Pointer chasing avec timing
- **Résultat** : L1=4 cycles, L2=11, L3=40, RAM=200+

### Exercice 42 : Cache Line Associativity
- **Objectif** : Exploiter/éviter associativity conflicts
- **Consigne** : Array accesses conflict → cache misses
- **Fix** : Interleave avec padding

### Exercice 43 : Prefetching Manual
- **Objectif** : Hinter CPU pour data venir
- **Consigne** : `_mm_prefetch(ptr, _MM_HINT_T0)`
- **Technique** : Prefetch next data avant utilisation

### Exercice 44 : TLB (Translation Lookaside Buffer)
- **Objectif** : Réduire TLB misses
- **Consigne** : Gros arrays → huge pages améliore
- **Technique** : `madvise(MADV_HUGEPAGE)`

### Exercice 45 : Memory Bandwidth Optimization
- **Objectif** : Mesurer et atteindre peak bandwidth
- **Consigne** : STREAM benchmark
- **Limitation** : CPU physique → roofline model

### Exercice 46 : False Sharing Detection
- **Objectif** : Multiples threads sur mêmes cache line
- **Consigne** : Deux threads modifient adjacent ints
- **Fix** : Padding ou `thread_local`

### Exercice 47 : NUMA Awareness
- **Objectif** : Non-Uniform Memory Access optimization
- **Consigne** : Allouer mémoire local CPU
- **Technique** : `numa_alloc_onnode(size, node)`

### Exercice 48 : Roofline Model Analysis
- **Objectif** : Analyser peak performance possible
- **Consigne** : Ratio compute/bandwidth vs algorithme
- **Déduction** : Si memory-bound vs compute-bound

### Exercice 49 : Speculative Execution
- **Objectif** : Comprendre Spectre/Meltdown
- **Consigne** : Démontrer speculative window
- **Mitigation** : Barriers, retpoline

### Exercice 50 : Memory-Efficient Data Structure
- **Objectif** : Minimiser cache footprint
- **Consigne** : B-tree vs binary tree cache behavior

---

## 🟩 Module 4 : Compilation & Optimization (Exercices 51-70)

### Exercice 51 : Compiler Explorer (Godbolt)
- **Objectif** : Visualiser assembly généré
- **Consigne** : Simple C function → objdump equivalently
- **Outil** : godbolt.org

### Exercice 52 : Optimization Levels Impact
- **Objectif** : Comparer -O0 vs -O2 vs -O3
- **Consigne** : Mêmes C code → différentes outputs
- **Mesure** : Size, performance, correctness

### Exercice 53 : Dead Code Elimination
- **Objectif** : Compiler supprime code inutile
- **Consigne** : Unused variables → gone
- **Trick** : Forcer compiler garder via `volatile`

### Exercice 54 : Loop Unrolling
- **Objectif** : Compiler déplie boucles
- **Consigne** : `-funroll-loops` ou pragma
- **Trade-off** : Vitesse vs size

### Exercice 55 : Inlining
- **Objectif** : Function calls → inlined code
- **Consigne** : `inline` hint, `-finline-functions`
- **Bénéfice** : Pas call overhead

### Exercice 56 : Branch Prediction Optimization
- **Objectif** : Compiler réordonne code
- **Consigne** : Likely/unlikely branches
- **Pragma** : `__builtin_expect(cond, 1)`

### Exercice 57 : Vectorization Auto
- **Objectif** : Compiler génère SIMD automatique
- **Consigne** : `-O3 -march=native`
- **Condition** : Boucles régulières, pas aliasing

### Exercice 58 : Link-Time Optimization (LTO)
- **Objectif** : Compiler optimise across translation units
- **Consigne** : `-flto` flag
- **Bénéfice** : Inlining across files, dead code removal

### Exercice 59 : Profile-Guided Optimization (PGO)
- **Objectif** : Compiler utilise branch frequency data
- **Consigne** : Compile avec `-fprofile-generate`, run, `-fprofile-use`
- **Bénéfice** : Better branch prediction + ordering

### Exercice 60 : Alias Analysis & Restrict Pointers
- **Objectif** : Compiler assume pointers non-overlapping
- **Consigne** : `int * restrict` keyword
- **Bénéfice** : More aggressive optimizations

---

## 🟦 Module 5 : Performance Profiling (Exercices 61-80)

### Exercice 61 : Perf Stat Basics
- **Objectif** : Mesurer cycles, instructions, cache misses
- **Consigne** : `perf stat ./exe`
- **Interprétation** : IPC (Instructions Per Cycle), CPI

### Exercice 62 : Flamegraph Generation
- **Objectif** : Visualiser call stack CPU usage
- **Consigne** : perf → stackcollapse → flamegraph.pl
- **Usage** : Identifier hotspots

### Exercice 63 : Cache Profiling
- **Objectif** : Déterminer L1/L2/L3 misses par fonction
- **Consigne** : `perf stat -e cache-references,cache-misses`
- **Target** : < 1% misses pour bien-optimisé

### Exercice 64 : Instruction Profiling
- **Objectif** : Quelles instructions dominent runtime
- **Consigne** : `perf record -e instructions`
- **Analysis** : Vérifier utilise good instructions

### Exercice 65 : Latency vs Throughput
- **Objectif** : Mesurer latency + throughput operations
- **Consigne** : Dépend instruction, CPU generation
- **Exemple** : ADD latency=1, throughput=4/cycle

### Exercice 66 : Dependency Chain Analysis
- **Objectif** : Identifier bottleneck dependencies
- **Consigne** : Longue chaîne opérations dépendantes
- **Fix** : Paralléliser instructions indépendantes

### Exercice 67 : Roofline Benchmarking
- **Objectif** : Mesurer compute vs memory performance
- **Consigne** : Tracer algorithm sur roofline model
- **Déduction** : Dominant bottleneck?

### Exercice 68 : Micro-benchmarking
- **Objectif** : Mesurer très petit code snippets
- **Consigne** : Éviter noise (caches, OS jitter)
- **Technique** : Répéter 1M fois, warm caches

### Exercice 69 : Power Consumption Profiling
- **Objectif** : Identifier energy hogs
- **Consigne** : RAPL counters (Intel) ou dmclock
- **Trade-off** : Power vs performance

### Exercice 70 : System-Wide Profiling
- **Objectif** : Profile application + kernel
- **Consigne** : Flamegraph includes kernel
- **Usage** : Identifier unexpected syscalls

---

## 🟪 Module 6 : Advanced Topics (Exercices 71-100)

### Exercice 71-75 : Floating Point Architecture
- IEEE 754, precision, rounding, NaN/Inf handling

### Exercice 76-80 : CPUID & CPU Detection
- Identify CPU features, SSE/AVX support, optimize accordingly

### Exercice 81-85 : Vectorization Techniques
- SIMD patterns, gather/scatter, transpose for SIMD

### Exercice 86-90 : Memory Security
- ASLR bypass techniques, buffer overflow mitigations

### Exercice 91-95 : Concurrency Bottlenecks
- Lock contention analysis, compare-and-swap scaling

### Exercice 96-100 : Hardware Transactional Memory
- TSX (Transactional Synchronization Extensions), fallback handling

---

## 📚 Ressources Essentielles

- **"Computer Architecture: A Quantitative Approach"** (Hennessy & Patterson)
- **"Intel 64 Manual"** (3000+ pages, inévitable)
- **"What Every Programmer Should Know About Memory"** (Drepper)
- **godbolt.org** - Compiler Explorer online
- **agner.org** - CPU instruction latencies bible
- **wikichip.org** - CPU microarchitecture details

---

## 🎯 Timeline Réaliste

| Module | Ex | Semaines | Focus |
|--------|----|---------| ------|
| **1 - Bits** | 1-15 | 1.5 | Fondations |
| **2 - ASM** | 16-40 | 3-4 | x86-64 basics |
| **3 - Memory** | 41-60 | 2.5-3 | Cache optimization |
| **4 - Compilation** | 61-70 | 2 | Compiler knowledge |
| **5 - Profiling** | 71-80 | 2 | Performance measurement |
| **6 - Advanced** | 81-100 | 2-3 | Specialization |

**Total : 12-16 semaines intensive**

---

## 🏆 Expert Status

Après 100 exercices, vous pouvez :
✅ Lire & écrire assembleur x86-64 confortablement
✅ Optimiser code pour hardware specifique
✅ Profile et identifier bottlenecks précisément
✅ Understand compiler optimizations
✅ Achieve near-peak performance

**Vous êtes maintenant Hardware Expert !** 🚀
