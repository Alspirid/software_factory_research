# Approach 1: CM, Grigory Bakunov's (bobuk) software factory

Researched: 2026-12-28

## Summary

Bakunov runs a personal software factory called **CM**: a task board and orchestrator that takes a vague request
through spec, code, test, review and merge using several coding agents. Specialised roles were added one at a time,
each in response to a measured problem. No public repository for CM was found, but several supporting tools are open source.

## Sources and confidence

| Source | Used for |
|---|---|
| [Radio-T 1043](https://radio-t.com/p/2026/12/19/podcast-1043/), segment "О циклах и заводах", 05:23–52:18 | How the factory works, and why |
| [Chat log](https://chat.radio-t.com/logs/radio-t-1043.html) | Almost nothing about the factory; confirms that `cm` and `cm-llm` exist and that usage is kept in SQLite |
| READMEs and docs at [github.com/bobuk](https://github.com/bobuk) and [github.com/bobuk-io](https://github.com/bobuk-io) | The public tools |

Caveats:

- The audio was transcribed locally with Whisper large-v3-turbo. It has recognition errors and **no speaker labels**;
  statements are attributed from context. Check the audio before quoting. Timestamps are approximate.
- CM's internals are known only from what he said and from mentions in the folio, lorebook and spruce docs.
- None of the tools was installed or tested. Tool descriptions are the authors' claims.

Labels below: **[podcast]** said in the episode, **[docs]** written in a repository, **[inference]** my conclusion.

## Goal

Get the product quality of a good team with as few people involved as possible, himself included. He explicitly does not
try to copy a human organisation chart. **[podcast, ~07:00–08:00]**

## Pipeline

```text
vague request
  -> spec agent      what is wanted, how to verify it, what to watch for
  -> coding agent    writes code; cannot modify tests
  -> test agent      separate agent, started by the one that issued the task
       | serious failure: the coder raises its own model/effort level and retries
  -> review          by a different vendor's model
  -> merge train     coordinates parallel changes
```

The stages are from the podcast; the linear diagram is a simplification. **[podcast, ~13:00–15:00, ~31:00]**

### Model assignment **[podcast]**

| Work | Model |
|---|---|
| Main coding | Claude Opus |
| Images, design and design review | Codex |
| Reviewing code | Codex or Antigravity, not the model that wrote it |

- He uses several subscriptions (he mentions five Claude, one Codex, two Antigravity) and a custom launcher that runs
  different Claude accounts, because he quickly exhausts the $200 plan's limits.
  Check the provider's current terms before copying this.
- He keeps agent CLIs in the loop mainly because that is how Opus can be used on a subscription; otherwise he would drop them.

### Guardrails **[podcast, ~18:00–21:00]**

- The coding agent is technically prevented from changing tests, because agents told that tests are red may "fix" the tests.
- He rechecks about once a week whether that restriction is still needed.
- He sees agent behaviour degrade beyond roughly 200k tokens of context.

### Council for hard decisions **[podcast, ~36:30–44:00]**

1. Four different models each get a randomly assigned, opposing persona, such as a corporate architect or a ship-it-fast hacker.
2. They must argue, not agree, and produce a document of pros and cons.
3. The personas are removed and the models decide together.

Reason: about 4.5 months before the episode, models began agreeing too easily, and compromises made the ideas blander.
He says his numbers support this but calls them doubtful, and expects councils to become obsolete within a couple of years.

He also uses a council to improve the factory: name a metric (for example, faster delivery at the same quality), have
each model generate 10 hypotheses, then discuss and choose one.

## How he arrived at it **[podcast, ~08:00–12:00, ~32:00]**

1. Started with a workflow where agents called other agents from the command line (`claude -p` style), with sessions saved.
2. Ran it for a week with generic subagents and no roles, answering many questions himself.
3. Asked what hurt quality most and what slowed the average task most.
4. Added one specialised agent for that problem, worked another week, and repeated.
5. Began about three months earlier with separate rules for each of 4–5 projects; these converged into one shared system.

## Public building blocks **[docs]**

| Tool | What it does | Claude Code | First created | Licence |
|---|---|---|---|---|
| [spruce](https://github.com/bobuk/spruce-vcs) | Version control layer over git: one task is one branch, one worktree, one squash commit | Yes | 2026-12-14 | MIT |
| [lorebook](https://github.com/bobuk/lorebook) (`lb`) | Project memory: decisions, specs, plans | Yes | 2026-12-15 | MIT |
| [folio](https://github.com/bobuk/folio) | Window for discussing an agent's plan | Yes | 2026-12-21 | MIT |
| [Splash Finish](https://github.com/bobuk-io/splash-finish) | macOS inbox for agent completions and questions | Yes | 2026-11-05 | Not detected by GitHub |
| [backlogger](https://github.com/bobuk/backlogger) (`bl`) | Backlog in one Markdown file; agents claim tasks atomically | Through instructions (`bl setup`) | 2026-06-01 | Not detected by GitHub |
| [pi-jewter](https://github.com/bobuk/pi-jewter) | Chooses a model per step | No, Pi agent only | 2026-11-06 | MIT |
| [blindrelay](https://github.com/bobuk/blindrelay) | End-to-end encrypted relay from a computer to a phone or browser | Not applicable | 2026-12-24 | MIT |

### spruce

- Records prompts, commands, replies and file snapshots for every agent step. `spruce why FILE:LINE` shows which prompt
  produced a line.
- Runs several agents in parallel worktrees and warns before their work collides.
- Agents can land work on `main` only if registered and allowed, after the project's checks.
- Matches the git wrapper he describes at ~21:00: agents that can see why a test exists are less inclined to rewrite it. **[inference]**

### lorebook

- Stores memory in SQLite, in small chunks with token counts, and exports it as text to `.lorebook/` so it travels through git.
- `lb context` returns relevant rules, specs and decisions within a token budget (4000 by default).
- Search is local, handles word forms and lets Russian queries find English records. It calls no model.
- Claude Code hooks supply memory at session start and before the first edit in each project area; that first edit is
  refused once so the agent reads the memory.
- `lb import` proposes records from existing `CLAUDE.md`, `AGENTS.md` and ADR files.
- Matches the shared memory he describes at ~23:00: several agents should not each grep the full documentation and fill
  their context. It can import CM's memory. **[inference + docs]**

### folio

- The person comments on selected words in a plan and the agent answers in place.
- Only decisions that are irreversible, change the scope or have no recommendation block the plan.
- Finished plans can become tasks in CM, GitHub or Markdown. It grew out of CM's plan drafts.

## Lessons he draws **[podcast]**

- **Measure constantly.** You get what you measure (his "cobra effect" story), and intuition keeps saying to delete everything.
  He has discarded and rebuilt the system about three times, and it converged on much the same design.
- **Give agents tools and narrow limits, not long instructions.** He removed all skills. Exporting the system as one
  skill took almost 400 KB, and doing everything through instructions was slower.
- **Parallel work makes merging a central problem.**
- **Expect the scaffolding to be temporary**, needed for perhaps a few years.

## The counterargument **[podcast]**

His co-host, apparently Umputun (Evgeny), prefers a much smaller design:

- Two agents work as a pair: one writes, the other advises and reviews. The top level observes instead of orchestrating.
- Specialised roles gave him no visible improvement. A three-line rule is enough to send design work to Codex.
- He found no unjustified test changes with recent models.
- Agents reaching compromises is good enough for his real work.
- Three lines telling the agent to check git and ticket history before judging a PR greatly improved its decisions.
- His paired process takes about 55 minutes against 15 for a direct run, and he considers the quality worth it.

Bakunov's explanation is project size: small, clean codebases need less, while he sees the test problem constantly in an
inherited project of 800,000 lines.

## Assessment for use with Claude Code **[inference]**

**Strengths:** roles justified by evidence, enforced limits, independent review, traceable changes, memory that saves context.

**Weaknesses:** the orchestrator is not available, he often finds it slow, it depends on several paid vendors, and there are no
published benchmarks. The key tools are about two weeks old; spruce and folio warn that they are early.

**Privacy: configure spruce before using it on a real project** ([docs](https://github.com/bobuk/spruce-vcs/blob/main/docs/privacy.md)):

- By default, the end of every agent turn commits all non-ignored files and pushes them to the git server.
- On a private github.com repository, the full journal (prompts, replies, file snapshots) is pushed by default.
  Other servers get only step metadata.
- `journal.mode = "local"` keeps journals on the computer; `journal.checkpoint_on_stop = false` stops the end-of-turn commit and push.

### Suggested trial

1. Take a small, non-sensitive project and use spruce and lorebook with Claude Code.
2. Block the coding agent from editing existing tests, and add a separate review step, ideally with another vendor's model.
3. Record for each task: time, human interventions, rework and defects found after merge.
4. Compare with plain Claude Code on similar tasks.
5. Add a role only when the data shows a recurring problem, and remove it if the numbers do not improve.

## Open questions

- Will CM be released, and under what terms?
- What exactly does he measure, and how does he score quality?
- How does the merge train resolve conflicts between tasks?
- What does it cost per completed task?
- Do the benefits hold on small projects, where the two-agent design may be enough?
