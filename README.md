# Nanobanana Amp Skill

An Amp Skill that wraps the [Nanobanana MCP server](https://github.com/nanobanana/nanobanana-mcp) for AI image generation using Google Gemini models.

## Overview

This skill provides lazy-loading image generation capabilities through the Nanobanana MCP server. The MCP tools remain hidden until you need them, reducing token overhead in your conversations.

**Backend**: Uses [cliproxy](https://github.com/cliproxy/cliproxy) API for proxying requests to Google's Gemini models.

## Installation

Symlink this skill to your Amp skills directory:

```bash
ln -s /path/to/amp-skill-nanobanana ~/.config/agents/skills/nanobanana
```

## Configuration

### Required Environment Variables

Set these in your shell profile or `.envrc`:

```bash
export NANOBANANA_MCP_PATH="/path/to/nanobanana-mcp-cliproxyapi"
export CLIPROXY_BASE_URL="https://your-cliproxy-instance.example.com"
export CLIPROXY_API_KEY="your-api-key"
export NANOBANANA_MODEL="gemini-2.0-flash-exp"  # or gemini-2.0-pro-exp
```

### Model Options

| Model | Best For |
|-------|----------|
| `gemini-2.0-flash-exp` | Fast iteration, drafts, quick edits |
| `gemini-2.0-pro-exp` | High quality, final renders, detailed scenes |

## Usage Examples

Once the skill is loaded, you can:

```
Generate an image of a sunset over mountains with a lake reflection
```

```
Edit this image: make the sky more dramatic with storm clouds
```

```
Continue editing: add birds flying in the distance
```

## Lazy Loading

The MCP server starts at Amp startup, but tools stay hidden until you invoke the skill. This means:

- Zero token cost when not using image generation
- Instant availability when you need it
- No manual MCP configuration required

## Documentation

- [Setup Guide](docs/SETUP.md) - Installation and configuration
- [Prompt Engineering](docs/PROMPTS.md) - Tips for better image generation

## License

MIT
