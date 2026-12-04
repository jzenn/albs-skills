---
name: jupiter
description: >-
  How to connect to and work with the JUPITER supercomputer (JSC) for ALBS Labs:
  SSH through the configured relay, strictly read-only. Use whenever a task touches
  JUPITER: checking Slurm jobs, reading logs, code, configs or outputs there,
  copying results from it, or any `ssh jupiter...` command.
---

# JUPITER

## The rule: JUPITER is READ-ONLY for agents

**NEVER, EVER WRITE ON JUPITER.** No exceptions, not even "small", "temporary" or "harmless" writes, and not when the user's task seems to need one.

Agents may only:

1. **Read** from JUPITER: list folders, read files, logs, code and configs, and copy files *from* JUPITER to a local machine.
2. **Run lightweight commands** to check jobs or code: Slurm status queries, `git` inspection, quick greps over a few files.

Everything else is forbidden. When a task needs a write, a job submission, a cancellation or anything heavy on JUPITER: **stop**, show the user the exact command, and let them run it themselves. Never work around this rule (no writing through another host, a script, a here-document, `ssh ... 'cmd > file'`, a remote editor or a Slurm job).

Why: JUPITER is shared and its accounts are project accounts, so a stray write, a deleted file or a heavy command on a login node hits other people's data, jobs and compute budget, and can't be undone.

## Connecting

Use only the hosts in `~/.ssh/config`. Never add your own host, user, key, port or jump options, and never edit the SSH config.

- `ssh jupiter '<command>'`: any login node, through the relay.
- `ssh jupiter-login01 '<command>'` to `jupiter-login08`: a specific login node (e.g. where a user's tmux session or a process lives).
- The connection is shared (`ControlMaster`, kept 10 minutes), so run commands one after another; don't open many connections in parallel.
- Always pass a single command string and use `-o BatchMode=yes` so a missing key fails instead of hanging on a prompt. Never start an interactive shell.
- If the connection fails (key, relay, timeout), report the error to the user. Don't try other hosts, users or keys.

## Allowed

Read-only and lightweight:

- Files: `ls`, `cat`, `head`, `tail`, `sed -n '<from>,<to>p'` for a range of lines, `wc`, `stat`, `file`, `grep` over specific files or a small folder, `find` limited by `-maxdepth`, `du -sh` on a small folder.
- Jobs: `squeue -u <user>` or `squeue -j <id>`, `sacct -j <id>`, `scontrol show job <id>`, `sinfo`, `sshare`, and reading job output files.
- Code: `git --no-optional-locks status`, `git log`, `git diff`, `git show`, `git branch -a`. (`--no-optional-locks` stops `git status` from refreshing the index, which is a write.)
- Copying *to* the local machine: `scp jupiter:<path> <local path>` or `rsync -a jupiter:<path> <local path>`. Check the size first (`du -sh`) and follow the local disk rules (on agent-node: check `df -h /`, ask before anything that would push the disk past 80%).

## Forbidden

Never run any of these on JUPITER, in any form:

- Creating, changing or deleting files: `>`, `>>`, `tee`, `touch`, `mkdir`, `rm`, `mv`, `cp`, `ln`, `chmod`, `chown`, `sed -i`, `truncate`, editors, `tar`/`unzip` extraction, writing a temporary file.
- Copying *to* JUPITER: `scp <local> jupiter:`, `rsync <local> jupiter:`, `sftp` puts.
- Git writes: `pull`, `fetch`, `checkout`, `switch`, `commit`, `stash`, `reset`, `clean`, `merge`, `rebase`, `add`, `push`, plain `git status` (use `--no-optional-locks`).
- Jobs: `sbatch`, `srun`, `salloc`, `scancel`, `scontrol update/hold/release/requeue`.
- Environments: `pip`/`uv`/`conda` installs, creating venvs, `module save`, changing dotfiles or crontabs.
- Heavy work on login nodes: running training, evaluation or data scripts, `python` beyond a one-line check, compiling, `find` or `du` over large trees (datasets, scratch, home of a project), `grep -r` over large folders, long-running or looping commands.
- Killing or signalling processes.

If you are unsure whether a command writes or is heavy, don't run it: ask the user.

## Documentation

- ALBS "Jupiter Guide" in Google Drive: search for it with the Atlas MCP (`drive_search`, then `drive_read`) and use it as context. If it can't be found, say so and ask the user for a link; don't guess its contents.
- JSC's JUPITER documentation: https://apps.fz-juelich.de/jsc/hps/jupiter/
- The "JUPITER datasets catalogue" sheet in Google Drive lists datasets already on JUPITER.
- Google Drive is read-only for agents (see the albs-system skill).
