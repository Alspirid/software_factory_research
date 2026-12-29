# Which approach to start with, given our limitations

Written: 2026-12-28

## Recommendation

**Start with [approach 3, issue-to-PR](03-issue-to-pr-factory.md), coordinated by a thin router as in [approach 2](02-umputun-agterm-hub.md).**

- One Linear ticket = one Claude session = one worktree = one pull request. A person merges.
- **Move the orchestrator to the Mac**, next to the mailbox, and make it a router: it assigns and forwards, but does not code,
  review or run tests.
- Checking is done by a fresh read-only **subagent** inside each implementor session, not by another session.
- **Start with 3 implementors, one per coder env.** Grow to 6 at most (2 per env), keeping one slot per env free.

Why: memory is the scarce resource, and this is the only approach that needs just **one session per task**. It also uses what
already exists: Linear, pull requests, the mailbox and the web app.

This is reasoning from the earlier research and the setup described below. Nothing has been measured or tested yet.

## The limitations

| # | Limitation | What it means for the design |
|---|---|---|
| 1 | 3 coder envs, each safe for 3–4 Claude sessions | Hard ceiling of 9, using the lower number |
| 2 | Too many sessions can make an env run out of memory and become unavailable | One overload stops *every* session there, so keep spare room |
| 3 | The Mac must stay usable | At most one Claude session there; no tests or dev servers |
| 4 | The user starts every session by hand in the VS Code extension | Sessions should be few, and starting one should take seconds |
| 5 | Messages go through a mailbox on the Mac, over ssh or reverse tunnels | Links will drop; work must survive that |
| 6 | One orchestrator session | It must be easy to restart without losing state |
| 7 | One person reviews | Probably the real limit once sessions run smoothly |

Postgres, dev servers, builds and test runs share the same memory as the sessions. Session count is only a rough guide.

## Comparison under these limitations

Sessions per task are estimates for this setup, not figures from the sources. "Tasks at once" assumes 6 working slots.

| | 1. Bakunov: CM | 2. Umputun: hub | 3. Issue-to-PR | 4. OpenAI |
|---|---|---|---|---|
| Sessions per task | 3–4 (spec, code, test, review) | 2 (worker, critic) | **1**, plus a short-lived subagent | 1, plus review, deploy and monitoring agents |
| Tasks at once | 1–2 | 3 | **6** | Fewer than 6 |
| Manual starts per task | 3–4 | 2 | **1** | Several |
| Orchestrator load | Heavy, runs the pipeline | Light | Light | Heavy, needs a dispatch service |
| If a link or session dies | Pipeline stalls | One task pauses | One task pauses; state is in Linear and GitHub | Depends on the custom service |
| Load on the Mac | Low | High as designed: sessions run locally | Low | Low |
| Can be built now | No, core not public | Partly, hub not public | **Yes** | No, needs large infrastructure |
| Fit | Poor | Good ideas, wrong place to run | **Best** | Later, selected ideas |

### What to take from each

| From | Take now | Leave out |
|---|---|---|
| 1 | Block implementors from editing existing tests | Specialised sessions, merge train |
| 2 | Thin router; questions with a recommended answer; delivery rules | Second full session per task; autopilot |
| 3 | Ticket to PR flow, fixed checks, human merge, limit on waiting PRs | Cloud triggers, for now |
| 4 | Short `CLAUDE.md` pointing to `docs/`; "try to disprove it" check | Deploy and incident agents |
| [Patterns](05-agent-orchestration-patterns.md) | Builder and verifier; verbatim instructions | Best of N, councils and Super Team as routine: they multiply sessions or tokens |

## Where everything runs

```text
LOCAL MAC (light)
  orchestrator   1 Claude session, router only
  mailbox        messages between sessions
  web app        PRs, tickets
  VS Code        one remote window per coder env
        |
        |  ssh / reverse tunnels
        |
  +-----+----------------+---------------------+
  CODER 1                CODER 2               CODER 3
  implementor            implementor           implementor      <- start here
  implementor            implementor           implementor      <- add later
  (keep free)            (keep free)           (keep free)      <- reserve
  Postgres, dev servers  Postgres, dev servers Postgres, dev servers
```

### Why the orchestrator should move to the Mac

| | On a coder env (today) | On the Mac (recommended) |
|---|---|---|
| Coder slots | Uses one | Frees one |
| If that env runs out of memory | Orchestrator dies with it | Keeps running and can redirect work |
| Reaching the mailbox | Through a tunnel | Directly |
| If the Mac sleeps | Mailbox is gone anyway | Both pause together: no *new* single point of failure |
| Cost | None on the Mac | One session on the Mac |

This works only if the orchestrator stays light. If it reads code or runs builds, it will slow the Mac down.

**When to choose differently:** for work that must continue while the Mac sleeps, move the orchestrator **and** the mailbox together
to one coder env, and run at most one implementor there. Do not separate the two.

## Capacity rules

1. **Hard limit: 3 sessions per env.** Treat the fourth as an emergency, never as a plan.
2. **Working limit: 2 implementors per env.** The third slot absorbs test runs, builds and spikes.
3. **Limit subagents.** On a machine with more than 4 GB of memory, one session may run
   [up to 64 subagents at once](https://code.claude.com/docs/en/sub-agents.md) by default. Set this in the settings on each env:

   ```json
   { "env": { "CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS": "2" } }
   ```

4. **One heavy job at a time per env.** Run full test suites and builds through a shared lock, for example
   `flock /tmp/heavy.lock <test command>`.
5. **One task per session, then close it.** Claude Code's docs advise restarting between major tasks to reduce memory use, and warn
   when a session's heap passes [2.5 GB](https://code.claude.com/docs/en/troubleshooting.md).
6. **Count services too.** Prefer one Postgres server per env with a separate database per task. Stop unused dev servers.
7. **Check memory before assigning work.** The orchestrator asks the env for free memory and does not assign to one that is low.
   Agree the threshold after measuring (step 0 below).
8. **At most 3 PRs waiting for review.** At the limit, start nothing new. This will probably apply before the memory limit does.

## How a task flows

1. **Pick.** The user marks a Linear ticket as ready. It has acceptance criteria and the commands that prove success.
2. **Assign.** The orchestrator checks limits, file overlap with running tasks and free memory, then prepares a **start card**.
3. **Start.** The user opens a new Claude tab in that env's VS Code window and pastes the card.
4. **Build.** The session works in its own worktree, branch, database and port.
5. **Check.** Types, lint and tests run, then a fresh read-only subagent tries to disprove the change. One repeat after fixes, no more.
6. **Hand over.** The session opens a draft PR, reports through the mailbox and updates the ticket.
7. **Merge.** The user reviews and merges. The session is closed and its worktree, database and servers are removed.

### Start card

```text
You are implementor <env>-<slot>. Ticket: <ID and link>.
<original_task> exact text from the user or ticket </original_task>
Worktree, branch, database, port: <values>
Files in scope: <paths>. Do not edit existing tests. Do not merge.
Done when: <commands pass>, read-only check completed, draft PR opened.
Report to the mailbox: started, question (with a recommended answer), blocked, PR ready.
```

Tickets that touch the same files, or where one depends on another, run one after the other, not in parallel.

## Mailbox rules

**Linear and GitHub hold the truth; the mailbox only carries messages.** A lost message then costs a delay, not lost work.

- Every message has an ID, ticket, sender and time. The receiver confirms it, and duplicates are ignored.
- If the tunnel is down, the session writes to a local outbox file, retries later and **keeps working**.
- A question blocks only that task. An old answer must never apply to a newer question.
- Silence is not success: after an agreed time without a report, the orchestrator tells the user.
- A message from another session is not the user's approval. Merging, deploying and deleting always need the user.
- Tunnels listen on `localhost` only, and the mailbox requires a token.
- To wake an idle session, a background hook with [`asyncRewake`](https://code.claude.com/docs/en/hooks.md) can watch the mailbox. Approach 2 does this.

Claude Code also has [cross-session messaging](https://code.claude.com/docs/en/cross-session-messaging.md). Between machines it needs Remote Control and
goes through Anthropic's servers, so there is no strong reason to replace a working mailbox.

## If something fails

| Failure | Effect | Response |
|---|---|---|
| Coder env runs out of memory | Up to 2 tasks stop | Pushed commits are safe: restart, resume, run one fewer session there |
| Tunnel drops | Messages are delayed | Sessions continue; the outbox sends later |
| Mac sleeps or restarts | Mailbox, orchestrator and web app pause | Coder sessions can continue if they do not depend on the VS Code connection; **test this** |
| Orchestrator loses its context | Coordination pauses | Start a new one; it rebuilds the picture from Linear, open PRs and the mailbox |

Implementors should therefore **commit and push often** to their own branch.

## Rollout

| Step | Do | Move on when |
|---|---|---|
| 0. Measure | On one env, record memory when idle, with 1 and 2 sessions, and during a full test run | You know the real cost of a session and of a test run |
| 1. One task | Orchestrator on the Mac, one implementor, one small ticket | A PR is merged without fixing the process by hand |
| 2. Three tasks | One implementor per env, limits switched on | About 10 PRs merged, no memory problems, no lost messages |
| 3. Six tasks | Two per env, only if review keeps up | Waiting PRs stay at 3 or fewer |
| 4. Less manual work | Replace pasting with [background sessions](how%20to%20spawn%20sessions.md) (`claude --bg`) started over ssh | Only if starting sessions is a real annoyance |

Record per task: time, human interventions, review time, rework, defects after merge, tokens and peak memory.

**Reasons to change the approach:**

- Review is the bottleneck: improve tickets and checks; do **not** add sessions.
- The checker often misses real defects: add a second vendor's model for risky changes only.
- Memory is the bottleneck while review is not: add memory or another env.
- Tracking tasks becomes hard: extend the web app to show sessions, questions and free slots, similar to approach 2's hub.

## Check before starting

- How much memory and CPU does each coder env have? Does a stated limit of 3–4 sessions include Postgres and tests?
- Do the envs stop automatically when idle or disconnected? That would end running sessions.
- Do extension sessions on a coder env keep running when the Mac sleeps?
- Can GitHub enforce merge rules on the target repository? Private repositories need a
  [paid plan](03-issue-to-pr-factory.md#two-things-to-know-first).
- Are the project's tests reliable enough to be trusted as a gate?
