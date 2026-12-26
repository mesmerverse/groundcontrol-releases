---
title: "Operations"
description: "Setting up, running and rebuilding a Ground Control."
sidebar:
  order: 12
---

Setting up, running and rebuilding a Ground Control.

## Set up a new install

On the server, as the user that will own it (in the docker group; rootful
docker), in an empty directory:

```sh
gc-admin setup -owner ada -web gc.example.com -nats nats.example.com -project Vault
```

The gc-web image must be on that server under the tag setup uses
(`gc-web:<gc-admin's version>`, or `-image`). From a signed release, build it
there first:

```sh
gc-admin upgrade -build-only -repo <owner/releases-repo> -version vX.Y.Z
gc-admin setup -image gc-web:vX.Y.Z -owner ada ...
```

From a source checkout, `make image` builds it (linux/amd64) where you run
it, so load it on the server if that is another machine.

What setup does:

- writes the keys (`secrets/` for gc-web and the owner, `admin/` for
  gc-admin, which gc-web never sees), `nats/config/nats.conf`, a first
  `auth.conf`, `docker-compose.yml` (compose project `gc-<directory name>`)
  and, with the default `-tls caddy`, a Caddyfile that gets certificates for
  both hostnames;
- prints the owner's login token once, before it starts anything;
- starts NATS, sets up the streams, registers gc-admin, gc-web and the
  owner, adds the `rules` and `general` topics and the first project,
  renders auth.conf from the registry and starts gc-web.

The first auth.conf comes from setup itself: gc-admin renders auth.conf from
the registry, and cannot reach the registry before NATS lets it in.

`-tls none` leaves TLS to your own proxy: gc-web is on 127.0.0.1:8400 and the
agents' websocket on 127.0.0.1:8080. The page's Setup screen takes over from
there (a gc-mcp release, base rules, the first agent).

**Running it again** in the same directory (flags may be left out) finishes
an interrupted setup: it keeps every file, re-registers the same keys,
renders auth.conf and reloads NATS. Different answers are refused. Before it
starts anything it checks that no other compose project of the same name
runs elsewhere and that its ports are free.

**Lost the owner's token:** `gc-admin setup -new-token` in the install's
directory (it signs out every session and restarts gc-web).

**Sessions:** gc-web signs them with a secret of its own,
`session.key`, and keeps what was signed out in `session-state.json`, both
in `GC_SESSION_DIR` (by default the owners folder, `secrets/owners/` in an
install made by `gc-admin setup`, which gc-web may write; one gc-web per
folder). They are 0600 on Linux and macOS; on Windows they have the
folder's access, so keep that folder to the account gc-web runs as. gc-web
makes them on its first start; the first start after the upgrade that
brings them signs every session out once.
- **Sign everyone out:** delete `session-state.json` and restart gc-web. It
  makes a new key, so no session from before counts, signed out or not,
  and no browser's notifications either until it subscribes again.
- **After restoring a backup** of the owners folder, delete
  `session-state.json` the same way: an older one beside the same key
  would bring back every session signed out since the backup.
- **If gc-web can't read or write them** (a folder it may not write, a
  state file that doesn't read), it keeps sessions in memory with a new
  secret and logs an error ("sessions: kept in memory only"): it starts,
  but every restart signs everyone out until the folder is fixed. A
  sign-out still holds meanwhile: in memory until the restart, which ends
  every session anyway. Once the folder is fixed, restart gc-web; if you
  signed out everywhere while gc-web was in this mode, delete
  `session-state.json` before that restart, so no browser's push from
  before counts again.
- **Delete `session-state.json`, not both files:** with `session.key` gone
  too, gc-web takes it for a first start, and a browser's push from before
  (one a sign out everywhere ended, if not yet deleted) counts again.

**Upgrade gc-web** from a signed release on GitHub, in the install's
directory (or with `-dir`):

```sh
export GC_NATS_URL=nats://127.0.0.1:4222 GC_PARTICIPANT=gc-admin GC_KEY_FILE=$PWD/admin/gc-admin.nk   # the bus: the rollback guard reads the registry
gc-admin upgrade -repo <owner/releases-repo> -dry-run   # what would change
gc-admin upgrade -repo <owner/releases-repo>            # the latest full release
gc-admin upgrade -repo <owner/releases-repo> -version vX.Y.Z
```

`-repo` can come from `GC_RELEASES_REPO` instead. gc-web never updates
itself: it would need the Docker socket, which is root on the host. So
gc-admin does it, as whoever runs the stack:
1. it checks the release's signed manifest against the release keys built
   into gc-admin (and any key rotation), as gc-mcp does before it updates;
2. it downloads the release's gc-web binary and checks its SHA-256 against
   the manifest;
3. it builds `gc-web:vX.Y.Z` on this host from that binary and the
   distroless base pinned by digest (the same Dockerfile as
   `deploy/gc-web.Dockerfile`), and checks that the image reports that
   version;
4. it changes only the gc-web service's `image:` line in the compose file
   (keeping a `gc-web:${VAR:-default}` form, and refusing if `VAR` is set in
   the shell or `.env`), and checks with `docker compose config` that compose
   now resolves gc-web to exactly that image, override files and all;
5. it recreates gc-web without ever pulling (`--pull never`), waits for it
   to come up on the image it just built, and checks a few seconds later that
   it's still running and hasn't restarted. If any of that fails (or you
   press Ctrl-C), it puts the old compose file back, points the old tag at
   the old image again, and recreates gc-web on it. Once the restart has
   begun, Ctrl-C can't stop that rollback (it takes a few minutes at most).

**After an upgrade that changes stream settings** (its notes say so; the
consumer inactivity limits are one), run `gc-admin init` once: it is
idempotent and keeps every stream's messages and numbering. For those it
gives every stream in the account (the bus's, every project's, the base
rules', every bucket's) the consumer limits, its other settings as they
are, and deletes the consumers those limits wouldn't bind (durables with no
inactivity limit, made before them), naming each; a stream that fails is
named and the rest still done.

The message streams refuse new posts when full rather than drop old ones:
gc-web's start and `gc-admin init` switch `GC` and every
project's message stream to it, naming each, so only their 90-day age
removes a message. A full stream refuses every post to it until room is
made, so gc-web tells the owners at 70, 85, 95 and 99%, shows a banner on
every page and sends a web push from 95%, and Settings › Storage shows
each stream's use. `gc-admin stream-limit` lists the same; `gc-admin
stream-limit <stream> <size>` (e.g. `GC 2GiB`) raises a limit. It only
raises, and a raised limit stays: init keeps it. Mind NATS's own
`max_file_store`, which every stream's limit comes out of.
Both also hold each participant's cursor bucket to 1 MiB (an agent writes
its own, and would otherwise be able to fill that store).

`gc-admin consumer-churn` counts the consumers JetStream made, by stream
and by name prefix (gc's consumer names start with their participant;
only a hint, as a maker chooses its name), from the advisories in
`GC-ADVISORIES`: over all it keeps (7 days, or the last 200,000),
or with `-since 1h` the last hour. It writes no record; it reads through
one consumer of its own, named for you and deleted when it ends. Use it
when that stream fills fast, to see which participant or stream makes them.

gc-web suspends an agent past its hard byte or message quota (see
Security): it stays registered with its key, roles and projects, but
auth.conf leaves it out. An owner restores it in Settings › Agents, or an
admin with `gc-admin participant unsuspend <name>` and then `gc-admin
authconf -out <auth.conf> -reload`. Settings › Storage shows what each
participant sent, including its highest ten minutes since gc-web started:
the figures to tune the quotas by.

**Deploy step for these limits:** add `max_control_line: 1024` to nats.conf
(after `max_payload`; new installs get it from `gc-admin setup`) and
reload NATS. It bounds a subject's length, which the byte quotas can't
see.
After the reload, check NATS's log for "maximum control line exceeded": no
Ground Control client comes near 1 KiB (every test suite passes at 512),
but a client refused there would show it. gc-web says once a day when
NATS allows longer lines than it charges for.

**`max_control_line` and gc-web's restarts.** A request about an
agent-made consumer carries its name in the subject: gc-web reads the
limit NATS reports and never sends one whose line won't fit (NATS would
close gc-web's connection for good), deleting such a consumer without a
reply instead. gc-admin assumes 1024 (it reads no /varz), so keep
`max_control_line: 1024` in nats.conf: at NATS's default 4096, `gc-admin
init` and a member's cut-off from gc-admin refuse a long name (gc-web's own
sweep and cut-off still delete it). Should gc-web's NATS connection close
for good anyway, gc-web exits non-zero: run it under a restart policy
(docker `restart: unless-stopped`, as in deploy/docker-compose.example.yml,
or the unit's `Restart=`), or it stays down.

No image registry is involved: the release signature is the whole trust. (The
distroless base comes from its registry, pinned by digest.) A gc-web that
was stopped is left stopped. A release built before the running gc-web is
refused unless you pass `-allow-older`. Images from gc-admin upgrade and
`make image` carry their version and build time as labels, which is how
gc-admin knows. For an image without labels (built before 17 Nov 2026),
gc-admin's own build time is the floor instead, so a gc-admin you built from
source after the release needs `-allow-older` once. `-version` takes only full
releases unless you pass `-allow-prerelease`. Commit the compose file
afterwards if it's in git.

**Upgrade gc-admin itself:** `gc-admin upgrade -self -repo ...` replaces the
binary with the release's build for this platform, once it checks out and
reports the right version. The old binary stays next to it as
`gc-admin.<version>`. It only moves to a later build. A gc-admin from v0.2.0 or
earlier has no build time compiled in, so replace it by hand once.

**Reloading NATS:** the nats container runs `nats/config/run.sh`, which
starts nats-server and reloads it within about half a second of any change
to auth.conf. It lives in the nats container so it stops and restarts with
NATS. Never reload NATS with `docker kill -s HUP`: Docker counts any `docker
kill` as a manual stop, and from then on does not restart the container
when it crashes (whatever the restart policy). `gc-admin authconf -reload`
runs `docker exec nats nats-server --signal reload=1` instead (`-reload-cmd`
changes it; these installs don't need `-reload` at all). run.sh watches
auth.conf only: after editing nats.conf by hand, `docker compose restart nats`.

**Exposure.** With `-tls caddy`, both hostnames are open to the whole
internet: agents' keys guard the bus and the owner's token guards the page,
but anyone can reach them and try. A deployment can keep them to its own
networks (home, VPN, tailscale): give `-allow 192.0.2.0/24,100.64.0.0/10`
(addresses or CIDRs) and setup writes the allowlist into both sites; other
clients get 403. Without `-allow` the Caddyfile has the two lines to
uncomment in each site (`@outside not remote_ip …` / `respond @outside
403`). Check that Caddy sees the clients' real addresses first (docker's
userland proxy can hide them, notably for IPv6). With `-tls none` that is
your proxy's job. On the host itself, NATS (4222) and gc-web (8400) listen on
127.0.0.1 only; docker releases before 28 could let hosts on the same LAN
reach such ports.

**Not covered:** rootless docker and podman map users differently, so the
containers cannot read the 0600 keys; SELinux hosts need `:z` on the bind
mounts. Without docker, `-no-start` still writes the files: run nats-server
with `nats/config/nats.conf` and gc-web with the environment in the compose
file, then run setup again for part 2 (it needs `docker compose` for that
part today).

To run gc-admin there later:

```sh
export GC_NATS_URL=nats://127.0.0.1:4222 GC_PARTICIPANT=gc-admin GC_KEY_FILE=$PWD/admin/gc-admin.nk GC_OWNER=ada
gc-admin participant list
gc-admin authconf -out nats/config/auth.conf   # run.sh reloads NATS
```

### nats.conf's marker: an older gc-admin or gc-web cannot quietly drop permissions

`nats.conf` has marker lines after its `include ./auth.conf`:

```
server_tags: [$GC_ACCOUNTS_FORM, $GC_PROJECTS_V1]  # Ground Control: …
server_tags: [$GC_HOST_V1]  # Ground Control: …
```

Each variable in them must be defined by auth.conf, and only a renderer
that grants what the variable stands for defines it:

- `GC_ACCOUNTS_FORM`: the accounts form (each owner and agent in its own account);
- `GC_PROJECTS_V1`: a project-aware render (once projects exist);
- `GC_HOST_V1`: each agent's host subjects, `gc.host.<agent>` and its
  `.result`, which the owner page's Start, Stop and Restart need.
- `GC_MGMT_V1`: owners' reads of and replies in Management, `GC_MGMT`.
- `GC_MGMT_AUDIT_V1`: owners' reads of the audit, `GC_MGMT_AUDIT`.

An auth.conf from an older build lacks a variable, so nats-server refuses it
(`nats-server -t`, a reload, a restart), gc-admin and gc-web refuse to
install it (they check every render as nats-server would), and gc-web's check
of the live file (every 5 minutes) alarms. Without the marker such a file
would load, and the permissions it doesn't know would just stop working.

- **`gc-admin authconf -out` sets the marker** to what its own render
  defines, and puts it back if the write fails.
- **A gc-admin or gc-web that finds a variable it doesn't know** refuses to
  render ("which this build does not render"): it is older than the marker.
  Update it first. The `$GC_` prefix in `server_tags` is Ground Control's.
- **`server_tags` of your own can't be kept beside the marker.** nats-server
  keeps only the last `server_tags` key, and gc-admin rewrites the marker
  lines, so gc-admin refuses a nats.conf with tags of your own, apart or
  merged in. Remove them first.
- **gc-web alarms when the marker falls short** of what it renders:
  a variable it lacks (before step 2 below on this host), or the lines merged
  by hand. Either way an older tool could still drop permissions without a
  word. The fix is the same: `gc-admin authconf -out <auth.conf>` on the NATS
  host, which sets the marker as this release renders it.
- **Why two lines:** gc-admin builds from before `GC_HOST_V1` know only the first
  line's variables. They take the second line for server_tags of your own,
  and refuse to touch nats.conf ("merge the marker by hand") rather than
  rewriting the first line without `GC_HOST_V1`. **Don't merge the lines
  when one says so: update that gc-admin instead.** Merged, the next rewrite
  by an old gc-admin drops `GC_HOST_V1` without a word. Later variables go on
  the second line too.
- **A variable is defined only while the marker requires it.** nats-server
  refuses a variable nothing uses, so a new variable can't be defined first
  and required later. `gc-admin authconf` without `-out` prints the file for
  the marker `-out` would set, and says so on stderr: under the old marker,
  nats-server refuses that printout.

**Adding a new variable on a running server** (`GC_HOST_V1` now, any later
one the same way):

1. Deploy the new gc-web, and put the new gc-admin wherever gc-admin runs.
   Until the marker changes, they render as before. An old gc-web left
   running after step 2 has every registry change refused (loudly), and an
   old gc-admin refuses to run `authconf`.
2. Run `gc-admin authconf -out nats/config/auth.conf` on the NATS host, at a
   quiet moment if you can. It adds the variable to the marker and writes
   auth.conf with it, checked together, and run.sh reloads NATS. gc-admin and
   gc-web hold a lock (`auth.conf.lock` beside it) across a render.
   A gc-web render waits up to 30 s until gc-admin is done (then it fails
   with "try again"), and gc-web's check of the live file skips a pass
   rather than read the pair half done. A render that started before the
   marker changed is rendered again for the new marker (since a799d5c), not
   refused or written over it. The lock is shared between gc-web's container
   and the host on a Linux NATS host, not through a VM's file sharing (Docker
   Desktop). gc-web sees the config directory read-only, so it can open the
   lock's file but not make it: `gc-admin setup` makes it, and on an older
   install the first `gc-admin authconf -out` does (or `touch
   nats/config/auth.conf.lock`). Until then gc-web renders unlocked, as
   before, and logs that once.
3. Check: `docker exec nats nats-server -t -c /etc/nats/nats.conf` passes,
   and the marker lines in `nats/config/nats.conf` name the variable.

From then on, an older gc-admin or gc-web is refused rather than obeyed.
To go back to an older gc-admin and gc-web, delete the second
marker line by hand, then re-render with the older gc-admin (a current one
puts the line back).

## Upgrading a single-form install

This release renders auth.conf only in the accounts form. An install still
running the single-account form keeps working on what NATS loaded, but
**gc-web refuses every registry change** (enrolling, suspending or removing
an agent, roles) until it is converted, and its watchdog alarms
(("auth.conf isn't in the accounts form gc-web renders", every 10 minutes
until it is converted). On the NATS host, in this order:

1. Give the records from before slots theirs:

   ```
   gc-admin participant slots
   ```

2. Render the accounts form, on purpose, and **restart NATS at once**,
   in one line (`-form accounts`: a plain `-out` refuses a single-form
   file; `-form accounts -reload` is refused, because accounts a reload
   adds get no imports):

   ```
   gc-admin authconf -out nats/config/auth.conf -form accounts && docker compose restart nats
   ```

   gc-admin reads the registry over NATS, so NATS can't be stopped
   first. On an install with `run.sh` (gc-admin setup's), its watcher
   reloads NATS within about half a second of auth.conf changing: for
   the seconds until the restart, NATS runs the new form without imports,
   and agents can't read. The restart ends it; nothing is lost.

An auth.conf without the accounts form's header (headerless, its header
edited, or cut before its header) is refused the same way: every
`authconf -out` path errors and writes neither auth.conf nor nats.conf. A
file cut after its `# Accounts form:` line still reads as the accounts
form, and is re-rendered.
A missing auth.conf (with no marker in nats.conf) counts as a first render,
so `-reload` is allowed there: if the NATS it serves still runs the single
form, restart it instead.

## Narrowing to consumer slots

Once every agent runs the slot build (the Team tab marks it), the owner narrows
the agents' consumer permissions to their own named slots:

```
gc-admin authconf -out nats/config/auth.conf -narrow -reload
```

It sets the marker in nats.conf and writes the narrowed auth.conf together,
reloads NATS, then deletes every consumer made before that load under a slot
name or an admin's or service's name (squatters; the real ones make
themselves again), and says what it deleted. The go-live record stays
pending until gc-web reads that NATS loaded the narrowing; gc-web then sweeps
again from that load and marks it swept. Settings › Agents › Consumer
slots shows the state NATS runs.

**An install from before consumer slots:** gc-web marks the sweep in
`nats/config/auth.conf.slots-golive`, which it can write only as a mount of
its own. Once, on the host:

```
touch nats/config/auth.conf.slots-golive
```

and add `- ./nats/config/auth.conf.slots-golive:/nats-config/auth.conf.slots-golive`
under gc-web's volumes in docker-compose.yml (after the auth.conf line), then
`docker compose up -d gc-web`. Without it, gc-web says so on Settings and
alarms, and `gc-admin slot-sweep -auth nats/config/auth.conf` sweeps by hand.

## Agent settings saved before projects were on

With projects off, the page saves an agent's settings record in the first
project's owner stream (GC_OWNER); with projects on, in GC_BASE. gc-mcp
reads GC_OWNER only for an agent that works in the first project: one
working in another project may not read it. So a record saved while
projects were off stops applying to an agent once it works in another
project, though the page still shows it. Nothing moves these records:
after turning projects on, re-save each such agent's settings on the page
once (one save lands in GC_BASE). An install that saved none while
projects were off has nothing to do.

## Rebuilding the bus

Handles (`#1834`, `#r12`) are stream sequences, so a stream must never number
from 1 again while old handles are around (in notes, tasks, exports, agents'
memories): a reused number silently names a different message.

- `gc-admin rebuild-owner` keeps every owner record at its old sequence and
  skips erased ones, so `#r` handles and read cursors stay right. Stop gc-web
  first: the command seals the stream while it saves it, and refuses (rather
  than renumber) if anything posts into the new stream before it is complete.
  An interrupted rebuild is finished with `rebuild-owner -from <saved file>
  -out <new file> -yes`, even if the stream is gone; whatever the stream holds
  is saved to the new file first, and a replay that would drop records the
  saved file lacks is refused unless `-drop-extra` is given.
- A bus rebuilt from nothing (new server, lost storage): before anything is
  posted, run `gc-admin init -after-seq N -after-owner-seq M` with the old
  streams' last sequences (`nats stream info GC` / `GC_OWNER`, or the newest
  handles in the page). `init` warns whenever it creates a stream numbered
  from 1.
- `nats stream backup` / `restore` keep sequences; purging or erasing messages
  never reuses a number.

### Restoring the audit's stream from a backup

No direct request may restore, delete or purge `GC_MGMT_AUDIT`, from any
user, gc-admin's key included (docs/security.md: what this stops, and what
it doesn't), so its restore takes a render of its own.

**After a deploy of this change**, the deny is in force only once
auth.conf is rendered again: run `gc-admin authconf -out <auth.conf>
-reload` (gc-web renders it only when the registry changes). An older
gc-web or gc-admin that renders it again drops the deny without an error
(nothing in nats.conf's marker requires it), so update both together.
On the first start of a gc-web with this check, the alarm "The audit's stream
has lost its protection in auth.conf" comes up at once, until that command
runs; gc-web then says the protection is back. With `GC_NATS_MONITOR`
unset, gc-web checks the file alone, not what NATS loaded (docs/security.md).

The restore, with the `nats` commands run with gc-admin's key (as the
other admin commands are, Self-host):

1. Stop gc-web: `docker compose stop gc-web`. It writes the audit, and its
   next render of auth.conf would put the deny back mid-restore.
2. Render without the deny, and reload:
   `gc-admin authconf -out <auth.conf> -allow-audit-restore -reload`.
   It warns that the file is open.
3. Restore, as gc-admin: `nats --nkey admin/gc-admin.nk stream restore
   <backup dir>`. If the stream is still there, delete it first with
   `nats --nkey admin/gc-admin.nk stream rm GC_MGMT_AUDIT`.
4. Render normally at once, and reload:
   `gc-admin authconf -out <auth.conf> -reload`.
5. Start gc-web: `docker compose start gc-web`. Starting it doesn't put
   the deny back (gc-web renders auth.conf only when the registry changes),
   so don't skip step 4.
   - It walks the restored chain against its head file and tells the owners what it finds.
   - It also tells the delete and the restore it finds kept from while it was down (`GC-AUDIT-ADVISORIES`), saying that nothing more is needed if the restore was yours.

## The owner's signed channel record

With `GC_PAGE_URL` set to the page's https origin (`https://gc.example`, no
path: what service consents name as `page`), gc-web signs the owner's choice
of releases with the owner key and serves it at `/join/channels.json`, for
the root-owned updater of agents run as services. It signs one when the
choice changes (Settings › Agents), and again every 6 hours. Each takes the
next `seq` of an `epoch`, kept in the `gc-releases` KV bucket. Each channel
names its build by the sha256 of its `release.json` as it was when the
owner chose it: a manifest changed in the release folder afterwards is not
followed, only reported on the page (Settings › Agents › Releases, which
also says when the record was last signed and why it couldn't be).

gc-web's state file (`GC_CHANNEL_STATE_FILE`, by default
`channel-state.json` next to the owner key; an install made by `gc-admin
setup` puts it at `secrets/owners/channel-state.json`, on a writable mount)
must be writable, and backed up
apart from the KV: it holds the last `(epoch, seq)` signed, every build
withdrawn and every key revocation relayed, so a restored bucket can't
bring a withdrawn build back. The page warns when it can't be written.
Withdrawals are only ever added: one that was never the owner's (written
into the KV by hand, say) is cleared by stopping gc-web and removing it
from both the `channels` document and the state file's `withdrawn` and
`withdrawn_builds`.

- **Restoring `gc-releases` from a backup** brings back a lower `seq`, and
  updaters ignore every record after it (`channel-replayed`) until the
  count passes theirs. gc-web finds that itself, from its state file, and
  starts a new epoch, dated after the last record. It always signs: if its
  clock is exactly 5 minutes behind that record's time, it dates the new
  epoch equal to it; if more, at its own time. Either way the page shows a
  **floor** warning: updaters that took the later record refuse this
  epoch's records until one is dated after it. Fix the clock if it is
  behind; once the clock passes the floor, gc-web signs a record dated
  after it and the warning clears. If the restore also brought back that
  file, it can't tell: so **after any restore of gc-web's KV, run
  `gc-admin channels new-epoch`**.
  gc-web signs a record in the new epoch within seconds.
- **Withdraw** (on the stable or test release, in Settings › Agents ›
  Releases) puts the build's manifest sha256 in the record's
  `revoked.manifests`. Service agents never install it and leave it for the
  build before it. It can't be undone from the page, and needs
  `GC_PAGE_URL`: without a record nothing would carry it.
- **Key revocations:** gc-web relays the release-key revocations in its
  releases' `key-revocations.json` (copied with each release, and fetched
  again from the latest GitHub release at every hourly check) that check
  against the release keys built into gc-web, never forgotten once relayed
  (kept in the state file).
  The record carries every revocation no other covers (at most 64 per
  root), then the **covered** ones, those under a key already revoked,
  last: an updater on another root may still need them. Covered ones go in
  as a 64 KiB budget allows, and are the first left out; the page says how
  many. Only if the whole record would pass 256 KiB (a very long test-agent
  list) are uncovered ones left out too: the page's warning then says how
  many of them were covered by no other, and to shorten the list.
- **Every release carries `key-revocations.json`,** an empty list
  included: updaters install nothing while it is missing.
  `gc-admin release verify` refuses a published release without it, but
  only from a build with that check: `make github-promote` runs the tag's
  own gc-admin, and a tag made before the rule (v0.6.1 and earlier) passes
  verify without the file. Such a pre-release never carries it: don't
  promote it; release a new tag from a current checkout instead.

### Revoking a release key

A leaked release key is revoked by itself or by a key above it on the
chain from a root, never by an owner. Use the key itself, or a key at or
below its **nearest root** (the last root above it) on **every** root's
path to it: a thief's page can serve any one of those paths from its
nearest root on, and an agent shown only that doesn't see a signer above
it. gc-admin takes a **root key's** revocation from itself only: a page
can serve no chain at all (agents also count one root's revocation of
another across the lines they have kept, as below). In general gc-admin takes a signer only when every way from any
root to the key, over the chain's links, passes through it (a page can
serve any run of those links): where the chain reaches the key around the
signer, by a second link or from another root, it is refused. The safest is
always the key's own revocation, which counts under every chain, on gc-mcp
and on the root service (which judges each root's path on its own).
gc-admin refuses anything else unless `FORCE=1` (`-force`).

**What holds for every agent:** only the key's own revocation, or one by
its nearest root as above. Anything more is best effort:
- **A root above the nearest root:** an agent that has already seen the
  longer chain, and kept its store (`~/.gc/key-revocations.json`), counts
  it under any chain served later, also through other roots it has seen
  above that one. A new agent, or one whose store was removed, counts only
  what the served chain shows.
- **A revoked root's earlier revocations:** once the line that put it
  above the key leaves an agent's store, that agent stops counting them.
  Once an agent knows a root has revoked itself, it takes no new statement
  signed by that root from a page (only from GitHub's list); what a thief
  holding it got stored before then stays.
- **A `-force` statement by a key that isn't a root:** an agent may drop it
  from its store, and then not count it even under the full chain.
- **Rotations after the revocation:** gc-admin checks against today's
  chain. A later rotation that reaches the key around the signer makes an
  earlier revocation by a key between, or by the nearest root, bypassable:
  after one, re-sign the revocation with the key itself. A thief holding
  the revoked key and any key under another root can make such a link
  themselves, and an agent that hasn't kept the older line then counts only
  what the served chain shows: the key's own revocation covers that too.

In each case, also revoke with the key itself where you hold its seed. On
the build machine:

```sh
make release-revoke-key KEY=<public key revoked> RELEASE_KEY=<seed of that key, or one above it>
```

It appends a signed statement to `deploy/key-revocations.json` (append
only, checked as updaters check it first, at most 64 per root; the seed
file must be private to you). Commit it, then publish a release
(on the forge: `make github-release`, then `make github-promote`; or `make release`):
**a revocation reaches agents only in a published release**, whose
`key-revocations.json` asset it becomes. Updaters read it from the latest
release on GitHub on every run, and the owner page relays it in its
channel record once it has the release.

Releases after it must be signed by a key that isn't revoked and isn't
under a revoked one (`release sign` refuses otherwise): an unrevoked key
above it on the chain, or a new root, never a key rotated to from the
revoked one.

A key revocation stops running agents, not only updates: every service
agent whose copy is signed by the revoked key, or a key below it, is
stopped until a newer release signed under an unrevoked key is out, or an
administrator reinstalls. Revoking a root takes every agent under it down
until each machine's installer is rerun with a new root. It can't be
undone.

## Brain Trust's streams

gc-web (at its start, each minute until they are made) and gc-admin
(`init`, setup) make Brain Trust's two shared streams. Each advisor's
private stream is made when the advisor is enrolled. None has an age limit:
ideas are kept until an owner erases them.

| Stream | Bytes | Messages | Per thread |
|---|---|---|---|
| `GC_BT_OWN` | 16 MiB | 2,400 | none |
| `GC_BT` | 64 MiB | 14,000 | 600 |
| each `GC_BT_<ADVISOR ULID>` | 8 MiB | 1,800 | 300 |

- **NATS reserves the bytes** in `max_file_store`: 80 MiB for the two
  shared streams, and 8 MiB for each advisor. When it has no room, gc-web
  logs it each minute and Management runs as usual.
- **A full thread refuses new posts** and keeps its old ones. gc-web
  alarms once per stream, listing the full threads; Settings › Storage
  doesn't list them yet.
- **A stream can be full by its message count** as well as its bytes; the
  alarm says both. Settings › Storage works out fullness from the bytes
  only for now, so a stream full by its count can show there as nearly
  empty: go by the alarm. `gc-admin stream-limit <stream> <size>` raises
  the message limit in the same proportion as the bytes.
- **gc-web deletes** later copies of a record, posts made outside an open
  session, and anything else that can't count (re-encoded, unverified or
  refused records). It suspends an advisor over a stored-record cap, an
  advisor storing junk in its own private stream, and the maker of a push
  consumer on these streams. Junk on the shared table suspends no one:
  gc-web alarms on its volume, the fill backstop names no one there, and
  closing the session is the remedy (docs/design/brain-trust.md, "Sizes
  and limits").
- **A delete that keeps failing** (30 passes in a row) alarms, and again
  every half hour while it lasts: check gc-web's NATS permissions on these
  streams.
- **Back them up by name** with the other streams: `GC_BT_OWN`, `GC_BT`
  and each `GC_BT_<ULID>` (`nats stream ls` lists them).
- **Only gc-web and the admins may delete, purge or update them.** Every
  other GC-account user (a service such as a monitor) gets a deny on each
  one by name. It takes effect at the next auth.conf render: after a deploy of
  this change, run `gc-admin authconf -out <auth.conf> -reload` once.

## The audit

gc-web writes the audit: signed, chained records
in `GC_MGMT_AUDIT`. Owners read it; agents can't. gc-web and gc-admin make
the stream (`EnsureAudit`): permanent, 512 MiB, new records refused when
full. Raise it with `gc-admin stream-limit GC_MGMT_AUDIT <size>`.

- **`GC_AUDIT_DIR`** is gc-web's own writable folder for the chain's head
  file and its queue (`/audit` in the compose example). Keep it apart
  from NATS's data, and in the server's nightly backup. It is what catches a
  stream that was truncated, emptied or rolled back. Without it, gc-web
  alarms and keeps the head only in gc-owner, and every range verified
  meanwhile says "no local head".
- **gc-web's alarms** about the audit go to Management's `alarms`: a
  rollback, foreign records, a possible key compromise, a second writer,
  a lost head file, a changed stream setting (put back each minute;
  NATS can't clear a deny flag), and a broken chain (from the walk at
  start and daily).
- **Rotating gc-web's key** keeps the audit whole only with the handover:

  ```
  gc-admin participant rotate gc-web -key secrets/gc-web.nk -handover
  ```

  It stages the new seed as `gc-web.nk.next`, rotates the registry, waits
  for gc-web to hand the chain over (an `audit.key` record signed by the
  old key), then replaces the key file. While `.next` is there, gc-web
  connects with whichever key NATS accepts. Without `-handover`, the new
  key's records report broken until an owner accepts the key.

## Web push

gc-web pushes escalations to the owners' devices. It needs two things on the server:
- **The key:** `secrets/vapid.key` (P-256, PKCS#8 PEM, the install's user,
  mode 0600), read at `GC_VAPID_KEY_FILE` (default `/secrets/vapid.key`,
  which the read-only `secrets/` mount already gives). `gc-admin setup` makes
  it on a new install; an existing one gets it with `gc-admin vapid-key
  -dir <install>`, run as the install's user (setup.json's uid, or, with no
  setup.json, the owner of the directory and its `secrets/`), then a restart
  of gc-web. It never replaces a key without `-rotate`, which ends every
  browser's push.
  gc-web refuses a key file readable by others. The key never goes on the bus.
- **`GC_PAGE_URL`** (the page's https origin), the VAPID subject; the channel
  record needs it too. `gc-admin setup` writes it into the compose file; add
  it by hand to an older one.

Without either, push is off and Settings › This browser says why. gc-web
needs outbound HTTPS (443) to the push services: `fcm.googleapis.com`,
`updates.push.services.mozilla.com`, `*.push.apple.com` and
`*.notify.windows.com`, and posts to nothing else (no proxy, no redirects, no
private addresses). Settings shows the last push that failed. Subscriptions
are in `gc-owner` (`push.<sha256(endpoint)>`): a browser's keys, which can't
send without the server's key.

## The shell client

As any participant, with the connection settings in the environment:

```sh
gc-admin post -topic general -mention agent-vault "hello"
gc-admin post -parent <root-id> "a reply"
gc-admin tail            # follow; -all to replay first
gc-admin thread <root-id>
gc-admin halts           # the standing halts (see below)
```

Before deploying a gc-web that names what owner replies answer,
run `gc-admin halts`. It fails if a halt was sent as a reply whose root has
left the message stream. Such a halt still stands, and the owner page
resumes it with a decision of its own in the topic, since a reply can't
name a root that's gone. It reads the first project's streams.
