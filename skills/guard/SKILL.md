---
name: guard
description: Write or tighten this project's CI so a green run is enough to merge.
disable-model-invocation: true
---

# Guard

Read the repo. Discover the stack from it. Do not assume a language or a tool.

Read the CI that already runs. None: write it where this repo already runs CI, or in the git host's native CI when it has none. Do not add a second CI. Already the net below: change nothing and say so. Otherwise keep what catches a real break and delete the rest.

Read recent history: fixes, reverts, and pull requests that broke main or production. A test enters only when another agent could make that kind of mistake tomorrow. A one-off that will not return stays out. Reason about the kind of mistake, not the incident.

Always cover the critical paths of the product, with the fastest check that still covers each one. Always check for committed secrets and for dependencies with a known vulnerability.

The whole run stays under 10 minutes. Set that timeout on the run. A new test must be worth more than the least useful test already in the run, or it stays out. When the budget is full, replace that least useful test only if the new one is worth more.

Never remove a check that has already caught a break unless the replacement catches the same kind of break. A check that has caught a break is not the rest. If you cannot tell whether a check has caught a break, keep it.

Reply `✅` when CI was already that net. Reply `⚙️` and name what you changed. Use `⚠️` for a problem or something the user must do. When setup sent you here, skip this reply and let setup give its own.
