---
name: s-nudge
description: Nudge a founder or other approver in Slack when a pull request is waiting on their approval to merge. Sends them a short direct message straight away, offers a channel post you approve first, and offers one reminder. Use when asked to "nudge", "chase" or "ping" someone for a PR approval, or when s-deliver finds approval is the only thing left before merge.
---

# Nudge for approval

A pull request that needs a person's approval waits until that person notices. This skill tells them, in Slack, exactly what to approve and why it is safe to. It sends under the owner's name, so the message is short, factual and carries only what the PR shows.

The Slack tools (`slack_search_users`, `slack_send_message`, `slack_search_channels`) and the session tools (`send_later`) may be deferred: load them with ToolSearch (`select:<name>`) before the first call.

## 1. Pin the PR

Read it fresh over REST (`gh api repos/<owner>/<repo>/pulls/<n>`, its `reviews`, `requested_reviewers`, and the check runs on its head commit); cloud sessions refuse GraphQL. Note:

- state, draft, and whether it merges cleanly;
- what approval the base branch requires (the repository's rulesets, `gh api repos/<owner>/<repo>/rules/branches/<base>`, and CODEOWNERS) and which approvals the head commit already has;
- checks: passing, failing or pending;
- any sign-off the PR or its ticket names (a "Decided by" or "needs X's sign-off" line).

If the PR is merged or closed, or already has every approval it needs, stop and say so. If something else also blocks the merge (a failing check, a conflict, a draft flag the approver cannot clear), tell the owner first and ask whether to nudge anyway, fix it first (s-deliver), or wait; a nudge for a PR that cannot merge wastes the approver's attention.

## 2. Ask who

Always ask the owner who to nudge, with `AskUserQuestion` (s-grill's format). Offer the people the project's instruction files name as approvers or founders, plus anyone the PR or its ticket names for sign-off, recommended first when the PR names one; the tool adds "Other". Never pick on the owner's behalf, and never nudge the PR's own author for their own approval.

Resolve the chosen person to one Slack user with `slack_search_users` (name, then email if the name matches several). If it does not resolve to exactly one active person inside the company, ask the owner rather than guess. Never message anyone outside the company with this skill.

## 3. Send the DM

Write it in the owner's voice, short enough to read in a notification:

- the PR's title as a link, and one plain line on what it changes;
- what you need from them: "approve", or the specific decision to sign off, quoting the line that names them;
- why it is safe or what to look at: one-way or two-way door, checks status, anything still open;
- nothing the PR does not show, no secrets, and no AI credit where the project forbids it.

Send it straight away with `slack_send_message`, the user id as `channel_id`, `unfurl_app_links: true`. Keep the returned link.

## 4. Offer the channel post

Ask the owner (`AskUserQuestion`) whether to also post in a channel, and which one, offering the channel used last in this conversation first and "No channel post". For a channel:

1. Read its topic and description with `slack_search_channels`; if they say this kind of post belongs elsewhere, tell the owner instead.
2. Check the project's instruction file for its rule on channel posts. Where it requires a founder's OK and the owner is not a founder, say so in the question and ask whether a founder has agreed. Where it forbids the post, skip it and say why.
3. Draft the post: a one-line version of the DM that tags the approver (`<@user_id>`) and links the PR. Show the exact text, then ask for approval in a separate later call.
4. Send only what the owner approved, and keep the link.

## 5. Offer one reminder

Ask whether to set a check-in, default 24 hours, with `send_later` on this session (other choices: a time they name, or none). Its message names the PR, the approver and the DM link. When it fires:

- Re-read the PR as in step 1. If it has the approval, or it merged or closed, report that and stop.
- If approval is still missing, draft one follow-up reply in the DM's thread (`thread_ts` of the first DM), show it, and send it only after the owner approves. Do not schedule a further reminder unless the owner asks.

## 6. Report

Give the owner: the PR link, who was nudged, the DM link, the channel post link or why there is none, and the reminder's time or "none". Never approve, merge or change the PR yourself, and never send a second unapproved message.
