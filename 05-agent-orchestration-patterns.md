# Best practices: 7 agent orchestration patterns

Researched: 2026-12-28

This is not a fifth factory. It is a set of building blocks for deciding **when more agents help**, usable in any of
approaches 1–4.

## Summary

- **More agents do not automatically give better results.** Coordination has a cost, and sequential work can get much worse.
- Start with one agent. Add a separate verifier for changes that matter. Add more only when the task has the right shape.
- Split work only where the parts are independent and touch different files.
- When one agent hands work to another, pass on your **exact words**, not a summary.

## Source and confidence

[7 agent orchestration patterns backed by research](https://www.youtube.com/watch?v=IA6tr2Vq-3s), CS Dojo, 2026-11-30, 14 minutes.
The speaker is YK Sugi, Senior Developer Relations Engineer at Google Cloud. [All 26 slides](slides/05-agent-orchestration-patterns/)
are saved in this repository.

- The audio was transcribed locally and the slides were read from the video. Timestamps are approximate.
- The talk's [citations and prompts page](https://g.dev/ai/patterns) leads to an X post that could not be opened. **The papers below
  were found separately** by matching the slides' numbers and descriptions, so they may not be exactly the ones he cites.
- Only abstracts and search summaries of the papers were read. None of the patterns was tested here.

Labels: **[talk]** said or shown in the video, **[paper]** from the research, **[inference]** my conclusion.

## Which pattern to use **[talk, 08:42]**

![Flowchart for choosing a pattern](slides/05-agent-orchestration-patterns/19-choosing-the-right-pattern.png)

| Task | Pattern |
|---|---|
| Simple | One agent |
| Medium | 1. Builder and verifier |
| Has independent parts | 2. Parallel lanes |
| Difficult, and tests can judge the result | 3. Best of N |
| Difficult and open-ended | 4. Council of models |
| **Then, if the change is large** | add 5. Team of reviewers |

He calls these guidelines rather than rules, to be combined freely.

## The coordination tax **[talk, 00:56]**

![Why more agents can hurt](slides/05-agent-orchestration-patterns/22-why-more-agents-can-hurt.png)

The slide names three costs:

| Cause | Effect shown |
|---|---|
| Handoffs through a "middle manager" agent | Instructions get distorted |
| Several agents editing the same files | Edits fail about 30% more often (source not found) |
| Several agents on sequential steps | Accuracy drops 39% to 70% |

The last range matches [Towards a Science of Scaling Agent Systems](https://arxiv.org/abs/2512.08296), which compared one agent with four
multi-agent designs. Results ranged from **+80.8%** on financial analysis that splits into parts to **-70%** on sequential planning.
It also found that extra agents help less when a single agent is already good at the task. **[paper]**

## The patterns

### 1. Separate builder and verifier **[talk, 01:44]**

![Builder and verifier flow](slides/05-agent-orchestration-patterns/07-builder-verifier-flow.png)

The main agent writes the change. A **fresh, read-only** subagent gets the diff and reports back. Use it for changes that matter.

**What research adds:** in a small study, [Cross-Context Review](https://arxiv.org/abs/2603.12123), a second review helped only when done in a
fresh session. Its revised version is more cautious: the advantage over a *single* same-session review was not statistically
significant. It is a single-author preprint. **[paper]**

### 2. Split work into parallel lanes **[talk, 02:32]**

![Lanes flow](slides/05-agent-orchestration-patterns/10-lanes-flow.png)

Give each agent its own part, such as `web/`, `api/` and `docs/`; the main agent splits and collects the work.

- **Rule: each lane edits only its own files.**
- Do not split work where each step depends on the previous one. His example is a house: base, then columns, then roof.

### 3. Best of N **[talk, 03:45]**

![Best of N flow](slides/05-agent-orchestration-patterns/13-best-of-n-flow.png)

Several agents try the same task separately, for example in git worktrees. A test or eval picks the winner.

- Works best with automatic checks. Chess is his example: engines can simply play each other.
- The slide shows success rising from 15.9% with one try to 56% with 250. This matches
  [Large Language Monkeys](https://arxiv.org/abs/2407.21787), using an older model on SWE-bench Lite. **[paper]**
- Without automatic checks, the slide says gains level off at around 100 tries; the paper's abstract says beyond several hundred.
- These are research-scale numbers. In practice, 2–4 tries is a sensible start. **[inference]**

### 4. Council of models **[talk, 05:06]**

![Council of models flow](slides/05-agent-orchestration-patterns/15-council-flow.png)

For design, architecture and other work that tests cannot judge:

1. **Propose:** models from different families work independently.
2. **Blind vote:** judges do not see which model wrote which proposal.
3. **Synthesise:** merge the strongest ideas, or pick the best one.

He supports this mainly with his own experience, including a logo improved over several rounds. No study was named in the talk.

### 5. Team of specialist reviewers **[talk, 06:57]**

![Specialist reviewers flow](slides/05-agent-orchestration-patterns/18-reviewers-flow.png)

Read-only reviewers work in parallel, **each with a different job**: for example UX, code simplicity, edge cases and security.
Choose the areas to suit the project. The main agent combines the findings.

- The slide cites a 1995 study of human reviewers with about 35% more mistakes found. This appears to be
  [Porter, Votta and Basili](https://drum.lib.umd.edu/items/96204769-6905-4196-b903-709ad81148ee/full). Its abstract supports the direction; the 35% was not checked. It studied *requirements
  documents*, not code. **[paper]**
- The AI study appears to be [ChatEval](https://arxiv.org/abs/2308.07201): judges with different roles did better than judges sharing one role. It evaluated text,
  not code. **[paper]**

### 6. Pass instructions verbatim **[talk, 09:20–11:03]**

![Verbatim instructions flow](slides/05-agent-orchestration-patterns/24-verbatim-flow.png)

He wanted one agent to manage many threads, because he kept forgetting which was which and sent messages to the wrong one. The
problem was that the manager agent reworded his requests. His fix: **quote the user's exact words** to each worker, including
voice messages, with no summarising layers in between.

His diagram also shows one checklist file, `COORDINATOR.md`, where a person sees items marked Done, In progress, Answer or Question.

### 7. Super Team: the patterns combined **[talk, 11:03]**

![Super Team flow](slides/05-agent-orchestration-patterns/26-super-team-flow.png)

```text
lead (passes instructions verbatim)
  -> design    council of models: propose, blind vote, merge
  -> build     lanes with separate files + fresh verifier
  -> review    3-4 specialist reviewers
       |  blocking findings: fix, then run FRESH reviewers again
  -> ship      when all approve
```

He says the individual parts are backed by research, but **the combination is not**.

His demo was a C++ physics, light and sound engine with no dependencies: about a week, **6 billion tokens** and 80,000 lines of
code, which he says is somewhat more than a person would have written. He hopes to open-source the engine and his orchestration setup.

**Caution on the review loop:** [More Rounds, More Noise](https://arxiv.org/abs/2603.16244) found that repeated review of the *same* material made results worse,
with 62% more false alarms, because reviewers start inventing problems. Re-reviewing after real fixes is a different case, but
it is still wise to limit rounds and act only on blocking findings. **[paper; inference]**

## How this fits the four approaches **[inference]**

| Pattern | Already used by |
|---|---|
| Builder and verifier | All four, in different forms |
| Parallel lanes | [1](01-bobuk-cm.md) merges parallel changes in order; [2](02-umputun-agterm-hub.md) lets agents negotiate |
| Best of N | Not a central feature of any |
| Council of models | [1](01-bobuk-cm.md) has a council |
| Specialist reviewers | [4](04-openai-lifecycle-factory.md); Umputun tested specialised roles and saw no visible improvement |
| Verbatim instructions | [2](02-umputun-agterm-hub.md): the router forwards the person's text |
| Coordination tax | Supports [2](02-umputun-agterm-hub.md)'s decision to have no orchestrator |

**Does the critic need to be a different vendor's model?** Approaches 1 and 2 do this. A small
[study of cross-model review](https://arxiv.org/abs/2610.01471) found no significant difference between a different top-tier model and the same model in a fresh
session, but they caught partly **different** errors. One of each found more than two reviews by the same model (56.7% against
42.7% of planted errors). So use a different vendor as an *addition*, not a replacement. **[paper; inference]**

## Using the patterns in Claude Code **[inference]**

These prompts are mine, not the speaker's.

| Pattern | How | Example prompt |
|---|---|---|
| 1. Verifier | Subagent without edit tools | "Use a fresh read-only subagent to check this diff against the issue. Give it the diff and requirements, not your reasoning." |
| 2. Lanes | Subagents, or a worktree each | "Split this into independent parts. No two agents may edit the same file. If the parts depend on each other, do not split." |
| 3. Best of N | Subagents in separate worktrees | "Make 3 independent attempts in separate worktrees. Run the tests on each and keep the best." |
| 4. Council | Claude plus another vendor's CLI | "Collect 3 designs, remove the author names, have separate judges rank them, then merge the best ideas." |
| 5. Reviewers | Several subagents with different instructions | "Review in parallel: security, edge cases, simplicity. Report only problems you can prove from the code." |
| 6. Verbatim | Rule in `CLAUDE.md` | "When delegating, include my original request word for word inside `<original_task>` tags." |

The `<original_task>` tag is from his slide.

## Recommended defaults **[inference]**

1. One agent for simple work.
2. A fresh read-only verifier for anything that will be merged.
3. The verbatim rule in `CLAUDE.md`: almost free, useful everywhere.
4. Specialist reviewers only for large or risky changes, with one review and at most one repeat after fixes.
5. Lanes only when files do not overlap.
6. Best of N and councils only for hard problems, because each multiplies token use.

For the approach 3 trial, add items 2 and 3 from the start.

## Open questions

- What is the source for overlapping edits failing about 30% more often?
- How much do these results change with current models? Several studies used older ones.
- Is the full Super Team worth its tokens compared with a builder and one verifier? No one has shown this yet, as far as was found.
