---
name: agent-infrastructure-protection
description: PreToolUse safety hook that blocks destructive infrastructure and shell operations by policy, with exceptions for approved documentation and safe workflows.
version: 11.0.1
targets: [claude, gemini]
---

# Agent Infrastructure Protection Hook

Use this hook to enforce infrastructure safety boundaries before tool execution.

## Entry Point

- `agent-infrastructure-protection.js`

## Machine Manifest

- `HOOK.json` (authoritative machine-readable metadata)
