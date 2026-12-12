---
name: hibernate
description: "Prepare a repository for a cold restart after a long pause. Use when the user is putting a project aside, wants to close a development period, or asks to make the current state and next step recoverable without the conversation."
---

# Hibernate

Leave the repository able to explain itself after the conversation and recent
memory are gone. Hibernate records the live edge of the project, not a frozen
copy of its whole history.

## Establish the current truth

Read the repository instructions and the planning, implementation, domain, and
release records they point to. Inspect the working tree, recent Git history,
and every local and remote branch that is not merged into the default branch.
Find the active effort, its specification, unresolved Issues, current frontier,
known blockers, unmerged branches, and the latest test evidence.

Separate repository evidence from conversational belief. If the two disagree,
verify what can be verified and record the uncertainty that remains. This step
is complete when the latest completed outcome, current state, nearest next
action, blockers, dirty changes, unmerged branches, and test state are all
known.

## Close the records

Update each fact only in its owning document:

- the active Issue records implementation status and blockers
- the effort README records destination and frontier
- the roadmap records a short recent, now, and next view
- the roadmap's open threads receive valuable possibilities that were
  deliberately deferred, each marked as undecided
- `GLOSSARY.md`, user docs, and ADRs receive only durable vocabulary, behavior,
  and decisions they own
- Git remains the exact change history

Use the repository's existing cold-start document. If none exists, create a
short `planning/ROADMAP.md` that points to the detailed sources. Do not create a
second hibernation log beside a roadmap that already serves this purpose.

Keep the recent-history section rolling and short. Older outcomes may fall off
the roadmap once Git, the changelog, history, or resolved implementation
records retain them.

## Leave a safe working tree

Preserve unrelated changes. Accurately distinguish finished, unfinished, and
unverified work. For each unmerged branch, record in the roadmap what it holds
and whether it should be merged, continued, or dropped; merge or delete one
only when the user says so. Run checks required by the repository when code changed after
the latest trustworthy result. Commit only the coherent work the repository
policy and user authorization allow; otherwise leave the remaining changes
named explicitly.

Verify links between the cold-start page, active effort, specification, and
frontier. The repository is ready to hibernate when a fresh agent can answer,
from files alone:

1. What was completed most recently?
2. What is in progress or deliberately paused?
3. What exact action should happen next?
4. What blocks or constrains it?
5. Which changes, branches, and checks remain unresolved?

Finish with a restart capsule containing those five answers and the relevant
paths or URLs. This capsule reports the durable state; it does not replace it.
