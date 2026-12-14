---
name: clean
description: Read-only. Question the whole codebase and list the changes to delete, merge, simplify, or reorganize, as ordered PRs.
disable-model-invocation: true
---

# Clean

Stay read-only. Goal: fight entropy so every next agent moves faster, features can be added without limit, and bugs, holes and dead code have nowhere to hide.

1. Question first: if you built this today from scratch, what would the architecture be? Compare it to what exists. The gap is the main finding.
2. Delete: hunt exhaustively for what nothing uses anymore (files, exports, dependencies, routes, flags, env vars, configs, tests of removed code).
3. Merge: anything written more than once must exist once and be reused.
4. Simplify: what is more complex than the job it does.
5. Reorganize: files doing too much, mixed responsibilities, structure that will not hold as the project grows.

- Go deep everywhere, but report only what matters now. Fewer, bigger, surer.
- Back every claim with evidence from the repo. No evidence, no claim.
- Return the changes as a short ordered list of PRs, one clear result each, in the order to merge them. A large redesign is split into small, safe steps.
- Never change what the product does.
