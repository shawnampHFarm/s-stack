---
name: s-survey
description: Survey the child sessions a coordinator launched or took over, or every open session, ask the owner about every open item, then archive, resume or clean up as they answer. Use when asked to survey or settle child threads or all open threads, or before a coordinator hands off or stops.
---

# Survey

A child's thread status says what its last run did, not whether its work is done: a run cancelled by a host restart can leave a session idle with an unpushed commit, an open issue and no report. The survey reads each thread's live state and its work, then acts only where the evidence or the owner's answer allows.

s-launch owns the rules this skill applies: reports and settling in its [step 5](../s-launch/SKILL.md), cloud reports, worktree and scratch folder removal in its [Lifecycle](../s-launch/references/lifecycle.md) reference.

## 1. List the threads

Pick the scope from the request. **Children** is the default; **all open threads** applies when the owner asks to survey every open (not archived) session.

**Children.** A child is a top-level thread that this thread launched or took over from an earlier launcher. Launched threads usually carry no parent link, so find them by their first message:

- List this session's children: `list_sessions` with `children: true`, paging with `after_id` while `has_more`. Add sessions carrying the wave's tags (`list_sessions` with `tags`) and, for a launcher you took over, its children.
- For a candidate whose origin is unclear, read its first user message (`list_events` with kinds `user`, paging back with `before_id`). Keep it when it was created by this session or a launcher it took over from, or when its brief names this session as the report target.
- Add the ids this thread recorded, the senders of reports in this thread's history, and the threads a handoff to this thread named.
- Keep top-level threads only. Agent-tool subagents return their result inside their parent's turn and are not sessions; the surveying session is not its own child.

**All open threads.** Every session that is not archived (`list_sessions` with `mine: true`, paging to the end), except this one. Give each an owner by [Whose thread it is](references/checks.md#whose-thread-it-is): this thread's child, another coordinator's child, or the owner's own thread.

Done when every listed thread has a recorded owner and a note of how it was found.

## 2. Read each thread

For each child, run every check in [What to check](references/checks.md) and record each result. Threads this thread does not own get the same checks, with reads only. Read a child's state with `get_session` and `list_events`, and its final report from its `send_message` report in this session or, when it reported through its PR, from the PR ([Lifecycle](../s-launch/references/lifecycle.md#reports)).

Done when every check has a result, or the reason it could not run, for every thread.

## 3. Sort

Put each thread in exactly one group:

- **Finished:** every check in step 2 came back clean.
- **Running:** a run is active and making progress, or the thread waits on its own background task or watched PR, and nothing waits on the owner; or the owner is driving the thread live ([Whose thread it is](references/checks.md#whose-thread-it-is)).
- **Open:** everything else. Name the open item: a cancelled or stalled run, uncommitted or unpushed work, files the removal checks send to the owner, a pending question or approval, a PR waiting on the owner, a missing final report, a leftover worktree or scratch folder.

For a read-only survey or a dry run, stop here and report the table from step 6 with the action you would propose for each thread.

## 4. Ask

Send the background first as a normal message (parts under about 4,000 characters): one line per open item with the thread's link and the evidence. Then, in a separate later call, ask about every open item with the host's question tool (Claude Code: `AskUserQuestion`): at most 4 questions per call, each naming its thread and readable on its own, with the recommended option first. Ask further rounds until every open item has an answer.

A child's pending question goes into the round with its own wording and options, so the answer passes through unchanged (read from the child's last assistant turn; the answer goes back with `send_message`). A pending permission approval can only be answered in the child's own thread: tell the owner where. A PR waiting on the owner's review or merge is a question about the PR, not about the child.

An open item changes only after its answer arrives. Finished children and running threads need no question.

## 5. Act

A thread this thread does not own gets only what the owner's answer names for it; the actions below are for this thread's children.

- **Finished:** archive it if it is not archived (`archive_session`), then remove any local worktree by Lifecycle's [worktree removal](../s-launch/references/lifecycle.md#worktree-removal) step.
- **Resume:** unarchive it if archived (`unarchive_session`), then send it a brief with the state the survey found (the unpushed commits, the open ticket, what its last run was doing when it stopped), what to do next, and where to report, with `send_message` to its session id ([Lifecycle](../s-launch/references/lifecycle.md#reports)).
- **Answer a pending question:** respond with the owner's selections verbatim.
- **Archive or clean up:** archive it (`archive_session`), and remove only what the owner approved: a worktree by Lifecycle's removal step, a scratch folder by its [scratch folder](../s-launch/references/lifecycle.md#scratch-folders) step.

Merging, approving permissions and deploying stay with the owner.

## 6. Report

One row per thread: its link, whose it is and how that was found, its group, the evidence that put it there, and what was done. Then the owner's next steps as a numbered list, or "Nothing needed from you".
