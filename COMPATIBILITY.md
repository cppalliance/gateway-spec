# Compatibility contract

This file is the contract the new Gateway must keep. The new Gateway replaces the existing Runvil Gateway ([cppalliance/runvil-gateway](https://github.com/cppalliance/runvil-gateway)) inside Runvil Workshop, and every part of Runvil that talks to the Gateway today must keep working with it unchanged. Each item below names one connection: what the caller expects, which repository and files depend on it, and whether the existing Gateway provides it.

## What was read

All public `cppalliance` repositories whose names start with `runvil`, shallow clones taken on 2026-11-15:

| Repository | Commit | What it holds, as far as the Gateway is concerned |
|---|---|---|
| `runvil` | `48b419b` | The installers (Windows, macOS, Linux) and their smoke tests |
| `runvil-gateway` | `fe136b4` | The existing Gateway, version 0.3.1 |
| `runvil-workshop` | `623eb7a` | Workshop: finds, launches, supervises and calls the Gateway; Windows installer script |
| `runvil-harness` | `a449a1b` | `harness-gateway-client`, the standard client every Host uses |
| `runvil-docs` | `1d28c66` | The Gateway guide (`src/gateway/01` to `11`) |
| `runvil-design` | `7e85172` | Design decisions and research, including `decisions/gateway.md` |
| `runvil-cloud-providers` | `50961b2` | Publishes the cloud provider model sheet the Gateway downloads |
| `runvil-classroom` | `9dab771` | Student Hosts that use `harness-gateway-client` |
| `runvil-plugin-api` | `8844a3e` | No Gateway connection found |
| `runvil-plugin-std` | `4d6a8d1` | No Gateway connection found |
| `runvil-plugin-bashkit` | `9c8e980` | No Gateway connection found |

No other public `cppalliance` repository starts with `runvil`.

## How to read this file

- Each item has an ID `C-<section>.<n>`, for example `C-4.3`. IDs are stable: a later edit adds new numbers and never reuses one.
- **Contract** is what must hold, written so a test can check it.
- **Used by** names the repository and the files that depend on it, as paths inside that repository.
- **Existing Gateway** says whether `runvil-gateway` provides it today, and notes any quirk.
- **Test idea** is one line on how to check it.
- "Workshop" means the desktop app in `runvil-workshop`. "Harness client" means `crates/harness-gateway-client` in `runvil-harness`. "Host" means any program that embeds the Harness.
- Anything marked *(guess)* is an inference from the code, not something a repository states.

---

## 1. Finding the Gateway

Workshop finds a running Gateway through one file plus three HTTP calls. Workshop's written contract for this is `crates/workshop/gateway-discovery/CONTRACT.md` in `runvil-workshop`; it says that where the two programs disagree, that document is right. Its test fixtures are in `crates/workshop/gateway-discovery/fixtures/`.

### C-1.1 The run directory and the state directory

**Contract.** The state directory is `<home>/.runvil`, where `<home>` is the user profile directory the operating system reports (`%USERPROFILE%` on Windows, `$HOME` elsewhere). The run directory is `<home>/.runvil/run`. The Gateway creates the run directory if it is missing.
**Used by.** `runvil-workshop`: `crates/workshop/gateway-discovery/src/paths.rs`, `CONTRACT.md`. `runvil`: `.github/installers/cell.sh` (reads `<profile>/run/gateway.json`). `runvil-workshop`: `crates/workshop/desktop/installer.nsi` (uninstall removes `%USERPROFILE%\.runvil`).
**Existing Gateway.** Yes (`crates/gateway-api-discovery/src/paths.rs`).
**Test idea.** Start the Gateway with a temporary home directory and check that `run/` appears under `.runvil`.

### C-1.2 The discovery file `gateway.json`

**Contract.** After the listener is bound, the Gateway writes `<run dir>/gateway.json`, a JSON object with these six fields:

| Field | Type | Rule |
|---|---|---|
| `port` | integer 1 to 65535 | The port actually bound (never 0) |
| `api_key` | string | The bearer key every authenticated request carries; not empty; no carriage return or line feed |
| `pid` | integer, not 0 | The process id of the serving Gateway process |
| `epoch` | integer | The boot instant in Unix seconds; must be non-zero for the file to count as live |
| `version` | string | The Gateway version, `major.minor.patch` (see C-13.3) |
| `started_at` | string | The same boot instant as an RFC 3339 timestamp; must not be blank for the file to count as live |

Readers ignore unknown fields, so the Gateway may add fields. The canonical bytes are `fixtures/gateway.json`:

```json
{ "port": 8081, "api_key": "0e1f8f0d8f8c4e0f9a1c2b3d4e5f6a7b", "pid": 4242,
  "epoch": 1757000000, "version": "0.2.0", "started_at": "2026-09-03T12:00:00Z" }
```

**Used by.** `runvil-workshop`: `crates/workshop/gateway-discovery/src/file.rs`, `validated.rs`, `CONTRACT.md` (JSON Schema there), fixtures in `fixtures/`. `runvil`: `.github/installers/cell.sh` (reads `pid` and `port`). `runvil-docs`: `src/gateway/01-install-and-run.md`.
**Existing Gateway.** Yes (`crates/gateway-api-discovery/src/file.rs`).
**Test idea.** Boot the Gateway, parse `gateway.json` against the schema in `CONTRACT.md`, and compare `port` with the port that answers.

### C-1.3 Atomic, owner-only writes; removal on clean exit

**Contract.** A reader never sees a half-written `gateway.json`. Every write goes to a uniquely named sibling temporary file (the existing spelling is `gateway.json.<pid>-<counter>.rv-tmp`), created with mode `0600` on Unix, synced, then renamed over `gateway.json`. A failed write leaves the previous contents. On clean shutdown the Gateway deletes `gateway.json` only if its `pid` is the Gateway's own, so it never deletes a replacement's file.
**Used by.** `runvil-workshop`: `CONTRACT.md` ("The atomic owner-only write"), `crates/workshop/gateway-discovery/src/atomic.rs`.
**Existing Gateway.** Yes (`crates/gateway-api-discovery/src/atomic.rs`, `shutdown.rs`).
**Test idea.** Read the file in a tight loop while the Gateway restarts and check every read parses; check the file is gone after `POST /shutdown`.

### C-1.4 The stale rule a reader applies

**Contract.** A reader attaches only to a file that proves a live, authorized Gateway right now, in this order: (1) the file parses and validates; (2) the process `pid` exists and its executable's file name is `runvil-gateway` (`runvil-gateway.exe` on Windows, compared case-insensitively); (3) the file has a boot identity (`epoch` not 0, `started_at` not blank); (4) on one TCP connection to `127.0.0.1:<port>`, `GET /health` answers 200 and then `GET /v1/models` with `Authorization: Bearer <api_key>` answers 2xx; (5) the process identity is unchanged. Any failure makes the file stale; the reader deletes it (unless it lost the launch race, C-3.4) and launches or falls back. The reasons are `Invalid`, `ProcessDead`, `ImageMismatch`, `BootIdentityInvalid`, `HealthFailed`, `KeyRejected`, `ProcessChanged`.
Consequences for the Gateway: its executable must be named `runvil-gateway`; it must answer the two requests on one kept-alive connection (C-2.2); and a wrong bearer key must be refused even from loopback (C-10.3), or a stale key reads as live.
**Used by.** `runvil-workshop`: `CONTRACT.md` ("The stale rule"), `crates/workshop/gateway-discovery/src/stale.rs`, `validated.rs`, `health/connection.rs`; `crates/workshop/gateway/src/resolve.rs` (reports the reason on the status bar).
**Existing Gateway.** Yes; the Gateway runs the same rule itself before booting (`crates/gateway/app/src/relaunch.rs`).
**Test idea.** Run Workshop's discovery reader (or a copy of its rule) against a live new Gateway and expect `Attach`; change the key in the file and expect `KeyRejected`.

### C-1.5 Address and `Host` header

**Contract.** Readers connect to `127.0.0.1:<port>` from the discovery file and send `Host: 127.0.0.1:<port>`. While bound to a loopback address, the Gateway admits a request whose authority is `127.0.0.1:<port>`, `[::1]:<port>` or `localhost:<port>` and refuses any other authority, or none, with 403 (DNS-rebinding defense). `/health` is not exempt. A Gateway bound to a non-loopback address does not apply this check.
**Used by.** `runvil-workshop`: `CONTRACT.md` ("The Host header rule"), `crates/workshop/gateway-discovery/src/health.rs`, `health/connection.rs`, `shutdown.rs`. `runvil-harness`: `crates/harness-gateway-client/src/config.rs` (accepts `localhost` URLs, so `localhost:<port>` must be admitted).
**Existing Gateway.** Yes (`crates/shared-loopback/src/host.rs`). Quirk: `CONTRACT.md` tells clients never to send `localhost`, while the Gateway admits it; see Open questions.
**Test idea.** Send `GET /health` with `Host: evil.example:<port>` and expect 403; with `Host: localhost:<port>` expect 200.

### C-1.6 Explicit endpoint instead of discovery

**Contract.** A Gateway that discovery cannot see (for example on another machine) is reached by a base URL and key given to the caller. Workshop reads `[gateway] base_url` and `api_key` from `~/.runvil/workshop.toml` (values may be `${RUNVIL_GATEWAY_URL}`-style references); a Host using the Harness client reads `RUNVIL_GATEWAY_URL` (the API root, ending in `/v1`) and `RUNVIL_GATEWAY_API_KEY`. The Gateway must serve every route in this file under that base URL with nothing extra required.
**Used by.** `runvil-workshop`: `crates/workshop/gateway/src/resolve.rs`, `crates/workshop/support/src/config.rs`. `runvil-harness`: `crates/harness-gateway-client/src/transport.rs` (`from_env`). `runvil-classroom`: `students/kirill/runner/src/main.rs`. `runvil`: `.github/installers/cell.sh` (writes a `[gateway]` block for a Workshop-only install).
**Existing Gateway.** Yes; it can bind any address via `[server] bind`.
**Test idea.** Bind the Gateway to a LAN address, point a Harness client at `http://<addr>:<port>/v1` with the key, and run one model round.

---

## 2. Health and readiness

### C-2.1 `GET /health`

**Contract.** `GET /health` needs no credential and answers `200` with a JSON body while the Gateway is serving (the existing body is `{"status":"serving"}`; callers ignore it). It answers as soon as the listener is bound, before any model is downloaded or started.
**Used by.** `runvil-workshop`: `crates/workshop/gateway/src/client.rs` (`health`, 2 s timeout, never sends the key), `crates/workshop/gateway/src/heartbeat.rs` (every 5 s while reachable), `crates/workshop/gateway-discovery/src/health.rs` (readiness poll every 25 ms, 2 s per attempt), `crates/workshop/desktop/src/gateway/supervisor/launch.rs` (250 ms probe window, 30 s budget). `runvil-docs`: `src/gateway/01-install-and-run.md`.
**Existing Gateway.** Yes (`crates/gateway/app/src/health.rs`).
**Test idea.** Start the Gateway with a profile whose model is still downloading and check `/health` answers 200 within one second of the discovery file appearing.

### C-2.2 Raw HTTP framing the probes rely on

**Contract.** Workshop's discovery code speaks raw HTTP over a plain socket, with no HTTP library. The Gateway must:
- answer `GET /health` and `POST /shutdown` sent as `HTTP/1.0` requests;
- answer `GET /health` (sent `HTTP/1.1`, `Connection: keep-alive`) and then `GET /v1/models` (sent `HTTP/1.1`, `Connection: close`, with the bearer) on the same TCP connection;
- send a `Content-Length` header on both responses (no chunked encoding), with a response head of at most 16 KiB and a body of at most 64 KiB, or the proof fails.
**Used by.** `runvil-workshop`: `crates/workshop/gateway-discovery/src/health.rs` (`RESPONSE_HEAD_LIMIT`, `RESPONSE_BODY_LIMIT`), `health/connection.rs`, `shutdown.rs`.
**Existing Gateway.** Yes in practice (axum/hyper answers this way for small JSON bodies). Quirk: the 64 KiB limit applies to the `/v1/models` body, so a very large model list would make a live Gateway look stale; see Open questions.
**Test idea.** Replay the two requests byte for byte over one socket and assert two `Content-Length`-framed responses.

### C-2.3 Bind first, provision later

**Contract.** The Gateway binds, writes the discovery file and answers `/health`, `/v1/models`, the admin routes and every ready route immediately; model downloads, `llama-server` starts and the speech engine load run afterwards. A Workshop launch waits at most 30 s for the discovery file, so nothing slow may stand between start and publication. A configured model that is not ready yet answers 503 (C-11.3), not 404.
**Used by.** `runvil-workshop`: `crates/workshop/desktop/src/gateway/supervisor/launch.rs` (`RECOVERY_TIMEOUT` 30 s). `runvil-gateway` test fixture `.github/fixtures/workshop-package-smoke/` (documents the expectation). `runvil-docs`: `src/gateway/01-install-and-run.md`.
**Existing Gateway.** Yes.
**Test idea.** Configure a profile with a model whose download is blocked and check the discovery file appears within 2 s.

---

## 3. Launching, supervising and stopping

### C-3.1 The executable's name and where Workshop looks for it

**Contract.** The executable is named `runvil-gateway` (`runvil-gateway.exe` on Windows). Workshop launches the first runnable file among: on Linux, `runvil-gateway` beside the `Runvil.AppImage` file named by `$APPIMAGE`; then `runvil-gateway` in Workshop's own directory; on macOS, `Runvil Gateway.app/Contents/MacOS/runvil-gateway` in the directory holding `Runvil.app`. On Unix the file must have an execute bit.
**Used by.** `runvil-workshop`: `crates/workshop/gateway-discovery/src/peer.rs`, `crates/workshop/desktop/src/gateway/boot.rs`, `crates/workshop/desktop/tauri.conf.json` (`externalBin`), `tools/stage-gateway-sidecar.mjs` (stages `runvil-gateway-<target triple>`). `runvil`: `crates/build-installer/src/main/gateway.rs`, `crates/build-installer/packaging/gateway-Info.plist` (`CFBundleExecutable` = `runvil-gateway`), `crates/build-installer/ifw/packages/com.runvil.gateway/meta/installscript.qs`.
**Existing Gateway.** Yes.
**Test idea.** Build the new Gateway and check the produced file name per target.

### C-3.2 How Workshop starts it

**Contract.** Workshop starts the Gateway with **no arguments**, no extra environment, standard input, output and error sent to null, detached from Workshop (Windows: new process group, detached, breakaway from job where allowed; Unix: own process group). With no arguments the Gateway must find or create its configuration (C-12.1), serve, show its tray icon where a desktop exists, and publish `gateway.json` within 30 s. If the launched process exits without writing the file, Workshop names `<home>/.runvil/logs/gateway.log` in its error, so the Gateway must log its failure reason there (C-12.5).
**Used by.** `runvil-workshop`: `crates/workshop/desktop/src/gateway/boot.rs` (`spawn_detached`), `crates/workshop/desktop/src/gateway/supervisor/launch.rs`. `runvil-gateway`: `.github/fixtures/workshop-package-smoke/gateway.toml` (notes that Workshop passes no profile argument).
**Existing Gateway.** Yes. Quirk: a bare launch of the existing Gateway becomes a small supervisor that runs the serving Gateway as a `--supervised` child (`crates/gateway/app/src/supervisor.rs`); the published `pid` is the child's.
**Test idea.** Spawn the binary with no arguments and an empty temporary home; expect `gateway.json` and a generated config within 30 s.

### C-3.3 Process-lifetime ownership lock `gateway.instance.lock`

**Contract.** Every serving Gateway process takes a non-blocking operating-system lock on `<run dir>/gateway.instance.lock` before any startup side effect and holds it until it exits; the operating system releases it if the process dies. "Already held" is a normal answer, not an error.
**Used by.** `runvil-workshop`: `CONTRACT.md` ("gateway.instance.lock"), `crates/workshop/gateway-discovery/src/lock.rs`.
**Existing Gateway.** Yes (`crates/gateway-api-discovery/src/lock.rs`, `relaunch.rs`).
**Test idea.** Start two Gateways at once on one home directory; exactly one serves.

### C-3.4 Launch election lock `gateway.json.lock`

**Contract.** A launcher takes an advisory operating-system lock on `<run dir>/gateway.json.lock`, re-validates `gateway.json`, and only then launches; losers poll every 25 ms and attach when the winner's file goes live, and never delete anything. There is no pid file and no explicit unlock. Workshop holds this lock while it launches the Gateway and waits for publication, so the Gateway it launches must not need this lock to come up (or must not deadlock on it).
**Used by.** `runvil-workshop`: `CONTRACT.md` ("gateway.json.lock"), `crates/workshop/gateway-discovery/src/lock.rs`, `crates/workshop/desktop/src/gateway/supervisor/launch.rs`.
**Existing Gateway.** Yes; it also uses this lock for its own bare launches (`relaunch.rs`). Its test `crates/gateway/app/tests/it/boot/ownership.rs` (`workshop_launch_lock_and_direct_launch_do_not_deadlock_or_double_boot`) covers a Workshop-held lock. See Open questions.
**Test idea.** Hold `gateway.json.lock` from a test process, spawn the Gateway with no arguments, and expect a live `gateway.json` within 30 s.

### C-3.5 A second launch never starts a second Gateway

**Contract.** Launching `runvil-gateway` while a live one exists does not boot a duplicate: it opens the running Gateway's Settings page in the browser (or prints its URL under `--print-url`, or does nothing under `--login`), then exits with success.
**Used by.** `runvil-docs`: `src/gateway/01-install-and-run.md`. `runvil-workshop`: `crates/workshop/desktop/installer.nsi` (finish page runs `runvil-gateway.exe --browser`).
**Existing Gateway.** Yes (`crates/gateway/app/src/main.rs`, `relaunch.rs`).
**Test idea.** Start one Gateway, run a second with `--print-url`, expect the first one's URL and exit code 0.

### C-3.6 Command-line interface

**Contract.**
- `runvil-gateway --version` prints exactly `runvil-gateway <version>` and a newline, and exits 0. The installer builds and the installer smoke test compare this text with the pinned version.
- `--config <PATH>`: the configuration file to use (a missing file is an error).
- `--profile <NAME>`: the profile to serve for this run, without saving it.
- `--no-tray`: serve headless; Ctrl-C stops it cleanly.
- `--print-url`: serve headless and print the Settings URL (C-8.3) on a line of its own once bound; the line starts with `http://127.0.0.1:<port>/`. The installer smoke test greps standard output for that line within 120 s, with the log on the same stream.
- `--browser`: open the Settings page in the default browser once bound (used on a Gateway-only install's first run).
- `--login`: the launch came from the login autostart entry; never open a browser or window.
- `diagnostics` subcommand: print a read-only JSON report (state directory, resolved config path, log paths, discovery file, whether a Gateway runs, version) and exit, never printing secrets.
- `--help` prints usage and exits 0.
**Used by.** `runvil`: `crates/build-installer/README.md` and `src/main/gateway.rs` (runs `--version`), `.github/installers/cell.sh` (`--version`, `--print-url`), `crates/build-installer/ifw/packages/com.runvil.gateway/meta/installscript.qs` (`--browser`). `runvil-workshop`: `crates/workshop/desktop/installer.nsi` (`--browser`, `--login`). `runvil-docs`: `src/gateway/01-install-and-run.md`. The tray's login entry (C-3.10) uses `--login`.
**Existing Gateway.** Yes (`crates/gateway/app/src/cli.rs`). It also has hidden `--supervised` and `--preferred-port <PORT>` used only between its own supervisor and child.
**Test idea.** Run `runvil-gateway --version` and compare with the crate version; run `--print-url` in an empty home and grep the URL.

### C-3.7 Stopping: `POST /shutdown`

**Contract.** `POST /shutdown` with `Authorization: Bearer <key>` from a loopback peer answers `202 Accepted` and then shuts the Gateway down gracefully (cancelling any running download, draining in-flight requests, removing `gateway.json`). Any 2xx counts as accepted; anything else is a refusal. A non-loopback peer gets 403. Workshop sends it as raw `POST /shutdown HTTP/1.0` with `Host: 127.0.0.1:<port>`. Workshop's "quit everything" gesture sends it: the File > Exit row of Workshop's own page (its `quit` command) and the desktop app's menu item "Quit Runvil and Gateway" both stop Workshop's relaunch supervisor (C-3.8) first, then post `/shutdown` to the Gateway Workshop launched or attached to on this computer, then close Workshop. So File > Exit does stop that Gateway. Attached to a Gateway on another computer through its own settings, Workshop's item reads "Quit Runvil" and sends nothing. Closing Workshop's window any other way stops only Workshop and its supervisor, never the Gateway (C-3.9).
**Used by.** `runvil-workshop`: `crates/workshop/gateway-discovery/src/shutdown.rs`, `crates/workshop/desktop/src/quit.rs` (Quit everything, shared by File > Exit), `crates/workshop/desktop/src/menu.rs` (the "Quit Runvil and Gateway" item), `crates/workshop/desktop/src/main.rs` (the exit handler that stops only the supervisor) (read at commit `f40a4fc`), `crates/workshop/desktop/src/gateway/supervisor/recovery.rs`, `crates/workshop/server/src/workshop_socket-menu.rs` (profile switch restart, C-7.3). `runvil-docs`: `src/gateway/01-install-and-run.md`.
**Existing Gateway.** Yes (`crates/gateway/app/src/admin/walled/shutdown.rs`).
**Test idea.** Post `/shutdown`, expect 202, then expect the process to exit and `gateway.json` to disappear within a few seconds.

### C-3.8 Workshop's supervision and relaunch

**Contract.** While attached to a Gateway it found or launched locally, Workshop re-checks every 5 s; if the Gateway is gone it relaunches it with no arguments (C-3.2), with backoff from 250 ms up to 30 s. A relaunched Gateway may bind a new port; Workshop re-reads `gateway.json`. So the Gateway must come back to the same state from its saved files alone (configuration, saved profile selection).
**Used by.** `runvil-workshop`: `crates/workshop/desktop/src/gateway/supervisor.rs`, `supervisor/recovery.rs`.
**Existing Gateway.** Yes.
**Test idea.** Kill the Gateway process and check Workshop's supervisor brings a new one up serving the same profile.

### C-3.9 The tray menu

**Contract.** On a desktop the Gateway shows a tray icon (its only window). The menu, top to bottom: a disabled status line ("Starting", "Running - ...", "Error - serving stopped"), **Workshop** (launches `runvil-workshop` / `runvil-workshop.exe` from the Gateway's own directory; disabled when that file is absent), **Settings** (opens the Settings page in the browser, C-8.3), separator, **Launch at Login** (check item, C-3.10), separator, **Quit** (graceful stop as C-3.7). On macOS the Gateway does not show in the Dock.
**Used by.** `runvil-docs`: `src/gateway/01-install-and-run.md`. `runvil`: `README.md`. `runvil`: `crates/build-installer/packaging/gateway-Info.plist` (`LSUIElement`). Workshop relies on the Gateway staying alive in the tray after Workshop closes (`runvil/README.md`), except when it closes through File > Exit or "Quit Runvil and Gateway", which stop the Gateway on purpose (C-3.7).
**Existing Gateway.** Yes (`crates/gateway/app/src/tray/logic.rs`, `tray/*.rs`).
**Test idea.** Unit-test the menu layout and the Workshop-sibling probe; manual check on each OS.

### C-3.10 Launch at Login entries

**Contract.** The tray's Launch at Login toggle writes and removes the operating system's autostart entry, and reads its state from the operating system only:
- Windows: `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, value name `RunvilGateway`, data `"<path to runvil-gateway.exe>" --login`.
- Linux: `$XDG_CONFIG_HOME/autostart/runvil-gateway.desktop` (or `~/.config/autostart/`), with `Exec` running the Gateway with `--login`.
- macOS: the app bundle registered as a login item (`SMAppService.mainApp`).
The Windows uninstaller deletes the `RunvilGateway` value by that name.
**Used by.** `runvil-workshop`: `crates/workshop/desktop/installer.nsi` (deletes `RunvilGateway`). `runvil`: `README.md` (notes Launch at Login does not work on unsigned macOS builds).
**Existing Gateway.** Yes (`crates/gateway/app/src/boot/registry.rs`, `tray/logic/linux.rs`, `tray/macos.rs`).
**Test idea.** Toggle on, read the registry value or file, toggle off, check it is gone.

### C-3.11 Installer hand-offs

**Contract.**
- The Windows installer records the "Speech to Text" choice for the Gateway's first run as `HKCU\Software\Runvil\Runvil` value `InstallSTT`: absent means include speech in the generated configuration; DWORD `0` means leave it out. The Gateway reads it only when it writes its first default configuration (C-12.1). Non-Windows systems and runs outside the installer include speech.
- After an update that stopped a running Gateway, the Windows installer restarts it as `runvil-gateway.exe --login`.
- Installers leave no Gateway configuration and download nothing; the Gateway's first start writes the configuration.
- The Linux installer adds a desktop entry "Runvil Gateway Settings" that runs the Gateway with `--browser` and uses `runvil-gateway.png` beside it as its icon.
**Used by.** `runvil-workshop`: `crates/workshop/desktop/installer.nsi`. `runvil`: `crates/build-installer/ifw/packages/com.runvil.gateway/meta/installscript.qs`, `.github/installers/cell.sh` (checks no `gateway.toml` and no model files exist after install).
**Existing Gateway.** Yes (`crates/gateway/app/src/boot.rs`, `boot/registry.rs`).
**Test idea.** With `InstallSTT=0` set, first-run the Gateway and check the generated configuration has no speech models.

---

## 4. Model rounds (chat completions)

The Harness client sends every model round. Workshop's agents, every Host, and the classroom Hosts go through it. Its API root is the Gateway base URL plus `/v1`.

### C-4.1 `POST /v1/chat/completions` request

**Contract.** The Gateway accepts an OpenAI chat-completions request with `Content-Type: application/json` and this body, built by one function in the client:
- `model`: the Gateway's model name (the `id` from `/v1/models`);
- `messages`: OpenAI messages, including assistant messages with `tool_calls` and `tool` messages;
- `stream`: always `true`;
- `stream_options`: `{"include_usage": true}`;
- optional `tools` (OpenAI function tools: `{"type":"function","function":{"name","description","parameters"}}`) with `tool_choice: "auto"`;
- optional `temperature`, `max_tokens`;
- optional `chat_template_kwargs: {"enable_thinking": <bool>}` (sent only to models whose `thinking` is `switchable`, C-5.2).
Other request fields the Gateway does not name pass through to the backend unchanged.
**Used by.** `runvil-harness`: `crates/harness-gateway-client/src/wire/request.rs` (`build_request_body`, the only place the body is shaped, per its `AGENTS.md`), `src/transport.rs`. Indirectly `runvil-workshop`: `crates/workshop/server/src/agents/broker.rs`; `runvil-classroom`: `students/kirill/runner/src/main.rs`, `students/wheeler/host/`.
**Existing Gateway.** Yes (`crates/gateway/app/src/relay.rs`, `crates/gateway/protocol/src/wire.rs`). It also accepts non-streaming requests.
**Test idea.** Send the body `build_request_body` produces for a tool round to the new Gateway with a fake backend and check the backend received the same fields.

### C-4.2 Streaming reply format

**Contract.** A streaming reply is `200` with `Content-Type: text/event-stream` and server-sent events: each event is a `data: <json>` line followed by a blank line, and the stream ends with `data: [DONE]`. Each JSON chunk is an OpenAI chat-completion chunk. The client reads:
- `choices[].index` (required on every choice);
- `choices[].delta.content` (text pieces);
- `choices[].delta.reasoning_content`, `reasoning` or `thinking` (reasoning pieces, kept apart from the answer);
- `choices[].delta.tool_calls[]` with `index`, and in the first piece `id`, `type: "function"`, `function.name`, then `function.arguments` pieces that join into a JSON object;
- `choices[].finish_reason` (`stop`, `tool_calls`, `length`, `content_filter`);
- `model`, and the metadata sections `usage`, `timings` (llama.cpp) and `metrics` (vLLM) on any chunk, usually a final chunk with empty `choices`.
Comment lines (starting `:`) and `event:`, `id:`, `retry:` lines are ignored. A stream that ends without `[DONE]` fails the round.
**Used by.** `runvil-harness`: `crates/harness-gateway-client/src/wire/stream.rs`, `wire/read.rs`, `wire/parse.rs`.
**Existing Gateway.** Yes; it validates and re-serializes each upstream chunk and always appends `data: [DONE]` (`relay.rs`, `relay_sse`). For models with the emulated tool dialect it buffers one round and re-emits synthetic chunks with a final usage and timings chunk.
**Test idea.** Stream a canned upstream reply through the new Gateway into `read_completion_stream` and compare the completion with the direct upstream result.

### C-4.3 Errors before and during a stream

**Contract.** A failure before the stream starts is an ordinary JSON error response with a non-2xx status and the error envelope (C-11.1), never a 200 stream. A failure after the stream started is sent as one `data: {"error":{"message":...,"type":...,"code":...}}` event, after which the stream ends. The client classifies mid-stream errors by words in `error.message` (context length, quota, overloaded, content policy), otherwise as a transport failure.
**Used by.** `runvil-harness`: `crates/harness-gateway-client/src/wire/stream.rs`, `wire/classify.rs` (`make_classify_stream_error`).
**Existing Gateway.** Yes (`relay_sse`). Quirk: after the error event the existing Gateway still sends `data: [DONE]`; the client fails on the error event first, so this is harmless.
**Test idea.** Make the fake backend drop mid-stream and check the client gets an error-code failure, not a hang or a silent truncation.

### C-4.4 HTTP status meanings the client relies on

**Contract.** For a non-2xx answer the client reads the status and up to 2000 characters of the body: 401 or 403 means credentials rejected; 429 means rate limited (or quota spent if the body says quota, billing, insufficient_quota or credit); 503 or 529, or any 5xx whose body says "overloaded", means overloaded; other 5xx is a server error; 400 or 413 whose body names a context limit means context overflow; 400 whose body names a content policy means refused; anything else is rejected.
**Used by.** `runvil-harness`: `crates/harness-gateway-client/src/wire/classify.rs`, `src/catalog.rs`.
**Existing Gateway.** Partly. Statuses match (C-11.2). Quirk: when a backend refuses, the existing Gateway's message is only `upstream returned <status>` without the backend's text, so the client cannot tell context overflow, quota or refusal apart *(guess from `crates/gateway/protocol/src/error.rs`)*; see Open questions.
**Test idea.** Make the fake backend answer 400 "maximum context length exceeded" and check the client reports context overflow.

### C-4.5 Timing and size limits the client applies

**Contract.** The Gateway must deliver response headers, and then each next body chunk, within 120 s of the previous one (a long stream that keeps arriving is never cut off), and keep a reply under 16 MiB. The client sends no `X-Runvil-Client` header.
**Used by.** `runvil-harness`: `crates/harness-gateway-client/src/transport.rs` (`DEFAULT_RECEIVE_TIMEOUT`, `DEFAULT_MAX_RESPONSE_BYTES`), `src/broker.rs`.
**Existing Gateway.** Yes. During a long local prompt evaluation the Gateway forwards nothing until the backend's first chunk *(guess)*.
**Test idea.** Use a fake backend that pauses 100 s before its first chunk and check the round still completes.

---

## 5. Model list

### C-5.1 `GET /v1/models` shape

**Contract.** `GET /v1/models` (authenticated) answers `200` with `{"object":"list","data":[...]}`. Each entry has `id` (string, unique, no control characters) and `object: "model"`. Inference entries also carry `kind` (`chat`, `embedding`, `classifier`, `speech`, `transcription`, `image`, `video`), `description` (string), `context` (integer > 0, tokens), `thinking` (`never`, `always` or `switchable`) and capability fields flattened into the entry (`max_output`, `default_temperature`, `images`, `parallel_tool_calls`, `effort_levels`, `default_effort`, `adaptive_thinking`, `voices`, `provider`). Speech-to-text entries carry only `id`, `object`, and `kind: "transcription"`. The list holds only models that can answer now.
**Used by.** `runvil-harness`: `crates/harness-gateway-client/src/catalog.rs` (`fetch_model_catalog`: reads `id`, `description`, `context`, `thinking`, `provider`). `runvil-workshop`: `crates/workshop/gateway/src/client.rs` (`list_models`), `crates/workshop/gateway/src/refresh.rs` (reads `data`), `crates/workshop/protocol/src/catalog.rs` (`is_chat_capable`), `crates/workshop/server/src/agents/relay.rs` (relays the body to the page), `crates/workshop/ui/src/services/protocol.ts` (`id`, `description`). Also the discovery proof (C-1.4).
**Existing Gateway.** Yes (`crates/gateway/app/src/models.rs`, `crates/gateway-api-types/src/metadata.rs`).
**Test idea.** Configure one chat model and one speech model, fetch the list, and run it through `fetch_model_catalog` and `is_chat_capable`.

### C-5.2 Rules the callers apply to the list

**Contract.**
- An entry with `context` must also have `thinking`, or the Harness client rejects the whole list. An entry without `context` is skipped (that is how speech entries pass).
- `context: 0` rejects the whole list.
- Two entries with the same `id` reject the whole list.
- Workshop treats an entry as a chat model when it has a non-empty `id` and either no `kind` or `kind: "chat"`; it shows the model picker only when at least one exists.
- The list body must stay at or under 16 MiB (Harness client) and at or under 64 KiB for the discovery proof (C-2.2).
**Used by.** `runvil-harness`: `crates/harness-gateway-client/src/catalog.rs`, `crates/runvil-internal/types/src/models.rs` (`ModelCatalog::new`, `ModelId`). `runvil-workshop`: `crates/workshop/protocol/src/catalog.rs`.
**Existing Gateway.** Yes; every inference entry has `context` and `thinking`.
**Test idea.** Check every entry of the new Gateway's list passes `fetch_model_catalog`.

### C-5.3 Workshop's chat needs at least 32,768 tokens of context

**Contract.** Workshop's chat agent declares `min_context: 32768`: it does not accept a chat model whose `context` in the model list (C-5.1) is below 32,768 tokens. A model the Gateway offers for Workshop's chat must therefore report a `context` of at least 32,768 (the owner's decision, D-122; SPEC S-11.4).
**Used by.** `runvil-workshop`: `crates/workshop/agents/agents/chat.md` (`min_context: 32768`).
**Existing Gateway.** Not checked here.
**Test idea.** Download a small model with no settings of its own, load it, and check its `context` in `GET /v1/models` is 32,768 (or the model's own smaller limit, with the note of SPEC S-11.4).

---

## 6. Web search

### C-6.1 `POST /v1/tools/web_search`

**Contract.** Authenticated `POST /v1/tools/web_search` with JSON body `query` (required) and optional `count` (number), `freshness` (`pd`, `pw`, `pm`, `py` or `YYYY-MM-DDtoYYYY-MM-DD`), `country`, `search_lang`, `safesearch` (`off`, `moderate`, `strict`), `include_domains` and `exclude_domains` (arrays of bare hostnames). Absent options are left out of the body and the Gateway applies its configured defaults. The answer is `200` with `{"query": <the trimmed query>, "results": [{ "title", "url", "description", "age"?, "site_name"?, "extra_snippets": [...] }]}`; `query`, `results` and each `url` are required, others default; unknown fields are ignored by the client. The whole exchange must finish within 30 s and the body must be at most 256 KiB.
**Used by.** `runvil-harness`: `crates/harness-gateway-client/src/search.rs` (`GatewaySearch`), `crates/plugin-web/src/provider.rs` (the query vocabulary). `runvil-workshop`: `crates/workshop/server/src/agents/search.rs`.
**Existing Gateway.** Yes, Brave Search behind it (`crates/gateway/app/src/web_search.rs`, `crates/gateway/web-search/`). Its request type rejects unknown fields.
**Test idea.** Run `GatewaySearch` against the new Gateway with a fake search backend and compare results.

### C-6.2 Web search errors

**Contract.** With no `[tools.web_search]` configured the route answers 404 with code `not_found`. A bad query (empty after trimming, over 512 characters, bad freshness, safesearch, country, language or domain) answers 400 `malformed_request` with a message starting `web_search: `. Provider failures use the upstream error codes (C-11.2). The client turns any non-2xx into a backend error carrying the status and body.
**Used by.** `runvil-harness`: `crates/harness-gateway-client/src/search.rs`. `runvil-docs`: `src/gateway/11-serving-and-observing.md`.
**Existing Gateway.** Yes.
**Test idea.** Search with `query: "   "` and expect 400 and the client's backend error.

---

## 7. Profiles, status and progress

Workshop's model menu shows the Gateway's profiles and switches between them; its status bar shows the Gateway's progress.

### C-7.1 `GET /admin/profiles`

**Contract.** Authenticated, reachable from any admitted peer. Answers `200` with `{"profiles": ["<name>", ...]}`, every defined profile in configuration order.
**Used by.** `runvil-workshop`: `crates/workshop/gateway/src/client.rs` (`list_profiles`, 30 s timeout), `crates/workshop/gateway/src/refresh.rs`.
**Existing Gateway.** Yes (`crates/gateway/app/src/admin/open/profiles.rs`).
**Test idea.** Define two profiles and compare the answer.

### C-7.2 `GET /admin/status`

**Contract.** Authenticated, reachable from any admitted peer. Answers `200` with a JSON object containing at least `profile` (the running profile's name, or `null`) and `progress` (`{"busy": bool, "text": string}`, C-7.4). The existing object also has `models`, `loading_models`, `config_generation` (changes on every restart), `supervised`, `model_allowlist`, `local_children`, `vram_gb`, `queue` (`active` with `name` and `started_at`, `pending` with `name` and `queued_at`), `endpoints` (`path`, `name`, `ready`, `provisioning`) and `speech`; the Settings page reads these (C-8.1).
**Used by.** `runvil-workshop`: `crates/workshop/gateway/src/client.rs` (`profile_status`), `crates/workshop/gateway/src/refresh.rs` (reads `profile`), `crates/workshop/server/src/workshop_socket-menu.rs` (`served_profile`, polls after a restart), `crates/workshop/gateway/src/progress-wire.rs` (`progress`). `runvil-gateway`: `crates/gateway/config-ui/ui/src/` (Settings page).
**Existing Gateway.** Yes (`crates/gateway/app/src/admin/open/status.rs`).
**Test idea.** Boot with profile `a` and check `profile == "a"`; boot with no profile and check `null`.

### C-7.3 `POST /admin/switch-profile`

**Contract.** Authenticated, reachable from any admitted peer. Body `{"name": "<profile>"}` or `{"name": null}` (no profile). A defined name is saved to the sibling state file (C-12.2) and `null` deletes that file; the reply is `200` with `{"profile": <saved name or null>, "restart_required": <bool>}`, where `restart_required` is true when the selection differs from the running profile. A malformed name answers 400 `switch_failed`; an undefined name answers 404 `profile_not_found` with a message listing the defined profiles; refusals change nothing and carry the error envelope (Workshop shows `error.message`). When `restart_required` is true and the Gateway is a local sidecar, Workshop posts `/shutdown`, its supervisor relaunches the Gateway with no arguments, and Workshop polls `/admin/status` until a new instance reports the selected profile; so a bare restart must serve the saved selection.
**Used by.** `runvil-workshop`: `crates/workshop/gateway/src/client.rs` (`switch_profile`), `crates/workshop/gateway/src/client/events.rs` (`SwitchProfileBody`), `crates/workshop/server/src/workshop_socket-menu.rs`. `runvil-gateway`: Settings page profile switcher. `runvil-docs`: `src/gateway/07-profiles.md`.
**Existing Gateway.** Yes (`crates/gateway/app/src/admin/open/profiles.rs`).
**Test idea.** Switch to another profile, check `restart_required: true`, restart with no arguments, check `/admin/status` reports the new profile.

### C-7.4 `GET /admin/progress` event stream

**Contract.** Authenticated, reachable from any admitted peer. Answers `200`, `Content-Type: text/event-stream`, and never ends on its own (it ends when the Gateway shuts down). The first event is the current snapshot, then one event per change, each a `data: <json>` block ended by a blank line, where the JSON is exactly `{"busy": <bool>, "text": "<string>"}` (both fields required; extra fields allowed). `text` is user-visible and never holds a key. Comment lines (`: heartbeat`) keep idle connections open (existing cadence 15 s). One event block is at most 1 MiB. Workshop bounds only the wait for headers (30 s).
**Used by.** `runvil-workshop`: `crates/workshop/gateway/src/client.rs` (`subscribe_progress`), `client/progress_stream.rs`, `progress-wire.rs` and its golden test `progress-wire-tests.rs`, `progress.rs`. `runvil-gateway`: Settings page.
**Existing Gateway.** Yes (`crates/gateway/app/src/admin/open/progress.rs`, `crates/gateway-api-types/src/progress.rs`).
**Test idea.** Subscribe, start a fake download, and check the first event arrives at once and later events decode with Workshop's golden test.

---

## 8. Settings page and admin surface

Workshop embeds the Gateway's Settings page as a panel and proxies its calls, so the page and the admin routes it calls are part of the contract.

### C-8.1 The Settings page at `/config/`

**Contract.** `GET /config/` serves an HTML page titled `Runvil Gateway Config`; `GET /config` redirects to `/config/`. The page loads its assets by **relative** paths (`app.js`, `app.css`, `icons/runvil-icon.png`, `icons/runvil-icon@2x.png`), because Workshop serves the same files under `/gateway/config/`. It is reachable only from loopback peers (403 otherwise). Loopback callers with no key are admitted under loopback trust (C-10.2); the installer smoke test fetches it with plain `curl`.
**Used by.** `runvil`: `.github/installers/cell.sh` (checks the title), `runvil-gateway`: `.github/workflows/gateway-release-test.yml` (fetches `/config/`). `runvil-workshop`: `crates/workshop/server/src/routes/gateway_config.rs` (proxies `/config/` and `/config/{path}` with `Cache-Control: no-cache`), `crates/workshop/ui/src/parts/gateway/gateway-config-panel.ts`.
**Existing Gateway.** Yes (`crates/gateway/config-ui/`).
**Test idea.** `curl http://127.0.0.1:<port>/config/` and check the title and that every asset URL in it is relative.

### C-8.2 Panel mode and the postMessage bridge

**Contract.** Workshop loads the page in an iframe at `/gateway/config/?mode=panel&bridge=<workshop origin>`. In panel mode the page holds no key and makes every Gateway call by `postMessage` to the parent, targeted at the `bridge` origin only (which must be a loopback `http(s)` origin; otherwise the page stays inert). Messages:
- page to Workshop: `{type:"rv-bridge-ready"}`; `{type:"rv-api", id, method, path, body}` (`body` a string or null); `{type:"rv-action", action}` with `apply`, `revert` or `download-started`;
- Workshop to page: `{type:"rv-context", theme, route}` (Workshop sends `theme: "dark"`, `route: "#/local"`); `{type:"rv-api-result", id, status, body, contentType}`.
In panel mode the page never subscribes to `/admin/progress` (Workshop refuses to forward it) and shows no progress of its own.
**Used by.** `runvil-workshop`: `crates/workshop/ui/src/parts/gateway/gateway-config-panel.ts`, `gateway-config-bridge.ts`, `crates/workshop/ui/src/services/gateway-config-api.ts`, test `crates/workshop/ui/test/gateway-config-bridge.mjs`.
**Existing Gateway.** Yes (`crates/gateway/config-ui/ui/src/services/panel-bridge.ts`, `main.ts`).
**Test idea.** Load the page in a test window with `?mode=panel&bridge=http://127.0.0.1:1`, answer `rv-api` messages from a fake, and check no network request leaves the frame.

### C-8.3 The Settings URL and the `/auth` hand-off

**Contract.** The Settings URL is `http://127.0.0.1:<port>/auth?key=<api key>`. `GET /auth?key=` checks the key, sets an HttpOnly, `SameSite=Lax` cookie that proves the key without containing it, and redirects to `/config/`, so the key does not stay in the browser history. The cookie is accepted in place of the bearer header, but only on requests whose `Sec-Fetch-Site` shows they come from the page itself. The tray's Settings item, `--browser`, `--print-url` and the second-launch hand-off (C-3.5) all use this URL.
**Used by.** `runvil`: `.github/installers/cell.sh` (greps the URL). `runvil-docs`: `src/gateway/01-install-and-run.md`, `10-config-ui.md`. `runvil-gateway`: Settings page.
**Existing Gateway.** Yes (`crates/gateway/app/src/admin/walled/handoff.rs`, `auth/primitives.rs`).
**Test idea.** Open the URL with a cookie jar, follow the redirect, and call `/admin/status` with only the cookie and `Sec-Fetch-Site: same-origin`.

### C-8.4 What Workshop's proxy forwards

**Contract.** Workshop forwards, with the bearer key attached and the status, `Content-Type` and body relayed byte for byte: any method on any path under `/admin/` except `GET /admin/progress`; `GET /v1/cache`; `DELETE /v1/cache/<64 hex digits>`. Paths with `.` or `..` segments or backslashes are refused. It also answers `GET /gateway/origin` with `{"origin": "<gateway base URL>"}`. Only the response header phase is time-bounded (30 s), so a long apply or download may run for minutes. An `/admin/` path the Gateway does not serve gets the Gateway's own 404 or 405.
**Used by.** `runvil-workshop`: `crates/workshop/server/src/routes/gateway_config.rs`, `crates/workshop/gateway/src/client.rs` (`forward`). `runvil`: `.github/installers/cell.sh` (checks `/gateway/origin` equals the discovery file's origin).
**Existing Gateway.** Yes.
**Test idea.** Through Workshop's proxy, call every admin route the Settings page uses and compare with direct calls.

### C-8.5 Admin routes the Settings page calls

**Contract.** Whatever page the new Gateway serves at `/config/`, Workshop forwards its calls under `/admin/`. The existing page calls these routes (loopback-only unless noted), each answering JSON or the error envelope:

| Route | Purpose |
|---|---|
| `GET /admin/status`, `GET /admin/profiles`, `POST /admin/switch-profile` | See C-7 (any admitted peer) |
| `GET /admin/progress` | Progress stream (not in panel mode; any admitted peer) |
| `POST /admin/queue/cancel`, `POST /admin/queue/cancel-pending` | Cancel the running or waiting queue commands (any admitted peer) |
| `GET /admin/config`, `PUT /admin/config` | Read the configuration as JSON with secrets shown as `***`; stage an edit to `gateway.toml.next` |
| `GET /admin/config-pending`, `GET /admin/config-dirty` | Read staged edits and the saved profile selection; cheap dirty check |
| `POST /admin/config-apply`, `POST /admin/config-revert` | Apply staged edits (reports `restart_required`); delete staged edits |
| `GET /admin/env`, `PUT /admin/env` | Read the sibling `.env` with plain values; stage `.env.next` |
| `GET /admin/system` | CPU, RAM, cache drive, first NVIDIA GPU |
| `GET /admin/cloud-models`, `POST /admin/cloud-models/refresh` | The cloud provider model sheet (C-14.1) |
| `GET /admin/hf/search`, `GET /admin/hf/model/{owner}/{name}`, `GET /admin/hf/model/{owner}/{name}/readme` | Hugging Face search and model pages |
| `GET /admin/model-info` | A GGUF file's header summary (local builds) |
| `GET /admin/orphans` | Cached files no model references (local builds) |
| `GET /admin/chat-templates` | Chat template families and decisions (local builds) |
| `POST /admin/reveal` | Open the file manager at a file inside the cache |
| `GET /v1/cache`, `DELETE /v1/cache/{sha256}` | List and delete cached files (any admitted peer) |

**Used by.** `runvil-gateway`: `crates/gateway/config-ui/ui/src/services/gateway-api.ts`, `hf-api.ts`, pages under `src/pages/`. `runvil-workshop`: `crates/workshop/server/src/routes/gateway_config.rs` (forwards them), `crates/workshop/ui/test/gateway-config-bridge.mjs` (uses `/admin/status`, `/admin/system`). `runvil-docs`: `src/gateway/09-editing-configuration.md`, `10-config-ui.md`, `11-serving-and-observing.md`.
**Existing Gateway.** Yes (`crates/gateway/app/src/admin/`). Whether the new Gateway must keep each of these depends on which Settings page it ships; see Open questions.
**Test idea.** For each route the new page calls, a request through Workshop's proxy returns the same status as a direct call.

---

## 9. Live transcription (Workshop dictation)

Workshop's microphone dictation streams audio to the Gateway through Workshop's own server. The browser never talks to the Gateway directly.

### C-9.1 `GET /v1/realtime?intent=transcription` (WebSocket)

**Contract.** An authenticated WebSocket upgrade at `/v1/realtime?intent=transcription` (`ws://`, or `wss://` for an `https` base URL), with `Authorization: Bearer <key>` on the upgrade request (omitted when the key is empty). Workshop opens it from its server, relays frames in both directions without reading them, never forwards browser query parameters or policy headers, and bounds the handshake at 30 s. The protocol follows OpenAI's Realtime transcription protocol.
**Used by.** `runvil-workshop`: `crates/workshop/gateway/src/client/socket.rs` (`connect_realtime`), `crates/workshop/server/src/routes/realtime.rs`, `realtime-origin.rs`.
**Existing Gateway.** Yes (`crates/gateway/stt/api/src/realtime/route.rs`), when built with speech and with speech models configured.
**Test idea.** Open the socket with the key and expect `session.created` as the first event.

### C-9.2 Client events Workshop sends

**Contract.** After `session.created`, Workshop sends `session.update` with `session: {type: "transcription", audio: {input: {format: {type: "audio/pcm", rate: 24000}, noise_reduction: null, transcription: {model: "realtime-transcribe", prompt: <string>}, turn_detection: null}}, include: ["item.input_audio_transcription.hypothesis"]}` and an `event_id`. It then sends `input_audio_buffer.append` (`audio`: Base64 PCM16, 24 kHz, mono), `input_audio_buffer.commit` and `input_audio_buffer.clear`, each with an `event_id`.
**Used by.** `runvil-workshop`: `crates/workshop/ui/src/services/realtime-transcription.ts`, `crates/workshop/ui/pcm-worklet.js`, fixtures `crates/workshop/server/tests/fixtures/realtime/client-events.json`.
**Existing Gateway.** Yes; its own copy of the fixtures is in `crates/gateway/stt/api/tests/fixtures/realtime/`.
**Test idea.** Replay `client-events.json` and `valid-sequences.json` against the new Gateway.

### C-9.3 Server events Workshop accepts, with exact keys

**Contract.** Workshop's decoder drops any server event that has a missing **or an extra** key, so each event must have exactly these keys:
- `session.created`, `session.updated`: `event_id`, `type`, `session`; `session` has exactly `id`, `object: "realtime.transcription_session"`, `type: "transcription"`, `audio: {input: {format: {type: "audio/pcm", rate: 24000}, noise_reduction: null, transcription: {model: "realtime-transcribe", prompt}, turn_detection: null}}`, and `include` that is `[]` or `["item.input_audio_transcription.hypothesis"]`.
- `input_audio_buffer.committed`: `event_id`, `type`, `item_id`, `previous_item_id` (string or null).
- `input_audio_buffer.cleared`: `event_id`, `type`.
- `conversation.item.created`: `event_id`, `type`, `previous_item_id`, `item` = `{id, type: "message", status: "completed", role: "user", content: [{type: "input_audio", transcript: null}]}`.
- `conversation.item.input_audio_transcription.delta`: `event_id`, `type`, `item_id`, `content_index: 0`, `delta`.
- `conversation.item.input_audio_transcription.hypothesis` (only when the session asked for it): `event_id`, `type`, `item_id`, `content_index: 0`, `revision` (integer ≥ 0), `transcript`, `finalized`, `agreed`, `tentative`, `audio_start_ms`, `audio_end_ms` (integers, start ≤ end), with `transcript == finalized + agreed + tentative`.
- `conversation.item.input_audio_transcription.completed`: `event_id`, `type`, `item_id`, `content_index: 0`, `transcript`, `usage: {type: "duration", seconds}`.
- `conversation.item.input_audio_transcription.failed`: `event_id`, `type`, `item_id`, `content_index: 0`, `error`.
- `error`: `event_id`, `type`, `error` = `{type, code, message}` plus optional `param` and `event_id`. Codes Workshop handles specially: `too_much_unfinalized_audio`, `precommit_transcription_failed`.
**Used by.** `runvil-workshop`: `crates/workshop/ui/src/services/realtime-event-decoder.ts`, `crates/workshop/ui/src/parts/take/take-registry-events.ts`, fixtures `crates/workshop/server/tests/fixtures/realtime/server-events.json`, `effective-sessions.json`, `valid-sequences.json`, `invalid-sequences.json`; replay snapshots `crates/workshop/ui/test/fixtures/replay/`.
**Existing Gateway.** Yes (`crates/gateway/stt/api/src/realtime/wire/`). `crates/gateway/README.md` describes the hypothesis event as an opt-in extension.
**Test idea.** Feed every server event the new Gateway emits during a fixture replay through Workshop's decoder and require none to be dropped.

---

## 10. Authentication and keys

### C-10.1 One shared bearer key

**Contract.** Every route except `/health` (and the `/auth` hand-off, which takes the key as `?key=`) is authenticated by `Authorization: Bearer <key>`, where the key is the configuration's `[server] api_key` and is the same value written to `gateway.json`. The comparison is constant-time. A missing or wrong key, when no other rule admits the caller, answers 401 with code `unauthorized`. Callers never log the key.
**Used by.** All callers: `runvil-workshop` (`crates/workshop/gateway/src/client.rs`, discovery crate), `runvil-harness` (`crates/harness-gateway-client/src/transport.rs`, `catalog.rs`, `search.rs`), `runvil-classroom` hosts.
**Existing Gateway.** Yes (`crates/gateway/app/src/auth.rs`).
**Test idea.** Call `/v1/models` from a non-loopback peer without a key (401), with the wrong key (401), with the key (200).

### C-10.2 Loopback trust (keyless local callers)

**Contract.** With `[server] trust_loopback = true` (the default, and what the generated configuration writes), a request is admitted without a key when the peer is loopback, the request has **no** `Authorization` header at all, and its `Sec-Fetch-Site` header is absent, `same-origin` or `none`. With `trust_loopback = false` every caller needs the key.
**Used by.** `runvil-harness`: `crates/harness-gateway-client/src/transport.rs` (`keyless`, `from_env` builds a keyless client for a loopback URL with no key), `config.rs` (`is_loopback`). `runvil`: `.github/installers/cell.sh` (fetches `/config/` with no key). `runvil-docs`: `src/gateway/01-install-and-run.md`, `02-configuration-file.md`.
**Existing Gateway.** Yes (`auth.rs`, `auth/primitives.rs`).
**Test idea.** From loopback with no header expect 200; with `Sec-Fetch-Site: cross-site` expect 401.

### C-10.3 A wrong key is refused even from loopback

**Contract.** A request that presents a bearer key that does not match is refused with 401 even from loopback with `trust_loopback = true`. The discovery proof depends on this to detect a stale key (C-1.4).
**Used by.** `runvil-workshop`: `CONTRACT.md` ("KeyRejected"), `crates/workshop/gateway-discovery/src/validated.rs`.
**Existing Gateway.** Yes (`auth.rs`, rule 3).
**Test idea.** From loopback send `Authorization: Bearer wrong` to `/v1/models` and expect 401.

### C-10.4 Loopback-only routes

**Contract.** Routes that read secrets, write files or start processes refuse a non-loopback peer with 403 before checking the key: `/shutdown`, `/config` and `/config/*`, `/auth`, `/admin/config*`, `/admin/env`, `/admin/system`, `/admin/hf/*`, `/admin/cloud-models*`, `/admin/reveal`, `/admin/restart`, `/admin/orphans`, `/admin/model-info`, `/admin/chat-templates`. The other routes are reachable from any peer the listener admits, with the key.
**Used by.** `runvil-workshop`: `crates/workshop/desktop/src/quit.rs` (a LAN Gateway gets no shutdown request), `crates/workshop/server/src/routes/gateway_config.rs`. `runvil-docs`: `src/gateway/11-serving-and-observing.md`.
**Existing Gateway.** Yes (`crates/gateway/app/src/registry.rs`, tiers `Open` and `Walled`; `crates/shared-loopback/src/peer.rs`).
**Test idea.** Bind to a LAN address and call each route from another machine with the key: loopback-only routes answer 403.

---

## 11. Errors

### C-11.1 The error envelope

**Contract.** Every failure response is JSON `{"error": {"message": "<one line>", "type": "<type>", "code": "<code>"}}` with a stable HTTP status. `type` is `authentication_error`, `invalid_request_error`, `rate_limit_error` or `server_error`. Wall refusals (403 from C-1.5 and C-10.4) have no envelope.
**Used by.** `runvil-workshop`: `crates/workshop/server/src/workshop_socket-menu.rs` (`switch_refusal` reads `error.message`). `runvil-harness`: `crates/harness-gateway-client/src/wire/stream.rs` (mid-stream `error.message`), `wire/classify.rs` (body text). `runvil-docs`: `src/gateway/11-serving-and-observing.md`.
**Existing Gateway.** Yes (`crates/gateway/app/src/error.rs`, `error/classify.rs`, `crates/gateway/protocol/src/error.rs`).
**Test idea.** Trigger each documented error and validate the envelope shape.

### C-11.2 Status and code table

**Contract.** The existing statuses and codes, which callers branch on by status:

| Status | Code |
|---|---|
| 400 | `malformed_request`, `kind_mismatch`, `invalid_voice`, `switch_failed`, `model_unavailable`, `config_path_unavailable` |
| 401 | `unauthorized` |
| 404 | `model_not_found`, `profile_not_found`, `not_found` (web search not configured), `reveal_path_not_found`, `cache_entry_not_found` |
| 409 | `restart_unavailable` |
| 422 | `config_write_rejected`, `model_info_error` |
| 429 | `queue_rejected`, `upstream_rate_limited` |
| 4xx (backend's own) | `upstream_client_error` (backend's client error status passed through) |
| 500 | `blocking_task_failed`, `config_write_error`, `apply_reload_failed`, `pending_config_error`, `env_file_error`, `reveal_error`, `cache_error` |
| 502 | `upstream_transport`, `upstream_connect`, `upstream_protocol`, `upstream_error` (backend 5xx), `cloud_models_body_too_large`, `cloud_models_schema_version`, `cloud_models_unavailable` |
| 503 | `queue_full`, `upstream_unavailable`, `model_provisioning`, `model_loading`, `command_cancelled`, `partial_start`, `apply_cancelled`, `cloud_models_loading` |

**Used by.** `runvil-harness`: `crates/harness-gateway-client/src/wire/classify.rs` (by status). `runvil-docs`: `src/gateway/11-serving-and-observing.md`.
**Existing Gateway.** Yes.
**Test idea.** Table-driven test: one request per row, check status and code.

### C-11.3 A model that is not ready yet

**Contract.** A request naming a configured model that is still starting answers 503 `model_loading` with a `Retry-After` header (existing value: `5`, in seconds); a configured model still being downloaded answers 503 `model_provisioning` naming the running command; an unknown model answers 404 `model_not_found`. A request to a model of the wrong kind answers 400 `kind_mismatch`.
**Used by.** `runvil-harness`: `crates/harness-gateway-client/src/wire/classify.rs` (503 is "overloaded"). `runvil-docs`: `src/gateway/01-install-and-run.md`, `07-profiles.md`.
**Existing Gateway.** Yes (`crates/gateway/app/src/relay.rs`, `resolve_routed_model`). Quirk: the guide says a downloading model answers `model_loading`; the code answers `model_provisioning` without `Retry-After`.
**Test idea.** Request a model during its download and during its start; check the two codes.

---

## 12. Files the Gateway reads or writes that others depend on

### C-12.1 Where the configuration is found, and the first-run default

**Contract.** The Gateway uses the first configuration it finds: `--config <PATH>`; the `RUNVIL_GATEWAY_CONFIG` environment variable if it names an existing file; `gateway.toml` beside the executable; `gateway.toml` in the working directory; `<home>/.runvil/gateway.toml`. If none exists it writes a default to `<home>/.runvil/gateway.toml` without overwriting anything: bind `127.0.0.1:0` (any free loopback port), a fresh random key, `trust_loopback = true`, the recommended speech models unless the installer declined them (C-3.11), and one profile named `default` selected through the state file (C-12.2). The configuration file begins with `config-version = 0`.
**Used by.** `runvil-workshop`: relies on this for a bare launch (C-3.2); `.github/fixtures/workshop-package-smoke/` in `runvil-gateway` shows the expected clean-machine configuration. `runvil`: `.github/installers/cell.sh` (a `--print-url` start from a directory with no configuration must work). `runvil-docs`: `src/gateway/01-install-and-run.md`, `02-configuration-file.md`.
**Existing Gateway.** Yes (`crates/gateway/app/src/boot.rs`, `cli.rs`).
**Test idea.** First-run in an empty temporary home; check the generated file, a working key, and `127.0.0.1` binding.

### C-12.2 The saved profile selection `gateway.state.toml`

**Contract.** The selected profile is kept beside the configuration in `<config stem>.state.toml` (for `gateway.toml`, `gateway.state.toml`) with one key, `active_profile = "<name>"`. An absent file means "no profile". At start the profile comes from `--profile`, then `RUNVIL_PROFILE`, then this file; the flag and the variable never write the file. A file naming a profile that no longer exists logs a warning and boots with no profile.
**Used by.** `runvil-workshop`: depends on it for profile switches across restarts (C-7.3). `runvil-gateway`: `.github/fixtures/workshop-package-smoke/gateway.state.toml`. `runvil-docs`: `src/gateway/07-profiles.md`.
**Existing Gateway.** Yes (`crates/gateway/config/src/`).
**Test idea.** Switch profiles, restart with no arguments, check the profile; delete the file and check "no profile".

### C-12.3 Configuration format readable by existing installs

**Contract.** An existing `gateway.toml` written by the existing Gateway (sections `[server]`, `[local]`, `[tools]`, `[stt]`, `[[dominion]]`, `[[endpoint]]`, `[[model]]`, `[[local_model]]`, `[[stt_model]]`, `[[profile]]`; `${VAR}` references resolved from the environment and a sibling `.env` file) keeps working, so a user who upgrades Workshop keeps their models, keys and profiles. *(Whether the new Gateway must read this format is an owner decision; see Open questions.)*
**Used by.** Every existing install (`<home>/.runvil/gateway.toml`). `runvil-docs`: `src/gateway/02` to `09`. `runvil-gateway`: `gateway.local.example.toml`.
**Existing Gateway.** Yes (`crates/gateway/config/`).
**Test idea.** Load `gateway.local.example.toml` and the smoke fixture and check the same models and profiles appear in `/v1/models` and `/admin/profiles`.

### C-12.4 The model cache directory

**Contract.** Downloaded files live under the cache root, `<home>/.runvil` by default (`[local] cache_dir`), with models under `<home>/.runvil/models`. Installers check that installation downloads nothing there. The Windows uninstaller deletes the whole state directory if the user ticks "delete app data".
**Used by.** `runvil`: `.github/installers/cell.sh` (checks `<profile>/models` is empty after install). `runvil-workshop`: `crates/workshop/desktop/installer.nsi`.
**Existing Gateway.** Yes.
**Test idea.** Install, then check `models/` is empty until a profile with a local model is served.

### C-12.5 The log file

**Contract.** The Gateway logs to `<home>/.runvil/logs/gateway.log` from the start of serving, before it loads its configuration, so a configuration failure is recorded there; the location is not configurable. The same stream goes to standard output. Each start rotates the previous log to `gateway.log.1` and keeps a bounded number of older logs. Keys and authorization headers are masked before writing. `RUST_LOG` controls verbosity.
**Used by.** `runvil-workshop`: `CONTRACT.md` ("The log path"), `crates/workshop/gateway-discovery/src/paths.rs` (`gateway_log_path`), `crates/workshop/desktop/src/gateway/supervisor/launch.rs` (names it in errors). `runvil-docs`: `src/gateway/01-install-and-run.md`.
**Existing Gateway.** Yes (`crates/gateway/app/src/main.rs`, `crates/gateway/logging/`).
**Test idea.** Start with a broken configuration and check the reason appears in `gateway.log`.

---

## 13. Releases and versioning

### C-13.1 Release tags and assets

**Contract.** Releases are published on GitHub in `cppalliance/runvil-gateway` with tags `gateway-v<major>.<minor>.<patch>`. Each release has, as made by cargo-dist: `sha256.sum` (one line of sha256 and asset name per file); `dist-manifest.json` (naming each archive's target triple, checksum and the executable inside); and one archive per target: `gateway-x86_64-pc-windows-msvc.zip`, `gateway-aarch64-apple-darwin.tar.xz`, `gateway-x86_64-apple-darwin.tar.xz`, `gateway-x86_64-unknown-linux-gnu.tar.xz`, `gateway-aarch64-unknown-linux-gnu.tar.xz`. Each archive contains the executable `runvil-gateway` (`.exe` on Windows). Optional `openapi.yaml` or `asyncapi.yaml` assets are copied if present.
**Used by.** `runvil-workshop`: `gateway-pin/pin.json`, `gateway-pin/README.md`, `tools/bump-gateway.mjs`, `tools/gateway-pin.mjs` (`DEFAULT_RELEASE_REPOSITORY`, `TARGETS`), `tools/fetch-gateway-sidecar.mjs`, `tools/gateway-archive.mjs`. `runvil`: `crates/build-installer/src/main/gateway.rs`, `.github/workflows/installers.yml`.
**Existing Gateway.** Yes (`dist-workspace.toml`, `.github/workflows/gateway-v-release.yml`); latest release `gateway-v0.3.1` (2026-11-12).
**Test idea.** Dry-run `node tools/bump-gateway.mjs <tag> --repo <new repo> --dry-run` in a Workshop checkout against a test release.

### C-13.2 `--version` matches the release

**Contract.** `runvil-gateway --version` prints `runvil-gateway <version>` where `<version>` equals the release tag's version; the macOS bundle's `CFBundleShortVersionString` is filled from it.
**Used by.** `runvil`: `crates/build-installer/README.md` (refuses a Gateway whose `--version` is not the pinned version), `.github/installers/cell.sh`. `runvil-gateway`: `.github/workflows/gateway-release-test.yml`.
**Existing Gateway.** Yes (clap `version`).
**Test idea.** Compare `--version` output with the workspace version in CI.

### C-13.3 Version in the discovery file and the minimum Workshop accepts

**Contract.** `gateway.json`'s `version` is `major.minor.patch` (a leading `v` and a `-` or `+` suffix are tolerated). Workshop compares it, as numbers, with the pin's `min_gateway` (today `0.3.1`) and shows a status-bar warning when the Gateway is older or the version cannot be read. So the new Gateway's version must be read as at least the pinned minimum.
**Used by.** `runvil-workshop`: `crates/workshop/gateway/src/version.rs`, `crates/workshop/gateway/build.rs`, `gateway-pin/pin.json`.
**Existing Gateway.** Yes (writes its crate version).
**Test idea.** Run Workshop's `VersionCheck::compare` on the new Gateway's `version` against `0.3.1`.

---

## 14. Connections to other Runvil repositories at run time

### C-14.1 The cloud provider model sheet

**Contract.** The Gateway downloads `https://github.com/cppalliance/runvil-cloud-providers/releases/download/models/cloud-provider-models.json` (an anonymous GET; overridable by `RUNVIL_MODELS_SHEET_URL`), keeps a copy on disk named `cloud-provider-models.json`, and accepts only `schema_version` 1. The sheet's shape is defined twice, once in each repository, kept equal by the rule: new fields are additive with defaults; a removal, rename or type change raises the schema version. Errors map to `cloud_models_loading`, `cloud_models_body_too_large`, `cloud_models_schema_version`, `cloud_models_unavailable` (C-11.2).
**Used by.** `runvil-cloud-providers`: publishes the sheet (`.github/workflows/models.yml`, `crates/gateway-cloud-providers/src/sheet-types.rs`, `README.md`). `runvil-gateway`: `crates/gateway/app/src/boot.rs` (`DEFAULT_SHEET_URL`), `crates/gateway/app/src/admin/walled/cloud_models.rs`, `crates/gateway-api-types/` (its copy of the types and `sheet.schema.json`).
**Existing Gateway.** Yes.
**Test idea.** Load a saved copy of the published sheet and check `/admin/cloud-models` answers; feed `schema_version: 2` and expect `cloud_models_schema_version`.

### C-14.2 The sheet schema file the publisher checks against

**Contract.** `runvil-cloud-providers` CI downloads `crates/gateway-api-types/sheet.schema.json` from `cppalliance/runvil-gateway` at a pinned commit and requires its `$defs` to equal its own derived schema. If the new Gateway lives in another repository, this pin must be moved to it, and the new Gateway's schema must keep the same `$defs` for schema version 1.
**Used by.** `runvil-cloud-providers`: `schema/pin.json`, `schema/cross-check.sh`, `crates/gateway-cloud-providers/tests/sheet_schema.rs`.
**Existing Gateway.** Yes (`crates/gateway-api-types/sheet.schema.json`, generated by `BLESS_SCHEMA=1 cargo test -p gateway-api-types --test sheet_schema`).
**Test idea.** Run `schema/cross-check.sh` pointed at the new Gateway's schema file.

---

## 15. Routes of the existing Gateway with no known caller outside it

No Runvil repository other than `runvil-gateway` itself calls these. They are listed so the owner can decide whether the new Gateway keeps them. The Settings-page routes are in C-8.5.

### C-15.1 `POST /v1/embeddings`

**Contract.** OpenAI embeddings: `model` and `input` (one string or a batch), optional `encoding_format` `float` or `base64`; an empty batch is 400. Only `kind = "embedding"` models.
**Used by.** No caller found. `runvil-docs`: `src/gateway/03-remote-models.md`, `11-serving-and-observing.md`.
**Existing Gateway.** Yes (`relay.rs`, `crates/gateway/protocol/src/wire/embedding.rs`).
**Test idea.** Send a batch of two strings with the OpenAI client and check two vectors come back.

### C-15.2 `POST /v1/rerank`

**Contract.** The Jina/Cohere rerank shape: `model`, `query`, `documents`, optional `top_n`; empty query or documents is 400. Only `kind = "classifier"` models.
**Used by.** No caller found. `runvil-docs`: `src/gateway/11-serving-and-observing.md`.
**Existing Gateway.** Yes (`relay.rs`, `crates/gateway/protocol/src/wire/rerank.rs`).
**Test idea.** Rerank three documents and check the order and `top_n`.

### C-15.3 `POST /v1/audio/speech` and `GET /v1/audio/voices`

**Contract.** OpenAI speech synthesis forwarded to a configured speech endpoint; `GET /v1/audio/voices` lists the union of the active profile's voices, sorted, without duplicates; an unknown voice is 400 `invalid_voice`.
**Used by.** No caller found (only `runvil-gateway`'s own `tools/gateway-tts-live.mjs`). `runvil-docs`: `src/gateway/06-speech-synthesis.md`.
**Existing Gateway.** Yes (`crates/gateway/app/src/speech.rs`).
**Test idea.** Request speech from a fake endpoint and check the audio bytes pass through.

### C-15.4 `POST /v1/audio/transcriptions`

**Contract.** OpenAI batch transcription, multipart form with `file`, `model`, `language` (English only), `prompt`, `temperature` and the usual response formats.
**Used by.** No caller found. `runvil-docs`: `src/gateway/05-speech.md`.
**Existing Gateway.** Yes (`crates/gateway/stt/api/src/batch.rs`).
**Test idea.** Post a short WAV and check the transcript.

### C-15.5 `POST /v1/cache`

**Contract.** Downloads one file into the cache by URL with an optional sha256 pin and streams progress events ending in a ready event. (`GET /v1/cache` and `DELETE` are in C-8.5.)
**Used by.** No caller outside the Gateway; Workshop's proxy explicitly refuses it.
**Existing Gateway.** Yes (`crates/gateway/app/src/cache.rs`).
**Test idea.** Download a small file with a pin and check the listing.

### C-15.6 `POST /admin/restart`

**Contract.** Restarts the Gateway under its supervisor (answers 202); 409 `restart_unavailable` when nothing supervises it.
**Used by.** No caller found outside the Gateway (the Settings page shows a restart banner but no button, per `runvil-design` `decisions/gateway.md` section 11).
**Existing Gateway.** Yes (`crates/gateway/app/src/admin/walled/restart.rs`); exit code 75 asks its supervisor for a relaunch.
**Test idea.** Under a bare launch, post `/admin/restart` and check a new instance publishes on the same port.

### C-15.7 Other behavior with no outside caller

**Contract.** The `X-Runvil-Client` request header names the caller for fair queue scheduling (absent means `default`). The `runvil-gateway diagnostics` report is for people, not programs.
**Used by.** No caller sends `X-Runvil-Client`. `runvil-docs`: `src/gateway/08-dominions.md`.
**Existing Gateway.** Yes (`relay.rs`, `crates/gateway/routing/src/queue.rs`).
**Test idea.** Two clients with different headers share a one-slot queue in turns.

---

## 16. Conventions others rely on

### C-16.1 Standard shapes first, extensions opt-in

**Contract.** Each route follows the public standard it is modeled on (OpenAI chat completions, embeddings, models, audio and Realtime transcription; the Jina/Cohere rerank shape). Additions are named inside the standard's namespace, documented beside it, and opt-in (for example the hypothesis event asked for through `session.include`); a client that does not ask never receives them. No extension is removed without a version step. A standard OpenAI client pointed at the Gateway must work unchanged.
**Used by.** `runvil-gateway`: `crates/gateway/README.md` ("The gateway's API principle"), `AGENTS.md`. `runvil-workshop`: `crates/workshop/ui/src/services/realtime-transcription.ts` (asks for the hypothesis event). `runvil-harness`: the Harness client speaks plain OpenAI chat completions.
**Existing Gateway.** Yes.
**Test idea.** Run the official OpenAI client against chat, embeddings and models.

### C-16.2 Field names stay stable; unknown fields tolerated where callers say so

**Contract.** Readers tolerate unknown fields in `gateway.json`, `/v1/models` entries, the web search reply, and progress events, so the Gateway may add fields there. They do **not** tolerate extra keys in the Realtime server events (C-9.3). No field may be renamed or removed in any shape in this file.
**Used by.** `runvil-workshop`: `CONTRACT.md` ("Unknown fields"), `crates/workshop/gateway/src/progress-wire.rs`, `crates/workshop/ui/src/services/realtime-event-decoder.ts`. `runvil-harness`: `crates/harness-gateway-client/src/catalog.rs`, `search.rs`.
**Existing Gateway.** Yes.
**Test idea.** Golden-JSON tests for each shape, copied from the callers' own tests.

### C-16.3 Existing Gateway's license, framework and conventions (removed)

**Removed** by the owner's decision of 2026-11-21 (DECISIONS.md D-101). This entry listed the existing Gateway's license, framework, crates and conventions so the new Gateway could match them. The builder now starts fresh and does not read or match them (REQUIREMENTS.md R-4); the new Gateway's own license, language, libraries and conventions are in REQUIREMENTS.md sections 2 to 4. A later sprint may compare the two Gateways.
**Test idea.** Not applicable.

---

## 17. The Harness client's own tests

The owner requires that `harness-gateway-client`'s own tests pass against the new Gateway. This section records how they work today.

### C-17.1 Where the tests are and how they run

**Contract.** The tests are unit tests inside the crate: `crates/harness-gateway-client/src/broker-tests.rs`, `catalog-tests.rs`, `search-tests.rs`, `search-tests-provider.rs`, `search-tests-responses.rs`, `transport/tests.rs`, `transport/tests/env.rs`, `limits.rs`, `streaming.rs`, and `wire/*-tests*.rs` (about 140 tests). They run with `cargo test -p harness-gateway-client` (or `cargo nextest run -p harness-gateway-client`) in a `runvil-harness` checkout. None talks to a real Gateway: each starts its own mock Gateway on `127.0.0.1:0` inside the test (small axum servers, or raw sockets that send hand-written, paced, truncated or oversized replies), and the wire tests need no network at all. No environment variable or setting points them at another server.
**Used by.** `runvil-harness`: `crates/harness-gateway-client/Cargo.toml` (`axum` and `tokio` `io-util` as dev-dependencies for "the mock gateways").
**Existing Gateway.** Not involved: the mocks encode what the existing Gateway answers.
**Test idea.** Two layers: (1) run the crate's tests unchanged (they pass whatever the Gateway is, so they prove nothing about it by themselves); (2) a conformance suite in the new Gateway that drives the real client (`GatewayChat`, `GatewayBroker`, `fetch_model_catalog`, `GatewaySearch`) against the new Gateway with a fake backend, covering the mock scenarios that a real Gateway can produce (C-4, C-5, C-6). See Open questions.

---

## Open questions

These need a decision or a check. Each names the repositories involved.

1. **Can the Harness client's tests run "against" a Gateway?** They only run against their own built-in mocks (C-17.1). "Pass them against the rewrite" needs a meaning: either a new conformance suite that uses the real client against the new Gateway, or a change in `runvil-harness` to let the tests take an outside URL. Some tests (truncated streams, stalls, oversized bodies) describe broken servers a correct Gateway never imitates.
2. **How much of the existing Gateway must the new one provide?** Workshop depends on live transcription (C-9), the profile menu (C-7) and the Settings panel with its admin routes (C-8). Embeddings, rerank, speech synthesis, batch transcription, the cache download and restart (C-15) have no caller outside the Gateway. The owner should say which are in scope.
3. **Which Settings page?** Workshop embeds whatever `/config/` serves and needs panel mode and the bridge (C-8.2). If the new Gateway's page starts from the owner's own design, it must support panel mode, or Workshop's Gateway panel breaks. The admin routes it calls then define C-8.5.
4. **Existing configuration files.** Must the new Gateway read existing `gateway.toml`, `gateway.state.toml` and `.env` files (C-12.3), so an upgrade keeps users' settings? The existing format is marked pre-release (`config-version = 0`).
5. **Raw HTTP probes: documents disagree with code.** Workshop's `CONTRACT.md` says all three probes are `HTTP/1.0` with no keep-alive beyond the validation connection; the code sends the validation pair as `HTTP/1.1` with `Connection: keep-alive`, requires `Content-Length` framing, and caps the `/v1/models` body at 64 KiB (C-2.2). A Gateway with a long model list (for example many cloud models) could exceed 64 KiB and be treated as stale. The same code exists in both `runvil-workshop` and `runvil-gateway`; the two copies of the discovery code have drifted apart in several files.
6. **`localhost` in the `Host` header.** `CONTRACT.md` says the Gateway refuses `localhost`; the Gateway admits `localhost:<port>` (C-1.5), and the Harness client accepts `localhost` URLs. The new Gateway should admit it.
7. **Workshop's launch lock and the Gateway's own launch election.** Workshop holds `gateway.json.lock` while the Gateway it launched starts; a bare-launched existing Gateway also tries that lock to become its own supervisor (C-3.4). The existing Gateway has a test saying this does not deadlock, but the mechanism is not obvious from the code read; the new Gateway's launch must be tested with a Workshop-held lock.
8. **Backend error text is dropped.** The existing Gateway's message for a backend refusal is `upstream returned <status>` (C-4.4) *(guess from the code)*, while the Harness client looks for words like "context length" or "quota" in the body. Should the new Gateway include the backend's (bounded) error text so the client can recognize context overflow, quota and refusals?
9. **Guide and code disagree** (all in `runvil-docs` against `runvil-gateway`): install says `cargo install gateway` while the README says there are no published releases (there are GitHub releases); "version-2 `gateway.toml`" against `config-version = 0`; a downloading model answers `model_loading` per the guide but `model_provisioning` in code; `/admin/progress` "replays live operations" and status has "a progress fraction" per the guide, while the code sends one `{busy, text}` snapshot and no fraction; the `[workshop]` section "produces a deprecation warning" per the guide, while the design notes say the loader refuses unknown keys. `runvil-design` `decisions/gateway.md` sections 11 and 12 list more such gaps, and describe the supervisor as not built, which the current code has.
10. **Repository move.** If the new Gateway is released from a different repository, three places name `cppalliance/runvil-gateway`: Workshop's `gateway-pin/pin.json` and `tools/gateway-pin.mjs` (C-13.1), and `runvil-cloud-providers`' `schema/pin.json` (C-14.2).
11. **Version numbering.** Workshop warns when the Gateway's version is below `min_gateway` (0.3.1 today, C-13.3). The new Gateway's first release needs a version at or above the pinned minimum, or Workshop's pin must change.
12. **Empty key.** The existing Gateway allows a configuration with an empty key ("credential-free"), but `gateway.json` requires a non-empty `api_key` (C-1.2), so such a Gateway could not be discovered. Is an empty key allowed in the new Gateway?

## The owner's answers (2026-11-15)

The owner's priority order: compatibility with every Runvil caller first, then the behavior in `SPEC.md` and Vinnie's wish list (`ENHANCEMENTS.md`); the existing Gateway's own behavior carries no weight where no Runvil program depends on it. The owner's words are in `DECISIONS.md`. Answers to the open questions above:

1. **Harness client tests.** The new Gateway has its own test set that drives the real Harness client (`GatewayChat`, `GatewayBroker`, `fetch_model_catalog`, `GatewaySearch`) against the new Gateway, covering C-4, C-5 and C-6; the crate's own tests are also run unchanged. See `REQUIREMENTS.md`.
2. **Scope of the existing Gateway's routes with no outside caller (section 15).** Kept: embeddings (C-15.1) and rerank (C-15.2). On the "later" list, not built in the first release: speech output and voices (C-15.3), batch transcription (C-15.4), the cache download (C-15.5) and restart (C-15.6). Live transcription (section 9) is used by Workshop and is kept. C-15.7 (fair queueing by client, dominions) has no caller and no owner's answer yet; it is on the "later" list until the owner says otherwise.
3. **The Settings page.** `/config/` serves a page built from the owner's own design, with panel mode and the bridge (C-8.1 to C-8.4). The admin routes it calls are the ones `SPEC.md` defines, all under `/admin/`, so Workshop's proxy forwards them. Settings edits are staged, reviewed, then applied; loading and unloading models takes effect at once; saved keys are never shown again (owner's decision 2).
4. **Existing configuration files.** The new Gateway reads today's `gateway.toml`, `gateway.state.toml` and `.env` (C-12.1 to C-12.3), and its new settings are added to that same file format.
5. **Raw HTTP probes.** The code's behavior is the contract (C-2.2): `Content-Length` framing and a `/v1/models` body under 64 KiB. Because `/v1/models` lists only the models ready to answer now (owner's decision 8; every model on the computer appears on the Settings page instead), the list stays small.
6. **`localhost` in the `Host` header.** Admitted (C-1.5).
7. **Launch locks.** The new Gateway's launch is tested while Workshop holds `gateway.json.lock` (C-3.4); see `REQUIREMENTS.md`.
8. **Backend error text.** The backend's own error status and text reach the caller, so the Harness client can recognize context overflow, quota and refusals (see `SPEC.md` S-4.18). This answer replaces C-11.2's rows for a backend's own error answers: a backend 5xx keeps its own status (a 500 or 503 reaches the caller as 500 or 503) with code `upstream_error`, instead of the 502 row; a backend 4xx keeps its status with `upstream_client_error` (or `upstream_rate_limited` for 429), as that row already says. The 502 row still holds for `upstream_transport`, `upstream_connect` and `upstream_protocol`, which the Gateway makes itself when it cannot reach a backend or read its answer.
9. **Guide against code.** Where `runvil-docs` and the code disagree, the behavior Runvil's programs depend on (the code) is the contract.
10. **Repository move.** Where the new Gateway's releases are published is decided at release time; until then the three places that name `cppalliance/runvil-gateway` (C-13.1, C-14.2) stay as they are.
11. **Version.** The first release's version is at least 0.3.1; the exact number is decided at release.
12. **Empty key.** Never allowed: the Gateway always has a non-empty key, generated at first run if none is configured.

**One change to C-10.2 (loopback trust), owner's decision 4.** Programs on this computer that send no key are admitted by default, but only to chat (model rounds), the model list and web search, plus `GET /health` and loading the `/config/` page itself, which the installer smoke test fetches without a key. Every other route needs the key or the Settings page's sign-in cookie (C-8.3). Workshop always sends the key it reads from the discovery file, so it is unaffected; the one exception is a Workshop configured by hand with a loopback `base_url` and no key (C-1.6), which would lose its status bar and profile menu (open for the owner).

**One change to C-4.1 (request fields), owner's decision.** For local models, request fields the model server doesn't know are left out instead of passed through (S-5.13); requests to online providers still pass every field through unchanged. The Harness client sends only fields the model server knows, so it is unaffected.

**Profiles (C-7, C-12.2), owner's decision 3.** A profile is the set of models loaded at start-up; models can still be loaded and unloaded while the Gateway runs.

## Dependency table

| ID | Depends on it |
|---|---|
| C-1.1 | runvil-workshop, runvil |
| C-1.2 | runvil-workshop, runvil, runvil-docs |
| C-1.3 | runvil-workshop |
| C-1.4 | runvil-workshop |
| C-1.5 | runvil-workshop, runvil-harness |
| C-1.6 | runvil-workshop, runvil-harness, runvil-classroom, runvil |
| C-2.1 | runvil-workshop, runvil-docs |
| C-2.2 | runvil-workshop |
| C-2.3 | runvil-workshop, runvil-docs |
| C-3.1 | runvil-workshop, runvil |
| C-3.2 | runvil-workshop |
| C-3.3 | runvil-workshop |
| C-3.4 | runvil-workshop |
| C-3.5 | runvil-workshop, runvil-docs |
| C-3.6 | runvil, runvil-workshop, runvil-docs |
| C-3.7 | runvil-workshop, runvil-docs |
| C-3.8 | runvil-workshop |
| C-3.9 | runvil, runvil-docs |
| C-3.10 | runvil-workshop, runvil |
| C-3.11 | runvil-workshop, runvil |
| C-4.1 | runvil-harness (and through it runvil-workshop, runvil-classroom) |
| C-4.2 | runvil-harness |
| C-4.3 | runvil-harness |
| C-4.4 | runvil-harness |
| C-4.5 | runvil-harness |
| C-5.1 | runvil-harness, runvil-workshop |
| C-5.2 | runvil-harness, runvil-workshop |
| C-5.3 | runvil-workshop |
| C-6.1 | runvil-harness, runvil-workshop |
| C-6.2 | runvil-harness, runvil-docs |
| C-7.1 | runvil-workshop |
| C-7.2 | runvil-workshop |
| C-7.3 | runvil-workshop, runvil-docs |
| C-7.4 | runvil-workshop |
| C-8.1 | runvil, runvil-workshop |
| C-8.2 | runvil-workshop |
| C-8.3 | runvil, runvil-docs |
| C-8.4 | runvil-workshop, runvil |
| C-8.5 | runvil-workshop, runvil-docs |
| C-9.1 | runvil-workshop |
| C-9.2 | runvil-workshop |
| C-9.3 | runvil-workshop |
| C-10.1 | runvil-workshop, runvil-harness, runvil-classroom |
| C-10.2 | runvil-harness, runvil, runvil-docs |
| C-10.3 | runvil-workshop |
| C-10.4 | runvil-workshop, runvil-docs |
| C-11.1 | runvil-workshop, runvil-harness, runvil-docs |
| C-11.2 | runvil-harness, runvil-docs |
| C-11.3 | runvil-harness, runvil-docs |
| C-12.1 | runvil-workshop, runvil, runvil-docs |
| C-12.2 | runvil-workshop, runvil-docs |
| C-12.3 | existing installs, runvil-docs |
| C-12.4 | runvil, runvil-workshop |
| C-12.5 | runvil-workshop, runvil-docs |
| C-13.1 | runvil-workshop, runvil |
| C-13.2 | runvil |
| C-13.3 | runvil-workshop |
| C-14.1 | runvil-cloud-providers |
| C-14.2 | runvil-cloud-providers |
| C-15.1 to C-15.7 | no caller outside runvil-gateway (runvil-docs describes them) |
| C-16.1 | runvil-workshop, runvil-harness |
| C-16.2 | runvil-workshop, runvil-harness |
| C-16.3 | removed (D-101) |
| C-17.1 | runvil-harness |
