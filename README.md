# afkit

afkit is a Cursor plugin for the product chain: from a clear coding request to verified production that keeps itself healthy. It is the product layer of a larger system (foundations, then this chain, then a company of agents that feed requests in).

## Why

AI coding agents are fast, but you can't trust them: they say "done" without checking, and you end up reviewing everything.

The chain closes that. The agent thinks before it codes, tests the change on the running app, and shows the proof. Guard keeps a fast CI net and ships only what changed, so you merge when the run is green and the change is what you wanted. Radar checks what is running after the merge and fixes what breaks. Each skill stands alone.

```mermaid
flowchart TB
    subgraph BUILD ["1 · Build and prove"]
        direction LR
        IN["Bug, request or idea"] -->|"/think"| AG["Coding agent<br/>1 feature = 1 branch = 1 PR"]
        AG -->|"/hard"| PR["Tests itself on the running app<br/>proof: screenshots or video"]
    end
    subgraph SHIP ["2 · Ship and watch"]
        direction LR
        G["/guard<br/>CI · path deploys"] --> M["Merge when CI is green"]
        M --> D["Only what changed ships"]
        D --> R["/radar<br/>deploys · CI · logs · live service"]
        R -->|"all green"| OK["✅ Done"]
        R -->|"failure"| F["fix what broke"]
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

On your app, run `/guard` and `/radar`. Each stands alone.

1. **`/guard`** writes the CI net, and the path filters so a service ships only when `main` changes its files. The run stays under 10 minutes. If CI is already that net, it says so and does not touch it.
2. **`/radar`** checks what is running after each merge. The first run discovers each service, writes the commands to `.afkit/radar.md`, and creates the automation `Radar - <app name>`. Later runs launch those commands.

A service is anything that runs somewhere: a site, an API, a bot or a worker on a VPS, a published mobile app. Nothing runs anywhere: there is no radar and no deploy.

Then pick a skill for each task.

## Skills

| Skill | What it does |
| --- | --- |
| `/think` | Read-only. Answers a product, growth or code question as a founder and an engineer. Also checks whether a bug is real. |
| `/hard` | Implements the change, tests it on the running app, and proves it with screenshots and a short video. |
| `/fast` | Implements the change with no verification, then opens the ports so you can test it yourself. |
| `/debug` | Reproduces the bug, proves the cause with runtime evidence, and ships the smallest fix. |
| `/clean` | Read-only. Finds the biggest things to delete, simplify, or better organize without changing the result. |
| `/guard` | Writes or tightens the CI net, and ships a service only when its files change. Critical paths, committed secrets, and known-vulnerable dependencies stay. The run stays under 10 minutes. A good CI is left untouched. |
| `/radar` | The same skill on every app. The first run writes `.afkit/radar.md` and the post-merge automation. After that it runs those commands. A command that no longer works is rewritten, then the check continues. Replies `✅` when all is green. Nothing runs anywhere: no radar. |

## Credits

Inspired by [pstack](https://github.com/poteto/plugins/tree/main/pstack) by Lauren Tan. afkit keeps a few skills and adapts them to cloud agents.

## License

MIT. See [LICENSE](LICENSE).

---

Built by [Roméo HC](https://github.com/romeohc). Used every day to build and run [Novex](https://novex.trading).
