# Real-time Multi-Camera Video Stitching on Raspberry Pi 5

Live panoramic video from two (or more) Raspberry Pi cameras, stitched on the Pi itself in real time with no GPU. Cameras are aligned automatically from image features, so no rig calibration is needed. Parallax is corrected per frame with a deformable mesh, and the seam steers around people walking through the overlap.

**17 FPS live on a Raspberry Pi 5 (CPU only)**

![Live stitched output](docs/media/stitched_demo.gif)

▶ **Demo video:** [stitched_demo_clean.mp4](docs/media/stitched_demo_clean.mp4)

---

## Highlights

- **No extrinsic calibration.** Camera rotations are estimated at startup from SIFT matches pooled over several frames, using a robust fundamental matrix (MAGSAC) and the essential matrix. Only per-lens intrinsics are needed.
- **Parallax correction with a joint mesh.** Each camera gets a displacement mesh. Every frame, one sparse least-squares problem is solved over all cameras' vertices together, with data, smoothness, temporal and prior terms plus Huber re-weighting to drop bad matches.
- **Fast per-frame matching.** Shi-Tomasi corners in the overlap are tracked into the neighbouring camera with pyramidal Lucas–Kanade, starting from the mesh's predicted offset, and checked forward–backward.
- **Motion-aware seam.** The seam is re-chosen every frame by dynamic programming over colour difference, moving-object cost and a temporal cost, so it goes around people instead of cutting through them.
- **Blending that avoids ghosting.** A feather blend fades out wherever the two cameras disagree, so misaligned near objects never show as half-transparent doubles.
- **Exposure matching.** Per-channel colour gains are computed from static overlap pixels and eased in over time. Auto-exposure is locked off on all sensors.
- **Synchronised capture.** Frames are matched by sensor timestamp, and a lagging camera is re-grabbed when the skew exceeds the limit.
- **Built for a 4-core CPU.** The work is a 4-stage pipeline, one process pinned to each core, with OpenCV and BLAS thread pools disabled so they don't compete. Frames move between stages through shared memory, so no full image is ever copied through a pipe.
- **Browser view and recording.** A live MJPEG view of all three panels is served from the Pi. H.264 recording uses fragmented MP4, so a power cut never corrupts the file.
- **Scales to N cameras.** Every stage loops over `NUM_CAMERAS`. Wide rigs switch automatically from a planar to a cylindrical canvas.

---

## System overview

![System block diagram](docs/media/system_block_diagram.svg)

## How it works

```mermaid
flowchart LR
    subgraph P1["P1 · core 0"]
        A[Synchronised capture<br/>Picamera2 × N] --> B[Undistort]
        B --> M[Motion detection]
    end
    subgraph P2["P2 · core 1"]
        C[Feature tracking<br/>Shi-Tomasi + LK] --> D[Outlier gates<br/>epipolar + parallax]
        D --> E[Joint mesh solve<br/>warm-started PCG]
    end
    subgraph P3["P3 · core 2"]
        F[Mesh warp<br/>remap] --> H[Exposure gains]
        H --> I[Seam<br/>dynamic programming]
        I --> J[Feather blend<br/>+ crop]
    end
    subgraph P4["P4 · core 3"]
        K[MJPEG browser view]
        L[H.264 recorder]
    end
    M -- shared-memory frame ring --> C
    M -- shared-memory frame ring --> F
    E -- vertex maps --> F
    J -- shared memory --> K
    J -- shared memory --> L
```

**At startup:** SIFT matches are pooled until every camera is connected to the reference camera. That gives each camera's rotation, which defines the common canvas (planar for narrow rigs, cylindrical for wide or full 360° rigs).

**Every frame:**
1. **P1** grabs one frame from every camera, keeps their timestamps within a few milliseconds of each other, removes lens distortion and detects moving objects. It writes the results straight into a shared-memory ring.
2. **P2** tracks features across each overlap, rejects bad matches and solves the mesh for all cameras at once.
3. **P3** warps each camera through its mesh, matches exposure, picks the seam and blends.
4. **P4** (optional) draws the debug panels, streams them to a browser and records them, without ever slowing P1–P3 down.

The stages run in parallel on different frames, so the frame rate is set by the slowest stage, not by the sum of all of them.

The rotation model lines up distant content (walls, ceiling) exactly, and the mesh absorbs the remaining parallax of nearer objects.

---

## Hardware

| Part | Used here |
|---|---|
| Board | Raspberry Pi 5 (4 cores) |
| Cameras | 2 × OV5647 camera modules on the Pi 5's two CSI ports |
| Mount | [describe your mount, e.g. 3D-printed bracket, cameras angled X° apart] |
| Resolution | 620 × 480 per camera |

Each camera has its own libcamera tuning file (`camK_ov5647_pisp.json`) and its own lens calibration (`camK_intrinsic.json`).

---

## Getting started

### 1. Install

On Raspberry Pi OS (Bookworm or later):

```bash
sudo apt install -y python3-picamera2 python3-opencv
pip install -r requirements.txt --break-system-packages
```

### 2. Calibrate the lenses (once per camera)

Print a checkerboard with **8 × 6 inner corners**, then run:

```bash
python3 test.py
```

Answer **y** at the prompt and move the board around in front of each camera: centre, edges, corners, different distances and tilts. The script collects 30 well-spread views per camera and writes `camK_intrinsic.json`. The included calibration has an RMS reprojection error of about 0.17 px.

To check a single camera's undistortion side by side:

```bash
python3 seprate_cam_test.py
```

### 3. Run live stitching

```bash
python3 test.py      # answer "n" to skip calibration
```

Point the rig at a scene with some texture for the first few seconds while it works out how the cameras are positioned.

- **With a monitor:** three windows open (camera preview, mesh/seam debug view, stitched output). Press **Q** to quit.
- **Headless (over SSH):** open `http://<pi-ip>:8000` in any browser on the same network and press **Ctrl+C** on the Pi to quit.

### Browser view

| Endpoint | What it does |
|---|---|
| `/` | Viewer page with all three live streams |
| `/stream/<cameras\|debug\|stitched>` | Live MJPEG stream |
| `/snapshot/<name>.jpg` | Latest single frame |
| `/status` | JSON: viewers, FPS, frame count, recording state |
| `POST /record/start` | Start recording, `{"minutes": m}` |
| `POST /record/stop` | Stop recording early |
| `/recordings` | List finished recordings (download or delete each `.mp4`) |

A recording holds all three panels in one video, with the stitched output on top and the camera preview and debug view below. It uses real capture timestamps, so playback speed is correct even if frames were dropped.

---

## Configuration

Everything is in [`config.py`](config.py), with every setting documented inline. The main ones:

| Setting | Default | Effect |
|---|---|---|
| `NUM_CAMERAS` | `2` | The only change needed for a 2-, 4- or 5-camera rig (plus per-camera calibration files) |
| `SIZE` | `(620, 480)` | Capture resolution per camera |
| `CAMERA_EXPOSURE_TIME_US`, `CAMERA_ANALOGUE_GAIN` | `20000`, `5` | Fixed exposure, identical on all cameras. Keep exposure ≤ 33 ms so the sensors stay faster than the pipeline and moving people don't blur |
| `CANVAS_PROJECTION` | `"planar"` | `planar` keeps straight lines straight; wide rigs fall back to `cylindrical` |
| `MESH_CELL_PX` | `21` | Mesh density. Smaller = finer parallax correction, more CPU. Odd values use a ~7× faster upsampling path |
| `MESH_IRLS_ITERS` | `2` | Robust re-weighting passes. 2 keeps moving people from dragging the mesh; 1 is faster but wobbles near the seam |
| `MESH_SMOOTHNESS`, `MESH_TEMPORAL` | `1.0`, `1` | Stiffness vs. alignment, and steadiness vs. responsiveness |
| `SEAM_SCALE` | `0.25` | Resolution the seam is computed at |
| `SEAM_MOTION_COST`, `SEAM_TEMPORAL_COST` | `300`, `4` | How hard the seam avoids movers and how much it resists jumping |
| `SEAM_FEATHER_PX` | `8` | Blend width at the seam (0 = hard cut) |
| `STREAM_ENABLED`, `STREAM_HTTP_PORT` | `True`, `8000` | Browser view and recording |

---

## Design notes

Choices that came from measuring on the real rig:

- **Lucas–Kanade only in the live loop.** Adding ORB descriptor matches every 5th frame improved alignment by about 4%, but made near objects in the overlap visibly wobble (0.98 px vs 0.41 px per frame). Steadiness won.
- **Essential-matrix rotation over a best-fit rotation.** The best-fit rotation absorbs near-object parallax and tilted the far wall by about 1.8° at the seam. The true rotation keeps distant lines straight and leaves parallax to the mesh. It matched an earlier checkerboard extrinsic calibration within about 0.3°.
- **Seam stability.** With people moving near the seam, raising the temporal cost and gating the motion cost by how much the cameras disagree reduced "whole person switches camera" jumps from 5 to 1, and cut the seam running through a misaligned mover from 82 px to 3 px.
- **Fixed display crop.** The crop is fixed on the first frame. A crop that followed the content edges made the whole output shift sideways as the mesh moved.
- **Sending only small messages to the recorder.** Sending whole frames through a pipe cost P3 about 18 ms per frame waiting on the encoder process. Frames now go through a shared-memory ring, and only small metadata goes through the pipe.

### Optimisation: 6.5 → 17 FPS

Every step was driven by the per-stage `[Profile]` timings and kept the output unchanged unless noted. Because the stages run in parallel, only the slowest one matters at any time, so each step targeted whichever stage was currently the bottleneck.

| Step | Change | Result |
|---|---|---|
| 1 | Browser frames through shared memory instead of a pipe | P3 stream hand-off 42 → 1.7 ms |
| 2 | Feather blend computed only in the narrow band around the seam (pixel-identical output) | blend 39 → 16 ms |
| 3 | Undistortion moved to the capture process; frames passed P1 → P2 → P3 through a shared-memory ring | pipe transfers ~18 ms → < 1 ms |
| 4 | Motion detection moved to P1; browser debug panel drawn in P4 | P3 −8 ms |
| 5 | Mesh solve: warm-started preconditioned conjugate gradient instead of a full sparse LU factorisation every frame (agrees to < 0.001 px) | solve 3.7× faster |
| | Tuning: `MESH_CELL_PX` 21, `SEAM_SCALE` 0.25, 20 ms exposure | |

A fixed-point remap for the warp was measured and rejected: about 18% faster, but it changed output pixels by up to 4 grey levels.

---

## Performance

| Metric | Value |
|---|---|
| Stitched output | **17 FPS** live at 2 × 620×480 on Raspberry Pi 5, CPU only (~14 FPS while recording) |
| Before optimisation | 6.5 FPS |
| Capture sync skew | 2–4 ms typical |
| Mesh alignment residual | ~0.7 px median |
| Frame-to-frame jitter at the seam (static scene) | < 0.1 px |

All of these are printed live: `[Profile:...]` lines give per-stage timings for each process, `[Mesh]` gives match counts and residual, and `[Sync]` gives timestamp skew.

---

## Project structure

```
├── test.py                              Entry point: optional calibration, then live stitching
├── pipeline.py                          Process layout (P1–P4), core pinning, inter-process messaging
├── frame_ring.py                        Shared-memory ring passing frames and motion masks P1 → P2 → P3
├── config.py                            All settings, documented inline
├── cameras.py                           Synchronised multi-camera capture, undistortion
├── calibration.py                       Loads per-camera lens intrinsics
├── calibration_menu.py                  Startup prompt for lens calibration
├── intrinsic_calibration_algorithm.py   Interactive checkerboard calibration
├── features.py                          Feature matching, outlier gates, rig rotation estimation
├── canvas.py                            Planar / cylindrical canvas from camera rotations
├── mesh.py                              Joint mesh optimisation (warm-started PCG solver) and mesh warping
├── stitcher.py                          Per-frame front end (P2) and back end (P3)
├── motion.py                            Moving-object detection
├── gain.py                              Exposure / colour gain compensation
├── seam.py                              Motion-aware seam (dynamic programming)
├── blend.py                             Gated feather blend
├── stream_server.py                     Live browser view (MJPEG over HTTP)
├── recorder.py                          H.264 recording (fragmented MP4)
├── affinity.py                          CPU core pinning, native thread limits
├── profiling.py                         Per-stage timing
├── seprate_cam_test.py                  Single-camera undistortion check
├── camK_intrinsic.json                  Lens calibration per camera
└── camK_ov5647_pisp.json                libcamera tuning per camera
```

---

## Limitations

- Resolution is 620×480 per camera. Higher resolution roughly halves the frame rate on a Pi 5, so it is the trade-off for live video on this hardware.
- Startup needs a textured scene. A blank wall gives too few matches to estimate the camera rotations.
- Very close objects (well inside the overlap) can exceed what the mesh can correct without visible stretching.
- The CPU is the limit on a Pi 5 without GPU acceleration. Higher resolutions or more cameras need a board with hardware acceleration (e.g. a Jetson or an RK3588 class SoC).

---

## Author

**Pulkit Prajapati**, Embedded Systems Engineer (embedded Linux, firmware, PCB and edge vision)

[LinkedIn](https://www.linkedin.com/in/pulkit-prajapati-34703b34/) · [Upwork](https://www.upwork.com/freelancers/~0134b914c3ebb81483)
