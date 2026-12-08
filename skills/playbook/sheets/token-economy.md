---
title: Token economy
group: method
reviewed: 2026-12-08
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

1. **The default pair per kind of work**: a model and an effort for code, for configuration,
   for design, for review, for reading. Written as a table, with the sign that raises a level.
2. **Who states the pair.** Every launch of a thread or sub-agent names its model and its
   effort; none inherits.
3. **What a cheaper model may do alone**: searching, reading many files, summarising logs and
   diffs, bulk edits checked by a test. What it may not: a decision, a review verdict.
4. **When effort goes down.** The moments where only waiting remains: watching a pull request
   through its merge queue, polling nothing, answering a routine event.
5. **What is never re-run**: a check that passed on unchanged files; a whole suite when a few
   tests failed.
6. **What is never saved on**: the fresh-context reviewers, the full verify before a pull
   request, the second pass on the risky tier.

## Options

| Option | Gives | Costs | Choose it when |
| --- | --- | --- | --- |
| Pair stated at every launch, cheapest that holds, raised on a sign | A predictable spend; no silent inheritance | A line in every brief | The default |
| One strong model and one effort everywhere | Nothing to decide | The dearest tier on reading, waiting and routine edits | A short project with one session at a time |
| The cheapest model everywhere | The lowest spend | Early stops, unrun checks, shallow reviews | Never for code or review; only for reading |

## Default

- **Code**: the model Anthropic recommends to start from for code, at its default effort;
  raise to high where verification matters (schema, rights, a status machine, debugging).
  The top tier only where a reason is written, at high, and never left on a medium default.
- **Configuration, text keys, translations, seed, captures**: the mid tier at medium, with a
  real check required before it reports done. Not low: at low it may report a change as done
  without running anything.
- **Reading and searching**: a sub-agent on the cheapest tier, at low effort. A sub-agent
  inherits its parent's model unless given its own, so a parent on a dear model must name one.
- **After the pull request opens**: low effort to watch the queue and CI, a cheaper model to
  read a log. Raise it again only for a fix that needs thought, then lower it.
- **Re-runs**: only the failing tests, until they pass; the whole suite once, before the pull
  request opens, and again only on a request or when most of it failed.
- **Raise a level, for that task only,** when a session stops early, skips a check, or reports
  done without running it.

Reason: effort changes thinking and tool calls, not the length of replies, and tuning it is
usually a better lever than changing model. The limit: no eval of the project's own tasks
backs these pairs; they are a starting point to measure against.

## Traps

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

Nothing enforces a model choice from inside a repository. Say so in the contract ("Not
checked: review holds it"). What can be held: the reviewers' definitions carry an explicit
`effort`, and a test fails if one omits it.

## Sources

- Experience: several parallel agent sessions on one production project and one consumer
  platform (2026), where the pair was stated at launch and effort lowered while waiting.
- Anthropic, "Effort" and "Claude Code model configuration" documentation: effort levels and
  their uses, the agent CLI's defaults per model, sub-agents inheriting the session's model.
- Anthropic, "Claude models on your plan": the top tier draws faster on a shared weekly limit.
