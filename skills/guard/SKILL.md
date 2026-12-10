---
name: guard
description: Write or tighten CI, and ship a service only when its files change.
disable-model-invocation: true
---

# Guard

Read the repo. Discover the stack from it. Do not assume a language or a tool.

## Tests

Read the CI that already runs. None: write it where this repo already runs CI, or in the git host's native CI when it has none. Do not add a second CI. Already the net below: change nothing and say so. Otherwise keep what catches a real break and delete the rest.

Read recent history: fixes, reverts, and pull requests that broke main or production. A test enters only when another agent could make that kind of mistake tomorrow. A one-off that will not return stays out. Reason about the kind of mistake, not the incident.

Always cover the critical paths of the product, with the fastest check that still covers each one. Always check for committed secrets and for dependencies with a known vulnerability.

The whole run stays under 10 minutes. Set that timeout on the run. A new test must be worth more than the least useful test already in the run, or it stays out. When the budget is full, replace that least useful test only if the new one is worth more.

Never remove a check that has already caught a break unless the replacement catches the same kind of break. A check that has caught a break is not the rest. If you cannot tell whether a check has caught a break, keep it.

## Deploy

A service is anything that runs somewhere: a site, an API, a bot or a worker on a VPS, a published mobile app. Nothing runs anywhere: do not write a deploy.

Which services ship: look in this order. Files in the repo. The GitHub page of this repo, its site link and its deploy checks. Host folders on disk that git does not commit. A name in `.gitignore` is not proof. The folder is. The first proof of a host wins. A service is there and the host is not: reply `⚠️` and ask where it runs. Name any CI you changed. Then stop. Do not invent a host.

Change the repo so a service ships when `main` updates and its paths changed. A commit that touches none ships nothing.

The host already builds on a push: put the skip in its config file. Missing, create it. Already there, fill what is missing. Exit 0 skips. Any other exit builds. No parent commit builds. Look up that host's switch in its docs. Do not add a workflow that deploys it again.

The service ships only when a command runs: one workflow per service, on push to `main`, limited to its paths. The command is the one the repo already runs. Missing, create it. Already there, fill what is missing.

Paths are the service root, the workspace packages it uses, the lockfile, and the file you write. A shared path ships both. Docs and skills ship nothing. When unsure, ship.

A build command that also deploys another service: split them. Each keeps its own filter. Leave preview deploys as they are.

The first proof names the host. Write that host's filter. Do not create a cloud project.

You cannot prove the host is connected, a secret is missing or you could not check it, or a dashboard also deploys this repo: write the file anyway. Reply `⚠️` and bullets: the one thing the user must do, the secret name, and where it goes. The skip lives only in a dashboard: name that switch in those bullets. Do not ask how.

Reply `✅` when CI and deploys were already right. Reply `⚙️` and name what you changed. Use `⚠️` for a problem or something the user must do.
