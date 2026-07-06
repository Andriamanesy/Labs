# 🌐 Network Engineering - Programme Expert

## Vue d'ensemble

Programme complet de **100 exercices** pour maîtriser **OSI model, routing, network security, performance**.

- **Format** : Wireshark, tcpdump, GNS3, network simulators
- **Progression** : Débutant networking → Network architect
- **Durée Estimée** : 14-18 semaines (15-20 ex/semaine)
- **Prérequis** : Binary/hex, basic programming, OS fundamentals

---

## ⚙️ Setup & Outils Essentiels

### Installation
```bash
# Network analysis
sudo apt-get install wireshark tcpdump nmap iperf3
pip install scapy dpkt

# Routing & simulation
sudo apt-get install quagga bird2

# GNS3 network emulator
snap install gns3

# Packet crafting
sudo apt-get install arpspoof dsniff

# Performance testing
sudo apt-get install mtr ping traceroute

# Advanced tools
sudo apt-get install ettercap hydra masscan
```

---

## 🟥 Layer 1-2 : Physical & Data Link (Exercices 1-15)

### Exercice 1 : Electrical Signals & Modulation
- **Objectif** : Physical signal representation
- **Consigne** : Manchester, PSK, QAM modulation
- **DSL/Fiber** : Analog signal carries digital data

### Exercice 2 : Ethernet Frame Structure
- **Objectif** : Understand MAC frames
- **Consigne** : Preamble, destination/source MAC, type, payload, FCS
- **FCS** : CRC detects bit errors

### Exercice 3 : MAC Addresses & ARP
- **Objectif** : Layer 2 addressing
- **Consigne** : 48-bit MAC, OUI (vendor prefix)
- **ARP** : Resolve IP to MAC

### Exercice 4 : ARP Cache Poisoning
- **Objectif** : Security vulnerability
- **Attack** : Spoof ARP replies to intercept traffic
- **Defense** : Gratuitous ARP validation, VLAN isolation

### Exercice 5 : Switches & VLANs
- **Objectif** : Layer 2 switching
- **Consigne** : MAC learning, VLAN segmentation
- **Trunk** : Multiple VLANs on single link

### Exercice 6 : Spanning Tree Protocol (STP)
- **Objectif** : Loop prevention in switched networks
- **BPDU** : Bridge Protocol Data Unit election
- **Root Bridge** : Central reference point

### Exercice 7 : Link Aggregation (LAG)
- **Objectif** : Combine multiple links for bandwidth
- **Consigne** : LACP static/dynamic bonding
- **Failover** : Automatic if link down

### Exercice 8 : Collision & CSMA/CD
- **Objectif** : Half-duplex Ethernet behavior
- **Consigne** : Carrier sense, backoff on collision
- **Modern** : Full-duplex, no collisions

### Exercice 9 : MTU & Path MTU Discovery
- **Objectif** : Maximum Transmission Unit implications
- **Consigne** : 1500 bytes typical, fragmenting vs PMTUD
- **Issue** : ICMP blocking breaks PMTUD

### Exercice 10 : Wireless 802.11
- **Objectif** : WiFi fundamentals
- **Consigne** : SSID, channels, BSSID
- **Bands** : 2.4GHz (interference), 5GHz (distance)

### Exercice 11 : WiFi Security (WEP/WPA/WPA3)
- **Objectif** : Evolution of WiFi encryption
- **WEP** : ❌ Broken
- **WPA2** : ✅ Current standard
- **WPA3** : ✅ Newer, better protection

### Exercice 12 : MAC Flooding Attack
- **Objectif** : Switch memory exhaustion
- **Attack** : Flood with fake MAC addresses
- **Result** : Switch enters failopen mode, floods all ports

### Exercice 13 : Port Security
- **Objectif** : Limit MACs per port
- **Consigne** : Max MAC addresses, violation action
- **Defense** : Against MAC flooding

### Exercice 14 : DHCP Snooping
- **Objectif** : Prevent rogue DHCP servers
- **Consigne** : Whitelist trusted DHCP ports
- **Security** : Block malicious DHCP replies

### Exercice 15 : Power over Ethernet (PoE)
- **Objectif** : Power + data on single cable
- **Consigne** : Wattage detection, high-power devices
- **Usage** : IP phones, access points, cameras

---

## 🟧 Layer 3 : Network (Exercices 16-40)

### Exercice 16 : IP Addressing & Subnetting
- **Objectif** : Classless addressing (CIDR)
- **Consigne** : /24 = 256 addresses, subnet mask
- **Calculation** : Network, broadcast, usable range

### Exercice 17 : IPv6 Fundamentals
- **Objectif** : 128-bit addresses, modern IP
- **Consigne** : 2001:db8::/32 format, link-local addresses
- **Benefits** : No NAT needed, huge address space

### Exercice 18 : NAT (Network Address Translation)
- **Objectif** : Rewrite IPs for translation
- **Types** : Static (1:1), Dynamic (many:few), PAT (port-based)
- **Issue** : Breaks P2P, IPsec, some applications

### Exercice 19 : ICMP & Ping
- **Objectif** : Diagnostic protocol
- **Consigne** : Echo request/reply, TTL
- **Abuse** : Ping of death, smurf attacks

### Exercice 20 : Traceroute (TTL expiration)
- **Objectif** : Trace path to destination
- **Consigne** : Decrement TTL, record ICMP Time Exceeded
- **Result** : List of hops to target

### Exercice 21 : Routing Basics
- **Objectif** : Forwarding decisions
- **Consigne** : Routing table, longest prefix match
- **Gateway** : Next hop IP/interface

### Exercice 22 : Static vs Dynamic Routing
- **Objectif** : Manual vs automatic routing
- **Static** : Admin configures, scalable for small networks
- **Dynamic** : Protocols adapt to topology changes

### Exercice 23 : RIP (Routing Information Protocol)
- **Objectif** : Oldest dynamic routing protocol
- **Metric** : Hop count (max 15)
- **Limitation** : Slow convergence, limited scale

### Exercice 24 : OSPF (Open Shortest Path First)
- **Objectif** : Link-state routing
- **Metric** : Cost (inverse bandwidth)
- **Area** : Hierarchical network design

### Exercice 25 : BGP (Border Gateway Protocol)
- **Objectif** : Internet routing between ASes
- **Consigne** : AS numbers, peer relationships
- **Attributes** : AS-PATH, local preference, MED

### Exercice 26 : Route Summarization
- **Objectif** : Aggregate multiple routes
- **Consigne** : 10.1.0.0/24 + 10.2.0.0/24 → 10.0.0.0/15
- **Benefit** : Smaller routing tables

### Exercice 27 : Default Routes & Gateways
- **Objectif** : 0.0.0.0/0 catch-all
- **Consigne** : Last resort for unknown destinations
- **Usage** : Corporate networks, ISP edge routers

### Exercice 28 : Equal-Cost Multipath (ECMP)
- **Objectif** : Load balance over equal-cost routes
- **Consigne** : Hash based on flow (source IP+port, dest IP+port)
- **Usage** : Link aggregation, bandwidth utilization

### Exercice 29 : Policy-Based Routing (PBR)
- **Objectif** : Route based on more than destination
- **Consigne** : Match source IP, protocol, QoS marking
- **Usage** : Traffic engineering, VPN failover

### Exercice 30 : Multicast & IGMP
- **Objectif** : One-to-many communication
- **IGMP** : Group membership protocol
- **Usage** : IPTV, video streaming, online games

### Exercice 31 : Routing Loops & Count-to-Infinity
- **Objectif** : Prevent infinite routing
- **RIP** : Max hop count = 15 (prevents loops)
- **OSPF** : Avoids via SPF algorithm

### Exercice 32 : Split Horizon & Poison Reverse
- **Objectif** : Loop prevention techniques
- **Split Horizon** : Don't send route back out incoming interface
- **Poison Reverse** : Send with metric=infinity

### Exercice 33 : CIDR & Supernetting
- **Objectif** : Aggregate address blocks
- **Consigne** : Combine smaller blocks into larger
- **BGP** : Route aggregation reduces table size

### Exercice 34 : VLANs Across Routers
- **Objectif** : Inter-VLAN routing
- **Router-on-a-Stick** : Single interface with subinterfaces
- **Consigne** : Each VLAN needs separate subnet

### Exercice 35 : MPLS (Multiprotocol Label Switching)
- **Objectif** : Label-based forwarding
- **LSP** : Label-switched path
- **Usage** : Traffic engineering, fast failover

### Exercice 36 : Segment Routing (SR)
- **Objectif** : Modern replacement for MPLS complexity
- **Consigne** : Segment list in packet header
- **Benefit** : Simpler, stateless

### Exercice 37 : ARP Resolution Timing
- **Objectif** : How ARP caching works
- **TTL** : Typical ARP cache timeout
- **Gratuitous ARP** : Unsolicited announcement

### Exercice 38 : DNS-based Routing
- **Objectif** : GeoDNS, load balancing
- **Consigne** : Different A records based on query source
- **Usage** : CDN, global load balancing

### Exercice 39 : Route Flapping & Dampening
- **Objectif** : Prevent unstable routes
- **BGP Dampening** : Suppress frequently changing routes
- **Metric** : Route stability penalty

### Exercice 40 : Graceful Shutdown & Maintenance
- **Objectif** : Remove router without traffic loss
- **Technique** : Reduce BGP local preference
- **Drain** : Move traffic to other nodes

---

## 🟩 Layer 4 : Transport (Exercices 41-60)

### Exercice 41 : TCP 3-Way Handshake
- **Objectif** : Connection establishment
- **Consigne** : SYN → SYN-ACK → ACK
- **Timing** : RTT latency introduced

### Exercice 42 : TCP Window Size & Flow Control
- **Objectif** : Prevent receiver buffer overflow
- **Consigne** : Advertised window, sliding window mechanism
- **Scaling** : TCP window scale option (>64KB)

### Exercice 43 : TCP Congestion Control
- **Objectif** : AIMD, slow start
- **Consigne** : Increase window until loss detected
- **Algorithms** : Reno, BIC, CUBIC, BBR

### Exercice 44 : TCP Retransmission & Timeout
- **Objectif** : Handle lost packets
- **RTO** : Retransmission timeout (adaptive)
- **Backoff** : Exponential backoff on repeated loss

### Exercice 45 : TCP Out-of-Order Delivery
- **Objectif** : Packet reordering
- **Consigne** : Sequence numbers detect, hold until in-order
- **SACK** : Selective Acknowledgments for efficient recovery

### Exercice 46 : UDP & Unreliability
- **Objectif** : Best-effort delivery
- **Consigne** : No ACKs, no retransmission
- **Usage** : Real-time (video, gaming, DNS)

### Exercice 47 : Port Scanning
- **Objectif** : Discover open ports
- **Consigne** : Nmap scan types (TCP, UDP, SYN)
- **Stealth** : FIN, null, Xmas scans

### Exercice 48 : SYN Flood Attack
- **Objectif** : DoS via half-open connections
- **Attack** : Attacker spoofs source IP, server exhausted
- **Defense** : SYN cookies, connection limits

### Exercice 49 : TCP Keepalives
- **Objectif** : Detect dead connections
- **Consigne** : Send periodic ACK with no data
- **Timeout** : Close if no response after N probes

### Exercice 50 : QUIC Protocol
- **Objectif** : Modern replacement for TCP/TLS
- **Consigne** : UDP-based, faster handshake
- **HTTP/3** : Built on QUIC

### Exercice 51 : Connection Multiplexing
- **Objectif** : Multiple streams over one connection
- **HTTP/2** : SPDY inspiration, binary framing
- **Benefit** : Single slow connection shared

### Exercice 52 : Head-of-Line Blocking
- **Objectif** : Packet loss impact in HTTP/1.1
- **Consigne** : Single request per connection sequentially
- **Solution** : Multiple connections (pipelining) or HTTP/2

### Exercice 53 : Nagle Algorithm
- **Objectif** : Buffer small packets
- **Consigne** : Wait for ACK of previous before sending small packet
- **Issue** : Latency (disable for interactive apps)

### Exercice 54 : TCP Timestamps
- **Objectif** : Protection against wrapped sequence numbers
- **PAWS** : Protect Against Wrapped Sequence numbers
- **Usage** : Long-lived connections

### Exercice 55 : ECN (Explicit Congestion Notification)
- **Objectif** : Mark packets instead of dropping
- **Benefit** : Faster reaction to congestion
- **Adoption** : Limited due to network box issues

### Exercice 56 : SCTP (Stream Control Transmission Protocol)
- **Objectif** : Message-oriented alternative to TCP
- **Consigne** : Multi-streaming, multi-homing
- **Usage** : Telecom (SS7)

### Exercice 57 : Connection Pooling & Reuse
- **Objectif** : Avoid connection overhead
- **Keep-Alive** : HTTP persistent connections
- **Multiplexing** : HTTP/2, QUIC share connections

### Exercice 58 : Bandwidth Efficiency
- **Objectif** : Minimize header overhead
- **Consigne** : TCP header = 20+ bytes, data dependent
- **Ratio** : Higher for bulk transfers, worse for messages

### Exercice 59 : Zero-Copy Techniques
- **Objectif** : Efficient data transfer
- **Sendfile** : Kernel handles copy (no user-space overhead)
- **RDMA** : Network card copies directly to memory

### Exercice 60 : Session Layer Concerns
- **Objectif** : Connection management above transport
- **Consigne** : Session establishment, maintenance, termination
- **SSL/TLS** : Sits between transport & application

---

## 🟨 Layer 5-7 : Session/Presentation/Application (Exercices 61-85)

### Exercice 61 : SSL/TLS Handshake
- **Objectif** : Secure connection establishment
- **Consigne** : Client hello → server hello → key exchange → finished
- **Versions** : TLS 1.2 (current), TLS 1.3 (modern)

### Exercice 62 : Certificate Validation
- **Objectif** : Verify server identity
- **Chain** : Root CA → Intermediate → Server cert
- **Validation** : Signature, domain match, expiration

### Exercice 63 : Perfect Forward Secrecy (PFS)
- **Objectif** : Session key not compromised if private key stolen
- **ECDHE** : Ephemeral key exchange for each session
- **Benefit** : Old sessions stay secret

### Exercice 64 : HSTS (HTTP Strict Transport Security)
- **Objectif** : Force HTTPS
- **Consigne** : HSTS header instructs browser
- **Preload List** : Browsers remember for months

### Exercice 65 : DNS Security (DNSSEC)
- **Objectif** : Authenticate DNS responses
- **Consigne** : Sign DNS records with DNSSEC
- **Chain** : Root key anchors chain of trust

### Exercice 66 : DNS over HTTPS (DoH) & DNSSEC
- **Objectif** : Encrypt DNS queries
- **Consigne** : HTTPS for privacy
- **Benefit** : ISP can't see what you're querying

### Exercice 67 : HTTP/1.1 vs HTTP/2 vs HTTP/3
- **Objectif** : Protocol evolution
- **HTTP/1.1** : Text-based, pipelining issues
- **HTTP/2** : Binary, multiplexing
- **HTTP/3** : QUIC-based, faster

### Exercice 68 : Caching Strategies
- **Objectif** : HTTP caching headers
- **Cache-Control** : Max-age, public, private, no-cache
- **ETag** : Conditional request validation

### Exercice 69 : Content Delivery Networks (CDN)
- **Objectif** : Distribute content geographically
- **Consigne** : Replicate at edge, serve from nearby
- **Benefit** : Lower latency, bandwidth offload

### Exercice 70 : Load Balancing Algorithms
- **Objectif** : Distribute traffic
- **Algorithms** : Round-robin, least connections, weighted, IP hash
- **Session Affinity** : Sticky sessions for state

### Exercice 71 : WebSocket Protocol
- **Objectif** : Bidirectional communication
- **Consigne** : Upgrade from HTTP, persistent connection
- **Usage** : Real-time chat, live updates

### Exercice 72 : CORS (Cross-Origin Resource Sharing)
- **Objectif** : Browser security for cross-domain requests
- **Consigne** : Preflight OPTIONS, CORS headers
- **Security** : Prevent malicious cross-origin requests

### Exercice 73 : API Rate Limiting
- **Objectif** : Control API usage
- **Consigne** : Token bucket, sliding window
- **Headers** : X-RateLimit-Limit, X-RateLimit-Remaining

### Exercice 74 : Message Queuing Protocols (AMQP, MQTT)
- **Objectif** : Asynchronous messaging
- **AMQP** : Exchanges, queues, routing
- **MQTT** : Pub/sub for IoT

### Exercice 75 : Serialization Formats
- **Objectif** : JSON vs Protocol Buffers vs MessagePack
- **JSON** : Human-readable but verbose
- **Protobuf** : Compact, fast, strongly typed

### Exercice 76 : WebRTC & P2P
- **Objectif** : Real-time peer-to-peer communication
- **Consigne** : STUN, TURN for NAT traversal
- **Usage** : Video conferencing, file sharing

### Exercice 77 : Network Time Protocol (NTP)
- **Objectif** : Accurate time synchronization
- **Consigne** : Stratum levels, hierarchy
- **Accuracy** : Milliseconds across network

### Exercice 78 : SNMP (Simple Network Management Protocol)
- **Objectif** : Network monitoring & management
- **Consigne** : GET, SET, TRAP operations
- **Community Strings** : Authentication (weak)

### Exercice 79 : Netflow & Sflow
- **Objectif** : Flow-based traffic monitoring
- **Consigne** : Aggregate statistics vs packet-by-packet
- **Benefit** : Less overhead than full packet capture

### Exercice 80 : Bandwidth Management & QoS
- **Objectif** : Traffic prioritization
- **DiffServ** : DSCP marking, class-based queue
- **Traffic Shaping** : Token bucket rate limiting
- **Policing** : Drop or mark exceeding traffic

### Exercice 81 : Network Troubleshooting (Wireshark)
- **Objectif** : Capture & analyze packets
- **Filters** : tcp.port == 443, http.request
- **Follow Stream** : Reconstruct conversation

### Exercice 82 : Latency Analysis
- **Objectif** : Identify bottlenecks
- **RTT** : Round-trip time, network delay
- **Processing** : Application vs network time

### Exercice 83 : Jitter & Packet Loss
- **Objectif** : Measure connection quality
- **Jitter** : Variance in latency (impacts real-time)
- **Loss** : Percentage of dropped packets

### Exercice 84 : Network Simulation & Emulation
- **Objectif** : Test networks before deployment
- **Tools** : GNS3, Mininet, ns-3
- **Scenarios** : Congestion, packet loss, latency

### Exercice 85 : Building Production Networks
- **Objectif** : Integrate all concepts
- **System** : Multi-tier, redundant, monitored

---

## 🟩 Module 5 : Advanced Security (Exercices 86-100)

### Exercice 86 : Man-in-the-Middle (MITM) Attacks
- **Objectif** : Intercept unencrypted traffic
- **Tool** : Ettercap, mitmproxy
- **Defense** : HTTPS, certificate pinning

### Exercice 87 : DDoS Attack Types
- **Objectif** : Volumetric, protocol, application DDoS
- **Mitigation** : Rate limiting, filtering, CDN

### Exercice 88 : BGP Hijacking
- **Objectif** : Steal routes
- **Attack** : Announce someone else's IP prefix
- **Defense** : RPKI (Route Origin Validation)

### Exercice 89 : DNS Spoofing
- **Objectif** : Redirect domains
- **Cache Poisoning** : Insert fake record in resolver cache
- **Defense** : DNSSEC

### Exercice 90 : IP Spoofing Prevention
- **Objectif** : Verify packet source
- **BCP 38** : Filter packets with spoofed sources at edge
- **Implementation** : Ingress/egress filtering

### Exercice 91 : Network Intrusion Detection (IDS)
- **Objectif** : Detect malicious traffic
- **Tools** : Suricata, Snort
- **Rule-Based** : Signature matching

### Exercice 92 : Network Intrusion Prevention (IPS)
- **Objectif** : Block malicious traffic
- **Inline** : Between source and dest
- **Action** : Drop, reset, redirect

### Exercice 93 : Firewall Rules & ACLs
- **Objectif** : Control traffic flow
- **Rules** : Stateless (traditional), stateful (modern)
- **Policy** : Allow whitelist or deny blacklist

### Exercice 94 : VPN Protocols (IPsec, WireGuard)
- **Objectif** : Encrypted tunneling
- **IPsec** : Tunnel/transport mode
- **WireGuard** : Simpler, faster

### Exercice 95 : Proxy Servers & Gateways
- **Objective** : Intermediary between client & server
- **Forward Proxy** : Client → Proxy → Server
- **Reverse Proxy** : Client → Proxy → Backend servers

### Exercice 96 : Zero Trust Network
- **Objectif** : Never trust by default
- **Consigne** : Verify every request, minimal access
- **Implementation** : Micro-segmentation

### Exercice 97 : Network Encryption at Scale
- **Objectif** : Encrypt inter-datacenter traffic
- **Consigne** : All traffic encrypted, key management
- **Performance** : Hardware acceleration

### Exercice 98 : Network Visibility & Logging
- **Objectif** : Detect suspicious activity
- **Netflow** : Aggregate statistics
- **Full Packet** : Selective capture

### Exercice 99 : Network Compliance (PCI-DSS, HIPAA)
- **Objectif** : Meet regulatory requirements
- **Consigne** : Encryption, access control, logging
- **Audit** : Regular compliance checks

### Exercice 100 : Advanced Network Topics
- **Integrative Exercise** : Design production network
- **All Concepts** : Routing, security, performance, monitoring
- **Reality** : Handle complexity, trade-offs

---

## 📚 Ressources Essentielles

- **"Computer Networking: A Top-Down Approach"** (Kurose & Ross)
- **"TCP/IP Illustrated"** (Stevens & Fall) - Deep technical
- **"The Internet Routing Architecture"** - BGP & routing
- **RFC Documents** - TCP, IP, DNS, TLS specifications
- **Wireshark Documentation** - Packet analysis

---

## 🎯 Timeline Réaliste

| Module | Ex | Semaines |
|--------|----|---------| 
| **L1-2** | 1-15 | 2-3 |
| **L3** | 16-40 | 3-4 |
| **L4** | 41-60 | 2.5-3.5 |
| **L5-7** | 61-85 | 2.5-3.5 |
| **Security** | 86-100 | 2-3 |

**Total : 14-18 semaines**

---

## 🏆 Network Engineering Expert

Après 100 exercices, vous pouvez :
✅ Design enterprise networks
✅ Implement BGP & complex routing
✅ Secure networks against attacks
✅ Troubleshoot network issues efficiently
✅ Optimize for performance & reliability

**Vous êtes maintenant Network Expert !** 🚀
