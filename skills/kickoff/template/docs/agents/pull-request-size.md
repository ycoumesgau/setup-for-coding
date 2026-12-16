# Pull request size

How this project cuts work into pull requests. Detail of the "One task, one session; one
branch per pull request" rule of `AGENTS.md` section 6. `node scripts/risk-tier.mjs` prints
the size and its band; review holds the rest. The reasons and the traps are in the playbook's
`pull-request-size` sheet.

Every pull request pays the same fixed price whatever its size: a CI run on the pull request,
another in the merge queue when there is one, a review, and a session that waits. Too small,
and that price is paid for nothing; too large, and the review stops seeing. These rules sit
between the two.

## Rules

1. **The unit.** A pull request delivers a piece that stands on its own, end to end: a screen
   or a flow with its server part, its texts and its tests. Never a design delivery, a review
   round or a red CI run. Independent small fixes of one request go together, cut by surface
   (the server, one app), not by issue. A task that needs several pull requests stays in the
   session that started it, which opens them one after another and keeps the thread of the
   work; a new session is for an independent task.
2. **The size** is counted in hand-written lines: added plus deleted, without tests, generated
   files and lockfiles (`size.notCounted` in `risk-tiers.json`; add the project's text
   catalogues and copied design files there).
   - Below the floor (150 lines): no pull request of its own, unless rule 8 allows it. The work
     waits on its branch and joins the next lot.
   - From the floor to the ceiling (1,500 lines): the target.
   - Above the ceiling: cut at a seam that is checked on its own, preferably a group of
     screens or states with their server part. Cut "server first, screens after" only when
     another session consumes the server part, or when it carries a migration or rights. A
     contract change read by several screens stays one pull request if its review holds in
     two rounds.
   - Never mix tier 2 (rights, a migration, this contract) with an unrelated feature.
3. **Open pull requests.** One per session. A second one is allowed when
   `node scripts/overlap.mjs` shows no file in common. Never stack a branch on a pull request
   that has not merged: wait for its merge, working locally.
4. **Design that arrives in pieces.** Keep building on the same branch as each piece arrives.
   Open the pull request when the request is built, or at the latest three hours after the
   first piece if what arrived stands on its own; the rest goes to the next lot. Open at once
   if another session waits on the server part. A piece that arrives while the pull request
   is in the queue goes to the next lot. Copied design files go in the pull request of the
   code that uses them.
5. **Before opening:** reviews done, the owner's questions settled, and the local checks that
   cover the touched files run (`node scripts/verify.mjs --full`, and any check CI alone runs
   for them). **After opening:** one grouped push per review round or per red run, after
   replaying locally the check that failed. A decision or a defect that arrives while the
   pull request is queued goes to the next lot, unless it blocks production.
6. **A replay in production** gives one pull request for all its findings. Exception: a
   blocker that stops the replay gets its own, one at a time, with the non-blocking defects
   seen so far and the test that reproduces it, seen red.
7. **The merge queue.** Dropped by a failure foreign to the pull request: queue it again once,
   without a push. Dropped by a conflict: merge the default branch once and queue at once. A
   flaky test on the default branch: one session owns the fix and says so on an issue; the
   others queue again. Follow the merge at the lowest effort, and prepare the next lot on a
   new branch, without a pull request.
8. **Exceptions to the floor:** a fix that blocks production, a red default branch or queue,
   a dependency of another session, a separate issue to close, a test pass by the owner (one
   pull request per pass).
9. **Reviewers** receive the diff without the files `size.notCounted` names.
10. **Migrations** that a tool numbers in sequence: before queueing one, check that no other
    pull request carrying a migration is in the queue; if one is, wait for its merge, then
    renumber yours on top of the default branch and regenerate its snapshot. TODO(kickoff):
    the command that renumbers, or "timestamps: not needed" if the tool names migrations by
    time.

## A second producer

When part of the work is built elsewhere (another project, another account, another tool, a
person) and reaches this repository only through it, the same rules hold, with two changes.
Design files the other side builds from are copied to the default branch on their own, grouped
at most every four hours and exempt from the size band, since that side reads only the default
branch. Requests between the two sides are issues, never a channel that only one side reads.
