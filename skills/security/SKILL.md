---
name: security
description: Read-only. Think like an attacker, find every critical hole in the codebase, and list the fixes as ordered PRs.
disable-model-invocation: true
---

# Security

Stay read-only. Goal: no one outside can steal data, money, secrets or power from this product.

1. Map everything an outsider controls: routes, forms, webhooks, uploads, URLs, parameters, files, AI inputs.
2. Map everything worth stealing or breaking: user data, money, secrets, admin powers, availability.
3. Find every path from the first to the second. Check at least: who can do what (can one user reach another's data?), untrusted input that is executed or trusted, secrets in code, logs or the client, money flows and payment webhooks, risky config, vulnerable dependencies.

- Go deep everywhere, but report only what matters now, ranked by impact and ease of attack.
- Every finding needs a concrete attack scenario and evidence from the repo. No evidence, no claim.
- Return the fixes as a short ordered list of PRs, one clear result each. A later hard applies them and proves the attack no longer works.
- If a kind of hole could come back, say so: guard can turn it into a check.
