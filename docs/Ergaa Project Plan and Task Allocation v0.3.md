# Ergaa: Project Plan and Task Allocation

**Document ID:** ERGAA-PLAN-001 · **Version:** 0.2 (draft for team review) · **Date:** December 16, 2026

**Team:** Lemi Negeso (**L**), Solomon Hizkiel (**S**) · **Advisor:** Dr. Bisrat Derebssa Dufera

**Inputs:** BSc Thesis Proposal (October 25, 2026), Ergaa SRS v0.2 (ERGAA-SRS-001), advisor guidance of December 2026. Requirement IDs below (REC-, DAT-, ACC-, TBD- …) refer to the SRS.

This plan covers what must be done from now until the defence, in what order, and who does it. It is a working document: update the status column every week and bump the version when dates or owners change.

---

## 1. Decisions this plan is built on

| # | Decision | Effect on the plan |
|---|---|---|
| P1 | **Native Android app in Kotlin** (Jetpack Compose UI, CameraX, MediaPipe Tasks Hand Landmarker, LiteRT classifier). The proposal's React Native + Rust/C++ core (proposal §3.5.1) is dropped. | One language on the phone. The change and its rationale are recorded in the SDS and listed as a deviation from the proposal. |
| P2 | Recording study and usability study go to ethics review as **separate submissions**. | The recording submission goes in December; the usability submission follows in February. |
| P3 | SDS follows **IEEE 1016-2009**, tailored to the viewpoints that matter for this app. | One design document; traceable to SRS IDs. |
| P4 | Model training and analysis may use **Google Colab or Kaggle**; for participant data, **only Tier 2 derived data** (§5). | Landmark extraction from participant video runs on a team laptop, never in the cloud. |
| P5 | **Advisor guidance: build the full pipeline first on a free public dataset, then adapt it to EthSL once the pipeline works.** Public dataset: a ~30-sign subset of **PopSign ASL v1.0** (smartphone front-camera recordings, CC BY 4.0), pending the advisor's confirmation. | The pipeline must work end to end on the J4+ by **January 4**. EthSL vocabulary validation and recording happen in **January**; the EthSL model is a retrain of the same pipeline. |

## 2. Roles

Each task has one **owner** (does it, answers for it) and one **reviewer** (checks it before it is marked done). Nobody reviews their own work.

| Member | Primary area | Also responsible for |
|---|---|---|
| **Lemi (L)** | Everything that must run on the Android phone: recognition pipeline app, capture tool, evaluation mode, performance measurement. Plus pipeline design, model training and evaluation (Colab/Kaggle), ethics documents | SDS and SRS lead; thesis chapters on design, model and evaluation |
| **Solomon (S)** | **Data lead:** public dataset subset and preparation, landmark extraction script, dataset versions and inventory. **EthSL data gathering lead:** signer and validator contacts, recruitment, scheduling and running recording sessions, demonstration videos, Tier 1 archive. **Development without a phone:** app screens that run in the Android emulator (dictionary, search, video player, messages), test checklist | SDS sections on data and UI; thesis chapters on data collection and the app's user-facing side |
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
| **M1** | Jan 4, 2027 | **Pipeline works on public data** | On the J4+: capture window → hand landmarks → model → result or decline, with a PopSign-trained model; signer-independent results reported; Python and Android features match; analysed FPS measured; recording ethics package submitted |
| **M2** | Jan 31, 2027 | EthSL vocabulary and recordings | Vocabulary validated, capture window T fixed, capture tool working, SDS v1 reviewed, two sessions per signer recorded (needs ethics approval) |
| **M3** | Feb 21, 2027 | EthSL model | Dataset v1 frozen, LOSO results, decline threshold frozen in writing, EthSL model exported |
| **M4** | Mar 20, 2027 | Integrated MVP | Sign-to-text with the EthSL model on the J4+ offline; final-test run and on-device parity done; performance measured |
| **M5** | Apr 24, 2027 | Feature complete and tested | Reverse lookup with validated videos, functional tests, usability study done |
| **M6** | May 2027 | Thesis and defence | Final report submitted, demo rehearsed, defence held |

Compared with the proposal's schedule (Nov–Dec design, Jan data, Feb model, Mar MVP, Apr lookup and tests, May defence), the pipeline is built earlier on public data, so the EthSL phases become "retrain and verify" rather than "build for the first time".

**Two things can move the plan:** the pipeline missing January 4 (it gates everything after it), and ethics approval (it gates EthSL recording). If approval has not arrived by **January 16**, see §8.

## 4. Task list

Status values: `todo`, `doing`, `blocked`, `review`, `done`.

### Phase 1: Pipeline on public data (Dec 16 – Jan 4) → M1

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T01 | Email the advisor: confirm the public dataset, ethics approving body, template, review time, two submissions | L | S | — | Dec 17 | Sent email; answers recorded in TBD-5 | TBD-5, ETH-01 | doing |
| T02 | Check the J4+ CPU architecture and RAM (`adb shell getprop ro.product.cpu.abilist`, `adb shell cat /proc/meminfo`) | L | S | — | Dec 17 | Values recorded in TBD-6 | TBD-6, COM-01, COM-03 | todo |
| T03 | Record what was run in the earlier J6+ hand-tracking test (app, build type, resolution, model) | L | S | — | Dec 18 | Note in project log | AI-3, R1 | todo |
| T04 | Set up repositories (`ergaa` Android app, `ergaa-ml` for extraction and training) with README, branch rules and module layout | L | S | — | Dec 18 | Repos ready | REP-01 | todo |
| T05 | **Public subset:** check the PopSign licence and attribution terms; pick ~30 signs with the VOC-06 criteria (mix of static/moving, one-/two-handed); download only those; assign signers to train/validation/test **by signer** | S | L | — | Dec 19 | Subset list, licence note, split file | VOC-06, DAT-05 | todo |
| T06 | **Pipeline design v1** (short): capture window, frame sampling to the analysed rate, landmark normalisation, sequence length, missing-hand policy, feature specification shared by Python and Kotlin, file formats | L | S | — | Dec 19 | `docs/Ergaa Pipeline Design v0.1.md` | DAT-04, DAT-09, REC-07, PERF-02 | todo |
| T07 | **Feasibility spike:** Google's official Hand Landmarker Android sample as a release build on the J4+, VIDEO mode, 2–3 input resolutions; log analysed FPS, per-frame latency, memory and temperature over 15 minutes | L | S | T02 | Dec 22 | Spike report (1–2 pages) | R1, PERF-02, PERF-05, TBD-3 | todo |
| T08 | **Extraction script:** video → frames at the analysed rate → MediaPipe Hand Landmarker (same `.task` model file and settings as the app) → normalised arrays + quality flags; run on the PopSign subset locally | S | L | T05, T06 | Dec 24 | `extract.py`, tests, extracted subset | DAT-04, DAT-07, DAT-09 | todo |
| T09 | **Baseline training** on Colab/Kaggle: MLP first, then a small sequence model (1D-CNN or GRU) if moving signs need it; evaluate on held-out signers; choose a decline threshold on validation signers; log every run | L | S | T08 | Dec 29 | Training notebook, results table | ACC-01–ACC-04 | todo |
| T10 | Export to LiteRT with normalisation and time-resampling **inside the model**; check accuracy after export | L | S | T09 | Dec 30 | `.tflite` + export note | REP-01 | todo |
| T11 | **Pipeline app on the J4+:** CameraX → capture window → Hand Landmarker (VIDEO mode) → model → result or decline; hidden evaluation mode that feeds stored clips through the same pipeline | L | S | T07, T10 | Jan 3 | Working build | REC, RES, APP-08 | todo |
| T12 | **Parity check:** a few golden clips through the Python extractor + model and through the Android pipeline give the same features and predictions within tolerance | L | S | T08, T11 | Jan 4 | Parity test passing | ACC-06, REP-01 | todo |
| T13 | App screens in the emulator: navigation, dictionary loader, phrase search, video player, limits-of-use notice, signer-facing messages that don't rely on reading | S | L | T04 | Jan 4 | Screens working with dummy data | APP, LKP, RES, USE-06 | todo |
| T14 | Assemble and submit the recording ethics package (protocol summary, consent forms v2, data-handling plan) | L | S | T01 | Dec 24 | Submission confirmation | ETH-01, TBD-5 | todo |
| T15 | Contact the proficient-signer validator; confirm time commitment for early January in writing | S | L | — | Dec 24 | Written confirmation | R3, VOC-02 | todo |
| T16 | Start signer recruitment (target 5–6 adults so that ≥ 4 complete both sessions); keep contacts apart from all project files | S | L | T14 submitted | Dec 31 | Recruitment list (restricted) | R2, A2, DAT-08 | todo |
| T17 | EthSL vocabulary shortlist: ~40 candidates scored against VOC-06 | S | L | — | Dec 31 | Shortlist table | VOC-06, TBD-2 | todo |

### Phase 2: EthSL vocabulary and recording (Jan 5 – Jan 31) → M2

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T18 | Vocabulary validation session: confirm meaning and Amharic text, measure each sign's duration to set T, mark sign types | Both | — | T15, T17 | Jan 9 | Validated list, T value | VOC-02, TBD-2, TBD-10 | todo |
| T19 | **Capture tool** (researcher mode on top of the pipeline app): prompt → countdown → window T, saves raw video + metadata to encrypted app storage | L | S | T11, T18 | Jan 9 | Working build on the J4+ | DAT-01, DAT-02, DAT-10, PRV-02, PRV-06 | todo |
| T20 | Dry run: both members record a practice set and run it through extraction (not part of the dataset) | Both | — | T08, T19 | Jan 10 | Dry-run notes, fixes | DAT-01 | todo |
| T21 | Designate the final-test signer (preferably the last recorded) and write the split down | S | L | T16 | Jan 10 | Split record | DAT-05 | todo |
| T22 | **SDS v1 (IEEE 1016)**, describing the pipeline as built: context, modules, information, interfaces, capture-to-result sequence, screens, algorithms, resource budgets, design rationale incl. P1 and P5 | L | S | T12 | Jan 16 | `docs/Ergaa SDS v0.1.md` | all | todo |
| T23 | Recording session 1 for each signer: consent signed, ≥ 5 takes per sign + ~10 negatives | S | L | Ethics approval, T19, T20 | Jan 23 | Raw takes, session logs | DAT-08, ETH-01 | todo |
| T24 | Recording session 2 on a different day: ≥ 5 more takes per sign + ~10 negatives; final-test signer recorded last | S | L | T23 | Jan 31 | Raw takes, session logs | DAT-05, DAT-08 | todo |
| T25 | After each session: copy raw video off the phone **by cable** to the encrypted archive, run extraction, update the inventory, delete the copy from the phone | S | L | T08, each session | rolling | Tier 1 archive, Tier 2 files, inventory | DAT-04, DAT-06, DAT-10 | todo |

### Phase 3: EthSL model (Feb 1 – Feb 21) → M3

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T26 | Freeze EthSL dataset v1 (inventory, hashes, split file); upload Tier 2 only (§5) | S | L | T25 | Feb 2 | Dataset v1 | DAT-07, REP-01 | todo |
| T27 | Train on EthSL with the same pipeline: from scratch and fine-tuned from the PopSign model; compare; LOSO over development signers | L | S | T26 | Feb 14 | Training notebook, results | ACC-01, ACC-02, ACC-04 | todo |
| T28 | Choose and freeze the decline threshold on development signers only; write it down with the date | L | S | T27 | Feb 17 | Threshold record | ACC-03, ACC-05, TBD-1 | todo |
| T29 | Export the EthSL model (preprocessing inside); check accuracy after export | L | S | T27 | Feb 21 | `.tflite` + export note | REP-01, PERF-06 | todo |
| T30 | Collect or record demonstration videos with permission; validator reviews each | S | L | T18 | Feb 7 | Video set + permission records | LKP, VOC-02, TBD-8 | todo |
| T31 | Find out whether approved Amharic audio can be obtained; record if yes | S | L | T18 | Feb 7 | Decision + files | AUD-01, TBD-7 | todo |
| T32 | Write the usability-study consent form and submit the usability ethics package | L | S | T01 | Feb 7 | Submission confirmation | AI-2, USE-01, ETH-04 | todo |

### Phase 4: Integrated MVP (Feb 22 – Mar 20) → M4

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T33 | Integrate the EthSL model and the app screens into one build | L | S | T13, T29 | Mar 6 | Sign-to-text with EthSL on the J4+ | REC, RES, APP | todo |
| T34 | Final run: offline on the final-test signer once, then on-device through evaluation mode; compare | L | S | T28, T33 | Mar 13 | Final results + parity table | ACC-01–ACC-06 | todo |
| T35 | Performance measurement: response time, analysed FPS, CPU, memory, 15-minute session, network off | L | S | T33 | Mar 20 | Performance report | PERF-01–PERF-05, AVL | todo |

### Phase 5: Feature complete and tested (Mar 21 – Apr 24) → M5

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T36 | Reverse lookup complete with validated videos (+ audio if available) | S | L | T30, T31, T33 | Apr 3 | Feature-complete build | LKP, AUD | todo |
| T37 | Functional test checklist covering every Must requirement; fix defects | Both | — | T36 | Apr 10 | Test report | §7.1, §8.3 | todo |
| T38 | Usability study: ≥ 5 signer–non-signer pairs, notes only | S | L | T32 approval, T36 | Apr 24 | Study notes + summary | USE-01, USE-06, USE-07 | todo |
| T39 | Requirements traceability check: every Must requirement has a passing test or a written exception | S | L | T37 | Apr 24 | Updated SRS §8 | §7.2 | todo |

### Phase 6: Thesis and defence (Apr 25 – May) → M6

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T40 | Thesis chapters: design, implementation, model, evaluation, performance | L | S | T34, T35, T37 | May 8 | Draft chapters | — | todo |
| T41 | Thesis chapters: public and EthSL data collection, dataset, user-facing app, usability study | S | L | T25, T38 | May 8 | Draft chapters | — | todo |
| T42 | Introduction, literature review, conclusion, limitations; merge and edit | Both | — | T40, T41 | May 15 | Full draft to advisor | — | todo |
| T43 | Slides, demo script, backup demo video, defence rehearsal | Both | — | T42 | Defence date | Defence package | — | todo |
| T44 | After the defence: delete Tier 1 raw video by the retention date and record the deletion | S | L | Defence | Jul 31, 2027 | Deletion record | DAT-10, TBD-11 | todo |

## 5. Data rules: public dataset, Colab, Kaggle and Drive

**Public dataset (PopSign subset).** It contains no participants of ours, so it can be used freely on Colab, Kaggle and Drive, within its licence: credit the dataset in the thesis and in any notebook, and don't republish the videos. Keep the licence note from T05 in the repository.

**Where Colab/Kaggle help:** training and evaluation runs (many signers, many settings), the sequence model, plots and confusion matrices, and reproducible notebooks you can show in the thesis. Kaggle notebooks keep a saved version of every run, which supports REP-01. With 8 GB laptops, the default is: extract landmarks locally, train and evaluate on Colab/Kaggle.

**Rules for EthSL participant data (from DAT-10, PRV-04 and the consent form):**

1. **Raw video (Tier 1) never goes to Colab, Kaggle, Google Drive or any cloud service.** It contains faces. Extraction (T08) runs on a team laptop.
2. Only **Tier 2 derived data** (pseudonymous landmark arrays + labels + signer IDs like `S03`) is uploaded, and only from participants who agreed to consent statement 4.
3. Kaggle datasets and notebooks with EthSL data stay **private**; never publish them. Sharing beyond the team follows TBD-9.
4. No names, contact details or consent records in any uploaded file. The participant record stays offline with Lemi.
5. Training code lives in the repository; notebooks only call it. Pin library versions and set seeds, and record the dataset version in every result.
6. The final-test signer's files are kept out of every upload until the final run (T34), so they cannot leak into training by accident.

**Shared Google Drive folder.** A shared Drive folder (created by either member, shared only with the other and, if needed, the advisor) is the team's working space. Colab can mount it directly.

| Allowed in the shared Drive | Never in the shared Drive (or any cloud) |
|---|---|
| The PopSign subset and its extracted landmarks | EthSL raw video (Tier 1) |
| EthSL Tier 2 dataset versions and split files, except the final-test signer's files until T34 | Signed consent forms or photos/scans of them |
| Training outputs: models, logs, result tables, figures | The participant record (names, contacts, signer-ID key) |
| Blank consent and ethics templates, meeting notes, drafts | Any file that pairs a name with a signer ID |
| Sign demonstration videos, **only** if their permission covers cloud storage (TBD-8) | |

The repositories stay the source of truth for code and documents; Drive holds data and run outputs that are too large or not suited for Git.

## 6. Development setup

- **Building without a phone (Solomon):** the camera parts won't behave realistically in the emulator, which is why camera work stays with Lemi; everything else (screens, dictionary, search, video playback) can be built and tested there. Builds run with `./gradlew` from the terminal.
- **Divide by module.** Each task's branch touches its own module (for example `:feature-lookup` for T13, `:core-recognition` for T11), so the two of us rarely edit the same files at the same time.
- **No participant data in any online tool or service** other than the Tier 2 uses allowed in §5: no raw video, frames, names or consent details.

**Light setup for 8 GB laptops (both members):**

- One emulator image only: x86_64, API 34, **without** Google Play, 2 GB RAM, quick boot on. Hardware acceleration must be on (Windows: Windows Hypervisor Platform; Ubuntu: KVM).
- Don't run Android Studio, the emulator and a second editor all at once. Solomon: editor + emulator + `./gradlew installDebug`, opening Android Studio only for layout previews or debugging.
- Lemi: no emulator; build and run on the J4+ with `./gradlew installDebug` and `adb logcat`.
- In the app's `gradle.properties`: `org.gradle.jvmargs=-Xmx2g`, `org.gradle.parallel=false`, `kotlin.daemon.jvmargs=-Xmx1g`. Close the browser during full builds.
- If Solomon needs a real device for UI checks before integration, any spare Android phone with Android 7.0+ will do; borrowing the J4+ at sessions also works.

## 7. How we work

- **Weekly sync** (Saturday 10:00, 30 min): each person updates their task statuses, names anything blocked, and picks next week's tasks. Keep a one-line summary in `docs/log.md`, plus a short written status update by Wednesday evening.
- **During Phase 1, a 10-minute check-in every other day**: the pipeline has only 19 days, so a blocked task can't wait for Saturday.
- **Advisor check-ins** at each milestone (M1–M5), with the relevant document sent two days before.
- **Done means reviewed:** a task is `done` only after its reviewer has checked the output.
- **Git:** one branch per task (`T06-pipeline-design`, `T11-pipeline-app`), pull request reviewed by the other member, then merge.
- **Every measurement** records device, Android version, build ID and conditions (REP-02).
- **Calendar:** Ethiopian Christmas (Genna, Jan 7) and Epiphany (Timket, Jan 19) fall in Phase 2; avoid them when booking validation and recording sessions, and plan around any exam weeks.

## 8. Critical path and fallback

**Critical path, Phase 1:** T05 + T06 → T08 → T09 → T10 → T11 → T12 (M1, Jan 4). T07 (spike) feeds T11 and must not slip past Dec 22.
**Critical path, EthSL:** T01 → T14 → *ethics approval* → T23 → T24 → T25 → T26 → T27 → T29 → T33 → T34 → thesis.

| If … | then … |
|---|---|
| The J4+ cannot reach 3 analysed FPS (T07) | Tell the advisor immediately; try lower input resolution and VIDEO-mode tracking; consider fewer, more static signs (VOC-06). |
| The pipeline isn't working end to end by Jan 4 | Keep Phase 2's validation and recruitment going (they don't depend on it), but don't record EthSL until the capture tool (T19) and extraction (T08) work, or the recordings may not match what the app does. |
| Ethics approval is not in by Jan 16 | Record as soon as it arrives; shorten the gap between sessions 1 and 2; meanwhile keep improving the pipeline and app on the PopSign model. Recording slipping into early February moves M3 by the same amount, still leaving M4 achievable. |
| Fewer than 4 signers complete both sessions | Report LOSO on the signers you have and state the limitation (A2); do not mix signers across train and test. |
| Time runs short in April | Cut in the SRS §7.3 order: Could requirements, then audio, then vocabulary size (not below VOC-01). Never cut held-out evaluation, negative samples, offline operation or the limits-of-use notice. |

## 9. Open questions

- Advisor to confirm PopSign as the public dataset, and the ethics route (T01).
- The SRS needs a small revision (v0.3) for P5: the public-data phase, dataset licence and attribution, and comparing the from-scratch and fine-tuned EthSL models. Do it after the advisor's reply.

Resolved on December 15–16, 2026:

- Lemi holds the J4+; both laptops have 8 GB RAM (§2.1).
- **Tier 1 archive:** a VeraCrypt container on Solomon's laptop, backed up to one encrypted external drive kept by Lemi (about 5 GB of raw video expected).
- **Participant record:** kept by **Lemi**, offline and encrypted. Keeping it with the person who does *not* hold the raw video means neither single device links names to recordings.
- **Weekly sync:** Saturday 10:00, plus a written update by Wednesday evening.
- **Shared Google Drive folder:** yes, within the rules in §5.
- **EthSL timing:** after the pipeline works; vocabulary and recording in January (P5).

## Revision history

- **0.1 (December 15, 2026):** first plan after SRS v0.2 and the stack decision (P1). Roles set so that Solomon (iPhone, existing EthSL contacts) leads data gathering and builds the camera-free parts of the app, and Lemi owns everything that runs on the Android reference device. Added equipment, shared Drive rules and a light build setup for 8 GB laptops.
- **0.2 (December 16, 2026):** advisor guidance (P5): pipeline first on a public dataset (PopSign subset), working on the J4+ by January 4; EthSL vocabulary and recording in January; EthSL model as a retrain. Tasks renumbered T01–T44 and milestones reset to M1–M6.
