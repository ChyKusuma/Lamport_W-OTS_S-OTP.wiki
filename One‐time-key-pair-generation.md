# Workflow

This document outlines the workflow for user registration, OTP request, and OTP verification using Lamport signatures with on-demand key generation. The workflow is based on the backend implementation in the provided Go code.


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
| userID, deviceID,     |                                 |
| deviceInfo, PubKey,   |                                 |
| SeedOrKey, IsSeed --->|                                 |
|                       |  Generate deviceToken           |
|                       |  If IsSeed:                     |
|                       |    GenerateLamportKeyPair       |
|                       |    (userID+SeedOrKey, deviceID) |
|                       |  Else:                          |
|                       |    Decode SeedOrKey (67x32B)    |
|                       |    Generate PublicKey, WOTSPub  |
|                       |  Store:                         |
|                       |    - user.LamportKey ---------->| - user.LamportKey
|                       |    - user.PubKey (Merkle Root)  |   (serialized PubKey)
|                       |    - user.RootHash (hex)        | - user.PubKey
|                       |                                 | - user.RootHash
| <---- Response:       |                                 |
| device_id,            |                                 |
| device_token,         |                                 |
| root_hash             |                                 |
|                       |                                 |
v                       v                                 v
Client stores PrivateKey in LevelDB and .dat file (0600 perms)

+---------------------+
| 2. OTP Request      |
| (Client Signs)      |
+---------------------+
Client                  Server                          Database (otpdb, keydb)
|                       |                                 |
| Generate OTP Request  |                                 |
| - Signs               |                                 |
|   (userID:deviceToken:|                                 |
|   timestamp) with     |                                 |
|   PrivateKey          |                                 |
| POST /request_otp     |                                 |
| userID, deviceToken,  |                                 |
| PubKey, Signature,    |                                 |
| KeyChoice, SeedOrKey->|                                 |
|                       |  Fetch user.LamportKey  ------->| Fetch PubKey
|                       |  Verify Signature:              |
|                       |  - Flatten PubKey               |
|                       |  - otp.Verify(message, sig,     |
|                       |    flattenedPubKey)             |
|                       |  Generate OTP, Nonce            |
|                       |  Store OTP, Nonce, Signature -->| Store:
|                       |                                 | - OTP, Nonce
|                       |                                 | - Signature
| <---- Response:       |                                 |
| otp, nonce,           |                                 |
| issued_at, expires_at |                                 |
|                       |                                 |
v                       v                                 v

+---------------------+
| 3. OTP Verification |
+---------------------+
Client                  Server                          Database (otpdb, keydb)
|                       |                                 |
| POST /verify          |                                 |
| userID, deviceID,     |                                 |
| deviceToken, OTP,     |                                 |
| nonce, Signature,     |                                 |
| PubKey -------------->|                                 |
|                       | Fetch OTP, Signature ---------->| Fetch OTP
|                       | If OTP signed:                  |
|                       | - Fetch user.LamportKey ------->| Fetch PubKey
|                       | - Verify signature with         |
|                       |   flattenedPubKey               |
|                       | If OTP not signed:              |
|                       | - GenerateLamportKeyPair        |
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
| - Private Key: 67x32B, stored client-side (LevelDB, .dat)   |
| - Public Key: 67x32B (hashed 15x), stored in keydb          |
| - Merkle Root: Stored as user.PubKey and user.RootHash      |
| - Signing: Client signs OTP requests; server may sign OTPs  |
| - Verification: Uses stored PublicKey/Merkle Root           |
| - Security: One-time use signatures, key rotation recommended |
+-------------------------------------------------------------+
```


## OverviewKey Generation: 
* Lamport key pairs are generated either deterministically (using a seed) or from a provided private key. The private key is stored client-side, while the public key and Merkle root are stored server-side.

* Storage: The server stores the serialized public key (user.LamportKey), Merkle root (user.PubKey), and root hash (user.RootHash) in keydb. The client securely stores the private key locally in LevelDB and a .dat file.

* Signing: The client signs OTP requests using the private key. The server verifies signatures using the stored public key.
OTP Workflow: OTPs are generated, signed, and verified with one-time-use Lamport signatures. The OTP status is updated to "burned" after verification.


## Workflow Steps

### 1. Registration

Description:The client registers a user with a unique `userID` and `deviceID`, generating or using a provided Lamport key pair. The private key is stored client-side, and the public key is stored server-side.

* Steps:

  * Client: 
Sends a POST /register request with userID, deviceID, deviceInfo, PubKey (Merkle root), SeedOrKey (seed or hex-encoded private key), and IsSeed flag.
  * Server:
Generates a deviceToken and computes a deterministic seed using userID and deviceToken.
If `IsSeed` is true, generates a new LamportKeyPair using `lamport.GenerateLamportKeyPair(userID + seedOrKey, deviceID)`.
If `IsSeed` is false, reconstructs the key pair from the provided hex-encoded private key `(seedOrKey)`, validating its length (67 segments of 32 bytes).
  * Stores the serialized public key `(user.LamportKey)`, Merkle root `(user.PubKey)`, and hex-encoded root hash `(user.RootHash)` in `keydb`.
  * Returns `device_id`, `device_token`, and `root_hash` in the response.

* Client:
  * Receives `device_id`, `device_token`, and `root_hash`.
  * Stores the private key in `LevelDB` and a `.dat` file (e.g., `<deviceToken>_<rootHash>.dat`) with 0600 permissions and file locking.
  * Updates local state with `CurrentDeviceID`, `CurrentDeviceToken`, `CurrentRootHash`, `CurrentLamportKey` `(public key)`, `CurrentPubKey (Merkle root)`, and `CurrentPrivateKey`.

Code Reference: core/register.go

* Key Details:
  * Private key: 67 segments of 32 bytes, not stored on the server.
  * Public key: 67 segments of 32 bytes (hashed 15 times per chain), stored serialized in keydb.
  * Merkle root (WOTSPubKey): Stored as user.PubKey and hex-encoded as user.RootHash.
  * File storage: Private key is written to a .dat file with exclusive locking and verified permissions.
  * Error handling: Validates deviceToken, rootHash, and private key length; retries file stat operations up to 3 times.



### 2. OTP Request

Description:The client requests an OTP by signing a message with the private key. The server verifies the signature and generates an OTP and nonce.

* Client:

  * Retrieves `CurrentRootHash` and `CurrentPubKey` from local state.
  * Validates keyChoice `("Generate New Seed" or "Use Existing Key")` and `seedOrKey`.
  * Signs a message `(userID:deviceToken:timestamp`) using SignMessage with the private key.
  * Sends a `POST /request_otp` request with `UserID, DeviceToken, PubKey (hex-encoded Merkle root), Signature, Timestamp, KeyChoice, SeedOrKey`, and `LengthOptions`.

* Server:

  * Retrieves the stored `user.LamportKey` from `keydb`.
  * Verifies the signature using `otp.Verify` with the flattened public key and the message `(userID:deviceToken:timestamp)`.
  * Generates an OTP and nonce, storing them in otpdb along with the verified signature (if applicable).
  * Returns `otp, nonce, issued_at,` and `expires_a`t in the response.

* Client:

  * Receives and stores `otp, nonce, issued_at,` and `expires_at`.


Code Reference: core/request.go

`Details: Message format: userID:deviceToken:timestamp.`

  * Signature: Generated client-side using the private key.
  * Verification: Server uses the stored public key to verify the signature.
  * Storage: `OTP, nonce,` and `signature` (if verified) are stored in `otpdb`.
  * Error handling: Validates `rootHash, pubKey, keyChoice,` and `seedOrKey` `length; returns detailed error messages.`


### 3. OTP Verification

Description: The client submits the OTP and nonce for verification, including a signature. The server verifies the OTP, nonce, and signature, updating the OTP status to "burned"

* Client:
  * Retrieves `CurrentPubKey` and `CurrentDeviceID` from local state.
  * Sends a POST /verify request with `UserID, DeviceID, DeviceToken, Msg (OTP code), Nonce, Signature,` and `PubKey (hex-encoded Merkle root)`.

* Server:
  * Retrieves the OTP and stored signature from `otpdb` and the public key from `keydb`.
  * Validates the OTP and nonce against otpdb.
  * If the OTP is already signed:
     * Decodes the stored signature and verifies it using `otp.Verify` with the flattened public key.
  * If the OTP is not signed: Generates a new `LamportKeyPair` on-demand.
     * Signs the message `(OTP:nonce)` with the new private key.
     * Stores the signature in `otpdb` and updates the `OTP` status to `"burned."`
     * Optionally updates `user.LamportKey` and `user.RootHash` in `keydb` (recommended for key rotation).
  * Returns the verification result.

* Client:
  * Receives the verification result (respStatus and respBody).


Code Reference: core/verify.goKey 

`Details:Message format: OTP:nonce for signing`.

* Signature verification: Uses the stored public key if the OTP is signed; otherwise, generates a new key pair.
* OTP status: Updated to "burned" after successful verification.
* Key rotation: Recommended to update user.LamportKey and user.RootHash after verification.
* Error handling: Validates CurrentPubKey and logs raw JSON payload for debugging.
 

