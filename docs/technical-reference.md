# Technical reference

This reference collects installation, configuration, security and development details. For a guide to all documentation, see the [documentation index](README.md).

## Supported Providers

Current code support:

- `openai`: iterative Responses API tool calling and hosted web search; optional single-pass compatibility mode

Planned provider support is tracked in [BACKLOG.md](../BACKLOG.md).

## Installation

### Recommended Path On A Klipper Host

Put the repository on the Linux host that already runs Moonraker. Mainsail is the currently supported frontend integration; KAI can also be opened directly in a browser. The installer detects standard Linux versus rooted Creality/KE hosts and installs missing application prerequisites automatically. Standard hosts use systemd 247+ with encrypted credentials and an unprivileged account. Debian 11/BTT CB1 uses a root-only credential socket; systemd 250+ uses its built-in encrypted loader. Neither requires an OS upgrade. See [credential storage](credential-storage.md). Native Creality hosts use their init scripts with host-key encryption and RAM-only credential delivery; see [native setup and updates](creality-compatibility.md).

Then run:

```sh
sh install.sh
```

This works from BusyBox `sh`: missing Bash is installed before the Bash phases
start. Setup detects Entware outside PATH and installs Python 3.10+, its required
modules, pip/virtualenv, Git HTTPS support, certificates, utilities and nginx when
missing. Existing vendor nginx is preserved. Fresh supported Creality images
without a package manager get a checksum-pinned Entware bootstrap; existing
`/opt` contents are preserved. Root access, network access and a writable checkout
are required on native hosts. See [prerequisite details](installer-prerequisites.md).

The installer detects `/usr/data/printer_data` and numbered vendor data roots.
Runtime dependencies retain Pydantic v1 and avoid Rust builds. Native MIPS hosts
receive C build tools when needed for the encryption dependency.

To remove a host install later:

```bash
chmod +x uninstall.sh
./uninstall.sh
```

The installer can now patch the Mainsail nginx server block automatically. By default it offers to update one of these common file paths:

- `/etc/nginx/conf.d/mainsail.conf`
- `/etc/nginx/sites-enabled/mainsail`
- `/etc/nginx/sites-available/mainsail`

The installer currently guides the user through:

- choosing the Linux service user
- confirming the project checkout path, default `/home/<service-user>/KAI`
- selecting the LLM provider
- entering the provider API key when needed
- selecting the model name
- pointing KAI at Moonraker, default `http://127.0.0.1:7125`
- confirming the printer data root, default `/home/<service-user>/printer_data`
- confirming the Mainsail config directory, default `/home/<service-user>/printer_data/config`
- creating a Python virtual environment
- installing the package
- writing `/etc/kai/kai.env` for non-secret bootstrap/install metadata
- provisioning an encrypted master credential and AES-256-GCM provider-key storage using the selected host backend; see [credential storage and recovery](credential-storage.md)
- writing `printer_data/config/kai/kai.cfg`
- detecting printer profile data once and persisting it into `[printer_identity]` and `[printer_capabilities]`
- writing `printer_data/config/kai/kai-moonraker.cfg`
- appending an include like `[include kai/kai-moonraker.cfg]` to `moonraker.conf`
- adding `kai-agent` to `printer_data/moonraker.asvc`
- generating and enabling the appropriate systemd or native init service
- generating an nginx location snippet for `/kai/`
- optionally patching the selected Mainsail nginx server block to include that snippet
- writing private KAI runtime logs to `<data_dir>/logs/kai.log`
- optionally installing a Mainsail navigation link in `.theme/navi.json`
- when OctoEverywhere is detected, optionally applying the local OE `/kai/` route patch automatically

KAI requires Python `3.10+`. On older apt-based hosts, setup invokes the
[Python helper](python310-install.md) automatically with one build job, beside
the distro Python. It can recreate an older `.venv` and install a local virtualenv
helper when the embedded Python lacks `venv` support.

The installer always asks for the service user first. Path defaults are then derived from that user, so a `biqu` host will naturally default to `/home/biqu/...` instead of `/home/pi/...`.

After installation, the recommended `v1` flow is:

1. reverse-proxy KAI on the same origin at `/kai/`
2. let the installer add a supported Mainsail custom-nav entry
3. open KAI from that Mainsail link

Important limitations:

- the Mainsail navigation link opens KAI separately; the installer does not modify or build Mainsail
- the installer does not install Klipper macros, shell-command extensions, or edit `printer.cfg`
- Moonraker update-manager controls work best after the repo has semantic-version tags such as `v0.1.0`

The older `integrations/klipper/install-update-macro.sh` helper remains for
legacy installations; it is outside the supported installation flow. Use the
Moonraker update-manager integration to update the assistant.

`sh install.sh --check` validates the installer modules without changing the
host. The entry point delegates to focused scripts in `deployment/installer/`.
See [frontend and installation ownership](frontend-and-installation.md)
for the module map, access routes, and verification commands.

### Recommended Mainsail Integration

The supported low-coupling integration is a custom navigation entry in Mainsail's `.theme/navi.json` that points to `/kai/` and opens KAI in a new browser tab by default.

The repository includes:

- `integrations/mainsail/install-custom-nav.sh`
- `integrations/mainsail/navi.json.example`

The installer also offers automatic sidebar-link repair at startup, on theme
changes and every five minutes. Existing installations can add it with
`sh integrations/mainsail/install-auto-reapply.sh --config-dir /path/to/printer_data/config`.
See the [Mainsail maintenance guide](../integrations/mainsail/README.md) for custom
URLs, checks and removal. The OctoEverywhere auto-reapply hook likewise checks at
startup; rerun its hook installer after upgrading to refresh existing units.

Example navigation entry:

```json
[
  {
    "title": "KAI",
    "href": "/kai/",
    "target": "_blank",
    "position": 85
  }
]
```

This is the recommended `v1` path because it uses Mainsail's documented custom-navigation support instead of patching or forking Mainsail just to surface the assistant UI.

The former optional topbar/drawer source patch has been retired; the left-menu
link continues to open KAI in a new tab. No custom Mainsail build is needed.
See [Mainsail routing and page verification](mainsail-shell.md) for nginx
configuration, existing-installation follow-up and manual checks.

### Optional OctoEverywhere Host Patch

If you want the main OctoEverywhere printer portal to open KAI at
`/kai/` without using a Shared Connection URL, the repository now includes
an unsupported host-side patch bundle in
[integrations/octoeverywhere/README.md](../integrations/octoeverywhere/README.md).

This patch modifies the local OctoEverywhere checkout, not Mainsail itself. It
adds a `/kai/... -> 127.0.0.1:8811/...` route inside OctoEverywhere's
Moonraker-side router and overrides the `KAI` sidebar click behavior when
loaded via `*.octoeverywhere.com`, with support for opening KAI in a new
tab. If the installer detects an OctoEverywhere checkout, it can offer to apply
this patch automatically. On rooted Creality Nebula Pad-style layouts, the
OctoEverywhere checkout is commonly `/usr/data/octoeverywhere`.

Use it only if you are comfortable carrying a local OctoEverywhere patch. The
optional systemd path/timer hook coordinates Moonraker-managed OE updates: it
removes only KAI's marked blocks when an update is pending, then reapplies
them after the update. Unrelated edits in those OE files are preserved.

### Manual Development Install

#### Windows PowerShell

```powershell
py -3.10 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e .[dev]
Copy-Item .env.example .env
python -m kai_agent
```

#### Linux

```bash
python3.10 -m venv .venv  # or any newer python3.x
source .venv/bin/activate
pip install -e .[dev]
cp .env.example .env
python -m kai_agent
```

Then open the standalone UI in a browser:

- local dev: `http://127.0.0.1:8811/`
- reverse-proxied install: `/kai/`

## Runtime Configuration

KAI now uses two configuration surfaces:

- `printer_data/config/kai/kai.cfg` for host-editable runtime settings
- `/etc/kai/kai.env` for non-secret bootstrap/install metadata; provider keys use [encrypted private storage](credential-storage.md)

The installer also creates Moonraker integration files:

- `printer_data/config/kai/kai-moonraker.cfg` for the `update_manager` entry
- `printer_data/moonraker.asvc` to allow Moonraker to restart `kai-agent` from frontends such as Mainsail
- an include like `[include kai/kai-moonraker.cfg]` in `moonraker.conf`

`kai.cfg` is loaded at service start. After editing it from Mainsail, restart the agent with:

```bash
sudo systemctl restart kai-agent
```

The main `kai.cfg` values are:

- `firmware_flavor`: installer-detected firmware flavor
- `firmware_version`: installer-detected firmware version
- `host_model`: installer-detected host computer / SBC model, for example `BigTreeTech CB1`
- `host_distribution`: installer-detected host distribution
- `mainboard`: optional user-declared printer controller board model, for example `BTT Manta E3EZ`
- `toolhead`: optional user-declared toolhead board / electronics name, for example `BTT EBB36`, `FYSETC H36 Combo`, or `Orbiter Nitehawk`
- `probe_type`: installer-detected probe family, including explicit `none` when no probe is found
- `accelerometer`: installer-detected accelerometer family, including explicit `none`
- `filament_sensor`: installer-detected filament sensor family, including explicit `none`
- `bed_mesh_configured`: whether bed mesh is already configured
- `input_shaper_configured`: whether input shaper is already configured
- `canbus_enabled`: installer-detected CAN presence flag
- `addons`: installer-detected addon list
- `root_config_file`: under `[config_context]`, the detected active root config file, overrideable when your root file is not the standard `printer.cfg`
- `ignore_globs`: under `[config_context]`, optional ignore patterns for KAI context collection, such as backups or archived config directories
- `printer_data_root`: printer data directory, usually `/home/<service-user>/printer_data` or `/usr/data/printer_data` on rooted Creality/Nebula-style images
- `mainsail_config_dir`: Mainsail-editable config directory, usually `/home/<service-user>/printer_data/config` or `/usr/data/printer_data/config`
- `root_path`: public reverse-proxy path, usually `/kai`
- `port`: local KAI bind port, default `8811`
- `data_dir`: local KAI data directory
- `llm_provider`: `openai`; Chat and Debug require an active API key
- `openai_model`: default OpenAI model name, editable in `kai.cfg`
- `logs_dir_path`: host log directory path, usually `/home/<service-user>/printer_data/logs` or `/usr/data/printer_data/logs`
- `agent_log_file_name`, `agent_log_level`: control the KAI runtime log file name and level
- `log_tail_lines_default`: default number of lines to include from each current host log file
- `[log_tail_lines]`: per-log overrides keyed by log stem, for example `klippy = 100` and `moonraker = 200`
- `excluded_logs`: optional denylist for current host log files by name, stem, or glob
- `collect_systemd_diagnostics`: enable or disable service-status and journal collection
- `journal_lines`: number of journal lines to include per service when diagnostics are collected
- `additional_journal_units`: up to six opt-in literal service names, such as `crowsnest.service, nginx.service`
- `host_flight_recorder_enabled`: opt-in Linux host history (default `false`); interval and sample retention are configurable under `[flight_recorder]`
- `enable_write_actions`: obsolete compatibility setting, always forced to `false`
- `memory_cross_chat`: reuse relevant historical observations between chats (default `true`)
- `memory_retention_days`: storage retention (default `90`); storage is `data_dir/investigations.sqlite3`

Environment-file values are intentionally hidden from the Mainsail-editable config:

- `KAI_CONFIG_FILE`: points the service at `kai.cfg`
- `KAI_SERVICE_USER`: hidden install metadata for the service account
- `KAI_PROJECT_CHECKOUT_PATH`: hidden install metadata for the checkout path
- `KAI_NGINX_SERVER_BLOCK_PATH`: hidden install metadata for the patched nginx server block
- `KAI_HOST`: hidden local bind host, default `127.0.0.1`
- `KAI_MOONRAKER_URL`: hidden Moonraker base URL, usually `http://127.0.0.1:7125`
- `KAI_MANAGED_CONFIG_DIR_NAME`: hidden internal managed-config directory name
- `KAI_SESSION_TTL_SECONDS`: hidden UI session lifetime
- `KAI_MOONRAKER_SERVICE_NAME`, `KAI_KLIPPER_SERVICE_NAME`: hidden systemd unit names for diagnostics
- `KAI_SYSTEM_STATUS_ARTIFACT_CHAR_LIMIT`, `KAI_JOURNAL_ARTIFACT_CHAR_LIMIT`: hidden clip limits for captured diagnostics
- `KAI_SYSTEM_COMMAND_TIMEOUT_SECONDS`: hidden timeout for local diagnostics commands
- `KAI_OPENAI_API_KEY`: server-side API key for OpenAI

See [deployment/config/kai.cfg.example](../deployment/config/kai.cfg.example) and [.env.example](../.env.example) for the current examples.
For Moonraker integration, see [deployment/moonraker/kai-moonraker.cfg.example](../deployment/moonraker/kai-moonraker.cfg.example).

The installer auto-populates `[printer_identity]` and `[printer_capabilities]` once. If KAI misidentifies the printer hardware, capabilities, or firmware flavor, edit those sections in `kai.cfg` and restart the service.

If you are upgrading from an older install that still has a `[printer_geometry]` section in `kai.cfg`, remove that section before restarting `kai-agent`.

Config collection defaults to the active root config file and its include tree. If your config root is nonstandard or you want KAI to skip backup/archive folders, set those under `[config_context]`.

If you want to repopulate the saved printer profile sections from the current host state later, run:

```bash
source /home/<service-user>/KAI/.venv/bin/activate
kai-detect-profile \
  --config-file /home/<service-user>/printer_data/config/kai/kai.cfg \
  --moonraker-url http://127.0.0.1:7125 \
  --printer-data-root /home/<service-user>/printer_data \
  --overwrite
```

## Security Model

See [Security and local deployment](security.md) for secret storage, redaction,
proxy configuration and upgrade notes. UI sessions are not authentication; the
API assumes a trusted LAN or an authenticated remote proxy.

The security stance is:

- provider API keys stay server-side only
- the browser never gets raw provider credentials
- host access should come from deterministic tools, not arbitrary shell execution by the LLM
- the runtime cannot change printer configuration; users make all printer edits manually
- application-owned memory and runtime logs can be written; storage must stay outside printer config/G-code directories
- `v1` should remain diagnostics-first and read-heavy

## Repository Layout

- `kai_agent/`: flat Python package, split by responsibility
- `PROJECT_MAP.md`: task-to-code navigation and generated symbol/test indexes
- `tools/project_map.py`: regenerate architecture discovery artifacts
- `tests/`: unit tests for deterministic logic
- `architecture.md`: system design and responsibilities
- `mainsail-shell.md`: Mainsail integration plan
- `deployment/systemd/`: service examples
- `deployment/nginx/`: reverse-proxy snippet example
- `deployment/moonraker/`: Moonraker integration example
- `integrations/mainsail/`: supported custom-nav helper and maintenance tools
- `install.sh`: guided Linux host installer
- `uninstall.sh`: guided Linux host uninstaller
- `BACKLOG.md`: planned work and milestone backlog

## Development Notes

For fixes during real-printer testing, use [the SSH deployment workflow](printer-testing.md):
build the current workspace, deploy it to the printer and roll back the code with
one command. Settings, credentials and history stay on the printer. Release checks
and packaging conventions are in [the release guide](RELEASING.md).

- The FastAPI app exposes `/`, `/healthz`, `/api/ui-sessions`, `/api/bootstrap`, `/api/chat`, `/api/chat/stream`, and `/embed`.
- OpenAI is the provider. Without an API key, the web page offers setup, connection status and saved information; Chat and Debug remain unavailable.
- Requests use an iterative LLM agent that selects tools and follows up on their results. Deterministic checks and templates supply evidence to the model. Conversations, dated evidence and explicitly confirmed memory persist in application-owned SQLite storage. Interrupted investigations resume only when an LLM provider is ready; provider reasoning and HTTP calls are not replayed.
- Host log collection currently targets current `.log` files directly under `printer_data/logs` and sends the configured last lines from each file.
- KAI writes a private rotating runtime log at `<data_dir>/logs/kai.log` (normally `/var/lib/kai/logs/kai.log`). This file is no longer automatically exposed through Mainsail.
- Systemd diagnostics collect `systemctl show` and bounded journals for Moonraker/Klipper, plus journals for explicitly selected additional services. Diagnostics also include fresh core Moonraker state and loaded-config metadata. See [host diagnostics](host-diagnostics.md) for bounds and real-incident replay versus live validation.
- Config assistant currently inspects `printer_data/config`, follows the active root config include tree, and can return typed config proposals in chat across the main supported feature categories.
- The runtime does not apply or write those proposals back to printer files.
- Printer-profile detection currently runs once during install and uses Moonraker `printer`, `machine`, and `update_manager` APIs together with config parsing and Klipper repo-origin hints.
- Diagnostics prompts now include the current Klipper config snapshot in addition to logs, system context, and the saved printer profile.
- Runtime profile awareness now comes from the saved `[printer_identity]` and `[printer_capabilities]` sections in `kai.cfg`.
- Host-editable runtime config now lives in `printer_data/config/kai/kai.cfg`, which is intended to be editable from Mainsail.
- The current UI can be opened directly at `/kai/` or embedded via `/kai/embed`.

