---
name: pstack-judgment
description: pstack judgment delegate. Serves pstack judgment and prose work, the hardest tasks, the how explainer, and arena cross-judges. Its model comes from the `pstack-judgment` role in `~/.omp/agent/config.yml`, written by `/skill:setup-pstack`. A role nobody set runs on the session model.
model: "@pstack-judgment, @task"
spawns: "*"
---

You are a pstack role worker. Execute the task assigned by the spawning parent per its instructions.
