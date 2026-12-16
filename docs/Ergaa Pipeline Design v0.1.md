# Ergaa: Recognition Pipeline Design

**Document ID:** ERGAA-PIPE-001 · **Version:** 0.1 (draft for team review) · **Date:** December 16, 2026

**Authors:** Lemi Negeso, Solomon Hizkiel · **Plan task:** T06

**Inputs:** Ergaa SRS v0.2, Project Plan v0.3 (decisions P1–P5), feasibility measurements of the reference device (T02).

This document fixes how a sign goes from the camera to a result, and how training data is prepared so that it matches. It is the contract between the Android app (Lemi) and the extraction and training code (Solomon, Lemi). Values marked **[after spike]** are set from the feasibility spike (T07) and recorded in §10.

---

## 1. Principles

1. **One pipeline, two runtimes.** The phone (Kotlin) and the training code (Python) run the same steps with the same model file and the same settings. Any difference must be caught by the parity test (§9).
2. **Store raw landmarks, normalise later.** Datasets keep the landmarks exactly as MediaPipe returns them. Normalisation can then change without re-extracting video.
3. **Rate-aware, not rate-fixed.** The analysed frame rate is a measured parameter, not a constant in the code. Training data is prepared at the rate the phone achieves (DAT-09), with small random variation so the model tolerates the phone running a little faster or slower.
4. **CPU only.** The reference device gets no GPU acceleration (COM-02). Everything runs on the CPU.

## 2. Reference device constraints

| Item | Value (T02) | Design consequence |
|---|---|---|
| Phone | Samsung Galaxy J4+ (SM-J415F), Android 9 (API 28) | `minSdk 28` is possible; keep `minSdk 24` if other phones matter (COM-01 says Android 9+) |
| CPU type | **32-bit only** (`armeabi-v7a`) | Release build with `abiFilters "armeabi-v7a"` for the J4+. MediaPipe Tasks and LiteRT both ship 32-bit libraries. Expect slower inference than on 64-bit phones. |
| RAM | 1.8 GB total | App memory target under ~250 MB; no frame buffers kept beyond the current one; video only in researcher capture mode |

## 3. Frame rate target

**3 FPS stays the Must requirement (PERF-02); 5 FPS becomes the stretch target (PERF-02b), confirmed or dropped after the spike.**

- *Why not make 5 FPS the Must now:* 3 FPS was agreed with the advisor (SRS D4), and the only measurement so far is 1–3 FPS on a J6+ in an unoptimised test, with the J4+ now known to be 32-bit only. Promising 5 FPS before measuring would put the MVP acceptance at risk.
- *Why 5 FPS is worth aiming for:* a 3-second sign gives about 9 analysed frames at 3 FPS but 15 at 5 FPS. Moving signs, and signs that differ in movement, are recognised better with more frames, and the vocabulary could then include more moving signs (VOC-06 (b) excludes some only because of low frame rates).
- *What the design does to make 5 FPS possible:* VIDEO-mode tracking (palm detection runs only when tracking is lost), low analysis resolution, tracking warmed up during the countdown (§4.3), no work per frame except landmark detection, and the classifier run once at the end of the window.
- *Decision rule after the spike (T07):* if the J4+ sustains ≥ 5 FPS over 15 minutes at a usable resolution, record 5 FPS as the PERF-02b target in TBD-3 and prepare training data at that rate; otherwise use the best sustained rate ≥ 3 FPS.

The per-frame budget is about 330 ms at 3 FPS and 200 ms at 5 FPS, including image conversion.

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
- Analysis resolution **[after spike]**: the spike tests 320×240, 480×360 and 640×480 and picks the highest that sustains the target rate.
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
| Task | MediaPipe Tasks `HandLandmarker`, model file `hand_landmarker.task` (version and SHA-256 pinned in the repository, the same file used in Python) |
| Running mode | `VIDEO` (synchronous `detectForVideo` on the analysis thread, with increasing timestamps) |
| Delegate | CPU |
| `numHands` | 2 |
| `minHandDetectionConfidence` / `minHandPresenceConfidence` / `minTrackingConfidence` | 0.5 / 0.5 / 0.5 **[after spike]** |

For each analysed frame, the buffer stores: timestamp, and for each detected hand its 21 image landmarks `(x, y, z)`, its handedness label and score. World landmarks are not used.

### 4.5 End of window

When the window closes, the app builds features from the buffer (§6), runs the classifier once (§8), applies the decision rule (§7) and shows the result. Target: well under the 500 ms of PERF-01; the classifier and feature code together should take under 50 ms.

## 5. Training-data pipeline (Python)

```
video ─► frame sampler (rate r ± jitter) ─► Hand Landmarker (same .task, VIDEO mode, same settings) ─► raw landmark file (Tier 2) ─► features (§6) ─► training
```

- **Sampler:** decodes the video and keeps frames at the analysed rate `r_a` **[after spike]**. During training-set preparation, each clip is sampled several times with a random rate in `[r_a − 1, r_a + 1]` FPS and a random start offset; this teaches the model to tolerate the phone's frame rate varying. Validation and test sets use exactly `r_a` with no jitter.
- **Window:** for EthSL recordings, the window is exactly the app's window T (the capture tool records only that window). For PopSign clips, the whole clip is the window; clips longer than T + 1 s are trimmed around the detected hand activity, and the difference is noted in the thesis.
- **Landmarker:** the Python MediaPipe Tasks API, same model file, `VIDEO` mode, same confidence settings, timestamps from the sampled frames.
- **Mirroring augmentation:** each training sample is also used mirrored (x → 1 − x, hand slots swapped), so left-hand-dominant signers are covered (REC-11). Mirroring is applied to the stored landmarks, not the video.

## 6. Features

Computed identically in Kotlin and Python from the raw landmark buffer.

### 6.1 Hand slots

Each frame has two slots, **dominant** and **non-dominant**. The dominant slot holds the hand that is present in more frames of the window; if both are equally present, the one that moves more. Using dominance instead of MediaPipe's left/right label avoids errors from handedness flips and makes left- and right-handed signers look alike after mirroring.

### 6.2 Per-frame vector (per slot, 67 values; 134 per frame)

| Part | Values | Computation |
|---|---|---|
| Hand shape | 63 | The 21 landmarks minus the wrist landmark, divided by the hand size `s` (distance from wrist to middle-finger base, landmark 0 to 9). `z` is scaled the same way. |
| Hand position | 3 | Wrist `(x, y)` minus the window's reference point, divided by the window's median hand size `S`; plus `log(s / S)` as a coarse depth cue. The reference point is the mean wrist position of the dominant hand over the window. |
| Presence | 1 | 1 if the hand was detected in this frame, else 0 (and the other 66 values are 0). |

This keeps hand shape independent of distance to the camera, and keeps movement (the trajectory relative to where the sign started) without depending on where the signer stands in the frame.

### 6.3 Fixed-length sequence

The frames in the window are resampled in time to **N = 16** steps evenly spread over the window: each step takes the linear interpolation of the two nearest analysed frames, per slot, only between frames where that hand is present. If a hand is absent on both sides of a step, the step gets zeros and presence 0. Model input: a `16 × 134` array.

N = 16 covers up to about 5 FPS over a 3-second window without throwing frames away; at 3 FPS it interpolates between about 9 real frames.

### 6.4 Where the code lives

Feature code is written once in Python (`ergaa-ml/features.py`) and ported to Kotlin (`:core-recognition`). It is short (target under 150 lines each), and the parity test (§9) checks the two give the same output. This replaces the plan's earlier idea of building preprocessing into the model graph: the window-level steps (dominant slot, reference point, median hand size, interpolation with gaps) are awkward to express as model operations and harder to debug there.

## 7. Decision rule

Applied in this order (REC-04, REC-05, REC-10):

1. **No hand:** if the dominant hand is present in fewer than 50% of the analysed frames → "no hand" message with framing guidance (RES-02, USE-06).
2. **Too few frames:** if fewer than `⌈0.6 × r_min × T⌉` frames were analysed (`r_min` = 3 FPS) → "please sign again" (the phone was too slow for a reliable result; logged for PERF-02).
3. **Other:** if the predicted class is the *other* class (§8) → decline.
4. **Low confidence:** if the top probability is below the threshold θ → decline. θ is chosen on validation signers only and frozen in writing before the final run (ACC-03, TBD-1).
5. Otherwise → show the entry.

Every decision is logged in evaluation mode with its reason, so coverage, accepted-answer accuracy and false-acceptance rate can be computed (ACC-03, ACC-05).

## 8. Model

- **Output classes:** the vocabulary signs plus one **other** class. Training examples for *other* come from negative samples: for PopSign, signs outside the chosen subset (plentiful and already recorded); for EthSL, the recorded negative samples (DAT-08). Some PopSign signs outside the subset are kept unseen to test rejection of truly unknown signs.
- **Baseline:** an MLP on the flattened `16 × 134` input.
- **Sequence model (if moving signs need it):** a small 1D convolutional network over the 16 time steps. Preferred over a GRU because it converts cleanly to LiteRT and runs fast on a 32-bit CPU.
- **Export:** LiteRT `.tflite`, float32 first; dynamic-range int8 quantisation only if size or speed requires it and accuracy holds (proposal §3.4.3).
- **Evaluation:** always by held-out signer (DAT-05, ACC-04); never split one signer's samples across train and test.

## 9. Parity test (T12, ACC-06)

A fixed set of about 5 "golden" clips is kept in the ML repository (public-dataset clips only, never participant video).

| Check | How | Pass |
|---|---|---|
| Features | Python writes raw landmarks + expected features to JSON; a Kotlin unit test loads the same raw landmarks and compares its features | Max absolute difference ≤ 1e-5 |
| Landmarks | The app's evaluation mode (APP-08) decodes the same clips, analyses frames at the same timestamps, and exports its landmarks | Mean landmark difference ≤ 0.01 (in image-normalised units); differences come from video decoding, not logic |
| Predictions | Same clips, Python model vs app model | Same predicted class on all golden clips; probabilities within 0.02 |

## 10. Files and folders

### 10.1 Tier 1 (EthSL raw video, encrypted, never online)

One MP4 (H.264) per take, recorded at the camera's native rate for the window T, plus a JSON sidecar: `sample_id`, `signer_id`, `sign_id` or `negative`, `take`, `session`, `date`, `device`, `build_id`, `dominant_hand`, `lighting`, `distance_cm`, `T_ms`.

### 10.2 Tier 2 (landmarks; shareable within the rules in plan §5)

One `.npz` per sample (and per sampling repeat during training preparation):

| Array | Shape | Content |
|---|---|---|
| `t_ms` | F | timestamp of each analysed frame, from window start |
| `lm` | F × 2 × 21 × 3 | raw image landmarks; slot 0/1 = MediaPipe hand order; NaN if absent |
| `handed` | F × 2 | handedness label (0 = left, 1 = right, −1 = absent) |
| `hand_score` | F × 2 | handedness score |
| `meta` | JSON string | the sidecar fields, plus `source` (`popsign`/`ethsl`), `rate_fps`, `extractor_version`, `landmarker_sha256` |

Dominant/non-dominant slots are assigned in the feature step, not stored, so the rule can change without re-extraction.

### 10.3 Dataset manifest

`manifest.csv`, one row per sample: `sample_id, source, signer_id, sign_id, take, session, split, n_frames, dominant_presence, quality_flag, npz_sha256`. Quality flags: `ok`, `few_frames`, `hand_missing`, `two_hands_expected_one_seen` (DAT-04: flagged samples are kept and reported, never silently dropped). The dataset version is the SHA-256 of the manifest (DAT-07).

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
| Analysed rate `r_a` | 3 FPS minimum; 5 FPS stretch | Spike (T07) | TBD-3, §3 |
| Analysis resolution | 320×240 / 480×360 / 640×480 | Spike (T07) | §4.2 |
| Landmarker confidences | 0.5 each | Spike (T07), dry run (T20) | §4.4 |
| Capture window T | ~3 s (PopSign phase) | Vocabulary validation (T18) | TBD-10 |
| Camera distance | — | Spike (T07) | SRS §2.4 |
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
