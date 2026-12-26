---
title: "Updating agents"
description: "How gc-mcp updates itself, and how releases reach agents: test first, then everyone."
sidebar:
  order: 9
---

Nothing to do: gc-mcp updates itself. Each time Claude Code starts it, it asks
the owner page (`/join/release.json`) for the current release. If that release
is newer than itself, gc-mcp downloads its platform's binary and checks it
against the manifest. It then swaps the binary in and restarts as the new
version before the session sees it.

- **It installs only what the release key signed.** The manifest must be signed
  by a release key compiled into gc-mcp (`deploy/release.pub` lists them: the
  key in use and, optionally, a spare), or by a key the release's rotation
  chain (`release-keys.json`) hands signing to from one of them. The private
  key stays on the build machine (`~/.config/groundcontrol/release.nk`), so a
  compromised owner page or proxy cannot push code to agents.
- **It never installs an older build.** A release must be newer (by build time)
  than the running build, so an old signed release cannot be replayed to roll
  agents back. To roll back on purpose, rebuild the old commit.
- **If the page is unreachable or slow**, gc-mcp gives up after about 3 seconds
  (20 for the download) and runs the build it has.
- **To turn it off on one machine,** set `GC_AUTO_UPDATE=off` in the project's
  `.mcp.json` env. `gcrun service install` sets it for a service that runs
  root's copy of gc-mcp.
- **To see what each agent runs,** look at Settings › Agents: the gc-mcp
  build is in its own column, with an **outdated** chip until its session
  restarts (Team › Agents shows the chip too).

To update by hand, in the project: `gc-mcp update`. Or re-run the install
command: on a machine that already joined, it only refreshes gc-mcp and the
project config, and sends no new request. Builds from before auto-update
(31 Oct 2026) need the install command run once.

**What is trusted where:** every update is checked against the release key.
A first install from the owner page (`/join/join.sh`) trusts that page: the
script checks gc-mcp against `SHA256SUMS` from the same page, so whoever
controls the page controls what a new agent installs.

A first install from a GitHub release doesn't. Each release carries its own
install scripts, with its gc-mcp checksums written in. They download gc-mcp
from the release and take only the NATS URL from the owner page
(`/join/config`):

Each command downloads the script, checks its sha256 and only then runs it.
Take the sha256 from [the install scripts'
checksums](checksums.md#the-install-scripts-checksums), the reviewed table in this
repository, never from GitHub (its `SHA256SUMS` and release notes aren't
signed). A release with no row there yet isn't installed by hand: wait for
its row, or run `gc-admin release install-row -dir <its downloaded files>
-expect <release.pub>`, which checks the files against the signed manifest
and prints the sha256s:

```sh
sh -c 'f=$(mktemp) && curl --proto "=https" --proto-redir "=https" -fsSL -o "$f" https://github.com/<releases repo>/releases/download/<version>/install.sh && if command -v shasum >/dev/null 2>&1; then echo "<install.sh sha256>  $f" | shasum -a 256 -c -; else echo "<install.sh sha256>  $f" | sha256sum -c -; fi && sh "$f" "$@"; r=$?; rm -f "$f"; exit $r' -- https://<owner page> <agent-name|-> [role,role|-] [invite-code|-] [alias]
```

```powershell
& { $ErrorActionPreference = 'Stop'; $p = [Net.ServicePointManager]::SecurityProtocol; try { [Net.ServicePointManager]::SecurityProtocol = $p -bor [Net.SecurityProtocolType]::Tls12; $b = (Invoke-WebRequest -UseBasicParsing https://github.com/<releases repo>/releases/download/<version>/install.ps1).RawContentStream.ToArray() } finally { [Net.ServicePointManager]::SecurityProtocol = $p }; $h = [BitConverter]::ToString([Security.Cryptography.SHA256]::Create().ComputeHash($b)) -replace '-'; if ($h -eq '<install.ps1 sha256>') { & ([scriptblock]::Create([Text.Encoding]::UTF8.GetString($b))) -Web https://<owner page> [-Name <agent-name>] [-Roles <role,role>] [-Invite <code>] [-Alias <alias>] } else { throw 'install.ps1: wrong sha256' } }
```

Take this command and its sha256 from these docs, not from the owner page:
a compromised owner page could show a different one. Once the release
everyone runs (the stable choice) came from GitHub, the owner page's invites
show this form too, for that release. Until then they show its own `/join/`
command.

What this rests on: the release on GitHub being intact. The install scripts
aren't signed; the checksums they carry are the signed ones, and the
reproduce workflow checks that each published script is exactly the one the
signed manifest makes. Turn on **immutable releases** for the releases repo
(repository Settings → General → Releases), so that a published release's
files and tag can't be replaced afterwards. Without that, anyone who can
write to the releases repo could swap a script after the check.

An install from a release gets that release's build, whatever the owner has
chosen on the page. Agents never move to an older build, so pick a release
no newer than the owner's stable choice, or choose the newer one on the page.

## Releases: test first, then everyone

gc-mcp releases are published separately from gc-web, so deploying gc-web
never changes what agents run. Each release is a folder on the server
(`RELEASE_DIR/<version>/`, e.g. `/srv/stack/groundcontrol/releases/<version>/`), mounted read-only into
gc-web. The owner page decides which one each agent gets:

- **Everyone** gets the stable release.
- **Test agents** (the agent's panel → Machine → *Use as test agent*, or the chips under Test agents in Settings › Agents → Releases) can
  get a newer release first.
- Agents and their releases share one page, Settings › Agents. A line on
  top says the release everyone runs, the test agents' (if any) and how many
  agents are outdated. When a release is published, a bar below it (and a
  line on Team › Agents pointing to it) offers **Try on test agents**, which
  sends it to them only, and **Update everyone**, which makes it stable.
  Agents on an older build are listed with **Ask them to restart…**. The
  *Releases* fold under the agent list shows every release, the test agents
  and where releases come from (`#settings/releases` opens it).

gc-mcp asks for its own release (`/join/release.json?for=<name>`). The name
only picks which release it gets; the signature is still what makes it
trusted. The first release ever published becomes stable by itself. After
that, nothing reaches agents without the owner's click. If gc-web cannot
read the choice, it serves the last choice it read, or none at all, and
never the newest build.

On the build machine (commit first: releases are built from a commit):

```sh
make release-key           # once: ~/.config/groundcontrol/release.nk; commit deploy/release.pub
make release               # build, sign and publish this commit
make rollback REV=<good>   # undo a bad release: rebuild a good commit as a new release
make reproduce REL=<dir>   # rebuild a published release (check out its commit) and compare
make release-rotate NEW_SEED=<seed file>   # hand release signing to a new key (it co-signs)
```

**Builds are reproducible.** A release holds gc-mcp for each platform,
gc-admin, the gc-web binary, root's updater and launcher for each platform
(`gcrun-updater-*`, `gcrun-launch-*`), and the service installers
(`install-service.sh`, `install-service.ps1`, rendered with those builds'
sha256 and `deploy/release.pub`), all listed in the signed manifest. The same
commit, version and build time give the same bytes on any machine:
- the toolchain is the official Go release that `go.mod` names (fetched by
  `GOTOOLCHAIN`, not a distribution's build, which stamps a different
  version string);
- nothing comes from the environment: no VCS stamp, experiment, workspace or
  CPU level.

The build time is when the release was built (it orders releases), and the
manifest records it. So anyone can check a release with `make reproduce
REL=<folder>`: on the release's commit, it verifies the manifest as gc-mcp
does, rebuilds with that version and build time, and compares every file,
the updater, the launcher and the service installers included. A published
release that lacks the updater or the launcher for a platform it has a
gc-mcp for fails `release verify` (and root-install refuses it).
Of the binaries, `/join/` serves only gc-mcp's. (Releases from before 16 Nov
2026 can't be checked this way. The gc-web image holds the release's gc-web
binary only if `make image` is given the release's `VERSION` and `BUILT`.)

**Moving the release key.** `deploy/release.pub` names the roots compiled
into gc-mcp, one per line. A second line can hold a spare kept elsewhere.
`make release-rotate NEW_SEED=<seed file>` appends a statement to
`deploy/release-rotations.json` that hands signing to the new key. The
current key signs it, and the new key co-signs it, accepting the hand-over
(`release rotate -seed CURRENT -to-seed NEW`). So make the new
key first (`gc-admin release keygen -seed FILE`) and keep its seed for the
rotation. Both seeds must be on the one machine that runs the rotation (a
detached acceptance step isn't offered). A link the receiving key didn't sign never counts. Every rotation
from here on is co-signed: no release has ever published an older,
singly-signed link. From then on every release carries that chain
(`release-keys.json`) and must be signed with the new key.

The order matters, because an agent can follow the chain only once it runs a
build that knows how:
1. Upgrade the server's gc-admin, then gc-web, to v0.7.0 or later (the first
   build that knows co-signed, v2, links) before any release carries a
   `release-keys.json`. Both up to v0.6.1 read that file whenever a release
   has one, and refuse the whole release, even one still signed by the
   current key: `release-keys.json: json: unknown field "to_sig"`.
   - **gc-web up to v0.6.1** then takes no such release, so no agent
     updates through it, bridged or not.
   - **gc-admin up to v0.6.1** can't check one with `release verify` (from
     v0.1.0), nor move gc-web or itself to it with `upgrade` (from v0.3.0).
   - **If one was missed:** `gc-admin upgrade -version <the bridge's tag>`
     (step 2, which carries no `release-keys.json`), first with `-self`,
     still works from an old gc-admin, and from there it takes the rest.
2. Publish a bridge release of v0.7.0 or later, still signed with the
   current key and with no `release-keys.json`. This step can't be skipped.
   - **gc-mcp up to v0.6.1** reads `release-keys.json` only when a release
     is signed by a key that isn't one of its roots, and refuses a chain
     that holds a v2 link (the same error).
   - So a root-signed release with the file beside it still installs on
     those agents (once gc-web is v0.7.0 or later, step 1), but the first
     release signed by the new key doesn't. Each agent then stays on its
     build until the install command is run again by hand.
   - The release, the rotation and each build's answer (gc-mcp, gc-admin,
     gc-web) are pinned by `TestCompatV061WithV2Chain` (internal/release),
     run against v0.6.1's own verify code. That code, and gc-mcp's choice of
     when to read the file, are the same back to v0.1.0.
3. In Settings › Agents, check that every agent runs the bridge release (or
   later), before any release is signed with the new key. An agent still on
   an older build accepts only the old key and stops updating after the
   rotation. It then needs the install command run again by hand.
   - **The page holds to this:** choosing a release, stable or test,
     that carries `release-keys.json` or is signed by a key that isn't a
     root is refused while any agent reports a build before
     `release.BridgeVersion` (v0.7.0), or none gc-web can read (offline
     with no host status, or the connections unreadable). The refusal lists
     those agents. **Choose anyway** takes the owner token, for when you
     know they're past it, or accept that they need their install command
     again. Adding test agents for such a test release is held the same
     way; a rotated release whose own build is before the bridge isn't
     taken at all.
   - **What the page can't see:** an agent counts by what its connections
     report, and, while its host isn't connected, by the host's last status
     (only a host connection speaks for the host: a session may run another
     copy of gc-mcp). A build that connects only later, or a second copy of
     the agent on another machine, isn't seen; offline with no host status,
     it counts as unknown.
   - **The guard knows a release is rotated by its `release-keys.json`**, or
     by a signer that isn't one of gc-web's roots. After a re-root (below),
     gc-web's roots are the new keys, so keep shipping the chain with every
     release: a new key's release without it would pass as not rotated,
     though agents on older builds can't verify it.
   - **So does gc-admin, as a warning:** `release rotate`, and `release
     sign` for such a release, warn while the stable release the owner
     page's channel record names is before the bridge. Give them the page
     with `-page https://<page>` (`make release-rotate`/`make release`:
     `PAGE_URL=https://<page>`); without it they warn that they can't tell.
     Once the bridge is stable they note that agents move to it only when
     they restart, so check Settings › Agents anyway.
4. Rotate, commit the chain, and sign the next release with the new key.

**Retiring an old key.** Rotation adds trust and revokes nothing. Agents
whose builds have the old key as a root keep trusting it, and the release
folder comes from the owner page, which nothing trusts. So a release signed
by an older key of the chain still installs if it is newer than the agent's
build. To stop trusting the old key:
1. Re-root: put only the new keys in `deploy/release.pub`.
2. Keep the chain. It still ships for agents on older builds, and a re-rooted
   build skips the part of it before its own roots.
3. Publish. As agents move to the re-rooted build, the old key is trusted
   nowhere.
4. Run the service installer again for every service agent. A
   consent names the root it was given for. A re-rooted root's updater
   refuses a consent naming a root the build no longer has, so those agents
   get no further release until the installer writes a new consent with the
   new root over it. The host itself still starts on the consent it has.

gc-mcp updates itself to a release a rotated key signed only when GitHub
answers with the latest release's `key-revocations.json`: a page
alone can't vouch that the key isn't revoked. After a rotation, an agent
that can't reach github.com is updated by hand (its install command again)
or by root's updater.

**If a release key is stolen**, rotation alone does not help. Whoever holds
the key can sign a newer build for every agent that trusts it. Rotate to a
fresh key first (`make release-rotate` signs with the stolen key, which must
still be a root then), then re-root without it in the same release, publish
it at once, and check in
Settings › Agents that every agent has moved. To bring back an agent you can't
account for, run the install command again. An agent on v0.6.1 or earlier
can't follow a co-signed chain at all (step 2 above): it keeps trusting the
stolen root until its install command is run again by hand, so count those
agents first.

**Using the spare.** If the current key is lost, sign with the spare. It is a
root that the chain never handed away from, so `release sign` takes it even
while the chain names the lost key, and every build that lists the spare
trusts it (builds from before the spare was listed don't). Then re-root at
the spare without the lost key, as above. The chain can't continue from the
spare, because only the key it names last can extend it. Once agents run the
re-rooted build, move the old chain aside and start a new one from the spare
(`make release-rotate RELEASE_KEY=<spare seed>`).

**Releases.** Releases are published from the maintainer's machine to the
releases repo on the forge, rebuilt there and compared byte for byte by the
source repo's `reproduce` workflow, and made full releases only once that
passes. No signing key or upload token is stored on the forge. Then the
release's checksum rows (below) are committed, and the public docs are
published. Publishing a release is the maintainers' step.

**`make test`.** It runs every test once, with every owner and agent in its
own NATS account: the accounts form, the test bus's only mode since the
single-account form was retired. `make test` also
sets `GC_TEST_BROWSER` to a headless Chromium when one is installed (Chrome,
Chromium or Brave), for the page's browser layout test
(`TestLinkNoteLayoutInBrowser`: a link's "where it opens" note stays on its
link's line and inside its card). Without one the test skips; with
`GC_TEST_BROWSER` set to a browser that can't start, it fails, so a broken
setup isn't read as a pass. `make test GC_TEST_BROWSER=` skips it.

The two long packages run in parallel parts (`deploy/test-parts.sh`):
`internal/web` took about 100 minutes one test at a time, and
`internal/transport/natstransport` 33. Each is built once as a test program,
its own list of tests is cut into `TEST_PARTS` parts (default 4), and the
parts run `TEST_PARTS` at a time beside a plain `go test` of every other
package. The parts are balanced by each test's time in the last run, kept in
`bin/test-times`. The run fails if a part fails, and the output names the
failing tests and shows the end of that part's output. It also fails if a
listed test ran in no part, or in two. Each part is a whole test program, so
on a machine that also runs reviews keep `TEST_PARTS` small (`make test
TEST_PARTS=2`). Temporary files go under `TMPDIR`: they are removed after a
run that passes, and kept and named after one that fails (the logs; the
test programs are removed). The two long packages always run in full: go
test's cache serves only the rest. A part runs its names in chunks of at most
24 KB of `-test.run` pattern on Windows and 100 KB elsewhere
(`TEST_CHUNK_BYTES`), one after another, each with the timeout, so no
command line passes Windows' limit (32 KB) or Linux's on one argument
(128 KB). `make deploy` runs `make test` through `make all`.

**`make test-race`** runs the same under the race detector (it needs cgo and a C compiler). Each package gets `TEST_TIMEOUT`, 180 minutes, far past go test's 10-minute default: under -race `internal/web` takes about 145 minutes on Linux and `internal/transport/natstransport` about 35. A -race run by hand needs `-timeout 180m` too (for one package as well), or it stops at 10 minutes with a panic that looks like a hang.

A scratch kit, to try the service installers against a repo of your own, signed with a throwaway key (make one with `go run ./cmd/gc-admin release keygen -seed <throwaway seed>`, which prints its public key): `make kit SERVICE_REPO=<owner/repo> VERSION=0.0.0-scratch<n> RELEASE_KEY=<throwaway seed> RELEASE_PUB=<its public key>` (or `make dl` with the same) links that repo in as their `{{BASE}}`. All four go on the make command line, never in `local.mk`: make refuses `SERVICE_REPO` from `local.mk`, with any other version, with the default `RELEASE_KEY`, with a `RELEASE_PUB` sharing a key with `deploy/release.pub` or the rotation chain, and for any goal but `kit`, `dl`, `cross`, `build`, `vet`, `test`, `test-race` and `changes` (so never `release`, `rollback`, `github-*`, `deploy`, `agents` or `image`); gc-admin and root-install refuse it with any other version, and a scratch gc-admin's `release sign` refuses a seed that is a `deploy/release.pub` root or on the chain. A real release's gc-web, gc-mcp, root updater and `gc-admin release sign` and `verify` refuse any `0.0.0-scratch*` version. These guards are make's and gc-admin's: a hand-run `go build -ldflags -X ...ServiceRepo=...` and `release sign` with the real seed (say, a gc-admin built without the scratch repo, or run outside the checkout with a release.pub of its own) can get past them; what contains it is that every real build (gc-web, gc-mcp, the updater, gc-admin) refuses a `0.0.0-scratch*` version.

**Owner pages take releases from GitHub.** Set `GC_RELEASES_REPO` to the
releases repo (`owner/name`) in gc-web's environment, and mount the releases
folder (`GC_RELEASES_DIR`) **read-write**. gc-web then asks GitHub's API about
hourly (no token needed) and copies in each new full release:
- it skips drafts, pre-releases, tags that aren't `vX.Y.Z`, and releases older
  than the stable choice;
- the manifest must be signed by a release key gc-web was built with, or by
  one the release's rotation chain hands signing to;
- each gc-mcp build must match the manifest's hash. gc-admin and gc-web builds
  aren't fetched, since `/join/` never serves them;
- the release's `install.sh` and `install.ps1` are compared with the ones the
  signed manifest makes (see *Which install command invites show*, below);
- the rotation chain (`release-keys.json`) is kept whenever the release has
  one, even if gc-web trusts the signing key directly, for agents built with
  an older key;
- `SHA256SUMS` is made from the checked manifest, not taken from GitHub;
- a release is written to a hidden folder and renamed into place only once
  all of it checks out.

Only then does gc-web offer it.

**Which install command invites show.** Once the release everyone runs came
from GitHub, invites point new agents at its own `install.sh` and
`install.ps1`, but only if both are exactly the ones its signed manifest
makes and GitHub marks the release **immutable**, so they can't be swapped
afterwards. The command downloads the script, checks its sha256 (the one
the signed manifest makes, which gc-web records when it fetches the
release) and only then runs it, as above. Otherwise invites keep the page's own `/join/` command, and
Settings › Agents → Releases says why. Two reasons to expect:
- immutable releases aren't on for the releases repo;
- a release changed the install scripts and this gc-web is older (it renders
  them with its own templates): deploy a newer gc-web. The spelling of
  `GC_RELEASES_REPO` must also match the repo's exactly, since it's part of
  the scripts.

The release's builds are taken either way.

Nothing changes for agents: a fetched release is listed in Settings › Agent
releases with a link to its notes, and goes out only when you choose it. That
includes a new page's first release: one from GitHub is never chosen
automatically. If the folder is read-only, gc-web logs a warning and the page
says the check is off. Agents check every release against their own
compiled-in keys anyway, so a gc-web that fetched something bad couldn't get
it installed.

A release that fails a check is tried again after an hour, then less often,
up to once a day; the page shows its last error until it succeeds. Redirects are
followed only to GitHub's own hosts.

What stays unsigned: `features.txt` (what a build can do, which gc-web uses to
decide what it may turn on) and the full/pre-release flag. Both rest on the
releases repo itself: the reproduce workflow checks a release's files, and
immutable releases keep them from changing afterwards. Anyone who can write to
the releases repo can still publish a signed build as a full release before
it's reproduced, or withhold releases. They can't publish a build the
release key didn't sign.

**Rollback has to be a rebuild.** Agents never install an older build, so the
old release can't simply be picked again. `make rollback` rebuilds that
commit with a new build time and publishes it as `<tag>-rb<time>-<commit>`
(`<tag>` the last tag the commit has, `v0.0.0` for none). Then release it on
the page like any other. If an agent is stuck on a build that fails at
startup, its update check still runs first. As long as the check itself
works (which a test agent shows), restarting the session gets the fix.
- **Past a rotation, only to a commit at or after tag v0.7.0** (the bridge).
  With a chain in `deploy/release-rotations.json`, `make rollback` refuses
  any other commit (the commits from `0fa53ca`, co-signed links, to the tag
  too: `git describe` gives them a v0.6.1 base), and refuses outright on a
  checkout without the tag (`git fetch --tags`). The owner page refuses a
  rotated release whose own `<tag>` is before v0.7.0, owner token or not:
  agents that installed it could follow no later release. The
  page goes by the version alone, so a kit built by hand from an older
  tree but named v0.7.0 or later would pass it: build releases only with
  `make release` and `make rollback`.
- **Don't roll service agents back into main `1ae82b4..54cab82`** (the
  root-install core and the release tooling). Those builds'
  root-install and service report predate their follow-ups (an invite file
  left behind on an early refusal, the agent program looked up only along
  the filtered PATH, a folder that can't be resolved taken as cleaned), and
  their service installers are placeholders. Pick a commit before `1ae82b4`
  or one after `54cab82` that has their follow-ups (`make rollback` refuses a
  `REV` in that range, both ends included).
- **A rollback, or any `make release`, isn't on GitHub,** and the service
  installers download from the GitHub releases repo alone: root-install
  refuses a version that isn't `vX.Y.Z`, and the owner page offers the
  service line only for GitHub releases.

**The service installers carry the roots only** (`deploy/release.pub`), not
the rotation chain. After a key rotation a release is signed by a key the
roots reach only through the chain, so the installer needs the release's
`release-keys.json` (root-install's `--release-keys`) downloaded beside its
`release.json`: check that the release has one (every release signed after
a rotation does) before giving out its service line.

**What a release can do.** `make release` also copies
`cmd/gc-mcp/features.txt` from the commit it builds into the release
folder. It stays outside the signed manifest, which older gc-mcp verifies
field by field, and it is never served to agents: only gc-web reads it. A
rollback builds an older commit, so it carries only that commit's features.
Releases published before the file existed have none. To get a feature
there, publish a new release; don't edit a published one.

**Builds that don't update together.** Agents, gc-web and gcrun's console
wrapper won't always run the same release, so each side says what it is: a
protocol number and the names of its features. Each side uses something
new of the other's only if the other listed it.
- **An agent to gc-web:** gc-mcp puts them in its bus connection name
  (`gc:<name>+<protocol>:<feature>,… <account>@<host>/<version>`), built
  from the same `features.txt`. gc-web then knows what a build can do even
  without a release folder for it, such as a development build. For a build
  that lists nothing (from before 17 Nov 2026), it reads the release's
  `features.txt`, as before.
- **gc-web to agents:** `/join/config` adds `protocol=` and `features=`
  lines. gc-mcp uses a page endpoint only if it's listed there, or if the
  page lists nothing (then it tries, as before).
- **gcrun to gc-mcp:** the console wrapper lists them in its first frame.
  gc-mcp updates in place under a gcrun that keeps running, so it sends a
  new kind of frame only to a wrapper that listed it. An older wrapper would
  end the connection, and the owner's typing with it.

Like the version, all of this is what the build says about itself: it
decides what each side sends, never who may do what. The protocol number
goes up only for a change no feature name can cover. **Support window:**
gc-web works with gc-mcp releases back to the previous minor release (today
that's everything back to the first). An agent below that shows as
**unsupported** on Team › Agents and in Settings › Agents; run its install
command again.

**The short roster.** Once the stable release has `live-team` and every
connected agent runs a build that has it, the roster draft stops listing
agents. Agents get the team from `chat_whoami` instead. The Team policy card
(Team → Rules) then says to publish the short roster once. After that, alias, location, role,
lead and membership changes never change the rules, and an agent on an
older build that connects later is told by the short roster itself to
restart. Before the switch, if gc-web can't tell who is connected (no
`GC_NATS_MONITOR`, or the monitor can't be read), it keeps the full list.
gc-web never makes the switch on its own, and a rollback past the feature
brings the full list back. Publish the short roster as drafted: an edited
one isn't recognized as the switch.


## Adding a release's checksum rows

Each table on the [checksums page](checksums.md) gets a row per release, in a
reviewed commit.

### The service installer's checksums

What the owner page's one-line service install is checked against: for each
release, the sha256 of its `install-service.sh` and `install-service.ps1`
(from its signed manifest and SHA256SUMS) and the release key that signed
it. The line must name the same three, and download from
`github.com/mesmerverse/groundcontrol-releases`. **Publishing a release
adds its row to its table** on the [checksums page](checksums.md#the-service-installers-checksums) (a release step: the release's SHA256SUMS lists the
two sha256s; this list is in the repository, so a change to it is a
reviewed commit, not something the owner page can do). `make
github-promote` prints the row from the release's signed manifest, and
`make service-row REL=<folder of its files>` prints it again; the test
`TestServiceRowsCurrent` fails while the newest release tag has no row,
and checks every row's form, and that its key is an unrevoked root of
`deploy/release.pub` (the key the line names, even for a release a rotated
key signed). Once a root is revoked, the rows it signed fail the test:
remove them, as the owner page no longer offers those releases.

v0.7.0's service installers are placeholders that install nothing; the
owner page offers no line for it.

### The install scripts' checksums

What the install commands, and the owner page's invites, are checked
against. Like the other tables, once published beside the releases it
can't protect against someone who can write to the releases repo. For each
release, the sha256 of its `install.sh` and `install.ps1`,
as its signed manifest makes them. **Publishing a release adds its
row to its table** on the [checksums page](checksums.md#the-install-scripts-checksums), as for the service installers: `make github-promote` prints it,
`make install-row REL=<folder of its files>` prints it again, and the test
`TestInstallRowsCurrent` fails while the newest release tag has no row.

### gc-admin's checksums

What a stranger checks a first download of gc-admin against, before
anything on the machine can check a signature. Once published
(`make github-docs`) it sits beside the releases, under the same account,
so it catches a corrupted download or an asset swapped without the docs
being edited, not an attacker who controls that account. For each release, the sha256 of its
`gc-admin-linux-amd64` and `gc-admin-darwin-arm64`, as its signed manifest
lists them. **Publishing a release adds its row to its table** on the
[checksums page](checksums.md#gc-admins-checksums), as for the other two: `make github-promote` prints it, `make admin-row REL=<folder of its
files>` prints it again, and the test `TestAdminRowsCurrent` fails while the
newest release tag has no row. A gc-admin checked this way checks every
later download itself (`gc-admin upgrade` verifies the signed manifest).
