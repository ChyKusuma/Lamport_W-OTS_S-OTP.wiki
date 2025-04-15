# Registration Handler

This document describes the user registration handler in the handlers package, which processes HTTP POST requests to register new users in a one-time password (OTP) system leveraging Lamport signatures and Merkle trees. It includes the workflow, mathematical notations for cryptographic operations, and implementation details.

## Overview

The RegisterHandler function handles user registration by:
  - Validating and decoding incoming JSON requests.

  - Generating a device token and Lamport key pair.

  - Constructing a Merkle tree from user data.

  -  Storing user information in a database.

  -  Returning a JSON response with registration details.

The system integrates post-quantum cryptography and Lamport signatures to ensure secure OTP generation and verification, with Merkle trees providing efficient data integrity checks.


## Workflow

The registration process follows these steps:

- Request Validation:
  - Verify that the `HTTP` method is `POST`.

  - Decode the JSON request body into a RegisterRequest struct.

  - If DeviceID is empty, generate a unique one using `GetDeviceID()`.

- Device Token Generation:
  - Compute a device token as a SHA-256 hash of `UserID` and `DeviceID`.
  - See generateDeviceToken function for details.

- Lamport Key Pair Generation:
  - Generate a Lamport key pair using otp.GenerateLamportKeyPair(UserID, DeviceToken).
  - The public key is serialized for storage and response.

- Merkle Tree Construction:
  - Acquire a mutex lock to ensure thread-safe Merkle tree computation.

- Create Merkle tree leaves from:
  - UserID
  - DeviceID
  - Serialized Lamport public key
  - Post-quantum public key
  - Device token
  - Build the Merkle tree and compute its hex-encoded root hash.

- User Data Storage:
  - Create a User struct with registration details.
  - Store the user in the database using `keydb.Store(user)`.

- Response Construction:
  - Convert the Lamport public key to a list of hex strings.

- Return a JSON response with:
  - `device_id`: The assigned device ID.
  - `device_token`: The generated token.
  - `root_hash`: The Merkle tree root hash.
  - `lamport_key`: The hex-encoded Lamport public key.

- Error Handling:
  - Return appropriate HTTP status codes and error messages for invalid requests, serialization failures, or database errors.


## Notations

**1. Device Token Generation**

If the device_id is not provided, a random one is generated. The device token is then generated using a SHA-256 hash of the user_id and device_id:

$$
DeviceToken=SHA256(UserID∥DeviceID)
$$

**Step 2: Lamport Key Generation**

Next, the Lamport key pair is generated using the user_id and the device_token:

$$
(Lamport_SK,Lamport_PK)=GenerateLamportKeyPair(UserID,DeviceToken)
$$

- Lamport_SK: Private key (2 × 256 random 256-bit values)
- Lamport_PK: Public key (Hash of each private key entry)


**3. Merkle Tree Construction**

To ensure secure registration, the system constructs a Merkle tree. The Merkle tree leaves are generated using:

- user_id
- device_id
- serialized_lamport_public_key
- pq_public_key
- device_token

Each input is hashed:

$$
Leaf_i=SHA256(Input_i), for i=1 to 5
$$


Next, the internal nodes of the Merkle tree are computed:

$$
Node_p=SHA256(Node_l∥Node_r)
$$

The Merkle root is derived from these leaves:

$$
RootHash=MerkleRoot(Leaf_1,Leaf_2,...,Leaf_5)
$$



## Concepual diagram

```bash
                       [Merkle Root]
                             │
               ┌─────────────┴─────────────┐
               │                           │
        SHA256(Leaf1 ∥ Leaf2)       SHA256(Leaf3 ∥ Leaf4)
             │                           │
     ┌───────┴───────┐           ┌───────┴───────┐
     │               │           │               │
SHA256(UserID)  SHA256(DeviceID) SHA256(LamportKey)
                                         │
                                SHA256(PQPublicKey)
                                         │
                                SHA256(DeviceToken)

```
