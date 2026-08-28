## What it does

`hibernate` prepares a repository to be resumed after recent memory and the
current conversation are gone. It reconciles the active implementation record,
roadmap, durable documentation, working tree, and test evidence, then leaves a
small restart capsule pointing at those sources.

It records the **live edge**, not a full project diary. Git and the durable
documents keep history; the cold-start page says where the project stopped and
what should happen next.

## When to reach for it

Type `/hibernate`, or the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) reaches for it automatically when you are
putting a repository aside for a substantial pause or closing a development
period.

| Situation | Better choice |
| --- | --- |
| The same work continues soon in another session or directory | [handoff](https://aihero.dev/skills-handoff) |
| The project may sit untouched long enough for context to go cold | `hibernate` |
| Only the current [context window](https://www.aihero.dev/ai-coding-dictionary/context-window) is full | `/compact` |
| The current task is complete and the repository already explains the next step | No extra artifact is needed |

## Prerequisites

The skill needs a repository whose instructions and planning records it can
inspect and update. It follows the repository's commit and testing policy; it
does not assume permission to include unrelated working-tree changes.

## The live edge

A useful cold start answers five questions: what just completed, what is active,
what exact action comes next, what blocks it, and what remains dirty or
unverified. The skill traces each answer to its owning source instead of copying
every detail into one large summary.

That keeps the roadmap deliberately forgetful. Recent items fall away as they
stop helping orientation, while Git, changelogs, history, resolved Issues, and
domain docs retain the detail they own.

## Common questions

**Is this just a durable handoff?**

No. A handoff transports one conversation to a near-term continuation.
Hibernate repairs the repository itself so any later session can reconstruct
the state without trusting a summary file.

**Does it finish the implementation before pausing?**

Only work already in scope and safe to complete should be finished. Otherwise
the skill records the exact unfinished state, blocker, and next action. An
accurate pause is better than a falsely clean one.

**Does it make the working tree clean?**

Only when the repository policy and authorization permit coherent commits. It
preserves unrelated changes and names anything that remains uncommitted.

**Should the roadmap retain the whole development timeline?**

No. Its job is orientation after a pause. Keep a short rolling recent section
and let Git and maintained history sources carry the timeline.

## It's working if

- A fresh agent can start from the roadmap and identify one exact next action.
- Active Issues, blocker links, and the effort frontier agree.
- Test evidence is dated or rerun, never assumed from an old conversation.
- Dirty or unverified work is named explicitly.
- The restart capsule links to maintained sources instead of duplicating them.

## Where it fits

`hibernate` is a **project-boundary standalone** for long pauses. Its closest
neighbor is [handoff](https://aihero.dev/skills-handoff), which moves live
context rather than preparing the repository for dormancy.
[ask-matt](https://aihero.dev/skills-ask-matt) distinguishes it from the five
ordinary context-window choices at a phase boundary.
