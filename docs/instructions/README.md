# Memory-agent instruction audit

These five volumes record the prompts, target definitions and source excerpts examined during the original worker and reviewer audit. They preserve the code layout at the time. For the pipeline that ships today, see [How Bridger builds repository knowledge](../architecture.md).

- [01 — shared worker prompt and catalog](./01-shared-worker-and-catalog.md)
- [02 — per-target worker packs and complete TargetDefinitions](./02-target-worker-packs-and-definitions.md)
- [03 — WorkerContext, provider request, profiles, permissions, and tools](./03-worker-context-provider-and-tools.md)
- [04 — shared reviewer prompt, rubrics, and target-review request](./04-reviewer-prompts-and-target-review.md)
- [05 — fleet reconciliation and locked catalog comparison](./05-fleet-reconciliation-and-locked-catalog.md)

## Current source inventory

- Build and worker scheduling: [harness](../../src/bridger/repository_brain/harness.py) and [worker runtime](../../src/bridger/memory/runtime/).
- Worker responsibilities: [target catalog](../../src/bridger/memory/default-targets/), [worker and reviewer prompts](../../src/bridger/memory/prompts/), and [memory contracts](../../src/bridger/contracts/memory/).
- Available evidence: [navigation tools](../../src/bridger/navigation/tools.py) and [worker tool permissions](../../src/bridger/memory/runtime/worker_tools.py).
- Review decisions: [target and fleet evaluation](../../src/bridger/memory/evaluation/).

The [design index](../bridger/README.md) links to the memory-agent design, topic catalog, hydration, worker cycle, review, and reconciliation specifications used in the audit.

