# Strata Plugins Marketplace

The official Claude Code plugin marketplace for [Strata](https://github.com/agenerationforwordz-tech/strata) — persistent memory for AI assistants.

## Install

Add this marketplace to your Claude Code once:

```bash
claude plugin marketplace add agenerationforwordz-tech/Strata-plugins
```

Then install Strata:

```bash
claude plugin install strata@Strata-plugins
```

The plugin reads two environment variables. Set both before you start Claude Code:

- **`STRATA_URL`**: the URL of your Strata server. For a local install this is `http://localhost:4320/mcp`.
- **`STRATA_API_KEY`**: an agent key. Log in at `http://localhost:4320/dashboard`, then create one at `http://localhost:4320/admin/agents`.

Mac or Linux:

```bash
export STRATA_URL="http://localhost:4320/mcp"
export STRATA_API_KEY="your-agent-key"
```

Windows PowerShell:

```powershell
[Environment]::SetEnvironmentVariable('STRATA_URL', 'http://localhost:4320/mcp', 'User')
[Environment]::SetEnvironmentVariable('STRATA_API_KEY', 'your-agent-key', 'User')
```

Open a new terminal and start Claude Code. Run `claude mcp list` to check the connection.

That's it. Your AI now has persistent memory across every session.

## What Strata gives you

- **`capture_thought`** — save a memory (with auto-embedding, dedup, and classification)
- **`semantic_search`** — find memories by meaning, not keywords
- **`list_recent`** — pull recent context at session start
- **`get_relevant_context`** — smart context bundle for a topic
- **`strata_status`** — returns the agent usage protocol on first call (teaches your AI how to use Strata automatically, no CLAUDE.md required)
- Plus `search_by_tag`, `search_by_person`, `hybrid_search`, `temporal_search`, `capture_legacy`, `get_thought`, `update_thought`, `delete_thought`, `get_history`, `get_stats`, and a 3D constellation viewer.

## License

PolyForm Noncommercial 1.0.0. Source-available. Free for personal and noncommercial use. For commercial use, contact the project owner.

## Links

- **Main repo:** https://github.com/agenerationforwordz-tech/strata
- **Issues:** https://github.com/agenerationforwordz-tech/strata/issues
- **License:** https://github.com/agenerationforwordz-tech/strata/blob/main/LICENSE
