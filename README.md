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

Every skill is launched by hand, and follows the same rules: **keep it simple, question everything, delete what's useless, prove it works.**

## Install

**Cursor.** Open Customize, paste `https://github.com/romeohc/afkit` in the plugin search, then install.

## Quickstart

Pick a launch skill for the task. After a large session, or once several pull requests have merged, run `/clean` and `/guard`. Both are read-only. They keep the codebase and the CI healthy. Apply what they recommend with `/fast` or `/hard`.

## Skills

### Launch

| Skill | What it does |
| --- | --- |
| `/think` | Read-only. Answers a product, growth or code question as a founder and an engineer. Also checks whether a bug is real. |
| `/fast` | Implements the change with no verification, then opens the ports so you can test it yourself. |
| `/hard` | Implements the change and tests everything in real conditions in the agent's environment. On a bug, reproduces it on the running app, proves the cause at runtime, and makes the smallest fix. Proves the result with screenshots and a short video. |

### Maintenance

Read-only. Launch them after a large session or several merged pull requests, to keep the codebase and the CI healthy.

| Skill | What it does |
| --- | --- |
| `/clean` | Questions the whole codebase and lists the changes to delete, merge, simplify, or reorganize, as ordered PRs. |
| `/guard` | Reads the project, its evolution, the existing CI, and recent pull requests, then recommends the few most important changes so the CI stays the simplest, cleanest, and strongest net that still finishes in 10 minutes. Critical paths, committed secrets, and known-vulnerable dependencies stay covered. |

## Credits

Inspired by [pstack](https://github.com/poteto/plugins/tree/main/pstack) by Lauren Tan. afkit keeps a few skills and adapts them to cloud agents.

## License

MIT. See [LICENSE](LICENSE).

---

Built by [Roméo HC](https://github.com/romeohc). Used every day to build and run [Novex](https://novex.trading).
