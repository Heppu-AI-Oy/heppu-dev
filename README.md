# Heppu.dev

[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/heppu-ai-oy/heppu-dev)
[![Heppu Voice MCP connector](https://glama.ai/mcp/connectors/dev.heppu/voice/badges/score.svg)](https://glama.ai/mcp/connectors/dev.heppu/voice)

Plugins, agent skills, MCP configurations, and European starter templates for [Heppu.dev](https://heppu.dev), a voice agent platform built for European businesses and coding assistants.

## European hosting and defaults

- **EU-only AI models:** Managed voice models run only on Google Vertex AI in the EU and Microsoft Azure in the EU, with no fallback outside the EU. You can also connect your own Google Vertex AI EU or Azure OpenAI EU account (Sweden Central or France Central, Data Zone Standard).
- **Helsinki storage:** Studio, hosted MCP, and billing databases are hosted on Hetzner in Helsinki, Finland, with encrypted recovery backups in Falkenstein, Germany.
- **GDPR and EU AI Act controls:** New agents default to `eu_ai_act_gdpr_strict` with summary-only storage (no audio or transcripts stored). Your agent says exactly your opening line, and Studio advises you to say that it is an AI (EU AI Act Article 50). Workspace retention controls, a [DPA](https://heppu.dev/dpa), and [sub-processor disclosures](https://heppu.dev/subprocessors) are built in. These controls help you comply; your organization remains responsible for assessing whether its use is lawful.
- **European SIP trunks and phone numbers:** Connect a European SIP trunk to `studio.heppu.dev` (TLS with SRTP on port 5061, or UDP with RTP on port 5060), use your own Twilio account (IE1 for Ireland), or get a Finnish number through Heppu: send your company papers now, buying opens shortly. Calls cover the EU, EEA, UK, and Switzerland.
- **Transparent pricing:** Managed AI and telephony cost what Heppu pays plus 12%. New accounts start with €5 of free credit for browser tests only, with no card required.

## Hosted MCP vs CLI

This repository provides two ways to work with Heppu.dev from your coding assistant:

1. **Hosted MCP (`https://mcp.heppu.dev/mcp`):** Uses OAuth with dynamic client registration over Streamable HTTP. Lets an assistant list EU voice models, inspect workspace drafts, save an unpublished draft, check missing fields, and read browser test metrics. It cannot publish, place calls, generate audio, export call content, or spend credit.
2. **`heppu-dev` CLI and skills:** Runs the full lifecycle from your terminal, including creating, testing with simulated callers, publishing after confirmation, configuring webhooks, and connecting phone numbers or SIP trunks. Also runs as a local stdio MCP server (`heppu-dev mcp`).

## Quick install

### `heppu-dev` CLI

```sh
uv tool install https://heppu.dev/cli/heppu_dev-0.18.8-py3-none-any.whl
```

You can also use `pipx install` with the same URL, or run the single-file script with Python 3.11+:

```sh
curl -fsSLO https://heppu.dev/cli/heppu-dev.py && python3 heppu-dev.py status
```

### Claude Code

Add the hosted MCP server:

```sh
claude mcp add --transport http heppu https://mcp.heppu.dev/mcp
```

Install the `heppu-dev` CLI skill and the MIT-0 `customer-agent-prompting` skill:

```sh
mkdir -p ~/.claude/skills/heppu-dev && curl -fsSL https://heppu.dev/skill.md -o ~/.claude/skills/heppu-dev/SKILL.md
```

```sh
curl -fsSL --fail-early --create-dirs "https://heppu.dev/skills/customer-agent-prompting/{SKILL.md,heppu-dev.md,chat-instructions.md,reasons.md,LICENSE.txt,starter/instructions.md,starter/agent.json,starter/agent-with-tools.json,starter/tests.json,scripts/check_agent.py}" -o ~/.claude/skills/customer-agent-prompting/'#1'
```

For the Claude plugin package, see [`claude/`](claude/). For a JSON config snippet, see [`clients/claude-code.json`](clients/claude-code.json).

### Codex

Add the hosted MCP server:

```sh
codex mcp add heppu --url https://mcp.heppu.dev/mcp
```

Install both skills:

```sh
mkdir -p ~/.agents/skills/heppu-dev && curl -fsSL https://heppu.dev/skill.md -o ~/.agents/skills/heppu-dev/SKILL.md
```

```sh
curl -fsSL --fail-early --create-dirs "https://heppu.dev/skills/customer-agent-prompting/{SKILL.md,heppu-dev.md,chat-instructions.md,reasons.md,LICENSE.txt,starter/instructions.md,starter/agent.json,starter/agent-with-tools.json,starter/tests.json,scripts/check_agent.py}" -o ~/.agents/skills/customer-agent-prompting/'#1'
```

You can also merge [`clients/codex.toml`](clients/codex.toml) into `~/.codex/config.toml`.

### Cursor

Merge [`clients/cursor.json`](clients/cursor.json) into `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```sh
mkdir -p ~/.cursor && cp clients/cursor.json ~/.cursor/mcp.json
```

If `~/.cursor/mcp.json` already exists, merge only the `heppu` entry under `mcpServers`. The full Cursor plugin package (manifest, icon assets, MCP config, and skill) is in [`cursor/`](cursor/).

### Antigravity

Install the plugin from [`antigravity/`](antigravity/) (includes `plugin.json`, `mcp_config.json`, logo, and `skills/heppu-voice/SKILL.md`), or merge the `heppu` entry from [`clients/antigravity.json`](clients/antigravity.json) into your Antigravity MCP configuration.

### VS Code

Add the hosted MCP server from the terminal:

```sh
code --add-mcp '{"name":"heppu","type":"http","url":"https://mcp.heppu.dev/mcp"}'
```

Or copy [`clients/vscode.json`](clients/vscode.json) into `.vscode/mcp.json` (merging `servers.heppu` if the file already exists).

### Gemini CLI

Add the hosted MCP server:

```sh
gemini mcp add --transport http heppu https://mcp.heppu.dev/mcp
```

The Gemini extension root is in [`gemini/`](gemini/), and the standalone config snippet is in [`clients/gemini.json`](clients/gemini.json).

## Repository contents

| Path | Description |
| --- | --- |
| [`claude/`](claude/) | Claude plugin package (`.claude-plugin/plugin.json`, `.mcp.json`, icon, `heppu-voice` skill) |
| [`cursor/`](cursor/) | Cursor plugin package (`.cursor-plugin/plugin.json`, `mcp.json`, icons, `heppu-voice` skill) |
| [`gemini/`](gemini/) | Gemini CLI extension (`gemini-extension.json`) |
| [`antigravity/`](antigravity/) | Antigravity plugin (`plugin.json`, `mcp_config.json`, logo, `heppu-voice` skill) |
| [`portable/`](portable/) | Standards-based Agent Plugins package (`plugin.json`, `mcp.json`, `heppu-voice` skill) |
| [`clients/`](clients/) | Minimal MCP configuration snippets for Antigravity, Claude Code, Codex, Cursor, Gemini CLI, VS Code, and Windsurf |
| [`server.json`](server.json) | Official MCP Registry metadata for `dev.heppu/voice` |
| [`skills/heppu-dev/`](skills/heppu-dev/SKILL.md) | Skill for building, testing, and publishing voice agents with the `heppu-dev` CLI |
| [`skills/customer-agent-prompting/`](skills/customer-agent-prompting/SKILL.md) | MIT-0 prompting skill, voice and chat templates, starter agents, and `check_agent.py` |
| [`examples/`](examples/) | European starter templates for multilingual reception, EUR-capped refunds, and SIP trunks |

## Starter templates

See [`examples/`](examples/README.md) for three copy-ready templates:

- [`examples/nordic-multilingual-receptionist/`](examples/nordic-multilingual-receptionist/) — Finnish, Swedish, and English receptionist ready to test in the browser with no backend required.
- [`examples/order-lookup-eur-refund/`](examples/order-lookup-eur-refund/) — Order lookup and refund agent with platform-enforced confirmation, dependency, and EUR 100 per-order limits.
- [`examples/european-sip-trunk/`](examples/european-sip-trunk/) — TLS/SRTP SIP trunk configuration template for European carriers, contact centers, and PBXs.

## Links

- Documentation: [heppu.dev/docs](https://heppu.dev/docs) ([Markdown](https://heppu.dev/docs.md), [OpenAPI](https://heppu.dev/openapi.json))
- Hosted MCP setup: [studio.heppu.dev/connectors](https://studio.heppu.dev/connectors)
- Privacy, DPA, and sub-processors: [heppu.dev/privacy](https://heppu.dev/privacy), [heppu.dev/dpa](https://heppu.dev/dpa), [heppu.dev/subprocessors](https://heppu.dev/subprocessors)
- Support: [hello@heppu.dev](mailto:hello@heppu.dev)

## Licenses

- [`skills/customer-agent-prompting/`](skills/customer-agent-prompting/LICENSE.txt) is licensed under MIT No Attribution (MIT-0).
- Plugin manifests and icons in `claude/`, `cursor/`, `gemini/`, `antigravity/`, and `portable/` are Copyright Heppu AI Oy (Proprietary, as stated in each `plugin.json`).
