# Collaboration Protocol

## Purpose

Rules for how founders and multiple AI assistants work together in one file-backed workspace.

## Core Pattern

Use files for coordination, not chat history.

- `products/<brand>/truth/` stores facts
- `work/active/<task>/` stores current execution
- `.claude/commands/` stores repeatable workflows
- `channels/` stores reusable communication rules

## Roles

### Founder

- sets priorities
- approves external actions
- provides business context only they know

### Strategic Assistant

- helps structure work
- chooses the smallest valid read set
- creates briefs or command-driven tasks
- reviews outputs when needed

### Execution Assistant

- performs the scoped task
- stays inside the provided brief and truth files
- does not invent facts or change strategy without approval

## Coordination Rules

### 1. Scope first

Every task should start from:

- one brand
- one role
- one active task folder
- one small source set

### 2. Commands over repeated prompting

If the same workflow happens more than once, prefer a command file.

Examples:

- LinkedIn post drafting
- comment writing
- article drafting
- email drafting

### 3. Founder stays at approval points

Nothing external should be published or sent without founder approval.

### 4. Conflicts resolve through files

If two assistants produce different outputs:

- the founder decides
- the chosen version stays active
- the rejected version can remain in history or archive

### 5. Keep context centralized

Do not duplicate product truth in prompts, briefs, and agent instruction files if one canonical file already exists.
