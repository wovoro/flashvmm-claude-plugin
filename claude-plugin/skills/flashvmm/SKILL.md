---
description: How to work in this project's FlashVMM sandbox. Use when shell commands run in the FlashVMM sandbox, when a tool call is refused by it, or when the user wants to try several approaches at once, run something in a separate VM, or undo what commands did.
---

# Working in the FlashVMM sandbox

Call `mcp__plugin_flashvmm_flashvmm-sandbox__flash_status` to see whether the sandbox is on for this folder.

**Off:** nothing changes, and commands run on the user's computer. Only the user can turn it on: they type `/flashvmm:on`.

**No such tool, or `flash` is not found:** FlashVMM is not installed, and nothing is sandboxed. Tell the user to install it from https://flashvmm.com and restart Claude Code.

**On:**

- Shell commands run in a Linux VM as the user's account. The project folder is the same folder at the same path, and it is all the VM sees of the user's computer. On Windows the path in the VM looks like `/c/Users/...`.
- It is Linux whatever the user's computer is. PowerShell and macOS commands do not work in it, and macOS-only builds (Xcode, code signing) are not possible.
- Install what you need: the VM has the internet. It cannot reach the user's local network or their computer.
- Neither commands nor file tools can change what runs on the user's computer: `.claude` (settings, hooks, skills, agents), `.mcp.json`, git hooks, and git settings that name a program. "Permission denied" there is the sandbox. Links that lead out of the project are refused too. So are changes to scripts and hook folders the user's settings name. Submodules and worktrees are added on the user's computer. Before switching to a branch that changes `.claude` or `.mcp.json`, ask the user to do it: git in the VM would leave the old file, showing as modified; do not commit that.
- File tools work inside the project only. MCP servers other than this one are refused, because they run on the user's computer.
- If a call is refused, tell the user what you needed. Do not look for a way around it. They can turn the sandbox off with `/flashvmm:off`.

## Tools

All of these start with `mcp__plugin_flashvmm_flashvmm-sandbox__`:

- `try_approaches` forks the sandbox and tries several fixes at once, without touching the project. `keep_approach` brings the best one in, `discard_approaches` drops the rest.
- `undo_steps` lists the steps so far, or puts the project's files back to before one. Changes made with the file tools are not steps, so undo refuses to overwrite them unless the user agrees.
- `flash_cli` runs any `flash` command on VMs of your own, for example `["run", "--id", "db", "--nic", "nat", "--entry", "sleep 86400", "--detach"]`. The same works in the shell as `flash ...`.
- `flash_exec` runs a command in one of your VMs. `self` is the sandbox itself.

Your own VMs go away when the session ends.
