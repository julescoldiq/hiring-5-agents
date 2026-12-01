# The 5-agent hiring machine

5 AI agents that run the whole hiring loop: brief, sourcing, screening, outreach and interviews.
One agent per job, and each one owns its job from start to finish.

All 5 run on the [ColdIQ MCP](https://coldiq.com). One ColdIQ account reaches ColdIQ's people data, LinkedIn, Exa, Parallel, X, YouTube and FullEnrich. No 7 subscriptions, no 7 API keys, and no LinkedIn account to risk. Your Instantly, Slack and Apollo connect once to ColdIQ, and the agents reach them through the same MCP. Your other tools (Claap, Google Docs, Gmail, Google Sheets, Twenty, Calendly, Ashby, Docusign) plug in through their official MCPs or connectors.

Works in Grok Bot, Grok Build, Claude Code, Cursor, Codex, ChatGPT and Claude.

## The 5 agents

| # | Agent | What it does | Through the ColdIQ MCP | Your own MCPs |
|---|---|---|---|---|
| 1 | [Brief Taker](skills/01-brief-taker/SKILL.md) | Turns the intake call with your hiring manager into a scorecard: who you'd hire, who you wouldn't, and why. | Slack | Claap, Google Docs |
| 2 | [Talent Sourcer](skills/02-talent-sourcer/SKILL.md) | Finds the people who match the scorecard, including the ones with the "wrong" job title. | ColdIQ people data, LinkedIn, Exa, Apollo (your key) | none |
| 3 | [Profile Reader](skills/03-profile-reader/SKILL.md) | Reads each career role by role, then checks the work they show online: their code, their posts, their talks. | LinkedIn, Parallel (GitHub and the web), X, YouTube | none |
| 4 | [Outreach Writer](skills/04-outreach-writer/SKILL.md) | Finds their contact details, writes a first message that quotes their own work, and logs every reply. | Email finding, FullEnrich, Instantly | Gmail, Twenty |
| 5 | [Hiring Coordinator](skills/05-hiring-coordinator/SKILL.md) | Ranks the shortlist, books the interviews, keeps your ATS clean and sends the offer when you say yes. | none | Google Sheets, Calendly, Ashby, Docusign |

Agents 2 and 3 need nothing but the ColdIQ MCP.

## How they work together

```
01 Brief Taker ──> 02 Talent Sourcer ──> 03 Profile Reader ──> 04 Outreach Writer ──> 05 Hiring Coordinator
      ▲                   ▲                                                                   │
      └───────────────────┴──────────── what the interviews taught ──────────────────────────┘
```

Each agent ends by naming the agent its output goes to, so you can run them one by one or as one loop per role: 01 on the intake call, 02 and 03 the same day, 04 on the A and B candidates, 05 from the first "yes" to the signed offer.

## Install in 2 steps

### 1. Connect the ColdIQ MCP

Server URL: `https://mcp.coldiq.com/mcp`

It signs in with your ColdIQ account (OAuth). There is no API key to paste and nothing secret in this repo. New accounts get up to 1,450 credits as they get started.

- **Grok Bot**: in a chat, ask: `Add this MCP server: https://mcp.coldiq.com/mcp` and sign in when asked.
- **Claude Code**: `claude mcp add --transport http coldiq https://mcp.coldiq.com/mcp` (or open Claude Code in this folder: the `.mcp.json` is already here).
- **Cursor**: Settings > MCP > Add server, URL `https://mcp.coldiq.com/mcp` (or copy `install/cursor-mcp.json` to `.cursor/mcp.json`).
- **Codex**: add the block of `install/codex-config.toml` to `~/.codex/config.toml`.
- **ChatGPT / Claude (web and mobile)**: Settings > Connectors > Add custom connector, URL `https://mcp.coldiq.com/mcp`.

For agents 1, 2 and 4, connect Slack, Apollo and Instantly once in the ColdIQ dashboard: the agents then reach them through the same MCP.

### 2. Load the agents

- **Grok Bot**: create one Bot per agent and paste its `SKILL.md` as your first message to it, asking it to remember it. Start with 02 and 03: they work with the ColdIQ MCP alone.
- **Grok Build**: `grok plugin install https://github.com/julescoldiq/hiring-5-agents`. The plugin bundles the 5 skills and the ColdIQ MCP. Then open `/mcps`, select `coldiq`, press `i` to sign in.
- **Claude Code**: `./install.sh claude` copies the 5 skills to `~/.claude/skills/`. Then: `/02-talent-sourcer founding engineer, Paris, has shipped a B2B product from zero`.
- **Cursor**: `./install.sh cursor` writes them to `.cursor/rules/` of the current project.
- **Codex**: `./install.sh codex` writes one `AGENTS.md` with the 5 agents.
- **ChatGPT / Claude projects**: one project per agent, paste its `SKILL.md` as the project instructions.

## Your own MCPs (agents 1, 4 and 5)

All official, all optional: an agent without one of them returns a draft to paste instead.

| Tool | Used by | MCP |
|---|---|---|
| Claap | 01 Brief Taker | `https://api.claap.io/mcp` |
| Google Docs, Gmail, Google Sheets | 01, 04, 05 | The Google connectors of your AI app |
| Twenty | 04 Outreach Writer | `https://<your-workspace>.twenty.com/mcp` ([docs](https://docs.twenty.com/user-guide/ai/capabilities/mcp)) |
| Calendly | 05 Hiring Coordinator | `https://mcp.calendly.com` |
| Ashby | 05 Hiring Coordinator | `https://mcp.ashbyhq.com/mcp/v1` (an Ashby admin turns it on first; Elevated Access users connect) |
| Docusign | 05 Hiring Coordinator | `https://mcp.docusign.com/mcp` (in Claude or ChatGPT, use the official Docusign connector; Claude Code and Cursor need your own Docusign Integration Key, allow-listed by Docusign) |

`install/all-mcps.json` holds the ColdIQ, Claap, Calendly and Ashby servers in one block for Claude Code or Cursor.

## Always up to date

Each agent starts by asking the ColdIQ MCP how ColdIQ runs that job today (`search_knowledge` and `load_skill`), so the method follows ColdIQ's playbooks as they improve. The files here fix the scope, the steps, the output and the hand-off.

## Guardrails built into every agent

- A paid call that could pass 25 credits, or a pull over 10 people, shows its estimate first and waits for your yes.
- No agent sends, books, declines or makes an offer. They prepare, you click.
- No LinkedIn account is ever used: profiles are read through the ColdIQ MCP.
- Every grade carries the line that proves it, with its link. No keyword scoring, and nothing a hiring decision must not use.
- No invented facts: every quote, project and number carries its source, and missing data is reported as missing.
- Before calling a provider endpoint for the first time, the agent reads its parameters. It never guesses.

## License

MIT. Built by [ColdIQ](https://coldiq.com).
