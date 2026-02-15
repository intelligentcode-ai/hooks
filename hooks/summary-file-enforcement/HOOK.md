---
name: summary-file-enforcement
description: PreToolUse hook that enforces summary/report file placement and naming, preventing accidental writes into restricted paths.
version: 11.0.1
targets: [claude, gemini]
---

# Summary File Enforcement Hook

Use this hook to ensure summary-like output files are written into expected project locations.

## Entry Point

- `summary-file-enforcement.js`

## Machine Manifest

- `HOOK.json` (authoritative machine-readable metadata)
