# Approach 4: OpenAI's factory, agents from idea to production and back

Researched: 2026-12-28

## Summary

OpenAI runs agents across the whole software lifecycle, all built on Codex: writing code, testing, review, deployment,
monitoring and incident response. It is [approach 3](03-issue-to-pr-factory.md) **extended past the merge**. Agents watch
each change reach production, and production problems start new agent work.

Little of it can be copied directly: OpenAI has an unlimited token budget and its own internal infrastructure. The ideas do
transfer, especially three: make the repository easy for agents to understand, have a second agent try to disprove the
first, and turn one recurring job at a time into a factory.

## Sources and confidence

| Label | Source | Type |
|---|---|---|
| **[Orosz]** | [Inside OpenAI's agentic software factory](https://newsletter.pragmaticengineer.com/p/openai-software-factory), 2026-09-15 | Journalist's visit and interviews with seven OpenAI staff |
| **[Perf]** | [How OpenAI's Performance Factory keeps ChatGPT fast](https://openai.com/index/how-openai-performance-factory-keeps-chatgpt-fast/), 2026-11-19 | OpenAI engineering post |
| **[Harness]** | [Harness engineering](https://openai.com/index/harness-engineering/), 2026-02-11 | OpenAI engineering post |
| **[Symphony]** | [Symphony post](https://openai.com/index/open-source-codex-orchestration-symphony/) and [spec](https://github.com/openai/symphony) | OpenAI post and open-source spec |
| **[CC docs]** | [Claude Code documentation](https://code.claude.com/docs/en/overview) | Official, read 2026-12-28 |

Caveats:

- **The Orosz article is paid.** Sections 1–3 are free and were read in full, including the whole factory section. Sections 4–7
  (tooling, infrastructure, API reliability, how the job is changing) were not read.
- OpenAI sells Codex, and all figures are its own. This file was written with Claude, a competing product.
- These sources describe **different teams**, not one uniform process.

**[inference]** marks my conclusions. Nothing was installed or tested.

## Pipeline **[Orosz]**

```text
person defines the outcome
  -> gather context     docs in the repo, GitHub, Slack, Notion, logs, metrics
  -> implement          agent changes code and checks that it works
  -> build, test, CI    agent stays with the PR until it is green; performance checks too
  -> agent review       several specialists, each covering one area
  -> risk rating        low: may be approved automatically, where a team opted in
                        high: more agent reviews, or a required human review
  -> PERSON             approves the change for production
  -> agentic deploy     one agent per change, watching it until fully rolled out
  -> observe            agent builds its own dashboard for that change
  -> feedback           Perf Factory and Sevbot turn problems into work
```

### What it adds to approach 3

| Stage | Approach 3 | OpenAI |
|---|---|---|
| Review | Usually one fresh reviewer | Several specialists, such as cloud infrastructure and security |
| Approval | A person merges every PR in most examples | Depends on risk; low-risk auto-approval is opt-in |
| Deployment | Usually outside the factory | An agent follows each change until it is safely live |
| Production | Monitoring may open issues | Alerts start agents that investigate and propose fixes |
| Incidents | Not covered | Sevbot gathers context and suggests mitigations; it acts only when an engineer says so |

## Performance Factory: the clearest example **[Perf]**

The best-documented part, and a useful template because it automates **one recurring job** end to end:

```text
alert -> agent finds cause -> second agent tries to disprove it -> agent proposes fix
      -> second agent challenges the fix -> ENGINEER reviews and deploys
      -> agent checks recovery -> resolved, or back to investigation
```

It has four parts:

1. **Task service:** states, allowed transitions and human-only steps in a config file; one Markdown prompt per state.
2. **Dispatch loop:** starts an agent whenever a task is ready for its next step.
3. **Cloud agents:** run under their own service identity, so permissions are limited and actions traceable.
4. **Subscriptions:** wake the agent on a review comment, failed check or finished deployment, so none sits waiting.

**Results in just over three months:** more than 1,700 investigations and over 600 root causes found. In a manual check of 100
diagnoses, 70% were accurate. The post gives no cost and no number of fixes shipped, and says that getting fixes right was
harder than finding the cause.

### How they got there

1. Engineers investigated by hand and built tools.
2. They worked with Codex as a partner.
3. They wrote the method down as a skill and tested it against past incidents.
4. They noticed they were only copying alerts into Codex and results back out.
5. They let alerts start the agent.
6. They added task state, handoffs and recovery checks. Only this step is "the factory".

This order is the most reusable lesson here: **automate a job only after a person has repeatedly done it well with an agent.** **[inference]**

## Making the repository work for agents **[Harness]**

One team built an internal product with no hand-written code: about a million lines and 1,500 merged PRs in five months, starting
with three engineers. What they found:

- **A map, not a manual.** One huge `AGENTS.md` failed. About 100 lines now point to a structured `docs/` folder.
- **If it is not in the repository, it does not exist for the agent.** Decisions made in Slack must be written down there.
- **Enforce architecture with code.** Custom linters check layers and dependencies; their error messages tell the agent how to fix the problem.
- **Let agents see the running app.** Each worktree starts its own copy with browser control, logs and metrics.
- **Clean up continuously.** The team spent every Friday removing "AI slop" until scheduled agents took over with small refactoring PRs.
- **When an agent fails, improve the environment** rather than asking it to try harder.

This team is close to a "dark" factory: human review is optional, and agents often merge their own PRs. The authors say this
should not be assumed to work elsewhere without similar investment, and that they do not know how the architecture holds up over years.

## Limits and warnings

- **Load moves downstream.** Some build, test and deploy systems saw about 10 times more load in six months. **[Orosz]**
- **Agents stop at the first plausible answer.** Some early diagnoses were wrong, which is why the second agent exists. **[Perf]**
- **Fixes can be overcomplicated or cause new problems.** **[Perf]**
- **Agents produce more findings than people can read.** Grouping, ranking and short summaries became real work. **[Perf]**
- **It is not autonomous.** People still approve production changes and incident actions, and on-call duty remains. **[Orosz]**

## Comparison of the four approaches

| | 1. Bakunov | 2. Umputun | 3. Issue-to-PR | 4. OpenAI |
|---|---|---|---|---|
| Covers | Request to merge | Any task, usually to merge | Issue to PR | Idea to production and back |
| Coordination | Orchestrator | Thin router | Issue tracker and triggers | Task states and a dispatch loop |
| Second opinion | Different vendor's model | Critic agent, often Codex | Fresh verifier | Specialists, plus an agent that tries to disprove |
| Human role | Minimised | Present, made cheap | Specs and merges | Outcomes, risky changes, production |
| Needs | A tuned custom system | agterm on macOS | Good tests, GitHub | Strong monitoring, CI and deployment tooling |
| Copy it today? | Parts | Parts | **Yes** | Ideas and patterns; Symphony spec is public |
| Best fit | Large, long-lived codebase | One expert, many tasks | Most teams | Companies running large live services |

## Building the ideas with Claude Code **[inference]**

| OpenAI idea | Claude Code equivalent | Notes |
|---|---|---|
| Short map plus `docs/` | `CLAUDE.md` linking to `docs/` | Easy, do first |
| Architecture enforced by code | Custom lint rules in hooks and CI | Easy to moderate |
| Agent sees the running app | Browser tools, one worktree per task | Moderate |
| Specialist reviewers | Subagents with separate instructions, or `/code-review` | Moderate; costs more tokens |
| Try to disprove the result | Separate subagent or a different vendor's model | Easy, high value |
| Risk-based approval | [Claude Approvals](https://code.claude.com/docs/en/approvals): a policy file with risk classifiers | Public beta; Team and Enterprise only |
| Alert starts an agent | [Cloud scheduled task](https://code.claude.com/docs/en/routines) with an API trigger | Research preview |
| Continuous cleanup | Scheduled task opening small refactoring PRs | Easy once tests are reliable |
| Agent follows a deployment | Deploy pipeline calls a scheduled task | Needs access to monitoring data; start read-only |

## Assessment **[inference]**

**Do not start here.** The deployment and production stages pay off only with a live service, good monitoring and real traffic.
For one person or a small team, the best use is as a **source of upgrades for approach 3**.

Take now:

1. A short `CLAUDE.md` that points to `docs/`.
2. A second agent told to *disprove* the diagnosis or the fix.
3. Architecture rules enforced by linters.
4. A small scheduled cleanup PR.

Take later: alert-triggered investigation, then risk-based approval. Leave out for now: agentic deployment and automatic incident response.

### Suggested trial

1. Run the approach 3 trial first, adding items 1 and 2 above.
2. Choose one recurring job, such as flaky tests, dependency updates or error-log triage.
3. Do it with Claude Code by hand several times and write the method down as a skill.
4. Test the skill on 5–10 past cases where the right answer is known.
5. If results are good, add a trigger. Let it investigate and report only, then allow draft PRs.
6. Measure diagnosis accuracy as well as the measures used for the other approaches. OpenAI's 70% is a useful reference point.

## Open questions

- What do the paid sections say about tooling, harness efficiency and the changing engineering role?
- What does this cost per fix? OpenAI does not say.
- How often does a low-risk, automatically approved change cause a problem?
- Does a fully agent-written codebase stay maintainable? [Approach 3](03-issue-to-pr-factory.md) covers a team that found it did not.
