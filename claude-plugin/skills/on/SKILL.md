---
description: Turn the FlashVMM sandbox on for this project.
disable-model-invocation: true
allowed-tools: Bash(flash agents on --yes), PowerShell(flash agents on --yes)
---

!`flash agents on --yes`

Tell the user in one or two sentences what the output above says. If it worked, also say: from now on shell commands in this project run in its sandbox VM without asking for permission, because the sandbox is the boundary. `/flashvmm:off` undoes it.
