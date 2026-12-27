# Calcite - AMP Generic Module Template

A deployment template that lets [CubeCoders AMP](https://cubecoders.com/AMP)
host **[Calcite](https://calcitemc.com)** - a Minecraft: Java Edition server
written from scratch in [Calx](https://calxlang.com). Calcite is a single
native binary (no Java, no JVM), runs vanilla-compatible worlds, players and
commands, is multithreaded, and has a plugin system. Not an official Minecraft
product.

The template targets AMP's **Generic Module** (the module for applications
without a dedicated AMP module) and follows the conventions of the official
[AMPTemplates](https://github.com/CubeCoders/AMPTemplates) repository. It
requires AMP **2.8.0.8** or newer (`Meta.MinAMPVersion` - the floor of the
official Bedrock template, the earliest one confirmed to use the
`PreStartStages`/`CreateFile` stages this template relies on).

## What's in this folder

| File | Role |
| --- | --- |
| `calcite.kvp` | The template itself: Meta (identity, image, version floor), App (paths, executable, console, exit, ports, update sources, pre-start stages), Console and Limits sections. |
| `calciteconfig.json` | Settings UI manifest (19 settings): EULA gate, MOTD, player limit, game mode, difficulty, world settings, Calcite engine settings, update channel. |
| `calcitemetaconfig.json` | Maps settings to the server's config files: `server.properties` (vanilla keys) and `calcite.properties` (Calcite keys), kvp format. |
| `calciteports.json` | One TCP port, default 25565, ref `ApplicationPort1`. |
| `calciteupdates.json` | Update stages: per-platform, per-channel download of the Calcite archive (GitHub Releases for stable, calcitemc.com archive URLs for nightlies), unzip, and `chmod +x` on Linux. |
| `calcitestart.json` | Pre-start stages: writes `eula.txt` (`eula=true`) before each start when the "Accept EULA" setting is checked, and seeds `calcite.properties` with `console-style=vanilla` (only when that file does not exist yet - see "Console" below). |
| `manifest.json` | Repository manifest (id/origin/url/prefix). If you fork or re-host this template, update `origin`/`url`/`authors` to match your repository; keep the random GUID `id` unique per repository. |
| `README.md` | This file. |

AMP links the JSON files to the template by name (`Meta.ConfigManifest`,
`Meta.MetaConfigManifest`, `App.Ports`, `App.UpdateSources`,
`App.PreStartStages` via `@IncludeJson[...]`), so keep the `calcite*` names
exactly as they are.

## How it works

- **Download/Update**: update stages download the Calcite archive for the host
  OS and the selected *Update Channel*, extract it into the instance's `Calcite`
  folder (the archive unpacks to a `calcite` folder), and on Linux mark the
  binary executable. Stable channels use GitHub Releases (`ellipog/calcite`,
  latest release); nightly channels use the always-fresh
  `https://calcitemc.com/download/archive/...` URLs.
- **Start**: AMP runs `calcite/calcite.exe` (Windows) or `calcite/calcite`
  (Linux) from the `Calcite/calcite` working directory with no command-line
  arguments - Calcite configures itself from `server.properties` and
  `calcite.properties`, which AMP's metaconfig keeps in sync with the settings
  UI.
- **Console**: a pre-start stage seeds `calcite.properties` with
  `console-style=vanilla` (only if the file is missing), because Calcite
  1.0.0's `auto` mode floods a redirected stdout with ~1,000 lines/second of
  `Anti-xray: off` spam and buries the `Done` line AMP waits for - verified
  by running the real server. With `vanilla`, stdout carries clean
  vanilla-style lines: ready detection matches `Done (...)! For help`
  (verified against live output), and the join/leave patterns parse player
  events. `logs/latest.log` is always vanilla-style.
- **Stop**: AMP's Stop button sends the vanilla `stop` command on stdin and
  waits up to 60 s for the world to save, then kills the process if needed.
  A graceful `stop` was verified end-to-end (`Stopping server` -> `Saving
  players` -> `Saving worlds` -> exit code 0). One quirk of Calcite 1.0.0:
  it re-launches the server as a child process (`-Dcalcite.heldBy`) whose
  holder BOM-prefixes the *first* stdin write after start, so a `stop` sent
  as the very first console command can be rejected (`Unknown or incomplete
  command`). Send any command first (e.g. `list`), or let AMP time out and
  kill - the rescue journal recovers the world at the next start (verified).
- **EULA**: on first start Calcite writes `eula.txt` with `eula=false` and
  stops, as vanilla does. Check **Accept EULA** in the instance's Configuration
  tab and AMP writes `eula=true` before every start.
- **Port**: AMP allocates TCP port 25565 (`ApplicationPort1`) and the
  metaconfig writes it to `server-port` in `server.properties`, so the
  firewall allocation and the server always agree.
- **First start** also downloads ~6 MB of vanilla data from Mojang (5.7 MB
  measured for MC 26.4.1, cached in `cache/`), writes `server.properties`
  and generates the world. An existing `calcite.properties` is never
  overwritten (verified) - the seeded `console-style=vanilla` survives every
  start, and AMP's settings mappings manage the rest.

## Ubuntu host prerequisites

If your AMP runs on Ubuntu (or Debian), check these once on the host (all
read-only checks):

- **Ubuntu version / glibc**: Calcite needs glibc 2.34 or newer. Ubuntu
  22.04 (glibc 2.35) and 24.04/26.04 (2.39+) are fine; 20.04 (2.31) is not
  and the binary will not run. `lsb_release -rs` shows the version,
  `ldd --version` shows glibc.
- **libcurl + CA certificates** (Calcite downloads vanilla data from Mojang
  over HTTPS): `ldconfig -p | grep libcurl` - if missing:
  `sudo apt install libcurl4t64 ca-certificates` (Ubuntu 24.04+/Debian 13)
  or `sudo apt install libcurl4 ca-certificates` (Ubuntu 22.04/Debian 12).
  Most Ubuntu installs already have both.
- **AVX2** (decides the update channel): `grep -c avx2 /proc/cpuinfo` -
  `0` means the CPU lacks AVX2; pick a *Legacy* channel in the instance
  settings (standard builds stop at once on such CPUs).

## Deploy it to your AMP server

### Method A - GitHub repository (recommended)

1. In AMP: **Configuration -> Instance Deployment -> Add -> Configuration
   Repository**, paste `oelow/calcite-amp:main`, click **Fetch**, then refresh
   the browser.
2. To host your own copy (fork): create a public repository, upload **all 8
   files** from this folder to its root (default branch `main`), and edit
   `manifest.json` - set `origin`/`url` to your repository and `authors` to
   your name (the `id` is already a random GUID). Leave `prefix` as `""` to
   show the template as plain "Calcite", or set e.g. `"calcite"` to group it
   under a namespace. Paste `youruser/repo:main` in AMP instead.

### Method B - LOCAL folder (no GitHub needed)

1. Find your ADS instance's deployment-templates folder. On Ubuntu the
   default data directory is `/home/amp/.ampdata/` and the instance folder
   may be named differently (`ADS01`, `ADS02`, ...) - check
   `/home/amp/.ampdata/instances/`:
   `/home/amp/.ampdata/instances/ADS01/Plugins/ADSModule/DeploymentTemplates/`

   Create the `DeploymentTemplates` folder if it is missing. (Windows AMP
   default, for reference:
   `C:\AMPDatastore\Instances\ADS01\Plugins\ADSModule\DeploymentTemplates\`.)
2. Copy **all 8 files** (including the edited `manifest.json`) to the
   server. From a Windows machine with OpenSSH, e.g.:
   `scp -r C:\path\to\calcite-amp\output amp@your-server:/tmp/calcite-template`
   or upload them with any file tool you prefer.
3. Create the template folder and move the files in (use `sudo` if needed):
   `sudo mkdir -p /home/amp/.ampdata/instances/ADS01/Plugins/ADSModule/DeploymentTemplates/LOCAL-calcite-main`
   `sudo mv /tmp/calcite-template/* /home/amp/.ampdata/instances/ADS01/Plugins/ADSModule/DeploymentTemplates/LOCAL-calcite-main/`
4. If you copied files as root, hand them to the AMP user:
   `sudo chown -R amp:amp /home/amp/.ampdata/instances/ADS01/Plugins/ADSModule/DeploymentTemplates/LOCAL-calcite-main`
5. In AMP: **Configuration -> Instance Deployment -> Add -> Configuration
   Repository**, paste `LOCAL/calcite:main`, click **Fetch**, then refresh the
   browser.

### Create the instance

1. **Add Instance** - the template shows up as **Calcite** (or under your
   manifest `prefix`).
2. Give it a name, then open its **Configuration** tab:
   - **Check "Accept EULA"** (or the server stops at the EULA prompt).
   - Set MOTD, player limit, game mode, difficulty, etc. as you like.
   - Pick the **Update Channel** (see "Updating" below - choose a *Legacy*
     channel only if your CPU lacks AVX2).
3. Click **Update** (downloads Calcite), then **Start**.
4. Watch the console: the first start generates the world and ends with
   `Done (...)! For help, type "help"`. Join from Minecraft: Multiplayer ->
   Add Server -> `<host>:<port>`.

## Settings reference

Everything in the Configuration tab maps to the server's own files:

- **Calcite / Server** (`server.properties`): Accept EULA (writes `eula.txt`,
  not a property), Message of the Day (`motd`), Player Limit (`max-players`),
  Game Mode (`gamemode`), Difficulty (`difficulty`), Hardcore, Online Mode
  (`online-mode`), Whitelist (`white-list` - Calcite defaults this **off**,
  unlike vanilla), Allow Flight, Spawn Protection, World Type (`level-type`),
  World Seed (`level-seed`), View Distance, Simulation Distance.
- **Calcite / Diagnostics + Miscellaneous** (`calcite.properties`): Usage
  Heartbeat (`heartbeat` - one anonymous random-ID POST to calcitemc.com, 3
  minutes after startup then hourly), Parallel Regions (`parallel-regions`:
  auto/true/false), Login Throttle (`login-throttle`, ms, 0 = off), Pending
  Connections per Address (`pending-connections-per-address`, 0 = off).
- **Updates**: Update Channel (`build_channel`) - only affects which archive
  AMP downloads; it does not rewrite `calcite.properties`.

Any other vanilla or Calcite setting can still be edited directly: stop the
instance, edit `server.properties` / `calcite.properties` via AMP's Files tab
(in `Calcite/calcite/`), and restart. Keys AMP doesn't manage are left alone;
settings that don't parse fall back to their defaults, as vanilla does.

## Ports and firewall

One TCP port (default **25565**; Java Edition is TCP-only, no UDP needed).
AMP opens it automatically when the instance starts. If you run your own
firewall or router NAT, forward TCP <port> to the machine running AMP.

## Updating

- Use the instance's **Update** button; the *Update Channel* setting decides
  which build is fetched. Stable releases come out on Saturdays; nightlies are
  built each night from `main` and kept 30 days. Stable resolves to the
  latest GitHub *release* (nightlies are pre-releases, so they never leak
  into the stable stages); the nightly archive URLs were verified live
  (HTTP 200, `application/gzip`).
- **Legacy CPU**: the standard builds need AVX2 (x86-64-v3: Intel Haswell
  2013+, AMD Excavator 2015+). On older CPUs they stop at once with an
  illegal instruction - pick a *Legacy* channel (x86-64-v2). On Linux,
  `grep -c avx2 /proc/cpuinfo` prints `0` without AVX2.
- Calcite also has an in-console `update` command (same-Minecraft-version
  updates with a hot restart), and its `auto-update` setting defaults to
  `check` (console notice only). Prefer AMP's Update button; if you update
  from the console, restart the instance in AMP afterwards.
- Moving to a newer **Minecraft version** (`upgrade` in the console, or a
  newer Calcite release) is a separate step - back up the world first.

## Console

Type vanilla commands directly, without a slash: `stop`, `say`, `whitelist add
<name>`, `op <name>`, `save-on`, ... Calcite adds its own: `tps`, `mspt`,
`health`, `restart`, `update`, `pregen`, ... (admin-level ones need the
console or permission level 4). `logs/latest.log` is always vanilla-style.

**Calcite 1.0.0 quirk**: the *first* command sent after a start can come back
as `Unknown or incomplete command` with a `ï»¿` prefix - Calcite's holder
process BOM-prefixes the first stdin write. Later commands work (verified:
`list` first, then `stop`, shuts the server down gracefully, exit code 0).
Prefer AMP's Stop/Start/Update buttons over the in-console `restart`/`update`
commands, which re-launch the server process themselves (Calcite's
hot-restart) rather than under AMP's control.

## Where the files live

Inside the instance folder, `Calcite/calcite/` holds the binary,
`server.properties`, `calcite.properties`, `eula.txt`, `world/`, `logs/`,
`whitelist.json`, `ops.json`, `plugins/`, ... That folder is the whole server -
back it up (AMP's backup or a copy) before big changes.

## Docker mode (optional)

The template marks the container policy as Supported with AMP's standard
Debian base image. Calcite needs `libcurl` and CA certificates inside the
container (minimal images lack them; on Debian 13 that's `libcurl4t64`, on
Debian 12 `libcurl4`). The native install needs nothing extra and is
recommended.

## ARM64 hosts

The template fetches x86-64 assets only (`Meta.Arch=x86_64`). Calcite also
ships ARM64 builds (`calcite-linux-arm64.tar.gz`, `calcite-windows-arm64.zip`);
to support them, change the archive names/URLs in `calciteupdates.json` and
`Meta.Arch`/`Meta.AarchSupport` in `calcite.kvp`.

## Troubleshooting

- **Template doesn't appear in Add Instance**: check the repository reference
  format (`user/repo:branch` or `LOCAL/folder:branch`), click Fetch, and
  hard-refresh the browser.
- **Stops at "You must agree to the EULA"**: check *Accept EULA* and restart,
  or edit `eula.txt` by hand.
- **Illegal instruction / crash at startup**: the CPU lacks AVX2 - switch to
  a Legacy update channel.
- **"There's no HTTP client on this system" (Linux)**: install libcurl and
  ca-certificates on the host (or in the container).
- **Port already in use**: change the instance's port allocation in AMP.
- **Not reachable from the internet**: forward TCP <port> on your router, or
  use a tunnel.
- **Console flooded with `Anti-xray: off` lines / instance stuck on
  "Starting"**: `calcite.properties` must contain `console-style=vanilla`
  (the seed stage writes it only when the file is missing). If the file
  already existed with `console-style=auto`, edit it by hand or delete it and
  restart - Calcite 1.0.0's auto mode spams redirected stdout and buries the
  `Done` line AMP waits for.
- **First console command rejected (`ï»¿...` / "Unknown or incomplete
  command")**: the holder BOM-prefixes the first stdin write - send any
  command first, or use AMP's Stop (it waits, then kills; the rescue journal
  recovers the world at the next start).
- **Port still busy after stopping**: check for a stray `calcite` process on
  the host (`ps aux | grep calcite`) - Calcite runs as a holder parent plus a
  child server; kill both if orphaned.

## Submitting upstream (optional)

The official AMPTemplates repo accepts hand-written templates (output of the
online generators is rejected). To propose this one: fork
`CubeCoders/AMPTemplates`, add the six template files (already lowercase, as
required), **exclude or revert `manifest.json`** (its id/origin/url/prefix
must stay unique to your setup), and open a pull request.

## What was verified (smoke tests, Calcite v1.0.0 / MC 26.4.1)

Run against the real v1.0.0 Windows archive on 2026-12-26:

- The archive unpacks to a `calcite/` folder (`calcite.exe`, `wasmtime.dll`,
  `start.cmd`, ...) - matches the template's `RootDir`/`BaseDirectory`/
  executable paths.
- First run without EULA: writes `server.properties` + `eula.txt`
  (`eula=false`) and stops, vanilla-style; with `eula=true` it boots,
  downloads the 5.7 MB vanilla data pack and generates the world.
- All 14 mapped `server.properties` keys are present in the generated file;
  all 4 mapped `calcite.properties` keys are the real key names.
- Seeded `console-style=vanilla` gives clean stdout; `auto` floods it
  (~1,000 lines/s) - hence the seed stage. The server never rewrites an
  existing `calcite.properties`.
- `AppReadyRegex` matches the live `Done (0.002s)! For help, type "help"`
  line; `stop` on stdin (as a later write) shuts the server down gracefully,
  exit code 0; holder + child both exit; hard kills are recovered by the
  rescue journal.
- Nightly archive URLs return HTTP 200 / `application/gzip`; GitHub's latest
  release is v1.0.0 (nightlies are pre-releases).

The Linux `tar.gz` layout (assumed to unpack to the same `calcite/` folder,
per Calcite's docs) and Linux holder/stdin behaviour were not tested here.
If your Linux instance misbehaves, compare its AMP console with
`Calcite/calcite/logs/latest.log` (always vanilla-style).

## Sources

- Calcite docs: https://calcitemc.com/docs (getting started, configuration,
  console, Docker)
- Calcite releases: https://github.com/ellipog/calcite/releases (latest:
  v1.0.0, "Calcite 1.0.0 for Minecraft 26.4.1")
- AMP Generic Module wiki and template patterns:
  https://github.com/CubeCoders/AMPTemplates