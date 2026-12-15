# Ergaa: Project Plan and Task Allocation

**Document ID:** ERGAA-PLAN-001 · **Version:** 0.1 (draft for team review) · **Date:** December 15, 2026

**Team:** Lemi Negeso (**L**), Solomon Hizkiel (**S**) · **Advisor:** Dr. Bisrat Derebssa Dufera

**Inputs:** BSc Thesis Proposal (October 25, 2026), Ergaa SRS v0.2 (ERGAA-SRS-001). Requirement IDs below (REC-, DAT-, ACC-, TBD- …) refer to the SRS.

This plan covers what must be done from now until the defence, in what order, and who does it. It is a working document: update the status column every week and bump the version when dates or owners change.

---

## 1. Decisions this plan is built on

| # | Decision | Effect on the plan |
|---|---|---|
| P1 | **Native Android app in Kotlin** (Jetpack Compose UI, CameraX, MediaPipe Tasks Hand Landmarker, LiteRT classifier). The proposal's React Native + Rust/C++ core (proposal §3.5.1) is dropped. | One language on the phone. The change and its rationale are recorded in the SDS and listed as a deviation from the proposal. |
| P2 | Recording study and usability study go to ethics review as **separate submissions**. | The recording consent is on the critical path now; the usability consent can follow in February. |
| P3 | SDS follows **IEEE 1016-2009**, tailored to the viewpoints that matter for this app. | One design document; traceable to SRS IDs. |
| P4 | Model training and analysis may use **Google Colab or Kaggle**, but **only on Tier 2 derived data** (see §5). | Landmark extraction from raw video runs on a team laptop, never in the cloud. |

## 2. Roles

Each task has one **owner** (does it, answers for it) and one **reviewer** (checks it before it is marked done). Nobody reviews their own work.

| Member | Primary area | Also responsible for |
|---|---|---|
| **Lemi (L)** | Everything that must run on the Android phone: capture tool, recognition pipeline, model integration, evaluation mode, performance measurement. Plus pipeline design, model training and evaluation (Colab/Kaggle), ethics and consent documents | SDS and SRS lead; thesis chapters on design, model and evaluation |
| **Solomon (S)** | **EthSL data gathering lead:** signer and validator contacts, recruitment, scheduling and running recording sessions, demonstration videos. **Data manager:** Tier 1 archive, extraction script, inventory, dataset versions. **Development without a phone:** app screens that run in the Android emulator (dictionary, search, video player, messages), test checklist | SDS sections on data and UI; thesis chapters on data collection and the app's user-facing side |
| **Both** | Advisor meetings, vocabulary validation, recording sessions (one operates the phone, one prompts and logs), usability study, testing on the reference device, final report and defence | — |

**Why this split:** Solomon's phone is an iPhone and the app is Android-only, so work that needs a real Android device (camera, MediaPipe on the phone, speed and memory measurements) stays with whoever holds the reference device (Lemi). Solomon already has contacts in the EthSL community, so he leads the data side, and the parts of the app that don't need the camera can be built and tested in the Android emulator on a laptop.

### 2.1 Equipment

| Item | Holder | Notes |
|---|---|---|
| Samsung Galaxy J4+ (reference and capture device) | Lemi | Comes to every recording session. Connected by USB with `adb` for builds, logs and copying raw video off the phone. |
| Laptop: HP EliteBook, Core i5 6th gen, 8 GB RAM, Ubuntu | Lemi | Android development **on the J4+ over adb, not the emulator**: Android Studio + Gradle + emulator together don't fit well in 8 GB. |
| Laptop: Core i3 11th gen, 8 GB RAM | Solomon | Emulator works but is tight next to Android Studio; see §6 for the light setup. Holds the encrypted Tier 1 archive. |
| iPhone | Solomon | Not used for the app (Android only) or for recording (all data comes from the J4+, SRS D1). Fine for contacting participants. |

Both laptops are modest, which makes Colab/Kaggle more useful for training (§5) and is why heavy builds should run with conservative memory settings (§6).

## 3. Milestones

| ID | Target date | Milestone | Done when |
|---|---|---|---|
| **M0** | Dec 31, 2026 | Feasibility and submission | J4+ spike measured (R1 closed or escalated), recording ethics package submitted, pipeline design v1 agreed |
| **M1** | Jan 16, 2027 | Design approved, capture ready | SDS v1 reviewed by advisor, capture tool works on the J4+, vocabulary validated, capture window T fixed |
| **M2** | Feb 13, 2027 | Labelled dataset | Two sessions per signer recorded, landmarks extracted, inventory complete, final-test signer locked away |
| **M3** | Feb 27, 2027 | Baseline model | LOSO results, decline threshold frozen in writing, model exported with preprocessing built in |
| **M4** | Mar 27, 2027 | Integrated MVP | Sign-to-text works end to end on the J4+ offline; on-device parity check run |
| **M5** | Apr 24, 2027 | Feature complete and tested | Reverse lookup with validated videos, functional and performance tests, usability study done |
| **M6** | May 2027 | Thesis and defence | Final report submitted, demo rehearsed, defence held |

These match the proposal's schedule (Nov–Dec design, Jan data, Feb model, Mar MVP, Apr lookup and tests, May defence), shifted only where the data collection depends on ethics approval.

**The date that can move the whole plan is ethics approval.** Recording cannot start without it. If approval has not arrived by **January 23**, raise it with the advisor and compress M2–M3 (see §8).

## 4. Task list

Status values: `todo`, `doing`, `blocked`, `review`, `done`.

### Phase 0: Now to M0 (Dec 15 – Dec 31)

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T01 | Ask the advisor for the ethics approving body, submission format and expected review time | L | S | — | Dec 17 | Answer recorded in TBD-5 | TBD-5, ETH-01 | todo |
| T02 | Check the J4+ CPU architecture and RAM (`adb shell getprop ro.product.cpu.abilist`, Settings → About) | L | S | — | Dec 17 | Values recorded in TBD-6 | TBD-6, COM-01, COM-03 | todo |
| T03 | Record what was run in the earlier J6+ hand-tracking test (app, build type, resolution, model) | L | S | — | Dec 18 | Note in project log | AI-3, R1 | todo |
| T04 | Revise the recording consent form, Amharic and English: face-visible raw video, access, encrypted storage, retention date, negative samples, withdrawal, and **use of pseudonymous landmark data on cloud notebooks (Colab/Kaggle)** | L | S | T01 | Dec 22 | Consent forms v2 | AI-1, ETH-01, DAT-10, PRV-04, TBD-9, TBD-11 | todo |
| T05 | Assemble and submit the recording ethics package (protocol summary, consent forms, data-handling plan) | L | S | T04 | Dec 24 | Submission confirmation | ETH-01, TBD-5 | todo |
| T06 | **Feasibility spike:** build Google's official Hand Landmarker Android sample as a release build, run on the J4+ in VIDEO mode at 2–3 input resolutions, log analysed FPS, latency per frame, memory, and temperature over 15 minutes | L | S | T02 | Dec 29 | Spike report (1–2 pages) | R1, PERF-02, PERF-05, TBD-3, TBD-6 | todo |
| T07 | Vocabulary shortlist: ~40 candidates scored against the VOC-06 criteria (static/moving, one-/two-handed, low-frame-rate suitable) | S | L | — | Dec 26 | Shortlist table | VOC-06, TBD-2 | todo |
| T08 | Identify and contact the proficient-signer validator; confirm time commitment in writing | S | L | — | Dec 24 | Written confirmation | R3, VOC-02 | todo |
| T09 | Start signer recruitment (target 5–6 adults so that ≥ 4 complete both sessions); keep a contact list apart from all project files | S | L | T05 submitted | Dec 31 | Recruitment list (restricted) | R2, A2, DAT-08 | todo |
| T10 | **Pipeline design v1:** capture setup, window T procedure, frame sampling to the analysed rate, landmark normalisation, sequence length, missing-hand policy, file formats for Tier 1 and Tier 2, folder layout, dataset versioning | L | S | T06 (frame rate) | Dec 31 | `docs/Ergaa Pipeline Design v0.1.md` | DAT-01–DAT-10, REC-07, PERF-02 | todo |
| T11 | Set up repositories: `ergaa` (Android app) and `ergaa-ml` (or a `ml/` folder) with README, branch rules, issue labels | L | S | — | Dec 31 | Repos ready | REP-01 | todo |

### Phase 1: M0 to M1 (Jan 1 – Jan 16)

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T12 | **SDS v1 (IEEE 1016):** context, composition (modules), logical, information (dictionary, sample, evaluation records), interface (feature spec between ML and app), interaction (capture → result sequence), state (screens), algorithm (normalisation, classifier, decline rule), resource (CPU, memory, size budgets), design rationale incl. the stack change | L | S | T06, T10 | Jan 9 | `docs/Ergaa SDS v0.1.md` | all; COM, PERF | todo |
| T13 | **Capture tool** (researcher mode, hidden from end users): prompt → countdown → fixed window T, saves raw video + metadata (signer ID, sign ID, take, session, device, hand, conditions) to app-private encrypted storage | L | S | T10 | Jan 14 | Working build on the J4+ | DAT-01, DAT-02, DAT-10, PRV-02, PRV-06 | todo |
| T14 | Vocabulary validation session with the validator: confirm meaning and Amharic text, record each sign's duration to set T, mark sign types | S | L | T07, T08 | Jan 10 | Validated list, T value | VOC-02, TBD-2, TBD-10 | todo |
| T15 | Local extraction script (runs on a team laptop): raw video → frames at the analysed rate → MediaPipe landmarks → normalised arrays + quality flags → Tier 2 files; same `hand_landmarker.task` model file and settings as the app | S | L | T10 | Jan 14 | `extract.py` + tests | DAT-04, DAT-07, DAT-09 | todo |
| T16 | **Feature parity check:** a few "golden" clips processed by the Python extractor and by the Android pipeline must give the same features within tolerance | L | S | T13, T15 | Jan 16 | Parity test passing | ACC-06, APP-08, REP-01 | todo |
| T17 | Dry run: both team members record a short practice set with the capture tool and run it through extraction (not part of the dataset) | Both | — | T13, T15 | Jan 16 | Dry-run notes, fixes | DAT-01 | todo |
| T18 | Designate the final-test signer (preferably the last recorded) and write the split down before any model work | S | L | T09 | Jan 16 | Split record | DAT-05 | todo |
| T19 | Confirm the project-plan dates with the advisor at the M1 review | Both | — | T12 | Jan 16 | Meeting notes | — | todo |

### Phase 2: M1 to M2 (Jan 17 – Feb 13), needs ethics approval

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T20 | Recording session 1 for each signer: consent signed, ≥ 5 takes per sign + ~10 negatives | S | L | Ethics approval, T13, T14 | Jan 30 | Raw takes, session logs | DAT-08, ETH-01 | todo |
| T21 | Recording session 2 on a different day: ≥ 5 more takes per sign + ~10 negatives; final-test signer recorded last | S | L | T20 | Feb 10 | Raw takes, session logs | DAT-05, DAT-08 | todo |
| T22 | After each session: copy raw video off the phone **by cable** to the encrypted drive, run extraction, update the inventory, delete the copy from the phone | S | L | T15, each session | rolling | Tier 1 archive, Tier 2 files, inventory | DAT-04, DAT-06, DAT-10 | todo |
| T23 | Collect or record the sign demonstration videos with permission; validator reviews each | S | L | T14 | Feb 13 | Video set + permission records | LKP, VOC-02, TBD-8 | todo |
| T24 | Find out whether approved Amharic audio can be obtained; record if yes | S | L | T14 | Feb 13 | Decision + files | AUD-01, TBD-7 | todo |
| T25 | Write the usability-study consent form and submit the usability ethics package | L | S | T01 | Feb 13 | Submission confirmation | AI-2, USE-01, ETH-04 | todo |
| T26 | App skeleton in parallel, built and tested in the emulator: navigation, dictionary loader, phrase search, video player, limits-of-use notice, signer-facing messages that don't rely on reading | S | L | T12 | Feb 13 | Screens working with dummy data | APP, LKP, RES, USE-06 | todo |

### Phase 3: M2 to M3 (Feb 14 – Feb 27)

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T27 | Freeze dataset version v1 (inventory, hashes, split file) and upload **Tier 2 only** to a private Kaggle dataset or Drive folder | S | L | T22 | Feb 14 | Dataset v1 | DAT-07, REP-01 | todo |
| T28 | Baseline training on Colab/Kaggle: MLP first, small sequence model (e.g. 1D-CNN or GRU) if moving signs need it; LOSO over development signers; log every run (data version, seed, hyperparameters) | L | S | T27 | Feb 24 | Training notebook + results table | ACC-01, ACC-02, ACC-04 | todo |
| T29 | Choose and freeze the decline threshold on development signers only; write it down with the date | L | S | T28 | Feb 26 | Threshold record | ACC-03, ACC-05, TBD-1 | todo |
| T30 | Export the model to LiteRT with normalisation and time-resampling **inside the model**; check size and accuracy after export (quantise only if needed) | L | S | T28 | Feb 27 | `.tflite` + export report | REP-01, PERF-06 | todo |

### Phase 4: M3 to M4 (Feb 28 – Mar 27)

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T31 | Integrate the model into the app: capture window → landmarks → model → result or decline | L | S | T30, T26 | Mar 13 | Sign-to-text working on the J4+ | REC, RES | todo |
| T32 | Hidden evaluation mode: feeds stored samples through the same pipeline as the camera | L | S | T31 | Mar 20 | Evaluation mode | APP-08 | todo |
| T33 | Final run: offline on the final-test signer once, then on-device through evaluation mode; compare | L | S | T29, T32 | Mar 27 | Final results + parity table | ACC-01–ACC-06 | todo |
| T34 | Performance measurement: response time, analysed FPS, CPU, memory, 15-minute session, network off | L | S | T31 | Mar 27 | Performance report | PERF-01–PERF-05, AVL | todo |

### Phase 5: M4 to M5 (Mar 28 – Apr 24)

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T35 | Reverse lookup complete with validated videos (+ audio if available) | S | L | T23, T24, T26 | Apr 3 | Feature complete build | LKP, AUD | todo |
| T36 | Functional test checklist covering every Must requirement; fix defects | Both | — | T35 | Apr 10 | Test report | §7.1, §8.3 | todo |
| T37 | Usability study: ≥ 5 signer–non-signer pairs, notes only | S | L | T25 approval, T35 | Apr 24 | Study notes + summary | USE-01, USE-06, USE-07 | todo |
| T38 | Requirements traceability check: every Must requirement has a passing test or a written exception | S | L | T36 | Apr 24 | Updated SRS §8 | §7.2 | todo |

### Phase 6: M5 to M6 (Apr 25 – May)

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T39 | Thesis chapters: design, implementation, model, evaluation, performance | L | S | T33, T34, T36 | May 8 | Draft chapters | — | todo |
| T40 | Thesis chapters: data collection, dataset, user-facing app, usability study | S | L | T22, T37 | May 8 | Draft chapters | — | todo |
| T41 | Introduction, literature review, conclusion, limitations; merge and edit | Both | — | T39, T40 | May 15 | Full draft to advisor | — | todo |
| T42 | Slides, demo script, backup demo video, defence rehearsal | Both | — | T41 | Defence date | Defence package | — | todo |
| T43 | After the defence: delete Tier 1 raw video by the retention date and record the deletion | S | L | Defence | Jul 31, 2027 | Deletion record | DAT-10, TBD-11 | todo |

## 5. Using Google Colab and Kaggle

**Where they help:** training and LOSO runs (many folds, many settings), hyperparameter search for the sequence model, plots and confusion matrices, and reproducible notebooks you can show in the thesis. Kaggle notebooks keep a saved version of every run, which supports REP-01.

**Where they are not needed:** the baseline MLP on landmark features is small enough to train on a laptop CPU in seconds, and landmark extraction only processes frames at the analysed rate (about 3 per second of video), so a few thousand clips extract on either laptop in reasonable time. With 8 GB laptops, though, the default should be: extract locally, train and evaluate on Colab/Kaggle.

**Rules (from DAT-10, PRV-04 and the consent form):**

1. **Raw video (Tier 1) never goes to Colab, Kaggle, Google Drive or any cloud service.** It contains faces. Extraction (T15) runs on a team laptop.
2. Only **Tier 2 derived data** (pseudonymous landmark arrays + labels + signer IDs like `S03`) is uploaded, and only after the consent form says so (T04).
3. Kaggle datasets and notebooks stay **private**; never publish them. Sharing beyond the team follows TBD-9.
4. No names, contact details or consent records in any uploaded file. The participant record stays offline.
5. Training code lives in the repository; notebooks only call it. Pin library versions and set seeds, and record the dataset version in every result.
6. The final-test signer's files are kept out of every upload until the final run (T33), so they cannot leak into training by accident.

**Shared Google Drive folder.** A shared Drive folder (created by either member, shared only with the other and, if needed, the advisor) is the team's working space. Colab can mount it directly, which makes it the simplest place for Tier 2 data.

| Allowed in the shared Drive | Never in the shared Drive (or any cloud) |
|---|---|
| Tier 2 dataset versions (`ergaa-drive/dataset/v1/…`) and split files, except the final-test signer's files until T33 | Raw video (Tier 1) |
| Training outputs: models, logs, result tables, figures | Signed consent forms or photos/scans of them |
| Blank consent and ethics templates, meeting notes, drafts | The participant record (names, contacts, signer-ID key) |
| Sign demonstration videos, **only** if their permission covers cloud storage (TBD-8) | Any file that pairs a name with a signer ID |

The repositories stay the source of truth for code and documents; Drive holds data and run outputs that are too large or not suited for Git.

## 6. Development setup

- **Building without a phone (Solomon):** the camera parts won't behave realistically in the emulator, which is why camera work stays with Lemi; everything else (screens, dictionary, search, video playback) can be built and tested there. Builds run with `./gradlew` from the terminal.
- **Divide by module.** Each task's branch touches its own module (for example `:feature-lookup` for T26, `:core-recognition` for T31), so the two of us rarely edit the same files at the same time.
- **No participant data in any online tool or service** other than the Tier 2 uses allowed in §5: no raw video, frames, names or consent details.

**Light setup for 8 GB laptops (both members):**

- One emulator image only: x86_64, API 34, **without** Google Play, 2 GB RAM, quick boot on. Hardware acceleration must be on (Windows: Windows Hypervisor Platform; Ubuntu: KVM).
- Don't run Android Studio, the emulator and a second editor all at once. Solomon: editor + emulator + `./gradlew installDebug`, opening Android Studio only for layout previews or debugging.
- Lemi: no emulator; build and run on the J4+ with `./gradlew installDebug` and `adb logcat`.
- In the app's `gradle.properties`: `org.gradle.jvmargs=-Xmx2g`, `org.gradle.parallel=false`, `kotlin.daemon.jvmargs=-Xmx1g`. Close the browser during full builds.
- If Solomon needs a real device for UI checks before the integration phase, any spare Android phone with Android 7.0+ will do; borrowing the J4+ at sessions also works.

## 7. How we work

- **Weekly sync** (Saturday 10:00, 30 min): each person updates their task statuses, names anything blocked, and picks next week's tasks. Keep a one-line summary in `docs/log.md`.
- **Advisor check-ins** at each milestone (M0–M5), with the relevant document sent two days before.
- **Done means reviewed:** a task is `done` only after its reviewer has checked the output.
- **Git:** one branch per task (`T12-sds`, `T13-capture-tool`), pull request reviewed by the other member, then merge.
- **Every measurement** records device, Android version, build ID and conditions (REP-02).
- **Calendar:** plan around Ethiopian Christmas (Genna, Jan 7) and Epiphany (Timket, Jan 19) when booking recording sessions, and around any exam weeks.

## 8. Critical path and fallback

**Critical path:** T01 → T04 → T05 → *ethics approval* → T20 → T21 → T22 → T27 → T28 → T30 → T31 → T33 → thesis.
The capture tool (T13) and the extraction script (T15) must be ready **before** approval arrives, so recording can start the same week.

| If … | then … |
|---|---|
| The J4+ cannot reach 3 analysed FPS (T06) | Tell the advisor immediately; try lower input resolution and VIDEO mode tracking; consider fewer, more static signs (VOC-06). Do not wait until March. |
| Ethics approval is not in by Jan 23 | Shorten the gap between sessions 1 and 2, overlap T28 with session 2 using session-1 data for pipeline debugging only, and keep the final-test signer last. |
| Fewer than 4 signers complete both sessions | Report LOSO on the signers you have and state the limitation (A2); do not mix signers across train and test. |
| Time runs short in April | Cut in the SRS §7.3 order: Could requirements, then audio, then vocabulary size (not below VOC-01). Never cut held-out evaluation, negative samples, offline operation or the limits-of-use notice. |

## 9. Open questions for the team

None at the moment. Resolved on December 15, 2026:

- Lemi holds the J4+; both laptops have 8 GB RAM (§2.1).
- **Tier 1 archive:** a VeraCrypt container on Solomon's laptop, backed up to one encrypted external drive kept by Lemi (about 5 GB of raw video expected).
- **Participant record:** kept by **Lemi**, offline and encrypted. Keeping it with the person who does *not* hold the raw video means neither single device links names to recordings.
- **Weekly sync:** Saturday 10:00 (30 min), plus a short written status update in `docs/log.md` by Wednesday evening so blockers don't wait a week.
- **Shared Google Drive folder:** yes, for Tier 2 data and documents only (§5).

## Revision history

- **0.1 (December 15, 2026):** first plan after SRS v0.2 and the stack decision (P1). Roles set so that Solomon (iPhone, existing EthSL contacts) leads data gathering and builds the camera-free parts of the app, and Lemi owns everything that runs on the Android reference device. Added equipment (§2.1), shared Drive rules (§5) and a light build setup for 8 GB laptops (§6).
