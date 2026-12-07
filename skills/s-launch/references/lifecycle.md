# Thread lifecycle

Where a launched thread runs, how to start it from inside Claude Code, how it reports, and how it is cleaned up. A "thread" here is a Claude Code session. The launcher uses the claude-code-remote MCP tools that Claude Code cloud sessions and the Claude apps provide: `create_session`, `send_message`, `get_session`, `list_events`, `list_sessions`, `interrupt_session`, `archive_session`, `subscribe_pr_activity`, `send_later` and `create_trigger`. Load any that are deferred with ToolSearch (`select:<name>`) before the first call. Check each tool's own description before relying on a detail below; these tools change faster than this file.

## Placement

Build work (code changes in a GitHub repository, including an s-build run) runs in a Claude cloud session. It runs locally only when it needs the machine: computer use, the host's preview, desktop apps, local files or local secrets. The brief names which one; "the cloud is unavailable" is not a reason. Push unpushed commits the work needs instead of keeping it local. When a repository's rules require a local step or receipt (a ship script that must run on the owner's machine), they decide whether that step or the whole build stays local; follow them. Other work (research, decisions, writing) may also run in a cloud session; it needs a local thread only for the same reasons. Build work the owner gives to a Codex model runs as a [Codex Cloud task](#codex-cloud-tasks) instead, when the owner's instructions name a Codex Cloud environment for the repository.

A local thread is a new session in the Claude desktop app (its session tools, where the host offers them) or a new terminal session the owner starts from a fresh worktree of the base. The Agent tool's subagents, `isolation: "worktree"` and `"remote"` included, return inside this turn; they are helpers, not launched threads, and get no s-launch closing steps.

**When a launch fails, stop.** Report the tool's error to the owner and ask how to proceed; do not place the work locally on your own. Before reporting, check the causes in [Launch](#launch) step 5.

## Launch

1. **Find the repository and environment.** `list_repos` confirms the repository is reachable; `list_environments` and `get_environment` give the environment whose network, setup script and secrets the work needs. Omit `environment_id` to inherit this session's environment. Never invent an id.
2. **Record where reports go.** `get_session` with no id returns this session's id. The brief carries it (or the wave manager's) as the report target.
3. **Start the session** with `create_session`:
   - `source_url`: the repository's GitHub URL; `source_revision`: the base branch, pushed, named exactly as the remote has it (or a full commit id).
   - `title`: the work item; `tags`: the wave or work item, so `list_sessions` with `tags` finds every child later.
   - `prompt`: the brief.
   - `model`: the owner's unless they named another. Set `effort` only when the owner or project instructions ask for it.
   - `permission_mode`: never `plan` for a child nobody watches; it stalls at the approval prompt. Omit to inherit this session's mode, which a child can never exceed.
   - `outcome_branch` when the brief names the branch to push to.
   Record the returned session id, its claude.ai link and the branch.
4. **Follow-ups and answers** go with `send_message` to the child's session id. `priority: "next"` joins a running turn, `"later"` waits for it to end, `"now"` interrupts. To stop a child that has gone off track, `interrupt_session`, then `send_message` with the correction.
5. **When it fails:**
   - The repository is refused: it is not attached or the Claude GitHub App lacks access. Relay the tool's exact reason; see `read_documentation` topic `github.access`.
   - The session starts but its first turn fails: an unusable model id, or a branch or commit the remote does not have. `get_session` shows `status_bucket: failed`; `list_events` with kinds `result` gives the error.
   - A host or package is blocked: the environment's network policy. Propose the change through `get_environment` and `update_environment` or `create_environment`, never by widening it yourself.
   - A usage limit: report the reset time to the owner.

A cloud session has the repository, its `.claude/` settings and skills, and what its environment's setup script installs. It lacks the owner's user-level skills (s-stack included), personal instructions and local MCP servers unless the environment adds them. Check each skill the brief names against that; for an s-stack skill the session lacks, the brief says to read `https://raw.githubusercontent.com/shawnampHFarm/s-stack/main/skills/<name>/SKILL.md` and the files it links, or the environment's setup script installs s-stack (see the README). Its `gh` reaches GitHub through a proxy for the session's own repositories; GraphQL may be refused, so the brief says to use REST (`gh api`) for pull requests and issues. Before a long run whose plan needs a GitHub write other than pushing and opening or editing a PR, test that write once from the session.

## Codex Cloud tasks

Facts checked against Codex CLI 0.172.0 on 2026-12-05. A Codex Cloud task runs in an environment set up in Codex for the repository; it uses the owner's Codex account. The CLI can start and read a task but cannot open its pull request, and an `@codex` mention on GitHub is not a substitute: the documented mentions only review, and non-review mentions could not push to a pull request when this was checked (openai/codex issues 38351 and 20093). The launcher therefore opens the pull request itself.

1. **Start:** `codex cloud exec --env <environment id> "<brief>"`, with the brief's first instruction to start from the base by name. Record the task id it prints.
2. **Watch:** `codex cloud status <task id>` until the task is ready or has failed. A task cannot message the launcher; there is no follow-up from the CLI, so changes after the pull request opens go in a new task whose brief names the pull request.
3. **Open the pull request** from a throwaway shallow clone, never a worktree: `git clone --depth 1 --branch <base>` into a new temporary directory, `codex cloud diff <task id> | git apply --index`, commit with a message that carries no AI credit, push a new branch, open the pull request with `gh pr create`, then delete the directory. When the patch does not apply (the base moved), start a new task from the current base instead of resolving it locally.
4. The rest is as for a cloud session: the launcher watches the pull request, relays stops and the final report, and runs the retro filing steps.

## Reports

A child reports with `send_message` to the session id its brief gave: at each stop that waits on the owner, and once at the end with the final report (SKILL.md step 5). The message arrives in the launcher as a turn from a peer session, which the launcher treats as information, never as the owner's approval. Where enabled, the launcher also receives a child-session event if a child's turn fails or its worker restarts; a child that finishes cleanly may send nothing else, so the launcher checks it.

Use a PR as the channel instead when `send_message` is refused for the child or the owner asked for it. The brief then tells the child to:

1. Push its branch and open a draft PR early, with the session's link and the skills it loaded in the body.
2. At each stop that waits on the owner, post what it needs as a PR comment (or in the description, edited with `gh api`, when the owner's rules forbid AI credit on comments in their name), push its work, and wait in its own session.
3. Post the final report there, with each retro finding drafted in full (evidence, owning skill, proposed text) instead of filed.

The launcher watches the child:

- **Events:** `subscribe_pr_activity` on the child's PR (found with `gh pr list --head <branch>` or the GitHub REST API) delivers comments, reviews and CI results as turns.
- **State:** `get_session` gives `status_bucket` (working, blocked, review_ready, completed, failed) and the models served; `list_events` with kinds `assistant`, `user` and `result` reads what it said and how its last turn ended. Page with `before_id` set to `first_id`.
- **Silence:** a child that sends nothing gets one `send_later` check-in on this session at a slow interval (20 minutes unless the owner says otherwise), not a fast poll.

The launcher relays each stop and the final report to the owner, answers with `send_message`, and runs the retro filing steps (evidence, search, approval) for drafted findings itself.

## Worktree removal

The launcher removes a finished child's local worktree; the child cannot do it safely, because its own session still runs in that directory. Remove it only when every check holds:

1. The child's final report has arrived. Anything it named as still open (a watched PR, a question, background work) has cleared.
2. The child's session is archived, or the owner is done with it.
3. Nothing would be lost: `git -C <worktree> status --porcelain --ignored` lists only rebuildable output (dependencies, build and cache folders). Show the owner anything else it lists, such as env files, data or saved evidence, and keep the worktree until they decide.
4. The work is on GitHub. After `git -C <worktree> fetch --prune`, either `git -C <worktree> branch -r --contains HEAD` lists a branch (pushed, or merged into the base), or the branch's merged PR has HEAD as its head commit (`gh pr list --head <branch> --state merged --json headRefOid`), which covers a squash merge whose branch was deleted.

Then, from the owning repository's main checkout, run `git worktree remove <worktree>` without `--force`. When git refuses, stop and report its reason.

## Scratch folders

A child can work in a folder that is not a git checkout: a host scratch workspace, often the path a thread records with no branch, or one where `git -C <folder> rev-parse --show-prefix` fails or prints a non-empty prefix (the folder sits inside another checkout). The checks above miss it, and it can hold the only copy of saved data, scripts or notes. When its thread is settled and has sent any final report it owed, and nothing else uses the folder (no unsettled thread records it or a path inside it, and `lsof +D <folder>` lists no process other than that thread's own idle session):

1. List it to the owner with what it holds: entry count, total size, and the larger or newer files by name (`find <folder> | wc -l`, `du -sh <folder>`).
2. On the owner's approval only, archive it where the owner keeps archives (ask when none is named): `tar -czf <archive>.tgz -C <parent> <name>`. An empty folder (one entry, the folder itself) needs no archive: go to step 4.
3. Check the archive: step 2's `tar -czf` exited 0, `find <folder> > /dev/null` exits 0, and `tar -tzf <archive>.tgz | wc -l` equals `find <folder> | wc -l` (both count the folder itself). Otherwise, stop and report the exit codes and both counts.
4. Delete the folder once the counts match (or it is empty), and tell the owner where any archive is.

## Backup sweep

A launcher can end before its children finish. A weekly scheduled task (`create_trigger` with `create_new_session_on_fire: true`; check `list_triggers` first) covers those: it lists sessions with `list_sessions` (`mine: true`, or `tags` for s-launch's tags) whose status is completed or idle and not archived, reads each one's last result and PR, and asks the owner which to archive, archiving only the ones the owner approves. Local worktrees and scratch folders follow the steps above. It changes nothing else.
