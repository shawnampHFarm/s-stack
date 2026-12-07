# What to check for each thread

A thread is finished only when every check below comes back clean. Record each result.

## Whose thread it is

In the all-threads scope, read each session's `parent_session_id` (in `list_sessions` rows, where shown) and its first user message (`list_events` with kinds `user`):

- **This thread's child:** by step 1's children rules.
- **Another coordinator's child:** another session created it (its `parent_session_id`) or sent its brief. That sender, or the thread that took over from it, drives it.
- **The owner's own:** the owner started it, or a scheduled task did (no parent session).

Threads this thread does not own are read only: run the checks with reads (skip the `fetch` below and say the refs may be stale), report them, and put each open item to the owner in step 4. Archive, message, resume or clean one up only when the owner's answer names that action for that thread.

**Driven live:** the owner's latest message in the thread (sent by the owner, not by another thread) came within the last hour. Sort the thread Running and ask nothing about it.

## The thread

`get_session` and `list_events` (kinds `assistant`, `user`, `result`) return most of these.

- **Runs.** `status_bucket` (working, blocked, review_ready, completed, failed) and how the last turn ended (the last `result` event), not only the session's status. A failed or interrupted last turn stopped mid-task. A `connection_status` of disconnected means it lost its worker mid-turn. A session shown working whose `updated_at` is long past, with nothing to explain the wait, is stalled.
- **Archived**, and when. Not archived yet is clean; step 5 archives it. An archived session whose last turn failed was archived on a stop, not on finished work.
- **Pending questions.** `status_bucket: blocked` with a question in its last assistant turn, or a question in its latest report to this session. A blocked session with no question in its turns is waiting on a permission approval, answerable only in that session.
- **Background tasks and watched PRs:** what its last report or assistant turn says it is waiting on, and its PR's state.
- **Final report.** A child's final report to the thread that drives it now: its launcher, or the thread that took it over (search that thread's history for messages from the child), or, when it reported through its PR, its final PR comment or description. The owner's own sessions have none. Everything the report named as still open must have cleared.

## The work

Use the worktree path and branch the thread records. Run git with `-C <worktree>`, after `git -C <worktree> fetch --prune`.

- **Worktree.** Gone: run the remaining checks on the branch and its PR. Present but not the root of a git checkout (a scratch folder: often the path a thread records with no branch, or `git -C <folder> rev-parse --show-prefix` fails or prints a non-empty prefix): the checks below do not apply to it. Once the thread is otherwise finished, the folder is an open item: list what it holds by Lifecycle's [scratch folders](../../s-launch/references/lifecycle.md#scratch-folders) rule.
- **Files:** Lifecycle's [worktree removal](../../s-launch/references/lifecycle.md#worktree-removal) check 3 (`status --porcelain --ignored`).
- **On GitHub:** Lifecycle's check 4. A quick first look is `git -C <worktree> log --oneline HEAD --not --remotes`, but a squash-merged branch that was deleted shows there too, so check 4 decides. A commit the child named in a report that is no longer on its branch: find it with `git -C <worktree> branch -a --contains <sha>` before calling it lost.
- **Processes:** `lsof +D <worktree>`. For a finished child, a process other than its own idle session blocks removal.
- **PRs:** `gh pr list --head <branch> --state all --json number,state,isDraft,mergeable,reviewDecision` in the work's repository. Name what an open PR waits on: the owner's review or merge, CI, a review thread.
- **Tickets** the brief or the reports name: open or closed (`gh issue view <n> --json state`, or the project's tracker).
