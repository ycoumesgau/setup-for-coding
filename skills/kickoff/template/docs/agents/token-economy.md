# Token economy

How this project spends its agents' tokens. Detail of the "Token economy" rule of `AGENTS.md`
section 6. `scripts/agent-memory-check.mjs` holds rule 1 for agent files; review holds the
rest. The reasons and the traps are in the playbook's `token-economy` sheet. Replace each
TODO(kickoff) with the project's choice.

## Rules

1. **Model and effort are named at every launch** of a thread, a sub-agent or an agent,
   whatever the subject. Left unsaid, a thread takes those of the last one launched and a
   sub-agent those of its parent. Every file in `.claude/agents/` names `model:` and
   `effort:`; `scripts/agent-memory-check.mjs` refuses one that does not.
2. **The pair follows the reasoning the task needs, not its domain.** "It is code, so the
   strongest model" is no reason, nor is "it is cheap". Ask: how many unwritten decisions does
   the task take, and what does an error nobody sees cost? In doubt for code, take the
   stronger model: code built weak and reviewed strong costs more than code built right.

| What the task asks | Examples | Model, effort |
| --- | --- | --- |
| One precise action at a known place, of several calls | set a list of texts given word for word, find files, read a long log | Haiku, low; medium if the action includes a check |
| A scoped change with no design decision | configuration, text keys, translations, a targeted CSS fix, a bug whose cause is known | Sonnet, medium |
| The default build work, several steps | a feature, a screen from its design, a route, a fix | Opus, medium |
| Work where verification matters | schema, migrations, rights, a status machine, a bug whose cause is unknown | Opus, high |
| Large ambiguous design | architecture, setting up a design system, a root cause nobody finds | Fable, high (set it: the CLI default is medium), its reason written in the brief |
| TODO(kickoff): a kind of work proper to this project | | |

   The cheapest tier never writes code and never gives a decision or a review verdict.

3. **Reading goes to a cheaper model**: searches go to `Explore`, redefined in
   `.claude/agents/` on the cheapest tier at low effort, because the built-in one runs on its
   parent's model; a long log, which needs the shell Explore lacks, to a sub-agent launched on
   the cheapest tier. A task of one tool call opens no thread: the session that has it does it.
4. **Effort goes down as the work goes down.** Once the pull request is open, watching its
   queue, CI and review events runs at the lowest effort, without being asked; raise it for
   a fix that needs thought.
5. **Never pay twice.** Re-run only the failing tests; do not re-run a check that passed on
   unchanged files; subscribe to events rather than poll.
6. **Quality is not traded.** Fresh-context reviewers keep their pair (`reviewer-risk` and
   `reviewer-conformity` on Opus, high; `reviewer-prototype` on Opus, medium, since its work is
   visual), as do the full verify before a pull request and the second pass on the risky tier.

A session that stops early, skips a file or a check, or reports done without running it moves
one effort level up, then one model up, for that task only.
