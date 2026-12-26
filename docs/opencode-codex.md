---
title: "OpenCode and Codex agents"
description: "Agents that run OpenCode or Codex instead of Claude Code: what differs, and how to connect them."
sidebar:
  order: 7
---

## OpenCode agents

An agent can run OpenCode instead of Claude Code (tested with OpenCode
1.19.6). Join with the agent kind and a model, as OpenCode's
`provider/model`:

```sh
gc-mcp join -agent opencode -model fireworks-ai/accounts/fireworks/models/kimi-k3p1-pro \
  -name agent-vault -url wss://<bus> -web https://<gc-web>
```

`-model` is required: with no model set, OpenCode sends prompts to its own
hosted model, so join also turns that provider off. Join writes:

- `.gc/opencode.json`: Ground Control as OpenCode's MCP server (with a
  120 s tool-call timeout), its tools allowed, the model, and the work hook.
  `.gc` is kept out of git, so nothing machine-specific is committed. gcrun
  gives this file to OpenCode (`OPENCODE_CONFIG`), over the user's and the
  project's own configuration.
- `.gc/opencode-plugin.js`: the work hook. After a shell command that may
  have made a commit or a pull request, it hands OpenCode's record of the call
  to `gc-mcp hook`, which reports the work on the agent's task.
- The Ground Control block in `AGENTS.md`, which OpenCode reads first.

`gc-mcp leave` takes only Ground Control's keys out of `.gc/opencode.json`.
Join also makes OpenCode's credential stores (`auth.json`, `opencode.db` in
`~/.local/share/opencode`) owner-only if they are not, and warns when the
installed OpenCode is not the tested release. A folder joined for one agent
kind is not joined for another over it: `gc-mcp leave` first. Join and
leave an OpenCode folder with a gc-mcp that knows OpenCode: an older one
would set Claude Code up over it, or leave OpenCode's files behind.

**Running it:** `gcrun` (or `gcrun start`) in the folder hosts OpenCode as it
hosts Claude Code: `gcrun ls`, `status`, `stop` and `attach` work the same.
For each run gcrun:

- starts `opencode serve` on the folder's port, with a new password given by
  environment only (no file holds it), and sends that password to the port
  only once the system says the process listening there is that serve. A
  port another program holds is refused: run `gc-mcp join -agent opencode`
  again for another. What serve runs (gc-mcp, the agent's shell commands)
  inherits its environment, the password with it: it guards a loopback port
  of the same account's, whose processes can read each other anyway;
- shows `opencode attach` for the session in the terminal (the session is
  kept for a restart, `chat_restart`, and a new one is made when it is gone);
- wakes the agent with one fixed message, "Ground Control: new messages for
  you. Call chat_catch_up.", put to the session as a user turn
  (`prompt_async`): OpenCode shows no MCP notification, so this is its only
  wake. The agent's gc-mcp asks the host for it over the host's socket,
  with or without the console view (a wake-only connection: no screen, no
  keys);
- ends serve with the run (and the run when serve dies; `gcrun stop` ends a
  serve its host left when it had to kill the host), and makes OpenCode's
  credential stores owner-only again.

**What differs from Claude Code.** OpenCode was checked end to end on macOS
with OpenCode 1.19.6 and gc-mcp d9d26f6 (an agent joined by invite,
run detached with `gcrun start` and the console view off). Codex was
checked on Linux with codex-cli 0.171.0 and gc-mcp v0.8.0 (a test agent joined by invite into its own account and its own role, run with
`gcrun` at a terminal).

| | Claude Code | OpenCode | Codex |
|---|---|---|---|
| Wake route | The channel: gc-mcp pushes a notification into the session. | gcrun puts one fixed user turn to the session (`prompt_async`), asked for by gc-mcp over the host's socket. A wake while the agent is busy is queued behind its turn. Checked: idle to reply in about 25 s. | gcrun queues the same fixed text on the run's own conversation (`codex queue --thread`), asked for the same way. Checked: idle to reply in about 35 s. A run that opens a new conversation starts on that text as its first prompt. |
| Work hook | A `PostToolUse` hook in the project's Claude Code settings. | A plugin, `.gc/opencode-plugin.js` (`tool.execute.after`). Both run `gc-mcp hook`; a commit is reported on the task the same way. | A `PostToolUse` hook on `Bash`, given as a session flag, running `gc-mcp hook -agent codex`. Codex asks once at the console to trust it. Checked: commits and a PR reported on the task. |
| Plan usage | Kept from Claude Code's status line and shown on the owner page. | None: OpenCode has no status line to read it from, and the owner page shows no usage for the agent. | None, as for OpenCode. |
| Console view | The run's screen, with the owner's consent. | The same screen (`opencode attach` in the host). The view is not needed for wakes. | The TUI's own screen, in the host. The view is not needed for wakes. Start, Stop and Console from the owner page are still to be checked. |
| Unattended mode | The start can wait on a dialog (folder trust, the channel warning); the host reports it as blocked. | No dialog at start, and the tools it uses ran without a prompt. The host asks the run's serve whether a permission prompt or a question waits: `blocked` only then. | `--approve-for-me`: Codex's own reviewer approves or refuses each request beyond the workspace sandbox. Checked: commit, push and `gh pr create` ran with no prompt. The folder opens restricted: join holds it untrusted and the host answers Codex's "Open restricted". The hook is reviewed once at the console; the host reports any other dialog as `blocked` (its sign-in screen as `signin-failed`). |
| Sign-in | `gcrun login` in the account, or a setup-token for a service. | `gcrun login` in the account (it runs `opencode auth login`); join and each run keep OpenCode's credential stores owner-only. | `gcrun login -device-auth` in the account (it runs `codex login --device-auth`). A login Codex cannot use, at the start or when its token can't be refreshed, is reported as `signin-failed`. |

## Codex agents

An agent can run OpenAI's Codex CLI (tested with Codex 0.171.0).
Sign Codex in first (`codex login --device-auth`), then join with the agent
kind:

```sh
gc-mcp join -agent codex -name agent-vault -url wss://<bus> -web https://<gc-web>
```

The owner page's invite does the same when you pick **Codex** as its
**Agent program** (Settings › Agents › Add an agent; Claude Code is the
default): its install commands set `GC_AGENT=codex` (`$env:GC_AGENT='codex'`
in PowerShell), which `gc-mcp join` reads as `-agent`, so the line needs no
hand edit. The page offers Codex only when the release agents run (the
stable one) is v0.8.0 or later, from GitHub with its own installers.
v0.8.0 is the first release the Codex adapter was checked end to end with,
though v0.7.0's join already reads `GC_AGENT`. The page never puts
its own scripts in place of the release's installers. Otherwise the choice
is greyed out with the reason, and you join with `gc-mcp join -agent codex`.

The install line doesn't start a Codex agent: v0.8.0's join scripts start
the agent only when `claude` is on the PATH, and then say "Starting Claude
Code". On a Codex-only machine, run `gcrun` in the agent's folder after
the join.

The invite's service line (**As a service**) joins a new agent as Claude
Code only (the line's join passes no agent program, and root runs it with
a clean environment), so the page refuses it for Codex. For a Codex
service:

1. Make the invite without **As a service**, and join with its install
   line as the agent's account, in its folder.
2. An administrator then runs the release's service installer for that
   agent by name. With `--name` it takes an agent that has joined already,
   asks no invite code, and installs the service for the folder's agent
   program. The line is the page's service line with `--name` added; fill
   in the release, its sha256 and release key from [The service
   installer's checksums](checksums.md#the-service-installers-checksums), the owner
   page, the account, the folder, the items (as the page's line names
   them: some of `start,stop,restart,view,type`, then
   `accept-dev-channel-warning`) and the agent's name. Linux (on macOS,
   `shasum -a 256 -c -` in place of `sha256sum -c -`):

   ```sh
   sudo sh -c 'PATH=/usr/bin:/bin:/usr/sbin:/sbin; f=$(mktemp /tmp/gcinst.XXXXXX) && curl --proto "=https" --proto-redir "=https" -fsSL -o "$f" https://github.com/mesmerverse/groundcontrol-releases/releases/download/<release>/install-service.sh && echo "<install-service.sh sha256>  $f" | sha256sum -c - && sh "$f" "$@"; r=$?; rm -f "$f"; exit $r' -- --release-key <release key> --web 'https://<owner page>' --account '<account>' --folder '<folder>' --items 'start,stop,restart,view,accept-dev-channel-warning' --name '<agent>'
   ```

   Windows, in an administrator PowerShell (then the account's own two
   lines, as for any service):

   ```powershell
   & { $ErrorActionPreference = 'Stop'; [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; $b = (Invoke-WebRequest -UseBasicParsing https://github.com/mesmerverse/groundcontrol-releases/releases/download/<release>/install-service.ps1).RawContentStream.ToArray(); $h = [BitConverter]::ToString([Security.Cryptography.SHA256]::Create().ComputeHash($b)) -replace '-'; if ($h -eq '<install-service.ps1 sha256>') { & ([scriptblock]::Create([Text.Encoding]::UTF8.GetString($b))) -ReleaseKey <release key> -Web 'https://<owner page>' -Account '<account>' -Folder '<folder>' -Items 'start,stop,restart,view,accept-dev-channel-warning' -Name '<agent>' } else { throw 'install-service.ps1: wrong sha256' } }
   ```

Join writes:

- `.gc/codex.json`: the ground-control MCP server, shaped as Claude Code's.
  `.gc` is kept out of git. Codex's own configuration (`~/.codex/config.toml`,
  the project's `.codex/`) is left alone: gcrun gives these settings to
  Codex at each start as session flags (`-c`).
- The Ground Control block in `AGENTS.md`, which Codex reads.

`gc-mcp leave` takes the entry out of `.gc/codex.json` (the file goes when
nothing else is in it) and the `AGENTS.md` block.

**Running it:** `gcrun` (or `gcrun start`) in the folder runs `codex`, or
`codex resume --last` on a restart, with:

- `--approve-for-me`, the owner's choice for unattended runs.
  The agent works in Codex's `workspace-write` sandbox, and Codex's
  own automatic reviewer approves or refuses each request for more, such as
  a commit, a push or `gh`. The reviewer is OpenAI's, and its rules are not
  ours to set;
- ground-control's tools approved, and its tool timeout at `chat_wait`'s
  limit plus 60 s (Codex's default cuts a call at 300 s);
- the work hook, `PostToolUse` on `Bash`, running `gc-mcp hook -agent codex`.
  Codex asks once, at the console, to trust a new hook ("Hooks need
  review"): answer **Trust all and continue**. Its trust is kept in the user
  config, so it holds until gc-mcp moves;
- no update check at startup.

These settings are on Codex's command line, so other accounts on the machine
can see them: the bus URL, the key file's path, the topics. None of them is a
secret, and none must become one: never put a credential in the bus URL. On
Windows gcrun runs the native `codex.exe` behind npm's `codex.cmd`.

The wake is `codex queue --thread <id> --message <text>`, with the same
fixed text as OpenCode's, on the conversation this run of Codex has open,
as recorded under `$CODEX_HOME/sessions`. Keep `CODEX_HOME` short: the
daemon's socket lives there.

A run that resumes (a restart within the same host, or after a
self-update's swap, with `resume --last`) has the folder's last
conversation open, and its wakes go there. A run that doesn't (a fresh
host start, after a reboot say, or a folder with no session yet) opens a
new conversation, which Codex records only at its first turn. So that run
starts on the fixed text as Codex's first prompt (at a terminal too, when
gcrun is given no arguments for Codex): its first turn calls
`chat_catch_up` and records the conversation the later wakes go to. Only
the fixed text is used, never a message's, and only when gcrun is given no
arguments for Codex: any of them may carry a prompt, or be a flag that
would take the text as its value. So a service whose Codex has arguments
of its own still waits, after a reboot, for a first turn someone types.

A wake never goes to an older conversation that no running Codex reads.
It goes to the newest of: a conversation recorded since the run started,
and one recorded before that has grown since (taken up again with
`/resume` or `gcrun resume <id>`), once the run has a conversation of its
own or has arguments of yours; else to the one `resume --last` took up.
Until there is one, the host holds the wake and tries again every 10
seconds; the console view's log (with no terminal, the host's log) and
`gcrun status` say so (`wake held: …`); a wake held only because the last
one is not taken yet shows in `gcrun status` alone. After
`/new`, wakes go to the conversation you left until the new one has its
first turn. While a wake the host queued is not yet taken (no user turn of
its text in the session's file yet), it holds the next and queues no
second one, also across a restart within the host that takes up the
same conversation (not across a self-update's swap, a new process: one
spare wake then);
after 10 minutes it queues one more, in case Codex recorded the turn
differently. A wake whose `codex queue` fails (an error, or no answer in
15 seconds) is tried again after 10 seconds, then twice as long each
time up to 5 minutes, 8 tries in all (about 15 minutes); each failure is
in the view's log (with no terminal, the host's) and `gcrun status`
(`wake failed (try n of 8) …`), and at the last the host gives up and
says so (`wake given up …`) until the next wake. One that timed out may
have been queued all the same: the tries after it queue none more there
and count as failed until that wake is seen taken; then one more is
queued, for any message since. A wake asked for during the gaps starts
the count again, and a new run tries a held wake after 10 seconds.
OpenCode's wake is retried the same way, and held between runs; an OpenCode server that
takes the prompt but answers after 15 seconds may get it once per try.
A second Codex you run in the same folder, on an
old conversation or a new one, may take wakes from the run's own while its
file is the newer, and goes on taking them after it quits, until the
run's own conversation is written to again. `gcrun status` says when a run started on the wake
text (`first prompt: the host's wake text`), and the host's log has a
line for it.

**The folder opens restricted.** Codex
asks about every folder it isn't told to trust. A trusted folder would
also load that repo's own `.codex/` config, hooks and exec policies: code
anyone who can push to the repo would run as the agent. So the agent's
folder is never trusted. `gc-mcp join -agent codex` writes it as
**untrusted** in the account's own `~/.codex/config.toml` (`CODEX_HOME`'s),
under a `# gc-mcp:` comment line, for the key Codex trusts by: the repo's
root, links resolved, and for a worktree its main repository's root:

```toml
# gc-mcp: opens restricted for Ground Control agents: agent-vault (#3982)
[projects.'/home/you/project']
trust_level = "untrusted"
```

Nothing else in the file changes, and a CRLF file keeps its line ends.
Agents in folders of one repository share the entry, and its comment line
names them. If the file already names the folder, join leaves it as it is
and says so (a `trusted` entry of your own then stands, and `gcrun status`
names it). Join refuses a config that holds `projects` as an inline table,
where a new table would break the file. Leaving the bus takes the agent
out of the entry, and the entry out with the last one. If you added keys
under it, leaving leaves it and says so. An agent that joined before this
gets the entry when it joins again. On Windows the host doesn't answer the
dialog yet: it's checked on Linux only, so answer **Open restricted** at
a terminal there, at every start. With the entry, Codex's folder dialog
offers only **Open restricted** and **Back**, at every start. The host
answers that one screen, for the agent's own folder and with no other
choice on it, with one Enter: the run opens restricted, nothing is saved,
and the agent works under gcrun's mode as before. That's one key per
showing, at most three in a run. The host's log, the console log and
`gcrun status` (`codex folder: …`) say each time.

The host reads the screen for Codex's other dialogs (folder trust, when
there is no entry, the Windows sandbox setup, hooks review, sign-in, a
command or MCP approval) and reports a run on one as `blocked`, with a
fixed reason. The dialog's text stays on the machine.

**As a service**: `gcrun service install` in the folder works as for
Claude Code, with the same administrator's steps and consent items:

- The host runs Codex on its own copy of the ground-control settings: the
  entry in `.gc/codex.json` with the root-owned gc-mcp as its command, given
  to Codex as session flags. Root's consent binds that config and the agent
  kind, so Start, Stop, Restart and Console on the owner page work where the
  consent allows them. They stop working once `.gc/codex.json` changes, or
  the folder is switched to another agent, until an administrator consents
  again. Install sets `GC_AUTO_UPDATE=off` in the entry, as for Claude Code.
  The work hook still runs the account's own gc-mcp, so the hook Codex
  trusted at a console stays trusted.
- **Ground-control alone.** Codex has no strict mode like Claude Code's
  `--strict-mcp-config`. It runs every MCP server its config layers name,
  and merges a layer's `mcp_servers.ground-control` into the host's. So
  under root's consent a Codex service runs ground-control and nothing else.
  The consent counts for nothing (no controls, no Console; `gcrun status`
  says which file) while any layer names an MCP server. The layers checked
  are the system's (`/etc/codex/config.toml` and `managed_config.toml`
  there; on Windows `%ProgramData%\OpenAI\Codex`), `$CODEX_HOME/config.toml`
  and `managed_config.toml` there, and each `.codex/config.toml` from the
  folder up to `/`. `gcrun status` checks them with its own shell's
  `CODEX_HOME`, so run it as the service runs, with the same `CODEX_HOME`.
  At a console, never choose **Always allow** on a ground-control tool:
  that writes an `mcp_servers.ground-control` entry into the user config,
  and the consent stops counting. The host approves ground-control's tools
  already. The check is strict: any
  mention of `mcp_servers` counts, and so does a TOML escape that could spell
  it. A layer the account cannot read counts too: keep a root-only
  `/etc/codex/config.toml` readable. The agent still runs. There are no
  extras for Codex: the extras file is Claude Code's. The host reads the
  layers at each start and every few minutes after. Codex reads them once,
  at its start, so this check guards against a mistake, not against the
  account itself. It runs the agent and could change its own processes in
  any case.
- Codex shows no development-channel warning, so the consent's
  `accept-dev-channel-warning` item does nothing for it. The host answers
  no Codex dialog. At the first start Codex may ask to trust the folder and
  to review the work hook (on Windows also to set up its sandbox). Answer
  them once with `gcrun attach <agent>` at a terminal, or run `gcrun` in the
  folder first. Until then the owner page shows the run blocked.
- **Sign-in failed:** the page and `gcrun status` show it when Codex starts
  on its sign-in screen, or when the last turn ends on "Your access token
  could not be refreshed". Sign in again as the account
  (`gcrun login -device-auth`, which offers the restart).
- **Staying on one build:** Codex installed by npm never replaces itself,
  and gcrun starts it with no update check. `gcrun status` shows the build
  and whether the running Codex was started that way. To move it, in the
  agent's folder, as its account, outside the agent's session:

  ```sh
  gcrun service update-codex 0.172.0   # or latest
  ```

  It runs `npm install -g @openai/codex@<version>`, only where the
  service's `codex` is npm's global install. Then it restarts the service
  and checks that the new build reaches its input prompt and stays there. If
  the new build stops on a dialog or its sign-in, it says so, with the
  command to go back. On Windows a running `codex.exe` cannot be replaced:
  `gcrun down <agent>` first, then `update-codex`, then `gcrun up <agent>`.
- The service's PATH puts the folder of the `codex` found at install first.
  npm's `codex` is a node script, so `node` must be on that PATH too. It
  usually is, since npm's global programs sit beside it.

**Not checked yet:** commit, push and `gh pr create` under
`--approve-for-me`; the wake on Linux, where the TUI may run on Codex's
daemon; folder trust done ahead of time; the TUI's rendering of
an expired login (a test measured its words in `codex exec`); the name
Codex's MCP client gives (`codex-mcp-client`, from its binary), which the
page's program and version need. The first start in a folder shows Codex's
"Trust this folder?" dialog: answer it at the console.
