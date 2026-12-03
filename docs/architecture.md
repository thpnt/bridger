# How Bridger builds repository knowledge

A **Repository Brain** is a published set of Markdown documents for one Git revision, together with the graph and evidence used to write them. A developer can read the documents directly. A coding agent can search the same publication for explanations and follow structural relationships back to source.

![From a Git revision through graph extraction, knowledge authoring and publication to the CLI and MCP server](assets/architecture.svg)

## From a checkout to a publication

1. **Inventory the source.** From the repository root, `bridger init` resolves Git `HEAD` and lists the files in that commit. The intake policy assigns each file a processing mode and a permitted read mode. Evidence reads resolve the recorded Git blob. Graphify parses eligible source files at their working-tree paths, so build from a clean checkout to keep parsed symbols and cited evidence aligned. [File inventory](../src/bridger/repository/file_index.py) · [Evidence reader](../src/bridger/repository/reader.py) · [Graphify adapter](../src/bridger/extraction/graphify.py)

2. **Build the structural map.** Bridger uses the vendored Graphify extractor to identify symbols and relationships. A directed graph connects entities, and clustering identifies groups of related nodes called *communities*. Bridger persists the symbol index, graph, community analysis and a readable graph report in one snapshot. This is the stopping point for `bridger init --mode deterministic`. [Graph construction](../src/bridger/graph/intelligence.py) · [Snapshot contents](../src/bridger/graph/lifecycle.py)

3. **Write topic guides.** In a full build, OpenAI supplies descriptive community names in a separate annotation layer. The memory workers use the graph and controlled source reads to author Markdown. The default topics cover repository orientation, architecture, business logic, data and state, interfaces and integrations, testing, conventions, and operations. A design worker runs when Bridger detects a supported frontend stack. Each topic definition identifies the questions its worker must answer and the evidence it should gather. [Community naming](../src/bridger/graph/enrichment/) · [Topic catalog](../src/bridger/memory/default-targets/) · [Worker orchestration](../src/bridger/repository_brain/harness.py)

4. **Review and publish.** Each candidate goes through checks on its artifacts, evidence and completion obligations, followed by model review. Once all targets are accepted, Bridger checks them together, including their links. A reconciliation review looks for conflicts and duplicated ownership. Findings can send work back for repair. After acceptance, a manifest binds the documents to their source revision, graph snapshot and review records. Bridger builds the local search index before atomically selecting the publication in `.bridger/current`. [Validation and review](../src/bridger/memory/evaluation/) · [Publication](../src/bridger/repository_brain/publication.py) · [Build order](../src/bridger/init_pipeline.py)

## Inside the review loop

Each worker owns one part of the knowledge base. For a cancellation flow, the business-logic worker might explain when access expires, while the data-and-state worker might document where the expiry date is stored. The page about the rule can link to the page about storage, giving readers one place to verify each claim.

![Workers draft topic pages, reviewers return findings to their owners, and a cross-topic review precedes publication](assets/memory-agents.svg)

| Who acts | What they read | What they produce |
| --- | --- | --- |
| Topic worker | Its assigned questions, repository evidence, existing drafts, and outstanding findings | Markdown in its own topic folder, citations, and explicit unknowns. [Worker instructions](../src/bridger/memory/prompts/worker/system.md) |
| Topic reviewer | The candidate pages, topic brief, completion state, and automated validation report | A verdict on coverage and quality. Findings return to the topic worker for revision. [Reviewer instructions](../src/bridger/memory/prompts/reviewer/system.md) |
| Cross-topic reviewer | The accepted topic folders, ownership rules, and collection-wide validation report | A verdict on the collection. A contradiction or duplicated rule can reopen the affected topics. [Reconciliation instructions](../src/bridger/memory/prompts/reviewer/reconciliation.md) |

The runtime schedules work, persists findings, and enforces the build budget. Workers investigate the source. Reviewers assess the material submitted to them. If a repair succeeds, the revised pages go through the checks again. Publication requires acceptance of the collection. A teammate can then audit a page against its cited revision. [Build orchestration](../src/bridger/repository_brain/harness.py) · [Inspecting an accepted page](workflows.md#audit-a-generated-page).

## What a question retrieves

For a question such as *“Where does file indexing happen?”*, `understand` searches the published Markdown and queries the graph with the same text. Its result includes matching passages and graph context. Search combines keyword ranking (BM25) with local EmbeddingGemma vectors when available. If dense retrieval is unavailable, the result reports that it used keyword search. The calling agent can use the passages, paths and symbols to compose an answer. [Brain search](../src/bridger/navigation/brain.py) · [Query composition](../src/bridger/navigation/bridger.py)

For *“What might change if I modify this symbol?”*, `impact` takes an exact selector such as `build_file_index` in Bridger's own repository. It follows incoming relationships, including calls and imports, and attaches Markdown passages matching the affected identifiers. This gives a reviewer candidate dependents to inspect. Ambiguous names yield candidates, and bounded results carry truncation flags. [Symbol resolution and traversal](../src/bridger/navigation/navigator.py)

The CLI opens a navigator for each query. An MCP host launches a local stdio process that opens the navigator on its first tool call and reuses it for the session. Both use the same published revision. The MCP graph tools also let an agent inspect a single entity, walk to its neighbors or trace a path between entities. [Navigator startup](../src/bridger/navigation/bootstrap.py) · [MCP tools](../src/bridger/mcp_server.py)

## How to inspect the result

| Inside `.bridger/` | What you can inspect |
| --- | --- |
| `graph/snapshots/<id>/GRAPH_REPORT.md` | The structural analysis, available even after a deterministic-only build. |
| `memory/<topic>/` | The human-readable Markdown produced by a worker. Use the current publication and its accepted artifact references to identify the reviewed files. |
| `runtime/<fleet-run-id>/` | The worker and review records for a run. The publication manifest identifies the run that produced its documents. |
| `current` → `published/<id>/repository-brain.json` | The selected publication ID and its manifest, including the Git revision and graph snapshot ID. |
| `cache/brain/<id>/brain.sqlite3` | A derived index of the accepted documents, used for local search. |

When reviewing a claim, use the manifest's Git revision to inspect the source as it stood when the guide was built. For example, in Bridger's repository, `git show <revision>:src/bridger/repository/file_index.py` opens the implementation behind the indexing example. You can share copies of the Markdown and the revision with teammates. The loader verifies accepted documents against recorded digests, so edit a copy for discussion. Running the Brain in another checkout requires initializing that checkout because the manifest refers to local storage paths. [Manifest and document verification](../src/bridger/repository_brain/loader.py)

## When the code changes

Commit the changes, run `bridger init` again from the repository root, and reconnect an existing MCP session to open the new publication. A normal full run can reuse a compatible publication for the same commit or resume a compatible interrupted run. Opening a navigator at a different commit from the selected publication produces a revision-mismatch error. An explicit `--fresh` build clears the current selection before it begins. [Reuse behavior](../tests/test_incremental_init.py) · [Recovery behavior](../tests/test_repository_brain_recovery.py)
