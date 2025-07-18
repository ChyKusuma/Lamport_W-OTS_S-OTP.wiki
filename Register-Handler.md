This document describes the user registration handler in the handlers package, which processes HTTP POST requests to register new users in a one-time password (OTP) system leveraging Lamport signatures and Merkle trees.


# Directory

* [Request models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Request-Handler)
* [Signature models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Winternitz-One%E2%80%90Time-Signature)
* [Verification  models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Verify-Handler)
* [Cryptography](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/One%E2%80%90time-key-pair-generation)


## Overview

![registration process](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/blob/main/.github/workflows/register/Screenshot%202025-07-16%20at%2000.32.28.png)


### 1. User Interaction

* Enter Code Name:The user enters a Code Name in the codeNameEntry field, which serves as the userID. The Code Name must be at least 12 characters long to ensure uniqueness and security.
* If the Code Name is empty or shorter than 12 characters, the GUI displays an error `(" Code Name required" or " Code Name must be at least 12 characters")` and logs the failure `(logger.ErrorLogger)`.

* Choose Key Option:
  * The user selects one of two options via the `keyChoice` radio `group:Generate` 
  * New Seed: The user clicks a button it will generate a cryptographically secure rand seed between `12, 14,16` length chars.
  * Enter Existing Seed: The user enters a hex-encoded private key (67 segments of 32 bytes, serialized as hex) in the privateKeyEntry field. The key must be exactly 67*32*2 characters long (hex-encoded).
  * Click Register:When the user clicks the "Register" button, the registerButton handler is triggered, initiating the registration process.


### 2. Registration Process 

(Client-Side, from GUI and core/register.go)

* Input Validation:The GUI checks if the Code Name is non-empty and at least 12 characters long. If not, it displays an error and exits.
  * If "Generate New Seed" is selected, it verifies that generatedSeedLabel.Text is not empty. If empty, it displays " Generate a seed first" and exits.
  * If "Enter Existing Seed" is selected, it checks that privateKeyEntry.Text is not empty and has the correct length (67*32*2 for hex-encoded 67 segments of 32 bytes). If invalid, it displays " Private key required" or " Invalid private key length" and exits.


* Collect Device Information:
  * The client retrieves platform-specific device information using functions like `core.GetWindowsInfo, core.GetMacInfo, core.GetLinuxInfo, core.GetAndroidInfo`, or `core.GetIOSInfo`, depending on the operating system (runtime.GOOS).
  * If the platform is unsupported, it uses fallback info `(model: "Unknown Device", os_version: runtime.GOOS + " Unknown")`.
  * The MAC address is added to deviceInfo if available `(core.GetMACAddress)`.
  * If `os_version` is missing, it’s set to `runtime.GOOS + " " + runtime.GOARCH`.

    >  **🔐 Important Note**
    >  We do not collect or store any raw device identifiers or personal hardware data in any database.
    > ✅ Purpose: Device uniqueness for key binding.
    > ❌ Not for: Tracking, telemetry, or surveillance.

* Generate or Process Key Pair:
  * If Using a New Seed:The `core.Register` function calls `lamport.GenerateLamportKeyPair(userID+seedOrKey, deviceID)` to generate a deterministic Lamport key pair `(private key, public key, and WOTS public key) using the Code Name concatenated with the seed and the computed deviceID (from GetDeviceID(deviceInfo))`.
  * If key generation fails, an error is logged and returned, causing the GUI to display `" Registration failed: failed to generate key pair"`.

* If Using an Existing Key:
  * The provided `seedOrKey` is assumed to be a hex-encoded serialized private key (67*32 bytes).
  * The client decodes it `(hex.DecodeString)`, validates its length, and deserializes it into 67 segments of 32 bytes.
  * It generates the corresponding public key `(lamport.GeneratePublicKeyFromPrivate)` and WOTS public key `(lamport.GenerateWOTSPublicKey)`.
  * If any step fails `(decoding, length validation, or key generation)`, an error is logged and displayed.


* Serialize Private Key:
  * The private key is serialized using `keys.SerializePrivateKey` (gob encoding) for secure storage.
  * If serialization fails, an error is logged and displayed.

* Send Registration Request:
  * The client constructs a RegisterRequest `with:UserID: Code Name`.
  * DeviceID: Generated from deviceInfo using `GetDeviceID`.
  * DeviceInfo: Platform-specific device details.
  * PubKey: Hex-encoded WOTS public key.
  * SeedOrKey: The seed or private key provided.
  * IsSeed: Boolean indicating whether a seed or key was used.

The request is marshaled to JSON and sent to the server via POST /register using utils.SendPost.


* Handle Server Response:
  * If the server responds with 201 Created, the client parses the response to extract `device_id, device_token, and root_hash`. 
  * If any are missing or invalid, an error is logged and displayed.
  * If the response status is not 201, an error is logged and displayed (" Registration failed: <server message>").

* Store Private Key:
  * The client stores the private key in `LevelDB` using `keyManager.StoreKey(deviceToken, rootHash, privateKey)`.
  * It also writes the serialized private key to a `.dat` file in the `keys.KeyStoreDir` directory `(filename: <deviceToken>_<rootHash>.dat) with secure permissions (0600)`.
  * The file is locked using `unix.Flock` to prevent concurrent access, truncated, and written. Permissions are verified and corrected if needed.
  * If any storage operation fails `(LevelDB, file creation, locking, writing, or permissions)`, an error is logged and displayed.


* Update Application State:
  * The client updates the global state `(core.GetState)` with:`CurrentDeviceID: device_id` from the server.
  * CurrentDeviceToken: `device_token` from the server.
  * CurrentRootHash: `root_hash` from the server.
  * CurrentLamportKey: Public key segments.
  * CurrentPubKey: WOTS public key.
  * CurrentPrivateKey: Private key segments.
  * CurrentSeedOrKey: The seed or key used.
  * CurrentKeyChoice: The selected key choice.
  * CurrentCodeName: The Code Name.

The state is locked during updates to ensure thread safety.


* Registration Process (Server-Side, from handlers/register.go)

* Validate Request:
  * The server checks that the request is a POST to /register. If not, it returns 405 Method Not Allowed.
  * It decodes the JSON request into a RegisterRequest struct. If decoding fails, it returns 400 Bad Request.

* Validate UserID:
  * The server checks if the `UserID` (Code Name) is already registered in `keydb`. If so, it returns 409 Conflict.
  * It validates that UserID is non-empty and at least 12 characters long. If not, it returns 400 Bad Request.

* Generate or Validate Device ID:
  * If `DeviceID` is empty or `"unknown-device"`, the server generates a new `DeviceID` using `core.GetDeviceID(deviceInfo)`.
  * If generation fails, it returns 400 Bad Request.

* Validate Public Key:
  * The server decodes the provided PubKey (hex-encoded WOTS public key). 
  * It must be exactly 32 bytes long. If decoding fails or the length is invalid, it returns 400 Bad Request.

* Generate Device Token:
  * The server generates a deviceToken by hashing UserID and DeviceID using generateDeviceToken.

* Compute Merkle Tree:
  * The server hashes `SeedOrKey` (if provided) using SHA-256 to create `hashedSeedOrKey`.
  * It constructs a Merkle tree with leaves:SHA256(UserID)
  * SHA256(DeviceID)
  * SHA256(DeviceToken)
  * SHA256(HashedSeedOrKey) (if provided)

The leaves are hashed, and a Merkle tree is built using ``BuildLeaves and ``BuildTree. The root hash is computed as `RootHashHex`.

* Store User:
  * The server creates a `models.User` record `with:UserID: Code Name`.
  * DeviceID: Generated or provided device ID.
  * DeviceToken: Generated token.
  * PubKey: Decoded WOTS public key.
  * RootHash: Computed Merkle root hash.
  * LamportKey: Same as PubKey.
  * Index: 0 (for key usage tracking).
  * HashedSeedOrKey: Hashed seed or key.

The user is stored in `keydb` using `keydb.Store`. If storage fails, it returns 500 Internal Server Error.


* Send Response:
  * The server responds with 201 Created and a JSON payload containing:device_id: Device ID.
  * device_token: Device token.
  * root_hash: Merkle root hash.
  * pub_key: Provided public key.

If JSON encoding fails, it returns 500 Internal Server Error.



### 3. Conceptual Merkle tree diagram

```bash
                     [Merkle Root]
                           │
             ┌─────────────┴─────────────┐
             │                           │
 SHA256(Leaf_1 ∥ Leaf_2)         SHA256(Leaf_3 ∥ Leaf_4)
             │                           │
     ┌───────┴───────┐           ┌───────┴───────┐
     │               │           │               │
SHA256(UserID)  SHA256(DeviceID) SHA256(DeviceToken) SHA256(HashedSeedOrKey)*
                                         (* optional, included if SeedOrKey provided)


```

### 4. ASCII Diagram for Registration Flow


```bash

Client                              Server
  |                                  |
  |  1. User enters Code Name       |
  |     (min 12 chars)             |
  |  2. Selects key choice:         |
  |     a. Generate New Seed        |
  |     b. Enter Existing Key       |
  |  3. Validates inputs:           |
  |     a. Code Name non-empty      |
  |     b. Seed or key provided     |
  |     c. Key length (67*32*2)     |
  |  4. Collects device info:       |
  |     a. OS-specific details      |
  |     b. MAC address (if avail)   |
  |     c. Fallback for unsupported |
  |  5. Generates device_id         |
  |     (GetDeviceID(device_info))  |
  |  6. Generates key pair:         |
  |     a. New seed: deterministic  |
  |     b. Existing key: decode,    |
  |        generate pub/WOTS keys   |
  |  7. Serializes private key      |
  | --- POST /register ------------->|  (RegisterHandler)
  |  {user_id, device_id,           |
  |   device_info, pub_key,         |
  |   seed_or_key, is_seed}         |
  |                                  |  1. Validate POST method
  |                                  |  2. Decode JSON into RegisterRequest
  |                                  |  3. Validate user_id (min 12 chars)
  |                                  |  4. Check user_id not registered (keydb.Get)
  |                                  |     a. Return 409 Conflict if exists
  |                                  |  5. Generate device_id if empty
  |                                  |     (GetDeviceID(device_info))
  |                                  |  6. Validate pub_key (32 bytes, hex)
  |                                  |  7. Generate device_token
  |                                  |     (hash user_id, device_id)
  |                                  |  8. Hash seed_or_key (SHA-256)
  |                                  |  9. Build Merkle tree:
  |                                  |     a. Leaves: SHA256(user_id),
  |                                  |        SHA256(device_id),
  |                                  |        SHA256(device_token),
  |                                  |        SHA256(hashed_seed_or_key)*
  |                                  |     b. Compute root_hash
  |                                  | 10. Store user in keydb (keydb.Store)
  |                                  |     a. user_id, device_id, device_token
  |                                  |     b. pub_key, root_hash, lamport_key
  |                                  |     c. hashed_seed_or_key, index=0
  | <--- 201 Created ----------------|  {device_id, device_token, root_hash, pub_key}
  |  {device_id, device_token,      |
  |   root_hash, pub_key}           |
  |  8. Store private key:          |
  |     a. LevelDB (keyManager)     |
  |     b. .dat file (0600 perms)   |
  |  9. Update state:               |
  |     a. device_id, device_token  |
  |     b. root_hash, lamport_key   |
  |     c. pub_key, private_key     |
  |     d. seed_or_key, key_choice  |
  |     e. code_name                |
  | 10. Display "✅ Registration     |
  |     successful"                 |
```