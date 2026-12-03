# Design documents

These are the original engineering specifications. Some describe planned interfaces or use names from earlier versions. For the behavior of the released CLI and MCP server, start with the [architecture](../architecture.md) and [setup guide](../setup.md).

## Product and data model

| Question | Design reference |
| --- | --- |
| Why build a durable reference from code? | [Product vision and core engine](product-system-design/product_vision_and_design.md) |
| Which topics should the generated documentation cover? | [Memory target catalog](product-system-design/bridger_memory_target_catalog.md) |
| How do agents divide the writing and review work? | [Memory-agent design](product-system-design/bridger_memory_agent_design.md) and [contract map](product-system-design/agentic-contracts-design.md) |
| How does Bridger use Graphify? | [Adoption strategy](graphify/graphify_bridger_adoption.md), [component map](graphify/graphify_consolidated_components_mapping.md), and [pipeline mapping](graphify/graphify_pipeline_mapping.md) |

## Memory-agent lifecycle

Follow the specifications in execution order when investigating how a page reaches publication.

1. **Prepare the work.** [Core states](agentic-contracts/core.md), [initialization](agentic-contracts/initialisation.md), [scheduling](agentic-contracts/scheduling.md), and [context hydration](agentic-contracts/hydrating.md).
2. **Investigate and write.** [Worker cycle](agentic-contracts/worker-cycle.md), [bounded cycles](agentic-contracts/cycle-fix.md), [prompt caching](agentic-contracts/caching.md), and [persistence and recovery](agentic-contracts/persistence.md).
3. **Check a topic.** [Finalization](agentic-contracts/finalisation.md), [hard validation](agentic-contracts/hard_gate.md), [review](agentic-contracts/review.md), [repair](agentic-contracts/repair.md), and [acceptance](agentic-contracts/acceptance.md).
4. **Check the collection.** [Fleet validation](agentic-contracts/fleet_hard_validation.md) and [cross-topic reconciliation](agentic-contracts/fleet_conciliation_acceptance.md).

The [collected contracts](agentic-contracts/agentic-contracts-docs.md) preserve the longer design record. For the prompts and checks that ship today, see the [source inventory](../instructions/README.md).
