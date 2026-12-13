# Token economy

How this project spends its agents' tokens. Detail of the "Token economy" rule of `AGENTS.md`
section 6. No check enforces it; review holds it. The reasons and the traps are in the
playbook's `token-economy` sheet. Replace each TODO(kickoff) with the project's choice.

## Rules

1. **Model and effort are stated at every launch** of a thread or sub-agent. Left unsaid, a
   session takes those of the last one launched.
2. **The cheapest pair that holds**, per kind of work:

| Work | Model, effort | Raise it when |
| --- | --- | --- |
| Code | TODO(kickoff) | Verification matters: schema, rights, status machine, debugging |
| Configuration, text keys, translations, seed | TODO(kickoff) | It skips a check |
| Design | TODO(kickoff) | Artboards come back incomplete |
| Reading and searching (sub-agent) | cheapest tier, low | Never |

3. **Reading goes to a cheaper model**: searches, many files, logs, diffs. A sub-agent
   inherits its parent's model unless it is given its own.
4. **Effort goes down as the work goes down.** Once the pull request is open, watching its
   queue, CI and review events runs at the lowest effort, without being asked; raise it for
   a fix that needs thought.
5. **Never pay twice.** Re-run only the failing tests; do not re-run a check that passed on
   unchanged files; subscribe to events rather than poll.
6. **Quality is not traded.** Fresh-context reviewers, the full verify before a pull request
   and the second pass on the risky tier keep their effort.

A session that stops early or reports done without running a check moves one level up, for
that task only.
