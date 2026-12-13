**Behavioral Authentication & Secure Vault**  
Çankaya University · CENG407 · Agile / Lean Software Project  
2026–2027 · Version 0.1 · 13 December 2026

**Contents**

1. [Architecture overview](#1-architecture-overview)
2. [Deployment, modules and interfaces](#2-deployment-modules-and-interfaces)
3. [Enrollment and signed login](#3-enrollment-and-signed-login)
4. [Continuous verification and session policy](#4-continuous-verification-and-session-policy)
5. [Vault encryption and access control](#5-vault-encryption-and-access-control)
6. [Design decisions and trade-offs](#6-design-decisions-and-trade-offs)
7. [Verification and requirements traceability](#7-verification-and-requirements-traceability)

## 1. Architecture overview

A user leaves the vault open and another person starts typing. The behavioral model can flag the change. If the session service restricts access, the local vault stops returning credentials and the desktop clears any visible secrets. To resume work, the user must satisfy both the session policy and the vault unlock policy. [1–3]

```mermaid
flowchart TD
    U["User"] --> UI["React and TypeScript interface"]
    UI --> B["Electron bridge and local adapters"]
    B <-->|"Challenge and signed result"| D["Device simulator"]
    B -->|"Consented monitoring"| A["Behavioral verifier"]
    B <-->|"Authentication and status"| S["FastAPI session policy"]
    A -->|"Risk and quality"| S
    B -->|"Local operations"| V["Vault service"]
    S -->|"Session decision"| V
    S --> M[("SQLite metadata and audit")]
    V --> F[("Encrypted vault file")]
```

*Figure 1. Logical components of the desktop MVP. The session decision reaches the vault through a local adapter. The arrows describe information flow, independent of process placement.*

### Scope and evidence

**Documented baseline.** The 24 November sprint revision records paired-device registration, signed login verification, a session service, encrypted vault operations and shared behavioral features. The team demonstrated a successful simulator login and rejection of a failed scan through the command-line client. [1, 2]

**Target architecture.** The diagrams describe the integrated MVP. Desktop enforcement, risk-driven reauthentication and automatic locking require end-to-end evidence. The sprint plan schedules feature freeze for 13 December and the internal MVP release for 23 December 2026. [2]

**System boundary.** The prototype protects the application and its vault. Operating-system login, physical fingerprint sensing, mobile approval, autofill and synchronization fall outside the desktop release. Mouse features and a simulated three-finger sequence remain optional. [1, 2, 5]

## 2. Deployment, modules and interfaces

The proposed deployment runs on one desktop. Electron hosts the React and TypeScript interface. A restricted bridge passes named operations to local Python workers. A FastAPI service runs under Uvicorn on the loopback interface and manages session metadata in SQLite. The team must still confirm the final process layout and demonstrate one target operating system. [1–3]

### Module responsibilities

| Module | Responsibility | Data boundary |
| --- | --- | --- |
| Desktop · `apps/desktop` | Present enrollment, session status, prompts and vault actions. Validate bridge requests. | Display only authorized results. Discard stale responses and sensitive views on lock. |
| Behavior · `packages/behavioral_ai` | Extract timing features, select the claimed profile and assess each window. | Keep profiles local. Forward only the score, quality and context required by policy. |
| Device · `packages/device_protocol` | Enroll simulated finger slots and sign challenge responses. | Keep the signing key in the simulator. Send the public key at pairing. |
| Backend · `services/backend` | Check caller and owner, verify proofs, manage session transitions and record events. | Store identity and policy metadata. Exclude vault contents and private keys. |
| Vault · `packages/security/vault` | Derive keys, unlock locally and enforce access on each credential operation. | Persist encrypted records. Keep usable keys inside the local security worker. |

### Interface contracts

| Interface | Contract and status |
| --- | --- |
| `POST /v1/users` and `POST /v1/devices/pair` | Register an account and bind a public key to its owner. The sprint plan records these capabilities. Route names follow the blueprint draft. |
| `POST /v1/auth/challenges` and `POST /v1/auth/verify` | Issue a login challenge, then verify the signed outcome. The baseline covers login. Fresh reauthentication requires additional purpose and attempt checks. |
| Session and risk API | Target operations cover status, revocation, risk submission and reauthentication. Authenticate the caller and verify ownership before acting on a session ID. |
| Local vault interface | Create, unlock, lock, list, reveal, add, edit and delete through a restricted adapter. The backend receives no master passphrase, credential or vault key. |

### Persistence and startup

A user owns devices and sessions. Each challenge refers to one user, device and session. Security events record time, source, outcome and a sanitized reason. The behavioral profile and encrypted vault have separate local lifecycles. On startup the desktop must establish valid session context before enabling protected operations. A cached dashboard state cannot authorize access.

## 3. Enrollment and signed login

Enrollment establishes the association between an account and a device. The pairing service validates a short-lived, single-use credential and registers the simulator’s Ed25519 public key. The simulator records test finger identifiers for that user and device. The interface tracks pairing, behavioral profile readiness and active session status separately. [1–3]

```mermaid
sequenceDiagram
    participant C as Desktop client
    participant D as Simulator
    participant S as Auth service
    participant V as Local vault
    C->>S: Request login challenge
    S-->>C: Fresh nonce and pending session context
    C->>D: Present challenge for simulated scan
    D-->>C: Signed scan outcome
    C->>S: Submit signed proof
    S->>S: Check key, context, freshness and result
    alt Valid proof and eligible session
        S-->>C: Consume challenge and return TRUSTED
        C->>V: Request local unlock with passphrase
        V-->>C: Return status after policy and key checks
    else Failed or invalid proof
        S-->>C: Deny access
    end
```

*Figure 2. Login for a previously paired device. The final local unlock is a separate step in the target desktop flow.*

### Verification rules

**Issue.** The service creates a fresh nonce, associates the challenge with the intended user and device, and records the pending session. The device pairing label `PENDING` and the session state `AUTH_PENDING` describe different records.

**Verify.** The simulator signs a canonical representation of the challenge context and scan result. The backend selects the registered public key and checks the signature, identifiers, nonce, purpose, expiry and use status against server records. A valid signature on a failed scan still produces a denial.

**Commit.** The backend consumes the challenge and promotes the matching pending session in one transaction. If two requests present the same valid response concurrently, at most one can succeed. The other request must leave the session unchanged.

**Restart.** The baseline desktop held the simulator key in memory. If that key is lost, the client must stop and require an authorized pairing flow. Silently generating a new key under the old device ID would break the enrollment binding. Persistent key storage remains a design decision.

### When a login proof arrives during reauthentication

A delayed login response can carry a valid signature yet refer to the wrong purpose. Once a session requires reauthentication, the backend must check the current attempt as well as the session and purpose. A response from an earlier login or a replaced attempt cannot restore access or reset the retry count.

## 4. Continuous verification and session policy

The behavioral worker checks whether recent typing is consistent with the claimed user. With consent and operating-system permission, it derives features such as key hold duration and the interval between successive presses. Training and live inference use the same versioned extractor and window rules. The project uses a Random Forest baseline for evaluation. [1–4]

### From a typing window to a policy decision

Each event identifies the session, profile version and window sequence. It carries a score and an explicit quality outcome. The service rejects duplicate, stale or mismatched events and evaluates sustained risk across consecutive valid windows. A pause in typing or a collector error provides insufficient evidence. The interface shows that condition while the configured inactivity policy remains in force.

```mermaid
flowchart TD
    T["TRUSTED"] -->|"Sustained risk"| S["SUSPICIOUS"]
    S -->|"Policy requires a fresh check"| R["REAUTH_REQUIRED"]
    R -->|"Fresh valid proof for active attempt"| T
    R -->|"Timeout or retries exhausted"| L["LOCKED"]
    T -->|"Logout or expiry"| E["Session ended"]
    R -->|"Revocation or expiry"| E
```

*Figure 3. Selected transitions in the proposed session policy. Expiry and revocation take precedence in every active state. Restoring session trust leaves the vault locked.*

### Effects on vault access

| Session condition | Required behavior |
| --- | --- |
| `TRUSTED` | Check ownership, lifetime and the local unlock state for each operation. A manual vault lock can leave the session trusted. |
| `SUSPICIOUS` | Restrict sensitive operations, invalidate pending results and clear visible secrets. The backend evaluates the next step. |
| `REAUTH_REQUIRED` | Keep the vault locked. Accept only a fresh proof bound to this session, purpose and active attempt. A low-risk score cannot clear the restriction. |
| Failed, expired or revoked | A failed attempt keeps access blocked. The server enforces retries and timeouts. An expired or revoked session requires a new login. |

### Consent and evaluation

Users must be able to pause collection and delete their profile. Logout stops collection. Raw typed text and passwords stay out of stored samples and audit records. Evaluation separates whole recording sessions before windowing, includes unseen users and measures false alarms during legitimate changes such as slower or one-handed typing. [2, 4]

## 5. Vault encryption and access control

The proposed unlock policy combines a permitted session with a local master passphrase. The session service authorizes the operation. The vault service uses the passphrase to recover the key that protects the records. This separation keeps the master passphrase and decrypted credentials off the authentication API. [1–4]

```mermaid
flowchart TD
    P["Master passphrase"] --> K["Argon2id"]
    S["Salt and bounded parameters"] --> K
    K --> W["Key encryption key · KEK"]
    W --> E["AES-256-GCM envelope"]
    D["Random 256-bit data encryption key · DEK"] --> E
    E --> F[("Wrapped DEK and metadata")]
    D --> R["AES-256-GCM record encryption"]
    R --> C[("Encrypted credential records")]
```

*Figure 4. Vault creation. The stored envelope protects the data encryption key. Unlocking derives the KEK again and authenticates the envelope before releasing the DEK locally.*

### Key and record lifecycle

**Create and unlock.** The service generates a random data encryption key (DEK) and a fresh salt. Argon2id derives a key encryption key (KEK) from the passphrase and stored parameters. The service checks the format and parameter bounds before derivation. An incorrect passphrase or a damaged envelope leaves the vault locked.

**Read and write.** Each encryption under a given key uses a unique nonce. The service authenticates the vault and record identity as associated data. This binds ciphertext to its intended context while leaving that metadata visible. A failed integrity check stops the operation. The service must preserve the previous valid data if a write fails.

**Lock.** The service blocks further reads and writes, invalidates pending operations and releases references to decrypted values and keys. The desktop clears sensitive views. Python cannot guarantee that every earlier copy has been erased from memory.

### A lock during a credential request

Suppose a user selects Reveal just before the backend restricts the session. A worker may finish decrypting the credential after the lock. The adapter must recheck the owner, current session and vault state before returning the result. If any check fails, it discards the result. The same rule prevents a late unlock response from reopening a vault after logout.

**Recovery limit.** Restoring account access alone cannot reconstruct the DEK. Recovery would require a separately designed and authorized way to unwrap that key. The desktop MVP makes no guarantee of recovery after loss of the master passphrase.

## 6. Design decisions and trade-offs

The project separates user interaction, device evidence, session policy and local decryption so each can be tested independently. The table distinguishes choices recorded in the implementation baseline from policies that still require review. The identifiers below are local to this report. [1–4]

| Decision | Rationale and alternative considered | Consequence |
| --- | --- | --- |
| D1 · React and Electron with Python workers | **Adopted.** The team replaced the early PyQt6 desktop proposal with the existing React and TypeScript interface. Python workers retain the behavioral and security modules. | The bridge must validate requests, handle worker failure and discard delayed responses. |
| D2 · Local FastAPI and SQLite | **Local deployment proposed.** A loopback service centralizes session decisions without requiring remote hosting or cloud availability. | Local callers still need authentication. Service failure must block protected actions when authorization cannot be confirmed. |
| D3 · Signed device responses | **Baseline.** A plain scan result offers no evidence of origin or freshness. Ed25519 binds the outcome to a specific challenge. | Pairing must protect key ownership. The software key and simulated slots cannot establish sensor liveness or hardware isolation. |
| D4 · Claimed-user verification | **Baseline with policy integration planned.** Asking whether behavior fits the current user allows evaluation against unknown people. Choosing the closest enrolled identity would always produce a candidate. | Scores need calibration. Sustained evidence can reduce nuisance prompts at the cost of a longer detection delay. |
| D5 · Independent vault unlock | **Encryption implemented, combined policy proposed.** A random DEK protects the records. A password-derived KEK wraps it. Device authentication alone supplies no vault key. | A passphrase change can rewrap the DEK. Users must still supply a local secret after a lock under the proposed policy. |
| D6 · Enforce access at the service boundary | **Integration target.** Disabling a desktop button cannot stop a direct bridge request or a delayed worker result. Each protected action needs a current policy check. | The backend, adapter and vault must agree on session changes, cancellation and failure behavior. |

### Decisions to confirm before release

**Deployment and pairing.** Select the demonstration OS, confirm the local caller credential and worker lifecycle, and document when a pending device may authenticate. Decide how to protect a retained simulator key or require pairing after restart.

**Session policy.** Approve retry limits, timeout values, disconnect behavior and the initial unlock factors. Calibrate risk thresholds and window counts on validation data. Record the chosen profile retention period and deletion behavior alongside the consent workflow.

## 7. Verification and requirements traceability

The following checks connect the functional requirements in Product Vision & Scope to the revised sprint plan. They describe the evidence needed for acceptance. Section 1 summarizes the available implementation evidence. [1, 2]

| Requirement and sprint tasks | Acceptance scenario and expected result |
| --- | --- |
| FR-01 · Enrollment · BE-05, DEV-05, DEV-09 | Pair a device and reuse its key for login. Reject an expired pairing credential, a duplicate binding and an attempt by another owner. |
| FR-02 · Login · BE-06, BE-08, DEV-14 | Compare a valid login with a failed scan, altered result, wrong key and expired challenge. Submit the same proof twice concurrently. Only one request may establish trust. |
| FR-03 · Vault · VLT-02–06, SEC-07, SEC-09 | Create, read, update and delete an entry across a restart. Verify denial with a wrong passphrase, modified ciphertext, revoked session or late reveal result. |
| FR-04 · Behavior · AI-03–05, AI-08–09 | Evaluate separate sessions and unseen participants. Report sample counts, false acceptance rate (FAR), false rejection rate (FRR) and false alarms under changed typing conditions. |
| FR-05 · Reauthentication · BE-11–13, DEV-12–13 | Trigger sustained risk and measure time to restriction. Reject an old attempt. A valid fresh proof restores the session while the vault still requires local unlock. |
| FR-06 · Status and audit · APP-05, BE-10, BE-16 | Compare the dashboard with authoritative session transitions. Check that audit output excludes credentials, keys, raw typing and reusable tokens. |
| FR-07 · Optional · DEV-11, AI evaluation | If included, measure mouse features separately and test correct, incomplete and incorrect simulated finger sequences. |

### Limits and CENG408 revision

The prototype assumes a trustworthy host. A compromised administrator account, replacement of the application, deletion of the vault or restoration of an older valid file can defeat its assumptions. In CENG408 the team should reconcile these diagrams with the released API and deployment, record approved policy values and attach the measured results to the corresponding requirements.

### Project references

1. **Product Vision & Scope**, v0.1, 29 November 2026. Sections 1–5 define the desktop release, FR-01–07 and UC-01–06.
2. **Agile Sprint Plan**, revised 24 November 2026. Readiness, interface decisions, task descriptions and evidence appendix. [Repository baseline 7bfbf031a231](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Behavioral-Biometrics-and-E-Signature-Enabled-Smart-Password-Vault/commit/7bfbf031a2310f88c14c22eb839d02fdca302863) · [Login verification](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Behavioral-Biometrics-and-E-Signature-Enabled-Smart-Password-Vault/pull/61) · [Simulator demo](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Behavioral-Biometrics-and-E-Signature-Enabled-Smart-Password-Vault/pull/63) · [Vault CRUD](https://github.com/CankayaUniversity/ceng-407-408-2026-2027-Behavioral-Biometrics-and-E-Signature-Enabled-Smart-Password-Vault/pull/66).
3. **Project Blueprint**, v0.1, 8 November 2026. Sections 5–13 and 20 cover architecture, draft interfaces, trust assumptions and unresolved decisions.
4. **Literature & Technology Review and Competitor Analysis**, 9 November 2026 research cut-off. Sections 2.2–2.5 cover behavioral evaluation, device authentication and key management.
5. **Mobile Application — Scope, Architecture & Delivery Plan**, 8 November 2026. Sections 1–3 describe a separate expansion. The later desktop plan and product scope govern this report.
