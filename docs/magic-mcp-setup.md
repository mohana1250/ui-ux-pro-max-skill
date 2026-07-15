# 21st.dev Magic MCP Server Setup

[Magic](https://21st.dev/magic) by 21st.dev is an MCP (Model Context Protocol) server that generates
production-ready UI components (React + Tailwind) from natural-language prompts — "like v0, but inside
your editor." It pairs well with UI UX Pro Max: use this skill to pick the style, palette, and
typography, then use Magic to scaffold the actual components.

## 1. Get an API Key

1. Sign in at the [21st.dev Magic Console](https://21st.dev/magic/console).
2. Generate an API key.
3. Export it as an environment variable (add to `~/.bashrc` / `~/.zshrc` to persist):

```bash
export TWENTY_FIRST_API_KEY="your-api-key"
```

> **Never commit the API key.** The configs below reference it via environment variable only.

## 2. Setup

### Option A — Automated CLI install (recommended)

The 21st.dev CLI configures your client for you:

```bash
npx @21st-dev/cli@latest install claude --api-key "$TWENTY_FIRST_API_KEY"
```

Replace `claude` with `cursor`, `windsurf`, or `cline` for other editors.

### Option B — Claude Code (this repository)

This repo ships a project-scoped [`.mcp.json`](../.mcp.json) at the root:

```json
{
  "mcpServers": {
    "magic": {
      "command": "npx",
      "args": ["-y", "@21st-dev/magic@latest"],
      "env": {
        "API_KEY": "${TWENTY_FIRST_API_KEY}"
      }
    }
  }
}
```

With `TWENTY_FIRST_API_KEY` exported, Claude Code picks the server up automatically when you open the
project (approve it when prompted). To install it user-wide instead of per-project:

```bash
claude mcp add magic --scope user --env API_KEY="$TWENTY_FIRST_API_KEY" -- npx -y @21st-dev/magic@latest
```

### Option C — Manual config for other editors

Add the same `mcpServers` block shown above to your editor's MCP config file:

| Editor   | Config file                             |
| -------- | --------------------------------------- |
| Cursor   | `~/.cursor/mcp.json`                     |
| Windsurf | `~/.codeium/windsurf/mcp_config.json`    |
| Cline    | `~/.cline/mcp_config.json`               |

For VS Code (native MCP support), use a prompted input so the key stays out of settings files:

```json
{
  "mcp": {
    "inputs": [
      {
        "type": "promptString",
        "id": "apiKey",
        "description": "21st.dev Magic API Key",
        "password": true
      }
    ],
    "servers": {
      "magic": {
        "command": "npx",
        "args": ["-y", "@21st-dev/magic@latest"],
        "env": {
          "API_KEY": "${input:apiKey}"
        }
      }
    }
  }
}
```

## 3. Usage

In your editor's chat, describe the component with `/ui`:

```
/ui a pricing table with three tiers and a monthly/annual toggle
```

Recommended workflow with UI UX Pro Max:

1. Search this skill for design direction, e.g.
   `python3 src/ui-ux-pro-max/scripts/search.py "pricing page saas" --design-system`
2. Feed the returned style, palette, and font pairing into your `/ui` prompt so Magic generates
   components that match the design system.

## Prerequisites & Notes

- Node.js 18+ (the server runs via `npx`, nothing to install permanently).
- Magic is free to try with usage limits; heavier use requires a paid plan — see [21st.dev pricing](https://21st.dev/pricing).
- Source: [21st-dev/magic-mcp on GitHub](https://github.com/21st-dev/magic-mcp).
