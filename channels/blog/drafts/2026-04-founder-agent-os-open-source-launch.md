# The Multi Agent Workspace

Most founders using AI today are not blocked by model quality.

They are blocked by workflow quality.

One day you use Claude for strategy.
Then you switch to CoWork for execution.
Then you open Codex because you need file edits.

Every switch costs context.

You re-explain the business.
You paste the same product truth again.
You rewrite the same instructions in slightly different words.
And after a few days, every tool knows a different version of your company.

That is not an AI problem.

It is an operating system problem.

## The real issue is not intelligence

Most founders do not need a more advanced model to get better output.

They need:

- one place for product truth
- one place for current work
- one place for reusable commands
- one system that stays readable when multiple tools are involved

That is why we built Multi Agent Workspace as a plain-file template.

Not another dashboard.
Not another workflow builder.
Not another black box.

Just markdown, folders, and command files that any serious AI assistant can read.

## Why this matters more for non-technical founders

If you are deeply technical, you can brute-force around bad workflow.

You can script more.
You can inspect more.
You can tolerate more chaos.

Most founders cannot and should not have to.

They need a system where:

- the truth is obvious
- the next task is visible
- the prompt surface is smaller
- switching tools does not break the work

That is exactly what this repo is designed to do.

## What changed for us

We stopped treating each AI tool like a separate workspace.

Instead, we made the repo the workspace.

The model becomes the interface.
The files become the memory.
The commands become the reusable behavior.

That changes the workflow completely.

Instead of saying:

"Help me write a post about AI operations and use what you know about my business."

you can say:

"Use the `linkedin-post` command. Read the active brief and the product truth only."

That is a much better operating pattern.

## What Multi Agent Workspace includes

The public template now has:

- thin `AGENTS.md` and `CLAUDE.md` files
- a shared operating file
- a shared source map
- command files for recurring founder tasks
- product truth folders
- channel playbooks for LinkedIn, articles, and email
- active work folders for scoped execution

This is the missing layer between casual prompting and fully custom software.

## The commands founders actually need

In practice, a lot of founder work repeats.

The highest-frequency workflows are:

- writing LinkedIn posts
- commenting on other people's posts
- drafting deep-dive articles
- writing and rewriting emails

That is why the first commands in this repo are:

- `linkedin-post`
- `linkedin-comments`
- `insight-article`
- `email-draft`

These are not glamorous.

They are just the work.

And when the work is repeatable, your AI stack becomes much more usable.

## Who this is for

This is for founders and builders who are:

- using multiple AI tools already
- tired of rebuilding context every session
- not interested in adopting another heavy platform
- willing to run their workflow on files they control

If that sounds familiar, this repo will probably feel more useful than another prompt library.

## Open source because the workflow matters

We decided to open-source the structure because the problem is common.

Too many people are getting value from AI in isolated moments, but not building a durable system around it.

The durable part matters more than the demo.

If you want to adapt this for your own company, start with:

- your founder context
- one product truth folder
- one active task folder
- one command you use repeatedly

You do not need to overbuild it.

You just need to stop scattering the same business context across every tool you use.

That is the whole point.
