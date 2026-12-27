# Ergaa: Feasibility Spike Report (Hand Tracking on the Reference Device)

**Document ID:** ERGAA-SPIKE-001 · **Version:** 0.1 (draft for team review) · **Date:** December 26, 2026

**Author:** Lemi Negeso · **Plan task:** T07 · **Closes or updates:** R1, PERF-02, PERF-02b, PERF-05, TBD-3; pipeline design §3, §4.2, §4.4, §11

**Code and raw logs:** `ergaa-spike` repository (`README.md`, `results/`)

---

## 1. Question and answer

**Can the Samsung Galaxy J4+ analyse at least 3 frames per second with MediaPipe Hand Landmarker, tracking two hands, for 15 minutes?**

**Yes.** With the lite landmark model, two hands and 640×480 analysis images, it sustained **3.9 FPS over 15 minutes** with no slowdown, no memory growth and no crash. PERF-02 (≥ 3 FPS) is met with margin. The proposed 5 FPS stretch target (PERF-02b) is **not** reachable with two hands on this phone.

## 2. Setup

| Item | Value |
|---|---|
| Phone | Samsung Galaxy J4+ (SM-J415F), Android 9, 32-bit (`armeabi-v7a`), connected by USB (charging slightly) |
| App | Minimal measurement app: CameraX front camera with on-screen preview, `ImageAnalysis` keeping only the latest frame, MediaPipe Tasks `HandLandmarker` 1.4.0, VIDEO mode, CPU, release build. The analyser runs flat out, so the FPS measured is the maximum the phone sustains. |
| Models | **Full:** Google's `hand_landmarker.task` (float16). **Lite:** the same palm detector with MediaPipe's `hand_landmark_lite.tflite`, packed into a `.task` bundle with the full model's metadata (checksums pinned in the spike repository). |
| Confidences | 0.5 / 0.5 / 0.5 (detection / presence / tracking) |
| Scene | A person signing in front of the phone, both hands in view most of the time. Camera distance: about 50–80 cm (estimated, not measured). Lighting: mostly daylight (not measured in lux). |
| Measures | Per frame: image conversion and detection time, hands found. Every ~5 s: app memory (PSS), battery and CPU temperature. First 10 s of each run excluded as warm-up. |

*Deviation from the plan wording:* T07 named Google's Hand Landmarker sample app. A minimal app was used instead, so the spike measures exactly the camera and landmarker setup of the pipeline design (§4.2, §4.4) and logs per-frame timings.

## 3. Results

### 3.1 Two-minute comparisons

| Run (2 min each) | Model | Hands | Analysis image | FPS | Frame ms p50 / p95 | Hand seen |
|---|---|---|---|---|---|---|
| A | full | 2 | 320×240 | 2.4 | 385 / 585 | 96% |
| B | full | 2 | 640×480 | 3.1 | 296 / 475 | 99% |
| C | full | 1 | 320×240 | 5.8 | 144 / 320 | 81% |
| D | full | 1 | 640×480 | 5.6 | 158 / 334 | 88% |
| E | **lite** | **2** | **640×480** | **3.9** | 211 / 434 | 95% |

The 480×360 and 352×288 requests also ran at 640×480, because CameraX keeps a 4:3 image and picked the closest available size. They gave the same result as run B.

### 3.2 Where the time goes

Mean detection time per frame at 640×480, split by how many hands were being tracked:

| Model | 2 hands tracked | 1 hand tracked | No hand |
|---|---|---|---|
| Full | 302 ms | 308 ms | 239 ms |
| Lite | 217 ms | 299 ms | 229 ms |

- The landmark model runs **once per tracked hand**: about 150 ms per hand with the full model, about 110 ms with the lite model. That is why two hands cost about twice as much as one.
- With `numHands = 2` and only one hand in view, the **palm detector runs on every frame** to look for the second hand, so a frame costs about as much as two tracked hands. Tracking the second hand saves no time.
- Image conversion takes about 20 ms at 640×480. A smaller image (320×240) saves about 15 ms of conversion but did not make detection faster, and found hands less often. **640×480 is the working resolution.**

### 3.3 Fifteen-minute run (PERF-05)

Lite model, two hands, 640×480, 891 s after warm-up, 3,461 frames:

| Measure | Result | Requirement |
|---|---|---|
| Sustained FPS | **3.9** (each minute between 3.4 and 4.3, no downward trend) | PERF-02: ≥ 3 ✔ |
| Frame time p50 / p95 / max | 214 / 448 / 662 ms | — |
| Hand seen | 98% (2 hands 81%, 1 hand 17%, none 2%) | — |
| Memory (median, first minute → last minute) | 100 → 100 MB (−1%) | PERF-05: growth ≤ 20% ✔ |
| CPU temperature | peaked at 77 °C in the first minute, then 65–70 °C | — |
| Battery temperature | 35.0 → 36.6 °C, rising slowly | — |
| Crash | none | PERF-05 ✔ |

Memory is measured after warm-up. The first sample, taken before the camera and model have allocated anything, is about 60 MB, and the app's own summary reported "+53%" until this was corrected.

## 4. Decisions proposed

| # | Decision | Updates |
|---|---|---|
| S1 | Use the **lite landmark model** with `numHands = 2`, VIDEO mode, CPU. | Pipeline design §4.4 (model file `hand_landmarker_lite.task`) |
| S2 | Analysis resolution **640×480** (4:3). | Pipeline design §4.2, §11 |
| S3 | Expected analysed rate **about 4 FPS** with two hands. Prepare training data at this rate (with the planned ±1 FPS jitter). | Pipeline design §3, §11; SRS D3 |
| S4 | Keep **3 FPS as the Must** (PERF-02). **Drop 5 FPS as the stretch target**; record the measured 3.9 FPS under PERF-02b / TBD-3. | SRS PERF-02b, TBD-3 |
| S5 | **R1** downgraded from High to Medium: 3 FPS is shown feasible; what remains open is response time (PERF-01, 500 ms), which needs the classifier (T11, T23). | SRS R1 |
| S6 | Training-data extraction in Python uses the **same `hand_landmarker_lite.task` file** through the MediaPipe Tasks Python API, so training landmarks match the phone's. | Pipeline design §4.4, §5 |
| S7 | Camera distance: hands were tracked reliably (95–99%) at an estimated 50–80 cm. Fix a measured distance (proposed: 60 cm, marked on the floor or table) at the first pipeline-app session (T11) and use it for all capture. | SRS §2.4, pipeline design §11 |

## 5. Limits and open points

- **Landmark accuracy of the lite model** was not measured: "hand seen" shows only that a hand was found. Its effect will show up as recognition accuracy; if it is clearly worse, compare against the full model at about 3 FPS (T09/T12).
- **One-handed signs are slower** than two-handed ones: about 320 ms per frame (3.1 FPS) instead of about 240 ms (4 FPS), because the palm detector keeps searching for the second hand. That is just above the 3 FPS Must. If the PopSign or EthSL vocabulary is mostly one-handed, consider a pipeline that stops searching once one hand has been tracked for the whole countdown.
- **Worst frames:** 5% of frames take over 448 ms. Over a 3-second window that still gives about 11–12 frames; the sequence length N = 16 (pipeline design §6.3) is reached by resampling.
- **Conditions:** one signer, mostly daylight, USB connected (adds some heat). Distance and light level were estimated, not measured; the SRS asks for at least 300 lux, so measure light (a phone lux-meter app is enough) in later sessions. PERF-01 (500 ms response) and the countdown warm-up were not measured here (T23).
- **Not tried:** GPU delegate, thread settings, a custom detector that skips the palm search. Not needed for the Must target.

## Revision history

- **0.1 (December 26, 2026):** first report from the runs of December 20–26.
