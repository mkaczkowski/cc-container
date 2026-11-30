# Changelog

## Unreleased

- **`attach` starts in the repo you are in, in every mounted directory.** A
  session whose profile mounts several repos (`CC_EXTRA_VOLUME_ARGS`, as the
  train profile does) always opened in the directory `cc-up` ran in, because
  only that one counted as "the mount". `cc-attach`, `codex-attach`,
  `cc-attach-shell` and `cc-exec` now start in `$PWD` when it is inside any
  writable host-path mount of the container (read-only extras do not count),
  and still fall back to the `cc-up` directory otherwise. No rebuild or
  recreate is needed: the mounts are read from the running container.

- **The host proxy outlives whatever started it.** `cc-proxy-up` ran tinyproxy
  as a child of its caller, so when that caller went away the proxy died while
  the guests kept running. A launchd job that ran `cc-up` (a dock) took the
  proxy with it on restart. Every guest then lost its internet with no sign on
  the host. The proxy is now the launchd agent `com.cc-container.proxy`, which
  launchd restarts if it crashes. `cc-up` installs it (stopping a proxy an
  older release left running) and the last `cc-down` removes it. `cc-status`
  and `cc-doctor` now say when the proxy is required but down.

- **Codex CLI in the image.** `@openai/codex` is installed beside Claude Code
  (`CODEX_VERSION` build argument). New commands: `codex-attach`/`cxx` (shared
  session), `codex-container`/`cxrun` (one-off), `codex-container-upgrade`, the
  `codex` verb of `cc-profile`, and `guest/codex-entry`. `cc-container-build`
  takes an optional second argument, the Codex version, recorded with the
  Claude Code one; `cc-doctor` reports it. Log in once with
  `cxrun login --device-auth` (the browser flow cannot reach the container).
  The wrapper passes `--dangerously-bypass-approvals-and-sandbox` for the TUI,
  `exec`, `resume` and `fork`, under `CC_SKIP_PERMISSIONS`. MCP sync and
  `CC_SUBSCRIPTION_ONLY` stay Claude Code only. Rebuild with
  `cc-container-build`, then `ccdown && ccup`.

- **Removed pi support.** The image no longer ships the pi coding agent, and
  these are gone: `pix`/`pi-attach`, `pirun`/`pi-container`,
  `pi-container-upgrade`, the `pi` verb of `cc-profile`, `CC_PI_SYNC`,
  `CC_PI_DIR`, `~/.config/cc-container/pi/`, `guest/pi-entry`,
  `guest/pi-config-sync` and the `PI_VERSION` build argument.
  `cc-container-build` no longer accepts pi's version as its second argument
  (that slot is now Codex's, below). `cc-mcp-sync` writes only `~/.claude.json`,
  `cc-subscription-guard` no longer inspects pi's `auth.json`, and `cc-doctor`
  no longer reports a pi version. `fd-find`, which was added for pi, is no
  longer in the image. Rebuild with `cc-container-build`, then `ccdown &&
  ccup`. The `cc-home` volume keeps its old pi state (`~/.pi`, which includes
  MCP keys in `~/.pi/agent/mcp.json`); remove it with
  `ccxs -c 'rm -rf ~/.pi ~/.cc-pi-managed.json ~/.cc-mcp-managed-pi.json'`. A
  profile that sets `CC_PI_SYNC=0` can drop the line; the setting is ignored.

- **Clicking a link in a container session opens it in the Mac's browser.**
  The guest has no browser, so a click ended in "Couldn't open your browser".
  `guest/xdg-open` now forwards the URL to `mac-sim browse`, and the wrapper
  sets `BROWSER` to it along with the other mac-sim bridge env. Only the https
  prefixes in `browse.allow` open (GitHub and Notion by default). Any other
  URL, and loopback URLs such as a login helper's `http://127.0.0.1:<port>`,
  still fail: Claude Code shows its usual message, so run
  `xdg-open <url>` in `ccxs` to see the reason. Needs mac-sim configured
  (`mac-sim.json`) and the session started inside a declared project root; a
  running shared session picks it up after `ccdown && ccup`.

- **Links are clickable in container sessions again.** Claude Code decides
  whether to emit clickable links from `TERM_PROGRAM` (Ghostty, iTerm2,
  WezTerm, VS Code, ...), `LC_TERMINAL` or a kitty `TERM`, and the wrapper
  forwarded only `TERM`, which says nothing for `xterm-ghostty`. `ccrun`,
  `ccx`, `ccxs` and `cc-exec` now also forward
  `TERM_PROGRAM`, `TERM_PROGRAM_VERSION`, `LC_TERMINAL` and
  `LC_TERMINAL_VERSION` when the Mac sets them.

- **Spinner output is no longer framed when `cat` is aliased.** With `cat`
  aliased to `bat`, the output of a command run under the spinner (the
  `ccdown` stop error, for one) came back inside `File: /tmp/cc-spin.*` frames
  and empty-file banners. The wrapper now calls `command cat`.
- **The train profile repairs a trainyard engine corrupted by an unclean
  stop.** After a Mac restart or a crash, a freshly fetched engine in the home
  volume could be left with empty files, and `attach` then did nothing without
  an error (`trainyard` exited 0 silently). A new `CC_STARTUP_COMMAND` setting
  runs a repair inside the session at every `cc-up`; the train profile uses it
  to remove such an engine (it is fetched again on first use). A failing
  command fails `cc-up`.
- **The train container runs pinned engine releases again.** The machine.json
  the train profile writes for a new home volume no longer sets
  `engine.follow`, so each train runs the trainyard release its repo pins
  (`pnpm release` in trainyard moves the pins). An existing container keeps
  its file: remove the key from `/root/.config/trainyard/machine.json`.
- **A closed terminal no longer leaves its session running in the shared
  container.** Closing the Mac side of `container exec -it` does not hang up
  the guest, so every `ccx` whose terminal was closed kept running until
  `ccdown` (one train container held 23 of them, about 6.5 GB). `ccx` now
  tags its session with `CC_ATTACH_ID`, and `ccx` and `ccup`
  first end every tagged session whose `container exec` client is gone
  (`cc-reap` runs it on demand, `guest/cc-reap` does the work). Untagged
  processes, such as a train's console and sessions, are never touched.
- **The session boots with a larger kernel memory reserve.**
  `CC_SESSION_SYSCTLS` (default `vm.min_free_kbytes=262144
  vm.watermark_scale_factor=200`) is passed as `--kernel-arg sysctl.*`. With
  the kernel's 14 MB default, virtiofs reads of the project failed with
  `ENOMEM` under memory pressure, which stopped trainyard's driver. An
  existing session reports the difference; `ccdown && ccup` applies it.
- **Removed herdr support.** `cc-worktree`/`ccwt`, `pi-worktree`/`piwt` and
  the `HERDR_AGENT` variable set on session launchers are gone.

- **`ccdown` no longer hangs forever on a wedged session VM.** `container
  stop`/`container exec`/`container logs` can all block indefinitely against a
  VM that is wedged at the host level, not just slow to shut down.
  `_cc_session_remove` now bounds `stop` and a `kill` fallback to
  `CC_SESSION_STOP_TIMEOUT` seconds (30 by default) and fails with an
  actionable message (find and kill the VM's host process, then restart the
  runtime) instead of hanging; `ccdown` reports the failure instead of always
  claiming the session was removed.
- **The train profile does not mount a repo whose train stays off the
  container.** A repo in trainyard's `machine.json` whose
  `.train/project.json` `hosts.allowed` leaves out `container` (one that must
  bill AWS Bedrock on the Mac) is skipped, with a line saying so, and left out
  of the container's `machine.json`: its run directories and diffs never
  reach a subscription session. An unreadable `project.json` stops `up`.
- **The train profile's container follows trainyard's main.** The
  `machine.json` that `profile.train.example.sh` writes into a new home volume
  now sets `engine.follow` to the mounted trainyard checkout, as the Mac's
  does, so a merged engine change reaches the container's trains without a
  release (before, the container ran the repos' pinned engine and refused
  params that main already had).
- **`ccdown` gives the home volume's freed space back to the Mac.** A volume
  is a sparse ext4 image that deleting files inside never shrinks (a train's
  home held 28 GB on the Mac for 16 GB in use). `cc-down` now runs `fstrim` on
  it from a throwaway container with no network and only the volume mounted,
  so `CAP_SYS_ADMIN` never reaches an agent container; it skips the trim while
  a one-off `ccrun` still holds the volume. A failed trim is a warning, not a
  failed `cc-down`, and a start right after `cc-down` waits for the helper to
  release the volume. `cc-trim [volume]` (or `cc-profile <name> trim`) does it
  by hand.
- **Builds no longer leave old images and a growing build cache behind.**
  Once no container exists (after `cc-container-build`, or at `cc-down`),
  dangling images (those a rebuild untagged, and any other untagged image on
  the Mac) are pruned and, with the new default
  `CC_BUILD_CACHE=drop`, the buildkit builder is deleted with its layer cache
  (9 GB was seen), so the next build starts cold. `CC_BUILD_CACHE=keep` keeps
  it. Nothing is pruned while any container exists, running or stopped: the
  runtime deletes an image even while a container still uses it.
- **`CC_REQUIRED_COMMANDS` and `CC_SETUP_COMMAND`: tools kept in the home
  volume.** A tool installed into the home volume is gone when the volume is
  recreated, and the failure came much later (`failed to find target executable
  trainyard`). `cc-up` now checks that each required command is on the
  session's `PATH` and either runs `CC_SETUP_COMMAND` to install it again or
  fails naming what is missing. `config/profile.train.example.sh` uses it to
  reinstall the trainyard launcher and rewrite the container's `machine.json`.
  `cc-doctor` reports them too.
- **A missing image now says so.** After `container image prune -a` removed
  the agent image, `cc-up`, `cc-container`, `cc-sim-up` and the upgrade
  commands failed with a Docker Hub `401 Unauthorized` while trying to pull it.
  They now check the local image first and name the build command to run
  (`cc-profile <name> build` for a profile). `cc-doctor` checks the exact image
  instead of any image sharing its name prefix, and the prune hints no longer
  claim the image comes back by itself.
- `config/profile.train.example.sh`: a profile for a trainyard train. It
  mounts every repo in trainyard's `machine.json` and attaches through
  `trainyard claude`.
- **`CC_ATTACH_COMMAND`: the command `cc-attach` runs.** It defaults to
  `(claude)`; a profile can set a wrapper that passes claude's arguments on,
  e.g. `CC_ATTACH_COMMAND=(trainyard claude)`, and `cc-profile <name> attach`
  runs that instead.
- **`mac-sim memory`: the Mac's memory from the container.** It prints how much
  memory the Mac has and how much a new process could get (`--json` gives
  `{"total", "available"}` in bytes), so a dashboard running in the container
  can show the Mac's memory beside its own. Needs a shim restart
  (`cc-sim-down && cc-sim-up`); an older shim is refused with that hint.
- **The BuildKit builder no longer lingers after a build.** `container build`
  starts Apple container's `buildkit` builder and leaves it holding 2 GB until
  someone stops it. `cc-container-build` now stops it when the build ends
  (unless it was already up, so another build keeps it), and `cc-down` stops a
  leftover one along with the host helpers. Stopping keeps the build cache.
- **The shim refuses an unknown key in an `android` block.** A device entry
  with `serial` instead of `console_port` used to be ignored and landed the
  emulator on 5554; it now fails at startup naming the key and the allowed
  ones. Needs a shim restart (`cc-sim-down && cc-sim-up`).
- **The shim recreates a missing shared simulator.** A request for the
  project's `defaults.device` that finds no simulator of that name (a wiped
  device set) creates it from the device type of the same name on the newest
  iOS runtime that runs it, instead of refusing every build with "no available
  simulator named ...". Needs a shim restart (`cc-sim-down && cc-sim-up`).
- **`mac-sim device`: one physical iPhone.** A project that declares a `device`
  block gets `mac-sim device list | install | launch [-- args] | terminate |
  pull | lock | release | reset`, and `device run` for a declared `device-run`
  command (`"platform": "device"`, with `{device_id}`; it takes `--watch`). The
  verbs wrap `xcrun devicectl` for the one device the host config names, take no
  device argument, hold a claim of their own, and `pull` is limited to
  `Library/Diagnostics/` of the app's data container (configurable). See
  `docs/MAC-SIM.md`, "A physical iPhone". Needs a shim restart
  (`cc-sim-down && cc-sim-up`); an older shim is refused with that hint.
- **`mac-sim` builds and drives an Apple Watch app.** A project that declares a
  `watch` block gets `mac-sim watch build | boot | install | launch [-- args] |
  terminate | screenshot | logs` (an `xcodebuild` by target for the watch
  simulator, then the watch paired with the iPhone simulator, under its claim)
  and `mac-sim sim create <name> --with-watch`, which creates, pairs and boots a
  watch beside the private simulator (`sim delete` removes both). A command with
  a `watch` block takes `--watch`, and a `watch_stamp` records how the native
  project was generated so `run` regenerates it when the flag changes. See
  `docs/MAC-SIM.md`, "The Apple Watch app". Needs a shim restart
  (`cc-sim-down && cc-sim-up`); an older shim is refused with that hint.
- **`mac-sim` on the Mac.** Sourcing `bin/cc-container.sh` appends `host/bin`
  to `PATH`, and `host/bin/mac-sim` runs the guest CLI against the shim with
  the containers' token. A tool on the Mac (a task runner, a local agent
  session) then drives the simulators under the same claims as the sessions in
  containers. Needs a running shim (`cc-sim-up`), which now also listens on
  `127.0.0.1` so the Mac-side CLI still connects when a VPN routes the bridge
  subnet into its tunnel. See `docs/MAC-SIM.md`, "Running mac-sim on the Mac".
- `config/profile.runner.example.sh`: a profile for an agent runner,
  subscription-only, with the mac-sim bridge and nothing else of yours
  mounted, sized for about four sessions. README "Profiles" covers its own
  login on its own home volume.
- **`--json` for the mac-sim verbs scripts read.** `status`, `lock`
  (`release`, `reset`), `sim list`, `commands` and the new alias `projects`, and
  `android status|list|lock` print one JSON object with a `schemaVersion` (1)
  instead of text, so a tool such as a task runner reads a versioned contract
  rather than scraping lines. Exit codes are unchanged. The fields are in
  `docs/MAC-SIM.md` ("JSON output for scripts"). Needs a shim restart
  (`cc-sim-down && cc-sim-up`); an older shim is refused with that hint.
- **Free-disk guard.** `ccup`, `ccrun`, `pirun`, `ccsh`, a profile's `up` and
  `run`, and `cc-container-build` refuse to start with less than
  `CC_DISK_MIN_GB` (default 10) free on the Mac, naming `container system df`
  and `container image prune -a`. Attaching (`ccx`, `pix`, `ccxs`, `cc-exec`)
  and every guarded command warn below `CC_DISK_WARN_GB` (default 25).
  `cc-doctor` uses the same thresholds. A full Mac disk had remounted a running
  session's root file system read-only (journal I/O errors), which only
  `ccdown && ccup` repairs. `CC_DISK_MIN_GB=0` turns the refusal off.
- **Profiles**: `cc-profile <name> <verb>` runs a second container beside the
  shared session, configured by `~/.config/cc-container/profiles/<name>.sh`
  (sourced after `config.sh`; start from `config/profile.example.sh`). Verbs:
  `up`, `down`, `status`, `attach`, `pi`, `shell`, `exec`, `run`, `build`,
  `upgrade`, `doctor`. New settings for it, usable in `config.sh` too:
  `CC_HOME_VOLUME` (default `cc-home`), `CC_MCP` and `CC_PI_SYNC` (1; 0 keeps
  the MCP servers with their `mcp.env` secrets, or the pi config, out of the
  container), and `CC_IMAGE_OVERLAY` (default `Dockerfile.local` in the config
  directory; the build context is now that file's directory). Image versions
  are recorded per profile (`image-versions.<name>`). Hints name the profile's
  commands. Shell library only, no rebuild.
- `cc-exec <command> [args...]` runs one command in the shared session as argv,
  with a TTY only when there is one, and returns its exit code.
- Fix: `ccdown` stopped the host proxy and the mac-sim shim while other
  containers were still running. container 1.x reports `.status.state` where
  older releases had a plain `.status`, so the running-container count was
  always 0. It now reads both, and when it cannot count it leaves the helpers
  up and says so.
- The image installs the system libraries and fonts Playwright's Chromium needs
  (`playwright install-deps chromium`), so `npx playwright install chromium`
  followed by headless tests works in a session. The browser download stays per
  project and lands in the `cc-home` volume. Needs `cc-container-build`.
- A project command (`run`, `maestro`, `android build`, ...) now ends with one
  fixed stdout line, `mac-sim <command>: exit=<code>`, on success and failure.
  An agent waiting on a backgrounded build matches it; the followed log could
  miss the tool's own closing lines (Gradle's `BUILD SUCCESSFUL`), and waits on
  those ran to their 10-minute timeout. Guest-side only, no shim restart.
- `mac-sim browse <url>` opens an http(s) page in the Mac's default browser, so
  a tool in the container (e.g. a TUI that opens a PR on click) can show a link
  without `open` or `xdg-open`. It opens only https URLs under the prefixes in the
  host config's `browse.allow` (default GitHub and Notion), since that browser is
  outside the container's network policy. Needs a restarted shim.
- A project command may declare `settle`: once its log shows a final summary
  and stops growing for `after` seconds while the process stays alive, the shim stops it and
  answers from the summary (Maestro hung after its summary twice on a log-store
  exception, about 25 minutes). A settling command is also stopped when the
  guest disconnects.
- Each project command's finished log is kept as a numbered copy beside it
  (`<command>@<target>-<UTC time>.log`, the last 20), so evidence of earlier runs
  survives the next run.
- `MAC_SIM_SIM` no longer reaches Android commands (it names a private iOS
  simulator, and the shim refused them); an explicit `--sim` is still sent.
- `ccup` recreates a stopped session whose CPUs or memory differ from the
  config (a restart kept the old size), notes the difference for a running one,
  and refuses to run in a shell that loaded `config.sh` before it was edited
  (that shell would create the session from the old values).
- The default session memory is half the Mac's RAM capped at 8 GB (it was half
  with no cap: 18 GB on a 36 GB Mac). The VM does not give memory back to
  macOS while it runs, so after a long session the Mac pays the full limit,
  even when `free` in the guest shows most of it free. An explicit
  `CC_SESSION_MEMORY` is unchanged. Recreate the session (`ccdown`, then
  `ccup`) to apply.
- `cc-doctor` shows the Mac's free disk (LOW under 20 GB) and the image space
  `container image prune -a` would reclaim. A full Mac disk turns the session's root
  file system read-only; see Troubleshooting in the README.
- `examples/expo-monorepo.mac-sim.json` declares a `pods` command (`pod install`),
  for after a `pnpm install` deletes files `pod install` generated into
  `node_modules`.
- `simulators.info_plist`: keys set in a private simulator's copy of the app
  (re-signed ad hoc), such as `"RCTMetroPort": "{port}"`. Expo SDK 57's debug
  app rewrites its bundler address from `RCTMetroPort` at every start, so with
  `global_defaults` alone a private copy loaded from 8081 and showed "No script
  URL". Add the line from `examples/expo-monorepo.mac-sim.json` to
  `mac-sim.json`, then restart the shim (`cc-sim-down && cc-sim-up`).
- `mac-sim sim create` retries the app install while a freshly booted iOS 26
  simulator still refuses it (`IXErrorDomain` "Failed to create promise"),
  which failed most private simulators. Restart the shim (`cc-sim-down &&
  cc-sim-up`) to pick it up.
- Progress while waiting: on a terminal, `mac-sim` shows a status line with
  the elapsed time once a request has gone three seconds without output
  (`-q` included), and `ccup`/`ccdown` show a spinner while the runtime, the
  container start or the stop runs. Captured output is unchanged.
- `tmux` is in the image, so you can run it from `ccxs`.
  Rebuild the image (`cc-container-build`) and recreate the session
  (`ccdown && ccup`) to get it.
- `ccxs` and `ccsh` install the Mac terminal's terminfo entry in the guest when
  it lacks one, so tmux and less run under a `TERM` Debian does not know, such
  as Ghostty's `xterm-ghostty`.
- **The project now mounts at its host path, not `/workspace`** (which remains
  as a symlink to it). git writes resolved absolute paths into worktree links,
  so under `/workspace` a guest-made worktree was `prunable` on the Mac and a
  host-made one unusable in the guest; with one path both sides agree. Attach
  commands start in your cwd when it is inside the mount. Breaking: recreate a
  running session (`ccdown && ccup`); Claude Code and pi ask for trust once per
  project, and conversations stored under the old `/workspace` project do not
  show in `ccx -c` from the new path. `mac-sim`'s `guest_mount` now defaults to
  the project root: delete a `"guest_mount": "/workspace"` line from
  `mac-sim.json` and restart the shim (`cc-sim-down && cc-sim-up`).
- herdr support: `ccx`, `ccrun`, `pix` and `pirun` set `HERDR_AGENT` so herdr
  detects the agent behind `container exec`, and `cc-worktree` (`ccwt`) creates
  a worktree as a herdr-grouped workspace and starts `ccx` in it
  (`pi-worktree`, `piwt`, starts `pix`).
- `mac-sim android ...` drives Android emulators on the Mac, for a project
  that declares an `android` block in `mac-sim.json` (one emulator, or several
  in `devices`, picked with `-d`): boot, install, launch
  (`--locale`), screenshot, openurl, appearance, logs, status, shutdown, under
  a claim of its own (`<project>@android`) so it never contends with the iOS
  simulator. A project command declared with `"platform": "android"` runs
  there too, with `{serial}`, `{avd}`, `{package}` and the Android `{port}`,
  and `mac-sim android <word>` resolves to the command `android-<word>`.
  New `"private_tmp": true` gives a command its own TMPDIR per variant.
  Restart the shim (`cc-sim-up`) to pick it up.
- Session commands (`ccx`, `pix`, `ccxs`, `ccrun`, `pirun`, `ccsh`) run under
  `caffeinate -i`: idle sleep no longer suspends the VM during an unattended
  agent run.
- Behind the proxy, Node's built-in `fetch`/`http`/`https` now reach the
  network: the container sets `NODE_USE_ENV_PROXY=1` (warning silenced), and
  `tinyproxy.conf` allows `CONNECT` to port 80, which Node uses for plain HTTP.
  Add `ConnectPort 80` to an existing `~/.config/cc-container/tinyproxy.conf`.
  `no_proxy`/`NO_PROXY` now also exempt the host bridge address.
- Declarative global pi config: `~/.config/cc-container/pi/` (`settings.json`,
  `keybindings.json`, `extensions/`, `prompts/`, `skills/`) is mounted at
  `/opt/cc-pi` and merged into the guest's `~/.pi/agent` by
  `guest/pi-config-sync` at every pi start. `pix -C <dir>` starts pi in a
  subdirectory of the project.
- The image ships the pi coding agent (`@earendil-works/pi-coding-agent`)
  beside Claude Code: `pix` attaches it to the shared session, `pirun` runs it
  one-off, `pi-container-upgrade` upgrades it. Its state lives in the same
  `cc-home` volume, and `mcp-servers.json` is synced into its `mcp.json` too.
  Rebuild the image (`cc-container-build`) to get it.
- `fd` (Debian's `fd-find`) is in the image.
- `CC_SUBSCRIPTION_ONLY=1`: only a Claude.ai subscription login is accepted.
  Claude Code enforces it from a read-only managed policy
  (`forceLoginMethod`, `allowedProviders`), which also covers
  pi-claude-bridge; `guest/cc-subscription-guard` refuses to start pi while it
  sees API keys, AWS credentials or a non-OAuth pi login.
- `cc-container-build` remembers the Claude Code and pi versions of the last
  build and reuses them for any it is not given, so upgrading one agent no
  longer drops the other's pin. `cc-doctor` reports both versions.
- A project command's output is written to `.mac-sim/logs/<command>.log` in the
  calling checkout while it runs, and the CLI prints it live (`-q` for the end
  only). Before, a long build was one silent request until the host finished.
- `ready_app`: a detached command is ready once the app has a live process on
  the device. Declare a build that then serves the bundle (`expo run:ios`) as
  `detach` + `ready_url` + `ready_app`: as a plain command it never exited, so
  it held the request and the claim (refusing `launch`, `openurl`, ...) until
  its 40 minute timeout. **Update your host config**; see
  `examples/expo-monorepo.mac-sim.json`.
- A detached command that exits before it is ready now fails at once with its
  output, and one that is not ready in time is stopped instead of left running.
- `mac-sim status`: device, claim, what is executing, the bundler and the build
  profile it was started with, and whether the app is running; exits 0 only
  when the app is ready to drive.
- `mac-sim logs` shows the app's own process by default; `--all` for the whole
  simulator log.
- `log` now defaults to the checkout rather than `/tmp` on the host.
- `mac-sim sim create|list|delete`: private simulators, so two checkouts verify
  at the same time. Each gets a copy of the app installed on the shared device,
  its own bundler port (`{port}`) and its own claim; `--sim <name>` targets one
  on any command. Opt-in per project through a `simulators` block.
- `mac-sim appearance [light|dark]`, `mac-sim launch --locale <lang>`, and
  `mac-sim pull <alias|path> [out]` (a file from the app's data container; a
  SQLite database arrives as one consistent snapshot).
- `kill_port`, `ready_url` and `log` are rendered like `argv`, and `kill_port`
  now kills the port's listener only, not its clients.
- Fixed: an option written before a built-in subcommand (`mac-sim -d "iPhone 16"
  boot`) was dropped, so the command ran against the default device.
- The CLI now says so when the running shim predates a verb or option, instead
  of the shim silently ignoring the field.

First public release.

- Claude Code in an `apple/container` VM: one-off (`ccrun`) and shared
  multi-session (`ccup` / `ccx`) modes, persistent `cc-home` volume,
  `--dangerously-skip-permissions` by default.
- All user-specific settings moved to `~/.config/cc-container/`; the repo ships
  only examples.
- Resource defaults derived from the host (half its cores and RAM) instead of
  being hardcoded.
- Host proxy is now conditional: `CC_PROXY=auto|on|off`, with `cc-doctor`
  running the egress probe once and recording the verdict, rather than starting
  a proxy on every invocation.
- `cc-doctor`: prerequisite and egress diagnostics.
- `mac-sim`: an opt-in bridge that lets the guest drive the Mac's Xcode and
  simctl toolchain, which cannot exist in a Linux VM. A host listener
  (`host/mac-sim-shim.py`) exposes a fixed allowlist of verbs on the bridge
  address; `guest/mac-sim` forwards to it. Projects and their commands are argv
  templates declared in `~/.config/cc-container/mac-sim.json`: no shell string,
  no free-form argument, every path resolved inside a declared root. Inert until
  that file exists, so an install that does not want it gets no listener and no
  container env. `cc-sim-up` / `cc-sim-down` / `cc-sim-log`, auto-started by
  `ccup` and stopped by `ccdown`, and reported by `ccst`. See `docs/MAC-SIM.md`.
- Commands run in the checkout the guest calls from, so a `ccx --worktree`
  session builds and verifies its own branch instead of the main checkout. A
  checkout also claims the simulator while it uses it (one device, one bundle
  id, one bundler port are shared), and a command from another checkout is
  refused naming the holder rather than replacing its build.
- Other host-side tooling is still not bundled. `CC_EXTRA_RUN_ARGS`,
  `CC_PRE_RUN_HOOK` and `CC_POST_DOWN_HOOK`, plus a `/opt/cc-local` directory on
  the guest `PATH`, are the seams for wiring up your own; `SECURITY.md` covers
  how to do it safely.
- `cc-proxy-down` kills only the tinyproxy this tool started; logs and state
  moved out of `/tmp` into `~/.local/state/cc-container/`.
- Container lookups parse JSON instead of prefix-matching `container list`.
- `install.sh` / `install.sh --uninstall`.
- Optional `guest/statusline.sh`: a container-aware Claude Code statusline, off
  until you point Claude Code at it.
- Corrected several claims that turned out to be wrong when checked against a
  real setup: the install command (`brew install container`, a formula not a
  cask), the disk a long-lived session occupies, the cold-start figure, and the
  fact that `ccrun`/`ccsh` cannot run while a shared session holds the volume.
- Troubleshooting for the two failure modes a full disk actually produces: the
  build erroring on space, and buildkit wedging read-only afterwards.
- `cc-update`: pull the repo, then do the parts a pull cannot -- rebuild when
  image inputs changed, report new config settings, and say when a running
  session needs recycling.
- Optional `~/.config/cc-container/Dockerfile.local`, built on top of the repo
  image, so adding tools never means forking the Dockerfile.
- Documented `ccx --worktree` for isolating parallel sessions. It needs no
  configuration, because Claude Code places worktrees under the repo root, which
  is already the mount. The caveat is that worktrees record absolute paths, so
  one created in the guest reads as `prunable` on the host and one created on the
  host is refused in the guest; `git worktree lock` is the fix for the first.
- Documented `worktree.sparsePaths` for large repos, where a worktree's full
  checkout is written through the bind mount onto host disk. Includes how it
  composes with `.worktreeinclude`, which copies gitignored files in regardless
  of the sparse set.
  Warns that a directory only the package manager reads (pnpm `patches/`) must
  be in the sparse set too, or install fails with ENOENT on a tracked file.
- Measured where worktree bootstrap time goes: writing a dependency tree through
  the bind mount is metadata-bound, 94x slower than the container filesystem for
  the same 3,000 files, and hardlinking saves disk rather than time. Documented
  the store placement and the bootstrap hook that follow from it.
- Corrected that bootstrap hook to run asynchronously. A `SessionStart` hook blocks
  session initialisation, so installing from one directly presents as a hung
  session. The pattern is now `async` + `asyncRewake` for the worker, a
  millisecond-cheap synchronous hook emitting `additionalContext` so Claude does
  not build against an empty tree, and a marker file the statusline renders so the
  wait is visible to the user.
- Statusline: show the mounted project, and a `deps installing...` indicator while a
  bootstrap marker exists. Every project is `/workspace` in the guest and a worktree
  shows its own name, so nothing on screen distinguished one repo from another after
  recycling the session elsewhere. The project name comes from the git remote and is
  shown only when it differs from the directory, so it stays quiet on the host.
- Documented that Node 22's native recursive `fs.cpSync`/`fs.rmSync` fail on the
  virtiofs bind mount (`EACCES`, then `ENOTEMPTY` over the debris they leave), which
  breaks any postinstall that rebuilds a directory and leaves it unable to repair
  itself. Covers the coreutils fallback preloaded via `NODE_OPTIONS`, why a green
  `pnpm install` is not evidence the tree is intact, and the side-effects cache that
  makes a "fresh worktree" test pass having run zero postinstalls.
- Statusline also reports `deps FAILED`, since a tree that is present but incomplete
  otherwise reads as healthy.
- Removed a duplicated copy of the worktree section that had drifted out of sync: it
  still carried the superseded advice to install synchronously from `SessionStart`.
