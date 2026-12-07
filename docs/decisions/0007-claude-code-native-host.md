# 0007: Claude Code is the native host

Date: 2026-12-07. Status: accepted.

## Context

s-stack is a fork of [jstack](https://github.com/JeremyPVTG/jstack) at commit `b1b9719` (2026-12-05). jstack's thread skills (j-launch, j-survey, j-decide, and j-build's cloud handoff) drive T3 Code's thread tools (`t3_thread_send`, `t3_thread_read`, `t3_thread_list`, `t3_thread_organize`, `t3_pending_request`, `watch_pull_request`, `schedule_task`) and start cloud sessions by scripting `claude --cloud` from a per-account config directory. Inside Claude Code, the claude-code-remote MCP server already offers each of these as a tool.

## Decision

- Every j-* skill is renamed s-*. Behavior outside thread handling is unchanged.
- Launched threads are Claude Code sessions: `create_session` starts them, `send_message` carries briefs, answers and reports both ways, `get_session` and `list_events` read them, `archive_session` settles them, `subscribe_pr_activity` watches their PRs, and `send_later` or `create_trigger` replace T3's scheduled tasks. The `claude --cloud` CLI recipe stays only as a fallback where the tools are absent.
- A child reports with `send_message` to the session id its brief names. Reporting through the PR stays as the fallback.
- The launcher archives a child after reading its final report; a child never archives itself, because archiving releases its container.
- Retro findings are filed in `shawnampHFarm/s-stack`.

## What this rules out

- T3 tool names in skill text.
- Per-account `CLAUDE_CONFIG_DIR` launch scripting as the default route.
