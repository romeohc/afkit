---
name: setup
description: Install radar and path-based deploys. CI is the guard skill. Write what is missing. Rewrite what no longer matches the app.
disable-model-invocation: true
---

# Setup

Read the repo.

No app yet (no manifest and no start script): reply `⚠️ no app` and stop. Do not invent one. A bot or worker entrypoint counts as a start script.

CI is the guard skill. Follow it before the pieces below. Do not write CI rules here. Guard does not reply; you do, at the end.

A service is anything that runs somewhere: a site, an API, a bot or a worker on a VPS, a published mobile app. No public address does not remove a service.

Which services exist: look in this order. Files in the repo. The GitHub page of this repo, its site link and its deploy checks. Host folders on disk that git does not commit. A name in `.gitignore` is not proof. The folder is. The first proof of a host wins. No host: look at the code. No service there: reply `⚠️ no service`. Include `CI` if guard changed it. Then stop. Do not write radar and do not write a deploy. A service is there and the host is not: reply `⚠️` and ask where it runs. Include `CI` if guard changed it. Then stop. Do not invent a host.

Radar and deploy are the pieces below. For each one, look in the repo. Missing, write it. Already there, check that it is perfectly up to date and matches that section exactly. If it does not, rewrite it.

Do not copy `hard`, `fast`, `debug`, `think`, `clean`, or `guard` into the repo.

Reply `✅` when nothing changed, or `⚙️` plus the piece names you changed (`CI` when guard changed it). Use `⚠️` for a problem or something the user must do.

## Radar

Learn every service this app deploys. Use the proof above. A service with no proof is out. Write one ready command per check. Take it from the repo when the repo has one. When the host is known and the repo has none, look up that host's command in its docs. When the host has no command docs, the commands read the running commit, the process state, and the logs on that machine. Do not run those commands. Do not install a tool. Each command must exit on its own. A service with no public address gets no address command.

Write `.cursor/skills/radar/SKILL.md` with `disable-model-invocation: true`. Description: After main moves, check that everything this app deploys matches main.

Under `Commands`, one block per service: the paths that belong to it, the command that prints the live commit, the command that prints the deploy state, the command that prints the logs since that deploy, and, when it has a public address, the command that requests it and prints the status. That command exits non-zero when the address cannot be reached or the status is 5xx. Use the health address the repo already exposes when it has one. These commands are specific to this repo. The rules below are copied word for word.

Rules:

- Run only the commands in this skill. Do not re-analyze the stack. You own the current `origin/main`. Fetch at the start and before the verdict. If main moved, reply `🛑` and stop. That emoji is the whole reply.
- A check cannot run because a token or key is missing: reply `⚠️` and name that key. The user must add it or the check cannot run. Then stop. Do not wait.
- A command in this skill no longer works, or a service that runs is not covered here: reply `⚠️` and say to run setup again. Then stop. A command that reports a failed deploy, bad logs, or a bad status is not this case.
- For each service, diff the live commit with main, only on that service's paths.
- No diff: that service already matches main. Skip it.
- A diff: wait until that deploy is live, or it has failed. If main moves while you wait, reply `🛑` and stop.
- The wait ends and that commit never deployed: the deploy filter is wrong. Fix it.
- For each service that just deployed: run its log command and its public address command when the skill gives one.
- All of that is green: reply `✅` and stop. That emoji is the whole reply. Do not invent `✅`.
- Something failed and the cause is clear: fix it. The cause is unknown: use the debug skill, then fix it.

If this repo has CI on `main`, add the command that prints whether that run for this commit is green, and add this rule: `The CI run on main for this commit is green.` If it has none, add neither.

Then one automation named `Radar - <app name>`. Trigger: a pull request is merged into `main`, so `main` updates. The prompt is exactly `Follow the radar skill at .cursor/skills/radar/SKILL.md.` A newer merge cancels the running one. Create it yourself when you can. When you cannot, reply `⚠️ Add this automation if it is missing. Details:` then three bullets: the name, the trigger, and the prompt.

## Deploy

Same services as Radar. Same paths. Do not write a skill. Change the repo so a service ships when `main` updates and its paths changed. A commit that touches none ships nothing.

The host already builds on a push: put the skip in its config file. Missing, create it. Already there, fill what is missing. Exit 0 skips. Any other exit builds. No parent commit builds. Look up that host's switch in its docs. Do not add a workflow that deploys it again.

The service ships only when a command runs: one workflow per service, on push to `main`, limited to its paths. The command is the one the repo already runs. Missing, create it. Already there, fill what is missing.

Paths are the service root, the workspace packages it uses, the lockfile, and the file you write. A shared path ships both. Docs and skills ship nothing. When unsure, ship.

A build command that also deploys another service: split them. Each keeps its own filter. Leave preview deploys as they are.

Use the same proof as Radar. The first proof names the host. Write that host's filter. Missing, create it. Do not create a cloud project.

You cannot prove the host is connected, a secret is missing or you could not check it, or a dashboard also deploys this repo: write the file anyway. Reply `⚠️` and bullets: the one thing the user must do, the secret name, and where it goes. The skip lives only in a dashboard: name that switch in those bullets. Do not ask how.
