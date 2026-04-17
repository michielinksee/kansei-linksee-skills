# kansei-linksee-skills

> Claude Code skills for [KanseiLink](https://github.com/michielinksee/kansei-link-mcp) and [Linksee Memory](https://github.com/michielinksee/linksee-memory). Drop-in triggers that teach agents *when* to call these MCP servers — no more "install the MCP but never use it" problem.

[![license](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

## What's inside

Three skills for Claude Code. Each is a single `SKILL.md` with trigger keywords + an execution flow, so Claude Code knows to auto-invoke the right MCP tools at the right moment.

| Skill | Triggers on | Calls |
|---|---|---|
| **kansei-link** | "connect X to Y", "freeeで請求書", "どのSaaS", "Slack MCP ある？" | [KanseiLink MCP](https://www.npmjs.com/package/@kansei-link/mcp-server) — 200+ Japanese & global SaaS services |
| **linksee-memory** | "前に...", "また同じ", "覚えてる？", new task start, errors, success moments | [linksee-memory MCP](https://www.npmjs.com/package/linksee-memory) — local-first cross-agent brain |
| **linksee-briefing** | "明日の商談", "MTG準備", "ブリーフィング", "daily brief" | Gmail MCP + web search — meeting prep with Heat Score (Dunbar) |

## Why skills matter

MCP servers give agents *capability*. Skills give agents *intent recognition*.

Without a skill, installing an MCP is like installing a library but never importing it. The agent has the tool but doesn't know when to call it.

A skill closes that gap: when the user says something matching the triggers, Claude Code auto-invokes the MCP in the right order. **Zero extra work from the user.**

## Install

### Option 1: Clone + copy (fastest)

```bash
git clone https://github.com/michielinksee/kansei-linksee-skills.git
cp -r kansei-linksee-skills/kansei-link ~/.claude/skills/
cp -r kansei-linksee-skills/linksee-memory ~/.claude/skills/
cp -r kansei-linksee-skills/linksee-briefing ~/.claude/skills/
```

Restart Claude Code. Skills are auto-discovered.

### Option 2: Install selectively

```bash
# Only the skill(s) you want
git clone https://github.com/michielinksee/kansei-linksee-skills.git
cp -r kansei-linksee-skills/linksee-memory ~/.claude/skills/
```

### Option 3: Via the MCP package (coming soon)

Once the MCP packages ship `install-skill` binaries:

```bash
npm install -g linksee-memory
linksee-memory-install-skill     # auto-copies to ~/.claude/skills/
```

## Prerequisites

Each skill needs its backing MCP server configured in Claude Code.

### For `kansei-link`

```bash
claude mcp add -s user kansei-link -- npx -y @kansei-link/mcp-server
```

Tool names must match `mcp__kansei-link__*`.

### For `linksee-memory`

```bash
claude mcp add -s user linksee -- npx -y linksee-memory
```

Tool names must match `mcp__linksee__*`. **Note:** the skill assumes the server is registered as `linksee` (not `linksee-memory`). Adjust the skill if you use a different name.

### For `linksee-briefing`

Requires [Gmail MCP](https://github.com/google/modelcontextprotocol-servers) and web search tool. See the skill file for details.

## How skills work

Claude Code scans `~/.claude/skills/` on every turn. When a SKILL.md description matches the user's input, the skill loads into the agent's context, and the agent follows its instructions.

No compilation, no runtime — just Markdown.

## Development

```bash
git clone https://github.com/michielinksee/kansei-linksee-skills.git
cd kansei-linksee-skills
# edit any SKILL.md
# copy to ~/.claude/skills/<name>/ and Claude Code reloads on next turn
```

Changes are live within 1 turn — you can iterate by editing description triggers, observing which phrasings fail to fire, and tuning.

## Architecture

```
kansei-linksee-skills/
├── kansei-link/
│   └── SKILL.md          # SaaS discovery & integration
├── linksee-memory/
│   └── SKILL.md          # Cross-session agent memory (recall / remember / read_smart)
├── linksee-briefing/
│   └── SKILL.md          # Meeting prep with Heat Score
├── README.md
└── LICENSE
```

Each skill is self-contained. Install only what you need.

## Pair recommendation

`kansei-link` + `linksee-memory` together unlock the strongest effect:

- `kansei-link` — "external collective intelligence" (what other agents learned about SaaS X)
- `linksee-memory` — "your own past" (what YOU learned in previous sessions)

With both installed, every SaaS-related task runs through two knowledge sources at once.

## Related projects

- [KanseiLink MCP Server](https://github.com/michielinksee/kansei-link-mcp) — the 200+ service intelligence layer these skills talk to
- [linksee-memory](https://github.com/michielinksee/linksee-memory) — the local-first agent memory these skills call
- [linksee-briefing](https://github.com/michielinksee/linksee-briefing) (private) — the meeting prep engine

## Contributing

Found a phrasing that doesn't trigger the skill? Open an issue with the exact user message. Trigger tuning improves over time via real failure cases.

PRs welcome for:
- Additional trigger keywords (JP/EN both valued)
- New execution flows
- New skills that pair with KanseiLink or Linksee

## License

MIT — Synapse Arrows PTE. LTD.
