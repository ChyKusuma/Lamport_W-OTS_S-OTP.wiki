This document describes the user registration handler in the handlers package, which processes HTTP POST requests to register new users in a one-time password (OTP) system leveraging Lamport signatures and Merkle trees. 

# Directory

* [Signature models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Winternitz-One%E2%80%90Time-Signature)

# Overview

![verify](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/blob/main/.github/workflows/verify/Screenshot%202025-07-16%20at%2001.48.01.png)



### 1. Verifying OTP 

verification process occurs in the Verify OTP Tab, where the user enters the Code Name, seed (or private key), and OTP to verify.

* User Interaction (GUI: Verify OTP Tab)
  * Enter Code Name:Entered in verifyUserIDEntry, must match state.CurrentCodeName and be ≥12 characters.

* Enter Seed:
  * For "Generate New Seed," entered in verifySeedEntry, must match state.CurrentSeedOrKey.
  * For "Enter Existing Seed," entered in verifyPrivateKeyEntry, must match state.CurrentSeedOrKey and have length 67*32*2.

* Enter OTP:
  * Entered in verifyOTPEntry, must match state.CurrentOTP or be a valid OTP from the server.

* Click Verify OTP:
  * Triggers the state.VerifyButton handler.

### 2. Verification Process (Client-Side: GUI)

* Input Validation:
  * Validates userID (non-empty, ≥12 characters, matches state.CurrentCodeName).
  * Validates seed or private key (non-empty, matches state.CurrentSeedOrKey, correct length for private key).
Validates OTP (non-empty).
  * Ensures registration data exists (state.CurrentDeviceID, state.CurrentDeviceToken, state.CurrentLamportKey, state.CurrentPubKey, state.CurrentNonce, state.CurrentOTPSignature).
  * Checks if OTP is expired locally (time.Now().After(state.CurrentOTPExpiresAt)).
  * Displays errors (e.g., " Code Name required", " Seed does not match registered seed", " OTP is expired") and logs them.


* Send Verification Request:
  * Constructs a core.VerifyOTPRequest with UserID, Msg (OTP), DeviceID, LamportKey, PubKey, DeviceToken, Nonce, and Signature.
  * Sends a POST /verify request to the server using utils.SendPost.


* Handle Response:
  * On success (200-299):Displays " OTP Verified" and " Signature Verified".
  * Updates otpStatusLabel to "OTP Status: Burned".
  * If key_update_allowed is true, calls core.UpdateKeyPair to rotate the key pair.
  * Clears state (CurrentOTP, OTPActive, CurrentOTPExpiresAt, CurrentOTPSignature).
  * Signals "burned" to stopChan to stop countdown/polling.
  * Enables RequestOTPButton and VerifyButton.

* On failure:
  * 401 Unauthorized: Displays " Invalid OTP".
  * 410 Gone: Displays " OTP is expired" or " OTP already used" based on the error message.
  * Other errors: Displays " Verification failed: <error>".
  * Enables buttons and logs the error.

* Verification Process (Server-Side: handlers/verify.go)
  * Validate Request:Ensures POST method and decodes JSON into VerifyRequest.
  * Validates fields (UserID, Msg, DeviceID, DeviceToken, Nonce, Signature).

* Check OTP Status:
  * Calls ValidateOTP(userID, otpCode) to check OTP status:
  * Retrieves OTP from otpdb using GetOTPByCode.
    * If not found, returns 404 Not Found.
    * If expired (ExpiresAt < current time or invalid), marks as expired and returns 410 Gone.
    * If used or burned, returns 410 Gone.
    * If active, proceeds to signature verification.

* Verify User and Keys:
  * Retrieves user from keydb. If not found, returns 404 Not Found.
  * Verifies PubKey matches user.PubKey.
  * Verifies Nonce matches otpEntry.Nonce.

* Verify Signature:
  * Constructs message (otpEntry.Code:otpEntry.Nonce).
  * Decodes Signature and verifies it using lamport.Verify with user.PubKey.
  * If invalid, returns 400 Bad Request or 401 Unauthorized.

* Update OTP:
  * Locks otpRootHashMutex for thread safety.
  * Updates OTP in otpdb to mark as used, burned, and verified.
  * Computes Merkle root hash using userID, DeviceID, and DeviceToken.

* Send Response:
  * Returns 200 OK with message, signature, root_hash, status, used, expires_at, signed_message, and key_update_allowed.
  * On error, returns appropriate status code (400, 401, 404, 410) with error message.


### 2.  ASCII Diagram for Registration and OTP Request

```bash
Client                                      Server
  |                                           |
  | --- Registration Process ---              |
  |  1. User enters Code Name                 |
  |     (min 12 chars)                        |
  |  2. Selects "Generate New Seed"           |
  |  3. Enters seed                           |
  |  4. Validates inputs:                     |
  |     a. Code Name non-empty, ≥12           |
  |     b. Seed non-empty                     |
  |  5. Generates device info                 |
  |     a. DeviceID, DeviceInfo               |
  |  6. Generates device token                |
  |  7. Generates Lamport key pair            |
  |     a. Derives from seed                  |
  |     b. Computes root hash                 |
  | --- POST /register ---------------------> |  (RegisterHandler)
  |  {user_id, device_token,                  |
  |   pub_key, root_hash,                     |
  |   key_choice, hashed_seed}                |
  |                                           |  1. Validate POST method
  |                                           |  2. Decode JSON request
  |                                           |  3. Validate fields
  |                                           |  4. Check user not exists
  |                                           |  5. Validate device token
  |                                           |  6. Store in keydb
  |                                           |     a. UserID, DeviceToken
  |                                           |     b. PubKey, RootHash
  |                                           |     c. HashedSeedOrKey
  | <--- 200 OK ----------------------------- |  {message: "User registered"}
  |  8. Update state:                         |
  |     a. CurrentCodeName                    |
  |     b. CurrentSeedOrKey                   |
  |     c. CurrentKeyChoice                   |
  |     d. CurrentDeviceToken                 |
  |     e. CurrentPubKey, RootHash            |
  |     f. CurrentLamportKey                  |
  |     g. CurrentDeviceID                    |
  |  9. Store private key (LevelDB)           |
  | 10. Show "✅ Registration successful"     |
  | 11. Enable RequestOTP, Verify buttons     |
  |                                           |
  | --- Request OTP Process ---               |
  |  1. User enters Code Name                 |
  |  2. Enters seed                           |
  |  3. Validates inputs:                     |
  |     a. Code Name matches                  |
  |     b. Seed matches                       |
  |     c. Device registered                  |
  |  4. Checks active OTP:                    |
  |     a. GetOTPStatusFromServer             |
  |     b. If active, show error              |
  |     c. If cooldown, show timer            |
  | --- POST /index ------------------------> |  (StatusHandler)
  |  {user_id, otp}                           |
  |                                           |  1. Validate POST method
  |                                           |  2. Decode JSON request
  |                                           |  3. Call ValidateOTP
  |                                           |     a. Retrieve OTP (otpdb)
  |                                           |     b. Check status (active, expired, burn)
  | <--- 200 OK/410/404 --------------------> |  {status, otp_status, remaining_seconds}
  |  5. Signs message (userID:token:ts)       |
  |     a. Loads private key (LevelDB)        |
  |     b. Uses lamport.Sign                  |
  | --- POST /request_otp ------------------> |  (RequestOTPHandler)
  |  {user_id, device_token,                  |
  |   pub_key, signature, timestamp,          |
  |   key_choice, seed_or_key,                |
  |   length_options}                         |
  |                                           |  1. Validate POST method
  |                                           |  2. Decode JSON request
  |                                           |  3. Validate fields, timestamp
  |                                           |  4. Retrieve user (keydb)
  |                                           |  5. Verify seed/key hash
  |                                           |  6. Verify pub_key
  |                                           |  7. Verify signature
  |                                           |  8. Generate OTP (otp.GenerateOTP)
  |                                           |  9. Store OTP (otpdb)
  | <--- 200 OK ----------------------------- |  {otp, nonce, expires_at, issued_at}
  |  6. Sign OTP (otp:nonce)                  |
  |  7. Update state:                         |
  |     a. CurrentOTP, OTPActive              |
  |     b. CurrentNonce, ExpiresAt            |
  |     c. CurrentOTPSignature                |
  |  8. Show "✅ OTP: <otp>", "✅ OTP Signed" |
  |  9. Start countdown/polling goroutines |
```

