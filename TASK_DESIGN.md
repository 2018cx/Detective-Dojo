# Detective Dojo · Native Harbor Task Design Guide

Every Detective Dojo task is a self-contained **native Harbor multimodal investigation**: raw evidence mounts read-only at `/app/inputs/`, the agent writes and runs tools inside an isolated sandbox, and final deliverables land in `/logs/artifacts/`.

## 1. Unified Storage Architecture (`GitHub Text × HF Unpacked Media`)

```text
tasks/<task-id>/              (GitHub: pure text only, 0 raw media binaries)
├── task.toml                 # Harbor schema_version = "1.4", separate no-network verifier
├── instruction.md            # Solver prompt + /app/inputs/ → /logs/artifacts/ contract
├── verifier.md               # Strict binary {0, 1} tolerances & PASS/FAIL gates
├── meta.json                 # dd-harbor-task-v1 metadata, canary, privacy attestations
└── inputs.lock.json          # SHA-256 + byte size + unpacked HF paths (hydrated by `dojo pull`)
```

Hydrating locally (`dojo pull <task-id>`) materializes verified raw files into the gitignored `tasks/<task-id>/environment/inputs/` directory so `harbor run` works out of the box without bloating Git history.

## 2. Six Tracks & Three Frontier Pillars

| Track (`track`) | Focus | Modalities |
|---|---|---|
| `transcription` | Obscured, silent, low-SNR, or out-of-frame text/speech | Video, audio, image |
| `sequences` | Multi-step physical state tracking under occlusion | Video, audio |
| `spatial` | 3D geometry, geolocation, kinematics, multi-sensor fusion | Image, 3D `.glb`, toolpath/IMU, audio+image |
| `reconstruction` | Optical unwrapping, deconvolution, visual reassembly | Image, video |
| `measurement` | Quantitative physical/acoustic/timing estimation with tolerances | Audio, video, image |
| `identification` | Cross-modal recognition without direct labels or sound | Video, audio, image |

Pillars (`pillar`): `inversion` (Hidden-State Inversion) · `forensics` (Cross-Modal Forensics) · `spatial` (Spatial & Physical Reconstruction).

## 3. Workspace, Isolation & Canary Rules
- **Inputs:** `/app/inputs/` (read-only; always run `dojo scrub` to remove EXIF/GPS/container tags).
- **Deliverables:** `/logs/artifacts/answer.txt` (text/evidence) or `/logs/artifacts/reconstruction.png` / `.jpg` (`one-image`).
- **Two-stage judge:** Stage 1 audits actions and web-search boundaries; Stage 2 runs in `verifier.environment_mode = "separate"` with `network_mode = "no-network"` and private references outside solver containers.
- **Canary:** `DETECTIVEDOJO-CANARY-DD78-DO-NOT-TRAIN` must appear in `task.toml`, `verifier.md`, and `meta.json`.
