# Give Claude Code its own computer

**Claude runs the commands, without asking you each time. If one goes wrong, you undo it.**

FlashVMM is a virtual machine engine that runs on your own machine, built for AI agents. It starts a real Linux computer in milliseconds, copies it while it runs, and rewinds it to an earlier moment.

This plugin gives one to Claude Code. Claude's shell commands run in there, with your project folder and nothing else of your disk. So you can let it work, and Claude can do things it could not do before: try five fixes at once, rehearse a risky change, or take a machine apart and put it back.

| | On a Mac |
| :- | -: |
| Start a computer | **17 ms** |
| Copy one while it runs, memory and all | **36 ms** |
| Rewind one to a checkpoint | **32 ms** |

## Get it running

**1. Install FlashVMM.**

macOS (Apple silicon) and Linux:

```sh
curl -fsSL https://flashvmm.com/install.sh | sudo bash
```

Windows, in PowerShell as Administrator:

```powershell
irm https://flashvmm.com/install.ps1 | iex
```

**2. Restart Claude Code and add the plugin.**

```
/plugin marketplace add https://release.flashvmm.com/dist/flashvm/stable/claude/marketplace.json
/plugin install flashvmm@flashvmm
```

**3. Turn it on in a project.**

```
/flashvmm:on
```

**4. Watch it work.** Ask Claude:

> Run `flash demo` and tell me what happened.

In a few seconds Claude starts a computer, saves its state, deletes a file, rewinds to get it back, copies the whole machine, compares the two, and puts one to sleep.

Free for individual use. Companies need a [commercial license](https://flashvmm.com/legal/license).

## What you can do with it

### Walk away while Claude works

> Upgrade every dependency, fix what breaks, and keep going until the tests pass.

No more approving `npm test` for the ninth time, or coming back to a prompt that has waited since you left. Shell commands run without asking, because they do not run on your computer.

### Undo the command you would have regretted

```
/flashvmm:undo
/flashvmm:undo --to 4
```

Claude ran `git reset --hard` over a day of work you never committed. Every command is a numbered step: pick one, and your project's files are back as they were before it. Uncommitted work too. `rm -rf` too.

### Stop guessing which fix is right

> This test is flaky and I can see three possible causes. Try a fix for each at the same time, and keep the one that passes 20 runs in a row.

Claude copies its whole computer, up to eight times, with everything it has installed and running. Each copy tries one fix. Your project is not touched until Claude brings in the winner, and that is one step you can undo.

### Run code you do not trust

> Run this install script in a separate VM. Show me every file it changed and everything it connected to: https://example.com/install.sh

The script gets a computer of its own. You get the list of files it added, changed and deleted, and every address it contacted. Then the computer is thrown away.

Your SSH keys, cloud logins and other projects are not in there to steal, and it cannot reach your local network. To close the internet too, except package registries, git hosts and AI services:

```
/flashvmm:lockdown
```

### Rehearse the change you cannot take back

> Make a VM, copy the project into it and checkpoint it. Run the migration there. If it breaks, rewind and try another way.

A checkpoint is the whole machine: memory, disk and running programs. A failed attempt costs Claude one rewind, not a new setup.

### See exactly what is different

> Fork that VM. Run the old generator in one copy and the new one in the other, and show me every file that differs.

Both copies start from the same instant, so what differs is what the generators did.

## Commands

| Command | What it does |
| :- | :- |
| `/flashvmm:on` | Shell commands in this project run in its own VM |
| `/flashvmm:off` | They run on your computer again |
| `/flashvmm:undo` | Lists the steps. `--last` undoes the last one, `--to N` goes back to before step N |
| `/flashvmm:lockdown` | Limits what the VM can reach. `--off` opens it again |

The rest you ask for in plain words. Claude has the tools to create, copy, checkpoint, rewind, compare, sleep and wake up to 16 VMs of its own. They go when the session ends.

## There is more in FlashVMM

The plugin is one way in. In your own terminal, the `flash` command also gives you:

- Pools of VMs that are already running, ready in about 2 ms on macOS and Linux x86
- One AI model on your GPU, shared by many VMs
- API keys that a VM can use but never see
- Snapshots you keep and start again later
- VMs across many machines, from one place
- An MCP server and a REST API for all of it

It runs on macOS, Linux and Windows, on Intel, AMD and ARM. `flash demo` in your terminal shows it all, and [flashvmm.com](https://flashvmm.com) explains it.

## Good to know

**It is Linux in there**, whatever your computer is. C and Rust are ready to use, and Claude installs Node, Python, Go and the rest. macOS-only builds (Xcode, code signing) and PowerShell commands do not work: leave those projects off. Packages in your project that were built for macOS or Windows, such as parts of `node_modules`, need installing again for Linux.

**What Claude can reach.** Everything in the project folder, including a `.env` you keep there, and Claude Code's own notes on the project. Claude Code itself still runs on your computer, with its file tools held to the project.

**What Claude cannot change.** Files that make Claude Code or git run things on your computer: `.claude`, `.mcp.json`, git hooks, git settings that name a program, and scripts your settings point to. Links that lead out of the project are refused.

**Other MCP servers are refused** in a project that is on, because they run on your computer.

**Git works**: commit, branch, push, clone. Git hooks, husky included, run only when you commit on your computer. Do these there too: submodules, worktrees, and switching to a branch that changes `.claude` or `.mcp.json`. Bare repositories, which Swift packages use, and clones from outside the project are refused.

**Undo covers files changed by commands**, in the last session. Edits made with Claude's file tools are not steps, and undo does not overwrite them unless you add `--force`. It cannot take back a push, or anything else that was sent.

**Review what Claude commits** before you run it on your computer, as you would anybody's code.

**It never falls back to your computer.** While any project is on, a hook in `~/.claude/settings.json` blocks tool calls, in every project, if FlashVMM stops answering. Turning the last project off removes it.

**Without FlashVMM installed the plugin does nothing.** Claude Code works as before and says that it cannot find `flash`. If `/mcp` still shows the server as failed after you install it, reconnect it there.

**To uninstall**, run `flash agents remove` first: it turns every project off and takes the hook out. Removing only the plugin leaves projects on and their VMs in place. `flash agents off` turns one off, and `flash agents stop` removes the VMs.

## Requirements

- Claude Code 2.1.295 or later. An older one runs a command when it cannot start the plugin's hook.
- macOS 15 or later on Apple silicon, Linux on x86_64 or arm64 with `/dev/kvm`, Windows 10 or 11 on x64, or Windows 11 on ARM.

Everything this plugin runs is in `hooks/hooks.json`, `.mcp.json` and `skills/`. There is no other code here.

The times are for the VM operation itself, measured on macOS. [All the numbers, on every platform](https://flashvmm.com/technology/facts).
