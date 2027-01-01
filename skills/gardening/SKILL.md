---
name: gardening
description: 'Find out what is slowing agents down and make them faster. Use when the user says "gardening", "gardener time", "be a gardener", "spawn a gardener" or similar, or when a foreman notices its agents taking a long time to get things done.'
---

Make agents finish the same work sooner; don't do their work. For "spawn a gardener", give one sub agent this skill. Unless told otherwise, cover your foreman's agents, or without a foreman, every project with agents active in the last few days. Only one gardener at a time.

## Measure
- Check what is using the machine, what each running thread is doing or waiting for, session transcripts (e.g. `~/.claude/projects`, `~/.codex/sessions`), and build, queue and CI logs.
- Follow a few tasks from request to landing, counting review rounds and idle gaps.
- Rank by total time lost: duration x how often. Count each tool call ID once, as resumed sessions copy old calls, and merge overlapping calls.
- Before blaming a project's size, compare the same suite or build over time.

## Fix, biggest loss first
- **Tests**: be cutthroat. Keep a test only if you can name a realistic bug that no other kept test catches. Merge tests that share a setup: two tests become one with two assertions. Speed up what's left. Agents run affected tests while working, and the full suite once before landing.
- **Tools**: speed up slow calls and builds, shorten output, script what agents keep working out by hand.
- **Waiting**: wait on signals, not sleeps. Heavy jobs share one queue across projects, small jobs first.
- **Reviews**: one full review, then check only the fixes.
- **Code**: refactor what agents struggle with. Agents copy bad patterns, so lint against them, then clear them out.
- **Docs**: the code is the source of truth. Delete docs and comments that repeat it, narrate changes or describe finished plans. Keep the why, outside constraints, setup steps and end-user docs.
- **Clutter**: remove old worktrees, temp files and leftover processes, and fix what leaves them behind. First check for uncommitted changes, ignored files worth keeping, commits that exist nowhere else, and threads or processes using them. Never blanket prune or empty a temp folder.

Advice in AGENTS.md is the last resort. Work in your own worktree and land changes the project's usual way. Don't change shared scripts or caches in use, or files being edited. Ask before spending money or changing machine-wide settings or limits the user set.

## Steer and evaluate
Message agents that are slow, stuck or repeating themselves with a faster way to work, never a new goal. Ask their foreman to replace worn-out ones. If there is none, hand off yourself and tell the user.

You're not done when a fix lands. Watch the agents you steered and the next few tasks: keep what made them faster, undo what didn't, then report.

## Report
- Time lost, biggest first. Changes, with before and after times. Tests deleted or merged.
- Do we need more computers, or more or fewer agents? Give evidence. Agents need spare machine, quota and independent work. Computers only help if the machine is still maxed out once the waste is gone.
- Decisions for the user, with your recommendations.
