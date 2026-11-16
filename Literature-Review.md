# Literature & Technology Review and Competitor Analysis

**Project:** Behavioral Authentication & Secure Vault<br>**Course track:** CENG407 — A. Agile / Lean Software Project<br>**Research cut-off:** 9 November 2026<br>**Document status:** Evidence-based academic draft for team review; not an implementation or security-certification report<br>**Project basis:** PROJECT\_BLUEPRINT.md v0.1 and LITERATURE\_TECHNOLOGY\_REVIEW\_WRITING\_BLUEPRINT.md

**Scope and evidence note.** Sections 1.1–1.6 follow the team’s writing blueprint. Section 2 adds a structured competitor/adjacent-solution comparison. Peer-reviewed papers support research findings; standards support protocol principles; vendors’ documentation supports descriptions of their own products, **not** independent claims of superiority. The team’s features are *planned* unless explicitly identified as an existing early prototype. Source numbers refer to the verified links in **References**. The present study is a targeted narrative review, **not** a systematic literature review or an exhaustive market survey. No team performance or penetration-test results are asserted.

## Executive Summary

Authentication at login does not, by itself, establish that the same legitimate individual retains control of an application throughout an extended session. NIST’s current digital-identity guidance explicitly recognizes session monitoring, including behavioral-biometric signals, as a risk-reduction measure that may trigger reauthentication or session termination \[1\], \[2\]. Keystroke- and mouse-dynamics studies offer a research basis for measuring patterns of interaction, but performance depends on the collection task, participant population, evaluation split, measurement window and operating context \[3\]–\[7\]. Consequently, a behavioral model is more appropriately treated as a fallible risk input than as an unconditional authorization mechanism.

Public-key authenticators, including FIDO2/WebAuthn devices, demonstrate an established alternative to trusting simple client-generated success flags \[9\], \[14\]. Their assurance depends not only on signature verification but also on enrollment, challenge freshness, credential binding and the authenticator’s security boundary. The proposed project’s **mock fingerprint device** is intended to test signed challenge–response logic; it does not provide physical key isolation, real fingerprint sensing or presentation-attack detection. A local encrypted password vault provides a bounded asset on which to demonstrate access-policy effects, using established password-based key derivation and authenticated encryption \[10\]–\[12\].

The comparative review finds no basis to claim that individual components are novel. Existing products already offer hardware-backed biometric authentication or mature encrypted vaults, and research demonstrates behavioral monitoring. The proposed engineering contribution is the **testable integration** of simulated device proof, ongoing behavioral risk assessment, policy-controlled reauthentication and local vault access—with explicit security limits. Its value must ultimately be established by reproducible integration and negative-security tests, not by feature counts alone.

## 1. Literature & Technology Review

### 1.1 Existing Authentication Systems and the Need for Continuous Assurance

Knowledge-based authentication (such as a password), possession-based authentication (such as a security key) and biometric authentication address different questions about a claimant’s identity. Multi-factor authentication (MFA) combines distinct factors at an authentication event; a successfully authenticated session may then continue without requesting those factors on every interaction. Current NIST guidance separates authenticators and their assurance levels from the subsequent management of sessions, including timeout and reauthentication rules \[1\], \[2\]. A valid initial authentication is therefore not equivalent to a continuous assertion that the authorized user remains physically present.

A practical threat scenario is workstation handover: an authorized user unlocks an application, leaves it open, and another person begins using the same desktop. Passwords, fingerprint gestures and security keys can significantly strengthen the original login, but ordinarily do not reidentify the user after every keyboard or mouse event. NIST describes *session monitoring* as ongoing evaluation of characteristics that may indicate fraud; examples include timing, usage patterns and typing cadence. Its response options include step-up authentication, termination and investigation \[2\]. These are security-policy decisions, not proofs that any particular behavioral model is accurate.

In this context, *continuous authentication* is an imprecise shorthand. The candidate system will more precisely perform **continuous behavioral risk monitoring**, followed by cryptographically validated reauthentication when its policy demands stronger evidence. This is an important distinction: a keystroke-model prediction is probabilistic, and a false alarm can inconvenience or interrupt the genuine user. Equally, a low-risk score cannot establish that a peripheral actually produced an untampered authentication response. The roles should be separated: evidence acquisition, model inference, session policy and access enforcement.

The project’s planned minimum viable product (MVP) confines that policy to a **desktop application and local vault**. It is not an operating-system login replacement or a global workstation-lock product. This constrained choice makes evaluation feasible: the team can measure whether a suspicious event leads to restricted vault access and a fresh reauthentication challenge, without suggesting that arbitrary desktop processes or an attacker with administrator privileges are contained by a Python prototype.

### 1.2 Behavioral Biometrics: Keystroke and Mouse Dynamics

#### 1.2.1 Keystroke Dynamics

Keystroke dynamics studies patterns in keyboard-event timing rather than relying exclusively on the characters typed. Common measurements include **dwell time** (duration a key remains depressed), **flight time** or inter-key intervals, digraph timing and aggregate statistics over a set of events \[3\], \[4\]. Two tasks should not be conflated: **identification** chooses an identity among known classes, whereas **verification** evaluates whether the observed behavior is consistent with a *claimed* user, possibly when the impostor is entirely unknown. The latter better matches an already-authenticated workstation session.

Killourhy and Maxion established a valuable common benchmark for keystroke anomaly detectors: 51 typists entered the same password 400 times each, and 14 detectors were evaluated using a specified genuine-versus-impostor protocol \[3\]. Their public benchmark reports a mean equal-error rate (EER) of **9.62%** for a scaled Manhattan detector under those specific conditions \[3\]. This should not be read as the expected error rate for free-text, continuous desktop monitoring. Indeed, the benchmark’s fixed password and repeated, controlled task differ substantially from ordinary application activity. Its more general lesson is methodological: comparisons require common datasets, task definitions and scoring procedures.

Ahmed and Traoré studied **free-text** keystroke recognition, where text varies and observed digraphs can be sparse. Their IEEE Transactions on Cybernetics paper reports an experiment involving **53 users** in a heterogeneous environment, with an EER of **2.46%**, and a follow-up involving **17 users** in a homogeneous setting, with an EER of **2.13%** \[5\]. The corresponding published FAR and FRR values are tied to their experimental setup and operating points, and cannot be directly compared with the fixed-password benchmark as a ranking of algorithms. The study shows both the promise of free-text analysis and the dependence of results on representation, missing features and experimental context.

The broader 2025 survey by Shadman *et al.* reviews keystroke datasets, feature extraction, statistical and machine-learning algorithms, and different input contexts \[4\]. Taken together, the literature suggests that the algorithm family—distance metrics, support vector methods, Random Forest or neural approaches—is only one dimension of quality. The method used to split sessions into training and testing, the amount of enrollment data, typing context and drift over time can materially change the measured error rate. In a continuous model, overlapping event windows may also produce highly related samples; a random split of these windows risks evaluating the model on patterns almost duplicated in training. The project should therefore reserve entire sessions or collection days before extracting overlapping windows, and separately test users who did not participate in enrollment.

The project blueprint describes an **early two-user Random Forest prototype**, with timing/category events rather than stored keystroke text. It also identifies a difference between training windows and live-inference windows. These are starting conditions, **not validated research results**. The next evaluation must adopt one versioned extractor for training and inference, establish a sufficient-data state, choose thresholds on validation data, and report false acceptance rate (FAR), false rejection rate (FRR), relevant latency and realistic false-alarm scenarios. A classifier that reliably labels two known colleagues would still not establish robust detection of unseen impostors.

#### 1.2.2 Mouse Dynamics and Multimodal Fusion

Mouse dynamics studies actions such as pointer movement, velocity, acceleration, turning patterns, pauses and click durations. Khan *et al.* survey datasets, feature definitions, statistical and machine-learning techniques, widget interactions, data fusion and study limitations \[6\]. A principal issue is context: a user’s movements while navigating menus or completing an administrative task can differ from those in a drawing application or a period of keyboard-only work. Sparse or absent input is not necessarily suspicious, and missing modality data must not be mistaken for negative biometric evidence.

The Balabit Mouse Dynamics Challenge provides an openly documented data resource with pointer positions and timestamps \[7\]. Its authors specifically explain that the challenge’s simulated attacker sessions were constructed by mixing data from other users, rather than collecting genuinely hijacked sessions. This distinction limits ecological validity and should be acknowledged if the dataset is used for experimentation. A model evaluated on this benchmark alone cannot establish its detection performance against an active adversary who intentionally imitates a legitimate user’s interactions.

Mondal and Bours studied continuous authentication using a combination of keystroke and mouse biometrics and a dynamic trust model, reporting experiments on data collected from **53 users in uncontrolled conditions** \[8\]. This work is particularly relevant to the proposed session-risk policy because it considers trust changes over interactions instead of treating every isolated event as a fresh login. It does not, however, justify taking the uncalibrated arithmetic mean of unrelated keyboard and mouse confidence outputs.

For the MVP, the writing blueprint correctly prioritizes keyboard behavior (P0) over mouse-model integration (P1). A technically defensible sequence is to characterize each modality separately, establish score semantics and quality gates, evaluate missing-input cases, and only then consider calibrated **late fusion**. Potential tests should include a genuine user typing one-handed, changing keyboards, pausing for long periods and using mouse-only workflows. Monitoring should have transparent consent, stop controls, limited retention and no collection of literal passwords or private text. Event timing and behavioral summaries remain potentially identifying personal data even if text is never stored \[2\].

#### 1.2.3 Comparative Evidence From Behavioral Studies

| **Study / source** | **Task and evidence** | **Method or scope** | **Transfer limitation relevant to this project** |
| --- | --- | --- | --- |
| Killourhy & Maxion (2009) \[3\] | 51 typists; 400 repeats of one password; reproducible impostor tests | 14 anomaly detectors; benchmark reports best mean EER 9.62% | Fixed text and specific benchmark protocol, not continuous free text |
| Ahmed & Traoré (2014) \[5\] | Free-text recognition; 53-user heterogeneous experiment; reported EER 2.46% | Monograph/digraph modeling and missing-feature estimation | Different collection conditions and metrics preclude direct ranking against \[3\] |
| Shadman *et al.* (2025) \[4\] | Review of datasets, input contexts and methods | Survey, not one new model benchmark | Explains comparison criteria; does not validate this team’s classifier |
| Balabit challenge (2016) \[7\] | Public pointer timing/position records | Mouse-dynamics benchmark | Impostors are artificially simulated, not observed real hijackers |
| Mondal & Bours (2017) \[8\] | Continuous keyboard/mouse monitoring; dataset of 53 users | Dynamic trust model and combined modality study | Its conditions and trust model must be checked before implementation transfer |
| Khan *et al.* (2024) \[6\] | Review of mouse and widget-interaction studies | Survey of features, algorithms, datasets and fusion | Highlights heterogeneity; no universal mouse-only threshold follows |

*Table 1. The selected evidence is heterogeneous. Reported EER values are deliberately not presented as a cross-paper leaderboard.*

### 1.3 Fingerprint Authentication, Secure Devices and Challenge–Response Protocols

#### 1.3.1 Fingerprint Authentication and Trust Assumptions

Fingerprint recognition consists of enrollment, later sensing, representation and matching. A local fingerprint match answers a different question from a public-key signature. A successful match may tell a trusted authenticator that its local user-verification condition was satisfied. A signature can prove that an entity possessing a private key signed particular message bytes, but **does not independently prove** that the sensor saw a live finger. Presentation attacks, tampered sensor-to-controller messages, replacement of stored templates and key extraction require their own hardware and adversary assumptions.

Real-world systems illustrate these boundaries. Microsoft’s Windows Hello for Business supports biometric or PIN gestures associated with locally protected key material and may use a trusted platform module (TPM) for stronger key protection \[13\]. Yubico’s YubiKey Bio Series combines fingerprint verification with FIDO2 authentication; the vendor documents enrollment, a PIN fallback and fingerprint retry behavior \[14\]. These are examples of integrated products with mature ecosystems, not evidence that the team’s planned software simulator shares their hardware guarantees. Neither is a drop-in solution to the proposed keyboard-risk monitoring and application-specific vault state machine.

The team should distinguish **sensor verification**, **authenticator key possession**, **initial pairing trust**, **session binding** and **authorization policy** in its threat model. If the host controls the simulated fingerprint result and stores the mock device’s private key, a successful signed response demonstrates that the simulator and verifier follow the agreed protocol under the test assumptions; it does not demonstrate resistance to host compromise. Likewise, a proposed three-finger order is a project-specific interaction pattern—not a standardized independently proven second factor. Its security value depends on whether matching is trusted, retries are limited and the attacker can observe or reproduce the sequence.

#### 1.3.2 Cryptographic Challenge–Response and Replay Resistance

WebAuthn Level 3 (a W3C Recommendation as of August 2026) specifies public-key credential creation and use with authenticator-mediated user consent and signed assertions scoped to a relying party \[9\]. This established approach is useful as a reference architecture for asymmetric proof and verifier-controlled challenges, even though the planned application-specific custom protocol is not WebAuthn/FIDO2 compliant. NIST likewise distinguishes cryptographic authenticators, reauthentication and session management \[1\], \[2\].

For the proposed MVP, a verifier should generate a fresh, unpredictable, one-time challenge and associate it with the requested user, paired device, session, operation purpose and expiry. The mock device would sign a **canonical, unambiguous representation** of the relevant fields after applying its simulated local verification condition. The verifier would validate the trusted public key, signature, challenge freshness, binding, expiration and single-use status before the session policy grants any protected operation. If result=VERIFIED is received without a valid signature or is detached from its challenge, it must remain an untrusted string.

Ed25519 is a proposed signature choice; the EdDSA specification and test vectors are available in RFC 8032 \[15\]. It has an established implementation ecosystem, although choosing a recognized algorithm alone does not secure a protocol. Authentication must also address trusted public-key enrollment (including *trust on first use* limitations), key rotation or revocation, replay state, serialisation ambiguity, timeouts and error handling. Tests should explicitly cover changed message bytes, changed purpose, wrong user or device, incorrect public key, reused challenge, expired challenge and disconnected device. The project should record **what was verified and in which threat model**, rather than describing all signed responses as inherently hardware secure.

#### 1.3.3 Three-Finger Sequence and Reauthentication

The blueprint designates a three-finger sequence as a planned reauthentication option, with unresolved decisions about enrollment, repetition, attempt counts and reset behavior. The sequence may provide an additional local interaction requirement in a trusted device, but its incremental security has not been demonstrated. It should be analyzed against observation, guessing, sensor failure, coercion and the possibility of manipulating the sensor-controller link. In the simulator, the sequence can be represented by test-only finger slots; no implication of actual biometric matching or liveness should be made.

The recommended implementation order is therefore **first** signed challenge–response and negative verification tests, **then** optional multi-step sequence behavior, and **later** replacement of the mock adapter by an independently assessed hardware interface. This also aligns with the blueprint’s decision to prioritize protocol validity over attractive but unverified peripheral features.

### 1.4 Secure Password Managers, Vault Encryption and Key Management

A password vault stores credentials and therefore provides a concrete asset to protect through authentication and session authorization. Established password managers differ in their synchronization and key-management architectures. KeePassXC is oriented around a local KDBX database, with cloud synchronization left to a user’s file-sync solution; its documentation supports Argon2 for modern KDBX formats \[16\]. Bitwarden documents client-side encryption before cloud storage and a master-password-based key-derivation design \[17\]. 1Password’s security design adds a distinct **Secret Key** alongside the account password and encrypted data \[18\]. These products demonstrate that encrypted vaults and key management are substantial mature problem domains; the student prototype should not claim superior vault cryptography without independent evaluation.

The proposed project uses an explicit separation between a randomly generated **data encryption key (DEK)** for vault records and a **key encryption key (KEK)** derived from a master password. Argon2id is a memory-hard password-based key derivation candidate documented in RFC 9106 \[10\]. Password-derived encryption must be distinguished from password *verification hashing*: both may employ Argon2id, but their outputs, uses and key-release policies differ. A high-entropy vault DEK can be wrapped by a derived KEK, permitting a future design with alternative recovery envelopes without encrypting every record directly under a human-selected password.

AES-GCM provides authenticated encryption with associated data (AEAD), allowing ciphertext tampering to be detected during decryption \[11\]. Security depends critically on correct nonce management; the same nonce must not be reused with the same key \[12\]. Record identifiers and version fields may be authenticated as associated data, but associated data is **not encrypted**. A secure storage design must decide which metadata remain visible, how rollback or deleted-record restoration is treated, and how encrypted backups are recovered. None of these requirements is automatically solved by using the words “AES-256” or “Argon2id.”

An additional separation is essential: **authentication to the application**, **authorization to access the vault**, and **ability to decrypt the vault** are not interchangeable. Reauthentication may renew a permitted session, but it cannot reconstruct a DEK when the user has forgotten every key-recovery secret. A simple email-confirmation link might establish an account-recovery claim; it is not, without an explicitly designed cryptographic envelope, a vault-decryption key. The planned MVP therefore treats full recovery, decoy vaults and honeywords as later or isolated research features rather than mandatory functionality. Python-process key erasure can only be best effort, and a fully compromised host falls outside the strongest claims available to this prototype.

### 1.5 Relevant Technologies, Frameworks and Architectural Alternatives

The Agile/Lean track requires a review of relevant tools and engineering decisions, not only biometric studies. The following comparisons use documentation to establish technical properties and engineering judgment to evaluate fit for the bounded prototype. The team has selected React and TypeScript for the user interface and is developing a shared component library with shadcn/ui, Tailwind CSS and Storybook; the desktop packaging/runtime and some backend deployment choices remain open.

#### 1.5.1 Desktop UI and Behavioral Input Collection

**The current UI implementation uses React with TypeScript, rather than the PyQt6 framework proposed in the original blueprint. A shared component library based on shadcn/ui and Tailwind CSS supports consistent enrollment forms, vault management views, status indicators and reauthentication flows \[19\]. Storybook is used to develop and review UI components in isolation \[20\]. This separation supports iterative interface work while Python remains responsible for behavioral analysis, cryptography and security-related backend logic. The React-based UI is not, by itself, a packaged desktop application: the team still needs to choose and validate its desktop host/runtime and its interface to Python services. The component library and Storybook setup are implemented development infrastructure, not evidence that the complete vault workflow is integrated or security-tested.**

The existing prototype uses **pynput** for input events. Its published platform limitations show that macOS keyboard-monitoring permissions can require accessibility/access permissions, and Windows event capture also has limitations \[21\]. As a result, operating-system choice must be fixed early, with real permission tests, visible consent and controls to pause or stop monitoring. An alternative is application-local event handling, which narrows collection scope but cannot observe usage outside the application. The choice should follow the approved threat model and participant privacy plan, not simply the easiest way to collect as much data as possible.

#### 1.5.2 Backend, Session Policy and Persistence

**FastAPI** supports Python type-based request validation, automatic OpenAPI descriptions and API documentation \[22\]. A local HTTP service would make contracts between desktop, AI events and device simulation explicit and independently testable. The alternative—an **in-process Python service layer**—can reduce ports, processes and deployment complexity. The blueprint leaves this decision unresolved. Even a localhost service requires attention to client authorization, process lifecycle, tokens, port conflicts and the fact that local administrative compromise is outside its guarantees.

**SQLite** is an embedded, serverless and transactional database engine \[23\]. It is proportionate to a one-machine MVP storing users, paired public keys, challenges, session states and sanitized audits. PostgreSQL would be reasonable for a later multi-user server deployment but would add configuration and operating overhead to the initial demonstration. A database engine does not itself protect vault plaintext; sensitive record payloads should remain encrypted by a separate security component before persistence.

#### 1.5.3 Cryptography, Device Adapters and Testing

The **Python cryptography** library exposes established primitives including Ed25519 and AEAD APIs, with explicit cautions about correct usage \[12\], \[24\]. These APIs are preferable to implementing new signature or encryption algorithms. The team must still define canonical signed bytes, persistent challenge-consumption semantics, key storage, replay protection, parameter defaults and structured failure cases.

A device-interface abstraction should present consistent operations—such as pairing, receiving a challenge, producing a response, reporting status and disconnecting—whether the implementation is MockDevice or a future physical adapter. For future serial transport, **pySerial** offers a cross-platform Python serial interface \[25\], but it does not supply authentication or authenticated framing by itself. A swappable adapter permits early end-to-end tests while preventing the simulator’s test-only fingerprint identifiers from leaking into product security assumptions.

Automated tests are necessary evidence. **pytest** provides fixtures and parametrization suitable for repeated positive and negative test cases \[26\]. The first security suite should assert that fake success, modified signatures, wrong-session proof, expired or reused challenges and revoked devices never authorize vault access. Behavioral-model tests should independently establish grouped data splits and user-exclusion rules. The combined end-to-end suite should test that risk events cannot directly elevate authorization and that rejected reauthentication leaves the vault inaccessible.

#### 1.5.4 Technology Trade-off Matrix

| **Concern** | **Primary candidate** | **Practical alternative** | **Rationale and unresolved issue** |
| --- | --- | --- | --- |
| Desktop UI | React + TypeScript, shadcn/ui and Tailwind CSS \[19\] | Storybook component development \[20\]; desktop host TBD | React UI and Storybook workspace are set up; Python integration, desktop packaging and target OS require validation |
| Keyboard/mouse capture | pynput \[21\] | Application-local/OS-specific event APIs | Wider event scope versus permissions, portability and privacy |
| Session service | Local FastAPI \[22\] | In-process Python policy service | Testable HTTP contracts versus extra process/port attack surface |
| Persistence | SQLite \[23\] | Server database for later phases | Embedded transactional state suits single-device MVP; encryption is separate |
| Device proof | Ed25519 via cryptography \[15\], \[24\] | Another reviewed standard signature scheme | Short, standard signatures; protocol and key trust remain critical |
| Local encryption | Argon2id + AES-GCM \[10\]–\[12\] | Other reviewed standard KDF/AEAD combinations | Well-documented primitives, subject to correct parameters/nonces |
| Device transport | In-memory mock adapter | pySerial/USB future adapter \[25\] | Tests protocol flow now without asserting physical hardware security |
| Automated tests | pytest \[26\] | Python unittest | Reusable fixtures and parametrized negative cases |

*Table 2. “Primary candidate” reflects the present blueprint or a defensible evaluation direction; it is not a claim that all choices are implemented or finalized.*

### 1.6 Comparative Synthesis, Research Gaps and Project Positioning

Across the evidence, three separate security questions emerge. First, **who was authenticated at the beginning of the session?** Standards-based authenticators address this through credential enrollment and fresh cryptographic proof \[1\], \[9\]. Second, **does subsequent interaction appear consistent with the authenticated user?** Behavioral biometrics provide imperfect evidence, whose reliability depends on realistic, correctly separated evaluation data \[3\]–\[8\]. Third, **what remains accessible when that evidence becomes suspicious?** This is an authorization and key-lifecycle problem, especially when a local encrypted vault is the protected resource \[10\]–\[12\]. A system that simply concatenates a fingerprint-success flag, an ML percentage and an encrypted database would not correctly solve these questions.

The literature does **not** demonstrate that this combination is unprecedented. A narrower, defensible engineering gap is the need for a **transparent, reproducibly tested integration of these layers under a specified local-app threat model**, particularly one that distinguishes simulated device proof from real hardware assurance and a behavioral *risk* score from a final access decision. Integration is an objective to validate, not a proven security improvement. The value of the prototype will depend on whether cross-module state transitions, negative protocol tests, realistic unknown-user tests and vault-lock behavior can be demonstrated consistently.

The project can therefore be organized around four engineering research questions:

- **RQ1:** Can the simulated authenticator generate valid signatures over fresh, session-bound challenges while a verifier rejects tampered, expired, reused or mismatched responses?

- **RQ2:** Can keystroke-derived risk scores distinguish the enrolled session owner from other or unknown users under session-separated evaluation, with measured error rates and warning latency?

- **RQ3:** Can a central authorization policy enforce TRUSTED → SUSPICIOUS → REAUTH\_REQUIRED → LOCKED/TRUSTED transitions without giving the AI model unilateral permission to reveal vault data?

- **RQ4:** Which measured claims can be made about the mock protocol and encrypted vault, and which claims must await physical hardware, broader participant studies and independent adversarial testing?

The questions deliberately remain unanswered at the literature-review stage. For the December proof-of-concept, the team should prefer a small number of repeatable positive and negative demonstrations over unsupported assertions of production readiness, FIDO2 compliance or fingerprint presentation-attack resistance.

## 2. Competitor and Adjacent-Solution Analysis

### 2.1 Comparison Method and Classification

The relevant landscape includes **direct alternatives for individual modules**, rather than a single market of exact replicas. Systems were selected to illustrate three groups: (i) fingerprint/security-key authenticators; (ii) encrypted password managers; and (iii) behavioral continuous-authentication approaches. A vendor product’s own technical documentation is used for documented features; the analysis of *fit or difference relative to our MVP* is the team’s interpretation. An item marked “not documented in reviewed sources” is **not** proof that the vendor lacks the feature. No price, external penetration-test score or unsourced claim of commercial superiority is used.

### 2.2 Product Profiles

**YubiKey Bio Series (Yubico).** The YubiKey Bio Series combines fingerprint user verification and FIDO2 public-key authentication, with documented PIN fallback and authenticator enrollment behavior \[14\]. Compared with a mock security-device protocol, it offers a genuine shipping authenticator with established FIDO functionality. The team’s differentiator is *not stronger device security*: it is studying application-specific behavioral triggers and their connection to a vault policy. A future project iteration should seriously consider using a mature FIDO authenticator instead of introducing a custom production cryptographic protocol.

**Windows Hello / Windows Hello for Business (Microsoft).** Windows Hello supports local biometric or PIN gestures to release protected authentication keys, with TPM protection on supported devices \[13\]. It is an instructive example of integrating user verification with a platform security boundary. Unlike the project’s proposed narrow MVP, it is coupled to the operating system’s credential and platform services. The team’s prototype has neither Windows Hello’s platform integration nor its general security scope, but may remain more controlled for experiments on custom session-risk rules.

**KeePassXC.** KeePassXC is a mature local-first password manager centered on KDBX vault files and supports Argon2-based protection for modern database formats \[16\]. It is the strongest architectural reference here for an offline or locally owned credential store. Its purpose is broader password management, whereas the student’s planned vault is primarily a test asset for access-control research. The project should not position a new CRUD interface as an innovation relative to KeePassXC; it should instead demonstrate the policy behavior and documented cryptographic choices around it.

**Bitwarden.** Bitwarden documents encryption of vault data on the client before storing ciphertext on servers, with cloud-oriented synchronization and supported master-password KDF options \[17\]. It illustrates a different design trade-off from the student’s local-only demo: convenient cross-device access brings account and synchronization architecture questions that are intentionally outside the MVP. A comparison must not imply that Bitwarden stores user vaults as unencrypted server-side data or that the project is inherently safer merely by lacking synchronization.

**1Password.** Its publicly released security design describes a two-secret key-derivation approach involving the account password and an additional Secret Key \[18\]. This is relevant to offline-guessing resistance and the distinction between account authentication and vault decryption. The team’s proposed Argon2id/DEK/KEK envelope approach should be evaluated on its own threat model rather than presented as universally preferable to 1Password’s mature design.

**Continuous behavioral-authentication research systems.** Mondal and Bours provide a research comparison for continuous trust updates using keyboard and mouse behavior \[8\], while the surveys \[4\], \[6\] describe a wider research ecosystem. Such studies are closer to the intended **risk-monitoring component** than password managers are. They are not automatically competing products with a comparable vault, biometric USB device or deployment architecture. This makes component-based comparison more accurate than calling every named solution a direct competitor.

### 2.3 Competitor Feature/Scope Matrix

| **Solution / source** | **Primary purpose** | **Published evidence relevant to comparison** | **Relation to proposed MVP** | **Important caution** |
| --- | --- | --- | --- | --- |
| YubiKey Bio \[14\] | Fingerprint-enabled hardware FIDO authentication | Authenticator user verification, FIDO support, PIN fallback | Benchmark for real device trust; potential future replacement for mock | Mock device does **not** offer equivalent hardware assurance |
| Windows Hello \[13\] | Platform-integrated biometric/PIN and key protection | Platform credential protection, TPM use where available | Model for local key-release boundaries | Project does not control OS authentication |
| KeePassXC \[16\] | Local password-vault management | KDBX files, configurable KDF and local database workflow | Close analogue to local vault storage | Project vault is not a feature-complete password manager |
| Bitwarden \[17\] | Encrypted vault with synchronization and account ecosystem | Client-side encryption, encrypted server storage | Illustrates cloud-vs-local trade-off | Do not infer untested security superiority from deployment model |
| 1Password \[18\] | Encrypted credential management | Account password + Secret Key design | Alternative account/vault key-management model | Vendor architecture statements are not comparative laboratory results |
| Mondal & Bours \[8\] | Continuous behavioral trust modeling | Combined keyboard/mouse research on 53-user dataset | Research comparator for risk-policy mechanism | Not a direct consumer vault/hardware product |
| **Proposed project** \[P\] | Bounded integrated security demonstration | Planned mock signed proof, keystroke risk, state policy, local encrypted vault | Measures cross-component interactions in one demo | **Not implemented/validated in this review; no hardware security claim** |

*Table 3. Feature descriptions are selected and verified, not comprehensive capability audits. \[P\] denotes the team’s two supplied project documents, not external evidence.*

### 2.4 Competitive Positioning and Non-Goals

The realistic positioning is an **academic integration and evaluation prototype**, not a commercial replacement for password managers, platform login or FIDO security keys. Three proposed design choices make its demonstration distinctive within a course project: (1) explicit connection of ongoing behavioral anomaly signals to a centralized policy; (2) a mock authenticator that can be driven through reproducible signature/replay-negative tests; and (3) an encrypted vault serving as a resource whose permission state visibly changes with reauthentication. These are **project design choices**, not verified novel inventions.

The comparison also suggests two practical alternatives worth discussing in later design decisions. First, a product-oriented version might integrate an existing standards-based authenticator, reducing the risks of maintaining a custom protocol. Second, if a password manager were the principal business goal, extending a mature encrypted-vault ecosystem could be more sensible than reimplementing its features. For CENG407, the educational value instead lies in making module contracts, threat assumptions and policy consequences observable and testable.

### 2.5 Proposed Evaluation Criteria for a Later Head-to-Head Study

A formal future comparative evaluation would require common conditions and a precise security goal. Suitable criteria include: replay and tamper rejection, unknown-user FAR/FRR, genuine-user false-alarm rate, time to reauthentication prompt, recovery behavior, input-data collection permissions, vault access after lock, device disconnect behavior, operating-system support and key isolation. The team **must not** report any product’s result on those criteria as measured unless it has performed a lawful, reproducible test. Vendor materials alone are not sufficient to create a comparable numerical leaderboard.

## 3. Evidence Matrix and Verification Notes

| **ID(s)** | **Source category** | **Specific evidence used** | **Evidence limitations / review action** |
| --- | --- | --- | --- |
| \[1\], \[2\] | NIST standards/guidance | Authenticator/session separation, session monitoring and reauthentication | Normative in relevant scope; **does not certify** project implementation |
| \[3\] | Peer-reviewed paper + author benchmark | 51 users, 400 fixed-password entries, detector comparison, specific EER | Controlled fixed text; not general session performance |
| \[4\] | Peer-reviewed survey | Keystroke methods, datasets and contextual limitations | Survey synthesizes rather than supplies project benchmark |
| \[5\] | Peer-reviewed paper | Free-text methodology and reported participant groups/EER | Context-dependent operating points; not directly comparable to \[3\] |
| \[6\] | Peer-reviewed survey | Mouse features, datasets, fusion and limitations | Literature heterogeneity |
| \[7\] | Public dataset documentation | Mouse records; simulated impostor construction | No genuinely hijacked sessions in described dataset |
| \[8\] | Peer-reviewed paper | Continuous keyboard/mouse study; 53 users | Full method should be checked before reproducing trust scores |
| \[9\], \[15\] | Standard/specification | WebAuthn public-key credential model; EdDSA signing | Custom desktop protocol is not FIDO2/WebAuthn |
| \[10\]–\[12\] | RFC, NIST standard, library docs | Argon2, AES-GCM, nonce constraints | Implementation correctness still unverified |
| \[13\], \[14\], \[16\]–\[18\] | Vendor technical documentation | Product architecture and documented features | Self-reported product descriptions, not independent benchmarks |
| \[19\]–\[26\] | Official framework documentation | GUI, input permission, API, database, library and testing features | Version/platform/licensing details require recheck at release |

*Review limitations.* This draft prioritizes accessible abstracts, standards pages, published documentation and full-text resources where available. It does not claim exhaustive examination of every referenced article’s experimental appendix, nor independent security testing of commercial products. Where a source does not establish a capability, the document avoids treating its absence from selected documentation as a demonstrated product defect.

## References

**Academic literature and public datasets**

\[3\] K. S. Killourhy and R. A. Maxion, “Comparing Anomaly-Detection Algorithms for Keystroke Dynamics,” *Proc. 39th Annual IEEE/IFIP International Conference on Dependable Systems and Networks (DSN)*, 2009. [Author-hosted paper](https://www.cs.cmu.edu/~maxion/pubs/KillourhyMaxion09.pdf); [benchmark/data and evaluation protocol](https://www.cs.cmu.edu/~keystroke/).

\[4\] R. Shadman, A. A. Wahab, M. Manno, M. Lukaszewski, D. Hou, and F. Hussain, “Keystroke Dynamics: Concepts, Techniques, and Applications,” *ACM Computing Surveys*, vol. 57, no. 11, article 283, 2025. DOI: [10.1145/3733103](https://doi.org/10.1145/3733103).

\[5\] A. A. Ahmed and I. Traoré, “Biometric Recognition Based on Free-Text Keystroke Dynamics,” *IEEE Transactions on Cybernetics*, vol. 44, no. 4, pp. 458–472, 2014. DOI: [10.1109/TCYB.2013.2257745](https://doi.org/10.1109/TCYB.2013.2257745).

\[6\] S. Khan, C. Devlen, M. Manno, and D. Hou, “Mouse Dynamics Behavioral Biometrics: A Survey,” *ACM Computing Surveys*, vol. 56, no. 6, article 154, 2024. DOI: [10.1145/3640311](https://doi.org/10.1145/3640311).

\[7\] Á. Fülöp, L. Kovács, T. Kurics, and E. Windhager-Pokol, “Balabit Mouse Dynamics Challenge data set,” 2016. [Dataset and documented attack-model limitations](https://github.com/balabit/Mouse-Dynamics-Challenge).

\[8\] S. Mondal and P. Bours, “A Study on Continuous Authentication Using a Combination of Keystroke and Mouse Biometrics,” *Neurocomputing*, vol. 230, 2017. DOI: [10.1016/j.neucom.2016.11.031](https://doi.org/10.1016/j.neucom.2016.11.031).

**Standards, protocols and security references**

\[1\] NIST, *SP 800-63B-4: Digital Identity Guidelines—Authentication and Authenticator Management*, 2025. DOI: [10.6028/NIST.SP.800-63B-4](https://doi.org/10.6028/NIST.SP.800-63B-4).

\[2\] NIST, *SP 800-63B-4, Session Management / Session Monitoring*, 2025. [Online text](https://pages.nist.gov/800-63-4/sp800-63b/session/).

\[9\] W3C, *Web Authentication: An API for Accessing Public Key Credentials—Level 3*, Recommendation, 25 August 2026. [Specification](https://www.w3.org/TR/webauthn-3/).

\[10\] A. Biryukov, D. Dinu, D. Khovratovich, and S. Josefsson, *Argon2 Memory-Hard Function for Password Hashing and Proof-of-Work Applications*, RFC 9106, 2021. [RFC](https://www.rfc-editor.org/rfc/rfc9106.html).

\[11\] M. Dworkin, *Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC*, NIST SP 800-38D, 2007. DOI: [10.6028/NIST.SP.800-38D](https://doi.org/10.6028/NIST.SP.800-38D).

\[12\] Python Cryptography Project, *Authenticated Encryption (AEAD) Documentation*. [Official documentation](https://cryptography.io/en/stable/hazmat/primitives/aead/).

\[15\] S. Josefsson and I. Liusvaara, *Edwards-Curve Digital Signature Algorithm (EdDSA)*, RFC 8032, 2017. DOI: [10.17487/RFC8032](https://doi.org/10.17487/RFC8032).

**Product/system and technology documentation**

\[13\] Microsoft, *How Windows Hello for Business Works* and *Windows Hello Security Architecture*. [Official documentation](https://learn.microsoft.com/en-us/windows/security/identity-protection/hello-for-business/how-it-works).

\[14\] Yubico, *YubiKey Bio Series Specifics / Fingerprint Authentication*. [Technical manual](https://docs.yubico.com/hardware/yubikey/yk-tech-manual/yk5-bio-specifics.html).

\[16\] KeePassXC, *User Guide* and *Documentation & FAQ*. [User guide](https://keepassxc.org/docs/KeePassXC_UserGuide); [documentation](https://keepassxc.org/docs/).

\[17\] Bitwarden, *Encryption Protocols*. [Official documentation](https://bitwarden.com/help/what-encryption-is-used/).

\[18\] 1Password, *1Password Security Design*, white paper, release v0.4.7, 25 June 2024. [Technical white paper](https://1password.com/files/1Password-White-Paper.pdf).

\[19\] React, React Documentation; Microsoft, TypeScript Documentation; shadcn, UI Documentation; Tailwind Labs, Tailwind CSS Documentation. Official framework and component documentation.[Official documentation](https://en.riverbankcomputing.com/software/pyqt)

\[20\] Storybook, Storybook Documentation (React and component development). Official documentation.[Official documentation](https://doc.qt.io/qtforpython-6/)

\[21\] pynput, *Platform Limitations*. [Official documentation](https://pynput.readthedocs.io/en/latest/limitations.html).

\[22\] FastAPI, *Features*. [Official documentation](https://fastapi.tiangolo.com/features/).

\[23\] SQLite, *About SQLite*. [Official documentation](https://www.sqlite.org/about.html).

\[24\] Python Cryptography Project, *Asymmetric Algorithms / Ed25519*. [Official documentation](https://cryptography.io/en/latest/hazmat/primitives/asymmetric/).

\[25\] pySerial contributors, *pySerial: Python Serial Port Access Library*. [Official project](https://github.com/pyserial/pyserial).

\[26\] pytest, *About Fixtures / Test Parametrization*. [Official documentation](https://docs.pytest.org/en/stable/explanation/fixtures.html).
