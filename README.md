# ![Bridger — Repository knowledge from source](https://raw.githubusercontent.com/thpnt/bridger/main/docs/assets/bridger.svg)

Bridger helps product teams answer **“What does our product actually do?”** from the code that ships. It turns a Git repository into readable pages about business rules, data, and architecture, with links back to the implementation. People can inspect those pages themselves or ask an AI agent to look something up.

**Bridger is an ongoing project.** The current release runs on a local checkout. The goal is for anyone in a company to ask product questions through a cloud-connected app in the AI workspace they already use.

[Try the local release](https://github.com/thpnt/bridger/blob/main/docs/setup.md) · [Explore the architecture](https://github.com/thpnt/bridger/blob/main/docs/architecture.md) · [Python package](https://pypi.org/project/usebridger/)

## From a customer question to a change request

Suppose a customer asks, **“If I cancel today, when does my team lose access?”** Before a product manager can propose a better cancellation experience, they need to know what happens today. Billing, permissions, and the customer-facing UI may each tell part of the story.

In a chat connected to that product's repository, the PM could ask a question like this.

> Trace what happens to workspace access after cancellation. Show me where the rule lives, which exceptions you found, and what the code leaves uncertain. Then help me draft acceptance criteria for keeping access until the end of the billing period.

Bridger retrieves relevant documentation and code relationships. The chat uses that evidence to draft the ticket. Support can check the explanation against a source reference, and engineering can follow the same trail when reviewing the change. Everyone has a place to start without asking an engineer to reconstruct the behavior for each conversation. [Walk through a worked example using Bridger’s own code](https://github.com/thpnt/bridger/blob/main/docs/workflows.md).

## How the knowledge stays connected to the product

Bridger calls its reference for one Git revision the **Repository Brain**. People decide what should change, and the next committed implementation supplies the evidence for the next build. Today an engineer runs `bridger init` from the clean repository root and reconnects the agent to read the new publication.

![A commit becomes a reviewed reference. Teammates query it, decide what to ship, then rebuild after the next commit.](https://raw.githubusercontent.com/thpnt/bridger/main/docs/assets/product-loop.svg)

Inside each build, topic workers write pages from code evidence. A reviewer checks each topic, then a cross-topic reviewer reads the collection for contradictions. A finding goes back to the workers responsible for those pages. The accepted Markdown, its source revision, and the review records remain available for human inspection. This applies Andrej Karpathy’s persistent wiki idea to a team’s codebase. [LLM Wiki](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) · [Inside the review loop](https://github.com/thpnt/bridger/blob/main/docs/architecture.md#inside-the-review-loop).

![Topic workers draft pages. Topic and cross-topic reviewers can return findings for repair before the Repository Brain is published.](https://raw.githubusercontent.com/thpnt/bridger/main/docs/assets/memory-agents.svg)

## Where Bridger is heading

Today, an engineer can build a Brain locally, read or share its Markdown, and connect compatible agents through the Model Context Protocol (MCP). A product teammate using a connected client can ask questions in ordinary language and follow the evidence.

The intended destination is a **cloud platform a company can use as a hosted service or deploy in its own cloud**. A shared MCP app would let employees use Bridger directly inside ChatGPT and other compatible workspaces. A PM could go from a customer request to a grounded spec, and a coding agent could implement the approved change using the same reference. Individual teammates would no longer need to set up a local checkout.

That vision includes refreshing knowledge as code changes, a shared glossary for product terms, and architecture decision records that preserve *why* a choice was made.

## Try Bridger today

From the root of a clean Git checkout, install the released CLI and build a graph preview without an API key. [Install uv](https://docs.astral.sh/uv/getting-started/installation/).

```sh
uv tool install --python 3.11 usebridger
bridger init --mode deterministic
```

Open `GRAPH_REPORT.md` in the snapshot directory printed by the command. To generate the topic pages and enable questions, run a full build. It sends selected repository context to OpenAI, incurs API usage, and stores the result under `.bridger/`.

```sh
bridger auth set-key
bridger init --reasoning low
bridger understand "Where are the main business rules in this repository?"
```

[Connect Codex, Claude Code, or Cursor](https://github.com/thpnt/bridger/blob/main/docs/setup.md#connect-an-mcp-client) · [Documentation and contributor checks](https://github.com/thpnt/bridger/tree/main/docs) · [Apache 2.0 license](https://github.com/thpnt/bridger/blob/main/LICENSE) · [Graphify attribution](https://github.com/thpnt/bridger/tree/main/THIRD_PARTY_NOTICES/Graphify)
