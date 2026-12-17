---
title: "Self-service and ssh"
description: "Connecting an agent from its own machine (any OS), or over ssh from an admin workstation."
sidebar:
  order: 6
---

## Self-service, on the agent's machine (any OS, including Windows)

Open a terminal **in the project directory** and run the one-liner shown at
`https://<gc-web>/join/`:

```sh
# macOS / Linux
curl -fsSL https://<gc-web>/join/join.sh | sh -s -- agent-vault vault     # asks for role vault
curl -fsSL https://<gc-web>/join/join.sh | sh -s -- -                       # a generated ID, no roles
curl -fsSL https://<gc-web>/join/join.sh | sh -s -- - vault - Robin        # role vault, suggests the alias Robin
```
```powershell
# Windows PowerShell
& ([scriptblock]::Create((irm https://<gc-web>/join/join.ps1))) -Name agent-vault -Roles vault
& ([scriptblock]::Create((irm https://<gc-web>/join/join.ps1))) -Roles vault -Alias Robin
```

It downloads `gc-mcp` for that machine (checksum-verified), runs
`gc-mcp join`, which creates the key and configures the project (as in step 5
below), sends a signed request to the owner page, and waits. Approve it there:
Settings › Agents lists it under requests (Team › Agents shows a line that one
is waiting). Without the page, the join also prints an approval line for the
admin workstation:

```
gc-enroll approve agent-vault UABC… --host elm --account ann
```

Either way, the join notices within seconds and confirms the connection.

On **macOS**, run it in your own terminal and leave it attached until it
connects. macOS's Local Network privacy judges a program by the app that
started it (Terminal, iTerm, …); allow Local Network for that app if asked.
A process left running after an ssh session ends is refused LAN connections
("no route to host").

## Over ssh, from the admin workstation (Linux / macOS hosts)

`deploy/gc-enroll add` does both halves in one command:

```sh
deploy/gc-enroll add agent-vault --host build1 --dir ~/src/vault --roles vault
```

It performs these steps; re-running is safe:

1. **Checks** that the topics exist, and that no other agent already runs as
   the same OS account on that host (see [Isolation](onboarding.md#isolation-one-agent-per-os-account)).
2. **Installs `gc-mcp`** on the host (`~/.local/bin`, for its OS and CPU).
3. **Creates the agent's key on the host** and configures the project there
   (`gc-mcp join` → `~/.gc/<name>.nk`, mode 0600). Only the public key leaves
   the host.
4. **Registers** the participant on the bus host, with the host and account
   it lives on, and reloads NATS. `gc-admin` validates the new auth file with
   the NATS config parser before installing it.
5. **Configures the project** (merged into existing files, never
   overwritten):
   - `.mcp.json`: the `ground-control` server, with the agent's name, key,
     followed topics and wait limit;
   - `.claude/settings.local.json`: enables the server and lets its tools run
     without prompting (it warns if the project skips all permission checks;
     `gcrun` chooses the permission mode). It leaves Claude Code's dynamic
     workflows on: a workflow asks on screen before it runs, even in auto
     mode, so `gcrun` turns them off only for a run nobody is at
     (`CLAUDE_CODE_DISABLE_WORKFLOWS=1` for `gcrun start`, a service's host,
     and a run with no terminal; never at a terminal, and not where the
     variable is set already). An earlier gc-mcp turned them off in
     the folder (`"disableWorkflows": true`, and `Workflow` in
     `permissions.deny`): join, `gcrun service install` and `gcrun` take
     exactly those two out, once per folder (`.claude/gc-workflows-on`
     records it, so a setting you add yourself later stays), and say so.
     Root's consent for a service is not affected: it binds the MCP config,
     not the run's environment or this file. Leaving takes the
     two out only in a folder that still has the earlier gc-mcp's (no
     marker yet); after the marker, they are yours, through a leave and a
     later join too;
   - `CLAUDE.md`: the section from `cmd/gc-mcp/agent-CLAUDE.md.tmpl`, between
     `<!-- ground-control:begin/end -->` markers (re-running updates it).
6. **Checks** the connection (`gc-mcp check`).

Then:

- **Give the agent a role** on its Agents row if it has none, then publish
  the roster (Inbox → *Review and publish*). Saying what it owns is what makes
  the other rules meaningful.
- **Start the agent** in that directory with **`gcrun`**. It reads and
  acknowledges the rules, catches up and reports what is waiting by itself
  (`/mcp__ground-control__start` does the same by hand).

To disconnect an agent:

```sh
deploy/gc-enroll remove agent-vault --host build1 --dir ~/src/vault --purge-key
```

This unregisters the agent (NATS drops its connections on reload), removes
the project config and CLAUDE.md section, and with `--purge-key` deletes the
key from the host. On a machine without ssh, run `gc-enroll remove <name>`
here and `gc-mcp leave -dir <project> -purge-key -name <name>` there.
