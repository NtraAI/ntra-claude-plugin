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
- Add a task to Time Off: export the leave report as CSV.
- Which flows can I use? Run nTra task TASK-12 with the quick-fix flow. Then: how
  is that run going?

## Where a run works, and who pays

- **Your computer** (the default). The nTra desktop app or `ntra watch` takes the
  run and uses your own AI plan. When no computer of yours is waiting, nothing
  starts.
- **Autopilot**, only when you ask for it. nTra's servers do the task and spend
  your nTra credits. You see the most credits the run can use first, and it
  starts only after you agree.

Either way the result is a pull request for you to review.

## What it can change

Most tools only read. These tools change, send or delete something in your name:

- **Tasks:** add a task to the board. Move one to in progress, review or blocked,
  or close it with a reason. Link design screens to a task, or take them off.
- **Designs:** add, edit, move and **delete** parts of a canvas. Each change is
  saved at once and takes away the design's approval until you approve it again.
- **Project memory:** save a note. Everyone with access to the project can find it.
- **Runs:** start a run of a task. A run **sends code to the project's connected
  repository**: it pushes a branch and opens a pull request.
- **Credits:** an Autopilot run **spends your nTra credits**, up to the number
  you agreed to. The tools cannot buy credits or make a payment.

No tool in the connector merges a pull request, deletes a project or a task,
sends email or messages, or changes who has access.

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
