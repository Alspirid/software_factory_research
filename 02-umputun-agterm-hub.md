# Approach 2: agterm-hub, Umputun's task-centred setup

Researched: 2026-12-29

## Summary

Umputun runs **agterm-hub**: a small web app inside his own terminal, agterm, where he works with *tasks* instead of agent
sessions. A thin router sends each request to the right project and task. Each task gets its own real terminal session,
usually with two agents: Claude Code does the work and a second agent challenges it. **There is deliberately no
orchestrator.** The hub's purpose is to reduce the human's mental load, not to make the agents smarter.

The hub's code is not published yet. The terminal, the two-agent chat recipe, the review tools and an older autonomous
plan runner (ralphex) are open source.

He jokes that Bakunov (see [approach 1](01-bobuk-cm.md)) has a factory with smoking chimneys, while his is a cobbler's booth.

## Sources and confidence

| Source | Used for |
|---|---|
| [His write-up of the hub](https://share.umputun.dev/0yw099wFz64aFQGeYIXeNw/) (Russian, updated 2026-12-26) | **Main source**: design, protocol, failure handling, measurements |
| [Radio-T 1044](https://radio-t.com/p/2026/12/26/podcast-1044/), hub segment ~01:08:40–01:37 | Motivation, daily use, results |
| [Radio-T 1043](https://radio-t.com/p/2026/12/19/podcast-1043/), 05:23–52:18 | His views on roles, two-agent work and review, a week earlier |
| READMEs at [github.com/umputun](https://github.com/umputun) | The public tools |

Caveats:

- Both episodes were transcribed locally with Whisper large-v3-turbo, without speaker labels. Statements are attributed
  from context and timestamps are approximate. Check the audio before quoting.
- Productivity figures are his own and were not verified. None of the tools was installed or tested.

Labels: **[write-up]**, **[1043]**, **[1044]**, **[docs]** for repositories, **[inference]** for my conclusions.

## The problem it solves

- He thinks in tasks, but a terminal shows sessions, panes and conversations. With ten running, he had to remember what
  was where and check each one in turn. **[write-up]**
- His limit was about 7–8 parallel tasks. With the hub he reports running 37 in one morning; the computer became the
  bottleneck, not his attention. **[1044, ~01:11]**
- One place to write also removes the small decision of where to write. **[1044, ~01:26–01:29]**

## How a task flows **[write-up]**

```text
person writes or dictates a request
  -> router           picks the project, names the task, forwards the text
  -> task session     own terminal session under the project
       Claude Code    does the work and reports stages
       second agent   argues with the plan, checks the result (Codex, agy or another Claude)
  -> hub              shows stage, steps, questions and result
  -> person           answers questions, reviews plans/diffs, approves
  -> finish           result kept, session closed, task moves to Done
```

1. The person does not need to name the project; the router infers it. Screenshots and slash commands work too.
2. Text typed inside an open task goes straight to its agent, bypassing the router.
3. The hub shows only the stage, steps, questions, results and what the agent says. Tool calls, diffs and logs stay in the terminal.
4. A task that needs the person turns orange. Questions come with likely answers, one marked as recommended.
5. Plans, diffs and PR texts are reviewed as rendered pages, with notes on exact lines and the agent's questions pinned in place.
6. A task outlives its session. A finished task can be continued later: a new session reads the task's earlier messages first.

## Design

Three parts, with all shared state in SQLite so any part can restart mid-work: **[write-up]**

| Part | Job | Uses a model? |
|---|---|---|
| Router | Decisions that need language understanding | Yes: Claude Opus 5.6, low effort |
| Task sessions | Do the work and report on it | Yes: real interactive agent sessions |
| Server (Python) | Stores, delivers, opens, closes, notices silence; checks every 1.5 s | No |

### Router, not orchestrator

The router starts tasks, forwards remarks, splits mixed requests, answers questions read-only, and interprets agents that
stopped without reporting. It does **not** plan, assign subtasks, check results, or add its own wishes or permissions.

His test over 36 replays of real records: **[write-up]**

| Router model | Correct | Note |
|---|---|---|
| Opus 5.6, low effort | 34/36 | About 1.5 s to forward a remark |
| Sonnet 5.6 | 33/36 | About 3.3 s |
| Haiku 5.5 | 18/36 | |

He says that in 516 real tasks the router only once could not tell where something belonged. **[1044, ~01:31]**

### Reporting protocol

Agents run ordinary commands that write to SQLite. The task is identified from the terminal pane, so agents never pass a task number.

| Command | Meaning |
|---|---|
| `stage` | Current phase: analyzing, planning, implementing, reviewing, finalizing, or waiting; with minutes left |
| `plan` | Steps written for the person, one per visible piece of work |
| `need` | Blocked on the person, with suggested answers |
| `finish` | Everything requested is done, merge included; refused while plan steps remain open |
| `moved` | Another session took over |

### Message delivery

- Messages go through agterm's per-pane mailbox and are never typed into someone's prompt.
- The mail holds only an ID; the text stays in the database.
- Claude Code is woken by a background hook with `asyncRewake`; a busy agent receives the message through `PostToolUse`.
- Before delivery, the hook checks the pane, the conversation and the latest question, so an old "yes" cannot answer a new question.

### Agents know about their neighbours

Each new task and all running tasks get a note about each other. With no central coordinator, agents have agreed on test
order when the CPU was overloaded and on waiting for a related PR. He considers this one of the best results.
**[write-up; 1044, ~01:34–01:35]**

### Autopilot

- Optional, per task or for all; off by default.
- When an agent asks a question, the server sends the recommended answer after 10 seconds unless the person steps in.
- Agents do not know it is on. Automatic answers are marked in the history.
- **Risk:** it accepts any recommendation, including merging or posting a comment. Command permission prompts still wait for the person.
- He uses it for small fixes, not for something like authentication. **[1044, ~01:14]**

### Safety rules **[write-up]**

- The person's text is never lost, and silence never counts as success.
- The router may not pass on approvals such as "push it"; the person confirms with a click.
- PR titles and other outsiders' text are not passed to the router or to other sessions, only the item number. This reduces
  prompt-injection exposure **[inference]**; the task's own agent still reads the discussion.

## Quality control

- **Two agents that disagree.** One writes, the other has its own context and attacks the reasoning; they talk as equals,
  not as boss and subordinate. **[1043; docs]**
- **No specialised roles.** He tested them and saw no visible improvement. A three-line rule sends design work to Codex. **[1043]**
- **Separate multi-agent review** at the end, using a tool that sounds like his revmux in the recording. He reports roughly
  55 minutes for the whole process against 15 for a direct run, and considers it worth it. **[1043, ~28:00]**
- **History before judgement.** Three lines telling the agent to check git and ticket history before judging a PR
  improved its decisions greatly. **[1043, ~24:00]**
- **The person still reviews.** He says the hub is no smarter than its agents; quality is still checked in review. **[write-up]**

## Public building blocks **[docs]**

All are MIT-licensed and actively updated as of late December 2026.

| Tool | What it does | First created |
|---|---|---|
| [agterm](https://github.com/umputun/agterm) | Native macOS terminal, scriptable through `agtermctl`: sessions, splits, overlays, mailboxes, statuses | 2026-06-21 |
| [two-agent-mailbox-chat](https://github.com/umputun/agterm/tree/master/cookbook/two-agent-mailbox-chat) | Recipe: two agents in one split talk to each other; Claude Code, Codex and agy in any pair | Part of agterm |
| [annotate-document](https://github.com/umputun/agterm/tree/master/cookbook/annotate-document) (webrev) | Review a plan, draft or page with line notes and pinned questions; its docs recommend agterm's newer built-in reviews for new setups | Part of agterm |
| [revmux](https://github.com/umputun/revmux) | Supervised multi-agent review: parallel finders, then synthesis, then independent verification | 2026-07-26 |
| [revdiff](https://github.com/umputun/revdiff) | Terminal diff review with annotations that go back to the agent | 2026-04-01 |
| [cc-thingz](https://github.com/umputun/cc-thingz) | Claude Code plugins: brainstorm, planning, autonomous plan execution, PR review, release | 2026-02-17 |
| [ralphex](https://github.com/umputun/ralphex) | Runs a written plan unattended, with a fresh session per task and several review phases | 2026-01-19 |
| [fya](https://github.com/umputun/fya) | Drives interactive Claude Code but behaves like `claude -p` | 2026-05-24 |

**ralphex is the closest thing here to a ready-made factory.** It takes a plan with checkboxes and validation commands, then runs:
one fresh session per task, commit, 5 parallel review agents, an external Codex review loop, and a final 2-agent review.
Its README warns that `claude -p` use on a subscription is billed from a separate credit pool. It suggests, among other options,
`/planning:exec` from cc-thingz, which follows a similar flow inside a normal Claude Code session.
It also lists wrappers such as fya, but calls them unofficial and liable to break; check the provider's current terms first.

## How his approach changed **[inference]**

1. **ralphex (January 2026):** a scripted pipeline with several reviewers.
2. **Two-agent chat:** a pair of equals. He says he moved away from an orchestrator because it slowed everything down. **[1043]**
3. **agterm-hub (December 2026):** keeps the pairs and adds a layer above them for the person.

The trend is towards less control over the agents and more support for the person.

## Reported results and costs

- About 100 PRs closed per day (his estimate). **[1044, ~00:56]**
- Token use rose sharply; he expects his five active subscriptions to stop being enough soon. He could not separate the
  hub's effect from that of a new model. **[1044, ~00:56, ~01:08]**
- By his guess, about half of his recent tickets were improvements to the hub itself. **[1044, ~01:21]**
- A long example: a native review feature took 16+ hours of agent time, with a discussion of trade-offs and one rejected
  version along the way. **[1044, ~01:24]**

## Comparison with approach 1

| | 1. Bakunov: CM | 2. Umputun: agterm-hub |
|---|---|---|
| Main goal | Team-level quality with few people | Less mental load for one person running many tasks |
| Coordination | Orchestrator runs a pipeline | Thin router; agents coordinate among themselves |
| Roles | Specialised, added from measurements | A pair: worker and critic |
| Test protection | Coder technically cannot edit tests | No such block mentioned; saw no unjustified changes |
| Parallel changes | Merge train | Agents told about each other negotiate |
| Memory | Decisions and specs in SQLite (lorebook) | Task history in SQLite, plus git and ticket history |
| Human role | Minimised | Kept, made cheap; optional autopilot |
| Core system public? | No repository found | Not yet; he plans to make it available |

Both keep state in SQLite, use a second vendor's model as critic, isolate each task, and prefer giving agents tools over long instructions.

They may also suit different code. Bakunov works on an inherited 800,000-line project. Umputun's largest is agterm, with about
120,000 lines of code and 200,000 of tests. **[1043]**

## Assessment for use with Claude Code **[inference]**

**Strengths:** simple coordination, real sessions that can be opened at any time, careful failure handling, a clear
write-up, mature public parts, and Claude Code as the main agent.

**Weaknesses:**

- The hub is unpublished, experimental, and tied to macOS and agterm.
- Quality depends on the person's review and the critic agent; there is no enforced pipeline.
- Autopilot can merge or publish without a person looking.
- High token use, and running many tasks is limited by the machine.
- The benefit appears mainly with many parallel tasks. With one, he says there is no difference.

### Suggested trial

1. Use agterm with the mailbox chat recipe: Claude Code as worker, Codex as critic.
2. Add revmux as a separate review step before merging.
3. For well-specified work, try `/planning:make` and `/planning:exec` from cc-thingz, or ralphex.
4. Record the same measures as for approach 1: time, human interventions, rework, defects after merge, and tokens.
5. Look at a hub only when tracking parallel sessions becomes the real problem. The write-up is detailed enough to serve as a
   design for a small version.

The approaches can be combined: lorebook's memory and a block on editing tests (approach 1) with a worker/critic pair and
a thin router (approach 2).

## Open questions

- When will the hub be released? He plans a separate service, usable by everyone, and may rewrite it in Go.
- Does coordination between agents hold up when many tasks change the same code?
- How often does the critic catch real defects, and at what token cost?
- How often is autopilot's recommended answer wrong?
