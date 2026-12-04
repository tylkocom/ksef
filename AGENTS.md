# Project Instructions

- Do not add `from __future__ import annotations` or other `__future__` imports. This project does not use future imports.

## Commits

Every commit written with AI assistance has to carry a `Co-Authored-By` trailer naming the agent that wrote it.

Add an `AI-Authored: full` trailer to a commit when you wrote every line in it. Omit it if a human changed anything in that commit. Put it above `Co-Authored-By`, which stays last on any commit you contributed to.

When opening a PR, tick only true checklist boxes. Judge them from the whole branch, not only the commits you wrote; a commit without trailers was probably written without an agent.

- "The ticket described all the work in this PR": tick it when every change in the diff is work the ticket asks for. A second feature, a fix made on the way, or a change someone asked for outside the ticket unticks it. Questions you asked and decisions you were given while doing the ticket's work don't.
- "Approach" and "implementation" cover the ticket's work only. An approach counts as produced by an agent when an earlier agent wrote it, or when you offered options and a person chose between them — but not when a person gave you the approach.
- "Every commit here was written entirely by an agent": every commit on the branch carries `AI-Authored: full`.
