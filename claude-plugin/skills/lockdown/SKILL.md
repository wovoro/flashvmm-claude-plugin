---
description: Limit this project's sandbox to package registries, git hosts and the agents' own services. With --off, open it to the internet again.
argument-hint: "[--off]"
disable-model-invocation: true
allowed-tools: Bash(flash agents lockdown --yes *), PowerShell(flash agents lockdown --yes *)
---

!`flash agents lockdown --yes $ARGUMENTS`

Tell the user in one sentence what the output above says.
