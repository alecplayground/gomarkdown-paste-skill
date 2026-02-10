# gomarkdown-paste-skill

An [Agent Skill](https://agentskills.io) that creates markdown pastes on [gomarkdown.online](https://gomarkdown.online) and returns shareable URLs.

Works with Claude Code, Codex CLI, and any agent that supports the [SKILL.md specification](https://agentskills.io/specification).

## What it does

When activated, this skill teaches the agent to:

1. POST markdown content to the GoMarkdown API
2. Construct the full shareable URL from the response
3. Return the URL to the user

No API keys, no authentication, no dependencies beyond an HTTP client.

## Install

### Per-project (Claude Code)

```bash
cp -r skills/creating-gomarkdown-paste /path/to/your/project/.claude/skills/
```

### Global (all projects)

```bash
mkdir -p ~/.claude/skills
cp -r skills/creating-gomarkdown-paste ~/.claude/skills/
```

### From ClawHub

```bash
clawhub install creating-gomarkdown-paste
```

## API reference

The skill uses a single endpoint:

```
POST https://gomarkdown.online/api/paste
Content-Type: application/json

{"markdown": "# Your content here"}
```

Response (`201 Created`):
```json
{"id": "iB_vxKVwpG", "url": "/paste/iB_vxKVwpG"}
```

Full URL: `https://gomarkdown.online/paste/iB_vxKVwpG`

Constraints: 500KB max, no auth, no binary content.

Full API docs: [gomarkdown.online/api/docs](https://gomarkdown.online/api/docs)

## License

MIT
