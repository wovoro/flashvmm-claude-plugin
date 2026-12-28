---
description: List the sandbox's steps in this project, or put the project's files back to before one of them.
argument-hint: "[--last | --to N]"
disable-model-invocation: true
allowed-tools: Bash(flash agents undo *), PowerShell(flash agents undo *)
---

!`flash agents undo $ARGUMENTS`

Show the user the output above. If it is a list of steps, say that `/flashvmm:undo --to N` puts the project's files back to before step N, and `/flashvmm:undo --last` undoes the last one. Do not undo anything yourself.
