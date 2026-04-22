# Git and Review Protocol

## Core Rule

Use git for history, review, and rollback.

The repo is the coordination layer. Files are the source of truth.

## Recommended Branch Strategy

- `main` for stable shared truth
- one short-lived branch per coherent workstream

Examples:

- `founder/linkedin-post-system`
- `codex/insight-article-command`
- `assistant/email-playbook`

## Branch Rules

### 1. Branch from latest main

Always start from the latest `main`.

### 2. Keep branches small

Do not combine unrelated work on one branch.

### 3. Creator merges

The creator of a branch should usually merge it after review.

### 4. Clean up after merge

Delete merged branches.

## Commit Strategy

Commit small logical units:

- one command
- one playbook
- one article draft
- one product truth update
- one brief or template update

Commit message format:

`<area>: <change>`

Examples:

- `commands: add email draft workflow`
- `channels: add linkedin playbook`
- `shared: add source map`

## Review Flow

1. finish a coherent unit of work
2. review the diff
3. check for truth duplication or stale references
4. merge only when the structure stays internally consistent

## Safety Rules

- do not force-reset unless you are certain
- do not overwrite product truth casually
- prefer moves and small edits over broad rewrites
