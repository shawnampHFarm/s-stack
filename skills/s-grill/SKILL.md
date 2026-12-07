---
name: s-grill
description: Grill the owner about a plan, decision or idea in rounds of AskUserQuestion blocks instead of numbered questions in prose. Use whenever a skill says to grill or interview the owner (mattpocock grilling, wayfinder's charting and grilling tickets, s-scope), or when asked to "grill me" or stress-test a plan.
---

# Grill with question blocks

The owner answers grilling rounds by clicking, not by typing. This skill changes only how a round is asked; the skill that called for grilling (mattpocock `grilling`, `wayfinder`, `s-scope`) still owns what to ask, the design tree and when the session is done.

## A round

1. Work out the round's **frontier** as the calling skill says: every question whose prerequisites are settled. A question that depends on another one still open in this round waits for a later round.
2. Before the questions, say in one or two lines what the round settles and any fact the owner needs to judge it. Look up facts yourself (or with a subagent); never ask the owner for one.
3. Ask with `AskUserQuestion`, at most 4 questions per call. A frontier of more than 4 goes in several calls, the most blocking questions first.
   - Each question stands on its own: it names the thing it is about, says why it matters in a clause, and ends with a question mark. The owner may see only the question dialog.
   - `header`: a chip of at most 12 characters naming the topic.
   - 2 to 4 options, each a distinct choice with a `description` saying what happens next and what it costs. Put the recommended option first and end its label with "(Recommended)". Never add an "Other" option; the tool adds one.
   - `multiSelect: true` only when the choices are not exclusive.
   - Use `preview` for a short draft, snippet or layout the owner should see to choose.
4. Read every answer, free text included. An answer that changes the plan or is unclear gets a follow-up question in the next round before anything acts on it.

## Between rounds

Record each settled decision where the calling skill says (a ticket's resolution, the map, a glossary line). Recompute the frontier from the answers and ask the next round. When the frontier is empty, summarise the decisions in a short list and ask one final question confirming shared understanding before anything acts on them.

## When the question tool is missing

If `AskUserQuestion` is not available, fall back to the calling skill's prose format and say so once.
