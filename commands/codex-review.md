---
name: codex-review
description: Get a review of the current plan or code from Codex CLI
---

# Codex Review Command

Get an external code review from Codex CLI and optionally implement the suggested changes.

## Instructions

When this command is invoked:

### 1. Gather Context

Determine what should be reviewed by checking (in order of priority):

1. **Active plan file** - If in plan mode, read the current plan file
2. **Git changes** - Run `git diff` and `git diff --staged` to see uncommitted changes
3. **Recent conversation context** - Identify code or plans discussed in the current session

Collect all relevant content into a coherent review request.

### 2. Format the Review Request

Create a prompt for Codex that includes the content to review:

```
You are reviewing code/plans created by another AI assistant. Provide constructive, actionable feedback.

## Content to Review

[INSERT GATHERED CONTEXT HERE]

## Review Focus

Please analyze and provide feedback on:
- Potential bugs or issues
- Security concerns
- Performance improvements
- Code structure and readability
- Missing edge cases
- Better alternative approaches

Format your response as a numbered list of specific, actionable suggestions.
```

### 3. Call Codex CLI

Execute the review using Codex CLI's non-interactive mode:

```bash
# For longer content, use stdin piping
cat << 'REVIEW_PROMPT' | codex exec -
[your formatted prompt here]
REVIEW_PROMPT
```

Capture the output from stdout.

### 4. Present Feedback

Display Codex's review to the user clearly, then use the AskUserQuestion tool to ask:

"Which of Codex's suggestions would you like me to implement?"

Provide options based on the numbered suggestions from Codex, plus an "All of them" option and a "None" option.

### 5. Implement Selected Changes

Based on the user's selection:
- If specific suggestions are selected, implement only those
- If "All" is selected, implement all suggestions
- If "None" is selected, end the command

For each implementation, explain what change is being made and why.

## Error Handling

- If Codex CLI is not installed, inform the user: "Codex CLI is not installed. Please install it from https://github.com/openai/codex"
- If Codex CLI is not authenticated, inform the user: "Please authenticate Codex CLI by running `codex` and following the login prompts"
- If there's no content to review, ask the user what they'd like reviewed
