# 🔐 Cybersécurité & Cryptographie - Programme Expert

## Vue d'ensemble

Programme complet de **60 exercices** pour maîtriser **cryptographie, sécurité web, et protection système**.

- **Format** : C/Python, cryptography libraries, security tools
- **Progression** : Débutant crypto → Security architect
- **Durée Estimée** : 10-14 semaines (15-20 ex/semaine)
- **Prérequis** : Math basics (modulo, primes), networking fundamentals

---

## ⚙️ Setup & Outils Essentiels

### Installation Obligatoire
```bash
# Cryptography libraries
sudo apt-get install libcrypto++-dev libssl-dev
pip install cryptography pycryptodome bcrypt

# Security tools
sudo apt-get install nmap wireshark metasploit-framework
sudo apt-get install john hashcat openssl

# Penetration testing
sudo apt-get install burp-suite zaproxy sqlmap

# Tools inspection
sudo apt-get install xxd hexdump

# Hashing tools
openssl dgst -sha256 file
shasum -a 256 file
```

### Key Testing Tools
```bash
# SSL/TLS verification
openssl s_client -connect site.com:443
testssl.sh

# Password strength
hashcat -a 0 -m 1400 hashes.txt wordlist.txt

# Fuzzing
AFL++, libFuzzer

# Static analysis
bandit (Python), cppcheck (C++)
```

---

## 🔴 Common Pitfalls & Exploits

### **Cryptographic Mistakes**
- ❌ Homemade crypto implementation → vulnerabilities
- ❌ ECB mode → pattern visibility (encrypt identically to same block)
- ❌ Predictable IVs → loss of IND-CPA security
- ❌ Insufficient random number generation → weak keys
- ❌ Reusing nonce with same key (CTR mode) → trivial XOR recovery
- ✅ **Fix** : Use battle-tested libraries, AES-GCM standard

### **Web Security**
- ❌ SQL Injection → direct DB query with user input
- ❌ XSS (Cross-Site Scripting) → untrusted HTML in DOM
- ❌ CSRF (Cross-Site Request Forgery) → malicious cross-domain action
- ❌ XXE (XML External Entity) → billion laughs DoS attack
- ❌ Insecure Deserialization → RCE from untrusted data
- ✅ **Fix** : Input validation, output encoding, CSRF tokens

### **Authentication Failures**
- ❌ Plain text passwords → immediate compromise
- ❌ Weak hashing (MD5/SHA1) → rainbow table precomputes
- ❌ No salt → identical hashes for same password
- ❌ JWT without verification → forgeable tokens
- ❌ Session fixation → reuse attacker's session ID
- ✅ **Fix** : bcrypt/Argon2 with salt, secure JWT validation

### **Access Control**
- ❌ Broken authorization → access resources not owned
- ❌ No least privilege → excessive permissions granted
- ❌ Insecure direct object references (IDOR) → enumerate IDs
- ✅ **Fix** : Explicit checks, role-based access, object ownership verify

### **Infrastructure**
- ❌ Default credentials → easy takeover
- ❌ Unpatched systems → known exploits work
- ❌ Open ports unnecessary → attack surface
- ❌ No monitoring → breach undetected days/weeks
- ✅ **Fix** : Regular patching, least privilege, logging everywhere

---

## ✅ Checklist Sécurité

```
☐ No hardcoded secrets (API keys, passwords)
☐ HTTPS/TLS everywhere (HSTS enabled)
☐ Input validation on ALL user input
☐ Output encoding per context (HTML, URL, JavaScript)
☐ SQL prepared statements (no string concatenation)
☐ CSRF tokens on state-changing operations
☐ Strong password requirements (12+ chars, entropy check)
☐ Rate limiting on auth endpoints
☐ Logging of security events
☐ Secrets rotated regularly
☐ Dependencies updated (vulnerability scan)
☐ Security testing (penetration test, fuzzing)
```

---

## 🟥 Module 1 : Cryptographie Symétrique (Exercices 1-15)

### Exercice 1 : Caesar Cipher History
- **Objectif** : Comprendre oldest cipher
- **Consigne** : Implement Caesar shift, break via frequency analysis
- **Concept** : Substitution cipher, key=shift amount
- **Break** : Only 26 possibilities, trivial brute-force

### Exercice 2 : Vigenère Cipher
- **Objectif** : Polyalphabetic substitution
- **Consigne** : Répétition clé pour masquer frequency
- **Break** : Kasiski examination, index of coincidence

### Exercice 3 : One-Time Pad (OTP)
- **Objectif** : Perfect secrecy en théorie
- **Consigne** : XOR plaintext avec random key (once only!)
- **Limitation** : Key aussi long que message, secure only if truly random + used once

### Exercice 4 : Block Cipher Modes (ECB, CBC, CTR)
- **Objectif** : Chiffrer data > block size
- **Consigne** :
  - ECB : ❌ Patterns visible
  - CBC : ✅ IV + chaining
  - CTR : ✅ Parallelizable, stream
- **Insight** : Mode choice crucial

### Exercice 5 : AES Encryption/Decryption
- **Objectif** : Implement (or use library) AES
- **Consigne** : 128/192/256-bit keys, 128-bit blocks
- **Library** : OpenSSL, cryptography.io
- **Standard** : NIST approved, widely used

### Exercice 6 : Authenticated Encryption (AES-GCM)
- **Objectif** : Confidentiality + authenticity
- **Consigne** : GCM mode provides both
- **Parameter** : IV (12 bytes recommended), tag (16 bytes)
- **Protection** : Against tampering AND eavesdropping

### Exercice 7 : Key Derivation Functions (KDF)
- **Objectif** : Derive encryption key from password
- **Consigne** : PBKDF2, scrypt, Argon2
- **Parameter** : Salt, iterations/time, output length
- **Protection** : Slow computation → resistant to brute-force

### Exercice 8 : Password Hashing (bcrypt/Argon2)
- **Objectif** : Secure password storage
- **Consigne** : Hash con salt, iteratively
- **Comparison** : bcrypt(password) == stored_hash
- **Time** : 100ms+ computation time discourages brute-force

### Exercice 9 : Stream Ciphers (ChaCha20)
- **Objectif** : Alternative à block ciphers
- **Consigne** : Generate key stream, XOR with plaintext
- **Advantage** : Parallelizable, AEAD with Poly1305

### Exercice 10 : Deterministic vs Randomized Encryption
- **Objectif** : Understanding security implications
- **Consigne** : Deterministic = same plaintext → same ciphertext (problem for privacy)
- **Solution** : Randomized via IV/nonce

### Exercice 11 : Encrypt-then-MAC
- **Objectif** : Correct order for authenticated encryption
- **Consigne** : Encrypt message, MAC ciphertext (not plaintext!)
- **Reason** : Prevents tampering with ciphertext

### Exercice 12 : Salt & Initialization Vectors (IV)
- **Objectif** : Randomness to prevent patterns
- **Consigne** : 
  - Salt for KDF : prevent rainbow tables
  - IV for block cipher : prevent identical blocks
- **Size** : IV 12-16 bytes, salt 16+ bytes

### Exercice 13 : Nonce Reuse Disaster
- **Objectif** : Understand catastrophic failure if nonce reused
- **Consigne** : CTR mode same nonce+key → Ciphertext1 XOR Ciphertext2 = Plaintext1 XOR Plaintext2
- **Lesson** : Nonce MUST be unique per key

### Exercice 14 : Timing Attacks on Crypto
- **Objectif** : Exploit encryption timing to leak keys
- **Consigne** : Measure encryption time, varying keys
- **Protection** : Constant-time implementations

### Exercice 15 : Practical Symmetric Encryption
- **Objectif** : Encrypt file securely
- **Consigne** : Generate key from password, encrypt file with AES-GCM
- **Test** : Decrypt, verify authenticity

---

## 🟧 Module 2 : Asymmetric Cryptography (Exercices 16-30)

### Exercice 16 : RSA Key Generation
- **Objectif** : Generate large prime numbers, compute modulus
- **Consigne** : p, q primes (1024+ bits), n=p*q, φ=(p-1)(q-1)
- **e** : Public exponent (typically 65537)
- **d** : Private exponent (d*e ≡ 1 mod φ)

### Exercice 17 : RSA Encryption/Decryption
- **Objectif** : C = M^e mod n (encrypt), M = C^d mod n (decrypt)
- **Consigne** : Implement or use library (practical)
- **Warning** : Textbook RSA not secure, needs padding (PKCS#1 v2.0 OAEP)

### Exercice 18 : PKCS#1 OAEP Padding
- **Objectif** : Secure RSA encryption
- **Consigne** : Add randomness + structure to plaintext before encryption
- **Protection** : Prevents chosen-plaintext attacks

### Exercice 19 : RSA Digital Signature
- **Objectif** : Sign message, verify signature
- **Consigne** : S = Hash(M)^d mod n, verify: Hash(M) == S^e mod n
- **Standard** : PKCS#1 PSS padding for secure signature

### Exercice 20 : Elliptic Curve Cryptography (ECC)
- **Objectif** : Modern alternative to RSA
- **Consigne** : Points on elliptic curve y²=x³+ax+b
- **Advantage** : Smaller keys (256-bit ECC ~ 2048-bit RSA security)

### Exercice 21 : ECDSA (Elliptic Curve Digital Signature)
- **Objectif** : Sign/verify with ECC
- **Consigne** : k (random), r = (kG).x mod order, s = k^-1(H(M)+r*d) mod order
- **Standard** : FIPS 186-4

### Exercice 22 : Diffie-Hellman Key Exchange
- **Objectif** : Agree on shared secret over public channel
- **Consigne** : 
  - Alice : a secret, sends g^a mod p
  - Bob : b secret, sends g^b mod p
  - Shared secret : g^(ab) mod p
- **MITM Vulnerable** : Without authentication

### Exercice 23 : Elliptic Curve Diffie-Hellman (ECDH)
- **Objectif** : DH with elliptic curves
- **Consigne** : Shared secret = (d_A * d_B * G).x
- **Efficiency** : Faster than DH with same security

### Exercice 24 : Perfect Forward Secrecy (PFS)
- **Objectif** : Session key compromise ≠ compromise past sessions
- **Consigne** : Use Diffie-Hellman ephemeral (DHE, ECDHE)
- **TLS** : Modern TLS 1.3 requires PFS

### Exercice 25 : Key Agreement Protocols
- **Objectif** : STS protocol for authenticated DH
- **Consigne** : Authenticate party identity during exchange
- **Protection** : MITM resistant

### Exercice 26 : Hybrid Encryption
- **Objectif** : Combine asymmetric + symmetric
- **Consigne** : RSA encrypt session key (small), AES encrypt data (large)
- **Efficiency** : Best of both worlds

### Exercice 27 : Public Key Infrastructure (PKI)
- **Objectif** : Trust chains via certificates
- **Consigne** : Root CA → Intermediate CA → End-entity cert
- **Chain** : Verify each signature up to trusted root

### Exercice 28 : X.509 Certificate Anatomy
- **Objectif** : Understand certificate structure
- **Consigne** : Subject, issuer, validity, public key, extensions, signature
- **Tool** : `openssl x509 -in cert.pem -text -noout`

### Exercice 29 : Certificate Validation
- **Objectif** : Verify cert authenticity & validity
- **Consigne** : Check chain, expiration, revocation status (CRL/OCSP)
- **Common** : openssl verify against CA bundle

### Exercice 30 : Man-in-the-Middle (MITM) Attacks
- **Objectif** : Understanding & preventing
- **Consigne** : Attacker intercepts communication
- **Prevention** : Authentication (certificates, signatures)

---

## 🟨 Module 3 : Hash Functions & Integrity (Exercices 31-40)

### Exercice 31 : Hash Function Properties
- **Objectif** : Deterministic, one-way, avalanche effect
- **Consigne** : Small change in input → big change in output
- **Usage** : Integrity verification, commitment

### Exercice 32 : Cryptographic Hash (SHA-256)
- **Objectif** : Modern standard hash
- **Consigne** : 256-bit output, NIST approved
- **Usage** : Everywhere (HMAC, signatures, etc.)

### Exercice 33 : HMAC (Hash-based MAC)
- **Objectif** : Authenticate message with shared secret
- **Consigne** : HMAC(K, M) = H((K XOR opad) || H((K XOR ipad) || M))
- **Protection** : Integrity + authenticity (but not non-repudiation)

### Exercice 34 : Merkle Trees
- **Objectif** : Efficient integrity verification of large data
- **Consigne** : Hash pairs recursively, single root hash
- **Usage** : BitTorrent, Git, Btrfs

### Exercice 35 : Collision Attacks
- **Objectif** : Find two inputs with same hash (birthday attack)
- **Consigne** : MD5 broken (~1 minute collision), SHA-1 broken (hours)
- **Lesson** : Why MD5/SHA1 deprecated

### Exercice 36 : Preimage Attacks
- **Objectif** : Find input given hash value
- **Consigne** : Should take 2^256 attempts (brute-force)
- **Rainbow Tables** : Precomputed tables defeat naive hashing

### Exercice 37 : Salt in Hashing
- **Objectif** : Prevent rainbow table attacks
- **Consigne** : Hash = H(salt || password)
- **Storage** : Save salt alongside hash

### Exercice 38 : Bcrypt Internal
- **Objectif** : Understand how bcrypt works
- **Consigne** : Iterative hashing (2^cost rounds)
- **Advantage** : Adaptive cost, resistant to GPUs

### Exercice 39 : Argon2 Password Hashing
- **Objectif** : Modern password hasher, OWASP recommendation
- **Consigne** : Argon2id for general use
- **Parameters** : Time cost, memory cost, parallelism

### Exercice 40 : Practical Integrity Verification
- **Objectif** : Verify file hasn't been tampered
- **Consigne** : Compute hash, store securely, verify later
- **Tool** : sha256sum file, compare

---

## 🟩 Module 4 : Web Security & Vulnerabilities (Exercices 41-60)

### Exercice 41 : SQL Injection Prevention
- **Objectif** : Stop malicious SQL input
- **Vulnerable** : `"SELECT * FROM users WHERE id=" + user_input`
- **Fix** : Parameterized queries / prepared statements
- **Test** : Inject `'; DROP TABLE users; --`

### Exercice 42 : Cross-Site Scripting (XSS) Prevention
- **Objectif** : Stop injected JavaScript
- **Types** : Stored, reflected, DOM-based
- **Fix** : Output encoding per context (HTML, URL, JS, CSS)
- **CSP** : Content Security Policy header

### Exercice 43 : Cross-Site Request Forgery (CSRF) Protection
- **Objectif** : Prevent malicious cross-domain actions
- **Attack** : Victim visits evil site → forges request to bank
- **Fix** : CSRF token (unique per session), SameSite cookie

### Exercice 44 : XXE (XML External Entity) Attacks
- **Objectif** : XML parsing vulnerabilities
- **Attack** : Billion laughs DoS, local file disclosure
- **Fix** : Disable external entities, DTDs in XML parser

### Exercice 45 : Broken Authentication
- **Objectif** : Session management bypass
- **Issues** : Session fixation, weak credentials, no MFA
- **Fix** : Secure session handling, MFA, strong passwords

### Exercice 46 : Insecure Direct Object Reference (IDOR)
- **Objectif** : Enumerate/access objects not owned
- **Attack** : Change ID in request → access others' data
- **Fix** : Verify ownership before returning object

### Exercice 47 : Insecure Deserialization
- **Objectif** : RCE from untrusted serialized objects
- **Attack** : Deserialize attacker-controlled object
- **Fix** : Never deserialize untrusted data, use safe formats (JSON vs pickle)

### Exercice 48 : Broken Access Control
- **Objectif** : Authorization bypass
- **Issues** : No checks, hardcoded roles, client-side checks only
- **Fix** : Server-side authorization on every request

### Exercice 49 : Sensitive Data Exposure
- **Objectif** : Prevent data leakage
- **Issues** : Logs contain passwords, backup unencrypted, logs not sanitized
- **Fix** : Encryption at rest + transit, no secrets in logs

### Exercice 50 : Security Misconfiguration
- **Objectif** : Default passwords, unnecessary services, error messages revealing
- **Fix** : Hardening, principle of least privilege, generic errors

### Exercice 51 : OS Command Injection
- **Objectif** : Execute arbitrary commands
- **Attack** : Concatenate user input to shell command
- **Fix** : Never use shell, parameterized APIs

### Exercice 52 : Server-Side Template Injection (SSTI)
- **Objectif** : Template code execution
- **Attack** : Template engine evaluates user input
- **Fix** : Sandboxing, avoid user input in templates

### Exercice 53 : LDAP Injection
- **Objectif** : Manipulate LDAP queries
- **Similar** : To SQL injection but LDAP syntax
- **Fix** : Parameterized LDAP queries

### Exercice 54 : Rate Limiting & Brute Force Protection
- **Objectif** : Prevent password guessing
- **Consigne** : Rate limit auth endpoints
- **Implement** : Exponential backoff, CAPTCHA after N failures

### Exercice 55 : Secure Password Reset Flow
- **Objectif** : Reset without account takeover
- **Token** : Single-use, time-limited token emailed
- **Issue** : Guessable tokens, no expiry, reusable

### Exercice 56 : Two-Factor Authentication (2FA/MFA)
- **Objectif** : Additional verification factor
- **Types** : TOTP (Google Authenticator), SMS, hardware key
- **Backup Codes** : Recovery if device lost

### Exercice 57 : OAuth2 & OpenID Connect
- **Objectif** : Delegation & authentication protocols
- **Flow** : Authorization code flow for web apps
- **Leaks** : Prevent state parameter bypass, token leakage

### Exercice 58 : JWT (JSON Web Tokens)
- **Objectif** : Stateless session tokens
- **Consigne** : Signature verification CRITICAL
- **Pitfalls** : 
  - None algorithm vulnerability
  - Key confusion (RSA vs HS256)
  - Missing signature check

### Exercice 59 : Secure File Upload
- **Objectif** : Prevent malicious file uploads
- **Attacks** : Executable upload, zip bomb, XXE in uploaded XML
- **Fix** : Validate type, scan with antivirus, sandbox

### Exercice 60 : Zero-Trust Security Model
- **Objectif** : Never trust, always verify
- **Principle** : Assume breach, microsegmentation, strong auth
- **Implementation** : Multi-factor, encryption, logging

---

## 📚 Ressources Essentielles

- **"Cryptography Engineering"** (Ferguson, Schneier, Kohno)
- **"Web Application Security"** (Stuttard & Pinto)
- **OWASP Top 10** - Most critical vulnerabilities
- **"The Way of the Hacker"** - Red teaming mindset
- **PortSwigger Web Security Academy** - Interactive labs
- **NIST SP 800** - Federal security guidelines
- **CWE Top 25** - Common Weakness Enumeration

---

## 🎯 Timeline Réaliste

| Module | Ex | Semaines | Focus |
|--------|----|---------| ------|
| **1 - Symétrique** | 1-15 | 2-3 | Encryption basics |
| **2 - Asymétrique** | 16-30 | 2.5-3.5 | PKI, signatures |
| **3 - Hash** | 31-40 | 1.5-2 | Integrity |
| **4 - Web** | 41-60 | 2.5-3.5 | Real-world attacks |

**Total : 10-14 semaines intensive**

---

## 🏆 Expert Security Professional

Après 60 exercices, vous pouvez :
✅ Implement cryptographic systems correctly
✅ Design secure architectures
✅ Identify & prevent common vulnerabilities
✅ Perform security audits
✅ Advise on security policies
✅ Defend against attacks

**Vous êtes maintenant Security Expert !** 🚀
