# Behavior specification

This file describes what the new Gateway does, behavior by behavior, seen from outside: routes, fields, settings, files, messages and timing. It never describes how anything is built. The connections every Runvil program relies on are in [COMPATIBILITY.md](COMPATIBILITY.md); where a behavior here touches one, it names the `C-` item instead of repeating it, and the contract wins if the two ever disagree. Vinnie's enhancements (admin API, generated docs, agent tools) are in [ENHANCEMENTS.md](ENHANCEMENTS.md), rules for the builder in [REQUIREMENTS.md](REQUIREMENTS.md), untried items in [QA.md](QA.md), known bugs and limits in [KNOWN-ISSUES.md](KNOWN-ISSUES.md), and the owner's decisions in the owner's own words in [DECISIONS.md](DECISIONS.md).

## How to read this file

- Each behavior has an ID `S-<section>.<n>`, for example `S-10.12`. IDs are never reused; a later change adds new numbers.
- Each behavior says what it does, its inputs, its outputs and its error cases, and carries one status:
  - **built and tested with a real model**: the behavior has been built before and tried with a real model server and a real model;
  - **built, tested with the fake server only**: built before and tried only against a stand-in model server;
  - **built, untested**: built before but never tried (it needs other hardware, another operating system, or a paid key; see QA.md);
  - **planned, not yet built**: never built; only what the user sees is described.
  The status records how far an earlier proof of concept got. The new Gateway builds every behavior here, whatever its status, unless it is marked as on the "later" list.
- "The model server" means `llama-server` from llama.cpp, which the Gateway starts and talks to for local models.
- **Flag: only source is Studio** marks a data value (for example a recommended setting for a model family) for which no source from the model's makers was found; "Studio" is the program the proof of concept was modeled on. The owner decides whether flagged values stay.
- Names of routes, settings, headers and environment variables follow the existing Gateway's style: management routes under `/admin/`, `gateway.toml` keys in snake_case, environment variables starting `RUNVIL_`, custom headers starting `X-Runvil-`.

## Sections

1. Starting, running and stopping
2. Settings and where they live
3. Access and security
4. Serving routes for local models
5. Cleaning up requests for local models
6. Thinking and sampling
7. Tool calls
8. Streaming, waiting and cancelling
9. The model list and asking about a model
10. Loading and unloading models
11. Load settings and model server options
12. Graphics cards, memory and fitting
13. llama.cpp: install, update, builds, fallback
14. Pictures, audio and video in chats
15. Adapters, helper models and embeddings
16. Online providers
17. Finding models
18. Downloads
19. Models already on the computer
20. The web pages
21. Logs, monitoring and statistics
22. Other engines

## 1. Starting, running and stopping

This section covers how the Gateway starts, serves and stops, and how it starts, watches and cleans up the model servers it runs for local models. Being found and launched by Workshop, the locks, the command line, `POST /shutdown`, the log file and the folders under `~/.runvil` are part of the contract (C-1, C-2.3, C-3, C-12); the behaviors below name those items and describe only what goes beyond them.

### S-1.1 Start-up order

**Status:** planned, not yet built
**What it does.** The Gateway comes up in this order, so that nothing slow stands between the start and the discovery file (C-2.3):
1. Logging starts (C-12.5).
2. The command line is read (C-3.6). `--version`, `--help` and `diagnostics` answer and exit here.
3. The instance lock is taken (C-3.3). If another live Gateway holds it, this launch behaves as a second launch (C-3.5).
4. The configuration is found, or written on first run (C-12.1), then read and checked (S-2), and the profile is chosen (C-12.2).
5. The listener is bound, the discovery file is written (C-1.2), and every route answers (C-2.1). The tray appears, or the Settings URL is printed or opened, as the command line asks (C-3.6, C-3.9).
6. In the background, the start-up clean-up runs: an interrupted llama.cpp install is put back (S-13), leftover model servers are stopped (S-1.15), and leftover processor-only copies are removed (S-1.16).
7. Then the local models of the chosen profile load (S-1.2).

A request that would start a model server while step 6 is still running waits until it has finished.
**Inputs.** The command line, the configuration file, the environment.
**Outputs.** A serving Gateway, and a log line giving the address it serves on.
**Errors.** A failure before step 5 (configuration unreadable or invalid, the bind address already in use, and the like): the reason, with its full chain of causes, goes to the log file, no discovery file is written, and the process exits with a non-zero status. Nothing that fails from step 5 on stops the Gateway (S-1.3, S-1.4).
**Related.** C-1.2, C-2.1, C-2.3, C-3.2 to C-3.6, C-3.9, C-12.1, C-12.2, C-12.5, S-2, S-13.

### S-1.2 Start-up models load after the Gateway is already answering

**Status:** planned, not yet built
**What it does.** A profile is the set of models loaded at start-up. Once the Gateway is serving and the start-up clean-up is done (S-1.1), each local model named in the chosen profile's `models` list (`[[profile]]`) is loaded, one at a time, in the list's order, by the same steps as any other load (S-10); a model whose `source` is a Hugging Face model is downloaded first (S-18). Online models need no load, and speech models start as the contract says (C-2.3). While a start-up model is downloading or starting, a request naming it is answered as C-11.3 says, `/admin/status` lists it in `loading_models`, and the progress summary (C-7.4) is busy. Once it is ready it appears in `/v1/models` (C-5.1). Models can still be loaded and unloaded while the Gateway runs (S-10). With no profile chosen, no model loads at start.
**Inputs.** The profile selection (`--profile`, `RUNVIL_PROFILE`, `gateway.state.toml`; C-12.2); the profile's `models` list; the `[[local_model]]` entries it names.
**Outputs.** Loaded models; their states in `/admin/status`.
**Errors.** A profile that names more local models than `[local] max_loaded_models` (when that is not 0) makes the configuration invalid, so start-up stops at step 4 of S-1.1 with the reason in the log. A start-up model that fails to load: S-1.3.
**Related.** C-2.3, C-5.1, C-7.2, C-7.4, C-11.3, C-12.2, S-1.3, S-10, S-18.

### S-1.3 A start-up model that fails to load

**Status:** planned, not yet built
**What it does.** The Gateway keeps serving. The failure does not stop or unload the start-up models already loaded, and the next model in the profile's list is still loaded. The failed model's state in `/admin/status` is `failed`, with the reason (the model server's message, ending with up to 20 lines of its last output; S-1.10, S-1.11); it is not listed in `/v1/models`. It can be loaded again later like any other model (S-10). The reason is also written to the log at error level.
**Inputs.** None beyond S-1.2.
**Outputs.** The model's `failed` state and reason in `/admin/status`; a log line.
**Errors.** None of its own.
**Related.** C-5.1, C-7.2, S-1.2, S-10.

### S-1.4 No model server program found

**Status:** planned, not yet built
**What it does.** The Gateway looks for the model server program once, at start-up (where it looks: S-13). Not finding it never stops the Gateway. It logs `no llama-server found (<reason>); local models are unavailable`, keeps serving online models and every other route, and every load of a local model (start-up, request or load route) fails with the reason, for example `could not find llama-server: set [local] llama_server_path in gateway.toml or the RUNVIL_LLAMA_SERVER environment variable`.
**Inputs.** `[local] llama_server_path`, `RUNVIL_LLAMA_SERVER`, the program's own llama.cpp folder, `PATH` (S-13).
**Outputs.** A log line; failed loads with the reason.
**Errors.** The failed loads above (how they reach a caller: S-10).
**Related.** S-1.1, S-1.3, S-10, S-13.

### S-1.5 Command-line option `--scan-dir`

**Status:** built, tested with the fake server only
**What it does.** Beside the contract's options (C-3.6), `--scan-dir <folder>` adds folders to look for models in at start-up. It may be given several times, and each value may hold several folders joined by the system's path separator (`;` on Windows, `:` elsewhere); empty parts are ignored. Each folder gets the same checks as a folder added from the Settings page (S-19) and is added to the scan folders; a folder already there is not added twice.
**Inputs.** `--scan-dir <folder>`, repeatable.
**Outputs.** More scan folders, so their models are listed (S-19).
**Errors.** A folder that fails a check is logged as `--scan-dir folder skipped: <reason>` and start-up continues. The option without a value stops the program before it serves, with `--scan-dir needs a folder` and the usage text, and a non-zero exit status.
**Related.** C-3.6, S-19.

### S-1.6 Command-line option `--install-llama-cpp`

**Status:** built and tested with a real model
**What it does.** `runvil-gateway --install-llama-cpp` installs a ready-made llama.cpp build into the program's own llama.cpp folder and exits without serving. Optional: `--backend <cpu|cuda|rocm|vulkan|metal>` (otherwise chosen for this computer's hardware), `--llama-tag <release tag>` (otherwise the latest release) and `--confirm-large` (allows a large download). What it chooses, checks, downloads and replaces is described in S-13.
**Inputs.** The options above.
**Outputs.** An installed llama.cpp build; progress and the result in the log; exit status 0 on success.
**Errors.** A failed install: the reason in the log and a non-zero exit status, with any earlier install left in place (S-13). An option that needs a value given without one, or an unknown backend: the reason and the usage text, non-zero exit status.
**Related.** C-3.6, S-13.

### S-1.7 Starting a model server

**Status:** built and tested with a real model
**What it does.** For each load of a local model the Gateway starts one model server process for that model and waits for it (S-1.10). Its arguments start with `-m <model file> --host 127.0.0.1 --port <port> --alias <model name> --jinja --no-webui`, followed by the load's own options (S-11), and end with the model's `extra_args`, so those override anything before them. The model server gets a new random key at every start: 64 lower-case hexadecimal digits (256 random bits), passed only in the environment variable `LLAMA_API_KEY` and never on the command line. The model's `env` entries are added after it (an entry with the same name replaces it); otherwise the process inherits the Gateway's environment. The Gateway's own key and callers' headers never reach a model server. Standard input is closed; standard output and standard error are both read continuously, so a model server that writes a lot never blocks. On Windows no console window appears. The start is recorded (S-1.14) right after the process starts, before it is ready, and logged as `starting llama-server` with the model name and port.
**Inputs.** The model's settings (`[[local_model]]`, saved settings, the load request), its model file and projector, the model server program (S-13).
**Outputs.** A running model server on a loopback port, known only to the Gateway.
**Errors.** Each stops a half-started process before returning. The model file is missing: no process is started; `model "<name>": file not found: <path>`. The program cannot be started: `model "<name>": could not start <program>: <system error>`. How these reach a caller: S-10.
**Related.** S-1.8, S-1.10, S-1.12, S-1.14, S-10, S-11.

### S-1.8 Ports for model servers

**Status:** built and tested with a real model
**What it does.** Each model server start gets a free TCP port on `127.0.0.1`, asked of the operating system (bind port 0, read the port, release it). Model servers listen on the loopback address only. Each restart gets a new port.
**Inputs.** None.
**Outputs.** The port passed as `--port`.
**Errors.** Another program can take the port between the check and the start; the model server then fails to start, which shows as a failed load (S-1.10).
**Related.** S-1.7, S-1.9.

### S-1.9 A port is not handed out twice within 60 seconds

**Status:** built, tested with the fake server only
**What it does.** A port the Gateway handed to a model server in the last 60 seconds is not handed out again: the operating system is asked again, up to 50 times. So two of the Gateway's own model servers are never given the same port.
**Inputs.** None.
**Outputs.** A port not handed out in the last 60 seconds.
**Errors.** After 50 tries without such a port, the load fails with `no free port that wasn't just handed out`.
**Related.** S-1.8.

### S-1.10 Waiting until a model server is ready

**Status:** built and tested with a real model
**What it does.** After starting a model server, the Gateway asks `GET http://127.0.0.1:<port>/health` with `Authorization: Bearer <model server key>` every 250 ms, allowing 2 s per attempt. Any 2xx answer means ready: the model's state becomes `ready` and `llama-server is ready` is logged with the model name and port. Connections to model servers never go through a proxy, and connecting has a 5 s limit.
**Inputs.** The model server's port and key.
**Outputs.** The model's `ready` state.
**Errors.** The model server exits while starting: after 100 ms to collect its last output, the load fails with `model "<name>": llama-server exited during load (<exit status>). Last output:` followed by up to 20 lines. The time limits: S-1.11. A load cancelled by an unload: S-10.
**Related.** S-1.11, S-1.12, S-10.

### S-1.11 Load time limits that follow progress

**Status:** built, tested with the fake server only
**What it does.** A slow load that keeps making progress is not cut off. At each health check that is not ready yet (S-1.10), the Gateway looks for progress: at least one new line of model server output since the last check, or the model server's resident memory passing its highest value so far by more than 1 MiB (1,048,576 bytes), which then becomes the new highest value. That highest value is published as the model's loaded bytes while it loads (S-10). The load fails when no progress has been seen for `[timeouts] load_stall_seconds`, or when it has run for `[timeouts] load_max_seconds` in all, whichever comes first.
**Inputs.** `[timeouts] load_stall_seconds` (whole seconds, default 600, at least 1); `[timeouts] load_max_seconds` (whole seconds, default 3600, at least 1).
**Outputs.** A ready model, or a failed load.
**Errors.** No progress: `model "<name>": llama-server showed no sign of loading progress for <N> s. Last output:` and up to 20 lines. Too long in all: `model "<name>": llama-server was not ready after <N> s. Last output:` and up to 20 lines. Either way the half-started model server is stopped and its record removed. A value of 0 for either setting makes the configuration invalid (S-2).
**Related.** S-1.10, S-2, S-10.

### S-1.12 Model server log files

**Status:** built and tested with a real model
**What it does.** Each model server start writes a new log file, `<home>/.runvil/logs/llama-<safe name>-<port>.log`, where `<safe name>` is the model name with every character other than ASCII letters, digits, `-` and `.` replaced by `_`. The folder is created if it is missing, and a file of the same name is emptied first. The first line is `# <program path> <arguments joined by single spaces>` (the model server's key never appears, as it is passed in the environment). Every line of standard output and standard error follows, with trailing carriage returns and line feeds removed and invalid UTF-8 replaced. The last 200 lines are also kept in memory; load error messages quote the last 20.
**Inputs.** The model name, the port, the model server's output.
**Outputs.** The log file.
**Errors.** None reported to callers.
**Related.** C-12.5, S-1.7, S-21 (reading these logs).

### S-1.13 Talking to a model server

**Status:** built, tested with the fake server only
**What it does.** Connections to a model server are kept open for reuse for at most 2 seconds of idleness, before the model server would close them itself. If a request to a running model server fails because the connection could not be made at all, so that the request certainly never left, it is sent once more (at most one retry per request, counting S-1.17's). A connection that breaks after the request started going out is never retried, so a model server never receives one request twice.
**Inputs.** Any request the Gateway sends to a model server.
**Outputs.** The model server's answer, relayed (S-4, S-8).
**Errors.** A connection that cannot be made after the retry, or breaks after the request went out: 502, type `server_error`, code `upstream_connect` (could not connect) or `upstream_transport` (broke after sending), message `could not reach llama-server for model <name>: <detail>`.
**Related.** C-11.2, S-1.17, S-4, S-8.

### S-1.14 The record of running model servers

**Status:** built, tested with the fake server only
**What it does.** The Gateway keeps a record, `<home>/.runvil/run/gateway.children.json`, of the model servers it has started and not yet stopped, so that a later start can clean up after a crash (S-1.15). For each it holds: the Gateway's process id and start time, the model server's process id and start time (start times in seconds since the Unix epoch, 0 when unknown), and the path of the program it runs. An entry is added right after the model server starts, before it is ready, and removed whenever the Gateway stops that model server (unload, making room, a failed load, a restart, shutdown). A model server that dies on its own keeps its entry until the Gateway notices. Every write goes to a sibling temporary file that is then renamed over the record, so a reader never sees half a file; a missing or unreadable record counts as empty.
**Inputs.** Model server starts and stops.
**Outputs.** The record file.
**Errors.** Failures to read or write it are ignored.
**Related.** C-1.1, S-1.7, S-1.15.

### S-1.15 Stopping model servers left by an earlier Gateway

**Status:** built, tested with the fake server only
**What it does.** At start-up (step 6 of S-1.1), even with no local models configured, the Gateway goes through the record (S-1.14). An entry whose Gateway is still running (a process with that id and the same start time exists) and is not this Gateway is kept untouched. For every other entry the model server is killed at once, but only if it is provably the same process: a process with that id exists, the recorded start time is not 0 and equals that process's start time, and its program path equals the recorded one (compared after resolving both, or literally if either cannot be resolved). Entries of Gateways no longer running are dropped from the record whether or not their model server was killed. A warning gives how many model servers were stopped, and the Gateway waits up to 5 seconds for them to exit. So a recycled process id, or a model server some other program started, is never touched.
**Inputs.** The record file.
**Outputs.** Leftover model servers stopped; the record rewritten with only the kept entries; a log warning.
**Errors.** None reported; read and write failures are ignored.
**Related.** S-1.1, S-1.14, S-1.16, S-1.23.

### S-1.16 Removing leftover processor-only copies at start-up

**Status:** built, tested with the fake server only
**What it does.** After S-1.15, the Gateway removes each folder `<home>/.runvil/runtime/llama-cpu-<16 hex digits>` (a processor-only copy of the model server made by the processor fallback, S-13) whose owner file `runvil-gateway-owner.pid` names a process that is no longer running. A folder without an owner file is left alone. When S-1.15 stopped something, each removal is retried for up to 3 seconds, since the system may still hold the files of a model server that has just exited. The owner file is always removed last, so a folder only partly removed keeps it and a later start finishes the job.
**Inputs.** The `runtime` folder.
**Outputs.** Leftover copies removed.
**Errors.** A folder that still cannot be removed is left for the next start.
**Related.** S-1.1, S-1.15, S-13.

### S-1.17 Restarting a model server that died

**Status:** built and tested with a real model
**What it does.** Before using a loaded model (for every request that needs it, and for `POST /admin/load-model` and `POST /models/load`), the Gateway checks that its model server process is still running. If it has exited (a crash, or killed from outside), the Gateway logs a warning with its last 10 output lines, stops and forgets it (removing its record entry), adds 1 to the model's restart count in `/admin/status`, and loads the model again from scratch, by the same rules as any load, including making room (S-10). The waiting request then goes to the new model server, which has a new port, process, key and log file. Also, if sending a request fails at the connection level on its first attempt and the model server is found dead at that moment, the Gateway restarts it the same way and sends the request once more. The reply's first-word time limit (S-8) keeps running across the restart, and the restart counts against it. A request is retried at most once in all.
**Inputs.** A request or load naming the model.
**Outputs.** The answer from the new model server; the restart count grows by 1 per restart.
**Errors.** The restart fails: as a failed load (S-10), and the model's state becomes `failed`. A connection failure while the model server is still alive: S-1.13.
**Related.** S-1.13, S-1.18, S-8, S-10.

### S-1.18 The state of a model whose server died

**Status:** built, tested with the fake server only
**What it does.** As soon as a ready model's server has exited, the model's state shows as `failed`, with the error `llama-server exited unexpectedly; the next request starts it again`, wherever its state is shown (`/admin/status` and the Settings page's model list). Until a request starts it again (S-1.17), it is not listed in `/v1/models` or `GET /v1/models/{id}`, is not counted as loaded or as using memory, and is not picked to be unloaded to make room.
**Inputs.** None.
**Outputs.** The model's state and error.
**Errors.** None of its own.
**Related.** C-5.1, C-7.2, S-1.17, S-10.

### S-1.19 A load abandoned by its caller

**Status:** built, tested with the fake server only
**What it does.** When the request that started a model's load goes away before the load finishes (its client disconnects, or it is cancelled, S-8), the half-started model server is stopped, and the model's state goes back to `unloaded` with its loaded bytes at 0. It no longer counts toward `[local] max_loaded_models`, so another model can load. Other requests waiting on the same load start a fresh one.
**Inputs.** The client disconnecting, or a cancel.
**Outputs.** The model `unloaded`; its model server stopped.
**Errors.** None.
**Related.** S-8, S-10.

### S-1.20 Stopping a model server on Windows

**Status:** built and tested with a real model
**What it does.** The model server is ended at once (a console program without a window has no gentle stop), and the Gateway waits up to 5 seconds for it to exit. It logs `llama-server stopped`, or a warning if the process did not exit, and removes the record entry (S-1.14). Stopping a model server that has already exited does nothing to the process; stopping one twice is harmless. A model server the Gateway lets go of without stopping is ended the same way.
**Inputs.** An unload, making room, a failed load, a restart or shutdown.
**Outputs.** The process ended; a log line.
**Errors.** None reported to callers.
**Related.** S-1.14, S-1.21, S-1.24.

### S-1.21 Stopping a model server on Linux and macOS

**Status:** built, untested
**What it does.** The Gateway sends the model server SIGTERM and waits up to 5 seconds; if it is still running, it sends SIGKILL and waits up to 5 seconds more. The rest is as S-1.20.
**Inputs.** As S-1.20.
**Outputs.** As S-1.20.
**Errors.** None reported to callers.
**Related.** S-1.20.

### S-1.22 Model servers end with the Gateway on Windows

**Status:** built, tested with the fake server only
**What it does.** No model server outlives the Gateway, even when the Gateway is killed outright or crashes: every model server is placed in one Windows job object per Gateway process, set to end all its processes when it closes, and held until the Gateway process ends, so Windows ends every model server whatever way the Gateway ends. After a hard kill of the Gateway, the model server's port closes within 5 seconds.
**Inputs.** None.
**Outputs.** No model server left running.
**Errors.** If a model server cannot be placed in the job object, a warning (`could not tie child to gateway lifetime: <reason>`) is logged and it runs on; it is then stopped only by a clean shutdown or the next start's clean-up (S-1.15).
**Related.** S-1.15, S-1.23.

### S-1.23 Model servers end with the Gateway on Linux and macOS

**Status:** built, untested
**What it does.** On Linux each model server asks the system to send it SIGKILL when its parent (the Gateway) dies, set just before the program runs; if that cannot be set, the model server fails to start. macOS has no such setting: after a hard kill of the Gateway its model servers keep running until the next start stops them (S-1.15).
**Inputs.** None.
**Outputs.** On Linux, no model server left running.
**Errors.** On Linux, failing to set the signal fails that model server's start (a failed load, S-10).
**Related.** S-1.15, S-1.22.

### S-1.24 The stop sequence

**Status:** built and tested with a real model
**What it does.** Ctrl+C (in a console, or under `--no-tray`, C-3.6) and the other ways to stop (S-1.26) all run the same clean stop: `shutting down` is logged; no new connections are accepted; open connections (streams included) get up to 10 seconds to finish and are then dropped; running downloads are cancelled (S-1.25); every model server is stopped (S-1.20, S-1.21), including ones still loading; the discovery file is removed (C-1.3); the process exits with status 0.
**Inputs.** Ctrl+C, or S-1.26.
**Outputs.** No Gateway process and no model server left running; log lines.
**Errors.** None; a model server that will not exit is logged as a warning (S-1.20).
**Related.** C-1.3, C-3.3, C-3.6, C-3.7, S-1.20, S-1.25, S-1.26.

### S-1.25 Running downloads when the Gateway stops

**Status:** built, tested with the fake server only
**What it does.** During the stop sequence every running download is cancelled and given up to 5 seconds to record that it was cancelled, so that after the next start it reads as unfinished and can be resumed (S-18).
**Inputs.** The stop sequence.
**Outputs.** Cancelled downloads with their cancel marks.
**Errors.** A download that does not finish recording within 5 seconds is left as it is; its partial files still make it read as unfinished (S-18).
**Related.** C-3.7, S-1.24, S-18.

### S-1.26 Other ways to stop

**Status:** planned, not yet built
**What it does.** Besides Ctrl+C, the Gateway stops through `POST /shutdown` (C-3.7), which answers first and then runs the stop sequence (S-1.24), and through the tray's Quit (C-3.9), which runs the same sequence. So the owner can stop the server without finding its window. A stop button on the Settings page (S-20) uses `POST /shutdown`.
**Inputs.** `POST /shutdown`, the tray's Quit.
**Outputs.** As S-1.24.
**Errors.** As C-3.7 (refusals from a non-loopback peer or without the key).
**Related.** C-3.7, C-3.9, C-8.3, S-1.24, S-20.

## 2. Settings and where they live

Every setting lives in one file, `gateway.toml`, in the existing Gateway's format (C-12.1 to C-12.3), extended with the new settings listed here; the profile selection stays in `gateway.state.toml` (C-12.2), and `${VAR}` values come from the environment and a sibling `.env`. Settings are changed by staging an edit, reviewing it, then applying it, which writes `gateway.toml`; loading and unloading models takes effect at once and is not a setting (S-10). This section gives each setting's meaning, default and when a change takes effect; where a setting belongs to another section's feature, that section describes the behavior.

### S-2.1 The settings file and its companions

**Status:** planned, not yet built
**What it does.** The configuration is one TOML file, found or written on first run as C-12.1 says, beginning `config-version = 0`. It holds the existing Gateway's sections (C-12.3), new keys in some of them, and the new sections `[timeouts]`, `[downloads]`, `[hf]`, `[ui]` and `[[alias]]` (S-2.21 to S-2.31). Next to it, named after the file's stem (shown here for `gateway.toml`):

| File | What it holds | Who writes it |
|---|---|---|
| `gateway.state.toml` | The saved profile selection | `POST /admin/switch-profile` (C-7.3, C-12.2) |
| `.env` | Values for `${VAR}` references | Never the Gateway (S-2.3) |
| `gateway.secrets.toml` | Keys entered on the Settings page, encrypted | Apply (S-2.9, S-2.13) |
| `gateway.toml.next`, `gateway.secrets.toml.next` | A staged edit not yet applied | `PUT /admin/config` (S-2.7) |

The Gateway writes `gateway.toml` only when it creates the first-run default (C-12.1) and when an edit is applied (S-2.9). Loads, unloads, downloads, profile switches and everything else leave it untouched. A setting left out of the file takes its default; the first-run file holds only the contract's settings. When the Gateway writes the file, the sections are in this order: `config-version`, `[server]`, `[timeouts]`, `[local]`, `[downloads]`, `[hf]`, `[tools]`, `[stt]`, `[ui]`, `[workshop]` (when present), `[[dominion]]`, `[[endpoint]]`, `[[model]]`, `[[local_model]]`, `[[alias]]`, `[[stt_model]]`, `[[profile]]`. The file is read once, at start-up (step 4 of S-1.1); changes made to it by hand take effect at the next start.
**Inputs.** The configuration file and its companions.
**Outputs.** The settings in effect.
**Errors.** A file that cannot be read or fails a check (S-2.4, S-2.5) stops start-up before the Gateway serves, with the reason and the file's path in the log (S-1.1).
**Related.** C-7.3, C-12.1, C-12.2, C-12.3, S-1.1, S-2.3 to S-2.9, S-2.13.

### S-2.2 Where a setting's value comes from

**Status:** planned, not yet built
**What it does.** Each setting has one value in effect. For ordinary settings the first of these that gives a value wins:
1. The command line, for this run only and never saved: `--config` chooses the file (C-12.1), `--profile` the profile (C-12.2), and `--scan-dir` adds scan folders to `[local] scan_dirs` for this run without writing them to the file (S-1.5).
2. The value in `gateway.toml`. A `${VAR}` value takes that variable's value (S-2.3).
3. An environment variable that stands in for a setting the file leaves out: `HF_HUB_CACHE`, then `HF_HOME` (as `<HF_HOME>/hub`), for `[hf] cache_dir` (S-2.17); `RUNVIL_LLAMA_SERVER` for `[local] llama_server_path` (S-13).
4. The built-in default.

For secret settings (S-2.12): the value in `gateway.toml` (a literal or a `${VAR}` reference); then, for `[hf] token` only, the `HF_TOKEN` environment variable when it is set and not empty; then the key saved from the Settings page (S-2.13); otherwise none. The profile selection follows C-12.2 and the choice of file C-12.1.
**Inputs.** The command line, the environment, `.env`, `gateway.toml`, the saved keys.
**Outputs.** The value in effect; its `source`, reported by `GET /admin/config` (S-2.6): `command_line`, `file`, `environment`, `stored` (a key saved from the page) or `default`.
**Errors.** None of its own.
**Related.** C-12.1, C-12.2, S-1.5, S-2.3, S-2.6, S-2.12, S-2.13, S-2.17.

### S-2.3 `${VAR}` references and the `.env` file

**Status:** planned, not yet built
**What it does.** A string value may be or contain `${NAME}`, replaced by the environment variable `NAME`; `$$` is a literal dollar sign. References are resolved after the file is parsed and only in string values, never in keys or comments. Before reading the configuration, the Gateway loads the `.env` file beside it into its environment; variables already set in the environment win. The Gateway never writes `.env`: keys entered on the Settings page go to the encrypted store instead (S-2.13), and `.env` changed by hand takes effect at the next start. `GET /admin/env` lists the variables without their values, and no route writes `.env`.
**Inputs.** `.env`; the environment; `GET /admin/env`.
**Outputs.** `GET /admin/env` answers 200 `{"variables": [{"name", "set", "hint", "used_by"}]}`: every variable in `.env` and every variable a `${...}` in the configuration names; `set` is whether it has a non-empty value now; `hint` is as in S-2.12 (null when not set); `used_by` lists the settings that refer to it (for example `endpoint.openai.api_key`). Values are never returned.
**Errors.** An unclosed `${...}` makes the configuration invalid; so does a reference to a variable that is not set, with a message naming the variable (S-2.5). A `.env` line that cannot be read makes the configuration invalid, naming the file and line. `GET /admin/env` when `.env` cannot be read: 500, code `env_file_error`. `PUT /admin/env`: 405. Access: C-10.4, S-3.
**Related.** C-8.5, C-10.4, C-12.3, S-2.5, S-2.12, S-2.13.

### S-2.4 Checks that make a configuration invalid

**Status:** built, tested with the fake server only
**What it does.** The whole configuration is checked at start-up, when an edit is staged (S-2.7) and again when it is applied (S-2.9). Every problem found is reported, not only the first. The checks:
- `[timeouts] load_stall_seconds`, `load_max_seconds`, `stream_stall_seconds` and `keepalive_seconds` must be at least 1: `timeouts.<key> must be at least 1` (`first_token_seconds` and `queue_wait_seconds` take 0 for "no limit").
- A model name used more than once among `[[model]]` and `[[local_model]]` entries: `model name "<name>" is used more than once`.
- A profile that names more local models than `[local] max_loaded_models` (when that is not 0): `profile "<name>" names <n> local models but local.max_loaded_models is <m>`. Every profile is checked, not only the chosen one, so switching profiles never leads to a configuration that cannot start.
- A value of the wrong kind (text for a number, a negative count, a fraction for a whole number, and the like): `<section>.<key>: <what was expected>`.
- The allowed values and ranges given with each setting in S-2.21 to S-2.31, with the messages given there.
- Paths: S-2.18 (other computers and devices), S-2.19 (other apps' private folders), S-2.20 (the program's own folders and the Hugging Face cache).
- Per-model settings: S-11 (load settings), S-6 (sampling defaults), S-9 (aliases).
**Inputs.** The configuration (at start-up), or the staged document.
**Outputs.** A valid configuration, or the list of problems.
**Errors.** At start-up: start-up stops (S-1.1) with `in config file <path>: <n> problem(s): <problem>; <problem>; ...` in the log. When staging or applying: 422, type `invalid_request_error`, code `config_write_rejected`, the same message, and nothing is staged or written.
**Related.** C-11.2, S-1.1, S-1.2, S-2.5, S-2.7, S-2.9, S-2.18 to S-2.20.

### S-2.5 Further checks from the existing format and the owner's decisions

**Status:** planned, not yet built
**What it does.** Beside S-2.4, a configuration is invalid when:
- `config-version` is missing or not 0;
- it has a key or section this specification does not name. Sections and keys of the existing Gateway's format that are not used yet (`[[dominion]]`, a model's `dominion`, `[workshop]`) are accepted, kept when the file is written, and have no effect; a log line at start-up says so once for each;
- a `${...}` reference is unclosed or names a variable that is not set (S-2.3);
- `[server] api_key` is empty, or its `${VAR}` resolves to an empty value: `server.api_key must not be empty` (an empty key is never allowed; a file with no key at all is handled by S-2.15);
- a profile breaks the existing Gateway's profile rules: its name is empty, has surrounding spaces, is `.` or `..`, holds a path separator, or is used twice; it names a model that is not a `[[local_model]]` or `[[stt_model]]` entry, names one twice, or names an online model (C-7, C-12.2).
When staging only: a document that holds `active_profile` is refused; the selection is changed with `POST /admin/switch-profile` (C-7.3).
**Inputs.** As S-2.4.
**Outputs.** As S-2.4.
**Errors.** As S-2.4.
**Related.** C-7.1, C-7.3, C-12.1 to C-12.3, S-2.3, S-2.4, S-2.15.

### S-2.6 Reading the settings: `GET /admin/config`

**Status:** planned, not yet built
**What it does.** Answers the configuration as written and every setting's value in effect, so the Settings page can show them.
**Inputs.** None.
**Outputs.** 200 `{"config": {...}, "settings": {...}}`.
- `config`: `gateway.toml` as it is on disk now, as JSON in TOML's shape (sections as objects, arrays of tables as arrays). A secret written as a literal shows as `"***"`; a `${VAR}` reference shows as written.
- `settings`: one entry per setting of S-2.21 to S-2.31, named `<section>.<key>` (for example `local.max_loaded_models`), with `value` (in effect now), `default`, `source` (S-2.2), `applies` (when a change takes effect: `apply`, `next_request`, `next_load`, `next_download` or `next_start`) and `changeable` (false for the settings of S-2.11 and for a setting an environment variable decides). Secret settings, including each endpoint's key as `endpoint.<id>.api_key`, have no `value`: instead `status` (`set`, `missing` or `reenter`) and `hint` (S-2.12). `hf.cache_dir` carries more (S-2.17), and so does `server.lan_access` (S-2.28).
The values in effect can differ from `config` when the file was changed by hand after start-up (S-2.1).
**Errors.** Access: loopback only and the key or the sign-in cookie (C-10.4, S-3). The file cannot be read: 500, type `server_error`, code `config_read_error`.
**Related.** C-8.5, C-10.4, S-2.2, S-2.11, S-2.12, S-2.17, S-2.28, S-3.

### S-2.7 Staging an edit: `PUT /admin/config`

**Status:** planned, not yet built
**What it does.** Checks an edited configuration and keeps it as a staged edit; nothing takes effect until it is applied (S-2.9).
**Inputs.** A body of the same shape as `GET /admin/config`'s answer; only `config` is read, and it is the whole configuration, not a part of it. Secret settings in it:
- `"***"` keeps the current key (staged or applied);
- a `${NAME}` string is written to the file as a reference;
- any other text is a new key: it is held encrypted in `gateway.secrets.toml.next` (S-2.13), and the staged file gets no value for that setting;
- a secret left out, or `null`, is removed (both the file's value and the saved key, when applied).
When the owner saves load settings or sampling defaults on the Settings page for a model found on disk that has no `[[local_model]]` entry (S-18, S-19), the page stages a new entry with the model's listed `name`, its `source` (its file, or `org/repo:QUANT`) and only the saved settings.
In order: a document holding `active_profile` is refused (S-2.5); a change, compared with `gateway.toml` as it is on disk now, to a setting of S-2.11 is refused; a value for `[hf] cache_dir` while an environment variable decides it is refused; the whole result is checked as a load would check it (S-2.4, S-2.5, S-2.17 to S-2.20), with `${VAR}` resolved against the current environment and `.env`. Then `gateway.toml.next` and, when keys changed, `gateway.secrets.toml.next` are written, each to a temporary file renamed into place. Staging again replaces the earlier staged edit. A staged edit stays on disk across restarts until it is applied or reverted.
**Outputs.** 200 `{"staged": [<path of each staged file written>]}`.
**Errors.** The body is not JSON, not an object, or has no `config` object: 400, code `malformed_request`. A change to a setting of S-2.11: 422 `config_write_rejected`, `these settings can only be changed by editing gateway.toml: <names>`. `[hf] cache_dir` while a variable decides it: 422, code `set_by_environment`, `The Hugging Face cache location is set by the environment variable <NAME>.` Any failed check: 422 `config_write_rejected` as S-2.4; `"***"` for a secret that has no current key is one of the problems (`<setting>: there is no saved key to keep`). A staged file cannot be written: 500, code `config_write_error`, and any earlier staged edit is left as it was. In every refusal nothing is staged. Access: as S-2.6.
**Related.** C-8.5, C-11.2, S-2.4, S-2.5, S-2.9, S-2.11, S-2.13, S-2.17 to S-2.20.

### S-2.8 Reviewing a staged edit

**Status:** planned, not yet built
**What it does.** Shows what applying would change, and cheaply tells the page whether anything is staged.
**Inputs.** `GET /admin/config-pending`; `GET /admin/config-dirty`.
**Outputs.**
- `GET /admin/config-pending` answers 200 `{"pending", "config", "changes", "restart_required", "profile"}`: `pending` is whether an edit is staged; `config` the staged document shaped as in S-2.6 (null when nothing is staged); `changes` one row per changed setting or entry, `{"path", "running", "pending", "applies"}`, where `path` names it (`local.max_loaded_models`, `local_model.<name>.context`, `endpoint.<id>`), `running` is the value in effect (null for something added), `pending` the staged value (null for something removed) and `applies` as in S-2.6. A secret's row has `"secret": true` and shows its values only as `"***"` or null. `restart_required` is true when any change's `applies` is `next_start`. `profile` is `{"active_profile": <saved selection or null>}`, read from `gateway.state.toml`, whatever profile is running.
- `GET /admin/config-dirty` answers 200 `{"dirty", "files", "sections"}`: whether anything is staged, the real files that have a staged edit, and the top-level sections that differ, sorted. It checks nothing, so the page may poll it.
**Errors.** A staged file that cannot be read: 500, code `pending_config_error`. Access: as S-2.6.
**Related.** C-7.3, C-8.5, S-2.6, S-2.9, S-20.

### S-2.9 Applying a staged edit: `POST /admin/config-apply`

**Status:** planned, not yet built
**What it does.** Writes the staged edit into `gateway.toml` and makes it take effect. In order:
1. The staged files are read and checked once more as a whole (S-2.4, S-2.5), against the disk as it is now.
2. Changes that can fail are tried first (the home-network listener, S-2.28).
3. `gateway.toml` is replaced by the staged file in one step (written to a temporary file, then renamed over it; where a rename cannot replace a file, the old file is kept under a backup name and put back if the second step fails). New keys are moved into `gateway.secrets.toml`, removed ones are deleted from it, and the staged files are deleted.
4. Each change takes effect as its `applies` says. `apply`: at once. Online models and endpoints are rebuilt (S-16), as are web search, aliases, favourites and scan folders; a new `[[local_model]]` entry can be loaded; a removed entry whose model is loaded is unloaded once it is answering nothing (S-10); the home-network listener starts or stops. `next_request`, `next_load`, `next_download`: from the next of those. A loaded model whose load settings changed keeps running with the old ones and shows `reload_required` until it is loaded again (S-10, S-11); running downloads keep their settings. `next_start`: changes to `[stt]` and `[[stt_model]]` (C-9) and to the running profile's `models` list; they set `restart_required`. Changes to other profiles only matter when one of them is chosen, so they need no restart.
While an apply runs, the progress summary is busy with the text `applying settings` (C-7.4), and `POST /admin/queue/cancel` stops it if step 3 has not begun. The Gateway never restarts itself: the owner restarts it (the tray's Quit and a new start, or Workshop's restart after a profile switch, C-7.3), and the Settings page shows a restart notice (S-20). Staging, reverting and applying happen one at a time: an edit staged while an apply runs becomes the next staged edit, never lost and never half applied; a revert during an apply cancels the apply first.
**Inputs.** The staged files.
**Outputs.** 200 `{"applied", "reloaded", "restart_required"}`: `applied` false when nothing was staged (then nothing happens); `reloaded` true when any change took effect at once. In Workshop's panel the page announces the apply (C-8.2).
**Errors.** The staged edit no longer passes a check: 422 `config_write_rejected` as S-2.4. A change cannot take effect (step 2): 500, code `apply_reload_failed`, with the reason. Writing fails: 500, code `config_write_error`, and `gateway.toml` stays as it was. Cancelled: 503, code `apply_cancelled`. In each of these cases nothing is written and the staged edit stays for correction, retry or revert. Access: as S-2.6.
**Related.** C-7.3, C-7.4, C-8.2, C-8.5, C-11.2, S-2.4, S-2.5, S-2.13, S-2.28, S-10, S-11, S-16, S-20.

### S-2.10 Reverting a staged edit: `POST /admin/config-revert`

**Status:** planned, not yet built
**What it does.** Deletes the staged files. `gateway.toml`, `gateway.secrets.toml` and the profile selection are untouched.
**Inputs.** None.
**Outputs.** 200 `{"reverted": [<path of each staged file deleted>]}`; an empty list when nothing was staged. In Workshop's panel the page announces the revert (C-8.2).
**Errors.** A staged file cannot be deleted: 500, code `config_write_error`, naming the files left. Access: as S-2.6.
**Related.** C-8.2, C-8.5, S-2.7, S-2.9.

### S-2.11 Settings changed only by editing `gateway.toml`

**Status:** planned, not yet built
**What it does.** Six settings can be changed only by editing the file by hand: `[server] bind`, `[server] api_key`, `[server] trust_loopback`, `[local] cache_dir` (which places the program's llama.cpp folder), `[local] llama_server_path` and `[hf] base_url`. The models folder, `[local] models_dir`, is not one of them: it is staged and applied like any other setting (S-2.23). Every program holding the key may stage edits, so otherwise any of them could open access without a key, make the Gateway run another program (a model server placed in a new folder), or send the Hugging Face token to another address. These settings show `changeable: false` (S-2.6); a staged edit that leaves them as they are on disk is accepted. Hand edits take effect at the next start.
**Inputs.** `gateway.toml`.
**Outputs.** None of its own.
**Errors.** A staged edit that changes one: 422 `config_write_rejected` (S-2.7).
**Related.** S-2.6, S-2.7, S-2.21, S-2.23, S-2.25.

### S-2.12 Saved keys are never shown

**Status:** built, tested with the fake server only
**What it does.** The secret settings are `[server] api_key`, each `[[endpoint]] api_key`, `[tools.web_search] api_key`, `[hf] token` and the values in `.env`. Once saved, a secret's value is never returned by any route or shown by any page, and never appears in an error message, a log line or the progress text (C-7.4, C-12.5). Routes report instead `status`: `set`, `missing`, or `reenter` (a saved key that cannot be read, S-2.14); and `hint`: for a value longer than 10 characters its first 3 characters, `…` and its last 4 (`sk-…6789`), otherwise `••••`; null when there is none. This holds for `GET /admin/config` (S-2.6), the review (S-2.8), `GET /admin/env` (S-2.3), the endpoint list (S-16) and the Hugging Face token route (S-17), whose `PUT` and `DELETE` stage the change like any setting (S-2.7). The Gateway's own key is still written to the discovery file and the Settings URL, as the contract requires (C-1.2, C-8.3).
**Inputs.** None.
**Outputs.** `status` and `hint` in place of values.
**Errors.** None of its own.
**Related.** C-1.2, C-7.4, C-8.3, C-12.5, S-2.3, S-2.6, S-2.8, S-2.14, S-16, S-17.

### S-2.13 Keys entered on the Settings page are stored encrypted

**Status:** built, tested with the fake server only
**What it does.** A new key sent in a staged edit (S-2.7) for `[[endpoint]] api_key`, `[tools.web_search] api_key` or `[hf] token` is held encrypted in `gateway.secrets.toml.next` and, when applied, moved into `gateway.secrets.toml`; any value that setting had in `gateway.toml` is removed by the same apply. The key never appears in plain text in a file the Gateway writes.
- Each key is encrypted with AES-256-GCM under a fresh random 12-byte nonce at every write, and bound to the setting it belongs to, so a value moved to another setting's entry does not decrypt.
- The encryption key is 32 random bytes kept in `<home>/.runvil/secret.key` as 64 lower-case hexadecimal characters (surrounding spaces and line ends allowed). It is created the first time a key is saved and none exists, written to a temporary file and renamed, made readable by its owner only (mode 0600) on Linux and macOS, and never replaced while it exists.
- The store holds one entry per saved key: the setting it belongs to, a format version (1), the nonce and the encrypted value, and when it was saved. Removing an endpoint removes its key in the same apply.
- Saved keys are read at start-up and after each apply. Which value wins when the file also gives one: S-2.2.
**Inputs.** Staged keys.
**Outputs.** `gateway.secrets.toml`; `<home>/.runvil/secret.key`.
**Errors.** Saving while the key file is damaged: the apply fails with 500 `config_write_error`, `<path> is damaged (it should hold 64 hex characters)`, and the file is not replaced, so the other keys stay readable. Keys that cannot be read: S-2.14.
**Related.** S-2.2, S-2.7, S-2.9, S-2.12, S-2.14.

### S-2.14 A saved key that cannot be read

**Status:** built, tested with the fake server only
**What it does.** When the key file is missing or damaged, an entry's format version is unknown, its nonce is not 12 bytes, it does not decrypt, or its value is not UTF-8, that key reads as "must be entered again": its `status` is `reenter`, it counts as not set, and a warning is logged. The Gateway still starts and serves; this is never an error answer by itself. Entering the key again (staged and applied) fixes it. With the key file missing, the next saved key creates a new one; keys saved under the lost one stay unreadable until entered again.
**Inputs.** The store and the key file.
**Outputs.** `status: "reenter"`; a log warning.
**Errors.** None of its own; what a request to an endpoint without a usable key answers: S-16.
**Related.** S-2.12, S-2.13, S-16.

### S-2.15 The Gateway's own key when `gateway.toml` has none

**Status:** planned, not yet built
**What it does.** The Gateway always has a non-empty key. The first-run file holds a fresh random key (C-12.1). When a configuration has no `[server] api_key` at all and no key was generated before, the Gateway makes a random key of 64 lower-case hexadecimal characters, saves it encrypted (S-2.13) as `server.api_key`, and uses it from then on, so it stays the same across restarts; it is never written to `gateway.toml`. A log line says a key was generated and saved, never the key. A key written in the file later wins (S-2.2).
**Inputs.** `[server] api_key`; the saved keys.
**Outputs.** The key in effect, published as C-1.2 says.
**Errors.** An empty key: S-2.5.
**Related.** C-1.2, C-10.1, C-12.1, S-2.2, S-2.5, S-2.13.

### S-2.16 The program's folders

**Status:** built, tested with the fake server only
**What it does.** Everything the Gateway writes for itself is under the program's folder `<home>/.runvil` (C-1.1), apart from a configuration file named with `--config` or `RUNVIL_GATEWAY_CONFIG` and its companions (S-2.1):

| Folder | What is in it | Described in |
|---|---|---|
| `<home>/.runvil` | The default `gateway.toml` and its companions; `secret.key`; `hf-cache-history.toml` | C-12.1, S-2.13, S-2.17 |
| `<home>/.runvil/run` | The discovery file and locks; the record of running model servers | C-1.2 to C-3.4, S-1.14 |
| `<home>/.runvil/logs` | `gateway.log`; one log per model server start | C-12.5, S-1.12 |
| `<home>/.runvil/runtime` | Processor-only copies of the model server | S-1.16 |
| `<models_dir>` | Downloaded models | C-12.4, S-18 |
| `<cache_dir>/llama.cpp` | The program's own llama.cpp install | S-13 |

`<cache_dir>` is `[local] cache_dir`, `<home>/.runvil` by default (C-12.4); only a hand edit can change it (S-2.11). `<models_dir>` is `[local] models_dir`, `<cache_dir>/models` by default (C-12.4); the Settings page can change it by staging and applying an edit (S-2.7, S-2.9), and the new folder is used from the next download, and for listings and Remove from disk from then on. Changing either moves no files: models or the llama.cpp install left in an old folder are no longer found there (models in an old models folder can be listed again by adding it as a scan folder, S-19). Folders are created when first needed. Other sections place their own files in these folders (saved conversations, S-10; links to other apps' model files, S-19). The Gateway only reads the Hugging Face cache (S-2.17) and other apps' model folders (S-19), and never writes, creates or deletes anything there.
**Inputs.** `[local] cache_dir`, `[local] models_dir`; the home folder.
**Outputs.** The folders above.
**Errors.** A `cache_dir` or `models_dir` refused by S-2.18, S-2.19 or S-2.20 makes the configuration invalid at start-up, or refuses the staged edit (S-2.7).
**Related.** C-1.1, C-12.4, C-12.5, S-1.12, S-1.14, S-1.16, S-2.11, S-13, S-18, S-19.

### S-2.17 The Hugging Face cache location (read only)

**Status:** built, tested with the fake server only
**What it does.** `[hf] cache_dir` names the Hugging Face hub cache the Gateway reads models from (S-19). It is never written to: nothing is created, changed or deleted in it. Left out, it is `HF_HUB_CACHE`, else `<HF_HOME>/hub`, else `<home>/.cache/huggingface/hub` (S-2.2).
- **The report.** `settings["hf.cache_dir"]` in `GET /admin/config` adds: `home_dir` (the folder above the cache when the cache's own folder is named `hub`, in any letter case, else the cache folder itself; `HF_HOME` when that variable decides); `hub_dir` (the cache folder); `xet_dir` (`HF_XET_CACHE`, else `<HF_HOME or <home>/.cache/huggingface>/xet` when `HF_HUB_CACHE` decides, else `<home_dir>/xet`); `exists` (`home_dir` is a folder); `writable` (it exists and is not marked read-only; nothing is written to find out); `free_bytes` (free space on its drive; null when it does not exist); `set_by` (the environment variable that decides it, or null). It is `changeable` only while no variable decides it.
- **Checks on a staged value**, in order: blank: `Choose a cache folder.`; another computer or a device (S-2.18): `A network or device path can't be the Hugging Face cache: only folders on this computer's drives may be named (Windows would contact the computer it names).`; a leading `~` is the home folder; not absolute: `The Hugging Face cache folder must be an absolute path.`; another app's private folder (S-2.19); a bare drive or `/`: `Choose a folder inside the filesystem or drive root.`; inside a system folder (S-2.19): `System folders cannot be used for model downloads.`; a credential or configuration folder (S-2.19): `Credential or config folders cannot be used for model downloads.`; its parent is not a folder: `The parent folder does not exist.`; it exists and is not a folder: `The selected cache location is not a folder.`; overlap (S-2.20). A folder that does not exist yet is accepted, reads `exists: false`, and is not created.
- **Earlier locations.** When an applied `[hf] cache_dir` is replaced or removed, the old value goes first in the list `locations` in `<home>/.runvil/hf-cache-history.toml`, at most 16 kept, each once (letter case ignored on Windows), the new value never in it. The list is used only for cache sizes (S-19).
A change takes effect at apply, from the next listing of models.
**Inputs.** `[hf] cache_dir`; `HF_HUB_CACHE`, `HF_HOME`, `HF_XET_CACHE`.
**Outputs.** The cache location and its report.
**Errors.** A failed check: 422 `config_write_rejected` with its message (S-2.7); at start-up, an invalid configuration (S-2.4). While a variable decides it: 422 `set_by_environment` (S-2.7).
**Related.** S-2.2, S-2.6, S-2.7, S-2.18 to S-2.20, S-19.

### S-2.18 Paths on other computers and devices are refused

**Status:** built, tested with the fake server only
**What it does.** A folder or file path whose text (surrounding spaces removed, a leading `~` or `~/...` read as the home folder) names another computer or a device is refused from the text alone, before any file call, so the computer it names is never contacted (Windows would send the user's login details to it). On Windows that is a path beginning with two `\` or `/` characters in any mix, or with `\??\`. The rule applies to `[local] cache_dir`, `[local] models_dir`, `[local] llama_server_path`, `[hf] cache_dir`, `[local] scan_dirs` and `--scan-dir` (S-19, S-1.5), each `[[local_model]]` `source` that is a path, its projector's `source`, its `chat_template_file`, adapters (S-15), file-valued options in `extra_args` (S-11), download folders (S-18), the folder browser (S-19), and the configuration file's own path.
**Inputs.** Any path a setting, a route or the command line names.
**Outputs.** None of its own.
**Errors.** `<setting> (<path>) is a network or device path; only files and folders on this computer's drives may be named (Windows would contact the computer it names)`, as a problem of S-2.4 (or, for a model, `model "<name>": <what> (<path>) ...`). For `--scan-dir` the folder is skipped with a warning (S-1.5). For the configuration file: start-up stops with `the settings file (<path>) is a network or device path; ...`. A path in a saved list that is refused is left out of every listing without being read.
**Related.** S-1.5, S-2.4, S-2.17, S-2.19, S-11, S-15, S-18, S-19.

### S-2.19 Other apps' private folders, system folders and credential folders

**Status:** built, tested with the fake server only
**What it does.** Three lists of places used by the checks:
- **Other apps' private folders.** A path with a part named as the private data folder of another model-serving app (the names are listed in REQUIREMENTS.md; letter case ignored), judged from the text after `.` and `..` are worked out, and also where it really leads whenever the path is resolved on disk, is refused wherever S-2.18 applies. Nothing in such a folder is read, written, listed or created, and walks through scan folders never enter one.
- **System folders**, for `[hf] cache_dir`, scan folders (S-19) and download folders (S-18): on Windows `%SystemRoot%` (default `C:\Windows`), `%ProgramFiles%` and `%ProgramFiles(x86)%`, letter case ignored; on Linux `/proc`, `/sys`, `/dev`, `/etc`, `/boot`, `/run`; on macOS `/System`, `/Library`, `/dev`, `/etc`, `/private/etc`, `/tmp`, `/private/tmp`, `/var`, `/private/var`. A path equal to one of them or inside it is refused.
- **Credential and configuration folders**, for the same three: any part of the path (letter case ignored) named `.aws`, `.azure`, `.config`, `.docker`, `.gcloud`, `.gnupg`, `.huggingface`, `.kaggle`, `.kube`, `.modelscope`, `.ngc`, `.local`, `.mozilla`, `.pki`, `.thunderbird`, `.ssh`, `.1password`, `.bitwarden`, `.password-store`, `1password`, `bitwarden`, `keychains`, `keyrings`, `mozilla` or `thunderbird`.
**Inputs.** Paths.
**Outputs.** None of its own.
**Errors.** For other apps' private folders: `<setting> (<path>) is inside another app's private folder, which the Gateway never reads or writes.`, as a problem of S-2.4. The other two lists' messages are given where they are used (S-2.17, S-18, S-19).
**Related.** S-2.17, S-2.18, S-18, S-19.

### S-2.20 The program's own folders and the Hugging Face cache must not overlap

**Status:** built, tested with the fake server only
**What it does.** The Gateway deletes files in its own models and llama.cpp folders (S-13, S-19), so neither `[local] models_dir` nor `<cache_dir>/llama.cpp` may be the Hugging Face cache (as set, or as the environment or the default places it, S-2.17), be inside it, or contain it. Paths are compared as absolute paths, following links where the folders exist, with letter case ignored on Windows. This check runs after S-2.18 and S-2.19, so no other computer is asked; a cache placed by an environment variable that S-2.18 or S-2.19 refuses is never asked about and never listed.
**Inputs.** `[local] models_dir`, `[local] cache_dir`; the Hugging Face cache.
**Outputs.** None of its own.
**Errors.** `local.<key> (<folder>) and the Hugging Face cache (<cache>) overlap; the Gateway deletes files in its own folders, so they must be separate folders`, where `<key>` is `models_dir`, or `cache_dir` for the llama.cpp folder, as a problem of S-2.4 (start-up stops, or the staged edit is refused).
**Related.** S-2.4, S-2.16 to S-2.19, S-13, S-19.

### S-2.21 `[server]` settings

**Status:** planned, not yet built
**What it does.**

| Key | Meaning | Default | Takes effect | Described in |
|---|---|---|---|---|
| `bind` | Listen address and port | `127.0.0.1:0` (any free loopback port) | Next start; hand edit only (S-2.11) | C-1.6, C-12.1 |
| `api_key` | The one bearer key | None in the file: S-2.15; never empty | Next start; hand edit only | C-10.1, S-2.12 |
| `trust_loopback` | Admit keyless callers on this computer, to the routes the owner allowed | `true` | Next start; hand edit only | C-10.2, S-3 |
| `request_monitor` | Keep recent requests and replies in memory | `true` | Next request | S-21 |

The new keys for planned features are in S-2.28 to S-2.31.
**Inputs.** `[server]`.
**Outputs.** As each linked behavior says.
**Errors.** `request_monitor` not `true` or `false`: a problem of S-2.4. Others: S-2.5, C-12.1.
**Related.** C-1.6, C-10.1, C-10.2, C-12.1, S-2.11, S-2.15, S-2.28 to S-2.31, S-3, S-21.

### S-2.22 `[timeouts]` settings

**Status:** built, tested with the fake server only
**What it does.** All whole seconds.

| Key | Meaning | Default | Allowed | Takes effect | Described in |
|---|---|---|---|---|---|
| `load_stall_seconds` | A load fails after this long without progress | 600 | at least 1 | Next load | S-1.11 |
| `load_max_seconds` | A load fails after this long in all | 3600 | at least 1 | Next load | S-1.11 |
| `first_token_seconds` | A reply must start within this | 1200 | 0 = no limit | Next request | S-8 |
| `stream_stall_seconds` | Longest gap once a reply has started | 120 | at least 1 | Next request | S-8 |
| `keepalive_seconds` | Keep-alive interval in streams | 5 | at least 1 | Next request | S-8 |
| `queue_wait_seconds` | Longest wait in a model's waiting line | 0 | 0 = no limit | Next request | S-8 |

**Inputs.** `[timeouts]`.
**Outputs.** As each linked behavior says.
**Errors.** As S-2.4.
**Related.** S-1.11, S-2.4, S-8.

### S-2.23 `[local]` settings

**Status:** built, tested with the fake server only
**What it does.**

| Key | Meaning | Default | Takes effect | Described in |
|---|---|---|---|---|
| `cache_dir` | The cache root; the program's llama.cpp install is `<cache_dir>/llama.cpp` | `~/.runvil` | Next start; hand edit only (S-2.11) | S-2.16, C-12.4 |
| `models_dir` | Where downloaded models go | `<cache_dir>/models` | Next download, and listings and Remove from disk from then on | S-2.16, S-18, S-19 |
| `llama_server_path` | An exact model server program | None | Next start; hand edit only | S-1.4, S-13 |
| `scan_dirs` | Extra folders to look for models in | `[]` | Apply | S-19 |
| `max_loaded_models` | Most local models loaded at once; 0 = no limit | 1 | Next load | S-10 |
| `max_queue` | Waiting-line limit per model | Left out: 16 per request slot, at least 64 | Next load | S-8 |
| `idle_unload_seconds` | Unload a model after this long unused; 0 = never | 0 | Apply | S-10 |
| `load_on_request` | Load the model a request names | `false` | Next request | S-10 |
| `idle_unload_save_slots` | Save conversations when unloading for idleness | `true` | Apply | S-10 |
| `idle_unload_requested_only` | Unload for idleness only models a request loaded | `false` | Apply | S-10 |
| `pin_in_memory` | Keep models in memory; never unloaded for idleness | `false` | Next load | S-10, S-11 |
| `reserve_ram` | Hold back memory for the computer | `true` | Next load | S-11 |
| `co_residency` | Several models side by side: `off`, `fit` or `always` | `off` | Next load | S-10 |
| `vram_fraction` | Share of a graphics card a load may use, 0.1 to 1.0 | 0.97 | Next load | S-12 |
| `stats_interval_seconds` | Speed statistics in the log every this many seconds; 0 = off | 10 | Apply | S-21 |
| `embedding_model` | The model that answers embeddings by default | The built-in default | Apply | S-15 |
| `embedding_device` | Where it runs: `auto`, `cpu` or `gpu` | `auto` | Apply | S-15 |

`scan_dirs` is a list; each item is a folder (its subfolders not searched) or a table `{ path = "<folder>", subfolders = true }`. A folder appears once (letter case ignored on Windows). Its checks are S-19's.
**Inputs.** `[local]`.
**Outputs.** As each linked behavior says.
**Errors.** As S-2.4, with: `local.co_residency must be off, fit, or always`; `local.vram_fraction must be from 0.1 to 1.0 (the share of a graphics card a model may use)`; `local.embedding_device must be auto, cpu, or gpu`; the limits on `idle_unload_seconds` in S-10.
**Related.** C-12.4, S-1.4, S-2.4, S-2.11, S-2.16, S-8, S-10 to S-13, S-15, S-19, S-21.

### S-2.24 `[downloads]` settings

**Status:** built, tested with the fake server only
**What it does.**

| Key | Meaning | Default | Takes effect | Described in |
|---|---|---|---|---|
| `hub` | Where models are listed and downloaded from: `huggingface` or `modelscope` | Left out: chosen automatically | Next listing or download | S-17, S-18 |
| `transport` | How files are fetched: `http`, `xet` or `auto` | `auto` | Next download | S-18 |
| `speed_limit_mbps` | Download speed limit in Mbit/s (1 Mbit/s is 125,000 bytes a second); 0 = none | 0 | Next download; running ones keep their speed | S-18 |
| `on_request` | Download a model a request names (only with `[local] load_on_request` on) | `false` | Next request | S-18 |

**Inputs.** `[downloads]`.
**Outputs.** As each linked behavior says.
**Errors.** As S-2.4, with: `downloads.hub must be huggingface or modelscope`; `Download transport must be one of: http, xet, auto.`; `downloads.speed_limit_mbps must be a number of Mbit/s above zero, or 0 for no limit` (also for a value that is not finite).
**Related.** S-2.4, S-17, S-18.

### S-2.25 `[hf]` settings

**Status:** built, tested with the fake server only
**What it does.**

| Key | Meaning | Default | Takes effect | Described in |
|---|---|---|---|---|
| `base_url` | The Hugging Face address (a mirror may be named) | `https://huggingface.co` | Next start; hand edit only (S-2.11) | S-17 |
| `cache_dir` | The Hugging Face hub cache, read only | From `HF_HUB_CACHE`, `HF_HOME` or `~/.cache/huggingface/hub` | Apply | S-2.17 |
| `token` | The Hugging Face token (secret) | None; `HF_TOKEN` stands in (S-2.2) | Next request to Hugging Face | S-2.12, S-2.13, S-17, S-18 |

**Inputs.** `[hf]`.
**Outputs.** As each linked behavior says.
**Errors.** As S-2.4 and S-2.17.
**Related.** S-2.2, S-2.11 to S-2.13, S-2.17, S-17, S-18.

### S-2.26 Per-model settings and aliases

**Status:** built, tested with the fake server only
**What it does.** A local model's own settings are keys of its `[[local_model]]` entry: its load settings (S-11), its sampling defaults `default_temperature`, `default_top_p`, `default_top_k`, `default_min_p`, `default_presence_penalty` and `default_repetition_penalty` (S-6), and its companions for vision and helper models (S-14, S-15). Extra names for models are `[[alias]]` entries with `name` and `model` (S-9). Load settings take effect at the model's next load (until then it shows `reload_required`, S-10); sampling defaults and aliases take effect at apply. A model found on disk gets its own settings through a new entry (S-2.7).
**Inputs.** `[[local_model]]`, `[[alias]]`.
**Outputs.** As each linked behavior says.
**Errors.** As S-2.4, with the checks of S-6, S-9 and S-11.
**Related.** S-2.7, S-6, S-9 to S-11, S-14, S-15.

### S-2.27 The existing Gateway's other sections

**Status:** planned, not yet built
**What it does.** The existing format's other sections keep their meaning: `[[endpoint]]` and `[[model]]` (online providers and models, S-16, C-14.1), with the new `[[endpoint]]` key `headers` (extra headers sent with each request, S-16) and the `protocol` values `anthropic` and `gemini` beside `openai`; `[tools.web_search]` (C-6; its `api_key` is a secret, S-2.12); `[stt]` and `[[stt_model]]` (live transcription, C-9); `[[profile]]` (the models loaded at start-up, C-7, S-1.2). Changes to endpoints, online models and web search take effect at apply; changes to speech take effect at the next start; profiles as S-2.9 says. `[[dominion]]` and `[workshop]` are accepted with no effect (S-2.5).
**Inputs.** Those sections.
**Outputs.** As each linked behavior says.
**Errors.** As S-2.4 and S-2.5, with each section's own checks.
**Related.** C-6.1, C-7, C-9, C-12.3, C-14.1, S-1.2, S-2.5, S-2.9, S-16.

### S-2.28 Home-network access

**Status:** planned, not yet built
**What it does.** `[server] lan_access` (`true` or `false`, default `false`) lets phones and other computers at home use the models. When it is on, the Gateway also listens on all of this computer's network addresses, on `[server] lan_port` (a whole number from 1 to 65535; default 0, meaning the port the main listener got). It is switched on or off by applying a staged edit, with no restart; when it is on in the file, the listener starts at each start. Callers arriving this way always need the key (keyless trust is only for this computer, C-10.2), routes for this computer only refuse them with 403 (C-10.4), and the `Host` check of C-1.5 does not apply to them. The main loopback listener and the discovery file are unchanged. When `bind` already names a non-loopback address, `lan_access` has no effect and a log line says so. Switched off, the extra listener stops taking new connections and open ones get up to 10 seconds to finish.
**Inputs.** `[server] lan_access`, `[server] lan_port`.
**Outputs.** The extra listener. `settings["server.lan_access"]` in `GET /admin/config` adds `addresses`: the URLs other computers can use (`http://<address>:<port>` for each of this computer's network addresses), empty while it is off.
**Errors.** The listener cannot start at apply: 500 `apply_reload_failed`, `home-network access could not start: <reason>`, and nothing is written (S-2.9). At start-up the Gateway keeps serving on this computer, logs the reason, and `addresses` stays empty. A `lan_port` out of range, or a value that is not `true`/`false`: a problem of S-2.4.
**Related.** C-1.2, C-1.5, C-1.6, C-10.2, C-10.4, S-2.6, S-2.9, S-3.

### S-2.29 Request size limit

**Status:** planned, not yet built
**What it does.** `[server] max_request_mb` (a whole number, at least 1; default 64) is the largest request body accepted, in MiB (1,048,576 bytes), on every route. A larger request is refused before anything is passed on. A change takes effect from the next request.
**Inputs.** `[server] max_request_mb`; each request's body.
**Outputs.** None of its own.
**Errors.** A body over the limit: 413, type `invalid_request_error`, code `request_too_large`, message `request body is larger than <N> MB (server.max_request_mb)`, in the error envelope (C-11.1). A value below 1 or not a whole number: `server.max_request_mb must be at least 1`, a problem of S-2.4.
**Related.** C-4.4, C-11.1, S-2.4.

### S-2.30 Favourite models

**Status:** planned, not yet built
**What it does.** `[ui] favorite_models` (a list of model names; default empty) puts those models first, marked as favourites and in the list's order, in the Settings page's model lists and pickers (S-20). A name that matches no model is kept and skipped; a name given twice counts once. Marking a favourite on the page stages the change like any setting; it shows once applied. The order of `/v1/models` is not affected.
**Inputs.** `[ui] favorite_models`.
**Outputs.** The page's ordering.
**Errors.** Not a list of text: `ui.favorite_models must be a list of model names`, a problem of S-2.4.
**Related.** S-2.7, S-2.9, S-20.

### S-2.31 Settings of other planned access features

**Status:** planned, not yet built
**What it does.** Two more `[server]` keys belong to features described in section 3: `public_tunnel` (a public address through Cloudflare; `false` by default) and `cors_origins` (websites allowed to call the Gateway; an empty list by default). Their meaning, checks and when a change takes effect are given there.
**Inputs.** `[server] public_tunnel`, `[server] cors_origins`.
**Outputs.** As section 3 says.
**Errors.** As section 3 says.
**Related.** S-3.
