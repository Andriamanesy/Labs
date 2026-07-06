# 🔄 Distributed Systems - Programme Expert

## Vue d'ensemble

Programme complet de **80 exercices** pour maîtriser **consensus algorithms, eventual consistency, event sourcing**.

- **Format** : Go/C++/Python, distributed system tools
- **Progression** : Débutant → Distributed systems architect
- **Durée Estimée** : 12-16 semaines (15-20 ex/semaine)
- **Prérequis** : Networking, databases, concurrency basics

---

## ⚙️ Setup & Outils Essentiels

### Installation
```bash
# Testing & visualization tools
pip install networkx simpy

# Consensus implementations
go get github.com/etcd-io/etcd

# Message brokers
sudo apt-get install rabbitmq-server
sudo apt-get install apache-kafka

# Distributed trace
pip install jaeger-client

# Simulation framework
pip install mininet
```

---

## 🟥 Module 1 : Consensus & Agreement (Exercices 1-20)

### Exercice 1 : Two Generals Problem
- **Objectif** : Understand impossible consensus with unreliable channels
- **Consigne** : Analyze why two generals cannot reliably agree
- **Lesson** : Fundamental impossibility result

### Exercice 2 : Byzantine Generals Problem
- **Objectif** : Agreement despite malicious nodes
- **Consigne** : 3f+1 nodes needed for f traitors
- **Insight** : Consensus harder with Byzantine faults

### Exercice 3 : Consensus Impossibility (FLP)
- **Objectif** : Fischer-Lynch-Paterson impossibility
- **Theorem** : Deterministic consensus impossible with async + 1 failure
- **Implication** : Real systems must be partially synchronous

### Exercice 4 : Paxos Consensus Algorithm
- **Objectif** : Classic consensus for crashfaults
- **Phases** : Prepare → Accept → Learn
- **Guarantee** : Safety despite failures

### Exercice 5 : Multi-Paxos
- **Objectif** : Extend Paxos to replicate log
- **Consigne** : Multiple instances of Paxos
- **Result** : Distributed state machine replication

### Exercice 6 : Raft Consensus Algorithm
- **Objectif** : Simpler, more understandable than Paxos
- **Consigne** : Leader-based, log replication
- **Implementation** : Used in etcd, Consul

### Exercice 7 : Raft Leader Election
- **Objectif** : Dynamic leader selection
- **Consigne** : Timeout-based election, term numbers
- **Safety** : Prevent split-brain via quorum

### Exercice 8 : Raft Log Replication
- **Objectif** : Replicate state machine across cluster
- **Consigne** : AppendEntries RPC, heartbeats
- **Durability** : Persist before committing

### Exercice 9 : Raft Persistence & Recovery
- **Objectif** : Recover from crashes
- **State** : currentTerm, votedFor, log on disk
- **Recovery** : Restore from persistent state

### Exercice 10 : Membership Changes in Raft
- **Objectif** : Add/remove nodes dynamically
- **Challenge** : Avoid split-brain during transition
- **Technique** : Joint consensus (overlapping majorities)

### Exercice 11 : Quorum Consistency
- **Objectif** : Guarantee data consistency
- **Write Quorum** : w nodes must acknowledge
- **Read Quorum** : r nodes must respond
- **Overlap** : w + r > N ensures consistency

### Exercice 12 : Vector Clocks
- **Objectif** : Track causality in distributed system
- **Consigne** : Each process maintains vector of timestamps
- **Usage** : Detect concurrent vs causally ordered events

### Exercice 13 : Lamport Timestamps
- **Objectif** : Total ordering of events
- **Consigne** : Simple counter incremented on each event
- **Limitation** : Doesn't capture causality

### Exercice 14 : Hybrid Logical Clocks
- **Objectif** : Combine physical + logical time
- **Benefit** : Causality like vector clocks, single number
- **Usage** : Cloud databases (CockroachDB)

### Exercice 15 : Eventual Consistency
- **Objectif** : Accept temporary inconsistency
- **Model** : All replicas eventually converge
- **Guarantee** : Weaker than strong consistency but more available

### Exercice 16 : Causal Consistency
- **Objectif** : Respect causality while eventual
- **Consigne** : If A happened before B, all see A before B
- **Implementation** : Vector clocks or causal histories

### Exercice 17 : Session Guarantees
- **Objectif** : Consistency for single client
- **Guarantees** : Read-your-writes, monotonic reads, etc.
- **Implementation** : Track client context

### Exercice 18 : CRDT (Conflict-free Replicated Data Types)
- **Objectif** : Automatic merging without coordination
- **Types** : G-Counter, OR-Set, LWW-Register
- **Benefit** : Offline-first, network-partition resilient

### Exercice 19 : Gossip Protocol
- **Objectif** : Epidemic information dissemination
- **Consigne** : Nodes randomly share state
- **Convergence** : O(log n) rounds for full propagation

### Exercice 20 : Merkle Trees for Anti-Entropy
- **Objectif** : Efficient inconsistency detection
- **Consigne** : Hash tree identifies diverged subtrees
- **Repair** : Only sync different parts

---

## 🟧 Module 2 : Replication & Durability (Exercices 21-40)

### Exercice 21 : Primary-Backup Replication
- **Objectif** : Single writer, multiple readers
- **Consigne** : All writes go to primary, replicate to backups
- **Failover** : Promote backup if primary fails

### Exercice 22 : Multi-Master Replication
- **Objectif** : Multiple nodes accept writes
- **Challenge** : Conflict resolution required
- **Usage** : Geographic distribution, high availability

### Exercice 23 : Replication Lag
- **Objectif** : Asynchronous replication consequences
- **Consigne** : Reads from replica may be stale
- **Mitigation** : Read from primary for consistency, accept lag elsewhere

### Exercice 24 : Write-Ahead Logging (WAL)
- **Objectif** : Durability guarantee
- **Consigne** : Log change before applying
- **Recovery** : Replay log after crash

### Exercice 25 : Checkpoint & Snapshot
- **Objectif** : Periodic state snapshots
- **Benefit** : Faster recovery than replaying entire log
- **Trade-off** : Checkpoint latency vs recovery speed

### Exercice 26 : Snapshotting for Replication
- **Objectif** : Send consistent snapshot to new replica
- **Consigne** : Snapshot + deltas after snapshot
- **Consistency** : Snapshot must be from known point

### Exercice 27 : Binlog-based Replication
- **Objectif** : MySQL-style replication
- **Consigne** : Primary writes binary log, replicas read
- **Issue** : Binlog rotation, position tracking

### Exercice 28 : Row vs Statement Replication
- **Objectif** : What to log in binlog
- **Statement** : Log SQL statement (compact, deterministic issues)
- **Row** : Log actual row changes (always correct)

### Exercice 29 : GTID (Global Transaction ID)
- **Objectif** : Track transactions across cluster
- **Benefit** : Know which transactions applied, failover safety
- **Usage** : MySQL 5.6+

### Exercice 30 : Semi-Synchronous Replication
- **Objectif** : Balance between async (fast) and sync (safe)
- **Consigne** : Primary waits for 1 replica ACK
- **Trade-off** : Slight latency for durability

### Exercice 31 : Cascade vs Star Replication Topology
- **Objectif** : How replicas are connected
- **Cascade** : A→B→C (reduces primary load, adds latency)
- **Star** : All replicas from primary (primary load, low latency)

### Exercice 32 : Parallel Replication
- **Objectif** : Apply replica changes in parallel
- **Consigne** : Group commits by key to parallelize
- **Challenge** : Maintain ordering within key

### Exercice 33 : Data Sharding & Replication
- **Objectif** : Each shard replicated separately
- **Consigne** : Shard 1 → [primary, replica], Shard 2 → [primary, replica]
- **Complexity** : Manage multiple replication chains

### Exercice 34 : Backup Verification & Testing
- **Objectif** : Ensure backups are restorable
- **Test** : Restore from backup, verify consistency
- **Cadence** : Test regularly, not just on disaster

### Exercice 35 : Point-in-Time Recovery (PITR)
- **Objectif** : Restore to any timestamp
- **Requirement** : Backup + WAL archives
- **Challenge** : Finding correct stop point

### Exercice 36 : Incremental Backups
- **Objectif** : Only backup changed data
- **Benefit** : Faster, less storage
- **Tool** : Backup retention policies

### Exercice 37 : Distributed Backup
- **Objectif** : Replicate backups across sites
- **Consigne** : 3-2-1 rule (3 copies, 2 media, 1 offsite)
- **Recovery** : Retrieve from offsite if datacenter lost

### Exercice 38 : Backup Encryption
- **Objectif** : Encrypt backups for security
- **Consigne** : AES-256, rotate keys
- **Risk** : Lost keys = lost backups

### Exercice 39 : Backup Compression
- **Objectif** : Reduce backup size
- **Trade-off** : CPU for backup vs storage
- **Tool** : gzip, zstd compression

### Exercice 40 : Disaster Recovery Planning
- **Objectif** : RTO/RPO metrics
- **RTO** : Recovery Time Objective (how fast to be back)
- **RPO** : Recovery Point Objective (max acceptable data loss)

---

## 🟨 Module 3 : Distributed Transactions (Exercices 41-60)

### Exercice 41 : Two-Phase Commit (2PC)
- **Objectif** : Atomicity across multiple databases
- **Phases** : Prepare → Vote → Commit
- **Issue** : Blocking, not partition tolerant

### Exercice 42 : 2PC Failure Scenarios
- **Objectif** : Handle coordinator/participant crashes
- **Timeout** : If no decision after timeout, abort
- **Recovery** : Logs help with recovery

### Exercice 43 : Saga Pattern (Choreography)
- **Objectif** : Distributed transactions without 2PC
- **Consigne** : Events trigger next service's transaction
- **Advantage** : No blocking, partition tolerant

### Exercice 44 : Saga Pattern (Orchestration)
- **Objectif** : Saga orchestrator coordinates services
- **Consigne** : Saga manager directs each step
- **Compensation** : Rollback via compensating transactions

### Exercice 45 : Distributed Transaction Isolation
- **Objectif** : Isolation across independent databases
- **Challenge** : Isolation levels not coordinated
- **Consigne** : Accept weaker isolation or use sagas

### Exercice 46 : Event Sourcing
- **Objectif** : Event-based state management
- **Consigne** : Store immutable events, derive current state
- **Benefit** : Complete audit trail, time-travel queries

### Exercice 47 : CQRS (Command Query Responsibility Segregation)
- **Objectif** : Separate write & read models
- **Consigne** : Events update write model, async project to read model
- **Benefit** : Optimize write/read independently

### Exercice 48 : Event Store Implementation
- **Objectif** : Efficient immutable event storage
- **Consigne** : Append-only log, snapshotting
- **Query** : Efficient temporal queries

### Exercice 49 : Idempotency in Distributed Systems
- **Objectif** : Safely handle duplicate requests
- **Consigne** : Idempotency key prevents duplicates
- **Example** : Deduplication window of N seconds

### Exercice 50 : Deduplication Strategies
- **Objectif** : Detect duplicate messages
- **Techniques** : Sequence numbers, request ID caching
- **Window** : How long to remember requests

### Exercice 51 : Outbox Pattern
- **Objectif** : Atomic writes + event publishing
- **Consigne** : Single transaction writes both to DB & outbox
- **Processing** : Outbox processor publishes events

### Exercice 52 : Dead Letter Queues
- **Objectif** : Handle message processing failures
- **Consigne** : Retry, then move to DLQ
- **Monitoring** : Alert on DLQ growth

### Exercice 53 : Exactly-Once Semantics
- **Objectif** : Guarantee message processed exactly once
- **Consigne** : Combine idempotency + deduplication
- **Cost** : More complex than at-least-once

### Exercice 54 : At-Least-Once vs At-Most-Once
- **Objectif** : Choose delivery guarantee
- **At-Least-Once** : Retries possible, idempotency needed
- **At-Most-Once** : No retries, may lose messages

### Exercice 55 : Transactional Outbox
- **Objectif** : Publish messages atomically with state change
- **Database** : Update state + insert outbox record in same transaction
- **Processor** : Read outbox, publish, mark as sent

### Exercice 56 : Compensating Transactions
- **Objectif** : Undo failed saga steps
- **Consigne** : Each forward transaction has reverse
- **Example** : Debit account ← Credit account

### Exercice 57 : Long-Running Sagas
- **Objectif** : Multi-step business processes
- **Consigne** : May span minutes/hours
- **State** : Saga state machine tracks progress

### Exercice 58 : Timeouts in Distributed Transactions
- **Objectif** : Detect hanging operations
- **Timeout** : Max time for step to complete
- **Action** : Compensate or timeout-specific retry

### Exercice 59 : Distributed Lock Coordination
- **Objectif** : Shared locks across processes
- **Tool** : Zookeeper, etcd, Consul
- **Usage** : Prevent concurrent execution

### Exercice 60 : Lease-Based Locking
- **Objectif** : Time-limited locks with renewal
- **Benefit** : Automatic release if holder dies
- **Renewal** : Holder must refresh periodically

---

## 🟩 Module 4 : Distributed Patterns (Exercices 61-80)

### Exercice 61 : Service Discovery
- **Objectif** : Find service endpoints dynamically
- **Tool** : Consul, Kubernetes DNS, Eureka
- **Health Check** : Only healthy services listed

### Exercice 62 : Load Balancing Strategies
- **Objectif** : Distribute requests
- **Strategies** : Round-robin, least connections, weighted
- **Session Affinity** : Sticky sessions for stateful

### Exercice 63 : Circuit Breaker Pattern
- **Objectif** : Prevent cascading failures
- **Consigne** : Open circuit → fail fast, closed → normal
- **Half-Open** : Test if service recovered

### Exercice 64 : Bulkhead Pattern
- **Objectif** : Isolate resources
- **Consigne** : Thread pools, connection pools per service
- **Failure** : One service failure doesn't affect others

### Exercice 65 : Retry Logic with Backoff
- **Objectif** : Graceful retry
- **Exponential Backoff** : Increase delay between retries
- **Jitter** : Randomize to prevent thundering herd

### Exercice 66 : Rate Limiting
- **Objectif** : Control request rate
- **Algorithm** : Token bucket, sliding window
- **Usage** : API quotas, DoS protection

### Exercice 67 : Request Tracing
- **Objectif** : Track requests across services
- **Tool** : Jaeger, Zipkin, DataDog
- **Benefit** : Debug distributed issues

### Exercice 68 : Distributed Tracing Headers
- **Objectif** : Propagate trace context
- **Format** : OpenTelemetry, W3C Trace Context
- **Header** : Pass trace-id through service calls

### Exercice 69 : Correlation IDs
- **Objectif** : Link related logs across services
- **Consigne** : Generate unique ID, pass through calls
- **Logging** : Include ID in every log entry

### Exercice 70 : Metrics & Observability
- **Objectif** : Monitor distributed system health
- **Metrics** : Latency, error rates, throughput
- **Tool** : Prometheus, Grafana

### Exercice 71 : Alerting on Distributed Metrics
- **Objectif** : Proactive incident detection
- **Rules** : Alert on threshold violations
- **Escalation** : Page oncall if critical

### Exercice 72 : Testing Distributed Systems
- **Objectif** : Chaos engineering
- **Chaos Experiments** : Kill node, drop packets, latency injection
- **Tool** : Gremlin, Pumba, chaos-mesh

### Exercice 73 : Network Partitions
- **Objectif** : Handle network splits
- **CAP Theorem** : Choose consistency or availability
- **Detection** : Heartbeat timeouts

### Exercice 74 : Split-Brain Scenarios
- **Objectif** : Prevent two independent clusters
- **Solution** : Quorum requirement for operation
- **Example** : etcd requires majority of nodes

### Exercice 75 : Failure Modes & Scenarios
- **Objectif** : Classify failures
- **Crash** : Process dies
- **Timeout** : No response (maybe crashed, maybe slow)
- **Byzantine** : Malicious behavior

### Exercice 76 : Monotonic Consistency
- **Objectif** : Avoid reading older data
- **Guarantee** : Reads always move forward in time
- **Implementation** : Track read position per client

### Exercice 77 : Consistency Levels Trade-offs
- **Objectif** : Choose consistency vs latency
- **Strong** : Always correct, highest latency
- **Weak** : Fast, but stale reads possible
- **Eventual** : Fast, eventually consistent

### Exercice 78 : Distributed Cache Coherence
- **Objectif** : Keep caches in sync
- **Invalidation** : Notify other caches of changes
- **TTL** : Time-based cache expiration

### Exercice 79 : Distributed Locking Gotchas
- **Objectif** : Avoid lock-holding issues
- **GC pause** : Process pauses → lock held but dead
- **Clock skew** : System time jumps → timing issues

### Exercice 80 : Building Reliable Distributed Systems
- **Consigne** : Design exercise combining concepts
- **System** : Multi-service, handles failures, observable
- **Quality** : High availability, disaster recovery, monitoring

---

## 📚 Ressources Essentielles

- **"Designing Data-Intensive Applications"** (Kleppmann) - ESSENTIAL
- **"Building Microservices"** (Newman)
- **"The Art of Computer Systems Performance Analysis"**
- **Papers** : Paxos, Raft, Google Bigtable
- **DistSys University** - Academic resources

---

## 🎯 Timeline Réaliste

| Module | Ex | Semaines |
|--------|----|---------| 
| **1 - Consensus** | 1-20 | 3-4 |
| **2 - Replication** | 21-40 | 3-4 |
| **3 - Transactions** | 41-60 | 3-4 |
| **4 - Patterns** | 61-80 | 2.5-3.5 |

**Total : 12-16 semaines**

---

## 🏆 Distributed Systems Expert

Après 80 exercices, vous pouvez :
✅ Design consensus systems
✅ Build reliable distributed databases
✅ Handle failure scenarios
✅ Implement sagas & event sourcing
✅ Scale systems to global scale

**Vous êtes maintenant Distributed Systems Expert !** 🚀
