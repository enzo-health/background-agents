# Agent-first codebase strategy

**Code name: Leo** **Status: Active | Target: EOY 2026 | Milestones: 8 | Issues: 50**

---

## Table of contents

1. [Vision statement and thesis](#1-vision-statement-and-thesis)
2. [Maturity model](#2-maturity-model)
3. [Quality and feedback engine](#3-quality-and-feedback-engine)
4. [Context and knowledge system](#4-context-and-knowledge-system)
5. [Autonomy and orchestration layer](#5-autonomy-and-orchestration-layer)
6. [System interaction diagrams](#6-system-interaction-diagrams)
7. [Milestone roadmap](#7-milestone-roadmap)
8. [Data model reference](#8-data-model-reference)
9. [Healthcare safety and compliance](#9-healthcare-safety-and-compliance)
10. [Guiding principles](#10-guiding-principles)

---

## 1. Vision statement and thesis

### What "agent-first" means

An agent-first codebase is one where the codebase itself is designed to be read, modified, and
improved by AI agents as a first-class workflow. Not a bolt-on. Not an afterthought.

Every convention exists for humans AND agents. Every test teaches agents what correct behavior looks
like. Every doc doubles as context that shapes agent output quality. The end state is a
self-improving codebase where agents handle routine work, learn from the feedback they receive, and
escalate intelligently when they hit something above their pay grade.

This is different from "using AI to write code." Lots of teams do that. They paste prompts into
ChatGPT, copy the output, fix what broke. Thats the equivalent of outsourcing to a contractor who's
never seen your codebase and gets zero feedback on their work.

Agent-first means the system learns. Every session generates quality data. Every PR review teaches
the system what good looks like. Every failure gets captured and fed back so the same mistake
doesn't happen twice.

### Why now

Three things changed in the last 18 months that make this possible:

**Models got good enough.** Claude Opus 4, Sonnet 4, and GPT-5 produce production-quality code for
well-scoped tasks. Not "impressive demo" quality. Actually-merge-it quality. The models aren't
perfect, but they're past the threshold where investing in infrastructure around them pays off.

**We already have the execution platform.** Open-Inspect provides sandboxed code execution at the
push of a button. Cloudflare Workers handle session lifecycle, Durable Objects give us per-session
state with SQLite, Modal sandboxes run the actual agents, and bot integrations pipe triggers in from
Slack, GitHub, and Linear. The plumbing works.

**The missing piece is obvious.** What we don't have is the feedback loop. No quality scores. No
context injection beyond what ships in the repo. No learning across sessions. No way to route PR
review feedback back to the agent that wrote the code. And no orchestration to coordinate multi-step
goals.

### The thesis

The quality of agent output is a function of three things:

```
AgentOutputQuality = f(ContextQuality, FeedbackQuality, OrchestrationIntelligence)
```

| Factor                         | What it means                           | Current state                                    |
| ------------------------------ | --------------------------------------- | ------------------------------------------------ |
| **Context quality**            | What the agent knows before it starts   | Repo clone + CLAUDE.md (if it exists)            |
| **Feedback quality**           | What the agent learns after it finishes | Nothing. Sessions are fire-and-forget.           |
| **Orchestration intelligence** | How work is scoped and coordinated      | Manual. Humans decompose. One session at a time. |

Project Leo addresses all three. We build the measurement layer first (you can't improve what you
can't measure), then the feedback loop, then the context system, and finally the orchestration
engine.

The result: agents that get measurably better at working in Enzo Health's codebase over time. Not
because the models improved. Because the system around them did.

### What this is NOT

This is not an AGI project. We are not building agents that replace engineers. The operating model
is: agents are junior devs with perfect memory, infinite patience, and zero judgment. They're great
at well-scoped tasks with clear acceptance criteria. They're terrible at ambiguous problems,
architecture decisions, and anything requiring organizational context they weren't given.

The goal is to build the infrastructure that makes agents reliable enough to trust with routine
work, so engineers can focus on the work that actually requires a human brain.

---

## 2. Maturity model

Three levels. We're at L0. Leo takes us to L2 by end of 2026.

### L0: Reactive execution (current state)

This is where we are today. It works, but it doesn't learn.

**How it works now:**

```
Human sends prompt
    |
    v
Open-Inspect spawns sandbox
    |
    v
Agent executes (tools, edits, git ops)
    |
    v
Maybe creates a PR
    |
    v
Session ends. Nobody tracks what happened.
```

**Characteristics of L0:**

- Human sends prompt, agent executes, PR gets created (maybe)
- No quality measurement beyond binary pass/fail
- No repo-specific context injection at the platform level
- Sessions are fully isolated. Zero learning across sessions
- Bot integrations (Slack, GitHub, Linear) are trigger-only. No feedback flows back
- PR review comments go into the void
- CI results are visible to the developer but invisible to the agent
- Model selection is manual, based on vibes not data

**Real example at L0:**

> Developer: "Fix the login validation bug in the auth module"
>
> Agent tries. Maybe succeeds, maybe doesn't. CI may or may not pass. If the PR gets review
> comments, the developer reads them and either fixes the code themselves or starts a new session
> from scratch. Nobody records whether this session was any good. Next time someone asks the agent
> to work on auth, it starts with the same blank slate.

### L1: Intelligent task execution (milestones 1-6)

L1 is about making single-session execution reliable, measured, and self-correcting.

**How L1 works:**

```
Human sends prompt
    |
    v
Context injection (CLAUDE.md + org rules + team conventions + repo learnings)
    |
    v
Agent executes with full context
    |
    v
PR created --> CI runs --> results flow back
    |                            |
    v                            v
Review comments ----------> Agent iterates (up to 3 rounds)
    |
    v
Quality score computed (0-100 composite)
    |
    v
Session summary stored for future context
```

**Characteristics of L1:**

- Quality scores on every session (0-100 composite score)
- CI pass/fail results route back to the session as signals
- PR review feedback gets routed to the original session for agent iteration
- Risk scoring classifies PRs for the right level of review
- Context injection at session start: CLAUDE.md, org rules, team conventions
- Entropy scoring detects when documentation is stale and flags it
- Model routing: system picks the best-performing model per repo based on data

**Real example at L1:**

> Developer: "Fix the login validation bug in the auth module"
>
> Session starts. Platform injects Enzo Health's org conventions, the `enzo-ehr` repo's CLAUDE.md,
> team-specific patterns for the auth module, and two known gotchas from previous sessions ("auth
> module uses custom JWT validation, not the shared middleware").
>
> Agent executes. PR created. CI runs — two tests fail. CI results route back to the session
> automatically. Agent reads the failures, fixes the code, pushes again. CI passes.
>
> Senior dev reviews. Leaves one comment: "Use the existing `validateTokenExpiry` helper instead of
> reimplementing expiry checking." Review feedback routes back to the session. Agent reads it, finds
> the helper, refactors, pushes. PR approved and merged.
>
> Quality score: 87. Context for next session includes: "auth module has `validateTokenExpiry`
> helper in `src/auth/helpers.ts` — use it instead of manual expiry checks."

### L2: Goal-directed autonomy (milestones 7-8)

L2 is about coordinating multiple sessions to accomplish larger goals. This builds on top of L1 — it
doesn't replace it.

**How L2 works:**

```
Goal arrives ("Implement user preference settings")
    |
    v
Planner agent decomposes into task DAG
    |
    +---> Task 1: Create DB schema (no deps)
    +---> Task 2: Add API endpoints (depends on 1)
    +---> Task 3: Build settings UI (depends on 2)
    +---> Task 4: Write E2E tests (depends on 2, 3)
    +---> Task 5: Update documentation (depends on 1, 2, 3)
    |
    v
GoalOrchestrator dispatches tasks as L1 sessions
    |
    v
Tasks run in parallel where dependencies allow
    |
    v
Results aggregate. Quality tracked per-goal.
    |
    v
Human-in-the-loop gates for high-risk changes
```

**Characteristics of L2:**

- Complex goals get decomposed into task DAGs (directed acyclic graphs)
- Multiple agents coordinate on related tasks via a supervisor pattern
- Proactive triggers: agents spot problems and propose fixes without being asked
- Human-in-the-loop gates for infrastructure, security, and database changes
- Dry-run mode: planner creates task list but executes nothing (for review)
- Atomic goal cancellation: if a task fails fatally, all related work stops

**Real example at L2:**

> Linear issue: "Add user preference settings — dark mode, notification preferences, language"
>
> GoalOrchestrator receives the issue. Planner agent runs for 3 minutes, examines the codebase, and
> produces a 5-task plan. Two tasks have no dependencies and run in parallel. Three tasks are
> sequential.
>
> Task 1 (DB schema) and Task 5 (docs) start simultaneously. Task 1 completes, quality score 94.
> Task 2 (API) starts, uses Task 1's branch as base. Task 3 (UI) starts after Task 2 merges. Task 4
> (E2E tests) starts after both 2 and 3 merge.
>
> Total: 5 PRs, 3 hours wall time, all tests passing, all reviewed. Goal quality score: 91.

### Capability comparison

```
+-------------------------------+--------+--------+--------+
| Capability                    |   L0   |   L1   |   L2   |
+-------------------------------+--------+--------+--------+
| Single-prompt execution       |   Yes  |   Yes  |   Yes  |
| Quality scoring               |   No   |   Yes  |   Yes  |
| CI feedback loop              |   No   |   Yes  |   Yes  |
| Review feedback routing       |   No   |   Yes  |   Yes  |
| Context injection             |   No   |   Yes  |   Yes  |
| Risk scoring                  |   No   |   Yes  |   Yes  |
| Entropy detection             |   No   |   Yes  |   Yes  |
| Model auto-selection          |   No   |   Yes  |   Yes  |
| Org/team conventions          |   No   |   Yes  |   Yes  |
| Session learning              |   No   |   Yes  |   Yes  |
| Goal decomposition            |   No   |   No   |   Yes  |
| Multi-session coordination    |   No   |   No   |   Yes  |
| Proactive triggers            |   No   |   No   |   Yes  |
| Human-in-the-loop gates       |   No   |   No   |   Yes  |
| Task DAG scheduling           |   No   |   No   |   Yes  |
| Dry-run mode                  |   No   |   No   |   Yes  |
+-------------------------------+--------+--------+--------+
```

---

## 3. Quality and feedback engine

Quality is the foundation. Without measurement, every other feature in this doc is guessing.

### 3.1 Quality score architecture

Every session produces a composite quality score between 0 and 100. The score is built from five
weighted components.

**Composite formula:**

```
QualityScore = Execution(0.20)
             + CI(0.25)
             + Review(0.25)
             + Artifact(0.15)
             + Efficiency(0.15)
```

**Component scoring rubrics:**

```
+-------------------+-------+--------------------------------------------------+
| Component         | Score | Criteria                                         |
+-------------------+-------+--------------------------------------------------+
| EXECUTION SCORE                                                               |
+-------------------+-------+--------------------------------------------------+
| All complete      |  100  | All messages completed successfully               |
| Partial failure   |   70  | Some messages failed but final succeeded          |
| Final failed      |   30  | Last message failed (output may be incomplete)    |
| Errored out       |    0  | Session errored with no useful output             |
+-------------------+-------+--------------------------------------------------+
| CI SCORE                                                                      |
+-------------------+-------+--------------------------------------------------+
| Pass first push   |  100  | All CI checks pass on initial push               |
| Pass after fix    |   80  | CI passes after agent self-corrects              |
| Partial pass      |   50  | Some checks pass, others still failing           |
| Never pass        |    0  | CI never reaches green                           |
+-------------------+-------+--------------------------------------------------+
| REVIEW SCORE                                                                  |
+-------------------+-------+--------------------------------------------------+
| Approved+merged   |  100  | Approved and merged with no change requests      |
| One round         |   85  | Approved after one round of changes              |
| Merged            |   70  | Merged (possibly without formal approval)        |
| Approved only     |   50  | Approved but not yet merged                      |
| Partially done    |   30  | Changes requested, partially addressed           |
| Unaddressed       |   10  | Changes requested, not addressed                 |
| Closed            |    0  | PR closed without merge                          |
+-------------------+-------+--------------------------------------------------+
| ARTIFACT SCORE (additive, max 100)                                            |
+-------------------+-------+--------------------------------------------------+
| PR created        |  +40  | Agent created a pull request                     |
| Screenshots       |  +20  | Visual verification captured                     |
| Branch pushed     |  +20  | Code pushed to remote branch                     |
| Tests added       |  +20  | New test files or test cases added               |
+-------------------+-------+--------------------------------------------------+
| EFFICIENCY SCORE                                                              |
+-------------------+-------+--------------------------------------------------+
| Formula           |       | Based on tokens, tool calls, and wall time       |
|                   |       | relative to repo-level averages                  |
| Below average     |  100  | Faster/cheaper than repo median                  |
| At average        |   70  | Within 1 std dev of repo median                  |
| Above average     |   40  | 1-2 std dev above median                         |
| Far above         |   10  | More than 2 std dev above median                 |
+-------------------+-------+--------------------------------------------------+
```

**Three granularity levels:**

| Level       | Stored in                     | Purpose                               |
| ----------- | ----------------------------- | ------------------------------------- |
| Per-message | DO SQLite (`message_quality`) | Track quality within a session        |
| Per-session | D1 (`session_quality`)        | Compare sessions, build repo profiles |
| Per-repo    | D1 (`repo_quality_profile`)   | Aggregate trends, model routing       |

All scores are sliceable by model, source (web/slack/github/linear), trigger type, and time period.

### 3.2 Feedback loop design

The feedback loop is the single most valuable piece of Project Leo. Its what turns one-shot code
generation into a learning system.

**The core loop:**

```
                                 +------------------+
                                 |   Human prompt   |
                                 +--------+---------+
                                          |
                                          v
                              +-----------+-----------+
                              |    Session executes   |
                              |  (with injected ctx)  |
                              +-----------+-----------+
                                          |
                                          v
                               +----------+----------+
                               |    PR created        |
                               +----------+----------+
                                          |
                         +----------------+----------------+
                         |                                 |
                         v                                 v
               +---------+---------+             +---------+---------+
               |    CI runs        |             |   Human reviews   |
               +---------+---------+             +---------+---------+
                         |                                 |
                         v                                 v
               +---------+---------+             +---------+---------+
               | check_run.complete|             | review submitted  |
               +---------+---------+             +---------+---------+
                         |                                 |
                         +----------------+----------------+
                                          |
                                          v
                              +-----------+-----------+
                              |  github-bot receives  |
                              |    webhook event      |
                              +-----------+-----------+
                                          |
                                          v
                              +-----------+-----------+
                              |  Look up session via  |
                              |   pr_session_map      |
                              +-----------+-----------+
                                          |
                                          v
                              +-----------+-----------+
                              | Route feedback to     |
                              | existing session      |
                              | (NOT a new session)   |
                              +-----------+-----------+
                                          |
                                          v
                              +-----------+-----------+
                              | Agent reads feedback, |
                              | iterates, pushes      |
                              +-----------+-----------+
                                          |
                                          v
                              +-----------+-----------+
                              | Quality score updated |
                              +-----------+-----------+
```

**PR-to-session mapping:**

When an agent creates a PR, the control plane stores the mapping in D1:

```sql
-- pr_session_map: links PRs back to the session that created them
INSERT INTO pr_session_map (
  repo_owner,      -- e.g. 'enzo-health'
  repo_name,       -- e.g. 'enzo-ehr'
  pr_number,       -- e.g. 42
  session_id,      -- DO session ID
  branch_name,     -- e.g. 'fix/login-validation'
  created_at
) VALUES (?, ?, ?, ?, ?, ?);
```

When `github-bot` receives a `pull_request_review` or `check_run.completed` webhook, it queries this
table to find the originating session.

**Structured prompt construction:**

Review feedback is structured before being sent to the agent. Raw user content is never injected
directly into prompts (this is already established in the existing codebase via the structured
comment isolation pattern from PR #215).

```typescript
// Constructed prompt from review feedback
const feedbackPrompt = buildReviewFeedbackPrompt({
  reviewerLogin: review.user.login,
  reviewState: review.state, // 'changes_requested' | 'commented'
  comments: review.comments.map((c) => ({
    path: c.path,
    line: c.line,
    body: c.body,
  })),
  prNumber: pr.number,
  sessionId: mapping.session_id,
});
```

**Auto-iteration settings:**

Auto-iteration is opt-in per repo through `IntegrationSettings`:

| Setting                  | Default | Description                                |
| ------------------------ | ------- | ------------------------------------------ |
| `autoIterate`            | `false` | Enable feedback-driven re-execution        |
| `maxIterations`          | `3`     | Maximum iteration rounds before escalating |
| `iterationCooldownMs`    | `60000` | Minimum time between iterations            |
| `autoIterateOnCIFailure` | `false` | Auto-iterate when CI fails                 |
| `autoIterateOnReview`    | `false` | Auto-iterate on review feedback            |
| `killSwitch`             | `false` | Emergency stop all auto-iteration          |

**CI failure loop:**

```
check_run.completed (conclusion: failure)
    |
    v
github-bot receives webhook
    |
    v
Look up session via pr_session_map
    |
    v
Check: autoIterateOnCIFailure enabled for this repo?
    |
    +-- No --> Log and stop
    |
    +-- Yes --> Check iteration count < maxIterations?
         |
         +-- No --> Notify human, stop
         |
         +-- Yes --> Build structured CI failure prompt:
                     - Which checks failed
                     - Failure output (truncated to 4000 chars)
                     - Which files were changed in the PR
                     |
                     v
                     Route to existing session via enqueuePromptFromApi()
```

### 3.3 Risk scoring

Not all PRs are created equal. A one-line copy change and a database migration change should not go
through the same review process.

**PR Risk Score (0-100):**

```
RiskScore = FilesChanged(0.15)
          + LinesChanged(0.10)
          + CriticalFiles(0.20)
          + TestCoverageDelta(0.15)
          + DependencyChanges(0.10)
          + SecurityFiles(0.15)
          + ReviewerHistory(0.10)
          + AgentConfidence(0.05)
```

**Factor details:**

| Factor              | Weight | 0 (Low Risk)                    | 50 (Medium)         | 100 (High)                  |
| ------------------- | ------ | ------------------------------- | ------------------- | --------------------------- |
| Files changed       | 15%    | 1-3 files                       | 4-8 files           | 9+ files                    |
| Lines changed       | 10%    | < 50 lines                      | 50-200 lines        | 200+ lines                  |
| Critical files      | 20%    | None                            | Config files        | DB migrations, auth, infra  |
| Test coverage delta | 15%    | Coverage increased              | No change           | Coverage decreased          |
| Dependency changes  | 10%    | None                            | Minor bumps         | Major version / new deps    |
| Security-sensitive  | 15%    | None                            | Logging, validation | Auth, crypto, PHI paths     |
| Reviewer history    | 10%    | Repo has merged agent PRs       | Mixed history       | First agent PR for repo     |
| Agent confidence    | 5%     | Agent expressed high confidence | Neutral             | Agent expressed uncertainty |

**Routing rules:**

```
+-------------+------------------+-----------------------------------------+
| Risk Range  | Classification   | Action                                  |
+-------------+------------------+-----------------------------------------+
|   0 - 25    | Low              | Auto-merge (if enabled for repo)        |
|  26 - 50    | Medium           | Standard human review                   |
|  51 - 75    | High             | Senior reviewer required                |
|  76 - 100   | Critical         | Block until manual approval             |
+-------------+------------------+-----------------------------------------+
```

Risk scores are computed at PR creation time and stored in artifact metadata. They appear as labels
on the PR and as badges in the web UI.

### 3.4 Observability

Two dashboards serve two audiences.

**Operational dashboard (engineering on-call):**

| Metric                     | Source                      | Update frequency |
| -------------------------- | --------------------------- | ---------------- |
| Active sessions            | Session DO count            | Real-time        |
| Session throughput         | `session.created` events    | 1 min            |
| Success rate               | `execution_complete` events | 1 min            |
| Sandbox spawn rate         | `sandbox.spawning` events   | 1 min            |
| Spawn failure rate         | `sandbox.failed` events     | 1 min            |
| CI pass rate               | `pr.ci_complete` events     | 5 min            |
| Mean time to first event   | Session timestamps          | 5 min            |
| WebSocket connection count | DO metrics                  | Real-time        |

**Strategic dashboard (engineering leadership):**

| Metric                       | Source                             | Update frequency |
| ---------------------------- | ---------------------------------- | ---------------- |
| Quality score distribution   | `session_quality` D1               | Hourly           |
| Quality trend (7d/30d/90d)   | `session_quality` D1               | Daily            |
| Model comparison             | `session_quality` grouped by model | Daily            |
| Repo comparison              | `repo_quality_profile` D1          | Daily            |
| PR merge rate                | GitHub PR data                     | Daily            |
| Mean time to merge           | GitHub PR timestamps               | Daily            |
| Iteration count distribution | `session_quality` D1               | Daily            |
| Cost per merged PR           | Token usage + compute              | Weekly           |

**Event taxonomy:**

```
session.*           session.created, session.completed, session.archived
sandbox.*           sandbox.spawning, sandbox.ready, sandbox.failed, sandbox.snapshot
pr.*                pr.created, pr.ci_complete, pr.reviewed, pr.merged, pr.closed
quality.*           quality.scored, quality.feedback_routed, quality.iteration
goal.*              goal.created, goal.task_dispatched, goal.completed  (L2)
context.*           context.injected, context.entropy_flagged           (L1)
```

**Predictive signals:**

These aren't dashboard metrics. They're features for predicting session success rate. Track them
now, build ML later.

| Signal                | Hypothesis                                                       |
| --------------------- | ---------------------------------------------------------------- |
| Repo familiarity      | More prior sessions on this repo = higher success rate           |
| First-message success | If the first prompt succeeds, session quality is 2x higher       |
| Model selection       | Some models outperform others on specific repos                  |
| Prompt specificity    | Longer, more specific prompts correlate with higher quality      |
| Tool call diversity   | Using more tool types correlates with better output              |
| Duration              | Sessions under 10 minutes or over 60 minutes tend to score lower |

### 3.5 Repo learning

The system should get better at working on a specific repo over time. Not because the model improved
— because the system accumulated repo-specific knowledge.

**`repo_quality_profile` table:**

| Field                 | Description                                    |
| --------------------- | ---------------------------------------------- |
| `repo_full_name`      | e.g. `enzo-health/enzo-ehr`                    |
| `total_sessions`      | Total session count                            |
| `avg_quality_score`   | Rolling average quality                        |
| `best_model`          | Model with highest avg quality on this repo    |
| `common_failures`     | JSON array of recurring failure patterns       |
| `successful_patterns` | JSON array of patterns that led to high scores |
| `last_updated`        | Timestamp                                      |

**Model routing:**

When a session is created without an explicit model selection, the system checks
`repo_quality_profile.best_model` and suggests (or auto-selects) the model with the highest average
quality score for that repo. Minimum sample size: 10 sessions.

```
Session created for enzo-health/enzo-ehr
    |
    v
Check repo_quality_profile
    |
    v
best_model = 'anthropic/claude-sonnet-4' (avg quality: 88, n=47)
    |
    v
Use anthropic/claude-sonnet-4 unless human overrides
```

**Failure injection:**

When the same failure pattern appears 3+ times on a repo, it gets injected into future session
context as a warning.

```
Known failure patterns for enzo-health/enzo-ehr:
- The auth module uses a custom JWT validator (src/auth/jwt-validator.ts),
  NOT the shared middleware. Don't import from @enzo/middleware for auth.
- Database tests require TEST_DB_URL env var. Run `npm run db:test:setup` first.
- The CI lint step enforces import ordering via @trivago/prettier-plugin-sort-imports.
  Imports must be alphabetical within groups.
```

**Session summarization:**

After each session completes, a one-line summary is generated and stored:

```
Session abc123 (enzo-health/enzo-ehr): Fixed login validation bug by replacing
manual token expiry check with existing validateTokenExpiry() helper. PR #142
merged. Quality: 87.
```

These summaries are searchable and can be included as context in future sessions working on the same
area of the codebase.

---

## 4. Context and knowledge system

Context is king. The number one predictor of whether an agent produces good output is the quality of
context it receives before it starts writing code.

Today, agents get the repo clone and whatever CLAUDE.md happens to exist. That's it. They don't know
the org's conventions. They don't know the team's patterns. They don't know that three previous
sessions failed because of the same gotcha.

This section describes the system that fixes that.

### 4.1 Context layer hierarchy

Context is layered. Each layer adds specificity. Lower layers apply broadly; higher layers apply
narrowly.

```
+------------------------------------------------------------------------+
|                                                                        |
|  Layer 5: Task-Specific Context                          ~2000 tokens  |
|  (PR diff, issue body, review comments, related sessions)              |
|                                                                        |
+------------------------------------------------------------------------+
|                                                                        |
|  Layer 4: Feature-Area Context                           variable      |
|  (directory-scoped conventions, file-area patterns)                    |
|                                                                        |
+------------------------------------------------------------------------+
|                                                                        |
|  Layer 3: Repository Instructions                     ~2000-5000 tok   |
|  (CLAUDE.md, .cursorrules, CONTRIBUTING.md, AGENTS.md)                 |
|                                                                        |
+------------------------------------------------------------------------+
|                                                                        |
|  Layer 2: Team Conventions                                ~500 tokens  |
|  (team-specific patterns, preferred libraries, style)                  |
|                                                                        |
+------------------------------------------------------------------------+
|                                                                        |
|  Layer 1: Organization Rules                             ~1000 tokens  |
|  (org-wide conventions, forbidden patterns, security rules)            |
|                                                                        |
+------------------------------------------------------------------------+
|                                                                        |
|  Layer 0: Platform Rules                                  ~500 tokens  |
|  (Open-Inspect system prompt, safety boundaries)                       |
|                                                                        |
+------------------------------------------------------------------------+
```

**Token budget:**

Total context injection target: 7,000-10,000 tokens. That's less than 5% of a 200K context window.
Small enough to never crowd out the actual task, large enough to dramatically improve output
quality.

| Layer             | Token budget | Owner                 | Update frequency |
| ----------------- | ------------ | --------------------- | ---------------- |
| L0: Platform      | ~500         | Open-Inspect team     | Quarterly        |
| L1: Organization  | ~1,000       | Eng leadership        | Monthly          |
| L2: Team          | ~500         | Team leads            | Monthly          |
| L3: Repository    | ~2,000-5,000 | Repo maintainers      | As needed        |
| L4: Feature-area  | Variable     | Auto-detected + human | As needed        |
| L5: Task-specific | ~2,000       | Auto-generated        | Per session      |

### 4.2 Context injection pipeline

Three injection points exist in the current architecture. We use all three for different purposes.

**Injection Point 1: Prompt prefix (MVP)**

The simplest approach. Prepend context before the user's prompt in `message-queue.ts`.

```typescript
// In SessionMessageQueue.processMessageQueue()
const contextPrefix = await this.buildContextPrefix(session);

const command: SandboxCommand = {
  type: "prompt",
  messageId: message.id,
  content: contextPrefix + "\n\n" + message.content, // context + user prompt
  model: resolvedModel,
  // ...
};
```

Pros: No changes to OpenCode or sandbox. Works today. Cons: Uses message tokens, visible to user in
event stream.

**Injection Point 2: OpenCode config**

OpenCode supports an `AGENT_INSTRUCTIONS` environment variable that gets injected into its system
prompt. The control plane can set this when spawning the sandbox.

```python
# In Modal sandbox creation
sandbox = modal.Sandbox.create(
    image=image,
    environment={
        "AGENT_INSTRUCTIONS": context_payload,  # Org + team conventions
        # ... other env vars
    },
)
```

Pros: Clean separation. Doesn't consume message tokens. Not visible in event stream. Cons: Set once
at sandbox creation. Can't update mid-session.

**Injection Point 3: File-based**

Write a `.opencode/instructions.md` file in the workspace before OpenCode starts. OpenCode reads
this file automatically.

```python
# During git sync in sandbox supervisor
workspace = "/workspace"
os.makedirs(f"{workspace}/.opencode", exist_ok=True)
with open(f"{workspace}/.opencode/instructions.md", "w") as f:
    f.write(repo_claude_md_content)
```

Pros: Best for repo-level CLAUDE.md content. Persistent across messages. Cons: Requires file write
during sandbox setup. Risk of overwriting repo's own config.

**Recommended approach: Combine all three.**

| Injection point                          | Content                                                       | When             |
| ---------------------------------------- | ------------------------------------------------------------- | ---------------- |
| OpenCode config (`AGENT_INSTRUCTIONS`)   | Platform rules + org rules + team conventions                 | Sandbox creation |
| File-based (`.opencode/instructions.md`) | Repository CLAUDE.md + known gotchas                          | Git sync phase   |
| Prompt prefix                            | Task-specific context (issue body, PR diff, related sessions) | Per-message      |

### 4.3 CLAUDE.md lifecycle

CLAUDE.md files (and equivalents like `.cursorrules`, `AGENTS.md`, `CONTRIBUTING.md`) are the
richest source of repo-specific context. Managing their lifecycle is worth getting right.

**Ingestion:**

When a session starts or a push webhook modifies an instruction file, the control plane extracts
content from these paths:

```
Priority order (highest to lowest):
1. CLAUDE.md
2. AGENTS.md
3. .cursorrules
4. .github/copilot-instructions.md
5. CONTRIBUTING.md
```

Content is hashed (SHA-256) and stored in D1. If the hash hasn't changed, skip the update.

**Storage:**

```sql
-- repo_context table in D1
CREATE TABLE repo_context (
  id TEXT PRIMARY KEY,
  repo_owner TEXT NOT NULL,
  repo_name TEXT NOT NULL,
  source_path TEXT NOT NULL,         -- e.g. 'CLAUDE.md'
  content TEXT NOT NULL,
  content_sha TEXT NOT NULL,         -- SHA-256 of content
  source_commit_sha TEXT,            -- Git commit where this was extracted
  entropy_score REAL DEFAULT 0.0,    -- 0.0 = fresh, 1.0 = stale
  token_count INTEGER,               -- Pre-computed token count
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  UNIQUE(repo_owner, repo_name, source_path)
);
```

**Sync triggers:**

| Trigger       | When                      | Action                              |
| ------------- | ------------------------- | ----------------------------------- |
| Session start | SHA differs from stored   | Re-extract, update D1               |
| Push webhook  | Modifies instruction file | Re-extract, update D1               |
| Daily cron    | Every 24 hours            | Scan all repos, re-extract if stale |
| Manual        | Admin action via web UI   | Force re-extract                    |

**Who updates CLAUDE.md?**

Humans are the primary authors. Agents should never silently overwrite CLAUDE.md.

Agents CAN propose updates. When an agent discovers something that should be documented (a gotcha, a
convention, a pattern), it emits a `context.observation` event:

```json
{
  "type": "context.observation",
  "observation_type": "convention",
  "content": "The auth module uses validateTokenExpiry() from src/auth/helpers.ts",
  "confidence": 0.8,
  "source_session_id": "session_abc123",
  "suggested_addition": "## Auth Module\n- Use validateTokenExpiry() for token checks"
}
```

These observations are stored and surfaced to humans. If an observation gets validated 3+ times
(appears in multiple sessions, same finding), it can be promoted to a CLAUDE.md update PR — authored
by the agent but reviewed by a human.

**Merge strategy:**

When assembling context from multiple layers, conflicts are resolved by priority:

```
Platform safety rules (always win, never overridden)
    > Admin overrides
    > Repo CLAUDE.md
    > Team conventions
    > Org rules
```

Example: If the org rule says "use Prettier for formatting" but the repo CLAUDE.md says "this repo
uses dprint," the repo instruction wins. But if the platform safety rule says "never commit
secrets," that overrides everything.

### 4.4 Entropy scoring

Documentation goes stale. Everyone knows it. Nobody fixes it until someone wastes 3 hours following
outdated instructions.

Entropy scoring detects staleness automatically.

**Formula:**

```
entropy = code_churn(0.30)
        + agent_confusion(0.25)
        + dep_drift(0.15)
        + test_failures(0.15)
        + time_decay(0.15)
```

**Signal definitions:**

| Signal           | Weight | Computation                                                | Normalized to |
| ---------------- | ------ | ---------------------------------------------------------- | ------------- |
| Code churn       | 30%    | Ratio of code commits to doc commits since last doc update | 0-1           |
| Agent confusion  | 25%    | Count of clarifying questions + errors in documented areas | 0-1           |
| Dependency drift | 15%    | Number of dependency changes since doc was written         | 0-1           |
| Test failures    | 15%    | Tests fail when following documented patterns              | 0-1           |
| Time decay       | 15%    | Exponential decay, 30-day half-life                        | 0-1           |

**Thresholds:**

```
+---------------------+----------+---------------------------------------------+
| Entropy Score       | Status   | Action                                      |
+---------------------+----------+---------------------------------------------+
| 0.0 - 0.3           | Fresh    | Include in context as-is                    |
| 0.3 - 0.6           | Aging    | Include with staleness caveat               |
| 0.6 - 0.8           | Stale    | Exclude from context, flag for human review |
| 0.8 - 1.0           | Critical | Queue a refresh task, notify maintainers    |
+---------------------+----------+---------------------------------------------+
```

**Entropy computation (Python):**

```python
import math
from dataclasses import dataclass
from datetime import datetime, timedelta


@dataclass
class EntropySignals:
    code_commits_since_doc_update: int
    doc_commits_since_doc_update: int
    agent_clarifying_questions: int
    agent_errors_in_area: int
    total_agent_sessions_in_area: int
    dependency_changes_since_doc: int
    total_dependencies: int
    test_failures_following_doc: int
    total_test_runs_following_doc: int
    doc_last_updated: datetime
    now: datetime


def compute_entropy(signals: EntropySignals) -> float:
    """Compute entropy score for a documentation file. Returns 0.0-1.0."""

    # Code churn: ratio of code commits to doc commits
    total_commits = (
        signals.code_commits_since_doc_update
        + signals.doc_commits_since_doc_update
    )
    if total_commits == 0:
        code_churn = 0.0
    else:
        code_churn = signals.code_commits_since_doc_update / total_commits

    # Agent confusion: fraction of sessions with confusion signals
    if signals.total_agent_sessions_in_area == 0:
        agent_confusion = 0.0
    else:
        confusion_events = (
            signals.agent_clarifying_questions + signals.agent_errors_in_area
        )
        agent_confusion = min(
            1.0, confusion_events / signals.total_agent_sessions_in_area
        )

    # Dependency drift: fraction of deps changed
    if signals.total_dependencies == 0:
        dep_drift = 0.0
    else:
        dep_drift = min(
            1.0,
            signals.dependency_changes_since_doc / signals.total_dependencies,
        )

    # Test failures: fraction of test runs that failed when following docs
    if signals.total_test_runs_following_doc == 0:
        test_failures = 0.0
    else:
        test_failures = (
            signals.test_failures_following_doc
            / signals.total_test_runs_following_doc
        )

    # Time decay: exponential with 30-day half-life
    days_since_update = (signals.now - signals.doc_last_updated).days
    half_life_days = 30
    time_decay = 1.0 - math.exp(
        -0.693 * days_since_update / half_life_days
    )

    # Weighted sum
    entropy = (
        code_churn * 0.30
        + agent_confusion * 0.25
        + dep_drift * 0.15
        + test_failures * 0.15
        + time_decay * 0.15
    )

    return round(min(1.0, max(0.0, entropy)), 3)
```

### 4.5 Knowledge graph MVP

"Knowledge graph" sounds like it requires Neo4j and a PhD. It doesn't. The MVP is D1 tables with
JSON blobs. We earn the right to use a real graph database later, if the data proves it's worth it.

**Entities:**

| Entity     | Description                               | Source                               |
| ---------- | ----------------------------------------- | ------------------------------------ |
| Repository | A Git repo                                | GitHub API                           |
| Service    | A deployable unit (package, microservice) | `package.json`, `docker-compose.yml` |
| Team       | A team that owns services                 | CODEOWNERS, manual config            |
| Convention | A coding convention                       | CLAUDE.md, org rules                 |
| Dependency | A package dependency                      | `package.json`, `requirements.txt`   |
| Pattern    | A recurring code pattern                  | Agent observations                   |
| FileArea   | A functional area of the codebase         | Directory structure, CODEOWNERS      |

**Relationships:**

```
Repository --CONTAINS--> Service
Service --OWNED_BY--> Team
Service --DEPENDS_ON--> Dependency
Team --HAS_CONVENTION--> Convention
Convention --APPLIES_TO--> FileArea
Pattern --OBSERVED_IN--> Repository
FileArea --CONTAINS--> FileArea (nested)
```

**Storage (D1):**

```sql
CREATE TABLE repo_knowledge (
  id TEXT PRIMARY KEY,
  repo_owner TEXT NOT NULL,
  repo_name TEXT NOT NULL,
  entity_type TEXT NOT NULL,     -- 'service', 'team', 'convention', etc.
  entity_id TEXT NOT NULL,       -- Unique within type
  entity_data TEXT NOT NULL,     -- JSON blob
  relationships TEXT,            -- JSON array of {type, target_entity_type, target_entity_id}
  source TEXT NOT NULL,          -- 'static_extraction', 'agent_enriched', 'manual'
  confidence REAL DEFAULT 1.0,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  UNIQUE(repo_owner, repo_name, entity_type, entity_id)
);
```

**Build strategy:**

| Phase                           | Source                                                            | What's extracted                          |
| ------------------------------- | ----------------------------------------------------------------- | ----------------------------------------- |
| Phase 1: Static                 | `package.json`, CODEOWNERS, `tsconfig.json`, `docker-compose.yml` | Services, teams, dependencies, file areas |
| Phase 2: Agent-enriched         | Agent observations during sessions                                | Patterns, conventions, gotchas            |
| Phase 3: Full graph (if needed) | Migration to dedicated graph DB                                   | Complex queries, path finding             |

**Task-aware context selection:**

Given a task prompt, the system identifies relevant context by:

```
1. Parse task prompt for file paths, service names, feature areas
2. Look up relevant services in repo_knowledge
3. Find owning team for those services
4. Pull team conventions
5. Pull service-level dependencies
6. Compose focused context (not everything, just what's relevant)
```

Example: Task mentions "auth module" and "JWT validation":

```
Relevant context assembled:
- Service: @enzo/auth (src/auth/)
- Team: Platform Security
- Conventions: [Platform Security team conventions]
- Dependencies: jose@5.2, @enzo/middleware
- Known patterns: Custom JWT validator, NOT shared middleware
- File areas: src/auth/jwt-validator.ts, src/auth/helpers.ts
```

### 4.6 Organizational memory

Sessions generate knowledge. Most of it is ephemeral. Some of it is worth remembering.
Organizational memory captures the important bits.

**`session_learnings` table:**

```sql
CREATE TABLE session_learnings (
  id TEXT PRIMARY KEY,
  repo_owner TEXT NOT NULL,
  repo_name TEXT NOT NULL,
  learning_type TEXT NOT NULL,     -- 'gotcha', 'pattern', 'convention', 'workaround'
  content TEXT NOT NULL,           -- The actual learning
  file_area TEXT,                  -- Optional: which part of codebase this applies to
  source_session_id TEXT NOT NULL,
  confidence REAL DEFAULT 0.5,    -- 0.0 to 1.0
  times_validated INTEGER DEFAULT 0,
  times_contradicted INTEGER DEFAULT 0,
  created_at INTEGER NOT NULL,
  expires_at INTEGER,              -- NULL = never expires, otherwise unix timestamp
  promoted_to_pr TEXT,             -- PR URL if promoted to CLAUDE.md update
  UNIQUE(repo_owner, repo_name, content)  -- Prevent exact duplicates
);
```

**Confidence scoring:**

```
Initial confidence: 0.5
On validation (same finding in another session): confidence += 0.15
On contradiction (opposite finding): confidence -= 0.20
Minimum: 0.0
Maximum: 1.0
```

Only learnings with `confidence > 0.7` are included in session context.

**Lifecycle:**

```
Session generates learning (confidence: 0.5)
    |
    v
Stored in session_learnings
    |
    v
Subsequent session in same area validates it (confidence: 0.65)
    |
    v
Another session validates it (confidence: 0.80)
    |
    v
Learning included in future session context
    |
    v
After 5+ validations: candidate for CLAUDE.md promotion
    |
    v
Agent creates PR to add learning to CLAUDE.md
    |
    v
Human reviews and merges (or rejects)
```

**Expiry rules:**

- Unvalidated learnings (confidence < 0.7) expire after 30 days
- Validated learnings don't expire unless contradicted
- Contradicted learnings (confidence < 0.3) are deleted immediately

**Pollution prevention:**

What DOESN'T go into organizational memory:

- Secrets or credentials (detected via regex patterns)
- Temporary workarounds ("I'll fix this properly later")
- Findings from failed sessions (quality score < 30)
- Extremely specific findings ("line 47 of file X had a typo")
- Cross-repo learnings (scoped to repo by default)

What DOES go into organizational memory:

- Recurring gotchas ("this module has an undocumented dependency on X")
- Convention discoveries ("this repo uses dprint, not Prettier")
- API patterns ("the analytics service requires ISO-8601 timestamps")
- Build/test knowledge ("run `npm run db:setup` before integration tests")

---

## 5. Autonomy and orchestration layer

This is L2. It's the most ambitious part of Leo and the last to ship. Everything in sections 3 and 4
must be working reliably before L2 makes sense.

### 5.1 The L1/L2 boundary

The boundary between L1 and L2 is clean and deliberate.

**L1** is human-directed. One session, one prompt, one task. The platform makes that session better
(context, feedback, quality scoring), but a human is always the initiator and the scope is always a
single session.

L1 must be rock-solid before L2 begins. If single-task execution is unreliable, multi-task
orchestration will amplify that unreliability.

**L2** is goal-directed. Multiple sessions, coordinated by an orchestrator, working toward a larger
goal. L2 is additive infrastructure — new Durable Objects, new D1 tables, new workers. It does NOT
modify the Session DO.

**The key architectural principle:**

```
Sessions don't know they're part of a goal.
```

L2 orchestrates L1 sessions. A session created by the GoalOrchestrator is indistinguishable from a
session created by a human. Same DO, same lifecycle, same quality scoring, same feedback loops. The
orchestrator is just another "user" that happens to be a program.

This means:

- All L1 quality infrastructure applies to L2 sessions automatically
- If L2 breaks, L1 sessions continue working normally
- L2 can be disabled entirely without affecting existing functionality
- Testing L2 means testing orchestration logic, not re-testing session execution

**Opt-in triggers for L2:**

| Trigger           | Source             | How it works                         |
| ----------------- | ------------------ | ------------------------------------ |
| Linear label      | Linear             | Issue labeled `goal:decompose`       |
| Web UI            | User               | Explicit "Create Goal" action        |
| Proactive trigger | CronTrigger Worker | Detected issue matches trigger rules |
| API               | External           | `POST /goals` endpoint               |

### 5.2 GoalOrchestrator Durable Object

The GoalOrchestrator is a new Durable Object, separate from the Session DO.

**Why a new DO (not just D1)?**

| Requirement                              | D1                               | Durable Object            |
| ---------------------------------------- | -------------------------------- | ------------------------- |
| Strong consistency for state transitions | No (eventually consistent reads) | Yes                       |
| Alarm scheduling for heartbeat/polling   | No                               | Yes                       |
| WebSocket support for real-time progress | No                               | Yes                       |
| Isolation per goal                       | Possible but messy               | Natural (one DO per goal) |
| SQLite for local state                   | No                               | Yes                       |

**Naming convention:**

```
DO name: goal:goal_<id>
Example: goal:goal_abc123def
```

**GoalOrchestrator SQLite schema:**

```sql
-- Goal state
CREATE TABLE goal (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  description TEXT,
  repo_owner TEXT NOT NULL,
  repo_name TEXT NOT NULL,
  source TEXT NOT NULL,           -- 'linear', 'web', 'api', 'proactive'
  source_ref TEXT,                -- Linear issue ID, etc.
  status TEXT DEFAULT 'planning', -- 'planning', 'approved', 'executing',
                                  -- 'paused', 'completed', 'failed', 'cancelled'
  priority TEXT DEFAULT 'medium', -- 'low', 'medium', 'high', 'critical'
  approval_policy TEXT DEFAULT 'auto', -- 'auto', 'manual', 'dry_run'
  plan_session_id TEXT,           -- Session ID of the planner agent
  created_by TEXT NOT NULL,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);

-- Tasks within the goal
CREATE TABLE tasks (
  id TEXT PRIMARY KEY,
  goal_id TEXT NOT NULL,
  title TEXT NOT NULL,
  description TEXT,
  task_type TEXT DEFAULT 'code',  -- 'code', 'test', 'docs', 'review', 'deploy'
  status TEXT DEFAULT 'pending',  -- 'pending', 'blocked', 'ready', 'dispatched',
                                  -- 'running', 'completed', 'failed', 'cancelled'
  session_id TEXT,                -- Session DO ID (set when dispatched)
  branch_name TEXT,               -- Branch created by this task
  pr_url TEXT,                    -- PR created by this task
  pr_number INTEGER,
  depends_on TEXT,                -- JSON array of task IDs this depends on
  parallel_group TEXT,            -- Tasks in same group can run concurrently
  order_index INTEGER DEFAULT 0,
  estimated_complexity TEXT,      -- 'trivial', 'simple', 'moderate', 'complex'
  quality_score REAL,             -- Quality score after completion
  retry_count INTEGER DEFAULT 0,
  max_retries INTEGER DEFAULT 2,
  error_message TEXT,
  dispatched_at INTEGER,
  completed_at INTEGER,
  FOREIGN KEY (goal_id) REFERENCES goal(id)
);

-- Human-in-the-loop gates
CREATE TABLE gates (
  id TEXT PRIMARY KEY,
  goal_id TEXT NOT NULL,
  task_id TEXT,                   -- NULL = goal-level gate
  gate_type TEXT NOT NULL,        -- 'plan_approval', 'task_approval', 'risk_review',
                                  -- 'infra_change', 'security_review'
  reason TEXT NOT NULL,
  risk_factors TEXT,              -- JSON array of risk factor descriptions
  status TEXT DEFAULT 'pending',  -- 'pending', 'approved', 'rejected', 'expired'
  responded_by TEXT,
  response_note TEXT,
  created_at INTEGER NOT NULL,
  expires_at INTEGER NOT NULL,    -- Gates expire after 24h
  responded_at INTEGER,
  FOREIGN KEY (goal_id) REFERENCES goal(id),
  FOREIGN KEY (task_id) REFERENCES tasks(id)
);

-- Execution log
CREATE TABLE execution_log (
  id TEXT PRIMARY KEY,
  goal_id TEXT NOT NULL,
  event_type TEXT NOT NULL,       -- 'task_dispatched', 'task_completed', 'task_failed',
                                  -- 'gate_created', 'gate_responded', 'goal_status_change'
  task_id TEXT,
  details TEXT,                   -- JSON
  created_at INTEGER NOT NULL,
  FOREIGN KEY (goal_id) REFERENCES goal(id)
);
```

**Alarm-driven state machine:**

The GoalOrchestrator uses Cloudflare Durable Object alarms to drive its dispatch loop. No external
polling needed.

```
Alarm fires every 30 seconds while goal is 'executing'
    |
    v
Check for ready tasks (all dependencies completed)
    |
    +-- Ready tasks found
    |       |
    |       v
    |   Check parallelism limits (max 3 concurrent)
    |       |
    |       v
    |   Dispatch task: create session, send prompt
    |       |
    |       v
    |   Schedule next alarm (30s)
    |
    +-- No ready tasks
    |       |
    |       v
    |   All tasks completed? --> Goal complete
    |       |
    |       v
    |   Tasks still running? --> Schedule next alarm
    |       |
    |       v
    |   All remaining blocked? --> Check for deadlock
    |
    +-- Gate pending
            |
            v
        Pause dispatch until gate is resolved
        Schedule alarm for gate expiry check
```

### 5.3 Goal decomposition

The decomposition flow takes a goal and turns it into a set of executable tasks.

**Full flow:**

```
+-------------------+
| Trigger arrives   |
| (Linear, Web, API)|
+--------+----------+
         |
         v
+--------+----------+
| GoalOrchestrator  |
| DO created        |
+--------+----------+
         |
         v
+--------+----------+
| Planner agent     |
| session runs      |
| (2-5 min)         |
+--------+----------+
         |
         v
+--------+----------+
| Planner produces  |
| JSON task list    |
+--------+----------+
         |
         v
+--------+----------+        +------------------+
| Validate plan     +------->| Gate: manual     |
| Check risk        |        | plan approval    |
+--------+----------+        | (if policy =     |
         |                   |  'manual')       |
         v                   +--------+---------+
+--------+----------+                 |
| Store tasks with  |<----------------+
| dependencies      |       (approved)
+--------+----------+
         |
         v
+--------+----------+
| Dispatch loop     |
| begins            |
+--------+----------+
         |
    +----+----+
    |         |
    v         v
+---+---+ +---+---+
|Task 1 | |Task 2 |    (parallel, no deps)
+---+---+ +---+---+
    |         |
    +----+----+
         |
         v
    +----+----+
    |Task 3   |             (depends on 1 and 2)
    +----+----+
         |
         v
    +----+----+
    |Task 4   |             (depends on 3)
    +----+----+
         |
         v
+--------+----------+
| All tasks done    |
+--------+----------+
         |
         v
+--------+----------+
| Compose result    |
| Notify source     |
| (Linear, Slack)   |
+-------------------+
```

**Planner agent prompt structure:**

```
You are a task planner for the {repo_owner}/{repo_name} codebase.

GOAL:
{goal_title}
{goal_description}

REPOSITORY CONTEXT:
{repo_claude_md}
{repo_knowledge_summary}

CONSTRAINTS:
- Each task must be independently executable in a single coding session
- Tasks should produce exactly one PR each
- Identify file-level dependencies between tasks
- Mark tasks that can run in parallel
- Estimate complexity: trivial, simple, moderate, complex

OUTPUT FORMAT (JSON):
{
  "tasks": [
    {
      "title": "Create user_preferences DB migration",
      "description": "...",
      "task_type": "code",
      "depends_on": [],
      "parallel_group": "A",
      "estimated_complexity": "simple",
      "files_likely_touched": ["src/db/migrations/...", "src/db/schema.ts"],
      "acceptance_criteria": ["Migration creates table", "Rollback works"]
    },
    ...
  ],
  "risk_assessment": "low|medium|high",
  "estimated_total_duration": "2-4 hours",
  "notes": "..."
}
```

**Task dispatch:**

When the GoalOrchestrator dispatches a task, it creates a standard Open-Inspect session using the
existing API:

```typescript
// GoalOrchestrator dispatching a task
const session = await createSession({
  repoOwner: goal.repo_owner,
  repoName: goal.repo_name,
  title: `[Leo] ${task.title}`,
  model: bestModelForRepo,
});

await enqueuePrompt({
  sessionId: session.sessionId,
  content: buildTaskPrompt(task, goal),
  authorId: "orchestrator",
  source: "orchestrator",
  callbackContext: {
    goalId: goal.id,
    taskId: task.id,
    source: "orchestrator",
  },
});
```

The `callbackContext` pattern already exists in the codebase (used by Slack and Linear bots). The
GoalOrchestrator uses the same pattern to receive completion callbacks.

**On task completion:**

```
execution_complete callback received
    |
    v
Update task status in GoalOrchestrator SQLite
    |
    v
Record quality score
    |
    v
Check if dependent tasks are now unblocked
    |
    v
Schedule alarm for next dispatch cycle
```

**On task failure:**

```
Task failed
    |
    v
retry_count < max_retries?
    |
    +-- Yes --> Retry with modified prompt (include failure context)
    |
    +-- No --> Mark task as failed
               |
               v
          Can goal continue without this task?
               |
               +-- Yes --> Skip, continue with remaining tasks
               |
               +-- No --> Pause goal, escalate to human
```

### 5.4 Multi-agent coordination

Multiple sessions working on the same codebase need coordination. Without it, you get merge
conflicts, duplicate work, and race conditions.

**Supervision pattern:**

```
+---------------------+
| GoalOrchestrator    |
| (Supervisor)        |
+----------+----------+
           |
    +------+------+------+
    |      |      |      |
    v      v      v      v
 +----+ +----+ +----+ +----+
 | S1 | | S2 | | S3 | | S4 |
 +----+ +----+ +----+ +----+
 Sessions (workers) -- no direct communication
```

This is a supervisor pattern, NOT peer-to-peer. Individual sessions never talk to each other. The
GoalOrchestrator is the single point of coordination.

Why not peer-to-peer? Because sessions are sandboxed. They cant see each others state. And
peer-to-peer coordination is vastly more complex to debug.

**File conflict prevention:**

The planner identifies which files each task will likely touch. The orchestrator uses this to
serialize tasks that overlap:

```
Task A: touches src/auth/login.ts, src/auth/helpers.ts
Task B: touches src/auth/helpers.ts, src/auth/middleware.ts
Task C: touches src/ui/settings.tsx

Conflict: A and B both touch src/auth/helpers.ts
Decision: A and B run sequentially. C runs in parallel with both.
```

If the planner can't predict file overlap accurately, the orchestrator defaults to sequential
execution and learns from the actual file changes.

**Merge conflict resolution:**

If a merge conflict does occur (the planner missed a dependency), the orchestrator creates a
"resolve conflict" task:

```
Merge conflict detected between Task A branch and Task B branch
    |
    v
Create Task C: "Resolve merge conflict between branch-a and branch-b"
    |
    v
Task C gets both branches as context and resolves the conflict
    |
    v
Task C creates a PR that merges both branches cleanly
```

**Parallelism limits:**

| Limit                           | Value | Why                                               |
| ------------------------------- | ----- | ------------------------------------------------- |
| Max parallel sessions per goal  | 3     | Prevent resource exhaustion                       |
| Max active goals                | 10    | Keep the system manageable                        |
| Max total sessions across goals | 20    | Modal sandbox limits                              |
| Max tasks per goal              | 15    | Goals beyond this should be broken into sub-goals |

**Communication:**

The GoalOrchestrator uses the existing `callbackContext` pattern:

```typescript
callbackContext: {
  goalId: 'goal_abc123',
  taskId: 'task_def456',
  source: 'orchestrator',
}
```

When the control plane receives an `execution_complete` event for a message with orchestrator
callback context, it routes the completion notification to the GoalOrchestrator DO (same pattern as
Slack/Linear bot callbacks).

### 5.5 Proactive agent triggers

L2 enables agents that notice and fix problems without being asked. This is powerful but potentially
noisy. The design prioritizes signal over noise.

**Three tiers:**

```
+--------+----------------------------+--------------------------------------+
| Tier   | Category                   | Examples                             |
+--------+----------------------------+--------------------------------------+
| Tier 1 | Auto-fix (silent)          | - Doc entropy above threshold        |
|        |                            | - Lint violations on main            |
|        |                            | - Lockfile inconsistencies            |
+--------+----------------------------+--------------------------------------+
| Tier 2 | Auto-fix + notify          | - Failing CI on main branch          |
|        |                            | - Security CVE patches (non-critical)|
|        |                            | - Minor dependency updates           |
+--------+----------------------------+--------------------------------------+
| Tier 3 | Requires approval          | - Major dependency upgrades          |
|        |                            | - Architecture suggestions           |
|        |                            | - Test coverage gap identification   |
+--------+----------------------------+--------------------------------------+
```

**CronTrigger Worker:**

A separate Cloudflare Worker with cron triggers:

```
+------------------------+------------+-----------------------------------+
| Schedule               | Frequency  | What it checks                    |
+------------------------+------------+-----------------------------------+
| CI status              | Every 15m  | Main branch CI health             |
| Dependency scanning    | Every 6h   | npm audit, pip-audit results      |
| Code quality           | Every 24h  | Lint, type errors, test coverage  |
| Doc entropy            | Every 24h  | Entropy scores above threshold    |
| Lockfile consistency   | Every 24h  | package-lock.json drift           |
+------------------------+------------+-----------------------------------+
```

**Noise prevention (non-negotiable):**

| Mechanism            | How it works                                                                                 |
| -------------------- | -------------------------------------------------------------------------------------------- |
| Deduplication hashes | SHA-256 of (repo + trigger_type + relevant_content) prevents duplicate triggers              |
| Rate limiting        | Max 3 proactive sessions per repo per day                                                    |
| Cooldowns            | 24-hour cooldown after a proactive session fails                                             |
| Repo opt-in          | Proactive triggers are disabled by default. Must be enabled per-repo via IntegrationSettings |
| Severity thresholds  | Only trigger above configurable severity levels                                              |
| Business hours       | Tier 2 and 3 triggers only fire during configured business hours                             |
| Snooze               | Users can snooze specific trigger types for 7/30/90 days                                     |

### 5.6 Human-in-the-loop gates

Some changes should never be automated end-to-end, regardless of how confident the agent is. Gates
provide hard stops where human judgment is required.

**Always require approval for:**

```
+----------------------------------+------------------------------------------+
| Trigger                          | Why                                      |
+----------------------------------+------------------------------------------+
| Terraform / infrastructure       | Infrastructure changes affect all users  |
| Database migrations              | Schema changes can't be easily rolled    |
|                                  |   back                                   |
| Auth / authorization code        | Security-sensitive by definition         |
| Environment variables / secrets  | Credential exposure risk                 |
| Breaking dependency bumps        | May cause cascading failures             |
| Changes affecting >10 files      | Scope too large for automated confidence |
| Changes affecting >500 lines     | Same as above                            |
| HIPAA-relevant code paths        | Regulatory compliance requirement        |
| Payment processing code          | Financial risk                           |
| Audit logging changes            | Compliance audit trail integrity         |
+----------------------------------+------------------------------------------+
```

**Gate lifecycle:**

```
GoalOrchestrator detects gate-worthy change
    |
    v
Gate created in gates table
    |
    v
Slack notification sent with full context:
  - What the task is doing
  - Which files are changing
  - Why the gate was triggered
  - Risk factors
  - One-click approve / reject buttons
    |
    v
Task paused, waiting for response
    |
    v
+-- Human approves --> Task proceeds, gate logged in audit_log
|
+-- Human rejects --> Task cancelled, orchestrator re-plans
|                     (may create alternative task that avoids the gate)
|
+-- Human modifies --> Task updated with new instructions, re-dispatched
|
+-- 24 hours pass --> Gate expired, task cancelled, human notified
```

**Gate context (what the human sees in Slack):**

```
:rotating_light: Approval Required: Database Migration

Goal: Add user preference settings (#goal_abc123)
Task: Create user_preferences table (#task_def456)

This task wants to create a database migration:
  - CREATE TABLE user_preferences (...)
  - Adds 3 columns, 2 indexes
  - Estimated impact: New table, no existing data affected

Risk factors:
  - Database migration (always requires approval)
  - First migration by this agent on this repo

[Approve]  [Reject]  [View PR]  [Modify Instructions]
```

---

## 6. System interaction diagrams

The three systems (Quality, Context, Orchestration) don't operate independently. They form
reinforcing feedback loops.

### How the systems connect

**Quality informs Context:**

```
High quality scores on sessions using specific context
    --> That context is validated (entropy stays low)
    --> Model routing data updated (this model works well here)

Low quality scores on sessions
    --> Entropy increases for the relevant documentation
    --> Failure patterns extracted and stored as learnings
    --> Model routing adjusted (try a different model)
```

**Context affects Quality:**

```
Better context injected at session start
    --> Agent produces better output
    --> Higher quality scores
    --> Positive reinforcement loop

Stale context injected
    --> Agent gets confused, follows outdated patterns
    --> Lower quality scores
    --> Entropy scoring flags the stale context
    --> Human reviews and refreshes (or agent proposes update)
    --> Next session gets fresh context
    --> Quality improves
```

**Goal Engine uses both:**

```
Planner agent receives repo context for intelligent decomposition
    --> Better task scoping
    --> Higher per-task quality

Task quality scores determine if goal is progressing
    --> Low scores trigger retries or escalation
    --> High scores unblock dependent tasks

Failed tasks trigger context review
    --> Why did this task fail?
    --> Was context missing or stale?
    --> Update context for future tasks in same goal
```

### Full system architecture

```
+-----------------------------------------------------------------------------------+
|                                    CLIENTS                                         |
|  +----------+    +----------+    +-----------+    +-----------+    +----------+    |
|  |   Web    |    |  Slack   |    |  GitHub   |    |  Linear   |    |  Cron    |    |
|  | (Next.js)|    |   Bot    |    |   Bot     |    |   Bot     |    | Trigger  |    |
|  +----+-----+    +----+-----+    +-----+-----+    +-----+-----+    +----+-----+    |
|       |               |               |               |               |            |
+-------+---------------+---------------+---------------+---------------+------------+
        |               |               |               |               |
        v               v               v               v               v
+-----------------------------------------------------------------------------------+
|                         CONTROL PLANE (Cloudflare Workers)                         |
|                                                                                   |
|  +---------------------------+    +---------------------------+                   |
|  |      Session DO           |    |   GoalOrchestrator DO     |                   |
|  |  (one per session)        |    |   (one per goal)  [L2]    |                   |
|  |                           |    |                           |                   |
|  |  +-----+ +----------+    |    |  +------+ +----------+   |                   |
|  |  |SQLite| |WebSocket |    |    |  |SQLite| |  Alarm   |   |                   |
|  |  |State | |   Hub    |    |    |  |State | |  Loop    |   |                   |
|  |  +-----+ +----------+    |    |  +------+ +----------+   |                   |
|  |  +-----+ +----------+    |    |  +------+ +----------+   |                   |
|  |  |Msg   | |Sandbox   |    |    |  |Task  | |  Gate    |   |                   |
|  |  |Queue | |Lifecycle  |    |    |  |DAG   | | Manager  |   |                   |
|  |  +-----+ +----------+    |    |  +------+ +----------+   |                   |
|  +---------------------------+    +---------------------------+                   |
|                                                                                   |
|  +---------------------------+    +---------------------------+                   |
|  |         D1 Database       |    |        KV Cache           |                   |
|  |                           |    |                           |                   |
|  |  session_index            |    |  repos_cache              |                   |
|  |  repo_secrets             |    +---------------------------+                   |
|  |  integration_settings     |                                                    |
|  |  user_scm_tokens          |                                                    |
|  |  model_preferences        |                                                    |
|  |  ......................... |                                                    |
|  |  session_quality     [M1] |                                                    |
|  |  pr_session_map      [M2] |                                                    |
|  |  repo_context        [M6] |                                                    |
|  |  org_instructions    [M6] |                                                    |
|  |  repo_knowledge      [M6] |                                                    |
|  |  session_learnings   [M6] |                                                    |
|  |  repo_quality_profile[M1] |                                                    |
|  |  goals               [M7] |                                                    |
|  |  tasks (D1 index)    [M7] |                                                    |
|  |  audit_log           [M8] |                                                    |
|  +---------------------------+                                                    |
+--------------------------------------+--------------------------------------------+
                                       |
                                       | WebSocket
                                       |
+--------------------------------------+--------------------------------------------+
|                          DATA PLANE (Modal)                                       |
|                                                                                   |
|  +---------------------------+    +---------------------------+                   |
|  |     Session Sandbox       |    |     Session Sandbox       |                   |
|  |                           |    |                           |                   |
|  |  +----------+  +-------+  |    |  +----------+  +-------+  |                   |
|  |  |Supervisor|  |OpenCode|  |    |  |Supervisor|  |OpenCode|  |                   |
|  |  +----------+  +-------+  |    |  +----------+  +-------+  |                   |
|  |  +----------+  +-------+  |    |  +----------+  +-------+  |                   |
|  |  | WS Bridge|  |  Git  |  |    |  | WS Bridge|  |  Git  |  |                   |
|  |  +----------+  +-------+  |    |  +----------+  +-------+  |                   |
|  +---------------------------+    +---------------------------+                   |
|                                                                                   |
|  +-------------------+  +-------------------+  +--------------------+             |
|  | Warm Pool          |  | Snapshot Storage  |  | Pre-built Images   |             |
|  +-------------------+  +-------------------+  +--------------------+             |
+-----------------------------------------------------------------------------------+

PIPELINES:

Quality Pipeline     Context Pipeline     Orchestration Pipeline
================     ================     ======================
session.* events     repo_context         goal.created
  |                    |                    |
  v                    v                    v
Quality scoring      Context injection   Task decomposition
  |                    |                    |
  v                    v                    v
session_quality      Entropy scoring     Task dispatch
  |                    |                    |
  v                    v                    v
repo_quality_profile session_learnings   Completion tracking
  |                    |                    |
  v                    v                    v
Model routing        Knowledge graph     Gate management
  |                    |                    |
  +--------+-----------+--------+-----------+
           |                    |
           v                    v
    Feedback loops       Audit trail
    (CI, review)         (audit_log)
```

### The reinforcing loop

When all three systems are active, they create a virtuous cycle:

```
Better context
    |
    v
Better agent output -----> Higher quality scores
    |                              |
    v                              v
More reliable PRs          More data for model routing
    |                              |
    v                              v
More trust from reviewers   Smarter model selection
    |                              |
    v                              v
Faster merge times          Better context for next session
    |                              |
    v                              v
More throughput             More learnings captured
    |                              |
    +-------> Feeds back into better context
```

This is the flywheel. It starts slow. Each component adds a small improvement. But the improvements
compound. Over six months, the system should be measurably better at working on Enzo Health's
codebase than it was at launch — not because the models improved, but because the system accumulated
knowledge, refined context, and learned from feedback.

---

## 7. Milestone roadmap

Eight milestones, roughly sequential with some parallel work. Target: all milestones complete by
EOY 2026.

### Milestone summary

```
+---------+-----------------------------------+-------------------------------+-------------+
| MS      | Focus                             | Key Deliverables              | Depends On  |
+---------+-----------------------------------+-------------------------------+-------------+
| M1      | Measurement and                   | session_quality table         | None        |
|         | observability                     | Quality score computation     |             |
|         |                                   | Analytics API endpoints       |             |
|         |                                   | Basic quality dashboard       |             |
+---------+-----------------------------------+-------------------------------+-------------+
| M2      | L1 pipeline foundation            | Improved session lifecycle    | M1          |
|         |                                   | pr_session_map table          |             |
|         |                                   | Structured prompt templates   |             |
|         |                                   | Message source tracking       |             |
+---------+-----------------------------------+-------------------------------+-------------+
| M3      | Agent testing and                 | Agents run tests pre-PR       | M2          |
|         | visual proof                      | Screenshot capture for UI     |             |
|         |                                   | Test result event types       |             |
|         |                                   | Test-aware quality scoring    |             |
+---------+-----------------------------------+-------------------------------+-------------+
| M4      | Closed review loop                | Review feedback routing       | M2, M3      |
|         |                                   | Auto-iteration (opt-in)       |             |
|         |                                   | CI failure loop               |             |
|         |                                   | Iteration budget per session  |             |
+---------+-----------------------------------+-------------------------------+-------------+
| M5      | PR risk scoring                   | Risk computation engine       | M2          |
|         |                                   | Routing rules (auto/review)   |             |
|         |                                   | Risk badges in web UI         |             |
|         |                                   | Configurable thresholds       |             |
+---------+-----------------------------------+-------------------------------+-------------+
| M6      | Knowledge, context,               | repo_context table + sync     | M1, M4      |
|         | and entropy                       | org_instructions table        |             |
|         |                                   | Context injection pipeline    |             |
|         |                                   | Entropy scoring               |             |
|         |                                   | Knowledge graph MVP           |             |
|         |                                   | Organizational memory         |             |
+---------+-----------------------------------+-------------------------------+-------------+
| M7      | L2 goal engine                    | GoalOrchestrator DO           | M4, M5, M6  |
|         |                                   | Goal decomposition            |             |
|         |                                   | Task DAG and dispatch         |             |
|         |                                   | Planner agent prompt          |             |
|         |                                   | Multi-session coordination    |             |
+---------+-----------------------------------+-------------------------------+-------------+
| M8      | Background agents                 | CronTrigger Worker            | M7          |
|         | and autonomy                      | Proactive trigger tiers       |             |
|         |                                   | Human-in-the-loop gates       |             |
|         |                                   | Audit trail (audit_log)       |             |
|         |                                   | Noise prevention systems      |             |
+---------+-----------------------------------+-------------------------------+-------------+
```

### Timeline (Gantt-style)

```
2026
       Q1            Q2            Q3            Q4
   Jan Feb Mar   Apr May Jun   Jul Aug Sep   Oct Nov Dec
    |   |   |     |   |   |     |   |   |     |   |   |
M1  =========
    Measurement & Observability

M2      =========
        L1 Pipeline Foundation

M3          =========
            Agent Testing & Visual Proof

M4              ===========
                Closed Review Loop

M5          =========
            PR Risk Scoring
                          (M4 & M5 partially parallel)

M6                  ==============
                    Knowledge, Context & Entropy

M7                              ==============
                                L2 Goal Engine

M8                                      ==============
                                        Background Agents & Autonomy

    |   |   |     |   |   |     |   |   |     |   |   |
    Jan Feb Mar   Apr May Jun   Jul Aug Sep   Oct Nov Dec

Legend:
=====  Active development
.....  Stabilization / iteration

Key Gates:
  * End of M4: L1 feedback loop fully operational
  * End of M6: Context system validated with quality data
  * End of M7: L2 architecture validated with pilot goals
  * End of M8: Full autonomy system in production
```

### Milestone details

**M1: Measurement and Observability**

Everything starts here. Can't improve what you don't measure.

Deliverables:

- `session_quality` D1 table with full schema
- `message_quality` in DO SQLite
- Quality score computation (all 5 components)
- `repo_quality_profile` aggregation (cron or on-write)
- `GET /api/quality/sessions` — paginated quality data
- `GET /api/quality/repos/:owner/:name` — repo quality profile
- Basic dashboard page in web UI (quality distribution, trends)
- Event emission for `quality.scored`

Exit criteria: Every session that produces a PR gets a quality score within 5 minutes of PR
creation. Dashboard shows 30-day quality trends.

**M2: L1 Pipeline Foundation**

The plumbing that makes feedback loops possible.

Deliverables:

- `pr_session_map` D1 table
- PR-to-session mapping on artifact creation
- `github-bot` webhook handler for `pull_request_review` events
- `github-bot` webhook handler for `check_run.completed` events
- Session lookup by PR (via `pr_session_map`)
- Structured prompt templates for review feedback and CI failures

Exit criteria: When a PR created by an agent receives a review, the system can identify the
originating session and route feedback to it.

**M3: Agent Testing and Visual Proof**

Agents should run tests before creating PRs. And capture screenshots for UI changes.

Deliverables:

- OpenCode instructions to run tests before PR creation
- Test result parsing from sandbox events
- `test_result` event type
- Screenshot capture via Playwright for UI-touching changes
- Test results feed into CIScore component
- Screenshots stored as artifacts

Exit criteria: 80% of agent PRs include test results. UI-touching PRs include before/after
screenshots.

**M4: Closed Review Loop**

The most valuable milestone. This is where sessions start learning from feedback.

Deliverables:

- Review feedback routing (github-bot → existing session)
- Auto-iteration on review feedback (opt-in per repo)
- Auto-iteration on CI failure (opt-in per repo)
- Iteration budget: max 3 rounds, 60s cooldown
- Kill switch in IntegrationSettings
- Iteration count tracked in session_quality
- `quality.iteration` event emission

Exit criteria: An agent creates a PR, receives review feedback, iterates without human intervention,
and pushes an updated commit. End-to-end, automated.

**M5: PR Risk Scoring**

Not all PRs need the same level of review. Route them appropriately.

Deliverables:

- Risk score computation (all 8 factors)
- Risk classification (low/medium/high/critical)
- Risk labels on GitHub PRs
- Risk badges in web UI
- Configurable thresholds per repo via IntegrationSettings
- Auto-merge for low-risk PRs (opt-in, disabled by default)

Exit criteria: Every agent PR gets a risk score. Routing rules are configurable per repo.

**M6: Knowledge, Context, and Entropy**

The context system. This is where agent output quality takes a step function jump.

Deliverables:

- `repo_context` table, sync pipeline, ingestion from Git
- `org_instructions` table, admin UI for editing
- Context injection at all three injection points
- Entropy scoring computation
- Entropy-based context filtering
- `repo_knowledge` table (knowledge graph MVP)
- `session_learnings` table, confidence scoring
- `context_observations` table
- Learning promotion flow (to CLAUDE.md PR)

Exit criteria: Sessions on repos with CLAUDE.md show measurably higher quality scores than sessions
without. Entropy scoring correctly flags stale docs.

**M7: L2 Goal Engine**

Multi-session orchestration. The most complex milestone.

Deliverables:

- GoalOrchestrator Durable Object
- `goals` and `tasks` D1 index tables
- Goal decomposition flow (planner agent)
- Task DAG scheduling with dependency resolution
- Multi-session coordination (parallelism limits, conflict prevention)
- Goal progress streaming via WebSocket
- Goal dashboard in web UI
- Linear integration (goal:decompose label trigger)

Exit criteria: A goal with 3+ tasks is successfully decomposed and executed with proper dependency
ordering. All tasks produce PRs. Quality is tracked per-goal.

**M8: Background Agents and Autonomy**

Proactive agents and safety infrastructure.

Deliverables:

- CronTrigger Worker with configurable schedules
- Proactive trigger tiers (1/2/3)
- Human-in-the-loop gate system (Slack approval flow)
- `audit_log` table
- Noise prevention (dedup, rate limiting, cooldowns, opt-in)
- Gate expiry (24h timeout)
- Dry-run mode for goals
- Atomic goal cancellation

Exit criteria: Proactive triggers detect and fix a real issue (CI failure, lint violation) without
human initiation. Gate system successfully pauses a task and resumes after human approval.

---

## 8. Data model reference

All new tables introduced by Project Leo. Organized by storage location.

### D1 tables (shared global state)

**`session_quality`** (M1)

Per-session quality scores. Primary quality data store.

```sql
CREATE TABLE session_quality (
  id TEXT PRIMARY KEY,
  session_id TEXT NOT NULL UNIQUE,
  repo_owner TEXT NOT NULL,
  repo_name TEXT NOT NULL,

  -- Composite score
  quality_score REAL NOT NULL,         -- 0-100

  -- Component scores
  execution_score REAL NOT NULL,       -- 0-100
  ci_score REAL,                       -- 0-100, NULL if no CI
  review_score REAL,                   -- 0-100, NULL if no review
  artifact_score REAL NOT NULL,        -- 0-100
  efficiency_score REAL NOT NULL,      -- 0-100

  -- Metadata
  model TEXT NOT NULL,                 -- Model used (primary)
  source TEXT NOT NULL,                -- 'web', 'slack', 'github', 'linear', 'orchestrator'
  trigger_type TEXT,                   -- 'manual', 'review_feedback', 'ci_failure', 'proactive'

  -- Efficiency metrics
  total_tokens INTEGER,
  total_tool_calls INTEGER,
  wall_time_ms INTEGER,
  iteration_count INTEGER DEFAULT 1,

  -- PR data (if applicable)
  pr_number INTEGER,
  pr_merged INTEGER DEFAULT 0,        -- 0 or 1
  pr_risk_score REAL,                 -- 0-100
  pr_time_to_merge_ms INTEGER,

  -- Timestamps
  session_created_at INTEGER NOT NULL,
  scored_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);

CREATE INDEX idx_sq_repo ON session_quality(repo_owner, repo_name);
CREATE INDEX idx_sq_model ON session_quality(model);
CREATE INDEX idx_sq_scored_at ON session_quality(scored_at);
CREATE INDEX idx_sq_source ON session_quality(source);
```

**`pr_session_map`** (M2)

Maps pull requests back to their originating sessions.

```sql
CREATE TABLE pr_session_map (
  id TEXT PRIMARY KEY,
  repo_owner TEXT NOT NULL,
  repo_name TEXT NOT NULL,
  pr_number INTEGER NOT NULL,
  session_id TEXT NOT NULL,
  branch_name TEXT,
  iteration_count INTEGER DEFAULT 0,   -- How many feedback iterations
  last_iteration_at INTEGER,
  created_at INTEGER NOT NULL,
  UNIQUE(repo_owner, repo_name, pr_number)
);

CREATE INDEX idx_prm_session ON pr_session_map(session_id);
CREATE INDEX idx_prm_repo_pr ON pr_session_map(repo_owner, repo_name, pr_number);
```

**`repo_context`** (M6)

Repository instruction files with entropy tracking.

```sql
CREATE TABLE repo_context (
  id TEXT PRIMARY KEY,
  repo_owner TEXT NOT NULL,
  repo_name TEXT NOT NULL,
  source_path TEXT NOT NULL,           -- 'CLAUDE.md', '.cursorrules', etc.
  content TEXT NOT NULL,
  content_sha TEXT NOT NULL,           -- SHA-256 of content
  source_commit_sha TEXT,
  entropy_score REAL DEFAULT 0.0,      -- 0.0 = fresh, 1.0 = stale
  token_count INTEGER,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  UNIQUE(repo_owner, repo_name, source_path)
);

CREATE INDEX idx_rc_repo ON repo_context(repo_owner, repo_name);
CREATE INDEX idx_rc_entropy ON repo_context(entropy_score);
```

**`org_instructions`** (M6)

Organization and team level instructions.

```sql
CREATE TABLE org_instructions (
  id TEXT PRIMARY KEY,
  scope TEXT NOT NULL,                 -- 'platform', 'org', 'team'
  scope_id TEXT,                       -- Team name (NULL for platform/org)
  content TEXT NOT NULL,
  content_sha TEXT NOT NULL,
  token_count INTEGER,
  priority INTEGER DEFAULT 0,         -- Higher = takes precedence
  active INTEGER DEFAULT 1,           -- 0 or 1
  created_by TEXT NOT NULL,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  UNIQUE(scope, scope_id)
);
```

**`context_observations`** (M6)

Agent observations about context quality and missing knowledge.

```sql
CREATE TABLE context_observations (
  id TEXT PRIMARY KEY,
  repo_owner TEXT NOT NULL,
  repo_name TEXT NOT NULL,
  session_id TEXT NOT NULL,
  observation_type TEXT NOT NULL,       -- 'convention', 'gotcha', 'missing_doc',
                                       -- 'stale_doc', 'pattern'
  content TEXT NOT NULL,
  file_area TEXT,                      -- Which part of codebase
  confidence REAL DEFAULT 0.5,
  suggested_addition TEXT,             -- Proposed CLAUDE.md addition
  reviewed INTEGER DEFAULT 0,         -- Has a human reviewed this?
  created_at INTEGER NOT NULL
);

CREATE INDEX idx_co_repo ON context_observations(repo_owner, repo_name);
CREATE INDEX idx_co_type ON context_observations(observation_type);
```

**`repo_knowledge`** (M6)

Knowledge graph entities and relationships.

```sql
CREATE TABLE repo_knowledge (
  id TEXT PRIMARY KEY,
  repo_owner TEXT NOT NULL,
  repo_name TEXT NOT NULL,
  entity_type TEXT NOT NULL,           -- 'service', 'team', 'convention',
                                       -- 'dependency', 'pattern', 'file_area'
  entity_id TEXT NOT NULL,
  entity_data TEXT NOT NULL,           -- JSON blob
  relationships TEXT,                  -- JSON array of relationship objects
  source TEXT NOT NULL,                -- 'static_extraction', 'agent_enriched', 'manual'
  confidence REAL DEFAULT 1.0,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  UNIQUE(repo_owner, repo_name, entity_type, entity_id)
);

CREATE INDEX idx_rk_repo ON repo_knowledge(repo_owner, repo_name);
CREATE INDEX idx_rk_type ON repo_knowledge(entity_type);
```

**`session_learnings`** (M6)

Organizational memory from agent sessions.

```sql
CREATE TABLE session_learnings (
  id TEXT PRIMARY KEY,
  repo_owner TEXT NOT NULL,
  repo_name TEXT NOT NULL,
  learning_type TEXT NOT NULL,         -- 'gotcha', 'pattern', 'convention', 'workaround'
  content TEXT NOT NULL,
  file_area TEXT,
  source_session_id TEXT NOT NULL,
  confidence REAL DEFAULT 0.5,
  times_validated INTEGER DEFAULT 0,
  times_contradicted INTEGER DEFAULT 0,
  created_at INTEGER NOT NULL,
  expires_at INTEGER,                  -- NULL = never, else unix timestamp
  promoted_to_pr TEXT,                 -- PR URL if promoted to CLAUDE.md update
  UNIQUE(repo_owner, repo_name, content)
);

CREATE INDEX idx_sl_repo ON session_learnings(repo_owner, repo_name);
CREATE INDEX idx_sl_confidence ON session_learnings(confidence);
CREATE INDEX idx_sl_expires ON session_learnings(expires_at);
```

**`repo_quality_profile`** (M1)

Aggregate quality data per repository.

```sql
CREATE TABLE repo_quality_profile (
  id TEXT PRIMARY KEY,
  repo_owner TEXT NOT NULL,
  repo_name TEXT NOT NULL,
  total_sessions INTEGER DEFAULT 0,
  avg_quality_score REAL,
  median_quality_score REAL,
  best_model TEXT,                     -- Model with highest avg quality
  best_model_avg_score REAL,
  best_model_session_count INTEGER,
  common_failures TEXT,                -- JSON array
  successful_patterns TEXT,            -- JSON array
  pr_merge_rate REAL,                  -- 0.0 to 1.0
  avg_time_to_merge_ms INTEGER,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  UNIQUE(repo_owner, repo_name)
);

CREATE INDEX idx_rqp_repo ON repo_quality_profile(repo_owner, repo_name);
```

**`goals`** (M7)

Goal definitions (D1 index for cross-goal queries).

```sql
CREATE TABLE goals (
  id TEXT PRIMARY KEY,
  title TEXT NOT NULL,
  description TEXT,
  repo_owner TEXT NOT NULL,
  repo_name TEXT NOT NULL,
  source TEXT NOT NULL,                -- 'linear', 'web', 'api', 'proactive'
  source_ref TEXT,                     -- Linear issue ID, etc.
  status TEXT DEFAULT 'planning',      -- 'planning', 'approved', 'executing',
                                       -- 'paused', 'completed', 'failed', 'cancelled'
  priority TEXT DEFAULT 'medium',
  approval_policy TEXT DEFAULT 'auto',
  task_count INTEGER DEFAULT 0,
  completed_task_count INTEGER DEFAULT 0,
  avg_task_quality REAL,
  created_by TEXT NOT NULL,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL
);

CREATE INDEX idx_goals_repo ON goals(repo_owner, repo_name);
CREATE INDEX idx_goals_status ON goals(status);
CREATE INDEX idx_goals_source ON goals(source, source_ref);
```

**`tasks`** (M7, D1 index)

Task index for cross-goal queries. Canonical state lives in GoalOrchestrator DO.

```sql
CREATE TABLE tasks (
  id TEXT PRIMARY KEY,
  goal_id TEXT NOT NULL,
  title TEXT NOT NULL,
  status TEXT DEFAULT 'pending',
  session_id TEXT,
  pr_number INTEGER,
  quality_score REAL,
  created_at INTEGER NOT NULL,
  updated_at INTEGER NOT NULL,
  FOREIGN KEY (goal_id) REFERENCES goals(id)
);

CREATE INDEX idx_tasks_goal ON tasks(goal_id);
CREATE INDEX idx_tasks_session ON tasks(session_id);
CREATE INDEX idx_tasks_status ON tasks(status);
```

**`audit_log`** (M8)

Immutable log of all autonomous decisions. Append-only.

```sql
CREATE TABLE audit_log (
  id TEXT PRIMARY KEY,
  event_type TEXT NOT NULL,            -- 'goal_created', 'task_dispatched',
                                       -- 'gate_created', 'gate_approved',
                                       -- 'gate_rejected', 'gate_expired',
                                       -- 'pr_created', 'pr_auto_merged',
                                       -- 'proactive_trigger', 'goal_cancelled'
  actor TEXT NOT NULL,                 -- User ID or 'system'
  actor_type TEXT NOT NULL,            -- 'human', 'orchestrator', 'cron', 'bot'
  resource_type TEXT NOT NULL,         -- 'goal', 'task', 'gate', 'session', 'pr'
  resource_id TEXT NOT NULL,
  repo_owner TEXT,
  repo_name TEXT,
  details TEXT,                        -- JSON with event-specific data
  created_at INTEGER NOT NULL
);

CREATE INDEX idx_al_type ON audit_log(event_type);
CREATE INDEX idx_al_resource ON audit_log(resource_type, resource_id);
CREATE INDEX idx_al_repo ON audit_log(repo_owner, repo_name);
CREATE INDEX idx_al_created ON audit_log(created_at);
```

### DO SQLite tables

**`message_quality`** (M1, in Session DO)

Per-message quality scores. Stored in the session's own SQLite database.

```sql
-- Added to Session DO schema (session/schema.ts)
CREATE TABLE IF NOT EXISTS message_quality (
  id TEXT PRIMARY KEY,
  message_id TEXT NOT NULL UNIQUE,
  execution_score REAL NOT NULL,       -- 0-100
  tool_call_count INTEGER DEFAULT 0,
  token_count INTEGER DEFAULT 0,
  wall_time_ms INTEGER DEFAULT 0,
  error_count INTEGER DEFAULT 0,
  created_at INTEGER NOT NULL,
  FOREIGN KEY (message_id) REFERENCES messages(id)
);
```

### New Durable Object

**GoalOrchestrator** (M7)

A new Durable Object class with its own SQLite schema. One DO instance per goal.

Tables defined in section 5.2:

- `goal` — Goal state
- `tasks` — Task definitions and status
- `gates` — Human-in-the-loop approval gates
- `execution_log` — Event log for debugging

Requires:

- New DO binding in Terraform (`GOAL_ORCHESTRATOR`)
- Two-phase deploy (per existing DO binding pattern in CLAUDE.md gotchas)
- D1 index tables (`goals`, `tasks`) for cross-goal queries
- Service binding to control-plane Worker for session creation

---

## 9. Healthcare safety and compliance

Enzo Health builds healthcare software. That means HIPAA, audit trails, and a conservative approach
to automation. This section defines the safety boundaries that Leo operates within.

### No production deploys

Agents create pull requests. They do NOT deploy to production. Ever.

The deployment pipeline is always human-controlled. An agent can create a PR, run tests, iterate on
feedback, and get the PR to a merge-ready state. But the merge button and the deploy pipeline remain
human territory.

This is a hard boundary, not a configuration option.

### PHI boundary

Sandboxes never access production databases. They never handle protected health information (PHI).
The sandbox environment contains:

- Source code (from Git clone)
- Test databases (local SQLite, in-memory)
- Development API keys (test environments only)
- Mock data for testing

The sandbox is code-only. No production credentials. No production database access. No patient data.
This boundary is enforced at the infrastructure level (Modal sandboxes have no network route to
production systems), not just at the application level.

### Branch isolation

Every task creates its own branch. Nothing merges without human PR review.

```
main (protected)
  |
  +-- agent/fix-login-validation     (Session created)
  |     |
  |     +-- PR #42 (requires human review)
  |
  +-- agent/add-user-preferences     (GoalOrchestrator Task 1)
  |     |
  |     +-- PR #43 (requires human review)
  |
  +-- agent/preference-api           (GoalOrchestrator Task 2)
        |
        +-- PR #44 (requires human review)
```

GitHub branch protection rules enforce:

- At least one human review required
- CI must pass
- No direct pushes to main/master
- Agent PRs auto-labeled `agent-generated`

### Atomic goal cancellation

If any task in a goal fails fatally (after retries), the GoalOrchestrator can cancel all remaining
tasks and close all open PRs:

```
Task 3 fails fatally (max retries exceeded)
    |
    v
GoalOrchestrator cancels remaining tasks (4, 5)
    |
    v
Close PRs for tasks 4, 5 (if they were opened)
    |
    v
Leave PRs for tasks 1, 2 open (already completed and reviewed)
    |
    v
Notify humans: "Goal partially completed. Tasks 1-2 done. Tasks 3-5 cancelled."
    |
    v
Audit log: goal_cancelled with full details
```

### Dry-run mode

Goals with `approval_policy: "dry_run"` run the planner agent to produce a task list but execute
nothing:

```
Goal created with dry_run policy
    |
    v
Planner agent runs, produces task list
    |
    v
Task list stored and displayed in UI
    |
    v
No sessions created. No code written. No PRs opened.
    |
    v
Human reviews plan. Can approve to execute, modify, or discard.
```

This is the recommended default for new repos that haven't built up quality history.

### Audit trail

The `audit_log` table captures every autonomous decision:

| Event               | What's logged                                   |
| ------------------- | ----------------------------------------------- |
| `goal_created`      | Who/what created it, source, repo, description  |
| `task_dispatched`   | Task ID, session ID, goal ID, model used        |
| `gate_created`      | Why the gate was triggered, risk factors        |
| `gate_approved`     | Who approved, response note, time to respond    |
| `gate_rejected`     | Who rejected, reason                            |
| `gate_expired`      | Which gate, how long it waited                  |
| `pr_created`        | PR number, session ID, risk score               |
| `pr_auto_merged`    | PR number, risk score, auto-merge criteria      |
| `proactive_trigger` | Trigger type, repo, severity, what was detected |
| `goal_cancelled`    | Why, which tasks completed, which cancelled     |

Audit log entries are append-only. They cannot be modified or deleted. Retention: indefinite.

### Agent PR labels

All PRs created by agents are automatically labeled:

```
Labels:
  agent-generated          (always)
  risk:low                 (risk score 0-25)
  risk:medium              (risk score 26-50)
  risk:high                (risk score 51-75)
  risk:critical            (risk score 76-100)
  leo:goal-task            (created by GoalOrchestrator)
  leo:proactive            (created by proactive trigger)
  auto-iteration:1         (iteration count)
```

These labels serve both human reviewers (quick visual classification) and audit (queryable via
GitHub API).

### HIPAA-specific gates

Beyond the standard gate triggers, these code paths ALWAYS require human approval:

- Changes to PHI handling code (detected via file path patterns and content analysis)
- Modifications to audit logging infrastructure
- Changes to access control or authorization logic
- Modifications to data encryption or key management
- Changes to HIPAA compliance documentation
- Any file matching `**/compliance/**`, `**/hipaa/**`, `**/phi/**`, `**/audit/**`

These gates are non-configurable. They cannot be disabled per-repo.

### Rollback capabilities

| Mechanism           | When to use               | How                            |
| ------------------- | ------------------------- | ------------------------------ |
| Branch isolation    | Always available          | Delete branch, close PR        |
| Snapshot recovery   | Sandbox state issues      | Restore from previous snapshot |
| Atomic cancellation | Goal-level failure        | Cancel all remaining tasks     |
| PR revert           | After merge, issues found | Standard git revert via GitHub |

---

## 10. Guiding principles

Ten principles that guide every technical decision in Project Leo.

**1. Measure before you automate.**

You can't improve what you can't measure. Quality scores come before feedback loops. Feedback loops
come before orchestration. Orchestration comes before proactive triggers. Each layer builds on
measured data from the layer below.

**2. Context is king.**

The single biggest predictor of agent success is the quality of context it receives before it starts
working. A well-written CLAUDE.md is worth more than a better model. Org conventions prevent more
bugs than better prompts. Invest heavily in the context pipeline.

**3. Feedback loops create intelligence.**

One-shot code generation is a party trick. It's impressive but it doesn't improve. A closed feedback
loop — where the system learns from reviews, CI results, and quality data — is what turns a tool
into a system. Ship the loop first, optimize later.

**4. L1 must be rock-solid before L2.**

Single-task execution must be reliable, measured, and self-correcting before multi-task
orchestration makes any sense. If you can't execute one task well, executing five tasks in parallel
just creates five bad PRs faster. Earn L2 by proving L1.

**5. Agents are junior devs, not senior architects.**

Route work appropriately. Bug fixes, copy changes, test additions, dependency bumps, lint fixes —
agent territory. Architecture decisions, security design, database schema design, performance
optimization — human territory. The goal is to free up senior engineers, not replace them.

**6. Safety is a feature, not a constraint.**

In healthcare especially, every autonomous decision must be auditable, reversible, and
human-approved at the right threshold. The gate system and audit trail are not overhead. They're
what makes the system trustworthy enough to actually use. A system nobody trusts is a system nobody
uses.

**7. Start simple, earn complexity.**

D1 tables before graph databases. Prompt prefix before MCP servers. Opt-in before default-on.
Sequential tasks before parallel coordination. The simplest approach that could work is the right
starting point. Earn the right to add complexity by proving the simple version works and hitting its
limits.

**8. The codebase should teach agents.**

A well-structured CLAUDE.md, clear conventions, good test coverage, descriptive commit messages —
these are the "training data" for agent success. Every investment in code quality pays a double
dividend: it helps humans AND agents. When you write a convention, you're writing it for both
audiences.

**9. Entropy is the enemy.**

Documentation drifts. Conventions erode. Dependencies get stale. Tests break silently. These are all
forms of entropy. Left unchecked, entropy degrades agent performance even as models improve. Build
systems that detect entropy automatically and fight it continuously. The entropy scoring system is
not a nice-to-have — it's the immune system that keeps the whole platform healthy.

**10. Ship the loop, not the feature.**

A feedback loop that improves over time is worth more than any single feature. The quality scoring
system by itself is modestly useful. The feedback routing by itself is modestly useful. But the loop
— quality scores inform context, context improves quality, quality data trains model routing, better
models produce better output — is exponentially valuable. Every milestone should ask: "Does this
close a loop or add a loop?"

---

_Project Leo, Enzo Health. Last updated: 2026-02-24._
