RequestOTPHandler is the main HTTP handler for processing client requests to generate a Lamport-based One-Time Password (OTP) in a post-quantum secure manner. This endpoint is accessible via POST /request_otp and includes verification, rate-limiting, and secure OTP generation using a hybrid Lamport+Merkle scheme.


## 🔄 Workflow

| Step | Operation                                                                 |
|------|---------------------------------------------------------------------------|
| 1    | **Verify HTTP Method**: Reject non-POST requests with `405 Method Not Allowed`. |
| 2–3  | **Parse JSON Request**: Decode the request body into the `OTPRequest` structure. |
| 4–5  | **User Validation**: Ensure `UserID` and `DeviceToken` match data in `keydb`. |
| 6    | **Rate Limiting**: Block new OTP issuance if a valid one already exists. |
| 7–8  | **Choose OTP Length**: Randomly select from `[6, 8, 10]` for better variability. |
| 9    | **Generate OTP & Nonce**: Use `otp.GenerateOTP()` with `UserID`, `DeviceToken`, and chosen length. |
| 10–11| **Timestamp OTP**: Set `issuedAt = now`, `expiresAt = now + 180s`. |
| 12   | **Store in DB**: Save the OTP, nonce, client signature, and timestamps in `otpdb`. |
| 13–14| **Respond**: Return a JSON object with OTP details and status. |


## 📦 Data Structures

### ✅ `OTPRequest`

| Field        | Type       | Description                                        |
|--------------|------------|----------------------------------------------------|
| `UserID`     | `string`   | Unique user identifier.                           |
| `DeviceToken`| `string`   | Token to bind the request to a specific device.   |
| `LamportKey` | `[][]byte` | Lamport public key used for OTP verification.     |
| `Signature`  | `string`   | Signature signed by client for authentication.    |



## 🔁 Concurrency

A global sync.Mutex named otpRootHashMutex protects against concurrent access/modification of the Lamport root hash. This ensures that OTPs are not issued with overlapping Merkle tree states.



##  Notations

📌 Key Concepts

- $H(x) → A$ secure hash function (e.g., SHA-256 or SHAKE256)
- $SK, PK → Lamport/WOTS$ secret and public keys
- $m → Message$ (in this case, could be OTP metadata or a nonce)
- $σ → Signature$


🔐 OTP Generation

Let:

- $UID$ be the `user_id`
- $DID$ be the `device_token`
- $L ∈ {6, 8, 10}$ be the `OTP` length (chosen randomly)
- $seed := H(UID || DID)$
- $nonce := H(seed || ts)[:L]$ where $ts = current timestamp$

This ensures:

- Deterministic derivation per user-device-time window
- Expiry-safe one-time use
- Collisions are minimized using timestamp as salt


✍️ Signature Verification

To prevent unauthorized requests:

Let:

- $m = UID || DID || LamportKey$
- Client sends signature $σ = Sign(m, SK)$
- Server checks:  $Verify(m, σ, PK) == true$

This ensures: The request originates from a user possessing the correct private key Integrity and origin of the OTP request are preserved

⌛ Expiration

Each OTP has:
- issued_at = now
- expires_at = issued_at + 180

The time check ensures:
`now < expires_at ⇒ OTP valid`
Otherwise, user must wait before reissuing a new OTP.


## Summarized

🔄 Randomized OTP length introduces entropy for human-readable codes.

✅ OTP + nonce combo allows safe replay prevention.

🛡 Signature + device token verification protects against spoofing or token theft.

💽 Database uses Lamport-root-hash or Merkle root for tracking issued keys.
