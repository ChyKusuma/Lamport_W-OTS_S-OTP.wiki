# From [Leslie Lamport, 1979](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/Constructing-Digital-Signatures-from-a-One-Way-Function.pdf) to the Quantum World.


# Directory

* [Simple integration](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Simple-User-&-Client-integration)
* [Register models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Register-Handler)
* [Request models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Request-Handler)
* [Verification  models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Verify-Handler)
* [Signature models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Winternitz-One%E2%80%90Time-Signature)

# Introduction

The author's work is extended from [RFC-623](https://datatracker.ietf.org/doc/html/rfc6238) that combined and utilised [Winternitz One-Time Signatures (WOTS)](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/12/Constructing-Digital-Signatures-from-a-One-Way-Function.pdf)—a hash-based signature scheme proven to be secure even against quantum computers.

S-OTP works like a cryptographic “magic-box” that processes, validates, and verifies every OTP request before instructing the main server to either grant or deny access. Unlike traditional systems that simply compare OTP strings, S-OTP performs a full cryptographic verification of the digital signature tied to each OTP. This process ensures that every request is not only time-sensitive but also cryptographically bound to a specific user ID, device ID, and key pair that were securely registered during the initial enrollment phase.

![pqcsig](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/blob/main/.github/workflows/pqc/OTP%20PQC-new.png)

Each user’s identity (userID) and device fingerprint (deviceID) are combined and used as a deterministic seed to derive their private signing keys. These keys are then organized into a Merkle tree, allowing many one-time signatures to be verified using a single, reusable Merkle root hash. This setup ensures both forward secrecy and efficient key management without requiring storage of every public key.

We call it S-OTP because it leverages a Trust Device as a Signature authority to produce One-Time Passwords—OTP codes that are not only tied to the device and user, but also signed cryptographically, making them tamper-proof, non-replayable, and independently verifiable.
