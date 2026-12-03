# Bridger documentation

Start with the task you want to complete.

| I want to… | Read |
| --- | --- |
| Install Bridger, build my first Repository Brain, or connect an agent | [Setup guide](setup.md) |
| Trace a dependency or draft a product ticket with evidence | [Working with repository evidence](workflows.md) |
| Understand what goes into a build and how a query finds its sources | [Architecture](architecture.md) |
| Explore the decisions that shaped the engine | [Design documents](bridger/README.md) |

## Work on Bridger

From the root of a clone, install the development dependencies and run the checks:

```sh
uv sync --python 3.11
uv run pytest
uv run ruff check .
uv run ruff format --check .
uv run mypy src
```

The CLI lives in [src/bridger/cli.py](../src/bridger/cli.py). The [MCP server](../src/bridger/mcp_server.py) exposes the same repository knowledge to compatible agents. The [navigation tests](../tests/navigation/) exercise both interfaces, including tool discovery over stdio. Maintainers can follow the [release guide](../RELEASING.md) to publish a version.

## Research and historical material

- [Memory-agent instruction audit](instructions/README.md) records the prompts, contracts, and source excerpts used during design. The index links to their current implementations.
- [Repository discovery harnesses](knowledge/designing-sota-harness.md) and [repository discovery for engineers (PDF)](knowledge/agentic_repo_discovery_for_engineers.pdf) provide background on the research that informed the engine.
