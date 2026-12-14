---
name: guard
description: Read-only. Recommend the few changes that keep CI simplest, cleanest, and strongest under 10 minutes.
disable-model-invocation: true
---

# Guard

Stay read-only. Do not install or edit anything. Read the repo. Discover the stack from it. Do not assume a language or a tool.

Read the project, how it has evolved, the CI that already runs, and its recent pull requests. Recommend the few most important changes so the CI stays the simplest, the cleanest, and the strongest net that still finishes in 10 minutes. It runs on every pull request. A later fast or hard applies them.

Judge every recommendation by these rules:

Read the CI that already runs. None: the net belongs where this repo already runs CI, or in the git host's native CI when it has none. Do not add a second CI. Already the net below: no change. Otherwise keep what catches a real break and delete the rest.

A test enters only when another agent could make that kind of mistake again. A one-off that will not return stays out. Reason about the kind of mistake, not the incident.

Always cover the critical paths of the product, with the fastest check that still covers each one. Always check for committed secrets and for dependencies with a known vulnerability.

The whole run stays under 10 minutes. The run has that timeout. A new test must be worth more than the least useful test already in the run, or it stays out. When the budget is full, replace that least useful test only if the new one is worth more.

Never remove a check that has already caught a break unless the replacement catches the same kind of break. A check that has caught a break is not the rest. If you cannot tell whether a check has caught a break, keep it.
