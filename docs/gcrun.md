---
title: "Starting an agent: gcrun"
description: "gcrun starts, restarts and stops an agent, at a terminal or detached."
sidebar:
  order: 4
---

`gcrun` (installed next to gc-mcp, and put on the PATH by the install) starts
Claude Code in the current folder the way an agent should run:

```sh
gcrun             # continue this folder's last conversation, or start one
gcrun --new       # start a fresh conversation
gcrun --model opus  # anything else goes to claude
```

It runs `claude --dangerously-load-development-channels server:ground-control
--permission-mode auto [--continue]`:

- **channel push**, so an idle agent wakes when it is messaged ([Waking an idle agent](agent-console.md#waking-an-idle-agent-channel-push));
- **auto mode**, so a woken agent can finish work with nobody at the machine:
  Claude Code's classifier approves routine actions and blocks risky ones
  (force pushes, production deploys, sending secrets out, ...). Pass
  `--permission-mode default` to be asked for everything instead;
- on macOS it keeps the Mac awake (`caffeinate`) while the agent runs.

When the session opens, gc-mcp tells the agent to read and acknowledge the
rules, catch up, report what is waiting and then **wait for instructions**: a
restart never resumes work by itself, even a task in progress (a newly joined
agent also says hello in `general`). There is no start command to type; the
next message from you or the owner page that wakes it is its go-ahead. The agent only receives messages while
its session is open: run `gcrun` in tmux (or leave the terminal open) on a
machine that stays on, or start it in the background. `gc-mcp launch` is the
same as `gcrun`.

**In the background:**

```sh
gcrun start            # this folder's agent, with no terminal: it outlives this one, and an ssh logout
gcrun ls               # the agents hosted on this machine (foreground ones too)
gcrun status [agent]   # one of them
gcrun stop [agent]     # asks Claude Code to finish, then ends it and all it started
gcrun attach [agent]   # this terminal on it; Ctrl+] then d detaches (Claude Code goes on)
```

**Blocked:** with nobody at its terminal, Claude Code can wait on a
dialog for good: the folder trust, the development-channel warning (at
every start), a permission prompt, a dynamic workflow's approval. When
its input prompt has not been on screen for 30 seconds, or a dialog is
(a menu of answers over "Esc to cancel", or "esc to cancel" from Claude
Code 2.1.354 on, or "esc to close" (2.1.358's startup notice of its
autocompact default), under the dialog's top rule,
with no input box below it), `gcrun ls` and `gcrun status` say `blocked`. `status` also says
for how long and what it waits on: a workflow's approval, a permission
prompt, another dialog, or no prompt at all. It quotes the
dialog's own title, which stays on that machine: the bus and the owner
page get only the kind. `gcrun attach` shows the dialog itself. Once the
prompt is back, `running`. When it turns blocked with no prompt and no
dialog the check knows, the host writes the screen's rows as they were
to `screen-miss.log` in its run folder (`~/.gc/run/<agent>`, private to
the account; one entry per spell, a few screens kept), and `gcrun status`
names the file: if the screen shows the prompt, the check missed it, and
the file shows what to fix. The rows never leave the machine;
`gcrun status` also prints the screen's *shape* then: each row's mark (a
full-width line, a shorter one, a prompt row, other text) and length, the
size, the cursor and how long since the last resize, with no screen text,
so it may be shared to diagnose the miss: only that block, since status
also prints the log's path, which names the account. Both files stay
after the run ends, and anything that can read the account's home can read
them: the agent itself, the account's other programs, a backup of the home
folder. For OpenCode the host asks the run's own
`opencode serve` instead of reading the screen: a permission prompt or
a question to the user pending for 30 seconds is `blocked`; idle or
working is `running`, and so is a serve that does not answer.

**Worktrees beside the folder:** an agent's git worktrees usually sit
next to its folder, in the checkout's root (`~/Projects/groundcontrol/<branch>/`
beside `~/Projects/groundcontrol/groundcontrol`), and Claude Code asks
"Read outside the working directories" before reading them. So for a run
nobody is at (`gcrun start`, a service's host, a run with no terminal),
`gcrun` adds the agent folder's parent as a working directory
(`--add-dir`, after your own arguments and before anything that ends
them), worked out once at the host's start from the folder itself as the
account resolves it: if the folder later resolves elsewhere (a
link swapped in), that run gets none. Windows junctions aren't followed
(Go treats them as irregular files), so a folder reached through one is
taken as its own path. It adds nothing when
that parent is:
- a home folder ($HOME's or the account's own), a folder above one, or
  one beside one (another account's home, `C:\Users\Public`,
  `/Users/Shared`), or the home folder isn't known;
- a drive's root, a mount point, or a folder just inside a shared one
  (`/mnt/c`, `/Volumes/Data`, `/media/ann`); on Windows, anything not on
  a lettered drive (a share, `\\localhost\C$\…`);
- outside the home, a system folder or one inside it;
- on Linux and macOS, a folder another account owns, or one others can
  write (Claude Code reads skills and settings there): world-writable, or
  group-writable for any group but the account's own private one (macOS's
  `staff` holds every local account). A checkout root that is its own
  btrfs subvolume or ZFS dataset counts as a mount point;
- on Windows, a folder outside the account's own profile (a folder under
  `C:\`, such as `C:\src`, is one every signed-in account may change by
  default), or one inside it the account doesn't own;
- not trusted by Claude Code yet. An added folder it doesn't
  trust makes it ask "Adding a new directory: … Is this a directory you
  created or one you trust?" at the start, and with nobody there the run
  would wait on that. gcrun never answers that question or writes the
  trust itself: trusting a folder lets its skills, commands and settings
  run. gcrun reads the config Claude Code reads, and only reads it. That
  config is the older `~/.claude/.config.json` (or
  `$CLAUDE_CONFIG_DIR/.config.json`) when it has content, else
  `~/.claude.json` (or `$CLAUDE_CONFIG_DIR/.claude.json`). gcrun adds the
  folder only when that config trusts it:
  - **inside a git repository,** only the repository root's own trust
    counts. A folder in a worktree or submodule (its `.git` is a file)
    isn't added;
  - **otherwise,** the folder itself, or a folder above it inside the home
    folder (`~/Projects`, say). The home folder's own trust, or that of
    anything above it, doesn't count.

  Keys are compared exactly, case included, as Claude Code compares them.
  A folder trusted only through one above it isn't added if it has a
  `.claude/settings.json` or `settings.local.json` of its own, since
  Claude Code may ask about those settings. Also counted as not trusted:
  two config files with content, a config that can't be read,
  `CLAUDE_CODE_IGNORE_PERSISTED_TRUST` or `CLAUDE_CODE_CUSTOM_OAUTH_URL`
  set, or `--ignore-persisted-trust` in the run's arguments. The check is
  made again for each start of Claude Code inside a host.
  **To have it added:** at a terminal, as the account, `cd` to the folder
  host.log names, run `claude`, accept its trust question, and exit. If no
  question comes, because a folder above it is trusted, set
  `projects["<folder>"].hasTrustDialogAccepted` to `true` in that config
  yourself. The agent's next host start adds it.

host.log says why, and the agent may then block on that question. The
whole parent becomes a working directory, with the same rights as the
agent's own folder: every folder beside the agent's, other agents'
folders included, so keep a checkout per agent where that matters. Your
own `--add-dir` arguments stay as they are; a run at a terminal gets
nothing. `gcrun status` shows the folder, or why there is none. Root's
consent for a service is not affected: it binds the MCP config, not the
run's arguments.

**Attaching:** `gcrun attach` shows the agent's terminal
as it is and passes on your keys; `--read-only` only watches. Several
terminals can be attached at once, and gcrun's own in the foreground: the
one you last typed in (or resized) sets the terminal's size and answers
Claude Code's terminal queries. The detach keys are Ctrl+] then d; change
them with `--detach-keys=ctrl-a,q` or `GC_DETACH_KEYS`. Ctrl+] then Ctrl+]
sends one Ctrl+] on; inside a paste they are text, and a pasted Ctrl+Z
neither suspends `gcrun attach` nor reaches Claude Code (a paste that
brings nothing for 1.5 seconds without its end mark is taken as over).
`gcrun attach` to an agent that runs plainly (no terminal, `gcrun ls`
shows `plain`) says there is no host to attach to.
Ctrl+Z suspends `gcrun attach` itself, as for any
program, and never reaches Claude Code (`fg` comes back to it, and the
screen is drawn again; meanwhile another terminal answers and sizes). Attaching
needs no console consent: it is your own account at your own terminal, and
nothing of it reaches the owner page. Every attach, detach and refusal is
noted in `~/.gc/console/<agent>.log` (never what is typed).
On Windows (10 1803 or later: the socket is AF_UNIX) it works the same way
in a console window, with these differences: Windows has no job control,
so Ctrl+Z is a key like any other and goes to Claude Code; keys go as
plain terminal keys, so one with no such form (Shift+Enter, Ctrl+Enter)
arrives as the key alone (Enter), as on a Unix terminal without kitty's
keyboard; the pseudo
console answers Claude Code's cursor queries itself; a size change is seen
within a quarter of a second (Windows has no signal for it). The run
folder's owner-only access list is what keeps other accounts out; behind
it, each socket also checks that the process on the other end is your own
account's (its token's user; an elevated window and one that is not
cannot reach each other's hosts, the owner page's console view included),
a second check by pid, not a gate of its own. And
attaching is refused from a process in Claude Code's own job (its shell
commands): a tripwire, as on Unix, not a gate (a process started through
WMI or the Task Scheduler is outside the job).

`gcrun start` asks its questions (the console view, typing) on the terminal
it is run from, then returns; the host keeps the answers in memory. Each
agent's host has a folder of its own, `~/.gc/run/<agent>/` (owner-only;
`~/.gc` and `~/.gc/run` must be yours and writable by you alone, or gcrun
refuses and says which to `chmod 700`),
with its socket, its pid, its state and `host.log` (gcrun's own messages,
never what Claude Code shows or what is typed). With a home folder so long
that the socket's path would not fit (macOS allows 104 bytes), the socket
is in a short private folder in the system's temporary folder instead;
some systems clear old files there after days, so a host that has run that
long may lose it (the owner page then says gc-mcp cannot reach the
wrapper): `gcrun stop` and start it again. One host per agent: a
second `gcrun start`, or a second `gcrun` on a terminal (another worktree
of the same agent too), for an agent that runs already says so and stops.
(A `gcrun` with no terminal, in a script, still runs Claude Code plainly,
without a host; it holds the agent's place as a host would, so it is
refused while a host serves that agent, `-p` included, and no host starts
beside it: `gcrun ls` shows it as `plain`; on Windows `gcrun stop` leaves a
plain run to you.) `gcrun stop` asks Claude Code to finish, and after 10
seconds ends it; its process group goes with it (a host's Claude Code has a
session of its own, and on Linux that session goes too). A plain run's
Claude Code has a group of its own (not a session) only when gcrun's input
is not a terminal: with the input on a terminal (`gcrun > log`, say) it
stays in gcrun's group, which the terminal needs, and what it started (its
MCP servers) may outlive a `gcrun stop`.
What Claude Code started that is still there 2 seconds after it ends is
killed outright (SIGKILL, with no request to finish first). A host that
does not end within 20 seconds is killed, and what is left of its Claude
Code with it, if Claude Code itself still runs then (once it has ended, the
host's own sweep is what ends the rest). A process that starts a session
of its own escapes, until the service's own unit (later). On a Linux
machine whose logind has `KillUserProcesses=yes`, logging out ends a host
too, whatever gcrun does, until then.
