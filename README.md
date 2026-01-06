# Codex Review Plugin for Claude Code

Get external code reviews from [OpenAI Codex CLI](https://github.com/openai/codex) directly within Claude Code.

## Why?

Having a second AI review your plans and implementations catches blind spots and often leads to better results. This plugin makes it easy to get Codex's perspective without leaving your Claude Code workflow.

## Installation

### Option 1: Load directly (for development/testing)
```bash
claude --plugin-dir /path/to/claude-skill-codex-review
```

### Option 2: Add to settings
Add to your `~/.claude/settings.json`:
```json
{
  "pluginDirs": ["/path/to/claude-skill-codex-review"]
}
```

## Prerequisites

- [Codex CLI](https://github.com/openai/codex) installed and authenticated
- Run `codex` once to complete the login flow before using this plugin

## Usage

```
/codex-review
```

The command will:
1. **Gather context** - Detect what you're working on (active plan, git changes, or recent edits)
2. **Send to Codex** - Format a review request and call `codex exec`
3. **Present feedback** - Display Codex's suggestions
4. **Ask for approval** - Let you choose which suggestions to implement
5. **Implement changes** - Apply the selected improvements

## How It Works

This plugin provides a `/codex-review` command that instructs Claude to:
- Collect relevant context from your current session
- Invoke Codex CLI's non-interactive mode (`codex exec`)
- Parse and present the review feedback
- Optionally implement approved suggestions

## License

MIT
