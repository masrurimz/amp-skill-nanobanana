# Nanobanana Setup Guide

## Prerequisites

- Python 3.10+
- [uv](https://docs.astral.sh/uv/) package manager
- Access to a cliproxy instance with Gemini API

## Installation

### 1. Clone nanobanana-mcp-cliproxyapi

```bash
git clone https://github.com/your-fork/nanobanana-mcp-cliproxyapi.git ~/.agent/mcp/nanobanana-mcp-cliproxyapi
cd ~/.agent/mcp/nanobanana-mcp-cliproxyapi
uv sync
```

### 2. Configure cliproxy

Ensure you have access to a cliproxy instance. You'll need:

- **Base URL**: The URL of your cliproxy server
- **API Key**: Your authentication key

### 3. Set Environment Variables

Add to your `~/.zshrc`, `~/.bashrc`, or use direnv:

```bash
# Nanobanana MCP configuration
export NANOBANANA_MCP_PATH="$HOME/.agent/mcp/nanobanana-mcp-cliproxyapi"
export CLIPROXY_BASE_URL="https://your-cliproxy-instance.example.com"
export CLIPROXY_API_KEY="your-api-key-here"
export NANOBANANA_MODEL="gemini-2.0-flash-exp"
```

### 4. Install the Skill

```bash
ln -s /path/to/amp-skill-nanobanana ~/.config/agents/skills/nanobanana
```

## Testing Locally

### Verify MCP Server Starts

```bash
cd $NANOBANANA_MCP_PATH
uv run python -m nanobanana_mcp_server.server
```

The server should start without errors. Press Ctrl+C to stop.

### Test with Amp

1. Start a new Amp session
2. Ask: "Generate an image of a red apple on a white background"
3. The skill should load and generate an image

## Troubleshooting

### "CLIPROXY_API_KEY not set"

Ensure environment variables are exported in your shell:

```bash
echo $CLIPROXY_API_KEY
```

If empty, source your shell config or restart your terminal.

### "uv: command not found"

Install uv:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### MCP Server Fails to Start

Check Python version:

```bash
python --version  # Should be 3.10+
```

Reinstall dependencies:

```bash
cd $NANOBANANA_MCP_PATH
uv sync --reinstall
```

### Connection Timeout to Cliproxy

- Verify `CLIPROXY_BASE_URL` is correct
- Check network connectivity
- Ensure API key is valid

## Model Selection

| Model | Speed | Quality | Best For |
|-------|-------|---------|----------|
| `gemini-2.0-flash-exp` | Fast | Good | Drafts, iteration |
| `gemini-2.0-pro-exp` | Slower | Excellent | Final renders |

Set via `NANOBANANA_MODEL` environment variable.
