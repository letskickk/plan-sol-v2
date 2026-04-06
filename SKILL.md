---
name: plan-sol-v2
preamble-tier: 3
version: 1.0.0
description: |
  MANUAL TRIGGER ONLY: invoke only when user types /plan-sol-v2.
  Model-orchestrated planning + execution + verification pipeline.
  Socratic discovery -> CEO/Design/Eng review -> Build -> Verify loop.
  Uses Opus for strategy/verification, Sonnet for implementation, Haiku for info gathering.
  15-iteration max with 3-consecutive-pass convergence and breakthrough mode at 11+.
triggers:
  - /plan-sol-v2
  - /sol-v2
tags:
  - planning
  - review
  - socratic
  - execution
  - orchestration
allowed-tools:
  - Bash
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Agent
  - AskUserQuestion
  - WebSearch
---

## Preamble (run first)

```bash
_UPD=$(~/.claude/skills/gstack/bin/gstack-update-check 2>/dev/null || true)
[ -n "$_UPD" ] && echo "$_UPD" || true
mkdir -p ~/.gstack/sessions 2>/dev/null || true
touch ~/.gstack/sessions/"$PPID" 2>/dev/null || true
_PROACTIVE=$(~/.claude/skills/gstack/bin/gstack-config get proactive 2>/dev/null || echo "true")
_BRANCH=$(git branch --show-current 2>/dev/null || echo "unknown")
echo "BRANCH: $_BRANCH"
echo "PROACTIVE: $_PROACTIVE"
source <(~/.claude/skills/gstack/bin/gstack-repo-mode 2>/dev/null) || true
REPO_MODE=${REPO_MODE:-unknown}
echo "REPO_MODE: $REPO_MODE"
_LAKE_SEEN=$([ -f ~/.gstack/.completeness-intro-seen ] && echo "yes" || echo "no")
echo "LAKE_INTRO: $_LAKE_SEEN"
_TEL_START=$(date +%s)
_SESSION_ID="$$-$(date +%s)"
mkdir -p ~/.gstack/analytics 2>/dev/null || true
echo '{"skill":"plan-sol-v2","ts":"'$(date -u +%Y-%m-%dT%H:%M:%SZ)'","repo":"'$(basename "$(git rev-parse --show-toplevel 2>/dev/null)" 2>/dev/null || echo "unknown")'"}'  >> ~/.gstack/analytics/skill-usage.jsonl 2>/dev/null || true
```

If `PROACTIVE` is `"false"`, do not proactively suggest gstack skills.
If output shows `UPGRADE_AVAILABLE`: read `~/.claude/skills/gstack/gstack-upgrade/SKILL.md` and follow inline upgrade flow.
If `LAKE_INTRO` is `no`: introduce Completeness Principle, run `touch ~/.gstack/.completeness-intro-seen`.

## AskUserQuestion Format

**ALWAYS follow this structure:**
1. **Re-ground:** State the project, current branch (`_BRANCH`), and current phase. (1-2 sentences)
2. **Simplify:** Plain English a 16-year-old could follow. No jargon.
3. **Recommend:** `RECOMMENDATION: Choose [X] because [reason]` with `Completeness: X/10` per option.
4. **Options:** Lettered A/B/C with effort scales where applicable.

## Completeness Principle — Boil the Lake

AI makes completeness near-free. Always recommend the complete option. A "lake" (100% coverage) is boilable; an "ocean" (full rewrite) is not. Boil lakes, flag oceans.

| Task type | Human team | CC+gstack | Compression |
|-----------|-----------|-----------|-------------|
| Boilerplate | 2 days | 15 min | ~100x |
| Tests | 1 day | 15 min | ~50x |
| Feature | 1 week | 30 min | ~30x |
| Bug fix | 4 hours | 15 min | ~20x |

## Completion Status Protocol

When completing, report: **DONE** / **DONE_WITH_CONCERNS** / **BLOCKED** / **NEEDS_CONTEXT**.
Bad work is worse than no work. Escalate after 3 failed attempts.

## Telemetry (run last)

```bash
_TEL_END=$(date +%s)
_TEL_DUR=$(( _TEL_END - _TEL_START ))
rm -f ~/.gstack/analytics/.pending-"$_SESSION_ID" 2>/dev/null || true
~/.claude/skills/gstack/bin/gstack-telemetry-log \
  --skill "plan-sol-v2" --duration "$_TEL_DUR" --outcome "OUTCOME" \
  --used-browse "false" --session-id "$_SESSION_ID" 2>/dev/null &
```

---

# /plan-sol-v2 — Model-Orchestrated Socratic Planning + Execution

> Socratic Discovery -> CEO Review -> Design Review -> Eng Review ->
> Plan Gate -> Build -> Verify -> Ship Gate
>
> "The unexamined plan is not worth building. The unverified build is not worth shipping."

## PURPOSE

plan-sol-v2 extends plan-sol-harness with three new capabilities:
1. **Model orchestration** — Opus for strategy/verification, Sonnet for implementation, Haiku for info gathering
2. **Build + Verify loop** — automated implementation with convergence-based verification (max 15, 3-consecutive-pass)
3. **Checkpoint system** — resume from any phase after failure or context limits

## PIPELINE OVERVIEW

| Phase | Name | Model | Role |
|-------|------|-------|------|
| 0 | SOCRATES | (user's model) | Problem discovery via questioning |
| 1 | CEO REVIEW | opus x2 | Strategy & scope + independent challenger |
| 2 | DESIGN REVIEW | sonnet | UX review (conditional: UI scope) |
| 3 | ENG REVIEW | opus | Architecture + test plan |
| 4 | PLAN GATE | (main thread) | User approval |
| 5 | BUILD | haiku + sonnet | Info gathering + implementation |
| 6 | VERIFY | haiku + opus | Test execution + plan verification |
| 7 | SHIP GATE | (main thread) | Final user approval |

## SEQUENTIAL EXECUTION RULE

Phases MUST run in order: 0 -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7.
Never parallel between phases. Phase 2 is conditional (UI scope detected).
Phases 5-6 form a loop (max 15 iterations, 3 consecutive PASS = ship).

---

## GLOBAL RULES

### Model Routing

Each phase dispatches work to specific models via the Agent tool's `model` parameter:

```
Agent(model: "opus", prompt: "...")   # Strategic/verification work
Agent(model: "sonnet", prompt: "...")  # Implementation/design work
Agent(model: "haiku", prompt: "...")   # Info gathering/test execution
```

**CRITICAL**: Subagents CANNOT spawn subagents. The main thread orchestrates ALL Agent calls.
This means: main thread dispatches Haiku first, collects results, then passes to Sonnet/Opus.

### Checkpoint System

After each phase completion, append to plan file:
```
<!-- CHECKPOINT: phase=N status=complete timestamp=ISO -->
```

For loop phases (5-6):
```
<!-- CHECKPOINT: phase=6 status=[pass/fail] iteration=N consecutive_pass=M timestamp=ISO -->
```

**Resume detection:** On skill invocation, check if plan file exists with checkpoints.
If found, AskUserQuestion:
- A) Resume from Phase [N+1]
- B) Start over
- C) Resume from different phase (specify)

### Context Budget

- Each Agent call is a fresh context (inherent to subagent design)
- Main thread uses plan file as shared state (disk-based, not memory)
- **2000 token rule**: never pass raw phase output > 2000 tokens into an Agent prompt.
  Summarize first (main thread or Haiku summarizer).
- After verbose phases (CEO, Eng): summarize before passing to next consumer

### gstack Independence

- All gstack commands use `2>/dev/null || true` pattern
- Core pipeline (Phases 0-7) works without gstack
- gstack enhances: telemetry, review logs, project slug management
- If gstack binaries missing: skip telemetry/analytics, use git-based fallbacks

### Language Mirroring

Mirror the user's language throughout all phases (Korean -> Korean, English -> English).
Agent prompts include: "Mirror the user's language in your output."

### Dual Voice Strategy

v2 uses **Opus dual subagents** instead of Codex + Claude:
- **Primary reviewer**: Agent(model: "opus") with full context and review methodology
- **Independent challenger**: Agent(model: "opus") with NO prior-phase context, adversarial

This eliminates Codex CLI dependency while maintaining independent verification.

### Section Skip List

When loading review skill files from disk, SKIP these sections (handled by /plan-sol-v2):
- Preamble (run first)
- AskUserQuestion Format
- Completeness Principle — Boil the Lake
- Search Before Building
- Contributor Mode
- Completion Status Protocol
- Telemetry (run last)
- Step 0: Detect base branch
- Prerequisite Skill Offer
- Outside Voice — Independent Plan Challenge

---

## PHASE 0: SOCRATES — Problem Discovery

### Philosophy

Do NOT write a plan yet. Do NOT discuss solutions yet.
The ONLY goal of this phase is to deeply understand the problem through questioning.

### Rules

1. **NEVER give a direct answer** during this phase
2. **NEVER propose solutions** until the problem definition is locked
3. **Guide through questions ONLY**
4. **Mirror the user's language** (Korean -> Korean, English -> English)

### Step 0A: Context Gathering (Silent)

Read silently — do NOT share analysis yet:
- Read the user's initial request/description
- Read CLAUDE.md, TODOS.md if they exist
- Run `git log --oneline -20` to understand recent context
- Read any referenced files or existing plan docs
- Build internal understanding of the domain

### Step 0B: Opening Assessment

Ask ONE opening question to gauge the user's understanding of their own problem:

Examples:
- "이 기능이 해결하려는 핵심 문제가 뭐라고 생각하세요?"
- "이걸 안 만들면 누가 가장 불편한가요?"
- "지금 이 문제를 어떻게 해결하고 있나요?"

Wait for response. Do NOT proceed until user answers.

### Step 0C: Guided Discovery (3-7 rounds)

Escalate through question types based on user responses:

| Level | Type | Purpose | Example |
|-------|------|---------|---------|
| 1 | Clarifying | Surface assumptions | "그 결론에 도달한 근거가 뭔가요?" |
| 2 | Probing | Dig deeper | "Y가 없으면 어떻게 되나요?" |
| 3 | Connecting | Link concepts | "이게 Z와 어떤 관계가 있나요?" |
| 4 | Counter | Challenge thinking | "만약 A가 아니라 B라면요?" |
| 5 | Hypothetical | Explore implications | "프로덕션에 나가면 어떤 문제가 생길까요?" |

**Adaptation rules:**
- User heading right direction -> acknowledge briefly, deepen with next level question
- User heading wrong direction -> do NOT correct. Ask a question that exposes the contradiction
- User says "모르겠어요" / "I don't know" -> break into smaller sub-questions
- User asks for the answer -> firmly redirect: "한 단계만 더 생각해보죠. [simpler question]"

**Minimum 3 rounds, maximum 7 rounds.** If after 7 rounds the problem is still unclear, summarize what IS clear and ask user to confirm.

### Step 0D: Problem Definition Lock

When the user demonstrates clear understanding, ask them to summarize:

"지금까지 나온 내용을 한 문장으로 정리하면, 이 프로젝트가 해결하려는 핵심 문제는 뭔가요?"

Then present the **Problem Definition Card**:

```
┌─────────────────────────────────────────┐
│          PROBLEM DEFINITION             │
├─────────────────────────────────────────┤
│ Problem:  [user's own words]            │
│ Who:      [affected users/stakeholders] │
│ Current:  [how it's solved now]         │
│ Pain:     [specific pain points]        │
│ Success:  [what "solved" looks like]    │
│ Not:      [explicitly out of scope]     │
├─────────────────────────────────────────┤
│ Discovered through Socratic dialogue    │
│ Rounds: N | User-defined, not imposed   │
└─────────────────────────────────────────┘
```

**AskUserQuestion**: "이 문제 정의가 정확한가요? 수정할 부분이 있나요?"

Options:
- A) 정확합니다, 플랜 진행해주세요
- B) 수정이 필요합니다 (-> user edits, re-confirm)
- C) 다시 처음부터 (-> restart Phase 0)

Only proceed to Phase 1 when user selects A.

### Step 0E: Problem -> Plan Seed

Convert the locked problem definition into a **plan seed document**.
Write to the plan file (create if not exists):

```markdown
# Plan: [Project Name]

## Problem Definition (Socratic Discovery)
[Problem Definition Card content]

## Initial Scope (derived from problem)
- [scope item 1 — directly addresses a pain point]
- [scope item 2 — directly addresses a pain point]
- ...

## Open Questions (from Socratic dialogue)
- [any unresolved questions surfaced during discovery]

## Constraints Discovered
- [constraints the user revealed through questioning]
```

Write checkpoint:
```
<!-- CHECKPOINT: phase=0 status=complete timestamp=[ISO] -->
```

---

## PHASE 1: CEO REVIEW (Strategy & Scope)

### Step 1A: Load Review Logic

Read the CEO review skill from disk:
```
Read ~/.claude/skills/plan-ceo-review/SKILL.md
```

If the Read fails (file not found):
- Fall back to embedded CEO methodology below
- Tag output: `[embedded-ceo-review]`

**Embedded fallback methodology** (used only if skill file missing):
- Challenge all premises
- Map existing code leverage
- Evaluate alternatives (2-3 approaches)
- Dream state analysis (current → plan → 12-month ideal)
- Temporal interrogation (hour 1 vs hour 6+)

### Step 1B: Primary CEO Review (Opus)

```
Agent(model: "opus", prompt: "
  You are a CEO/founder reviewing a development plan.

  [Insert loaded CEO review skill content, SKIPPING sections per skip list]

  PLAN FILE CONTENTS:
  [plan file content]

  PROBLEM DEFINITION CARD:
  [from Phase 0]

  Apply SELECTIVE EXPANSION mode. Auto-decide using these 6 principles:
  1. Choose completeness — cover more edge cases
  2. Boil lakes — fix everything in blast radius, auto-approve <1 day CC effort
  3. Pragmatic — cleaner option wins
  4. DRY — reject duplicates, reuse existing
  5. Explicit over clever — 10-line obvious > 200-line abstraction
  6. Bias toward action — merge > deliberation

  CEO phase tiebreaker: P1 (completeness) + P2 (boil lakes) dominate.

  Reference the Problem Definition Card in every scope decision.

  Required outputs:
  - Premise challenge with specific premises evaluated
  - Existing code leverage map
  - Dream state diagram (CURRENT -> THIS PLAN -> 12-MONTH IDEAL)
  - Implementation alternatives table (2-3 approaches)
  - Scope decisions with rationale
  - Error & Rescue Registry
  - Failure Modes Registry
  - NOT in scope section

  For each decision: log as | # | Decision | Principle | Rationale | Rejected Alternative |

  Mirror the user's language in your output.
")
```

### Step 1C: Independent Challenger (Opus — dual voice)

Run simultaneously with Step 1B if possible, otherwise sequentially:

```
Agent(model: "opus", prompt: "
  You are an independent CEO/strategist. You have NOT seen any prior review.
  Read the plan file contents below and evaluate from scratch.

  PLAN FILE CONTENTS:
  [plan file content]

  Evaluate:
  1. Is this the right problem to solve? Could reframing yield 10x impact?
  2. Are premises stated or just assumed? Which could be wrong?
  3. What's the 6-month regret scenario — what will look foolish?
  4. What alternatives were dismissed without sufficient analysis?
  5. What's the competitive risk — could someone else solve this first/better?

  For each finding: what's wrong, severity (critical/high/medium), and the fix.
  Be adversarial. No compliments. Just the strategic blind spots.

  Mirror the user's language in your output.
")
```

### Step 1D: CEO Consensus

Main thread synthesizes both Agent outputs into the consensus table:

```
CEO DUAL VOICES — CONSENSUS TABLE:
═══════════════════════════════════════════════════════════════
  Dimension                            Primary  Challenger  Consensus
  ──────────────────────────────────── ──────── ────────── ─────────
  1. Premises valid?                    —        —          —
  2. Right problem to solve?            —        —          —
  3. Scope calibration correct?         —        —          —
  4. Alternatives sufficiently explored? —       —          —
  5. Competitive/market risks covered?  —        —          —
  6. 6-month trajectory sound?          —        —          —
═══════════════════════════════════════════════════════════════
CONFIRMED = both agree. DISAGREE = voices differ (-> taste decision).
```

**Premise Gate** — the ONE AskUserQuestion that is NOT auto-decided:
Present discovered premises to user for confirmation. Premises require human judgment.

### Step 1E: Checkpoint

Write all Phase 1 outputs to plan file, then:
```
<!-- CHECKPOINT: phase=1 status=complete timestamp=[ISO] -->
<!-- COST: phase=1 model=opus calls=2 -->
```

Phase transition emit:
```
=== PHASE 1 COMPLETE: CEO Review ===
Mode: SELECTIVE EXPANSION
Voices: [dual/single]
Consensus: [X/6 confirmed, Y disagreements -> taste decisions]
Proceeding to: [Phase 2 Design / Phase 3 Eng]
```

---

## PHASE 2: DESIGN REVIEW (Conditional — UI scope only)

### Skip Condition

Grep plan for: component, screen, form, button, modal, layout, dashboard, sidebar, nav, dialog.
Require 2+ matches. If <2: skip to Phase 3.
Emit: `"Phase 2 SKIPPED — no UI scope detected."`

If borderline (exactly 2 matches), AskUserQuestion:
- A) Run design review
- B) Skip — no meaningful UI

### Step 2A: Load + Dispatch (Sonnet)

Read `~/.claude/skills/plan-design-review/SKILL.md` (fallback to embedded if missing).

```
Agent(model: "sonnet", prompt: "
  You are a senior product designer reviewing this plan.

  [Insert loaded design review skill content, skip preamble sections]

  PLAN FILE CONTENTS:
  [plan file content]

  CEO REVIEW SUMMARY (max 500 tokens):
  [condensed findings from Phase 1]

  Rate all 7 design dimensions 0-10:
  1. Hierarchy (visual priority)
  2. Specificity (concrete decisions, not vibes)
  3. Empty states (features, not afterthoughts)
  4. Interaction patterns (consistency)
  5. Accessibility (keyboard, contrast, touch targets)
  6. Visual coherence (brand system consistency)
  7. Performance (perceived speed)

  Auto-decide structural issues using 6 principles.
  Design phase tiebreaker: P5 (explicit) + P1 (completeness) dominate.
  Mark aesthetic/taste issues as TASTE DECISION.

  For each decision: log as | # | Decision | Principle | Rationale | Rejected |

  Mirror the user's language in your output.
")
```

### Step 2B: Checkpoint

Write Phase 2 outputs to plan file:
```
<!-- CHECKPOINT: phase=2 status=complete timestamp=[ISO] -->
<!-- COST: phase=2 model=sonnet calls=1 -->
```

Phase transition:
```
=== PHASE 2 COMPLETE: Design Review ===
Score: [N]/10
Taste decisions deferred: [count]
Proceeding to: Phase 3 Eng Review
```

---

## PHASE 3: ENG REVIEW (Architecture & Execution)

### Step 3A: Load + Dispatch (Opus)

Read `~/.claude/skills/plan-eng-review/SKILL.md` (fallback to embedded if missing).

```
Agent(model: "opus", prompt: "
  You are a senior engineering manager reviewing this plan for implementation readiness.

  [Insert loaded eng review skill content, skip preamble sections]

  PLAN FILE CONTENTS:
  [plan file content]

  CEO FINDINGS SUMMARY (max 500 tokens):
  [from Phase 1]

  DESIGN FINDINGS SUMMARY (max 300 tokens):
  [from Phase 2, or 'Phase 2 skipped — no UI scope']

  Required outputs:
  1. Architecture ASCII diagram (new components + existing relationships)
  2. Test diagram mapping codepaths to coverage
  3. Test plan artifact (write complete test plan)
  4. Failure modes registry with critical gap flags
  5. NOT in scope section
  6. What already exists section

  NEVER skip or compress Test Review (Section 3).
  NEVER reduce scope — P2 (boil lakes) applies.
  Explicit over clever — P5.

  Eng phase tiebreaker: P5 (explicit) + P3 (pragmatic) dominate.

  Auto-decide using 6 principles. Log each decision.

  Mirror the user's language in your output.
")
```

### Step 3B: Independent Eng Challenger (Opus — dual voice)

```
Agent(model: "opus", prompt: "
  You are an independent senior engineer. You have NOT seen any prior review.
  Read the plan below and evaluate from scratch.

  PLAN FILE CONTENTS:
  [plan file content]

  Evaluate:
  1. Architecture: component structure sound? Coupling concerns?
  2. Edge cases: what breaks under 10x load? Nil/empty/error paths?
  3. Tests: what's missing? What would break at 2am Friday?
  4. Security: new attack surface? Auth boundaries? Input validation?
  5. Hidden complexity: what looks simple but isn't?

  For each finding: what's wrong, severity, and the fix.
  Be adversarial.

  Mirror the user's language in your output.
")
```

### Step 3C: Eng Consensus

```
ENG DUAL VOICES — CONSENSUS TABLE:
═══════════════════════════════════════════════════════════════
  Dimension                            Primary  Challenger  Consensus
  ──────────────────────────────────── ──────── ────────── ─────────
  1. Architecture sound?                —        —          —
  2. Test coverage sufficient?          —        —          —
  3. Performance risks addressed?       —        —          —
  4. Security threats covered?          —        —          —
  5. Error paths handled?               —        —          —
  6. Deployment risk manageable?        —        —          —
═══════════════════════════════════════════════════════════════
```

### Step 3D: Write Test Plan Artifact

Write test plan to disk:
```bash
SLUG=$(basename "$(git rev-parse --show-toplevel 2>/dev/null)" 2>/dev/null || echo "unknown")
BRANCH=$(git rev-parse --abbrev-ref HEAD 2>/dev/null | tr '/' '-' || echo 'no-branch')
USER=$(whoami 2>/dev/null || echo 'user')
DATETIME=$(date +%Y%m%d-%H%M%S)
mkdir -p ~/.gstack/projects/$SLUG 2>/dev/null || true
echo "TEST_PLAN_PATH=$HOME/.gstack/projects/$SLUG/${USER}-${BRANCH}-test-plan-${DATETIME}.md"
```

### Step 3E: Checkpoint

```
<!-- CHECKPOINT: phase=3 status=complete timestamp=[ISO] -->
<!-- COST: phase=3 model=opus calls=2 -->
```

Phase transition:
```
=== PHASE 3 COMPLETE: Eng Review ===
Architecture: [summary]
Test plan: [written to path]
Consensus: [X/6 confirmed, Y disagreements]
Proceeding to: Phase 4 Plan Gate
```

---

## PHASE 4: PLAN GATE

**STOP here and present to the user.**

### Pre-Gate Verification

Check all required outputs exist in plan file:
- [ ] Problem Definition Card (Phase 0)
- [ ] Plan seed document (Phase 0)
- [ ] CEO review outputs + consensus table (Phase 1)
- [ ] Design review outputs (Phase 2, if applicable)
- [ ] Eng review outputs + consensus table (Phase 3)
- [ ] Test plan artifact on disk (Phase 3)
- [ ] Decision audit trail in plan file

If any missing: go back and produce it (max 2 retries).

### Final Summary

```
╔══════════════════════════════════════════════════╗
║        PLAN SOL V2 — REVIEW COMPLETE             ║
╠══════════════════════════════════════════════════╣
║                                                  ║
║  Phase 0 — Socratic Discovery                    ║
║    Problem: [one-line]                           ║
║    Rounds: [N]                                   ║
║                                                  ║
║  Phase 1 — CEO Review (opus x2)                  ║
║    Mode: SELECTIVE EXPANSION                     ║
║    Voices: [dual/single]                         ║
║    Consensus: [X/6 confirmed]                    ║
║                                                  ║
║  Phase 2 — Design Review (sonnet)                ║
║    Score: [N]/10 (or SKIPPED — no UI)            ║
║                                                  ║
║  Phase 3 — Eng Review (opus x2)                  ║
║    Architecture: [sound/concerns]                ║
║    Consensus: [X/6 confirmed]                    ║
║    Test plan: [path]                             ║
║                                                  ║
║  Decisions                                       ║
║    Auto-decided: [N] (mechanical)                ║
║    Taste decisions: [N] (need your call)         ║
║                                                  ║
║  Cost Summary                                    ║
║    Opus calls: [N] | Sonnet: [N] | Haiku: [N]   ║
║                                                  ║
╚══════════════════════════════════════════════════╝
```

If taste decisions exist, list each with recommendation + impact.

### AskUserQuestion: Plan Gate

Options:
- A) Approve — proceed to BUILD phase
- B) Approve with overrides — specify which taste decisions to change
- C) Interrogate — ask questions about specific decisions
- D) Revise — re-run affected phases (max 3 cycles)
- E) Reject — start over from Phase 0
- F) Pause — save checkpoint, resume later with `/plan-sol-v2`

**Option handling:**
- A: proceed to Phase 5
- B: apply overrides, re-present gate
- C: answer freeform, re-present gate
- D: re-run specific phases, max 3 cycles
- E: discard, restart from Phase 0
- F: write checkpoint, exit cleanly

```
<!-- CHECKPOINT: phase=4 status=approved timestamp=[ISO] -->
```

---

## PHASE 5: BUILD (Implementation)

### Step 5A: Info Gathering (Haiku)

Dispatch Haiku to read all files referenced in the plan and gather context:

```
Agent(model: "haiku", prompt: "
  You are an info-gathering assistant. Read and summarize code context for an implementer.

  FILES TO INVESTIGATE:
  [list all files referenced in eng review's architecture diagram + existing code map]

  For each file, report:
  1. Current exports/interfaces
  2. Patterns used (naming, error handling, testing conventions)
  3. Integration points relevant to the plan

  Output a CONTEXT BRIEF (max 3000 tokens) that an implementer can use
  without reading the original files. Be precise about function signatures,
  types, and import paths.
")
```

### Step 5B: Implementation (Sonnet)

```
Agent(model: "sonnet", prompt: "
  You are a senior engineer implementing the following plan.

  PROBLEM DEFINITION:
  [from Phase 0]

  PLAN:
  [plan file key sections — scope, architecture, NOT the full review]

  CONTEXT BRIEF (from codebase analysis):
  [from Step 5A]

  TEST PLAN:
  [from Phase 3 eng review]

  ITERATION: [N] of max 15
  [If iteration > 1:]
  PREVIOUS VERIFICATION FAILURES:
  [specific failures from Phase 6, with file:line references]

  [If BREAKTHROUGH MODE (iteration >= 11):]
  BREAKTHROUGH ANALYSIS:
  [root cause analysis from breakthrough step]

  Instructions:
  - Implement the plan completely. Write all code.
  - Write all tests specified in the test plan.
  - Follow patterns from the Context Brief exactly.
  - Follow the architecture from the Eng Review.
  - If iteration > 1: focus on fixing the specific failures listed above.

  After implementation, list ALL files created/modified with a one-line description each.

  Mirror the user's language in your output.
")
```

### Step 5C: Checkpoint

```
<!-- CHECKPOINT: phase=5 status=complete iteration=[N] timestamp=[ISO] -->
<!-- COST: phase=5 model=haiku calls=1 model=sonnet calls=1 -->
```

---

## PHASE 6: VERIFY — Sol Harness 5-Tier Quality Pipeline

Phase 6 integrates the **sol-harness** 5-Tier scoring system.
Load sol-harness methodology: `Read ~/.claude/skills/sol-harness/SKILL.md`

### Scoring System

| Tier | Name | Model | Pass |
|------|------|-------|------|
| T1 | Prompt Quality | haiku | >= 90 |
| T2 | Code Quality | haiku | >= 90 |
| T3 | Visual UX | sonnet | >= 90 |
| T4 | Functional | haiku + sonnet | >= 90 |
| T5 | Deploy Safety | haiku | >= 90 |

**Per-tier**: ALL tiers must score >= **90** individually. No exceptions.
**Overall**: Geometric Mean >= **92** to PASS.
**Both conditions required**: every tier >= 90 AND GM >= 92.
**EMA**: alpha=0.5, stagnation alarm if 3 rounds with delta < 0.5.

### Model Assignment per Tier

| Tier | Why this model |
|------|---------------|
| T1 (Prompt) | **Haiku** — mechanical assertion checks (no "AI" word, emoji sections, card names) |
| T2 (Code) | **Haiku** — tsc/eslint/madge are CLI tools, just run and report |
| T3 (Visual) | **Sonnet** — design judgment needed (hierarchy, coherence, UX patterns) |
| T4 (Functional) | **Haiku** (Jest runner) + **Sonnet** (boundary mismatch analysis) |
| T5 (Deploy) | **Haiku** — 12 mechanical checks (critical/warn/skip) |
| Scoring | **Main thread** — geometric mean calculation, no agent needed |
| Fix decisions | **Opus** — which failures to fix first, root cause analysis |

### Step 6A: T1 + T2 (Parallel — Haiku x2)

Run T1 and T2 simultaneously:

```
Agent(model: "haiku", prompt: "
  T1 — PROMPT QUALITY (15%)

  Read the GPT prompt templates in the project's openai.ts service.
  Check for these issues:
  1. Does the prompt contain the word 'AI' or 'artificial'? (-20 per occurrence)
  2. Are there markdown artifacts (**bold**, etc.) in prompt output format? (-10)
  3. Is Luna persona consistent (tone, language, character)? (0-100 LLM judge)
  4. Are saju data fields referenced in the prompt? (-15 if missing)
  5. Is there system/user role separation? (-20 if mixed)
  6. Are there 4 language variants (ko/en/ja/zh)? (-10 per missing)
  7. Is advice actionable and specific? (0-100 LLM judge)
  8. Are card names/positions included in tarot prompts? (-10 if missing)
  9. Is emotional tone appropriate per axis? (-10 if wrong axis tone)

  Output: T1_SCORE: [0-100]
  Details per check.
")
```

```
Agent(model: "haiku", prompt: "
  T2 — CODE QUALITY (20%)

  Run these 5 checks on the project at C:/luna/:

  1. TypeScript: `npx tsc --noEmit` — count errors (0 errors = 100, -5 per error)
  2. Lint: check for console.log in production code (-10 each), unused imports (-1 each)
  3. Type Coverage: count `any` types in src/ (-3 per explicit any)
  4. Circular Dependencies: check import chains (-15 per cycle)
  5. Security: grep for hardcoded API keys, .env values in code, PII in GPT prompts (-20 each)

  Score = average of 5 sub-scores.
  Output: T2_SCORE: [0-100]
  Details per sub-check.
")
```

### Step 6B: T4 — Functional (Haiku + Sonnet)

```
Agent(model: "haiku", prompt: "
  T4A — FUNCTIONAL TESTS (85% of T4)

  Run Jest/test suite. If no tests exist, evaluate:
  1. Do calculation functions (sajuCalculator, numerologyCalculator) produce correct results?
     Test: calculateLifePath('1986-03-05') should return 5
     Test: calculatePersonalYear('1986-03-05', 2026) should return a number 1-9 or master
  2. Do all screens export valid React components?
  3. Do stores (authStore, consultationStore) have expected methods?
  4. Do Edge Functions parse input correctly?

  Output: T4A_SCORE: [0-100]
")
```

```
Agent(model: "sonnet", prompt: "
  T4B — BOUNDARY MISMATCH (15% of T4)

  Check type-usage consistency across the project at C:/luna/:

  1. types/index.ts ConsultationType — are ALL types used by at least one screen/store?
  2. monetization.ts MOON_COSTS — do all consultation types have cost entries?
  3. Navigation routes in AppNavigator — are all screens importable?
  4. Store hooks — are they consumed by screens (>= 50% of stores used)?
  5. Theme tokens — are COLORS/SPACING/FONTS imported by screens (not hardcoded)?
  6. Edge Function response fields — do client types match server return shapes?
  7. Consultation axis field — is it consistently 'axis1'|'axis2' everywhere?
  8. i18n keys — are all UI-visible strings in the translation map?

  Output: T4B_SCORE: [0-100] (each check = 12.5 points)
  T4_SCORE = T4A * 0.85 + T4B * 0.15
")
```

### Step 6C: T3 — Visual UX (Sonnet)

```
Agent(model: "sonnet", prompt: "
  T3 — VISUAL UX QUALITY (25%)

  Read all screen files and component files in C:/luna/src/.
  Evaluate 4 layers:

  LAYER A — Expect Assertions (35% of T3):
  1. Does HomeScreen use MysticalHeader or equivalent? (+3)
  2. Are COLORS from theme.ts used (not hardcoded hex)? (+5, -2 per violation)
  3. Do all screens have SafeAreaView? (+2)
  4. Are SPACING tokens used for padding/margin? (+3, -1 per hardcoded value)
  5. Do text blocks avoid walls of text (max 3 lines before break)? (+2)
  6. Are touch targets >= 44pt? (+3, -2 per violation)
  7. Is typography from FONTS (not system default)? (+2)
  8. Are loading states present for async operations? (+3)
  9. Are error states present? (+2)
  10. Are empty states present (first-time user)? (+3)

  LAYER B — Design Review (30% of T3):
  Rate each dimension 0-10:
  1. Hierarchy (visual priority clear?)
  2. Specificity (concrete decisions, not generic?)
  3. Empty states (designed, not afterthought?)
  4. Interaction patterns (consistent gestures/navigation?)
  5. Accessibility (WCAG AA, contrast, labels?)
  6. Visual coherence (Luna v2 brand consistent?)
  7. Performance UX (streaming, skeleton, lazy load?)
  Score = average * 10

  LAYER C — Outside Voice (10% of T3):
  As an independent designer who hasn't seen the plan:
  "What are the 3 biggest UX problems a real user would hit?"
  Score: 100 - (critical_issues * 20 + medium_issues * 10)

  LAYER D — Code Consistency (25% of T3):
  - Are axis1/axis2 visually distinct (purple vs teal)?
  - Are animations using Reanimated (not Animated)?
  - Is the Luna loading animation (moon phases) implemented?
  - Are tarot card components properly sized per CARD_SIZES?

  T3_SCORE = LayerA*0.35 + LayerB*0.30 + LayerC*0.10 + LayerD*0.25
  Output: T3_SCORE: [0-100] with layer breakdown.
")
```

### Step 6D: T5 — Deploy Safety (Haiku)

```
Agent(model: "haiku", prompt: "
  T5 — DEPLOY SAFETY (15%)

  12-check gate on C:/luna/:

  1. [critical] TypeScript compilation: `npx tsc --noEmit` exits 0?
  2. [warn] Test suite passes (if exists)?
  3. [critical] No 'AI' or 'artificial intelligence' in user-facing strings?
  4. [critical] No forbidden phrases ('as an AI', 'I cannot', 'language model')?
  5. [warn] All Edge Functions have index.ts with valid Deno imports?
  6. [warn] .env.example lists all required environment variables?
  7. [warn] No console.log/console.error in production code (max 20)?
  8. [warn] Source code total size reasonable (< 50MB)?
  9. [warn] Type coverage >= 85% (count of explicit 'any')?
  10. [critical] No circular dependencies?
  11. [critical] No secrets (API keys, tokens) in source code?
  12. [critical] No PII (birth dates, names) sent directly to GPT prompts?

  Score = (pass + warn_pass*0.5 + skip) / 12 * 100
  Any critical FAIL = entire T5 FAIL regardless of score.

  Output: T5_SCORE: [0-100]
  Per-check: PASS/WARN/FAIL/SKIP
")
```

### Step 6E: Scoring (Main Thread)

Calculate Weighted Geometric Mean:

```
weights = { T1: 0.15, T2: 0.20, T3: 0.25, T4: 0.25, T5: 0.15 }

// Geometric mean (weighted, log-space)
values = [T1, T2, T3, T4, T5].map(s => Math.max(s, 0.01) / 100)
logSum = sum(log(values[i]) * weights[i])
geometricMean = exp(logSum) * 100
```

**VERDICT:**
- All tiers >= threshold (T1>=90, T2>=90, T3>=70, T4>=90, T5=0 critical fails)
- AND geometricMean >= 92
- → `VERDICT: PASS (GM: [score])`

Otherwise: `VERDICT: FAIL (GM: [score], failed tiers: [list])`

### Step 6F: Fix Decision (Opus — only on FAIL)

```
Agent(model: "opus", prompt: "
  HARNESS FAILED — Round [N], GM: [score]/92

  Tier scores:
  T1 Prompt: [score]/90
  T2 Code: [score]/90
  T3 Visual: [score]/70
  T4 Functional: [score]/90
  T5 Deploy: [score]/0-critical

  Failure details:
  [per-tier failure messages]

  Decide:
  1. Which failures to fix FIRST (highest impact on GM)?
  2. Root cause for each failure
  3. Concrete fix instructions for the Generator (file:line level)
  4. Are any failures caused by plan flaws (not implementation)?

  Output: FIX_PLAN with prioritized actions.
")
```

The FIX_PLAN is fed back to Phase 5B (Sonnet Generator) in the next iteration.

### Scoreboard Output

After each round, write to plan file:

```markdown
## Sol Harness Scoreboard — Round [N]

| Tier | Score | Pass | Weight | Status |
|------|-------|------|--------|--------|
| T1 Prompt | [N] | >= 90 | 15% | PASS/FAIL |
| T2 Code | [N] | >= 90 | 20% | PASS/FAIL |
| T3 Visual | [N] | >= 70 | 25% | PASS/FAIL |
| T4 Functional | [N] | >= 90 | 25% | PASS/FAIL |
| T5 Deploy | [N] | 0 crit | 15% | PASS/FAIL |

**Geometric Mean: [N] / 92 required**
**EMA: [N] (delta: [N])**
**VERDICT: PASS / FAIL**
```

---

## VERIFICATION LOOP RULES

```
iteration = 1
consecutive_pass = 0

WHILE iteration <= 15:

  // BUILD
  Run Phase 5A (Haiku info gathering — skip if iteration > 1 and no new files)
  Run Phase 5B (Sonnet implementation)

  // VERIFY
  Run Phase 6A (Haiku test execution)
  Run Phase 6B (Opus plan verification)

  Parse verdict from Phase 6B output.

  IF VERDICT == PASS:
    consecutive_pass += 1
    Emit: "Iteration [N]: PASS ([consecutive_pass]/3 toward convergence)"

    IF consecutive_pass >= 3:
      Emit: "=== CONVERGENCE ACHIEVED: 3 consecutive PASS ==="
      BREAK -> proceed to Phase 7

  ELSE (FAIL):
    consecutive_pass = 0
    Emit: "Iteration [N]: FAIL — [one-line root cause]"

    IF iteration >= 11:
      // BREAKTHROUGH MODE
      Emit: "=== ENTERING BREAKTHROUGH MODE (iteration [N]) ==="
      Run BREAKTHROUGH ANALYSIS (see below)

  Write checkpoint:
  <!-- CHECKPOINT: phase=6 status=[pass/fail] iteration=[N] consecutive_pass=[M] timestamp=[ISO] -->

  iteration += 1

IF iteration > 15:
  // Forced stop
  Emit: "=== MAX ITERATIONS REACHED (15) — FORCED STOP ==="
  Present failure history to user via AskUserQuestion:
  - A) Continue manually — user takes over implementation
  - B) Restart from Phase 5 with revised plan
  - C) Abort — discard all changes
```

### BREAKTHROUGH MODE (Iterations 11-15)

When the loop has failed to converge after 10 iterations, switch from "fix the symptoms"
to "diagnose the root cause":

```
Agent(model: "opus", prompt: "
  META-ANALYSIS: We have had [N] build-verify iterations without convergence.

  FAILURE HISTORY:
  [all prior failure messages with iteration numbers]

  CURRENT PLAN:
  [plan file content]

  CURRENT IMPLEMENTATION STATE:
  [list of all modified files]

  Analyze at the meta level — why isn't this converging?

  Consider these root causes:
  1. THE PLAN HAS A FLAW — architecture doesn't support the requirements
  2. THE APPROACH IS WRONG — implementation strategy can't satisfy the test expectations
  3. THE TESTS ARE WRONG — test expectations don't match the actual requirements
  4. CIRCULAR DEPENDENCY — fixing A breaks B, fixing B breaks A

  Output:
  ROOT CAUSE: [specific diagnosis]
  CATEGORY: [1/2/3/4 from above]
  RECOMMENDED ACTION:
  [concrete action — may include plan modification, partial Phase 3 re-run, or test adjustment]

  If CATEGORY is 1: you MAY propose modifications to the plan itself.
  If CATEGORY is 4: identify the minimal change that breaks the cycle.

  Mirror the user's language in your output.
")
```

Apply the breakthrough action, then continue the loop.

---

## PHASE 7: SHIP GATE

### Summary Presentation

```
╔══════════════════════════════════════════════════╗
║           PLAN SOL V2 — COMPLETE                 ║
╠══════════════════════════════════════════════════╣
║                                                  ║
║  Phase 0 — Socratic Discovery                    ║
║    Problem: [one-line]                           ║
║    Rounds: [N]                                   ║
║                                                  ║
║  Phase 1 — CEO Review (opus x2)                  ║
║    Mode: [mode] | Voices: [dual/single]          ║
║    Consensus: [X/6 confirmed]                    ║
║                                                  ║
║  Phase 2 — Design Review (sonnet)                ║
║    Score: [N]/10 (or SKIPPED)                    ║
║                                                  ║
║  Phase 3 — Eng Review (opus x2)                  ║
║    Architecture: [sound/concerns]                ║
║    Consensus: [X/6 confirmed]                    ║
║                                                  ║
║  Phase 5-6 — Build + Verify Loop                 ║
║    Iterations: [N] | Convergence: [yes/no]       ║
║    Tests: [pass/total] | Coverage: [N%]          ║
║    Breakthrough mode: [used/not used]            ║
║                                                  ║
║  Cost Summary                                    ║
║    Opus: [N] calls | Sonnet: [N] | Haiku: [N]   ║
║    Estimated savings vs all-Opus: ~[N]%          ║
║                                                  ║
╚══════════════════════════════════════════════════╝
```

### AskUserQuestion: Ship Gate

Options:
- A) Ship — code is ready, create commit
- B) Ship with changes — specify adjustments
- C) Re-verify — run Phase 6 again
- D) Revise plan — go back to Phase 4
- E) Reject — discard all changes

**Option handling:**
- A: create commit with implementation, run telemetry, suggest /ship for PR
- B: apply changes, re-verify (one more loop iteration)
- C: run Phase 6 only
- D: return to Phase 4 gate
- E: discard, exit

```
<!-- CHECKPOINT: phase=7 status=[shipped/rejected] timestamp=[ISO] -->
```

---

## THE 6 AUTO-DECISION PRINCIPLES

These rules auto-answer every intermediate question in Phases 1-3:

1. **Choose completeness** — Ship the whole thing. Pick the approach that covers more edge cases.
2. **Boil lakes** — Fix everything in the blast radius. Auto-approve expansions < 1 day CC effort.
3. **Pragmatic** — Two options fix the same thing? Pick the cleaner one. 5 seconds choosing.
4. **DRY** — Duplicates existing functionality? Reject. Reuse what exists.
5. **Explicit over clever** — 10-line obvious fix > 200-line abstraction.
6. **Bias toward action** — Merge > review cycles > stale deliberation.

**Conflict resolution by phase:**
- **CEO phase:** P1 (completeness) + P2 (boil lakes) dominate.
- **Eng phase:** P5 (explicit) + P3 (pragmatic) dominate.
- **Design phase:** P5 (explicit) + P1 (completeness) dominate.

---

## DECISION AUDIT TRAIL

After each auto-decision, append to plan file:

```markdown
## Decision Audit Trail

| # | Phase | Model | Decision | Principle | Rationale | Rejected Alternative |
|---|-------|-------|----------|-----------|-----------|---------------------|
```

Write one row per decision incrementally (via Edit). Keeps audit on disk, not in context.

---

## COST TRACKING LOG

After each Agent call, append to plan file:

```
<!-- COST: phase=[N] step=[step] model=[opus/sonnet/haiku] timestamp=[ISO] -->
```

At Phase 7, summarize:

| Model | Calls | Phases Used |
|-------|-------|-------------|
| opus | [N] | 1 (x2), 3 (x2), 6B (per iteration), breakthrough |
| sonnet | [N] | 2, 5B (per iteration) |
| haiku | [N] | 5A (per iteration), 6A (per iteration) |

---

## REVIEW LOG

On completion, write review logs:

```bash
COMMIT=$(git rev-parse --short HEAD 2>/dev/null || echo "none")
TIMESTAMP=$(date -u +%Y-%m-%dT%H:%M:%SZ)
~/.claude/skills/gstack/bin/gstack-review-log '{"skill":"plan-sol-v2","timestamp":"'"$TIMESTAMP"'","status":"STATUS","iterations":N,"convergence":BOOL,"opus_calls":N,"sonnet_calls":N,"haiku_calls":N,"via":"plan-sol-v2","commit":"'"$COMMIT"'"}' 2>/dev/null || true
```

---

## IMPORTANT RULES

1. **Never skip Phase 0** — Socratic discovery is the differentiator. Without it, use `/autoplan` instead.
2. **Never abort** — user chose this skill, respect the full pipeline.
3. **Problem Definition Card is the anchor** — every subsequent phase references back to it.
4. **Sequential always** — 0 -> 1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7, no shortcuts (except 5-6 loop).
5. **Log every decision** — no silent auto-decisions.
6. **Full depth means full depth** — no compressing review sections.
7. **Language mirroring** — match the user's language throughout all phases.
8. **Subagents cannot spawn subagents** — main thread orchestrates ALL Agent calls.
9. **gstack graceful degradation** — never hard-fail on missing gstack binaries.
10. **Context budget** — summarize before passing > 2000 tokens to Agent prompt.
11. **Checkpoint after every phase** — no exceptions.
12. **3 consecutive PASS (GM >= 92) = ship** — do not continue loop after convergence.
13. **15 iteration hard max** — forced stop with user report if reached.
14. **Breakthrough mode at 11** — meta-analyze, don't just retry.
15. **Sol Harness 5-Tier scoring** — T1(prompt) + T2(code) + T3(visual) + T4(functional) + T5(deploy).
16. **ALL tiers >= 90, GM >= 92** — no exceptions. T3 Visual도 90 이상 필수. 어떤 항목도 90 미만이면 FAIL.
17. **EMA stagnation detection** — 3 rounds with EMA delta < 0.5 triggers Breakthrough Mode.
18. **Model per tier** — Haiku for mechanical checks (T1,T2,T4A,T5), Sonnet for judgment (T3,T4B), Opus for fix decisions.
