# Ergaa: Project Plan and Task Allocation

**Document ID:** ERGAA-PLAN-001 · **Version:** 0.4 (draft for team review) · **Date:** December 27, 2026

**Team:** Lemi Negeso (**L**), Solomon Hizkiel (**S**) · **Advisor:** Dr. Bisrat Derebssa Dufera

**Inputs:** BSc Thesis Proposal (October 25, 2026), Ergaa SRS v0.2 (ERGAA-SRS-001), advisor guidance of December 2026. Requirement IDs below (REC-, DAT-, ACC-, TBD- …) refer to the SRS.

This plan covers what must be done from now until the defence, in what order, and who does it. It is a working document: update the status column every week and bump the version when dates or owners change.

---

## 1. Decisions this plan is built on

| # | Decision | Effect on the plan |
|---|---|---|
| P1 | **Native Android app in Kotlin** (Jetpack Compose UI, CameraX, MediaPipe Tasks Hand Landmarker, LiteRT classifier), built for the J4+'s 32-bit CPU. The proposal's React Native + Rust/C++ core (proposal §3.5.1) is dropped. | One language on the phone. The change and its rationale are recorded in the SDS and listed as a deviation from the proposal. |
| P2 | Ethics approval comes from the **department**. The recording-study and usability-study packages are **submitted together around the end of February**; review takes 1–2 days. | No participant is recorded before early March. January–February go into the full app on the public-data model, so March only swaps in EthSL data. |
| P3 | SDS follows **IEEE 1016-2009**, tailored to the viewpoints that matter for this app. | One design document; traceable to SRS IDs. |
| P4 | Model training and analysis may use **Google Colab or Kaggle**; for participant data, **only Tier 2 derived data** (§5). | Landmark extraction from participant video runs on a team laptop, never in the cloud. |
| P5 | **Advisor guidance: build the full pipeline first on a free public dataset, then adapt it to EthSL once the pipeline works.** Public dataset: a ~30-sign subset of **PopSign ASL v1.0** (smartphone front-camera recordings, CC BY 4.0), confirmed by the advisor in writing (December 2026), with EthSL planned for the second semester. **Start with 10 signs through the whole pipeline, then widen to 30.** Download and extraction run on Kaggle (the archives are about 4 GB per sign, too large for our laptops). | The pipeline must work end to end on the J4+ by **January 4**. EthSL vocabulary is validated in January; EthSL recording follows ethics approval in **March**; the EthSL model is a retrain of the same pipeline. |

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
| **M1** | Jan 4, 2027 | **Pipeline works on public data** | On the J4+: capture window → hand landmarks → model → result or decline, with a PopSign-trained model; signer-independent results reported; Python and Android features match; analysed FPS measured |
| **M2** | Feb 28, 2027 | **Full app on the public model; ethics submitted** | SDS v1 reviewed; EthSL vocabulary validated and T fixed; capture tool and dry run done; app feature-complete with the PopSign model and placeholder videos; first performance report; both ethics packages submitted |
| **M3** | Mar 21, 2027 | EthSL recordings | Two sessions per signer recorded and extracted; demonstration videos recorded with permission |
| **M4** | Apr 11, 2027 | EthSL MVP | EthSL model trained (LOSO), threshold frozen, integrated, final-test run and on-device parity done, performance re-measured |
| **M5** | Apr 30, 2027 | Tested | Functional tests, usability study, traceability complete |
| **M6** | May 2027 | Thesis and defence | Final report submitted, demo rehearsed, defence held |

Compared with the proposal's schedule (Jan data, Feb model, Mar MVP, Apr lookup and tests, May defence), the app is finished on public data first, and EthSL data arrives in March. By then every part of the app has already been built and tested, so the EthSL phase is retraining, re-measuring and the usability study.

**Two things can move the plan:** the pipeline missing January 4 (it gates everything after it), and EthSL recording, which now has only three weeks (March 2–21) and depends on approval arriving on time and signers being available. See §8.

## 4. Task list

Status values: `todo`, `doing`, `blocked`, `review`, `done`.

### Phase 1: Pipeline on public data (Dec 16 – Jan 4) → M1

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T01 | Ask the advisor: public dataset, ethics approving body, review time, submissions | L | S | — | Dec 17 | Answers: department approves; 1–2 day review; both packages together, end of February | TBD-5, ETH-01 | done |
| T02 | Check the J4+ CPU architecture and RAM (`adb shell getprop ro.product.cpu.abilist`, `adb shell cat /proc/meminfo`) | L | S | — | Dec 17 | SM-J415F, Android 9 (API 28), **32-bit only (armeabi-v7a)**, 1.8 GB RAM; to record in SRS TBD-6 (v0.3) | TBD-6, COM-01, COM-03 | done |
| T03 | Record what was run in the earlier J6+ hand-tracking test (app, build type, resolution, model) | L | S | — | Dec 31 | The details (app, build type, resolution, model) are not remembered. The 1–3 FPS result is anecdotal and is replaced by the J4+ measurements (T07, T11) | AI-3, R1 | done |
| T04 | Set up repositories (`ergaa-android` app, `ergaa-ml` for extraction and training) with README, branch rules and module layout. The name `ergaa` is already used by the landing page | L | S | — | Dec 28 | Repos ready | REP-01 | doing |
| T05 | **Public subset:** check the PopSign licence and attribution terms; confirm the first 10 signs and pick 20 more with the VOC-06 criteria (mix of static/moving; PopSign is one-handed throughout, see §8). Use PopSign's own split, which is already by signer (31 train / 8 validation / 8 test); avoid signs with few test signers (for example `dog`: one) | S | L | — | Dec 28 | `signs.json` in `ergaa-ml`, licence note | VOC-06, DAT-05 | doing |
| T06 | **Pipeline design v1** (short): capture window, frame sampling to the analysed rate, landmark normalisation, sequence length, missing-hand policy, feature specification shared by Python and Kotlin, file formats | L | S | — | Dec 19 | `docs/Ergaa Pipeline Design v0.2.md` (PR #4) | DAT-04, DAT-09, REC-07, PERF-02 | review |
| T07 | **Feasibility spike:** Google's official Hand Landmarker Android sample as a release build on the J4+, VIDEO mode, 2–3 input resolutions; log analysed FPS, per-frame latency, memory and temperature over 15 minutes | L | S | T02 | Dec 22 | `docs/Ergaa Feasibility Spike Report v0.1.md` (PR #5): 3.9 FPS sustained (lite model, 2 hands, 640×480) | R1, PERF-02, PERF-05, TBD-3 | review |
| T08 | **Extraction:** video → frames at the analysed rate → MediaPipe Hand Landmarker (same lite `.task` file and settings as the app) → raw landmark arrays + quality flags; run **on Kaggle**, one sign at a time, videos deleted immediately. First run the trial cell and report frames with a hand at 3, 4 and 15 FPS (R5, §8) | S | L | T05, T06 | Dec 29 (10 signs), Dec 31 (30 signs) | `extract.py`, tests, Kaggle notebook, extracted subset | DAT-04, DAT-07, DAT-09 | doing |
| T09 | **Baseline training** on Colab/Kaggle: MLP first, then a small sequence model (1D-CNN or GRU) if moving signs need it; evaluate on held-out signers; choose a decline threshold on validation signers; log every run | L | S | T08 | Dec 30 (10 signs), Jan 1 (30 signs) | Training notebook, results table | ACC-01–ACC-04 | todo |
| T10 | Export the model to LiteRT; port the feature code to Kotlin (`:core-recognition`) with unit tests against the Python fixtures (pipeline design §6.4); check accuracy after export | L | S | T09 | Jan 1 | `.tflite`, Kotlin feature code + tests, export note | REP-01, ACC-06 | todo |
| T11 | **Pipeline app on the J4+:** CameraX → capture window → Hand Landmarker (VIDEO mode) → model → result or decline; hidden evaluation mode that feeds stored clips through the same pipeline | L | S | T07, T10 | Jan 3 | Working build | REC, RES, APP-08 | in review |
| T12 | **Parity check:** a few golden clips through the Python extractor + model and through the Android pipeline give matching landmarks on the same images and accuracy within 5 percentage points (design §9; the original "same prediction on every clip" target was not met and was changed on Dec 31) | L | S | T08, T11 | Jan 4 | Parity test passing: phone 45 of 60, Python 44 of 60 | ACC-06, REP-01 | in review |
| T13 | App screens in the emulator: navigation, dictionary loader, phrase search, video player, limits-of-use notice, signer-facing messages that don't rely on reading | S | L | T04 | Jan 16 | Screens working with dummy data | APP, LKP, RES, USE-06 | todo |
| T14 | Email the advisor the PopSign choice for confirmation (if not already confirmed in person) | L | S | T05 | Dec 28 | Written confirmation received: proceed with PopSign, EthSL in the second semester | — | done |
| T15 | Contact the proficient-signer validator; confirm time commitment (January validation, March videos) in writing | S | L | — | Dec 28 | Written confirmation | R3, VOC-02 | todo |
| T16 | Build an interest list of possible signers (target 5–6 adults); explain the study is planned for March; keep contacts apart from all project files | S | L | — | Dec 31 | Interest list (restricted) | R2, A2, DAT-08 | todo |
| T17 | EthSL vocabulary shortlist: ~40 candidates scored against VOC-06, using the AAU Dictionary of EthSL (`ethsld.aau.edu.et/dictionary`, about 3,100 terms) to find candidate signs and their Amharic terms. It is a reference only: the validator still confirms every entry (T18) | S | L | — | Jan 9 | Shortlist table | VOC-06, TBD-2 | todo |

### Phase 2: EthSL preparation and full app on the public model (Jan 5 – Feb 28) → M2

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T18 | Vocabulary validation session with the validator: confirm meaning and Amharic text, time each sign to set T, mark sign types (no recording of the validator yet) | Both | — | T15, T17 | Jan 16 | Validated list, T value | VOC-02, TBD-2, TBD-10 | todo |
| T19 | **Capture tool** (researcher mode on top of the pipeline app): prompt → countdown → window T, saves raw video + metadata to encrypted app storage | L | S | T11, T18 | Jan 23 | Working build on the J4+ | DAT-01, DAT-02, DAT-10, PRV-02, PRV-06 | todo |
| T20 | Dry run: both members record a practice set with the capture tool and run it through extraction (team only, not part of the dataset) | Both | — | T08, T19 | Jan 30 | Dry-run notes, fixes | DAT-01 | todo |
| T21 | **SDS v1 (IEEE 1016)**, describing the pipeline as built: context, modules, information, interfaces, capture-to-result sequence, screens, algorithms, resource budgets, design rationale incl. P1 and P5 | L | S | T12 | Jan 23 | `docs/Ergaa SDS v0.1.md` | all | todo |
| T22 | App feature-complete on the PopSign model: all screens, reverse lookup with placeholder videos, signer-facing messages, limits-of-use notice | S | L | T11, T13 | Feb 14 | Feature-complete build | APP, LKP, RES, USE-06 | todo |
| T23 | First performance report with the PopSign model: response time, analysed FPS, CPU, memory, 15-minute session, network off | L | S | T11 | Feb 7 | Performance report v1 | PERF-01–PERF-05, AVL | todo |
| T24 | Functional test checklist covering every Must requirement; first run on the PopSign build; fix defects | S | L | T22 | Feb 21 | Test checklist + report v1 | §7.1, §8.3 | todo |
| T25 | Write the usability-study consent form; agree the study tasks | L | S | — | Feb 14 | Usability consent (EN, AM) | AI-2, USE-01, ETH-04 | todo |
| T26 | Permission form for demonstration videos (who appears, use inside the app, storage) | S | L | — | Feb 14 | Video permission form | TBD-8, LKP | todo |
| T27 | Assemble and submit **both** ethics packages to the department: protocol summary, recording consent v2, usability consent, video permission form, data-handling plan | L | S | T25, T26 | Feb 26 | Submission confirmation; approval reference in TBD-5 | ETH-01, ETH-04, TBD-5 | todo |
| T28 | Signer recruitment: confirm 5–6 adults (so ≥ 4 complete both sessions) and book March dates; no recording before approval | S | L | T16 | Feb 26 | Session calendar (restricted) | R2, A2, DAT-08 | todo |
| T29 | Designate the final-test signer (preferably the last recorded) and write the split down | S | L | T28 | Feb 28 | Split record | DAT-05 | todo |
| T30 | Draft thesis chapters that are already known: introduction, literature review, public-data pipeline and results | Both | — | T12 | Feb 28 | Draft chapters | — | todo |
| T50 | Ask the AAU EthSL dictionary team, through the advisor, for written permission to use selected demonstration videos inside the app, offline. Until it is granted, no dictionary video is copied into the app, the dataset or Drive | L | S | T17 | Jan 16 | Written answer | TBD-8, ETH-02, LKP | todo |

### Phase 3: EthSL recording (Mar 1 – Mar 21) → M3

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T31 | Recording session 1 for each signer: consent signed, ≥ 5 takes per sign + ~10 negatives | S | L | Approval, T19, T20, T28 | Mar 10 | Raw takes, session logs | DAT-08, ETH-01 | todo |
| T32 | Recording session 2 on a different day: ≥ 5 more takes per sign + ~10 negatives; final-test signer recorded last | S | L | T31 | Mar 21 | Raw takes, session logs | DAT-05, DAT-08 | todo |
| T33 | After each session: copy raw video off the phone **by cable** to the encrypted archive, run extraction, update the inventory, delete the copy from the phone | S | L | T08, each session | rolling | Tier 1 archive, Tier 2 files, inventory | DAT-04, DAT-06, DAT-10 | todo |
| T34 | Record the demonstration videos with signed permission, or use AAU dictionary videos if T50 is granted; validator reviews each | S | L | Approval, T26 | Mar 21 | Video set + permission records | LKP, VOC-02, TBD-8 | todo |
| T35 | Find out whether approved Amharic audio can be obtained; record if yes | S | L | T18 | Mar 21 | Decision + files | AUD-01, TBD-7 | todo |

### Phase 4: EthSL model and MVP (Mar 22 – Apr 11) → M4

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T36 | Freeze EthSL dataset v1 (inventory, hashes, split file); upload Tier 2 only (§5) | S | L | T33 | Mar 23 | Dataset v1 | DAT-07, REP-01 | todo |
| T37 | Train on EthSL with the same pipeline: from scratch and fine-tuned from the PopSign model; compare; LOSO over development signers | L | S | T36 | Apr 1 | Training notebook, results | ACC-01, ACC-02, ACC-04 | todo |
| T38 | Choose and freeze the decline threshold on development signers only; write it down with the date | L | S | T37 | Apr 3 | Threshold record | ACC-03, ACC-05, TBD-1 | todo |
| T39 | Export the EthSL model, integrate with the real videos and audio | L | S | T34, T37 | Apr 6 | EthSL build | REP-01, PERF-06 | todo |
| T40 | Final run: offline on the final-test signer once, then on-device through evaluation mode; compare | L | S | T38, T39 | Apr 9 | Final results + parity table | ACC-01–ACC-06 | todo |
| T41 | Re-run the performance measurements with the EthSL build | L | S | T39 | Apr 11 | Performance report v2 | PERF-01–PERF-06 | todo |

### Phase 5: Testing and usability (Apr 12 – Apr 30) → M5

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T42 | Functional test run on the EthSL build; fix defects | Both | — | T24, T39 | Apr 18 | Test report v2 | §7.1, §8.3 | todo |
| T43 | Usability study: ≥ 5 signer–non-signer pairs, notes only (no training signers; final-test signer only after T40) | S | L | Approval, T39 | Apr 28 | Study notes + summary | USE-01, USE-06, USE-07 | todo |
| T44 | Requirements traceability check: every Must requirement has a passing test or a written exception | S | L | T42 | Apr 30 | Updated SRS §8 | §7.2 | todo |

### Phase 6: Thesis and defence (May) → M6

| ID | Task | Owner | Reviewer | Depends on | Due | Output | SRS refs | Status |
|---|---|---|---|---|---|---|---|---|
| T45 | Thesis chapters: design, implementation, model, evaluation, performance | L | S | T40, T41, T42 | May 8 | Draft chapters | — | todo |
| T46 | Thesis chapters: public and EthSL data collection, dataset, user-facing app, usability study | S | L | T33, T43 | May 8 | Draft chapters | — | todo |
| T47 | Conclusion and limitations; merge with T30 drafts and edit | Both | — | T45, T46 | May 15 | Full draft to advisor | — | todo |
| T48 | Slides, demo script, backup demo video, defence rehearsal | Both | — | T47 | Defence date | Defence package | — | todo |
| T49 | After the defence: delete Tier 1 raw video by the retention date and record the deletion | S | L | Defence | Jul 31, 2027 | Deletion record | DAT-10, TBD-11 | todo |

## 5. Data rules: public dataset, Colab, Kaggle and Drive

**Public dataset (PopSign subset).** It contains no participants of ours, so it can be used freely on Colab, Kaggle and Drive, within its licence: credit the dataset in the thesis and in any notebook, and don't republish the videos. Keep the licence note from T05 in the repository.

**Where Colab/Kaggle help:** training and evaluation runs (many signers, many settings), the sequence model, plots and confusion matrices, and reproducible notebooks you can show in the thesis. Kaggle notebooks keep a saved version of every run, which supports REP-01. For PopSign, download and extraction also run on Kaggle. **EthSL video is different: it is extracted only on a team laptop** (rule 1 below).

**Rules for EthSL participant data (from DAT-10, PRV-04 and the consent form):**

1. **Raw video (Tier 1) never goes to Colab, Kaggle, Google Drive or any cloud service.** It contains faces. Extraction (T08) runs on a team laptop.
2. Only **Tier 2 derived data** (pseudonymous landmark arrays + labels + signer IDs like `S03`) is uploaded, and only from participants who agreed to consent statement 4.
3. Kaggle datasets and notebooks with EthSL data stay **private**; never publish them. Sharing beyond the team follows TBD-9.
4. No names, contact details or consent records in any uploaded file. The participant record stays offline with Lemi.
5. Training code lives in the repository; notebooks only call it. Pin library versions and set seeds, and record the dataset version in every result.
6. The final-test signer's files are kept out of every upload until the final run (T40), so they cannot leak into training by accident.

**Shared Google Drive folder.** A shared Drive folder (created by either member, shared only with the other and, if needed, the advisor) is the team's working space. Colab can mount it directly.

| Allowed in the shared Drive | Never in the shared Drive (or any cloud) |
|---|---|
| The PopSign subset and its extracted landmarks | EthSL raw video (Tier 1) |
| EthSL Tier 2 dataset versions and split files, except the final-test signer's files until T40 | Signed consent forms or photos/scans of them |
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
- **Calendar:** Ethiopian Christmas (Genna, Jan 7) and Epiphany (Timket, Jan 19) fall in Phase 2 (avoid them for the validation session); Adwa Victory Day (Mar 2) falls at the start of recording. Plan around exam weeks too.

## 8. Critical path and fallback

**Status on December 27:** T01 and T02 are done; T06 and T07 are written and merged (PR #4, #5), but Solomon's review is not recorded, so they stay in `review`. T04, T05, T08, T14 and T15 passed their first due dates and have new ones above. The first 10 signs and 5 "other" signs were extracted on December 27, two days before the new date. January 4 stays the target, with 10 signs as the minimum.

**Critical path, Phase 1:** T05 + T06 → T08 → T09 → T10 → T11 → T12 (M1, Jan 4). T07 (spike) feeds T11.
**Critical path, EthSL:** T25 + T26 → T27 (Feb 26) → *approval* (~Mar 1) → T31 → T32 → T33 → T36 → T37 → T39 → T40 → thesis. The capture tool (T19) and dry run (T20) must be done in January so recording can start the day approval arrives.

| If … | then … |
|---|---|
| The J4+ cannot reach 3 analysed FPS (T07) | Tell the advisor immediately; try lower input resolution and VIDEO-mode tracking; consider fewer, more static signs (VOC-06). |
| **R5 (new): signs are too quick for 3–4 FPS.** Measured on 15 PopSign signs: a median of 2–3 frames with a hand at 3 FPS and 3–5 at 4 FPS, against 12–17 at 15 FPS | First training run (10 signs, validation signers, no declining): macro-F1 0.82 at 3 FPS, 0.86 at 4 FPS, 0.92 at 15 FPS, so the 0.80 target is met but the rate costs 6–10 points. For signs hit harder: prefer signs with a held handshape, ask the signer to hold the sign, or test a one-hand mode (5.6 FPS measured with the full model). |
| **R6 (new): two-handed signs are untested.** PopSign signers hold the phone, so all its signs are one-handed | Test two-handed signs ourselves in the dry run (T20), with the phone on a stand, before the EthSL vocabulary is recorded. |
| **R7 (new): signs outside the vocabulary get an answer (REC-10).** About 78% of samples of two unseen signs were accepted; raising the threshold does not fix it | Train the *other* class on many more signs: add about 15–20 when the next 20 PopSign signs are extracted (T08), and keep a few unseen for testing. For EthSL, collect varied negative samples (T31, T32). |
| There is no 10-sign result by Dec 30 | Finish M1 with 10 signs and add the other 20 afterwards. |
| The pipeline isn't working end to end by Jan 4 | The target stays January 4, but a slip is now recoverable: keep validation and recruitment going, and finish the pipeline before the capture tool (T19). The firm limit is that capture tool and extraction must work before March recording. |
| Approval or signers slip, so EthSL recording runs past Mar 21 | Every week of delay moves M3 and M4 by a week; the buffer is the early thesis drafting (T30). If recording can't finish by early April, report the PopSign results in full plus an EthSL pilot with the signers recorded, and state the limitation; agree this with the advisor before it happens. |
| Fewer than 4 signers complete both sessions | Report LOSO on the signers you have and state the limitation (A2); do not mix signers across train and test. |
| Time runs short in April | Cut in the SRS §7.3 order: Could requirements, then audio, then vocabulary size (not below VOC-01). Never cut held-out evaluation, negative samples, offline operation or the limits-of-use notice. |

## 9. Open questions

- The SRS needs a small revision (v0.3): the public-data phase and its licence/attribution, TBD-5 resolved (department approval), TBD-6 resolved (J4+: Android 9, 32-bit armeabi-v7a, 1.8 GB RAM), the March recording window, and comparing the from-scratch and fine-tuned EthSL models.
- AAU dictionary videos: the site shows a copyright line and no reuse terms, so permission is needed (T50).

Resolved on December 15–16, 2026:

- Lemi holds the J4+; both laptops have 8 GB RAM (§2.1).
- **Tier 1 archive:** a VeraCrypt container on Solomon's laptop, backed up to one encrypted external drive kept by Lemi (about 5 GB of raw video expected).
- **Participant record:** kept by **Lemi**, offline and encrypted. Keeping it with the person who does *not* hold the raw video means neither single device links names to recordings.
- **Weekly sync:** Saturday 10:00, plus a written update by Wednesday evening.
- **Shared Google Drive folder:** yes, within the rules in §5.
- **EthSL timing:** after the pipeline works (P5).
- **Ethics:** the department approves, in 1–2 days; both packages are submitted together at the end of February (P2).

## Revision history

- **0.1 (December 15, 2026):** first plan after SRS v0.2 and the stack decision (P1). Roles set so that Solomon (iPhone, existing EthSL contacts) leads data gathering and builds the camera-free parts of the app, and Lemi owns everything that runs on the Android reference device. Added equipment, shared Drive rules and a light build setup for 8 GB laptops.
- **0.2 (December 16, 2026):** advisor guidance (P5): pipeline first on a public dataset (PopSign subset), working on the J4+ by January 4; EthSL vocabulary and recording in January; EthSL model as a retrain. Tasks renumbered T01–T44 and milestones reset to M1–M6.
- **0.3 (December 16, 2026):** advisor's answers on ethics (P2): department approval, 1–2 day review, both packages submitted together at the end of February. EthSL recording moves to March; January–February finish the app on the PopSign model and prepare EthSL. Tasks T18–T49 re-planned; milestones M2–M5 moved.
- **0.4 (December 27, 2026):** status review. PopSign extraction moves to Kaggle, 10 signs first and then 30; late Phase 1 tasks re-dated; T13 and T17 moved to January because they don't block M1. New: risks R5 (quick signs at 3–4 FPS), R6 (two-handed signs untested) and R7 (unknown signs accepted), the AAU EthSL dictionary as a vocabulary reference, and T50 (permission for its videos). The consent form's lock date was corrected in PR #3.
