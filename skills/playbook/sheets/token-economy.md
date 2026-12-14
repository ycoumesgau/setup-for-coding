---
title: Token economy
group: method
reviewed: 2026-12-14
---

# Token economy

A project built by agents spends its tokens on every launch, every sub-agent and every wait.
Left to defaults, each session runs the dearest model at the setting it inherited, reads whole
trees itself, and keeps a high effort while it only watches a merge queue. The cure is a few
reflexes, written once, that cut the spend without touching the checks that give quality.

## When it matters

- At kickoff, before the first thread is launched.
- When a plan's weekly quota, or a bill, runs out faster than the work advances.
- When a new kind of session appears (design, review, merge watching, bulk reading).

## Decide

1. **The criterion, then the default pair per kind of reasoning**, not per domain: one precise
   action, a scoped change, multi-step building, work where verification matters, large
   ambiguous design. Written as a table, with the sign that raises a level. "It is code" or
   "it is cheap" decides nothing.
2. **Who states the pair.** Every launch of a thread or sub-agent names its model and its
   effort; none inherits.
3. **What a cheaper model may do alone**: one precise action at a known place, a search, a
   log read. What it may not: write code, give a decision or a review verdict.
4. **When effort goes down.** The moments where only waiting remains: watching a pull request
   through its merge queue, polling nothing, answering a routine event.
5. **What is never re-run**: a check that passed on unchanged files; a whole suite when a few
   tests failed.
6. **What is never saved on**: the fresh-context reviewers, the full verify before a pull
   request, the second pass on the risky tier.

## Options

| Option | Gives | Costs | Choose it when |
| --- | --- | --- | --- |
| Pair named at every launch, chosen by the reasoning, raised on a sign | A predictable spend; no silent inheritance; the strong model where it pays | A line in every brief; a field in every agent file | The default |
| One strong model and one effort everywhere | Nothing to decide | The dearest tier on reading, waiting and routine edits | A short project with one session at a time |
| The cheapest model everywhere | The lowest spend | Early stops, unrun checks, shallow reviews | Never for code or review; only for reading |

## Default

The question at each launch: how many unwritten decisions does the task take, and what does an
error nobody sees cost?

| What the task asks | Examples | Pair |
| --- | --- | --- |
| One precise action at a known place, of several calls | set a list of texts given word for word, find files, read a long log | cheapest tier, low; medium if it includes a check |
| A scoped change with no design decision | configuration, text keys, translations, a targeted style fix, a bug whose cause is known | mid tier, medium |
| The default build work, several steps | a feature, a screen from its design, a route, a fix | the recommended starting model, medium |
| Work where verification matters | schema, migrations, rights, a status machine, a bug whose cause is unknown | the same, high |
| Large ambiguous design | architecture, setting up a design system, a root cause nobody finds | top tier, high, never left on a medium default, its reason written |
| Additions to an existing design | a missing state in a frozen canvas | the recommended starting model, medium |

- **In doubt for code, take the stronger model.** Code built on a weak model and reviewed on a
  strong one costs more than code built right; price is not the argument, rework is.
- **Reviewers carry their own pair** in their definition: security and conformity at high,
  a visual comparison at medium (vision holds at low effort on the current models).
- **Reading and searching** go to an `Explore` agent redefined on the cheapest tier at low
  effort: the agent CLI's built-in one runs on its parent's model.
- **A task of one tool call opens no thread**: the session that has it does it.
- **After the pull request opens**: low effort to watch the queue and CI. Keep the model; a
  switch mid-thread re-reads the whole context.
- **Re-runs**: only the failing tests, until they pass; the whole suite once, before the pull
  request opens, and again only on a request or when most of it failed.
- **Raise a level, for that task only,** when a session stops early, skips a file or a check,
  or reports done without running it: effort first, then model.

Reason: the vendor's own guide gives the mid tier "bug fixes, targeted code generation" and
the cheapest "subagent tasks", and keeps the strong model for long multi-step work. Users'
reports agree: the mid and strong tiers tie on short scoped tasks, the strong one finds clearly
more defects in a risky review, and the cheapest tier is good at a targeted search but not at
broad research or code. The limit: no eval of the project's own tasks backs these pairs.

## Traps

- **"It is code, so the strongest model."** A session launched on the top model to paste one
  link through a connector, on one production project, because the task touched a repository.
  The domain does not decide; the reasoning does.
- **The cheapest tier writing code.** It passes simple tests and leaves code a reviewer then
  rewrites; keep it to actions and searches.
- **The built-in search agent inherits.** On a strong parent it searches on the strong model;
  redefine it with its own model.

- **Inheritance.** A session launched without a model or effort took those of the last one
  launched, on one production project. Sub-agents inherit their parent's model too. Name
  both at every launch.
- **The top tier's default in the agent CLI is medium**, below where its gain starts and where
  it ends turns early. Set the effort at launch.
- **Low on the mid tier skips checks**: the report says done, the test was never run.
- **A shared weekly quota.** On a plan, every call to the top tier draws from the same limit as
  the cheaper ones, faster; a design pass on it reduces the code sessions of the same week.
- **Polling.** A loop that checks a pull request every few minutes spends a turn each time;
  subscribe to its events and end the turn.
- **A saving that makes a check skippable** is not a saving: a reviewer left on low, or a
  verify run only in CI, moves the cost to the rework.

## Hold it with a check

Nothing inside a repository sees which model a thread was launched with: say so in the
contract. What can be held: every agent definition names `model:` and `effort:`, and the
agent-memory check refuses one that does not.

## Sources

- Experience: several parallel agent sessions on one production project and one consumer
  platform (2026), where the pair was stated at launch and effort lowered while waiting.
- Anthropic, "Effort" and "Claude Code model configuration" documentation: effort levels and
  their uses, the agent CLI's defaults per model, sub-agents inheriting the session's model.
- Anthropic, "Claude models on your plan": the top tier draws faster on a shared weekly limit.
- Anthropic, "Choosing a model" and "Optimizing for cost and intelligence": the selection
  matrix per tier; cheaper sub-agents on code cut cost and pass rate about as a lower effort
  does.
- Published user comparisons (2026, small samples): the mid and strong tiers on short scoped
  tasks and on risky review; the cheapest tier as a search agent and as parallel researchers;
  the top tier's cost per effort level.
