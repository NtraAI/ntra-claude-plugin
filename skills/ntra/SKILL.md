---
name: ntra
description: Work with nTra projects and tasks. Used when the user names nTra, an nTra task key such as TASK-12, or asks to run, find or explain an nTra task.
---
# nTra

The nTra connector in this plugin holds the user's nTra projects, tasks, designs
and project knowledge.

- **Find the project.** `list_projects` gives the `projectId` the other tools
  need. Task keys repeat across projects, so when several projects fit, the user
  says which one.
- **Read a task.** `get_task` gives its full spec and the tasks it depends on.
- **Ask why or where.** `atlas_query` searches the project's knowledge.
- **Run a task.** `run_task` starts a run that opens a pull request. It goes to
  the user's own computer by default and uses their own AI plan. When no computer
  is waiting for runs, nothing starts; the user can open the nTra desktop app or
  run `ntra watch`.
- **Autopilot** runs the task on nTra's servers and spends the user's nTra
  credits. It is for a user who asked for it. The first call names the most
  credits the run can use; the run starts after the user agrees to that number.
- **Follow a run.** `get_run` tells its state, pull request and credits used.
