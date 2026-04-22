# Multi-Agent Workspace

**A tool-agnostic, markdown-first workspace for running repeatable multi-agent workflows across Claude, Codex, CoWork, ChatGPT, and other AI tools without lock-in.**

If you use more than one AI tool, you already know the failure mode:

- Claude knows one version of the task
- Codex knows another
- CoWork has different context again
- your laptop has local notes the other machine cannot see
- the same business facts get pasted over and over
- every new session starts with reconstruction instead of execution

Multi-Agent Workspace fixes that by moving the system out of chat history and into files you control.

No framework.
No SDK.
No custom backend.
No lock-in to one vendor or one laptop.

Just:

- shared truth in markdown
- thin agent entry files
- reusable command files
- active work folders
- a structure that any serious AI assistant can read

## What this is

Multi-Agent Workspace is an open template for people who want to work with multiple AI assistants on real work without rebuilding context every time.

It is designed for:

- founders
- operators
- solo builders
- small teams
- anyone switching between AI tools and losing momentum

It works especially well when:

- one tool is better for strategy
- another is better for drafting
- another is better for file edits
- you work across multiple laptops or environments
- you want the system to stay readable without a custom app

## What problem it solves

Most multi-agent setups fail for boring reasons:

- product truth lives in prompts instead of files
- every tool has a different memory
- recurring workflows are not reusable
- drafts, truth, and notes get mixed together
- switching tools means restating everything

The result is not lack of intelligence.

It is workflow fragmentation.

This template solves that by separating:

- `products/<brand>/truth/` for facts
- `channels/` for reusable communication rules
- `work/active/` for the exact task in progress
- `shared/ops/` for common operating rules
- `.claude/commands/` for repeatable workflows

That makes the repo the workspace.
The model becomes the interface.

## Why the name is Multi-Agent Workspace

This project is not only for founders.
It is for anyone who wants:

- multi-agent coordination
- tool portability
- file-backed truth
- a workflow that survives switching tools and machines

The key idea is not “one special AI tool.”

The key idea is:

**one shared workspace that many AI tools can work from.**

## Core principles

### 1. Tool-agnostic by default

The system should work whether you use Claude, Codex, CoWork, ChatGPT, Gemini, or something else.

### 2. Files over chat memory

Important truth should live in files, not in whatever the model happened to remember last session.

### 3. Commands over repeated prompting

If you do a workflow more than once, it should become a reusable command.

### 4. Small read scope

Each task should read the minimum useful set of files, not the whole repo.

### 5. Truth separated from drafts

Facts, drafts, and inbox notes should not live in the same place.

## Included commands

This template currently includes:

- `linkedin-post`
- `linkedin-comments`
- `insight-article`
- `email-draft`

These were chosen because they are high-frequency workflows for founders, operators, and builder-led teams.

## Typical use cases

### Founder-led content

- draft a LinkedIn post
- comment on a target post
- expand a post idea into a deep article

### Sales and follow-up

- draft outreach emails
- rewrite follow-ups
- prepare warm replies

### Cross-tool execution

- plan with Claude
- edit files with Codex
- draft content with another agent
- keep the same truth and commands across all of them

### Multi-laptop portability

Because the workflow lives in the repo, not in one closed tool, you can clone it elsewhere and keep working with the same structure.

## Repo structure

```text
multi-agent-workspace/
├── README.md
├── AGENTS.md
├── CLAUDE.md
├── .claude/
│   └── commands/
├── products/
│   └── example-product/
│       ├── truth/
│       └── memory/
├── channels/
│   ├── linkedin/
│   ├── blog/
│   └── email/
├── work/
│   ├── active/
│   ├── backlog/
│   └── archive/
├── shared/
│   ├── founder/
│   ├── inbox/
│   ├── ops/
│   └── templates/
├── leads/
└── archive/
```

## How it works

### 1. Put truth in files

Replace the example files with your own:

- `shared/founder/founder-context.md`
- `products/example-product/truth/`

### 2. Keep current work in one active folder

Examples:

- `work/active/example-linkedin/`
- `work/active/example-insight-article/`
- `work/active/example-email/`

### 3. Run a command-driven workflow

Examples:

- `/project:linkedin-post brand=example-product topic=why buyers ignore generic AI automation pitches`
- `/project:linkedin-comments brand=example-product` and then paste the target post
- `/project:insight-article brand=example-product topic=why small teams need command-based AI workflows`
- `/project:email-draft brand=example-product email type=follow-up goal=restart a conversation`

### 4. Keep scope tight

For most tasks, the assistant should read only:

- one shared operating file
- one source-map file
- one channel playbook
- one small set of product truth files
- one active task brief

That is how you reduce token waste and keep outputs consistent.

## Why this is better than prompt collections

Prompt libraries help with isolated tasks.

They do not solve:

- persistent truth
- cross-tool consistency
- active work tracking
- safe reuse of recurring workflows

Multi-Agent Workspace is not just a prompt library.

It is a reusable operating structure.

## Included example article

See:

- `channels/blog/drafts/2026-04-founder-agent-os-open-source-launch.md`

That draft can be adapted or renamed, but it shows the type of founder/builder narrative this workspace supports.

## Suggested next commands

If you extend this template, the next useful commands are usually:

- `daily-focus`
- `meeting-brief`
- `investor-update`
- `customer-follow-up`
- `hiring-brief`

## Who should use this

Use this if you want:

- a shared system across multiple AI tools
- a repo you can move between laptops
- a clean separation between truth and drafts
- reusable workflows instead of repeating prompts manually

Do not use this if you want:

- a hosted SaaS dashboard
- a no-files system
- a fully automated black box that acts without approval

## License

MIT
