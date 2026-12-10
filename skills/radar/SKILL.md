---
name: radar
description: After main moves, check that everything this app deploys matches main.
disable-model-invocation: true
---

# Radar

A service is anything that runs somewhere: a site, an API, a bot or a worker on a VPS, a published mobile app. No public address does not remove a service.

Commands for this repo live in `.afkit/radar.md`. Do not copy this skill into the repo.

The file exists: run the rules on the commands in it. Skip the first run. Do not re-analyze the stack.

The file is missing: do this first run, then the rules. Discover what runs and where. Look in this order. Files in the repo. The GitHub page of this repo, its site link and its deploy checks. Host folders on disk that git does not commit. A name in `.gitignore` is not proof. The folder is. The first proof of a host wins. Nothing runs anywhere: reply `⚠️ no service` and stop. Do not write the file. A service is there and the host is not: reply `⚠️` and ask where it runs. Then stop. Do not invent a host.

First run. Write one block per service that has proof. One ready command per check. Take it from the repo when the repo has one. When the host is known and the repo has none, look up that host's command in its docs. When the host has no command docs, the commands read the running commit, the process state, and the logs on that machine. Do not install a tool. Each command must exit on its own. A service with no public address gets no address command.

Each block: the paths that belong to it, the command that prints the live commit, the command that prints the deploy state, the command that prints the logs since that deploy, and, when it has a public address, the command that requests it and prints the status. That command exits non-zero when the address cannot be reached or the status is 5xx. Use the health address the repo already exposes when it has one. If this repo has CI on `main`, add the command that prints whether that run for this commit is green. If it has none, add no CI command.

Then one automation named `Radar - <app name>`. Trigger: a pull request is merged into `main`, so `main` updates. The prompt is exactly `Follow the radar skill.` A newer merge cancels the running one. Create it yourself when you can. When you cannot, reply `⚠️ Add this automation if it is missing. Details:` then three bullets: the name, the trigger, and the prompt.

Rules:

- You own the current `origin/main`. Fetch at the start and before the verdict. If main moved, reply `🛑` and stop. That emoji is the whole reply.
- A check cannot run because a token or key is missing: reply `⚠️` and name that key. The user must add it or the check cannot run. Then stop. Do not wait.
- A command no longer works because the deploy tools changed: rewrite that command, then continue. A command that reports a failed deploy, bad logs, or a bad status is not this case.
- For each service, diff the live commit with main, only on that service's paths.
- No diff: that service already matches main. Skip it.
- A diff: wait until that deploy is live, or it has failed. If main moves while you wait, reply `🛑` and stop.
- The wait ends and that commit never deployed: the deploy filter is wrong. Fix it.
- For each service that just deployed: run its log command and its public address command when the file gives one.
- The CI run on main for this commit is green. Skip this rule when the file has no CI command.
- All of that is green: reply `✅` and stop. That emoji is the whole reply. Do not invent `✅`.
- Something failed and the cause is clear: fix it. The cause is unknown: find it from the running service, then fix it.
