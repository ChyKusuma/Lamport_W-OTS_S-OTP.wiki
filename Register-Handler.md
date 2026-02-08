# Directory

* [Request models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Request-Handler)
* [Verification  models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Verify-Handler)
* [Signature models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Winternitz-One%E2%80%90Time-Signature)


## Overview

![registration process](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/blob/main/.github/workflows/register/Screenshot%202026-02-09%20at%2001.15.14.png)

### 1. Device Registration and Key Initialization

The registration process establishes a zero-trust foundation where each user device generates unique cryptographic identities. This system separates:

* GUI (User): Runs on customer's device for OTP signing
* CLI (Client): Initiates OTP requests from bank terminal
* Server: Central authentication authority


### 2. Registration Architecture Flow

![registration process](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/blob/main/.github/workflows/register/reg.svg)

**2.1 The Three-Step Registration Protocol**

**Step 1: User Identity Creation**

```bash
User Provides → Server Processes → Output
────────────────────────────────────────────
1. Code Name      → SHA3-256 Hash → 64-char User ID
   (min 12 chars)   (One-way)
   
2. Account ID     → Format Validation → 9-12 digit ID
   (9-12 digits)    (No sequential/repetitive)
```

Security Rule: The Code Name is never stored in plaintext. Only its 64-character SHA3-256 hash is used system-wide.

**Step 2: Device Cryptographic Identity**


```bash
Device Information → Fingerprint → Device ID
─────────────────────────────────────────────
• OS Version       │
• Hardware Model   │→ SHA3-256 Hash → 64-char Device ID
• MAC Address      │  (Deterministic)
• Platform/Arch    │
```


Critical Property: Same device always generates same Device ID, enabling:

* Device recognition across sessions
* Secure key binding to specific hardware
* Fraud detection for device changes


**Step 3: Lamport Key Pair Generation**


```bash
Seed + UserID + DeviceID → Deterministic Function → Key Pair
─────────────────────────────────────────────────────────────
              │
              ├─→ 67 Private Key Segments (32 bytes each)
              │
              ├─→ 67 Public Key Segments (SHA3-256 of private)
              │
              └─→ WOTS Public Key (Merkle Tree Root)
```


Mathematical Guarantee: $$f(seed, userID, deviceID) = always same key pair$$

This enables:

* ✅ Device recovery with seed
* ✅ Multi-device synchronization
* ✅ No key distribution problems


**4. Server-Side Registration Processing**

**4.1 The Merkle Tree Registration Proof**

```bash
Server Registration Process:
─────────────────────────────
1. Receives: UserID (64), DeviceID (64), Public Key

2. Generates Device Token:
   Token = SHA3-256(UserID || DeviceID || Timestamp)

3. Builds Merkle Tree:
   Leaves = [
     SHA3-256(UserID),
     SHA3-256(DeviceID), 
     SHA3-256(DeviceToken)
   ]
   
4. Computes Root Hash:
   Root = MerkleRoot(leaves)  // 64-char hex

5. Stores in Database:
   • UserID + DeviceID → Composite Key
   • Root Hash → For future verifications
   • Account ID → Bank account linkage
```

* Efficient proof of registration existence
* Enables zero-knowledge proofs for privacy
* Scalable to millions of users


**4.2 Account ID Validation Rules**


```bash
Valid Account ID:      Invalid Account ID:
────────────────       ────────────────
• 123456789           • 111111111    (repetitive)
• 987654321           • 123456789    (sequential)
• 829922292           • 987654321    (sequential)
• 100200300           • 012345678    (starts with 0)
```


Business Logic: Prevents common fake/test account numbers while maintaining genuine account diversity.


**5. Seed-Based Recovery System**

```bash
Two Seed Types:
────────────────
1. GENERATED SEED (New Users)
   • Created by server during registration
   • Random 256-bit value
   • Given to user for backup
   
2. EXISTING SEED (Recovery)
   • User provides saved seed
   • Server validates against stored hash
   • Regenerates same cryptographic identity
```


**5.1 Seed Architecture**

```bash
Two Seed Types:
────────────────
1. GENERATED SEED (New Users)
   • Created by server during registration
   • Random 256-bit value
   • Given to user for backup
   
2. EXISTING SEED (Recovery)
   • User provides saved seed
   • Server validates against stored hash
   • Regenerates same cryptographic identity
```


**5.2 Seed Recovery Flow**


![registration process](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/blob/main/.github/workflows/register/rec.svg)


### 6. Cryptographic Lamport Signature


```bash
Key Structure:
──────────────
Private Key = [K₁, K₂, ..., K₆₇]  (67 segments of 32 bytes)
Public Key = [H(K₁), H(K₂), ..., H(K₆₇)]  (SHA3-256 of each)

Signing Process:
───────────────
1. Message → SHA3-256 → 256-bit hash
2. For each bit in hash (256 bits):
   - Bit=0 → Reveal private segment K₍₂ₓ₎
   - Bit=1 → Reveal private segment K₍₂ₓ₊₁₎
3. Uses 256 segments of 67 available

Security Property:
──────────────────
• Each signature reveals half of private key
• Maximum 67 signatures before key exhaustion
• Automatic key rotation after 67 signatures
```


### 7. Local State Management

**7.1 The Registration File**

```bash
Location: ~/.lamport-otp/registration.json
Permissions: 0600 (owner read/write only)
Contents:
{
  "current_code_name": "64-char-hash",    // SHA3-256 of Code Name
  "current_device_token": "server-token", // Authentication token
  "current_seed_or_key": "seed-hex",      // Backup seed
  "current_device_id": "64-char",         // Device fingerprint
  "current_root_hash": "merkle-root",     // Registration proof
  "display_code_name": "User Friendly",   // For UI display
  "current_key_index": "0"                // Lamport key usage counter
}
```


**7.2 Key Storage Architecture**


```bash
Secure Storage Hierarchy:
─────────────────────────
Level 1: OS File System
  • ~/.lamport-otp/registration.json (0600)
  • Contains metadata only, no private keys

Level 2: LevelDB Key-Value Store
  • Key: device_token + root_hash
  • Value: Encrypted private key segments
  • Local-only, never transmitted

Level 3: Memory Protection
  • Keys only in RAM during signing
  • Zeroed after use
  • Protected from memory dumps
```


### 8. Post-Registration State


```bash

After Successful Registration:
──────────────────────────────
User Side:                          Server Side:
• GUI shows OTP signing screen      • User record in database
• Keys stored in LevelDB            • Merkle tree updated
• Registration file created         • Device token issued
• Ready for OTP requests            • Ready for authentication
```
