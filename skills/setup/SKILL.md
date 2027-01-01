---
name: setup
description: Setup coding harnesses and make sure they have skills in this repo.
disable-model-invocation: true
---

Ensure the current machine is setup with all the AI harnesses I use and all have access to the skills in this repo. If already or partially set up, ensure they are all up to date and working.

## Harnesses
- claude
- codex
- copilot
- opencode

## Instructions

For each harness;
- Make sure the CLI variant of it is installed, and up to date.
- Disable any skill sync. provided by the harness.
- Disable any memory features provided by the harness.
- Turn off any automatic deletion of old sessions, so they are kept forever. For claude, set `"cleanupPeriodDays": 36500` in `~/.claude/settings.json` (the default is 30 days and `0` is rejected).
- Make sure that it's home skills directory is a symlink to this repo's skills directory.

If you can't find the repo where this skill lives, ask the user where to clone it if you can't find where the user's other repositories live.

The repository for this is: https://github.com/intelorca/ai

## T3

Make sure T3 code is installed and up to date and running as a service.
