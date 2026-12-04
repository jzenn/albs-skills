---
name: albs-system
description: >-
  House rules for working in the ALBS Labs system: Atlas tickets, the Intrawiki,
  Google Drive, user folders in repositories, the agent-node machine and JUPITER.
  Use when creating, editing, renaming or closing tickets, writing Intrawiki pages,
  saving work in progress, reading Drive documents, running heavy jobs, downloads
  or subagents on agent-node, or working on JUPITER.
---

# ALBS system

## Tickets

- Short title and description (work, todos, dependencies, acceptance), one line per bullet. Details go in the ticket notes, linked.
- No metadata, scheduling, branch names, SHAs or CLI output.
- Comments hold the history; the description holds the current state.
- Parents hold objective and acceptance only, at most two levels below a top-level ticket.
- New tickets go under a fitting parent if one exists.
- A renamed, merged or deleted ticket: change every mention of its key (branches, worktrees, folders, docs, code, tickets, wiki), then grep to confirm none remain.
- Stale tickets: fix them at once without asking.

## Intrawiki

- Durable research, written for a future reader, subject and purpose first.
- A survey ticket's content lives on its survey page, and tickets link to it.

## Other locations

- In-progress markdowns, scripts, technical details and the like: a user folder `user/USERNAME` on branch `USERNAME/dev` in the respective repository.
- Long-lived information belongs in tickets, the Intrawiki or Google Drive instead.
- Google Drive stores human-created data. Access it through the Atlas MCP and treat it as read-only.

## agent-node

- 30 GB RAM. `/tmp` is a 16 GB tmpfs that counts against it.
- All our agents share one 12 GB cap, and an OOM kill can kill a herdr or tmux pane.
- Past OOM kills came from parallel subagents, full pytest runs, dataset scripts and building every vision task.
- Run only one heavy subagent at a time, after checking `free -g`.
- Cap heavy commands: `systemd-run --user --scope -q -p MemoryMax=8G -p MemorySwapMax=0 <command>`
- Scratch goes in `~/.tmp/<ticket>-<name>`, not `/tmp`.
- The disk is only 300 GB. Before downloading or generating more than 1 GB, check `df -h /` and reuse an existing download. Ask first if it would push the disk past 80%.

## JUPITER

- JUPITER is read-only for agents: never write there. Load the `jupiter` skill before any work on it.
- Read the "Jupiter Guide" in Google Drive (through the Atlas MCP) and use it as context.
- Docs: https://apps.fz-juelich.de/jsc/hps/jupiter/
