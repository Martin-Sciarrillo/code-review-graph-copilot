# code-review-graph — Copilot Edition

> **Persistent, incrementally-updated knowledge graph for token-efficient code reviews — adapted for GitHub Copilot.**

This is a fork of [`tirth8205/code-review-graph`](https://github.com/tirth8205/code-review-graph) with first-class GitHub Copilot support (CLI + VS Code). The original project was built for Claude Code but uses **standard MCP (Model Context Protocol)**, which means it works natively with any MCP-compatible client — including GitHub Copilot.

## What It Does

Parses your codebase using **Tree-sitter** (19 languages supported), builds a structural knowledge graph in **SQLite**, and exposes **22 MCP tools** + **5 prompts** that let AI code reviewers understand your code without reading every file.

**Result**: Up to 90% fewer tokens burned on code reviews, with better structural understanding.

### Supported Languages

Python, TypeScript, JavaScript, Java, C, C++, C#, Go, Rust, Ruby, PHP, Swift, Kotlin, Scala, Vue SFC, Solidity, Dart, R, Perl, Lua, and Jupyter/Databricks notebooks.

---

## Quick Start (GitHub Copilot CLI)

### 1. Install

```bash
# Requires Python 3.10+ and uv/uvx
pip install code-review-graph
# or
uvx code-review-graph --help
```

### 2. Build the Graph

```bash
cd your-project/
code-review-graph build
# or incrementally:
code-review-graph update
```

### 3. Configure as MCP Server for Copilot

Add to your **project-level** `.mcp.json` (create it at the repo root):

```json
{
  "mcpServers": {
    "code-review-graph": {
      "command": "uvx",
      "args": ["code-review-graph", "serve"]
    }
  }
}
```

Or for the **global** Copilot CLI config (`~/.config/github-copilot/mcp.json` on Linux/macOS, `%APPDATA%\github-copilot\mcp.json` on Windows):

```json
{
  "mcpServers": {
    "code-review-graph": {
      "command": "uvx",
      "args": ["code-review-graph", "serve"]
    }
  }
}
```

### 4. Use with Copilot

Once the MCP server is configured, Copilot will automatically have access to all 22 graph tools. Ask it things like:

```
> Review the changes in my current branch
> What's the blast radius if I change the UserService class?
> Find all callers of the authenticate() function
> Give me an architecture overview of this project
> What tests cover the payment module?
```

---

## Quick Start (VS Code Copilot)

### 1. Install & Build (same as above)

```bash
pip install code-review-graph
cd your-project/
code-review-graph build
```

### 2. Configure in VS Code

Add to your workspace `.vscode/mcp.json`:

```json
{
  "servers": {
    "code-review-graph": {
      "command": "uvx",
      "args": ["code-review-graph", "serve"]
    }
  }
}
```

Or use the **HTTP transport** (useful for shared/remote setups):

```bash
code-review-graph serve --http --port 5555
```

```json
{
  "servers": {
    "code-review-graph": {
      "url": "http://localhost:5555/mcp"
    }
  }
}
```

### 3. Chat with Copilot

In Copilot Chat (Agent mode), the graph tools are available automatically. Use `@workspace` or just ask naturally.

---

## Key MCP Tools

| Tool | Purpose |
|------|---------|
| `get_minimal_context` | Quick project overview (~100 tokens) |
| `detect_changes` | Risk-scored change analysis |
| `get_review_context` | Token-efficient review snippets |
| `get_impact_radius` | Blast radius of a change |
| `get_affected_flows` | Execution paths impacted |
| `query_graph` | Trace callers, callees, imports, tests |
| `semantic_search_nodes` | Find functions/classes by keyword |
| `get_architecture_overview` | High-level codebase structure |
| `list_communities` | Module clusters and boundaries |
| `refactor_tool` | Rename preview, dead code detection |

**Full list**: 22 tools total. See [original docs](https://github.com/tirth8205/code-review-graph/blob/main/docs/INDEX.md) for the complete reference.

---

## Claude Code vs. Copilot — What's Different?

| Feature | Claude Code | GitHub Copilot | Status |
|---------|-------------|----------------|--------|
| **MCP Server** (core tools) | ✅ | ✅ | Works identically — standard MCP protocol |
| **`.mcp.json`** config | ✅ | ✅ | Same format, works in both |
| **Session hooks** (`hooks/`) | ✅ auto-update graph | ❌ not supported | Use `code-review-graph update` manually or in a pre-commit hook |
| **Skills** (`skills/`) | ✅ Claude Code skills | ❌ not supported | Copilot uses `copilot-instructions.md` instead |
| **`CLAUDE.md`** instructions | ✅ | ❌ | Replaced by `.github/copilot-instructions.md` (included) |
| **VS Code Extension** | ✅ | ✅ | Extension reads SQLite directly, editor-agnostic |
| **HTTP transport** | ✅ | ✅ | `serve --http` works with both |

### Bottom Line

The **core functionality (22 MCP tools, graph building, incremental updates)** works identically on both platforms. The only differences are in DX sugar (auto-hooks, skill definitions, instruction files), all of which have Copilot equivalents included in this fork.

---

## Keeping the Graph Updated (Without Claude Hooks)

Since Copilot doesn't support Claude-style session hooks, here are alternatives:

### Option A: Git Pre-commit Hook

```bash
# .git/hooks/pre-commit
#!/bin/bash
code-review-graph update --skip-flows 2>/dev/null || true
```

### Option B: File Watcher

```bash
code-review-graph watch
# Runs in background, auto-updates graph on file changes
```

### Option C: Manual Update

```bash
code-review-graph update
```

### Option D: CI/GitHub Action

```yaml
# .github/workflows/graph-update.yml
name: Update Code Graph
on: [push]
jobs:
  update:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v3
      - run: uvx code-review-graph build
      - run: |
          git add .code-review-graph/
          git commit -m "chore: update knowledge graph" || true
          git push
```

---

## Advanced Usage

### Multi-Repo Registry

```bash
code-review-graph register /path/to/repo-a
code-review-graph register /path/to/repo-b
code-review-graph repos  # list all registered repos
```

### Visualization

```bash
code-review-graph visualize  # generates interactive D3.js HTML graph
```

### Wiki Generation

```bash
code-review-graph wiki  # generates markdown architecture wiki
```

### Embeddings (Optional)

```bash
pip install "code-review-graph[embeddings]"  # local sentence-transformers
# or
pip install "code-review-graph[google-embeddings]"  # Google Gemini embeddings
```

---

## Original Project

This is a community adaptation of [`tirth8205/code-review-graph`](https://github.com/tirth8205/code-review-graph). All credit to the original author. Licensed under MIT.

---

## License

MIT — Same as the original project.
