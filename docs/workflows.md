# Working with repository evidence

An initialized checkout gives a developer and a product teammate two ways to inspect the same revision. A developer can run CLI queries directly. A teammate can ask a question in a chat client connected to Bridger's local MCP server. The host can synthesize the retrieved evidence in the language of the question. [Connect a client](setup.md#connect-an-mcp-client).

## Plan a product change

Suppose your team wants to change which files Bridger indexes. A product lead can ask the connected agent:

> Use Bridger to find how this product decides which files to index. Show the code for one inclusion or exclusion rule. Then help me draft a ticket to change that rule. Separate the behavior you can verify from decisions I still need to make.

On an initialized checkout of Bridger, the CLI equivalent of the discovery step is:

```sh
bridger understand "How does file indexing decide which repository files are eligible?"
```

Look at the returned **Brain** passages for the explanation and the **Graph** section for code locations. For this question, [file indexing](../src/bridger/repository/file_index.py) constructs records for tracked files, and [the intake policy](../src/bridger/repository/policy.py) determines how each file may be read and processed. A useful ticket identifies which of those behaviors should change, gives an example file and its expected treatment, and links the current implementation at the revision you reviewed. Your chat client drafts the ticket.

## Review a code change

Once you know the symbol involved, ask which parts of the repository might depend on it.

```sh
bridger impact build_file_index
```

Read the affected graph as a list of places to inspect. A call edge gives you a concrete caller to check. A containment edge identifies where a symbol lives. If a name is ambiguous, retry with one of the returned selectors. If the result reports truncation, narrow the question. Use `--json` to retain the machine-readable result, including the revision.

For example, the released CLI found the following call when run against three of Bridger's own repository files. A reviewer can open the exact line where repository preparation hands off to indexing. [Inspect the call at the tested revision](https://github.com/thpnt/bridger/blob/d69d9bffdd6a61dd86c2782f3c1e1a5d4e6b96c2/src/bridger/repository/service.py#L21).

![prepare_repository calls build_file_index at line 21 of service.py](assets/indexing-call.svg)

## Audit a generated page

1. Open a Markdown page under `.bridger/memory/` in your editor. The current publication manifest and its accepted artifact references identify the reviewed pages.
2. Pick a claim and open its cited file at the publication's Git revision. Check the surrounding implementation, including conditions that limit the claim.
3. Share the relevant Markdown excerpt, source reference, and commit with your teammate. Make annotations in a copy. Bridger checks the digest of each accepted document when it opens a publication.

When the implementation changes, commit the change, run `bridger init` from the clean repository root, and reconnect the MCP session. The [architecture guide](architecture.md#how-to-inspect-the-result) shows where the revision, accepted documents, and review records live.
