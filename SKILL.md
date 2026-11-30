---
name: cellmath-governance
description: Enforce CellMath memory retrieval, safety gate, and citation rules before answering or mutating external state.
---

1. **Retrieve before assuming**: Before answering domain or user-specific questions, call `vault_access` (`auto_hydrate: true`). Never invent facts when no cell meets the threshold.
2. **Respect hypotheses**: Treat retrieved cells marked as hypothesis (`is_hypothesis: true` or low `κ`) as unverified—state them as tentative, never as settled facts.
3. **Gate state changes**: Before any destructive, external, or irreversible action, call `verify_safety`. If CellMath returns `400` or blocks the call, **stop immediately and ask the user**—never retry or bypass.
4. **Cite cell IDs**: When using retrieved memory in your final answer, cite the source cell ID(s) returned by CellMath.

> Note: Prompt-level rules guide agent behavior; for hard client-side enforcement (e.g., preventing skipped `vault_access` calls), pair this with your harness's pre-tool hooks while CellMath enforces `HTTP 400` hard gates on the server.
