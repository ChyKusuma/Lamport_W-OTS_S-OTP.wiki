## Overview

This package implements a post-quantum-secure One-Time Password (OTP) system using:

- Winternitz One-Time Signatures (WOTS)
- Merkle Trees for many-time key reuse
- Argon2id for key derivation
- SHAKE256 (XOF) for hashing
- A custom OTP alphabet and expiration window


Function | Purpose
Argon2idHash | Generate Argon2id base64 hash of a string
VerifyArgon2idHash | Compare string to stored Argon2id hash
GetExpirationTimes | Returns (issuedAt, expiresAt) timestamps
GenerateLamportKeyPair | Derives WOTS key pair and Merkle root
Sign | Creates WOTS signature on a message
SelectArgon2Params | Platform-specific Argon2id tuning



## 🔐 Cryptographic Concepts

Argon2id Key Derivation
Used for deterministically generating key material from (userID, deviceToken).


Formula:

$$
seed=Argon2id(P,S,t,m,p,ℓ)
$$

- $P$: password (userID)
- $S$: salt (deviceToken)
- $t$: time cost
- m: memory cost
- p: parallelism
- ℓ: output length (32 bytes)



## Winternitz One-Time Signatures (WOTS)

Used to sign messages by hashing secret key elements a number of times depending on a $base-w$ representation of the message hash and checksum.

- Let $w=16$
- Let $n=67$ (64 message + 3 checksum chains)
- Each key segment is 32 bytes

Signing:

1. Hash message $M → H=SHAKE256(M)∈{0,1}^256$
2. Convert to $base-w: H→{h_0,h_1,...,h_63}∈[0,w−1]$
3. Compute checksum:

$$
C = \sum_{i=0}^{63} (w - 1 - h_i)
$$

4. Append checksum as 3 $base-w$ digits
5. For each $index_i$, hash $private[i] private[i] → h_i$ times


## Merkle Tree Root

The public key for a WOTS key pair is the collection of final hash values. These are combined using a Merkle tree to compute a reusable root hash.

If ${PK_0,PK_1,...,PK n−1}$ are the public WOTS segments:

$$
MerkleRoot=H(H(...H(PK_0∥PK_1)...))
$$

This root becomes the persistent identity of the device.


## 🔁 Workflow

🔐 Registration

User submits userID and deviceToken

System:

- Derives a deterministic seed using Argon2id
- Creates $n = 67$ WOTS private/public chains
- Builds a Merkle tree over public chains
- Stores the LamportKeyPair, indexed by Merkle Root


🔁 OTP Request

User authenticates

- Backend uses `GenerateLamportKeyPair(...)` again (deterministic)
- Computes signature on nonce or timestamp
- Stores signed OTP and expiration time in database (otpdb)


✅ OTP Verification

- OTP + signature are submitted by the client
- Backend recomputes public key using signature
- Verifies Merkle path to confirm identity


🔢 OTP Format

-  Character set: ABCDEFGHJKLMNPQRSTUVWXYZ23456789
- Expiry: 200 seconds
- Stored in otpdb with signature, root hash, and timestamps


📌 Security Notes

- Post-quantum secure: Lamport/WOTS + Merkle signatures are resistant to Shor’s algorithm.
- Deterministic keygen: Based on Argon2id (userID + deviceID)
- No key reuse: OTPs are one-time-use only; signatures prevent replay
- Merkle root: Reduces public key storage to a single hash


## OTP Generation with Merkle + WOTS + SHAKE256

This OTP system uses Winternitz One-Time Signature (WOTS) keys organized into a Merkle tree, with the Merkle root acting as a compact identity anchor. OTPs are derived from this root, a cryptographically secure nonce, and a high-resolution timestamp. Hashing is performed with SHAKE256, a secure XOF, to produce unpredictable, time-limited OTPs.


**1. Key Pair Generation**

Deterministically generate a WOTS key pair from the userID and deviceToken:

$$
(sk, pk) ← GenerateLamportKeyPair(userID, deviceToken)
$$

**2. Merkle Tree Construction**

Build a Merkle tree using the public key and extract the root:

$$
rootHash ← MerkleRoot(p_₀, pk_₁, ..., pk_ₙ)
$$

**3. Nonce Generation**

Create a secure 128-bit nonce:

$$
nonce ← Random(128) ∈ {0,1}^{128}
$$

**4. Timestamp Capture**

Capture current time in nanoseconds:

$$
t ← time.Now().UnixNano()
$$

**5. Combine for Seed**

Concatenate root, nonce, and timestamp:

$$
seed ← rootHash ∥ nonce ∥ t
$$

**6. SHAKE256 Hashing**

Generate XOF output:

$$
H ← SHAKE256(seed)
$$

**7. OTP Derivation**

Convert `H` into a readable OTP:

$$
otp ← ConvertToCharset(H, length)
$$

**8. Store OTP + Metadata**

Save OTP with expiry info and nonce for later validation:

`otpdb.StoreOTP(userID, otp, nonce, issuedAt, expiresAt)`


 
