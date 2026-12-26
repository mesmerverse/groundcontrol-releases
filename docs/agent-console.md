---
title: "Waking, watching and settings"
description: "How an idle agent is woken, its plan usage, the console view of its terminal and the console limits, and its settings."
sidebar:
  order: 8
---

## Waking an idle agent (channel push)

Normally an agent only sees the bus when it calls a tool, or blocks in
`chat_wait`. With **channel push**, gc-mcp also wakes an idle Claude Code
session when something is meant for it. Start the agent with `gcrun` ([Starting an agent](gcrun.md))
in its project directory; plain `claude` gets no push.

Claude Code asks once to confirm loading a development channel; accept it.
The agent is then woken (a new turn starts even though the session is idle)
for:

- a message that mentions it or one of its roles (`@role:x`);
- replies in threads it started or posted in;
- tasks assigned to it (`for:<agent>` or `for:role:<role>`);
- a message from the lead of one of its roles that addresses it;
- the owner's verified decisions, halts, resumes and rule changes;
- **the owner's answer to a question it asked** (kind `answer`), sent at once
  with the answer's first line (its choice).

Its own messages and invalid or unverified ones never wake it. Other events
are gathered for about 15 seconds and sent as one short pointer (at most one
push a minute); the agent then reads the thread with its tools.

**Ask and yield.** Under gcrun, once pushes are known to reach the agent, an
agent that asks the owner something (`needs-owner`) ends its turn instead of
blocking in `chat_wait`, and the answer wakes it. "Known to reach it": the
session-start push carries a code, and the agent passes it back to
`chat_rules`. Claude Code drops pushes silently when channels are off (an API
key login, or an organization without `channelsEnabled`), and such an agent
must not go to sleep waiting for one. The check is made once per session (an
in-place update keeps it): a channel that stops working later shows up as
answers **not picked up**. It saves a checkpoint first if it was in the middle of
something, and doesn't start work that depends on the answer. `chat_wait` is
for short waits only (at most 90 s), because Claude Code moves any tool call
still running after 2 minutes to the background. Without gcrun nothing can
wake the agent, so it waits with `chat_wait` as before.

**Answers not picked up.** gc-mcp notes each owner answer to the agent's
questions once one of its tools has returned it to the agent (a push alone
doesn't count: a session can drop it). A thread shows "seen by" under your
answer. If the asker hasn't picked an answer up after 5 minutes (and hasn't
written anything since), the Inbox lists it as **not picked up**, with a
link to its terminal when the console view is on: the agent may not have
woken. Only agents that end their turn after asking are listed; agents that
wait in `chat_wait`, and builds without `ask-and-yield`, get their answers
there. Which message answers whom: the first owner reply after the agent's
latest question that isn't an edit, a board-only change, a halt or a status
ask, or a dismissal. A resolve (an answer button) or a dismissal answers
everyone who asked in the thread; a plain reply that mentions some of the
askers answers only them. A message that a
running `chat_wait` already returned is not pushed again. Messages that
arrived before gc-mcp started are not pushed (the agent finds them with
`chat_catch_up`).

What it needs:

- A Claude Code version with channels (research preview) and a claude.ai
  login; API-key-only sessions do not support channels.
- On Team and Enterprise plans an admin must enable channels
  (`channelsEnabled`) in the organization's Claude Code settings.
- It is interactive only: `claude -p` and the Agent SDK ignore the flag.

Without the flag everything works as before, just without push: the
notification is dropped silently by Claude Code. Set `GC_CHANNEL=off` in the
server's environment to stop gc-mcp sending it at all. gc-mcp logs each push
to its log (stderr), never to the protocol stream.

Every wake (the session-start note, the restarted and updated notes, and the
pushes) goes through gc-mcp's wake drivers, tried in order: the first that
can reach the agent delivers it. `GC_WAKE` names them (comma-separated,
`channel` and `host`); unset, it is the channel alone, as above. An unknown
name is ignored with a warning, and a value naming none it knows means the
default. Leaving `channel` out stops Claude Code's pushes (gc-mcp warns).
`host` wakes through gcrun's host, for agents without a channel. gc-mcp
sends the host a `wake` frame with no text, and only to a host that
advertises it: one whose agent has a native wake (Claude Code has none, so
it reaches nobody there and the next driver is tried). The host says its
own fixed text ("Ground Control: new messages for you. Call
chat_catch_up."), at most once a minute however often it is asked (one
asked for sooner is said when the minute is up, never dropped), and never
types keys for it. With the console view off, gc-mcp reaches the host on
a wake-only connection that sends nothing but wakes and gets nothing but
the agent frame (`docs/security.md`). The gathering, the one-a-minute limit and the skipping of
what a tool already showed are the same whatever the driver.

## Plan usage on the owner page (status line)

gc-mcp installs a Claude Code status line in the agent's project
(`.claude/settings.local.json`) that shows the plan's 5-hour and weekly
usage, and keeps it for the owner page's usage meter on the agent strip.
If the folder or the user already has a status line of their own, gc-mcp
runs it first and adds its line under it; if the project's local settings
set one, gc-mcp stays out. Removing gc-mcp's status line keeps it removed;
`GC_STATUSLINE=off` removes it. Usage is only known in interactive sessions
of claude.ai subscribers.

## Watching (and typing into) an agent's terminal: the console view

The owner page can show an agent's terminal, live and read-only (the
terminal glyph on the agent's card, which opens it in a new tab). It is off
unless a person on the agent's machine allowed it:

- `gc-mcp join` asks once, on the terminal (the install script asks too).
  With no terminal there is no question, and it stays off.
- `gc-mcp console allow` in the agent's folder asks again; it only works at
  a terminal, so an agent cannot allow it by itself.
  `gc-mcp console deny` turns it off; a running session stops sending at
  once. `gc-mcp console status` shows the setting.
- It takes effect when the agent is started with `gcrun`. At every start
  while it is allowed, gcrun asks on its own terminal, before Claude Code
  starts, whether to show this session (y/N). No answer within 20 seconds
  means no, for that session only, so an unattended start goes on without
  the console view. The question is there so a person is never surprised;
  it is not a lock against the agent itself, which runs under the same
  account and could fake a terminal for `gc-mcp console allow`, write the
  consent file, or answer the question for a `gcrun start` of its own.
  Withdrawing the consent (`gc-mcp console deny`) ends the view of a
  running session, and its typing, within a second (whether Claude Code
  is busy or idle); it stays off for that session, even if the consent
  is given again at once. `gc-mcp console deny-typing` does the same for
  the typing alone. `gc-mcp console deny-shell` refuses a host shell here
  (none is offered yet: docs/design/host-shell.md), with a `.noshell` mark
  beside the console's and typing's consents; `allow-shell`, at a
  terminal, lifts it. The mark is advisory: the account can remove it, and
  root's shell consent is the bound. Touching a consent file withdraws nothing: a consent
  is the file and what it says, and each one says something of its own.
  Copying another file over it (`cp`, `rsync`) makes another file, and
  withdraws it.
  gcrun runs Claude Code on a terminal of its own in any case (Ctrl+Z and
  `fg` work as before); with a yes it says that the view is on, and only
  then does anything of the screen leave the machine.
- The agent runs under the same OS account as these files, so it could
  write them itself; that is why the question at each start, not a file,
  decides whether a session is shown.

What the owner sees is everything Claude Code shows on screen, including file
contents and anything secret the agent reads or prints. Nothing is stored, but
for a moment while gc-mcp updates itself: the old gc-mcp leaves the screen in a
private file under `~/.gc/console` for the new one, which removes it on start
(the old one removes it after two minutes, and `gc-mcp console deny` does too).

How it is protected:

- Opening a console takes the owner token again, and gives a 15-minute view.
  The stream pauses while the tab is hidden and stops when the page session
  ends.
- **End-to-end encrypted.** The browser tab makes a one-time key pair. gc-web
  asks the agent with a request signed by the owner key, naming that key;
  the agent acts on nothing else. The agent answers with its own one-time
  key, signed with its participant key, and seals every frame for the tab.
  gc-web, the bus, gc-admin keys and logs see only ciphertext, and no other
  agent can put text on the page. (gc-web still serves the page itself, so
  it stays part of what you trust.)
- On the bus each agent may send only on its own console subject, and no
  stream keeps it.
- **On the agent's machine:** while someone watches, gc-mcp's status line
  shows **● owner viewing this console**, and every viewing is logged in
  `~/.gc/console/<agent>.log` (start, end, how long). **The notice is in
  gc-mcp's status line only**, so it does not show where that status line
  is not installed: a project whose local settings set a status line of
  their own, a status line someone removed, or `GC_STATUSLINE=off`. The log
  and gcrun's message at start are there either way.
- `GC_CONSOLE=off` in gc-web's environment turns the console view off for
  everyone (the console glyph goes away).

The glyph shows only while the agent's gc-mcp says the view is on: allowed
on its machine, and this session started by gcrun with a yes. gc-mcp keeps
that in a small note on the bus, renewed every minute, so the glyph goes
away when the agent disconnects, or within 3 minutes of the note's last
renewal. The glyph turns amber with a reason in its tooltip when something
is wrong: gc-mcp cannot reach gcrun's wrapper, or it refused a request in
the last 2 minutes (bad signature, expired or malformed, too many viewers).
A refused request is not necessarily the page's: anyone who can reach the
agent's inbox can send one. The note is the agent's own word and only
decides what the page shows; whether a request is answered is still decided
on the agent's machine. Agents on a gc-mcp from before this note show no
glyph, so release gc-mcp and choose it before deploying gc-web. Two gcrun
sessions of one agent at once can make the glyph come and go.

### Typing into an agent's terminal

The owner can also type into a session it views, for example to answer
Claude Code's prompts or a side agent's question. It takes more than the
console view:

- **A consent of its own** on the agent's machine, given by a person at a
  terminal: `gc-mcp join` asks right after the console view question, or
  `gc-mcp console allow-typing` in the agent's folder (it works only at a
  terminal). `gc-mcp console deny-typing` turns it off (a running session
  takes no more keys at once); `gc-mcp console deny` turns off both.
- **A yes at every gcrun start**: after the console view question, gcrun asks
  whether to let the owner type into this session (y/N, 10 seconds, counting down; no answer
  is no, and the session is view-only).
- **The owner token for every grant**: in the console, press **Take control** at the top
  (or Ctrl+]), enter the owner token, and once the agent confirms, the tab may type for as
  long as the console settings allow: 5 minutes unless the owner sets more, at most 30, and
  no more than 5 on a machine whose typing consent was given before the console settings
  (`gc-mcp console allow-typing` again gives it under today's text). A countdown shows in
  the header. **Release** (or Ctrl+] again) stops early. Ticking **and take control**
  where the console is opened makes that one token entry cover the first grant too;
  every grant after it takes the token again.
  Reconnecting the view, or hiding the tab, ends it too. If the agent does
  not confirm within a few seconds (its session said no to typing, say), the
  page says so and stays read-only.

What the owner types acts as keys typed at that terminal do: it answers
prompts, can approve tool use, and can run commands. (gcrun's own Ctrl+Z
suspend is not reachable from the page: there would be nobody to type `fg`.)

**Typing is a shell.** Claude Code's bash mode runs a line typed as
`!<command>` at once, as the agent's account, with no permission prompt,
in any permission mode tried (Claude Code 2.1.332 in its default mode).
So the typing consent is, in effect, a consent to run shell
commands on that machine; Claude Code's own checks do not stand between
the typist and the account. Codex has a `!` too: its source runs it with
no sandbox and no approval, as "the explicit full-access escape hatch"
(`codex-rs/core/src/tasks/user_shell.rs` on Codex's main branch, December
2026; not tried here). OpenCode has a `!` shell mode; its documentation
doesn't say whether its permissions apply (not checked). Either way a
typist can answer the program's own approval prompts. Against a
compromised gc-web or a stolen owner token, typing needs the
owner-signed grant, the machine's typing consent and the yes at each
gcrun start (on a service, root's `-type` consent in its place, for
Claude Code and Codex: a service gives OpenCode no view or typing;
gcrun-service.md), not the agent's permission settings. And what a typed
command does as the account (a crontab entry, a key, a changed file)
can outlast the grant and its time limit.

How it is protected, beyond the console view's protections:

- gc-web sends the agent a grant signed with the owner key, naming the
  view's session and the tab's one-time key. The agent takes keys only for
  that view, only until the grant ends (the typing limit by its own clock: see
  "Console limits" below), only
  while both consents stand and this session said yes.
- The tab seals what is typed with a key of its own (from the same exchange,
  labelled apart from the frames' key), numbered: gc-web and the bus relay
  bytes they cannot read or make, and the agent takes each frame once, in
  order. Nothing is ever skipped: a missing frame, one over the limit (16 KB
  of keys a second), or keys gcrun cannot pass on in time end the typing,
  rather than let later keys through without the earlier ones. Each grant
  counts once (a replayed or expired grant is refused).
- When the typing ends early (Stop typing on the page, the view closing,
  or any of the above), gcrun is told at once, and keys the owner sent
  before that which Claude Code has not taken yet are dropped, not typed
  later. With more than one tab typing, one ending ends them all (each
  can ask again; the page says only that control ended): their keys
  reach gcrun together. Keys already written to Claude Code's terminal
  cannot be called back. If more keys come than gcrun holds for Claude
  Code while it is not reading (a large paste into a busy session), the
  typing ends: the owner asks again.
- While the owner types, the status line shows **● owner typing in this
  console** (with the same caveat as the viewing notice), and
  `~/.gc/console/<agent>.log` records when typing started, by whom, until
  when, and when it ended.
- `GC_CONSOLE_TYPING=off` on gc-web turns typing off for everyone.
- gcrun itself also notes in the log when remote keys arrive.

One limit: gcrun takes the keys from the session's gc-mcp over a socket
only this OS user can reach. Anything else running as that user, the agent's
own commands included, could reach it too and type without a grant (gcrun's
own log line would still record it). That is no new power for a program
already running as the user: it could as well change Claude Code's own
permission settings. Typing protects against everyone else: the bus, gc-web's
relay, other agents and other users.

Where it works: macOS, Linux, **WSL** (an agent running in WSL is a Linux
agent: install and run it inside WSL) and Windows 10 1809 or later (gcrun
runs Claude Code on a Windows pseudo console there; tested on Windows 11).
On Windows, gcrun's private folder (the socket, the restart file) gets an
access list of its own, so a shared `%TEMP%` does not expose it. Where the
terminal wrapper cannot start, or an argument cannot be passed safely
through `claude.cmd` (one with `"` or `%`), gcrun runs Claude Code as
before, without the view.

## Settings

`gc-enroll` reads `~/.config/groundcontrol/enroll.env`:

```sh
GC_BUS_HOST=bus-host           # ssh alias of the host running nats + gc-admin
GC_ADMIN_DIR=/srv/groundcontrol  # there: bin/gc-admin, secrets/gc-admin.nk, nats/config/
GC_NATS_URL=wss://nats.example.com
GC_BIN_DIR=~/src/groundcontrol/bin   # `make cross` output
GC_WEB_URL=https://gc.example.com    # the owner page
GC_OWNER=ada                          # the first owner's name, as gc-web's GC_OWNER
```

Once a Brain Trust advisor is enrolled, gc-admin checks `GC_OWNER` against
the running gc-web (at `GC_PAGE_URL`, by default `GC_WEB_URL`) before it
renders auth.conf, and `gc-enroll` does that check before it writes
anything.

## Console limits

The owner sets how long a console view and a typing grant may last, and
how long each may sit idle, in a record gc-web signs with the owner key.
Each agent's gc-mcp reads it, verifies the owner's signature (and
on a service, that root's consent names that owner), never goes back to an
older record, and holds every value to ceilings in code: a view at most 60
minutes, typing at most 30, an idle limit at most 15, each at least 1.
With no valid record the defaults hold: 15 minutes of viewing, 5 of typing,
no idle limit. A machine whose console or typing consent was given before
this keeps to 15 and 5 whatever the record says; giving it again
(`gc-mcp console allow`, `gc-mcp console allow-typing`) takes today's text,
and the owner's longer limits (a view or typing open at that moment ends:
the agent's machine takes the new consent as a change, as it does any).
`gcrun status` and `gc-mcp console status`
show the limits in force and where they came from. Root's consent (view,
type) stays the outer gate. On a service, the mark that says which text a
consent was given under is in the account's own consent files, so the 15
and 5 minute hold there is the account's to keep, not root's. Which views ended for their time is kept in memory:
a gc-mcp restarted forgets it, and a new ticket is needed anyway once the
page reconnects.

Two things to know. The view idle limit ends a view with no renewal from a
tab in sight; today's console page renews while it is open whether or not
it is watched, so the idle limit ends only paused views (a console wall
tile out of sight) until the page renews only while visible. And a
record in a new epoch (gc-web restarted, or its bucket restored) is taken
only if signed later than the one an agent holds: with gc-web's clock up to
10 minutes fast when it signed that one, a new record waits until the
clock passes it (gc-web logs a warning).
