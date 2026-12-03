# ![Bridger — Repository knowledge from source](https://raw.githubusercontent.com/thpnt/bridger/main/docs/assets/bridger.svg)

Bridger turns a Git checkout into documentation your team can read and your AI agents can query. It writes Markdown about how the product works and maps the code behind it. A developer tracing a dependency and a product lead drafting a ticket can start from the same reference and check it against the same commit.

[Get started](https://github.com/thpnt/bridger/blob/main/docs/setup.md) · [Architecture](https://github.com/thpnt/bridger/blob/main/docs/architecture.md) · [Python package](https://pypi.org/project/usebridger/)

## What can I ask?

**“Which files would we need to look at before changing this rule?”** Start with a question in your connected agent, or use the CLI. For example, in an initialized checkout of Bridger itself:

```sh
bridger understand "How does Bridger decide which files to index?"
bridger impact build_file_index
```

The first query retrieves passages from the generated documentation alongside relevant code. The second traces relationships to an exact symbol. This edge came from running the released CLI on three of Bridger's own repository files:

![prepare_repository calls build_file_index at line 21 of service.py](https://raw.githubusercontent.com/thpnt/bridger/main/docs/assets/indexing-call.svg)

That call shows where repository preparation hands off to indexing. A reviewer now has a specific line to inspect. A product lead can follow the same evidence to describe how a proposed indexing rule would change today's behavior. [Inspect the call](https://github.com/thpnt/bridger/blob/d69d9bffdd6a61dd86c2782f3c1e1a5d4e6b96c2/src/bridger/repository/service.py#L21) · [Walk through the example](https://github.com/thpnt/bridger/blob/main/docs/workflows.md).

## Try it on your repository

Install the CLI with [uv](https://docs.astral.sh/uv/getting-started/installation/). The package is called `usebridger` and the command is `bridger`.

```sh
uv tool install --python 3.11 usebridger
```

**Start at the root of a clean Git checkout.** To see what Bridger can extract before connecting a model, run:

```sh
bridger init --mode deterministic
```

Open `GRAPH_REPORT.md` in the snapshot directory printed by the command. It describes the repository's structure. To generate the topic guides and enable queries, run a full build. This sends selected repository context to OpenAI, incurs API usage, and stores the results locally under `.bridger/`.

```sh
bridger auth set-key
bridger init --reasoning low
bridger understand "Where are the entry points to this project?"
```

To use the result in Codex, run `codex mcp add bridger -- bridger mcp` and open Codex in the initialized checkout. Ask it to *use Bridger to explain an entry point and show the source*. A compatible client launches the local MCP server and can search the docs, inspect symbols, or trace a dependency path. [Claude Code, Cursor, and configuration details](https://github.com/thpnt/bridger/blob/main/docs/setup.md#connect-an-mcp-client).

## What the team can review

Bridger calls the published reference a **Repository Brain**. It ties Markdown pages about topics such as business rules, architecture, data, and testing to a code graph and a Git revision. Open a page in your editor, check a claim against the cited source, or share an excerpt and its commit with a teammate. Agents connected to that checkout can query the same publication across sessions. [How a Brain is built and reviewed](https://github.com/thpnt/bridger/blob/main/docs/architecture.md).

The design draws on Andrej Karpathy's idea of compiling knowledge into a persistent wiki. Today, commit your changes and rerun `bridger init` to refresh it, then reconnect your agent. The longer-term goal is to keep that reference current as code changes, extend it with a shared glossary and architecture decision records, and let product teams carry evidence into specifications and tickets through their chosen AI tools. [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) · [Design documents](https://github.com/thpnt/bridger/tree/main/docs/bridger).

[Documentation and contributor checks](https://github.com/thpnt/bridger/tree/main/docs) · [Apache 2.0 license](https://github.com/thpnt/bridger/blob/main/LICENSE) · [Graphify attribution](https://github.com/thpnt/bridger/tree/main/THIRD_PARTY_NOTICES/Graphify)
