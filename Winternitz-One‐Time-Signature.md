## Overview

The package includes the following key components:
- Argon2id Key Derivation: Generates deterministic cryptographic seeds for WOTS keypairs.
- WOTS (Winternitz One-Time Signatures): Creates quantum-resistant keypairs for signing messages.
- Merkle Trees: Compresses WOTS public keys into a single root hash for verification.
- OTP Generation: Produces time-limited, nonce-bound OTPs using a stored Merkle root hash.
- Signature Verification: Validates WOTS signatures against a Merkle root.
- **[On-Demands key generation](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/On%E2%80%90Demand-key-generation)**

The OTP system is designed to be secure against quantum attacks, efficient in storage, and robust against replay attacks through the use of nonces and high-precision timestamps.



## 🔐 Cryptographic Concepts

### 1. Argon2id Key Derivation

Argon2id is a memory-hard key derivation function used in the GenerateLamportKeyPair function to create a deterministic cryptographic seed from the userID and deviceToken. This seed serves as the foundation for generating WOTS private and public keys. Argon2id combines the data-independent Argon2i and data-dependent Argon2d variants, providing robust protection against brute-force attacks, including those using specialized hardware (e.g., ASICs) and side-channel attacks.
The function SelectArgon2Params adjusts parameters based on the runtime environment (e.g., mobile vs. desktop), balancing security and performance. The derived seed is combined with additional random bytes (nonce and random bytes) to enhance uniqueness and forward secrecy.


Parameters:
- Time cost ($t$): 1 (desktop) or 2 (mobile/ARM)
- Memory cost ($m$): 37 KB (desktop) or 15 KB (mobile/ARM)
- Parallelism ($p$): 1 thread
- Output length: 32 bytes
- Usage: Generates a 32-byte seed using argon2.IDKey with userID as the password and deviceToken as the salt.

The Argon2id key derivation process is defined as:

$$
seed=Argon2id(P,S,t,m,p,ℓ)
$$

Where:
- $P$: Password (userID as a byte string)
- $S$: Salt (deviceToken as a byte string)
- $t$: Time cost (number of iterations)
- $m$: Memory cost (in kilobytes)
- $p$: Parallelism (number of threads)
- $ℓ$: Output length (32 bytes)

The final seed for WOTS key generation is enhanced with additional entropy:

$$
finalSeed=seed∥nonce∥randomBytes
$$

Where:
- $nonce$: 16-byte random string
- $randomBytes$: 32-byte random string
- $∥$: Concatenation operator

Security Properties
- Memory-Hardness: Requires significant memory, deterring GPU/ASIC-based attacks.
- Deterministic: Same userID and deviceToken produce the same seed, ensuring reproducible keypairs.
- Forward Secrecy: Additional random bytes prevent past keypair compromise even if the seed is exposed later.


### 2. Winternitz One-Time Signatures (WOTS)

WOTS is a hash-based, post-quantum-secure signature scheme used in GenerateLamportKeyPair, Sign, and Verify to create and validate one-time signatures. WOTS extends Lamport signatures by using hash chains to represent multiple bits of the message hash, reducing the signature size. Each WOTS keypair consists of multiple hash chains, where private keys are hashed a fixed number of times to produce public keys. Signatures reveal intermediate hash chain values, which verifiers use to reconstruct the public key.
The code uses a Winternitz parameter $w=16$(4 bits per chain) and $n=67$ chains (64 for the 256-bit message hash and 3 for a checksum), balancing signature size and computational efficiency.


**Notation**

For each chain $i∈{0,1,…,n−1}$:

**2.1 Generate private key:** 

$$
private[i]=SHAKE256(finalSeed∥i)
$$

- $finalSeed$: Combined Argon2id seed, nonce, and random bytes
- $i$: Chain index as a domain separator

**2.2 Compute public key:**

$$
public[i]=hash^w−1(private[i])
$$

- $hash$: SHAKE256 function
- $w−1=15$ iterations


**2.3 Signing**

Given a message $M$:

- Hash the message: 

$$
H=SHAKE256(M)∈{0,1}256
$$

- Convert to base $-w$: 

$$
H→{h0,h1,…,h63}∈[0,w−1]
$$

- Each byte of $H$ yields two 4-bit digits: 

$$
h_2i = H[i] ≫ 4, h_2i + 1 = H[i]+ 0x0f
$$

- Compute checksum: 

$$
C = \sum_{i=0}^{63}(w - 1 - h_i)
$$

- Convert checksum to base $-w$ (3 digits): 

$$
{c0,c1,c2}←C mod w
$$


- Combine digits: 

$$
baseW={h0,h1,…,h63,c0,c1,c2}
$$

- Generate signature: 

$$
\text{signature}[i] = \text{hash}^{\text{baseW}[i]}(\text{private}[i]) \quad \forall i \in \{0, 1, \dots, n - 1\}
$$

**2.4 Verification**

Given message $M$, signature, and public key (Merkle root):

- Compute $baseW$ as in signing: 

$$
baseW={h0,h1,…,h63,c0,c1,c2}
$$

-  Reconstruct public key: 

$$
\text{recoveredPub}[i] = \text{hash}^{w - 1 - \text{baseW}[i]}(\text{signature}[i])
$$

- Build Merkle tree: 

$$
hashTree=BuildHashTree(recoveredPub)
$$

- Compare root: 

$$
hashTree.Root=pubkey
$$


### 3. Merkle Tree Root

Merkle Trees are used in GenerateLamportKeyPair to compress the WOTS public key (67 segments, 32 bytes each) into a single 32-byte root hash, stored as the user's cryptographic identity. The tree is constructed by pairwise hashing public key segments until a single root is obtained. This root is stored in the database and used in GenerateOTP and Verify to anchor OTP generation and signature validation.
The BuildHashTree function (not shown) is assumed to implement a binary Merkle Tree using SHAKE256, ensuring efficient storage and verification.


Given WOTS public keys ${PK0,PK1,…,PKn−1}\{PK_0, PK_1, \ldots, PK_{n-1}\}\{PK_0, PK_1, \ldots, PK_{n-1}\}$
:

- Leaf nodes: 

$$
L_i = \text{SHAKE256}(\text{PK}_i) \quad \forall i \in \{0, 1, \dots, n - 1\}
$$

- Internal nodes: 

$$
N_{j,k} = \text{SHAKE256}(N_{j+1,2k} \parallel N_{j+1,2k+1})
$$

  - $j$: Tree level (bottom to top)

  - $k$: Node index at level $j$


- Root: 

$$
MerkleRoot=N_0,0
$$

The root is stored as: 

$$
user.RootHash=hex(MerkleRoot)
$$


Security Properties
- Compactness: Reduces a large public key (2144 bytes) to a single 32-byte hash.
- Integrity: Any change in a public key segment alters the root, ensuring tamper resistance.
- Post-Quantum Security: Depends on the collision resistance of SHAKE256.


### 4. SHAKE256 Hashing

SHAKE256, an extendable-output function (XOF) from the SHA-3 family, is used throughout the package for hashing operations, including WOTS key generation, signing, verification, and OTP generation. Unlike fixed-output hash functions (e.g., SHA-256), SHAKE256 allows variable-length output, making it ideal for generating keys, signatures, and OTPs. Its resistance to length-extension attacks enhances security.
In GenerateOTP, SHAKE256 hashes a combination of the Merkle root, nonce, and timestamp to produce a 64-byte output, which is converted into an OTP.

For any input $X$:

$$
H=SHAKE256(X,ℓ)
$$

Where:

 - $X$: Input data (e.g., private key, seed, or message)
 - $ℓ$: Desired output length (32 or 64 bytes)

For OTP generation:

$$
seed=rootHash∥nonce∥timestampseed
$$

$$
H=SHAKE256(seed,64)
$$

Security Properties

- Collision Resistance: Ensures distinct inputs produce distinct outputs, critical for WOTS and Merkle Trees.
- Length-Extension Resistance: Prevents attackers from extending a hash to forge signatures or OTPs.
- Post-Quantum Security: SHAKE256 is believed to be quantum-resistant, assuming sufficient output length.

### 5. OTP Generation

The GenerateOTP function generates a cryptographically secure, time-limited OTP using the stored Merkle root hash, a random nonce, and a nanosecond timestamp. The inputs are hashed with SHAKE256 to produce a 64-byte output, which is converted into a human-readable OTP using a custom charset. The OTP is stored in otpdb with metadata (nonce, issuance, and expiration times) for later verification.
The use of a stored RootHash avoids regenerating WOTS keypairs, improving efficiency while maintaining security through the nonce and timestamp.

- Retrieve user data: 

$$
user←keydb.Get(userID)
$$

- Decode root hash: 

$$
rootHash←hex.Decode(user.RootHash)
$$

- Generate nonce: 

$$
nonce←Random(128)
$$

- Capture timestamp: 

$$
t←time.Now().UnixNano()
$$

- Combine seed: 

$$
seed←rootHash∥nonce∥string(t)
$$

- Hash seed: 

$$
H←SHAKE256(seed,64)
$$

- Convert to integer: 

$$
seedInt←BytesToInt(H)
$$

- Generate OTP:

$$
otp←CharsetMap(seedInt,length,charset)
$$

Where:

For each character $$i∈{0,1,…,length−1}i \in \{0, 1, \ldots, length-1\}i \in \{0, 1, \ldots, length-1\}$$
:

$$
index_i=seedIntmod∣charset∣
$$

$$
otp[i]=charset[indexi]
$$

$$
seedInt=seedInt÷∣charset∣
$$

- Store metadata:

$$
issuedAt←time.Now().UnixNano()
$$

$$
expiresAt←issuedAt+ExpiryTime⋅109
$$

$$
otpdb.StoreOTPWithExpiry(userID, otp, nonce, "", issuedAt, expiresAt)
$$


Security Properties
- Unpredictability: The nonce and timestamp ensure each OTP is unique, even for the same RootHash.
- Time-Binding: Nanosecond timestamps and a 200-second expiry limit replay attacks.
- Entropy: SHAKE256 provides high-entropy output, making OTPs resistant to guessing.
- Database Security: OTPs are stored with metadata, enabling secure verification and preventing unauthorized access.



## Summary

The otp package employs a robust set of cryptographic primitives:

- Argon2id ensures secure, deterministic key derivation for WOTS keypairs.
- WOTS provides post-quantum-secure signatures, used during registration and optional signing.
- Merkle Trees compress public keys into a single root hash, used as the cryptographic anchor for OTPs.
- SHAKE256 delivers flexible, secure hashing for all cryptographic operations.
- OTP Generation combines the Merkle root, nonce, and timestamp to produce unpredictable, time-limited codes.

These components work together to create a post-quantum-secure OTP system that is efficient (by reusing stored RootHash) and resistant to classical and quantum attacks. The mathematical formulations ensure precise understanding of each operation, aligning with the code's implementation.


