CANKAYA UNIVERSITY / CENG407–408 / 2026–2027

Product Vision & Scope

Behavioral Authentication & Secure Vault

Agile / Lean Software Project \| Version 0.1 \| 29 November 2026

# 1. Product vision

The project aims to develop a desktop security prototype that combines fingerprint-based device authentication, continuous behavioral risk assessment and a local encrypted password vault. Instead of assuming that a successful login remains trustworthy indefinitely, the application evaluates interaction patterns during the session and requests additional verification when risk increases.

## 1.1 Problem and motivation

An unattended or taken-over authenticated session may expose sensitive credentials even after a legitimate login. A simple device success flag can also be forged or replayed if the application does not verify its origin and freshness. The proposed system links signed device evidence, behavioral signals and explicit access policies to protect a concrete resource: the local vault.

## 1.2 Target users and value proposition

The primary users are individuals who store sensitive account credentials on a personal desktop or laptop. The academic stakeholders are the development team, supervisor and evaluation jury. The product is intended to reduce unauthorized access within an application session while avoiding repeated authentication during ordinary use.

## 1.3 Scope boundaries

| **MVP (P0)**                                                                      | **Extensions / outside MVP**                                                                                    |
|-----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Desktop enrollment, login, session dashboard and encrypted vault CRUD.            | Mouse fusion and three-finger reauthentication pattern (P1, if feasible).                                       |
| Mock fingerprint device, signed challenge-response, pairing and replay rejection. | Physical Raspberry Pi/sensor integration, secure key storage and recovery enhancements.                         |
| Keystroke risk monitoring, policy-driven reauthentication, locking and audit.     | OS-wide access enforcement, browser autofill, cloud synchronization, enterprise integrations and certification. |

The MVP protects the project application and vault, not the entire operating system. The virtual authenticator tests protocol behavior; it does not establish real fingerprint accuracy or physical tamper resistance. The desktop prototype targets Windows, macOS and Linux.

# 2. High-level requirements

Requirements describe intended product behavior and quality constraints. P0 items form the minimum viable product; P1 items are conditional enhancements.

## 2.1 Functional requirements

| **ID / priority** | **Requirement**                                                                                      | **Acceptance evidence**                                                   |
|-------------------|------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------|
| FR-01 / P0        | Register users, pair a trusted device public key and enroll simulated fingerprint identifiers.       | User/device association and enrollment demonstrated.                      |
| FR-02 / P0        | Authenticate using a fresh challenge and a signed, context-bound device response.                    | Valid response accepted; invalid, expired or replayed responses rejected. |
| FR-03 / P0        | Create a local encrypted vault; unlock, add, view, edit, delete and lock entries.                    | Authorized CRUD works; wrong passphrase and locked reads fail.            |
| FR-04 / P0        | Collect consented keystroke timing features and evaluate the claimed user against a trained profile. | Training and live inference share features; unknown-user tests reported.  |
| FR-05 / P0        | Convert sustained behavioral anomalies into risk events and request fresh authentication.            | Suspicious session triggers reauth; failure keeps vault locked.           |
| FR-06 / P0        | Display session/device status and record sanitized security events.                                  | Dashboard and audit show security transitions without secrets.            |
| FR-07 / P1        | Evaluate mouse dynamics and an ordered three-finger verification option.                             | Separate mouse metrics; correct/incorrect pattern tests if included.      |

## 2.2 Non-functional requirements

**Security.** Use established cryptographic libraries, unique encryption nonces, trusted public-key binding, challenge expiry and single-use enforcement; reject access by default when proof or policy is invalid.

**Privacy.** Collect only necessary behavioral features with informed consent; avoid raw typed text, passwords and unnecessary mouse coordinates. Provide a stop/delete path and keep sensitive samples out of source control.

**Usability & reliability.** Display clear states and actionable reauthentication prompts; handle insufficient input, failed scans and timeouts without granting access.

**Maintainability & evaluation.** Separate modules behind stable contracts; use reviewed pull requests, repeatable automated tests and session-separated model evaluation. Report latency, FAR and FRR rather than promise an unmeasured accuracy target.

# 3. User stories & use cases

Primary actor: registered end user. Supporting actors: device simulator, desktop client, authentication service, behavioral model and local vault.

| Use case | Main scenario | Alternative / expected outcome |
| --- | --- | --- |
| UC-01 — Enrollment | User creates an account, pairs a device, enrolls simulated finger IDs and provides consented behavioral training samples. | If pairing fails or behavior data is insufficient, setup remains incomplete; monitoring status is explicit. |
| UC-02 — Login | User requests access. Service issues a fresh challenge; device simulates a matching finger and signs its result. Service verifies proof and establishes a trusted session. | Wrong finger, invalid signature, expired challenge or mismatched session: access denied. |
| UC-03 — Vault access | Trusted user supplies the vault passphrase under the proposed unlock policy, then creates or manages credential entries locally. | Wrong passphrase, invalid session or corrupted ciphertext: do not reveal credentials. |
| UC-04 — Normal session | While consented monitoring is active, timing features are assessed against the enrolled user profile. Consistent behavior keeps normal access available. | Insufficient activity is not positive identity evidence; wait for more data or follow timeout policy. |
| UC-05 — Suspicious activity | Another person takes over, or genuine behavior changes. Risk policy requests reauthentication and blocks sensitive vault access. | Valid fresh device proof restores session trust; vault unlock requirements still apply. Failure or timeout keeps access blocked. |
| UC-06 — Manual lock / logout | User locks the vault or ends the session. Application stops authorized access and releases usable vault-key references. | Subsequent access requires the applicable authentication/unlock flow. |

## 3.1 Representative user stories

As a user, I want to unlock my vault with a paired device so that a forged success message cannot authorize access. As a user, I want suspicious activity to trigger additional verification so that an unattended session does not remain indefinitely trusted. As a user, I want locally encrypted credentials so that copying the vault file alone does not reveal my passwords.

## 3.2 Typical session journey

Enrollment → Device authentication → Trusted session → Vault unlock → Behavioral monitoring → Suspicious → Reauthentication required → Trusted or locked.

Behavioral scores provide risk information, not authorization. A successful device signature establishes device-origin evidence, not proof of genuine physical fingerprint sensing in the simulator.

# 4. Technology & hardware scope

The architecture is modular and local-first for the initial prototype. The following stack follows the project blueprint and sprint plan; optional selections remain subject to architecture review.

## 4.1 Software and security technologies

| **Layer**         | **Technology / approach**                            | **Role**                                                                                             |
|-------------------|------------------------------------------------------|------------------------------------------------------------------------------------------------------|
| Desktop           | React, TypeScript, Electron                          | Enrollment, dashboard, vault UI and reauthentication prompts.                                        |
| Behavioral AI     | pynput, scikit-learn, Random Forest baseline, joblib | Consented event features, claimed-user verification and risk signals. Mouse evaluation is secondary. |
| Backend & storage | FastAPI, SQLite; SQLAlchemy planned                  | Local user/device/session records, challenge validation and security audit.                          |
| Device protocol   | Python mock device, Ed25519, cryptography            | Signed challenge-response, public-key pairing and freshness checks.                                  |
| Vault security    | Argon2id, AES-256-GCM, DEK/KEK envelope design       | Proposed password-based key derivation and authenticated local encryption.                           |
| Development       | GitHub, pytest, Uvicorn                              | Sprint backlog, reviewed PRs, API demo and automated verification.                                   |

## 4.2 Hardware and deployment

| **Component**  | **MVP**                                                                            | **Future hardware phase**                                                                 |
|----------------|------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| Host           | Desktop/laptop, keyboard and mouse; supported OS with required permissions.        | Select and validate target OS and cross-platform behavior.                                |
| Authenticator  | Virtual device with test keys and simulated finger IDs; no physical sensor needed. | Raspberry Pi 3 or alternative board, fingerprint sensor and USB/serial link.              |
| Key protection | Software-held simulator signing key.                                               | Evaluate secure element or equivalent key isolation and trusted sensor-to-processor path. |

The simulator-to-backend pairing and signed verification flow has already been demonstrated in Sprint 2, including a successful trusted session and a rejected failed scan. Other integrated features remain release targets.

Board and sensor models, transport, secure key storage and final operating system support require confirmation before physical integration. A device signature is not a substitute for sensor liveness or anti-spoofing validation.

# 5. Competitive positioning & delivery

Existing solutions cover parts of the proposed system. The project is an academic integration prototype, not a replacement for mature products or a claim of superior security.

| **Solution**         | **Documented strength**                                                            | **Relevance to this project**                                                  |
|----------------------|------------------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| YubiKey Bio \[1\]    | Fingerprint-enabled FIDO2 authentication with PIN fallback.                        | Benchmark for physical authentication; our MVP uses a software simulator.      |
| Windows Hello \[2\]  | Platform-integrated biometric/PIN credentials with TPM protection where available. | Our scope is application and vault access rather than OS sign-in.              |
| KeePassXC \[3\]      | Local KDBX password database with configurable KDF, including Argon2.              | Reference for encrypted local storage; our focus is risk-driven access policy. |
| Bitwarden \[4\]      | Client-side vault encryption with encrypted cloud storage.                         | Illustrates synchronization-oriented design versus the local MVP.              |
| Mondal & Bours \[6\] | Research on continuous keyboard and mouse authentication.                          | Research comparator for behavioral risk; not a competing vault product.        |

Differentiating focus: demonstrate the interaction of continuous behavioral risk, fresh signed device verification and vault access restrictions in a reproducible end-to-end workflow. None of these individual techniques is claimed as a novel invention.

## 5.1 MVP delivery and success criteria

Feature freeze: 13 December 2026. Internal MVP target: 23 December. CENG407 final report: 25 December; proof-of-concept presentation: 28 December. Four workstreams cover behavioral AI/desktop, backend/session management, cryptography/vault and device simulation/protocol.

Release evidence: successful enrollment and signed login; negative tests for replay, tampering and mismatch; encrypted CRUD and lock enforcement; risk-to-reauthentication demonstration; behavioral FAR/FRR and detection latency under documented test conditions; reproducible setup instructions.

## 5.2 References

\[1\] Yubico, YubiKey Bio Series Specifics. docs.yubico.com/hardware/yubikey/yk-tech-manual/yk5-bio-specifics.html

\[2\] Microsoft, How Windows Hello for Business Works. learn.microsoft.com/windows/security/identity-protection/hello-for-business/hello-how-it-works

\[3\] KeePassXC, User Guide. keepassxc.org/docs/KeePassXC_UserGuide

\[4\] Bitwarden, Encryption Protocols. bitwarden.com/help/what-encryption-is-used/

\[5\] Team, PROJECT_BLUEPRINT.md, v0.1; AGILE_SPRINT_PLAN.md; Literature & Technology Review (November 2026).

\[6\] S. Mondal and P. Bours, Continuous Authentication Using Keystroke and Mouse Biometrics, Neurocomputing, 2017. doi.org/10.1016/j.neucom.2016.11.031
