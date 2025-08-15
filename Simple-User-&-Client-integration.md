# Lamport OTP System Overview


# Directory

* [Register models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Register-Handler)
* [Request models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Request-Handler)
* [Verification  models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Verify-Handler)
* [Signature models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Winternitz-One%E2%80%90Time-Signature)

The Lamport OTP system is a secure, cryptographic authentication mechanism based on Lamport one-time signatures (a form of hash-based signatures). It acts as a "cryptographic magic box" by generating, signing, and verifying one-time passwords (OTPs) using unique, single-use keys derived from a user's private Lamport key pair. This ensures that each OTP can only be used once and is resistant to replay attacks, forgery, or interception due to its cryptographic properties.


```bash
+---------------+                  +----------------------+                  +----------------+                  +-------------------+
| Registered    |                  | Lamport OTP Server   |                  | Request Client |                  | Client Decision   |
| User (App)    |                  |("Crypto's Magic Box")|                  | (e.g., Bank)   |                  | Process           |
+---------------+                  +----------------------+                  +----------------+                  +-------------------+
      |                                       |                                      |                                        |
      | 1. Register (/register)               |                                      |                                        |
      |-------------------------------------->|                                      |                                        |
      | - Code name, device info, seed/key    | - Validates uniqueness               |                                        |
      |                                       | - Stores pub key, generates token/ID |                                        |
      |<--------------------------------------|                                      |                                        |
      | - Device ID, token, root hash         |                                      |                                        |
      |                                       |                                      |                                        |
      | 2. Request OTP (/request_otp)         |                                      |                                        |
      |-------------------------------------->|                                      |                                        |
      | - User ID, token, pub key, sig        | - Verifies sig & device              |                                        |
      |                                       | - Generates OTP, nonce, tx_id, exp   |                                        |
      |                                       | - Stores in otps DB (active)         |                                        |
      |<--------------------------------------|                                      |                                        |
      | - OTP, nonce, tx_id, expires_at       |                                      |                                        |
      |                                       |                                      |                                        |
      | 3. App auto-signs OTP+nonce locally   |                                      |                                        |
      |                                       |                                      |                                        |
      | 4. Share OTP & tx_id with Bank        |                                      |                                        |
      |---------------------------------------------------------------------------------------------------------------------->|
      |                                       |                                      | - Receives OTP & tx_id from user       |
      |                                       |                                      |   (via form/input)                     |
      |                                       |                                      |                                        |
      | 5. Verify OTP (/verify)               |                                      |                                        |
      |-------------------------------------->|                                      |                                        |
      | - User ID, OTP, nonce, sig, tx_id     | - Verifies: sig (Lamport), nonce,    |                                        |
      |                                       |   pub key match, not expired         |                                        |
      |                                       | - If valid: sets verified=true,      |                                        |
      |                                       |   burned=true in otps DB             |                                        |
      |<--------------------------------------|                                      |                                        |
      | - Status: valid, tx_id                |                                      |                                        |
      |                                       |                                      |                                        |
      |                                       | 6. Bank checks (/client_verify)      |                                        |
      |                                       |<-------------------------------------|                                        |
      |                                       | - OTP, tx_id                         |                                        |
      |                                       | - Verifies: exists, verified=true,   |                                        |
      |                                       |   burned=true, not expired in DB     |                                        |
      |                                       |------------------------------------->|                                        |
      |                                       | - Status: "valid"/"false", tx_id, err| - Receives validation report           |
      |                                       |                                      |                                        |
      |                                       |                                      | 7. Decide based on report              |
      |                                       |                                      | - Valid: Grant transaction             |
      |                                       |                                      | - False: Reject (e.g., show error)     |
      |                                       |                                      |                                        |
+---------------+                  +---------------------+                  +----------------+                  +-------------------+

```

## Key Components

- **User App (GUI):** Handles registration, OTP requests, signing, and verification. It stores the private key securely on the device and interacts with the API server.  
- **API Server:** The "magic box" that stores public keys, generates OTPs, verifies signatures, and maintains OTP states in a database (e.g., PostgreSQL via otpdb).  
- **Client (e.g., Banking System):** Integrates via the `/client_verify` endpoint to check if an OTP has been verified by the legitimate user. It does not handle sensitive keys or signatures—only queries the status.

The system prevents unauthorized access by tying every action to cryptographic proofs (signatures verified against the user's registered public key). OTPs are short-lived (e.g., 30 seconds validity) and marked as "burned" (used) after verification, preventing reuse.


## Interaction Between Registered User and Request User

- **Registered User (User A):** The individual who has registered a `code_name` (unique identifier) via the app. They own the private Lamport key and can generate/verify OTPs. This user initiates transactions (e.g., a bank transfer) and uses the app to prove their identity.  
- **Request User:** Refers to the same User A when requesting an OTP or verifying it. In banking integration, the "request" shifts to the bank (client) querying the server for validation after User A provides the OTP.

Only User A can successfully verify (and "burn") an OTP. An impostor cannot produce a valid signature, so OTP verification fails, and the bank receives `"false"` when checking.


## Step-by-Step Interaction and Integration

### 1. Registration (Registered User → Server)
1. User A opens the app, enters a `code_name` (min 12 chars), and generates a new seed or uses an existing private key.  
2. App generates a Lamport key pair and sends public key, device info, and code_name to `/register`.  
3. Server validates uniqueness, stores the public key in `keydb`, generates `device_token` and `root_hash` (Merkle root), and responds.  
4. App stores private key securely (e.g., LevelDB or .dat file).  

**Security:** Private key never leaves the device; server only sees the public key.

### 2. OTP Request (Request User → Server)
1. User A clicks "Request OTP" in the app.  
2. App sends `code_name`, `device_token`, and a signed timestamp to `/request_otp`.  
3. Server validates signature, generates OTP, nonce, transaction_id (UUID), and expiration (e.g., 30s).  
4. Stores OTP in `otpdb` as "active".  
5. Responds with OTP, nonce, transaction_id, expires_at.  
6. App displays OTP details to User A.

### 3. Signing and Verification (Registered User → Server)
1. App locally signs the message `"OTP:nonce"` using User A's private Lamport key.  
2. User A clicks "Verify OTP", sending signature, OTP, nonce, transaction_id to `/verify`.  

**Server Workflow:**
- Retrieves OTP from `otpdb` using OTP and transaction_id.  
- Verifies signature against stored public key.  
- Checks nonce and expiration.  
- If valid, marks OTP as `"verified=true"` and `"burned=true"` (prevents reuse).  
- Optionally allows key pair update.  

**Response:** Success or failure.  

**Cryptographic Magic:** Signature proves possession of private key without revealing it.

### 4. Client Integration (Banking System → Server)
1. User A provides OTP and transaction_id to the bank.  
2. Bank sends POST to `/client_verify` with JSON:  
```json
{"otp": "123456", "transaction_id": "550e8400-e29b-41d4-a716-446655440000"}
```  
3. Server checks OTP in `otpdb` for `"verified=true"` and `"burned=true"` and expiration.  
4. Responds with JSON:  
```json
{"status": "valid", "transaction_id": "..."} // grant  
{"status": "false", "transaction_id": "...", "error": "OTP not verified"} // reject
```  
5. Bank grants transaction if `"valid"`, rejects otherwise.

**Ease of Integration:** Bank only needs HTTP POST; no keys or crypto handling.


## Why Wrong User Requests Fail

- **Cryptographic Binding:** OTPs tied to User A’s public key. Only User A can sign to verify/burn OTP.  
- **Unique Identifiers:** Each OTP has a unique transaction_id and nonce. Intercepted OTPs cannot be verified without the private key.  
- **Expiration and Burning:** OTPs expire quickly (30s). Once burned, reuse is impossible.  
- **No Sensitive Data Leak:** Bank sees only yes/no report; server logs prevent tampering.  

**Edge Cases:**
- Wrong user requests OTP: fails device_token validation.  
- Impostor uses valid OTP but unverified: bank gets `"false"`.  
- Expired OTP: `"false"` with "OTP is expired".  
- Non-existent OTP: `"false"` with "OTP not found".  

**Security Guarantees:** Lamport signatures are quantum-resistant and one-time-use, ensuring malicious requests are rejected without granting access.

