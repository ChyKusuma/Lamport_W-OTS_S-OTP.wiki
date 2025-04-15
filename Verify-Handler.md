## 📌 Overview

The VerifyHandler handles HTTP POST requests to verify a Lamport-style One-Time Password (OTP). This endpoint:

- Authenticates device and user identity.
- Verifies the Merkle-based root hash.
- Validates OTP and nonce.
- Checks or generates Lamport signatures.
- Marks the OTP as burned after use.
- This combines classical OTP verification with post-quantum cryptographic guarantees using Lamport Signatures and Merkle Trees.


## 🔄 Workflow Steps

Step | Description
1. | Validate HTTP Method (POST only).
2. | Parse VerifyRequest from body.
3. | Validate the device token against internal records.
4. | Lock the rootHash mutex to ensure exclusive access.
5. | Serialize Lamport key for Merkle tree input.
6. | Build Merkle tree using user+device+keys+PQ public key.
7. | Compute Merkle Root: rootHash := H(tree).
8. | Retrieve user from DB using rootHash.
9. | Deserialize Lamport public key.
10. | Start DB transaction to check and validate OTP.
11. | If OTP used/expired → error.
12. | If no signature exists, generate and store Lamport signature.
13. | Mark OTP as burned.
14. | Respond with signature, status, and root hash.


## 🧮 Notation and Concepts

**1. Merkle Tree Root Calculation**

Given inputs:

- $uid$ := user_id,
- $did$ := device_id,
- $k$ := serialized lamport_key,
- $pq$ := pq_public_key,
- $t$ := device_token

We construct:

$$
inputs=[uid,did,k,pq,t]
$$

Compute leaf hashes:

$$
L_i=H(inputs[i])
$$


Construct Merkle Tree:

$$
T=BuildMerkleTree([L_1,L_2,...,L_n])
$$


Resulting root:

$$
rootHash=Root(T)=H(H(...H(L_1∣∣L_2)...))
$$


**2. OTP Validation**

Given OTP record:

- $C$ := otpEntry.Code
- $N$ := otpEntry.Nonce
- $S$ := otpEntry.Signature

Match:

$$
req.Msg==Creq.Nonce==N
$$


**3. Lamport Signature Verification**

Each bit of $msg = C || ":" || N$ is signed using:

$$
sig=Sign(msg,privKey)
$$

If already signed:

$$
Verify(msg,sig,pubKey)==true
$$

If not signed:

$$
newSig := Sign(msg, generatedKey.Private)
Store(newSig)
$$



**4. Signature Encoding/Decoding**

Signatures are encoded for storage/transmission:

$$
encodedSig := EncodeSignature(sig)
$$

Decoded during verification:

$$
decodedSig := DecodeSignature(encodedSig)
$$


5. OTP Expiration Check

Let $T_now = time.Now().Unix()$ and $T_expire = otpEntry.ExpiresAt$

Valid only if:

$$
T_now<T_expire
$$



## Summarized

- The Merkle tree ensures identity binding across multiple key materials.
- Lamport signatures are one-time-use, hence tied to OTP usage.
- OTPs are marked "burned" post-verification to prevent replay attacks.
- The handler includes retry logic with exponential backoff for robust database interaction.
- Lamport key pairs are deterministically derived per user/device using Argon2id.




