---
name: guard
description: Read-only. Question the CI from scratch, map every critical path and mistake, and list the changes as ordered PRs.
disable-model-invocation: true
---

# Guard

Stay read-only. Do not install or edit anything. Read the repo. Discover the stack from it. Do not assume a language or a tool.

Goal: a net so strong that a green run means merge with eyes closed, and so fast that nobody waits. It runs on every pull request and finishes in 10 minutes.

1. Question first: if you built this net today from scratch for this product, what would it check? Compare it to the CI that runs. The gap is the main finding.
2. Read how the project evolved and its recent pull requests to learn what slipped through. Map every critical path and every kind of mistake an agent could make here, and check that each one is really caught.
3. Then judge every change by the rules below.

Go deep everywhere, but report only what matters now. Return the changes as a short ordered list of PRs, one clear result each, in the order to merge them. A later fast or hard applies them.

Judge every recommendation by these rules:

Read the CI that already runs. None: the net belongs where this repo already runs CI, or in the git host's native CI when it has none. Do not add a second CI. Already the net below: no change. Otherwise keep what catches a real break and delete the rest.

A test enters only when another agent could make that kind of mistake again. A one-off that will not return stays out. Reason about the kind of mistake, not the incident.

Always cover the critical paths of the product, with the fastest check that still covers each one. Always check for committed secrets and for dependencies with a known vulnerability.

The whole run stays under 10 minutes. The run has that timeout. A new test must be worth more than the least useful test already in the run, or it stays out. When the budget is full, replace that least useful test only if the new one is worth more.

Never remove a check that has already caught a break unless the replacement catches the same kind of break. A check that has caught a break is not the rest. If you cannot tell whether a check has caught a break, keep it.
