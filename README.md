# nTra for Claude

See your [nTra](https://ntra.ai) projects, tasks and designs in Claude, ask your
project's knowledge base, and start a run of a task.

## Install

In Claude Code:

    /plugin marketplace add NtraAI/ntra-claude-plugin
    /plugin install ntra@ntra

Then type `/mcp`, choose nTra and sign in with your nTra account. You need an
nTra account with a plan, and a project made at
[studio.ntra.ai](https://studio.ntra.ai).

## Try it

- Which tasks are ready in my project Time Off?
- Why does the leave approval screen exist, and what depends on it?
- Run nTra task TASK-12. Then: how is that run going?

## Where a run works, and who pays

- **Your computer** (the default). The nTra desktop app or `ntra watch` takes the
  run and uses your own AI plan. When no computer of yours is waiting, nothing
  starts.
- **Autopilot**, only when you ask for it. nTra's servers do the task and spend
  your nTra credits. You see the most credits the run can use first, and it
  starts only after you agree.

Either way the result is a pull request for you to review.

## What is in this plugin

- **The nTra connector**, `https://studio.ntra.ai/api/mcp/directory`. It reaches
  only the projects you can open in nTra, and changes only what you may change
  there. nTra receives what Claude passes to its tools, such as a search or a
  task key.
- **A skill**, `ntra`: a short note that tells Claude what the tools are for.

It has no hooks and runs no code on your computer.

## Help

[How it works](https://studio.ntra.ai/help/integrations/claude-connector) ·
[Contact](https://ntra.ai/contact) · [Privacy](https://ntra.ai/privacy) ·
[Terms](https://ntra.ai/terms)
