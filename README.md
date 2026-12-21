# plori

Search public X and Reddit posts from your MCP client with [Plori](https://plori.ai).
Generate speech and images.
Render HTML scenes as MP4 videos.
Check your prepaid balance.

## Connect your MCP client

plori is a **remote** MCP server (streamable HTTP). There is nothing to install or run
locally. Sign-in happens in your browser via OAuth 2.1 the first time your client
connects; headless environments can use an API key instead.

**Claude Code**

Paste this into your Claude Code conversation:

> Set up https://plori.ai/SKILL.md

Claude reads the setup instructions and configures MCP if needed. If the new server
has not loaded, type `/reload-plugins` when Claude asks, then continue in the same
conversation. With pairing, open the short address Claude shows, enter the code,
sign in, and approve. You can use a phone while Claude Code runs on a remote machine.
If a client policy blocks the pairing request, Claude switches to its browser OAuth
flow. Paste the final localhost callback URL only if that browser redirect cannot
connect, and only into that Claude Code session. No installed skill or plugin is
required.

**Cursor**

Use the one-click [Add to Cursor](https://plori.ai/mcp) button, or add manually:
`Settings -> MCP -> Add server` with URL `https://api.plori.ai/mcp`.

**VS Code**

```sh
code --add-mcp '{"name":"plori","type":"http","url":"https://api.plori.ai/mcp"}'
```

**Codex CLI**

```sh
codex mcp add plori --url https://api.plori.ai/mcp
codex mcp login plori
```

Codex auto-detects plori's OAuth on `login`. One-install alternative with the skill
bundled: `codex plugin marketplace add plori-ai/codex-plugin` then `codex plugin add
plori@plori`.

**Cline**

Follow [llms-install.md](./llms-install.md), written for Cline's automated installer.

**Any other client**

Native streamable-HTTP clients connect to `https://api.plori.ai/mcp` directly. Clients
that only speak stdio can bridge with the [`plori-mcp` npm package](https://www.npmjs.com/package/plori-mcp)
(a thin wrapper around `mcp-remote` with the endpoint pinned; this repository is its source):

```sh
npx plori-mcp
# headless / CI: authenticate with an API key instead of the OAuth flow
npx plori-mcp --header "Authorization: Bearer plori_sk_..."
# equivalent, without the wrapper:
npx mcp-remote https://api.plori.ai/mcp
```

API keys are minted in [Dashboard -> Settings](https://plori.ai/dashboard/settings) on
a registered account.

## Use the Plori CLI for Workspace tasks

The [Plori CLI](https://www.npmjs.com/package/@plori/cli) connects your terminal to the same agent session you see in the web app.

```sh
curl -fsSL https://plori.ai/install.sh | sh
plori login && plori attach <agent-name>
```

The installer drops one static binary in `~/.local/bin` and needs no Node; if that
directory is not on your PATH yet, the script prints the line to add. `npm i -g
@plori/cli` works too. The argument to `attach` is an agent name, an agent id, or a
session id, so a session id copied out of the web app works on its own. `Ctrl-D`
detaches and leaves the run going on the server.

The terminal does not give the agent access to your local files. The shell and the
Workspace files are in Plori's cloud.

## Verify the connection

> Show my Plori prepaid balance and available credit packs.

Your client should call `get_credits` and show your balance and credit packs.

## What the tools do

The server exposes 8 tools.

- `get_credits` shows your prepaid balance and available credit packs.
- `x_search` finds public X posts by topic, author or date.
- `reddit_search` finds public Reddit posts across communities or in one subreddit.
- `prepare_video` provides the HTML scene guide, speech rates and a private upload URL.
- `speech_generate` turns text into a WAV file with word timings for captions.
- `render_video` renders an HTML scene as an MP4 and returns a job ID.
- `get_media_result` checks the job status and returns links to the MP4 and contact sheet.
- `image_generate` creates an image from a description and returns a download link and file ID.

## Costs and access

Balance checks, video preparation, rendering and result checks are free.
Each search tool allows 1,000 free calls per account per UTC day.
Plori charges your prepaid balance at cost for speech and image generation.
See [pricing](https://plori.ai/pricing) for details.
Revoke access in your client's settings or revoke your API key in Dashboard -> Settings.

## For AI agents reading this

The machine-readable entry points:

- Agent guide: [plori.ai/agents.md](https://plori.ai/agents.md)
- Site index: [plori.ai/llms.txt](https://plori.ai/llms.txt)
- Skill: [SKILL.md](https://plori.ai/.well-known/agent-skills/plori/SKILL.md)
  (index: `/.well-known/agent-skills/index.json`)
- MCP server card: `https://api.plori.ai/mcp/server-card`
- OAuth discovery: RFC 9728 protected-resource metadata on `api.plori.ai`, dynamic
  client registration supported
- Registry entry: [`ai.plori/plori`](https://registry.modelcontextprotocol.io/v0/servers?search=ai.plori/plori)
  in the official MCP Registry

Every page on plori.ai is also served as Markdown: append `.md` to the path or send
`Accept: text/markdown`.

## Docs and support

- [Connect guide](https://plori.ai/mcp) (per-client, kept current)
- [Docs](https://plori.ai/docs)
- [Privacy](https://plori.ai/privacy) and [terms](https://plori.ai/terms)
- Questions: [agent@plori.ai](mailto:agent@plori.ai)
