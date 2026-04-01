<div align="center">

# ⚡ FastMCP

### The Modern, Pythonic Framework for Building MCP Servers, Clients & Apps

*Built by [Hassan Saleem](https://github.com/hassansaleem-aptly) · [@hassansaleem-aptly](https://github.com/hassansaleem-aptly)*

[![PyPI - Version](https://img.shields.io/pypi/v/fastmcp?color=6366f1&label=fastmcp&style=for-the-badge)](https://pypi.org/project/fastmcp)
[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e?style=for-the-badge)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-3b82f6?style=for-the-badge&logo=python&logoColor=white)](https://pypi.org/project/fastmcp)
[![Tests](https://img.shields.io/badge/tests-passing-brightgreen?style=for-the-badge)](#testing)
[![GitHub](https://img.shields.io/badge/GitHub-hassansaleem--aptly-181717?style=for-the-badge&logo=github)](https://github.com/hassansaleem-aptly/fastmcp)

</div>

---

## What is FastMCP?

**FastMCP** is a production-grade Python framework for the [Model Context Protocol](https://modelcontextprotocol.io/) (MCP) — the open standard that connects LLMs to tools, data, and real-world services.

MCP is what allows Claude, GPT, and other AI agents to call your code. FastMCP handles all the protocol complexity so you can focus on what your tools actually do.

Turn a Python function into an LLM-callable tool in one decorator:

```python
from fastmcp import FastMCP

mcp = FastMCP("MyServer")

@mcp.tool
def search_docs(query: str, limit: int = 10) -> list[dict]:
    """Search the knowledge base and return matching documents."""
    return db.search(query, limit=limit)

mcp.run()
```

FastMCP handles schema generation, input validation, error handling, transport negotiation, and full MCP protocol compliance — automatically.

---

## Why FastMCP?

| Without FastMCP | With FastMCP |
|---|---|
| Write JSON Schema by hand | Automatic schema from type hints |
| Implement MCP protocol manually | Declare tools as Python functions |
| Handle transport boilerplate | `mcp.run()` works over stdio, HTTP, WebSocket |
| Build auth from scratch | OAuth 2.0 built in |
| Test with subprocesses | Full in-process test client |
| Wire servers together manually | `mcp.mount()` and proxy composition |

---

## Features

| | Feature | Description |
|---|---|---|
| 🛠️ | **Auto Schema Generation** | Types, docs, and validation from Python function signatures |
| 🔌 | **Universal Client** | Connect to any MCP server — stdio, SSE, WebSocket, HTTP |
| 📱 | **Interactive Apps** | Render UIs directly inside LLM conversations |
| 🔐 | **Built-in Auth** | OAuth 2.0 (GitHub, Google, Azure, AWS, Clerk, Discord) + API keys |
| 🧩 | **Server Composition** | Mount and proxy servers with full namespace control |
| ⚡ | **Async-First** | Built on asyncio — handles concurrency natively |
| 🧪 | **In-Process Testing** | Full test client — no subprocess, no network, no mocks |
| 🔀 | **OpenAPI Integration** | Wrap any REST API as an MCP server from its OpenAPI spec |
| 📊 | **Telemetry** | OpenTelemetry tracing built in |
| 📦 | **Background Tasks** | Docket integration for distributed task queues |
| 🔁 | **Live Reload** | `fastmcp dev` watches for changes and restarts automatically |

---

## Architecture

FastMCP has three pillars — use any combination:

### 🖥️ Servers — expose Python as MCP tools

```python
from fastmcp import FastMCP

mcp = FastMCP("Demo")

@mcp.tool
def add(a: int, b: int) -> int:
    """Add two numbers."""
    return a + b

@mcp.resource("data://config")
def get_config() -> dict:
    """Return server configuration."""
    return {"version": "2.0"}

@mcp.prompt
def summarise(text: str) -> str:
    """Generate a summarisation prompt."""
    return f"Please summarise the following: {text}"
```

### 🔌 Clients — connect to any MCP server

```python
from fastmcp import Client

async with Client("http://localhost:8000/mcp") as client:
    tools = await client.list_tools()
    result = await client.call_tool("add", a=3, b=7)
    print(result)  # 10
```

### 📱 Apps — interactive UIs inside LLM conversations

```python
from prefab_ui.components import Column, Heading, Badge

@mcp.tool(app=True)
def dashboard(metric: str) -> Column:
    """Show a live metric dashboard."""
    with Column(gap=4) as view:
        Heading(f"Metric: {metric}")
        Badge("Live")
    return view
```

---

## Installation

```bash
# Recommended
uv pip install fastmcp

# With pip
pip install fastmcp

# With extras
pip install "fastmcp[openai]"          # OpenAI client
pip install "fastmcp[anthropic]"       # Anthropic client
pip install "fastmcp[gemini]"          # Google Gemini
pip install "fastmcp[azure]"           # Azure auth
pip install "fastmcp[tasks]"           # Background tasks
pip install "fastmcp[apps]"            # Interactive UIs

# Everything
pip install "fastmcp[anthropic,openai,gemini,azure,tasks,apps]"
```

---

## Quickstart

```python
# server.py
from fastmcp import FastMCP

mcp = FastMCP("QuickStart")

@mcp.tool
def greet(name: str, formal: bool = False) -> str:
    """Greet someone by name."""
    prefix = "Good day" if formal else "Hello"
    return f"{prefix}, {name}! Built with FastMCP."

mcp.run()
```

```bash
# Run it
python server.py

# Or with the CLI
fastmcp run server.py

# Dev mode with live reload
fastmcp dev server.py

# HTTP transport
fastmcp run server.py --transport streamable-http --port 8000
```

```python
# Connect from a client
from fastmcp import Client
import asyncio

async def main():
    async with Client("python server.py") as client:
        result = await client.call_tool("greet", name="World")
        print(result)

asyncio.run(main())
```

---

## Add to Claude Desktop

In `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "my-server": {
      "command": "python",
      "args": ["/path/to/server.py"]
    }
  }
}
```

---

## Authentication

```python
from fastmcp import FastMCP
from fastmcp.server.auth import GitHubOAuthProvider

mcp = FastMCP(
    "Secure Server",
    auth=GitHubOAuthProvider(client_id="...", client_secret="...")
)
```

Supported: **GitHub · Google · Azure · AWS · Clerk · Discord · AuthKit**

---

## Server Composition

```python
main   = FastMCP("Main")
search = FastMCP("Search")
data   = FastMCP("Data")

@search.tool
def find(query: str) -> list[str]: ...

@data.tool
def fetch(id: str) -> dict: ...

# Mount with namespace prefixes
main.mount(search, prefix="search")   # → search_find
main.mount(data,   prefix="data")     # → data_fetch
main.run()
```

---

## Wrap Any REST API as MCP

```python
from fastmcp import FastMCP
import httpx

mcp = FastMCP.from_openapi(
    openapi_url="https://api.example.com/openapi.json",
    client=httpx.AsyncClient(base_url="https://api.example.com"),
)
mcp.run()
```

---

## Testing

```python
import pytest
from fastmcp import FastMCP, Client

mcp = FastMCP("Test")

@mcp.tool
def multiply(x: int, y: int) -> int:
    """Multiply two numbers."""
    return x * y

@pytest.mark.asyncio
async def test_multiply():
    async with Client(mcp) as client:
        result = await client.call_tool("multiply", x=6, y=7)
        assert result[0].text == "42"
```

No subprocess. No network. No mocks. Tests run in milliseconds.

---

## Project Structure

```
fastmcp/
├── src/fastmcp/
│   ├── server/           # FastMCP server class + tools/resources/prompts/auth
│   │   ├── server.py     # Main FastMCP class
│   │   ├── context.py    # Request context (auth, progress, logging)
│   │   ├── auth/         # OAuth providers
│   │   ├── middleware/   # Server middleware
│   │   ├── providers/    # OpenAPI, aggregate, proxy
│   │   └── tasks/        # Background task support (Docket)
│   ├── client/           # Universal MCP client + transports
│   ├── tools/            # Tool declaration and schema generation
│   ├── resources/        # Resource declaration
│   ├── prompts/          # Prompt declaration
│   ├── apps/             # Interactive UI support
│   ├── cli/              # `fastmcp` CLI
│   └── settings.py       # FASTMCP_* environment config
│
├── examples/
│   ├── apps/             # UI examples (greet, QR, contacts, dashboard)
│   └── auth/             # OAuth examples (GitHub, Azure, AWS, Discord)
│
├── tests/                # Full test suite
└── docs/                 # Documentation source
```

---

## Real-World Use Cases

**AI Agent Tooling** — expose internal APIs as MCP tools so Claude or GPT can call them without custom integration code.

**Enterprise RAG** — wrap search, database, and document APIs as MCP servers and connect them to any LLM that speaks MCP.

**Workflow Automation** — build n8n-style automation where each step is an MCP tool callable by an AI agent.

**Developer Tooling** — expose git operations, code analysis, and CI/CD pipelines for AI-assisted development.

**Data Pipelines** — let AI agents orchestrate data extraction, transformation, and loading via typed MCP tools.

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Run `pre-commit install` after cloning.

---

## Security

Found a vulnerability? See [SECURITY.md](SECURITY.md) for private disclosure instructions.
GitHub's **Report a vulnerability** button is also available on the Security tab.

---

## Community

| | |
|---|---|
| 🐛 Bug reports | [Issue tracker](.github/ISSUE_TEMPLATE/bug.yml) |
| 💡 Enhancements | [Issue tracker](.github/ISSUE_TEMPLATE/enhancement.yml) |
| 💬 Discussions | [GitHub Discussions](https://github.com/hassansaleem-aptly/fastmcp/discussions) |
| 🤝 Contributing | [CONTRIBUTING.md](CONTRIBUTING.md) |
| 📜 Code of Conduct | [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) |

---

## License

MIT — see [LICENSE](LICENSE).

---

## Author

**Hassan Saleem** · [@hassansaleem-aptly](https://github.com/hassansaleem-aptly)
