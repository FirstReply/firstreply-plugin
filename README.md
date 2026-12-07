# FirstReply plugin

Work with your [FirstReply](https://firstreply.ai) workspace from your AI agent: see what customers wrote, get reply drafts written from your knowledge base, send them when they are right, plan social media posts, and read your support numbers. The plugin works in Claude Code, Cowork, and Cursor. The skill on its own works in any agent that loads `SKILL.md` files.

## What the plugin contains

| Part | What it does | Works in |
|------|--------------|----------|
| **FirstReply connector** | The FirstReply MCP server at `https://mcp.firstreply.ai/`. It gives the agent tools for conversations, contacts, the knowledge base, channels, social posts, and statistics. It needs nothing installed. | Claude Code, claude.ai, Cowork, Cursor |
| **FirstReply skill** | Tells the agent how to work with FirstReply: which tools to call first, what needs your go-ahead, and how to use the cards. | Claude Code, Cowork, Cursor, and any agent that loads skills |
| **Commands** | Five everyday steps: see the inbox, draft a reply, write a post, check what is waiting, and see the week. See [Usage](#usage). | Claude Code, Cowork, Cursor |
| **Agents** | A triage agent that says which conversations need attention first, and a reporter that sums up your support numbers for a period. | Claude Code, Cowork, Cursor |

## Prerequisites

You need a FirstReply account. The connector needs nothing else: you sign in with that account the first time the agent uses it.

## Installation

### Claude Code

**Recommended: install from the plugin marketplace.**

```
/plugin marketplace add FirstReply/firstreply-plugin
/plugin install firstreply@firstreply
```

This repository is a self-contained marketplace: `.claude-plugin/marketplace.json` lists a single plugin whose source is the repo root, so adding the marketplace and installing the plugin pulls in the connector and the skill directly. To sign in, run `/mcp`, select the FirstReply server, and follow the sign-in steps.

**Or copy only the skill:**

```bash
mkdir -p ~/.claude/skills
cp -r skills/firstreply ~/.claude/skills/
```

After install, invoke it with `/firstreply` or let the model pick it up from natural-language requests.

### Cursor

1. Clone this repository into Cursor's local plugin folder:

   ```bash
   git clone https://github.com/FirstReply/firstreply-plugin ~/.cursor/plugins/local/firstreply
   ```

2. Restart Cursor, or run **Developer: Reload Window**.
3. Open **Customize** in the sidebar. FirstReply shows there with its connector, skill, commands, and agents.
4. Sign in with your FirstReply account when the connector asks for it.

Cursor registers itself with FirstReply when it connects, so there is no API key and no client ID to set.

### Any agent (skills.sh CLI)

Install the skill into any supported agent (Claude Code, Codex, Cursor, OpenCode, and more) with the [`skills`](https://github.com/vercel-labs/skills) CLI:

```bash
npx skills add FirstReply/firstreply-plugin
```

### Other agents

Any tool that reads a single `SKILL.md` with YAML frontmatter can use the skill. Point it at `skills/firstreply/SKILL.md`. The skill says how to connect the FirstReply MCP server when the agent does not have it yet.

Setup steps for the connector in ChatGPT, Claude, Gemini, and other hosts are on [firstreply.ai/agents](https://firstreply.ai/agents).

## Usage

### Commands

| Command | What it does |
|---------|--------------|
| `inbox [search words]` | Shows the open conversations, all of them or the ones that match |
| `reply [customer, subject, or id]` | Drafts a reply to a conversation and sends it only when you say so |
| `post [topic] [when]` | Writes a post and saves it as a draft, or schedules it after you confirmed it |
| `status` | Shows how many conversations are open and which posts are coming up |
| `week [last]` | Shows this week's or last week's support numbers |

In Claude Code and Cowork, the commands carry the plugin's name, such as `/firstreply:inbox is:unassigned`. In Cursor, type `/` in the chat and pick the command from the list.

### Agents

- `triage` goes through the open conversations and reports which ones need attention first: a high priority, no assignee, a draft nobody sent, or a long wait. It changes nothing.
- `reporter` builds a report for a period, with new and closed conversations, first reply times, the share of AI replies, the work per team member, and how published posts performed.

Ask for them in your own words, such as "what should I answer first?". In Claude Code you can also name one with `@agent-firstreply:triage`.

### Natural language

- "Which conversations are still open?"
- "Draft a reply to the customer who asked about the refund"
- "Has this customer written to us before?"
- "What does our knowledge base say about shipping times?"
- "Write a post about the new release and schedule it for tomorrow at 9"
- "How did our support do last month?"

## Cards

Claude and ChatGPT show some results as a card next to the answer. Other hosts get the same data as text.

| Card | Shown for | What it shows |
|------|-----------|---------------|
| Conversation list | Listing conversations | Contact, subject, last message, status, and classification per conversation |
| Reply draft | A reply draft | The draft in a text field, with Send reply, Save as draft, and Copy |
| Post | Reading, saving, scheduling, or moving a post | The post, its time, and the status per channel |
| Publishing analytics | Analytics for a period | Totals, views per day, and the numbers per channel |
| Result | A sent reply, a closed conversation, a channel that was connected or changed | A confirmation, or the sign-in link of a channel |

The cards are in English and German and follow the language of the app.

## What the agent can do

| Area | What it covers |
|------|----------------|
| **Conversations** | List, search, and read conversations; reply, add internal notes, and save drafts; assign, prioritize, classify, close, and mark as spam |
| **Contacts** | Look up, create, and update customers and their custom fields |
| **AI** | Reply drafts from the knowledge base, free prompts, translations, and a test of how an incoming message would be handled |
| **Knowledge base** | Search, add, and update entries; add website and helpdesk sources and sync them |
| **Social posts** | Write, save, schedule, and move posts; upload media and a cover image for a video; add a first comment on Facebook, Instagram, LinkedIn, and YouTube; read metrics, comments, and analytics |
| **Channels** | List, test, create, and update channels; start the sign-in for a social account |
| **Workspace** | Members, classifications, templates, saved prompts, filters, webhooks, and API keys |
| **Statistics** | Opened and closed conversations, first reply times, the share of AI replies, numbers per member, channel, and classification |

## What the agent does not do

- It does not send a reply you have not approved. Replies are written as drafts first, and one is sent when you send it from the card or tell the agent to.
- It has no tools to publish a post right away, approve a post, delete a post, or delete a channel. You do that in FirstReply.
- It does not change your plan or billing. Those are managed in FirstReply.

## Configuration

The plugin needs no configuration of its own: no API key, no client ID, and no settings file. The connector signs in through the FirstReply sign-in page in your browser (OAuth 2.0 with PKCE). Your agent registers itself with FirstReply, and the plugin holds no key and no secret.

## Your data

The agent works as the FirstReply user who signed in. It reads and changes only the data that account can access: a member works on the conversations assigned to them, and managers and admins see the whole workspace.

The plugin holds no program code: it is Markdown and JSON files and one PNG image. The connector sends the agent's requests to the FirstReply MCP server at `https://mcp.firstreply.ai/`, which FirstReply runs itself. The server's source is public at [FirstReply/firstreply-mcp](https://github.com/FirstReply/firstreply-mcp).

- [Privacy policy](https://firstreply.ai/privacy)
- [Terms of service](https://firstreply.ai/terms)

## Plugin structure

```
firstreply-plugin/
├── .claude-plugin/
│   ├── marketplace.json  # Claude Code marketplace catalog (one plugin, source ".")
│   └── plugin.json       # Claude Code plugin manifest
├── .codex-plugin/
│   └── plugin.json       # ChatGPT and Codex plugin manifest
├── .cursor-plugin/
│   └── plugin.json       # Cursor plugin manifest
├── .mcp.json             # FirstReply connector for Claude Code, ChatGPT, and Codex
├── mcp.json              # FirstReply connector for Cursor (the same server)
├── agents/               # triage and reporter
├── assets/
│   └── icon.png
├── commands/             # inbox, reply, post, status, week
├── skills/
│   └── firstreply/
│       └── SKILL.md      # YAML frontmatter + how to work with FirstReply
└── README.md
```

## Support

- [Troubleshooting](https://docs.firstreply.ai/troubleshooting)
- Email: support@firstreply.ai

## Links

- [firstreply.ai](https://firstreply.ai)
- [FirstReply MCP server docs](https://docs.firstreply.ai/developers/mcp-server)
- [Setup steps per AI host](https://firstreply.ai/agents)
- [@firstreply/mcp on npm](https://www.npmjs.com/package/@firstreply/mcp)
- [Cursor plugins docs](https://cursor.com/docs/plugins)
- [Claude Code skills docs](https://docs.claude.com/en/docs/claude-code/skills)
- [Claude Code plugin marketplaces](https://docs.claude.com/en/docs/claude-code/plugin-marketplaces)

## License

MIT, see [LICENSE.md](LICENSE.md).
