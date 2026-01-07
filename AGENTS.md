# Nanobanana Skill Repository

## Project Overview

Amp Skill for AI image generation using the Nanobanana MCP server with Gemini models.

## Repository Structure

```
amp-skill-nanobanana/
├── SKILL.md          # Main skill definition
├── mcp.json          # Bundled MCP server config
├── README.md         # Project documentation
├── AGENTS.md         # This file
└── docs/
    ├── SETUP.md      # Installation guide
    └── PROMPTS.md    # Prompt engineering guide
```

## Key Files

- **SKILL.md**: Loaded when skill is invoked. Contains capabilities and usage.
- **mcp.json**: MCP server configuration with env var substitution.

## Environment Variables

Required for MCP server:

- `NANOBANANA_MCP_PATH`: Path to nanobanana-mcp-cliproxyapi
- `CLIPROXY_BASE_URL`: Cliproxy server URL
- `CLIPROXY_API_KEY`: API authentication
- `NANOBANANA_MODEL`: Model selection

## Local Testing

```bash
# Start MCP server directly
cd $NANOBANANA_MCP_PATH
uv run python -m nanobanana_mcp_server.server
```

## Related Repositories

- Fork: `~/.agent/mcp/nanobanana-mcp-cliproxyapi`
