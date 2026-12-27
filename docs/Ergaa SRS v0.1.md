# Software Requirements Specification: Ergaa

**Ergaa: Edge-Optimized Mobile Computer Vision for Ethiopian Sign Language**

Addis Ababa University · CTBE · School of Electrical and Computer Engineering (Computer Engineering stream)

**Document ID:** ERGAA-SRS-001 · **Version:** 0.1 (draft for advisor review) · **Date:** December 10, 2026

**Authors:** Lemi Negeso (UGR/1087/15), Solomon Hizkiel (UGR/2559/15) · **Advisor:** Dr. Bisrat Derebssa Dufera

**Baseline:** BSc Thesis Project Proposal, submitted October 25, 2026, plus the agreed corrections listed in section 1.5.

This document says **what** Ergaa must do and how well. It deliberately says nothing about **how** to build it. Technology, architecture and algorithm choices belong in the design document.

## 1. Introduction

### 1.1 Purpose

This SRS defines the requirements for the Ergaa prototype so that the team, the advisor and the evaluators share one testable description of the product. Every requirement has an ID, a priority and a way to verify it.

### 1.2 Product scope

Ergaa is an Android application that supports short, limited-vocabulary communication between a person who uses Ethiopian Sign Language (EthSL) and a person who does not sign.

The product does two things:

- **Sign to text:** it recognises one supported sign performed in front of the phone camera and shows the matching Amharic text.
- **Text to sign:** it lets a non-signer pick or search a supported Amharic phrase and watch a validated EthSL demonstration video.

A third supporting capability, **research data capture**, lets the team record consented, labelled sign samples to build and test the recogniser. It is part of the project but not part of the end-user experience.

**Product goals**

- G1. Give a small, validated EthSL vocabulary (about 30 entries) a working two-way communication aid.
- G2. Run entirely on a low-end Android phone with no internet connection.
- G3. Measure honestly how well it works, especially on signers it has never seen.
- G4. Protect participants and users: consent, privacy and clear limits on appropriate use.

**Success is not** full sign-language translation. It is a working proof of concept plus a transparent engineering evaluation.

### 1.3 Definitions

- **EthSL:** Ethiopian Sign Language.
- **Sign / entry:** one isolated sign or short fixed expression in the supported vocabulary.
- **Sign sample:** one bounded recording of a single sign with a clear start and end.
- **Signer:** a person who performs signs. A **proficient signer** is a fluent EthSL user or instructor who can validate meaning.
- **Non-signer:** a person who does not know sign language.
- **Held-out signer:** a signer whose samples were never used for training or tuning.
- **Reference device:** the Samsung Galaxy J4+ running Android 9, the primary test phone.
- **Prototype:** the build delivered for the thesis, not a commercial product.

### 1.4 Requirement conventions

- **shall** means mandatory, **should** means strongly recommended, **may** means optional.
- **Priority:** Must, Should or Could (MoSCoW). All Must requirements are required for the thesis MVP.
- **Verification:** T = test, D = demonstration, I = inspection of an artefact, A = analysis of measurements.
- IDs use a group prefix, for example REC-02. TBD-n marks an open decision listed in section 9.

### 1.5 Corrections applied to the proposal

The team agreed to resolve these inconsistencies before writing this SRS:

1. **Offline operation.** The whole app, including text-to-sign demonstration videos, works with no internet. This replaces the proposal statement that videos are fetched from a cloud CDN.
2. **Platform.** Android only. No iOS.
3. **“Real-time” wording.** The proposal's numeric targets (500 ms and 3 FPS) are kept as measurable requirements. The term “real-time” is not used until it is defined (TBD-3).

### 1.6 References

- BSc Thesis Project Proposal, Ergaa, October 25, 2026.
- ISO/IEC/IEEE 29148 (requirements engineering), used as the structural guide.
- Participant Consent and Withdrawal Forms, Ergaa (English and Amharic).

## 2. Overall description

### 2.1 Product perspective

Ergaa is a standalone mobile app. It needs no account, server or network. It is a new product and does not replace or integrate with any existing system. Prior EthSL recognition research exists, but Ergaa is not claimed to be the first. Its contribution is a bounded, validated, two-way and fully offline prototype with transparent evaluation.

### 2.2 Stakeholders and user classes

- **Signer (primary user):** an EthSL user who performs a supported sign to convey a short message. Needs the message understood and mistakes handled clearly.
- **Non-signer (primary user):** for example a service provider at a counter. Reads Amharic text, and finds a sign to show back. May be unfamiliar with smartphones.
- **Participants:** consenting adults who are recorded to build the dataset.
- **Proficient signer / validator:** confirms meanings, Amharic glosses and demonstration videos.
- **Researchers:** the two team members who build, test and evaluate.
- **Advisor and approving body:** review scope, ethics and results.

### 2.3 Product functions (summary)

1. Manage and present a validated vocabulary of about 30 entries.
2. Recognise a performed sign from the phone camera and display Amharic text.
3. Decline uncertain results and guide the user to retry.
4. Let a non-signer browse or search supported phrases and play the validated demonstration.
5. Optionally play approved prerecorded Amharic audio.
6. Show clear limits of use and a privacy notice.
7. Support consented data capture and a reproducible dataset for research.

### 2.4 Operating environment

- Android phones, Android 9 or later, with a working camera.
- Reference device: Samsung Galaxy J4+ (Android 9), a low-end phone with no assumed GPU acceleration.
- Controlled indoor lighting, one signer in frame, camera at a consistent distance.

### 2.5 Constraints

- C1. Team of two students and about seven months (November 2026 to May 2027).
- C2. Preliminary budget of ETB 10,580.
- C3. Vocabulary limited to about 30 entries, isolated signs only.
- C4. Data collection only from consenting adults, only after the required approval.
- C5. The only physical test phone is the reference device.

### 2.6 Assumptions and dependencies

- A1. At least one proficient EthSL signer or instructor is available to validate the vocabulary and videos.
- A2. Four to six adult signers can be recruited. This is a planning target, not a guarantee.
- A3. Demonstration videos can be recorded or obtained with permission.
- A4. Approved Amharic audio, if used, can be recorded with permission.
- A5. The department gives guidance on required ethics approval before recording begins.

If A1 to A3 fail, the scope must be renegotiated with the advisor.

### 2.7 Out of scope

- Continuous signing, full sentences, or general sign-language translation.
- Signs that depend heavily on facial grammar or body posture.
- iOS, tablets as a target, wearables.
- Speech recognition and generated (text-to-speech) Amharic voice.
- 3D avatars or any generated sign animation.
- Use for diagnosis, informed consent, emergency care or legal decisions.
- Communication between users in different places. This is a possible future extension and has no requirements here.

## 3. Usage scenarios

- **UC-01 Sign to text.** A signer opens the app, chooses the recognise screen, performs a supported sign, and the non-signer reads the Amharic text.
- **UC-02 Retry.** The sign is not recognised with enough confidence, so the app asks for a repeat instead of guessing.
- **UC-03 Text to sign.** A non-signer searches for an Amharic phrase and plays the demonstration for the signer.
- **UC-04 Unsupported phrase.** The non-signer searches for something outside the vocabulary and is told clearly that it is not in this version.
- **UC-05 First use.** A new user sees the limits-of-use notice and the supported vocabulary before first use.
- **UC-06 Data capture.** A researcher records a consenting signer performing prompted signs, with each sample labelled and linked to a pseudonymous ID.

## 4. Functional requirements

### 4.1 Vocabulary and dictionary (VOC)

- **VOC-01 (Must)** The product shall support a fixed vocabulary of about 30 entries. Any reduction from 30 shall be disclosed and justified in the final report. *Verify: I.*
- **VOC-02 (Must)** Every entry shall have its meaning, Amharic text and demonstration confirmed by at least one proficient signer before it is included. *Verify: I (validation record per entry).*
- **VOC-03 (Must)** Each entry shall have a unique ID, Amharic text, a recognition label, a demonstration video, an optional audio recording, and a description of whether it is static or moving and one-handed or two-handed. *Verify: I.*
- **VOC-04 (Must)** The vocabulary shall contain only low-risk, routine messages. No entry shall imply diagnosis, consent or an emergency instruction. *Verify: I.*
- **VOC-05 (Should)** Candidate signs that were excluded, with the reason, shall be recorded. *Verify: I.*

### 4.2 Sign recognition (REC)

- **REC-01 (Must)** The app shall capture a sign sample from the phone camera after the user grants permission, and shall remain usable for text-to-sign if permission is denied. *Verify: T.*
- **REC-02 (Must)** The app shall recognise a supported isolated sign and identify the corresponding vocabulary entry. *Verify: T.*
- **REC-03 (Must)** Recognition shall cover both one-handed and two-handed signs in the vocabulary. *Verify: T.*
- **REC-04 (Must)** When the app is not confident enough in a result, it shall not present a label as if it were correct. *Verify: T.*
- **REC-05 (Must)** When no hand is visible, the app shall say so and guide the user to adjust. *Verify: T.*
- **REC-06 (Must)** All recognition shall be carried out on the device with no network. *Verify: T, I.*
- **REC-07 (Should)** The user shall have a clear way to mark one sign sample, so that one performed sign produces one result. *Verify: D.*
- **REC-08 (Should)** A displayed result shall stay stable until the user starts a new capture or dismisses it. *Verify: D.*
- **REC-09 (Could)** The app may give live feedback that hands are being detected, to help the signer frame correctly. *Verify: D.*

### 4.3 Result presentation and error handling (RES)

- **RES-01 (Must)** The app shall show the recognised entry as large, readable Amharic text. *Verify: D.*
- **RES-02 (Must)** For a low-confidence or no-hand case, the app shall show an Amharic “please repeat the sign” message and an obvious retry action. *Verify: T.*
- **RES-03 (Should)** The retry action shall be reachable in one tap from every error state. *Verify: T.*

### 4.4 Phrase lookup and demonstration (LKP)

- **LKP-01 (Must)** The app shall list every supported Amharic entry so that the user can select one. *Verify: T.*
- **LKP-02 (Must)** The user shall be able to search by typing Amharic text and receive matching entries. *Verify: T.*
- **LKP-03 (Should)** Search shall tolerate common Amharic spelling variants of the same sound. *Verify: T with a prepared list of variant spellings.*
- **LKP-04 (Must)** Selecting an entry shall play its validated demonstration video. *Verify: T.*
- **LKP-05 (Should)** The user shall be able to replay a demonstration and pause it. *Verify: D.*
- **LKP-06 (Could)** The user may play a demonstration at slower speed. *Verify: D.*
- **LKP-07 (Must)** For unsupported input the app shall show an explicit “not in this version” message and shall never show an invented or approximate sign. *Verify: T.*
- **LKP-08 (Must)** Lookup and playback shall work with no internet connection. *Verify: T.*

### 4.5 Audio (AUD)

- **AUD-01 (Could)** Where an approved prerecorded Amharic recording exists for an entry, the app may play it for that entry. *Verify: D.*
- **AUD-02 (Must)** No function shall depend on audio. The audio control shall not appear for an entry with no approved recording. *Verify: T.*
- **AUD-03 (Must)** The app shall not generate synthesised speech. *Verify: I.*

### 4.6 Application shell and information (APP)

- **APP-01 (Must)** The home screen shall offer two clear entry points: sign to text and text to sign. *Verify: D.*
- **APP-02 (Must)** The app shall state that it is a prototype for limited messages, that its vocabulary is limited, and that medical, legal and emergency information needs a qualified human interpreter. The notice shall appear at first launch and remain reachable afterwards. *Verify: I, D.*
- **APP-03 (Must)** All interface text shall be in Amharic. *Verify: I.*
- **APP-04 (Could)** An English interface option may be provided for evaluators. *Verify: D.*
- **APP-05 (Must)** The app shall show the full supported vocabulary and the meaning of each entry. *Verify: D.*
- **APP-06 (Must)** The app shall include a privacy notice explaining what camera data is used and that it is never sent off the device. *Verify: I.*
- **APP-07 (Should)** The app shall show its version and build identifier so test results can be tied to a build. *Verify: D.*

### 4.7 Research data capture and dataset (DAT)

- **DAT-01 (Must)** A researcher shall be able to record labelled sign samples: the sign is prompted, a start and end are marked, and several takes are recorded per sign. *Verify: D.*
- **DAT-02 (Must)** Every sample shall be linked to a pseudonymous signer ID, sign ID, take number, session, device and recording conditions. No direct identifier shall appear in the dataset. *Verify: I.*
- **DAT-03 (Must)** Consent status shall be kept separately from the dataset and linked only through the signer ID. Removing one signer's data on withdrawal shall be possible without affecting others. *Verify: T, I.*
- **DAT-04 (Must)** Failed or missing hand detections shall be flagged and kept in the record. The handling policy shall be documented, and missing data shall never be silently treated as valid. *Verify: I.*
- **DAT-05 (Must)** Held-out signers shall be excluded from training and tuning. The split shall be recorded. *Verify: I.*
- **DAT-06 (Should)** A dataset inventory shall list signers, samples per sign, recording conditions and any missing classes. *Verify: I.*
- **DAT-07 (Must)** The dataset shall be versioned, and the same inputs and settings shall rebuild the same prepared dataset. *Verify: T.*

## 5. Non-functional requirements

### 5.1 Performance (PERF)

Measured on the reference device under documented conditions. “Interactive” is used here instead of “real-time” until TBD-3 is settled.

- **PERF-01 (Must)** From the end of a sign sample to the displayed result, response time shall be at most 500 ms (median). The 95th percentile shall also be reported. *Verify: A.*
- **PERF-02 (Must)** While the camera is live for recognition, the app shall process at least 3 frames per second. *Verify: A.*
- **PERF-03 (Should)** Search results shall appear within 1 second of input. *Verify: T.*
- **PERF-04 (Should)** A demonstration video shall start within 1 second of selection. *Verify: T.*
- **PERF-05 (Must)** CPU and memory use shall be measured and reported. A 15-minute continuous session shall complete without a crash or unbounded memory growth. *Verify: A, T.*

### 5.2 Recognition quality (ACC)

Measured on held-out signers only.

- **ACC-01 (Must)** Results shall include accuracy, per-class precision and recall, macro-F1 and a confusion matrix. *Verify: A.*
- **ACC-02 (Must)** Provisional targets: macro-F1 of at least 0.80 and no class with recall below 0.60 (TBD-1). The thresholds shall be frozen in writing before the final test run. If they are not met, the result shall be reported and analysed, not hidden. *Verify: A.*
- **ACC-03 (Must)** Evaluation shall report both how often the app declines to answer and how often accepted answers are wrong. *Verify: A.*
- **ACC-04 (Should)** If there are too few signers for a clean held-out test, leave-one-signer-out results shall be reported and the limitation stated. *Verify: A.*

### 5.3 Usability and language (USE)

- **USE-01 (Must)** In a formative evaluation, first-time users shall complete the recognise task and the lookup task with a target completion rate of at least 80% (TBD-4). *Verify: T.*
- **USE-02 (Must)** Interface text and every vocabulary entry shall render correctly in Ethiopic script on the reference device, with no missing characters. *Verify: T.*
- **USE-03 (Should)** Controls shall be large and legible for quick use at a counter. *Verify: D.*
- **USE-04 (Must)** The app shall work in portrait orientation. *Verify: T.*
- **USE-05 (Should)** No error shall leave the user without a clear next step. *Verify: T.*

### 5.4 Availability and offline operation (AVL)

- **AVL-01 (Must)** Every end-user function shall work with no internet connection from first launch after installation. *Verify: T with network disabled.*
- **AVL-02 (Must)** No function shall depend on any remote service. Internet access shall not be needed for installation content, testing or evaluation. *Verify: T, I.*

### 5.5 Privacy and security (PRV)

- **PRV-01 (Must)** Live camera data and anything derived from it shall never be transmitted off the device. *Verify: T, I.*
- **PRV-02 (Must)** In normal use the app shall not keep camera images or video after processing. Only the explicit researcher capture mode shall record. *Verify: T, I.*
- **PRV-03 (Must)** The camera permission request shall come with a plain explanation. *Verify: D.*
- **PRV-04 (Must)** Participant data shall be handled as promised in the signed consent: pseudonymous IDs, restricted storage and deletion on withdrawal. *Verify: I.*
- **PRV-05 (Should)** The app shall require no account, login or personal information. *Verify: I.*
- **PRV-06 (Must)** The data capture capability shall be separate from the end-user experience so users cannot record by accident. *Verify: I, T.*

### 5.6 Compatibility (COM)

- **COM-01 (Must)** The app shall install and run on Android 9 and later. *Verify: T on the reference device.*
- **COM-02 (Must)** It shall meet the PERF requirements on the reference device without relying on special hardware acceleration. *Verify: A.*
- **COM-03 (Should)** It shall run on both older 32-bit-only and newer 64-bit-capable phones (TBD-6). *Verify: I, T.*
- **COM-04 (Should)** It shall be installable from a single installation file. *Verify: D.*
- **COM-05 (Could)** It may work with either front or rear camera. *Verify: T.*

### 5.7 Reliability (REL)

- **REL-01 (Must)** The app shall recover without crashing from camera interruption, permission revocation and moving to the background. *Verify: T.*
- **REL-02 (Must)** A missing or damaged media file shall produce a clear message, not a crash. *Verify: T.*

### 5.8 Safety and ethics (SAF, ETH)

- **SAF-01 (Must)** No screen or message shall present output as professional interpretation, diagnosis, consent or emergency guidance. *Verify: I.*
- **ETH-01 (Must)** No participant shall be recorded before the required approval and a signed consent. Participants shall be adults. *Verify: I.*
- **ETH-02 (Must)** Demonstration videos shall be used only with permission and validated by a proficient signer. *Verify: I.*
- **ETH-03 (Should)** The final report shall state participant numbers, samples per sign, conditions and limitations plainly. *Verify: I.*

### 5.9 Reproducibility of evaluation (REP)

- **REP-01 (Must)** Reported results shall be reproducible from the stored model, dataset version and scripts. *Verify: T.*
- **REP-02 (Must)** Every measurement shall record the device model, Android version, build identifier and test conditions. *Verify: I.*
- **REP-03 (Should)** A known-good baseline build shall always be preserved, so later experiments cannot put the minimum deliverable at risk. *Verify: I.*

## 6. Data requirements

**Dictionary entry**

- Entry ID, Amharic text, recognition label, sign type (static or moving, one-handed or two-handed), demonstration video, optional approved audio, validation record (who, when).

**Sign sample**

- Sample ID, signer ID (pseudonymous), sign ID, take, session, date, device, lighting and camera setup, detection-quality flags, the recording or derived data, and the dataset version.

**Participant record (restricted, held apart from the dataset)**

- Signer ID, name, consent date, consent choices including optional permissions, withdrawal status and date.

**Evaluation record**

- Model and dataset version, split definition, per-class results, device and build information, measurement conditions.

## 7. Evaluation and acceptance

### 7.1 Verification plan

- **Recognition:** held-out signers, with ACC-01 to ACC-04.
- **Performance:** timed trials and profiling on the reference device, with PERF-01 to PERF-05.
- **Functional:** a checklist covering every Must requirement, including error paths and network-off runs.
- **Usability:** a small formative study with consenting participants, with USE-01.
- **Inspection:** vocabulary validation records, consent records, privacy notice and data inventory.

### 7.2 MVP acceptance

The thesis MVP is accepted when:

1. All Must requirements are verified, or any exception is recorded and justified.
2. Sign to text and text to sign both work end to end on the reference device with the network off.
3. Recognition quality has been measured on held-out signers and reported honestly.
4. Ethics approval, signed consents and the validation records exist.

### 7.3 Scope-cut order if time runs short

Cut in this order: Could requirements, then optional audio, then vocabulary size. Do not cut held-out evaluation, offline operation or the limits-of-use notice.

## 8. Traceability

### 8.1 Objectives to requirements

- O1 Validated vocabulary: VOC-01 to VOC-05, ETH-02.
- O2 Consent-based dataset: DAT-01 to DAT-07, ETH-01, PRV-04.
- O3 Classifier with held-out evaluation: REC-02 to REC-05, ACC-01 to ACC-04.
- O4 Integrated Android prototype: REC, RES, LKP, AUD, APP, AVL, COM.
- O5 Evaluation: PERF, ACC, USE, REP, section 7.

### 8.2 Proposal requirements to this SRS

- FR-01 → REC-01. FR-02 → REC-02, RES-01. FR-03 → REC-04, RES-02.
- FR-04 → LKP-01, LKP-02. FR-05 → LKP-04. FR-06 → AUD-01.
- NFR-01 → PERF, AVL, REL. NFR-02 → PRV-01. NFR-03 → APP-02. NFR-04 → PERF-05, REP-02.

## 9. Open issues (TBD register)

- **TBD-1** Recognition thresholds (provisional macro-F1 0.80, minimum class recall 0.60). Freeze in writing before the final test run, ideally right after the baseline model exists.
- **TBD-2** The final list of about 30 entries, pending validation by a proficient signer.
- **TBD-3** Definition of “real-time” or “interactive”, and whether 500 ms and 3 FPS stay as the acceptance values. Decide after the first measurements on the reference device, or record as future work.
- **TBD-4** Usability success threshold and the number of participants for the formative study.
- **TBD-5** The approving body and reference number for recording participants, to ask the advisor.
- **TBD-6** Reference device CPU architecture and RAM, to confirm and then fix COM-01 and COM-03.
- **TBD-7** Whether approved Amharic audio can be obtained (affects AUD-01).
- **TBD-8** Permission and sources for demonstration videos.
- **TBD-9** Whether the landmark dataset may be shared with future students (depends on participant consent).

## 10. Revision history

- **0.1 (December 10, 2026):** first draft from the proposal and agreed corrections, for advisor review.
