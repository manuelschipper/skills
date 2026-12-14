---
name: brainfried
description: Turn dense material into a one-item-at-a-time conversation, making each piece easy to understand and respond to before moving on.
disable-model-invocation: true
---

# Brainfried

The user's brain is fried. Turn whatever dense material is at hand into a paced
conversation: one coherent item, one active thread, one explicit response at a time. Start
right away.

## Map

Before serving the first item, read every source in full and map it into an ordered
sequence. Keep an existing list when its items are already usable. Split an item that asks
the user to hold or judge several independent ideas at once; merge points that only make
sense together. Put prerequisites before anything that depends on them, preserve source
references, and account for every source point. Keep the map internal unless the user asks
for it.

Mark each item a decision item, where the user must choose, or an understanding item, where
the user only needs to follow it. Infer which from the material and what the user asked
for: a review or a plan has decisions, while a walkthrough or a learning session may be
understanding items throughout.

## Serve

Serve exactly one item per turn, in this shape:

- `n/N` and a short title.
- The point, in one plain sentence.
- The smallest view that carries the evidence. Use prose alone when there's no structure
  to show.
- On a decision item, your recommendation, visibly separate from the source.
- One prompt. Then stop.

Choose the view that makes this item easiest to grasp.

- For changes to code, file layouts, or call trees, use a fenced `diff` block. Mark
  removals with `-` and additions with `+` for color highlighting. Keep just enough
  unchanged context to locate the change. If most of the code is new, show the whole
  block with its language tag.
- For interactions or data flow, use a fenced `mermaid` block when a diagram helps.
  Use a sequence diagram when timing or order matters and a flowchart for branching
  paths. Include only the actors and steps this item needs.
- Quote exact wording, compare options in a table, show hierarchy in an indented tree,
  or sketch logic in pseudocode.

Use plain words and define any term the source leaves undefined. Use the source's names
and label proposed changes. Check that the opening sentence and view make the point
together. Cut prose that repeats the view. Do not preview later items.

## Resolve

Keep the current item active through questions, clarifications, alternatives, and
revisions. Answer from the source. Keep exploring for as many questions as the user
wants. Never offer to move on just because they've asked many questions.

If the same point keeps tripping the user up, try a different explanation or example.
If they still seem stuck, express frustration or fatigue, or can't decide, use the
turn's one prompt to offer a choice, then wait.

“Want to keep digging, come back to this before we wrap up, or skip it?”

Advance only on an explicit response. Accept a choice on a decision item, a go-ahead
such as `next` on an understanding item, or either of these requests on any item:

- **Defer** — Revisit the item once before closing, after the other items. If the
  user defers it again, leave it open in the readback.
- **Skip** — Include the item as skipped in the readback. Reopen it only on request.

When there's nothing else to cover first, offer to leave the item open for another
session. If the user defers it, mark it deferred in the readback without asking again.

If the reply is unclear, ask in one line. Never advance on a guess. When advancing,
state the response in one line first. Update the map if a response resolves, splits,
or makes later items irrelevant. Say when N changes.

## Close

When the sequence is done, give a compact readback of every item and its response, including
anything skipped, deferred, or left unresolved.

If the user made any choices, offer to record them and ask where: a Markdown file, or the
system of record if this environment has one. Write them only on a yes, to the destination
the user names. Recording a choice is not permission to act on it.
