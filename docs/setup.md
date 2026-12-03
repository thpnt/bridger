# Set up Bridger

Install the CLI once per machine, build a Repository Brain for the Git checkout you want to explore, then connect a local MCP client. An engineer can build the Brain once and use it from several agents on that checkout.

## Install the CLI

You need Git, uv, and a repository with at least one commit. Use Python 3.11 for the published package. uv can install that interpreter if needed. [Install uv](https://docs.astral.sh/uv/getting-started/installation/).

```sh
uv tool install --python 3.11 usebridger
bridger --help
```

The `usebridger` package installs the `bridger` executable. If your shell cannot find it, run `uv tool update-shell` and start a new shell. For a graphical client with a different `PATH`, use the executable's absolute path in the client configuration. `uv tool dir --bin` shows its directory.

## Build a Repository Brain

Open a terminal **at the root of a clean Git checkout**. Bridger inventories the commit and parses eligible files from disk. A full build sends selected repository context to OpenAI and incurs API usage. It writes the resulting graph, authored knowledge, and index beneath `.bridger/`. To keep these artifacts local, add `.bridger/` to that project's Git excludes or `.gitignore`.

```sh
bridger auth set-key
bridger init --reasoning low
bridger understand "Where are the entry points to this project?"
```

`auth set-key` prompts privately and saves the key in the system credential store. Full initialization ends by printing the path to the publication. The query retrieves Markdown with Brain and graph context. Follow the returned source references when checking a claim. Use `--json` on `understand` or `impact` to consume the result programmatically.

| Setting | How to use it |
| --- | --- |
| API key in CI or a headless shell | Supply `OPENAI_API_KEY` through your environment. It takes precedence over the stored key. |
| Check or remove a key | `bridger auth status` reports the active source. `bridger auth remove` removes the stored credential. |
| Model and reasoning | `bridger config model` and `bridger config effort` edit the user settings. `BRIDGER_OPENAI_MODEL` overrides the model and `init --reasoning` overrides the effort for one build. |

User settings live in the platform-specific Bridger config directory. Running `auth set-key` creates a non-secret `config.toml` there if needed. Until then Bridger can use the [bundled defaults](../src/bridger/settings/config.toml).

**To preview the graph without an API key**, run `bridger init --mode deterministic` at the Git root. It prints a graph snapshot path. A full `bridger init` is required before CLI or MCP queries can retrieve knowledge.

## Connect an MCP client

Bridger serves one checkout per process over standard input and output (stdio). The client launches the server when it connects. Choose the configuration for your client.

**Codex**

```sh
codex mcp add bridger -- bridger mcp
codex mcp list
```

**Claude Code**

```sh
claude mcp add --scope user bridger -- bridger mcp
claude mcp list
```

Open the client in the initialized repository. By default, Bridger resolves the Git root from its process's working directory. If the client launches servers elsewhere, pass `mcp --repository /absolute/path/to/checkout` in the command arguments.

**Cursor IDE**

In the workspace's `.cursor/mcp.json`, add this entry to `mcpServers`, preserving any other servers. The workspace argument binds the process to the open checkout.

```json
{
  "mcpServers": {
    "bridger": {
      "type": "stdio",
      "command": "bridger",
      "args": ["mcp", "--repository", "${workspaceFolder}"]
    }
  }
}
```

**Verify the connection.** Open the client's MCP tools and select `bridger`. It exposes the ten tools below. Then ask the agent to *use Bridger to find the entry points to this project and show the source locations*. A successful query checks that the client can also open the published Brain.

| Task | MCP tools |
| --- | --- |
| Ask a repository question or assess a change to exact symbols | `understand`, `impact` |
| Find matching code or a structural starting point | `search_repository`, `query_graph` |
| Inspect an entity, its neighbors, a local subgraph, or a path | `get_graph_entity`, `get_graph_neighbors`, `get_graph_subgraph`, `get_graph_path` |
| Browse and inspect groups of related code | `list_graph_communities`, `get_graph_community` |

### Optional agent skills

The [three skills](../skills) teach an agent when to use Bridger, how to traverse the graph, and how to set up a client. MCP works independently of these instructions. With a GitHub CLI that provides `gh skill`, run this example from the root of a Bridger checkout to install the graph skill for Codex.

```sh
gh skill install . bridger-graph --from-local --agent codex --scope user
```

## Refresh and troubleshoot

| What you see | What to do |
| --- | --- |
| You changed files, but answers still describe the previous code | Commit the changes you want indexed. At the Git root, rerun `bridger init` and reconnect the MCP server so it opens the new publication. |
| “No current Repository Brain publication exists” | Check the target checkout. Run full initialization at its root and let it finish. A deterministic build only publishes the graph snapshot. |
| “Active repository revision does not match” | You switched branches or commits. Initialize the active revision, or return to the commit used for the selected Brain. Restart the client connection. |
| An impact query reports an ambiguous or missing symbol | Search for the symbol with `search_repository` and retry using an exact selector from that repository. Inspect the candidates for ambiguous names. |
| The MCP server exits at startup | Ensure the client can find the executable and pass the Git checkout explicitly with `--repository`. A healthy stdio server waits for the client handshake when launched manually. |

A normal full initialization reuses a compatible Brain when possible. Use `--fresh` only when intentionally rebuilding from scratch. It clears the current selection before the new build completes. [How builds and publications work](architecture.md).
