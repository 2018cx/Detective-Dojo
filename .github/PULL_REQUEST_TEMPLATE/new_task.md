---
name: New Native Harbor Task
about: Submit 1 pure-text Native Harbor task (media SHA-256 locked via inputs.lock.json)
title: "[Task] <track>-<slug>: <short description>"
labels: task-submission
---

## Native Harbor Task Summary
- **Folder:** `tasks/<track>-<slug>/`
- **Track / Pillar:** `<track>` / `<pillar>`
- **Modalities & File Count:** e.g., `video (2 files)`
- **Research Policy / Deliverable:** `offline` / `text`
- **One-sentence public summary:**

## Unpacked Media (`inputs.lock.json`)
- [ ] All clue media uploaded unpacked to Hugging Face via `dojo submit` and SHA-256 locked in `inputs.lock.json` (0 binary files committed to Git)

## Frontier Self-Test
- **Models tested:**
- **Observed failure mode:**

## Mandatory Checklist (Enforced by `validate-task-pr.yml`)
- [ ] Exactly one task folder under `tasks/` with pure text files (`task.toml`, `instruction.md`, `verifier.md`, `meta.json`, `inputs.lock.json`)
- [ ] `task.toml` conforms to Harbor `schema_version = "1.4"` (`verifier.environment_mode = "separate"`, `network_mode = "no-network"`)
- [ ] `instruction.md` includes `/app/inputs/` and `/logs/artifacts/`
- [ ] `verifier.md` specifies objective strict binary `{0, 1}` rules
- [ ] Privacy verified (`dojo scrub` + frame-by-frame PII inspection) and canary intact
