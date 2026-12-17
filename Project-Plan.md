# Project Plan

**Heisenberg Vault** · Behavioral Biometrics and E-Signature Enabled Smart Password Vault  
Çankaya University · CENG 407/408 · First implementation and results · 9 November – 28 December 2026

The first presentation will demonstrate how the vault responds when a user's typing pattern changes. A simulated fingerprint device signs a login challenge. The user unlocks the vault with a master password and fills a saved login in Chrome or Edge. If the session becomes restricted, the vault locks and autofill stops. Restoring access requires fresh device verification followed by a separate vault unlock.

## Gantt chart

Each row shows one team member's assignment for a work package (WP). The dates below are inclusive. WP6 runs alongside testing and reporting so the team can verify browser and mobile integration before the **21 December feature freeze**.

```mermaid
gantt
    title Heisenberg Vault · November–December 2026
    dateFormat YYYY-MM-DD
    axisFormat %d %b
    tickInterval 1week
    todayMarker off

    section Doğukan
    WP1 Desktop setup      :d1, 2026-11-09, 7d
    WP2 Behavior model     :d2, 2026-11-16, 7d
    WP3 Desktop login      :d3, 2026-11-23, 7d
    WP4 Risk API           :d4, 2026-11-30, 7d
    WP5 Access tests       :d5, 2026-12-07, 7d
    WP6 Autofill and iOS   :d6, 2026-12-07, 15d
    WP7 Desktop demo       :d7, 2026-12-14, 14d

    section Kaan
    WP1 API design         :k1, 2026-11-09, 7d
    WP2 Signed login       :k2, 2026-11-16, 7d
    WP3 Authorization      :k3, 2026-11-23, 7d
    WP4 Risk scoring       :k4, 2026-11-30, 7d
    WP5 Error rates        :k5, 2026-12-07, 7d
    WP6 Encrypted sync     :k6, 2026-12-07, 15d
    WP7 Model report       :k7, 2026-12-14, 14d

    section Oğuz Arda
    WP1 Threat model       :o1, 2026-11-09, 7d
    WP2 Encrypted vault    :o2, 2026-11-16, 7d
    WP3 Key lifecycle      :o3, 2026-11-23, 7d
    WP4 Session guards     :o4, 2026-11-30, 7d
    WP5 Replay tests       :o5, 2026-12-07, 7d
    WP6 Portable vault     :o6, 2026-12-07, 15d
    WP7 API and setup      :o7, 2026-12-14, 14d

    section Görkem
    WP1 Device protocol    :g1, 2026-11-09, 7d
    WP2 Simulator          :g2, 2026-11-16, 7d
    WP3 Device pairing     :g3, 2026-11-23, 7d
    WP4 Session states     :g4, 2026-11-30, 7d
    WP5 Integration tests  :g5, 2026-12-07, 7d
    WP6 Account pairing    :g6, 2026-12-07, 15d
    WP7 Results and tests  :g7, 2026-12-14, 14d

    section Team
    Feature freeze         :milestone, freeze, 2026-12-21, 0d
    Fixes and rehearsal    :rehearse, 2026-12-22, 6d
    First presentation     :milestone, present, 2026-12-28, 0d
```

## Work packages and deliverables

| ID | Work package | Dates in 2026 | Expected result |
|---|---|---|---|
| WP1 | Architecture and interfaces | 9–15 Nov | The team agrees on the authentication protocol, session states, encrypted record format and shared inputs for training and live verification. |
| WP2 | Core components | 16–22 Nov | Component tests cover enrollment, signed challenges, behavioral verification and encrypted credential storage. |
| WP3 | Desktop integration | 23–29 Nov | A user can sign in through the desktop app, save a credential, lock the vault and retrieve the credential after unlocking. |
| WP4 | Risk response and reauthentication | 30 Nov – 6 Dec | A simulated risk event restricts the session and locks the vault. A fresh device proof restores the session while the vault stays locked. |
| WP5 | Evaluation and regression testing | 7–13 Dec | The team records false acceptance and rejection rates on held-out sessions and documents failures involving invalid signatures, expired sessions and altered vault data. |
| WP6 | Persistent login, autofill and mobile integration | 7–21 Dec | The desktop app retains the account across restarts. Chrome and Edge offer matching credentials only when access is allowed. The team records physical-device test results and any mobile limitations separately. |
| WP7 | Reports and presentation | 14–27 Dec | The team produces evaluation charts, test reports, setup instructions and a repeatable demonstration from a clean installation. From 22 December onward, work is limited to fixes, evidence and rehearsal. |

## Team assignments

The table expands the chart labels. Each implementer submits test results or a reproducible demonstration for independent review.

| Package | [Doğukan](https://github.com/dogukanogan) | [Kaan](https://github.com/kaankaramannn) | [Oğuz Arda](https://github.com/oguzardaorhan) | [Görkem](https://github.com/gorkemclk) |
|---|---|---|---|---|
| WP1 | Set up the desktop app, migrate the behavior model and review encryption design. | Define database models, APIs and session states. | Model threats, specify the vault format and set up cryptography tests. | Design the simulator, fingerprint slots and Ed25519 challenge protocol. |
| WP2 | Build enrollment screens and train and evaluate the verifier by session. | Implement registration, challenges, signature checks and sessions. | Implement vault creation, unlock and credential editing. Test integrity. | Connect the simulator to the backend and test signed responses and replay rejection. |
| WP3 | Connect desktop login, vault controls and live verification. | Enforce session permissions and log authentication events. | Implement vault locking and test key handling across lock and unlock. | Pair devices and support fresh verification challenges. |
| WP4 | Implement risk events and device reauthentication. Review security across modules. | Score risk, trigger automatic locking and limit retries and timeouts. | Detect suspicious activity, display alerts and block unauthorized requests. | Implement session transitions and test vault access restrictions. |
| WP5 | Test expired sessions, tampering and incorrect passwords. Document simulator limits. | Measure false accepts and rejects, check audit logs and fix desktop issues. | Analyze false alarms, review dependencies and test forged or replayed responses. | Test backend integration, fix vault state errors and handle device disconnections. |
| WP6 | Build Chrome and Edge autofill, including inline suggestions. Test iOS AutoFill on an iPhone. | Implement encrypted synchronization and document which changes sync in each direction. | Implement portable vault encryption and review browser and iOS autofill. | Preserve device identity across restarts and pair a phone with an existing account. |
| WP7 | Lead the desktop demonstration and report on key management and protocol tests. | Write the model evaluation, review cryptographic integration and prepare the simulator demo. | Report backend tests, document installation and APIs, and outline hardware integration. | Plot evaluation results, report vault tests and verify the full authentication flow. |

## First presentation · 28 December

The team will rehearse the following sequence on 22–27 December using synthetic credentials.

1. Create an account, save a login and fully restart the desktop app. Verify that the same account and encrypted vault are available.
2. Unlock the vault and select a saved login from an inline suggestion in Chrome or Edge. Verify that another site cannot request that credential.
3. Trigger a behavioral risk event. Verify that both vault reads and autofill fail while the session is restricted.
4. Complete a new device challenge. Verify that the vault remains locked until the user enters the master password again.

**Scope as of 17 December 2026.** The browser extension supports toolbar autofill. Inline suggestions remain a target for the presentation. The iOS demonstration depends on a successful physical iPhone test. Android vault support, phone-based login approval, account recovery and physical hardware decisions follow the first presentation. Their dates remain open.
