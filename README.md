# LlamaDeck Codex Plugin

Teach Codex to inspect and safely control [LlamaDeck](https://github.com/afatihakpolat/llamadeck) through its public PowerShell CLI.

The plugin provides the `$llamadeck-control` skill for:

- listing, validating, creating, updating, starting, and stopping templates;
- waiting for model readiness and following model logs;
- inspecting and selecting llama.cpp backends;
- installing, updating, configuring, starting, stopping, and testing the managed LiteLLM proxy;
- listing LiteLLM models and following proxy logs; and
- coordinating CLI changes with the open LlamaDeck GUI.

The plugin contains instructions only. It does not bundle LlamaDeck, llama.cpp, LiteLLM, model files, credentials, or an MCP server.

## Requirements

- Windows PowerShell
- LlamaDeck 1.4.0 or newer
- The `llamadeck` command available from `PATH`, or an installed/package-local CLI shim

## Install

Add the marketplace:

```powershell
codex plugin marketplace add afatihakpolat/llamadeck-codex-plugin
```

Install the plugin:

```powershell
codex plugin add llamadeck@llamadeck
```

Start a new Codex task after installation so the bundled skill is discovered.

You can also open the Codex Plugins directory, choose the **LlamaDeck** marketplace, and install **LlamaDeck** there.

## Example prompts

```text
Use $llamadeck-control to inspect my templates and report what is running.
Use $llamadeck-control to validate and start the template named My Model.
Use $llamadeck-control to check LiteLLM status and list its configured models.
```

The skill discovers the installed command surface before acting, prefers stable template IDs, validates mutations, and treats API keys and redacted config values as secrets.

## License

MIT
