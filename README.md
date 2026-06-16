# vio-uxr-pi-evidence

Claude Code skill for Vio PMs. Retrieves and synthesizes UXR findings for the Supporting Evidence section of a PI doc.

## Usage

```
/uxr-pi-evidence [problem statement]
```

Paste your problem statement after the command. The skill will return up to 5 UXR findings, ranked by relevance to your stated user problem, formatted and ready to copy into Notion.

## Requirements

- Claude Code with Notion MCP connected (needs access to the Vio UXR archive)

## Setup

Clone this repo and open it in Claude Code. The `.claude/commands/` directory is auto-discovered — no additional setup needed.
