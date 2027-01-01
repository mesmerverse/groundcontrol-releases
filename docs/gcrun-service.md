---
title: "Running an agent as a service"
description: "An agent as a service of its OS account, started at boot: the one-line install from the owner page, and by hand on Linux, macOS and Windows."
sidebar:
  order: 5
---

## In short

An agent run as a service keeps running without a terminal, and in most
setups starts with its machine, with nobody logged in (the exceptions are
named below). Pick the way that fits:

- **One line from the owner page** (v0.8.0 and later; Linux, macOS and
  Windows): make the invite with **As a service**, and an administrator of
  the machine runs the line it shows. From then on a release you choose on
  the page reaches the agent by itself, through root's updater.
  [Below](#as-a-service-in-one-line-from-the-owner-page). Claude Code only;
  for Codex, see [OpenCode and Codex agents](opencode-codex.md#codex-agents).
- **By hand on Linux:** `gcrun service install` in the agent's folder (a
  systemd user unit), then three steps for an administrator. It starts at
  boot only with lingering on for the account.
  [More](#as-a-service-on-linux-gcrun-service-install)
- **By hand on macOS:** a LaunchDaemon (with an administrator), or a
  Background agent with `-no-admin` (no administrator, but for Claude Code
  someone accepts a dialog after each start, and after a reboot it waits
  for `gcrun up`).
  [More](#as-a-service-on-macos-a-launchdaemon-or-a-background-agent)
- **Another service manager:** run `gcrun start --foreground-host` under
  it. [More](#for-a-service-gcrun-start---foreground-host)

Day to day, as the agent's account: `gcrun up` and `gcrun down` start and
stop it, `gcrun status` says how it is, `gcrun login` signs it in again,
and `gcrun service uninstall` removes it (and prints what only an
administrator can undo).

## As a service, in one line (from the owner page)

From v0.8.0, an agent can be installed as a service with **one line that
an administrator of its machine runs**, on Linux, macOS or Windows. It
replaces the administrator's three steps below, and from then on a
release you choose on the owner page reaches the agent with no step at its
machine (root's updater).

1. **On the owner page:** Settings › Agents › Add an agent. Open **As a
   service (an administrator installs it)**, give the OS account the agent
   runs as and its folder there (`/home/ann/work`, or `C:\Users\ann\work`),
   tick what you may do with it from the page (start, stop, restart and
   view its screen are ticked; typing into it is not: tick it on purpose),
   and make the invite. Claude Code only, on an account of its own. The
   invite shows the line for each system the folder fits, and the invite
   code. The line is offered only when the stable release is v0.8.0 or
   later and one gc-web took from GitHub with its installers (v0.7.0's
   service installers are placeholders that install nothing).
   **Host shell** (Linux only) adds the host shell's consent to the same
   line (`--shell`): it ticks view and type for you, gives the Linux line
   alone, and is refused with a Windows folder.
2. **On the agent's machine, as an administrator:** run the line, in a
   terminal (`sudo` is in it) or, on Windows, an administrator PowerShell.
   It downloads that release's `install-service` script from
   `github.com/mesmerverse/groundcontrol-releases` and checks its sha256
   before it runs anything. **Check the line first:** the repository must
   be that one, and the sha256 and release key in it must match the list
   for that release ([The service installer's
   checksums](checksums.md#the-service-installers-checksums)), a list the owner page
   can't change (it is reviewed with the source, and published beside the releases).
3. **When it asks for the invite code,** type the code the invite shows.
   It is on no command line (anyone on the machine could read it there).
   The line carries no `--name`: the invite names the agent, and the
   scripts take a `--name` as an agent that has joined already (a rerun),
   which they don't ask a code for.
4. **When it shows what it agrees to,** read it and type `yes`. With view
   ticked, this also turns on the account's own console view consent
   (`gc-mcp console allow`), and with type its typing consent (`gc-mcp
   console allow-typing`), run as the account once the service is in
   place; the prompt says so (not with `--yes`: then it says the
   commands for the account to run). With the host shell, a second prompt shows
   the shell's terms (until 90 days ahead and 3 opens a day, unless the
   line adds `--shell-until` or `--shell-opens-per-day`) and asks for its
   own `yes`.
5. **On Windows, the account's own part:** the installer then shows two
   lines for the agent's account to run itself, signed in as that account,
   in a PowerShell that is **not** elevated ("The account's part, 1 of 2",
   then "2 of 2"), and waits for each. Run them as it says. On Linux and
   macOS root does the account's part itself.

**Before it changes anything of the agent's (Linux and macOS).** Once
root's updater and launcher are in place (the release verified), the
installer runs a check as the account (`gc-mcp service probe`, through
that launcher, never root reading the account's home): Claude Code must be on the PATH the
service will use, and its first run (the theme, the login) done; the
folder, if it holds an agent already, must hold the agent named by
`--name` (when given), set up for this owner page. If not, it stops before any prompt, before the invite is used and
before anything of the agent's is written, and says the commands to run as the account,
then to run the line again. On a fresh account that is one stop:

```sh
sudo -u <account> -i sh -c 'curl -fsSL https://claude.ai/install.sh | bash'
```

then log in as the account in a session of its own (ssh, or the machine's
own login), run `claude`, pick the theme, log in, and `/exit`. The
installer doesn't run these itself: running the account's program from
root's terminal would hand that terminal to it, and `sudo -u <account> -i
claude` from yours would hand yours. First run done means
`hasCompletedOnboarding` is `true` in the account's `~/.claude.json` (a
missing file, or one without it, counts as not done). For a Codex agent installed by name,
the check is that `codex` is on the PATH. It also warns (never refuses)
when the clock isn't synchronised or `kernel.yama.ptrace_scope` is 0.

**Running the line again.** The same line works on a half-done host:
press Enter at the invite prompt when the agent has joined already (the
installer takes the agent in the folder, and its prompt names the
folder's project). The same code typed again works while the owner page
still has the agent (join takes it as joined, and doesn't use the
invite); for an agent the owner removed it is refused. A join can turn
the account's own console consents off: the installer checks them again
after it, and asks to turn them back on; a run that ends without that
(declined, failed, a no, `--yes`) says how to. `--items` on the line is what the consent gives on
every run. A rerun that changes nothing asks nothing; one that changes the
consent asks again, and a shell consent bound to the old one is asked for
again too. When it is done, the installer says so: the service runs the
agent, so don't start `gcrun` by hand in that folder (the service accepts
Claude Code's development-channel warning; a `gcrun` started by hand waits
at it).

**Each account's logon tasks, in a task folder of its own (Windows).**
The installer makes `\gcrun-accounts` in Task Scheduler (its
files in `System32\Tasks\gcrun-accounts`, the administrators' alone) and
in it one folder per account, `\gcrun-accounts\<SID>`. The account may add
its own tasks there and do nothing else: no other account can change or
delete them. The agent's logon task is
`\gcrun-accounts\<SID>\gcrun-<agent>`. Until now it was
`\gcrun\gcrun-<agent>`, in a folder the first account to register a task
owns, which could delete or replace every other account's task there. A
rerun of the installer moves an account's task: its second line registers
the new one and deletes its own `\gcrun` one, and the installer waits
until both are done. It never touches another account's task in `\gcrun`,
even one under the same agent's name: that one starts nothing of this
account's, and doesn't hold up its install. If the account's old task
can't be deleted (the account that owns `\gcrun` can get in the way), the
new one is removed again, the old one stays, and an administrator looks.
`\gcrun` stays, holding nothing of the account once all its agents have
moved. Once no account's task is left in it, an administrator removes it,
in an administrator PowerShell: `$s = New-Object -ComObject
Schedule.Service; $s.Connect(); $s.GetFolder('\').DeleteFolder('gcrun', 0)`
(it refuses while anything is left in it). A Windows restore, or a feature
update that makes `System32\Tasks` anew, takes `\gcrun-accounts` with it:
the installer then refuses the folder it finds (its record no longer
matches) and says how to remove it, after which each account's installer
run makes its folder again and registers its task. `gcrun up`, `down`, `status` and `uninstall` use the old task until
the rerun. v1's `gcrun service install`, and the installer's second line,
register only into the account's folder, and only after checking it is
root's: root's record of `\gcrun-accounts`, that folder's identity and
security, and the account's folder, on disk and in Task Scheduler. Any
account can make a folder of that name where the installer hasn't run, so
one it made is refused. v1's install therefore refuses on an account the
installer hasn't run for: run the one-command installer.

**Replacing or stopping a logon task ends its launcher too (Windows).**
Task Scheduler's end reaches only the task's `conhost`, not the
`gcrun-launch.exe` under it. Before this release, a launcher outlived the
task it was started by. It then started the agent against the new task's
host, failed each time, and marked the new release failed in
`~/.gc/service/<agent>.launch.json`. The agent and its `gcrun` then ran the
previous release for a day (seen at the move to
`\gcrun-accounts`). Two changes stop that:
- **Stopping the service ends the agent's launchers.** Stopping the service
  (the installer's second line, `gcrun service uninstall`, v1's install,
  `update-claude`) now ends every launcher of the agent's that the account
  runs. A launcher is a `gcrun-launch.exe` from root's bin folder, its
  command line `gcrun-launch.exe <agent>`. It ends a launcher from an older
  release too, and one with no host at the moment. The account's own
  `gcrun` (`gcrun-launch.exe --gcrun …`) and other agents' launchers are
  left alone. Each launcher is held open from when it is found, so a
  process that took its pid can't be reached. Its job takes its host with
  it.
- **A host refused because another host has the agent exits 0.** That
  other host can be the new task's or a person's `gcrun`. The exit is the
  same as for `gcrun down`, so the launcher waits and tries again, and
  doesn't mark the release failed. Only a host started by a launcher does
  this; v1's units and daemons still see a failure and retry. The wait is
  the one after `gcrun down`: 30 seconds, then a minute. A restart whose
  old host still holds the agent a moment too long starts that much
  later.

If `gcrun` says it runs a previous release, "its current: revoked, or
marked failed by its service", look for a second `gcrun-launch.exe` for
the agent:
`Get-CimInstance Win32_Process -Filter "Name='gcrun-launch.exe'" | Select ProcessId,ParentProcessId,CommandLine`.
End the one whose parent is gone, then remove `"failed"` from the launch
file. On Linux and macOS, stopping the unit or the job ends the launcher
itself.

**What the administrator agrees to, in plain words.** The installer says it
once, with the agent, account, folder, page and owner key filled in:
- **As this account,** the machine runs the gc-mcp release the owner
  chooses for this agent on the owner page, if the Ground Control release
  key signed it and the owner key it names chose it. **A newer release is
  installed and started without asking you again.**
- **gc-mcp never runs as an administrator.** Root's updater, which
  installs it, runs as root (SYSTEM on Windows); it is installed and
  replaced only by you, with this installer.
- **Whoever controls the owner page's server can make that choice too**,
  since the choice is signed there. It can also withdraw releases, which
  can stop the agent until a newer one ships, or move it back to an older
  signed release, no older than a floor. It can't make the agent run
  anything the release key didn't sign.
- **Whoever holds the release key** can withdraw it, which stops the agent
  until an administrator runs the installer again.
- **The owner may also** do what the invite's ticks say, and nothing more:
  start, stop or restart it, view its screen, type into it, as ticked; and
  the line always asks to let it accept Claude Code's development-channel
  warning at each start. The prompt lists what's asked for and what isn't,
  and you may refuse. To change them later, an administrator reruns the
  installer with `--name <agent>` and the new `--items` (the agent has
  joined by then), or the owner makes a new invite.
- **It vouches for the account's own inputs** as they are now: its extra MCP
  servers, its environment and its PATH (their sha256). A change to them
  means running the installer again.
- **Root's own copies of the updater and the launcher** change only when an
  administrator runs the installer again. The updater runs as root; the
  launcher runs as the account, to start the service's release.

**The trade-off:** before, a release reached a service agent only when an
administrator at its machine said yes; now it reaches it when the owner
chooses it. So the owner page's server and the release key together can
run new code as every service agent's account, never as root.

**A host shell's consent (none is offered yet).** Root's shell consent,
`/etc/gcrun/<account>/<agent>.shell`, lets the owner page open a shell on
the machine as the account (docs/design/host-shell.md). The account prints
it with `gcrun service shell-consent-file` (`-until`, 90 days ahead unless
given, a day meaning its end, at most a year; `-opens-per-day`, 3 unless
given, at most 10). It is bound to the agent's consent as installed now,
so it is printed after that. An administrator copies it into a folder of
root's alone and runs the installer's line again with `--name <agent>
--shell-consent <that copy>`. Root-install checks it, shows each value,
asks, stamps when and by whom, and installs it beside the consent. It is
refused with `--yes`, with an invite, and on a run that writes the consent
anew. `gcrun service uninstall` prints the line that removes it.

**The account's `gcrun` follows the service's release.** As its last step,
the installer points the account's own `gcrun` at root's launcher:
`~/.local/bin/gcrun` becomes a link to root's `gcrun-launch` on Linux and
macOS, and on Windows `%LOCALAPPDATA%\GroundControl\gcrun.cmd` (plus the
`gcrun` beside it, for Git Bash) runs `gcrun-launch.exe --gcrun`. So
`gcrun status`, `gcrun login` and the rest, typed as the account, run the
copy root's updater runs. That's the current release for the agent whose
folder you're in, or else the newest of the account's agents', checked as
the service checks it. Its fallback to the previous release is the
service's too, and `gcrun` says on stderr when it runs a previous release
or another agent's. It runs as the account, and refuses root and an
elevated shell, which v1's `gcrun` didn't.
Root never runs the link: the account owns it, and only the account's
shell follows it. A migration replaces v1's link, which pointed at the
account's own `gc-mcp`, and a rerun repairs it. A `gcrun` there that isn't
Ground Control's is left alone, and the installer says so. On Linux and
macOS root runs this step as the account. On Windows the account's second
line does it, and when that line isn't needed, the installer prints
`… launch service link-gcrun` for the account to run. The link is made
only to a launcher that has this mode (one of this release or later). The
account's own `gc-mcp` is untouched. The account has one `gcrun`, so a
foreground agent on a service's account gets root's release too. With no
service consent left for the account (a service removed), `gcrun` runs
the account's own `gc-mcp` beside it, as before. With consents there but
none readable as root's, it refuses rather than run an older build. On
Windows, an `update.json` root's updater hasn't rewritten for 48 hours
stops `gcrun` as it stops the service, until the updater runs again. And
`gcrun service install` is refused for an agent on root's
installer: an administrator reruns that installer to change it.

The owner page's agent panel then shows, under Running › **Updates**, what
root's updater last said: the release it is on, when it last checked, and
a failed check or a withdrawn release in plain words. On Windows, if the
updater hasn't run for over 24 hours, the panel warns that the agent stops
at 48 hours unless it runs again (the agent refuses a state that old).

Once root's updater installs a release, the agent moves onto it by itself
at its next idle moment: at its prompt with 10 quiet minutes, or stopped
by you. Its conversation goes on, and its session is told it was updated.
A Restart from the page, or the agent's own `chat_restart`, does it at
once. Until then the Updates row says "installed vX; it runs vY until its
next restart". If
no idle moment comes within 6 hours, 2 quiet minutes will do.

## As a service on Linux: `gcrun service install`

In the agent's folder, `gcrun service install` writes a systemd user unit,
`~/.config/systemd/user/gcrun-<agent>.service`, and enables it. The unit:
- runs `gcrun start --foreground-host` (below) in that folder, with the
  `PATH` of the install (the agent's own program found as it was then);
- runs a **root-owned copy of gc-mcp**, `/usr/local/lib/gcrun/<sha256>/gc-mcp`,
  so the agent cannot swap the program the service's one Enter vouches for;
- is restarted on failure, five starts in five minutes at most, so an
  expired sign-in or a refused config does not loop.

It starts at boot, with nobody logged in, only with lingering on for the
account.

An administrator then does three things once, in the agent's folder.
**Root never runs gcrun, and never reads a file of the agent's account**:
the account could swap one between the administrator's check and root's
copy, or make it a link to a file only root may read. The account's
files are read as the account, written by root, and checked where they
are root's. `install` prints the exact commands:

```sh
gcrun service install
sudo -v   # first, so the two prompts in each pipeline do not interleave
# 1. the gc-mcp the service runs: read as the account, written by root
sudo -u <account> -H cat ~<account>/.local/bin/gc-mcp | sudo install -D -o root -g root -m 0755 /dev/stdin /usr/local/lib/gcrun/<sha256>/gc-mcp
sudo sha256sum /usr/local/lib/gcrun/<sha256>/gc-mcp   # must match the release's SHA256SUMS
# 2. root's consent: printed by the account into a file of root's, read there, put in place;
#    readable by root and the account alone, through an ACL naming it (setfacl, from the acl
#    package). On a file system with no ACLs these steps fail and leave the file 0600: use the
#    one-command service installer (root-install) there, which can use the account's own group
sudo install -d -o root -g root -m 0755 /etc/gcrun
sudo test -d /etc/gcrun/<account> || sudo install -d -o root -g root -m 0700 /etc/gcrun/<account>
sudo setfacl --set u::rwx,u:<account>:rx,g::-,m::rx,o::- /etc/gcrun/<account> && sudo chown root:root /etc/gcrun/<account>
sudo rm -f /etc/gcrun/<account>/.<agent>.json.new && sudo install -o root -g root -m 0600 /dev/null /etc/gcrun/<account>/.<agent>.json.new && sudo setfacl -m u:<account>:r /etc/gcrun/<account>/.<agent>.json.new && sudo -u <account> -H ~<account>/.local/bin/gc-mcp launch service consent-file -C <agent folder> -accept-dev-channel-warning | sudo tee /etc/gcrun/<account>/.<agent>.json.new >/dev/null
sudo cat -v /etc/gcrun/<account>/.<agent>.json.new   # -v: nothing hidden (a consent is printable ASCII, or refused)
sudo mv /etc/gcrun/<account>/.<agent>.json.new /etc/gcrun/<account>/<agent>.json
# 3. lingering, if it is not on
sudo loginctl enable-linger <account>
gcrun up                  # start it now; gcrun down stops it, and it stays down after a reboot
gcrun status              # systemd's state, the consent, and what changed since install
gcrun service uninstall   # remove the unit
```

The hash `install` prints is the account's own word, so it proves
nothing: compare root's copy with the release's `SHA256SUMS`, or install
gc-mcp from a release you fetched yourself (then name its hash in the
path).

**Claude Code stays on one build under a service**. The service runs
it with `DISABLE_UPDATES=1`: no background update, and `claude update` and
`claude install` refuse. `gcrun status` shows the build. To move it, in the
agent's folder, as its account, at a terminal outside the agent's own session
(over ssh, say; from inside it, the command refuses, since the restart would
end it too). Linux and Windows:

```sh
gcrun service update-claude 2.1.329   # or stable, or latest
```

It installs that build with the pin lifted for that one command, restarts
the service, and checks the new build comes up to its input prompt, which
means the host still recognises its development-channel warning. If the new
build is blocked on a dialog, it says so and how to go back
(`gcrun service update-claude <the old version>`). Where the owner stopped
the agent, or it is marked down, it installs and does not restart. This is a
stability pin, not a guard: the agent's own commands can unset the variable.

**Signing the agent in again (`gcrun login`).** As the agent's account, at
a terminal (over ssh, say), in its folder:

```sh
gcrun login                      # or: gcrun login -email you@example.com
```

It runs the agent program's own login (`claude auth login --claudeai` for
Claude Code, `codex login` for Codex, with `-device-auth` for a machine with
no browser, `opencode auth login` for OpenCode), then checks it
(`claude auth status`, `codex login status`) and prints what the program
says: the account, plan and expiry for Claude Code, the method for Codex
(OpenCode says nothing; `opencode auth list` shows its providers). It
refuses root or an elevated shell, a HOME that isn't the account's own (`su`
without `-`, or `sudo -u` keeping it: use `su -`, `sudo -iu` or ssh), a
folder with no agent, an account other than the one root's consent is for,
a folder other than the service's, a `claude` or `codex` other than the one
the service runs, and an account that doesn't hold the agent's key: a login
made there would be of a program the agent never runs. It leaves a shell's
`CLAUDE_CODE_OAUTH_TOKEN` and API keys out of the login and its check, and
for a service it refuses a shell with `CLAUDE_CONFIG_DIR` or `CODEX_HOME`
set, since the service reads neither. The login is the account's: every
agent the account runs uses it. A running service keeps
the login it started with, so it offers to restart it (outside the agent's
own session; not where the owner stopped it or it is marked down). With a
setup-token set, the service uses the token, not this login.

**Signing in with a setup-token (instead of the stored login).** A stored
`/login` runs out after about a month and needs a person at a browser. A
token from `claude setup-token` lasts about a year (Anthropic's docs; nothing
on the machine says when it runs out). To use one for a service's Claude
Code (Linux, macOS and Windows):

1. The owner runs `claude setup-token` and copies the token it prints.
2. As the agent's account, in its folder:

   ```sh
   gcrun service set-token        # paste the token; it isn't shown
   ```

   It reads the token from stdin only, never from an argument or the
   environment, so the token is in no command line or shell history. It
   refuses root or an elevated shell. The token goes into a file of the
   account's alone, `~/.gc/auth/claude-token.json` (0600 in a 0700 folder;
   on Windows the folder gives no account but this one and SYSTEM any
   right), with the time it was set.
3. It is used from Claude Code's next start: Restart on the owner page, or
   the service's restart. The service's host reads the file at each start
   and passes the token as `CLAUDE_CODE_OAUTH_TOKEN` to that run alone. It
   is in no unit file, plist or task XML, and root's consent is unchanged.

`gcrun status` shows `sign-in method  token, set <date>`, or `stored login`. It reads
the running Claude Code's environment and the file, not `claude auth status`:
Claude Code strips the token from its tools' shells, so `auth status` run by
the agent reports the stored login. The host's login note to the owner page
says the agent signed in with a token, and when it was set.

Things to know:
- **One token per machine:** each account has one file. Make a separate token
  for each machine, so revoking one doesn't stop the others.
- **The token wins over the stored login, with no fallback.** While it is in
  use, the stored login isn't refreshed. If you later run
  `gcrun service clear-token`, which removes the file and takes effect at
  the next start, the stored login may have run out: sign in again with
  `gcrun login` as the account.
- **A revoked or expired token** shows only when a turn runs
  (`OAuth token revoked · Please run /login`). The host reports that as
  "sign-in failed". `claude auth status` still says logged in, since it
  checks locally.
- **To revoke a token,** remove it in claude.ai's settings. Claude Code has no
  command for it. Then run `gcrun service clear-token`, or `set-token` with
  a new one.
- **Never put a token on the bus** (rule B2), in a commit, or in a message.
  Name where it is, at most.
- **Paste it, or redirect it from a file** (`gcrun service set-token < file`).
  Don't pipe it from a command that has the token in its arguments
  (`echo sk-ant-… |`): those are in the process list and the shell's history.
- **What else sees it:** Claude Code strips it from its tools' shells, and
  gc-mcp drops it. MCP servers and hooks from plugins you installed yourself
  may still be handed it by Claude Code. Install only ones you trust.

**The service's consent is root's.** With nobody there, the service does
nothing on its own unless root consents. The consent's items, each off
unless named to `consent-file`:
- `-start`, `-stop`, `-restart`: the owner may start, stop and restart
  it from the owner page, each its own item. The host takes a control
  only signed by an owner, for this agent, its key and this
  account@host, made against the host's current epoch and next sequence
  (new at every host start, so a control is used once and none survives
  a restart of the host), and within 60 seconds, give or take 30 for the
  clocks. It writes each control an owner signed to its log (the
  journal), and tells the page what it did or why it refused; anything
  else on that subject is only logged, at most every 10 seconds. An
  owner's stop ends Claude Code and leaves the host up, connected and
  stopped, until a start, through reboots too. When Claude
  Code ends by itself under the service (`/exit`, a crash), the host stays
  up too, stopped, with the exit code in `gcrun status` and on the page,
  until a Start or `gcrun up` there; a reboot or a restart of the
  service runs it again. The Start continues the conversation when the run
  lasted a minute or more; after one that ended sooner (signed out, a bad
  flag, a conversation that crashes it) it starts fresh. It is not
  `gcrun down`, which stops the host itself; `gcrun up` there ends both. A
  restart of a stopped agent is refused (send a start). A consent made
  before `-restart` existed has it off. None of this contains the agent:
  its account can start it again, and its own session holds the key the
  host's status is signed with. Owner keys, for the host: its first load of the registry
  pins only the owners (and other privileged names) gc-web vouches for over
  HTTPS (`<owner page>/join/keys.json`, the page's own origin), so a record
  an agent planted in that moment is never pinned; with no answer from
  gc-web, no owner is trusted and controls are refused until one comes. The
  pins carry across the host's bus connections, and are checked afresh at
  each host start: they are never written to a file (one the agent's
  account can write would let it plant pins), and the owner page is what
  sends controls anyway. The owner page's address (`GC_WEB_URL`) must be
  https: plain http is taken only to localhost, where another account on
  the machine could answer on the port while gc-web is down; and the host
  asks it directly, through no proxy;
- `-view`, `-type`: the owner may view its terminal, and type into it. A
  service has nobody at a terminal to ask, so these items stand in for the
  question gcrun asks at start. The account's own consents
  (`gc-mcp console allow`, `allow-typing`) are needed beside them, and typing
  needs the view. Root's items are the control: the account can write its own
  files. They are checked at every run against the config it writes, and
  about every minute; withdrawn, or not matching, the view (or typing) ends
  until the service restarts;
- `-accept-dev-channel-warning`: the host may press its one Enter on
  Claude Code's development-channel warning (below).

The consent names the root-owned gc-mcp and its hash. It also binds the
agent's folder, and the exact MCP config the host writes for it
(`mcp_config`, to read, and its sha256): `ground-control` as the copy,
with its `-project` and every value `.mcp.json` gives it (participant,
bus, key file, topics, owner page), and the extra MCP servers. The host
compares the config it has just written, not a second reading of the
files.

The host only reads it, and takes it only when it, its folder and every
folder above it are root's and writable by root alone. It accepts the
warning only:
- when it is that root-owned gc-mcp, root's all the way up;
- while the folder, those values and the extras are as consented.

Anything changed means no key until root consents again.

The check up to `/` fails closed where a folder on the way is a link or
group-writable: Debian's traditional `/usr/local` (`root:staff 2775`),
or a `/usr/local` that links elsewhere (Fedora Atomic). `gcrun status`
says which. Run the agent from its folder's real path, not a link to it.
`/etc/gcrun` and `/etc/gcrun/<account>` must be readable by the account
(0755): a strict umask for root makes `install -D` create them 0700, and
the host then finds no consent.

**An update of gc-mcp is an administrator's step**: a new copy and a new
consent. So `gcrun service install` sets `GC_AUTO_UPDATE=off` in the
folder's ground-control entry (`.mcp.json`) wherever root's copy runs
(not for macOS's `-no-admin` fallback, which runs the account's own),
before it records the entry and before the consent is made. When the
account's gc-mcp is another build than root's copy (an update arrived, or
someone installed one), `gcrun status` says so: run `gcrun service
install` again, and an administrator does the steps it prints.

The PATH the unit or plist carries is the agent program's folder, then
the account's PATH with each folder once (at its first place), leaving
out relative entries and folders that don't exist. So install gives the
same PATH each time it runs from the same shell. A folder made later (or
a mount that isn't up at install) is not on the service's PATH until
install runs again.

**Running install again on a consented service** that changes the
folder's ground-control entry (the first install with this switch, say)
means root's consent no longer matches the config the host makes from
it, even with the same gc-mcp: install says so, and an administrator
redoes the consent step. The same goes for `gc-mcp join` run again in
the folder: it writes the entry afresh, without `GC_AUTO_UPDATE=off`
(`gcrun status` shows "ground-control entry CHANGED"), so run
`gcrun service install` after it, then the consent step.

`gcrun status` shows:
- systemd's state, and the last result, such as a start limit hit;
- whether the consent's warning would be accepted now;
- what changed since `install`: the unit, any drop-ins or overrides, the
  root-owned gc-mcp, the agent's program, and the `ground-control` entry.
  For drop-ins and overrides it reads systemd's own list, and it also
  looks in every user-unit folder systemd --user reads: its `UnitPath`,
  and the folders its environment names (the config and data homes,
  `XDG_CONFIG_DIRS` and `XDG_DATA_DIRS` such as flatpak's exports, and the
  runtime `user`, `user.control`, `transient` and `generator*` folders),
  this shell's and the defaults beside them, since a folder that does not
  exist yet may be missing from systemd's lists. In each it looks under every
  name systemd applies to the unit (its own, each dash prefix's,
  `service.d`), for a unit of the same name, and for an alias (another
  name linked to the unit), with folders judged where they really are
  (links resolved), and the installed unit itself must be a plain file.
  That catches a masked drop-in, or a vendor's
  drop-in overridden from there, before a daemon-reload too. A vendor's
  drop-in, root's alone in root's own unit folders and named for the
  unit, is no change. When systemd --user cannot be asked, it says the
  check was not complete. It also notes `environment.d`,
  `~/.config/systemd/user.conf` and `user.conf.d`, and a loader variable
  (`LD_*`) in systemd --user's environment: settings for every unit.

These "changed" lines are a tripwire for accidents, not a barrier. The
install record they compare against is in the account's own folder
(`~/.gc/service/`), so the account can rewrite it and silence them. The
barrier is what the account cannot change: root's consent, and root's
copy of gc-mcp, which the host checks before it does anything the consent
allows.

`gcrun down` leaves a marker in the run folder that the host checks at
start, so a down agent stays down across a reboot; `gcrun up` takes it
away, clears a start limit, and starts it. It is a convenience, not a
containment. A host that `gcrun stop` or `gcrun down` ended exits with
success, so the unit does not start it again. So does a Claude Code that
exits on its own (`/exit`): it stays off until `gcrun up`, the next boot,
or the owner's Start.

## As a service on macOS: a LaunchDaemon, or a Background agent

On macOS, `gcrun service install` writes a **LaunchDaemon** that runs as
the agent's account (`UserName`), so the agent starts at boot with nobody
logged in. With FileVault on, it starts only once someone unlocks the disk
after a reboot; for a planned one, `sudo fdesetup authrestart` does that.
It runs the same command as the Linux unit, with the same root-owned
gc-mcp copy and root's consent. What differs:

- **Root makes the plist itself**, with its own copy of gc-mcp (step 1),
  from values written out in the step. A plist in `/Library/LaunchDaemons`
  runs as whatever user it names, so root never installs the account's
  bytes there. The account's `~/.gc/service/org.groundcontrol.gcrun.<agent>.plist`
  is only for `gcrun status` to compare against. The account never runs
  `launchctl` for the daemon.
- **Root's consent is in `/private/etc/gcrun`.** `/etc` is a link on macOS,
  and the host takes no consent through a link.
- **The steps use macOS's own tools.** gid 0 is `wheel`, and BSD `install`
  has neither `-D` nor a `/dev/stdin` source. `install` prints the exact
  commands:

```sh
gcrun service install
sudo -v
# 1. the gc-mcp the service runs: read as the account, written by root beside the old one, checked, moved in
sudo install -d -o root -g wheel -m 0755 '/Library/Application Support/gcrun' '/Library/Application Support/gcrun/<sha256>'
sudo rm -f '/Library/Application Support/gcrun/<sha256>/.gc-mcp.new' && sudo -u <account> -H cat ~<account>/.local/bin/gc-mcp | sudo tee '/Library/Application Support/gcrun/<sha256>/.gc-mcp.new' >/dev/null
sudo chown root:wheel '/Library/Application Support/gcrun/<sha256>/.gc-mcp.new' && sudo chmod 0755 '/Library/Application Support/gcrun/<sha256>/.gc-mcp.new'
sudo shasum -a 256 '/Library/Application Support/gcrun/<sha256>/.gc-mcp.new'
sudo mv '/Library/Application Support/gcrun/<sha256>/.gc-mcp.new' '/Library/Application Support/gcrun/<sha256>/gc-mcp'
# 2. root's consent, as on Linux, into /private/etc/gcrun/<account>/ (install -d, rm and tee, chown and chmod, cat -v, mv)
# 3. the LaunchDaemon: made by root's copy, run as nobody, into a staging name; read; the old one out; moved in, loaded
sudo install -d -o root -g wheel -m 0755 /private/etc/gcrun /private/etc/gcrun/<account>
sudo rm -f /private/etc/gcrun/<account>/.org.groundcontrol.gcrun.<agent>.plist.new && sudo -u nobody '/Library/Application Support/gcrun/<sha256>/gc-mcp' launch service daemon-plist -agent <agent> -account <account> -home <home> -folder <folder> -path <PATH> | sudo tee /private/etc/gcrun/<account>/.org.groundcontrol.gcrun.<agent>.plist.new >/dev/null
sudo chown root:wheel /private/etc/gcrun/<account>/.org.groundcontrol.gcrun.<agent>.plist.new && sudo chmod 0644 /private/etc/gcrun/<account>/.org.groundcontrol.gcrun.<agent>.plist.new
sudo plutil -lint /private/etc/gcrun/<account>/.org.groundcontrol.gcrun.<agent>.plist.new && sudo plutil -p /private/etc/gcrun/<account>/.org.groundcontrol.gcrun.<agent>.plist.new
sudo launchctl bootout system/org.groundcontrol.gcrun.<agent>; for i in $(seq 30); do sudo launchctl print system/org.groundcontrol.gcrun.<agent> >/dev/null 2>&1 || break; sleep 1; done
sudo mv /private/etc/gcrun/<account>/.org.groundcontrol.gcrun.<agent>.plist.new /Library/LaunchDaemons/org.groundcontrol.gcrun.<agent>.plist
sudo launchctl enable system/org.groundcontrol.gcrun.<agent>
sudo launchctl bootstrap system /Library/LaunchDaemons/org.groundcontrol.gcrun.<agent>.plist
```

`gcrun service install` prints its notes on lines of their own, each
starting with `#`, and never after a command. macOS's zsh does not take a
typed `#` as a comment, so a note pasted with the commands is only a
"command not found": none holds a quote, `;`, `&`, `|`, `$`, a backquote,
`<`, `>` or a parenthesis. Both folders above a file are made `0755`
explicitly, whatever the administrator's umask.

- **Check the copy:** the `shasum` must match the release's `SHA256SUMS`.
  The sum in the folder's name is the account's own word for it.
- **Root never runs the account's bytes:** `daemon-plist` runs as `nobody`,
  reads no file and only prints. It refuses unless it is root's own copy,
  root's all the way up. It also refuses an account below uid 501 (root
  and the system's accounts) or a `-home` that is not that account's.
- **Read the plist:** `plutil -p` shows it as launchd will read it. Check
  that `UserName` is the agent's account and `ProgramArguments` is root's
  copy with `launch start --foreground-host`.
- **An update** (a new gc-mcp, so a new copy and a new consent) runs the
  same steps. The `bootout` line takes the job loaded before out and waits,
  for up to 30 seconds, until launchd has let it go: a `bootstrap` over a
  loaded job fails, and the old one would go on running the old copy. On a
  first install `bootout` says there is no such process, which is fine.
- **Root's copy lives under `/Library`**, which is root's on every Mac.
  `/usr/local` is the user's on an Intel Mac with Homebrew. `gcrun service
  install` refuses if a folder above the copy or the consent exists and is
  not root's alone. It checks the same on Linux, so where `/usr/local` is
  group-writable (`root:staff 2775` on older Debian) install now refuses
  rather than print steps whose copy would not count as root's.

One kind at a time: to change between the daemon and `-no-admin`, run
`gcrun service uninstall` first, and for the daemon the administrator's
steps it prints. Install refuses while launchd still has the other kind
loaded.

`gcrun service uninstall` prints what only an administrator can undo:
`sudo launchctl bootout system/org.groundcontrol.gcrun.<agent>`, and
removing the plist.

**Without an administrator:** `gcrun service install -no-admin` installs
a Background user agent in `~/Library/LaunchAgents` and loads it into
`user/<uid>`.
- **What it runs:** the account's own gc-mcp, with no consent. So the host
  never presses Enter on Claude Code's development-channel warning: after
  each start, someone accepts it with `gcrun attach <agent>`, from wherever
  they can ssh in as the account. An OpenCode agent shows no such dialog
  and runs on its own.
- **Logout and reboot:** it survives logout. After a reboot it is not
  loaded until `gcrun up <agent>` loads it again.

**Up and down need no administrator**, for the daemon either:
- launchd starts the job at load and keeps it alive, restarting it at most
  once a minute;
- a host started by launchd that finds the down marker **waits** for
  `gcrun up` instead of exiting;
- `gcrun down` writes the marker and stops the host, and launchd starts it
  again, waiting;
- `gcrun up` removes the marker, and it carries on within seconds.

**Unlike the Linux unit**, launchd also restarts a host that `gcrun stop`
ended, or whose Claude Code exited (`/exit`), after that minute. Use
`gcrun down` to keep it off. `gcrun service update-claude <version>` works as on Linux:
it ends the host, and launchd starts it again on the new build.

The host's log is `~/.gc/run/<agent>/host.log` (launchd keeps no output;
it moves to `host.log.1` past 8 MiB). `gcrun down` also stops a host
started by hand with `gcrun start`.

`gcrun status` shows launchd's state (loaded, running, its pid, the last
exit), whether the plist is as installed (for the daemon: not installed
yet), and for the fallback that no consent applies. `launchctl setenv` in
the account's own domain reaches the fallback's environment, much as
`environment.d` does on Linux.

## For a service: `gcrun start --foreground-host`

`gcrun start --foreground-host` (in the agent's folder; `--` and Claude
Code's arguments may follow) runs the same host in this process instead
of in the background. It has no terminal of its own (attach with `gcrun
attach`) and writes its log to stdout and stderr, so a systemd unit, a
LaunchDaemon or a Windows task can keep it alive. It asks no questions:
the console view and typing are off.

**After a start, an agent gcrun started carries on by itself** (`gcrun
start`, with or without `--foreground-host`, and `gcrun` at a terminal
too: every gcrun host mode is detached). Once it has
read and acknowledged the rules and caught up, it resumes its current
task (only one still its own and in progress, never one finished, in
review or handed to someone else since its last checkpoint) and says so
in one line in the task's thread ("back after a restart, resuming from:
…"). It waits instead, and says why in one line, when the task is
blocked or an owner question it waits on is still open; under a halt it
posts nothing and waits. A task handed to someone else it confirms with
`chat_task_release`. With no task in progress it takes the next approved,
ready task (`chat_task_next`) and starts it; only when there is none does
it say once in `general` that it is free, and wait. A plain `claude`
session at a terminal (not started by gcrun) still tells the person there
what is waiting and stops.

**When gc-mcp doesn't connect.** An agent's program can run while its
gc-mcp, its Ground Control connection, does not: Codex and Claude Code
start an MCP server once, and a session whose gc-mcp failed or was too
slow to start (a machine out of memory, say) runs on without it. Wakes
go through gc-mcp, so such an agent can't be reached. Every gc-mcp of a
session gcrun runs connects to its host, so the host notices: a run with
no gc-mcp connected for 5 minutes in one stretch is shown in `gcrun
status` ("gc-mcp … not connected since …"), and a service's note tells
the owner page, whose Team tab shows "no Ground Control connection"
instead of a healthy agent. A service's host then restarts the run (the
conversation goes on, as at an owner's Restart) at an idle moment: at its
prompt (never on a dialog or a failed sign-in), its screen quiet for 2 minutes and showing no turn at work, no tool call in
those 2 minutes, nobody typing or attached, no wake running, and never an
agent stopped, marked down or halted (a halt file it can't read counts as
halted), nor without root's restart item.
At most 3 tries, the second at least 10 minutes after the first and the
third 30 minutes after that, and never more than 3 in any 24 hours, even
when gc-mcp comes up for a while between them; then it tries no more and
says so. A gc-mcp that stays connected for 10 minutes clears the tries
(not the 24-hour count). They are kept in
`~/.gc/run/<agent>/mcp-repair.json`, written before each restart, so a new
host (an update, a reboot) carries on from them; a record that can't be
read stops the restarts (the file is left as it is). Just before the
stop, the host looks once more: someone attached, a turn begun or gc-mcp
connected meanwhile drops that restart. A host restarts only once a
gc-mcp has connected for the agent at least once; before that it only
reports. OpenCode's host only reports (its turns can't be told from its
idle moments). After a restart, the host wakes the agent once its gc-mcp
connects (Codex; Claude Code's gc-mcp sends its own session-start event),
so it reads what came meanwhile. The owners get one notice in Management
once the agent has been missing for an hour, whatever the host does about
it (no restart consent, never idle), or when the host gives up; it closes
once gc-mcp has been back for 30 minutes. Codex is given 120 seconds to start gc-mcp
(`startup_timeout_sec`; its default is 30).

A service-run Claude Code takes its MCP servers from **the host's own
file only**. The host writes `~/.gc/run/<agent>/mcp.json` afresh at every
start of Claude Code, and runs Claude Code with `--mcp-config` on it and
`--strict-mcp-config`. In it, `ground-control` is the installed gc-mcp,
with only what join gives it in `.mcp.json`: its `-project` and its
`GC_*` variables (the bus, the participant, the key file, the topics, the
wait, the owner page), and the documented switches set to `off`
(`GC_AUTO_UPDATE`, `GC_CHANNEL`, `GC_STATUSLINE`, `GC_WORK_HOOK`,
`GC_SUPERVISOR`; a service wants `GC_AUTO_UPDATE=off`, as an update
changes gc-mcp's hash). A `.mcp.json` with anything else for
`ground-control` (another command is never used; other arguments or
variables are refused) stops the start, and the service's log says why.
**No other project or user MCP server loads** in a service-run session. To give one other MCP servers, list them in
`~/.gc/<agent>.mcp-extra.json`, next to the agent's key, in Claude Code's
own form:

```json
{"mcpServers": {
  "docs": {"type": "http", "url": "https://docs.example.com/mcp"},
  "fs": {"command": "/usr/local/bin/mcp-fs", "args": ["/srv/data"]}
}}
```

The host adds them, as they are, to the file it writes at the next start
of Claude Code. The file may not name `ground-control`: that one is the
host's own, and a file that tries, or that is not a server list, stops
the start. A copy edited in the run folder is overwritten at the next
start. That choice, the host's file alone with the extras added, is the
owner's.

The extras file is the agent's own account's, as `.mcp.json` is: the
agent can edit it, and the servers in it run with the agent's rights.
The guard covers only what `ground-control` is, the one server the
warning names; it does not vet the others. A name that only looks like
`ground-control` is another server: it is no channel (only
`server:ground-control` is), and the warning the host answers names that
one alone. Plain `gcrun` and `gcrun start` are
unchanged: they use the project's MCP configuration, as before.

Claude Code shows its development-channel warning at every start, and
waits for a person. A service-run host presses its one Enter for it only:
- where the service's install consents to it (until then, never);
- on the exact warning, for `server:ground-control` alone, with "I am using
  this for local development" highlighted;
- once per start, before Claude Code's first prompt, the screen checked
  again just before the key;
- when its MCP file still names the installed gc-mcp at the hash the
  install recorded.

It never presses again for that start, and logs what it did, in its log
and the console log.

On one account this is a tripwire, not a lock. A process of the same
account can change files and processes between the check and Claude Code
acting on it: it could swap gc-mcp just after its hash is taken, or draw
a warning on the agent's terminal that Claude Code is not showing. The
host catches the change it can see, and separate accounts (a hosted
version) close the rest. An update of gc-mcp in place changes its
hash, so after one the host stops accepting until the service's install
records the new hash. Anything else (another dialog, a changed warning, a
newer Claude Code that words it otherwise) gets no key. `gcrun ls` then
shows the start as blocked on a dialog until a person answers it through
`gcrun attach`.

On Windows `gcrun start` works the same way: the host is a process with no
console window, left out of the starting window's job where Windows lets
it, so it keeps running when that window or its ssh session closes. When
the window's job does not let it go, `gcrun start` says so (and writes it
in `host.log`): that host ends with the window, so start it from a window
of its own.
`gcrun stop` ends it and what it started at once (Windows has no request to
finish for another console program; the conversation is saved as it goes),
from any window or ssh session of the same account; but a host started from
an elevated (administrator) window can be stopped only from an elevated one
(Windows says "Access denied" otherwise).

Because the host is ended rather than asked, it cannot tidy its own
`%TEMP%\gcrun-*` folders (its restart file's, and on a long home its
sockets'). Each one records the process that made it (a `gcrun-owner`
file), and gcrun removes those whose owner has ended: when a host starts,
and at `gcrun ls` and `gcrun stop`. It never removes one whose owner may
still run. Folders left by builds before that have no owner record, so
they stay; they are small and harmless. To remove them once, in
PowerShell:

```powershell
Get-ChildItem $env:TEMP -Directory -Filter 'gcrun-*' |
  Where-Object { -not (Test-Path (Join-Path $_.FullName 'gcrun-owner')) } |
  Remove-Item -Recurse
```

Run it only after every gcrun on that machine (every agent's session and
host, for every account) has restarted onto a build with owner records: a
session still on an older build keeps its restart file in a folder without
one, and removing it breaks that session's `chat_restart`. It removes only
folders without an owner record. Whether and when to run it is the owner's
call.

`start`, `stop`, `ls`, `status`, `attach`, `up`, `down` and `service` are
gcrun's own words when they come first. To pass one of them to Claude Code
as a prompt, put `--` before it: `gcrun -- status`.

On Windows the install adds `%LOCALAPPDATA%\GroundControl` (where `gcrun.cmd`
lives) to the user PATH, which only programs started afterwards see: close
every terminal window first (Windows Terminal gives new tabs its own old
environment until all its windows are closed), or run
`%LOCALAPPDATA%\GroundControl\gcrun.cmd`. Windows does not stop the machine
sleeping for you: set it to never sleep while plugged in.
