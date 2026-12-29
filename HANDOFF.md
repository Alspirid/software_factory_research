# Handoff: continue on the Mac with access to the coder envs

Written: 2026-12-28. Read this first, then [limitations.md](limitations.md), which holds the full analysis.

## Continue here

On the other Mac:

```bash
git clone git@github.com:Alspirid/software_factory_research.git
cd software_factory_research
claude
```

If the repository is already there, run `git pull` instead of cloning. Then paste:

```text
Read HANDOFF.md and limitations.md. Help me answer the open questions in HANDOFF.md, starting with the blocking ones.
Use read-only commands on the coder envs, one env at a time, and ask before starting, stopping or changing anything there.
Write the answers into HANDOFF.md, then update the limits in limitations.md to match and show me what changed.
```

The earlier conversation does not move with the repository. Everything needed is in these files.

## Where we are

**Done:** four approaches and one set of patterns researched; compared against our setup; starting point recommended.

**Not done:** nothing has been built, measured or tested. The mailbox, web app and coder envs have not been looked at; the
analysis relies on the user's description of them.

| File | Content |
|---|---|
| [limitations.md](limitations.md) | **Comparison, recommendation, capacity rules, rollout** |
| [01](01-bobuk-cm.md), [02](02-umputun-agterm-hub.md), [03](03-issue-to-pr-factory.md), [04](04-openai-lifecycle-factory.md) | The four approaches |
| [05](05-agent-orchestration-patterns.md) | Orchestration patterns, with slides |
| [how to spawn sessions.md](how%20to%20spawn%20sessions.md) | Starting sessions from VS Code or the command line |

## The analysis in short

Recommended, **not yet confirmed by the user**:

1. Approach 3 (issue-to-PR): one ticket, one session, one worktree, one PR. A person merges.
2. The orchestrator becomes a thin router and moves to the Mac, next to the mailbox.
3. Start with 3 implementors, one per env. At most 2 per env later, with the third slot kept free.
4. Checking is done by a read-only subagent inside the session, not by another session.
5. At most 2 subagents per session, one heavy job at a time per env, 3 PRs waiting for review.
6. Linear and GitHub hold the state; the mailbox only carries messages.

Items 3 and 5 are estimates. The answers below may change them.

## Open questions

### Blocking: answer before the first task

| # | Question | Why it matters | Answer |
|---|---|---|---|
| 1 | How much memory and CPU does each env have? | Sets the real session limit | |
| 2 | Does the limit of 3–4 sessions already include Postgres, dev servers and test runs? | If not, the limit is lower | |
| 3 | How much memory do 1 session, 2 sessions and a full test run use? | Replaces the estimates | |
| 4 | Do envs stop automatically when idle or disconnected? | It would end running sessions | |
| 5 | Do extension sessions keep running when the Mac sleeps or VS Code disconnects? | Decides whether work can run unattended | |
| 6 | Which repository is the pilot, and can GitHub enforce merge rules on it? | Private repositories need a paid plan | |
| 7 | Are its tests reliable, and how long does a full run take? | Tests are the main gate | |

### Design: answer while setting up

| # | Question | Why it matters | Answer |
|---|---|---|---|
| 8 | How does the mailbox work: storage, API, confirmation, retries? | Shows which mailbox rules are missing | |
| 9 | What happens to a message when the tunnel is down? | Needs a local outbox if it is lost | |
| 10 | How does an idle session learn about a new message? | May need an `asyncRewake` hook | |
| 11 | Is this Mac the one running the mailbox and web app, and how much memory is free? | The orchestrator should run beside the mailbox | |
| 12 | Is anything against moving the orchestrator to the Mac? | Main change to the current setup | |
| 13 | Must work continue while the Mac sleeps? | If yes, orchestrator **and** mailbox belong on a coder env | |
| 14 | Can each task have its own database and port on an env? | Prevents tasks disturbing each other | |
| 15 | Is a second vendor's tool, such as Codex, available? | Optional extra reviewer for risky changes | |

## How to find the answers

These commands only read information. They assume Linux envs and have **not been run on them yet**. Run them on each env.

**Questions 1 and 2: size and current use**

```bash
nproc; free -h; df -h ~
cat /sys/fs/cgroup/memory.max /sys/fs/cgroup/memory.current   # container limit and use, in bytes
ps -eo pid,rss,etime,args --sort=-rss | head -20              # rss is in KB
```

In a container, `free` may show the whole host. If `memory.max` is a number, **that** is the limit. `memory.current` includes file
cache, so it can look higher than what programs really need.

**Question 3: measure one env**

Save any work first and leave the other envs alone. Take a reading at each stage: no sessions, 1 session, 2 sessions, then 2 sessions during
a full test run. Stop if less than about 20% of memory is free. For the peak during the test run, use a second terminal:

```bash
while sleep 5; do date +%T; cat /sys/fs/cgroup/memory.current; done    # Ctrl+C to stop
```

| Stage | Memory used | Notes |
|---|---|---|
| No sessions, services running | | |
| 1 session working | | |
| 2 sessions working | | |
| 2 sessions and a full test run (peak) | | |

Safe number of sessions ≈ (limit − services − test run peak − 20% reserve) ÷ memory per session, rounded down.

**Question 4:** look at the env's autostop setting in its dashboard.

**Question 5:** ask a session to append the time to a file every minute for 15 minutes. Let the Mac sleep for 10 minutes, then check the file
for a gap. Do this with a throwaway session.

**Question 6:** on the pilot repository, replacing `OWNER/REPO`:

```bash
gh api repos/OWNER/REPO/rulesets
```

An "Upgrade to GitHub Pro" error means merge rules cannot be enforced there. An empty list `[]` means they are available but none is set.

## After the answers

1. Update the capacity rules in `limitations.md`.
2. Confirm or change the six recommendations above.
3. Do rollout step 1: orchestrator on the Mac, one implementor, one small ticket.

Do not write passwords, tokens or private hostnames into this repository.
