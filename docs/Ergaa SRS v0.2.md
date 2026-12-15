# Software Requirements Specification: Ergaa

**Ergaa: Edge-Optimized Mobile Computer Vision for Ethiopian Sign Language**

Addis Ababa University · CTBE · School of Electrical and Computer Engineering (Computer Engineering stream)

**Document ID:** ERGAA-SRS-001 · **Version:** 0.2 (draft for advisor review) · **Date:** December 15, 2026

**Authors:** Lemi Negeso (UGR/1087/15), Solomon Hizkiel (UGR/2559/15) · **Advisor:** Dr. Bisrat Derebssa Dufera

**Baseline:** BSc Thesis Project Proposal, submitted October 25, 2026, plus the agreed corrections in section 1.5 and the review decisions in Appendix A.

This document says **what** Ergaa must do and how well. It deliberately says nothing about **how** to build it. Technology, architecture and algorithm choices belong in the design document.

## 1. Introduction

### 1.1 Purpose

This SRS defines the requirements for the Ergaa prototype so that the team, the advisor and the evaluators share one testable description of the product. Every requirement has an ID, a priority and a way to verify it.

### 1.2 Product scope

Ergaa is an Android application that supports short, limited-vocabulary communication between a person who uses Ethiopian Sign Language (EthSL) and a person who does not sign, when both are in the same place, for example at a service counter.

The product does two things:

- **Sign to text:** it recognises one supported sign performed in front of the phone camera and shows the matching Amharic text.
- **Text to sign:** it lets a non-signer pick or search a supported Amharic phrase and watch a validated EthSL demonstration video.

A third supporting capability, **research data capture**, lets the team record consented, labelled sign samples to build and test the recogniser. It is part of the project but not part of the end-user experience.

**Product goals**

- G1. Give a small, validated EthSL vocabulary (target 30 entries) a working two-way communication aid.
- G2. Run entirely on a low-end Android phone with no internet connection.
- G3. Measure honestly how well it works, especially on signers it has never seen.
- G4. Protect participants and users: consent, privacy and clear limits on appropriate use.

**Project objectives** (from the proposal; used for traceability in section 8)

- O1. Define and validate the vocabulary with a proficient signer.
- O2. Build a consent-based EthSL sign dataset.
- O3. Develop a sign classifier and evaluate it on signers it has never seen.
- O4. Integrate recognition and lookup into an offline Android prototype.
- O5. Evaluate performance, recognition quality and usability, and report them reproducibly.

**Success is not** full sign-language translation. It is a working proof of concept plus a transparent engineering evaluation.

### 1.3 Definitions

- **EthSL:** Ethiopian Sign Language.
- **Sign / entry:** one isolated sign or short fixed expression in the supported vocabulary.
- **Capture window:** the fixed period of length T, started by one tap and preceded by a visible countdown, during which one sign is recorded (TBD-10).
- **Sign sample:** one recording of a single sign made within one capture window.
- **Negative sample:** a sample containing an unsupported sign, a partial sign or an ordinary non-sign movement. It is used to test rejection.
- **Signer:** a person who performs signs. A **proficient signer** is a fluent EthSL user or instructor who can validate meaning.
- **Non-signer:** a person who does not know sign language.
- **Final-test signer:** the one signer whose samples are locked away and used only in the single frozen final evaluation run.
- **Development signers:** all other signers. They are used for training, tuning and leave-one-signer-out (LOSO) development evaluation.
- **Held-out signer:** any signer whose samples were not used to train or tune the model being evaluated.
- **Analysed frame rate:** the number of camera frames per second that the recognition pipeline actually processes during a capture window.
- **Coverage:** the share of in-vocabulary samples for which the app gives an answer rather than declining.
- **Accepted-answer accuracy:** the share of the answers given that are correct.
- **False-acceptance rate:** the share of negative samples for which the app shows a vocabulary entry.
- **Signer-facing message:** any message addressed to the signer during capture (countdown, framing guide, no-hand, retry, unsupported).
- **Reference device:** the Samsung Galaxy J4+ running Android 9, the primary test phone and the acceptance device.
- **Prototype:** the build delivered for the thesis, not a commercial product.

### 1.4 Requirement conventions

- **shall** means mandatory, **should** means strongly recommended, **may** means optional.
- **Priority:** Must, Should or Could (MoSCoW). All Must requirements are required for the thesis MVP.
- **Verification:** T = test, D = demonstration, I = inspection of an artefact, A = analysis of measurements.
- IDs use a group prefix, for example REC-02. TBD-n marks an open decision listed in section 9. R-n marks a risk in section 10. **[proposed]** marks a numeric value proposed during review that the team must confirm before v1.0.

### 1.5 Corrections applied to the proposal

The team agreed to resolve these inconsistencies before writing this SRS:

1. **Offline operation.** The whole app, including text-to-sign demonstration videos, works with no internet. This replaces the proposal statement that videos are fetched from a cloud CDN.
2. **Platform.** Android only. No iOS.
3. **“Real-time” wording.** The proposal's numeric targets (500 ms and 3 FPS) are kept as measurable requirements. The term “real-time” is not used until it is defined (TBD-3).
4. **Meaning of 3 FPS.** 3 FPS is the minimum *analysed frame rate during a capture window* on the reference device (PERF-02), not a camera preview rate. Training data is prepared at the same rate.

### 1.6 References

- BSc Thesis Project Proposal, Ergaa, October 25, 2026.
- ISO/IEC/IEEE 29148 (requirements engineering), used as the structural guide.
- Participant Consent and Withdrawal Forms, Ergaa (English and Amharic), to be revised per action item AI-1.
- Usability Study Consent Form, Ergaa (to be written per action item AI-2).

## 2. Overall description

### 2.1 Product perspective

Ergaa is a standalone mobile app. It needs no account, server or network. It is a new product and does not replace or integrate with any existing system. Prior EthSL recognition research exists, but Ergaa is not claimed to be the first. Its contribution is a bounded, validated, two-way and fully offline prototype with transparent evaluation.

### 2.2 Stakeholders and user classes

- **Signer (primary user):** an EthSL user who performs a supported sign to convey a short message. Needs the message understood and mistakes handled clearly. May have limited Amharic literacy, so signer-facing messages must not depend on reading (USE-06).
- **Non-signer (primary user):** for example a service provider at a counter. Reads Amharic text, and finds a sign to show back. May be unfamiliar with smartphones.
- **Participants:** consenting adults who are recorded to build the dataset, or who take part in the usability study.
- **Proficient signer / validator:** confirms meanings, Amharic glosses and demonstration videos.
- **Researchers:** the two team members who build, test and evaluate.
- **Advisor and approving body:** review scope, ethics and results.

### 2.3 Product functions (summary)

1. Manage and present a validated vocabulary of up to 30 entries.
2. Capture one sign in a fixed window, recognise it on the phone and display Amharic text.
3. Decline uncertain or unsupported input and guide the signer to retry.
4. Let a non-signer browse or search supported phrases and play the validated demonstration.
5. Optionally play approved prerecorded Amharic audio.
6. Show clear limits of use and a privacy notice.
7. Support consented data capture and a reproducible dataset for research.

### 2.4 Operating environment

- Android phones, Android 9 or later, with a working front camera.
- Reference device: Samsung Galaxy J4+ (Android 9), a low-end phone with no assumed GPU acceleration.
- **Physical setup (sign to text):** the phone stands on a simple stand on the counter, facing the signer, using the **front camera**. The signer sees the screen during capture, and the non-signer reads the result from the same screen.
- Indoor lighting of at least 300 lux at the signer **[proposed]**, one signer in frame, camera at a fixed, documented distance (set during the feasibility spike, R1). The same setup is used for data capture and for use.

### 2.5 Constraints

- C1. Team of two students and about seven months (November 2026 to May 2027).
- C2. Preliminary budget of ETB 10,580.
- C3. Vocabulary limited to at most 30 entries, isolated signs only.
- C4. Data collection only from consenting adults, only after the required approval.
- C5. The only physical test phone is the reference device.
- C6. The reference device's processor (Snapdragon 425 class) limits analysis to a few frames per second (R1). The vocabulary and evaluation are designed around this.

### 2.6 Assumptions and dependencies

- A1. At least one proficient EthSL signer or instructor is available to validate the vocabulary and videos.
- A2. At least **four** adult signers can be recruited, each able to attend **two** recording sessions on different days. Four to six is the planning target.
- A3. Demonstration videos can be recorded or obtained with permission.
- A4. Approved Amharic audio, if used, can be recorded with permission.
- A5. The department gives guidance on required ethics approval before recording begins.
- A6. At least five signer–non-signer pairs can be recruited for the usability study, with signers who did not contribute training data.

If A1, A2 or A3 fails, the scope and evaluation design must be renegotiated with the advisor.

### 2.7 Out of scope

- Continuous signing, full sentences, or general sign-language translation.
- Signs that depend heavily on facial grammar or body posture (enforced by VOC-06).
- Automatic detection of where a sign starts and ends. Capture uses a fixed window. Automatic segmentation is future work.
- iOS, tablets as a target, wearables.
- Speech recognition and generated (text-to-speech) Amharic voice.
- 3D avatars or any generated sign animation.
- Use for diagnosis, informed consent, emergency care or legal decisions.
- Communication between users in different places. This is a possible future extension and has no requirements here.

## 3. Usage scenarios

- **UC-01 Sign to text.** The phone stands facing the signer. The signer or the non-signer taps capture, a countdown runs, the signer performs a supported sign within the window, and the non-signer reads the Amharic text.
- **UC-02 Retry.** The sign is not recognised with enough confidence, or no hand is seen, so the app asks the signer, without relying on text, to sign again instead of guessing.
- **UC-03 Text to sign.** A non-signer searches for an Amharic phrase and plays the demonstration for the signer.
- **UC-04 Unsupported phrase.** The non-signer searches for something outside the vocabulary and is told clearly that it is not in this version.
- **UC-05 Unsupported sign.** The signer performs a sign that is not in the vocabulary, or an ordinary movement. The app declines rather than showing a wrong entry.
- **UC-06 First use.** A new user sees the limits-of-use notice and the supported vocabulary before first use.
- **UC-07 Data capture.** A researcher records a consenting signer performing prompted signs and negative samples, with each sample labelled and linked to a pseudonymous ID.

## 4. Functional requirements

### 4.1 Vocabulary and dictionary (VOC)

- **VOC-01 (Must)** The product shall support a fixed vocabulary with a target of 30 entries and a minimum of 20 **[proposed]**. Any reduction below 30 shall be disclosed and justified in the final report. *Verify: I.*
- **VOC-02 (Must)** Every entry shall have its meaning, Amharic text and demonstration confirmed by at least one proficient signer before it is included. *Verify: I (validation record per entry).*
- **VOC-03 (Must)** Each entry shall have a unique ID, Amharic text, a recognition label, a demonstration video, an optional audio recording, and a description of whether it is static or moving and one-handed or two-handed. *Verify: I.*
- **VOC-04 (Must)** The vocabulary shall contain only low-risk, routine messages. No entry shall imply diagnosis, consent or an emergency instruction. *Verify: I.*
- **VOC-05 (Should)** Candidate signs that were excluded, with the reason, shall be recorded. *Verify: I.*
- **VOC-06 (Must)** After candidates are ranked by usefulness at a service counter, a candidate shall be excluded if it (a) depends on facial grammar or body posture for its meaning, (b) differs from another candidate only in speed or a small or fast movement, or (c) takes longer than the capture window T to perform once. *Verify: I (selection record).*

### 4.2 Sign recognition (REC)

- **REC-01 (Must)** The app shall capture a sign sample from the front camera after the user grants permission, and shall remain usable for text-to-sign if permission is denied. *Verify: T.*
- **REC-02 (Must)** The app shall recognise a supported isolated sign and identify the corresponding vocabulary entry. *Verify: T.*
- **REC-03 (Must)** Recognition shall cover both one-handed and two-handed signs in the vocabulary. *Verify: T.*
- **REC-04 (Must)** When the app is not confident enough in a result, it shall not present a label as if it were correct. *Verify: T.*
- **REC-05 (Must)** When no hand is visible, the app shall say so and guide the user to adjust. *Verify: T.*
- **REC-06 (Must)** All recognition shall be carried out on the device with no network. *Verify: T, I.*
- **REC-07 (Must)** One tap shall start a visible countdown followed by a capture window of fixed length T (TBD-10). One capture window shall produce exactly one result or one decline. *Verify: T.*
- **REC-08 (Should)** A displayed result shall stay stable until the user starts a new capture or dismisses it. *Verify: D.*
- **REC-09 (Could)** The app may give live feedback that hands are being detected, to help the signer frame correctly. *Verify: D.*
- **REC-10 (Must)** When the input is a sign outside the vocabulary or not a sign at all, the app shall decline rather than show a vocabulary entry. *Verify: T with negative samples, A via ACC-05.*
- **REC-11 (Should)** Recognition should work for left-hand-dominant signers. If it does not, the limitation shall be stated in the report. *Verify: A (results by dominant hand).*

### 4.3 Result presentation and error handling (RES)

- **RES-01 (Must)** The app shall show the recognised entry as Amharic text at least 32 sp **[proposed]**, readable by the non-signer from about 1 m. *Verify: D, T in the usability study.*
- **RES-02 (Must)** For a low-confidence, unsupported or no-hand case, the app shall show a “please sign again” message that meets USE-06, and an obvious retry action. *Verify: T.*
- **RES-03 (Should)** The retry action shall be reachable in one tap from every error state. *Verify: T.*
- **RES-04 (Could)** The “please sign again” message may include a short EthSL clip recorded by the validator. *Verify: D.*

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
- **APP-03 (Must)** All interface text shall be in Amharic. Signer-facing messages shall additionally meet USE-06. *Verify: I.*
- **APP-04 (Could)** An English interface option may be provided for evaluators. *Verify: D.*
- **APP-05 (Must)** The app shall show the full supported vocabulary and the meaning of each entry. *Verify: D.*
- **APP-06 (Must)** The app shall include a privacy notice explaining what camera data is used and that it is never sent off the device. *Verify: I.*
- **APP-07 (Should)** The app shall show its version and build identifier so test results can be tied to a build. *Verify: D.*
- **APP-08 (Must)** The app shall have a hidden evaluation mode, not reachable by end users, that feeds stored sign samples through the same recognition pipeline used for the camera. *Verify: T (used by ACC-06).*

### 4.7 Research data capture and dataset (DAT)

- **DAT-01 (Must)** A researcher shall be able to record labelled sign samples: the sign is prompted, and each take uses the same countdown and capture window as REC-07, with the phone in the same physical setup as section 2.4. *Verify: D.*
- **DAT-02 (Must)** Every sample shall be linked to a pseudonymous signer ID, sign ID (or “negative”), take number, session, device, dominant hand and recording conditions. No direct identifier shall appear in the dataset. *Verify: I.*
- **DAT-03 (Must)** Consent status shall be kept separately from the dataset and linked only through the signer ID. Removing one signer's data on withdrawal shall be possible without affecting others. *Verify: T, I.*
- **DAT-04 (Must)** Samples where the signer's hands were not detected, or were detected only partly, shall be flagged and kept in the record. The handling policy shall be documented, and missing data shall never be silently treated as valid. *Verify: I.*
- **DAT-05 (Must)** One signer, preferably the last recorded, shall be designated the final-test signer before model development starts. Their samples shall not be used for training, tuning, threshold selection or any intermediate evaluation. The split shall be recorded. *Verify: I.*
- **DAT-06 (Should)** A dataset inventory shall list signers, samples per sign, recording conditions and any missing classes. *Verify: I.*
- **DAT-07 (Must)** The dataset shall be versioned, and the same inputs and settings shall rebuild the same prepared dataset. *Verify: T.*
- **DAT-08 (Must)** Each signer shall contribute at least 10 valid takes per sign, spread over two sessions on different days, plus about 20 negative samples. *Verify: I (inventory).*
- **DAT-09 (Must)** Training samples shall be prepared at the same analysed frame rate that the app achieves on the reference device. *Verify: I.*
- **DAT-10 (Must)** Data shall be kept in two tiers:
  - **Tier 1 (raw video):** used only to re-extract derived data, encrypted at rest, accessible only to the researchers (and the advisor if needed), moved off the phone only by cable and never through a cloud service, and deleted by the retention date (TBD-11) or on withdrawal.
  - **Tier 2 (derived data):** pseudonymous and versioned. Sharing beyond the team follows TBD-9 and the consent given.

  *Verify: I.*

## 5. Non-functional requirements

### 5.1 Performance (PERF)

Measured on the reference device under documented conditions. “Interactive” is used here instead of “real-time” until TBD-3 is settled.

- **PERF-01 (Must)** From the end of the capture window to the displayed result or decline, response time shall be at most 500 ms (median). The 95th percentile shall also be reported. *Verify: A.*
- **PERF-02 (Must)** During a capture window, the analysed frame rate shall be at least 3 frames per second. *Verify: A.*
- **PERF-02b (Should)** The analysed frame rate actually achieved shall be measured and reported. If the feasibility spike (R1) shows the device can sustain more, a higher stretch target shall be recorded under TBD-3. *Verify: A.*
- **PERF-03 (Should)** Search results shall appear within 1 second of input. *Verify: T.*
- **PERF-04 (Should)** A demonstration video shall start within 1 second of selection. *Verify: T.*
- **PERF-05 (Must)** CPU and memory use shall be measured and reported. A 15-minute continuous session of repeated captures shall complete without a crash. Memory use at the end shall be no more than 20% above its value after the first minute **[proposed]**, and PERF-01 and PERF-02 shall still be met at the end, so heat-related slowdown is visible. *Verify: A, T.*
- **PERF-06 (Should)** The installed app, including all videos, should take no more than 200 MB of storage **[proposed]**. *Verify: I.*

### 5.2 Recognition quality (ACC)

The **headline** results come from the final-test signer in one frozen run. **Supporting** results come from LOSO across development signers. All thresholds, and the decline threshold itself, are chosen using development signers only and frozen in writing before the final run (TBD-1).

- **ACC-01 (Must)** Results shall include accuracy, per-class precision and recall, macro-F1 and a confusion matrix. They shall also be broken down by sign type (static or moving, one-handed or two-handed). *Verify: A.*
- **ACC-02 (Must)** **Model quality** (closed-set, with no declining): provisional targets of macro-F1 of at least 0.80 and no class with recall below 0.60 (TBD-1). If they are not met, the result shall be reported and analysed, not hidden. *Verify: A.*
- **ACC-03 (Must)** **System behaviour** at the deployed decline threshold: coverage, accepted-answer accuracy, and the accuracy–coverage curve shall be reported. Provisional target: accepted-answer accuracy of at least 0.90 with coverage of at least 0.70 (TBD-1). *Verify: A.*
- **ACC-04 (Must)** LOSO results across development signers shall be reported as mean and spread, and the variation between signers shall be discussed. *Verify: A.*
- **ACC-05 (Must)** The false-acceptance rate on negative samples from held-out signers shall be reported. No pass threshold is set in v0.2 (TBD-1). *Verify: A.*
- **ACC-06 (Must)** The final-test samples shall also be run on the reference device through the evaluation mode (APP-08). On-device accuracy shall be reported next to offline accuracy, and a difference of more than 5 percentage points shall be explained. *Verify: A.*

### 5.3 Usability and language (USE)

- **USE-01 (Must)** A formative usability study shall be conducted and reported with at least five signer–non-signer pairs. Signers who contributed training data are excluded, and the final-test signer may take part only after the final run. The tasks are UC-01 (three given signs), UC-03, UC-04 and the USE-06 check. Target: at least 80% task completion. Missing the target leads to documented fixes, not MVP failure. *Verify: T.*
- **USE-02 (Must)** Interface text and every vocabulary entry shall render correctly in Ethiopic script on the reference device, with no missing characters. *Verify: T.*
- **USE-03 (Should)** Touch targets shall be at least 48 dp **[proposed]**, so the app is quick to use at a counter. *Verify: I.*
- **USE-04 (Must)** The app shall work in portrait orientation. *Verify: T.*
- **USE-05 (Should)** No error shall leave the user without a clear next step. *Verify: T.*
- **USE-06 (Must)** Every signer-facing message shall be understandable without reading text, using icons, a visual framing outline and a large countdown, with short Amharic text alongside. *Verify: T in the usability study with text hidden.*
- **USE-07 (Must)** In the usability study, signers shall correctly state the meaning of at least 90% of the demonstration videos shown. *Verify: T.*

### 5.4 Availability and offline operation (AVL)

- **AVL-01 (Must)** Every end-user function shall work with no internet connection from first launch after installation. *Verify: T with network disabled.*
- **AVL-02 (Must)** No function shall depend on any remote service. Internet access shall not be needed for installation content, testing or evaluation. *Verify: T, I.*

### 5.5 Privacy and security (PRV)

- **PRV-01 (Must)** Live camera data and anything derived from it shall never be transmitted off the device. *Verify: T, I.*
- **PRV-02 (Must)** In normal use the app shall not keep camera images or video after processing. Only the explicit researcher capture mode shall record. *Verify: T, I.*
- **PRV-03 (Must)** The camera permission request shall come with a plain explanation. *Verify: D.*
- **PRV-04 (Must)** Participant data shall be handled as promised in the signed consent and as set out in DAT-10: pseudonymous IDs, two-tier storage, restricted access and deletion on withdrawal or at the retention date. *Verify: I.*
- **PRV-05 (Should)** The app shall require no account, login or personal information. *Verify: I.*
- **PRV-06 (Must)** The data capture capability and the evaluation mode shall be separate from the end-user experience, so users cannot record or enter them by accident. *Verify: I, T.*

### 5.6 Compatibility (COM)

- **COM-01 (Must)** The app shall install and run on Android 9 and later. *Verify: T on the reference device.*
- **COM-02 (Must)** It shall meet the PERF requirements on the reference device without relying on special hardware acceleration. *Verify: A.*
- **COM-03 (Should)** It shall run on both older 32-bit-only and newer 64-bit-capable phones (TBD-6). *Verify: I, T.*
- **COM-04 (Should)** It shall be installable from a single installation file. *Verify: D.*
- **COM-05 (Must)** Sign capture shall use the front camera, matching the setup in section 2.4. *Verify: T.*

### 5.7 Reliability (REL)

- **REL-01 (Must)** The app shall recover without crashing from camera interruption, permission revocation and moving to the background. *Verify: T.*
- **REL-02 (Must)** A missing or damaged media file shall produce a clear message, not a crash. *Verify: T.*

### 5.8 Safety and ethics (SAF, ETH)

- **SAF-01 (Must)** No screen or message shall present output as professional interpretation, diagnosis, consent or emergency guidance. *Verify: I.*
- **ETH-01 (Must)** No participant shall be recorded or take part in the usability study before the required approval and a signed consent for that activity. Participants shall be adults. The recording consent shall state that face-visible video is recorded, who can access it, how it is stored, its deletion date, and that negative samples are recorded (AI-1). *Verify: I.*
- **ETH-02 (Must)** Demonstration videos shall be used only with permission and validated by a proficient signer. *Verify: I.*
- **ETH-03 (Should)** The final report shall state participant numbers, samples per sign, conditions and limitations plainly. *Verify: I.*
- **ETH-04 (Must)** The usability study shall record observer notes only, with no audio or video. *Verify: I.*

### 5.9 Reproducibility of evaluation (REP)

- **REP-01 (Must)** Reported results shall be reproducible from the stored model, dataset version and scripts. On-device results shall be reproducible from the stored build through ACC-06. *Verify: T.*
- **REP-02 (Must)** Every measurement shall record the device model, Android version, build identifier and test conditions. *Verify: I.*
- **REP-03 (Should)** A known-good baseline build shall always be preserved, so later experiments cannot put the minimum deliverable at risk. *Verify: I.*

## 6. Data requirements

**Dictionary entry**

- Entry ID, Amharic text, recognition label, sign type (static or moving, one-handed or two-handed), demonstration video, optional approved audio, validation record (who, when), selection record against VOC-06.

**Sign sample**

- Sample ID, signer ID (pseudonymous), sign ID or “negative”, take, session, date, device, dominant hand, lighting and camera setup, detection-quality flags, the data tier (raw or derived), the recording or derived data, and the dataset version.

**Participant record (restricted, held apart from the dataset)**

- Signer ID, name, consent date, consent choices including optional permissions, role (dataset, usability or both), final-test or development designation, withdrawal status and date.

**Evaluation record**

- Model and dataset version, split definition (final-test signer, LOSO folds), decline threshold and the date it was frozen, per-class results, device and build information, measurement conditions, offline or on-device.

## 7. Evaluation and acceptance

### 7.1 Verification plan

- **Feasibility spike (by end of December 2026):** a minimal release-build app measuring hand tracking on the reference device. It sets camera distance, input resolution and the achievable frame rate, and closes or updates R1, TBD-3 and TBD-6.
- **Recognition:** LOSO on development signers during development, then one frozen final run on the final-test signer, covering ACC-01 to ACC-06.
- **Performance:** timed trials and profiling on the reference device, with PERF-01 to PERF-06.
- **Functional:** a checklist covering every Must requirement, including error paths, negative samples and network-off runs. Each Must requirement maps to at least one test case ID in the test plan.
- **Usability:** the formative study defined in USE-01, USE-06 and USE-07.
- **Inspection:** vocabulary validation and selection records, consent records, privacy notice, data inventory and data-tier handling.

### 7.2 MVP acceptance

The thesis MVP is accepted when:

1. All Must requirements are verified, or any exception is recorded and justified.
2. Sign to text and text to sign both work end to end on the reference device with the network off.
3. Recognition quality has been measured on the final-test signer, with LOSO support and on-device parity, and reported honestly.
4. Ethics approval, signed consents (recording and usability) and the validation records exist.

### 7.3 Scope-cut order if time runs short

Cut in this order: Could requirements, then optional audio, then vocabulary size (not below the VOC-01 minimum). Do not cut held-out evaluation, negative-sample evaluation, offline operation, the limits-of-use notice or USE-06.

## 8. Traceability

### 8.1 Objectives to requirements

- O1 Validated vocabulary: VOC-01 to VOC-06, ETH-02, USE-07.
- O2 Consent-based dataset: DAT-01 to DAT-10, ETH-01, PRV-04.
- O3 Classifier with held-out evaluation: REC-02 to REC-05, REC-10, REC-11, ACC-01 to ACC-06.
- O4 Integrated Android prototype: REC, RES, LKP, AUD, APP, AVL, COM, REL, PRV-01 to PRV-03, PRV-05, PRV-06.
- O5 Evaluation: PERF, ACC, USE, REP, section 7.
- G4 (protection and appropriate use), across all objectives: APP-02, APP-06, SAF-01, ETH-01 to ETH-04, VOC-04, PRV.

### 8.2 Proposal requirements to this SRS

- FR-01 → REC-01, REC-07. FR-02 → REC-02, RES-01. FR-03 → REC-04, REC-10, RES-02.
- FR-04 → LKP-01, LKP-02. FR-05 → LKP-04. FR-06 → AUD-01.
- NFR-01 → PERF, AVL, REL. NFR-02 → PRV-01. NFR-03 → APP-02. NFR-04 → PERF-05, REP-02.

### 8.3 Requirements to tests

The test plan (a separate document) shall give each requirement one or more test case IDs, and the final report shall include the requirement-to-result matrix.

## 9. Open issues (TBD register)

- **TBD-1** Thresholds, to be frozen in writing using development signers only, before the final run. Model level: macro-F1 0.80, minimum class recall 0.60. System level: accepted-answer accuracy 0.90 at coverage 0.70. Whether to add a false-acceptance threshold. The decline threshold itself.
- **TBD-2** The final vocabulary list, pending validation by a proficient signer and selection under VOC-06.
- **TBD-3** Definition of “interactive”. Whether 500 ms stays as the PERF-01 acceptance value, and any PERF-02b stretch target above 3 FPS. Decide after the feasibility spike.
- **TBD-4** *(Resolved in v0.2: see USE-01 and USE-07.)*
- **TBD-5** The approving body and reference number for recording and usability participants, to ask the advisor.
- **TBD-6** Reference device CPU architecture and RAM, to confirm and then fix COM-01 and COM-03.
- **TBD-7** Whether approved Amharic audio can be obtained (affects AUD-01).
- **TBD-8** Permission and sources for demonstration videos.
- **TBD-9** Whether the Tier 2 derived dataset may be shared with future students (depends on participant consent).
- **TBD-10** Capture window length T: the duration of the longest selected sign plus a margin, measured during vocabulary validation.
- **TBD-11** Tier 1 raw video retention date. Proposed: 31 July 2027, after the defence.

## 10. Risks and action items

### 10.1 Risks

- **R1 (High) Device performance.** Hand tracking on a Galaxy J6+ (the same Snapdragon 425 processor class as the reference device) measured only 1–3 FPS in an early, unoptimised test. PERF-02 (3 FPS) and PERF-01 (500 ms) are therefore not yet shown to be feasible. *Mitigation:* a feasibility spike by end of December 2026 using a release build and reduced input resolution, plus a vocabulary chosen to suit low frame rates (VOC-06). If 3 FPS cannot be reached, raise it with the advisor immediately rather than at the end.
- **R2 (Medium) Signer recruitment.** Fewer than four signers, or signers unable to attend two sessions, weakens the evaluation (A2). *Mitigation:* start recruitment as soon as ethics approval is in progress, and record the final-test signer last.
- **R3 (Medium) Validator availability.** Without a proficient signer, VOC-02, ETH-02 and USE-07 cannot be met (A1). *Mitigation:* confirm the validator's time commitment in writing early.
- **R4 (Medium) Mismatch between offline and on-device results.** *Mitigation:* ACC-06 and APP-08.

### 10.2 Action items

- **AI-1 (blocks ETH-01 and recording)** Revise the English and Amharic participant consent forms to cover face-visible raw video, who can access it, storage, the retention and deletion date (TBD-11), and negative samples. Do this before submitting for ethics approval (TBD-5).
- **AI-2 (blocks USE-01)** Write a short usability-study consent form (notes only, no recording).
- **AI-3** Record exactly what was run in the J6+ hand-tracking test (app, build type, resolution, model variant) in the project log, as the R1 baseline.

## 11. Revision history

- **0.1 (December 10, 2026):** first draft from the proposal and agreed corrections, for advisor review.
- **0.2 (December 15, 2026):** review revision. Set the physical setup, fixed-window capture, the meaning of 3 FPS, vocabulary selection criteria, rejection of unsupported input and negative samples, two-level metrics, dataset size and split design, two-tier data storage, signer-facing messages that don't rely on reading, the usability study design, and the on-device parity check. Added definitions, objectives O1–O5, risks and action items. Values marked **[proposed]** need team confirmation.

## Appendix A. Review decisions (v0.1 → v0.2)

| ID | Decision | Affected requirements |
|---|---|---|
| D1 | Phone on a stand facing the signer, front camera; the same setup for data capture and use | §2.4, COM-05, DAT-01 |
| D2 | One tap → countdown → fixed capture window T; PERF-01 timed from the end of the window | REC-07, PERF-01, TBD-10 |
| D3 | “3 FPS” means analysed frames during the window; training data prepared at the same rate | PERF-02, PERF-02b, DAT-09, §1.5 |
| D4 | The J4+ stays the only acceptance device; 3 FPS kept as agreed with the advisor; feasibility risk recorded | COM-02, R1, §7.1 |
| D5 | Vocabulary selection criteria suited to low frame rates; results reported by sign type | VOC-06, ACC-01 |
| D6 | Negative samples collected; unsupported input declined; false-acceptance rate measured | REC-10, ACC-05, DAT-08, UC-05 |
| D7 | Two-level metrics (model and system); decline threshold chosen on development signers only | ACC-02, ACC-03, TBD-1 |
| D8 | ≥ 10 takes × 2 sessions per signer; ≥ 4 signers; final-test signer locked away + LOSO | DAT-05, DAT-08, ACC-04, A2 |
| D9 | Two-tier storage (encrypted raw video with a deletion date, derived dataset); consent forms revised | DAT-10, PRV-04, ETH-01, AI-1, TBD-11 |
| D10 | Signer-facing messages understandable without reading; optional EthSL retry clip | USE-06, RES-02, RES-04, APP-03 |
| D11 | Usability study: ≥ 5 pairs, no training signers, 80% completion target, ≥ 90% video comprehension, notes only | USE-01, USE-07, ETH-04, AI-2 |
| D12 | On-device parity check through a hidden evaluation mode | ACC-06, APP-08, REP-01 |
