---
title: Pull request size
group: method
reviewed: 2026-12-16
---

# Pull request size

Agents open pull requests faster than people, and every one pays the same fixed price: a CI
run, another in the merge queue, a review, a session that waits. Left to habit, agents swing
between two failures: a pull request per design piece or per fix, which spends CI on nothing,
and a whole feature at once, which no fresh-context review reads well.

## When it matters

- At kickoff, when writing the unit of work into the contract.
- When CI minutes or queue time grow faster than merged features.
- When design arrives in pieces, or a replay in production keeps finding the next blocker.

## Decide

1. **The unit.** What a pull request must deliver to stand on its own: a screen or a flow with
   its server part, texts and tests, not a design delivery, a review round or a red run.
2. **What is counted.** Hand-written lines, without tests, generated files and lockfiles;
   counting tests pushes sessions to write fewer.
3. **The band.** A floor under which work waits for the next lot, a ceiling above which it is
   cut, and the exceptions to the floor.
4. **The seam.** Where a large change is cut: by group of screens with their server part, or
   server first.
5. **How many open at once,** and what happens to pieces that arrive while one is queued.

## Options

| Option | Gives | Costs | Choose it when |
| --- | --- | --- | --- |
| Small changes, about 100 lines | Fast, thorough human review | Many fixed costs; pieces without context | People review and CI is cheap |
| A band on hand-written lines, exceptions listed | Few pull requests, each reviewable | A count to compute, judgement at the seams | Agents write, CI is heavy or queued: the default |
| Whole features, gated by risk labels and flags | One review per feature | Review stops reading; rollback must be strong | Feature flags and progressive rollout exist |
| Stacked pull requests | Small reviews of a large change | Squash merges of stacked branches lose fixes | Tooling built for stacks, no squash queue |

## Default

A band on hand-written lines: below about 150, no pull request of its own; 150 to 1,500, the
target; above, cut at a seam that is checked on its own, preferably a group of screens with
their server part, "server first" only when another session consumes it or it carries a
migration or rights. The pull requests of one task come from its session, in sequence: a new
session per pull request loses the thread of the work. One open pull request per session, a second only with no file in common,
never a branch stacked on an unmerged one. Design pieces keep landing on the same branch,
with a time limit of a few hours. Reviews and the owner's questions are settled before the
pull request opens; after, one grouped push per round. The template's
`docs/agents/pull-request-size.md` holds the rules and their exceptions.

The reason: the fixed price per pull request dominates when CI runs long, while
fresh-context reviewers still found real defects at 1,000 to 1,800 lines. The limit: with
cheap CI and human reviewers, lower the band toward 100 to 400 lines.

## Traps

- **Design copies as pull requests.** On one production project, 44 of 298 merged pull
  requests in nine days only copied design frames, one per design version, each paying two
  full CI runs of about 145 runner-minutes. Grouped every four hours, one session's 16 would
  have been about 6.
- **The fixed cost does not shrink with the diff.** The same project measured about 290
  runner-minutes per pull request, a 40-line copy as much as a 5,000-line feature.
- **Too large hides defects.** On the same project, 40 of 298 exceeded 5,000 lines; the
  authors of an 8,000-line one said its review was too much for a fresh context, and a second
  risk pass found four points mixed in with unrelated screens.
- **Counting generated files misleads.** Migration snapshots made up to 85% of a diff, and
  several pull requests of 20,000 to 41,000 lines were mostly snapshots.
- **"One replay, one pull request" fails.** A blocker that stops a replay in production hides
  the steps after it until its fix deploys: such a blocker needs its own pull request.
- **Registries cost more than size.** One pull request left the queue three times on
  conflicts in a stylesheet index every branch appended to: 5.5 hours from opening to merge
  for one hour of code. Two migrations took the same sequence number; one was renumbered three
  times, about seven hours. The cure is structural (`data-and-migrations`,
  `coordination-between-sessions`).
- **Flaky tests in an all-green queue.** One flaky test held the queue about three hours; two
  sessions fixed it in parallel. One owner per flaky test, announced on an issue.
- **Stacked branches and squash.** A branch stacked on an unmerged one, squash-merged,
  duplicated a type and erased another session's fix.

## Hold it with a check

- `node scripts/risk-tier.mjs` prints the hand-written size and its band from `risk-tiers.json`
  (`size.floor`, `size.ceiling`, `size.notCounted`). It informs; it never fails.
- The contract's Method section names `docs/agents/pull-request-size.md`; a structure test of
  the template proves both are laid.
- The rest (the seam, the exceptions, one open pull request) has no check: review holds it.

## Sources

- Experience: one production project with a merge queue, 298 pull requests measured over nine
  days and twenty agent sessions asked how these rules would have changed their work (2026).
- Google, "Small CLs" (engineering practices): one self-contained change, with its tests;
  about 100 lines usually reasonable, 1,000 usually too large.
  <https://google.github.io/eng-practices/review/developer/small-cls.html>
- SmartBear's Cisco study (2006): review effectiveness falls beyond 200 to 400 lines; vendor
  figures, not replicated.
- Graphite, "The ideal PR is 50 lines long": vendor data favouring small stacked changes.
- Rootly, "Why we got rid of our small-PR rule" (2026): with agents, risk labels and flags in
  place of a size rule.
  <https://rootly.com/blog/why-we-got-rid-of-our-small-pr-rule.md>
- arXiv 2601.00753 (2026, preprint): among 33,000 agent-written pull requests, those not
  merged were larger and failed CI more often.
- Claude Code, "Best practices" (read 2026-12-16): no size rule; review by a fresh context,
  against the specification.
  <https://code.claude.com/docs/en/best-practices>
