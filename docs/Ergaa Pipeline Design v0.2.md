# Ergaa: Recognition Pipeline Design

**Document ID:** ERGAA-PIPE-001 · **Version:** 0.2 (draft for team review) · **Date:** December 27, 2026

**Authors:** Lemi Negeso, Solomon Hizkiel · **Plan task:** T06

**Inputs:** Ergaa SRS v0.2, Project Plan v0.4 (decisions P1–P5), reference device check (T02), feasibility spike report v0.1 (T07).

This document fixes how a sign goes from the camera to a result, and how training data is prepared so that it matches. It is the contract between the Android app (Lemi) and the extraction and training code (Solomon, Lemi). Values measured in the feasibility spike (T07) are marked **[spike]**; what is still open is in §11.

---

## 1. Principles

1. **One pipeline, two runtimes.** The phone (Kotlin) and the training code (Python) run the same steps with the same model file and the same settings. Any difference must be caught by the parity test (§9).
2. **Store raw landmarks, normalise later.** Datasets keep the landmarks exactly as MediaPipe returns them. Normalisation can then change without re-extracting video.
3. **Rate-aware, not rate-fixed.** The analysed frame rate is a measured parameter, not a constant in the code. Training data is prepared at the rate the phone achieves (DAT-09), with small random variation so the model tolerates the phone running a little faster or slower.
4. **CPU only.** The reference device gets no GPU acceleration (COM-02). Everything runs on the CPU.

## 2. Reference device constraints

| Item | Value (T02) | Design consequence |
|---|---|---|
| Phone | Samsung Galaxy J4+ (SM-J415F), Android 9 (API 28) | `minSdk 28`, which MediaPipe tasks-vision 1.4.0 requires (COM-01 says Android 9+) |
| CPU type | **32-bit only** (`armeabi-v7a`) | Release build with `abiFilters "armeabi-v7a"` for the J4+. MediaPipe Tasks and LiteRT both ship 32-bit libraries. Expect slower inference than on 64-bit phones. |
| RAM | 1.8 GB total | App memory target under ~250 MB; no frame buffers kept beyond the current one; video only in researcher capture mode |

## 3. Frame rate target

**3 FPS stays the Must (PERF-02). The expected rate is about 4 FPS. The 5 FPS stretch target is dropped [spike].**

| Measured on the J4+ (lite model, two hands allowed, 640×480, 15 minutes) | FPS |
|---|---|
| Overall | 3.9 |
| Frames with two hands tracked | 4.2 |
| Frames with one hand tracked (the palm detector keeps looking for the second) | 3.1 |

- **One-handed signs run at about 3 FPS, two-handed at about 4.** Results are therefore reported at both 3 and 4 FPS; a single figure at 4 FPS would flatter one-handed signs.
- **Quick signs lose accuracy (plan R5).** On the first 15 PopSign signs, a clip has a median of 2–3 frames with a hand at 3 FPS, 3–5 at 4 FPS and 12–17 at 15 FPS. First training run (1D-CNN, 10 signs, 8 validation signers, no declining, mean of 3 runs): macro-F1 0.82 at 3 FPS, 0.86 at 4 FPS and 0.92 at 15 FPS. The phone's rate costs about 6–10 points, but the 0.80 target is still met.

## 4. On-device pipeline

### 4.1 Overview

```
tap ─► countdown (3 s) ─► capture window T ─► result or decline
          │                     │                  ▲
          │ landmarker warms up │ analysed frames  │ once, at window end
          ▼                     ▼                  │
   CameraX ImageAnalysis ─► Hand Landmarker ─► frame buffer ─► features ─► classifier ─► decision rule
   (front camera, latest     (VIDEO mode, CPU)   (raw landmarks  (§6)        (LiteRT)      (§7)
    frame only)                                    + timestamps)
```

### 4.2 Camera

- CameraX `ImageAnalysis`, **front camera** (COM-05), backpressure `STRATEGY_KEEP_ONLY_LATEST`, output format RGBA_8888.
- Analysis resolution **640×480** (4:3), which is 480×640 once upright **[spike]**. 320×240 was not faster to detect and found hands less often.
- Frames are rotated to upright before detection. The front-camera image is **not** mirrored for detection; the preview shown to the signer is mirrored, as people expect.
- Each analysed frame keeps its camera timestamp in milliseconds.

### 4.3 Countdown and capture window

- One tap starts a visible 3-second countdown (USE-06: large numbers and a framing outline), then the capture window of fixed length **T** (REC-07; T from the vocabulary validation, TBD-10).
- **The landmarker already runs during the countdown**, but its output is discarded. By the time the window opens, hand tracking is locked and the slow palm-detection step has already happened. The countdown also gives live hand-detection feedback (REC-09).
- Only frames whose timestamps fall inside the window go into the frame buffer.
- Frame pacing: a frame is analysed only if at least `1000 / r_max` ms have passed since the previous analysed frame (`r_max` = 6 FPS), so a fast phone doesn't produce more frames than the model was trained on. A slow phone simply analyses fewer frames.

### 4.4 Hand landmarks

| Setting | Value |
|---|---|
| Task | MediaPipe Tasks `HandLandmarker`, model file `hand_landmarker_lite.task` (Google's palm detector with the lite landmark model; SHA-256 `7c1564ca…c4017`, built and checked by `scripts/fetch_model.sh`, the same file used in Python) **[spike]** |
| Running mode | `VIDEO` (synchronous `detectForVideo` on the analysis thread, with increasing timestamps) |
| Delegate | CPU |
| `numHands` | 1 if every sign of the installed model is one-handed (PopSign), otherwise 2. With 2 and one visible hand, MediaPipe searches for the missing hand in every frame: in the app this gave 2.0–2.7 FPS, against 4.0–4.7 FPS with 1. Training data was extracted with 2; only 2% of dense PopSign samples show both hands, and the parity check measured the effect (§9). **Open for EthSL:** one-handed signs in a vocabulary that also has two-handed ones will run at about 3 FPS or less |
| `minHandDetectionConfidence` / `minHandPresenceConfidence` / `minTrackingConfidence` | 0.5 / 0.5 / 0.5 **[spike]** |

For each analysed frame, the buffer stores: timestamp, and for each detected hand its 21 image landmarks `(x, y, z)`, its handedness label and score. World landmarks are not used.

### 4.5 End of window

When the window closes, the app builds features from the buffer (§6), runs the classifier once (§8), applies the decision rule (§7) and shows the result. Target: well under the 500 ms of PERF-01; the classifier and feature code together should take under 50 ms.

## 5. Training-data pipeline (Python)

```
video ─► frame sampler (rate r ± jitter) ─► Hand Landmarker (same .task, VIDEO mode, same settings) ─► raw landmark file (Tier 2) ─► features (§6) ─► training
```

- **Sampler:** decodes the video and keeps frames at the analysed rate `r_a` = 4 FPS. Each training clip is sampled 3 times with a random rate in 3–5 FPS and a random start offset; this teaches the model to tolerate the phone's frame rate varying. Validation and test clips are sampled at exactly 3 and 4 FPS with no jitter. Every clip is also sampled once at 15 FPS, for comparison only; those samples are never used for reported phone results.
- **One hand only:** PopSign signers hold the phone in one hand, so even signs that normally use two hands are signed with one. Only 2% of samples at 15 FPS show both hands. PopSign therefore says nothing about two-handed signs; the second slot is tested on EthSL, first in the dry run (T20).
- **Image shape:** PopSign video is 1080×1920 (9:16). Frames are fitted into 480×640 with black borders, so the detector and the coordinates see the same image shape as on the phone.
- **Window:** for EthSL recordings, the window is exactly the app's window T (the capture tool records only that window). For PopSign clips, the whole clip is the window; clips longer than T + 1 s are trimmed to the T-second stretch with most hand frames, and the difference is noted in the thesis.
- **Landmarker:** the Python MediaPipe Tasks API, same model file, `VIDEO` mode, same confidence settings, timestamps from the sampled frames.
- **Mirroring augmentation:** each training sample is also used mirrored (x → 1 − x, hand slots swapped), so left-hand-dominant signers are covered (REC-11). Mirroring is applied to the stored landmarks, not the video.

## 6. Features

Computed identically in Kotlin and Python from the raw landmark buffer.

**Before anything else:**

1. **Equal scale.** MediaPipe divides `x` by image width and `y` by height, so on a 480×640 image the two are not in the same unit and a hand changes shape as it turns. Multiply `y` by `H / W` (640 / 480); `z` is already in roughly the scale of `x`.
2. **Active span.** Signers start and finish with their hands down. Keep only the frames from the first to the last one with a hand; "window" in §6.1–6.3 means this span. Raw files keep all frames, so the rule can change without extracting again.

### 6.1 Hand slots

Each frame has two slots, **dominant** and **non-dominant**. The dominant slot holds the hand that is present in more frames of the window; if both are equally present, the one whose wrist travels further. Using dominance instead of MediaPipe's left/right label avoids errors from handedness flips and makes left- and right-handed signers look alike after mirroring.

MediaPipe's hand order can also change between frames, so hands are linked first: start at the first frame with both hands, then go forwards and backwards, giving each wrist to the nearest last known position. If no frame has both hands, everything is one hand.

### 6.2 Per-frame vector (per slot, 67 values; 134 per frame)

| Part | Values | Computation |
|---|---|---|
| Hand shape | 63 | The 21 landmarks minus the wrist landmark, divided by the hand size `s` (3D distance from wrist to middle-finger base, landmark 0 to 9). `z` is scaled the same way. |
| Hand position | 3 | Wrist `(x, y)` minus the window's reference point, divided by the window's median hand size `S` (over both hands); plus `log(s / S)` as a coarse depth cue. The reference point is the mean wrist position of the dominant hand over the window. |
| Presence | 1 | 1 if the hand was detected in this frame, else 0 (and the other 66 values are 0). |

This keeps hand shape independent of distance to the camera, and keeps movement (the trajectory relative to where the sign started) without depending on where the signer stands in the frame.

### 6.3 Fixed-length sequence

The frames in the window are resampled in time to **N = 16** steps evenly spread over the window: each step takes the linear interpolation of the two nearest analysed frames, per slot, only between frames where that hand is present. If a hand is present on only one side, that frame's values are held. A step that falls exactly on a frame uses only that frame. If a hand is absent on both sides of a step, the step gets zeros and presence 0. Model input: a `16 × 134` array.

N = 16 covers the longest case, about 12 frames at 4 FPS over a 3-second window, without throwing frames away. A quick sign may have only 3 real frames, and interpolation adds no information to them (plan R5). N is revisited after T09.

### 6.4 Where the code lives

Feature code is written once in Python (`ergaa-ml/features.py`) and ported to Kotlin (`:core-recognition`). It is short (target under 150 lines each), and the parity test (§9) checks the two give the same output. This replaces the plan's earlier idea of building preprocessing into the model graph: the window-level steps (dominant slot, reference point, median hand size, interpolation with gaps) are awkward to express as model operations and harder to debug there.

## 7. Decision rule

Applied in this order (REC-04, REC-05, REC-10):

1. **No hand:** if no hand was detected in any analysed frame → "no hand" message with framing guidance (RES-02, USE-06). Earlier drafts required a hand in 50% of the window, then in 3 frames. In the first training run, samples with 1–2 hand frames were almost as accurate as the others (82% against 86% at 3 FPS, 86% against 87% at 4 FPS), and the 3-frame rule would have rejected more than half of the vocabulary samples at 3 FPS. Unsure results are left to rule 4.
2. **Too few frames:** if fewer than `⌈0.6 × r_min × T⌉` frames were analysed (`r_min` = 3 FPS) → "please sign again" (the phone was too slow for a reliable result; logged for PERF-02).
3. **Other:** if the predicted class is the *other* class (§8) → decline.
4. **Low confidence:** if the top probability is below the threshold θ → decline. θ is chosen on validation signers only and frozen in writing before the final run (ACC-03, TBD-1).
5. Otherwise → show the entry.

Every decision is logged in evaluation mode with its reason, so coverage, accepted-answer accuracy and false-acceptance rate can be computed (ACC-03, ACC-05).

## 8. Model

- **Output classes:** the vocabulary signs plus one **other** class. Training examples for *other* come from negative samples: for PopSign, signs outside the chosen subset (plentiful and already recorded); for EthSL, the recorded negative samples (DAT-08). Some PopSign signs outside the subset are kept unseen to test rejection of truly unknown signs.
- **Baseline:** an MLP on the flattened `16 × 134` input.
- **Sequence model (if moving signs need it):** a small 1D convolutional network over the 16 time steps. Preferred over a GRU because it converts cleanly to LiteRT and runs fast on a 32-bit CPU.
- **First result (validation signers):** the 1D-CNN beats the MLP at every rate (macro-F1 0.86 against 0.82 at 4 FPS) and exports to a 424 KB float32 file, so it is the current choice.
- **Open problem, unknown signs:** with a 0.48 threshold, about 78% of samples of two signs never seen in training (`red`, `fish`) still get an answer. A higher threshold does not solve it: at 0.95, 25% are still accepted and coverage falls to 55%. The *other* class has only three signs so far and needs many more (plan R7).
- **Export:** LiteRT `.tflite`, float32 first; dynamic-range int8 quantisation only if size or speed requires it and accuracy holds (proposal §3.4.3).
- **Evaluation:** always by held-out signer (DAT-05, ACC-04); never split one signer's samples across train and test.

## 9. Parity test (T12, ACC-06)

The check uses 45 "golden" clips: 3 validation signers for each of the 15 PopSign signs, each sampled at 3 and 4 FPS. `ergaa-ml/scripts/fetch_clips.py` downloads them and `phone_check.py` runs the comparison. Public clips only, never participant video; the clips are not kept in git.

| Check | How | Pass |
|---|---|---|
| Features | Python writes raw landmarks + expected features to JSON; a Kotlin unit test loads the same raw landmarks and compares its features | Max absolute difference ≤ 1e-5 |
| Landmarks, same images | The app's evaluation mode (APP-08) saves the images it analysed; Python's Hand Landmarker runs on those images | Mean landmark difference ≤ 0.01 (in image-normalised units) |
| Landmarks, same clips | Phone and Python each decode the clips and analyse frames at the same timestamps | Mean landmark difference ≤ 0.01 |
| Model | Same landmarks, Python model vs app model (24 test cases) | Same predicted class; probabilities within 0.02 |
| Accuracy, same clips | Share of vocabulary samples with the right top class, phone vs Python | Within 5 percentage points (ACC-06). How often the two give the same class is reported, without a target |

**Result (December 31, 2026, J4+, model `c8a445df9bbd`):**

| Measure | One hand (as in the app) | Two hands |
|---|---|---|
| Landmark difference, same images | 0.0004 (same number of hands in 661 of 665 frames) | 0.0007 (662 of 665) |
| Landmark difference, same clips | 0.006 | 0.006 |
| Right top class on the phone (Python: 44 of 60) | 45 of 60 | 48 of 60 |
| Same top class as Python | 75 of 90 | 82 of 90 |
| Frames with a hand found | 245 of 665 | 283 of 665 |

The model check gave a largest probability difference of 2.7e-7. These clips come from the validation signers, so this compares phone and Python; it is not a final accuracy figure.

**Target changed after the first result (December 31, 2026).** The original target was the same class on every clip, with probabilities within 0.02. It was not met (75 of 90 the same; largest probability difference 0.98). The cause is not the app's logic: the two video decoders and resizers give slightly different pixels, which on motion-blurred hands can flip a borderline hand detection, and tracking then carries the change into later frames. The new targets test the app's logic on identical input, and the effect on accuracy on the same clips. The low agreement also shows that the model reacts strongly to small landmark changes, which is a limitation to report.

**Cost of one-hand mode.** It finds a hand in about 13% fewer frames than two-hand mode at the same frame rate. It stays the setting for one-handed models because live capture is about twice as fast with it (§4.4).

## 10. Files and folders

### 10.1 Tier 1 (EthSL raw video, encrypted, never online)

One MP4 (H.264) per take, recorded at the camera's native rate for the window T, plus a JSON sidecar: `sample_id`, `signer_id`, `sign_id` or `negative`, `take`, `session`, `date`, `device`, `build_id`, `dominant_hand`, `lighting`, `distance_cm`, `T_ms`.

### 10.2 Tier 2 (landmarks; shareable within the rules in plan §5)

One `.npz` per sample (and per sampling repeat during training preparation), stored as one zip per split and sign:

| Array | Shape | Content |
|---|---|---|
| `t_ms` | F | timestamp of each analysed frame, from window start |
| `lm` | F × 2 × 21 × 3 | raw image landmarks; slot 0/1 = MediaPipe hand order; NaN if absent |
| `handed` | F × 2 | handedness label (0 = left, 1 = right, −1 = absent) |
| `hand_score` | F × 2 | handedness score |
| `meta` | JSON string | the sidecar fields, plus `source` (`popsign`/`ethsl`), `rate_fps`, `extractor_version`, `landmarker_sha256` |

Dominant/non-dominant slots are assigned in the feature step, not stored, so the rule can change without re-extraction.

### 10.3 Dataset manifest

`manifest.csv`, one row per sample: `sample_id, source, signer_id, sign_id, take, session, split, rate_fps, n_frames, hand_frames, both_frames, quality_flag, npz_sha256`. Quality flags: `ok`, `few_frames`, `hand_missing` (no hand at all), `few_hand_frames` (fewer than 3; for reporting only, training keeps these samples), `two_hands_expected_one_seen` (DAT-04: flagged samples are kept and reported, never silently dropped). The dataset version is the SHA-256 of the manifest (DAT-07).

### 10.4 Folder layout

```
ergaa-data/                       (local; Drive mirror holds Tier 2 only)
├── tier1/                        EthSL raw video + sidecars (encrypted container)
└── tier2/
    ├── popsign-v1/  {npz files, manifest.csv, split.csv, LICENSE-NOTE.md}
    └── ethsl-v1/    {npz files, manifest.csv, split.csv}
```

## 11. Parameters still to fix

| Parameter | Current value | Fixed by | Recorded in |
|---|---|---|---|
| Analysed rate `r_a` | 4 FPS expected, 3 FPS minimum | Spike (T07), done | TBD-3, §3 |
| Analysis resolution | 640×480 | Spike (T07), done | §4.2 |
| Landmarker confidences | 0.5 each | Dry run (T20) | §4.4 |
| Minimum frames with a hand | 1 | First training run (T09), done | §7 |
| Capture window T | ~3 s (PopSign phase) | Vocabulary validation (T18) | TBD-10 |
| Camera distance | 60 cm proposed | First pipeline-app session (T11) | SRS §2.4 |
| Sequence length N | 16 | Revisit if `r_a` ≥ 6 FPS | §6.3 |
| Decline threshold θ | — | Validation signers (T09, T38) | TBD-1 |

## 12. Traceability

| Section | SRS requirements |
|---|---|
| §3 Frame rate | PERF-02, PERF-02b, TBD-3, R1, D3 |
| §4 On-device pipeline | REC-01, REC-06, REC-07, REC-09, COM-02, COM-05, PERF-01 |
| §5 Training data | DAT-07, DAT-09, REC-11 |
| §6 Features | REC-03, REC-11 |
| §7 Decision rule | REC-04, REC-05, REC-10, RES-02, ACC-03, ACC-05 |
| §8 Model | ACC-01, ACC-02, ACC-04, DAT-05 |
| §9 Parity | ACC-06, APP-08, REP-01 |
| §10 Files | DAT-02, DAT-04, DAT-06, DAT-07, DAT-10 |

## Revision history

- **0.1 (December 16, 2026):** first design for the public-data phase. 3 FPS kept as the Must, 5 FPS proposed as the stretch target pending the spike.
- **0.2 (December 27, 2026):** spike results applied (lite model, 640×480, about 4 FPS, 5 FPS stretch dropped, `minSdk 28`). From the first PopSign clips: equal scale for x and y, features on the active span, a "no hand" rule based on frame count, evaluation at both 3 and 4 FPS, 9:16 video fitted into the phone's image shape. §6 made exact while writing `features.py`: hand linking, 3D hand size, gaps in resampling.
