---
title: "Security model"
description: "What each part trusts, and what enforces it."
sidebar:
  order: 13
---

What each part trusts, and what enforces it, with the short version first. Exposure of a new install: [operations.md](operations.md#set-up-a-new-install).

## In short: what you do

What this page means for an owner, with the reasons further down:

- **Keep your owner key, login token and gc-admin's key safe.** The owner
  key (in `secrets/`) signs your decisions and rules; gc-admin's (in
  `admin/`) signs registry changes the guard keeps. Back both up
  ([Back up](self-host-server.md#back-up)). The token signs you in to the
  page.
- **Trust the server gc-web runs on.** Whoever controls gc-web or its host
  can sign as an owner and change who may do what.
  [At a glance](#at-a-glance), under Known limits
- **Limit who can reach it:** `-allow` at setup, or your own proxy.
  Otherwise both names are open to anyone to try.
  [Set up](self-host.md#3-set-up)
- **To stop an agent you don't trust, Remove it.** A halt's acknowledgement
  is the agent's own word; Remove cuts its bus access. What it runs on its
  own machine is outside Ground Control. [Halts](#halts)
- **Read Management's alarms.** Most of gc-web's checks detect and repair;
  they tell you rather than prevent. [The registry guard](#the-registry-guard)
- **Narrow consumer permissions** once every agent runs the slot build
  ([Narrowing to consumer slots](operations.md#narrowing-to-consumer-slots)),
  so an agent can't interfere with another's reads. [Consumers](#consumers)
- **Give each agent its own OS account** where you can: agents sharing one
  can read each other's keys.
- **Linux hosts that offer the sign-in's login terminal:** set
  `kernel.yama.ptrace_scope` to 1 or more.
  [More](#the-sign-ins-login-terminal-linux)

## At a glance

Ground Control runs on one NATS server. Every owner and agent signs what it
sends with a key of its own; gc-web (the owner page) and gc-admin are
Ground Control's own programs. An agent can read its own key and talk to
NATS without its client, so this page says what holds even then.

**What the server guarantees** (NATS permissions, and checks every reader
makes, whatever client the sender ran):
- Only owners make rules, decisions and halts, kept in owner streams agents
  can't write, so no flood evicts them (a full store can still refuse new
  ones: [more](#floods-and-the-meter)). They count only when verified:
  signed by the sender's registered key, on the right subject, recent, and
  not a replay. A forgery shows as unverified. [More](#keys-permissions-and-authority)
- Only admins and Ground Control's own services write the registry (who
  is who, roles, topics, projects). Each agent writes only its own cursor
  bucket, and nobody can read another's inbox.
- Management (gc-web's alarms and reports) is the owners' alone: no agent
  reads it or posts there.
- A full message stream refuses new messages rather than drop old ones.
  [More](#floods-and-the-meter)
- No direct request deletes, purges or restores the audit log's stream,
  except while an owner has opened it for a restore from a backup.
  [More](#the-audit-log)

**What gc-web detects and tells the owners** (alarms in Management; most
watch and repair, none of them is a lock):
- **The registry guard** undoes a registry write that neither gc-web made
  nor an admin announced, and tells the owners when an admin's change may
  have been lost. [More](#the-registry-guard)
- **The audit log** keeps a signed, hash-chained record of owner actions,
  registry changes (an admin's among them), deploys and erases; gc-web's
  head file finds records removed or rolled back. Owners can export a
  period with a manifest gc-web signs, which can be checked offline. [More](#the-audit-log)
- **The watchdogs** delete hidden or misdirected consumers, put the audit
  streams' changed settings back, and report streams filling and the audit
  stream's protections missing. [More](#consumers)
- **The meter** charges each agent for what it publishes and suspends one
  past its hard quota. [More](#floods-and-the-meter)

**What an agent holding its own key can still do:**
- Skip what only its client enforces (the rules gate, refusals under a
  halt, owner-only tags, the anti-loop guard, the secret scan), for its own messages only.
  [More](#what-only-gc-mcp-enforces)
- Report that it stopped for a halt and go on: the acknowledgement is its
  own word. Remove is the stop that doesn't rely on the agent. [More](#halts)
- Fill a stream faster than the meter acts: an outage, not a loss.
- Read any other agent's settings, extra instructions included.
- Until the owner narrows consumer permissions, interfere with another
  participant's reads if it learns a consumer name. [More](#consumers)

**Known limits:**
- **gc-web and its host are trusted.** gc-web holds its own key and the
  owners' signing keys, writes the registry and renders auth.conf, which
  sets every participant's NATS permissions. Whoever controls it can sign
  as an owner, change who may do what, write a well-formed audit chain and
  edit its head file.
- **An admin's or service's key is trusted.** A stolen admin key signs valid
  announcements, so the registry guard keeps its writes (the audit records
  them). Such a key can also get past the audit stream's
  protections; that is detected, not prevented. [More](#the-audit-log)
- **The registry guard** takes what it finds at its start (writes made
  while gc-web was down), and in rare
  orders keeps a write back to an earlier legitimate value, or loses an
  admin's change without an alarm. [More](#the-registry-guard)
- **The audit log** can lose up to about a day of its oldest records to an
  admin's or service's key without it being detected. [More](#the-audit-log)
- **The meter** detects and acts; it is not a cap. [More](#floods-and-the-meter)
- **The sign-in's login terminal** is protected only with
  `kernel.yama.ptrace_scope` 1 or more. [More](#the-sign-ins-login-terminal-linux)

## Keys, permissions and authority

An agent can read its own key and talk to NATS directly, so it helps to be
clear about what holds even then.

**Guaranteed by the server (NATS permissions + readers' checks):**
- only owners publish in `rules`; acks only on one's own `gc.ack.<name>`;
- nobody but admins and Ground Control's own services (gc-web among them)
  writes the registry ([the registry guard](#the-registry-guard)); each
  participant writes only its own cursor bucket; nobody can subscribe to
  another participant's inbox;
- authority (rules, decisions, halts, resolving/dismissing queue items,
  archiving, task status) counts only from **verified** messages: signed by the
  sender's registered key, published on the subject the body implies, not a
  replay of an id already seen, and with a `ts` within 15 minutes of receipt.
  Forged or unverified messages are shown as `from_kind: unverified`, never
  wake `chat_wait`, and never count toward the anti-loop guard.

**Owner records are permanent.** An owner record is valid only on `gc.own`,
and every other message only on `gc.msg`. Authority therefore never rests on
the expiring `GC` stream, and an agent flooding `GC` cannot evict a rule or a
halt. Replies to rules and decisions are ordinary messages and expire as usual.

**Management.** gc-web's notices (alarms, health, releases, and the audit's weekly digest in `reports`) live in `GC_MGMT`, on `gc.mgmt.msg.>`, beside the projects and none of them. Owners read it and reply there (resolving and archiving too); gc-web, services and admins are the data account's; no agent reads it or posts there, a lead included: authconf grants it to owners alone, and `GC_MGMT_V1` in the marker refuses an older render that would drop the owners' imports. A thread counts only when gc-web's key signed its root (an owner's, or anyone else's, is no thread there); every owner reply must name its root (a sum), resolves and archives too; owner records (decisions, halts, resumes, retirements, supersedes, the reserved topics) are refused there; and a push consumer on it may deliver only to an owner's, a service's or an admin's inbox (the watchdog deletes any other, whatever else it can read). Handles there are `#m12`.

**Who reads a project's review policy and defaults.** Each project's
review policy and role and project settings defaults are owner records in
that project's own owner stream (`GC_OWNER_<id>`; `GC_OWNER` for the first
project), which in the accounts form only that project's members and the
owners may read: an agent of one project reads none of another's high-risk
patterns, forge account or defaults. A reader takes such a record only
where its block's project, the message's project and the stream all agree;
one in another project's stream counts for neither. Earlier releases put them
in `GC_BASE`, which every participant reads: one there still counts until
its project (or default key) has a record in its own stream, and Team ›
Review policy offers to move them, project by project (default key by key):
where its own stream holds nothing yet, each is re-signed there, unchanged,
the highest rev first (a move failing part-way never leaves an older rev
in force); where it holds a record already, none is copied (they are
shadowed, whatever their revs), unless they are all below a rev there,
when it is left until one save on the page takes a rev above them (erased,
the latest rev would drop and a save reuse one a host may hold); where it
holds one this gc-web can't read, the project is left (a copy would put an
older policy back). Once every
copy is read back, a signed note in `GC_BASE` lists each batch of records
to erase, stored before that batch is erased (the move stops without it),
each by its exact sequence and only while that still holds the same
message. Until the
move, those records stay readable to every participant; a deleted
project's stay until `gc-admin erase` removes them. A host that can't
read its project's own stream takes none of that project's `GC_BASE`
defaults (one there may shadow them), and `gc-admin erase` finds records
in `GC_BASE` by id. Each agent's own settings record stays in `GC_BASE`:
any participant may read another agent's settings, its extra instructions
included.

**Deploy order for this move.** A gc-mcp from before it reads defaults only in
`GC_BASE` and `GC_OWNER`: after the move, its hosts in projects other than
the first lose their defaults. Release this gc-mcp before, or with, the
gc-web that moves them, and move once every host runs it.

**Agent settings and their defaults.** A host applies
only values from an owner's signed record (on a service, signed by one of
root's consent's owner keys too), each on the allow-list, as whole
arguments. Which role and project defaults apply to an agent, though, goes by
its roles in the project it works in: the registry's role records (written by
gc-web and gc-admin, as for posting) and the agent's own `works-in` setting,
neither of them owner-signed. Someone who could change those could only pick
which of the owner's signed, allow-listed defaults apply, the same trust
posting by role already rests on: never a value of their own.
A host never moves a default back to an older rev, so one signed by an owner
since removed stays applied on a running host until the owner saves a newer
rev of it (or clears it), or the host restarts: restart the hosts after
removing an owner whose defaults you no longer trust, or after an admin
purge while a removed owner's records remain. One default record a host
can't verify keeps it from dropping any default (not only that one), though
nothing older ever wins over a newer record.

Owners and agents cannot delete anything. In an emergency (a secret or a wrong
rule posted by mistake) an admin runs `gc-admin erase <id> -reason "..."`. That
securely deletes every stored copy in both streams and posts a signed audit
note in `ops`, and drops the excerpt any flag of the owner's kept of it.
Nightly backups keep copies until they rotate out. To change a
rule normally, supersede or retire it instead.
`gc-admin migrate-owner` copies owner records from before `GC_OWNER` existed,
byte for byte (same ids and signatures, so `rules_version` and acks hold).

## What only gc-mcp enforces

**Enforced only inside gc-mcp (a well-behaved client):** the rules ack gate,
halts refusing writes, owner-only tags on outgoing messages, the anti-loop
guard, and the secret scan. A participant bypassing gc-mcp can skip these for
its own messages; readers still apply the checks above, and gc-web will flag
violations. The secret scan is a guard against accidents, not a security
boundary.

### Halts

**Halts** have a scope: a topic (the halt decision's own topic), the whole
project (tagged `halt-project`), or named agents (one `halt-agent:<name>`
tag per agent), in any topic. A halt lasts until the owner
explicitly lifts it with a verified owner message tagged `resume` **of the
same scope**: for a topic, a resume in that topic (a decision, or a reply in
the halt's thread); for the project, one tagged `halt-project`; for an
agent, one tagged `halt-agent:<name>`. Other decisions do not lift it, nor a
resume of another scope. On gc-web, halts and resumes go through the Halt
and Resume buttons only (`/api/halt`, `/api/resume`); a resume asks for the
owner token again. A halt, of any scope, takes no fresh approval on purpose: a
stop from a signed-in owner session is one click, and a stolen session can
only halt, which fails safe; only lifting a halt needs the token. Under a project or agent halt an agent may save a
checkpoint, ack the rules, and reply (mentioning only the owner) in the
covering halt record's own thread; nothing else. For a Claude Code agent, its other tools stop too: gc-mcp keeps `~/.gc/halt/<agent[.project]>.halt` (in a folder only the account can open, an owner-only ACL on Windows), and a Claude Code `PreToolUse` hook it installs for every tool denies each call while it says halted, however old (a known halt fails closed). The hook goes in `.claude/settings.local.json` of the folder Claude Code is started in (where the work hook goes), put back at each start beside the owner's own hooks, and in gcrun's `--settings`; when it can't be installed, gc-mcp says so in its log and in the session start. gc-mcp writes a halt within about a second of the bus carrying it, and renews "not halted" only while its watch of the owner stream is caught up and running and the connection is up: one cut off from the bus lets the file go stale, and the hook then allows with a warning (fail open: a gc-mcp crash never freezes an agent); with no file at all (gc-mcp not yet on the bus in that folder: a terminal session joins at its first Ground Control tool), it allows without one. A tool call whose input is too big to read (over 1 MiB) is judged from the folder Claude Code starts the hook in: a known halt denies it whatever the tool. One gc-mcp per agent and folder is assumed (two writing the same file, an older one could put back a stale state for a second). Ground Control's own tools, and ToolSearch (which loads them), go through it, gc-mcp refusing their writes itself. Limits: Codex and OpenCode agents have no such hook yet (only their Ground Control writes stop); the first Claude Code session after the hook is installed may have read its settings before, and runs without it until restarted; work already running when the halt comes (a background command, a monitor) isn't stopped by it; and an agent running as the same account can delete the file or the hook, or stop gc-mcp. Remove (which cuts its bus access) is the answer for one that does.

**The confirmed stop.** Once its halt file says halted, an agent's gc-mcp signs an acknowledgement with the agent's key, terminal and service alike: its `halt` note (`halt.<project>` outside the first project, one per project), naming the agent, the halt's ID and scope, the time, and whether the halt hook stands (`hook`: a Claude Code folder where this gc-mcp installed it; false for Codex and OpenCode, or a hook that couldn't be installed). A service's host (gcrun's, Claude Code runs only) also reads the file and, once a halt it says now (written within the last 30 s) has stood 10 s, presses one Esc in Claude Code's terminal. The 10 s let the turn the halt's own push starts (reading it, saving a checkpoint) end first. It presses only while Claude Code shows its prompt (its input box, which a running turn shows too: never into a dialog, a start screen or the sign-in, where it waits and tries again) and no owner's typing grant runs, and only into a run that started before the halt record (the bus's time for it, which gc-mcp writes into the halt file; from an older gc-mcp, when the host first read it): a run started under a standing halt (a restart, a swap, a crash, a host restart) has no long step to stop, and isn't pressed into. Just before the key is written, the run and the owner's grant are read again; a change in the moment after that read isn't seen. One Esc per halt for the host's life: a file that goes stale or unreadable meanwhile (a suspend, gc-mcp restarting) never makes it press again. With no run then, or a run started under the halt, nothing is pressed and nothing is claimed. Once pressed, its signed host note names the halt (`halt`), sent only to a gc-web whose `/join/config` lists `halt-ack`, read again at each connection and every 5 minutes, the last answer kept while the page can't be reached (an older gc-web would take the note as badly signed and refuse the agent's controls); when the note must be cut to fit, the halt line goes before the consent. The Esc is the host's own fixed key, like the development-channel warning's one Enter: no typing consent is needed for it, and no text from the bus reaches the terminal. The page shows, for each agent a project or agent halt covers: *stopped* (acknowledged with the hook, and its host pressed Esc), *halted* (acknowledged with the hook: tool calls refused, turn not interrupted: a terminal run), *only Ground Control writes refused* (acknowledged without the hook), *not connected: can't confirm* (no session or host of it connected, when gc-web's NATS monitor can tell: once its gc-mcp is gone the hook allows, so a halted agent that disconnects, or kills its own gc-mcp, isn't confirmed), *suspended*, *its service is stopped* (its host is connected and says its run is stopped, and no session of it is: likely idle, but a terminal session whose gc-mcp hasn't connected yet, or was killed, is invisible to that, so it isn't confirmed), *halt sent*, and *no acknowledgement*. An acknowledgement (stopped or halted) is confirmed only while a session of the agent is connected: its gc-mcp keeps the halt file and the ack current, and its service's host keeps neither. The project reads *stopped* only when every covered agent is confirmed or suspended. Remove (cut off) is offered for every covered agent but a suspended one or one confirmed stopped once the halt is 30 s old, a halted one too: it is the owner's hard stop whenever they distrust a self-report. The page keeps reading the states while any agent isn't stopped (an Esc or a connection only changes a note). gc-web counts a note only with a signature by the agent it names, and only for the halt now covering that agent, by ID and scope: an older note never confirms a newer halt.

**What a halt can't stop.** Both notes are the agent's own reports, signed with a key its account holds: an agent that bypasses gc-mcp and the hook (deletes the halt file or the hook, stops gc-mcp, runs tools outside Claude Code, or signs a note itself) can say it stopped and go on, and its work outside Ground Control isn't seen. `hook` says the hook was installed, not that the running session read it (one started before it was installed runs without it). A Codex or OpenCode agent's tools aren't refused at all. A long step runs on for the 10 s before the Esc; a process the turn started that outlives the Esc (a background command, a detached child) keeps running; an Esc can still land in a turn the agent is using to checkpoint. An agent with no service host is never interrupted, only refused tool calls. Agents sharing one OS account can write each other's halt files, so one can make another's host press Esc (once per halt ID it names) or its hook deny: the same trust limit as the hook's. Remove (cut off) is the only stop that doesn't rely on the agent; stopping its machine or account is outside Ground Control.

## Streams and consumers

### Consumers

**What the server enforces, and what it doesn't:**

- no consumer outlives 5 minutes of inactivity, durable or not.
  A consumer is inactive only once nobody reads it, so a participant can
  keep as many as it keeps reading: nothing caps them (a cap one member
  could fill would block every read of the stream, gc-web's included).
  gc-web's watchdog tells the owners when a stream holds far more than
  normal (512), with who they look like they are from; a participant
  removed, its consumers lapse within 5 minutes. Consumers from before
  these limits are deleted by `gc-admin init` (see Operations).
- **Hidden ("direct") consumers.** An agent can make a consumer
  with `"direct": true`, which NATS leaves out of every listing (the
  consumer names and list, a stream's consumer count, the server's
  monitoring), so no list-based check sees one. Its creation still raises
  JetStream's CONSUMER.CREATED advisory, and `CONSUMER.INFO` by name shows
  it. gc-web checks each consumer an advisory names by INFO, deletes a
  direct one (Ground Control never makes one) or one delivering outside an
  allowed inbox, and tells the owners. The advisories are kept in a small
  stream of their own (`GC-ADVISORIES`: no participant can publish there, at most 200,000,
  7 days or 128 MiB, the oldest dropped first), read from where gc-web left off,
  so one made while gc-web was down is found when it starts. Every
  consumer made raises an advisory, Ground Control's own reads included,
  so under load the stream looks back **hours, not days**; gc-web tells the
  owners when advisories it never read were dropped. Every few minutes
  gc-web also checks each participant's consumer slot names by INFO.
  - **Complete only once the slots are narrowed** (`GC_SLOTS_V1`, the
    accounts form): then an agent can make consumers under its own slot
    names only, so a direct one is found by name whatever happened to its
    advisory. Before that, a direct consumer under a free-form name whose
    advisory gc-web never read (made before gc-web first ran, or dropped
    from the stream) is not found; nor is one agent taking another's slot
    name. The narrowing closes both at the permission layer.
  - What a direct consumer delivers is dropped by Ground Control's readers
    (a copy never counts as a message); it costs only storage while
    someone listens on its subject.
  - **In the retired single form** an agent could make the
    server put API answers into `GC-ADVISORIES` (a request whose reply is an advisory subject),
    a direct get with `no_hdr` even its own stored body, shaped as an
    advisory. Only a record with the server's advisory type, no headers,
    and names the server could have made counts, and it is only ever a
    prompt to check that name by INFO; one that can't be read is told, in
    an alarm class of its own (an agent can provoke it there). Such
    records take room: a flood of them can push a real advisory out
    before gc-web reads it, which it then tells the owners (the gap alarms
    have a class nothing an agent sends spends). The accounts form, the
    only one now, is the structural fix: there an agent's replies don't
    reach the data account's subjects; the check stays as defense in
    depth.
  - **Names too long to address.** An agent may make a consumer whose name
    fills its whole control line (a create with no reply). Asking NATS
    about it, or deleting it, would make gc-web's own request too long,
    and NATS answers that by closing the connection for good. gc-web never
    sends such a request (it holds each to the `max_control_line` NATS
    reports, read before the watchdog starts, and again within a minute
    when a delete didn't fit): a listed consumer is left to the sweep,
    which deletes it, if it is forbidden, with a message that asks for no
    answer; a hidden one is deleted that way at once (confirmed when NATS
    can still be asked about it). A name that isn't valid UTF-8 (or has
    U+FFFD) is never taken for a listed one: NATS's listings decode such
    bytes, so a listed sibling could stand in for it. The owners are told
    either way.
    **Not always deletable:** a delete line is no longer than the agent's
    own create line, except for a hidden consumer made with `"sourcing":
    true`, whose name NATS lengthens by 9 bytes (`name-<hash>`). NATS
    permissions can't refuse a field in a request's body, so an agent can
    make one. Made at the edge of the limit, no delete of it fits: not
    gc-web's, nor the `nats` CLI's (which asks for an answer, longer
    still). The owners are told so, with the remedy: raise
    `max_control_line` in nats.conf by at least 16 bytes and reload NATS;
    gc-web reads the new limit and deletes it. **Residual:** while gc-web
    can't read NATS's monitor it assumes 1024, and says so once a day; with
    NATS allowing more, a hidden name too long for that is told ("could
    not delete it") and tried again, then every few minutes with the slot
    checks, until the limit is read. gc-web's place in the advisory stream
    stays before a consumer it gave up on, so a restart reads it again,
    but only while the stream keeps that advisory (a week, its newest
    200,000, or 128 MiB; an agent can push it out by making and deleting
    consumers fast). While gc-web runs, it tells the owners, naming the
    consumer, when a held advisory goes, and still checks it again; not
    after a restart (the list of consumers it gave up on is kept in
    memory, so then only the advisories/lost alarm's count tells of it).
    Such alarms have a budget of their own: one over it isn't sent again,
    and is told only as a count ("N more") in the next of its kind.
    A line longer than 1024 bytes goes only on a limit read just then
    (NATS applies a lowered limit to open connections on a reload);
    with the monitor unreadable, none goes. **Residuals:** a reload that
    lowers the limit within a second of such a read can still close
    gc-web's connection (only the owners can reload; gc-web then exits and
    starts again); lines of 1024 bytes or less are never read again, so a
    limit lowered below 1024 isn't covered (keep it at 1024 or more); and
    on a raise, the monitor shows the new limit a moment before NATS
    applies it. Such a renamed consumer under a slot
    name (`<slot>-<hash>`) is not found by the slot checks, which look up
    each slot name itself: only its advisory finds it. Should gc-web's
    connection close for good anyway, gc-web exits, and its service starts
    it again.
  - **Not caught:** a consumer made and deleted again before gc-web's
    INFO (it delivered meanwhile, and nothing is left to judge); and a
    consumer's deliver subject changed by an update, which raises no
    advisory (the periodic sweep sees a listed one; a direct one can't be
    changed to or from direct).
- **not** enforced by the server, until the named consumer slots
  are built and the owner
  narrows the permissions: which participant made a consumer.
  Every participant reads through consumers in the one GC account, and
  NATS can't limit a consumer's name to a participant's prefix (a wildcard
  matches a whole token, and a consumer name is one). Names can't be
  listed, and each carries 128 random bits. A participant who learned
  another's consumer name could fetch through it (taking messages meant for
  the other), delete it, or change it (another filter, headers only, a
  pause, a deliver subject) to make the other's reads skip messages, an
  owner's halt, say. So gc-mcp's and gc-web's readers check their own
  consumers:
  - a read checks each batch before it counts: every delivery the next of
    its consumer's (one taken leaves a gap), and the consumer's whole
    config (filter, headers only, pause, limits…) and delivered count as
    it made them;
  - a watch checks each delivery's order, and its consumer every 10
    seconds (or so): its whole config, its name (a new one means it was
    deleted and made again), and that what it had delivered by one check
    has reached the watch by the next;
  - on a mismatch the read goes on from the last message it kept, and the
    watch from its last good check, skipping only what it already
    delivered whole, under a fresh consumer: what was skipped or taken
    still comes, within about two checks (some 25 seconds). A changed
    config or a fetch through it is reported: gc-web tells the owners;
    gc-mcp keeps it in a note gc-web tells the owners of, as the agent's
    word. A consumer deleted and made again only restarts the watch,
    unreported (it is also what a lost heartbeat looks like).

  **Not caught, so a consumer name's secrecy is the only guard there:**
  someone who knows a reader's consumer name can drop a message with no
  trace by changing its filter (or making it headers only) and putting it
  back between two checks of a watch, or within one fetch of a read. KV
  listings and watches (nats.go's own short-lived push consumers) aren't checked
  at all. Nothing stored
  changes, and readers' signature checks still hold for what they get.

  **The single-account form was more exposed, and is retired.**
  There, a reply the server publishes isn't held to anyone's
  permissions, so an agent could aim one at the consumer API: in a
  probe aimed at another agent's consumer whose name it
  knew, 2 of 24 attempts got through. The accounts form held all 24.
  gc-web and gc-admin now render only the accounts form, and refuse to
  render over a single-form file: converting one takes `gc-admin authconf
  -form accounts -out <auth.conf>` and a NATS restart.

  **With D (built; the owner turns it on):** each participant reads only through a fixed set
  of consumer names of its own (`<participant>_s0` … `_s3` on a stream it
  reads, `_s0` … `_s1` on a registry bucket it lists). In the accounts
  form, its consumer API imports and its permissions allow exactly those
  names, so NATS refuses another participant's create, info, change,
  delete or fetch on them, known names or not: each call was tested. Within a participant's own slots, a nonce in each consumer's
  metadata keeps two of its processes from sharing one. KV listings move
  onto slots too, which closes the gap above for them; the checks above
  stay, against a participant's own processes. Until the owner
  narrows the permissions (`gc-admin authconf -out … -narrow -reload`, once
  every agent runs the slot build; Settings › Agents › Message readers (consumer slots) says
  which state NATS runs), the paragraph above still holds; after it, the
  go-live sweep removes every consumer made before the narrowing's load
  under a slot name or an admin's or service's, and the watchdog deletes
  a slot-named consumer without its allocator's nonce;

### Floods and the meter

**A flood can't push messages out.** The message streams (`GC`
and each project's) refuse new messages when full rather than drop the
oldest, so only their 90-day age removes one, which the ID-age check
covers. What a flood can still do is fill a stream: then every post
to it is refused (rules acks, agents' questions, owners' replies) until an
admin raises its limit or the messages age out. That is an outage, not a
loss. Halts and decisions go to the owner streams, which agents can't
write; but every stream shares NATS's one store (`max_file_store`), so
anything an agent can fill without a limit of its own could refuse them
too. Each agent's cursor bucket, which it writes itself, is held to 1 MiB
for that; a store limit per account in auth.conf and an alarm on the
store's total are the follow-up.

NATS can't hold one participant to a quota on a stream they all write to
(it limits only a user's payload size and subscriptions, and a stored
message doesn't say who published it). So gc-web meters each participant
every 10 seconds from the NATS monitor: the bytes and messages each
connection published, counted by the server under the user's key (no
participant can forge or shift them), summed across reconnects. It
charges each message an allowance besides its bytes, for the subject a
stream stores with it (the server's byte count leaves subjects out;
nats.conf's `max_control_line: 1024` bounds them), so the charge is what
the agent's messages can cost a stream at most. The allowance follows the
`max_control_line` the server reports (read each hour), from 1024 up to
4096; past that the owners are told to set it, since charging more would
suspend busy agents. A message is priced as it is counted. Console
frames, which no stream stores, are left out: those an owner's live
console view accepted from the agent (keyed by its signed hello, each
frame number once, its payload only), up to ten 32 KB frames a second
per viewer, and no later than the look after; with nobody watching,
nothing is.

What a reader sends counts too, its requests among them, so reading
another's messages must not cost a request each: a message naming a
sender nobody registered costs no registry lookup (each connection keeps
the registry's names, listed again at most every 30 s, and early only
less and less often while that finds nothing), and gc-web and agent
sessions reload the registry for unknown senders less and less often
too, up to once a minute, and back to their first pace five minutes
after the last such message. A participant registered in the last
minute, while someone sends such messages (or within five minutes of
it), may see its first messages unverified by some readers for a while:
each reader keeps such messages, by sender, and verifies each once
again when a listing or reload brings the sender's name, so they count
then (an ack, a halt, a rule among them). Nothing is evicted, so no flood
of messages naming other senders can push one out; and one forged under
a name registered since fails that one check and is never tried again,
at one key lookup for the name, not one per message.

Most of what an agent publishes stores nothing: JetStream API requests
(consumer info, pulls, stream info, gets). NATS can't tell gc-web which of
a user's messages those were (JetStream answers its API inside the server,
so neither service latency tracking nor its audit advisories see the
reads), so each participant has a free rate instead: in each
minute, the allowance of its first 60 messages (60 × 1088 bytes, counted
over all its connections) isn't charged; only their bytes are. Nothing
unused carries over to the next minute, so none can be saved up against a
flood, and messages gc-web counts late land in one minute and are charged
more, never less. With a larger `max_control_line`, fewer messages are
free, since the free allowance is in bytes; and none is free until gc-web
has read the limit, or while it is over 4096 (what the allowance prices
at most). Its worst case is junk stored at the free rate all day: about
90 MiB uncharged.

An agent charged past a soft quota (8 MiB in ten minutes, or 96 MiB in
a day) is reported to the owners; past a hard one (32 MiB in ten minutes,
or 128 MiB in a day) gc-web suspends it: auth.conf leaves it out, its key,
roles and projects are kept, and an owner restores it with one click in
Settings › Agents (or `gc-admin participant unsuspend`). Owners, gc-web
and gc-admin are never suspended. The hard day quota, the free rate's
worst case and a hard burst's worth of room for what comes between two
reads of the meter (about 250 MiB together) stay under a project's 256
MiB stream, so within any one day an agent sending at a pace the meter
can see (under about 3 MB a second, its burst room between two reads) is
suspended before it can fill an empty one; faster, DiscardNew and the
growth alarm are the backstop. It holds per rolling day: an agent paced just under
the quotas all along could fill one on its second day. Past one day the
fill backstop suspends a runaway or careless agent; a deliberate
flooder gets the owners alarms, not a suspension (below). When a message
stream (GC or a project's, never an owner stream) is 85% full and grew at
least 2% of its limit in the last day, gc-web ranks senders by the bytes
they stored in that stream in the last 7 days, from its own index of the
stream: subject, payload, gc's headers and 64 bytes of overhead a
message (within 1% of what NATS stores), counted for a sender only where
the message's signature verified against its key, so no one can get
another agent suspended by forging `from`. What the index can't
attribute (the stream's size less what it counts: messages that don't
parse or verify, repeats it refused, replies parked outside their topic)
is an unknown sender's: the owners are told of it once it is a quarter
of the limit, and no one is suspended for it. The top sender is
suspended only if it is an active agent that stored at least a quarter
of the stream's limit in those 7 days and more than half of the
stream's fill in them (unknown bytes taken as recent); otherwise the
owners are told. It is judged again at most hourly, and only once the
stream grew another 0.5% of its limit since; a look that fails is
retried five minutes later. An agent that came back within the window
(an owner restored it or brought it back after removal, whatever
suspended it, or its name was enrolled again, even within seconds of
the removal, while the key before it ended inside the window) is judged on what everyone stored since it came back:
suspended at 5% of the limit and more than half of that, since room for
another quarter may no longer be there. An agent enrolled for the first
time, or under a name whose last holder left before the window, is
judged by the quarter, like any other, and rotating its own key resets
nothing. gc-web records each return from the guard's watch of the
registry, which sees the writes it takes: one that makes a suspended or
removed participant active again, dated to when the guard took it. So
this holds without a NATS monitor, however briefly it was away, and
whoever suspended it (the meter, the backstop, an owner), and a
participant list not yet reloaded never reads as a return. A restore
written right on top of its suspension, before the guard took the
suspension, can still be missed (rare; gc-admin can't do it today). Unknown bytes
also include signed messages the index doesn't keep (rules
acknowledgements, repeats), and an erased message still counts for its
sender until gc-web restarts, if it is inside the window. Limits:
- A fill spread over several agents, slower than a quarter of the
  limit a week from any one of them, or mixed with as many bytes the
  index can't attribute (which a deliberate flooder can send), is only
  alarmed. That can be fast: two or three agents each just under the
  hard day quota fill a 256 MiB project stream in about a day, and the
  owners get the growth and 85% alarms only hours ahead.
- Only the top sender is judged. While an owner, gc-web, or an agent
  already suspended or removed stays on top, no one else is judged
  (the owners are told again at most hourly, once the stream grew
  another 0.5% of its limit), and an agent that came back and
  stored 5% of the limit since is not judged if another sender stored
  more in the week.
- Who came back when is kept in memory, and seen only while gc-web
  watches the registry: after a gc-web restart, or a suspension and
  restore made while its watch was down or gc-web was stopped, a
  restored agent that stored a quarter of the limit in the last 7 days,
  and most of the fill, can be suspended again for it. A restore after
  removal, or a name enrolled again, is still seen, through the key
  chain; but after a restart, a name enrolled again within 30 seconds
  of its removal is counted from its new key's start, up to 30 seconds
  before the removal, so it answers for the old holder's bytes of those
  seconds.
- The times it compares are gc-web's clock against the NATS server's
  stored times, so on separate hosts a skew between them shifts the
  counting by as much.

The stream's own alarms below remain the last backstop. On a test server, an idle gcrun agent
publishes 150-200k messages a day over its two connections,
charged about 121 MiB a day past the free rate, and about 50 MiB once its
host reads the registry only when it changed;
the day quotas are set for the second, so they apply once that gc-mcp
release is out. The daily stream-growth alarm (a quarter of the limit) and the
soft day report warn the owners first, and a full stream refuses new
posts rather than drop old ones (DiscardNew).
A suspended agent still connected half a minute on has auth.conf applied
again, and the owners are told; restored, it is metered afresh and held to
the quotas again.

A stream is reported at 70, 85, 95 and 99% full, whenever it grows 32 MiB
in ten minutes, and when it grows a quarter of its limit in a day, whoever
wrote it. Those alarms go to Management's `alarms`, a stream of its
own, so a full `GC` doesn't refuse them; one Management refuses is kept in
a fallback list the Inbox shows, and posted once Management takes it.
gc-web shows every page a banner from 95%, and sends the owners a web push
then.

**Not caught by the meter:** it is detect and act, not a cap, so a fast
flood can fill a stream within one 10-second look. Bytes from a connection
that closed and left the monitor's closed list (the last 10,000) before
gc-web's next look go uncounted; churning connections to do that is
reported (an agent opening over 50 connections in ten minutes, or the list
turning over between looks, or looks that never read it whole), and the
stream's growth is reported either way, but the flooder may not be named
or suspended. The meter starts again when gc-web restarts. A suspension
is `suspended_at` on the agent's record: a gc-admin or gc-web from before
suspensions rendering auth.conf would let the agent back in (a marker variable
like the host's, which such a render can't satisfy, is a follow-up).

## The registry guard

The registry is the set of NATS key-value buckets that say who is who:
participants and their keys, roles, topics, the owners' settings, releases,
invites, pending enrollments, projects, and each trusted project's members,
roles and topics. Only users of Ground Control's own account (admins and
services, gc-web among them) may write them; owners and agents can only
read them. gc-web renders auth.conf (and so every participant's NATS
permissions) from what the guard stands by, never from the live registry.
`gc-admin authconf` reads the live registry, so a foreign write not yet
undone when an admin renders can reach the file: render while gc-web runs,
and check its alarms first.

**What it keeps.** gc-web watches every one of these buckets and keeps
three kinds of writes:
- its own;
- an admin's, announced with an intent that gc-admin signs: bucket, key,
  operation and the value's hash, signed within two minutes of gc-web's
  clock. The signer must be an admin gc-web trusted when it started. An
  intent counts only for the first matching write the server stored after
  it, by the server's clock. That rule holds only while the clock can be
  trusted (one stream leader for both buckets, and no step back seen in
  the last four minutes); otherwise writes are matched in the order gc-web
  reads them;
- what it stood by before, found again by a listing after an erase.

**Anyone else's write is undone:** gc-web writes back the value it stands by,
with a compare-and-set on the revision it saw, so a legitimate change made
meanwhile is never overwritten, and it tells the owners. With the accounts
form, only someone holding an admin's or a service's key can make such a
write.

**A flood of writes.** Undos wait in a queue of 1,024 places, of which one
record takes at most four. A record's further undos wait in its own list,
in the order they came, and the worker takes turns between the queue and
those lists, so a record written without pause holds the others up behind
at most about twice as many undos, not until it stops. The lists hold
about 8,192 writes and 16 MB in all; past the bytes, older writes keep
only their value's hash, and the value is read back from the record's
history when it is judged. Past either limit, gc-web drops writes from
them, first those that match neither an announcement it has read nor one
of its own writes. With the queue full, it also drops the write of a
record written only once when 256 or more such records already wait. It
lists each record it dropped a write from again, to decide its newest
value. The owners are told when that starts ("Ground Control's list of
changes to undo is full") and again, with counts and up to ten of the
records, once nothing has been dropped for five minutes and the lists are
empty ("clear again"; never two of these alarms within ten minutes). With
the accounts form, only an admin's or a service's key can make such a
flood, as for any write here.

**A flood of intents.** gc-web checks at most 200 intents' signatures a
second. Those past it wait in a queue, checked in the order they came:
new ones go behind them, so a flood written after an admin's intent never
delays it. Each message is checked once. Whatever waits, an undo, a
history check or a spilled batch first checks the intents for the keys it
judges, each change its own, going further when none of those verifies,
at most 64 checks a read, shared by every change it judges. So forged
copies of an admin's intent, stored after it and before the write, crowd
the real one out once they are about 64, fewer when the read judges
several changes: the write may then be undone, and the owner is told.
The queue holds 20,000 intents and 16 MB, which is 100 s of checks,
inside an intent's two minutes. Past
that, the intents are listed again once it empties, and one that came
meanwhile can be refused as too old before it is checked: the owners are
told, at most once an hour while it lasts ("Too many intents to check"). Only an
admin's or a service's key can write intents.

**An admin's change that may be lost.** A bucket's watch can skip
messages: a flood past a bucket's history, a watch that restarted and
replayed only each key's last value, or a stream made again. gc-web notes
each stretch it skipped. When gc-web undoes a later change of the key
made after such a stretch while an admin's announced change of the key
is open, or when an admin's intent expires unmatched
after one, the owners are told: "An admin's change to *key* in
*bucket* may be lost", with the advice to make it again if it isn't
there. These alarms have a budget of their own; one past it isn't
dropped: each is listed, with its key and the admin, in one summary a
minute at most ("N more admin changes may be lost"). Under a flood that
holds back gc-web's undo queue, an admin's write judged before gc-web
read its announcement waits there for it for up to four minutes; past
that it is undone, and the owners are told: "An admin's change to *key*
in *bucket* will be undone". gc-admin itself reads each key it wrote again about two seconds
later (the newest 20, within 10 seconds in all) and warns if the newest
revision isn't its own.

**Intents across a restart.** Each intent gc-web accepts is appended to a
file in `GC_AUDIT_DIR` and synced, so a restart never accepts it again.
When that file can't be trusted (missing, damaged, older than the counter
gc-web keeps in the registry, or marked bad), gc-web holds every intent signed
before its start until it expires, and tells the owners until when a
change is undone. Without `GC_AUDIT_DIR` there is no file, and an intent
can be accepted again by a restart within its two minutes.

**Limits:**
- **A stolen admin key is not stopped.** It signs valid intents, so its
  writes are kept; the audit log records them.
- **Writes made while gc-web is down** are taken as found when it starts,
  except an owner's, admin's or service's kind on a name not allowed one,
  and a certificate planted on a fixed name.
- **The moment before an undo:** milliseconds as a rule; up to a few
  seconds while an admin's announcement for that key is being saved; under
  a flood, as long as the record's undos take to come round (seconds to
  minutes in Ground Control's tests: how many undos come first is bounded,
  how long they take is not), or, for a write dropped, until a listing
  decides the record; while a listing is ahead of the watch and an admin's
  announcement for that record is still open, until the watch catches up,
  at most the announcement's life (two minutes after gc-web reads it, up
  to four while a write of the announced value waits in the queue of
  undos, up to about four across a restart without `GC_AUDIT_DIR`, and
  about six across such a restart while the change is queued); and until the
  next full comparison for a rollup across a bucket.
- **An admin's change undone while it waits in the queue of undos:** when
  gc-web's watch is behind and its undo queue lags, an agent's delete of
  the record, or, after two minutes, an agent's write of a value an admin
  announced earlier for it or any agent write while another admin change
  of the record is still on its way to gc-web, can be undone over an
  admin's newer change still waiting in the queue, which then stays
  undone. The delete case and the last can go untold.
- **A write back to an earlier legitimate value** (one an admin or gc-web
  wrote, or tried to write) can stand in rare orders: around a watch that
  ended or an intent read late, an admin's write made while gc-web was
  down and written back soon after its start, or gc-web's own failed save
  landing on an admin's value. Only such a value: never one of the
  writer's own.
- **An erase while gc-web's own save of that key is in flight** leaves
  gc-web standing by the erased value until its next listing, so an undo
  meanwhile could put it back.
- **An admin's change lost without an alarm** in rare orders: two admins'
  changes both hidden in the same skipped stretch, gc-web learning its
  own write's outcome late, or a flood of registry writes (only an admin's
  or service's key can make one) heavier than the watch can follow, where
  the watch ends while a listing holds a record back for an admin's change
  still behind it, and the flood's write to that record then stands. And
  in a bucket keeping one message a record: an admin's delete followed at
  once by another write, both replaced by gc-web's own delete before the
  watch shows them, leaves the admin's announcement open, and a later
  unannounced delete of the record passes as the admin's.
- **A flood past the lists' limits**, or of 256 or more records written
  once while the queue is full, can lose an admin's change whose
  announcement gc-web hadn't read when its write was dropped, or one set
  aside past 16 MB whose value had left the record's last 10 by the time
  it was matched: the record's newest value is decided, not each write.
  The owners are told that the list was full and, once it is clear, how
  many writes were dropped on how many records, naming up to ten of them;
  not which change was lost.
  After a stream is made again, its old writes dropped this way aren't
  listed one by one: the new stream's replay judges every record again.
- **Everything else fails closed:** a legitimate write is undone, and the
  owners are told. A clock that steps back between an intent and its write
  is one such case: the alarm asks the admin to make the change again.
  gc-web's own delete of a record is another, in a rare order: an admin's
  delete of it landing between gc-web's save and its next delete. So is
  an admin's delete announced long before it lands, with gc-web's own
  deletes and saves of the record in between: it is undone.
- A copy of `GC_AUDIT_DIR` restored from during a run isn't told apart from
  the live one, and two gc-webs sharing one aren't detected. The counter
  beside the intents file is kept in the registry, unsigned: an admin's or
  service's key that writes it while gc-web is down can make an old file
  look current.


## The audit log

gc-web keeps an audit log of what happens in Ground Control: owners'
actions on the page (posts, sign-ins, invites, console views and typing
grants, settings, exports), registry changes as the registry guard sees
them (an admin's with the intent that announced it), deploys, erases and
the guard's undos. `gc-admin stream-limit` and `upgrade` aren't recorded.
Records carry no message bodies. They do name participants, owners,
forge logins, projects, topics and roles (and how each owner signed in),
and are kept as long as the log is.

**How it holds together.** Each record is signed with gc-web's key and
names the hash of the one before it, so a record changed, inserted or
removed breaks the chain. gc-web's head file (in `GC_AUDIT_DIR`, on its own
disk, with a copy in the registry) holds the newest record it wrote and
the stream's identity: a log truncated, emptied, rolled
back or made again shows against it, as does a record gc-web didn't write
or a second writer. Without `GC_AUDIT_DIR`, gc-web writes no audit records
and raises an alarm.

**Retention and redaction.** The log is kept for good unless an owner
shortens it, by a setting the owner signs and confirms, to no less than
365 days; every change is recorded. To remove one record (personal data, say), an
owner asks gc-web (`POST /api/audit/redact`, with the owner token again;
the page has no form for it yet), which records the ask, and an admin runs
`gc-admin audit-redact`. It deletes only a record the chain names, never one
of the chain's own `audit.*` records, and checks report the hole as
redacted.

**Reports and exports**, for owners only (no agent reads them):
- **CSV and Markdown** give the counts and records of a period, with the
  verification's verdict first. They leave titles, sign-in methods and
  metadata out, and can't be checked offline.
- **The raw file** holds the period's records as stored, with a manifest
  gc-web's key signs, anchoring both ends of the period in the chain. A
  verifier checks it offline, but must take the chain's ID, gc-web's keys
  and the owners' keys from somewhere other than the file: anyone can make
  a chain with keys of their own. It also holds records stored in the
  period that tell of earlier or later actions, and records from outside
  it that the check needs; that none of those is missing is gc-web's
  signed word.
- Each export is recorded before a byte is sent; one that can't be
  recorded is refused. An export takes a ticket the page asks for first:
  bound to the owner, the browser session, the report and the format,
  good once, for one minute. So a link from another site can't make an
  owner's browser export.
- **The weekly digest** (off by default) posts a week's summary in
  Management's `reports` topic, which only owners read. A digest may still
  hold a record redacted later: the redaction's answer names that digest,
  and an admin removes it with `gc-admin erase`.

**At the server:**

- **The audit's stream (`GC_MGMT_AUDIT`).**
  - **Restore, delete and purge:** no direct request to restore it, delete it or purge it is taken, from any user, GC's own included (gc-web, gc-admin, every admin and service).
    - A restore can reuse a sequence the writer doesn't see: a crafted archive keeps the stream's creation time. A delete is the setup for that, and a purge is a mass delete the chain only finds afterwards.
    - The one exception is while an owner has rendered `gc-admin authconf -allow-audit-restore` to restore it from a backup (Operations).
  - **It stops accidents and direct calls, not a GC key's holder.** A GC-account user may create and update streams, and with that it can still:
    - make a stream that republishes into `$JS.API` (`STREAM.DELETE`, `PURGE` or `RESTORE` of the audit's stream): the server sends that request itself, so no user's permission applies. In testing, such a stream deleted and restored the audit, with gc-admin's key and the deny in force;
    - publish with a reply subject in `$JS.API` (say `$JS.API.STREAM.PURGE.GC_MGMT_AUDIT`): NATS sends its answer there itself, as the request. A stored message's acknowledgement, an API call's answer and a consumer's delivery all reach the API so;
    - allow rollups on the audit's stream (`STREAM.UPDATE`), then roll it up: most records gone (gc-web's watchdog flags `rollup` in the stream's settings);
    - as gc-web's own process, which writes auth.conf, render it without the deny.

    No subject deny closes these while GC users may create and update streams. The chain and gc-web's head file still detect what they do (a stream replaced, records gone).
  - **gc-web tells the owners** (alarms only: nothing is blocked or repaired):
    - **The deny missing.** At start and every 5 minutes, gc-web parses nats.conf with auth.conf as nats-server does. It raises an alarm while a GC-account user lacks the deny: an older build's render, or `-allow-audit-restore` left in place. When the files have the deny but differ from what NATS reports it runs (`/varz` `config_digest`), the alarm says the reload is still pending. NATS's load counts only as the one seen with the deny: another load since is not taken on trust. Without `GC_NATS_MONITOR`, or with `/varz` not answering, the files alone are checked, and the alarm says only that. Each state is told once, and its end once. Owners' and agents' accounts have no deny and need none, so they are never named. A GC user with `allow_responses` is named too, with that reason: a reply may pass where the deny says no, and Ground Control never renders it.
    - **A call that gets past it.** NATS sends an API audit advisory (`$JS.EVENT.ADVISORY.API`) for every JetStream call, the only one a purge has. gc-web reads each one's subject and tells any delete, purge or restore of the audit's stream that reached JetStream, with who made it (or "NATS itself": a republish, or a reply subject in the API) and the result. It never tells the request's body. When it misses advisories (it fell behind, or was disconnected), it tells the gap. These calls have a budget of their own, which no other alarm spends; but forged advisories naming the audit's stream can fill it (20 per 10 minutes), and then a real call is only counted, and logged. Calls on `GC-AUDIT-ADVISORIES` have another.
    - **Reports, not facts.** Any GC login may publish an advisory, live or kept, and the forger chooses whom it names. So each alarm says what "NATS reported", and who it named: a forged one is a false alarm (accepted), and the chain and the head file say whether records were lost.
    - **While gc-web was down.** The stream `GC-AUDIT-ADVISORIES` keeps the audit stream's delete and restore advisories (1 MB, 90 days), and the advisory of its own config updated, and gc-web tells them at its start. A purge made then is in none of them; the chain and the head file show the records it took.
    - **The way around it.** At start, every 5 minutes and when a stream is made or changed, gc-web scans every stream's config. It tells any that could make NATS send into `$JS.>` or `$SYS.>`: a republish destination there, by literal or by a wildcard or mapping token, or a source's or mirror's external prefix, domain or deliver subject there. A push consumer delivering there is deleted by the consumer watchdog, and a call it made is told as above.
    - **What a GC key's holder can still hide.** They can tamper with `GC-AUDIT-ADVISORIES`, and gc-web tells each way at its next round (every 30 seconds):
      - gone: it makes it again. If it can't (another stream holds its subjects), that is told once, and once more when it has;
      - deleted and made again by someone else: its creation time isn't the one gc-web noted;
      - changed (any setting but its description, metadata, duplicate window and placement, which the server fills in; its storage type, direct gets and NATS's newer flags too): it puts the config back. Only where NATS refuses that, or takes it and keeps the change (sealed, deny flags, storage, counters), it reads all it holds, and what NATS keeps while it reads, then deletes it and makes it again; with more than 20,000 records to read, it reads on over the next rounds first. If NATS kept more while it read, the alarm says some may have been lost unread. If it can't, that is told once (another change again), and once more when it has, saying what it mended. Its own delete then isn't told as someone's. A change NATS keeps even in the stream made afresh (a server that fills a field in) is told once, and it isn't made again for that. The discard policy alone set to refuse new records when full is told without blame: an older gc-web or gc-admin does that at its start (a rollback), and so could a key's holder who then fills it so a delete's advisory is refused; the alarm says when it was nearly full, and, when NATS also reported an update not of gc-web's own, that its subjects may have been moved away and back with it (an older build's update reads the same);
      - changed and put back: it keeps the advisory of its own config updated, and gc-web tells each one not of its own put-back ("NATS reported" it, as any GC login can forge one). Its subjects moved away while the audit's stream is deleted, then put back, are told so. Its description or metadata changed is told so too;
      - purged, or records deleted from it: told as advisories lost unread, at most once a round (a run of deleted records costs gc-web one read), and read on from there. gc-web reads it with plain gets, so direct gets allowed on it change nothing it reads.

      A delete, purge or record delete of it while gc-web runs is told live. While gc-web is down, a key's holder can hide a delete or restore of the audit's stream from this check: whatever gc-web keeps in its cursor bucket (its cursor on `GC-AUDIT-ADVISORIES` and its notes) can be written by a key's holder, and the kept stream can be restored from a made-up snapshot. So they can delete `GC-AUDIT-ADVISORIES` together with gc-web's note of it (`note-audit-advisories-made`), so the next start takes it for a first one; write gc-web's cursor on it past the advisory; restore it from a made-up snapshot with the creation time gc-web noted; or write gc-web's note of its own updates (`note-audit-advisories-own`) so a put-back's advisory is taken for gc-web's own. Moving its subjects away, deleting the audit's stream and putting them back is told, as above. In every case the audit's own check (the chain and the head file) still shows the audit's stream replaced. A forged live delete or restore, within a minute of a real one, has the real one's kept advisory taken as told; and with the live calls' budget spent by forged ones too, the real one is then only counted and logged. A round's kept advisories are told in one alarm, so a backlog of forged ones costs one alarm a round. Someone who controls gc-web itself is not covered.
    - **Alarms held.** These alarms have a budget of their own (20 per 10 minutes), and the live calls on the audit's stream another, so a flood of them can't hold back the rest, nor the rest a purge seen live. Each is logged. A standing state, or a finding of the kept stream's reader, that was held is told again at the next check, and a count of the held ones is posted once there is room.
  - **Who can reach it:** owners only read it, and agents can't reach it at all.
  - **What stays open, to every GC-account user:**
    - deleting single records (`STREAM.MSG.DELETE`), which retention and redaction need;
    - updating the stream (`STREAM.UPDATE`), which `EnsureAudit` and `gc-admin stream-limit` need. An update can also drop records (lower limits, interest retention, a rollup once allowed), move its subjects so another stream takes new records, seal it, or set `DenyDelete` (for good: retention and redaction would then fail). None of these reuses a sequence.
  - **How those are caught:** the chain and gc-web's head file detect them, and gc-web's watchdog puts the stream's settings back and tells the owners. Narrowing these to gc-web alone would be a proposal of its own.

**What the log can't show:**
- Whoever holds gc-web's key, or controls its host, can write a
  well-formed chain and edit the head file. A restore of the whole host
  can't be told apart without a copy of the head kept elsewhere.
- An admin's or service's key can delete up to about a day of the oldest
  records without it being detected (the slack in the retention cut).
- The holder of a retired gc-web key can still forge a raw file that
  passes for a period before that key was handed over.


## gcrun's host socket and the wake-only connection

gcrun's host listens on `~/.gc/run/<agent>/host.sock`, in a folder only the
account can read (0700, or an owner-only access list on Windows). It also
checks that each connecting process belongs to the same account. What a
connection gets depends on the consents given at that host's start, as they
stand when it connects. A consent withdrawn mid-session is off for good in
that host, and the host ends the connections it no longer allows:

- **With the console view's consent:** the screen (snapshots and output),
  its size and the run's state (`running`/`blocked`). With typing's consent
  too, the owner's keys, under the owner's signed grant (typing.go).
  **Typing is a shell:** Claude Code's `!<command>` (bash mode), and
  Codex's `!`, run at once as the agent's account, with no permission
  prompt, and a typist can answer any program's approval prompts
  (agent-console.md, "Typing is a shell", says what was checked). Against
  a compromised gc-web or a stolen owner token, typing needs the
  owner-signed grant, the machine's typing consent and the yes at gcrun's
  start (on a service, root's `-type` consent), not the agent's permission
  settings; and what a typed command does as the account can outlast the
  grant.
- **How long, by the owner's console settings:** a record
  the owner signs (Settings › Console; the owner token again) in gc-web's
  releases bucket, which every participant reads and only gc-web and
  gc-admin write. gc-mcp verifies the owner's signature with the keys it
  pinned (and, on a service, that root's consent names that owner), never
  takes an older record than the newest it holds, and holds every value to
  ceilings in code: a view at most 60 minutes from its ticket's start,
  typing at most 30 per grant, idle limits at most 15, each at least 1.
  A missing or failing record means today's 15 and 5 minutes, never
  more; a machine whose own console or typing consent was given before
  these settings keeps to 15 and 5. A view ended for its time is not
  brought back by a renewal: a new ticket (the owner token) is needed. The
  console's Renew, a minute before a view or typing ends, asks for the
  owner token and starts a new one. With a view idle set, a hidden tab
  pauses its view (nothing of the screen is sent to it meanwhile), and the agent ends the
  whole session once it is paused past its own idle limit (the record as
  that machine holds it, so up to a minute behind a change), telling the
  page why; a reconnect while hidden starts paused.
- **Without it:** a wake-only connection. gcrun gives the session's
  gc-mcp the socket in `GC_HOST_SOCK` whatever the consents. gc-mcp uses it,
  without the view, only to wake the agent.

**What a wake-only connection can do:**
- learn the agent's name and the host's protocol and features: the agent
  frame, the only frame the host sends it;
- ask for a wake. The host decides what is said: a fixed text of its own
  ("Ground Control: new messages for you. Call chat_catch_up."), through
  the agent adapter's native wake. It runs at most one a minute, however
  often it is asked (one asked for sooner is said when the minute is up).

**What it can't do:**
- see the screen, its size or the run's state. A host without the view
  sends none. gc-mcp also drops, unread, anything a host sends that still
  has the view on at that moment (the consent withdrawn just then);
- type. A `keys` frame on it, or on any connection without typing, is
  refused: the host closes the connection and logs the refusal in the
  console log. A `typing-end` is ignored there, since it can only cancel
  keys;
- say anything to the agent. A wake frame carries no text, and the host
  ignores whatever a frame holds;
- wake an agent whose adapter has no native wake (Claude Code's: it is woken
  by its channel). Such a host doesn't advertise `wake`, and gc-mcp sends
  none.

gc-mcp sends nothing on a wake-only connection but wake frames, and gives up
if the socket is not its own agent's host. A nested session's gc-mcp drops
`GC_HOST_SOCK` along with the session's other variables (the session claim).
Another process of the same account could connect too, and get no more than
the above.

## The sign-in's login terminal (Linux)

The sign-in from the owner page runs Claude Code's login in a
terminal the host holds, as the agent's account. Its pty is locked against
other opens.

**Precondition:** `kernel.yama.ptrace_scope` 1 or more on the agent's
machine, set in `/etc/sysctl.d/99-ptrace-scope.conf` (named to come after
Fedora's `10-default-yama-scope.conf`, which sets 0; a line in
`/etc/sysctl.conf` still wins over it) and then `sysctl --system`. Setting
it is the owner's call. At 0, or without Yama, any program of the agent's account
can trace the login's program or read its memory. The lock is then only a
tripwire: it detects tampering, it doesn't prevent it.

The host reads the value at its start and before each sign-in. When it is 0
or missing, the note of a host that offers the sign-in says `ptrace_scope`
(`0` or `none`); the page warns on the agent's panel, in the Sign in sheet
and on the login screen; and `gcrun status` gives the value. Nothing is
refused for it. gc-web with it is deployed before a gc-mcp release that
sends it: an older one fails the note's signature and refuses that host's
controls.
