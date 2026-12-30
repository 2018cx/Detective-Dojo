---
name: detective-dojo
description: Unified Agent Skill for Detective Dojo — inspect local multimodal clues (video, image, audio, 3D, sensor logs), strip EXIF/GPS/container privacy metadata, scaffold runnable native Harbor tasks, validate contracts, upload unpacked media to Hugging Face (Detective-Dojo/community-media) with SHA-256 locks, and open pure-text GitHub Pull Requests. Activate when a user wants to contribute, scrub, validate, hydrate, or run a Detective Dojo task.
---

# Detective Dojo — Agent Skill

This Skill pairs with the lightweight zero-dependency `dojo` engine (`uv tool install git+https://github.com/Detective-Dojo/Detective-Dojo`).

## Storage Invariant
- **GitHub (`Detective-Dojo/Detective-Dojo`)** stores **pure text only**: native Harbor `task.toml`, `instruction.md`, `verifier.md`, `meta.json`, and `inputs.lock.json` (**zero binary media blobs in Git**).
- **Hugging Face (`Detective-Dojo/community-media`)** stores **unpacked per-task community clue media** (`community/<task-id>/...`), open to public Community Pull Requests (`create_pr=True`) with zero manual write-permission wait, and verified byte-for-byte via `inputs.lock.json` SHA-256 digests.

## Workflow — Contribute a New Task (`1 PR = 1 Native Harbor Task`)

1. **Inspect & Scrub Privacy Metadata First**
   - Run `dojo scrub --check-only <clue_path>` to flag embedded JPEG/PNG EXIF, GPS, or video/audio container tags.
   - Confirm with the user that frames and audio contain no unmasked faces, badges, addresses, license plates, or personal PII; mask visually if needed before packaging.
2. **Short Conversational Interview**
   - Infer modalities (`video`, `image`, `audio`, `model`, `toolpath`) and file count from the clues. Ask only for missing essentials: EN title, 1-sentence summary, exact solver prompt, strict binary `{0, 1}` verification tolerances, research policy (`offline` / `independent-web` / `independent-web-audited`), deliverable (`text` / `one-image` / `one-image-and-text` / `evidence-alternatives`), and contributor handle.
3. **Scaffold & Scrub**
   ```bash
   dojo new <clues> \
     --title "<EN title>" --track <track> --pillar <pillar> \
     --policy <policy> --deliverable <deliverable> \
     --summary "<One-sentence summary>" --instruction "<Full solver prompt>" \
     --verifier "<Strict binary PASS=1 vs FAIL=0 rules>" \
     --author "<Name (@github)>" --scrub --yes
   ```
   If private embargoed Ground Truth or reference media exists, seal it locally (`dojo vault ./tasks/<id> --gt "..."`) so only `private_bundle_sha256` enters `meta.json`.
4. **Validate (+ Optional Local Harbor Stress-Test)**
   ```bash
   dojo check ./tasks/<id> --strict-privacy
   dojo run ./tasks/<id>   # optional: verify frontier agents genuinely struggle
   ```
5. **Submit in One Command (Zero Size Math)**
   ```bash
   dojo submit ./tasks/<id> --dry-run   # preview HF upload + pure-text GitHub PR
   dojo submit ./tasks/<id>             # uploads unpacked media to HF PR on Detective-Dojo/community-media, locks SHA-256, opens GitHub PR
   ```

## Hard Rules
- Never commit raw binary clue files into Git (`inputs.lock.json` is the sole pointer).
- Never write private contact emails or embargoed ground truth into public PR files.
- Always preserve `canary = "DETECTIVEDOJO-CANARY-DD78-DO-NOT-TRAIN"`.
