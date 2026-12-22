# Ternary MCP plugin

This repository installs the Ternary MCP server in Antigravity CLI and Gemini
CLI with one command. The server lets you ask about your cloud, SaaS and AI
spend in Ternary.

## Before you start

You need:

- An existing Ternary account
- Access to at least one Ternary tenant
- Antigravity CLI or Gemini CLI installed
- `git` installed. Gemini CLI needs it to install from GitHub.

## Antigravity CLI

Run:

```sh
agy plugin install https://github.com/TernaryInc/ternary-mcp-plugin
```

Sign in with your Ternary account when Antigravity asks.

## Gemini CLI

1. Install the extension:

   ```sh
   gemini extensions install https://github.com/TernaryInc/ternary-mcp-plugin
   ```

2. Start Gemini CLI and run:

   ```text
   /mcp auth ternary
   ```

3. Sign in with your Ternary account in the browser.
4. Check that `ternary` is listed:

   ```sh
   gemini mcp list
   ```

To get updates automatically, add `--auto-update` to the install command.

## EU region

The plugin and the extension point at the US region. EU organizations do not
install them. Add the EU server by hand instead.

### Gemini CLI

Open `~/.gemini/settings.json` in a text editor. If the file or the `.gemini`
folder does not exist yet, create them. If the file already has other MCP
servers, add the `"ternary"` block inside `"mcpServers"` instead of replacing
the whole file.

```json
{
  "mcpServers": {
    "ternary": {
      "httpUrl": "https://core-api.eu.ternary.app/mcp",
      "oauth": {
        "enabled": true,
        "clientId": "https://core-api.ternary.app/oauth/client-metadata.json"
      }
    }
  }
}
```

The client ID stays the same for US and EU. Do not add a client secret.

Start Gemini CLI and run `/mcp auth ternary`.

### Antigravity CLI

Add this block to `~/.gemini/config/mcp_config.json`:

```json
{
  "mcpServers": {
    "ternary": {
      "serverUrl": "https://core-api.eu.ternary.app/mcp"
    }
  }
}
```

## Troubleshooting

- **Tools do not appear, or calls are refused.** Sign in again. In Gemini CLI,
  run `/mcp auth ternary`.
- **Wrong region.** See [EU region](#eu-region).
- **Sign-in works but there is no data.** Your Ternary user needs access to a
  tenant.

For more help, see https://docs.ternary.app.

## What this repository contains

| File | Purpose |
|------|---------|
| `gemini-extension.json` | Gemini CLI extension manifest |
| `GEMINI.md` | Context Gemini CLI gives the model when the extension is active |
| `plugin.json` | Antigravity plugin manifest |
| `mcp_config.json` | MCP server configuration for Antigravity |
| `assets/logo.svg` | Plugin logo |

The tools come live from the Ternary MCP server. A new tool needs no release
here.

## Releasing

1. Change `version` to the same value in `gemini-extension.json` and
   `plugin.json`, in one pull request.
2. Merge the pull request to `main`.

Gemini CLI installs with auto-update pick up the new commit.

Changes to `main` need a pull request with one approval.

## Owner and support

Ternary, Inc. owns and maintains this repository and releases new versions.

For a problem with the plugin or the extension, open an issue at
https://github.com/TernaryInc/ternary-mcp-plugin/issues.

For a problem with your Ternary account or data, open the user menu in Ternary
and choose "Create a Support Ticket".

Documentation: https://docs.ternary.app.

## License

Copyright 2026 Ternary, Inc.

Licensed under the Apache License, Version 2.0. See `LICENSE`.

"Ternary" and the Ternary logo are trademarks of Ternary, Inc. The license does
not grant permission to use them, except as needed to describe the origin of
this work.
