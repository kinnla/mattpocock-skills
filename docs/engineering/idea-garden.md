## What it does

`idea-garden` keeps promising thoughts in a repository without turning them
into approved implementation work. It finds the existing garden, creates or
updates the relevant idea, connects related material, and keeps the index
scannable.

The garden records **maturity without commitment**. An idea can become richer,
weaker, parked, or obsolete without acquiring a priority, delivery status, or
set of acceptance criteria.

## When to reach for it

Type `/idea-garden`, or the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) reaches for it automatically when you want a
possibility remembered or revisited without deciding to build it.

| Situation | Use the skill to |
| --- | --- |
| A thought should survive the conversation | Capture a seed |
| An earlier idea gains evidence or a new angle | Enrich and reconnect it |
| Two ideas appear to overlap | Consolidate them or state their relationship |
| The project moved away from an idea | Park or supersede it with the reason |
| You have chosen to develop the idea now | Leave the garden and use [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |

## Prerequisites

The skill needs a repository it can write into. It follows an existing idea
convention when one is documented; otherwise it creates `planning-ideas/` with
descriptive Markdown files and an index.

## A garden, not a queue

The leading idea is the **garden**: each file can mature independently, connect
to neighbors, or be pruned. The index gives a returning human the shape of the
possibilities without implying order.

An Issue tracker answers what has been chosen for delivery. The garden answers
what is still worth thinking about. Moving an idea into the implementation flow
requires a user decision, even when the idea already looks detailed.

## Common questions

**Why not write every idea as an Issue?**

An Issue carries execution semantics: scope, readiness, priority, blockers, or
ownership. Adding those fields early makes an unresolved thought look decided
and creates maintenance work when the product direction changes.

**What happens when an idea becomes obsolete?**

Mark it parked or superseded and record why. If another idea replaced it, link
the successor. The useful reasoning survives without presenting the old idea as
live work.

**When is an idea ready to leave the garden?**

When the user chooses to develop it. `ripe` means the thought is coherent enough
for that choice; it is not automatic promotion. Use
[grill-with-docs](https://aihero.dev/skills-grill-with-docs) to settle remaining
decisions, then [to-spec](https://aihero.dev/skills-to-spec) for a multi-session
build.

## It's working if

- You can tell what an idea is and how mature it is from the index and filename.
- Related ideas point to each other instead of silently duplicating content.
- A stale direction becomes visibly parked or superseded.
- The implementation tracker contains chosen work rather than every thought the
  project has ever entertained.

## Where it fits

`idea-garden` is a **holding area before the main engineering flow**. It hands a
chosen idea to [grill-with-docs](https://aihero.dev/skills-grill-with-docs),
while [to-tickets](https://aihero.dev/skills-to-tickets) owns the later split
into executable slices. [ask-matt](https://aihero.dev/skills-ask-matt) routes
between remembering an idea and developing it.
