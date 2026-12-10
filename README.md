# afkit

afkit is a Cursor plugin for the product chain: from a clear coding request to verified production that keeps itself healthy. It is the product layer of a larger system (foundations, then this chain, then a company of agents that feed requests in).

## Why

AI coding agents are fast, but you can't trust them: they say "done" without checking, and you end up reviewing everything.

The chain closes that. The agent thinks before it codes, tests the change on the running app, and shows the proof. Guard keeps a fast CI net, so you merge when the run is green and the change is what you wanted. Only what changed deploys. Then radar checks what is running and fixes what breaks.

```mermaid
flowchart TB
    subgraph BUILD ["1 · Build and prove"]
        direction LR
        IN["Bug, request or idea"] -->|"/think"| AG["Coding agent<br/>1 feature = 1 branch = 1 PR"]
        AG -->|"/hard"| PR["Tests itself on the running app<br/>proof: screenshots or video"]
    end
    subgraph SHIP ["2 · Ship and watch"]
        direction LR
        G["/guard<br/>fast CI net"] --> M["Merge when CI is green"]
        M --> D["Deploy<br/>only what changed"]
        D --> R["radar<br/>deploys · CI · logs · live service"]
        R -->|"all green"| OK["✅ Done"]
        R -->|"failure"| F["/debug<br/>fix and redeploy"]
        F --> D
    end
    BUILD --> SHIP
    style BUILD fill:none,stroke:none
    style SHIP fill:none,stroke:none
```

Every skill follows the same rules: **keep it simple, question everything, delete what's useless, prove it works.**

## Install

**Cursor.** Open Customize, paste `https://github.com/romeohc/afkit` in the plugin search, then install.

## Quickstart

On your app, run `/setup`. It follows `/guard` for CI, then reads the repo and writes:

1. **`radar`**, a skill made for this app (`.cursor/skills/radar/SKILL.md`). For each service, it holds the commands that read the live commit, the deploy state, the logs, and the public address when there is one. After a merge, radar runs those commands and does not rediscover the stack.
2. **Path-based deploys**, so a service ships only when `main` changes and its own files changed.
3. **A Cursor automation**, `Radar - <app name>`, that runs `radar` after every merge to `main`.

A service is anything that runs somewhere: a site, an API, a bot or a worker on a VPS, a published mobile app. Nothing runs anywhere: there is no radar and no deploy.

Run `/guard` on its own to write or tighten CI. The run stays under 10 minutes. If CI is already that net, `/guard` says so and does not touch it.

If `/setup` cannot finish, it names the one thing you have to do. Run it again whenever the app changes.

Then pick a skill for each task.

## Skills

| Skill | What it does |
| --- | --- |
| `/think` | Read-only. Answers a product, growth or code question as a founder and an engineer. Also checks whether a bug is real. |
| `/hard` | Implements the change, tests it on the running app, and proves it with screenshots and a short video. |
| `/fast` | Implements the change with no verification, then opens the ports so you can test it yourself. |
| `/debug` | Reproduces the bug, proves the cause with runtime evidence, and ships the smallest fix. |
| `/clean` | Read-only. Finds the biggest things to delete, simplify, or better organize without changing the result. |
| `/guard` | Writes or tightens CI into the fastest net that still catches real breaks. Critical paths, committed secrets, and known-vulnerable dependencies stay. The run stays under 10 minutes. A good CI is left untouched. |
| `/setup` | Installs `radar`, path-based deploys, and the post-merge automation. Follows `/guard` for CI. |
| `radar` | Written by `/setup` for each app. After a merge, runs its commands for deploys, CI, logs, and the public address when there is one. Replies `✅` when all is green, fixes a clear failure, and uses `/debug` when the cause is unknown. A command that no longer works, or a service it does not cover, replies `⚠️` and says to run `/setup` again. |

## Credits

Inspired by [pstack](https://github.com/poteto/plugins/tree/main/pstack) by Lauren Tan. afkit keeps a few skills and adapts them to cloud agents.

## License

MIT. See [LICENSE](LICENSE).

---

Built by [Roméo HC](https://github.com/romeohc). Used every day to build and run [Novex](https://novex.trading).
