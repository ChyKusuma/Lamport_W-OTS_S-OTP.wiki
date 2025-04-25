# Workflow

Here’s a simplified workflow showing how signing and verification work with on-demand key generation:

Registration:

- 1. Client sends a RegisterRequest with userID and deviceID.

- 2. Server generates a LamportKeyPair using otp.GenerateLamportKeyPair(userID, deviceToken).

- 3. Server stores user.LamportKey (serialized public key), user.PubKey (Merkle root), and user.RootHash in keydb.

- 4. Client receives the private key (lamportKeyHex) and public key in the response.


OTP Request (Assuming Client Signs, as in RequestOTPHandler):

- 1. Client generates an OTP request with a signature for code + ":" + nonce using the private key.

- 2. Server verifies the signature using the stored public key (as modified in the previous response).


OTP Verification:

- 1. Client sends a VerifyRequest with userID, msg (OTP code), nonce, and LamportKey (public key).

- 2. Server validates the OTP and nonce.

- 3. If the OTP is already signed, it verifies the stored signature using otp.Verify and the stored public key.

- 4. If not signed, the server generates a new LamportKeyPair, signs the message, stores the signature, and updates the OTP status to “burned.”



```bash
+-------------------------------------------------------------+
|                   Lamport Key Workflow                      |
+-------------------------------------------------------------+

+---------------------+
| 1. Registration     |
+---------------------+
Client                  Server                          Database (keydb)
|                       |                                 |
| POST /register        |                                 |
| userID, deviceID ---->|                                 |
|                       |  GenerateLamportKeyPair         |
|                       |  (userID, deviceToken)          |
|                       |    - Seed: Argon2(userID,       |
|                       |      deviceToken) + nonce +     |
|                       |      randomBytes                |
|                       |    - PrivateKey: 67x32B (not    |
|                       |      stored)                    |
|                       |    - PublicKey: 67x32B (hashed  |
|                       |      15x per chain)             |
|                       |    - Merkle Root (WOTSPubKey)   |
|                       |  Serialize PublicKey ---------->| Store:
|                       |                                 | - user.LamportKey
|                       |                                 |   (serialized PubKey)
|                       |                                 | - user.PubKey
|                       |                                 |   (Merkle Root)
|                       |                                 | - user.RootHash
|                       |                                 |   (hex Merkle Root)
| <---- Response:       |                                 |
| lamportKeyHex         |                                 |
| (PrivateKey),         |                                 |
| PubKey, RootHash      |                                 |
|                       |                                 |
v                       v                                 v
Client stores PrivateKey securely (not stored on server)

+---------------------+
| 2. OTP Request      |
| (Client Signs)      |
+---------------------+
Client                  Server                          Database (otpdb)
|                       |                                 |
| Generate OTP Request  |                                 |
| - Signs (code:nonce)  |                                 |
|   with PrivateKey     |                                 |
| POST /otp             |                                 |
| userID, signature --->|                                 |
|                       |  Verify Signature:              |
|                       |  - Fetch user.LamportKey ------>|
|                       |  - Flatten PubKey               |
|                       |  - otp.Verify(code:nonce, sig,  |
|                       |    flattenedPubKey)             |
|                       |  Generate OTP, Nonce            |
|                       |  Store OTP -------------------->| Store:
|                       |                                 | - OTP, Nonce
|                       |                                 | - Signature (if verified)
| <---- Response:       |                                 |
| OTP, Nonce            |                                 |
|                       |                                 |
v                       v                                 v

+---------------------+
| 3. OTP Verification |
+---------------------+
Client                  Server                          Database (otpdb, keydb)
|                       |                                 |
| POST /verify          |                                 |
| userID, OTP, nonce,   |                                 |
| LamportKey ---------->|                                 |
|                       | Validate OTP, Nonce  ---------->| Fetch OTP
|                       | If OTP signed:                  |
|                       | - Decode otpEntry.Signature     |
|                       | - Fetch user.LamportKey ------->| Fetch PubKey
|                       | - Verify signature with         |
|                       |   flattenedPubKey               |
|                       | If OTP not signed:              |
|                       | - GenerateLamportKeyPair        |
|                       |   (on-demand)                   |
|                       | - Sign (OTP:nonce)              |
|                       | - Store Signature   ----------->| Update OTP:
|                       |                                 | - Signature
|                       |                                 | - Status: "burned"
|                       | *Recommendation*: Update ------>| Update:
|                       | user.LamportKey, RootHash       | - user.LamportKey
|                       |                                 | - user.RootHash
| <---- Response:       |                                 |
| Verification Result   |                                 |
|                       |                                 |
v                       v                                 v

+-------------------------------------------------------------+
| Key Characteristics:                                        |
| - Private Key: Generated on-demand, not stored on server    |
| - Public Key: Stored as serializedKey and Merkle Root       |
| - Signing: Uses ephemeral PrivateKey (server or client)     |
| - Verification: Uses stored PublicKey/Merkle Root           |
| - Security: One-time use, client manages PrivateKey         |
+-------------------------------------------------------------+

```