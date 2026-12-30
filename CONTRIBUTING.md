# Contributing to Detective Dojo (`1 PR = 1 Native Harbor Task`)

Detective Dojo enforces a single unified storage contract across all official and community tasks:

- **GitHub (`Detective-Dojo/Detective-Dojo`)** stores **pure text only** (`task.toml`, `instruction.md`, `verifier.md`, `meta.json`, `inputs.lock.json`) — zero raw media blobs in Git.
- **Hugging Face (`Detective-Dojo/community-media`)** stores **unpacked per-task community clue media** (`community/<task-id>/<file>`), open to public Community Pull Requests with no manual permission wait and referenced by exact SHA-256 in `inputs.lock.json`.

You never need to manually split files by size or edit boilerplate. Install `dojo` or the Agent Skill and run one flow.

## Option A · Agent Skill (Claude Code · Codex · Antigravity · Cursor)

```sh
npx skills add Detective-Dojo/Detective-Dojo
```

Ask your agent: *"Use `detective-dojo` to scrub `./my_clues/`, scaffold a native Harbor task, validate it, and submit a PR."*

## Option B · Unified CLI (`dojo`, Python 3.11+ · zero deps)

```sh
uv tool install git+https://github.com/Detective-Dojo/Detective-Dojo

# 1. Strip EXIF/GPS/container metadata & scaffold native Harbor task
dojo new ./my_clues --scrub

# 2. Validate Harbor schema, workspace contract & privacy cleanliness
dojo check ./tasks/<task-id> --strict-privacy

# 3. Upload unpacked media to HF PR, lock SHA-256 in inputs.lock.json & open pure-text GitHub PR
dojo submit ./tasks/<task-id>
```

## Privacy, Verification & Attribution

- **Privacy:** `dojo scrub` strips JPEG/PNG EXIF/GPS/XMP and lossless video/audio container tags; also inspect frames/audio visually for unmasked faces, badges, addresses, or license plates.
- **Private Ground Truth:** Run `dojo vault ./tasks/<task-id> --gt "..."` to seal embargoed answers locally and write only `private_bundle_sha256` into `meta.json`.
- **Binary Scoring:** `verifier.md` must define objective `CLEAN PASS = 1` vs `FAIL = 0` criteria runnable in an isolated Stage 2 verifier.
- **Credit:** Merged tasks preserve full Git contributor history and are eligible for benchmark credit and co-authorship consideration.
