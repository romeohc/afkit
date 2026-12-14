# afkit

afkit is a Cursor plugin for the product chain: from a clear coding request to a merge you can trust. It is the product layer of a larger system (foundations, then this chain, then a company of agents that feed requests in).

## Why

AI coding agents are fast, but you can't trust them: they say "done" without checking, and you end up reviewing everything.

The chain closes that before the merge. Each change is implemented with `/fast` or `/hard`. Hard tests everything in real conditions in the agent's environment. A powerful CI net catches the rest. Once it is merged, production holds. There is nothing left to watch after the deploy.

```mermaid
flowchart LR
    IN["Bug, request or idea"] -->|"/think"| AG["1 feature = 1 branch = 1 PR"]
    AG -->|"/fast or /hard"| PR["Hard tests the running app<br/>in the agent environment"]
    PR --> CI["CI net on the PR<br/>under 10 minutes"]
    CI --> M["Merge"]
    M --> OK["Production holds"]
```

Every skill follows the same rules: **keep it simple, question everything, delete what's useless, prove it works.**

## Install

**Cursor.** Open Customize, paste `https://github.com/romeohc/afkit` in the plugin search, then install.

## Quickstart

On your app, run `/guard` by hand, the way you run `/clean`. It stands alone.

**`/guard`** reads the project, how it has evolved, and recent pull requests, then writes the strongest CI net that still finishes in 10 minutes. The net runs on every pull request. Run it again when the project changes. If CI is already that net, it says so and does not touch it.

Then pick a skill for each task.

## Skills

| Skill | What it does |
| --- | --- |
| `/think` | Read-only. Answers a product, growth or code question as a founder and an engineer. Also checks whether a bug is real. |
| `/fast` | Implements the change with no verification, then opens the ports so you can test it yourself. |
| `/hard` | Implements the change and tests everything in real conditions in the agent's environment. Proves it with screenshots and a short video. |
| `/debug` | Reproduces the bug, proves the cause with runtime evidence, and ships the smallest fix. |
| `/clean` | Read-only. Finds the biggest things to delete, simplify, or better organize without changing the result. Run it by hand. |
| `/guard` | Run by hand. Reads the project, its evolution, and recent pull requests, then builds or tightens the CI net on every pull request. Critical paths, committed secrets, and known-vulnerable dependencies stay. The strongest net that still finishes in 10 minutes. A good CI is left untouched. |

## Credits

Inspired by [pstack](https://github.com/poteto/plugins/tree/main/pstack) by Lauren Tan. afkit keeps a few skills and adapts them to cloud agents.

## License

MIT. See [LICENSE](LICENSE).

---

Built by [Roméo HC](https://github.com/romeohc). Used every day to build and run [Novex](https://novex.trading).
