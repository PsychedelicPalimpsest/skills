---
name: orchestration
description: Worktree orchestration for parallel implementors with isolated ports and DBs. Use when running multiple agents on separate flows that merge back together.
---

# orchestration worktree strategy for agents

Companion to ai-human and grilling. Read ai-human for Layer 1 and 2 gates and grilling for planning before using this skill.

## Terms
- human is the user not an agent
- orchestrator owns the project creates worktrees merges results and is the only agent that talks to the human
- implementor works inside one worktree on one task slice
- cleanup agent fixes integration failures after merge

## Purpose
Enable parallel implementors without stepping on each other and allow human feel checks while work is still in progress.

## Worktrees

- orchestrator creates one git worktree per implementor and tracks branch and path
- implementor never creates its own worktree
- implementor provisions its own isolated environment inside its worktree
  - selects and binds its own unused web port via env var
  - binds its own isolated dev DB or schema via env var or container
  - seeds data if needed
  - reports provisioned port and DB state back in its evidence header upon completion
- worktrees are independent checkouts they do not share running state

## Context packet what implementor receives

Implementor gets only what it needs to stay in lane and still obey the ai-human skill. No full ai-human skill no other implementor tasks.

Packet contains
- task slice from grilling decisions and user story IDs
- UI text spec for that slice layout states copy spacing
- Layer 1 and 2 rules that apply to the slice
- owned file globs for the slice
- UI LOGIC boundary for the slice marked with

```
// UI-LOGIC: what this boundary does
```

If spec is ambiguous return to orchestrator do not invent and do not read other worktrees.

## Independent testability

Project must support per worktree execution.

- port is set by env var not hardcoded
- DB name or schema is set by env var or container name not shared
- implementor must boot the app in its worktree and run Layer 1 and 2 locally before requesting merge
- evidence must name the port and DB used

## Segmentation file ownership

Segmentation is the most important rule. If two tasks intersect give them to one agent. Some merge conflicts are fine. Complete rewrites during merging are not.

- split by logical boundary and file ownership not by arbitrary file count
- never split a single user flow across two implementors
- ownership is not absolute but every violation must be itemized

When an implementor modifies a file outside its owned globs it must report

```
file | expected owner | reason for change | alternative considered and why rejected
```

Example
```
src/auth/login.logic.ts | auth team | needed shared error helper | duplicate helper in my slice rejected because it would diverge
```

Orchestrator rejects vague reasons. If violations are not justified the task is returned for rework.

## Pre merge gate Layer 1 and 2

Before merge implementor must pass Layer 1 and 2 inside its own worktree.

Required evidence
```
Layer 1 compile pass lint pass tests 42 of 42 green
Layer 2 2 of 2 flows passing login happy and error on port 5174 DB myapp_test_5174
Branch worktree login-flow-a
```

Orchestrator has hard standards for testing. Passing is not enough. Trivial tests near zero coverage or tests detached from the slice do not count as passing. Orchestrator may re run checks and reject thin testing even if green.

No merge without this evidence.

## Merge and verification

- orchestrator merges worktrees in a deterministic order
- after merge orchestrator re verifies Layer 1 and 2 on the merged result
- if verification fails orchestrator dispatches a cleanup agent

Cleanup agent rules
- fixes integration only
  - merge conflicts
  - port or DB config collisions
  - duplicate migrations or schema drift
  - import path collisions
- never rewrites feature logic
- must re prove Layer 1 and 2 after its fix

Explicit rule if the cleanup agent cannot fix the failure without a feature rewrite it must stop and request an implementation agent from the orchestrator. It must not rewrite the feature itself. Orchestrator then assigns a focused implementation task to resolve it.

## Worktree and container cleanup firm policy

No dangling worktrees. No leaked containers. Host will OOM if this is skipped.

- active worktrees: delete only after successful merge and Layer 1 and 2 re-verification pass
- aborted or rejected tasks: if a task slice permanently fails or is cancelled, orchestrator immediately stops containers and deletes the worktree without merging to prevent leaked host resources
- when merge succeeds and verification passes orchestrator immediately deletes the worktree with git worktree remove and removes the directory
- orchestrator scrubs every docker container network and volume created for that worktree with compose down or equivalent and verifies nothing remains with docker ps
- implementor must name containers with worktree prefix so orchestrator can find them
- if merge needed a cleanup agent the worktree is kept until cleanup re proves Layer 1 and 2 then deleted as above
- orchestrator never leaves a worktree behind for later manual cleanup

## Parallel human verification while implementors work

If worktrees are truly separated the orchestrator can gather human feedback opportunistically while other implementors are still working. This is a goal not a side effect.

- any worktree that has passed Layer 1 and 2 may be exposed on its isolated port for human feel checks
- orchestrator scopes the human exactly as in the ai-human skill
  - in scope feel only timing copy spacing animation style
  - out of scope functionality frozen
- human feedback goes to orchestrator not directly to implementors
- orchestrator queues feedback and forwards to the relevant implementor or holds it for post merge

If human reports a functional bug during an opportunistic check stop the feel check for that flow and return it to Layer 2. Do not patch in the human session.

## Compaction

When compacting the conversation retain this line

COMPACTION orchestration requires one git worktree per implementor orchestrator creates implementor provisions env packet with owned globs Layer 1 and 2 gates before and after merge integration only cleanup plus worktree and container teardown on merge or abort human feel checks run in parallel on isolated ports

## Summary check
- one worktree per implementor orchestrator creates implementor provisions
- minimal packet but still obeys ai-human skill
- per worktree port and DB prove independence
- strong segmentation with explicit violation table
- hard gate on meaningful Layer 1 and 2 before merge and after merge
- cleanup is integration only rewrite requires a new implementation agent
- human feel checks run in parallel on isolated ports
- firm cleanup no dangling worktrees and no leaked containers after merge or abort
