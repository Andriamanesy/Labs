# 💾 Bases de Données Avancées - Programme Expert

## Vue d'ensemble

Programme complet de **80 exercices** pour maîtriser **SQL avancé, indexing, transactions, et systèmes distribués**.

- **Format** : SQL, Python/C, Makefiles, database tools
- **Progression** : Débutant SQL → Architect database design
- **Durée Estimée** : 12-16 semaines (15-20 ex/semaine)
- **Prérequis** : SQL basics, normalization understanding, modèle relationnel

---

## ⚙️ Setup & Outils Essentiels

### Installation Obligatoire
```bash
# PostgreSQL (meilleur pour learning)
sudo apt-get install postgresql postgresql-contrib pgadmin4

# MySQL/MariaDB
sudo apt-get install mysql-server

# SQLite (lightweight)
sudo apt-get install sqlite3

# Tools
sudo apt-get install dbeaver-ce redis-server
pip install sqlalchemy psycopg2-binary pymongo
```

### Database Clients
```bash
# PostgreSQL
psql -U postgres -d testdb
\d              # List tables
\d+ tablename   # Table details
EXPLAIN ANALYZE query;  # Query plan

# MySQL
mysql -u root -p
DESCRIBE tablename;
EXPLAIN query;

# Redis
redis-cli
```

---

## 🔴 Common Pitfalls par Domaine

### **SQL Queries**
- ❌ SELECT * → inefficient, transmet données inutiles
- ❌ N+1 problem → query dans boucle au lieu JOIN
- ❌ Missing indexes → full table scan
- ❌ Implicit type conversion → index skip
- ✅ **Fix** : EXPLAIN ANALYZE, índices sur foreign keys

### **Transactions & ACID**
- ❌ Phantom reads → transaction isolation trop faible
- ❌ Deadlock → acquérir locks dans ordre inconsistent
- ❌ Uncommitted reads (dirty) → isolation level par défaut
- ✅ **Fix** : SET TRANSACTION ISOLATION LEVEL SERIALIZABLE

### **Indexing Strategy**
- ❌ Index sur chaque colonne → write slowdown
- ❌ Composite index mauvais order → pas utilisé
- ❌ Index sur text column → énorme
- ❌ Missing covering index → bookmark lookup extra
- ✅ **Fix** : ANALYZE table, vérifier index usage

### **Normalization vs Denormalization**
- ❌ Over-normalization → trop de JOINs, perf terrible
- ❌ Under-normalization → duplication, inconsistency
- ❌ Redundant columns → update anomalies
- ✅ **Fix** : 3NF sweet spot pour plupart cas

### **Distributed Databases**
- ❌ Synchronous replication → latency terrible
- ❌ Eventual consistency sans awareness → stale reads
- ❌ Sharding key choice mauvais → hot shards
- ❌ Partition tolerance ignorée → CAP theorem violation
- ✅ **Fix** : Choisir CAP trade-off conscieusement

### **Backup & Recovery**
- ❌ Pas de backups → disaster total
- ❌ Backup pas testé → cannot restore when needed
- ❌ Backup on same disk → lost en panne
- ✅ **Fix** : 3-2-1 rule : 3 copies, 2 media, 1 offsite

---

## ✅ Checklist Validation par Exercice

```
☐ Query works avec expected data
☐ EXPLAIN ANALYZE reviewed
☐ Indexes properly used (Index Scan vs Seq Scan)
☐ Query time < SLA (100ms for reports)
☐ No N+1 queries observed
☐ Transactions handle edge cases (isolation)
☐ Backup/restore tested
☐ Schema normalized properly (3NF)
☐ Comments documenting design decisions
☐ Performance benchmarked vs alternatives
```

---

## 🟥 Module 1 : SQL Avancé (Exercices 1-20)

### Exercice 1 : INNER/LEFT/RIGHT/FULL OUTER JOIN
- **Objectif** : Maîtriser tous types de joins
- **Consigne** : Créer tables Orders, Customers, demonstrate chaque
- **Cas Limites** : NULLs, duplicates dans join keys
- **Performance** : EXPLAIN ANALYZE chaque

### Exercice 2 : Self-Join
- **Objectif** : Table jointe avec elle-même
- **Consigne** : Table Employees (id, manager_id), afficher hierarchy
- **Recursive** : Eventual recursive CTE pour ancestral tree

### Exercice 3 : Subqueries vs CTEs
- **Objectif** : Comparer lisibilité & perf
- **Consigne** : Même logic avec subquery vs WITH clause
- **Trade-off** : CTE plus lisible, parfois less optimized

### Exercice 4 : Window Functions
- **Objectif** : PARTITION BY, ORDER BY, aggregate over windows
- **Consigne** : Ranking, running totals, lag/lead
- **Exemple** : ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary)

### Exercice 5 : Recursive CTEs
- **Objectif** : Traverser hierarchies
- **Consigne** : Organization chart, file system traversal
- **Limite** : Potentiellement infinite recursion → guard

### Exercice 6 : UNION vs UNION ALL
- **Objectif** : Combiner result sets
- **Consigne** : UNION supprime duplicates (slow), ALL keep
- **Cas** : Combining similar queries, append-only workloads

### Exercice 7 : GROUP BY & HAVING
- **Objectif** : Aggregation avancée
- **Consigne** : COUNT(*), SUM(), AVG() avec HAVING filters
- **Piège** : HAVING vs WHERE (WHERE avant GROUP, HAVING après)

### Exercice 8 : CASE Expressions
- **Objectif** : Conditional logic dans SELECT
- **Consigne** : CASE WHEN ... THEN ... ELSE END
- **Usage** : Pivot data, conditional aggregates

### Exercice 9 : String Functions & Pattern Matching
- **Objectif** : Text manipulation (SUBSTRING, LIKE, REGEXP)
- **Consigne** : Parsing semi-structured strings
- **Performance** : LIKE avec % prefix → no index usage

### Exercice 10 : Date/Time Functions
- **Objectif** : Temporal queries (EXTRACT, DATE_TRUNC)
- **Consigne** : Reporting sur périodes, timezone handling
- **Piège** : Daylight saving time, leap seconds

### Exercice 11 : JSON Querying
- **Objectif** : JSON fields as first-class citizens
- **Consigne** : PostgreSQL JSONB operators, path queries
- **Bénéfice** : Flexible schema, no separate NoSQL

### Exercice 12 : Full-Text Search
- **Objectif** : Recherche textuelle optimisée
- **Consigne** : TSVECTOR, GIN index pour documents
- **Perf** : Beaucoup plus vite que LIKE '%text%'

### Exercice 13 : Fuzzy Matching (SOUNDEX, Levenshtein)
- **Objectif** : Approximate string matching
- **Consigne** : Trouver typos, noms similaires
- **PostgreSQL** : `similarity()`, `<->` operator

### Exercice 14 : Materialized Views
- **Objectif** : Pre-computed complex queries
- **Consigne** : MATERIALIZED VIEW vs VIEW (no recompute each time)
- **Trade-off** : Staleness vs query speed

### Exercice 15 : Query Optimization Tricks
- **Objectif** : Réécrire for performance
- **Consigne** : Push predicates down, avoid expensive operations
- **Exemple** : SELECT * JOIN (SELECT *) → SELECT * (conditions prépushées)

### Exercice 16 : Cursor & FETCH
- **Objectif** : Iterate over result set processually
- **Consigne** : DECLARE CURSOR FOR, FETCH from cursor
- **Usage** : Processing large result sets, stored procedures

### Exercice 17 : Common Table Expressions (CTE) Advanced
- **Objectif** : Multiple CTEs, dependencies
- **Consigne** : WITH a AS (...), b AS (...) SELECT
- **Limite** : Mutual recursion not always supported

### Exercice 18 : Aggregation Filters
- **Objectif** : Conditional aggregates
- **Consigne** : `SUM(amount) FILTER (WHERE status='paid')`
- **Avantage** : Plus lisible que CASE expressions

### Exercice 19 : EXPLAIN Deep Dive
- **Objectif** : Interpréter query plans
- **Consigne** : Seq Scan vs Index Scan vs Index-Only Scan
- **Métrics** : Rows estimated vs actual, buffer hits

### Exercice 20 : Query Rewriting Optimization
- **Objectif** : Transformer même logic différemment
- **Consigne** : NOT IN → NOT EXISTS, DISTINCT → GROUP BY
- **Benchmark** : Mesurer timing différences

---

## 🟧 Module 2 : Indexing & Storage (Exercices 21-40)

### Exercice 21 : B-Tree Index Structure
- **Objectif** : Comprendre architecture index
- **Consigne** : Tree balancing, page splits, node size impact
- **Tool** : pgAdmin visualize B-tree graphiquement

### Exercice 22 : Composite Indexes
- **Objectif** : Multi-column indexes
- **Consigne** : CREATE INDEX ON table(col1, col2)
- **Rule** : Equality columns first, range last

### Exercice 23 : Index-Only Scans
- **Objectif** : Index contient all needed data
- **Consigne** : INCLUDE clause (PostgreSQL 11+) pour covering index
- **Bénéfice** : Pas besoin heap access

### Exercice 24 : BRIN Indexes
- **Objectif** : Block Range Index pour gros tables
- **Consigne** : USING BRIN, petit size
- **Usage** : Time-series data, sequential data

### Exercice 25 : Hash Indexes
- **Objectif** : O(1) equality lookup vs B-tree O(log n)
- **Consigne** : CREATE INDEX USING HASH
- **Piège** : Hash pas crashable, no ORDER BY

### Exercice 26 : GiST (Generalized Search Tree)
- **Objectif** : Spatial indexes pour geometries
- **Consigne** : Polygon containment, distance queries
- **Usage** : PostGIS extension

### Exercice 27 : Partial Indexes
- **Objectif** : Index subset of rows
- **Consigne** : CREATE INDEX ON table(...) WHERE condition
- **Bénéfice** : Smaller index, relevant only

### Exercice 28 : Statistics & Auto-Vacuum
- **Objectif** : ANALYZE table, optimizer knowledge
- **Consigne** : Histogram, distinct values, null count
- **Impact** : Query planner utilise pour cost estimation

### Exercice 29 : Index Bloat Detection
- **Objectif** : Fragmentation détection
- **Consigne** : idx_bloat query identify problèmes
- **Fix** : REINDEX TABLE online (pg_repack)

### Exercice 30 : Table Partitioning
- **Objectif** : Horizontal split large table
- **Consigne** : PARTITION BY RANGE/LIST/HASH
- **Bénéfice** : Smaller scans, parallel queries

### Exercice 31 : Column Store Compression
- **Objectif** : Data warehouse optimization
- **Consigne** : BSON/Parquet compression
- **Usage** : OLAP vs OLTP trade-offs

### Exercice 32 : Heap File Organization
- **Objectif** : Tuple storage dans pages
- **Consigne** : Row layout, NULL bitmap, header
- **Tool** : pgAdmin → Tuple Inspector

### Exercice 33 : Write Amplification
- **Objectif** : Cost de writes
- **Consigne** : WAL, journaling, checkpoint impact
- **Measurement** : Disk I/O per logical write

### Exercice 34 : MVCC (Multi-Version Concurrency Control)
- **Objectif** : How PostgreSQL isolation works
- **Consigne** : Version tracking, transaction IDs
- **Benefit** : Readers don't block writers

### Exercice 35 : Vacuum Tuning
- **Objectif** : Dead tuple cleanup
- **Consigne** : AUTOVACUUM parameters (threshold, delay)
- **Trade-off** : Aggressiveness vs CPU cost

### Exercice 36 : Table Bloat Management
- **Objectif** : Reclaim unused space
- **Consigne** : VACUUM FULL, pg_squeeze
- **Downtime** : FULL locks table

### Exercice 37 : Encoding & Collation
- **Objectif** : Character encoding, sorting order
- **Consigne** : UTF-8, locale-aware sorting
- **Piège** : Collation dans index doit match query

### Exercice 38 : Constraint Types & Uniqueness
- **Objectif** : Enforcer data integrity
- **Consigne** : PRIMARY KEY, UNIQUE, CHECK, FOREIGN KEY
- **Cost** : Unique constraint = index automatique

### Exercice 39 : Check Constraints & Domain Types
- **Objectif** : Business rule enforcement
- **Consigne** : CHECK age > 18, CREATE DOMAIN
- **Custom Types** : Domain + constraints

### Exercice 40 : Table Inheritance & Partitioning
- **Objectif** : Logical hierarchy avec inheritance
- **Consigne** : CREATE TABLE ... INHERITS (...) vs PARTITION
- **Difference** : Inheritance pour schema sharing, partitioning pour data)

---

## 🟨 Module 3 : Transactions & Concurrency (Exercices 41-60)

### Exercice 41 : Transaction Isolation Levels
- **Objectif** : READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE
- **Consigne** : Démontrer dirty/nonrepeatable/phantom reads
- **Trade-off** : Isolation vs concurrency

### Exercice 42 : ACID Properties Verification
- **Objectif** : Atomicity, Consistency, Isolation, Durability
- **Consigne** : Test each avec simulations
- **Critical** : All or nothing atomicity

### Exercice 43 : Deadlock Scenarios
- **Objectif** : Identifier & resolve deadlock
- **Consigne** : T1 locks A then B, T2 locks B then A
- **Detection** : Database détecte, abort one, retry

### Exercice 44 : Deadlock Prevention Strategies
- **Objectif** : Acquérir locks dans consistent order
- **Consigne** : Always A before B globally
- **Technique** : Ordered locking pattern

### Exercice 45 : Optimistic vs Pessimistic Locking
- **Objectif** : Concurrency control strategies
- **Consigne** : Version numbers vs explicit locks
- **Usage** : Optimistic for low contention, pessimistic for high

### Exercice 46 : SELECT FOR UPDATE
- **Objectif** : Explicit row locking
- **Consigne** : SELECT ... FOR UPDATE NOWAIT
- **Blocking** : Waits pour concurrent transactions

### Exercice 47 : Row-Level vs Table-Level Locks
- **Objectif** : Granularity trade-offs
- **Consigne** : Smaller locks = better concurrency but more overhead
- **Measurement** : Lock contention per level

### Exercice 48 : Savepoints & Rollback
- **Objectif** : Partial transaction rollback
- **Consigne** : SAVEPOINT sp1, ROLLBACK TO sp1
- **Usage** : Error recovery within transaction

### Exercice 49 : Two-Phase Commit (2PC)
- **Objectif** : Distributed transaction atomicity
- **Consigne** : Prepare phase, commit phase
- **Limitation** : Blocking, slower

### Exercice 50 : Event Sourcing
- **Objectif** : Event-based state management
- **Consigne** : Store immutable events, derive state
- **Benefit** : Audit trail, time-travel queries

### Exercice 51 : Optimistic Concurrency Pattern
- **Objectif** : Conflict detection at commit
- **Consigne** : Read-modify-write avec version check
- **Retry** : Application handles retry logic

### Exercice 52 : Snapshot Isolation
- **Objectif** : Consistent view at snapshot time
- **Consigne** : BEGIN ... ISOLATION LEVEL REPEATABLE READ
- **Phantom Reads** : Still possible in repeatable read

### Exercice 53 : Serializable Isolation via SSI
- **Objectif** : Serializable Snapshot Isolation
- **Consigne** : PostgreSQL 9.1+ serializable predicate locking
- **Detection** : Conflicts detected, transaction aborted

### Exercice 54 : Foreign Key Cascading
- **Objectif** : Reference integrity enforcement
- **Consigne** : ON DELETE CASCADE, ON UPDATE CASCADE
- **Danger** : Cascading deletes peuvent surprise

### Exercice 55 : Logical Clocks (Lamport, Vector)
- **Objectif** : Event ordering in distributed systems
- **Consigne** : Implement lamport clocks for causality
- **Usage** : Determining transaction order

### Exercice 56 : Conflict Resolution Strategies
- **Objectif** : Eventual consistency reconciliation
- **Consigne** : Last-write-wins, custom merge
- **Trade-off** : Consistency vs availability

### Exercice 57 : Epoch-Based Reclamation
- **Objectif** : Garbage collection old versions
- **Consigne** : Epochs mark points no one reading older
- **Technique** : Version management

### Exercice 58 : Replication Lag Impact
- **Objectif** : Asynchronous replication consequences
- **Consigne** : Stale reads from replica, write ordering
- **Measurement** : Replication lag observable

### Exercice 59 : Quorum Reads/Writes
- **Objectif** : Distributed consensus
- **Consigne** : Write to 2/3, read from 2/3 quorum
- **Guarantee** : Overlap guarantees consistency

### Exercice 60 : CRDT (Conflict-free Replicated Data Types)
- **Objectif** : Mergeable data structures
- **Consigne** : G-Counter, OR-Set
- **Benefit** : No coordination for conflicts

---

## 🟩 Module 4 : Distributed Databases (Exercices 61-80)

### Exercice 61 : CAP Theorem Trade-offs
- **Objectif** : Consistency vs Availability vs Partition tolerance
- **Consigne** : Choose 2 of 3, implications
- **Reality** : Network partitions happen, choose C or A

### Exercice 62 : Sharding Strategy
- **Objectif** : Horizontal partitioning across nodes
- **Consigne** : Hash vs range based sharding
- **Problem** : Hot shards if key choice poor

### Exercice 63 : Consistent Hashing
- **Objectif** : Minimal remapping lors scaling
- **Consigne** : Add node → only 1/n keys remapped
- **Implementation** : Ring topology

### Exercice 64 : Replication Topologies
- **Objectif** : Master-slave, multi-master, mesh
- **Consigne** : Trade-offs consistency vs availability
- **Example** : MySQL replication chains

### Exercice 65 : Write-Ahead Logging (WAL)
- **Objectif** : Durability guarantee
- **Consigne** : Log antes changing durable, then apply
- **Recovery** : Replay log après crash

### Exercice 66 : Checkpoints & Recovery
- **Objectif** : Periodic snapshots for faster recovery
- **Consigne** : Balance checkpoint frequency vs recovery time
- **Trade-off** : Latency during checkpoint

### Exercice 67 : Backup Strategies
- **Objectif** : Full vs incremental vs differential
- **Consigne** : RPO/RTO requirements
- **3-2-1 Rule** : 3 copies, 2 media types, 1 offsite

### Exercice 68 : Point-in-Time Recovery (PITR)
- **Objectif** : Restore to any point in past
- **Consigne** : Archive WAL segments, backup + archive
- **Test** : Recovery procedures must be tested

### Exercice 69 : Read Replicas for Scaling
- **Objectif** : Distribute reads geographically
- **Consigne** : Asynchronous replication
- **Issue** : Stale reads, write unavailable if master down

### Exercice 70 : Multi-Master Replication Issues
- **Objectif** : Handle concurrent updates multiple nodes
- **Consigne** : Circular replication, conflict detection
- **Solution** : Vector clocks or custom merge

### Exercice 71 : Failover & Switchover
- **Objectif** : Handling node failure
- **Consigne** : Detect failure, promote replica, update clients
- **Automation** : Tools like Patroni handle

### Exercice 72 : Connection Pooling
- **Objectif** : Reduce connection overhead
- **Consigne** : pgBouncer, ProxySQL for MySQL
- **Pool Parameters** : Min/max size, timeout

### Exercice 73 : Query Routing
- **Objectif** : Smart routing to read replicas
- **Consigne** : Route reads to replicas, writes to master
- **Monitoring** : Lag-aware routing

### Exercice 74 : Cross-Shard Transactions
- **Objectif** : Atomicity across multiple shards
- **Consigne** : 2PC, saga pattern
- **Limitation** : 2PC blocks, saga complex

### Exercice 75 : Distributed Joins
- **Objectif** : Joining data from multiple shards
- **Consigne** : Shuffle join, broadcast join
- **Cost** : Network traffic dominates

### Exercice 76 : Distributed Aggregation
- **Objectif** : Aggregate across shards
- **Consigne** : Two-stage : local aggregate + global combine
- **Example** : SUM, COUNT patterns

### Exercice 77 : Gossip Protocol for Consistency
- **Objectif** : Epidemic dissemination of updates
- **Consigne** : Nodes periodically share state
- **Eventual** : Converges to same state

### Exercice 78 : Anti-Entropy & Merkle Trees
- **Objectif** : Detect & repair inconsistencies
- **Consigne** : Merkle tree hashes subtree contents
- **Detection** : Hash mismatch → repair

### Exercice 79 : Read Repair & Hinted Handoff
- **Objectif** : Fix inconsistencies on-the-fly
- **Consigne** : Read repair updates replicas, hinted handoff retries
- **Conflict** : Use vector clocks for resolution

### Exercice 80 : Distributed Consensus (Raft)
- **Objectif** : Agreement on state across nodes
- **Consigne** : Leader election, log replication
- **Guarantee** : Safety despite failures

---

## 📚 Ressources Essentielles

- **"Designing Data-Intensive Applications"** (Kleppmann) - BEST BOOK
- **"Database Internals"** (Petrov) - Deep technical
- **PostgreSQL Docs** - Official reference
- **"Use The Index, Luke"** - Index optimization
- **"DDIA Paper Summaries"** - Academic papers explained
- **TPC Benchmarks** - Performance standards

---

## 🎯 Timeline Réaliste

| Module | Ex | Semaines | Focus |
|--------|----|---------| ------|
| **1 - SQL** | 1-20 | 2-3 | Query writing |
| **2 - Indexing** | 21-40 | 3-4 | Performance tuning |
| **3 - Transactions** | 41-60 | 3-4 | Concurrency |
| **4 - Distributed** | 61-80 | 2.5-3.5 | Scaling |

**Total : 12-16 semaines intensive**

---

## 🏆 Expert Database Architect

Après 80 exercices, vous pouvez :
✅ Design scalable database schemas
✅ Optimize queries dramatically
✅ Manage transactions correctly
✅ Build distributed databases
✅ Handle failure scenarios
✅ Achieve ACID or eventual consistency consciously

**Vous êtes maintenant Database Expert !** 🚀
