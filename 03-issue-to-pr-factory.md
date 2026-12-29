# Approach 3: the issue-to-PR factory, the closest thing to an industry standard

Researched: 2026-12-28

## Summary

**There is no formal standard for a software factory.** There is a pattern that many published examples share:

> A work queue (usually the issue tracker) starts agents in isolated environments. Fixed checks and a separate AI reviewer
> test the result. The output is a pull request, and a person decides whether to merge it.

This file calls it the *issue-to-PR factory*. It is also described as a "light" factory, because people still read the code.
The opposite is a "dark" factory, where nobody does.

For Claude Code, the best starting point found is [addyosmani/factory](https://github.com/addyosmani/factory): an MIT-licensed
reference version built from GitHub Issues, skills, a verifier subagent and cloud scheduled tasks, with no custom orchestrator.

## Is it really a standard?

It is a common pattern, not an established norm:

- Gergely Orosz calls "software factory" the phrase of the year, but writes that nobody is building fully autonomous
  factories. Looking closely at the examples, he found better tooling and more automation. **[Orosz]**
- In a Sonar survey, 5% of developers and engineering managers use agentic software factories today; 34% expect their
  teams to adopt them within a year. Sonar sells code-checking tools. **[Sonar]**
- PostHog notes that there are no agreed criteria, only a spectrum of how much agents write and how much humans read. **[PostHog]**
- Endor Labs, a security vendor, calls ticket-to-PR "the model most enterprises are building now". **[Endor]**

## Sources and confidence

| Label | Source | Type |
|---|---|---|
| **[Stripe]** | Minions, [part 1](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents) and [part 2](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents-part-2) | Company's own account |
| **[OpenAI]** | [Symphony post](https://openai.com/index/open-source-codex-orchestration-symphony/), [repository and spec](https://github.com/openai/symphony) | Company's own account |
| **[StrongDM]** | [Software Factory site](https://factory.strongdm.ai/) | Company's own account |
| **[Factory]** | [addyosmani/factory](https://github.com/addyosmani/factory): README, ADVICE, charter template | Reference implementation |
| **[Osmani]** | [Software Factories, Light and Dark](https://addyosmani.com/blog/software-factories/) | Essay |
| **[Horthy]** | [Why Software Factories Fail](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/wsff.md) | Critique; sells related tooling |
| **[Orosz]** | [What's a "software factory" anyway?](https://newsletter.pragmaticengineer.com/p/what-is-a-software-factory) | Journalism; only the free part was read |
| **[Faros]** | [AI Engineering Report 2026](https://pages.faros.ai/hubfs/AI_Engineering_Report_2026_The_Acceleration_Whiplash_Faros.pdf) | Vendor telemetry |
| **[Endor]** | [Software factory examples](https://www.endorlabs.com/learn/software-factory-examples) | Vendor, second-hand summaries |
| **[PostHog]** | [Can software factories actually work?](https://posthog.com/newsletter/software-factories) | Vendor newsletter |
| **[Sonar]** | [Why dim software factories are the way forward](https://www.technologyreview.com/2026/12/11/1152208/why-dim-software-factories-are-the-way-forward/) | Sponsored article, not MIT Technology Review editorial |
| **[CC docs]** | [Claude Code documentation](https://code.claude.com/docs/en/overview) | Official, read 2026-12-28 |

**[inference]** marks my conclusions. Company results are self-reported and measure different things, so they should not be
ranked against each other. Nothing was installed or tested.

Possible bias: Addy Osmani, the author of **[Factory]** and **[Osmani]**, works on Claude Code at Anthropic, and this file
was researched and written with Claude.

## Pipeline

```text
issue, alert or chat message
  -> triage          small and allowed? needs a spec? blocked?
  -> spec            a person approves intent and design (larger work only)
  -> build           one agent, one isolated environment, one branch
  -> fixed checks    types, lint, tests, build
  -> AI review       a fresh agent that did not write the code
  -> pull request    with evidence: checks run, risks, open questions
  -> PERSON          merges, sends back or closes
  -> monitoring      findings become new issues
```

This is a composite; individual companies differ. **[inference, from Factory, Stripe, Osmani and PostHog]**

## Who does it

| Company | Starts from | Runs in | Human role | Reported scale |
|---|---|---|---|---|
| Stripe, Minions | Slack, CLI, web, internal tools | Isolated cloud machine, ready in 10 s | Reviews every PR | 1,300+ merged PRs a week with no human-written code **[Stripe]** |
| OpenAI, Symphony | Linear board | One workspace per issue | Reviews results | 500% more landed PRs on some teams in three weeks **[OpenAI]** |
| Uber | Slack | Cloud dev environment | Decides on every agent PR | Agents involved in 70%+ of PRs **[Endor]** |
| Runway | Plan approved by an engineer | Cloud agent | Approves plans and high-risk PRs | 38% of merged PRs in October 2026 **[Endor]** |
| StrongDM (dark) | Specs and scenarios | Copies of third-party services | Writes intent; reads no code | Not stated on the page read **[StrongDM]** |

Runway shows where the pattern may be heading: a separate agent rates risk, and only risky PRs need a person.

## Design principles that recur

1. **The tracker is the control panel.** State lives in issues, not in chat sessions, so a crashed run can be picked up again. **[OpenAI; Factory]**
2. **Isolation replaces permission prompts.** Stripe's agents run with full permissions because the machine has no production
   access, real user data or open internet. **[Stripe]**
3. **Use code for what is predictable, a model for the rest.** Linting and pushing are ordinary code; implementing and
   fixing CI are agent steps. Stripe calls this mix a *blueprint*. **[Stripe]**
4. **Limit retries.** Stripe allows at most two CI rounds, then hands over to a person. **[Stripe]**
5. **The writer never grades its own work.** The verifier reads the change without the author's explanation, then reverts
   the fix to prove the new test really fails. **[Factory]**
6. **Protect the tests.** Unattended runs may not edit existing test files. **[Factory]** StrongDM keeps scenarios
   outside the codebase for the same reason. **[StrongDM]**
7. **Limit the review queue.** When too many PRs are waiting, agents stop starting new work. **[Factory]**
8. **Autonomy follows consequences, not difficulty.** A large migration on an unlaunched project is safer than a
   50-line change to a client's login code. **[Factory]**

There is one real disagreement. Stripe fixes the steps in code, while OpenAI found that treating agents as rigid steps
in a state machine did not work well and moved to giving them objectives.

## What goes wrong

**Review becomes the bottleneck.** Faros compared the quarters of lowest and highest AI adoption for 22,000 developers: **[Faros]**

| Measure | Change |
|---|---|
| Tasks completed per developer | +33.7% |
| Median time in PR review | +441.5% |
| PRs merged without any review | +31.3% |
| Incidents per PR | +242.7% |

These are correlations, cover all AI coding tools rather than factories alone, and come from a vendor in this market.

**Fully unattended factories decay.** Dex Horthy's team stopped reading code in July 2025. They eventually hit problems the
agent could not solve in a codebase nobody understood. His estimate is that agent-built code starts to struggle after three
to six months. His advice is to plan more up front and keep reading the code. **[Horthy]**

**Middle ground:** automate individual loops whose result a machine can check cheaply and reliably, such as lint fixes,
and keep a person on anything expensive to get wrong. **[Osmani]**

## Building it with Claude Code

| Stage | Claude Code feature | Limits |
|---|---|---|
| Queue | GitHub Issues with labels, or Linear through a connector | |
| Trigger | [Cloud scheduled tasks](https://code.claude.com/docs/en/routines) (formerly routines): schedule, API call or GitHub event | Research preview; uses subscription allowance |
| Trigger, alternative | [GitHub Actions](https://code.claude.com/docs/en/github-actions): `@claude` in an issue, or automatic prompts | Runs on your CI runners |
| Spec | Plan mode, or [Spec Kit](https://github.com/github/spec-kit) | |
| Isolation | Cloud session, or a git worktree locally | A worktree separates files, not permissions |
| Rules | `CLAUDE.md`, skills, hooks | Guidance and guardrails, not a security boundary |
| Review | [`/code-review`](https://code.claude.com/docs/en/code-review-local) | Any plan; Claude may miss bugs |
| Review and fix | [`/ship`](https://code.claude.com/docs/en/ship-command): opens the PR, reviews, fixes, leaves the merge to you | Runs in your session |
| Managed review, fixes and approval rules | [Claude Ship](https://code.claude.com/docs/en/claude-ship) | Team and Enterprise plans only |
| Merge gate | GitHub rulesets and required checks | See below |

### Two things to know first

- **The GitHub plan matters.** Rulesets on *private* repositories need GitHub Pro, Team or Enterprise Cloud. GitHub returned
  "Upgrade to GitHub Pro or make this repository public" for this research repository. Without them, "agents never merge" is
  only an instruction, not something enforced.
- **The reference repository is partly out of date.** Its README says scheduled tasks cannot start from new issues, so it
  checks hourly. Current Claude Code docs list an **Issue** trigger. The repository's last commits are from August 2026.

### What addyosmani/factory adds **[Factory]**

- A **charter** you write: risk level, protected paths, what may be automated, and when to stop.
- Labels as the queue, and a fixed branch name per issue so two runs cannot take the same one.
- A check script whose verdict agents must quote word for word. A missing required check counts as a failure.
- Skills for triage, spec, implementation, verification and weekly monitoring, plus a `/factory` status view.
- No automatic merging at any risk level.

Its author advises **not** starting with it: use plain Claude Code first, and add the factory when queue state, handoffs or
review overload become problems you have actually seen.

## Comparison of the three approaches

| | 1. Bakunov: CM | 2. Umputun: agterm-hub | 3. Issue-to-PR |
|---|---|---|---|
| Main goal | Team-level quality with few people | Less mental load for one person | Predictable, reviewable delivery |
| Coordination | Orchestrator | Thin router, agents talk to each other | Issue tracker plus triggers |
| Where agents run | His own setup | Local terminal | Usually cloud, one environment per task |
| Quality control | Specialised roles, second vendor's model | Worker and critic pair | Fixed checks, fresh verifier, human review |
| Test protection | Coder technically cannot edit tests | None mentioned | Rule in the reference version |
| Human role | Minimised | Present throughout, made cheap | Approves specs and merges |
| Main bottleneck | Building and tuning the system | Local machine, tokens | Human review |
| Available today? | Supporting tools only | Parts; hub unpublished | **Yes, from public or built-in parts** |
| Best fit | Large, long-lived codebase | One expert, many parallel tasks | Teams, or work that needs an audit trail |

## Assessment for use with Claude Code **[inference]**

**Strengths:** available now, no custom orchestrator, work survives crashes, a clear record of every change, and it fits
tools most teams already use.

**Weaknesses:**

- It produces PRs faster than people can review them.
- It depends on good tests and well-written issues; vague issues give poor results.
- Agents work without mid-task steering, so ambiguous work suits it badly. OpenAI still does such work interactively.
- Issue text can come from outsiders. On a public repository, treat it as a prompt-injection risk and let only trusted people
  apply the label that starts work.
- For one person, the process may cost more than it saves.

**Recommendation:** use this as the base, and borrow from the other two: a critic from a different vendor (approaches 1 and 2),
a technical block on editing tests (approach 1), and agents that ask questions with a recommended answer (approach 2).

### Suggested trial

1. Pick one repository with reliable tests. Make sure merge rules can be enforced (public, or a paid GitHub plan).
2. Write five small issues with acceptance criteria, files in scope and the commands that prove success.
3. Run each by hand in Claude Code, ending in a draft PR. Use `/code-review`, then merge yourself.
4. Move repeated instructions into `CLAUDE.md` and a check script.
5. Only then add a trigger: a scheduled task that starts when a trusted person applies a label such as `agent-ready`.
   Allow at most three PRs waiting for review.
6. Try addyosmani/factory if step 5 shows real coordination problems.
7. Record the same measures as for approaches 1 and 2: time, human interventions, rework, defects after merge, and tokens.
   Add **review time per PR**, the likely bottleneck.

## Open questions

- Can a scheduled task be limited to one specific issue label? The docs list filters for pull requests, not for issues.
- How much subscription allowance does one issue use from start to finish?
- Which kinds of change could safely merge without a person, and what evidence would justify it?
- Do the other two approaches produce fewer defects per PR? Only a side-by-side trial would show it.
