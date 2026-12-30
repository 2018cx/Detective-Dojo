# Community Native Harbor Tasks (`tasks/`)

Each community Pull Request contributes **exactly one pure-text native Harbor task folder** under `tasks/<track>-<slug>/`:

- `task.toml` — Native Harbor config (`schema_version = "1.4"`, `verifier.environment_mode = "separate"`)
- `instruction.md` — Solver prompt + `/app/inputs/` → `/logs/artifacts/` workspace contract
- `verifier.md` — Objective strict binary `{0, 1}` verification tolerances
- `meta.json` — `dd-harbor-task-v1` catalog metadata, canary, and privacy attestations
- `inputs.lock.json` — Exact clue filenames, byte sizes, SHA-256 digests, and unpacked Hugging Face paths (`Detective-Dojo/community-media`)

Zero raw media binaries are committed to Git. See [`EXAMPLE-acoustic-watch-rate/`](EXAMPLE-acoustic-watch-rate/) or install our Agent Skill (`npx skills add Detective-Dojo/Detective-Dojo`).
