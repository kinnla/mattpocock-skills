---
name: idea-garden
description: "Maintain a repository's garden of not-yet-selected product ideas. Use when the user wants to remember a possibility without choosing it for implementation, revisit or reshape an earlier idea, connect overlapping ideas, or mark one parked or superseded."
---

# Idea Garden

Keep possibilities available without pretending they are approved work. An
idea garden holds evolving thought. The Issue tracker holds work the project has
decided to execute.

## Find the garden

Read the repository instructions and planning docs for an existing idea-garden
location, index, and maturity vocabulary. If none exists, use
`planning-ideas/`, with one descriptively named Markdown file per idea and a
`README.md` index.

Search titles, filenames, and bodies before writing. The search is complete
when every plausible overlap has been checked and the intended destination is
clear: create, enrich, connect, consolidate, park, or supersede.

## Tend the idea

Preserve the idea at its current maturity. Capture what makes it interesting,
observations that bear on it, unresolved questions, alternatives, and links to
related ideas or evidence. Distinguish settled facts from possibilities.

Respect the repository's schema. With no existing convention, use only the
fields the idea needs:

- `seed`: newly captured and unresolved
- `developing`: accumulating thought or evidence
- `ripe`: ready for the user to choose whether to develop it
- `parked`: intentionally dormant
- `superseded`: replaced, with a link to the successor

Use a descriptive filename and title. Keep implementation priority, delivery
status, blocking edges, and acceptance criteria out of the garden. Those belong
to the implementation flow after the user chooses the work.

When two ideas overlap, keep one source of truth where their useful content can
be combined cleanly. Otherwise cross-link them and state the relationship. When
the current product direction weakens an idea, update its state and reasoning
instead of leaving stale certainty in place.

Update the garden index in the same change. A human returning cold should be
able to scan the index and understand the available directions without opening
every file.

## Hand the idea onward

Capturing or tending an idea ends in the garden. If the user now wants to
develop it, point them to `/grill-with-docs` to settle product decisions, then
to `/to-spec` and `/to-tickets` when the build spans sessions. Do not promote an
idea merely because it has become detailed.

Finish by naming the file created or changed, its maturity state, any
connections found, and whether the user made an implementation decision. The
work is complete when the idea and index agree, links resolve, and no duplicate
source of truth remains.
