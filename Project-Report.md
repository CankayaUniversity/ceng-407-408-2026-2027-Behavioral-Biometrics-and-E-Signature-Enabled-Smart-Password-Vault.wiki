# Behavioral Biometrics and E-Signature Enabled Smart Password Vault

<img src="Project_Report_images/logo.png" alt="Çankaya University logo" width="120">

**ÇANKAYA UNIVERSITY**<br>Faculty of Engineering

**CENG 407 Project Report**<br>Heisenberg Vault

**Project Team**

- Doğukan Ogan
- İbrahim Kaan Karaman
- Oğuz Arda Orhan
- Görkem Çelik

**Advisors**

- Ayşe Nurdan Saran
- Faris Serdar Taşel

December 2026

## Abstract

Most password managers and login systems check who you are once, at the start of a session. If you then walk away from an unlocked computer, whoever sits down next can use the open session and read your saved passwords. We built Heisenberg Vault, a desktop password vault that keeps checking the user after login, to deal with this situation.

At login, a fingerprint device signs a fresh challenge with an Ed25519 key. The device is simulated in this phase. While the session is open, a behavior model compares the timing of the user’s typing with a stored profile. The passwords themselves sit in a local vault encrypted with Argon2id and AES-256-GCM. If the typing stays unusual, the session is restricted, the vault locks and browser autofill stops. To get back in, the user has to verify with the device again and then enter the master password.

We evaluated the behavior model offline with KeyRecs, a public dataset of 99 participants. On held-out recordings the false acceptance rate was 8.49% and the false rejection rate was 8.29%. Waiting for three unusual windows in a row cut false alarms from 24 to 3 of 39 genuine sessions, and 95.85% of simulated takeovers were still caught, with a median delay of 77 seconds. Slower typing is a real weakness: it raised an alarm in 36 of 39 sessions. On the current version, all 1,085 applicable Python tests and all 141 desktop tests passed. The physical fingerprint device and tests with real users are left for CENG 408.

**Keywords:** behavioral biometrics, keystroke dynamics, continuous verification, password vault, challenge-response authentication, digital signature

## Contents

- [Abbreviations](#abbreviations)
- [1. Introduction](#1-introduction)
  - [1.1 Problem](#11-problem)
  - [1.2 Aim and objectives](#12-aim-and-objectives)
  - [1.3 Scope](#13-scope)
  - [1.4 Changes since the proposal](#14-changes-since-the-proposal)
  - [1.5 Organization of the report](#15-organization-of-the-report)
- [2. Literature Review and Similar Products](#2-literature-review-and-similar-products)
  - [2.1 Authentication and sessions](#21-authentication-and-sessions)
  - [2.2 Keystroke dynamics](#22-keystroke-dynamics)
  - [2.3 Mouse dynamics and combined methods](#23-mouse-dynamics-and-combined-methods)
  - [2.4 Device authentication and digital signatures](#24-device-authentication-and-digital-signatures)
  - [2.5 Password vaults and key management](#25-password-vaults-and-key-management)
  - [2.6 Similar products](#26-similar-products)
  - [2.7 Engineering questions](#27-engineering-questions)
- [3. Requirements](#3-requirements)
  - [3.1 Users and use cases](#31-users-and-use-cases)
  - [3.2 Functional requirements](#32-functional-requirements)
  - [3.3 Quality requirements](#33-quality-requirements)
  - [3.4 User stories](#34-user-stories)
- [4. System Design](#4-system-design)
  - [4.1 Architecture](#41-architecture)
  - [4.2 Signed login](#42-signed-login)
  - [4.3 Session states](#43-session-states)
  - [4.4 Behavior verification](#44-behavior-verification)
  - [4.5 Risk policy and reauthentication](#45-risk-policy-and-reauthentication)
  - [4.6 Vault encryption](#46-vault-encryption)
  - [4.7 Database](#47-database)
  - [4.8 Interfaces between modules](#48-interfaces-between-modules)
  - [4.9 Design decisions](#49-design-decisions)
- [5. Implementation](#5-implementation)
  - [5.1 Technologies](#51-technologies)
  - [5.2 Desktop application](#52-desktop-application)
  - [5.3 Behavior monitoring](#53-behavior-monitoring)
  - [5.4 Browser autofill](#54-browser-autofill)
  - [5.5 Synchronization and mobile application](#55-synchronization-and-mobile-application)
  - [5.6 Fingerprint device simulator](#56-fingerprint-device-simulator)
- [6. Testing and Results](#6-testing-and-results)
  - [6.1 Test approach](#61-test-approach)
  - [6.2 Automated tests](#62-automated-tests)
  - [6.3 Protocol attack tests](#63-protocol-attack-tests)
  - [6.4 Vault tests](#64-vault-tests)
  - [6.5 Behavior model evaluation](#65-behavior-model-evaluation)
  - [6.6 Mobile tests](#66-mobile-tests)
  - [6.7 Requirement coverage](#67-requirement-coverage)
- [7. Project Management](#7-project-management)
  - [7.1 Work method](#71-work-method)
  - [7.2 Schedule](#72-schedule)
  - [7.3 Team](#73-team)
  - [7.4 Risks](#74-risks)
  - [7.5 Cost](#75-cost)
- [8. Limitations and Future Work](#8-limitations-and-future-work)
  - [8.1 Current limitations](#81-current-limitations)
  - [8.2 Work planned for CENG 408](#82-work-planned-for-ceng-408)
- [9. Conclusion](#9-conclusion)
- [References](#references)
- [APPENDIX A: Mandatory Project Report Supplement Form](#appendix-a-mandatory-project-report-supplement-form)

## Abbreviations

| Term | Meaning |
| --- | --- |
| AES-GCM | Advanced Encryption Standard in Galois/Counter Mode, an encryption method that also detects changes to the data |
| API | Application programming interface |
| DEK | Data encryption key, the random key that encrypts vault records |
| KEK | Key encryption key, derived from the master password and used to encrypt the DEK |
| EER | Equal error rate, the point where FAR and FRR are equal |
| FAR | False acceptance rate, the share of other people’s samples accepted as the user |
| FRR | False rejection rate, the share of the user’s own samples rejected |
| IPC | Inter-process communication |
| IQR | Interquartile range, the width of the middle half of the values |
| KVKK | Turkish Personal Data Protection Law, No. 6698 |
| MVP | Minimum viable product |
| Nonce | A value that is used only once |
| Window | A group of 100 consecutive key presses that the model scores together |

## 1. Introduction

### 1.1 Problem

A login check tells a system who was there when the session started. Ten minutes later it says very little. If the user leaves without locking the computer, another person can open anything that is still signed in, and a password vault is about the worst thing to leave open, since it leads to every other account.

The login device has a problem of its own. An application that trusts a plain “fingerprint matched” message can be fooled by someone who forges that message or replays an old one. What it needs is evidence that the message came from the registered device and answers the current request.

### 1.2 Aim and objectives

We set out to build and test a desktop password vault that keeps assessing the user after login and restricts access when the evidence changes. The objectives are:

- Accept a login only after a registered device signs a fresh, single-use challenge.
- Compare typing behavior with the claimed user’s profile without storing the typed text.
- Lock the vault and stop autofill when unusual behavior continues, then require a new device proof.
- Keep credentials encrypted on disk and unreadable without the master password.
- Measure error rates, detection delay and rejected attacks with repeatable tests.

### 1.3 Scope

Table 1 shows what we finished in CENG 407 and what is left for CENG 408. Browser autofill, encrypted synchronization and the iPhone application were not in our first scope document. We added them in the last work package, once the main desktop flow was working.

**Table 1. Scope of the project phases**

| CENG 407, completed as a prototype | CENG 408, planned |
| --- | --- |
| Enrollment, signed login, session control and audit records<br>Encrypted vault with add, view, edit and delete<br>Typing-based risk detection and reauthentication<br>Chrome and Edge autofill<br>Encrypted vault snapshot and iPhone application, tested in the simulator<br>Simulated fingerprint device | Physical device with Raspberry Pi and a fingerprint sensor<br>Typing data and usability tests with volunteers<br>Android vault and phone-based login approval<br>Account and vault recovery<br>Full desktop checks on Windows and Linux |

The system protects the application and its vault, nothing wider than that. It does not replace the operating system login, and it cannot help against an attacker who already has administrator rights on the computer.

### 1.4 Changes since the proposal

Several technologies named in the project proposal changed once we started building. Table 2 lists them with the reasons.

**Table 2. Changes since the project proposal**

| Topic | Proposal | Current state and reason |
| --- | --- | --- |
| Desktop interface | PyQt6 | Electron, React and TypeScript. Ready web components made the screens faster to build and review. Security and behavior code stayed in Python. |
| Behavior model | Random Forest with scikit-learn | Standardized distance from the claimed user’s profile. It needs data from that user only and gives a score that is easy to explain. |
| Typing data | Recordings from volunteers | KeyRecs public dataset. Volunteer recordings are planned after a consent procedure is ready. |
| Fingerprint device | Raspberry Pi Zero 2 W with a sensor | Software simulator that uses the same signed messages. The board and sensor will be purchased for CENG 408. |
| Product name | Aegis | Heisenberg Vault |

### 1.5 Organization of the report

Section 2 covers earlier research and similar products. The requirements are in Section 3 and the design is in Section 4. Section 5 describes what we implemented, Section 6 reports the tests, and Section 7 covers project management. Limitations and future work are in Section 8, and Section 9 is the conclusion. The course appendix form is attached as Appendix A.

## 2. Literature Review and Similar Products

We reviewed selected research papers, standards and product documents. This is not a systematic review of the whole field.

### 2.1 Authentication and sessions

A user can prove their identity with something they know, have or are. NIST guidance treats the login event and the session after it as separate subjects, each with its own rules, including timeouts and reauthentication [1]. It also describes session monitoring, where a signal such as typing rhythm can trigger an extra check or end the session [2]. We took the same position in our design: behavior is only a risk signal, and a separate policy decides on access.

### 2.2 Keystroke dynamics

Keystroke dynamics looks at when keys are pressed and released. The usual measurements are dwell time, which is how long a key stays down, and flight time, the gap between releasing one key and pressing the next [3] [4]. There are two different questions one can ask with this data. Identification picks a person out of a known group, while verification asks whether a sample fits one claimed user. Ours is a verification problem, because the person who takes over a session may be someone the system has never seen.

Killourhy and Maxion compared 14 detectors on 51 people who typed the same password 400 times. Their best detector had an equal error rate of 9.62% [3]. Ahmed and Traoré worked with free text, where everyone types something different, and reported 2.46% with 53 users [5]. It is tempting to rank these numbers, but the tasks and conditions were too different for that. They mainly show how much the result depends on the text, the number of samples and the way the data is divided. The survey by Shadman et al. reaches a similar conclusion across many datasets [4].

We took two lessons from this for our own evaluation. A whole recording has to stay on one side of the training and test split, because neighboring windows from the same recording look too much alike. And the test has to include people who never enrolled.

### 2.3 Mouse dynamics and combined methods

Mouse studies use speed, direction, pauses and clicks. The results shift with the task, since browsing and drawing produce different movements [6]. The Balabit dataset is a common source, but its attack sessions were made by mixing users and were not real hijacked sessions [7]. Mondal and Bours combined keyboard and mouse data from 53 users and updated a trust value after each action [8]. Building up evidence over time is an idea we also use, although our current model looks at typing only and mouse scoring is left for later.

**Table 3. Behavioral studies used in this project**

| Study | Task and evidence | Limit for our project |
| --- | --- | --- |
| Killourhy and Maxion, 2009 [3] | 51 people, one fixed password, 14 detectors, best EER 9.62% | Fixed text, not normal computer use |
| Ahmed and Traoré, 2014 [5] | Free text, 53 users, EER 2.46% | Different collection conditions |
| Shadman et al., 2025 [4] | Survey of methods, features and datasets | Does not test our method |
| Khan et al., 2024 [6] | Survey of mouse dynamics | Results vary with the task |
| Mondal and Bours, 2017 [8] | Keyboard and mouse, 53 users, trust model | Different trust policy |
| Dias et al., 2023 [9] | KeyRecs, 99 participants, fixed and free text | Collected for research, not during vault use |

### 2.4 Device authentication and digital signatures

A fingerprint match and a digital signature prove different things. The match is a local decision made by the sensor device. The signature shows that whoever holds a private key signed a specific message. WebAuthn builds on the second one: the server sends a new challenge, and the authenticator signs it after checking the user [10]. Our protocol follows the same principle, but it is not an implementation of WebAuthn or FIDO2.

We use Ed25519, a standard signature scheme with published test vectors [11]. A good algorithm does not make a protocol safe by itself, though. The server still has to check the registered key, the user, the device, the purpose, the time limit and whether the challenge was used before.

### 2.5 Password vaults and key management

Argon2id turns a password into a key and deliberately uses a lot of memory, which makes guessing expensive [12]. AES-GCM encrypts data and detects changes to it, as long as a nonce is never repeated with the same key [13] [14]. A common design encrypts the records with a random data key, then encrypts that key with another one derived from the password. The practical benefit is that changing the password means re-encrypting one key while the records stay as they are.

### 2.6 Similar products

None of the products we reviewed matches our whole scope, so Table 4 compares them module by module. The descriptions come from vendor documents and published papers. We did not test these products ourselves.

**Table 4. Comparison with similar products and research**

| Solution | Documented purpose | Relation to Heisenberg Vault |
| --- | --- | --- |
| YubiKey Bio [15] | Hardware key with fingerprint check and FIDO2, PIN as a fallback | Offers real hardware protection. Our device is still a simulator. |
| Windows Hello [16] | Fingerprint, face or PIN sign-in with keys protected by the platform | Covers operating system sign-in. We cover one application and its vault. |
| KeePassXC [17] | Local encrypted password database with Argon2 support | Closest example for local storage and far more complete as a password manager. |
| Bitwarden [18] | Encryption on the client, encrypted storage in the cloud | Example for synchronization. Our server also stores only encrypted snapshots. |
| 1Password [19] | Account password combined with a separate Secret Key | Shows another way to protect against password guessing. |
| Mondal and Bours [8] | Continuous trust from keyboard and mouse | Research comparison for the risk part, with no vault. |

What we contribute is the tested connection between these parts. A behavioral risk event changes the session, the session change locks the vault, and only a fresh signed proof lets the user continue. The individual methods are not new, and we do not claim that the prototype is safer than these products.

### 2.7 Engineering questions

- **EQ1.** Does the backend accept valid signed responses and reject altered, expired, repeated or mismatched ones?
- **EQ2.** How well do typing scores separate the enrolled user from other people, and how quickly does the system react?
- **EQ3.** Does the session policy keep the vault closed after a risk event until the user verifies again?
- **EQ4.** Which results apply to the simulator only, and which ones need physical hardware and real users?

The test results in Section 6 answer the first three questions. We return to the fourth in Section 8.

## 3. Requirements

### 3.1 Users and use cases

The main user is someone who keeps account passwords on a personal computer. The fingerprint device and the browser also take part in some use cases.

![Use cases of the system](Project_Report_images/figure-01.png)

**Figure 1. Use cases of the system**

**Table 5. Use case summary**

| Use case | Main flow | When something goes wrong |
| --- | --- | --- |
| UC-01 Enrollment | The user creates an account, pairs the device, registers a simulated finger and records a typing profile. | Setup stays incomplete and the screen shows which step is missing. |
| UC-02 Sign-in | The backend sends a challenge, the device signs the result and the backend starts a trusted session. | A failed scan, wrong key, old challenge or repeated proof is rejected. |
| UC-03 Vault entries | The user enters the master password and then adds, views, edits or deletes entries. | A wrong password or damaged file reveals nothing. |
| UC-04 Monitoring | With consent, the system scores typing in windows of 100 key presses. | Too little typing gives no decision and is not counted as proof of identity. |
| UC-05 Suspicious activity | The session is restricted and the vault locks. The user verifies with the device. | After three unsuccessful attempts the user must sign in again. |
| UC-06 Lock or sign-out | The user locks the vault or ends the session. | Later access needs the related unlock or login step. |
| UC-07 Autofill | The user clicks a login field in the browser and chooses a saved entry. | A different site, locked vault or restricted session receives no password. |

### 3.2 Functional requirements

Table 6 gives the status on 23 December 2026. P0 requirements belong to the first release. P1 requirements are optional.

**Table 6. Functional requirements and status**

| ID | Requirement | Status |
| --- | --- | --- |
| FR-01, P0 | Register a user, pair a trusted device key and enroll simulated finger identifiers. | Completed with the simulator |
| FR-02, P0 | Sign in with a fresh challenge and a signed response tied to the user, device and session. | Completed |
| FR-03, P0 | Create, unlock and lock an encrypted vault. Add, view, edit and delete entries. | Completed |
| FR-04, P0 | Collect typing times with consent and compare them with the claimed user’s profile. | Completed, evaluated with a public dataset |
| FR-05, P0 | Turn continued unusual behavior into a risk event and require fresh authentication. | Completed |
| FR-06, P0 | Show session and device status and record security events without secrets. | Completed. Audit records are available through the API and have no screen of their own. |
| FR-07, P1 | Evaluate mouse behavior and an ordered three-finger check. | Partly completed. The three-finger option works in the simulator. Mouse activity is counted but not scored. |

### 3.3 Quality requirements

**Table 7. Quality requirements**

| Quality | Requirement and current approach |
| --- | --- |
| Security | Use established cryptographic libraries. Reject access when a proof, session or file check fails. Check permission again for every vault operation. |
| Privacy | Monitor only after consent. Keep timing values and never store which key was pressed. Let the user stop monitoring and delete the profile. |
| Usability | Show the session, device and vault state on every screen. Explain what the user must do after a restriction. |
| Reliability | Keep the previous vault file if a write fails. Do not repeat a login request when its result is unknown. |
| Maintainability | Separate the modules behind written interfaces and test each one automatically. |
| Measurability | Report FAR, FRR and detection delay with the test conditions. |

### 3.4 User stories

Our backlog has 29 user stories in six groups. Twenty-eight of them are P0, and only the three-finger check (US-025) is P1. The full list with acceptance criteria is in the project documents [20].

**Table 8. User story groups**

| Group | Stories | Example |
| --- | --- | --- |
| E1 Enrollment and device registration | US-001 to 004 | As a user, I want to pair a trusted device so that only my device can approve a login. |
| E2 Secure authentication | US-005 to 008 | As a user, I want repeated or expired proofs to be rejected. |
| E3 Password vault | US-009 to 015 | As a user, I want my entries to be encrypted so that a copied file reveals no passwords. |
| E4 Behavioral biometrics | US-016 to 020 | As a user, I want to control when my typing is measured. |
| E5 Continuous security | US-021 to 025 | As a user, I want the vault to lock when suspicious activity is found. |
| E6 Monitoring and evaluation | US-026 to 029 | As a user, I want to see the current security status. |

## 4. System Design

### 4.1 Architecture

The desktop application has three layers. The React interface shows the screens and sends named requests to the Electron main process, which checks them and starts the Python workers. The device, the behavior model and the vault each run in their own worker process. Accounts, sessions, risk decisions and audit records are managed by a separate FastAPI service.

![System architecture](Project_Report_images/figure-02.png)

**Figure 2. System architecture**

We split the secrets on purpose. The interface never receives the vault key or the session token, and the backend never receives the master password or readable credentials. If one part has a fault, this limits what it can reveal.

**Table 9. Responsibilities of the modules**

| Module | Responsibility | Data limit |
| --- | --- | --- |
| Desktop | Screens, request checks, worker control, menu bar entry | Clears visible secrets when the vault locks |
| Behavior | Timing features, typing profile and distance score | Profile stays on the computer. The backend receives the risk level and quality, not the timings. |
| Device | Simulated finger slots and signed challenge responses | Only the public key leaves the simulator |
| Backend | Accounts, challenges, sessions, risk policy and audit | Stores no master password, vault key or readable credential |
| Vault | Key derivation, encryption and access checks | Keys exist only in the worker while the vault is unlocked |
| Browser extension | Finds login fields and asks the desktop for a matching entry | Receives a password only after the user selects an entry |
| iPhone application | Opens the portable encrypted vault and edits titles | Private key and vault data stay protected on the phone |

### 4.2 Signed login

Pairing stores the device’s public key in the backend. At login the backend creates a random nonce and a challenge that expires after 60 seconds, and the device signs the challenge details together with the scan result. The backend then checks the signature, user, device, purpose, expiry and earlier use. Using up the challenge and starting the session happen in one database transaction, so if two identical requests arrive, only one can succeed.

![Signed login followed by the vault unlock](Project_Report_images/figure-03.png)

**Figure 3. Signed login followed by the vault unlock**

A failed scan with a valid signature still gives no access. A trusted session does not open the vault either: the master password is a separate step, because the device does not hold the vault key.

### 4.3 Session states

A session lasts at most 15 minutes. Figure 4 shows the states used in the normal flow. The database also defines a LOCKED state, which is only the safe default value for a new record.

![Main session states and transitions](Project_Report_images/figure-04.png)

**Figure 4. Main session states and transitions**

Normal typing cannot bring a restricted session back to TRUSTED. That takes a new signed proof for the same session, and the user gets three recovery attempts before a new sign-in is required.

### 4.4 Behavior verification

Training and live use run the same feature code. Every 100 key presses form one window, and the system calculates 13 values from it. Twelve come from three timings: key hold time, time between two presses, and time between a release and the next press. For each of these we take the median, interquartile range, 10th percentile and 90th percentile. The last value is the share of overlapping key presses. A window is scored only when at least 70% of the key transitions can be measured.

The profile stores the mean and standard deviation of each feature from the enrollment windows. A new window is scored with the root mean square of the standardized differences:

> distance = √( (1/13) · Σ ((xᵢ − mᵢ) / sᵢ)² )

Here x is the new value, m is the profile mean and s is the profile standard deviation with a lower limit. A window with a distance above 1.868 counts as elevated risk. We chose this threshold on development data and did not change it for the test.

### 4.5 Risk policy and reauthentication

One unusual window is weak evidence, since anyone can type oddly for a moment. The demonstration policy therefore restricts the session only after three elevated windows in a row within 90 seconds. A normal or unscored window breaks the sequence, and new evidence is ignored for 30 seconds after a detection.

We are stricter after a break. If nobody touches the keyboard or mouse for two minutes, the system enters attention mode: autofill stops, and a single elevated window is enough to restrict the session. The mode ends when the typing matches the profile or the user verifies with the device. After five idle minutes the vault locks anyway.

![Restriction and recovery after a risk event](Project_Report_images/figure-05.png)

**Figure 5. Restriction and recovery after a risk event**

### 4.6 Vault encryption

Each vault has a random 256-bit data key. Argon2id derives a second key from the master password with 64 MiB of memory, three passes and four lanes, and this second key encrypts the data key. Every record is encrypted separately with AES-256-GCM and a new nonce. We also include the vault and record identifiers in the integrity check, so moving a record somewhere else is detected.

![Key hierarchy of the vault](Project_Report_images/figure-06.png)

**Figure 6. Key hierarchy of the vault**

Before it returns a password, the vault worker asks the backend whether the session is still allowed, and it asks again after decryption. If the session was restricted in between, the result is thrown away. There is no recovery key, so a user who forgets the master password cannot get the vault back.

### 4.7 Database

The backend uses SQLite with eight tables. SQLite needs no separate server and supports transactions, which is enough for a prototype on one computer [21]. The vault is not in this database. It is a separate encrypted file, and the table vault_snapshots holds only the encrypted copy used for phone synchronization.

![Database tables and main relations. Selected columns are shown.](Project_Report_images/figure-07.png)

**Figure 7. Database tables and main relations. Selected columns are shown.**

### 4.8 Interfaces between modules

**Table 10. Main backend operations**

| Operation | Purpose |
| --- | --- |
| POST /v1/users and /v1/devices/pair | Create an account and register a device public key |
| POST /v1/auth/challenges and /v1/auth/verify | Issue a challenge and check the signed response |
| GET /v1/sessions/{session_id} | Return the current session state to its owner |
| POST /v1/sessions/{session_id}/revoke and /step-up | End a session or require a new device check |
| GET /v1/sessions/{session_id}/audit-events | List security events of the session |
| GET and PUT /v1/sessions/{session_id}/vault | Download or upload an encrypted vault snapshot |
| POST /v1/sessions/{session_id}/behavioral-risk-events | Receive the risk level and quality of a typing window |

FastAPI checks the input types and generates the API description for us [22]. Between the desktop interface and the workers there is a restricted bridge that accepts only known operations.

### 4.9 Design decisions

**Table 11. Main design decisions**

| Decision | Reason | Cost |
| --- | --- | --- |
| Electron and React with Python workers | Reuse web components and keep security code in Python | More processes to manage and test |
| Local FastAPI service with SQLite | Clear, testable session rules on one computer | The service must run before a user can sign in |
| Signed device responses | A plain success message can be forged or repeated | Key pairing and time limits are needed |
| Verification of one claimed user | Works with unknown attackers and needs no attacker data | A threshold must be chosen and checked |
| Separate master password | A device check alone cannot open the vault | An additional step after every restriction |
| Access checks in the vault worker | Hiding a button does not stop a direct request | A backend request for each operation |

## 5. Implementation

### 5.1 Technologies

**Table 12. Technologies in use**

| Area | Technology |
| --- | --- |
| Desktop interface | React, TypeScript [23], Electron [24], shadcn/ui, Tailwind CSS, Storybook [25] |
| Behavior model | Python standard library for features and scoring, pynput for key events [26] |
| Backend | FastAPI, Uvicorn, SQLAlchemy, SQLite |
| Security | Python cryptography library for Ed25519 and AES-GCM [14], argon2-cffi for Argon2id |
| Browser | Chromium extension with native messaging for Chrome and Edge |
| Mobile | Swift and SwiftUI application for iPhone |
| Development | Git, GitHub issues and pull requests, pytest [27], Node test runner, Playwright |

### 5.2 Desktop application

The desktop application has pages for enrollment, login, dashboard, vault and security status. We captured the figures below from the current version on 23 December 2026 with test data.

![Enrollment page after the simulated device was registered](Project_Report_images/figure-08.png)

**Figure 8. Enrollment page after the simulated device was registered**

![Dashboard during a trusted session](Project_Report_images/figure-09.png)

**Figure 9. Dashboard during a trusted session**

![Vault page with one test entry. Passwords stay hidden until the user selects Reveal.](Project_Report_images/figure-10.png)

**Figure 10. Vault page with one test entry. Passwords stay hidden until the user selects Reveal.**

When a risk event arrives, the application leaves the vault page, clears any visible passwords and shows a warning. From there the user can start a new verification or go back to the login page.

![Warning after a synthetic risk event](Project_Report_images/figure-11.png)

**Figure 11. Warning after a synthetic risk event**

### 5.3 Behavior monitoring

Monitoring can run only in the application’s practice area or across the whole system. System-wide monitoring is off by default, and it starts only after a dialog explains what is measured. A separate process holds each key in memory until it is released, then sends the three timing values and drops the key name. Mouse events are counted as activity, but we do not read mouse positions. On macOS the user must also allow Input Monitoring in the system settings.

### 5.4 Browser autofill

The extension shows saved entries when the user clicks a login field. At first it displays titles only, and it asks for the password after one is selected. The desktop compares the scheme, host and port of the page with the saved address, so a similar-looking site gets nothing. Submitting the form is left to the user.

When the session is restricted or ended, the extension deletes the cookies of the sites it filled and reloads their tabs. This does not work everywhere: a site that keeps its login in another form of browser storage may stay signed in. In attention mode the user has 30 seconds to verify before this step.

### 5.5 Synchronization and mobile application

The desktop can publish an encrypted snapshot of the vault. It is encrypted with a transfer key before upload, so the server cannot read it. The iPhone application pairs with an existing account, signs its own login challenge and opens the snapshot after Face ID. For now it can change entry titles and send them back, and full two-way editing is not implemented. On Android we have only test tools.

![iPhone application in the simulator: synchronized vault list and locked view after the device was revoked](Project_Report_images/figure-12.png)

**Figure 12. iPhone application in the simulator: synchronized vault list and locked view after the device was revoked**

### 5.6 Fingerprint device simulator

The simulator stores enrolled finger slots and an Ed25519 key. A button supplies the scan result, and no finger is measured. The saved key is encrypted through the operating system’s key store. From the menu bar we can also simulate unplugging the device, which ends the session and locks the vault. This let us test the messages and the failure cases without waiting for the physical device.

## 6. Testing and Results

### 6.1 Test approach

Single functions have unit tests, and the backend and workers have integration tests. We also wrote attack tests for invalid proofs and damaged files, and a complete walkthrough of the desktop application. All test accounts and passwords were artificial. The behavior model was evaluated separately with recorded typing data.

### 6.2 Automated tests

We ran the tests again for this report on 23 December 2026, on macOS with repository revision 398852b. The results are in Table 13. Three tests were skipped because they check Windows file permissions and cannot run on macOS.

**Table 13. Automated test results on the current version**

| Test group | Passed | Failed | Skipped |
| --- | --- | --- | --- |
| Python unit tests | 381 | 0 | 3 |
| Python integration, security and protocol tests | 408 | 0 | 0 |
| Behavior model tests | 296 | 0 | 0 |
| **Python total** | **1,085** | **0** | **3** |
| Desktop tests (Node) | 117 | 0 | 0 |
| Desktop and extension tests in Chromium | 24 | 0 | 0 |
| **Desktop total** | **141** | **0** | **0** |

An automated walkthrough of the real desktop application also passed. It created an account, signed in, saved an entry and restarted the application. It then triggered a synthetic risk event, verified again and signed out. The vault asked for the master password both after the restart and after the recovery.

The security tests also ran on Windows on 19 December, with an earlier version. That run recorded 422 Python and 33 Node passes and no failures, while four Python tests and one Node test were skipped. The skipped Node test covers the connection between the browser and the desktop, so we have not verified that part on Windows.

### 6.3 Protocol attack tests

We tested each case in Table 14 for both login and recovery. The backend never returned an access token for a rejected proof, and the vault stayed closed.

**Table 14. Rejected device proofs**

| Attack or fault | Input | Result |
| --- | --- | --- |
| Forged success | Failed scan changed to successful after signing | Rejected, invalid signature |
| Missing signature | Signature removed | Rejected, invalid message |
| Wrong key | Another device key used with the same device name | Rejected, invalid signature |
| Wrong device | Different device identifier | Rejected, device mismatch |
| Wrong purpose | Login proof used for recovery, or the reverse | Rejected, request mismatch |
| Expired challenge | Time limit in the past | Rejected, expired |
| Failed scan | Correctly signed negative result | Rejected, verification failed |
| Repeated proof | The same proof sent twice, including at the same time | One accepted, the other rejected |

For the cases we tested, these results answer EQ1. They were obtained with the software simulator, so they say nothing about sensor quality or physical attacks.

### 6.4 Vault tests

- A wrong master password, changed ciphertext or changed key wrapper did not open the vault.
- Moving a record to another vault or another record identifier was detected.
- An older vault file placed on disk while the vault was open caused it to lock.
- A failed write kept the previous file.
- A read that finished after a restriction did not return the password.
- The saved file did not contain the test master password, username or entry passwords as readable text.

There is one case the vault cannot catch: if someone replaces the file with a valid older copy while the application is closed, it is not recognized as old. The median Argon2id time was 48.5 ms on the Windows test computer and 66.2 ms on Linux.

### 6.5 Behavior model evaluation

We used the free-text part of KeyRecs [9] and divided it by whole recordings: 80 for training, 60 for development and 57 for testing. Some participants were kept out of enrollment so that they could act as unknown people. The test compared 1,098 genuine windows and 125,702 impostor windows from enrolled participants.

**Table 15. Window-level results on the test recordings**

| Measure | Result |
| --- | --- |
| False acceptance rate, enrolled participants as impostors | 8.49% |
| False acceptance rate, unknown participants | 9.46% |
| False rejection rate | 8.29% |
| Equal error rate | 8.40% |
| Fixed threshold | 1.868 |

![ROC curve on the test recordings. The marked point uses the threshold selected on development data.](Project_Report_images/figure-13.png)

**Figure 13. ROC curve on the test recordings. The marked point uses the threshold selected on development data.**

If every window led to a decision, an FRR of about 8% would interrupt the real user far too often. We therefore compared the single-window rule with the rule that needs three elevated windows in a row. Table 16 also includes changed versions of the recordings that imitate slower typing, one key at a time and extra pauses.

**Table 16. Genuine sessions with at least one false alarm**

| Condition | Single window | Three in a row |
| --- | --- | --- |
| Original recordings | 24 of 39 | 3 of 39 |
| Typing 25% slower | 39 of 39 | 36 of 39 |
| No overlapping keys, a simple one-hand imitation | 33 of 39 | 21 of 39 |
| Added pauses | 33 of 39 | 7 of 39 |

![False alarms during genuine typing](Project_Report_images/figure-14.png)

**Figure 14. False alarms during genuine typing**

On normal recordings the rule cut false alarms from 61.5% to 7.7% of sessions. It did not solve slower typing. A user who is tired or has just switched keyboards may be asked to verify again and again, and we consider this the most important weakness of the current model.

**Table 17. Simulated takeover detection with three windows in a row**

| Source of typing | Detected | Median delay |
| --- | --- | --- |
| Other enrolled participants | 2,953 of 3,081 (95.85%) | 76.9 seconds |
| Unknown participants | 1,370 of 1,440 (95.14%) | 79.4 seconds |

![Time until a simulated takeover was detected](Project_Report_images/figure-15.png)

**Figure 15. Time until a simulated takeover was detected**

In practice, the delay means that another person could type for more than a minute before the restriction. Attention mode is meant to reduce this risk after an idle period, but we have not measured its error rates. The comparisons also share the same participants, so they are not independent experiments. All of these figures are development results on one dataset and do not predict how the system will perform for real users.

### 6.6 Mobile tests

On 20 December, pairing, signed login, encrypted listing, title synchronization, locking and device revocation passed on an iPhone 17 Pro simulator. Python, Swift, Java and browser code could exchange the encrypted format where tested. We have not tested physical Face ID or iPhone AutoFill. A free Apple developer account cannot sign the AutoFill extension.

### 6.7 Requirement coverage

**Table 18. Evidence for the functional requirements**

| Requirement | Evidence | Result |
| --- | --- | --- |
| FR-01 | Enrollment and pairing tests, desktop walkthrough | Met with simulator |
| FR-02 | Valid login and the rejected cases in Table 14 | Met with simulator |
| FR-03 | Vault tests, restart check in the walkthrough | Met |
| FR-04 | Shared feature code, evaluation on held-out and unknown participants | Met, limited to dataset |
| FR-05 | Risk event, restriction and recovery in the walkthrough | Met |
| FR-06 | Status screens and audit API tests | Met, no audit screen |
| FR-07 | Three-finger option in the simulator | Partly met |

On EQ2, the model separates users with about 8% error per window, and the policy reacts in a little over a minute. On EQ3, the vault stayed closed in every restriction we tested until both the device proof and the master password were supplied.

## 7. Project Management

### 7.1 Work method

We worked in short, mostly weekly packages and kept our tasks as GitHub issues. Changes were made on separate branches and merged through pull requests. Our project plan estimated 1,378 person-hours for the whole project, or 1,722.5 hours with a 25% reserve.

### 7.2 Schedule

![Work packages in CENG 407, November and December 2026](Project_Report_images/figure-16.png)

**Figure 16. Work packages in CENG 407, November and December 2026**

**Table 19. Work packages and results**

| Package | Dates | Result |
| --- | --- | --- |
| WP1 Architecture and interfaces | 9–15 Nov | Protocol, session states and record format agreed |
| WP2 Core components | 16–22 Nov | Enrollment, signed challenges, behavior features and vault operations |
| WP3 Desktop integration | 23–29 Nov | Login and vault operations through the desktop application |
| WP4 Risk and reauthentication | 30 Nov–6 Dec | Restriction after a risk event and recovery with a fresh proof |
| WP5 Evaluation and tests | 7–13 Dec | Error rates, attack tests and regression tests |
| WP6 Login, autofill, mobile | 7–21 Dec | Persistent account, browser autofill, snapshots and iPhone simulator application |
| WP7 Reports and presentation | 14–27 Dec | Reports, setup guide and rehearsal, in progress |

The feature freeze was planned for 21 December. One change came after it: the simulated device unplug action, which we needed for the presentation, was merged on 23 December. The final report is due on 25 December and the presentation is on 28 December.

### 7.3 Team

**Table 20. Main responsibilities**

| Member | Main area |
| --- | --- |
| Doğukan Ogan | Behavior model and desktop application |
| İbrahim Kaan Karaman | Backend, sessions and database |
| Oğuz Arda Orhan | Cryptography and vault |
| Görkem Çelik | Device simulator and protocol |

### 7.4 Risks

**Table 21. Main project risks**

| Risk | Effect | Response |
| --- | --- | --- |
| Typing model rejects the real user | Repeated checks and loss of trust in the system | Three-window rule now, tests with volunteers and profile updates later |
| Sensor or board arrives late | Physical device integration is delayed | Keep the simulator and the same message format |
| Differences between operating systems | Monitoring or storage fails on some computers | Test each system separately and state which ones are verified |
| Personal data in typing samples | Privacy or legal problem | Consent, timing values only, KVKK review before data collection |
| Loss of the master password | Vault cannot be opened | Explain the limit now and design a recovery method in CENG 408 |

### 7.5 Cost

We bought nothing in CENG 407. In CENG 408 we expect to spend about 6,000 TL on the Raspberry Pi, the fingerprint sensor and the parts of the physical box. The software libraries we use have no license fee.

## 8. Limitations and Future Work

### 8.1 Current limitations

The largest gap is the device. Our fingerprint result comes from a button, so the tests say nothing about sensor accuracy, resistance to fake fingers or physical key protection.

The behavior results come from one public dataset. Slower typing causes many false alarms, and a person who uses only the mouse is not scored at all.

We verified the complete desktop flow on macOS only, and Windows has partial test evidence. The iPhone results come from the simulator, and Android has no vault application.

We ran no usability tests, load tests or accessibility studies, and the interface is available only in English. There was also no independent penetration test or formal KVKK review. A computer controlled by an attacker is outside the protection of the system.

### 8.2 Work planned for CENG 408

**Table 22. Planned next steps**

| Step | Expected evidence |
| --- | --- |
| Select and buy the hardware, planned for 15–26 February 2027 | Recorded choice of board, sensor and connection |
| Build the physical device | The same valid and invalid message tests pass on the device, including unplugging during a scan |
| Collect typing data from volunteers with consent | FAR, FRR and false alarms in normal use, including tired typing and different keyboards |
| Improve the behavior model | Comparison with the current model on the same test data |
| Test on Windows, Linux and a physical iPhone | Complete walkthrough results for each platform |
| Run usability tests | Task completion, number of extra checks and user comments |
| Design recovery and device replacement | A user can replace a lost device without weakening the vault |

## 9. Conclusion

Heisenberg Vault now works as a desktop prototype that connects login, typing behavior and vault access. A user signs in with a signed device response, opens the encrypted vault with a master password and can fill logins in the browser. If the typing pattern stays unusual, the session is restricted and the vault locks until the user verifies again.

In our tests the backend rejected the forged, expired and repeated proofs we prepared, and the vault stayed closed after a restriction. The behavior model detected about 95% of simulated takeovers in the dataset, with a delay of a little over a minute. When typing became slower, it raised far too many alarms.

The simulator was enough to design and test the protocol, but it cannot prove who touched a sensor. In the next phase we will add the physical device and measure the system with real users. Only then will we know whether continuous checking protects people without interrupting their normal work too often.

## References

[1] NIST, SP 800-63B-4: Digital Identity Guidelines, Authentication and Authenticator Management, 2025. doi.org/10.6028/NIST.SP.800-63B-4

[2] NIST, SP 800-63B-4, Session Management, 2025. pages.nist.gov/800-63-4/sp800-63b/session/

[3] K. S. Killourhy and R. A. Maxion, “Comparing Anomaly-Detection Algorithms for Keystroke Dynamics,” Proc. IEEE/IFIP International Conference on Dependable Systems and Networks (DSN), pp. 125–134, 2009. doi.org/10.1109/DSN.2009.5270346

[4] R. Shadman, A. A. Wahab, M. Manno, M. Lukaszewski, D. Hou, and F. Hussain, “Keystroke Dynamics: Concepts, Techniques, and Applications,” ACM Computing Surveys, vol. 57, no. 11, article 283, 2025. doi.org/10.1145/3733103

[5] A. A. Ahmed and I. Traoré, “Biometric Recognition Based on Free-Text Keystroke Dynamics,” IEEE Transactions on Cybernetics, vol. 44, no. 4, pp. 458–472, 2014. doi.org/10.1109/TCYB.2013.2257745

[6] S. Khan, C. Devlen, M. Manno, and D. Hou, “Mouse Dynamics Behavioral Biometrics: A Survey,” ACM Computing Surveys, vol. 56, no. 6, article 154, 2024. doi.org/10.1145/3640311

[7] Á. Fülöp, L. Kovács, T. Kurics, and E. Windhager-Pokol, “Balabit Mouse Dynamics Challenge data set,” 2016. github.com/balabit/Mouse-Dynamics-Challenge

[8] S. Mondal and P. Bours, “A study on continuous authentication using a combination of keystroke and mouse biometrics,” Neurocomputing, vol. 230, pp. 1–22, 2017. doi.org/10.1016/j.neucom.2016.11.031

[9] T. Dias, J. Vitorino, E. Maia, O. Sousa, and I. Praça, “KeyRecs: A keystroke dynamics and typing pattern recognition dataset,” Data in Brief, vol. 50, article 109509, 2023. doi.org/10.1016/j.dib.2023.109509

[10] W3C, Web Authentication: An API for Accessing Public Key Credentials, Level 3, 2026. www.w3.org/TR/webauthn-3/

[11] S. Josefsson and I. Liusvaara, Edwards-Curve Digital Signature Algorithm (EdDSA), RFC 8032, 2017. doi.org/10.17487/RFC8032

[12] A. Biryukov, D. Dinu, D. Khovratovich, and S. Josefsson, Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications, RFC 9106, 2021. www.rfc-editor.org/rfc/rfc9106.html

[13] M. Dworkin, Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC, NIST SP 800-38D, 2007. doi.org/10.6028/NIST.SP.800-38D

[14] Python Cryptography Project, Documentation: authenticated encryption and Ed25519. cryptography.io/en/stable/

[15] Yubico, YubiKey Bio Series Specifics. docs.yubico.com/hardware/yubikey/yk-tech-manual/yk5-bio-specifics.html

[16] Microsoft, How Windows Hello for Business works. learn.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/how-it-works

[17] KeePassXC, User Guide. keepassxc.org/docs/KeePassXC_UserGuide

[18] Bitwarden, Encryption Protocols. bitwarden.com/help/what-encryption-is-used/

[19] 1Password, 1Password Security Design, white paper, 2024. 1password.com/files/1Password-White-Paper.pdf

[20] Heisenberg Vault project team, source repository and project documents. github.com/CankayaUniversity/ceng-407-408-2026-2027-Behavioral-Biometrics-and-E-Signature-Enabled-Smart-Password-Vault

[21] SQLite, About SQLite. www.sqlite.org/about.html

[22] FastAPI, Features. fastapi.tiangolo.com/features/

[23] React, Documentation. react.dev; TypeScript, Documentation. www.typescriptlang.org/docs/

[24] Electron, Documentation. www.electronjs.org/docs/latest/

[25] Storybook, Documentation. storybook.js.org/docs

[26] pynput, Platform limitations. pynput.readthedocs.io/en/latest/limitations.html

[27] pytest, About fixtures. docs.pytest.org/en/stable/explanation/fixtures.html

## APPENDIX A: Mandatory Project Report Supplement Form

*Instructions: Every project team must complete this form and attach it as Appendix A to both the CENG 407 and CENG 408 project reports.*

### 1. Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2)

> Explain which topics you learned in your basic science, mathematics, and computer engineering courses you used in carrying out the project, and for what purpose (course, topic, purpose).

Our team follows the Software Engineering (SENG) and Computer Engineering (CENG) programs. Where both programs teach a subject under different codes, the table gives both.

| Course | Topic | Purpose in the project |
| --- | --- | --- |
| **Basic science**<br>PHYS 131 Physics I<br>PHYS 132 Physics II | Measurement of time and motion, electric circuits | Treat key press and release times as measurements with a unit and an error. Prepare for the power and sensor connections of the physical device planned for CENG 408. |
| **Mathematics**<br>MATH 157, MATH 158 Calculus<br>MATH 205 Basic Linear Algebra | Functions of several variables, vectors | Represent each typing window as a feature vector and compute its distance from the user’s profile. |
| MATH 223 Applied Probability and Statistics / CENG 235 | Mean, variance, sampling distributions | Standardize the timing features. Measure false acceptance (FAR), false rejection (FRR) and equal error rate (EER). |
| SENG 203 Discrete Structures / CENG 124 | Logic, modular arithmetic, state machines | Define the session states and allowed transitions. Follow the arithmetic behind the signature and encryption methods. |
| **Computer and software engineering**<br>SENG 101, 102 Computer Programming / CENG 111, 114 | Programming, object-oriented design | Write the backend, vault, device and interface modules with clear class and function boundaries. |
| SENG 201 Data Structures / CENG 218, CENG 383 Algorithms | Queues, hash tables, complexity | Match each key release to its press and process events in windows of 100 samples. |
| SENG 315 Concurrent Programming | Processes, inter-process communication, mutual exclusion | Run separate Python workers beside the desktop application. Prevent two requests from using the same login challenge. |
| SENG 306 Database Modelling and Design / CENG 356 | Relational model, database design | Model users, devices, challenges, sessions and audit events in SQLite. |
| SENG 352 Data Analysis, CENG 480 Machine Learning (current term) | Data cleaning, features, distance metrics, model evaluation | Prepare the KeyRecs typing data, compare users by distance and test on recordings kept out of training. |
| SENG 205 Software Requirement Analysis, SENG 206 Software Design / CENG 396 | Functional and non-functional requirements, UML diagrams | Write requirements FR-01 to FR-07, the use cases and the sequence and state diagrams. |
| SENG 326 Software Architecture | Interfaces, trade-off analysis | Separate the modules behind written contracts and record the main design decisions. |
| SENG 301 Software Project Management | Planning, effort estimation, risk management | Prepare the sprint plan, Gantt chart, effort estimate and risk list. |
| SENG 303 Software Testing for Quality Assurance | Test generation, regression testing | Write unit, integration and security tests, including cases that must be rejected. |
| SENG 474 Human Computer Interaction | Interface design, interaction techniques | Design the status indicators, warnings and reauthentication screens. |
| ESR 103 Ethical Principles and Social Responsibility | Ethics, social responsibility | Ask for consent before monitoring and avoid storing typed text. |
| CENG 328 Operating Systems | Processes, file permissions | Restrict access to the vault file and replace it safely when an entry changes. |
| CENG 393 Computer Networks (current term) | Client-server communication, HTTP | Connect the desktop and phone to the backend through a REST API. |

### 2. Independent & Lifelong Learning — Newly Learned Tools and Techniques (PÇ4, PÇ11)

> Explain the techniques, resources, and tools that were not previously learned in any course but learned and used for the project.

We learned the following from official documentation, standards and research papers while building the project.

| Tool or technique | What we used it for | Main learning resource |
| --- | --- | --- |
| Keystroke dynamics | Verify the claimed user from key hold times and the intervals between keys | Killourhy and Maxion (2009), Shadman et al. (2025), KeyRecs dataset paper |
| Argon2id and envelope encryption | Derive a key from the master password and use it to protect a random data key | RFC 9106, argon2-cffi documentation |
| Applied cryptography: AES-256-GCM, Ed25519, replay protection | Encrypt vault records, sign login challenges and reject repeated responses | NIST SP 800-38D, RFC 8032, Python cryptography documentation |
| Electron, React, TypeScript | Build the desktop application and its restricted bridge to Python | Official documentation |
| Storybook, shadcn/ui, Tailwind CSS | Develop and review interface components separately | Official documentation |
| FastAPI, SQLAlchemy, OpenAPI | Build and document the backend API | Official documentation |
| Chromium extension and native messaging | Fill saved logins in Chrome and Edge | Chrome extension documentation |
| Swift, CryptoKit, iOS Keychain | Build the iPhone vault application | Apple developer documentation |
| pynput and operating system input permissions | Capture key timing without storing which key was pressed | pynput documentation, macOS permission guides |
| GitHub Actions and CodeQL | Run tests on Linux, macOS and Windows and scan the code for vulnerabilities | GitHub documentation |

### 3. Changes to Proposed Techniques, Resources, and Tools (PÇ4)

> Explain whether there have been any changes to the techniques, resources, and tools specified in the project proposal document; if so, explain these changes along with the reasons for them.

Yes. The table compares the Project Proposal Form with the current system.

| Project Proposal Form | Current system | Reason |
| --- | --- | --- |
| PyQt6 desktop interface | Electron, React and TypeScript | A shared web component library made the interface faster to build and review. Python still runs the security and behavior code. |
| Random Forest classification with scikit-learn, NumPy, pandas and joblib | Standardized distance to the claimed user’s profile, written in plain Python | A classifier that picks among known users always returns one of them. A distance with a threshold can also reject a person it has never seen. The four libraries were then no longer needed. |
| Keystroke data from volunteers | KeyRecs public dataset (99 participants in the free-text file) | A public dataset gave us enough people to measure error rates and test unknown users. Volunteer sessions are still needed to confirm the results. |
| Raspberry Pi Zero 2 W, fingerprint sensor and USB interfaces | Python fingerprint simulator | The proposal placed physical hardware in a later stage. The simulator let us test the signed protocol first. The hardware will be bought and integrated in CENG 408. |
| Mouse dynamics as a possible extension | Mouse events only counted as activity | We had no mouse recordings from our own users. Mouse movement does not affect the behavior score. |
| Not included | Chrome and Edge autofill, encrypted synchronization and an iOS application | These additions show the vault on real sign-in pages and test whether session restrictions also stop autofill. |
| Not included | Optional system-wide typing monitor | An intruder may work in the browser and never type in our window. The monitor is off until the user turns it on. |

The other main choices were kept: Python, FastAPI, SQLite, SQLAlchemy, Pydantic, pynput, pytest, Ed25519, Argon2id and AES-256-GCM. The optional three-finger sequence was added to the simulator. The usability tests named in the proposal have not been carried out yet.

### 4. Limitations of Techniques, Resources, and Tools (PÇ4)

> What kinds of limitations did the techniques, resources, and tools you used in the project have? Please explain whether you took these limitations into account while developing the project.

We identified the limits below and adjusted the design or the claims we make for each one.

| Technique or tool | Limitation | How we took it into account |
| --- | --- | --- |
| Behavior model | On held-out recordings of a public dataset, FAR was 8.49%, FRR 8.29% and EER 8.40%. When typing was slowed by 25%, 36 of 39 genuine sessions still raised an alarm. | A score can only restrict access. It never signs a user in or unlocks the vault. The demonstration configuration requires three elevated windows in a row, which reduced false alarms on original recordings from 24 to 3 of 39 sessions. |
| Detection delay | Detection needs several windows of 100 key presses. In simulated takeovers the median delay was about 77 to 79 seconds, and about 4 to 5% were missed. | After two idle minutes, one elevated window is enough and autofill stops until the user is verified. After five idle minutes the vault locks. |
| Fingerprint simulator | It has no sensor, liveness check or protected hardware key. | We label it as simulated and make no claim about fingerprint accuracy. The signed protocol was tested against forged, altered, expired and repeated responses. |
| Python memory handling | Python cannot guarantee that a key is erased from memory. | Locking drops all key references. We document that a compromised computer is outside the protection. |
| Encrypted vault file | Encryption cannot reveal that an older valid copy was restored. A forgotten master password cannot be recovered. | Changes to the file during use lock the vault. Both limits are written in the security documents. |
| pynput and macOS | Key capture needs the Input Monitoring permission, and password fields may hide key events. | The application shows when permission is missing. Unscored typing is never treated as proof of identity. |
| Free Apple developer account | It cannot sign the iOS password AutoFill extension. | The iPhone application offers a copy button after a Face ID check. System AutoFill on a physical phone remains untested. |
| Platform coverage | The complete desktop flow was verified only on macOS. | Vault tests also run on Windows and Linux. We do not claim full support for those systems. |

### 5. Addressing Future Requirements (PÇ3)

> Explain what you did to address requirements that may arise in the future for your project. (For example: What did you do to facilitate software maintenance for the project? How did you design the system you developed to handle future demand if usage increases significantly? Did you plan for extra capacity in the hardware design to accommodate additional demands?)

**Maintenance.** The system is divided into separate modules for the desktop, backend, behavior model, device protocol and vault. Written contracts, including an OpenAPI description, define how they communicate. Architecture decisions are recorded in the repository. Changes are merged through pull requests, and automated tests run on each one. The recorded runs include 342 passing backend tests and 422 passing Python security tests on Windows.

**Changing cryptography or the model.** The vault file stores its format version and key derivation settings, so stronger settings can be introduced later. The typing features and the device protocol also carry version numbers.

**Replacing the simulator.** The physical fingerprint device should connect through an adapter that keeps the existing signed message format. The hardware roadmap describes the steps for transport, key storage, sensor testing and review.

**Growth in usage.** Encryption and behavior scoring run on the user’s computer, so the server does not carry that load. The backend stores accounts, sessions and encrypted copies only. Its database layer uses SQLAlchemy, which would ease a move from SQLite to a server database such as PostgreSQL. That move has not been made, and we have not performed load tests.

**Hardware capacity.** No hardware has been built yet. Memory, sensor capacity and spare connections will be decided when the Raspberry Pi model and sensor are confirmed in CENG 408.

**Work planned next.** Physical device integration, a wider behavior evaluation with real participants, account and vault recovery, and an Android vault.

### 6. Realistic Constraints and Conditions (PÇ3)

> Taking into account the six types of constraints listed below, explain what realistic constraints were identified in the Project Proposal Form, what additional constraints arose during the project process, and what steps you took to overcome these constraints.
>
> - a. Economic Constraints and Cost: Specify constraints regarding unit cost, total cost, life-cycle cost, payback period (amortization period), and similar aspects (e.g., using open-source tools due to cost constraints, or hardware budget limitations).
> - b. Environmental Issues and Sustainability: Describe requirements related to zero carbon emissions, energy efficiency, waste management and recycling, and the UN Sustainable Development Goals (e.g., low-energy hardware, recyclable casings, meeting one or more of the 17 UN goals).
> - c. Manufacturability: Applicable if hardware is manufactured or procured; list constraints related to mass production, production time, and procurement (e.g., domestic market availability, procurement lead times).
> - d. Health and Safety: Specify constraints ensuring the product does not harm the user, is easy to use, CE-certified, or compliant with ISO and similar health/safety standards (e.g., user-friendliness of a software interface).
> - e. Ethical and Legal Dimensions: List restrictions regarding compliance with national/international standards (TS, ISO, IEC, IEEE, etc.), intellectual property and copyrights, and engineering ethics (e.g., KVKK compliance, avoiding patent infringement, no pirated software, not building harmful products for profit).
> - f. Social and Political Dimensions: Specify how the system suits the cultural structure, habits, and socioeconomic status of users, as well as regulatory restrictions (e.g., public accessibility, domestic content rules, or hardware import restrictions).

The Project Proposal Form identified five risks. We responded to them as follows.

| Constraint in the proposal | Step taken |
| --- | --- |
| Hardware compatibility | We used a fingerprint simulator and kept the signed message format independent of the sensor. |
| Limited behavioral datasets | We used the KeyRecs public dataset and separated training and test recordings. |
| False authentication decisions | A behavior score can restrict a session but cannot grant access. The demonstration settings require several suspicious windows in a row. |
| Cryptographic mistakes | We used established libraries and tested wrong passwords, altered files and forged or repeated responses. |
| Integration delays | Modules were joined in sprints and tested automatically. The feature freeze moved from 13 to 21 December. |

Further constraints arose during development: macOS input permissions, the signing limits of a free Apple developer account and the handling of biometric data. They are covered in Section 4 and below.

#### a. Economic constraints and cost

We worked without a dedicated budget and used free or open-source tools, public datasets and our own computers. Nothing has been purchased so far. Development needed no sensor because the fingerprint device is simulated. The main cost is labor. Our plan estimates 1,378 person-hours over two semesters, or 1,722.5 with a 25% reserve. These are estimates and not recorded hours.

The physical prototype is planned for CENG 408. We expect it to cost about 6,000 TL for the Raspberry Pi, the fingerprint sensor, the casing and related parts. This is a team estimate for one unit, before supplier quotes. A paid Apple developer membership would be an additional cost and is not included. The desktop application runs locally, so it has no hosting cost at present. The project is academic and has no sales plan, so we did not calculate a payback period.

#### b. Environmental issues and sustainability

The software runs on computers that users already own and needs no dedicated server. The behavior model uses simple statistics and does not need a graphics processor. We have not measured energy use. For the hardware phase we will prefer a low-power board, a reusable USB connection and a casing that can be opened for repair. The project relates most closely to UN Sustainable Development Goal 9 (industry, innovation and infrastructure) and Goal 16 (strong institutions), through safer access to digital services.

#### c. Manufacturability

Nothing has been manufactured or procured. The simulator let us develop the complete protocol without waiting for parts. The proposal names a Raspberry Pi Zero 2 W, a fingerprint sensor and USB interfaces. In CENG 408 we must confirm parts that are available in Türkiye with short delivery times and use standard modules in place of a custom circuit. Procurement is planned for 15–26 February 2027.

#### d. Health and safety

The current product is software and creates no physical hazard. The main risk to the user is losing access to accounts or exposing them. The interface therefore shows the session and vault status, explains what to do when access is restricted and locks automatically. False alarms are a usability risk, especially when a user types more slowly than usual. The physical device should use certified low-voltage USB components. We hold no CE or ISO certification.

#### e. Ethical and legal dimensions

**Personal data.** Typing patterns can identify a person, so we treat them as biometric data under the Turkish Personal Data Protection Law (KVKK, No. 6698). Monitoring is off by default and starts only after the user agrees. Only timing values are used. The pressed key, typed text and mouse position are not stored. Users can stop monitoring and delete their profile. A formal KVKK compliance review has not been carried out.

**Electronic signature.** The project signs login messages with Ed25519. This is not a secure electronic signature under Law No. 5070 and has no legal effect as one.

**Standards and licenses.** We used published standards and established libraries: RFC 9106, RFC 8032 and NIST SP 800-38D. NIST SP 800-63B-4 guided the session design. The KeyRecs dataset is used under CC BY 4.0 with citation. No unlicensed software was used. The repository still needs a license file.

**Responsible use.** The input monitor could be misused to watch other people. For that reason it requires consent, shows its status in the menu bar and never records content. All demonstrations use invented accounts.

#### f. Social and political dimensions

Many people reuse passwords or leave a computer unlocked in shared offices, laboratories and homes. The project addresses this habit without asking for repeated logins during normal use. It works with common browsers and does not require an expensive security key during the software phase. The interface is currently in English only, so Turkish language support is needed for wider use in Türkiye. Fingerprints and typing patterns do not suit everyone, for example people with some physical disabilities, and an accessible alternative must be designed. Import rules and customs costs may limit the choice of sensor in CENG 408.

### 7. Individual Team Member Contributions (PÇ8)

> Explain how each member of the project team contributed to the project (specify each member's name, role, completed tasks, and deliverables).

Tasks are taken from the merged pull requests in the project repository.

| Member | Role | Completed tasks | Deliverables |
| --- | --- | --- | --- |
| **Doğukan Ogan** | AI and desktop | Shared typing feature extraction, first behavior model and live verification. Enrollment, login and vault screens. Risk event API, device reauthentication on the desktop and account restore after restart. Browser autofill, phone pairing, encrypted synchronization and the iOS application. System-wide monitor, attention mode and demonstration portals. Cross-module security review. | Desktop application, Chrome and Edge extension, iOS application, SEC-08 security review, project README |
| **İbrahim Kaan Karaman** | Backend | FastAPI backend, database models and API contracts. Registration, pairing, challenges, signature checks, sessions and audit log. First device simulator. Risk scoring in the desktop worker, automatic vault lock and retry limits. Behavior evaluation with performance graphs. Vault tampering tests and key management documents. | Backend service, behavior evaluation report, vault security test report, key management and recovery document |
| **Oğuz Arda Orhan** | Cryptography and vault | Vault data format, threat model, encryption module and vault create, unlock and edit operations. Vault locking and key lifecycle tests. Storybook design system and the automated test pipeline. Security alerts, reauthentication interface and suspicious activity policy. Backend integration tests and iOS Simulator verification. | Vault and cryptography packages, threat model, CI pipeline, backend test report, mobile verification report |
| **Görkem Çelik** | Device and protocol | Finger slot model, Ed25519 signing prototype and challenge-response protocol. Simulated enrollment, signed responses and backend connection. Tampering and replay tests. Pairing continuity, reauthentication challenges, session transitions and the three-finger sequence. Vault access tests, demonstration flow and clean installation rehearsal. | Device protocol package, protocol attack results, demonstration script, architecture and scope documents, hardware roadmap |
