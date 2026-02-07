# Directory

* [Verification  models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Verify-Handler)
* [Signature models](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/wiki/Winternitz-One%E2%80%90Time-Signature)

## Overview

### 1. CLI Operations (Client-Listener)

Terminal 1: Setup SOTP Listener
```bash
cd desktop/lamport-otp/cli
go run main.go client-listen
```
![](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/blob/main/.github/workflows/client/Screenshot%202026-02-07%20at%2017.40.50.png)


### 2. CLI Operations (Client-Event)

Terminal 2: Setup OTP Listener
```bash
cd desktop/lamport-otp/cli
go run main.go payload
```
![](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/blob/main/.github/workflows/client/Screenshot%202026-02-07%20at%2017.41.25.png)


## 1. Transaction Flow (User to System)

![](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/blob/main/.github/workflows/client/txflow.svg)

### 1. Initialization Phase:

Step 1: Generate unique client ID
Step 2: Create secure key storage (0700 permissions)
Step 3: Initialize cryptographic modules


### 2.Server Connection Phase:

Step 4: Verify server is running (/health endpoint)
Step 5: Establish TCP connection on port 9443
Step 6: Perform Diffie-Hellman key exchange
Step 7: Derive symmetric encryption key


### 3. Real-time Setup Phase:

Step 8: Upgrade HTTP to WebSocket connection
Step 9: Add authentication headers
Step 10: Start ping/pong keepalive (10s interval)

Result: Terminal 1 is now in standby mode, waiting for OTP verification events with an established secure channel.


## Terminal 2: Request OTP Generation

```bash
cd desktop/lamport-otp/cli
go run main.go payload
```

![](https://github.com/ChyKusuma/Lamport_W-OTS_S-OTP/blob/main/.github/workflows/client/tm2.svg)


### 1. GUI Detection Phase:

Step 1: Check for GUI registration file
       Location: ~/.lamport-otp/registration.json
       Contains: user credentials and device token

If not found:
  - Enter wait mode (5 minute timeout)
  - Display instructions for starting GUI
  - Poll every 2 seconds for file creation


### 2. User Validation Phase:


Step 2: Read registration data
```bash
      Required fields:
        - current_code_name (user ID)
        - current_device_token
        - display_code_name
```

Step 3: Validate user ID format
      Expected: 64-character SHA-256 hash

If invalid format:
  - Query server endpoints for correct ID
  - Try: /get-user-by-device
         /get-user-info
         /get-user-by-token


### 4. OTP Request Phase:


Step 4: Construct OTP request
      Data structure:
```bash
INFO: 2026/02/07 17:40:35 main.go:58: Updated LAMPORT_OTP_TCP_PORT to 9443 and LAMPORT_OTP_TCP_ADDR to localhost:9443
👤 User: thisishowtheclientconnected
🎯 Purpose: bank_transaction

🕒 Current time: 1770460835
🕒 Human readable: 2026-02-07T17:40:35+07:00
⏰ Expiry time: 1770460865
⏰ Expiry human readable: 2026-02-07T17:41:05+07:00
📤 Sending request:
{"client_id":"293c6e26-6463-4de2-bcfb-f596e876f802","device_token":"4cdd3a11eb13791a7ccff4d8eb15404a46cb91625dd4e3a88e6a843a97075a09","expiry_time":1770460865,"purpose":"bank_transaction","timestamp":1770460835,"user_id":"e6c860c7b662a4ba3f9e057e8c636adbe59b78a336c45e59ab28135f336917a5"}
🌐 Sending to: http://localhost:8080/client/request-otp
✅ OTP request sent successfully
📋 Response:
  Transaction ID: 4b398bbc-6e7b-4520-bfba-550732d4abe6
  Status: otp_generated
  Expires at: 2026-02-07T17:41:05+07:00

📢 OTP has been sent to the user's GUI for signing.
Waiting for verification result...
(Run 'lamport-otp client-listen' in another terminal to monitor results)
```

Step 5: Send to server
      Endpoint: /client/request-otp
      Method: POST
      Timeout: 30 seconds


### 5. Server Processing Phase:


Step 6: Server receives request
      Validates:
        - User exists and is active
        - Device token matches
        - Timestamp is current (± tolerance)
        - Purpose is valid

Step 7: Generate OTP
      Creates Lamport hash chain
      Stores OTP_N for verification
      Returns transaction ID


### 6. Server report

Terminal 1 Output:

```bash
✅ Verification result: {"accountID":"829922292","clientID":"b914fc2f-0007-434b-9483-d5f005979165","event":"verification_result","otp":"8SKEGS2R","status":"burned","time":"2026-02-07T10:40:53Z","transactionID":"4b398bbc-6e7b-4520-bfba-550732d4abe6"}
INFO: 2026/02/07 17:41:00 listen.go:975: {"accountID":"829922292","clientID":"b914fc2f-0007-434b-9483-d5f005979165","level":"info","message":"Received verification result","otp":"8SKEGS2R","status":"burned","time":"2026-02-07T10:41:00Z","transactionID":"4b398bbc-6e7b-4520-bfba-550732d4abe6"}
```

This output is to determining phase for client to either grant acsess if it said ``valid`` and rejected otherwise. 