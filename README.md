# FlashVMM for Claude Code

Runs Claude Code's shell commands in a FlashVMM sandbox VM, in the projects you choose.

You need Claude Code 2.1.295 or later: an older one runs a command when it cannot start the plugin's hook.

1. Install FlashVMM: https://flashvmm.com
2. In Claude Code:
   `/plugin marketplace add https://release.flashvmm.com/dist/flashvm/stable/claude/marketplace.json`
   `/plugin install flashvmm@flashvmm`
3. In a project, type `/flashvmm:on`.

| Command | What it does |
| :- | :- |
| `/flashvmm:on` | Shell commands in this project run in its sandbox VM |
| `/flashvmm:off` | They run on your computer again |
| `/flashvmm:lockdown` | The sandbox reaches only package registries, git hosts and the agents' own services (`--off` opens it) |
| `/flashvmm:undo` | Lists the sandbox's steps; `--to N` puts the project's files back to before step N |

FlashVMM is free for individual use. Companies, teams and hosted services need a commercial license. The license: https://flashvmm.com/legal/license

In a project that is on:

- Shell commands run without a permission prompt. The sandbox is the boundary.
- File tools reach the project folder only. They cannot change files that make Claude Code or git run things on your computer: `.claude` (settings, hooks, skills, agents), `.mcp.json` and `.git`.
- Commands in the VM cannot write those either, nor the scripts and hook folders your settings name, nor make links that lead out of the project.
- Git works as usual (commit, branch, push, clone). On your computer, not in the VM: hooks, submodules, worktrees, and switching to a branch that changes `.claude` or `.mcp.json` (git in the VM says "Permission denied" and leaves the old file). The same goes for cloning or unpacking something that brings its own `.claude` or `.mcp.json`. Bare repositories (`git clone --bare` or `--mirror`, which Swift packages use) and a clone from outside the project are refused inside it too, as is a git setting that could run a program.
- husky does not run in the VM: its hooks run when you commit on your computer.
- What Claude commits is ordinary project content: review it before you check it out, pull it or run it on your computer, as you would anybody's.
- Other MCP servers are refused, because they run on your computer.

In every other project the plugin changes nothing.

**Without FlashVMM the plugin does nothing.** Claude Code works as before, and says that it cannot find `flash`. After installing FlashVMM, restart Claude Code; if `/mcp` still shows the server as failed, reconnect it there (Claude Code waits 15 minutes before it tries a failed server again).

**A project that is on never runs unchecked.** While any project is on, `/flashvmm:on` keeps a hook in your Claude Code settings (`~/.claude/settings.json`) that blocks tool calls if FlashVMM stops answering, in every project. Turning the last project off removes it. Before you uninstall FlashVMM, run `flash agents remove`: it turns every project off and takes the hook out.

**Uninstalling the plugin** leaves projects on, sandboxed, and their VMs in place. Run `flash agents off` in a project to turn it off, and `flash agents stop` to remove the VMs.

What it runs is in `hooks/hooks.json`, `.mcp.json` and `skills/`. There is no other code here.
