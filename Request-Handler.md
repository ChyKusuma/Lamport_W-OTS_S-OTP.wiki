This document describes the user registration handler in the handlers package, which processes HTTP POST requests to register new users in a one-time password (OTP) system leveraging Lamport signatures and Merkle trees.


# Directory

* [Request models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Request-Handler)
* [Signature models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Winternitz-One%E2%80%90Time-Signature)
* [Verification  models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Verify-Handler)
* [Cryptography](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/One%E2%80%90time-key-pair-generation)


## Overview

![request](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/blob/main/.github/workflows/request/Screenshot%202025-07-16%20at%2001.04.02.png)


### 1. User Interaction

* Enter Code Name:
  * The user enters their Code Name (used as userID) in the `requestUserIDEntry`` field. This must match the Code Name used during registration and be at least 12 characters long.
  * If empty or too short, the GUI displays an error `(" Code Name required" or " Code Name must be at least 12 characters")`` and logs the failure (logger.ErrorLogger).


* Enter Seed:
  * If the user registered with `"Generate New Seed,"` they enter the seed in the `requestSeedEntry` field, which appears based on the `state.CurrentKeyChoice`. The seed must match the one used during registration `(state.CurrentSeedOrKey)`.
  * If the user registered with `"Enter Existing Seed,"` the `requestPrivateKeyEntry` field appears instead, and they enter the hex-encoded private key (67322 characters). This must match the registered key.
  * If the seed or private key is empty or invalid (e.g., wrong length for a private key), the GUI displays an error `(" Seed required", " Private key required"`, or `" Invalid private key length")` and logs the failure.

* Click Request OTP:
  * The user clicks the "Request OTP" button, triggering the `state.RequestOTPButton` handler to initiate the OTP generation process.

### 2. OTP Request Process (Client-Side, from GUI and core/request.go, core/sign.go)

* Input Validation:
  * Code Name:
    * The GUI checks if userID is non-empty and at least 12 characters long. If not, it displays an error and exits.
    * It verifies that userID matches `state.CurrentCodeName`. If not, it displays `" Code Name does not match registered Code Name"` and exits.


 * Seed or Key:
    * If `state.CurrentKeyChoice` is "Generate New Seed," it checks that `requestSeedEntry.Text` is non-empty and matches `state.CurrentSeedOrKey`. If not, it displays " Seed required" or " Seed does not match registered seed" and exits.
    * If `state.CurrentKeyChoice` is "Enter Existing Seed," it checks that `requestPrivateKeyEntry`.Text is non-empty, has the correct length (67*32*2), and matches `state.CurrentSeedOrKey`. 
    * If not, it displays " Private key required", " Invalid private key length", or " Private key does not match registered key" and exits.


 * Registration Data:
    * It ensures the device is registered by checking `state.CurrentCodeName, state.CurrentSeedOrKey, and state.CurrentKeyChoice` are non-empty. If not, it displays `" Device not registered"` and exits.
    * It verifies that `state.CurrentDeviceToken, state.CurrentPubKey, and state.CurrentRootHash are non-empty`. If not, it displays " Device not registered or missing root hash" and exits.


  * Check for Active OTP:
    * The client checks if an OTP is already active `(state.CurrentOTP != "")`.
    * It queries the server using `core.GetOTPStatusFromServer(apiBase, userID, state.CurrentOTP, "/index", state.CurrentDeviceToken, nil, "")` to check the OTP’s status.
       * If the OTP is `"active,"` it displays `" An active OTP exists`. Please wait until it expires.`", shows " OTP Signed",` and `exits`.
       * If the OTP is not found or has no remaining time `(remaining == 0)`, it proceeds with the new OTP request.
       * If a cooldown period exists `(remaining > 0)`, it displays the cooldown time `(": X seconds")`, disables the OTP request button, and starts a goroutine to update the cooldown timer every second until it ends, then enables the button and clears the UI.


  * Request OTP with Retry Logic:
    * The client attempts to request an OTP up to maxRetries (3) times by calling core.RequestOTP(apiBase, userID, deviceToken, keyChoice, seedOrKey).
    * In core.RequestOTP:
       * It retrieves `state.CurrentRootHash, state.CurrentPubKey, and state.DeviceInfo` (assumed to be stored during registration).
       * It validates the deviceToken using `ValidateDeviceToken(userID, deviceInfo, deviceToken)`. If invalid, it returns an error.
       * It checks that `rootHash` and pubKey are non-empty, and `keyChoice` is valid ("Generate New Seed" or "Use Existing Key").
       * If `keyChoice` is "`Use Existing Key,"` it verifies `seedOrKey` length (67*32*2).
       * It creates a message to sign `(userID:deviceToken:timestamp)` using the current Unix timestamp.
       * It calls `core.SignMessage` to generate a Lamport signature for the message.

  * Sign Message (in core/sign.go):
    * core.SignMessage(apiBase, userID, deviceToken, message):
       * Retrieves `state.CurrentRootHash` and `state.CurrentPrivateKey`.
       * If `privateKey` is empty, it attempts to load it from `LevelDB` using `keyManager.LoadKey(deviceToken, rootHash)`.
       * It validates that `rootHash` and `privateKey` are non-empty.
       * It creates a copy of the private key to avoid modifying the original (critical for one-time signatures).
       * It signs the message using `lamport.Sign(message, keyPair)`, producing a signature with a random string and hashed private key segments.
       * The signature is encoded to hex using `lamport.EncodeSignature`.
       * The copied private key is zeroed out and set to nil for security.
       * If any step fails (e.g., missing keys, signing errors), it returns an error, logged, and displayed in the GUI (" Failed to sign OTP: <error>").

  * Send OTP Request:
     * The client constructs a RequestOTPRequest with:
        * UserID: Code Name.
        * DeviceToken: From `state.CurrentDeviceToken`.
        * PubKey: Hex-encoded `state.CurrentPubKey`.
        * Signature: From `core.SignMessage`.
        * Timestamp: Current Unix timestamp.
        * KeyChoice: From `state.CurrentKeyChoice`.
        * SeedOrKey: Provided seed or private key.
        * LengthOptions: From `state.LengthOptions`.

    * The request is marshaled to JSON and sent to POST /request_otp using `utils.SendPost`.
    * If the request fails or the response status is not 200 OK, an error is logged and displayed (" OTP request failed: <error>").
    * If the response is successful, it extracts `otp, nonce, expires_at,` and `issued_at`. If any are missing or invalid, it returns an error.

  * Handle Specific Errors with Retries:
    * If the server returns `"Invalid public key,"` the client attempts to update the key pair using `core.UpdateKeyPair(apiBase, userID, deviceToken)` and retries the OTP request.
    * If errors like `"Invalid seed or key"` or `"404 page not found"` occur, it displays the error and exits.
    * If all retries fail, it displays `" OTP request failed after 3 retries: <error>"`.

  * OTP:
    * The client constructs a message `(otp:nonce)` and signs it using `core.SignMessage`, producing a Lamport signature.
    * If signing fails, it displays `" Failed to sign OTP: <error>"` and exits.


  * Update State and UI:The client updates the state (state.Lock()):state.CurrentOTP: Generated OTP.
    * state.OTPActive: Set to true.
    * state.CurrentNonce: Server-provided nonce.
    * state.CurrentOTPExpiresAt: expires_at as a time.Time.
    * state.CurrentOTPSignature: OTP signature.

  * The GUI displays:
    * " OTP: <otp>" in requestStatusLabel.
    * " OTP Signed" in signedStatusLabel.
    * The copyButton is shown and enabled for copying the OTP.
    * The countdownLabel shows the remaining time (": MM:SS") until expiration.
    * The RequestOTPButton and VerifyButton are enabled.

  * Countdown and Polling Goroutines:
     * Countdown Goroutine:
         * Updates `countdownLabel` every second with the remaining time until `state.CurrentOTPExpiresAt`.
         * If the OTP expires, it sets countdownLabel to `"OTP expired",` clears the state `(CurrentOTP, OTPActive, CurrentOTPExpiresAt, CurrentOTPSignature),` and sets `otpStatusLabel` to `"OTP Status: Expired"`.
         * If signaled via `stopChan` (e.g., "burned," "expired"), it updates countdownLabel and otpStatusLabel with the status, clears the state, and enables buttons.


  * Polling Goroutine:
     * Polls the server every 5 seconds using core.GetOTPStatusFromServer for up to 2 minutes.
         * If the status is `"burned"` or `"expired,"` it updates `otpStatusLabel, signals stopChan, clears the state, and enables buttons`.
         * If a timeout occurs, it sets `otpStatusLabel` to `" Timeout", signals stopChan,` and enables `buttons.
         * If polling fails, it retries up to 3 times with exponential backoff, then displays the error in `otpStatusLabel`.


### 3. OTP Request Process (Server-Side, from handlers/request.go)

* Validate Request:
  * The server checks that the request is a POST to /request_otp. If not, it returns 405 Method Not Allowed.
  * It reads and decodes the JSON body into an OTPRequest struct. If invalid, it returns 400 Bad Request.

* Validate Fields:
  * It ensures `UserID, DeviceToken, PubKey, Signature,` and `KeyChoice` are non-empty. If not, it returns 400 Bad Request.
  * It validates `KeyChoice` ("Generate New Seed" or "Use Existing Key") and SeedOrKey (non-empty; for existing key, length must be 67*32*2).
  * It checks the Timestamp is within ±5 minutes of the current time to prevent replay attacks.

* Verify User:
  * It retrieves the user record from `keydb` using `UserID`. If not found, it returns 404 Not Found.
  * It verifies that `user.PubKey` is non-empty. If empty, it returns 401 Unauthorized.
  * It checks that the SHA-256 hash of `SeedOrKey` matches `user.HashedSeedOrKey`. If not, it returns 401 Unauthorized.
  * It decodes PubKey (hex) and verifies it matches `user.PubKey`. If not, it returns 401 Unauthorized.

* Verify Signature:
  * It decodes the Signature using `lamport.DecodeSignature`.
  * It constructs the message `(userID:deviceToken:timestamp)` and verifies the signature using `lamport.Verify` with `user.PubKey`.
  * If verification fails or the signature is invalid, it returns 400 Bad Request or 401 Unauthorized.

* Generate OTP:The server locks otpRootHashMutex for thread safety.
  * It randomly selects an OTP length `(6, 8, or 10 digits)` from `lengthOptions`.
  * It generates an OTP and nonce using `otp.GenerateOTP(userID, deviceToken, length, user.PubKey)`.
  * It retrieves the latest OTP record from `otpdb` to get `IssuedAt` and `ExpiresAt`.
  * If any step fails, it returns 500 Internal Server Error.


* Send Response:
  * The server responds with 200 OK and a JSON payload:status: "OTP issued"
    * otp: Generated OTP
    * nonce: Generated nonce
    * expires_at: OTP expiration timestamp
    * issued_at: OTP issuance timestamp
    * message: "OTP generated successfully."
  * If encoding fails, it returns 500 Internal Server Error.


### 4. ASCII diagram reflects the OTP request process

```bash
Client                                Server
  |                                     |
  |  1. User enters Code Name           |
  |     (min 12 chars)                  |
  |  2. Enters seed (if new seed)       |
  |     or private key (if existing)    |
  |  3. Validates inputs:               |
  |     a. Code Name non-empty,         |
  |        matches registered           |
  |     b. Seed/key non-empty,          |
  |        matches registered           |
  |     c. Key length (67*32*2)         |
  |     d. Device registered            |
  |     e. Token, pubKey, rootHash      |
  |  4. Checks for active OTP:          |
  |     a. Calls GetOTPStatusFromServer |
  |     b. If active, show error        |
  |     c. If cooldown, show timer      |
  |  5. Signs message (userID:token:ts) |
  |     a. Loads private key (LevelDB)  |
  |     b. Uses lamport.Sign            |
  |     c. Encodes signature (hex)      |
  | --- POST /request_otp ------------->|  (RequestOTPHandler)
  |  {user_id, device_token,            |
  |   pub_key, signature, timestamp,    |
  |   key_choice, seed_or_key,          |
  |   length_options}                   |
  |                                     |  1. Validate POST method
  |                                     |  2. Decode JSON into OTPRequest
  |                                     |  3. Validate fields (user_id, token, etc.)
  |                                     |  4. Validate key_choice, seed_or_key
  |                                     |  5. Check timestamp (±5 min)
  |                                     |  6. Retrieve user from keydb
  |                                     |     a. Return 404 if not found
  |                                     |  7. Verify seed_or_key hash
  |                                     |     a. Return 401 if mismatch
  |                                     |  8. Verify pub_key matches
  |                                     |     a. Return 401 if mismatch
  |                                     |  9. Decode and verify signature
  |                                     |     a. Return 400/401 if invalid
  |                                     | 10. Generate OTP and nonce
  |                                     |     a. Random length (6,8,10)
  |                                     |     b. Use otp.GenerateOTP
  |                                     | 11. Retrieve OTP record (otpdb)
  |                                     | 12. Lock otpRootHashMutex
  | <--- 200 OK ------------------------|  {status, otp, nonce, expires_at, issued_at}
  |  {otp, nonce, expires_at,           |
  |   issued_at, message}               |
  |  6. Handle errors with retries:     |
  |     a. Invalid pub_key: UpdateKeyPair |
  |     b. Invalid seed/key: Show error   |
  |     c. 404: Show server error       |
  |  7. Sign OTP (otp:nonce):           |
  |     a. Use core.SignMessage         |
  |     b. Store signature              |
  |  8. Update state:                   |
  |     a. CurrentOTP, OTPActive        |
  |     b. CurrentNonce, ExpiresAt      |
  |     c. CurrentOTPSignature          |
  |  9. Update UI:                      |
  |     a. Show "✅ OTP: <otp>"         |
  |     b. Show "✅ OTP Signed"         |
  |     c. Enable copyButton            |
  |     d. Show countdown (MM:SS)       |
  | 10. Start countdown goroutine:      |
  |     a. Update timer every second    |
  |     b. Clear state on expiration    |
  |     c. Show "OTP Status: Expired"   |
  | 11. Start polling goroutine:        |
  |     a. Poll status every 5s         |
  |     b. Update "OTP Status: burned/expired" |
  |     c. Clear state on burn/expire   |
  |     d. Timeout after 2 minutes      |
```

