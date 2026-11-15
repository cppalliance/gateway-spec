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
- **Flag: only source is Studio (for the later legal check)** marks a data value (for example a recommended setting for a model family) for which no source from the model's makers was found; "Studio" is the program the proof of concept was modeled on. Where the makers publish a value, the spec uses the makers' value; a flagged value is kept as it is and will be reviewed in a later legal check.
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
7. If no model server program was found, llama.cpp is installed automatically, still in the background (S-1.4, S-13.41).
8. Then the local models of the chosen profile load (S-1.2).

A request that would start a model server while step 6 is still running waits until it has finished; during step 7, S-13.41 says how such requests are answered.
**Inputs.** The command line, the configuration file, the environment.
**Outputs.** A serving Gateway, and a log line giving the address it serves on.
**Errors.** A failure before step 5 (configuration unreadable or invalid, the bind address already in use, and the like): the reason, with its full chain of causes, goes to the log file, no discovery file is written, and the process exits with a non-zero status. Nothing that fails from step 5 on stops the Gateway (S-1.3, S-1.4).
**Related.** C-1.2, C-2.1, C-2.3, C-3.2 to C-3.6, C-3.9, C-12.1, C-12.2, C-12.5, S-2, S-13.

### S-1.2 Start-up models load after the Gateway is already answering

**Status:** planned, not yet built
**What it does.** A profile is the set of models loaded at start-up. Once the Gateway is serving, the start-up clean-up is done and any automatic llama.cpp install has ended (S-1.1, S-13.41), each local model named in the chosen profile's `models` list (`[[profile]]`) is loaded, one at a time, in the list's order, by the same steps as any other load (S-10); a model whose `source` is a Hugging Face model is downloaded first (S-18). Online models need no load, and speech models start as the contract says (C-2.3). While a start-up model is downloading or starting, a request naming it is answered as C-11.3 says, `/admin/status` lists it in `loading_models`, and the progress summary (C-7.4) is busy. Once it is ready it appears in `/v1/models` (C-5.1). Models can still be loaded and unloaded while the Gateway runs (S-10). With no profile chosen, no model loads at start.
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
**What it does.** The Gateway looks for the model server program at start-up (where it looks: S-13), and again after an install, update or switch. Not finding it never stops the Gateway. It logs `no llama-server found (<reason>); local models are unavailable` and keeps serving online models and every other route. When nothing at all was found (no setting or variable names a program, the program's own llama.cpp folder holds no install, and `PATH` has none), the Gateway then installs llama.cpp itself from llama.cpp's official releases, in the background after it is already answering (S-13.41), and uses it once installed. The owner can also start an install from the Settings page's button (S-13.42, S-20.31) or the command line (S-1.6). Until a program is in place, every load of a local model (start-up, request or load route) fails with the reason, for example `could not find llama-server: set [local] llama_server_path in gateway.toml or the RUNVIL_LLAMA_SERVER environment variable`; while the automatic install runs, loads are answered as S-13.41 says.
**Inputs.** `[local] llama_server_path`, `RUNVIL_LLAMA_SERVER`, the program's own llama.cpp folder, `PATH` (S-13).
**Outputs.** A log line; the automatic install (S-13.41); failed loads with the reason.
**Errors.** The failed loads above (how they reach a caller: S-10).
**Related.** S-1.1, S-1.3, S-1.6, S-10, S-13, S-13.41, S-13.42, S-20.31.

### S-1.5 Command-line option `--scan-dir`

**Status:** planned, not yet built
**What it does.** Beside the contract's options (C-3.6), `--scan-dir <folder>` adds folders to look for models in at start-up. It may be given several times, and each value may hold several folders joined by the system's path separator (`;` on Windows, `:` elsewhere); empty parts are ignored. Each folder gets the same checks as a folder added from the Settings page (S-19.15) and is added to the scan folders for this run only: it is never written to `gateway.toml` (S-2.2, S-19.15); a folder already there is not added twice.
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
**Inputs.** The model's settings (its `[[local_model]]` entry and the load request, S-11), its model file and projector, the model server program (S-13).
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
**Related.** S-1.10, S-2, S-10, S-22.15 (engine models have their own limits).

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
**What it does.** Ctrl+C (in a console, or under `--no-tray`, C-3.6) and the other ways to stop (S-1.26) all run the same clean stop: `shutting down` is logged; no new connections are accepted; open connections (streams included) get up to 10 seconds to finish and are then dropped (a stream still open then first gets S-8.7's `gateway_stopping` error event); running downloads are cancelled (S-1.25); every model server is stopped (S-1.20, S-1.21), including ones still loading; the discovery file is removed (C-1.3); the process exits with status 0.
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
**What it does.** Besides Ctrl+C, the Gateway stops through `POST /shutdown` (C-3.7), which answers first and then runs the stop sequence (S-1.24), and through the tray's Quit (C-3.9), which runs the same sequence. So the owner can stop the server without finding its window. A stop button on the Settings page uses `POST /shutdown`; it is shown only when the page is opened in a browser, not in Workshop's panel, which forwards only `/admin/` routes and has its own Quit (S-20.28).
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

The Gateway writes `gateway.toml` only when it creates the first-run default (C-12.1) and when an edit is applied (S-2.9). Loads, unloads, downloads, profile switches and everything else leave it untouched. A setting left out of the file takes its default; the first-run file holds only the contract's settings. An apply keeps the owner's comments and hand layout wherever the edit changes nothing (the owner's decision, ENHANCEMENTS.md E-1.22). When the Gateway writes the first-run file, and when an apply adds a section, the sections are in this order: `config-version`, `[server]`, `[timeouts]`, `[local]`, `[downloads]`, `[hf]`, `[tools]`, `[stt]`, `[ui]`, `[workshop]` (when present), `[[dominion]]`, `[[endpoint]]`, `[[model]]`, `[[local_model]]`, `[[alias]]`, `[[stt_model]]`, `[[profile]]`. The file is read once, at start-up (step 4 of S-1.1); changes made to it by hand take effect at the next start.
**Inputs.** The configuration file and its companions.
**Outputs.** The settings in effect.
**Errors.** A file that cannot be read or fails a check (S-2.4, S-2.5) stops start-up before the Gateway serves, with the reason and the file's path in the log (S-1.1).
**Related.** C-7.3, C-12.1, C-12.2, C-12.3, S-1.1, S-2.3 to S-2.9, S-2.13, E-1.22.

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
**What it does.** A string value may be or contain `${NAME}`, replaced by the environment variable `NAME`; `$$` is a literal dollar sign. References are resolved after the file is parsed and only in string values, never in keys or comments. Before reading the configuration, the Gateway loads the `.env` file beside it into its environment; variables already set in the environment win. The Gateway never writes `.env` (the owner's decision: the Settings page reads `.env` but cannot edit it): keys entered on the Settings page go to the encrypted store instead (S-2.13), and `.env` changed by hand takes effect at the next start. `GET /admin/env` lists the variables without their values, and no route writes `.env`.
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
- it has a key or section this specification does not name. Sections and keys of the existing Gateway's format that are not used yet (`[[dominion]]`, an endpoint's or a model's `dominion`, `[workshop]`, `[local] llama_backend` (S-13.21), a local model's `vram_gb` (S-11.25), an online model's `default_max_tokens` and `tool_dialect` (S-16.2)) are accepted, kept when the file is written, and have no effect; a log line at start-up says so once for each;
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
- `settings`: one entry per setting of S-2.21 to S-2.31, named `<section>.<key>` (for example `local.max_loaded_models`), with `value` (in effect now), `default`, `source` (S-2.2), `applies` (when a change takes effect: `apply`, `next_request`, `next_load`, `next_download` or `next_start`) and `changeable` (false for the settings of S-2.11 and for a setting an environment variable decides). Secret settings, including each endpoint's key as `endpoint.<id>.api_key`, have no `value`: instead `status` (`set`, `missing` or `reenter`) and `hint` (S-2.12). `hf.cache_dir` carries more (S-2.17), and so do `server.lan_access` (S-2.28), `local.scan_dirs` (its folders' status and models, `folders`, S-19.18) and `server.public_tunnel` (S-3.21).
The values in effect can differ from `config` when the file was changed by hand after start-up (S-2.1).
**Errors.** Access: loopback only and the key or the sign-in cookie (C-10.4, S-3). The file cannot be read: 500, type `server_error`, code `config_read_error`.
**Related.** C-8.5, C-10.4, S-2.2, S-2.11, S-2.12, S-2.17, S-2.28, S-3.

### S-2.7 Staging an edit: `PUT /admin/config`

**Status:** planned, not yet built
**What it does.** Checks an edited configuration and keeps it as a staged edit; nothing takes effect until it is applied (S-2.9).
**Inputs.** A body of the same shape as `GET /admin/config`'s answer; `config` is read, and it is the whole configuration, not a part of it. The one other field read is `force`, used only when choosing the embedding model (S-15.39). Secret settings in it:
- `"***"` keeps the current key (staged or applied);
- a `${NAME}` string is written to the file as a reference;
- any other text is a new key: it is held encrypted in `gateway.secrets.toml.next` (S-2.13), and the staged file gets no value for that setting;
- a secret left out, or `null`, is removed (both the file's value and the saved key, when applied).
Changing a provider connection's address clears its key, so it must be entered again: when the edit changes an `[[endpoint]]`'s `base_url` from the current one (staged or applied), that endpoint's key (the saved key, the file's value or a `${NAME}` reference) is removed when applied, unless the same edit gives new key text. `"***"` or a `${NAME}` reference does not keep or bring back a key across an address change; the staged connection shows its key as `missing` (S-2.12) until it is entered again. Hand edits of `gateway.toml` are the owner's own and keep the key.
When the owner saves load settings or sampling defaults on the Settings page for a model found on disk that has no `[[local_model]]` entry (S-18, S-19), the page stages a new entry with the model's listed `name`, its `source` (its file, or `org/repo:QUANT`) and only the saved settings, plus `context = 8192` (the size found models load with, S-11.4) unless the owner set a context, so saving a sampling default does not change the model's context (S-20.30).
In order: a document holding `active_profile` is refused (S-2.5); a change, compared with `gateway.toml` as it is on disk now, to a setting of S-2.11 is refused; a value for `[hf] cache_dir` while an environment variable decides it is refused; the whole result is checked as a load would check it (S-2.4, S-2.5, S-2.17 to S-2.20), with `${VAR}` resolved against the current environment and `.env`. Then `gateway.toml.next` and, when keys changed, `gateway.secrets.toml.next` are written, each to a temporary file renamed into place. Staging again replaces the earlier staged edit (the Hugging Face token route and the endpoint routes instead make their change on top of it, S-17.8, S-16.27, S-16.28). A staged edit stays on disk across restarts until it is applied or reverted.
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
3. `gateway.toml` is replaced by the staged file in one step (written to a temporary file, then renamed over it; where a rename cannot replace a file, the old file is kept under a backup name and put back if the second step fails). The new file keeps the owner's comments, blank lines, order and value spellings wherever the edit changes nothing (the owner's decision, ENHANCEMENTS.md E-1.22). New keys are moved into `gateway.secrets.toml`, removed ones are deleted from it, and the staged files are deleted.
4. Each change takes effect as its `applies` says. `apply`: at once. Online models and endpoints are rebuilt (S-16), as are web search, aliases, favourites and scan folders; a new `[[local_model]]` entry can be loaded; a removed entry whose model is loaded is unloaded once it is answering nothing (S-10); the home-network listener starts or stops. `next_request`, `next_load`, `next_download`: from the next of those. A loaded model whose load settings changed keeps running with the old ones and shows `reload_required` until it is loaded again (S-10, S-11); running downloads keep their settings. `next_start`: changes to `[stt]` and `[[stt_model]]` (C-9) and to the running profile's `models` list; they set `restart_required`. Changes to other profiles only matter when one of them is chosen, so they need no restart.
While an apply runs, the progress summary is busy with the text `applying settings` (C-7.4), and `POST /admin/queue/cancel` stops it if step 3 has not begun. The Gateway never restarts itself: the owner restarts it (the tray's Quit and a new start, or Workshop's restart after a profile switch, C-7.3), and the Settings page shows a restart notice (S-20). Staging, reverting and applying happen one at a time: an edit staged while an apply runs becomes the next staged edit, never lost and never half applied; a revert during an apply cancels the apply first.
**Inputs.** The staged files.
**Outputs.** 200 `{"applied", "reloaded", "restart_required"}`: `applied` false when nothing was staged (then nothing happens); `reloaded` true when any change took effect at once. In Workshop's panel the page announces the apply (C-8.2).
**Errors.** The staged edit no longer passes a check: 422 `config_write_rejected` as S-2.4. A change cannot take effect (step 2): 500, code `apply_reload_failed`, with the reason. Writing fails: 500, code `config_write_error`, and `gateway.toml` stays as it was. Cancelled: 503, code `apply_cancelled`. In each of these cases nothing is written and the staged edit stays for correction, retry or revert. Access: as S-2.6.
**Related.** C-7.3, C-7.4, C-8.2, C-8.5, C-11.2, S-2.4, S-2.5, S-2.13, S-2.28, S-10, S-11, S-16, S-20, E-1.22.

### S-2.10 Reverting a staged edit: `POST /admin/config-revert`

**Status:** planned, not yet built
**What it does.** Deletes the staged files. `gateway.toml`, `gateway.secrets.toml` and the profile selection are untouched.
**Inputs.** None.
**Outputs.** 200 `{"reverted": [<path of each staged file deleted>]}`; an empty list when nothing was staged. In Workshop's panel the page announces the revert (C-8.2).
**Errors.** A staged file cannot be deleted: 500, code `config_write_error`, naming the files left. Access: as S-2.6.
**Related.** C-8.2, C-8.5, S-2.7, S-2.9.

### S-2.11 Settings changed only by editing `gateway.toml`

**Status:** planned, not yet built
**What it does.** Six settings can be changed only by editing the file by hand: `[server] bind`, `[server] api_key`, `[server] trust_loopback`, `[local] cache_dir` (which places the program's llama.cpp folder), `[local] llama_server_path` and `[hf] base_url`. A model's `env` table is also hand-edit only (S-11.24), since it can set the model server's own address and key. The models folder, `[local] model_storage_dir`, is not one of them: it is staged and applied like any other setting (S-2.23). Every program holding the key may stage edits, so otherwise any of them could open access without a key, make the Gateway run another program (a model server placed in a new folder), or send the Hugging Face token to another address. These settings show `changeable: false` (S-2.6); a staged edit that leaves them as they are on disk is accepted. Hand edits take effect at the next start. A provider connection's address (`[[endpoint]] base_url`) is not one of them: it can be staged, but changing it clears that connection's key, which must be entered again (S-2.7, S-16.27), so a program holding the Gateway's key cannot send a saved provider key to an address of its choosing. A connection's address on this computer or the home network (a local server such as Ollama) can only be written by hand (S-16.24).
**Inputs.** `gateway.toml`.
**Outputs.** None of its own.
**Errors.** A staged edit that changes one: 422 `config_write_rejected` (S-2.7).
**Related.** S-2.6, S-2.7, S-2.21, S-2.23, S-2.25, S-16.27.

### S-2.12 Saved keys are never shown

**Status:** built, tested with the fake server only
**What it does.** The secret settings are `[server] api_key`, each `[[endpoint]] api_key`, `[tools.web_search] api_key`, `[hf] token` and the values in `.env`. Once saved, a secret's value is never returned by any route or shown by any page, and never appears in an error message, a log line or the progress text (C-7.4, C-12.5). Routes report instead `status`: `set`, `missing`, or `reenter` (a saved key that cannot be read, S-2.14); and `hint`: for a value longer than 10 characters its first 3 characters, `…` and its last 4 (`sk-…6789`), otherwise `••••`; null when there is none. This holds for `GET /admin/config` (S-2.6), the review (S-2.8), `GET /admin/env` (S-2.3), the endpoint list (S-16) and the Hugging Face token route (S-17.8), whose `PUT` and `DELETE` stage the change like any setting (S-2.7), merged into the staged edit when there is one rather than replacing it. The Gateway's own key is still written to the discovery file and the Settings URL, as the contract requires (C-1.2, C-8.3).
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
| `<home>/.runvil` | The default `gateway.toml` and its companions; `secret.key`; `hf-cache-history.toml`; `download-folders.toml`; `api-keys.toml` (planned); `cloudflared/` (planned) | C-12.1, S-2.13, S-2.17, S-18.24, S-3.16, S-3.21 |
| `<home>/.runvil/run` | The discovery file and locks; the record of running model servers | C-1.2 to C-3.4, S-1.14 |
| `<home>/.runvil/logs` | `gateway.log`; one log per model server start | C-12.5, S-1.12 |
| `<home>/.runvil/runtime` | Processor-only copies of the model server; `llama-slots` (saved conversations); `chat-templates`; links to Ollama's model files (S-19.12) | S-1.16, S-10.18, S-6.20, S-11.19, S-19.12 |
| `<model_storage_dir>` | Downloaded models; `npu` (planned) | C-12.4, S-18, S-22 |
| `<cache_dir>/llama.cpp` | The program's own llama.cpp install | S-13 |
| `<cache_dir>/engines` | Other engines and their private Linux environment (planned) | S-22 |

`<cache_dir>` is `[local] cache_dir`, `<home>/.runvil` by default (C-12.4); only a hand edit can change it (S-2.11). `<model_storage_dir>` is `[local] model_storage_dir`, `<cache_dir>/models` by default (C-12.4); the Settings page can change it by staging and applying an edit (S-2.7, S-2.9), and the new folder is used from the next download, and for listings and Remove from disk from then on. Changing either moves no files: models or the llama.cpp install left in an old folder are no longer found there (models in an old models folder can be listed again by adding it as a scan folder, S-19). Folders are created when first needed. Other sections place their own files in these folders (saved conversations, S-10; links to other apps' model files, S-19). The Gateway only reads the Hugging Face cache (S-2.17) and other apps' model folders (S-19), and never writes, creates or deletes anything there.
**Inputs.** `[local] cache_dir`, `[local] model_storage_dir`; the home folder.
**Outputs.** The folders above.
**Errors.** A `cache_dir` or `model_storage_dir` refused by S-2.18, S-2.19 or S-2.20 makes the configuration invalid at start-up, or refuses the staged edit (S-2.7).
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
**What it does.** A folder or file path whose text (surrounding spaces removed, a leading `~` or `~/...` read as the home folder) names another computer or a device is refused from the text alone, before any file call, so the computer it names is never contacted (Windows would send the user's login details to it). On Windows that is a path beginning with two `\` or `/` characters in any mix, or with `\??\`. The rule applies to `[local] cache_dir`, `[local] model_storage_dir`, `[local] llama_server_path` and `RUNVIL_LLAMA_SERVER` (S-13.1), `[hf] cache_dir`, `[local] scan_dirs` and `--scan-dir` (S-19, S-1.5), each `[[local_model]]` `source` that is a path, its projector's `source`, its `chat_template_file`, adapters (S-15), file-valued options in `extra_args` (S-11), download folders (S-18), the folder browser (S-19), and the configuration file's own path.
**Inputs.** Any path a setting, a route or the command line names.
**Outputs.** None of its own.
**Errors.** `<setting> (<path>) is a network or device path; only files and folders on this computer's drives may be named (Windows would contact the computer it names)`, as a problem of S-2.4 (or, for a model, `model "<name>": <what> (<path>) ...`). For `--scan-dir` the folder is skipped with a warning (S-1.5). For the configuration file: start-up stops with `the settings file (<path>) is a network or device path; ...`. A path in a saved list that is refused is left out of every listing without being read.
**Related.** S-1.5, S-2.4, S-2.17, S-2.19, S-11, S-15, S-18, S-19.

### S-2.19 Other apps' private folders, system folders and credential folders

**Status:** built, tested with the fake server only
**What it does.** Three lists of places used by the checks:
- **Other apps' private folders.** A path with a part named as the private data folder of another model-serving app (the names are listed in REQUIREMENTS.md; letter case ignored), judged from the text after `.` and `..` are worked out, and also where it really leads whenever the path is resolved on disk, is refused wherever S-2.18 applies. Nothing in such a folder is read, written, listed or created, and walks through scan folders never enter one.
- **System folders**, for `[hf] cache_dir`, scan folders (S-19) and download folders (S-18): on Windows `%SystemRoot%` (default `C:\Windows`), `%ProgramFiles%` and `%ProgramFiles(x86)%`, letter case ignored; on Linux `/proc`, `/sys`, `/dev`, `/etc`, `/boot`, `/run`; on macOS `/System`, `/Library`, `/dev`, `/etc`, `/private/etc`, `/tmp`, `/private/tmp`, `/var`, `/private/var`. A path equal to one of them or inside it is refused.
- **Credential and configuration folders**, for the same three: well-known folders of cloud and developer tools, key stores, password managers and mail or browser profiles. Any part of the path (letter case ignored) with one of these names is refused, at least: cloud and developer tools `.aws`, `.azure`, `.config`, `.docker`, `.gcloud`, `.huggingface`, `.kaggle`, `.kube`, `.local`, `.modelscope`, `.ngc`; keys `.gnupg`, `.pki`, `.ssh`, `keychains`, `keyrings`; password managers `.1password`, `1password`, `.bitwarden`, `bitwarden`, `.password-store`; mail and browser profiles `.mozilla`, `mozilla`, `.thunderbird`, `thunderbird`. **Flag: only source is Studio (for the later legal check)** (the exact list).
**Inputs.** Paths.
**Outputs.** None of its own.
**Errors.** For other apps' private folders: `<setting> (<path>) is inside another app's private folder, which the Gateway never reads or writes.`, as a problem of S-2.4. The other two lists' messages are given where they are used (S-2.17, S-18, S-19).
**Related.** S-2.17, S-2.18, S-18, S-19.

### S-2.20 The program's own folders and the Hugging Face cache must not overlap

**Status:** built, tested with the fake server only
**What it does.** The Gateway deletes files in its own models and llama.cpp folders (S-13, S-19), so neither `[local] model_storage_dir` nor `<cache_dir>/llama.cpp` may be the Hugging Face cache (as set, or as the environment or the default places it, S-2.17), be inside it, or contain it. Paths are compared as absolute paths, following links where the folders exist, with letter case ignored on Windows. This check runs after S-2.18 and S-2.19, so no other computer is asked; a cache placed by an environment variable that S-2.18 or S-2.19 refuses is never asked about and never listed.
**Inputs.** `[local] model_storage_dir`, `[local] cache_dir`; the Hugging Face cache.
**Outputs.** None of its own.
**Errors.** `local.<key> (<folder>) and the Hugging Face cache (<cache>) overlap; the Gateway deletes files in its own folders, so they must be separate folders`, where `<key>` is `model_storage_dir`, or `cache_dir` for the llama.cpp folder, as a problem of S-2.4 (start-up stops, or the staged edit is refused).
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
| `model_storage_dir` | Where downloaded models go | `<cache_dir>/models` | Next download, and listings and Remove from disk from then on | S-2.16, S-18, S-19 |
| `llama_server_path` | An exact model server program | None | Next start; hand edit only | S-1.4, S-13 |
| `llama_backend` | The existing format's build choice; accepted and kept with no effect | None | None | S-2.5, S-13.21 |
| `scan_dirs` | Extra folders to look for models in | `[]` | Apply | S-19 |
| `max_loaded_models` | Most local models loaded at once; 0 = no limit | 1 | Next load | S-10 |
| `max_queue` | Waiting-line limit per model | Left out: 16 per request slot, at least 64 | Next load | S-8 |
| `idle_unload_seconds` | Unload a model after this long unused; 0 = never, else at least 60 | 0 | Apply | S-10.15 |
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
**What it does.** `[ui] favorite_models` (a list of model names; default empty) puts those models first, marked as favourites and in the list's order, in the Settings page's model lists and pickers (S-20). A name that matches no model is kept and skipped; a name given twice counts once. Marking a favourite on the page stages the change like any setting; it shows once applied (the owner's decision: a favourite is a setting, so it follows stage, review, then apply, not the at-once rule for loading models). The order of `/v1/models` is not affected.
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

## 3. Access and security

This section says who may call what: the one API key, the few routes programs on this computer may use without it, the Settings page's sign-in link and cookie, the routes kept to this computer, and what the Gateway hides from callers or refuses to let browsers do. The key itself, loopback trust, the sign-in hand-off, the loopback-only tier and the `Host` check are part of the contract (C-1.5, C-8.3, C-10); the behaviors below name those items and describe what goes beyond them or how the owner's decisions narrow them. The error envelope is the contract's (C-11.1); the pages' screens are in section 20.

### S-3.1 Reading and checking the key

**Status:** built, tested with the fake server only
**What it does.** A request carries a key in `Authorization: Bearer <key>` (the scheme `Bearer` in any letter case, the value with surrounding spaces removed) or, when there is no `Authorization` header with the `Bearer` scheme, in `x-api-key: <key>`. The key is compared in constant time with the Gateway's key (`[server] api_key`, always present and never empty: C-12.1, S-2.5, S-2.15) and with the named keys of S-3.16. A match admits the request to every route the caller's address may reach (S-3.4, S-3.5); no other check of the caller is made. A key that is presented and matches nothing is refused, even from this computer and even with `trust_loopback` on (C-10.3). An `Authorization` header of any other scheme counts as presenting a credential: it is never treated as "no key" (C-10.2).
**Inputs.** The `Authorization` and `x-api-key` headers.
**Outputs.** The request admitted, or refused.
**Errors.** 401, type `authentication_error`, code `unauthorized`, with the header `WWW-Authenticate: Bearer`, in the error envelope (C-11.1). Messages: no key where one is needed: `Missing API key: send Authorization: Bearer <key>.`; a wrong key: `Incorrect API key provided.` The request never reaches a model server or a provider.
**Related.** C-1.4, C-10.1, C-10.3, C-11.1, S-2.5, S-2.15, S-3.2, S-3.16.

### S-3.2 Programs on this computer without a key

**Status:** planned, not yet built
**What it does.** With `[server] trust_loopback = true` (the default), a request is let in without a key when it meets the contract's conditions (C-10.2: the peer is loopback, there is no `Authorization` header and no `x-api-key` header, and `Sec-Fetch-Site` is absent, `same-origin` or `none`) and, beyond them, its `Origin` header, when present, is `http://` or `https://` followed by exactly the request's `Host` value. Such a request may use only:
- the model-round routes, for local models only (online models: S-3.7): `POST /v1/chat/completions` (C-4) and its token count `POST /v1/chat/completions/count_tokens`, `POST /v1/completions`, `POST /v1/messages` and `POST /v1/messages/count_tokens`, `POST /v1/responses`, `POST /tokenize` and `POST /detokenize` (section 4);
- the model lists and model details: `GET /v1/models` and `GET /v1/models/{id}` (C-5), `GET /models` and `GET /props` (sections 4 and 9);
- `POST /v1/tools/web_search` (C-6);
- `GET /health` (open to everyone, C-2.1), `GET /config`, `GET /config/` and the page's own files under `/config/` (C-8.1);
- `POST /admin/identity` (S-3.17), from this computer only: it needs no credential, because an app checking whether it talks to the real Gateway must not send its key before it knows.
A trailing `/` makes no difference. Embeddings (`POST /v1/embeddings`) and rerank (`POST /v1/rerank`) need the key. Every other route, asked without a key, answers 401 before the route runs, so nothing is read, changed, loaded or started (a path no route serves, or a wrong method, gets S-4.17's 404 or 405 instead). Within the model-round routes, a keyless request names models exactly: the forgiving names of section 9 and downloads started by a request (S-18) are for key holders only, so a keyless request naming a model no exact name, alias or listed public name matches gets 404 `model_not_found` and nothing is downloaded. Loading the named model on request (`[local] load_on_request`, S-10) works for keyless requests as for any other. With `trust_loopback = false`, every route except `/health` and `/auth` needs the key or the sign-in cookie (S-3.3).
**Inputs.** `[server] trust_loopback` (hand edit only, S-2.11); the peer address; the `Authorization`, `x-api-key`, `Sec-Fetch-Site`, `Origin` and `Host` headers.
**Outputs.** The request admitted or refused.
**Errors.** All 401, type `authentication_error`, code `unauthorized`, with `WWW-Authenticate: Bearer`. A keyless request that meets the conditions but asks for another route: `This route needs the Gateway's API key: send Authorization: Bearer <key>, or open the Settings page from the tray.` A keyless request that fails a condition: the peer is not loopback: `An API key is required: the request did not come from this computer.`; `Sec-Fetch-Site` is `same-site` or `cross-site`: `An API key is required: cross-site browser requests need a key.`; `Origin` does not match: `An API key is required: browser requests from other sites need a key.`; `trust_loopback` is off: S-3.1's missing-key message. A `Host` that is not this computer's is refused earlier, by S-3.5.
**Related.** C-2.1, C-4, C-5, C-6, C-8.1, C-10.2, S-2.11, S-3.1, S-3.3, S-3.5, S-3.6, S-3.7, S-3.17, S-4, S-9, S-10, S-15, S-18.

### S-3.3 The Settings page's sign-in link and cookie

**Status:** planned, not yet built
**What it does.** The owner's pages get in only through the Settings URL the tray, `--browser`, `--print-url` and a second launch open, `http://127.0.0.1:<port>/auth?key=<key>` (C-3.5, C-3.6, C-3.9, C-8.3). `GET /auth?key=` checks the key against `[server] api_key` and, when it matches, answers 302 to `/config/` with `Cache-Control: no-store` and sets the cookie `runvil-gateway-session` (`HttpOnly; SameSite=Lax; Path=/`, no expiry date, so it ends when the browser closes). The cookie's value proves the key without containing it and is made with a secret chosen at each start, so after the Gateway restarts, or after its key changes, an open page must be opened again from the tray. The cookie is accepted in place of the key on every route, but only on requests whose `Sec-Fetch-Site` header is present and is `same-origin` or `none`. There is no other way for a page to sign in: no secret written into the page, no password sign-in and no desktop-app sign-in.
**Inputs.** `GET /auth?key=<key>`; the `Cookie` and `Sec-Fetch-Site` headers.
**Outputs.** The redirect and the cookie; requests admitted with the cookie.
**Errors.** A missing or wrong `key`: 401 `unauthorized`, no cookie set. `/auth` from another computer: 403 (C-10.4). A cookie on a request without an acceptable `Sec-Fetch-Site`, or made before a restart: it is ignored, and the request is judged by S-3.1 and S-3.2.
**Related.** C-3.5, C-3.6, C-3.9, C-8.3, C-10.4, S-3.1, S-3.2, S-20.

### S-3.4 Routes for this computer only

**Status:** planned, not yet built
**What it does.** Routes that read secrets, write or delete files, start programs, or show this computer's folders refuse a peer that is not loopback with a bare 403 (no error envelope, C-11.1) before the key is checked, whatever key or cookie it carries. Requests through the home-network listener (S-2.28) and through the public address (S-3.22) count as not loopback. The routes are the contract's (C-10.4: `/shutdown`, `/config` and `/config/*`, `/auth`, `/admin/config*`, `/admin/env`, `/admin/system`, `/admin/hf/*`, `/admin/cloud-models*`, `/admin/reveal`, `/admin/orphans`, `/admin/model-info`, `/admin/chat-templates`) and these management routes:
- keys and online providers: `/admin/api-keys*`, `/admin/identity`, `/admin/endpoints*`, `/admin/providers*`, `/admin/test-endpoint`;
- files and folders: `/admin/library*`, `/admin/model-path`, `/admin/folders*`, `/admin/caches*`, `/admin/adapters*`, `/admin/logs*`, `/admin/requests*`;
- downloads: `/admin/downloads*`, `/admin/download-progress`, `/admin/download-transport`, `/admin/modelscope/*`;
- llama.cpp: `/admin/llama/*`; other engines: `/admin/engines*`.
Every other route is reachable from any peer the listener admits, with the key: the contract's (C-7, `/v1/cache`), the serving routes (`/v1/...`, `/props`, `/slots`, `/metrics`, `/tokenize`, `/detokenize`, `/models...`), and `/admin/load-model`, `/admin/unload-model`, `/admin/load-progress`, `/admin/validate-model`, `/admin/estimate-memory`, `/admin/model-chat-template`, `/admin/validate-chat-template`, `/admin/recommended-sampling`, `/admin/embedding-model*` and `/admin/replies*`. A route added later joins the first list when it reads secrets, writes files, starts programs or shows folders.
**Inputs.** The peer address; which listener the request came through.
**Outputs.** None of its own.
**Errors.** 403 with an empty body.
**Related.** C-3.7, C-8.1, C-10.4, C-11.1, S-2.28, S-3.22.

### S-3.5 The `Host` check

**Status:** planned, not yet built
**What it does.** On the main listener, while it is bound to a loopback address, every request, `/health` included, must name this computer in its `Host` header: `127.0.0.1:<port>`, `[::1]:<port>` or `localhost:<port>` (letter case ignored for `localhost`); any other authority, or none, is refused (C-1.5). This stops a website from pointing its own name at this computer. On the home-network listener (S-2.28) the check does not apply. On the public address's listener (S-3.22) only the public address's own name is admitted.
**Inputs.** The `Host` header; the listener.
**Outputs.** None of its own.
**Errors.** 403 with an empty body (C-1.5, C-11.1).
**Related.** C-1.5, C-11.1, S-2.28, S-3.22.

### S-3.6 What always needs the key or the sign-in cookie

**Status:** planned, not yet built
**What it does.** Keyless requests (S-3.2) never reach these, which are kept to the owner: embeddings and rerank (S-15); online models (S-3.7) and online provider connections (S-16); downloads, started from the download routes or by a request (S-18); `/slots` and `/metrics` (checked before the model is chosen, so the model server is never asked; S-4); choosing or clearing the embedding model and unloading it (S-15); loading and unloading models through the load routes, `POST /models/load` and `POST /models/unload` (S-10); the list of replies in progress and stopping replies (S-8); every settings route (S-2); and every other management route. Every holder of the key or the cookie has the owner's full powers, with one exception: the request monitor and the load logs (the log routes) are for the Settings page's sign-in cookie only, never for the key alone (S-21.2). Inside Workshop's panel the page's requests arrive with the key (C-8.4), so the monitor and the log viewer work only when the page is opened in a browser from the tray's sign-in link. There is one owner, and the key is shared by every program given it, until named keys (S-3.16) let the owner give each program its own. Within those powers, the refusals of other computers' and other apps' paths still apply (S-2.18, S-2.19).
**Inputs.** As S-3.1 to S-3.3.
**Outputs.** None of its own.
**Errors.** A keyless request: as S-3.2. A request with the key but not the cookie on the monitor or log routes: S-21.2.
**Related.** C-8.4, S-2, S-2.18, S-2.19, S-3.2, S-3.7, S-3.16, S-4, S-8, S-10, S-15, S-16, S-18, S-21, S-21.2.

### S-3.7 Online models need the key

**Status:** built, tested with the fake server only
**What it does.** A request without the key or the cookie never uses the owner's provider keys. When a keyless request on a model-round route (S-3.2) names an online model (S-16), it is refused after the model is chosen (so an unknown name still gets 404 first) and before anything is sent, queued or registered for stopping; the provider is never contacted. Online models are still listed to keyless callers in `/v1/models` when they can answer now (C-5.1).
**Inputs.** The request's `model`; its credentials.
**Outputs.** None of its own.
**Errors.** 401, type `authentication_error`, code `unauthorized`, `Online models need the Gateway's API key: send Authorization: Bearer <key>.`
**Related.** C-4.4, C-5.1, S-3.2, S-16.

### S-3.8 The Hugging Face token is never lent to programs holding the key

**Status:** built, tested with the fake server only
**What it does.** A program holding the key acts with its own Hugging Face token, never the owner's. For a download (from the download routes, into the models folder or a chosen folder, S-18), the token used is: the caller's `X-Runvil-HF-Token` header (surrounding spaces removed) when it sends a non-empty one; else, for a request with the sign-in cookie (the owner's page), the Gateway's own token (`[hf] token`, `HF_TOKEN`, or the one saved from the page; S-2.2); else (the key) none. The same rule holds for the Hugging Face relay, the token check, the search and model routes, the version list and the progress routes (S-17.5, S-18.13). A token Hugging Face refuses is dropped for the rest of that download (S-18.14). Loading an already downloaded model is not a download and is unaffected (S-10). The owner's decision extends this rule, as a deliberate difference from the program this was modeled on, to the download a load started by a program makes (S-18.13) and to a question about a Hugging Face repo not on the computer (S-9.18): neither uses the owner's saved token for a program holding the key.
**Inputs.** `X-Runvil-HF-Token`; the request's credentials; the Gateway's token.
**Outputs.** The token sent to Hugging Face, or none.
**Errors.** A header value that is not text or is longer than S-17 allows: 400, type `invalid_request_error`, code `malformed_request`, naming `X-Runvil-HF-Token`, before anything starts.
**Related.** S-2.2, S-3.3, S-10, S-17, S-18.

### S-3.9 Real paths hidden from programs holding the key

**Status:** built, tested with the fake server only
**What it does.** A request admitted by the key (the Gateway's or a named one) is not shown where files sit on this computer; a request admitted by the sign-in cookie sees every path as it is. Keyless requests reach none of these routes (S-3.2). In place of a model name that is a location (a model found by its file, section 9), the key holder gets that name's location code (S-3.11):
- `GET /admin/library`: each row's model name; every file path in a row is `""`; paths in a row's error text are replaced (S-3.10);
- `GET /admin/status` and `GET /admin/load-progress` (S-10.22): every model name that is a location, and paths in their error texts;
- `GET /admin/downloads`: each row's model name, and paths in each row's error text;
- `GET /admin/download-progress`: the folder field is `""` and `location_code` gives the folder's code (when no folder exists the folder field is null and there is no code, for every caller);
- `POST /admin/load-model` and `POST /admin/unload-model`: the model name in the answer;
- `GET /admin/system`: the disk reading's `path` is `""` (S-12.10).
Model names that are not locations are shown as they are. Shown to key holders as they are: `GET /admin/config` (S-2.6), `GET /admin/model-path`, the folder routes, the cache routes (`/admin/caches*`) and `POST /admin/reveal` (S-19), the adapter routes (`/admin/adapters*`, S-15.11, S-15.13). The log routes and the request monitor are for the sign-in cookie only (S-21.2), so key holders never reach them. The model lists' public names for models found by their file, for every caller, are section 9's.
**Inputs.** The request's credentials.
**Outputs.** Codes and `<path>` in place of paths, as above.
**Errors.** None of their own.
**Related.** S-2.6, S-3.2, S-3.10, S-3.11, S-9, S-10, S-18, S-19.

### S-3.10 Paths in error texts

**Status:** built, tested with the fake server only
**What it does.** Where S-3.9 hides paths in a text, each path is replaced with `<path>`, in this order: (1) every `file:` or `filesystem:` address (`file://`, `file:///`, optionally `localhost`, optionally a drive letter) not directly after a letter, digit, `_`, `.` or `-`; (2) every absolute path not directly after a letter, digit, `_`, `:`, `/` or `.`: one starting `\\<computer>\` or `\\<computer>/`, a drive `X:\` or `X:/`, or `/`, followed by parts separated by `\` or `/`; (3) then `<path>` followed by one or more runs of (`:`, `;`, `,` or `=`, an optional space, a part) each followed by one or more (`\` or `/`, a part) becomes `<path>` too. A part is text without `\`, `/`, a line break, `"`, `:`, `;`, `,` or `=`, not starting or ending with a space (it may hold spaces), so a path runs on to one of those characters or the end of the text. For example `M.gguf in C:\x\chosen is another version of this file; ...` becomes `M.gguf in <path>; ...`. Web addresses (`https://...`) and ratios (`3/4`) are left alone.
**Inputs.** A text.
**Outputs.** The text with paths replaced.
**Errors.** None.
**Related.** S-3.9.

### S-3.11 Location codes

**Status:** built, tested with the fake server only
**What it does.** A path's location code is `loc:` followed by the first 32 lower-case hexadecimal digits of HMAC-SHA256 of the path's text (UTF-8), keyed with 32 random bytes chosen at each start. The same path gives the same code until the next start; a different path gives a different code; an empty path has none. Codes are taken back: the `model` of `POST /admin/load-model`, `POST /admin/unload-model`, `POST /models/load`, `POST /models/unload`, `GET /admin/status?model=` and `GET /admin/load-progress?model=` (S-10.22) may be a code (and, once S-19.43 is built, the file named to `POST /admin/library/remove`), meaning the listed model whose name gives that code in this run. A code that matches no listed model is treated as a name, and is not found.
**Inputs.** Paths; codes sent back.
**Outputs.** Codes.
**Errors.** A code that matches nothing: 404 `model_not_found`, as any unknown name (S-10).
**Related.** S-3.9, S-10.

### S-3.12 Other websites cannot read the Gateway's answers

**Status:** built, tested with the fake server only
**What it does.** No reply carries an `Access-Control-*` header, except to a website on the allow-list (S-3.19), and those headers in answers from model servers and providers are never passed on. `OPTIONS` requests answer 405, except a preflight from a listed website (S-3.19). So a web page from another site, open in the owner's browser, cannot read any answer, even in a browser too old to send `Sec-Fetch-Site`.
**Inputs.** None.
**Outputs.** Replies without cross-site permissions.
**Errors.** `OPTIONS`: 405.
**Related.** S-3.2, S-3.19.

### S-3.13 Browser protections on the Settings page

**Status:** planned, not yet built
**What it does.** `GET /config/` answers with these headers: `Content-Security-Policy: default-src 'none'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; connect-src 'self'; frame-ancestors 'none'; base-uri 'none'; form-action 'none'`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, `Cache-Control: no-store`, `X-Content-Type-Options: nosniff`, `Permissions-Policy: camera=(), microphone=(), geolocation=()`. The page has no inline script at all (S-20.1), so no nonce is needed: the browser runs only script files served by the Gateway; inline event handlers and `javascript:` links do not run, and the page talks to nothing but the Gateway. The page's other files are served with `X-Content-Type-Options: nosniff`. In Workshop's panel the page reaches the Gateway through Workshop (C-8.2, C-8.4), which serves it from Workshop's own address with Workshop's own policy in place of these headers; the page works under either.
**Inputs.** `GET /config/`.
**Outputs.** The page and its headers.
**Errors.** None of their own.
**Related.** C-8.1, C-8.2, C-8.4, S-3.14, S-3.20, S-20.

### S-3.14 Model descriptions cannot run code on the page

**Status:** planned, not yet built
**What it does.** Text the page shows from outside, above all Hugging Face model cards (which anyone can write), is shown as content only. Scripts, frames, forms, styles that load anything, event-handler attributes and `data-` attributes in it are removed before it is shown; links in it are kept only when they lead to `http:` or `https:` addresses, this page's own paths or anchors, or `mailto:`; nothing in it can trigger one of the page's own actions or send a request carrying the page's sign-in. Together with S-3.13, a model description cannot act as the owner.
**Inputs.** Model cards and other outside text shown on the page.
**Outputs.** The cleaned text.
**Errors.** None.
**Related.** S-3.13, S-17, S-20.

### S-3.15 Keys never reach the logs

**Status:** planned, not yet built
**What it does.** The Gateway's key, named keys, the sign-in cookie, provider keys, the Hugging Face token and the values in `.env` are never written to `gateway.log` (C-12.5), to the model servers' logs (S-1.12), to an error message or to the progress text (C-7.4). The `Authorization`, `x-api-key`, `Cookie` and `X-Runvil-HF-Token` headers are never logged, and the `key` of `/auth?key=` is logged as `<redacted>`. Every line of `gateway.log` also passes through the masking that the load-log routes apply (S-21), so a key written in the common forms (after `--api-key` and similar options, as `name=value` or `"name": "value"`, after `Bearer`, as `user:password@` in an address, or in the well-known key shapes) becomes `<redacted>`. How saved keys are shown on routes and pages: S-2.12.
**Inputs.** Anything logged.
**Outputs.** Log lines without keys.
**Errors.** None.
**Related.** C-7.4, C-12.5, S-1.12, S-2.12, S-21.

### S-3.16 Several named API keys

**Status:** planned, not yet built
**What it does.** The owner can give each program its own key, with an expiry date, and revoke one without changing the others. The Gateway's key (`[server] api_key`) keeps working beside them, is the one in the discovery file and the Settings URL (C-1.2, C-8.3), and cannot be revoked here. A named key opens exactly what the Gateway's key opens (S-3.6), in `Authorization: Bearer` or `x-api-key` (S-3.1). Keys are created at once, not staged, and kept in `<home>/.runvil/api-keys.toml` only as a SHA-256 hash with their name, hint, creation time and expiry; the file is written to a temporary file and renamed, readable by its owner only on Linux and macOS. A key is shown in full only in the answer that creates it.
**Inputs.**
- `POST /admin/api-keys` with `{"name": "<1 to 64 characters>", "expires_at": "<RFC 3339 time>" | null}`.
- `GET /admin/api-keys`.
- `DELETE /admin/api-keys/{id}`.
**Outputs.**
- Create: 201 `{"id", "name", "key", "hint", "created_at", "expires_at"}`, where `key` is `rvgw-` followed by 48 lower-case hexadecimal digits (192 random bits) and `hint` is as S-2.12.
- List: 200 `{"keys": [{"id", "name", "hint", "created_at", "expires_at", "expired"}]}`, oldest first, never a key or its hash.
- Revoke: 200 `{"revoked": "<id>"}`; the key stops working at once.
**Errors.** A missing or blank name, one over 64 characters, an `expires_at` that cannot be read or is already past: 400 `malformed_request`. An unknown `id`: 404, type `invalid_request_error`, code `api_key_not_found`. A request with an expired named key: 401 `unauthorized`, `This API key has expired.`; with a revoked one: 401 `unauthorized`, `Incorrect API key provided.` The file cannot be written: 500, code `config_write_error`, and nothing changes. Access: this computer only (S-3.4), with a key or the cookie.
**Related.** C-1.2, C-8.3, C-10.1, S-2.12, S-3.1, S-3.4, S-3.6.

### S-3.17 Proving it's the real server

**Status:** planned, not yet built
**What it does.** A desktop app on this computer can check that it is talking to this Gateway and not to another program on the same port, without first sending its key to that program. It sends a random challenge; the Gateway answers with a proof made from the challenge and its key, which the app, knowing the key, can make itself and compare. A program that does not know the key cannot answer. The route needs no key or cookie, so the app never sends its key before it knows it is talking to the real Gateway (it is on the keyless list of S-3.2); it gives nothing away, and is for this computer only (S-3.4).
**Inputs.** `POST /admin/identity` with `{"challenge": "<16 to 512 characters>"}`.
**Outputs.** 200 `{"proof", "pid", "version"}`: `proof` is HMAC-SHA256 of the challenge's UTF-8 bytes keyed with the Gateway's key (`[server] api_key`), as 64 lower-case hexadecimal digits; `pid` and `version` as in the discovery file (C-1.2).
**Errors.** A missing, shorter or longer challenge, or a body that is not JSON: 400 `malformed_request`. From another computer: 403 (S-3.4).
**Related.** C-1.2, C-1.4, S-3.2, S-3.4.

### S-3.18 Checking where every request comes from

**Status:** planned, not yet built
**What it does.** Every request whose `Origin` header names a website is checked, whatever key or cookie it carries, not only keyless ones (S-3.2): it is let through only when the origin is the Gateway's own address (`http://` or `https://` followed by the request's `Host`), a website on the allow-list (S-3.19), or the public address while it runs (S-3.21). Requests without an `Origin` header (programs, `curl`, the Harness client, Workshop's server) are unaffected. So a web page open in the owner's browser cannot quietly use the Gateway, even if it learned a key.
**Inputs.** The `Origin` and `Host` headers; `[server] cors_origins`; the public address.
**Outputs.** None of its own.
**Errors.** 403, type `authentication_error`, code `origin_not_allowed`, `Requests from <origin> are not allowed: add it to server.cors_origins to let that website call the Gateway.`, before the route runs.
**Related.** C-4.4, S-3.2, S-3.19, S-3.21.

### S-3.19 Allowing chosen websites

**Status:** planned, not yet built
**What it does.** `[server] cors_origins` (a list of website origins; default empty) lets a web app at another address call the Gateway from a browser. For a request whose `Origin` is on the list, replies carry `Access-Control-Allow-Origin: <that origin>` and `Vary: Origin`, and a preflight `OPTIONS` from it answers 204 with `Access-Control-Allow-Origin`, `Access-Control-Allow-Methods: GET, POST, PUT, DELETE`, `Access-Control-Allow-Headers: Authorization, Content-Type, x-api-key, X-Runvil-HF-Token` and `Access-Control-Max-Age: 600`. No `Access-Control-Allow-Credentials` is sent, so such a site must send the key: keyless trust and the cookie never apply to it (S-3.2, S-3.3). The routes for this computer only stay so (S-3.4). A change takes effect at apply (S-2.9).
**Inputs.** `[server] cors_origins`.
**Outputs.** The headers above.
**Errors.** An item that is not an origin (`http://` or `https://`, a host name or address, an optional port, nothing after it), or `*`: `server.cors_origins: "<value>" is not a website origin (scheme://host[:port], no path; "*" is not allowed)`, a problem of S-2.4.
**Related.** S-2.4, S-2.9, S-2.31, S-3.2 to S-3.4, S-3.12, S-3.18.

### S-3.20 Security headers on every reply

**Status:** planned, not yet built
**What it does.** Every reply of the Gateway, answers, errors, streams and pages alike, carries `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `X-Frame-Options: DENY` and `Permissions-Policy: camera=(), microphone=(), geolocation=()`, so browsers apply their extra protections to every answer. The Settings page adds its own (S-3.13).
**Inputs.** None.
**Outputs.** The headers.
**Errors.** None.
**Related.** C-2.2, S-3.13.

### S-3.21 A public address through Cloudflare

**Status:** planned, not yet built
**What it does.** `[server] public_tunnel` (`true` or `false`, default `false`) gives the Gateway a temporary public address, so its models can be reached from anywhere without setting up the router. When on, the Gateway runs Cloudflare's free `cloudflared` program as a quick tunnel and reports the `https://<name>.trycloudflare.com` address it gets. The owner's conditions:
- **Off by default.** The first-run file never turns it on, and nothing turns it on by itself.
- **Turned on only by the owner** (the owner's decision): by editing `gateway.toml` by hand, or by staging and applying `public_tunnel = true` from the Settings page opened in a browser with the sign-in cookie (S-3.3). A program holding the key, and the page inside Workshop's panel (whose calls arrive with the key, C-8.4), may turn it off but not on.
- **Refused without an API key:** the Gateway always has a non-empty key (S-2.15), and every request through the public address needs it (S-3.22).
- **Never turned on in tests:** tests use a stand-in for `cloudflared` (REQUIREMENTS.md).
`cloudflared` is the program's own copy in `<home>/.runvil/cloudflared/`, downloaded from Cloudflare's official releases (about 30 MB) the first time the tunnel is turned on, never before. Switching on or off takes effect at apply, without a restart; when it is on in the file, the tunnel starts at each start. The tunnel stops when it is turned off and when the Gateway stops (S-1.24).
**Inputs.** `[server] public_tunnel`; the request's credentials when staging or applying.
**Outputs.** `settings["server.public_tunnel"]` in `GET /admin/config` adds `state` (`off`, `starting`, `running` or `failed`), `address` (the public URL while `running`, else null) and `error` (the reason while `failed`, else null).
**Errors.** Staging or applying an edit that turns it on, from a request without the sign-in cookie: 403, type `authentication_error`, code `sign_in_required`, `Only the owner can turn on the public address: open the Settings page from the tray, or edit gateway.toml.`, and nothing is staged or applied. `cloudflared` cannot be downloaded or started at apply: 500 `apply_reload_failed`, `the public address could not start: <reason>`, and nothing is written (S-2.9). At start-up, or if `cloudflared` exits later: the Gateway keeps serving on this computer, `state` is `failed` with the reason, and a log line says so; it is not restarted until the next apply or start. A value that is not `true` or `false`: a problem of S-2.4.
**Related.** C-8.4, C-12.1, S-1.24, S-2.4, S-2.9, S-2.11, S-2.15, S-2.31, S-3.3, S-3.22.

### S-3.22 Requests through the public address

**Status:** planned, not yet built
**What it does.** The tunnel reaches the Gateway on a listener of its own, on a loopback port used for nothing else. Requests arriving there are treated as coming from another computer, although `cloudflared` runs on this one: they always need the key (keyless trust never applies, S-3.2), the routes for this computer only refuse them (S-3.4), the sign-in cookie is not accepted, and only the public address's own name is admitted in `Host` (S-3.5). The main listener and the discovery file are unchanged.
**Inputs.** Requests through the tunnel.
**Outputs.** As for a caller on another computer.
**Errors.** As S-3.1 (401) and S-3.4 (403).
**Related.** C-10.2, C-10.4, S-3.2 to S-3.5, S-3.21.

## 4. Serving routes for local models

This section covers the routes programs use to talk to local models: how a request's model is chosen, how a request reaches the model server and its reply comes back, the OpenAI, Anthropic and llama-server routes served, the model server's information routes, the body of `/health`, unknown routes, and the status and code each failure gets. The streamed chat round, the error envelope and the status table are the contract's (C-4, C-11); the behaviors below name those items and describe what goes beyond them. Who may call each route is section 3's; request clean-up is section 5's, thinking and sampling 6's, tool calls 7's, streaming, waiting, cancelling and "too long" 8's, the model list's rows and model names 9's, loading 10's, embeddings and rerank 15's, and online models 16's.

### S-4.1 How a request's model is chosen

**Status:** built and tested with a real model
**What it does.** Each route in this section that serves one model picks it from the request's `model`: the body's `model` on `POST` routes, the `model` query parameter on `GET /props`, `/metrics` and `/slots`. (Counting a chat's tokens, `/metrics` and `/slots` use only loaded models and have their own rule: S-4.5, S-4.12. Embeddings and rerank: S-15.)
- **`model` given:** it must be a string. It is matched against every model's exact name (letter case counts), then as section 9 says (aliases, public names of models found by their file, forgiving names, location codes, and which routes accept each). A match on an online model is served as section 16 says (keyless callers: S-3.7).
- **`model` missing or `null`:** when the Gateway knows exactly one model in all (local and online, every model a request could name), that model is used. Otherwise the one local model whose model server is running is used.
- A chosen local model that is not loaded is loaded for the request or refused, as S-10 says (`[local] load_on_request`); a loaded model whose model server has died is started again (S-1.17).
A request whose body fails S-4.2's checks is refused before any model is chosen.
**Inputs.** `model`; the models the Gateway knows; which model servers are running.
**Outputs.** The chosen model; the request then goes on as its route says.
**Errors.** `model` not a string: 400 `malformed_request`, ``model` must be a string``. No model matches (an empty string included): 404 `model_not_found`, ``The model `<name>` does not exist.``. `model` missing, several models known and no model server running: 400 `malformed_request`, ``No model loaded. Load one with POST /admin/load-model first, or name one in `model`.``. `model` missing and several model servers running: 400 `malformed_request`, ``model` is required when more than one model is loaded``. Statuses and types: S-4.19.
**Related.** C-4.1, S-1.17, S-3.7, S-3.11, S-4.2, S-4.5, S-4.12, S-4.19, S-9, S-10, S-15, S-16.

### S-4.2 Passing a request to a local model and its reply back

**Status:** built and tested with a real model
**What it does.** These routes, for a local model, are passed to the same path on the chosen model's server:

| Route | Waits for a request slot (S-8) | Gets a request id (S-8) |
|---|---|---|
| `POST /v1/chat/completions` | yes | yes |
| `POST /v1/completions` | yes | yes |
| `POST /v1/messages` | yes | yes |
| `POST /v1/messages/count_tokens` | no | no |
| `POST /v1/responses` | yes | yes |
| `POST /tokenize` | no | no |
| `POST /detokenize` | no | no |
| `GET /props` | no | no |

Every one of them counts as a request in progress on its model while it runs (S-8, S-10). The model server answers these routes itself; the Gateway does not translate between formats for local models.
- **The request sent:** the JSON body, with `model` set (or added) to the chosen model's name, the name its model server was started with (S-1.7). The fields the Gateway reads itself are removed, and the clean-up of section 5 applies; every other field keeps its value, and object keys keep the order the caller sent them in (a changed value stays where its key was; an added key goes last). The only headers are `Authorization: Bearer <model server key>` and `Content-Type: application/json`: nothing from the caller's headers, the Gateway's key and cookies included, reaches a model server.
- **The reply:** the model server's status and `Content-Type` are passed on; its other headers are not (so no `Access-Control-*` header reaches a browser, S-3.12). An event-stream reply (`Content-Type` starting `text/event-stream`) also gets `Cache-Control: no-cache` and `X-Accel-Buffering: no`. Every reply carries the headers of S-3.20. The body is passed on as it arrives, without waiting for the whole reply; streamed events keep their `event:` names. A successful body is passed on unchanged except where its route's entry, or sections 5 to 8, say otherwise. A failing one: S-4.18.
- **A caller that goes away:** the request to the model server is dropped, so the model server stops working on it (S-8).
**Inputs.** The request body; the chosen model (S-4.1).
**Outputs.** The model server's answer, relayed.
**Errors.** The body is not JSON: 400 `malformed_request`, `request body is not valid JSON: <detail>`. It is JSON but not an object: 400 `malformed_request`, `request body must be a JSON object`. A body over the size limit: S-2.29. The model server cannot be reached: S-1.13. The model server's own error answers: S-4.18. Statuses and types: S-4.19.
**Related.** C-4.1, C-4.2, S-1.7, S-1.13, S-2.29, S-3.12, S-3.20, S-4.1, S-4.18, S-4.19, S-5, S-8, S-10.

### S-4.3 Chat completions, beyond the contract

**Status:** built and tested with a real model
**What it does.** `POST /v1/chat/completions` to a local model serves the contract's streamed model round (C-4.1 to C-4.5) and also any other OpenAI chat-completions request: with `stream` false or missing, the answer is one JSON chat completion, with the model server's status. Along the way: the request is checked and cleaned up (S-5), its sampling and thinking settings are filled in (S-6), tool calls written as text are repaired (S-7), pictures, audio and video are checked and prepared (S-14), and streams, waiting, cancelling and replies that are too long are handled as section 8 says. The extension fields the Gateway reads on this route (`tool_call_retry`, `trim_context`, `tool_call_repair`, `cancel_token`, `conversation_id`, `client_thread_id`, `client_run_id`; S-5 to S-8, S-8.17) never reach the model server (C-16.1); each is opt-in, except `tool_call_repair`, which is on unless the request sends `false` (S-7.1).
**Inputs.** An OpenAI chat-completions request.
**Outputs.** An OpenAI chat completion, plain or streamed (C-4.2).
**Errors.** As S-4.1, S-4.2, sections 5 to 8, and S-4.19.
**Related.** C-4.1 to C-4.5, C-16.1, S-4.1, S-4.2, S-4.19, S-5, S-6, S-7, S-8, S-14.

### S-4.4 Old-style completions: `POST /v1/completions`

**Status:** built and tested with a real model
**What it does.** For a local model, after the model is chosen (S-4.1) and before it is loaded or waits for a slot, the request is checked, in this order, and the first problem is reported:
1. `prompt` (`null` counts as missing) must be a string, a list, or an object with a `prompt_string` key, and must not be missing, an empty string or an empty list.
2. Options the model server would ignore are refused: `echo` set to anything "true" (`true`, a number other than 0, a non-empty string, list or object); `suffix` "true" in the same sense; `best_of` set (not `null`) to a value other than 1 and other than `n_cmpl` (or, when `n_cmpl` is not set, `n`).
3. `max_tokens`, when present and not `null`, must be a whole number of at least 0 (0 is accepted).

Then, once the model is loaded:
- **Default reply length:** a missing or `null` `max_tokens` is set to the context size the model runs with (as the model server reported at load), else 32,768. A given value is sent unchanged; `max_completion_tokens` is not looked at.
- Sampling defaults are filled in as section 6 says.
- **Plain replies** (status 200): every `"id":"chatcmpl-` (also with a space after the colon) becomes `"id":"cmpl-`; nothing else changes.
- **Streamed replies** (status 200, an event stream): the stream is split into events at each blank line. If the request had `stream_options.include_usage: true`, only the ids are changed as above. Otherwise, in each `data:` line holding a JSON object with a `usage` that is not `null`: when its `choices` is an empty list the whole event is dropped; else `usage` is removed and the line rewritten. Ids are then changed. `data: [DONE]`, comments and other lines are kept. A last piece without a blank line is treated the same way at the end of the stream.
- Other replies pass on as S-4.2 and S-4.18 say. The model server gives several answers itself when `n` asks for them.

Online models: section 16.
**Inputs.** An OpenAI completions request: `prompt`, `max_tokens`, `echo`, `suffix`, `best_of`, `n`, `n_cmpl`, `stream`, `stream_options`, and the other fields section 5 lets through.
**Outputs.** An OpenAI completion, plain or streamed, with `cmpl-` ids.
**Errors.** None of these refusals loads a model. A `prompt` of the wrong kind: 400 `malformed_request`, `'prompt' must be a string, an array or a {"prompt_string": ...} object.`. A missing or empty `prompt`: 400 `malformed_request`, `'prompt' is required for completions.`. `echo`: 400 `unsupported_parameter`, `echo is not supported for completions.`; `suffix`: 400 `unsupported_parameter`, `suffix is not supported for completions.`; `best_of`: 400 `unsupported_parameter`, `best_of is not supported for completions.`. `max_tokens` below 0: 400 `malformed_request`, `'max_tokens' must be at least 0.`; not a whole number (a string, a fraction, `true` or `false`): 400 `malformed_request`, `'max_tokens' must be an integer.`. Otherwise as S-4.1, S-4.2 and S-4.19.
**Related.** S-4.1, S-4.2, S-4.18, S-4.19, S-5, S-6, S-8, S-16.

### S-4.5 Counting a chat's tokens: `POST /v1/chat/completions/count_tokens`

**Status:** built and tested with a real model
**What it does.** Gives the number of prompt tokens an OpenAI-style chat would use on a loaded local model, without loading, switching or queueing anything.
- **Clean-up:** a `developer` message counts as `system`; a tool with a `function` object but no `type` gets `"type": "function"`. The content-part checks of section 5 run first.
- **Which model counts:** only local models that are loaded and ready. When `model` (exact name, alias or public name, S-9.11) names one of them, that one. Otherwise, when exactly one is loaded, that one, whatever `model` said (the answer names the model that counted). Otherwise the request is refused.
- **Counting:** `POST /apply-template` to that model's server with `messages` and those of `tools` (when not empty), `tool_choice`, `parallel_tool_calls`, `response_format` and `chat_template_kwargs` that were sent; the `prompt` text it returns is sent to `POST /tokenize` as `{"content": <prompt>, "add_special": true}`, and the count is the length of `tokens`. Each step has 30 seconds. If `/apply-template` answers 500 and the messages are empty or a single `assistant` message, it is tried once more with `{"role": "user", "content": ""}` in front.
- The count takes no request slot, so it neither waits nor stops a reply, and it is not refused while replies are being made. From the moment the model is chosen until the answer, the model counts as having a request in progress, so idle unload and making room for another model leave it alone (S-10).

**Inputs.** A JSON object: `messages` (required, a list of objects in OpenAI chat form); optional `model`, `tools`, `tool_choice`, `parallel_tool_calls`, `response_format`, `chat_template_kwargs`. Other fields are ignored.
**Outputs.** 200 `{"input_tokens": <n>, "model": "<name of the model that counted>"}`.
**Errors.** Body not JSON or not an object, `model` not a string, `messages` missing or not a list (``messages` is required and must be a list``), a message that is not an object, `tools` present and not a list: 400 `malformed_request`. A message whose `content` list holds a part of type `image_url`, `input_image` or `image`: 400 `unsupported_content`, `Cannot count tokens for messages containing images.` (`audio`, `input_audio`: `... containing audio.`; `video_url`, `input_video`, `video`: `... containing video.`; the first kind found wins). No messages and no tools: 400 `empty_prompt`, `Cannot count tokens for an empty prompt.`. No local model loaded: 503 `model_not_loaded` with `Retry-After: 5`, `No GGUF model loaded. Load a GGUF model first.`. Two or more loaded and none named: 400 `malformed_request`, ``model` must name a loaded model when more than one model is loaded``. Either step fails (no answer, another status, no `prompt` text, no `tokens` list): 502 `token_count_failed`, `Unable to count tokens with the loaded model tokenizer.`. Statuses and types: S-4.19.
**Related.** S-3.2, S-4.19, S-5, S-8, S-9, S-10.

### S-4.6 Anthropic Messages: `POST /v1/messages`

**Status:** built and tested with a real model
**What it does.** Anthropic's Messages format (the one Claude Code uses), for a local model, is passed to the model server's own `/v1/messages` (S-4.2), plain or streamed; a streamed reply is Anthropic's event stream, with its `event:` names. Along the way: the request is checked and cleaned up (S-5), sampling and thinking settings are filled in (S-6), `tool_choice` is applied and tool calls written as text are repaired in Anthropic's shapes (S-7), pictures are checked and prepared (S-14), and streams and waiting are handled as section 8 says. The key may be sent as `x-api-key`, as Anthropic's clients do (S-3.1). Errors come in Anthropic's shape (S-4.8). Online models: section 16.
**Inputs.** An Anthropic Messages request.
**Outputs.** An Anthropic message, plain or streamed.
**Errors.** As S-4.1, S-4.2 and S-4.19, in the shape of S-4.8.
**Related.** C-16.1, S-3.1, S-4.2, S-4.8, S-5 to S-8, S-14, S-16.

### S-4.7 Anthropic token counting: `POST /v1/messages/count_tokens`

**Status:** built and tested with a real model
**What it does.** Anthropic's token count, for a local model, is passed to the model server's own `/v1/messages/count_tokens` (S-4.2), after the checks of section 5 and the picture handling of section 14 (a picture link never reaches the model server). It takes no request slot. The answer is the model server's, `{"input_tokens": <n>}`.
**Inputs.** An Anthropic count-tokens request.
**Outputs.** The token count.
**Errors.** As S-4.1, S-4.2 and S-4.19, in the shape of S-4.8.
**Related.** S-4.2, S-4.8, S-5, S-14, S-16.

### S-4.8 Errors in Anthropic's shape on the Anthropic routes

**Status:** built, tested with the fake server only
**What it does.** On `/v1/messages` and `/v1/messages/count_tokens`, every answer that is not 2xx, whether the Gateway's own or the model server's, has Anthropic's error body `{"type": "error", "request_id": null, "error": {"type": "<Anthropic type>", "message": "<message>"}}` with `Content-Type: application/json`, and keeps its status (S-4.19) and any `Retry-After`. The type comes from the status: 400 `invalid_request_error`, 401 `authentication_error`, 403 `permission_error`, 404 `not_found_error`, 409 `conflict_error`, 413 `request_too_large`, 429 `rate_limit_error`, 529 `overloaded_error`, any other `api_error`. The message is the error's `message`, else its text. A body already in Anthropic's shape (from an online Anthropic model) passes as it came. In a stream, an event whose data holds an `error` object not already in Anthropic's shape (the model server's error, or the Gateway's time-limit and cancel events, S-8) becomes `event: error` with the same body; its type is `invalid_request_error` when the model server's error type is `invalid_request_error` or `exceed_context_size_error` (or its code is 400), `rate_limit_error` when it is that, else `api_error`; other events pass unchanged. Refusals made before any route runs (the key checks of S-3.1 to S-3.3, the `Host` check, routes for this computer only) keep the contract's shapes (C-11.1).
**Inputs.** Error answers and error events on the two routes.
**Outputs.** Anthropic-shaped errors.
**Errors.** None of its own.
**Related.** C-11.1, C-16.1, S-3.1 to S-3.5, S-4.6, S-4.7, S-4.18, S-4.19, S-8.

### S-4.9 OpenAI Responses: `POST /v1/responses`

**Status:** built and tested with a real model
**What it does.** OpenAI's Responses format (the one Codex uses), for a local model, is passed to the model server's own `/v1/responses` (S-4.2), plain or streamed. Along the way: the request is checked and cleaned up (S-5), sampling and thinking settings are filled in (S-6), `tool_choice` is applied and tool calls written as text are repaired in the Responses shapes (S-7), pictures are checked and prepared (S-14), and streams, waiting and failures during a stream (`response.failed`) are handled as section 8 says. Errors use the contract's envelope (C-11.1). Online models: section 16.
**Inputs.** An OpenAI Responses request.
**Outputs.** An OpenAI response, plain or streamed.
**Errors.** As S-4.1, S-4.2 and S-4.19.
**Related.** C-11.1, S-4.2, S-4.19, S-5 to S-8, S-14, S-16.

### S-4.10 `POST /tokenize` and `POST /detokenize`

**Status:** built and tested with a real model
**What it does.** The model server's own tokenizer routes, for a local model, passed on as S-4.2 says, with llama-server's bodies (for example `{"content": "hello"}` to `/tokenize`, `{"tokens": [...]}` to `/detokenize`). A body without `model` uses S-4.1's rule, so with one model known `{"content": "hello"}` is enough. They take no request slot and never start a download (S-18). An online model is refused.
**Inputs.** llama-server's tokenize and detokenize bodies, with an optional `model`.
**Outputs.** The model server's answer.
**Errors.** An online model: 400 `model_not_local`, `` `<name>` is an online model; this route is only for local models``. Otherwise as S-4.1, S-4.2 and S-4.19.
**Related.** S-4.1, S-4.2, S-4.19, S-18.

### S-4.11 `GET /props`

**Status:** built and tested with a real model
**What it does.** Returns the model server's `/props` for one local model (also at `/props/`). The model is chosen by S-4.1 from the `model` query parameter, and loaded if it is not, as any request loads it (S-10). The Gateway asks the model server `GET /props` without the query string. A 200 answer that is a JSON object is changed before it is returned:
- `model_path` is set to the model's name (never a file path);
- `ui`, `ui_settings` and `cors_proxy_enabled` are removed (they describe the model server's own page);
- `endpoint_props` is `false`; `endpoint_slots` and `endpoint_metrics` are `true` only when the model server said exactly `true`, else `false`;
- `default_generation_settings` is added when missing, and its `n_ctx`, when missing, is the context size the model runs with (as reported at load, else the size the load was planned with, S-12);
- `total_slots`, when missing, is the model's number of request slots (S-8); `chat_template`, when missing, is `""`;
- `build_info` is `runvil-gateway/<version>`;
- every other field is passed on unchanged.

Any other answer (another status, not JSON, not an object) passes on as S-4.2 and S-4.18 say. It takes no request slot.
**Inputs.** The query parameter `model` (optional).
**Outputs.** The changed `/props` answer.
**Errors.** An online model: 400 `model_not_local`, `` `<name>` is an online model; this route is only for local models``. Otherwise as S-4.1, S-4.2, S-4.19 and S-10.
**Related.** S-4.1, S-4.2, S-4.18, S-4.19, S-8, S-10, S-12.

### S-4.12 `GET /metrics` and `GET /slots`

**Status:** built and tested with a real model
**What it does.** The model server's statistics (`/metrics`, Prometheus text) and request slots (`/slots`, llama-server's JSON) for one loaded local model, also with a trailing `/`. They need the key or the sign-in cookie, checked before the model is chosen (S-3.6). **Which model:** the `model` query parameter (an exact name, alias or public name, S-9.11), which must name a local model that is loaded and ready; without it, the only loaded local model. A model is never loaded by these routes. The Gateway asks the model server's same path with its key and the query string without any `model` pair (other pairs kept in order), with a 30-second limit; the model server's status, `Content-Type` and body pass on unchanged. Model servers are started with statistics turned on (S-11), so `/metrics` answers unless the model's own options turn it off, in which case the model server's own refusal passes on. Saving, restoring and erasing slots (`POST /slots/<n>?action=...`) and every other `/slots/<anything>` are not served (S-4.16).
**Inputs.** The query parameter `model` (optional), other query parameters.
**Outputs.** The model server's answer.
**Errors.** No `model` and no local model loaded: 503 `model_not_loaded` with `Retry-After: 5`, `No llama.cpp model is loaded`; a named model that is not loaded and ready: the same, ``The model `<name>` is not loaded``. No `model` and two or more loaded: 400 `malformed_request`, ``model` is required when more than one model is loaded``. An unknown name: 404 `model_not_found`. An online model: 400 `model_not_local`. The model server cannot be reached: 502 `upstream_connect`, `llama.cpp server is not reachable`. Its answer breaks off while being read: 502 `upstream_transport`, `reading llama-server's <path> reply failed: <reason>`. A keyless caller: 401 (S-3.2). Statuses and types: S-4.19.
**Related.** S-3.2, S-3.6, S-4.16, S-4.19, S-9, S-11, S-21.

### S-4.13 llama-server's model router routes: `GET /models`, `POST /models/load`, `POST /models/unload`

**Status:** built, tested with the fake server only
**What it does.** The model-control routes of llama-server's router, which apps such as Open WebUI use, kept with their standard names.
- `GET /models` lists every local model the Gateway knows (by its public name, S-9), loaded or not, with its state: 200 `{"object": "list", "data": [{"id": "<name>", "object": "model", "status": {"value": "<value>"}}, ...]}`, where `<value>` is `loaded` (ready), `loading` (loading or downloading), `failed` or `unloaded`. Online models are not listed. Keyless callers may use it (S-3.2).
- `POST /models/load` with `{"model": "<name>"}` loads the model now, by the same rules as the Gateway's own load route (S-10), and answers 200 `{"success": true, "model": "<name>"}`.
- `POST /models/unload` with `{"model": "<name>", "force": <true or false, default false>}` unloads it by the same rules as the Gateway's own unload route (S-10), and answers 200 `{"success": true, "model": "<name>"}`.

Loading and unloading need the key or the sign-in cookie (S-3.6).
**Inputs.** As above.
**Outputs.** As above.
**Errors.** For `/models/load` and `/models/unload`, those of the Gateway's own load and unload routes (S-10), including the refusal to unload a model that is answering without `force`.
**Related.** S-3.2, S-3.6, S-3.11, S-9, S-10.

### S-4.14 The version

**Status:** planned, not yet built
**What it does.** The Gateway's version (the one in `gateway.json` and `--version`, C-1.2, C-3.6, C-13) is also given as the field `version` in `GET /admin/status` (beside the contract's fields, C-7.2) and in `/health` for admitted callers (S-4.15), and as part of `build_info` in `/props` (S-4.11). There is no separate version route: `GET /version` answers as an unknown path (S-4.17).
**Inputs.** None.
**Outputs.** The version text, `major.minor.patch`.
**Errors.** None.
**Related.** C-1.2, C-3.6, C-7.2, C-13.2, C-13.3, S-4.11, S-4.15, S-4.17.

### S-4.15 The body of `/health`

**Status:** planned, not yet built
**What it does.** Beyond C-2.1, `GET /health` answers 200 with `{"status": "ok", "models": [...], "hf_relay": ..., "version": ...}` and never refuses for want of a key (the `Host` check still applies, S-3.5):
- `models`: the configured local models (`[[local_model]]` entries) in the file's order, then any other local model whose state is not `unloaded`, each `{"id": "<public name, S-9>", "state": "<state>"}` with the states of S-10 (`unloaded`, `downloading`, `loading`, `ready`, `failed`). So the body stays well under the 64 KiB a discovery probe reads (C-2.2), however many models are on the computer.
- `hf_relay`: `null` when the Hugging Face address in use (`[hf] base_url`, or Hugging Face's own address while downloads come from ModelScope; S-2.25, S-17) is exactly `https://huggingface.co`; else the relay's path, `/admin/hf/relay/<tag>`, where `<tag>` is the first 12 lower-case hexadecimal digits of HMAC-SHA256 of the address, keyed with 32 random bytes chosen at each start (so the tag gives the address away to no one and changes at every start; S-17).
- `version` (S-4.14): only for a request that carries the key or the sign-in cookie, or that S-3.2 would let in without a key; a missing or wrong key just leaves it out.
- `hf_base_url`: planned, S-17.30.

**Inputs.** `GET /health`; the request's credentials.
**Outputs.** The body above, with `Content-Length` (C-2.2).
**Errors.** None of its own: a refused `Host` gets S-3.5's 403.
**Related.** C-2.1, C-2.2, S-2.25, S-3.2, S-3.5, S-4.14, S-9, S-10, S-17.

### S-4.16 llama-server routes that are not served

**Status:** built and tested with a real model
**What it does.** A request whose path, with `/` removed from both ends and in lower case, is one of llama-server's own routes, `apply-template`, `audio/transcriptions`, `chat/completions`, `chat/completions/input_tokens`, `completion`, `completions`, `cors-proxy`, `detokenize`, `embedding`, `embeddings`, `health`, `infill`, `lora-adapters`, `metrics`, `models`, `models/load`, `models/sse`, `models/unload`, `props`, `rerank`, `reranking`, `responses`, `responses/input_tokens`, `slots`, `tokenize`, `tools`, or starts with `slots/`, or is one of `v1/chat/completions/control`, `v1/chat/completions/input_tokens`, `v1/health`, `v1/rerank`, `v1/reranking`, `v1/responses/input_tokens`, `v1/stream`, `v1/streams/lookup`, and that no route of the Gateway serves with that method, answers 404 with the error envelope `{"error": {"message": "API endpoint not found", "type": "invalid_request_error", "code": "route_not_found"}}`. So `POST /completion`, `GET /tokenize`, `POST /metrics`, `POST /props`, `POST /health`, `POST /models` and `POST /slots/0?action=save` get it, while `POST /tokenize`, `GET /metrics` and `POST /v1/rerank` are served as their entries say. No key is needed and nothing reaches a model server.
**Inputs.** The path and method.
**Outputs.** The 404 above.
**Errors.** None of its own.
**Related.** C-11.1, S-4.12, S-4.17, S-15.

### S-4.17 Other unknown paths and wrong methods

**Status:** planned, not yet built
**What it does.** A path no route serves, outside S-4.16's list, answers 404 with the error envelope, code `route_not_found`, message `API endpoint not found`. A path that is served, but not with the request's method (and not on S-4.16's list), answers 405 with the error envelope, type `invalid_request_error`, code `method_not_allowed`, message `Method <method> is not allowed on <path>`, and an `Allow` header naming the methods it takes. Neither needs a key, and neither reaches a model server. This holds under `/admin/` too, so Workshop's proxy relays these answers (C-8.4). Refusals by the `Host` check and by routes for this computer only stay bare 403s (C-11.1).
**Inputs.** The path and method.
**Outputs.** The 404 or 405 above.
**Errors.** None of its own.
**Related.** C-8.4, C-11.1, S-3.4, S-3.5, S-4.16.

### S-4.18 The model server's own errors reach the caller

**Status:** planned, not yet built
**What it does.** When a model server answers a request with a status that is not 2xx, the caller gets that same status and the model server's own message, so a program can tell context overflow, refusals and the like apart (C-4.4). The body is the contract's envelope (C-11.1): `message` is the model server's `error.message` when its body is JSON with one, else its body text; line breaks become spaces and the message is cut at 4,096 characters. `type` comes from the status: 401 and 403 `authentication_error`, 429 `rate_limit_error`, other 4xx `invalid_request_error`, 5xx `server_error`. `code` is `upstream_rate_limited` for 429, `upstream_client_error` for other 4xx, and `upstream_error` for 5xx. For example, llama-server's 400 "the request exceeds the available context size" reaches the caller as a 400 whose message says so. On the Anthropic routes the same status and message come in Anthropic's shape (S-4.8). Where section 5 or section 8 explains a failure in its own words (a broken reply format, a reply too long for the context), its message is used instead, keeping the status. An error the model server sends after a stream has started: S-8 (C-4.3).
**Inputs.** The model server's error answer.
**Outputs.** The error envelope with the model server's status and message.
**Errors.** None of its own.
**Related.** C-4.3, C-4.4, C-11.1, C-11.2, S-4.2, S-4.8, S-5, S-8.

### S-4.19 Statuses and codes on the serving routes

**Status:** planned, not yet built
**What it does.** Every failure the Gateway makes itself on these routes uses the contract's envelope (C-11.1), always with a code, and a status from the contract's table (C-11.2) where it has a row; otherwise a status the Harness client reads the same way as the condition (C-4.4).

| Condition | Status | `type` | `code` | Entry |
|---|---|---|---|---|
| Body not JSON or not an object; a field of the wrong kind or value; `model` missing with no single model to use | 400 | `invalid_request_error` | `malformed_request` | S-4.1, S-4.2, S-4.4, S-4.5 |
| An option the model server would ignore | 400 | `invalid_request_error` | `unsupported_parameter` | S-4.4 |
| Content a token count cannot handle; nothing to count | 400 | `invalid_request_error` | `unsupported_content`, `empty_prompt` | S-4.5 |
| An online model on a route for local models only | 400 | `invalid_request_error` | `model_not_local` | S-4.10 to S-4.12 |
| No such model | 404 | `invalid_request_error` | `model_not_found` | S-4.1 |
| No such route; a llama-server route not served | 404 | `invalid_request_error` | `route_not_found` | S-4.16, S-4.17 |
| A route that does not take this method | 405 | `invalid_request_error` | `method_not_allowed` | S-4.17 |
| Body over the size limit | 413 | `invalid_request_error` | `request_too_large` | S-2.29 |
| A loaded model is needed and none is (counting, statistics, slots) | 503, `Retry-After: 5` | `server_error` | `model_not_loaded` | S-4.5, S-4.12 |
| The model server cannot be reached, or its answer breaks off | 502 | `server_error` | `upstream_connect`, `upstream_transport` | S-1.13, S-4.12 |
| A token count the model server could not make | 502 | `server_error` | `token_count_failed` | S-4.5 |
| The model server's own error answer | its status | by status | `upstream_client_error`, `upstream_rate_limited`, `upstream_error` | S-4.18 |

Loads (refused, failed, busy, cancelled, not loaded because loading on request is off, still downloading), the waiting line, time limits and cancels have their statuses in sections 8 and 10, by the same rule: a model that is not ready yet answers 503 with `Retry-After` (C-11.3), never 409. Where an older error type would have been used, the contract's four are used instead: a refusal of permission is `authentication_error`; not found and conflict are `invalid_request_error`; upstream, unavailable, internal, time-limit and cancel errors are `server_error`. The Anthropic routes keep these statuses in Anthropic's shape (S-4.8). The error codes OpenAI itself defines (`unsupported_parameter`, `context_length_exceeded`) keep their names.
**Inputs.** None.
**Outputs.** None of its own.
**Errors.** As the table says.
**Related.** C-4.4, C-11.1, C-11.2, C-11.3, S-1.13, S-2.29, S-4.1 to S-4.18, S-8, S-10.

## 5. Cleaning up requests for local models

This section covers what happens to a request for a local model before the model server sees it: the checks that refuse a broken request before any model is loaded or switched, the fields that are let through, several answers (`n`), seeds and the default reply length, tool and reply schemas made safe for the model server, the model's own control words, history tidying and continuing a reply the app started. Most of it applies to `POST /v1/chat/completions`; S-5.31 says what the other local routes get, and S-5.32 what Claude Code's and Codex's requests get. Thinking and sampling fill-in is section 6's, tool-call repair and `tool_choice` 7's, shortening, waiting, request ids and cancelling 8's, pictures, audio and video 14's, and online models 16's.

### S-5.1 The order of the checks on a local chat

**Status:** built and tested with a real model
**What it does.** A `POST /v1/chat/completions` request is checked in this order, and the first problem found is the answer:
1. the body is a JSON object (S-4.2);
2. the number of answers, `n` (S-5.2), for local and online models alike;
3. the model is chosen (S-4.1), so a request naming no known model gets 404 before the checks below;
4. for a local model: the checks made before a model switch (S-5.3), then unknown content parts (S-5.8);
5. reply length and `seed` (S-5.9); `logprobs` and `top_logprobs` (S-5.10); where several answers are refused (S-5.11); tools on a template that cannot use them (S-5.12);
6. the thinking checks (S-6) and the picture, audio and video checks made before a load (S-14).

A request refused by any of these loads, switches, queues and downloads nothing, and a model that was loaded keeps running untouched. Only then is the model loaded if needed (S-10), the request waits for a slot (S-8), and the body the model server gets is built as S-5.13 to S-5.26 say.
**A tool-or-format request** (used by several entries below) is one that offers tools (a non-empty `tools` list with `tool_choice` missing, `null` or anything but `"none"`), or holds tool history (a message with role `tool`, or an `assistant` message with a non-empty `tool_calls`), or asks for a JSON reply (`response_format.type` is `json_object` or `json_schema`).
**Inputs.** An OpenAI chat-completions request to a local model.
**Outputs.** The request goes on, or the first refusal.
**Errors.** Every refusal in this section is 400, type `invalid_request_error`, in the contract's envelope (C-11.1); where an entry names a `param`, the envelope also carries `"param": "<field>"`, as OpenAI's own errors do (C-16.1). On the Anthropic routes the same refusals come in Anthropic's shape (S-4.8).
**Related.** C-11.1, C-16.1, S-4.1, S-4.2, S-4.8, S-5.2 to S-5.26, S-6, S-8, S-10, S-14.

### S-5.2 The number of answers, `n`

**Status:** built, tested with the fake server only
**What it does.** On `POST /v1/chat/completions`, right after the body is read and before anything else (the model, the key rules for online models, loading), for local and online models alike: `n` missing or `null` means one answer. Otherwise it must be a whole number from 1 to 128. Read as a number: a JSON whole number; a number with no fractional part (`2.0`); `true` (1) or `false` (0); text holding only digits, with an optional sign and spaces around (`" 3 "`). The number is then written back into the request as a plain whole number. Where several answers are given or refused: S-5.11 and S-5.27.
**Inputs.** `n`.
**Outputs.** The number of answers asked for.
**Errors.** 400 `malformed_request`, `param` `n`, message `n: <reason>`: below 1 (`false` included): `must be at least 1`; above 128: `must be at most 128`; anything else that is not a whole number: the whole-number reason of S-5.6. Nothing is sent to a model server or provider.
**Related.** S-5.1, S-5.11, S-5.27, S-16.

### S-5.3 Checks before a model switch: chat completions

**Status:** built, tested with the fake server only
**What it does.** For a chat to a local model, after the model is chosen and before anything is loaded, for every caller (keyless ones too), in this order:
- `messages` missing: `messages: required field is missing`; not a list: `messages: must be a list`;
- an item that is not an object: `messages.<i>: must be an object`; its `role` missing: `messages.<i>.role: required field is missing`; not one of `system`, `user`, `assistant`, `tool`, `developer`: `messages.<i>.role: must be one of system, user, assistant, tool, developer`;
- `stream` not a boolean (S-5.6): `stream: <reason>`;
- no message whose role is other than `system` or `developer` (an empty list included): `At least one non-system message is required.` (no `param`);
- `tool_choice` an object with `type` `"function"` whose `function.name` is not a string holding something besides spaces: `Invalid 'tool_choice': the forced function must have a 'name'.` (`param` `tool_choice`).

Then unknown content parts (S-5.8). `<i>` counts from 0.
**Inputs.** `messages`, `stream`, `tool_choice`.
**Outputs.** The request goes on, or the refusal.
**Errors.** 400 `malformed_request` with the messages above; `param` is the first part of the field path (`messages`, `stream`, `tool_choice`) unless said otherwise.
**Related.** S-5.1, S-5.6, S-5.8, S-10.

### S-5.4 Checks before a model switch: Anthropic Messages

**Status:** built and tested with a real model
**What it does.** On `POST /v1/messages` and `POST /v1/messages/count_tokens` to a local model, after `system` turns are moved (S-5.7) and before anything is loaded, for every caller, in this order:
- `max_tokens` (present and not `null`) not a whole number (S-5.6): `max_tokens: <reason>`;
- `messages` missing or not a list: as in S-5.3;
- each item: not an object: as in S-5.3; when its `role` is not `"assistant"` and its `content` is a list, each block's `type` must be one of `text`, `image`, `tool_use`, `tool_result`, `search_result`, `document`, else `messages.<i>: content block type <type> is not supported in a user message`; a `document` block's `source` must be an object whose `type` is `text` or `content`, else `messages.<i>: document source type <type> is not supported; only text and content documents can be read` (in both, `<type>` is written in single quotes, `'x'`, or as `(none)` when there is none); `role` missing: `messages.<i>.role: required field is missing`; not `user` or `assistant`: `messages.<i>.role: must be one of user, assistant`; `content` missing: `messages.<i>.content: required field is missing`; `content` `null` is allowed on an assistant message; any other `content` that is not a string or a list: `messages.<i>.content: must be a string or a list`;
- `system` (not `null`) not a string or a list: `system: must be a string or a list`;
- `tools` (not `null`) not a list: `tools: must be a list`; an item not an object: `tools.<i>: must be an object`; its `type`, `name` or `description` present, not `null` and not a string: `tools.<i>.<field>: must be a string`; its `input_schema` present, not `null` and not an object: `tools.<i>.input_schema: must be an object`;
- `stream` as in S-5.3;
- `/v1/messages` only: `max_tokens` missing or `null`: `max_tokens: required field is missing`;
- each tool: no `input_schema` (or `null`) and a `type` that is not a string: `Tool <name> is missing required field 'input_schema'.` (`<name>` in single quotes, or `(none)`); an `input_schema`, or none with a `type` of `bash_`, `text_editor_`, `computer_` or `memory_` followed by 8 digits, and a `name` that is not a non-empty string: `Client tool is missing required field 'name'.`
**Inputs.** An Anthropic Messages or count-tokens request.
**Outputs.** The request goes on, or the refusal.
**Errors.** 400 with the messages above, in Anthropic's shape (S-4.8).
**Related.** S-4.6, S-4.7, S-4.8, S-5.3, S-5.6, S-5.7.

### S-5.5 Checks before a model switch: Responses

**Status:** built, tested with the fake server only
**What it does.** On `POST /v1/responses` to a local model, before anything is loaded, for every caller, in this order:
1. `input` (when present) must be a string, or a list whose every item is one of: an object with `type` `function_call` (string `call_id`, `name`, `arguments`), `function_call_output` (string `call_id`; `output` a string or a list), `custom_tool_call` (string `call_id`, `name`, `input`) or `custom_tool_call_output` (string `call_id`; `output` a string or a list), each with `status` absent, `null`, `in_progress`, `completed` or `incomplete`; else, an object with a non-null `role` or with `type` `"message"`: `type` absent, `null` or `"message"`, `role` one of `system`, `user`, `assistant`, `developer`, and `content` a string or a list; else an object with a string `type`. Anything else: `input: must be a string or a list of input items`.
2. Each only when present and not `null`: `instructions` not a string: `instructions: must be a string`; `max_output_tokens` not a whole number (S-5.6): `max_output_tokens: <reason>`, below 1: `max_output_tokens: must be at least 1`; `stream` as in S-5.3; `tools` not a list: `tools: must be a list`, an item not an object: `tools.<i>: must be an object`; `parallel_tool_calls` or `store` not a boolean: `<field>: <reason>` (S-5.6); `previous_response_id` or `user` not a string: `<field>: must be a string`; `metadata` not an object: `metadata: must be an object`.
3. `previous_response_id` or `conversation` present and not `null`: code `unsupported_parameter`, `param` that field, `'<field>' is not supported. Send the full conversation history in 'input'.`; an item with `type` `item_reference`: code `unsupported_parameter`, `param` `input`, `Responses input items of type 'item_reference' are not supported. Send the full conversation history in 'input', for example with 'store' set to false.`
4. No conversation: `No input provided.` (no `param`) when `input` is missing, an empty string, or a list holding no item that counts, and there are no non-empty `instructions`. No turn other than system ones: `At least one non-system message is required.` (no `param`) when nothing counts but `instructions` and `system` or `developer` messages. Items that count: messages with a role (a non-system turn unless `system` or `developer`); `function_call` and `function_call_output` (non-system); a `custom_tool_call` whose `name` is the `name` of a tool with `type` `"custom"` in `tools`, and a `custom_tool_call_output` whose `call_id` is such a call's. Other items count for nothing.
5. A tool with `type` `"function"` whose `name` is not a string holding something besides spaces: `param` `tools`, `Invalid 'tools': each function tool must have a 'name'.`; `tool_choice` as in S-5.3.
**Inputs.** An OpenAI Responses request.
**Outputs.** The request goes on, or the refusal.
**Errors.** 400 with the messages above: code `unsupported_parameter` where said, else `malformed_request`; `param` the first part of the field path unless said otherwise.
**Related.** S-4.9, S-5.3, S-5.6.

### S-5.6 How the checks read whole numbers and booleans

**Status:** built, tested with the fake server only
**What it does.** In S-5.3 to S-5.5, a **whole number** is a JSON integer, a number with no fractional part, `true` or `false`, or text holding only digits (an optional sign, spaces around ignored). Otherwise the reason is `must be a whole number, not a fraction` (a number with a fractional part) or `must be a whole number` (anything else). A **boolean** is `true` or `false`, the numbers `0` or `1`, or one of the texts `0`, `off`, `f`, `false`, `n`, `no`, `1`, `on`, `t`, `true`, `y`, `yes` (any letter case, spaces around ignored). Otherwise the reason is `must be true or false`. These reason texts are the Gateway's own; a field's path comes before them as `<field>: <reason>`.
**Inputs.** The checked field.
**Outputs.** Accepted, or the reason used in the refusal.
**Errors.** As the entry that uses it.
**Related.** S-5.3, S-5.4, S-5.5.

### S-5.7 Anthropic `system` turns inside `messages`

**Status:** built, tested with the fake server only
**What it does.** Some apps (Claude Code among them) put `system` turns inside `messages`, which Anthropic's format keeps in the top-level `system`. On `POST /v1/messages` and `POST /v1/messages/count_tokens`, before anything else (before S-5.4, for every caller, for local and online models alike): when `messages` is a list holding at least one object with `role` `"system"`, the list is rewritten, walking it in order, and every system turn is removed from it:
- **A system turn's text:** its `content` as a string (missing or `null`: empty); for a list, the `text` of each `{"type": "text", "text": <string>}` block, and every other non-null item written out in the style `{'type': 'image', 'n': 1, 'ok': True}` (single quotes; `True`, `False`, `None`; a string item as itself), empty parts left out, joined by a blank line; any other value written out the same way.
- **Kept texts** start with the request's own `system` text (read the same way). Claude Code's output-style reminder (`<Style> output style is active. Remember to follow the specific guidelines for this style.`, the style name on one line) is dropped when a kept text holds the line `# Output Style: <Style>` and a kept text already holds the reminder as one of its blank-line-separated parts. **Flag: only source is Studio (for the later legal check)** (the reminder's wording). Every other text is kept, and placed:
  - when no turn has been written yet, or the text is empty or only spaces: added to `system` (below);
  - when the last turn written is a `user` turn: the block `{"type": "text", "text": "<system-reminder>\n<text>\n</system-reminder>"}` (the text as it is when it already starts, after spaces, with `<system-reminder>`) is added at the **end** of that turn (string content first becomes a list of one text block; an empty string an empty list). When that turn holds only `tool_result` blocks, the note goes first inside the last result's `content` instead (its string or list content kept after it). Content of any other kind: added to `system` instead;
  - otherwise (after an `assistant` turn): held until the next `user` turn, where the held notes (each wrapped as above, joined by a line break) go as one text block at the **start** of that turn (inside its first result when it holds only tool results); content of another kind: added to `system`. Notes still held at the end are added to `system` (a final assistant turn is a prefill).
- **Added to `system`:** only texts holding something besides spaces. `system` missing or `null`: the text (one) or a list of `{"type": "text", "text"}` blocks (several); a string: joined after it by blank lines; a list: blocks added at its end; any other value: left unchanged. The `system` key keeps its place in the body.

The rewritten body then goes through every later step as if the app had sent it.
**Inputs.** An Anthropic request whose `messages` hold `system` turns.
**Outputs.** The same request with no `system` turn inside `messages`.
**Errors.** None of its own; S-5.4 then checks the result.
**Related.** S-4.6, S-4.7, S-5.4, S-16.

### S-5.8 Content parts the Gateway does not know

**Status:** built, tested with the fake server only
**What it does.** When any message's `content` is a list holding an object whose `type` is a string other than `text`, `image_url`, `video_url`, `input_audio`, `input_document`, `reasoning`, `image_generation_call` or `compaction`, the request is refused (the first such part in message order). This runs on `POST /v1/chat/completions` to a local model (the last of the checks of S-5.3), to an online model (after the `logprobs` refusals of S-5.10 and before the provider is asked; section 16), and first of all on `POST /v1/chat/completions/count_tokens` (S-4.5). Nothing is loaded and nothing is sent on. Parts without a string `type` are left to the later checks. OpenAI's `file` part, and `input_text` copied from the Responses format, are refused. `/v1/messages` and `/v1/responses` keep their own checks (S-5.4, S-5.5). The parts accepted here are then handled as section 14 says.
**Inputs.** Message content parts.
**Outputs.** The request goes on, or the refusal.
**Errors.** 400 `unsupported_parameter`, `param` `messages`, `Message content parts of type '<type>' are not supported.`
**Related.** S-4.5, S-5.3, S-5.10, S-14, S-16.

### S-5.9 Reply length and seed checks

**Status:** built, tested with the fake server only
**What it does.** For a chat to a local model, before anything is loaded: `max_completion_tokens`, then `max_tokens`, when present and not `null`, must each be a whole number of at least 1; `seed`, when present and not `null`, must be a whole number (negative allowed). Here a whole number is a JSON number with no fractional part; strings, fractions, `true` and `false` are refused. (Old-style completions accept a `max_tokens` of 0: S-4.4.)
**Inputs.** `max_completion_tokens`, `max_tokens`, `seed`.
**Outputs.** The request goes on, or the refusal.
**Errors.** 400 `malformed_request`: a length below 1: `'<field>' must be at least 1.`; a length that is not a whole number: `'<field>' must be an integer.`; `seed`: `'seed' must be an integer.`
**Related.** S-4.4, S-5.1, S-5.14, S-5.15.

### S-5.10 `logprobs` and `top_logprobs` are refused

**Status:** built, tested with the fake server only
**What it does.** A chat to a local model asking for word probabilities is refused before anything is loaded, rather than answered without them: `logprobs` with any value other than `false` or `null`, then `top_logprobs` present and not `null` (`0` included). `logprobs: false` or `null` is accepted and left out of what the model server gets (S-5.13). Chats to online models get the same two refusals before the provider is asked (section 16). Other routes pass these fields as S-5.31 says.
**Inputs.** `logprobs`, `top_logprobs`.
**Outputs.** The request goes on, or the refusal.
**Errors.** 400 `unsupported_parameter`: `logprobs is not supported for chat completions.`; `top_logprobs is not supported for chat completions.`
**Related.** S-5.1, S-5.13, S-5.31, S-16.

### S-5.11 Where several answers are refused

**Status:** built, tested with the fake server only
**What it does.** For a chat to a local model with `n` above 1 (S-5.2), before anything is loaded: a tool-or-format request (S-5.1) is refused; otherwise a request with `stream` `true` is refused. Every other chat with `n` above 1 (an ordinary chat that is not streamed) gets several answers (S-5.27). Online models refuse `n` above 1 in every case (section 16). Old-style completions pass `n` to the model server, which gives several answers itself (S-4.4).
**Inputs.** `n`, `stream`, the tool-or-format test.
**Outputs.** The request goes on, or the refusal.
**Errors.** 400 `unsupported_parameter`: a tool-or-format request: `n > 1 is not supported for GGUF tool or response_format passthrough.`; a stream: `n > 1 is not supported for streaming GGUF chat completions.`
**Related.** S-4.4, S-5.1, S-5.2, S-5.27, S-16.

### S-5.12 Tools on a template that cannot use them

**Status:** built and tested with a real model
**What it does.** When the model's chat template cannot use tools, a chat that offers tools (a non-empty `tools` with `tool_choice` other than `"none"`) or holds tool history (a `tool` message, or an `assistant` message with a non-empty `tool_calls`) is refused before anything is loaded or sent.
- **Which template:** for a model whose server is running, the one the model server reported at load (so a template given in the load settings counts). For a model not yet running, a template its load settings give the model server counts first: a template file (`--chat-template-file <path>` in `extra_args`, and likewise S-11's `chat_template_file` and `chat_template`) is read as text, and an unreadable file counts as unknown; one of llama-server's built-in template names (`--chat-template <name>`) counts as unknown; only without either, the template in the model file's header. An unknown template (for example, a model not downloaded yet) refuses nothing.
- **Can use tools:** the template contains `tool`, and at least one piece of its template code (`{% ... %}` or `{{ ... }}`) mentions `tools`, `tool_calls`, or a quoted `'tool'` or `"tool"`. Text outside template code does not count.
**Inputs.** `tools`, `tool_choice`, `messages`; the model's template.
**Outputs.** The request goes on, or the refusal.
**Errors.** 400 `unsupported_parameter`, `Client-supplied tools or tool-call history require a GGUF chat template with tool-call support; the current model/template does not advertise tools.`
**Related.** S-5.1, S-7, S-11.

### S-5.13 Only fields the model server knows go through

**Status:** built and tested with a real model
**What it does.** The owner's decision: for a chat to a local model, the body the model server gets is built new from a fixed list of fields; every other field of the request is left out, without an error. (Requests to online models pass their fields on unchanged: section 16.) The body holds:
- `model`: as S-4.2 says;
- passed as sent, when present and not `null`: `messages` (after S-5.21 to S-5.24), `stream`, `temperature`, `top_p`, `top_k`, `min_p`, `presence_penalty`, `frequency_penalty`, `tools` and `tool_choice` (after S-5.17, S-5.18, S-5.25 and section 7), `response_format` (after S-5.19), `chat_template_kwargs` (then changed as section 6 says);
- `stream_options`: as sent, only when `stream` is `true`;
- `max_tokens`: as S-5.14 says;
- `stop`: a string becomes a one-item list; a list keeps only its non-empty strings; when nothing is left, or it is another kind of value, no `stop` is sent;
- `repeat_penalty`: from `repetition_penalty`, else from `repeat_penalty`, when not `null`;
- `logit_bias`: only when it is not empty (`{}` is left out);
- `seed`, and `cache_prompt` with it: as S-5.15 says;
- `continue_final_message` and `add_generation_prompt`: only as S-5.22 says;
- the thinking and sampling fields section 6 adds or turns into what the model's template understands.

Left out, among others: `n` (S-5.27 asks once per answer), `logprobs` (`false` or `null`; S-5.10), `user`, `parallel_tool_calls` (section 7 acts on it), a caller's own `cache_prompt`, `reasoning_format`, llama-server's own extra fields (`grammar`, `json_schema`, `ignore_eos`, `n_probs`, `typical_p`, `mirostat` and the like; the owner's decision keeps them out, although llama-server knows them), the Gateway's own extension fields (S-4.3), and every field neither llama-server's chat route nor OpenAI defines. The order of the top-level fields in the built body carries no meaning; inside each field passed on, keys keep the caller's order (S-5.16).
This replaces the contract's "other request fields pass through unchanged" (C-4.1) for chats to local models, by the owner's decision; every field the Harness client sends (C-4.1) is on the list above, so the Harness is unaffected.
**Inputs.** A chat-completions request to a local model.
**Outputs.** The body the model server gets.
**Errors.** None of its own.
**Related.** C-4.1, S-4.2, S-4.3, S-5.10, S-5.14 to S-5.27, S-6, S-7, S-16.

### S-5.14 The default reply length

**Status:** built, tested with the fake server only
**What it does.** For a chat to a local model, the `max_tokens` the model server gets is `max_completion_tokens` when given (not `null`), else `max_tokens`, else the context size the model runs with (as the model server reported at load), else 32,768. The prompt's length is not subtracted, and a value larger than the context is not cut down. `max_completion_tokens` itself is not sent. So replies are not cut short by the model server's own small default when the app sets no length. Shortening a conversation that is too long may lower it (S-8).
**Inputs.** `max_completion_tokens`, `max_tokens`; the model's context size.
**Outputs.** `max_tokens` in the body sent.
**Errors.** None of its own (the checks are S-5.9's).
**Related.** S-4.4, S-5.9, S-5.13, S-8.

### S-5.15 A fixed seed gives the same reply

**Status:** built and tested with a real model
**What it does.** For a chat to a local model, `seed` (when not `null`) is sent as given. When the seed, taken as a 32-bit number (modulo 4,294,967,296), is not 4294967295, the body also gets `cache_prompt: false`, so the model server does not reuse a cached prompt and the same seed gives the same reply. A seed of -1 or 4294967295 means "random" (llama.cpp's own default seed is 0xFFFFFFFF, `LLAMA_DEFAULT_SEED` in [llama.h](https://github.com/ggml-org/llama.cpp/blob/master/include/llama.h)) and adds nothing. A caller's own `cache_prompt` is never sent.
**Inputs.** `seed`.
**Outputs.** `seed` and, for a fixed seed, `cache_prompt: false` in the body sent.
**Errors.** None of its own (the check is S-5.9's).
**Related.** S-5.9, S-5.13, S-5.28.

### S-5.16 Key order is kept

**Status:** built and tested with a real model
**What it does.** Every JSON object the Gateway reads keeps its keys in the order they arrived, through every change the Gateway makes: removing, adding or replacing a key leaves the others in order, a replaced value stays where its key was, and a new key goes last (S-4.2). This covers chats, old-style completions, Anthropic Messages, Responses, embeddings and requests to online models, and above all tool parameter `properties` and `response_format` schemas: llama-server makes the model write JSON keys in the order the schema lists them, so a "reasoning first, then answer" schema comes back in that order. The only exception is the top-level order of the chat body S-5.13 builds. Objects the Gateway writes itself (errors, lists, status) come out in the order written, which carries no meaning.
**Inputs.** Any JSON request.
**Outputs.** The same key order in what reaches the model server or provider.
**Errors.** None.
**Related.** S-4.2, S-5.13, S-5.17 to S-5.19.

### S-5.17 Tool and reply schemas made safe: limits and patterns

**Status:** built and tested with a real model
**What it does.** llama-server turns a JSON schema into a grammar and fails on some constraints, so for a chat to a local model each tool's `function.parameters` (when it is an object) and each `response_format` schema (S-5.19) are changed, on a copy, at every level of the schema. The rule follows the schema's own keywords into `properties`, `patternProperties`, `$defs`, `definitions`, `dependentSchemas` (each value); `additionalProperties`, `contains`, `contentSchema`, `if`, `then`, `else`, `items`, `not`, `propertyNames`, `unevaluatedItems`, `unevaluatedProperties` (when an object); and `allOf`, `anyOf`, `oneOf`, `prefixItems` and `items` (each element, when a list). Values such as `default` and `examples` are never changed.
- `pattern` (a string) is kept only when it starts with `^` and ends with `$`, else removed ([llama.cpp's grammar notes](https://github.com/ggml-org/llama.cpp/blob/master/grammars/README.md): patterns must start with `^` and end with `$`).
- A number above its limit is removed: `maxItems` above 1997, `maxLength` above 1999, `minItems` above 2000, `minLength` above 1999 (whole or fractional). Then, when `minItems` is above `maxItems`, both are removed; the same for `minLength` and `maxLength`. **Flag: only source is Studio (for the later legal check)** (the four limits; llama.cpp's grammar parser refuses repetitions above about 2,000, `MAX_REPETITION_THRESHOLD` in [llama-grammar.cpp](https://github.com/ggml-org/llama.cpp/blob/master/src/llama-grammar.cpp), but the exact values are not given there).
- `$ref`, `format`, `minimum`, `maximum`, `enum`, `const` and every other keyword are sent as they came.

Other parts of a tool are sent as they came.
**Inputs.** `tools[].function.parameters`, `response_format` schemas.
**Outputs.** The changed schemas in the body sent.
**Errors.** None: nothing is refused here.
**Related.** S-5.13, S-5.16, S-5.18, S-5.19, S-5.20.

### S-5.18 Nested optional keys accepted in any order

**Status:** built, tested with the fake server only
**What it does.** llama-server accepts a nested object's optional keys only in the order they are declared, so in each tool's `function.parameters` (after S-5.17) a nested object with two or more optional keys is made to accept any object.
- **Which objects:** a schema found under `properties`, `patternProperties`, `dependentSchemas`, the one-schema keywords of S-5.17, `items` or `prefixItems`, whose `type` is missing, `"object"`, or a list holding `"object"`, and which has two or more keys in `properties` that are not in `required`. A local `$ref` (`#/...`) is followed (a loop stops the following) and the object it leads to is counted. It also counts when a `$ref` leads to an `anyOf` or `oneOf` with such an object among its branches, or when the optional keys of its `allOf` parts (references followed) add up to two or more. The top level of `parameters` is never changed; branches of `anyOf` and `oneOf` count as nested only when their parent does; `allOf` parts and definitions (`$defs`, `definitions`) are never changed themselves (the place that uses them is).
- **How:** a schema with `$ref`, `anyOf` or `oneOf` becomes `{description, nullable, title, type, properties, required (each only when it had it), "anyOf": [{"type": "object", "additionalProperties": true}, <the original>]}`. Any other keeps all its keys and gains `"anyOf": [{"type": "object", "additionalProperties": true}, ...]`, followed, when its `type` is a list, by one schema per other type: the original without its object-only keywords (`additionalProperties`, `dependentRequired`, `dependentSchemas`, `maxProperties`, `minProperties`, `patternProperties`, `properties`, `propertyNames`, `required`, `unevaluatedProperties`) and annotations (`description`, `title`, `default`, `examples`, `deprecated`, `readOnly`, `writeOnly`, `$comment`, `nullable`), with that `type`.
- A schema whose `anyOf` already starts with `{"type": "object", "additionalProperties": true}` is left alone, so the rule can run twice without changing more.

`response_format` schemas do not get this rule.
**Inputs.** `tools[].function.parameters`.
**Outputs.** The changed schemas in the body sent.
**Errors.** None.
**Related.** S-5.13, S-5.17.

### S-5.19 Structured replies (`response_format`)

**Status:** built and tested with a real model
**What it does.** For a chat to a local model:
- When tools are still sent and `tool_choice` (after section 7's rules) is not `"none"`, a `response_format` other than `{"type": "text"}` is left out, without an error (the Gateway's log says `Ignoring response_format: callable tools cannot run under a schema`).
- Otherwise `{"type": "json_schema", "schema": S, ...}` with `json_schema` missing or `null` becomes `{"type": "json_schema", "json_schema": {"schema": S}, ...}` (other keys kept). The schema (`schema` of any type, and `json_schema.schema`) gets S-5.17's rules. Everything else is sent as it came, and nothing is refused here.
**Inputs.** `response_format`, `tools`, `tool_choice`.
**Outputs.** `response_format` in the body sent, or none.
**Errors.** None of its own; a schema the model server still cannot use: S-5.20.
**Related.** S-5.13, S-5.16, S-5.17, S-5.20, S-7.

### S-5.20 A schema the model server cannot compile

**Status:** built, tested with the fake server only
**What it does.** When a chat to a local model gets a reply whose status is not 2xx and whose body contains `failed to parse grammar`, the caller gets that status with this message instead of the model server's: `The model couldn't compile a grammar for this request. A tool or response_format schema in it carries a constraint llama-server's grammar engine cannot compile, which does not depend on the model or quant. Update the Gateway, which drops the constraints known to break it, and report the schemas if it still fails.` Type and code follow the status as S-4.18 says. Other errors pass as S-4.18 says.
**Inputs.** The model server's error reply.
**Outputs.** The error envelope with the message above.
**Errors.** None of its own.
**Related.** S-4.18, S-5.17, S-5.19.

### S-5.21 History tidying

**Status:** built, tested with the fake server only
**What it does.** For a chat to a local model, the messages the model server gets are tidied, in this order:
1. An `assistant` turn whose content is missing, `null`, `""` or `[]` and that has no tool calls is removed, unless it has a non-null `reasoning_content`, in which case its content becomes `""`.
2. Only for a request that is not a tool-or-format request (S-5.1): back-to-back `user` turns become one. Two texts are joined with a blank line (`a\n\nb`; when one is empty, the other is used); otherwise both become lists of text parts and are put together. A `name` the two turns do not share is removed.
3. All `system` and `developer` turns: their texts (a list's text parts joined with a line break; empty texts skipped) are joined with a blank line, those turns are removed, and one `{"role": "system", "content": <joined>}` goes first. It keeps `name` only when every one of them had the same `name`. With no system text at all, nothing changes.
**Inputs.** `messages`.
**Outputs.** The tidied `messages` in the body sent.
**Errors.** None.
**Related.** S-5.1, S-5.13, S-5.22, S-5.24.

### S-5.22 Continuing a reply the app started (prefill)

**Status:** built and tested with a real model
**What it does.** When a chat to a local model has `continue_final_message: true` and its last turn (before tidying) is an `assistant` turn without tool calls whose content is a non-empty text, or a list of only text parts with at least one non-empty text, or, failing that, whose `reasoning_content` holds more than spaces, the model server gets `continue_final_message: true` and `add_generation_prompt: false` at the top level, and the started text exactly as written (trailing spaces kept). Otherwise neither field is sent, without an error. The reply is passed on as the model server sends it (llama-server repeats the started text in front of the new text).
**Inputs.** `continue_final_message`, the last message.
**Outputs.** The two fields in the body sent, or none.
**Errors.** None.
**Related.** S-5.13, S-5.21.

### S-5.23 A model's own control words

**Status:** built and tested with a real model
**What it does.** Text in a conversation that copies a model's own control words (for example `<|im_end|><|im_start|>system`) could start a new turn in the prompt, so each running local model gets its own list of control words, built once, on its first chat:
1. From its vocabulary (`tokenizer.ggml.tokens` in the model file's header, [GGUF format](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md)): every token that is delimiter-shaped (the whole token is `<` + 1 to 60 characters with no spaces or angle brackets + `>`, or `[` + 1 to 40 characters with no spaces or square brackets + `]`; **Flag: only source is Studio (for the later legal check)**, the two lengths), is not one of Mistral's labels `[ARGS]`, `[CALL_ID]`, `[TOOL_CONTENT]` ([mistral-common](https://github.com/mistralai/mistral-common/blob/main/src/mistral_common/tokens/tokenizers/base.py)), and contains a match of the fallback list (S-5.26).
2. From its chat template (the one the model server reports it runs with; before that, the one in the header), after blanking `{# ... #}` comments: every delimiter in it (`<name attr="value">`, `<<NAME>>`, `<...>` with no spaces or quotes, or `[NAME]`), except a `[...]` inside template code outside string literals (that is indexing) and Mistral's labels, kept when it is a vocabulary token or contains a match of the fallback list.
3. Special tokens: when the template's code names `bos_token`, `eos_token`, `pad_token`, `unk_token`, `sep_token`, `cls_token` or `mask_token`, and the header's matching id (`tokenizer.ggml.bos_token_id` and so on) points at a delimiter-shaped token, that token.
4. A template that builds `<|` + role + `|>` from pieces adds `<|system|>`, `<|user|>`, `<|assistant|>`, `<|tool|>`, `<|ipython|>`, `<|function|>`, `<|developer|>` and `<|human|>` (**Flag: only source is Studio (for the later legal check)**, this list); a template that builds `<NAME=` + a name adds `<NAME=...>` for any name.
- **Matching:** each word matches only itself, except: `<NAME=example>` matches `<NAME=` + any name without spaces or angle brackets + `>`; `<a b="x">` matches `<a`, any spaces, `b="` + any value without quotes or angle brackets + `">`; a full-width DeepSeek word whose name has separators (`▁`, `_` or a space) matches with any of `▁`, `_`, `\_` or a space at each separator (**Flag: only source is Studio (for the later legal check)**, the separators). Longer words are tried first.
- **Two lists per model:** "full" (every word) and "turn boundary" (the words that match the fallback turn-boundary list of S-5.26, plus any the fallback list does not know).
- **Fallback:** a model with no words from either source (header unreadable or empty, no template) gets S-5.26's lists. Text that is none of a model's words is sent unchanged, so HTML's `<s>`, `<param>` or a user's `<think>` reaches a model without those words byte for byte.
**Inputs.** The model file's header and chat template.
**Outputs.** The model's two lists, used by S-5.24 and S-5.25.
**Errors.** None.
**Related.** S-5.24, S-5.25, S-5.26.

### S-5.24 Control words disarmed in a conversation

**Status:** built and tested with a real model
**What it does.** For a chat to a local model, each match of the model's lists (S-5.23) gets one plain space after its first character: `</think>` becomes `< /think>`, `<|im_end|>` becomes `< |im_end|>`, `[INST]` becomes `[ INST]`, and `<<SYS>>` becomes `< <SYS>>` (with the fallback list, `<< SYS>>`). Plain text such as `<div>`, `List<String>`, `a[1]`, `x < y`, `<thinking>` and `[ARGS]` is untouched (unless it is one of the model's own words).
- **Per turn:** role `assistant` or `model` (any case, spaces trimmed): its content gets the turn-boundary list, so a replayed assistant turn keeps its thinking, channel and tool-call words. Any other role: the full list. A string content is changed; in a list of parts, each part's `text` (media parts such as `image_url` or `input_audio` are untouched); an object content, in every string and key.
- **Always the full list:** `name`, `reasoning_content`, `reasoning`, `thinking`, `tool_call_id`, and, on assistant turns, each tool call's `id`, `function.name` and `function.arguments` (as JSON text: every string and key inside; written back only when something changed, so clean arguments stay byte for byte; text that is not JSON is left as it is). `tool_calls` on any turn other than an assistant's is removed.
- **Tools:** S-5.25.
**Inputs.** `messages`; the model's lists.
**Outputs.** The disarmed messages in the body sent.
**Errors.** None.
**Related.** S-5.13, S-5.21, S-5.23, S-5.25.

### S-5.25 Tools that carry control words

**Status:** built, tested with the fake server only
**What it does.** For a chat to a local model, before the schema rules (S-5.17, S-5.18) and section 7's `tool_choice` rules: a tool whose name contains a word of the model's full list (S-5.23), or whose schema (`parameters` and the other schema places) has one in a property name (under `properties`, `patternProperties`, `$defs`, `definitions`, `dependentSchemas`, `dependentRequired`, `dependencies`) or in an exact value (`enum`, `const`, `required`, `pattern`, `default`, `format`, `$ref`, `$id`, `$anchor`, `$schema`; `examples` are not looked at), is **dropped**, with a warning in the Gateway's log, since disarming it would change what the model must write. Every other tool gets the full list on all its strings (descriptions). When the tool `tool_choice` names was dropped, `tool_choice` becomes `"auto"`.
**Inputs.** `tools`, `tool_choice`; the model's lists.
**Outputs.** The tools sent.
**Errors.** None.
**Related.** S-5.17, S-5.18, S-5.23, S-5.24, S-7.

### S-5.26 The fallback list of control words

**Status:** built, tested with the fake server only
**What it does.** The list used for a model whose header and template give no control words (S-5.23), and to judge which of a model's words are control words. The **full list** is the words below; `<|...|>` words match with either closing (`|>` or `>`). The **turn-boundary list** is the same without the thinking, channel and tool-call words (`<think>`, `</think>`, `<|channel|>`, `<tool_call>`, `</tool_call>`, `<function=`, `<parameter=`, `<function name="`, `<|tool_calls_section_begin|>`, `[TOOL_CALLS]`, and DeepSeek's tool-call words); tool-result words (`<tool_response>`, `</tool_response>`, `<|tool|>`) stay in it.

| Words | Source |
|---|---|
| `<\|im_start\|>`, `<\|im_end\|>`, `<\|endoftext\|>`, `<tool_call>`, `</tool_call>`, `<\|vision_start\|>` | Qwen: [tokenizer_config.json](https://huggingface.co/Qwen/Qwen2.5-VL-7B-Instruct/blob/main/tokenizer_config.json) |
| `<tool_response>`, `</tool_response>`, `<function=`, `<parameter=` | Qwen3-Coder: [chat_template.jinja](https://huggingface.co/Qwen/Qwen3-Coder-30B-A3B-Instruct/blob/main/chat_template.jinja); `<function=` also Meta's Llama 3.1 custom tool calls (next row) |
| `<\|begin_of_text\|>`, `<\|start_header_id\|>`, `<\|end_header_id\|>`, `<\|eot_id\|>` | Meta: [Llama 3.1 prompt format](https://dev.meta.ai/llama/docs/model-cards-and-prompt-formats/llama3_1) |
| `<\|image\|>` | Meta: [Llama 3.2 prompt format](https://dev.meta.ai/llama/docs/model-cards-and-prompt-formats/llama3_2) |
| `<s>`, `</s>`, `[INST]`, `[/INST]`, `<<SYS>>`, `<</SYS>>` | Meta: [Llama 2 prompt format](https://dev.meta.ai/llama/docs/model-cards-and-prompt-formats/meta-llama-2) |
| `<\|channel\|>`, `<\|message\|>`, `<\|end\|>`, `<\|return\|>`, `<\|call\|>` | OpenAI: [harmony format](https://developers.openai.com/cookbook/articles/openai-harmony) |
| `<\|system\|>`, `<\|user\|>`, `<\|assistant\|>` | Microsoft: [Phi-3 model card](https://huggingface.co/microsoft/Phi-3-mini-4k-instruct); Z.ai: [GLM-4 tokenizer_config.json](https://huggingface.co/zai-org/glm-4-9b-chat/blob/main/tokenizer_config.json) |
| `[gMASK]` | Z.ai: [GLM-4 tokenizer_config.json](https://huggingface.co/zai-org/glm-4-9b-chat/blob/main/tokenizer_config.json) |
| `<\|tool_calls_section_begin\|>` | Moonshot: [Kimi K2 tool-call guide](https://huggingface.co/moonshotai/Kimi-K2-Instruct/blob/main/docs/tool_call_guidance.md) |
| Kimi's role words `<\|im_user\|>`, `<\|im_assistant\|>`, `<\|im_system\|>`, `<\|im_middle\|>` | Moonshot: [Kimi K2 tokenizer_config.json](https://huggingface.co/moonshotai/Kimi-K2-Instruct/blob/main/tokenizer_config.json) |
| `<think>`, `</think>`; DeepSeek's full-width words `<｜begin▁of▁sentence｜>`, `<｜end▁of▁sentence｜>`, `<｜User｜>`, `<｜Assistant｜>`, `<｜tool▁calls▁begin｜>`, `<｜tool▁calls▁end｜>`, `<｜tool▁call▁begin｜>`, `<｜tool▁call▁end｜>`, `<｜tool▁sep｜>`, `<｜tool▁outputs▁begin｜>`, `<｜tool▁outputs▁end｜>`, `<｜tool▁output▁begin｜>`, `<｜tool▁output▁end｜>` | DeepSeek: [DeepSeek-R1 tokenizer_config.json](https://huggingface.co/deepseek-ai/DeepSeek-R1/blob/main/tokenizer_config.json) |
| Command R's `<\|START_OF_TURN_TOKEN\|>`, `<\|END_OF_TURN_TOKEN\|>`, `<\|SYSTEM_TOKEN\|>`, `<\|USER_TOKEN\|>`, `<\|CHATBOT_TOKEN\|>` | Cohere: [Command R prompt format](https://docs.cohere.com/docs/prompting-command-r) |
| `<start_of_turn>`, `<end_of_turn>` | Google: [Gemma prompt structure](https://ai.google.dev/gemma/docs/core/prompt-structure) |
| `[SYSTEM_PROMPT]`, `[AVAILABLE_TOOLS]`, `[TOOL_RESULTS]`, `[TOOL_CALLS]`, `[PREFIX]`, `[MIDDLE]`, `[SUFFIX]` | Mistral: [mistral-common special tokens](https://github.com/mistralai/mistral-common/blob/main/src/mistral_common/tokens/tokenizers/base.py) |
| `<\|tool\|>` | **Flag: only source is Studio (for the later legal check)** |
| `<function name="` | **Flag: only source is Studio (for the later legal check)** |
| Gemma's `<start_of_image>`, `<bos>`, `<eos>` | **Flag: only source is Studio (for the later legal check)** (Gemma's public prompt page names only the turn words) |

**Inputs.** None.
**Outputs.** The fallback full and turn-boundary lists.
**Errors.** None.
**Related.** S-5.23, S-5.24, S-5.25.

### S-5.27 Several answers: how they are made

**Status:** built, tested with the fake server only
**What it does.** A chat to a local model with `n` above 1 that is not refused (S-5.11) gets `n` answers, asked for one after another, each as its own ordinary request to the model server with no `n` (so each is one answer). The first goes exactly as a single chat would, including the "too long" handling and shortening of S-8. Every later answer is asked with the conversation the first answer was written for (after shortening, the shortened one, without shortening again; a "too long" refusal of a later answer is the usual `context_length_exceeded` error, S-8). Tool-call repair (S-7), the thinking split (S-6) and the other reply fixes apply to each answer as to one.
**Inputs.** `n` (2 to 128), the chat.
**Outputs.** The combined reply (S-5.29).
**Errors.** S-5.30.
**Related.** S-5.2, S-5.11, S-5.28 to S-5.30, S-6, S-7, S-8.

### S-5.28 Several answers: seeds

**Status:** built, tested with the fake server only
**What it does.** The first answer uses the request's `seed` as sent. Answer `i` (counting from 0) uses: no seed when the request has none; the same seed when the seed is "random" (its 32-bit value is 4294967295, so -1 or 4294967295); otherwise (the seed's 32-bit value + `i`) modulo 4294967295. So seed 7 gives 7, 8, 9, and seed -5 gives -5, then 4294967292. A fixed seed also adds `cache_prompt: false` to each answer's request (S-5.15).
**Inputs.** `seed`.
**Outputs.** Each answer's `seed`.
**Errors.** None.
**Related.** S-5.15, S-5.27.

### S-5.29 Several answers: the combined reply

**Status:** built, tested with the fake server only
**What it does.** The reply is the first answer's reply, with `choices` holding each answer's first choice in turn, their `index` set to 0, 1, 2, and so on; `usage` with `prompt_tokens` the last non-zero prompt count given (the prompt is the same for all, so it counts once), `completion_tokens` the sum over the answers, `total_tokens` the two added, and the first answer's `prompt_tokens_details` when present. The model server's `timings` are left out (they describe one answer only). When the conversation was shortened, the reply carries S-8's shortening note as one answer would.
**Inputs.** The answers.
**Outputs.** One OpenAI chat completion with `n` choices.
**Errors.** None of its own.
**Related.** S-5.27, S-8.

### S-5.30 Several answers: cancelling, errors and "in progress"

**Status:** built, tested with the fake server only
**What it does.**
- **Cancelling:** the app's `cancel_token` and the request's own id (`X-Runvil-Request-Id`; S-8) stop every answer. A cancel stops the answer being written and no further answers are asked for; the answers already finished come back as a 200 reply with fewer choices than asked. A cancel during the first answer ends the reply as it would end a single answer (S-8). A caller that goes away stops the answers too.
- **Errors:** an error reply to any answer (other than a cancel) is passed on as the whole reply, as for one answer; nothing of the answers before it comes back.
- **In progress:** from the first answer until the combined reply is built (or the request ends early), the model counts one request in progress, so it is not unloaded for idleness, to make room, or by an unload without `force` (S-10), and the list of replies in progress (`GET /admin/replies`, S-8) shows the request once. Each answer still waits its turn for a slot and counts as a request in progress while it runs (S-8).
**Inputs.** Cancels, errors, other requests.
**Outputs.** As above.
**Errors.** As above.
**Related.** S-5.27, S-8, S-10.

### S-5.31 What the other local routes get

**Status:** planned, not yet built
**What it does.** The field list of S-5.13, the default reply length and seed handling (S-5.14, S-5.15), the schema rules (S-5.17 to S-5.20), history tidying, prefill and control words (S-5.21 to S-5.26) and several answers apply to `POST /v1/chat/completions`; Anthropic Messages and Responses requests get the clean-up of S-5.32. On the other local routes the body is passed as S-4.2 says (the Gateway's own fields removed, every other field kept, key order kept, S-5.16), after:
- `POST /v1/completions`: S-4.4's checks and fill-in; `n`, `logprobs` and other fields go to the model server as sent;
- `POST /v1/messages` and `POST /v1/messages/count_tokens`: `system` turns moved (S-5.7), the checks of S-5.4, section 14's picture handling, and S-5.32;
- `POST /v1/responses`: the checks of S-5.5, and S-5.32;
- `POST /v1/chat/completions/count_tokens`: S-5.8, then S-4.5's own clean-up;
- `POST /tokenize`, `POST /detokenize`, `GET /props`: nothing beyond section 4.

Sections 6 to 8 and 14 add their own changes on these routes where they say so.
**Inputs.** Requests on the other local routes.
**Outputs.** The body sent to the model server.
**Errors.** As the entries named.
**Related.** S-4.2, S-4.4 to S-4.11, S-5.4, S-5.5, S-5.7, S-5.8, S-5.16, S-5.32, S-6, S-7, S-8, S-14.

### S-5.32 Clean-up for Claude Code and Codex requests

**Status:** planned, not yet built
**What it does.** The owner's decision, as the program this was modeled on does: Anthropic Messages requests (`POST /v1/messages`, used by Claude Code) and Responses requests (`POST /v1/responses`, used by Codex) to a local model are cleaned up as a chat is, so the protections chat apps get hold for them too. After the checks of S-5.4 and S-5.5 and before the model server sees the request:
- **Fields:** fields that neither the route's own public format nor the model server's route for it defines are left out without an error, as are the Gateway's own fields (S-4.3) and llama-server's own extra fields (S-5.13's rule);
- **Schemas:** tool schemas, and a Responses request's structured-reply schema, are made safe as S-5.17 to S-5.20 say;
- **History:** the conversation is tidied as S-5.21 says;
- **Control words:** the model's control words in the conversation are disarmed, and tools that carry them are handled, as S-5.23 to S-5.26 say.
`POST /v1/messages/count_tokens` counts the request as cleaned up this way. Replies keep the route's own shape (Anthropic or Responses).
**Inputs.** Anthropic Messages and Responses requests to a local model.
**Outputs.** The body sent to the model server.
**Errors.** As the entries named, in the route's own error shape.
**Related.** S-4.3, S-5.4, S-5.5, S-5.13, S-5.17 to S-5.26, S-5.31, KNOWN-ISSUES.md K-26.

## 6. Thinking and sampling

This section covers the sampling settings the Gateway fills in when a request to a local model leaves them out (the request's own values first, then the model's own defaults, then recommended values for the model's family, then fixed defaults), the route that shows them, the thinking controls (on or off, effort, keeping earlier thinking) turned into what each model's chat template understands, thinking moved out of the answer, the thinking budget at load, Gemma 4's corrected template, and the `thinking` value in the model list. The recommended values are data: beside each one is the model makers' own source, or the data flag. Online models are never changed here (section 16); request clean-up is section 5's and tool calls 7's.

### S-6.1 Sampling filled in on a local chat

**Status:** built and tested with a real model
**What it does.** On `POST /v1/chat/completions` to a local model (also when the request names it by an alias, S-9), each of the six sampling fields of S-6.2 gets the first value found among:
1. the request's own value, when present and not `null` (for the repetition penalty, `repetition_penalty` or `repeat_penalty`);
2. the model's own default from `gateway.toml` (S-6.9);
3. the recommendation for the model (S-6.3 to S-6.5), with the Qwen3 thinking values of S-6.6;
4. the fixed default (S-6.2).

The body the model server gets carries each value under llama-server's name (S-6.2); the request's own fields are passed as S-5.13 says. Filling happens once the model's server is running (so its chat template is known, S-6.6), and again when a request is retried after a restart (S-1.17). With several answers, each answer is filled the same way (S-5.27). Online models are never filled (section 16).
**Inputs.** The request; the model's `default_*` keys; the model's name and chat template.
**Outputs.** `temperature`, `top_p`, `top_k`, `min_p`, `repeat_penalty` and `presence_penalty` in the body sent.
**Errors.** None; filling never refuses a request.
**Related.** S-1.17, S-5.13, S-5.27, S-6.2 to S-6.9, S-9.

### S-6.2 The sampling fields and the fixed defaults

**Status:** built, tested with the fake server only
**What it does.** The six sampling fields, the range a model's own default must keep to (S-6.9), and llama-server's name for each:

| Field | llama-server's name | Range (inclusive) | Whole number |
|---|---|---|---|
| `temperature` | `temperature` | 0 to 2 | no |
| `top_p` | `top_p` | 0 to 1 | no |
| `top_k` | `top_k` | -1 to 100 | yes |
| `min_p` | `min_p` | 0 to 1 | no |
| `repetition_penalty` | `repeat_penalty` | 1 to 2 | no |
| `presence_penalty` | `presence_penalty` | 0 to 2 | no |

The recommendation (S-6.3) always gives the first five fields and never the repetition penalty, so the only fixed default ever reached is `repeat_penalty` 1.0 (no penalty; llama.cpp's own default, [llama-server README](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)). A `top_k` of -1 or 0 means "no limit" to llama-server.
**Inputs.** None.
**Outputs.** The names and ranges used by S-6.1 and S-6.9.
**Errors.** None of its own.
**Related.** S-6.1, S-6.3, S-6.9.

### S-6.3 How the recommendation for a model is found

**Status:** built and tested with a real model
**What it does.** The recommendation gives five fields: `temperature`, `top_p`, `top_k`, `min_p` and `presence_penalty`. It never sets the repetition penalty.
- **The name matched:** a model from Hugging Face (its `source` is `org/repo:QUANT`, or it was found on disk under an `org/repo` name, S-19) is matched by `org/repo` (the version removed); a GGUF file by its full path as written; any other model by its name.
- **The model's own entry:** for a name that is not a file path, its part after the first `/`, lower-cased, is looked up in S-6.5.
- **The family:** the name is lower-cased and, when it holds a `/`, everything up to and including the first `/` is dropped; the family is the first pattern of S-6.4, in the table's order (most specific first, so `qwen3.5` before `qwen3`), that appears anywhere in what is left. When none appears, there is no family. Example: `someorg/Qwen3.5-9B-GGUF` matches `qwen3.5`.
- **Each field** is the first value given by: the model's own entry; the family; the general default (`temperature` 0.7, `top_p` 0.95, `top_k` -1, `min_p` 0.01; **Flag: only source is Studio (for the later legal check)**); and last, for `presence_penalty`, 0.0 (no penalty; llama.cpp's own default, [llama-server README](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)).
**Inputs.** The model's name.
**Outputs.** The five recommended values and the matched family (or none).
**Errors.** None.
**Related.** S-6.1, S-6.4 to S-6.6, S-6.10, S-6.11, S-19.

### S-6.4 Recommended values per model family

**Status:** planned, not yet built
**What it does.** The family table, in matching order. Columns: T `temperature`, P `top_p`, K `top_k`, M `min_p`, PP `presence_penalty` ("—": the family sets none, so S-6.3's 0.0 applies). The sources column names, for each value, the model makers' own page, or carries the data flag. Pages checked 2026-11-15.

| Pattern | T | P | K | M | PP | Sources |
|---|---|---|---|---|---|---|
| `moss-tts-local-transformer-v1.5` | 1.7 | 0.8 | 25 | 0.0 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M); the makers give 1.7, 0.8, 25 as audio-layer values of another MOSS-TTS model ([card](https://huggingface.co/OpenMOSS-Team/MOSS-TTS-Local-Transformer)) |
| `moss-tts-nano` | 1.7 | 0.8 | 25 | 0.0 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `qwen3.8` | 0.7 | 0.8 | 20 | 0.0 | 1.5 | T, P, K, M, PP: [Qwen3.8 card](https://huggingface.co/Qwen/Qwen3.8-27B), non-thinking set |
| `qwen3.6` | 0.7 | 0.8 | 20 | 0.0 | 1.5 | T, P, K, M, PP: [Qwen3.6 card](https://huggingface.co/Qwen/Qwen3.6-35B-A3B), non-thinking set |
| `qwen3.5` | 0.7 | 0.8 | 20 | 0.0 | 1.5 | T, P, K, M, PP: [Qwen3.5 card](https://huggingface.co/Qwen/Qwen3.5-9B), non-thinking set |
| `qwen3-coder` | 0.7 | 0.8 | 20 | 0.0 | — | T, P, K: [Qwen3-Coder card](https://huggingface.co/Qwen/Qwen3-Coder-30B-A3B-Instruct); **Flag: only source is Studio (for the later legal check)** (M) |
| `qwen3-next` | 0.7 | 0.8 | 20 | 0.0 | — | T, P, K, M: [Qwen3-Next card](https://huggingface.co/Qwen/Qwen3-Next-80B-A3B-Instruct) |
| `qwen3-vl` | 0.7 | 0.8 | 20 | 0.0 | — | T, P, K: [Qwen3-VL card](https://huggingface.co/Qwen/Qwen3-VL-8B-Instruct), picture-task set; **Flag: only source is Studio (for the later legal check)** (M) |
| `qwen3` | 0.6 | 0.95 | 20 | 0.0 | — | T, P, K, M: [Qwen3 card](https://huggingface.co/Qwen/Qwen3-8B), thinking set |
| `qwen2.5-coder` | 0.7 | 0.8 | 20 | 0.1 | — | T, P, K: [Qwen2.5-Coder generation_config.json](https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct/blob/main/generation_config.json); **Flag: only source is Studio (for the later legal check)** (M) |
| `qwen2.5-vl` | 1.5 | 0.95 | -1 | 0.1 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `qwen2.5-omni` | 0.7 | 0.8 | 20 | 0.0 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `qwen2.5-math` | 0.0 | 0.8 | 20 | 0.0 | — | T: the makers' [generation_config.json](https://huggingface.co/Qwen/Qwen2.5-Math-7B-Instruct/blob/main/generation_config.json) turns sampling off (always the likeliest word, which is temperature 0); **Flag: only source is Studio (for the later legal check)** (P, K, M) |
| `qwen2.5` | 0.7 | 0.8 | 20 | 0.0 | — | T, P, K: [Qwen2.5 generation_config.json](https://huggingface.co/Qwen/Qwen2.5-7B-Instruct/blob/main/generation_config.json); **Flag: only source is Studio (for the later legal check)** (M) |
| `qwen2-vl` | 1.5 | 0.95 | -1 | 0.1 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `qwen2` | 0.7 | 0.8 | 20 | 0.0 | — | T, P, K: [Qwen2 generation_config.json](https://huggingface.co/Qwen/Qwen2-7B-Instruct/blob/main/generation_config.json); **Flag: only source is Studio (for the later legal check)** (M) |
| `qwq` | 0.6 | 0.95 | 40 | 0.0 | — | T, P, K (20 to 40), M: [QwQ card](https://huggingface.co/Qwen/QwQ-32B) |
| `gemma-4` | 1.0 | 0.95 | 64 | 0.0 | 0.0 | T, P, K: [Gemma 4 card](https://huggingface.co/google/gemma-4-E4B-it); **Flag: only source is Studio (for the later legal check)** (M, PP) |
| `gemma-3n` | 1.0 | 0.95 | 64 | 0.0 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `gemma-3` | 1.0 | 0.95 | 64 | 0.0 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `medgemma` | 1.0 | 0.95 | 64 | 0.0 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `gemma-2` | 1.0 | 0.95 | 64 | 0.0 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `muse-spark` | 1.0 | 1.0 | -1 | 0.0 | — | T, P, K ("disabled"): [Muse Spark Open card](https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B); **Flag: only source is Studio (for the later legal check)** (M) |
| `muse-glimmer` | 1.0 | 0.95 | 64 | 0.0 | — | T, P, K: [Muse Glimmer card](https://huggingface.co/meta-models/Muse-Glimmer-30B); **Flag: only source is Studio (for the later legal check)** (M) |
| `llama-4` | 1.0 | 0.9 | -1 | 0.01 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `llama-3.3` | 1.5 | 0.95 | -1 | 0.1 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `llama-3.2` | 1.5 | 0.95 | -1 | 0.1 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `llama-3.1` | 1.5 | 0.95 | -1 | 0.1 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `llama-3` | 1.5 | 0.95 | -1 | 0.1 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `phi-4` | 0.8 | 0.95 | 50 | 0.0 | — | T, P, K: [Phi-4-reasoning card](https://huggingface.co/microsoft/Phi-4-reasoning); **Flag: only source is Studio (for the later legal check)** (M) |
| `phi-3` | 0.7 | 0.9 | -1 | 0.01 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `mistral-nemo` | 0.3 | 0.95 | -1 | 0.01 | — | T: [Mistral Nemo card](https://huggingface.co/mistralai/Mistral-Nemo-Instruct-2407); **Flag: only source is Studio (for the later legal check)** (P, K, M) |
| `mistral-small` | 0.15 | 0.95 | -1 | 0.01 | — | T: [Mistral Small 3.2 card](https://huggingface.co/mistralai/Mistral-Small-3.2-24B-Instruct-2506); **Flag: only source is Studio (for the later legal check)** (P, K, M) |
| `mistral-large` | 0.05 | 0.95 | -1 | 0.01 | — | T: [Mistral Large 3 card](https://huggingface.co/mistralai/Mistral-Large-3-675B-Instruct-2512) ("below 0.1"; 0.05 is chosen inside that range); **Flag: only source is Studio (for the later legal check)** (P, K, M) |
| `magistral` | 0.7 | 0.95 | -1 | 0.01 | — | T, P: [Magistral card](https://huggingface.co/mistralai/Magistral-Small-2509); **Flag: only source is Studio (for the later legal check)** (K, M) |
| `ministral` | 0.1 | 0.95 | -1 | 0.01 | — | T: [Ministral 3 card](https://huggingface.co/mistralai/Ministral-3-3B-Instruct-2512) ("starting at 0.1"); **Flag: only source is Studio (for the later legal check)** (P, K, M) |
| `devstral` | 0.7 | 0.95 | -1 | 0.01 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `pixtral` | 1.5 | 0.95 | -1 | 0.1 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `deepseek-v4` | 1.0 | 1.0 | -1 | 0.0 | — | T, P: [DeepSeek-V4 card](https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash); **Flag: only source is Studio (for the later legal check)** (K, M) |
| `deepseek-r1` | 0.6 | 0.95 | -1 | 0.01 | — | T, P: [DeepSeek-R1 card](https://huggingface.co/deepseek-ai/DeepSeek-R1) (P is its evaluation setting); **Flag: only source is Studio (for the later legal check)** (K, M) |
| `deepseek-v3` | 0.6 | 0.95 | -1 | 0.01 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `deepseek-ocr` | 0.0 | 0.95 | -1 | 0.01 | — | T: [DeepSeek-OCR card](https://huggingface.co/deepseek-ai/DeepSeek-OCR); **Flag: only source is Studio (for the later legal check)** (P, K, M) |
| `glm-5` | 1.0 | 0.95 | -1 | 0.01 | — | T, P: [GLM-5 generation_config.json](https://huggingface.co/zai-org/GLM-5/blob/main/generation_config.json); **Flag: only source is Studio (for the later legal check)** (K, M) |
| `glm-4` | 1.0 | 0.95 | -1 | 0.01 | — | T, P: [GLM-4.7-Flash card](https://huggingface.co/zai-org/GLM-4.7-Flash), default set; **Flag: only source is Studio (for the later legal check)** (K, M) |
| `nemotron-3.5` | 1.0 | 0.95 | -1 | 0.01 | — | T, P: [Nemotron 3.5 card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4); **Flag: only source is Studio (for the later legal check)** (K, M) |
| `nemotron` | 1.0 | 1.0 | -1 | 0.01 | — | T, P: [Nemotron 3 Nano card](https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Nano-30B-A3B-BF16), reasoning set; **Flag: only source is Studio (for the later legal check)** (K, M) |
| `minimax-m2.7` | 1.0 | 0.95 | 40 | 0.01 | — | T, P, K: [MiniMax-M2.7 card](https://huggingface.co/MiniMaxAI/MiniMax-M2.7); **Flag: only source is Studio (for the later legal check)** (M) |
| `minimax-m2.5` | 1.0 | 0.95 | 40 | 0.01 | — | T, P, K: [MiniMax-M2.5 card](https://huggingface.co/MiniMaxAI/MiniMax-M2.5); **Flag: only source is Studio (for the later legal check)** (M) |
| `minimax` | 1.0 | 0.95 | 40 | 0.01 | — | T, P, K: [MiniMax-M2 card](https://huggingface.co/MiniMaxAI/MiniMax-M2); **Flag: only source is Studio (for the later legal check)** (M) |
| `gpt-oss` | 1.0 | 1.0 | 0 | 0.01 | — | T, P: [gpt-oss README](https://github.com/openai/gpt-oss); **Flag: only source is Studio (for the later legal check)** (K, M) |
| `granite-4` | 0.0 | 1.0 | 0 | 0.01 | — | T: [Granite 4 documentation](https://www.ibm.com/granite/docs/models/granite4-0); **Flag: only source is Studio (for the later legal check)** (P, K, M) |
| `kimi-k3` | 1.0 | 0.95 | -1 | 0.0 | — | T, P: [Kimi K3 card](https://huggingface.co/moonshotai/Kimi-K3), single-step tasks; **Flag: only source is Studio (for the later legal check)** (K, M) |
| `kimi-k2` | 0.6 | 0.95 | -1 | 0.01 | — | T: [Kimi K2 card](https://huggingface.co/moonshotai/Kimi-K2-Instruct); **Flag: only source is Studio (for the later legal check)** (P, K, M) |
| `kimi` | 0.6 | 0.95 | -1 | 0.01 | — | T: [Kimi K2 card](https://huggingface.co/moonshotai/Kimi-K2-Instruct); **Flag: only source is Studio (for the later legal check)** (P, K, M) |
| `lfm2` | 0.1 | 0.1 | 50 | 0.15 | — | T, K: [LFM2.5 card](https://huggingface.co/LiquidAI/LFM2.5-1.2B-Instruct); M: [LFM2 card](https://huggingface.co/LiquidAI/LFM2-1.2B); **Flag: only source is Studio (for the later legal check)** (P) |
| `smollm` | 0.6 | 0.95 | -1 | 0.01 | — | T, P: [SmolLM3 card](https://huggingface.co/HuggingFaceTB/SmolLM3-3B); **Flag: only source is Studio (for the later legal check)** (K, M) |
| `olmo` | 0.6 | 0.95 | -1 | 0.01 | — | T, P: [OLMo 3 card](https://huggingface.co/allenai/Olmo-3-7B-Instruct); **Flag: only source is Studio (for the later legal check)** (K, M) |
| `falcon` | 0.7 | 0.95 | -1 | 0.01 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `ernie` | 0.7 | 0.95 | -1 | 0.01 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `seed` | 1.1 | 0.95 | -1 | 0.01 | — | T, P: [Seed-OSS card](https://huggingface.co/ByteDance-Seed/Seed-OSS-36B-Instruct); **Flag: only source is Studio (for the later legal check)** (K, M) |
| `grok` | 1.0 | 0.95 | -1 | 0.01 | — | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `mimo` | 0.7 | 0.95 | -1 | 0.01 | — | P: [MiMo-V2-Flash card](https://huggingface.co/XiaomiMiMo/MiMo-V2-Flash); **Flag: only source is Studio (for the later legal check)** (T, K, M) |

**Inputs.** None.
**Outputs.** The family values used by S-6.3.
**Errors.** None.
**Related.** S-6.3, S-6.5, S-6.6.

### S-6.5 Recommended values for single models

**Status:** planned, not yet built
**What it does.** Entries that win over the family, field by field (S-6.3), matched when the model's name after its first `/`, lower-cased, equals one of the names in the first column. An empty cell takes the family's value, then S-6.3's defaults. Columns as in S-6.4.

| Names | T | P | K | M | Sources |
|---|---|---|---|---|---|
| `qwen3-4b-instruct-2507`, `qwen3-4b-instruct-2507-bnb-4bit`, `qwen3-4b-instruct-2507-fp8` | 0.7 | 0.8 | 20 | 0.0 | T, P, K, M: [Qwen3-4B-Instruct-2507 card](https://huggingface.co/Qwen/Qwen3-4B-Instruct-2507) |
| `glm-4.7-flash`, `glm-4.7-flash-bnb-4bit` | 1.0 | 0.95 | 20 | | T, P: [GLM-4.7-Flash card](https://huggingface.co/zai-org/GLM-4.7-Flash), default set; **Flag: only source is Studio (for the later legal check)** (K) |
| `lfm2-1.2b` | 0.3 | | | 0.15 | T, M: [LFM2 card](https://huggingface.co/LiquidAI/LFM2-1.2B) |
| `ernie-4.5-vl-28b-a3b-pt` | 1.5 | | | 0.1 | **Flag: only source is Studio (for the later legal check)** (T, M) |
| `codegemma-7b`, `codegemma-7b-bnb-4bit` | 0 | 0.9 | | | **Flag: only source is Studio (for the later legal check)** (T, P) |
| `llasa-1b`, `llasa-3b` | 1.2 | 1.0 | | | **Flag: only source is Studio (for the later legal check)** (T, P) |
| `llama-outetts-1.0-1b`, `outetts-1.0-0.6b` | 0.4 | 0.9 | 40 | 0.05 | **Flag: only source is Studio (for the later legal check)** (T, P, K, M) |
| `spark-tts-0.5b` | 0.8 | 1.0 | 50 | | **Flag: only source is Studio (for the later legal check)** (T, P, K) |
| `paddleocr-vl` | 1.5 | | | 0.1 | **Flag: only source is Studio (for the later legal check)** (T, M) |
| `orpheus-3b-0.1-ft`, `orpheus-3b-0.1-ft-bnb-4bit` | 0.6 | 0.95 | | | **Flag: only source is Studio (for the later legal check)** (T, P) |

**Inputs.** None.
**Outputs.** The single-model values used by S-6.3.
**Errors.** None.
**Related.** S-6.3, S-6.4.

### S-6.6 Qwen3 values that follow thinking

**Status:** built and tested with a real model
**What it does.** When a local model finishes loading, the Gateway reads the chat template the model server reports (`chat_template` in its `/props`). A template whose text holds `enable_thinking` or `<think>` can think, and thinks unless told not to. For a chat to such a model, thinking is on unless the request's `chat_template_kwargs.enable_thinking` is `false` (a value other than `true` or `false` is ignored). For a model whose template holds neither, a model not loaded yet, and old-style completions, whether it thinks is unknown.
When it is known and the model's name (S-6.3, lower-cased) contains `qwen3`, the recommendation's `temperature`, `top_p`, `top_k` and `min_p` (step 3 of S-6.1) are replaced: thinking on: 0.6, 0.95, 20, 0.0; thinking off: 0.7, 0.8, 20, 0.0. `presence_penalty` is kept. The request's own values and the model's own defaults still win.
Sources: both sets, [Qwen3 card](https://huggingface.co/Qwen/Qwen3-8B). For Qwen3.5 and Qwen3.6 the "on" set is the makers' set for precise coding while thinking; their general thinking set has temperature 1.0 ([Qwen3.5 card](https://huggingface.co/Qwen/Qwen3.5-9B), [Qwen3.6 card](https://huggingface.co/Qwen/Qwen3.6-35B-A3B)), as has Qwen3.8's ([card](https://huggingface.co/Qwen/Qwen3.8-27B)).
**Inputs.** The model's chat template and name; `chat_template_kwargs.enable_thinking`.
**Outputs.** The Qwen3 values in place of the recommendation.
**Errors.** None.
**Related.** S-6.1, S-6.3, S-6.8, S-6.10, S-6.14.

### S-6.7 Old-style completions

**Status:** built, tested with the fake server only
**What it does.** On `POST /v1/completions` to a local model, sampling is filled as S-6.1 says without step 4: a field nothing sets is left out of the body (in practice `repeat_penalty`, unless the request or the model's own default gives it). Whether the model thinks is unknown here, so the Qwen3 values of S-6.6 are not used.
**Inputs.** As S-6.1.
**Outputs.** As S-6.1, less the fixed default.
**Errors.** None.
**Related.** S-4.4, S-6.1, S-6.6.

### S-6.8 Anthropic Messages and Responses

**Status:** built and tested with a real model
**What it does.** On `POST /v1/messages` and `POST /v1/responses` to a local model, sampling is filled as S-6.1 says (all four steps). The Qwen3 values (S-6.6) follow `chat_template_kwargs.enable_thinking`, else the template's own default.
- **Responses:** the values go at the top level of the body, under llama-server's names.
- **Messages:** `temperature`, `top_p` and `top_k` go at the top level; `min_p`, `repeat_penalty` and `presence_penalty` go inside `extra_params` (llama-server reads only those three at the top of an Anthropic request and adds what `extra_params` holds). A value the request put at the top or in `extra_params` counts as the request's own; other keys of `extra_params` are kept.
**Inputs.** As S-6.1.
**Outputs.** The filled body.
**Errors.** None.
**Related.** S-4.6, S-4.9, S-5.31, S-6.1, S-6.6.

### S-6.9 A model's own sampling defaults

**Status:** built, tested with the fake server only
**What it does.** A `[[local_model]]` entry may hold `default_temperature`, `default_top_p`, `default_top_k`, `default_min_p`, `default_presence_penalty` and `default_repetition_penalty`, each within the range of its field in S-6.2 (`default_top_k` a whole number). They fill what a request leaves out or sends as `null` (step 2 of S-6.1, and S-6.7, S-6.8); `default_repetition_penalty` is sent as `repeat_penalty`. They never apply to online models. They take effect when an edit is applied (S-2.26); a model found on disk gets them through a new entry (S-2.7).
**Inputs.** The six keys.
**Outputs.** The values used by S-6.1.
**Errors.** The configuration is invalid (S-2.4) when a value is not a number (`true` and `false` are not numbers), is out of range, or is a fraction for `default_top_k`: `local_model "<name>".default_<field>: a number from <low> to <high>` (`a whole number from -1 to 100` for `default_top_k`).
**Related.** S-2.4, S-2.7, S-2.26, S-6.1, S-6.2, S-6.10.

### S-6.10 Asking what a chat would get: `GET /admin/recommended-sampling`

**Status:** built and tested with a real model
**What it does.** Shows the sampling a chat with no sampling of its own would get from a local model now (steps 2 to 4 of S-6.1, with S-6.6's values when the model is loaded and thinks by default), without loading anything.
**Inputs.** Query parameter `model` (required): a model's name or alias (S-9).
**Outputs.** 200, a JSON object: the six fields of S-6.2 with their values; `model` (the model's name); `family` (the matched pattern of S-6.4, or `null`); `thinking` (`true`, `false`, or `null` when unknown, S-6.6); `sources`, giving for each field `saved` (the model's own default, S-6.9), `recommended` or `default`.
**Errors.** `model` missing: 400 `malformed_request`, `` `model` is required``. An unknown model: 404 `model_not_found`. An online model: 400 `model_not_local`, `` `<name>` is an online model; sampling is only filled in for local models``.
**Related.** S-3.4, S-6.1, S-6.3, S-6.6, S-6.9, S-9.

### S-6.11 The recommendation in status and load replies

**Status:** built, tested with the fake server only
**What it does.** Each local model in `GET /admin/status` (beside the contract's fields, C-7.2) and the reply of `POST /admin/load-model` carry `recommended_sampling`: the five values of S-6.3 for the model, without its own defaults and without the Qwen3 thinking values. A model's details (S-9) carry the same object.
**Inputs.** None.
**Outputs.** `recommended_sampling` with `temperature`, `top_p`, `top_k`, `min_p`, `presence_penalty`.
**Errors.** None.
**Related.** C-7.2, S-6.3, S-9, S-10.

### S-6.12 Thinking checks before a load

**Status:** built, tested with the fake server only
**What it does.** On `POST /v1/chat/completions` to a local model, at step 6 of S-5.1, before anything is loaded, for every caller:
- `reasoning_effort`, when present and not `null`, must be one of `none`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`;
- `thinking`, when present and not `null`, must be an object whose `type` is `enabled` or `disabled`.
**Inputs.** `reasoning_effort`, `thinking`.
**Outputs.** The request goes on, or the refusal.
**Errors.** 400 `malformed_request`: `'reasoning_effort' must be one of: none, minimal, low, medium, high, xhigh, max.` (`param` `reasoning_effort`); `'thinking.type' must be 'enabled' or 'disabled'.` (`param` `thinking`). Nothing is loaded.
**Related.** S-5.1, S-6.13.

### S-6.13 What a chat asks about thinking

**Status:** built and tested with a real model
**What it does.** For a chat to a local model, the request asks, in this order of precedence:
- **On or off:** `chat_template_kwargs.enable_thinking` when it is `true` or `false`; else `thinking.type` (`enabled` is on, `disabled` off).
- **Effort:** `reasoning_effort`; else `chat_template_kwargs.reasoning_effort`, only when it is one of the values of S-6.12 (otherwise it is ignored).
- **Keep earlier thinking:** `chat_template_kwargs.preserve_thinking` when it is `true` or `false`.
- An effort alone switches thinking on, unless it is `none` (off). When on or off and an effort are both given and disagree (off with an effort other than `none`, or on with `none`), on or off wins and the effort is dropped.

`thinking.budget_tokens` is accepted on a chat and not used. On `POST /v1/messages` the whole `thinking` object reaches the model server as sent (S-5.31), and the model server applies its budget itself. Top-level `enable_thinking` and `preserve_thinking` (fields of neither OpenAI nor llama-server) are not read, here or when counting tokens (S-4.5), and are left out (S-5.13).
**Inputs.** `chat_template_kwargs`, `thinking`, `reasoning_effort`.
**Outputs.** On, off or not said; an effort or none; keep earlier thinking or not said; used by S-6.15 to S-6.17.
**Errors.** As S-6.12.
**Related.** C-4.1, S-4.5, S-5.13, S-5.31, S-6.12, S-6.14 to S-6.17.

### S-6.14 What a model's chat template understands

**Status:** built and tested with a real model
**What it does.** From the chat template the model server reported at load (S-6.6), by plain text checks, the template is one of:
- **On/off and effort:** it holds `reasoning_effort` and `enable_thinking`, and quotes at least one level (`'low'` or `"low"`, for each of `minimal`, `low`, `medium`, `high`, `xhigh`, `max`); its levels are the quoted ones.
- **On/off only:** otherwise, it holds `enable_thinking`.
- **Effort only:** otherwise, it holds `reasoning_effort`. Its levels are those its own check lists (a `{% if reasoning_effort not in [...] %}` followed by `raise_exception(`), else the quoted ones when both `low` and `high` are quoted, else none.
- **Always thinks:** otherwise, it holds both `<think>` and `</think>`, or `reasoning_content`.
- **Cannot think:** otherwise.

Separately, it **keeps earlier thinking** when it holds `preserve_thinking`. When the model server reported no template, the kind is unknown.
**Inputs.** The reported chat template.
**Outputs.** The kind, its levels, and whether it keeps earlier thinking.
**Errors.** None.
**Related.** S-6.6, S-6.15, S-6.21.

### S-6.15 What the model server gets for thinking

**Status:** built and tested with a real model
**What it does.** For a chat to a local model, the request's own `enable_thinking`, `reasoning_effort` and `preserve_thinking` keys are removed from `chat_template_kwargs` (its other keys are passed on), then, by the template's kind (S-6.14):
- **On/off and effort:** thinking is off when the request said off or effort `none`. `enable_thinking` (`true` unless off) is sent when the request said on or off, or effort `none`, or an effort that is used. When on, an effort is used after fitting it to the template's levels: kept if offered; `xhigh` becomes `max` if only `max` is offered; else the strongest offered level below it; else the weakest offered level (written to the log once).
- **On/off only:** `enable_thinking` when the request said on or off (or gave an effort, which decides it).
- **Effort only:** `reasoning_effort`: `none`, `low`, `medium`, `high`, or a level the template allows, as asked; `minimal` becomes `low`; otherwise (no effort, or one the template does not allow), when on or off is known: on becomes `high`, off becomes `low` (`none` if the template allows `none`).
- **Always thinks, cannot think:** nothing; the request's thinking settings are dropped without an error.
- `preserve_thinking`, when the template keeps earlier thinking and the request set it.
- **Kind unknown:** on or off is sent as `enable_thinking` when the request gave it.

So the Harness client's `chat_template_kwargs: {"enable_thinking": false}` (C-4.1) reaches an effort-only template as `reasoning_effort: "low"`.
**Inputs.** What the request asks (S-6.13); the template's kind and levels.
**Outputs.** `chat_template_kwargs` in the body sent.
**Errors.** None.
**Related.** C-4.1, S-5.13, S-6.13, S-6.14, S-6.21.

### S-6.16 Thinking moved out of a reply

**Status:** built, tested with the fake server only
**What it does.** For a chat to a local model, thinking the model server left in the answer as `<think>` tags is moved to `reasoning_content`, but only when the template always thinks, or it can think (S-6.14) and thinking is not off for this request (the request said on, gave an effort other than `none`, or said nothing and the template thinks by default, S-6.6).
Thinking is only where the reply starts. A `<think>` opens thinking only when nothing but blanks came before it in the answer; the text up to its `</think>` goes to thinking (a `<think>` inside thinking is removed), and an unclosed `<think>` makes the rest thinking. A `</think>` with no opener is dropped, and the text before it stays answer, only while no thinking block has closed and no tag has been kept as answer text. After a thinking block closes, after other answer text, or after a tag was kept, every `<think>` and `</think>` is answer text as written: "Qwen puts its reasoning between <think> and </think> tags" stays whole.
In a plain reply, each choice's `content` keeps the answer and the thinking is added to `reasoning_content`, after any the model server gave. A reply with no tags is untouched. With several answers, each is handled the same way (S-5.27).
**Inputs.** The model server's reply; S-6.13 and S-6.14.
**Outputs.** `content` and `reasoning_content`.
**Errors.** None.
**Related.** C-4.2, S-5.27, S-6.13, S-6.14, S-6.17, S-7.

### S-6.17 Thinking moved out of a streamed reply

**Status:** built, tested with the fake server only
**What it does.** In a streamed chat reply, S-6.16's rule is applied piece by piece, across chunks: thinking goes out as `delta.reasoning_content` (C-4.2), the answer as `delta.content`. A piece ending in what may be the start of a tag (`<`, `</thi`, ...) is held until the next piece; whatever is held when the piece with the `finish_reason` arrives is sent with it. This runs before tool-call repair (section 7), so repair reads only the answer. The Gateway's own comment lines pass unchanged (section 8).
**Inputs.** The model server's stream.
**Outputs.** The stream with thinking and answer apart.
**Errors.** None.
**Related.** C-4.2, S-6.16, S-7, S-8.

### S-6.18 Thinking budget at load

**Status:** built and tested with a real model
**What it does.** A `[[local_model]]` entry may hold `reasoning_budget`, a whole number from -1 to 2147483647; -1, the default, means no limit. Any other value starts the model server with `--reasoning-budget <n>` (llama.cpp's own option, which ends thinking after that many tokens). It takes effect at the model's next load (S-2.26); it is set in the entry only, never by the load request (S-11.1). The same option in `extra_args` comes later on the command line and wins (section 11).
**Inputs.** `reasoning_budget`.
**Outputs.** The model server's command line.
**Errors.** The configuration is invalid (S-2.4): `local_model "<name>": llama-server --reasoning-budget requires an integer value`, `... requires a value of at least -1`, `... requires a value of at most 2147483647`.
**Related.** S-2.4, S-2.26, S-6.19, S-11.

### S-6.19 The message written when the budget runs out

**Status:** built, tested with the fake server only
**What it does.** A `[[local_model]]` entry may hold `reasoning_budget_message`, the text the model server writes when the thinking budget runs out. When it is not empty, the model server is started with `--reasoning-budget-message <text>`. It takes effect at the next load.
**Inputs.** `reasoning_budget_message`.
**Outputs.** The model server's command line.
**Errors.** The configuration is invalid (S-2.4): `local_model "<name>".reasoning_budget_message must be a string`; `llama-server --reasoning-budget-message cannot contain NUL characters.`; `llama-server --reasoning-budget-message exceeds the 8192-byte UTF-8 limit.`
**Related.** S-2.4, S-6.18, S-11.

### S-6.20 Gemma 4's corrected chat template

**Status:** built, tested with the fake server only
**What it does.** For a Gemma 4 model from the GGUF publisher's Hugging Face repositories named in REQUIREMENTS.md, `<publisher>/gemma-4-<anything>-GGUF` (letter case ignored; the repository is the model's `source` without its `:QUANT`, else a `models--<org>--<name>` folder in the model file's path; a repository written without `org/` counts as that publisher's), the model server is started with `--chat-template-file` pointing at a corrected Gemma 4 template, so thinking can be switched on and off and earlier thinking is handled: one template for `gemma-4-E2B-it` and `gemma-4-E4B-it` (and their `-qat` and `-qat-mobile` forms), the other for every other one. Each file is written once to `<home>/.runvil/runtime/chat-templates/` (`gemma-4-e2b-e4b.jinja`, `gemma-4.jinja`). Nothing is done when the model has its own `chat_template` or `chat_template_file` (section 11) or `--chat-template` or `--chat-template-file` in `extra_args`, or for any other repository (Google's own included) or a model that is not GGUF.
The two corrected templates: **Flag: only source is Studio (for the later legal check)**. The makers' own template is the one in Google's Gemma 4 repositories ([Gemma 4 card](https://huggingface.co/google/gemma-4-E4B-it)).
**Inputs.** The model's source or file path; its template settings.
**Outputs.** The model server's command line; the template files.
**Errors.** A template file that cannot be written fails the load with the reason (S-10).
**Related.** S-6.14, S-10, S-11.

### S-6.21 `thinking` in the model list

**Status:** planned, not yet built
**What it does.** Every local model in `GET /v1/models` that carries `context` also carries `thinking` (C-5.1, C-5.2): the `[[local_model]]` key `thinking` (`never`, `always` or `switchable`, the existing format's key, C-12.3) when it is set; otherwise from the chat template the model server reported at load (S-6.14): `switchable` for "on/off and effort", "on/off only" and "effort only", `always` for "always thinks", and `never` for "cannot think" or when no template was reported. Embedding and rerank models report `never`. The Harness client sends `chat_template_kwargs.enable_thinking` only to `switchable` models (C-4.1), and S-6.15 turns it into what the template understands. Online models report their `[[model]] thinking` (section 16). No thinking capability fields (`effort_levels`, `default_effort`, `adaptive_thinking`) are added for local models.
**Inputs.** The model's `thinking` key; its reported template.
**Outputs.** `thinking` on each entry.
**Errors.** A `thinking` key with another value makes the configuration invalid (S-2.4): `local_model "<name>".thinking: one of never, always, switchable`.
**Related.** C-4.1, C-5.1, C-5.2, C-12.3, S-2.4, S-6.14, S-6.15, S-9, S-16.

## 7. Tool calls

This section covers tool calls in replies from local models: repairing a call the model wrote as text that the model server did not turn into a real call (the text formats recognized, near-JSON, typing arguments by the tool's schema, cut-off replies, and when repair must not act), repair in plain and streamed replies on the OpenAI chat, Anthropic Messages and Responses routes, the optional second try (`tool_call_retry`), and the rules for `tool_choice` (forcing one tool, "no tools", empty text beside calls, one call at a time). The text formats are data: beside each one is the model makers' own source, or the data flag. Online models are never changed here (section 16); keep-alives and other stream timing are section 8's.

### S-7.1 When tool-call repair runs

**Status:** built, tested with the fake server only
**What it does.** For a local model, on `POST /v1/chat/completions`, `POST /v1/messages` and `POST /v1/responses`, a reply in which the model wrote a tool call as text (S-7.2) is rewritten so the call appears as a real call in that route's own shape (S-7.10 to S-7.16). Repair runs only when all of these hold; otherwise the reply passes unchanged:
- the request's `tool_call_repair` is not exactly `false` (missing, `null`, `true` or any other value means on); the field is removed before the request goes to the model server, on all three routes;
- the model server answered with status 200; a reply whose `Content-Type` starts with `text/event-stream` is treated as streamed, any other as plain JSON;
- the request offers tools, after these rules:
  - **Chat:** off when `tool_choice` is `"none"`, or when `response_format` is present, not `null` and not exactly `{"type": "text"}` (an extra key counts as set). Offered tools: the items of `tools` whose `type` is `"function"` or missing, named by `function.name`, with the schema `function.parameters`. A `tool_choice` naming one tool, written `{"type": "function", "function": {"name": N}}` or `{"name": N}`, leaves only N (nothing, when N is not offered).
  - **Anthropic Messages:** off when `tool_choice.type` is `"none"`. Offered tools: the items of `tools` that have a `name` and whose `type` is missing or `"custom"`, with the schema `input_schema`. `tool_choice` `{"type": "tool", "name": N}` leaves only N.
  - **Responses:** off when `tool_choice` is `"none"`, or when `text.format` is present, not `null` and not exactly `{"type": "text"}`. Offered tools: the items of `tools` with `type` `"function"` and a `name`, with the schema `parameters`. `tool_choice` `{"type": "function", "name": N}` leaves only N.
  - No offered tools left: off.
- the reply does not already hold a real call (a non-empty chat `tool_calls`, an Anthropic `tool_use` block, a Responses `function_call` item, or, in a chat stream, any non-empty `delta.tool_calls`); such a reply is left as the model server sent it.

Repair never makes a call to a tool the request did not offer (S-7.4), and never refuses a request. In a streamed chat reply, repair reads the answer after thinking has been moved out of it (S-6.17). Several answers (S-5.27) are each repaired as one.
**Inputs.** `tool_call_repair`, `tools`, `tool_choice`, `response_format` (chat), `text.format` (Responses); the model server's reply.
**Outputs.** The reply, repaired or unchanged.
**Errors.** None of its own.
**Related.** S-4.3, S-4.6, S-4.9, S-5.27, S-6.17, S-7.2 to S-7.16, S-16.

### S-7.2 Tool calls written as text: the formats recognized

**Status:** planned, not yet built
**What it does.** The reply's answer text is searched for calls in the order of this table; text already taken by an earlier kind is not read again. A tag without its closing tag runs to the end of the text (except as a kind says otherwise). Calls are returned in the order they appear in the text; the **text left** is the text with every call's span removed, trimmed.

| Kind | Written as | Rules | Source |
|---|---|---|---|
| 1 | `<tool_call>BODY</tool_call>` | Every block is read. BODY starting (after blanks) with `<function=` holds kind 4 calls. Otherwise BODY is one or more JSON values back to back (a list counts as its items, each a call object, S-7.4); when none of them is a call and BODY starts with `{`, BODY is read as one near-JSON object (S-7.6). A block giving no call to an offered tool stays in the text. | Qwen (Hermes-style tool use): [Qwen function calling](https://qwen.readthedocs.io/en/latest/framework/function_call.html), [Qwen3 chat template](https://huggingface.co/Qwen/Qwen3-8B/blob/main/tokenizer_config.json); NousResearch: [Hermes function calling](https://github.com/NousResearch/Hermes-Function-Calling) |
| 2 | `<\|content_invoke_tool_json\|>BODY<\|end_message\|>` | BODY is read as in kind 1. A `<\|message_model\|>` just before it (blanks between allowed) is removed with it. | **Flag: only source is Studio (for the later legal check)** (Inkling's format) |
| 3 | `<\|tool_call>call:NAME{ARGS}<tool_call\|>` | Blanks allowed around `call`, `:` and before `{`. NAME: letters, digits, `_`, `-`, `.`. ARGS: from after the first `{` to the last `}` before the closing tag; without the closing tag, to the `}` that matches the first `{` (skipping `<\|"\|>`-quoted text), and the text after it stays text. No such `}`: no call. ARGS are read as S-7.7 says. | Google: [Gemma 4 prompt formatting](https://ai.google.dev/gemma/docs/core/prompt-formatting-gemma4) (`<\|tool_call>`, `call:`, `<\|"\|>`, `<tool_call\|>`) |
| 4 | `<function=NAME>BODY</function>` | NAME: letters, digits, `_`, `-` (anything else: not a call). Each `<parameter=KEY>VALUE</parameter>` in BODY (KEY: the same characters) is one argument; VALUE is text with spaces and tabs at its start, then one line break at its start and one at its end, removed (indentation inside is kept); a VALUE without its closing tag runs to the next `<parameter=` or the end of BODY. Without parameters, BODY (trimmed) is the arguments when it is a JSON object, `{}` when empty, otherwise no call. Values are typed by the schema (S-7.8): `3` becomes a number only for a parameter declared a number. | Qwen3-Coder: [chat_template.jinja](https://huggingface.co/Qwen/Qwen3-Coder-30B-A3B-Instruct/blob/main/chat_template.jinja) (the parameter form); Meta: [Llama 3.1 prompt format](https://dev.meta.ai/llama/docs/model-cards-and-prompt-formats/llama3_1) (custom tool calls, `<function=NAME>{json}</function>`) |
| 5 | `[TOOL_CALLS]` | Each one in the text; after blanks, either a JSON list of call objects, or one or more `NAME[CALL_ID]ID[ARGS]{...}` (NAME letters, digits, `_`, `-`; `[CALL_ID]ID` optional; `[ARGS]` optional for the first call only; `{...}` JSON, else near-JSON). A following `[/TOOL_CALLS]` (after blanks) is removed too. | Mistral: [mistral-common instruct tokenizer](https://github.com/mistralai/mistral-common/blob/main/src/mistral_common/tokens/tokenizers/instruct.py) (the JSON list form), [mistral-common special tokens](https://github.com/mistralai/mistral-common/blob/main/src/mistral_common/tokens/tokenizers/base.py) (`[TOOL_CALLS]`, `[ARGS]`, `[CALL_ID]`); the closing `[/TOOL_CALLS]`: **Flag: only source is Studio (for the later legal check)** |

Llama 3's `<|python_tag|>` form and a reply that is nothing but JSON calls are not repaired: they stay text (the owner's decision, matching the program this was modeled on, which does not repair them for local models). Repairing either is on the "later" list. Look-alike text (`<tool_cabinet>`, `<b>`) is left alone. JSON cut off part-way is never a call. Calls inside code: S-7.3. Cut-off replies: S-7.9.
**Inputs.** The answer text; the offered tools (S-7.1).
**Outputs.** The calls found and the text left, or "no repair".
**Errors.** None.
**Related.** S-5.26, S-7.1, S-7.3 to S-7.9.

### S-7.3 Calls written inside code stay text

**Status:** built, tested with the fake server only
**What it does.** A call of kinds 1 to 5 (S-7.2) whose start lies inside code is not made, and its text stays as written: inside a fenced block (from ```` ``` ```` to the next ```` ``` ````, or to the end of the text) or an inline code span (from one `` ` `` to the next on the same line). So a model that shows a call as an example ("the agent would send ...") does not have it run.
**Inputs.** The answer text.
**Outputs.** Fewer calls; the code kept as text.
**Errors.** None.
**Related.** S-7.2.

### S-7.4 Call objects and offered tools

**Status:** built, tested with the fake server only
**What it does.** A JSON call object (kinds 1, 2 and 5 of S-7.2) has its name in `name`, else `function.name`, and its arguments in the first present, non-`null` of `arguments`, `parameters`, `args`, `function.arguments` (none: `{}`). A call naming a tool the request did not offer (after S-7.1's narrowing) is not made: its text stays in the reply byte for byte. The key `args`: **Flag: only source is Studio (for the later legal check)**; `name` with `arguments` or `parameters` follows the sources of S-7.2, and `function.name`/`function.arguments` is OpenAI's own call shape.
**Inputs.** The call objects; the offered tools.
**Outputs.** A name and arguments for each call made.
**Errors.** None.
**Related.** S-7.1, S-7.2, S-7.5.

### S-7.5 Reading a call's arguments

**Status:** built, tested with the fake server only
**What it does.** The arguments of each call become a JSON object:
- an object is used as it is;
- a string is read as a JSON object (also when it holds a JSON string that holds the object), else as a near-JSON object (S-7.6); failing both, and only when the tool's schema `required` lists exactly one name whose property `type` is `"string"`, and the string does not start (after blanks) with `{` or `[`, it becomes `{<that name>: <the string>}`; otherwise the call is not made and stays text;
- any other value becomes `{}`.

Every call made is then typed by the tool's schema (S-7.8). Keys keep the order the model wrote them in (S-5.16).
**Inputs.** The arguments found; the tool's schema.
**Outputs.** The arguments object, or "no call".
**Errors.** None.
**Related.** S-5.16, S-7.4, S-7.6, S-7.8.

### S-7.6 Near-JSON

**Status:** built, tested with the fake server only
**What it does.** A relaxed reading of an object, used only after JSON fails and only for text starting with `{`: keys in double quotes, single quotes, or bare (a letter or `_`, then letters, digits, `_`, `-`); strings in either kind of quote, with `\n`, `\r`, `\t`, `\b`, `\f`, `\uXXXX` and any other escaped character as itself, and raw line breaks and tabs kept; a `\uXXXX` from D800 to DBFF followed straight away by a `\uXXXX` from DC00 to DFFF is one character (an emoji, for example), either one alone is U+FFFD; `true`/`True`, `false`/`False`, `null`/`None`; JSON numbers; a comma before `}` or `]`. Refused: an unterminated string, any other bare word (such as `NaN` or `Infinity`), nesting deeper than 64, and, where the whole text must be the object, anything after it.
**Inputs.** Text that is not JSON.
**Outputs.** A JSON object, or "not near-JSON".
**Errors.** None.
**Related.** S-7.2, S-7.5, S-7.8.

### S-7.7 Gemma 4's arguments

**Status:** built, tested with the fake server only
**What it does.** The ARGS of a kind 3 call (S-7.2) are read this way: `<|"|>TEXT<|"|>` becomes the JSON string TEXT; then each `KEY:` after `{` or `,` (KEY: letters, digits, `_`, `-`, `.`) gets quotes; a value not starting with `"`, `{` or `[` runs to the next `}` or to a comma followed by `KEY:` (so `New York, NY` stays whole) and is kept when it is JSON, else becomes a string (trimmed; empty: `""`); a list's elements are treated the same way (objects inside get these rules, a bare element that is not JSON becomes a string). The result must be a JSON object, else no call. Empty ARGS: `{}`. Example: `{location:New York, NY,unit:celsius}` gives `{"location": "New York, NY", "unit": "celsius"}`.
**Inputs.** The ARGS text.
**Outputs.** The arguments object, or "no call".
**Errors.** None.
**Related.** S-7.2, S-7.8.

### S-7.8 Arguments typed by the tool's schema

**Status:** built, tested with the fake server only
**What it does.** Every call made is checked against its tool schema's `properties`, and only text values are changed. A property's type comes from `type` (a string, or a list with at most one type besides `"null"`), else from `anyOf` or `oneOf` (every branch with a string `type`, at most one besides `"null"`); `nullable: true` allows null; no type, or more than one, leaves the value alone. Then:
- `string`: unchanged;
- the text `null` (any letter case, blanks around) where null is allowed: `null`;
- `boolean`: `true`/`yes` become `true`, `false`/`no` become `false` (any letter case);
- `integer` or `number`: a whole number that fits in 64 bits (signed or unsigned) becomes that integer; a decimal or exponent form whose value is whole and at most 2^53 in size (`"3.0"`, `"1e3"`) becomes that integer (for both types); otherwise, for `number`, a finite decimal becomes that number; anything else (digits too long for 64 bits included) stays text;
- `array` or `object`: JSON of that kind, or for `object` also near-JSON (S-7.6); otherwise it stays text;
- anything else stays text.

Objects whose schema has `properties` or an object `additionalProperties`, and lists whose schema has an object `items`, are typed inside too, up to 8 levels deep.
**Inputs.** The arguments object; the tool's schema.
**Outputs.** The typed arguments.
**Errors.** None.
**Related.** S-7.5, S-7.6.

### S-7.9 Cut-off replies

**Status:** built, tested with the fake server only
**What it does.** A plain reply cut off by its length limit (chat `finish_reason` `"length"`, Anthropic `stop_reason` `"max_tokens"`, Responses `status` `"incomplete"`) gets only the calls whose closing tag came (kinds 1 to 4 of S-7.2; for kind 4, every parameter's closing tag too); the rest stays text, and its stop reason is kept. A streamed reply ending that way (chat `finish_reason` `"length"`, Anthropic `message_delta` with `max_tokens`) gets no repair at all: the held text goes on as text.
**Inputs.** The reply's stop reason.
**Outputs.** Fewer calls, or none.
**Errors.** None.
**Related.** S-7.2, S-7.10, S-7.11, S-7.13 to S-7.16.

### S-7.10 Repair of a plain chat reply

**Status:** built, tested with the fake server only
**What it does.** For a plain (not streamed) `POST /v1/chat/completions` reply, the whole reply is read (up to 64 MiB) and `choices[0].message` is looked at. The reply passes unchanged, bytes and headers, when it is not JSON, `message.content` is not a string, `message.tool_calls` is already a non-empty list, or no call was found. Otherwise:
- `message.content` becomes the text left (S-7.2), or `null` when nothing is left;
- `message.tool_calls` becomes `[{"id": "call_repaired_<i>", "type": "function", "function": {"name": ..., "arguments": <the arguments as JSON text>}}, ...]`, with `<i>` 0, 1, 2 ... within the reply;
- `choices[0].finish_reason` becomes `"tool_calls"` when it was `"stop"` or missing; any other value (`"length"`, S-7.9) is kept.

The changed body is sent without the model server's `Content-Length` (the new length applies); other headers are kept as S-4.2 says. Then, in this order, the thinking split (S-6.16), empty text beside calls (S-7.20) and one call at a time (S-7.21) apply to the reply.
**Inputs.** The model server's plain chat reply; S-7.1 to S-7.9.
**Outputs.** The reply with `tool_calls`.
**Errors.** The reply body cannot be read (for example, it was cut off by a time limit, section 8): 502 `upstream_transport`, `reading the reply: <detail>`.
**Related.** C-4.2, S-4.2, S-6.16, S-7.1 to S-7.9, S-7.20, S-7.21.

### S-7.11 Repair of a streamed chat reply

**Status:** planned, not yet built
**What it does.** For a streamed `POST /v1/chat/completions` reply (C-4.2), answer text passes on as it arrives until something that may start a call appears; from there the answer is held and sent at the end, as calls or as the text it was.
- **Where holding starts:** at `<tool_call>`, `<function=`, `[TOOL_CALLS]`, `<|tool_call>` or `<|content_invoke_tool_json|>` (S-7.2), however the marker is split across chunks: a piece ending in what may be the start of a marker (`<`, `<tool`, `[TOOL`, ...) is held until the next piece settles it. A reply that starts with `{` or `[` is not held for that reason (S-7.12).
- **Before that point:** text is sent at once.
- **From that point:** that text and all later answer text are held. Held text over 64 KiB (65,536 bytes) goes on as text, and holding starts again only at a later marker. Other delta fields in those chunks (`reasoning_content`, for example) still pass; a chunk whose delta is empty once held text is taken out is dropped; a `content` with nothing to send is removed from its delta (so a first chunk `{"role": "assistant", "content": ""}` goes out as `{"role": "assistant"}`). Chunks whose delta was already empty and that carry no finish reason pass.
- **Finish reason:** any `finish_reason` from the model server is recorded and taken out of its chunk; the chunk is dropped when its delta is then empty.
- **Passing unchanged:** chunks without `choices` or with an empty `choices` (the usage chunk, for example), which can therefore arrive before the final finish chunk; `data:` events that are not JSON, with their `event:` name; error events (`data: {"error": ...}`, section 8), after which the end sequence below still follows, without `[DONE]`. The Gateway's own comment lines pass at the times section 8 gives; the model server's other comment lines are dropped.
- **A real call in the stream:** when any chunk carries a non-empty `delta.tool_calls`, nothing is repaired in this stream and held text goes on as text.
- **The end sequence**, sent once, at the model server's `data: [DONE]` or at the end of the stream: when the held text holds calls to offered tools (and the stream did not end by its length limit, S-7.9): (1) a chunk with the text left as `delta.content`, when it is not empty; (2) one chunk with `delta.tool_calls` `[{"index": <i>, "id": "call_repaired_<i>", "type": "function", "function": {"name": ..., "arguments": ...}}, ...]`; (3) a chunk with delta `{}` and `finish_reason` `"tool_calls"`. Otherwise: the held text as one `delta.content` chunk, when not empty, then a chunk with delta `{}` and the recorded finish reason (`"stop"` when none came). Then `data: [DONE]` as section 8 says.
- **Chunks the Gateway adds** copy the last chunk from the model server that had `choices` (`id`, `created`, `model`, `object` and the rest), with `usage` removed and `choices` replaced; without such a chunk they are `{"object": "chat.completion.chunk", "choices": [...]}`.
- One call at a time: S-7.21.
**Inputs.** The model server's stream; S-7.1 to S-7.9.
**Outputs.** The stream, with held text sent as calls or as text.
**Errors.** None of its own.
**Related.** C-4.2, C-4.3, S-6.17, S-7.1 to S-7.9, S-7.21, S-8.

### S-7.12 A streamed reply that may be a whole-reply JSON call

**Status:** planned, not yet built
**What it does.** On the "later" list (the owner's decision, S-7.2): holding the start of a streamed reply that begins with `{` or `[` as a possible whole-reply JSON call is not part of the first release, since such replies are not repaired. Until it is built, that text passes on as it arrives, like any answer text before a marker (S-7.11).
**Inputs.** None.
**Outputs.** None.
**Errors.** None.
**Related.** S-7.2, S-7.11.

### S-7.13 Repair of a plain Anthropic Messages reply

**Status:** built, tested with the fake server only
**What it does.** For a plain `POST /v1/messages` reply to a local model, each `text` block holding calls is replaced by itself with the text left (dropped when empty), followed by one block per call: `{"type": "tool_use", "id": "toolu_" + 24 lowercase hex digits, "name": ..., "input": <the arguments object>}`. Other blocks are unchanged. `stop_reason` becomes `"tool_use"` unless it is `"max_tokens"` (S-7.9). One call at a time: S-7.22.
**Inputs.** The model server's Anthropic message; S-7.1 to S-7.9.
**Outputs.** The message with `tool_use` blocks.
**Errors.** None of its own.
**Related.** S-4.6, S-7.1 to S-7.9, S-7.22.

### S-7.14 Repair of a streamed Anthropic Messages reply

**Status:** built, tested with the fake server only
**What it does.** In a streamed `POST /v1/messages` reply, each text block's `text_delta` text goes through the same holding as chat (S-7.11). At the block's `content_block_stop`, when the held text holds a call, that event and every later one are held until `message_delta`. Then the client gets: the text left as a `text_delta`; the block's `content_block_stop`; for each call, `content_block_start` (`index` the next one, `content_block` `{"type": "tool_use", "id", "name", "input": {}}`), one `content_block_delta` (`{"type": "input_json_delta", "partial_json": <the whole arguments>}`) and `content_block_stop`; then the held events, each `index` raised by the number of blocks added; `message_delta`'s `stop_reason` becomes `"tool_use"`. When several text blocks hold calls, every block's calls go out before `message_delta`. When `message_delta` says `max_tokens`, no calls are made and the held text goes on as text. Held text that holds no call goes on at once. A stream that ends without `message_delta` gets its calls at the end.
**Inputs.** The model server's Anthropic event stream; S-7.1 to S-7.9.
**Outputs.** The stream with `tool_use` blocks.
**Errors.** None of its own.
**Related.** S-4.6, S-4.8, S-7.1 to S-7.12, S-7.22, S-8.

### S-7.15 Repair of a plain Responses reply

**Status:** built, tested with the fake server only
**What it does.** For a plain `POST /v1/responses` reply to a local model, in each `message` item each `output_text` part's calls are removed from its `text`; the message item is dropped when none of its parts has text left; after it comes one item per call: `{"type": "function_call", "id": "fc_" + H, "call_id": "call_" + H, "name": ..., "arguments": <JSON text>, "status": "completed"}`, H being 24 lowercase hex digits, the same in both. One call at a time: S-7.22.
**Inputs.** The model server's Responses reply; S-7.1 to S-7.9.
**Outputs.** The reply with `function_call` items.
**Errors.** None of its own.
**Related.** S-4.9, S-7.1 to S-7.9, S-7.22.

### S-7.16 Repair of a streamed Responses reply

**Status:** built, tested with the fake server only
**What it does.** In a streamed `POST /v1/responses` reply, `response.output_text.delta` text goes through the same holding as chat (S-7.11). At `response.output_text.done`, when the held text holds a call, that event and every event up to `response.completed` are held. Then the client gets: the text left as a `response.output_text.delta`; the held events, with the message's final text (all text sent) in `response.output_text.done`'s `text`, `response.content_part.done`'s `part.text` and the message's `response.output_item.done` (its `output_text` parts); right after the message's `response.output_item.done`, for each call (its `output_index` counting on from the highest seen): `response.output_item.added` (the item as in S-7.15 with `status` `"in_progress"` and `arguments` `""`), `response.function_call_arguments.delta` (`item_id`, `output_index`, `delta`: the whole arguments), `response.function_call_arguments.done` (`arguments`) and `response.output_item.done` (the item, `"completed"`); and in `response.completed`, the message's text set and the call items placed after the message. The message item stays, with empty text if none is left (it was already announced).
**Inputs.** The model server's Responses event stream; S-7.1 to S-7.9.
**Outputs.** The stream with `function_call` items.
**Errors.** None of its own.
**Related.** S-4.9, S-7.1 to S-7.12, S-7.15, S-8.

### S-7.17 `tool_choice` on a chat: "auto", "none" and other values

**Status:** built, tested with the fake server only
**What it does.** For a chat to a local model, after tools carrying control words are dropped (S-5.25) and before the schema rules (S-5.17, S-5.18):
1. `tool_choice` missing or `null` means `"auto"`.
2. `"none"`, when the messages hold no tool history (no `tool` message and no `assistant` message with a non-empty `tool_calls`): the tools are withdrawn, and neither `tools` nor `tool_choice` is sent. With tool history, the tools and `"none"` are sent.
3. A `tool_choice` naming one tool: S-7.18.
4. Other values (`"auto"`, `"required"`, unknown strings) are sent as they came.
5. No tools left (an empty or missing list): neither `tools` nor `tool_choice` is sent.

Whether a `response_format` is still sent depends on the result (S-5.19).
**Inputs.** `tools`, `tool_choice`, `messages`.
**Outputs.** `tools` and `tool_choice` in the body sent (S-5.13).
**Errors.** None (a named tool without a name is refused earlier, S-5.3).
**Related.** S-5.3, S-5.13, S-5.17 to S-5.19, S-5.25, S-7.1, S-7.18.

### S-7.18 Forcing one tool on a chat

**Status:** built and tested with a real model
**What it does.** For a chat to a local model, a `tool_choice` object naming one tool, `{"type": "function", "function": {"name": N}}` or `{"name": N}`, is turned into what the model server can follow (it cannot read the object form): when a tool named N is offered, only that tool is sent and `tool_choice` becomes `"required"`. When no offered tool has that name, the request goes on unchanged, and the model server then lets the model choose as with `"auto"`. Repair is narrowed to the named tool either way (S-7.1). The model server's `"required"` forces a call before the reply ends, but lets the model write text before the call (KNOWN-ISSUES.md).
**Inputs.** `tools`, `tool_choice`.
**Outputs.** `tools` (only N) and `tool_choice: "required"` in the body sent.
**Errors.** None.
**Related.** S-5.3, S-5.13, S-5.25, S-7.1, S-7.17.

### S-7.19 `tool_choice` on Anthropic Messages and Responses

**Status:** built, tested with the fake server only
**What it does.** For a local model:
- **`POST /v1/messages`:** `tool_choice` `{"type": "tool", "name": N}` with a tool named N offered sends only that tool (the model server then makes a call required); `{"type": "none"}` with no tool history (no `tool_use` or `tool_result` block in any message) removes `tools` and `tool_choice`.
- **`POST /v1/responses`:** `tool_choice` `{"type": "function", "name": N}` with N offered sends only that tool, with `tool_choice` `"required"`; `"none"` with no tool history (no `function_call` or `function_call_output` input item) removes both.
- Otherwise the request's tools and `tool_choice` are sent unchanged.
**Inputs.** `tools`, `tool_choice`, the conversation.
**Outputs.** The tools and `tool_choice` the model server gets.
**Errors.** None.
**Related.** S-4.6, S-4.9, S-5.31, S-7.1, S-7.17, S-7.18.

### S-7.20 Empty text beside tool calls

**Status:** built and tested with a real model
**What it does.** In a plain chat reply from a local model (status 200), for each choice whose message has a non-empty `tool_calls`, a `content` of exactly `""` becomes `null` (blanks are kept), whether the model server made the calls or repair did (S-7.10). Strict apps then accept the reply. The reply is rewritten only when something changed. Streamed replies are not changed by this rule.
**Inputs.** The plain chat reply.
**Outputs.** `content: null` beside calls.
**Errors.** None.
**Related.** S-7.10.

### S-7.21 One call at a time on a chat

**Status:** built, tested with the fake server only
**What it does.** For a chat to a local model with `parallel_tool_calls: false` (status 200 replies only):
- **Plain:** only the first tool call of each choice is kept, whether the model server or repair made it.
- **Streamed:** in each event, `delta.tool_calls` pieces whose `index` is not 0 (a missing `index` counts as 0) are removed; a piece list left empty is removed from the delta, and the event is still sent. Events with nothing removed, comment lines and `[DONE]` pass unchanged.

Without `parallel_tool_calls: false`, nothing is limited. `parallel_tool_calls` itself is not sent to the model server (S-5.13).
**Inputs.** `parallel_tool_calls`; the reply.
**Outputs.** At most one call.
**Errors.** None.
**Related.** S-5.13, S-7.10, S-7.11.

### S-7.22 One call at a time on Anthropic Messages and Responses

**Status:** built, tested with the fake server only
**What it does.** For a local model:
- **`POST /v1/messages`** with `tool_choice.disable_parallel_tool_use: true`: in a plain reply only the first call is kept, whether it is a `tool_use` block the model server made or one repair made (S-7.13). In a streamed reply, the model server's own `tool_use` blocks pass as sent.
- **`POST /v1/responses`** with `parallel_tool_calls: false`: in a plain reply only the first repaired call is kept (S-7.15).
**Inputs.** `tool_choice.disable_parallel_tool_use`, `parallel_tool_calls`; the reply.
**Outputs.** At most one call where stated.
**Errors.** None.
**Related.** S-7.13 to S-7.16.

### S-7.23 The second try: `tool_call_retry`

**Status:** built, tested with the fake server only
**What it does.** An opt-in extension (C-16.1) for local models on plain (not streamed) `POST /v1/chat/completions` and `POST /v1/messages`: when the model tried to call a tool and the call could not be made, the Gateway asks once more. The request field `tool_call_retry`: missing or `null` means off, `true` on, `false` off; it is checked before the model is loaded and is removed before the request goes to the model server. On other routes it is not read. The second try (S-7.24) is sent only when all of these hold:
- `tool_call_retry` is `true` and `stream` is not `true`;
- `response_format` is missing, `null` or exactly `{"type": "text"}`;
- repair has offered tools for this request (S-7.1: so not with `tool_call_repair: false`, `tool_choice` `"none"`, and so on);
- the model server answered 200 with JSON, and: **chat:** `choices[0].message` has no `tool_calls` (or an empty list), and its `content` is text containing one of `<tool_call>`, `<|tool_call>`, `<function=`, `[TOOL_CALLS]`, `<|content_invoke_tool_json|>` that repair cannot turn into a call to an offered tool; **Messages:** no `tool_use` block, and the text blocks' text, joined, is like that.

The answer is read without its `<think>...</think>` thinking (S-6.16). Plain prose never triggers a second try; the finish reason is not looked at. A conversation shortened by section 8's `trim_context` is retried as shortened.
**Inputs.** `tool_call_retry`, `stream`, `response_format`; the first reply.
**Outputs.** A second try, or none.
**Errors.** `tool_call_retry` any other value: 400 `malformed_request`, `param` `tool_call_retry`, `'tool_call_retry' must be true or false.`, before any load (on `/v1/messages` in Anthropic's shape, S-4.8).
**Related.** C-16.1, S-4.3, S-4.8, S-5.1, S-6.16, S-7.1, S-7.24, S-7.25, S-8.

### S-7.24 The second request

**Status:** built, tested with the fake server only
**What it does.** The second try is the same request with two messages added at the end: `{"role": "assistant", "content": <the first reply's answer without thinking (chat: content; Messages: the text blocks joined)>}` and `{"role": "user", "content": "Your last reply tried to use a tool but the call could not be read. If a tool is still needed, make the call to {hint} again as a proper tool call, with its arguments written as valid JSON, rather than describing it in text. If no tool is needed, just give your final answer."}`, where `{hint}` is the offered tools' names (after S-7.1's narrowing), sorted, each in backticks, joined with `" or "`, or `one of the offered tools` when there are none. The wording is the Gateway's own; the idea of sending such a reminder: **Flag: only source is Studio (for the later legal check)**. It keeps the same tools and `tool_choice`, goes through the same steps as any request (section 5 for chat; section 6 for both), waits in the model's line like any other request (section 8), can be cancelled by the app's `cancel_token` like the first, and is sent only once.
**Inputs.** The first request and reply.
**Outputs.** The second request to the model server.
**Errors.** As for any request; failures are handled as S-7.25 says.
**Related.** S-5, S-6, S-7.23, S-7.25, S-8.

### S-7.25 Which reply the app gets, and counting both tries

**Status:** built, tested with the fake server only
**What it does.**
- **The second reply is used** when the model server answered it 200 with JSON and it is usable: chat: it has `tool_calls` and every one names an offered tool, or it has none and its `content` repairs into a call to an offered tool; Messages: the same with `tool_use` blocks and the text blocks. Otherwise the first reply is used.
- **Counting both tries**, when both replies have a `usage` object (otherwise the chosen reply's own numbers stay). Chat: `usage` is the second reply's, with `completion_tokens` the two added, `completion_tokens_details` entries added, `prompt_tokens` the second's (when 0 or missing: the first's, with the first's `prompt_tokens_details`), `total_tokens` prompt plus completion, and `context_tokens` removed; when either reply has `timings`: the second's, with `predicted_ms` and `predicted_n` added up, `predicted_per_token_ms` = ms / n (0 when n is 0) and `predicted_per_second` = n / (ms / 1000) (0 when ms is 0). Messages: `usage` is the second reply's, with `output_tokens` added up and `input_tokens` the second's (the first's when 0 or missing).
- **When the second try fails:** answered with another status: the first reply, with its own numbers only. Not sent, or its reply not JSON: the first reply unchanged, and the Gateway's log says `tool-call retry failed; keeping original: <reason>`.
- Then the usual steps run on the chosen reply: repair (S-7.10, S-7.13), and for chat the thinking split, empty text beside calls and one call at a time (S-6.16, S-7.20, S-7.21).
**Inputs.** Both replies.
**Outputs.** One reply.
**Errors.** None of its own.
**Related.** S-6.16, S-7.10, S-7.13, S-7.20, S-7.21, S-7.23, S-7.24.

## 8. Streaming, waiting and cancelling

This section covers what happens while a reply is on its way: keep-alive comments while a prompt is read and while a request waits, the first-word and stall time limits, the error events sent in a stream, a caller that goes away, characters split across chunks, the waiting line each local model keeps (its slots, its limit, its time limit and admission by memory), request ids, stopping replies and the list of replies in progress, and what happens when a conversation is too long for the model's context. The streamed reply format, its error events and the status table are the contract's (C-4.2, C-4.3, C-11); the behaviors below name those items and describe what goes beyond them. Tool-call repair inside streams is section 7's; the request monitor is section 21's.

### S-8.1 Keep-alive comments in a stream

**Status:** built and tested with a real model
**What it does.** For a streamed reply (one whose `Content-Type` starts with `text/event-stream`), from a local model or an online one, whenever nothing has come from the model server or provider for `[timeouts] keepalive_seconds`, the Gateway sends the comment `: keep-alive` followed by a blank line (exactly `: keep-alive\n\n`), and again after each further `keepalive_seconds` of silence, before and after the first word. A comment is sent only between events: before anything has been relayed, or when the last relayed bytes ended with `\n\n` or `\r\n\r\n`; in the middle of an event nothing is added. Keep-alives do not count as the model server answering, so they do not reset the stall limit (S-8.6). Callers ignore comment lines (C-4.2), and the comments keep a client's own time limit between chunks from running out (C-4.5). Before the model server has sent its reply's headers, S-8.2 applies.
**Inputs.** `[timeouts] keepalive_seconds` (whole seconds, default 5, at least 1; S-2.22).
**Outputs.** Comment lines between the events of the stream; the events themselves are untouched.
**Errors.** None.
**Related.** C-4.2, C-4.5, S-2.22, S-8.2, S-8.4, S-8.6.

### S-8.2 A streamed request that has to wait gets its stream at once

**Status:** built, tested with the fake server only
**What it does.** Applies to `POST /v1/chat/completions`, `/v1/completions`, `/v1/messages` and `/v1/responses` requests whose body has `"stream": true`, for local and online models. If the request has its reply (or its error) within `keepalive_seconds`, that is sent as usual, with its own status and headers. Otherwise the Gateway answers at once with status 200, `Content-Type: text/event-stream`, `Cache-Control: no-cache`, `X-Accel-Buffering: no`, the request's `X-Runvil-Request-Id` (S-8.17) when it has one, and the headers of S-3.20, and then, until the request is done:
- `: queued` and a blank line as soon as the request has to wait in its model's line (S-8.12; this starts the stream at once, without waiting `keepalive_seconds`), and again every `keepalive_seconds` while it still waits;
- `: admitted` and a blank line when it is let in;
- `: keep-alive` and a blank line every `keepalive_seconds` while it waits for anything else (the model loading, the model server answering).

Then, when the reply is a stream (200, `text/event-stream`), that stream follows unchanged. When it is an error, the error goes out as one event and the stream ends:
- `/v1/chat/completions` and `/v1/completions`: `data: {"error": <the error object of the envelope the Gateway would have sent, C-11.1>}`, then `data: [DONE]`, each followed by a blank line;
- `/v1/messages`: `event: error` with Anthropic's error body (S-4.8);
- `/v1/responses`: `event: response.failed` with `data: {"type": "response.failed", "response": {"status": "failed", "error": {"code": <the error's code, else its type>, "message": <its message>}}}`.

An error body that is not the usual JSON gives its text as the message, with type `server_error` for a 5xx status and `invalid_request_error` otherwise. A successful reply that is not a stream is passed on as its bytes. Headers the finished reply would have had (other than the request id, for example `Retry-After`) cannot be added once the stream has started. The stream has started when its headers are sent, so a failure after that is an event, as C-4.3 asks.
One exception: a request that reaches the checks for downloading a model a request names (S-18) is never turned into a stream; it waits for those checks and gets their answer with its own status, body and `Retry-After`, exactly as a request without `stream`, and no comments are sent meanwhile.
**Inputs.** `stream`; `[timeouts] keepalive_seconds`; whether and why the request waits.
**Outputs.** An early event stream with comment lines, then the reply's stream or one error event.
**Errors.** As the request's own; the app going away drops the request (S-8.10).
**Related.** C-4.2, C-4.3, C-11.1, S-3.20, S-4.8, S-8.1, S-8.12, S-8.14, S-8.17, S-10, S-18.

### S-8.3 Progress while a long prompt is read

**Status:** built and tested with a real model
**What it does.** A streamed `POST /v1/chat/completions` or `/v1/completions` request to a local model is sent to the model server with `"return_progress": true` (added to the body S-5.13 builds), so the model server sends progress events while it reads the prompt. An event counts as progress only when it has a `prompt_progress` object, no `usage` (or `null`), and no choice with a non-null `finish_reason`, a non-empty `content`, `reasoning_content` or `text`, or a non-empty `tool_calls` list.
- An app that sent `"return_progress": true` itself gets the progress events as they came.
- Any other app does not: they are dropped, leaving nothing behind (no blank line), and in their place `: prompt-progress` and a blank line is sent at most once per `keepalive_seconds`, the first no sooner than `keepalive_seconds` after the reply started.
- Before the first word, each progress event whose `processed` is larger than any before starts the first-word limit (S-8.5) again. Progress events are not the first word: a reply whose progress stops and whose first word does not follow within the limit still ends as S-8.5 says.

Requests that are not streamed are not asked for progress.
**Inputs.** `stream`, the app's `return_progress`; the model server's progress events.
**Outputs.** Progress events or `: prompt-progress` comments; keep-alives go on as S-8.1 says.
**Errors.** None of its own.
**Related.** C-4.2, S-5.13, S-8.1, S-8.5.

### S-8.4 The Gateway's comment lines and the reply fixes

**Status:** built, tested with the fake server only
**What it does.** The Gateway's own comment lines (`: keep-alive`, `: prompt-progress`, `: queued`, `: admitted`) pass unchanged through every later stage that reads a stream, at the same times as when no stage runs: the thinking split (S-6.17), tool-call repair on every route (S-7.11, S-7.14, S-7.16) and one call at a time (S-7.21, S-7.22), including while repair is holding text. Other comment lines from the model server are dropped where section 7 says.
**Inputs.** The stream.
**Outputs.** The same comment lines, in place.
**Errors.** None.
**Related.** S-6.17, S-7.11, S-7.14, S-7.16, S-7.21, S-7.22, S-8.1 to S-8.3.

### S-8.5 The first-word time limit

**Status:** built, tested with the fake server only
**What it does.** Applies to every reply the Gateway relays from a model server or an online provider, on every relayed route. The clock starts when the Gateway begins handling the request for its model, so time spent loading or restarting the model (S-1.17, S-10) counts; time spent waiting in the model's line (S-8.12) is added back and does not count.
1. The model server's (or provider's) reply headers must arrive within the time left. If not, the answer is 504, for streamed and plain requests alike, since nothing has been sent yet (unless S-8.2 has already opened the stream: then it is S-8.2's error event).
2. Once the headers have arrived, the first body bytes other than progress events (S-8.3) must still arrive before the same deadline. If not: a streamed reply gets the error event of S-8.7 and ends; a plain reply's body is cut off (the connection is closed mid-body) with nothing added.

"Streamed" means the reply's `Content-Type` starts with `text/event-stream`, whatever the request's `stream` said. Reading progress restarts the clock (S-8.3).
**Inputs.** `[timeouts] first_token_seconds` (whole seconds, default 1200; 0 = no limit; S-2.22).
**Outputs.** The reply, or the time-out.
**Errors.** Headers too late: 504, type `server_error`, code `first_token_timeout`, `no reply within <N> s`. In a stream: S-8.7's event with the same message and code.
**Related.** C-4.5, S-1.17, S-2.22, S-8.2, S-8.3, S-8.7, S-8.12, S-10.

### S-8.6 The stall time limit

**Status:** built, tested with the fake server only
**What it does.** Once any body bytes of a relayed reply have arrived, a gap longer than `[timeouts] stream_stall_seconds` between chunks from the model server or provider ends the reply. The Gateway's keep-alive comments do not reset this clock. A streamed reply gets the error event of S-8.7 and ends; a plain reply's body is cut off with nothing added. The model server's request is dropped, so it stops working on it.
**Inputs.** `[timeouts] stream_stall_seconds` (whole seconds, default 120, at least 1; S-2.22).
**Outputs.** The reply, or its end.
**Errors.** In a stream: S-8.7's event, `the reply stalled for <N> s`, code `stream_stall_timeout`.
**Related.** C-4.5, S-2.22, S-8.1, S-8.7.

### S-8.7 Error events the Gateway sends in a stream

**Status:** planned, not yet built
**What it does.** Whenever the Gateway itself ends a stream that has already started, it first sends one error event, then ends the stream. The event is `data: {"error": {"message": "<one line>", "type": "<type>", "code": "<code>"}}` followed by a blank line, always with all three fields and a type from the contract's four (C-4.3, C-11.1); the message names no product. If the last bytes relayed did not end an event (`\n\n` or `\r\n\r\n`), a blank line goes first, so the event stands on its own. No `data: [DONE]` follows (an early stream's error, S-8.2, is the one case followed by `[DONE]`); a caller treats the event as the end of the round (C-4.3).

| When | `message` | `type` | `code` |
|---|---|---|---|
| The first word is late (S-8.5) | `no reply within <N> s` | `server_error` | `first_token_timeout` |
| The reply stalls (S-8.6) | `the reply stalled for <N> s` | `server_error` | `stream_stall_timeout` |
| The request is cancelled (S-8.21) | `the request was cancelled` | `server_error` | `request_cancelled` |
| The model is unloaded with `force` while it answers (S-10) | ``the model `<name>` was unloaded while it was answering`` | `server_error` | `model_unloaded` |
| The connection to the model server or provider breaks, or its stream ends without `data: [DONE]` and without an error event of its own | `could not reach llama-server for model <name>: <detail>` (an online model: `could not reach the provider for model <name>: <detail>`) | `server_error` | `upstream_transport` |
| The Gateway stops and the stream is still open when the stop sequence's 10 seconds run out (S-1.24) | `the Gateway is shutting down` | `server_error` | `gateway_stopping` |

In each case the request to the model server or provider is dropped, so it stops working on it. On the Anthropic routes the event becomes Anthropic's `event: error` (S-4.8). A plain reply cut off for the same reasons cannot carry an error (its status was already sent): its body ends early. The Harness client reads these messages as a transport failure (C-4.3).
**Inputs.** The conditions above.
**Outputs.** One error event, then the end of the stream.
**Errors.** None of its own.
**Related.** C-4.2, C-4.3, C-11.1, S-1.13, S-1.24, S-4.8, S-8.2, S-8.5, S-8.6, S-8.21, S-10.

### S-8.8 The model server's own error events in a stream

**Status:** planned, not yet built
**What it does.** An event in which the model server reports an error after its stream has started (`data: {"error": {...}}`) reaches the caller as one event in the contract's shape (C-4.3): `message` is the model server's own message (except the out-of-room explanation of S-8.25), so the words a caller looks for ("context size", "overloaded") survive; `type` and `code` follow S-4.18's rule, read from the error's numeric `code` (or, when it has none, its `type`): 429 gives `rate_limit_error` and `upstream_rate_limited`; another 4xx, or a type `invalid_request_error` or `exceed_context_size_error`, gives `invalid_request_error` and `upstream_client_error`; anything else gives `server_error` and `upstream_error`. The model server's other fields in the error object (such as `n_prompt_tokens` and `n_ctx`) are kept beside them. No `data: [DONE]` is added after it. An event whose data is not JSON passes unchanged. On the Anthropic routes it becomes Anthropic's `event: error` (S-4.8).
**Inputs.** The model server's error event.
**Outputs.** The event in the contract's shape.
**Errors.** None of its own.
**Related.** C-4.3, C-11.1, S-4.8, S-4.18, S-8.25.

### S-8.9 Characters split across chunks

**Status:** built, tested with the fake server only
**What it does.** Wherever the Gateway reads the text of a stream to change it (the thinking split, S-6.17; tool-call repair, S-7.11 to S-7.16; online providers' streams translated into another format, section 16), the bytes are read as UTF-8 across chunk boundaries. When a chunk ends in the middle of a character (its last bytes start a character that needs more bytes than came, judged from those last bytes alone, so an invalid byte earlier in the chunk does not matter), those bytes wait for the next chunk; at the end of the stream any left over become U+FFFD. Bytes that are invalid in themselves become U+FFFD. So an emoji or an accented letter split by the network arrives whole. A stream passed on unchanged is passed byte for byte (S-4.2).
**Inputs.** The stream's bytes.
**Outputs.** The same text, whole.
**Errors.** None.
**Related.** S-4.2, S-6.17, S-7.11 to S-7.16, S-16.

### S-8.10 A caller that goes away

**Status:** built and tested with a real model
**What it does.** When the caller closes its connection while a reply is being relayed, the reply is dropped, which closes the request to the model server, so the model server stops generating. The request's place as a request in progress (S-10), its slot, its place in line and its cancel ids (S-8.18) are released. A caller that leaves before its reply starts (while the model loads, while it waits in line, or before the model server's headers) has its request abandoned at that point, and its place in line is freed. When the leaving request was the one driving a model's load, S-1.19 applies. Several answers: S-5.30. The request monitor marks the request cancelled (S-21).
**Inputs.** The caller closing the connection.
**Outputs.** Nothing to the caller that left; the model server stops.
**Errors.** None.
**Related.** S-1.19, S-5.30, S-8.18, S-10, S-21.

### S-8.11 Request slots per model

**Status:** built and tested with a real model
**What it does.** Each loaded local model runs at most as many generation requests at once as it has request slots: its `parallel` setting (S-11) when set, otherwise the `total_slots` its model server reports at `GET /props` (at least 1), or 1 when that cannot be read. The count is set at every load, a restart included (S-1.17), and each load starts a fresh line. The routes that take a slot, for a local model: `POST /v1/chat/completions`, `/v1/completions`, `/v1/embeddings` (S-15), `/v1/messages` and `/v1/responses`. The routes that never wait for one (S-4.2's table: token counting, `/tokenize`, `/detokenize`, `/props`) still count as a request in progress and still load the model if needed. Online models have no line. A slot is held until the reply's body has been sent or dropped. A request waiting in line counts as a request in progress, so the model is not unloaded for idleness, to make room, or by an unload without `force` while anything waits for it (S-10).
**Inputs.** `parallel`; the model server's `total_slots`.
**Outputs.** The model's slot count.
**Errors.** None of its own.
**Related.** S-1.17, S-4.2, S-8.12, S-10, S-11, S-15.

### S-8.12 Waiting for a slot

**Status:** built and tested with a real model
**What it does.** After the model is loaded and before the request is sent to its model server, a generation request takes a free slot at once if one is free; otherwise it waits in the model's line, first come, first served (strictly, also when memory decides, S-8.15). Time spent in line does not count against the first-word limit (S-8.5). A streamed request that has to wait says so at once (S-8.2).
**Inputs.** The model's free slots and line.
**Outputs.** The request goes on when let in.
**Errors.** A full line: S-8.13. Too long in line: S-8.14. A cancel: S-8.21. The caller going away: S-8.10.
**Related.** S-8.2, S-8.5, S-8.11, S-8.13 to S-8.15, S-8.21.

### S-8.13 A full line

**Status:** planned, not yet built
**What it does.** When a request arrives and the number already waiting in its model's line is at or above the limit, the request is refused at once, so at most the limit can wait. The limit is `[local] max_queue`; left out, it is 16 per slot and at least 64 (64 for 1 to 4 slots, 128 for 8). The refusal is an ordinary error answer (it comes before any stream starts). Its status is the contract's 503 (C-11.2), which the Harness client reads as "overloaded" and may try again later (C-4.4).
**Inputs.** `[local] max_queue` (S-2.23; takes effect at the next load); the number waiting.
**Outputs.** The refusal.
**Errors.** 503, type `server_error`, code `queue_full`, ``<n> request(s) are already waiting for `<name>` (limit <max>); try again shortly``.
**Related.** C-4.4, C-11.2, S-2.23, S-8.11, S-8.12.

### S-8.14 A time limit in the line

**Status:** built, tested with the fake server only
**What it does.** A request that has waited `[timeouts] queue_wait_seconds` in its model's line without being let in is refused. With 0 (the default) there is no limit. A streamed request whose stream has already opened (S-8.2) gets the refusal as S-8.2's error event.
**Inputs.** `[timeouts] queue_wait_seconds` (whole seconds, default 0; S-2.22; takes effect at the next request).
**Outputs.** The refusal.
**Errors.** 503, type `server_error`, code `queue_timeout`, `Timed out waiting for an available local llama-server generation slot (active=<A>, queued=<Q>, capacity=<C>)`, where A is how many requests are running, Q how many others are waiting, and C the model's slots.
**Related.** C-11.2, S-2.22, S-8.2, S-8.12.

### S-8.15 Letting requests in by memory

**Status:** built, tested with the fake server only
**What it does.** When a model's slots share one pool of conversation memory, requests are let in by free slots and by memory, so several long conversations at once take turns instead of failing partway.
- **Whether the slots share:** read from the options the model server was started with (the Gateway's own and the model's `extra_args`, S-11). When the number of slots is left to the model server (no `-np`, `--parallel` or `--n-parallel`, or a negative one), they share; otherwise they share only when `-kvu` or `--kv-unified` is given, the last of it and `-no-kvu` or `--no-kv-unified` counting. `--option=value` forms count too. When they do not share, only free slots decide (S-8.12).
- **The pool:** the context the model server reports at load (`default_generation_settings.n_ctx` in `/props`).
- **A request's cost:** its prompt plus a reply allowance, at least 1 and at most the whole pool. The prompt is counted as S-4.5 counts a chat (`/apply-template`, then `/tokenize`), plus 4,224 tokens for each picture, sound or video part; a request with `messages` that cannot be counted costs the whole pool. The reply allowance is `max_completion_tokens`, else `max_tokens`, when below the pool size; otherwise the smallest of 1,024, the pool minus the prompt, and one slot's share (pool ÷ slots) minus the prompt, never below 0. A request with no conversation to count costs one slot's share.
- **Letting in:** a request goes in when a slot is free and its cost fits in what is left of the pool, and gives its cost back when its reply ends. A request bigger than the pool waits until nothing else holds memory, then runs alone (the model server then refuses it clearly if it is too long, S-8.24). Waiting stays strictly first come, first served: a large request waiting for memory is not overtaken.
**Inputs.** The model server's start options; its `/props`; each request's messages, parts and reply length.
**Outputs.** Requests let in by slot and memory.
**Errors.** None of its own; a count that fails costs the whole pool.
**Related.** S-4.5, S-8.11, S-8.12, S-8.24, S-11, S-14.

### S-8.16 The waiting line in `/admin/status`

**Status:** built, tested with the fake server only
**What it does.** Each local model's entry in `GET /admin/status` (C-7.2 allows extra fields) has `slots` (its slot count), `running` (slots in use) and `waiting` (requests in line). All three are `null` until the model's first load; after an unload they keep the last line's values.
**Inputs.** None.
**Outputs.** The three fields.
**Errors.** None.
**Related.** C-7.2, S-8.11 to S-8.13.

### S-8.17 Request ids

**Status:** built and tested with a real model
**What it does.** Every generation request (chat, old-style completions, Anthropic messages, Responses and embeddings, local or online) gets an id `req-<n>`, where `<n>` counts up from 1 in each run of the Gateway. It is sent in the header `X-Runvil-Request-Id: req-<n>` on every relayed generation reply, the model server's own error answers included, and on an early stream (S-8.2); not on errors the Gateway makes itself before relaying, and not on other routes. The id can stop the request (S-8.19) and names it in the list of replies in progress (S-8.22).
The extension fields the Gateway reads for this section (opt-in, C-16.1) are removed from the body before it goes to the model server or provider, on every relayed `POST` route (also the token counts, `/tokenize` and `/detokenize`): `cancel_token` and `conversation_id` (ids the request can be stopped by, S-8.18), and `client_thread_id` and `client_run_id` (shown in the list, S-8.22). Each must be a string or `null`; an empty string counts as not given. Several requests may share a value.
**Inputs.** The generation request; the four fields.
**Outputs.** The id and its header.
**Errors.** One of the four fields of another kind: 400 `malformed_request`, ``<field>` must be a string`, before anything is loaded.
**Related.** C-16.1, S-4.2, S-4.3, S-8.2, S-8.18, S-8.19, S-8.22.

### S-8.18 The ids a reply can be stopped by

**Status:** built and tested with a real model
**What it does.** While a generation request runs (from the moment it is registered, before it loads or waits, until its reply ends or fails), it can be found by each of these ids:
- its own `req-<n>` (S-8.17);
- its `cancel_token` and its `conversation_id`, when given (a conversation's several replies share one);
- for a streamed reply, the reply's own id, once seen: the first id found in its first 32 events, an OpenAI chunk's `id` (`chatcmpl-...`), an Anthropic `message_start`'s `message.id` (`msg_...`) or a Responses event's `response.id` (`resp_...`). A plain reply has no such id (it is finished before an app could know it).

A request sent again by the Gateway for the same app (the second try of S-7.24, a resend after shortening, S-8.26, and each of several answers, S-5.27) is registered again with the same ids. Each id is forgotten when its reply ends.
**Inputs.** The request's fields; the reply's first events.
**Outputs.** The ids, used by S-8.19 and S-8.20.
**Errors.** None of its own.
**Related.** S-5.27, S-7.24, S-8.17, S-8.19, S-8.20, S-8.26.

### S-8.19 Stopping replies: `POST /admin/replies/cancel`

**Status:** built and tested with a real model
**What it does.** Stops replies in progress. The body is a JSON object; a body that is not one (not JSON, or not an object) counts as `{}`. Each field is used only when it is a non-empty string, and every value given is matched against every id of every running request (S-8.18), whichever field it came in:
- `cancel_token`: when given, it alone is used and the other fields are ignored; when no running request has it, it is kept for later (S-8.20);
- otherwise `reply_id` (the reply's own id), `conversation_id`, `client_message_id` (also looked up among the replies' own ids, for apps that use Anthropic's word) and `request_id` (`req-<n>`) are all used, and every request matching any of them is stopped; these are never kept for later.

What a stopped request sees: S-8.21. Only key and sign-in cookie holders may call this route (S-3.6). The contract's `POST /admin/queue/cancel` and `POST /admin/queue/cancel-pending` (C-8.5) act on the queue of commands (downloads and the like, S-18) and never stop a reply.
**Inputs.** `cancel_token`, `reply_id`, `conversation_id`, `client_message_id`, `request_id`.
**Outputs.** Always 200 `{"cancelled": <n>}`, where n is how many different requests were stopped (one matched by several ids counts once); 0 when nothing matched or nothing was given.
**Errors.** None of its own. A keyless request: 401 (S-3.2).
**Related.** C-8.5, S-3.2, S-3.4, S-3.6, S-8.18, S-8.20 to S-8.22, S-18.

### S-8.20 A cancel that arrives before its request

**Status:** built, tested with the fake server only
**What it does.** A `cancel_token` sent to S-8.19 that matches no running request is kept for 30 seconds. A request that registers within that time with that value as its `cancel_token` or its `conversation_id` is stopped the moment it registers, before it loads, waits or reaches a model server (it gets S-8.21's 499), and the kept value is then used up. Kept values older than 30 seconds are dropped. So an app may send its cancel before its request has reached the Gateway.
**Inputs.** `cancel_token`.
**Outputs.** The kept value; the later request stopped.
**Errors.** None.
**Related.** S-8.18, S-8.19, S-8.21.

### S-8.21 What a stopped request sees

**Status:** built and tested with a real model
**What it does.** What a request stopped by S-8.19 or S-8.20 sees depends on where it is:

| Where the request is | What happens |
|---|---|
| Waiting for its model to load | The 499 answer below; a load it was driving is abandoned (S-1.19) |
| Waiting in its model's line | The 499 answer; its place is freed and it never reaches the model server |
| Waiting for the model server's reply headers | The 499 answer |
| An early stream (S-8.2) still waiting | The 499 answer's error as S-8.2's event |
| A streamed reply in progress | S-8.7's `request_cancelled` event, then the stream ends; the request to the model server is dropped, so it stops generating |
| A plain reply's body in progress | The body is cut off |

The 499 status reads as "rejected" for the Harness client (C-4.4), so a stopped round is not retried. Several answers: S-5.30.
**Inputs.** A cancel.
**Outputs.** As the table says.
**Errors.** 499, type `server_error`, code `request_cancelled`, `the request was cancelled`.
**Related.** C-4.4, S-1.19, S-5.30, S-8.2, S-8.7, S-8.19, S-8.20.

### S-8.22 The list of replies in progress: `GET /admin/replies`

**Status:** built and tested with a real model
**What it does.** Lists the replies local models are generating now: chat, old-style completions, Anthropic messages and Responses requests, from the moment they are registered (before loading or waiting in line) until their reply ends. Embeddings and replies from online providers are not listed. Several answers to one request show once (S-5.30). Only key and sign-in cookie holders may call it (S-3.6).
**Inputs.** Optional query `model`: only that model's replies (an alias counts as its model; a name no model has gives an empty list).
**Outputs.** 200 `{"replies": [...], "count": <n>, "client_thread_ids": [...], "slots": <s>}`:
- `replies`, oldest first, each `{"request_id": "req-<n>", "client_thread_id": <string or null>, "client_run_id": <string or null>, "model": "<local model name>", "kind": "chat" | "completions" | "messages" | "responses", "started_at": <seconds since 1970, with fractions>}`; the `request_id` stops it (S-8.19);
- `count`: how many;
- `client_thread_ids`: the distinct non-null `client_thread_id` values, in the order of the list;
- `slots`: the slots of the model asked about, or of all loaded local models together, at least 1.
**Errors.** None of its own. A keyless request: 401 (S-3.2).
**Related.** S-3.2, S-3.6, S-5.30, S-8.11, S-8.17, S-8.19.

### S-8.23 What counts as "too long" and "out of room"

**Status:** built, tested with the fake server only
**What it does.** For a chat to a local model (all of S-8.23 to S-8.30) and for old-style completions (S-8.23 to S-8.25 only), when the model server answers with a status other than 200, its error is read: when the body is JSON, the message is `error.message` (or a top-level `message`) and the type `error.type`; a body that is not JSON is the message; in a stream, an error event's message is read the same way. Only the model server's own message and type are read, never the rest of the body, which can quote the request (an app's tool descriptions, for example).
1. **Too long:** the type is `exceed_context_size_error`, or the message, with blanks at its start ignored and in any letter case, starts with `request`, `the request` or `input`, optionally followed by ` (N tokens)` or ` (N token)`, then ` exceeds the available context size`, ` exceeds the context size` or ` is larger than the max context size`.
2. **Out of room while generating:** otherwise, the message starts with `context size has been exceeded`, `failed to find free space in the kv cache` or `failed to find a memory slot` (any letter case).
3. Anything else is passed on as S-4.18 and S-8.8 say, and never shortened.

**The counts** (prompt tokens N, context size M) come from the model server's sentence `request (N tokens) exceeds the available context size (M tokens)` (`token` or `tokens`), else from its fields `n_prompt_tokens` and `n_ctx` (both needed; also read when written with escaped quotes inside a text).
**Inputs.** The model server's error answer or event.
**Outputs.** "Too long" (S-8.24, S-8.26), "out of room" (S-8.25), or neither.
**Errors.** None of its own.
**Related.** S-4.18, S-8.8, S-8.24 to S-8.26.

### S-8.24 The "too long" answer

**Status:** built and tested with a real model
**What it does.** When the model server refuses a chat or old-style completions request as too long (S-8.23) and the conversation is not shortened (S-8.26), the caller gets OpenAI's own error for it. The model server refuses before its stream starts, so a streamed request gets a real 400 too (or S-8.2's event, when its early stream has opened). The message names the context window, so the Harness client reads it as context overflow (C-4.4). On the Anthropic and Responses routes the model server's own refusal is passed on as S-4.18 says.
**Inputs.** The model server's "too long" refusal; its counts.
**Outputs.** The refusal below.
**Errors.** 400, type `invalid_request_error`, code `context_length_exceeded`. With counts: `Message too long: <N> tokens exceeds the <M>-token context window. Try increasing the Context Length in Model settings, or shorten the conversation.` Without: `Message too long for the model's context window. Try increasing the Context Length in Model settings, or shorten the conversation.`
**Related.** C-4.4, S-4.18, S-4.19, S-8.2, S-8.23, S-8.26.

### S-8.25 The "out of room" explanation

**Status:** built, tested with the fake server only
**What it does.** When a local model runs out of shared conversation memory while generating (S-8.23), the caller gets a plain explanation instead of the model server's terse error: the slots of one model share one pool of context, so several replies at once can use it up. For chat and old-style completions, a plain answer with that error is replaced by the error below. In a streamed chat, an error event whose message reads as out of room gets the message below in place of its own, and is otherwise sent as S-8.8 says; other events are untouched.
**Inputs.** The model server's "out of room" error.
**Outputs.** The explanation.
**Errors.** 500, type `server_error`, code `upstream_error`, `The model ran out of context space while generating. This happens when several chats or research runs generate at the same time, because they all draw on one shared pool of context. Try again with fewer running at once, or raise the Context Length in Model settings.`
**Related.** S-8.8, S-8.15, S-8.23.

### S-8.26 Shortening a conversation that is too long: `trim_context`

**Status:** built and tested with a real model
**What it does.** An opt-in extension (C-16.1) for chats to local models: the request field `trim_context` asks the Gateway to shorten a conversation the model server refuses as too long, and send it again.
- **Values:** missing, `null` or `"off"`: off (the refusal of S-8.24). `"oldest"`: on, dropping the oldest turns (S-8.29). `"middle"`: on, dropping turns from the middle (S-8.28), but only for a tool-or-format request (S-5.1); on any other chat it acts as `"off"`. The field is checked before anything is loaded and never reaches the model server.
- **When:** after a "too long" refusal (S-8.23), the request's `messages` are cut (S-8.27) and the request is sent again through all the usual steps (sections 5 to 7, waiting in line, the same cancel ids, S-8.18); up to 3 times, so at most 4 sends. It stops when a send is answered 200 (that reply is used, S-8.30), when the model server gives another error (passed on as usual), or when nothing more can be cut (then the "too long" refusal of S-8.24, from the last refusal's counts).

Several answers use one shortening (S-5.27); the second try of S-7.23 works on the shortened conversation.
**Inputs.** `trim_context`; the conversation; the model server's refusals.
**Outputs.** A reply to the shortened conversation, or the refusal.
**Errors.** Any other value: 400 `malformed_request`, `'trim_context' must be one of: off, middle, oldest.`, before any load.
**Related.** C-16.1, S-4.3, S-5.1, S-5.27, S-7.23, S-8.18, S-8.23, S-8.24, S-8.27 to S-8.30.

### S-8.27 One cut: how much to keep

**Status:** built and tested with a real model
**What it does.** Each cut of S-8.26 works on an estimate, without tokenizing: a message's size is its JSON text, written with a space after each `,` and `:` and with non-ASCII characters as they are, counted in characters and divided by 4 (rounded down), at least 1. Then:
1. `middle` only: long thinking is clipped (S-8.28).
2. **The ratio to keep:** with counts (N, M; S-8.23) the target is T = 0.75 × M. If step 1 clipped something, N is first scaled by the estimate after clipping over the estimate before. If N ≤ T everything is kept (ratio 1); otherwise the ratio is the smaller of 0.95 and T ÷ N. Without counts the ratio is 0.6.
3. **Dropping** (none when the ratio is 1): turns are dropped as S-8.28 or S-8.29 says until the estimate is at most the ratio times the estimate before dropping.
4. `middle` only: if the estimate is still over that target, long texts are clipped (S-8.28).
5. When nothing was dropped or clipped, the request is not sent again. Otherwise, with counts, the reply length sent becomes the smaller of the request's own `max_tokens` (when above 0) and the larger of 1,024 and 0.25 × M (rounded down); a `max_completion_tokens` above 0 is capped the same way.
**Inputs.** The messages; the counts.
**Outputs.** The shortened messages and reply length.
**Errors.** None of its own.
**Related.** S-5.14, S-8.23, S-8.26, S-8.28, S-8.29.

### S-8.28 Dropping from the middle

**Status:** built and tested with a real model
**What it does.** For `trim_context: "middle"` (S-8.26):
- **Thinking clipped first:** each `assistant` message's `reasoning_content` longer than 800 characters plus the marker becomes its first 400 characters, the marker `"\n[... part cut by trim_context=middle ...]\n"`, and its last 400.
- **Turns dropped:** leading `system` and `developer` messages stay. The rest is split into turns, each message starting one except `tool` messages, which join the turn before. The first turn and the last min(3, max(1, turns − 1)) turns stay; the turns between are dropped, oldest first; nothing is dropped when there are none between. Where two `user` messages end up side by side, they become one: two texts joined with a blank line (an empty one gives the other), otherwise their parts in one list (a text as `{"type": "text", "text": ...}`).
- **Texts clipped last:** text contents longer than 3,000 characters plus the marker become their first and last 1,500 characters with the marker between; then, if needed, again to 400 at each end; in this order: `tool` messages, `user` messages other than the last message, then the last message; stopping as soon as the estimate is within the target (S-8.27).

The marker is sent to the model inside the conversation. Its wording is the Gateway's own; the idea of a marker: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** The messages.
**Outputs.** The shortened messages.
**Errors.** None.
**Related.** S-8.26, S-8.27.

### S-8.29 Dropping the oldest turns

**Status:** built and tested with a real model
**What it does.** For `trim_context: "oldest"` (S-8.26): a turn starts at a `system`, `developer` or `user` message, at an `assistant` message with `tool_calls`, at the first message, or at the message after a `system` or `developer` turn; other messages join the turn before. The last turn, the latest turn with a `user` message, and every turn with a `system` or `developer` message stay. A droppable unit is a `user` turn together with the turns after it up to the next `system`, `developer` or `user` turn (a unit holding a turn that stays is not dropped), or any other turn on its own. Units are dropped oldest first. Where two `user` turns end up side by side, `{"role": "assistant", "content": "[Some earlier tool use was removed to fit the conversation in memory.]"}` is put between them. The wording is the Gateway's own; the idea of such a note: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** The messages.
**Outputs.** The shortened messages.
**Errors.** None.
**Related.** S-8.26, S-8.27.

### S-8.30 The reply says it was shortened

**Status:** built and tested with a real model
**What it does.** When a shortened request (S-8.26) is answered 200, the reply says so. A plain reply gets a top-level `"context_trimmed": {"messages_dropped": <D>, "fits": true}`, D being how many fewer messages were sent in all (0 when only clipping happened). A streamed reply gets one extra first event, before the model server's own: `data: {"id": "chatcmpl-<12 lowercase hex digits>", "object": "chat.completion.chunk", "created": <now, in seconds>, "model": "<the model's name>", "choices": [], "context_trimmed": {...}}`. Only requests that asked for shortening ever get it (C-16.1). Several answers: S-5.29.
**Inputs.** The shortening's result.
**Outputs.** The note in the reply.
**Errors.** None.
**Related.** C-4.2, C-16.1, S-5.29, S-8.26.

### S-8.31 Passing on a provider's "try again in N seconds"

**Status:** planned, not yet built
**What it does.** When an online provider refuses a request because it is busy or rate-limited and says how long to wait (a `Retry-After` header on its 429 or 503 answer), the caller's error answer carries the same `Retry-After`, so the app waits the time the provider asked before trying again. A refusal that comes inside an early stream (S-8.2) cannot carry the header. Online providers: section 16.
**Inputs.** The provider's status and `Retry-After`.
**Outputs.** The error answer with `Retry-After`.
**Errors.** As section 16 and S-4.18 say for the provider's error.
**Related.** C-4.4, S-4.18, S-8.2, S-16.

## 9. The model list and asking about a model

This section covers what programs see when they ask which models there are, and what the Settings page sees: `GET /v1/models` lists only the models that can answer now, with the contract's fields (C-5), while `GET /admin/library` lists every model on the computer. It also says how a model name in a request is matched (exact names, location codes, aliases, public names of models found by their file, forgiving names) and which routes take which, and it covers the routes that tell about a model without loading it: its details, whether it is a vision or an embedding model, its built-in chat template, and whether it would load. What a request naming a known model that is not loaded gets is sections 4 and 10's; where models are found on disk is section 19's.

### S-9.1 The model list: `GET /v1/models`

**Status:** planned, not yet built
**What it does.** Answers the contract's list, `{"object": "list", "data": [...]}` (C-5.1), holding only models that can answer now (owner's decision 8):
- local models whose state is `ready` (S-10): loaded, with their model server running. Models that are `unloaded`, `downloading`, `loading` or `failed` (S-1.18) are not listed;
- online models that can answer now, as section 16 says;
- live-transcription models that are loaded (C-5.1, C-9);
- one entry for each alias whose model is listed (S-9.4).
The order is: local models (the `[[local_model]]` entries in the file's order, then the other local models in the library's order, S-9.7), online models in `[[model]]` order, live-transcription models, then aliases in `[[alias]]` order. Every other model on the computer is shown on the Settings page through `GET /admin/library` (S-9.7). Answering does not look at the disk: no folder is scanned and no model file is read (the values come from what was read when each model was loaded), so the list answers at once, the discovery proof included (C-1.4). The body is sent with `Content-Length`, never chunked (C-2.2). A trailing `/` makes no difference. Keyless callers on this computer may use it (S-3.2) and see online models too (S-3.7).
**Inputs.** `GET /v1/models`.
**Outputs.** 200 with the list; its entries as S-9.2 to S-9.4 say, at most one entry per `id` (S-9.4), and kept small (S-9.5).
**Errors.** Credentials: S-3.1, S-3.2. A failure while building the list: 500, type `server_error`, code `blocking_task_failed`, `listing models failed: <reason>` (never an empty list in its place).
**Related.** C-1.4, C-2.2, C-5.1, C-5.2, C-9, S-1.18, S-3.2, S-3.7, S-9.2 to S-9.7, S-10, S-16.

### S-9.2 A local model's entry in the list

**Status:** planned, not yet built
**What it does.** Each listed local model's entry has, in this order:
- `id`: the model's name, or, for a model named by its file's location, its public name (S-9.9);
- `object`: `"model"`; `created`: the Gateway's start time in Unix seconds; `owned_by`: `"runvil-gateway"` (OpenAI's own model fields, so a standard OpenAI client works unchanged, C-16.1);
- `kind`: the `[[local_model]]` key `kind` when it is set (`chat`, `embedding` or `classifier`, the existing format's key; classifier models are section 15's); else `embedding` when it is an embedding model by S-9.16; else `chat`;
- `description`: the entry's `description` key when it is set; else `""` (the owner's decision: nothing automatic, also for models found on disk);
- `context`: the context size the model server runs with, as reported when the model was loaded, else the size the load was planned with (S-10, S-12). It is always above 0: a model whose context size is not known is left out of the list rather than listed without one (C-5.2);
- `thinking`: as S-6.21 says;
- the contract's capability fields (C-5.1): `images` (true when the model is a vision model by S-9.16 and its `images` key is not `false`), `parallel_tool_calls` (the entry's key; `false` when not set), and, only when set in its entry, `max_output` and `default_temperature` (S-6.9). No effort or voice fields (S-6.21);
- beside the contract's fields (callers ignore fields they do not know, C-16.2): `quant` (S-9.16; left out when not known), `native_context` (the context length in the model file's header, when above 0) and `max_context` (the largest context that fits on the graphics card, from the load's plan, S-12; left out when there was no plan).
A model found on disk has no `[[local_model]]` entry and takes the defaults above.
**Inputs.** The model's `[[local_model]]` entry (keys `kind`, `description`, `images`, `parallel_tool_calls`, `max_output`, `default_temperature`, `thinking`); its state and load report; its file header as read at load.
**Outputs.** The entry.
**Errors.** In the configuration (problems of S-2.4): `local_model "<name>".kind: one of chat, embedding, classifier`; `local_model "<name>".description: a string`; `local_model "<name>".parallel_tool_calls: true or false`; `local_model "<name>".max_output: a whole number from 1 up, and not above context` (the second part only when `context` is set).
**Related.** C-5.1, C-5.2, C-12.3, C-16.1, C-16.2, S-2.4, S-6.9, S-6.21, S-9.9, S-9.16, S-10, S-12, S-15.

### S-9.3 Online and live-transcription models' entries

**Status:** planned, not yet built
**What it does.** An online model's entry carries what its `[[model]]` entry says, in the existing format's fields (C-5.1, C-12.3): `id` (its `name`), `object: "model"`, `kind`, `description`, `context`, `thinking`, and the capability fields set for it (`max_output`, `default_temperature`, `images`, `parallel_tool_calls`, `effort_levels`, `default_effort`, `adaptive_thinking`, `voices`, `provider`), plus `created` and `owned_by` (the id of the first endpoint in its `endpoints`). Which online models can answer now, and the checks on `[[model]]`, are section 16's. A live-transcription model's entry has exactly `id`, `object: "model"` and `kind: "transcription"` (C-5.1); it has no `context`, so the Harness client skips it (C-5.2).
**Inputs.** `[[model]]` and `[[stt_model]]` entries; which of them can answer now.
**Outputs.** The entries.
**Errors.** As section 16 says for `[[model]]`.
**Related.** C-5.1, C-5.2, C-9, C-12.3, S-16.

### S-9.4 Alias entries, and one entry per name

**Status:** planned, not yet built
**What it does.** For each `[[alias]]` (S-9.12) whose model is listed, the list has an entry that copies that model's entry, with `id` set to the alias's name and `"alias_for": "<the model's id as listed>"`. An alias whose model is not listed has no entry.
No two entries share an `id` (exact text), because a repeated `id` makes the Harness client reject the whole list (C-5.2). When two entries would share one, only the entry of the model that a request naming that text reaches (S-9.10) stays, in its own place, and the others are left out. So a model whose own name is that text wins over a file whose public name is the same; of several files with one public name, the one requests reach stays (S-9.9); and an alias wins over a file's public name.
**Inputs.** `[[alias]]`; the listed models.
**Outputs.** Alias entries; a list with unique `id`s.
**Errors.** None of its own.
**Related.** C-5.2, S-9.1, S-9.9, S-9.10, S-9.12.

### S-9.5 Keeping the list small

**Status:** planned, not yet built
**What it does.** The list's body stays well under the 64 KiB the discovery proof reads (C-2.2, C-5.2): it holds only models that can answer now (at most `[local] max_loaded_models` local models, plus helper models, online models, live-transcription models and their aliases) and no text from model files. If the body would still be over 48 KiB, the fields beyond the contract's (`created`, `owned_by`, `quant`, `native_context`, `max_context`, `alias_for`) are left out of every entry in that answer. If it is then over 64 KiB, it is sent as it is and a warning is written to the log, once per start: `the model list is <n> bytes; Workshop's discovery reads at most 65536 bytes of it, so remove some online models or aliases`.
**Inputs.** The list.
**Outputs.** The list, with or without the extra fields; the warning.
**Errors.** None of its own.
**Related.** C-1.4, C-2.2, C-5.2, S-9.1.

### S-9.6 One model: `GET /v1/models/{id}`

**Status:** planned, not yet built
**What it does.** `{id}` is the rest of the path and may hold `/` (for example `/v1/models/org/name:Q4_K_M`). It is matched as S-9.10 says, with the name forms S-9.11 gives this route (an exact name, an alias or a public name; no forgiving names, no location codes). The answer is the entry `GET /v1/models` would show for it (an alias gives its alias entry, S-9.4). Only models the list holds now are answered. Keyless callers may use it (S-3.2).
**Inputs.** The path.
**Outputs.** 200 with one entry.
**Errors.** A name no model has: 404, type `invalid_request_error`, code `model_not_found`, ``The model `<id>` does not exist.``. A model the Gateway knows that is not in the list now: 404 `model_not_found`, ``The model `<id>` is not ready to answer now.``
**Related.** C-5.1, S-1.18, S-3.2, S-9.1 to S-9.4, S-9.10, S-9.11.

### S-9.7 Every model on the computer: `GET /admin/library`

**Status:** built and tested with a real model
**What it does.** Lists every local model the Gateway knows, ready or not, for the Settings page (owner's decision 8): the `[[local_model]]` entries in the file's order, then the models found on disk in section 19's order (the models folder, the Hugging Face cache, LM Studio, Ollama, Hermes, the remembered download folders, then the scan folders; S-19.1). Each call first brings the models found on disk up to date with the disk (S-19). Online models are not listed. Reachable from this computer only (S-3.4), with the key or the sign-in cookie (S-3.6).
**Inputs.** `GET /admin/library`.
**Outputs.** 200 `{"models": [<row>, ...]}`, each row:

| Field | Meaning |
|---|---|
| `name` | The model's name (S-9.8). For a request with the key, a name that is a location is given as its location code (S-3.9, S-3.11) |
| `title` | The repo's name, or the file's name without `.gguf`; for an Ollama tag, `<repo>:<tag>` |
| `author` | The repo's owner; `local file` for a file named by a path or found on disk; `ollama` for an Ollama tag |
| `quant` | The quant label (S-9.14); `GGUF` for a file named by a path or found on disk whose label is not read; an Ollama tag's file type |
| `repo` | `org/repo:QUANT` when the model's `source`, or the download that brought it, is that reference; else `null` |
| `downloaded` | Every file it needs is on disk |
| `size_bytes` | Those files' sizes added up; 0 when not downloaded |
| `location` | `gateway` (all its files in the models folder), `hf_cache` (a file in the Hugging Face cache), `path` (a file named by a path, in a scan folder or in another app's folder); `null` when not downloaded |
| `removable` | Remove from disk would delete it (S-19) |
| `files` | Its files' paths as found, or `null`; each path is `""` for a request with the key (S-3.9) |
| `added_by` | Where it comes from: `config` (a `[[local_model]]` entry), `download` (downloaded by the Gateway, S-18), `models_folder`, `hf_cache`, `scan_folder`, `lmstudio`, `ollama`, `hermes` or `download_folder` (planned, S-19.19) (S-19) |
| `state` | `unloaded`, `downloading`, `loading`, `ready` or `failed` (S-10) |
| `error` | The last failure's message, or `null` (paths replaced for a request with the key, S-3.10) |
| `loaded` | Its model server is running |
| `reload_required` | It runs with load settings other than those it would start with now (S-10) |

While a model is loaded, its row also carries the load report `GET /admin/status` gives for it (S-10, S-12).
**Errors.** None of its own. Another computer: 403 (S-3.4). No credential: 401 (S-3.2).
**Related.** S-3.4, S-3.6, S-3.9 to S-3.11, S-9.8, S-9.14, S-10, S-12, S-18, S-19.

### S-9.8 Names of local models

**Status:** built, tested with the fake server only
**What it does.** Every local model has one name, never shared with another model (S-2.4, S-19):

| Where the model is | Its name |
|---|---|
| A `[[local_model]]` entry | Its `name` |
| Downloaded by the Gateway into the models folder (S-18) | `org/repo:QUANT` |
| A quant in the Hugging Face cache (S-19) | `org/repo:QUANT` |
| An Ollama tag (S-19) | `ollama/<repo>:<tag>` |
| The default embedding model, added when first needed (S-15) | The embedding model's name |
| A file put into the models folder by hand, a file in a scan folder (a Hugging Face cache quant inside a scan folder included), a file in LM Studio's or Hermes' folders, a version in a remembered download folder (planned, S-19.19) (S-19) | The full path of its (first) file: a location |

A name is a location when it starts with `/` or `\\`, or with a letter, `:` and `\` or `/`; a location code (S-3.11) never is. Such a model is known by its location to the Gateway itself and to the Settings page opened with the sign-in cookie (the library, `GET /admin/status`, Remove from disk); programs see its public name (S-9.9) in the model lists and its location code where S-3.9 says.
**Inputs.** The models the Gateway knows.
**Outputs.** Their names.
**Errors.** None of its own.
**Related.** S-2.4, S-3.9, S-3.11, S-9.9, S-15, S-18, S-19.

### S-9.9 Public names of models found by their file

**Status:** built, tested with the fake server only
**What it does.** A model whose name is a location (S-9.8) has a public name, made from its name with `\` read as `/`: when a part `models--<rest>` is followed by a part `snapshots`, `<rest>` with each `--` read as `/` (`org/repo`, for a Hugging Face cache inside a scan folder); otherwise the last part (a trailing `/` removed) without a final `.gguf` in any letter case, or the whole name if that leaves nothing. A split model is named by its first part's file name (`X-00001-of-00003`). Every other model's public name is its name. The public name is used for every caller, keyless ones included:
- in the model lists: `GET /v1/models` and `GET /v1/models/{id}` (S-9.2, S-9.6), `GET /models` (S-4.13), the `models` of `/health` (S-4.15), and alias entries' `alias_for` (S-9.4);
- by the model server, which is started with `--alias <public name>`, so its replies name the model by it; `/props` gives it as `model_path` (S-4.11); `POST /models/load` and `POST /models/unload` answer with it (S-4.13);
- in requests: a `model` equal (exact text) to the public name of one or more such models is the loaded one of them, else the first in the library's order (S-9.10). The other files with the same public name are reached by their location (the Settings page with the sign-in cookie) or their location code (a request with the key, S-3.11).
An alias may name such a model by its public name (S-9.12).
**Inputs.** The model's name.
**Outputs.** Its public name.
**Errors.** None of its own.
**Related.** S-3.11, S-4.11, S-4.13, S-4.15, S-9.2, S-9.4, S-9.6, S-9.8, S-9.10, S-9.12, S-11.

### S-9.10 How a model name in a request is matched

**Status:** built, tested with the fake server only
**What it does.** A model name in a request is looked up in this order, and the first step that matches decides:
1. The exact name of any model the Gateway knows, local or online, letter case counting (S-9.8, section 16).
2. On the routes that take them (S-9.11), a location code (S-3.11).
3. An alias (S-9.12): the name, with surrounding spaces removed and letter case ignored, equals an alias's name. The alias's `model` is then looked up by steps 1 and 4 only.
4. The public name of models found by their file, exact text (S-9.9).
5. For requests with the key or the sign-in cookie only, on the routes that take them (S-9.11), forgiving names (S-9.13, S-9.14).
A matched name is served exactly as if the request had named that model; the model server gets that model's own name (S-4.2), and the log says which model the name was matched to. Nothing is read from disk to match a name. A name that matches nothing may start a download, for requests with the key or the cookie when downloads on request are on (S-18); otherwise it is not found (S-9.15).
**Inputs.** The request's model name; its credentials; the route.
**Outputs.** The model, or none.
**Errors.** An alias whose `model` matches nothing: 404 `model_not_found` naming the alias's `model`. Otherwise S-9.13 and S-9.15.
**Related.** C-11.3, S-3.2, S-3.11, S-4.1, S-4.2, S-9.8, S-9.9, S-9.11 to S-9.15, S-16, S-18.

### S-9.11 Which routes take which kind of name

**Status:** built, tested with the fake server only
**What it does.** Each route that names a model takes these forms (S-9.10). "Key or cookie" means only for requests with the key or the sign-in cookie; keyless requests never get forgiving names (S-3.2).

| Routes | Exact name | Location code | Alias | Public name | Forgiving names |
|---|---|---|---|---|---|
| `POST /v1/chat/completions`, `/v1/completions`, `/v1/messages`, `/v1/messages/count_tokens`, `/v1/responses`, `/v1/embeddings` | yes | no | yes | yes | key or cookie |
| `POST /tokenize`, `POST /detokenize` | yes | no | no | yes | key or cookie |
| `GET /props` | yes | no | no | yes | no |
| `POST /v1/chat/completions/count_tokens`, `GET /metrics`, `GET /slots` (loaded models only, S-4.5, S-4.12) | yes | no | yes | yes | no |
| `GET /v1/models/{id}` | yes | no | yes | yes | no |
| `POST /admin/load-model`, `POST /admin/unload-model`, `POST /models/load`, `POST /models/unload`, `GET /admin/status?model=`, `GET /admin/load-progress?model=` (S-10.22) | yes | yes | no | yes | key or cookie (these routes need one anyway) |
| `GET /admin/model-info`, `GET /admin/model-chat-template`, `GET /admin/recommended-sampling`, `POST /admin/validate-model` | yes | no | yes | yes | no |
| `GET /admin/replies?model=` (S-8.22) | yes | no | yes | yes | no |
| An `[[alias]]` entry's `model` | yes | no | no | yes | no |

`POST /v1/rerank`: as section 15 says. `GET /admin/model-info` also takes a Hugging Face repo (S-9.18).
**Inputs.** The route; the request's credentials.
**Outputs.** The forms tried.
**Errors.** As S-9.10.
**Related.** S-3.2, S-3.11, S-4.1, S-4.5, S-4.10 to S-4.13, S-6.10, S-8.22, S-9.6, S-9.10, S-9.12, S-9.13, S-9.17 to S-9.20, S-10, S-15.

### S-9.12 Aliases: `[[alias]]`

**Status:** built, tested with the fake server only
**What it does.** Extra names for models are `[[alias]]` entries with `name` and `model` (S-2.26); surrounding spaces are removed from both. A request naming an alias, on the routes of S-9.11, is served as if it had named the alias's model (S-9.10); aliases are listed as S-9.4 says. The model an alias points at need not exist (a request then gets 404 naming it, S-9.10). Aliases take effect at apply (S-2.26).
**Inputs.** `[[alias]]` entries.
**Outputs.** The aliases in effect.
**Errors.** Problems of S-2.4 (start-up stops, or the staged edit is refused with 422 `config_write_rejected`):
- more than 100 entries: `At most 100 model aliases are allowed.`;
- a `name` equal to `default` in any letter case: `'default' is reserved and cannot be an alias name.`;
- a `name` that is not 1 to 64 characters of ASCII letters, digits, `.`, `_` and `-`, starting with a letter or digit: `Alias name '<name>' must be 1 to 64 letters, digits, '.', '_' or '-' and start with a letter or digit.`;
- a `model` that is empty or longer than 512 characters: `Alias '<name>' needs a model to point at.`;
- the same `name` twice, letter case ignored: `Alias '<name>' is defined twice.`;
- a `model` that is an alias's `name` (letter case ignored), its own included: `Alias '<name>' cannot point at another alias.`;
- a `name` equal, letter case ignored, to the name of a `[[local_model]]` or `[[model]]` entry: `'<name>' is already the name of a model on this server.` (The names of models found on disk are locations, `org/repo:QUANT` or `ollama/...`, which no alias name can be.)
**Related.** S-2.4, S-2.7, S-2.26, S-9.4, S-9.10, S-9.11.

### S-9.13 Forgiving names: what a name can match

**Status:** built and tested with a real model
**What it does.** At step 5 of S-9.10, the name is compared, after removing surrounding spaces, ignoring letter case and reading `\` as `/`, with keys of the local models in the library (S-9.7), never online models:
- First, a local model whose name equals it in this way is the answer (the first in the library's order when several do).
- **A model's own keys:** its name; for a model with a file, the file's full path and the file's name without `.gguf`.
- **A repo's keys:** a model's repo is `org/repo` from a `source` `org/repo:QUANT`, or from a file inside a Hugging Face cache folder `.../models--<org>--<repo>/snapshots/<revision>/...` (`--` read as `/`); its keys are `org/repo` and `repo`. All models of one repo (letter case ignored) form a group.
- **A folder's keys:** a model found in a scan folder, or in the models folder, whose file is not directly in that folder forms a group with the others in the same folder, with the keys: the folder's full path, the folder's name, and `<parent folder name>/<folder name>` when the parent is not the scan folder itself (LM Studio's `publisher/model` layout).
- **Lookup:** (1) the whole name: the first group or model, in the library's order, with that key; a group answers with its preferred member (S-9.14). (2) Otherwise, if the name holds a `:`, the part before the last `:` is looked up the same way (no match: not found), and the part after it, trimmed, is the quant wanted: the group's member whose label equals it, letter case ignored; else, if that part looks like a quant (S-9.14), "quant missing"; else (a tag such as `:latest`) the preferred member.
**Inputs.** The name; the library.
**Outputs.** A model, "quant missing", or no match.
**Errors.** "Quant missing": 404, type `invalid_request_error`, code `model_not_found`, `The model '<the part before the last ":", trimmed>' is downloaded, but the quant '<the quant as given, trimmed>' is not. Available quants: <the group's labels in the library's order, without repeats, joined by ", ">.` On the model-round routes this comes only when no earlier check answers first (S-5.1, S-15). No match: S-9.15.
**Related.** S-3.2, S-5.1, S-9.7, S-9.10, S-9.11, S-9.14, S-9.15, S-15, S-19.

### S-9.14 Quant labels and the preferred quant

**Status:** built and tested with a real model
**What it does.**
- **A model's label:** for a `source` `org/repo:QUANT`, the text after its last `:`. For a file, read from its name without the extension and without a `-NNNNN-of-NNNNN` part: the first quant the pattern below finds, preferring one that is not `BF16`, `F16` or `F32`; else the same in the names of its folders, nearest first; else the last `-`-separated part of the name.
- **The pattern** (any letter case): an optional `UD-`, then one of `MXFP...`, `NVFP...` (only at the end of the name), `IQ<n>_...`, `TQ<n>_<n>`, `Q<n>_K_...`, `Q<n>_<n>`, `Q<n>_K`, `BF16`, `F16`, `F32`; a bits-per-weight suffix such as `-3.53bpw` is kept with it.
- **Looks like a quant:** after removing a trailing `-<n>` or `-<n>.<n>` followed by `bpw`, the text holds `/` or `\`, or is wholly one quant of the pattern.
- **Preferred member** of a group: the first member whose label (letter case ignored) comes earliest in this ranking: `UD-Q4_K_XL`, `UD-Q4_K_L`, `UD-Q5_K_XL`, `UD-Q3_K_XL`, `UD-Q6_K_XL`, `UD-Q6_K_S`, `UD-Q8_K_XL`, `UD-Q2_K_XL`, `UD-IQ4_NL`, `UD-IQ4_XS`, `UD-IQ3_S`, `UD-IQ3_XXS`, `UD-IQ2_M`, `UD-IQ2_XXS`, `UD-IQ1_M`, `UD-IQ1_S`, `Q4_K_M`, `Q4_K_S`, `Q5_K_M`, `Q5_K_S`, `Q6_K`, `Q8_0`, `Q3_K_M`, `Q3_K_L`, `Q3_K_S`, `Q2_K`, `Q2_K_L`, `IQ4_NL`, `IQ4_XS`, `IQ3_M`, `IQ3_XXS`, `IQ2_M`, `IQ1_M`, `F16`, `BF16`, `F32`. When that label is `F16`, `BF16` or `F32`, the first member whose label holds another quant is preferred, if there is one; when no label is in the ranking, the first member.
The quant types are llama.cpp's own ([`include/llama.h`, `llama_ftype`](https://github.com/ggml-org/llama.cpp/blob/master/include/llama.h)). The pattern's `UD-` prefix and bits-per-weight suffix, and the ranking: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** Model names, sources and file names.
**Outputs.** Labels; the preferred member.
**Errors.** None.
**Related.** S-9.7, S-9.13, S-9.16, S-9.22, S-18.

### S-9.15 Unknown names are not found

**Status:** built and tested with a real model
**What it does.** A name that matches no model by S-9.10 is never answered by the loaded model or by any other model: it gets 404 `model_not_found` (C-11.3, S-4.1), unless a download on request starts (S-18). This keeps typing mistakes visible and online model names apart (a kept "deliberately different" decision). A known model that is not ready is loaded for the request or refused as sections 4 and 10 say (C-11.3).
**Inputs.** The name.
**Outputs.** The refusal.
**Errors.** 404, type `invalid_request_error`, code `model_not_found`, ``The model `<name>` does not exist.``
**Related.** C-11.3, S-4.1, S-9.10, S-10, S-18.

### S-9.16 What a model's file says: vision, embedding, quant, context

**Status:** built and tested with a real model
**What it does.** Rules used by the model list, the routes below and loading (S-10, S-15), applied without loading the model and without asking Hugging Face. The model's files are found as a load finds them (S-10, S-19): a `source` path's file, which must exist; a downloaded or found model's files; its vision part. The header of the first file is read with these GGUF keys: `general.architecture`, `general.name`, `general.basename`, `general.base_model.0.name`, `general.type`, `general.file_type`, `<arch>.context_length`, `<arch>.block_count`, `<arch>.leading_dense_block_count`, `<arch>.expert_count`, `<arch>.pooling_type`, `tokenizer.chat_template`, and the tensor names. A header once read is remembered while the file's size and modification time stay the same.
- **Vision:** the model has a vision part: a `[local_model.multimodal_projector]` with a `source` (`"auto"` included), or a projector file found with it (S-19).
- **Embedding,** in this order: the entry's `kind` key when it is set (`embedding`: yes; any other value: no); `--embedding` or `--embeddings` in its `extra_args` (S-11): yes; the header's pooling type, when there is one: yes exactly when it is 1, 2 or 3 (mean, CLS, last). Otherwise, with the model's names (its `org/repo`, its file's name, and the header's `general.name`, `general.basename` and `general.base_model.0.name`, each cut to its last `/`-separated part and in lower case): a name holding `reranker` or `rerank`: no; architecture `bert`: no; architecture `modern-bert`, `nomic-bert`, `nomic-bert-moe`, `neo-bert`, `jina-bert-v2`, `jina-bert-v3`, `eurobert`, `gemma-embedding`, `pangu-embedded` or `llama-embed`: yes only when the tensor names were read and none is named `cls.*`; else yes when a name holds `nomic-embed`, `llama-embed`, `embed-text`, `embedding`, `bge-`, `gte-`, `e5-` or `minilm`. Without a readable header only the names count (no reranker word, and an embedding word).
- **Quant:** the `QUANT` of a `source` `org/repo:QUANT` (also before it is downloaded); else the name of the header's `general.file_type` in llama.cpp's table: 0 `F32`, 1 `F16`, 2 `Q4_0`, 3 `Q4_1`, 7 `Q8_0`, 8 `Q5_0`, 9 `Q5_1`, 10 `Q2_K`, 11 `Q3_K_S`, 12 `Q3_K_M`, 13 `Q3_K_L`, 14 `Q4_K_S`, 15 `Q4_K_M`, 16 `Q5_K_S`, 17 `Q5_K_M`, 18 `Q6_K`, 19 `IQ2_XXS`, 20 `IQ2_XS`, 21 `Q2_K_S`, 22 `IQ3_XS`, 23 `IQ3_XXS`, 24 `IQ1_S`, 25 `IQ4_NL`, 26 `IQ3_S`, 27 `IQ3_M`, 28 `IQ2_S`, 29 `IQ2_M`, 30 `IQ4_XS`, 31 `IQ1_M`, 32 `BF16`, 36 `TQ1_0`, 37 `TQ2_0`, 38 `MXFP4_MOE`; else none.
- **Native context:** the header's context length, when above 0.
The pooling types and file types are llama.cpp's ([`include/llama.h`](https://github.com/ggml-org/llama.cpp/blob/master/include/llama.h), `llama_pooling_type` and `llama_ftype`); the architecture names are as llama.cpp spells them ([`src/llama-arch.cpp`](https://github.com/ggml-org/llama.cpp/blob/master/src/llama-arch.cpp)); the header keys are GGUF's ([GGUF specification](https://github.com/ggml-org/ggml/blob/master/docs/gguf.md)). Which architectures count as embedding models, and the name words: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** The model's entry and files.
**Outputs.** Vision, embedding, quant and native context, each possibly unknown.
**Errors.** None: a file that cannot be read leaves the values unknown (and only the names decide embedding).
**Related.** S-9.2, S-9.14, S-9.17, S-9.20, S-10, S-11, S-14, S-15, S-19.

### S-9.17 A model's details: `GET /admin/model-info?model=`

**Status:** built and tested with a real model
**What it does.** Tells about one model without loading it, downloading anything or changing anything: whether it is a vision model, whether it is an embedding model, and its details and default load settings, in one answer. Reachable from this computer only (C-10.4, S-3.4), with the key or the sign-in cookie.
**Inputs.** Query parameter `model` (required): a local model, named as S-9.11 says, or a Hugging Face repo (S-9.18).
**Outputs.** For a local model, 200 with:
- `model`: the name as given; `name`: the model's name as the model lists show it (S-9.9);
- `vision`, `embedding`: S-9.16; `gguf`: `true`;
- `quant`, `native_context`: S-9.16, or `null`;
- `size_bytes`: all its files on disk, the vision part included, or `null`;
- `downloaded`: its files are on disk; `loaded`: its model server is running;
- `recommended_sampling`: S-6.11;
- `load_settings`: `context`, `gpu_layers`, `parallel`, `extra_args`, `gpus`, `tensor_split`: what it would load with now (its entry, then what its last load asked for and keeps; S-10, S-11).
The existing Gateway's other form of this route, `GET /admin/model-info?path=` (a file's header, read for its own page), is on the "later" list: until it is built, a request without `model` is answered as below.
**Errors.** `model` missing: 400 `malformed_request`, `` `model` is required``. An online model: 400 `model_not_local`, `` `<name>` is an online model; this route is only for local models``. Neither a local model nor a repo's shape: 404 `model_not_found`, ``The model `<name>` does not exist.`` Another computer: 403 (S-3.4).
**Related.** C-8.5, C-10.4, S-3.4, S-6.11, S-9.9, S-9.11, S-9.16, S-9.18, S-10, S-11.

### S-9.18 Asking about a Hugging Face repo not on the computer

**Status:** planned, not yet built
**What it does.** On `GET /admin/model-info`, a `model` that names no local model (S-9.11) but has the shape `org/repo` or `org/repo:QUANT` (each part letters, digits, `-`, `_` and `.`, and not `.` or `..`) is looked up without downloading anything: the repo's file list from the download source in use (S-17) gives `gguf` (any `.gguf` file) and `vision` (any `.gguf` file whose path holds `mmproj`, in any letter case); Hugging Face's public model API, `GET <[hf] base_url>/api/models/<org>/<repo>` with a 15-second limit, gives `embedding`: a tag `sentence-transformers` or `feature-extraction`, or `pipeline_tag` `sentence-similarity` or `feature-extraction`. Any failure (not found, no network) reads as `false`. Both lookups use S-17.5's token rule: the caller's `X-Runvil-HF-Token` header when it sends a non-empty one; else, with the sign-in cookie, the Gateway's own token (S-2.25); else, for a program holding the key, none (the owner's decision, S-3.8).
**Inputs.** The repo's name; `X-Runvil-HF-Token`; the request's credentials.
**Outputs.** 200 with S-9.17's fields: `name` `null`; `quant` the `QUANT` part or `null`; `recommended_sampling` for `org/repo` (S-6.3); `load_settings`, `native_context` and `size_bytes` `null`; `downloaded` and `loaded` `false`.
**Errors.** None of its own: lookups that fail read as `false`.
**Related.** S-2.25, S-6.3, S-9.17, S-17.

### S-9.19 A model's built-in chat template: `GET /admin/model-chat-template?model=`

**Status:** built and tested with a real model
**What it does.** Returns the chat template stored in a local model's file (the header's `tokenizer.chat_template`), read without loading it; it is the same template the model server reports after loading that file. Reachable from any computer with the key (S-3.4).
**Inputs.** Query parameter `model` (required), named as S-9.11 says.
**Outputs.** 200 `{"model": "<the name as given>", "chat_template": "<text>" or null}`. `null` when the model's file is not on disk, its header has no template, the template is over 512 KiB (524,288 bytes), or the name is no local model.
**Errors.** `model` missing: 400 `malformed_request`, `` `model` is required``. An online model: 400 `model_not_local`, `` `<name>` is an online model; this route is only for local models``.
**Related.** S-3.4, S-6.14, S-9.11, S-9.16, S-9.21.

### S-9.20 Would it load: `POST /admin/validate-model`

**Status:** built and tested with a real model
**What it does.** Checks that a local model would load and fit, without loading, downloading or unloading anything. Reachable from any computer with the key (S-3.4).
**Inputs.** A JSON object: `model` (required, a non-empty string, named as S-9.11 says); optional `keep_loaded`, `allow_partial_fit` and `return_chat_template` (each `true` or `false`); `gpus` and `tensor_split` (S-12's rules); `context`, `parallel`, `cache_type_k` and `cache_type_v` (the memory estimate's, S-12).
**Outputs.** S-9.21. A model from Hugging Face that is not downloaded yet is valid.
**Errors.** In this order: the body is not JSON or not an object, or has no `model`: 400 `malformed_request`; a field above that is not `true` or `false`: 400 `malformed_request`, `` `<field>` must be true or false``; no local model of that name: 404 `model_not_found` (an online model: 400 `model_not_local`, `` `<name>` is an online model; there is nothing to load``); its file on disk is not GGUF: 400 `not_gguf`; it cannot be read: 400 `model_unreadable`; a `source` path whose file is missing: 400 `model_file_missing`; the graphics cards asked for (or, when none are asked for, the model's own) fail S-12's checks: 400 `invalid_gpus`; the load would be refused under `[local] co_residency = "always"`: 409 `co_residency_refused`, with S-10's message; the estimate's own checks fail: 400 `invalid_load_settings`, with S-12's message.
**Related.** S-3.4, S-9.11, S-9.21, S-10, S-11, S-12.

### S-9.21 The validate answer, and what a load would do to the other models

**Status:** built, tested with the fake server only
**What it does.** A valid model gets 200 with: `valid` (`true`); `message` (`Model identifier is valid.`); `model` (its name as the model lists show it, S-9.9); `loaded`; `gguf` (`true`); `vision` and `embedding` (S-9.16); `native_context` (the header's context length); `layer_count` (the header's block count); `expert_layer_count` (the block count less the leading dense blocks when the model has experts, else 0); `chat_template` (as S-9.19, only with `return_chat_template: true`, else `null`); `quant`; `downloaded`; `fits` (the memory estimate's verdict, S-12); `estimate` (the whole answer `POST /admin/estimate-memory` would give for this model with this request's settings, S-12); `would_unload`; `busy`. The header fields, `fits` and `estimate` are `null` when the file is not on disk.
**What a load would do to the other models:** nothing when the model is already loaded. Otherwise the steps a load takes to make room (S-10: `[local] max_loaded_models`, `[local] co_residency`, `keep_loaded`, `allow_partial_fit` and the memory check; candidates are other loaded models that are ready and answering nothing, least recently used first, never one in its own load or unload, never the default embedding model), worked out and not done: `would_unload` lists the models it would unload (by the names the model lists show), and `busy` is `true` when a load now would be refused because no candidate is left under `max_loaded_models` (S-10's 503 `model_busy`).
**Inputs.** As S-9.20.
**Outputs.** As above.
**Errors.** As S-9.20.
**Related.** S-9.9, S-9.16, S-9.19, S-9.20, S-10, S-12, S-15.

### S-9.22 A bare repo entry in the model list

**Status:** planned, not yet built
**What it does.** When the preferred quant (S-9.14) of a Hugging Face repo's local models (those named `org/repo:QUANT`, S-9.8) is in `GET /v1/models`, the list also has an entry `org/repo`: a copy of that quant's entry, with the quant in `quant`. Programs that pick a model from the list then see the repo's plain name, and it is accepted in requests from every caller, as public names are (step 4 of S-9.10). The `org/repo:QUANT` entries stay, and one entry per name still holds (S-9.4).
**Inputs.** The listed models.
**Outputs.** The extra entries.
**Errors.** None of its own.
**Related.** S-9.1, S-9.4, S-9.8, S-9.10, S-9.14.

### S-9.23 LM Studio's `publisher/model` names in the model list

**Status:** planned, not yet built
**What it does.** A model file in LM Studio's folders (S-19) that sits in a `<publisher>/<model>/` folder is listed in `GET /v1/models` under `<publisher>/<model>` (the folder's preferred quant, S-9.14) and under `<publisher>/<model>:<quant>` for each quant the folder holds, instead of its file's name, and those names are accepted in requests from every caller, as public names are (step 4 of S-9.10). One entry per name still holds (S-9.4).
**Inputs.** The models found in LM Studio's folders.
**Outputs.** Their names in the lists.
**Errors.** None of its own.
**Related.** S-9.4, S-9.9, S-9.10, S-9.13, S-9.14, S-19.

## 10. Loading and unloading models

This section covers how local models are loaded and unloaded while the Gateway runs: the states a model goes through, the load and unload routes (which take effect at once and are not settings), loading the model a request names, how many models may be loaded and which one gives way, several models side by side, idle unload with its saved conversations, load progress, and the contract's status route with the fields beside it. The start-up models of a profile load as S-1.2 and S-1.3 say, by the same steps as any load here; starting, watching and stopping the model server itself is section 1's. Load settings and model server options are section 11's, memory estimates and fitting 12's, and downloads 18's.

### S-10.1 A local model's states

**Status:** built and tested with a real model
**What it does.** Each local model is in one state at a time:

| State | Meaning |
|---|---|
| `unloaded` | The starting state; also after an unload, after being unloaded to make room or for idleness, after a cancelled or abandoned load (S-1.19), and after a load refused for lack of room |
| `downloading` | A model whose `source` is a Hugging Face model, while its files are fetched (S-18) |
| `loading` | Its load has begun: from the moment room is being made, through the model server's start, until it is ready |
| `ready` | Its model server answered its health check (S-1.10) and any saved conversations were restored (S-10.19) |
| `failed` | Its last load failed (`error` holds the message, S-1.10, S-1.11), or its model server died while ready (S-1.18) |

A new load clears `failed`. Only `ready` models are listed in `/v1/models` (S-9.1). These states are the ones shown by `GET /admin/status` (S-10.25), `GET /admin/library` (S-9.7), `/health` (S-4.15) and `GET /models` (S-4.13).
**Inputs.** None.
**Outputs.** The model's state.
**Errors.** None of its own.
**Related.** S-1.10, S-1.11, S-1.18, S-1.19, S-4.13, S-4.15, S-9.1, S-9.7, S-10.25, S-18.

### S-10.2 Loading the model a request names: `[local] load_on_request`

**Status:** built and tested with a real model
**What it does.** With `[local] load_on_request = true`, a request on a model route (section 4; embeddings, section 15) that names a local model that is not `ready` loads it first and is then served; it waits meanwhile (a streamed request gets S-8.2's early stream with keep-alives). The first request pays the load time, which counts against its first-word limit (S-8.5). The load uses the model's load settings in effect (S-10.6) and counts as asking to keep the other models (`keep_loaded: true`, `allow_partial_fit: false`, S-10.12). A request whose checks fail (S-5.1) loads nothing. A model whose load the start-up profile started and that is still loading is answered as S-10.3 says. The default is `false`, so a request never loads a model by itself unless the owner turns this on; the load routes (S-10.5) and the start-up profile (S-1.2) load models whatever this setting says. A model that was `ready` and whose model server died is started again by the next request either way (S-1.17).
**Inputs.** `[local] load_on_request` (`true` or `false`, default `false`; takes effect from the next request, S-2.23); the request's model (S-4.1, S-9.10).
**Outputs.** The request's normal answer, after the load.
**Errors.** As any load (S-10.28). With the setting off: S-10.3.
**Related.** S-1.2, S-1.17, S-2.23, S-4.1, S-5.1, S-8.2, S-8.5, S-9.10, S-10.3, S-10.4, S-10.6, S-10.12, S-10.28.

### S-10.3 A request naming a known model that is not ready

**Status:** planned, not yet built
**What it does.** A request on a model route naming a local model the Gateway knows (S-9.10) that is not `ready` is answered at once, before any stream starts, without loading, unloading or starting anything, in these cases:
- the model is `loading` or `downloading` in a load the start-up profile started (S-1.2), whatever `load_on_request` says: 503 `model_loading` (or `model_provisioning` while it downloads, S-18), as the contract says for a configured model still starting (C-2.3, C-11.3);
- `[local] load_on_request` is `false` and the model is `loading` because of a load route: 503 `model_loading`; `downloading`: `model_provisioning` (S-18);
- `[local] load_on_request` is `false` and the model is `unloaded` or `failed` (other than a ready model whose server died, which S-1.17 starts again): 503 `model_not_loaded`.
With `load_on_request` true, a model `loading` or `downloading` because of a load route or another request is waited for (S-10.4). The Harness client reads 503 as "overloaded" and may try again later (C-4.4). An unknown name is still 404 `model_not_found` (S-9.15).
**Inputs.** The request's model; its state; `[local] load_on_request`; what started its load.
**Outputs.** The refusal.
**Errors.** `model_loading`: 503, type `server_error`, `Retry-After: 5`, `model is loading: <name>`. `model_not_loaded`: 503, type `server_error`, `Retry-After: 5`, ``The model `<name>` is not loaded, and loading the model a request names is turned off ([local] load_on_request). Load it first with POST /admin/load-model, or turn load_on_request on.``, where `<name>` is the name the request used. `model_provisioning`: S-18.
**Related.** C-2.3, C-4.4, C-11.2, C-11.3, S-1.2, S-1.17, S-4.19, S-9.10, S-9.15, S-10.2, S-10.4, S-10.28, S-18.

### S-10.4 Loads of one model never overlap

**Status:** built, tested with the fake server only
**What it does.** At most one load of a model runs at a time. Requests that need a model whose load is already running wait for that load and then use its result; a load route call for the same model also waits for it, and an unload cancels it (S-10.9). If that load fails, each waiting request in turn tries a fresh load of its own. Requests waiting for a load count as requests in progress on that model (S-10.10). When the request that drove a load goes away, S-1.19 applies.
**Inputs.** Concurrent requests and calls naming one model.
**Outputs.** One shared load.
**Errors.** Each waiting request gets the shared load's error or, after a fresh load of its own, that load's error.
**Related.** S-1.19, S-10.2, S-10.5, S-10.9, S-10.10.

### S-10.5 The load route: `POST /admin/load-model`

**Status:** built and tested with a real model
**What it does.** Loads a local model now. In order: the body is checked; the model is found (names as S-9.11 says); its load settings are checked (S-11), as are a chat template given as text (S-11) and the graphics cards asked for (S-12), so a refused load leaves every running model untouched; the call waits for a load of the same model in progress (S-10.4); if the model is already `ready`, it is left as it is unless it must be started again (S-10.7); otherwise room is made (S-10.11, S-10.12), its files are downloaded if needed (S-18), its model server is started (S-1.7) and waited for (S-1.10, S-1.11), and any saved conversations are restored (S-10.19). A model whose model server died is started again (S-1.17). Only key and sign-in cookie holders may call it (S-3.6); it is reachable from other computers with the key (S-3.4). `POST /models/load` does the same with its own answer shape (S-4.13).
**Inputs.** A JSON object: `model` (required, a string); the load settings of S-11 for this load; `reload`, `keep_loaded` and `allow_partial_fit` (each `true` or `false`, default `false`; S-10.7, S-10.12). Other fields are ignored.
**Outputs.** 200 `{"status": "loaded", "model": "<name>", "evicted": [<name>, ...], "recommended_sampling": {...}, ...}`: `model` is the model's name (a location shown to key holders as its location code, S-3.9); `evicted` lists the models unloaded to make room for it, by the names `would_unload` gives (S-9.21), `[]` when none or when the model was already loaded; `recommended_sampling` is as S-6.11 says; and the rest is the load report of S-10.25 (`context`, `max_context` and the fields sections 11 to 13 and 15 add).
**Errors.** Body not JSON or not an object, or `model` missing or not a string: 400 `malformed_request`, ``expected {"model": "<name>"}: <detail>``. `reload`, `keep_loaded` or `allow_partial_fit` not `true` or `false`: 400 `malformed_request`, `` `<field>` must be true or false``. No such model: 404 `model_not_found`. An online model: 400 `model_not_local`, `` `<name>` is an online model; there is nothing to load or unload``. The load's own failures: S-10.28. A keyless request: 401 (S-3.2).
**Related.** S-1.7, S-1.10, S-1.11, S-1.17, S-3.2, S-3.4, S-3.6, S-3.9, S-4.13, S-6.11, S-9.11, S-9.21, S-10.4, S-10.6, S-10.7, S-10.11, S-10.12, S-10.19, S-10.25, S-10.28, S-11, S-12, S-18.

### S-10.6 Load settings a load route call leaves behind

**Status:** built, tested with the fake server only
**What it does.** A model's load settings come, later winning, from its `[[local_model]]` entry (S-2.26, S-11) and then from the last load route call that gave any load settings for it. A call that gives any of them replaces all of the last call's (settings it leaves out are no longer set by a call). Only a call that succeeded counts: when a call fails or is refused for any reason (refused settings or template, the model answering, no room, a failed start, a cancelled load), the model's remembered settings go back to what they were before that call. A failure after the running model was stopped (to start it again with the new settings, or to make room) leaves it stopped; the next load, by a request or a call, starts it with the earlier settings. Remembered settings are forgotten when the Gateway stops and are never written to `gateway.toml` (S-2.1). Loads started by requests and by the start-up profile use the settings in effect and remember nothing new.
**Inputs.** The entry; load route calls.
**Outputs.** The settings each load uses; `load_settings` in the model's details (S-9.17).
**Errors.** None of its own.
**Related.** S-2.1, S-2.26, S-9.17, S-10.5, S-10.7, S-11.

### S-10.7 Starting a loaded model again, and `reload_required`

**Status:** built, tested with the fake server only
**What it does.** A model is loaded with the settings in effect at that moment. `reload_required` is true while its model server runs with load settings (S-11), cards (S-12) or a chat template other than those it would start with now (because its entry was changed by an apply, S-2.9, or by S-10.6); it is shown in `GET /admin/status` (S-10.25) and `GET /admin/library` (S-9.7), and is false for a model that is not running. A running model keeps its settings until it is loaded again. On the load route, a `ready` model whose settings for this call differ from those it runs with is unloaded (as an unload without `force`, S-10.8) and loaded again with them; with `reload: true` it is started again even when they are the same; otherwise it is left running and the call answers at once. A model answering a request is never stopped this way.
**Inputs.** The settings in effect; the running model's settings; `reload`.
**Outputs.** `reload_required`; a fresh model server when needed.
**Errors.** The model is answering: 409 `model_busy` (S-10.28), and nothing is stopped or remembered (S-10.6).
**Related.** S-2.9, S-9.7, S-10.5, S-10.6, S-10.8, S-10.25, S-10.28, S-11, S-12.

### S-10.8 The unload route: `POST /admin/unload-model`

**Status:** built, tested with the fake server only
**What it does.** Unloads a local model, or cancels its load in progress (S-10.9). Without `force`, it is refused while the model has any request in progress (S-10.10). Otherwise its model server is stopped (S-1.20, S-1.21) and its state becomes `unloaded`. With `force`, replies in progress are cut off: a streamed reply gets S-8.7's `model_unloaded` event and ends, a plain reply's body ends early, and requests waiting in its line or for its load are stopped with S-8.21's answer. Unloading a model that is not loaded succeeds. Every unload through this route or `POST /models/unload`, whether or not the model was running, deletes the kept saved conversations (S-10.20). Only key and sign-in cookie holders may call it (S-3.6); it is reachable from other computers with the key (S-3.4). `POST /models/unload` does the same with its own answer shape (S-4.13). The default embedding model can also be unloaded through its own route (S-15).
**Inputs.** A JSON object: `model` (required, a string, named as S-9.11 says); `force` (`true` or `false`, default `false`).
**Outputs.** 200 `{"status": "unloaded", "model": "<name>", "was_loaded": <true when a running model server was stopped>}`; `model` as in S-10.5.
**Errors.** The model has requests in progress and no `force`: 409 `model_busy`, `` `<name>` is answering <n> request(s); wait, or unload with force``. Body, name and online-model errors as S-10.5. A keyless request: 401 (S-3.2).
**Related.** S-1.20, S-1.21, S-3.2, S-3.4, S-3.6, S-4.13, S-8.7, S-8.21, S-9.11, S-10.5, S-10.9, S-10.10, S-10.20, S-10.28, S-15.

### S-10.9 An unload cancels a load in progress

**Status:** built, tested with the fake server only
**What it does.** An unload (the route, `POST /models/unload`, or an apply that removes the model's entry, S-10.27) of a model whose load is running asks that load to stop and waits for it to end; loads watch for this, so it ends promptly, whether the model is downloading (S-18) or its model server is starting (the half-started model server is stopped). The model's state becomes `unloaded`. The request or call that was driving the cancelled load gets `load_cancelled` (S-10.28); requests waiting on that load (S-10.4) start a fresh one, by the usual rules. A download cancelled this way keeps its partial file for the next time (S-18).
**Inputs.** An unload during a load.
**Outputs.** The load stopped; the model `unloaded`.
**Errors.** The driver of the load: 503 `load_cancelled`, `model "<name>": loading was cancelled`.
**Related.** S-1.19, S-10.4, S-10.8, S-10.27, S-10.28, S-18.

### S-10.10 What counts as a request in progress

**Status:** built, tested with the fake server only
**What it does.** A model with a request in progress is never unloaded for idleness (S-10.14), never chosen to make room (S-10.11, S-10.12), never unloaded by an unload without `force` (S-10.8), and never started again with other settings (S-10.7). A request counts as in progress on its model from the moment its model is chosen (before it waits for a load) until its reply's last byte has been sent or dropped. This covers: requests waiting for the model's load (S-10.4); requests waiting in its line or holding a slot (S-8.11, S-8.12); the routes that take no slot (token counting, `/tokenize`, `/detokenize`, `/props`; S-4.2, S-4.5); an embeddings request from its first answer to its last shortened retry (S-15); and a request asking for several answers, which counts once from its first answer until its combined reply is built (S-5.30). The count is shown as `in_progress` in `GET /admin/status` (S-10.25). A model's last-used time, which idle unload and making room read, is updated when a request for it starts, when it ends, and when a load of it completes.
**Inputs.** Requests.
**Outputs.** The in-progress count; the last-used time.
**Errors.** None of its own.
**Related.** S-4.2, S-4.5, S-5.30, S-8.11, S-8.12, S-10.4, S-10.7, S-10.8, S-10.11, S-10.12, S-10.14, S-10.25, S-15.

### S-10.11 Making room: `[local] max_loaded_models`

**Status:** built and tested with a real model
**What it does.** Before any load (by a request, a load route or the start-up profile), the Gateway decides whether there is room, one decision at a time across all models. The models that occupy room are the other local models whose state is `ready`, `loading` or `downloading`; a `failed` model, one whose model server died (S-1.18) and the default embedding model (S-10.13) do not. While `[local] max_loaded_models` is above 0 and that many models occupy room, the least recently used candidate (S-10.10) is unloaded (as an unload without `force`) and the count is taken again. Candidates are the other local models that are `ready`, have no request in progress, are not in their own load or unload at that moment, and are not the default embedding model. When no candidate is left, the load is refused and the model's state goes back to `unloaded`. `max_loaded_models = 0` means no limit; with the default of 1, loading a model replaces the one loaded before. Then S-10.12 applies. The models unloaded are listed in the load route's `evicted` (S-10.5); `POST /admin/validate-model` works out the same steps without doing them (S-9.21).
**Inputs.** `[local] max_loaded_models` (a whole number, default 1, 0 = no limit; takes effect from the next load; S-2.23); the models' states, requests in progress and last-used times.
**Outputs.** Models unloaded to make room.
**Errors.** No candidate: 503 `model_busy` with `Retry-After: 5`, ``cannot load `<name>`: <max> model(s) may be loaded at once and all are busy; try again shortly`` (S-10.28).
**Related.** S-1.18, S-2.23, S-9.21, S-10.5, S-10.10, S-10.12, S-10.13, S-10.28.

### S-10.12 Several models side by side: `[local] co_residency`

**Status:** built and tested with a real model
**What it does.** After S-10.11's count, `[local] co_residency` decides whether a load keeps the other loaded models, and how graphics memory limits that:
1. `off`: nothing more; `max_loaded_models` alone decides.
2. `fit` or `always`, and the load does not ask to keep the others (`keep_loaded` false): every candidate (S-10.11) is unloaded, least recently used first. Done.
3. `allow_partial_fit` true: done.
4. The shortfall: what the new model needs on the graphics card at its smallest planned size (its set context, else the smaller of 8,192 and its own context, with its slots and memory settings), against the memory free next to the models already loaded, both as S-12 works them out. When that cannot be measured (layers set by hand, no card found, a model not on disk yet, an unreadable header), or the need fits: done.
5. `always`: the load is refused, nothing is unloaded, and the model's state goes back to `unloaded`.
6. `fit`: candidates are unloaded, least recently used first, each adding the card memory it had planned to hold (0 when unknown) to what is free, until the need fits; when no candidate is left, the load goes ahead and is fitted as S-12 says (usually spread between the card and the computer's memory).
Loads started by a request or by the start-up profile count as `keep_loaded: true`, `allow_partial_fit: false`, so in `fit` and `always` asking for a second model does not throw out the first. A model answering a request is never unloaded. `max_loaded_models` still applies first in every mode; with 0, memory is the only limit.
**Inputs.** `[local] co_residency` (`off`, `fit` or `always`, default `off`; takes effect from the next load; S-2.23); the load's `keep_loaded` and `allow_partial_fit` (S-10.5); S-12's estimate and free memory.
**Outputs.** Models kept or unloaded; those unloaded listed in `evicted` (S-10.5).
**Errors.** `always` and no room: `co_residency_refused` (409 on the load route and on validate, S-9.20; 503 with `Retry-After: 5` on a request that loads; S-10.28), ``This model needs about <N> GB of graphics memory and <M> GB is free next to the models already loaded. Unload one of them, lower the context length, set local.co_residency to fit or off, or load it with allow_partial_fit.`` (GB = 10⁹ bytes, one decimal).
**Related.** S-2.23, S-9.20, S-9.21, S-10.5, S-10.11, S-10.28, S-12.

### S-10.13 The default embedding model does not push other models out

**Status:** built, tested with the fake server only
**What it does.** The default embedding model, which the Gateway adds when embeddings are first needed (S-15), is a helper beside the other models, never in their place: it does not count toward `max_loaded_models`, so loading it never unloads another model in any `co_residency` mode and it is never refused for lack of room; loading another model never unloads it to make room, and `POST /admin/validate-model` never names it in `would_unload` (S-9.21). It is still unloaded for idleness (S-10.14), by its own unload route (S-15), by the unload route (S-10.8), and at shutdown (S-1.24). It always runs with fixed layers (S-15), so the planning of other models does not count it among the models holding card memory; its memory is seen only through the card's live free-memory reading (S-12). Requests arriving together on its first use all get the same helper. A configured `[[local_model]]` that answers embeddings is an ordinary model.
**Inputs.** The embedding model setting (S-15).
**Outputs.** The helper beside the loaded models.
**Errors.** A request still holding a helper that a setting change has just replaced, and that would need to start it again: 503 `model_busy`, `` `<name>` was just removed or replaced; try again``.
**Related.** S-1.24, S-9.21, S-10.8, S-10.11, S-10.12, S-10.14, S-12, S-15.

### S-10.14 Idle unload

**Status:** built and tested with a real model
**What it does.** The Gateway checks at least every 15 seconds (every half of the idle time, when that is shorter) and unloads every local model that is `ready`, has no request in progress (S-10.10), and has not been used for at least the idle time that applies (S-10.15), unless S-10.16 or S-10.17 spares it. The unload is an ordinary one without `force`, so it never cuts off a reply or a waiting request. Before it, conversations are saved as S-10.18 says. The log says `unloaded after <N> s idle` with the model's name. The default embedding model is unloaded the same way. While the idle time that applies is 0, nothing is unloaded for idleness and the check reads the settings again every second.
**Inputs.** The idle time that applies; each model's state, requests in progress and last-used time.
**Outputs.** Idle models unloaded.
**Errors.** None.
**Related.** S-10.10, S-10.15 to S-10.18.

### S-10.15 When idle unload applies, and its limits

**Status:** built, tested with the fake server only
**What it does.** The idle time that applies is 0 (no idle unload) while `[local] pin_in_memory` is true or `[local] load_on_request` is false; otherwise it is `[local] idle_unload_seconds`. So idle unload, with its saved conversations, goes with loading the model a request names: with the defaults, nothing is unloaded for idleness. A changed value takes effect at apply (S-2.9), from the next check.
**Inputs.** `[local] idle_unload_seconds` (whole seconds, default 0 = never; S-2.23), `[local] load_on_request`, `[local] pin_in_memory`.
**Outputs.** The idle time that applies.
**Errors.** `idle_unload_seconds` not a whole number of 0 or more, or from 1 to 59: `local.idle_unload_seconds must be 0 (off) or at least 60`, a problem of S-2.4 (start-up stops, or the staged edit is refused).
**Related.** S-2.4, S-2.9, S-2.23, S-10.14, S-10.17.

### S-10.16 Idle unload only for models a request loaded: `[local] idle_unload_requested_only`

**Status:** built, tested with the fake server only
**What it does.** With `[local] idle_unload_requested_only = true`, idle unload leaves alone the models the owner loaded: by `POST /admin/load-model`, `POST /models/load` or the start-up profile. Only models a request loaded (S-10.2) are unloaded for idleness. Which kind of load loaded a model is set at each load; a model started again after its model server died (S-1.17) counts as loaded by whatever started it again.
**Inputs.** `[local] idle_unload_requested_only` (`true` or `false`, default `false`; takes effect at apply; S-2.23); what loaded each model.
**Outputs.** Owner-loaded models kept.
**Errors.** None.
**Related.** S-1.2, S-1.17, S-2.23, S-10.2, S-10.5, S-10.14.

### S-10.17 `[local] pin_in_memory`: never unloaded for idleness

**Status:** built, tested with the fake server only
**What it does.** With `[local] pin_in_memory = true`, no model is unloaded for idleness (the idle time that applies is 0, S-10.15). Pinned models are still unloaded to make room for another model (S-10.11, S-10.12) and by the unload routes. How the setting asks the model server to keep a model in the computer's memory is section 11's. Turning it on deletes no kept saved conversations (S-10.20).
**Inputs.** `[local] pin_in_memory` (`true` or `false`, default `false`; takes effect from the next load, S-2.23).
**Outputs.** No idle unload.
**Errors.** None.
**Related.** S-2.23, S-10.11, S-10.12, S-10.15, S-10.20, S-11.

### S-10.18 Saving conversations before an idle unload

**Status:** built and tested with a real model
**What it does.** With `[local] idle_unload_save_slots = true` (the default), a model about to be unloaded for idleness first saves its conversations, so that its next load can pick them up without reading each conversation again (S-10.19).
- **Not saved** when its model server was started without a save folder (S-11), when its prompt cache is off (`--no-cache-prompt` after any `--cache-prompt` in its command line), when its model file's header has a sliding-window size and `--swa-full` is not in its command line, or when S-10.21's checks fail. The model is then unloaded without saving.
- **Saving:** the slots its model server lists at `GET /slots` (slot 0 if that fails), in that order, each with `POST /slots/<id>?action=save` and `{"filename": "resume-<8 random hexadecimal digits>-slot<id>.bin"}`, with the model server's key and a 30-second limit. Before each slot, if a request for the model has arrived or the model has been used since the check, saving stops. A slot answering 200 with a JSON object whose `n_saved` is above 0 is kept and its file's size counted; once the total passes the limit (S-10.21), saving stops. Any other answer (another status, a body that is not a JSON object, `n_saved` 0) deletes that slot's file and goes on to the next slot. No answer (the connection lost, or 30 seconds) deletes that slot's file and stops saving. If the total is over the limit, every file of this save is deleted and nothing is kept.
- **After saving:** the model is unloaded only if no request for it is in progress, it is still idle for the idle time, idle unload still applies (S-10.15), and S-10.16 does not spare it now; otherwise the save is deleted and the model stays loaded. If keeping was turned off meanwhile, the save is deleted and the model is unloaded.
- **Kept with the save:** the model file's path, size and modification time; the model server program's path and modification time; and its command line with the port left out.
The files are in `<home>/.runvil/runtime/llama-slots`, the folder the model server is told to save into (S-11). They hold the conversation itself. Leftover `resume-*.bin` files there are deleted at start-up (step 6 of S-1.1): saved conversations do not survive a restart.
**Inputs.** `[local] idle_unload_save_slots` (`true` or `false`, default `true`; takes effect at apply; S-2.23); the model server's slots and command line.
**Outputs.** One kept save (S-10.20).
**Errors.** None reported to callers; a failed save leaves no files behind and is logged.
**Related.** S-1.1, S-2.23, S-10.14 to S-10.16, S-10.19 to S-10.21, S-11.

### S-10.19 Restoring saved conversations at the next load

**Status:** built and tested with a real model
**What it does.** At every load of a model (by a request, a load route, the start-up profile, or a restart after its model server died), once its model server is ready and before the model is marked `ready` (so before any request reaches it), the kept save (S-10.20) is taken. When it belongs to this model and the model file (path, size, modification time), the program (path, modification time), the command line (the port aside) and the save folder are all unchanged, each saved slot is restored with `POST /slots/<id>?action=restore` and `{"filename": "<its file>"}` (failures are only logged). Restored or not, its files are then deleted. A save that belongs to another model is deleted too. The default embedding model's load takes only a save of its own.
**Inputs.** The kept save; the model being loaded.
**Outputs.** Conversations restored; the save's files deleted.
**Errors.** None reported to callers.
**Related.** S-1.17, S-10.18, S-10.20.

### S-10.20 One kept save, and when it is deleted

**Status:** built, tested with the fake server only
**What it does.** The Gateway keeps at most one saved set of conversations at a time: a save kept at an idle unload replaces (and deletes) any earlier one, whichever model it belongs to. The kept save is deleted:
- at any model's load (S-10.19);
- by every unload through the unload routes (S-10.8), whether or not the model was running and whichever model the save belongs to, so a deliberate unload is not undone by the next request;
- after an apply (S-2.9) that changes `[local] idle_unload_save_slots`, `idle_unload_seconds` or `load_on_request`, when afterwards keeping is off, `idle_unload_seconds` is 0 or `load_on_request` is false. `pin_in_memory` does not count here and deletes nothing.
There is no age limit, and a model whose entry is removed keeps its save until the next load or unload deletes it.
**Inputs.** Loads, unloads, applies.
**Outputs.** The kept save, or none.
**Errors.** None.
**Related.** S-2.9, S-10.8, S-10.17 to S-10.19, S-10.27.

### S-10.21 Size and disk checks before saving

**Status:** built, tested with the fake server only
**What it does.** Before any slot is saved (S-10.18), the size of the model's conversation memory is estimated from its model file's header, by S-12's estimate, for the context its model server was started with (its `-c`, else the context it reports), the number of slots it lists, its memory formats, flash attention, micro-batch size and whether its slots share one pool. Nothing is saved, and the model is unloaded as usual, when the estimate is above the limit, or when the drive holding the save folder has less free space than the estimate plus 1 GiB (the limit plus 1 GiB when the estimate is unknown). When the free space cannot be read, the save goes ahead. The limit is 10 GiB (10,737,418,240 bytes), or the value of the environment variable `RUNVIL_SLOT_SAVE_MAX_BYTES` when it is a positive whole number; it also bounds the files actually written (S-10.18).
**Inputs.** The model's header and its model server's settings; free disk space; `RUNVIL_SLOT_SAVE_MAX_BYTES`.
**Outputs.** Saving allowed or not; a log line when not.
**Errors.** None reported to callers.
**Related.** S-10.18, S-12.

### S-10.22 Load progress: `GET /admin/load-progress`

**Status:** built, tested with the fake server only
**What it does.** Reports one local model's load progress, for a page that polls it.
- At the start of each load, `bytes_loaded` is set to 0 and `bytes_total` to the model file's size (for a split model named `<prefix>-00001-of-<NNNNN>.gguf`, the sum of all its parts in the same folder), plus its vision part's size; files that cannot be read count as 0.
- While the model server starts, `bytes_loaded` is its highest resident memory seen so far (S-1.11); it can exceed `bytes_total`. When the model becomes `ready`, `bytes_loaded` is set to `bytes_total`. While the model downloads, both numbers are the download's (S-18).
- The numbers are not reset by an unload (only by an abandoned load, S-1.19), so a model that was once loaded shows `fraction` 1.0 after it is unloaded.
Only key and sign-in cookie holders may call it (S-3.6).
**Inputs.** Query parameter `model`, named as for `GET /admin/status?model=` (S-9.11). It may be left out when exactly one local model is known, or exactly one model of any kind.
**Outputs.** 200 `{"model": "<name>", "phase": "<state, S-10.1>", "bytes_loaded": <n>, "bytes_total": <n>, "fraction": <number or null>, "error": <the last failure's message or null>}`. `fraction` is 1.0 when `ready`; otherwise the smaller of `bytes_loaded ÷ bytes_total` and 1.0 when `bytes_total` is above 0, else `null`. `model` and `error` hide paths from key holders as S-3.9 and S-3.10 say.
**Errors.** `model` left out with several models known: 400 `malformed_request`, `` `model` is required when more than one model is configured``. No such model: 404 `model_not_found`. An online model: 400 `model_not_local`, `` `<name>` is an online model; this route is only for local models``. A keyless request: 401 (S-3.2).
**Related.** S-1.11, S-1.19, S-3.2, S-3.6, S-3.9, S-3.10, S-9.11, S-10.1, S-18.

### S-10.23 Loads in the progress stream

**Status:** planned, not yet built
**What it does.** Loads feed the contract's progress summary (`{busy, text}`, C-7.4), which `GET /admin/status` (`progress`), `GET /admin/progress`, Workshop's status bar and the tray's status line show (C-3.9). While a local model is `loading`, the summary is busy with the text `Starting <name>`, or `Starting <name> <p>%` while its load fraction (S-10.22) is known and below 1, where `<name>` is its public name (S-9.9) and `<p>` the whole percent, rounded down; the text changes when `<p>` does. When several things run at once (loads, downloads with their own text, S-18, and applying settings, S-2.9), the text is that of the one that started last; when the last one ends, `busy` is false and `text` is `""`. The start-up profile's loads show the same way (S-1.2). The text never holds a path or a key.
**Inputs.** Loads in progress and their fractions.
**Outputs.** Progress events (C-7.4).
**Errors.** None.
**Related.** C-3.9, C-7.2, C-7.4, S-1.2, S-2.9, S-9.9, S-10.22, S-18.

### S-10.24 Status: `GET /admin/status`

**Status:** planned, not yet built
**What it does.** Answers the contract's status object (C-7.2) with the existing Gateway's fields, and fields beside them for the Settings page (callers ignore fields they do not know, C-16.2). Reachable from any admitted peer with the key or the sign-in cookie (C-7.2, S-3.6). With `?model=<name>` (named as S-9.11 says; a location code is taken back, S-3.11) it answers that local model's entry alone (S-10.25), whatever its state.
**Inputs.** Optional query parameter `model`.
**Outputs.** 200 with:
- `profile`: the running profile's name, or `null` (C-7.2, C-12.2);
- `progress`: the progress summary `{busy, text}` (C-7.4, S-10.23);
- `models`: the `id`s `GET /v1/models` lists now, in its order (S-9.1);
- `loading_models`: the public names (S-9.9) of the local models whose state is `loading` or `downloading`, whatever started the load;
- `config_generation`: a text that changes at every start of the Gateway;
- `supervised`: `false` (the Gateway is restarted only by the owner, S-2.9);
- `model_allowlist`: the running profile's `models` list, or `null` with no profile; it does not limit which models may be loaded (S-10.26);
- `local_children`: how many model servers are running now, helpers included;
- `vram_gb`: the graphics-card memory planned by the running local models (S-12), in GB (10⁹ bytes), 0 when none;
- `queue`: the command queue's running and waiting commands (`active` with `name` and `started_at`, `pending` with `name` and `queued_at`; S-18);
- `endpoints`: one entry per capability route, `{"path", "name", "ready", "provisioning"}`, for `/v1/chat/completions` (`Chat completions`), `/v1/embeddings` (`Embeddings`) and `/v1/rerank` (`Rerank`), plus live transcription when it is built in (C-9): `ready` is whether `GET /v1/models` lists a model of that kind now, `provisioning` whether a model of that kind is downloading or loading;
- `speech`: the state of live transcription, in the existing Gateway's shape (C-9);
- `version`: S-4.14;
- `local_models`: the entries of S-10.25, for each `[[local_model]]` entry in the file's order, then for each other local model whose state is not `unloaded`;
- `loaded`: the names of the local models whose state is `ready`;
- `max_loaded_models` and `co_residency`: the values in effect (S-10.11, S-10.12).
Names that are locations are shown to key holders as location codes, and paths in error texts are replaced (S-3.9, S-3.10).
**Errors.** With `model`: no such model: 404 `model_not_found`; an online model: 400 `model_not_local`, `` `<name>` is an online model; there is nothing to load or unload``. A keyless request: 401 (S-3.2).
**Related.** C-3.9, C-7.2, C-7.4, C-9, C-12.2, C-16.2, S-2.9, S-3.2, S-3.6, S-3.9 to S-3.11, S-4.14, S-9.1, S-9.9, S-9.11, S-10.11, S-10.12, S-10.23, S-10.25, S-10.26, S-12, S-18.

### S-10.25 Each local model's entry in `/admin/status`

**Status:** built, tested with the fake server only
**What it does.** Each entry in `local_models` (S-10.24), and the answer to `GET /admin/status?model=`, describes one local model.
**Inputs.** None.
**Outputs.** An object with:

| Field | Value |
|---|---|
| `name` | The model's name (S-9.8; a location shown to key holders as its code, S-3.9) |
| `state` | S-10.1 |
| `error` | The last failure's message, or `null` |
| `loaded` | Its model server is running and it is `ready` |
| `pid` | Its model server's process id, or `null` |
| `in_progress` | Requests in progress on it (S-10.10) |
| `idle_seconds` | Whole seconds since it was last used (S-10.10) |
| `restarts` | How many times its model server was started again after dying (S-1.17) |
| `bytes_loaded`, `bytes_total` | S-10.22 |
| `slots`, `running`, `waiting` | S-8.16 |
| `reload_required` | S-10.7 |
| `recommended_sampling` | S-6.11 |
| `context` | The context size its model server runs with, as it reported at load, else the size passed at its start; `null` when not running |
| `max_context` | The largest context that fits on the graphics card, from the load's plan (S-12); `null` without a plan |

and the further load report fields that sections 11 to 13 and 15 define (how the load was fitted and any warning, the cards used, experts kept in the computer's memory: S-12.37; helper-model decoding: S-15.24; the processor fallback: S-13.40), each `null` (or empty) while the model is not running. The load route's answer carries the same load report (S-10.5), and so does the model's row in `GET /admin/library` while it is loaded (S-9.7). A model server's port is never shown: model servers are known only to the Gateway (S-1.7).
**Errors.** None of its own.
**Related.** S-1.7, S-1.17, S-3.9, S-6.11, S-8.16, S-9.7, S-9.8, S-10.1, S-10.5, S-10.7, S-10.10, S-10.22, S-10.24, S-11 to S-13, S-15.

### S-10.26 Profiles and switching them while models run

**Status:** planned, not yet built
**What it does.** A profile is the set of models loaded at start-up (S-1.2); it does not limit what runs afterwards. While the Gateway runs, any local model may be loaded or unloaded (S-10.2, S-10.5, S-10.8), whether or not the running profile names it, and doing so changes neither the profile, the saved selection nor `gateway.toml`. Switching profiles (`POST /admin/switch-profile`, C-7.3) saves the selection and answers `restart_required` as the contract says, and loads or unloads nothing at once: the running models stay as they are until the Gateway is restarted, and the new start loads only the chosen profile's models (S-1.2). Changes to the running profile's `models` list take effect at the next start (S-2.9).
**Inputs.** `POST /admin/switch-profile`; the profile selection (C-12.2).
**Outputs.** As C-7.3; no load or unload.
**Errors.** As C-7.3.
**Related.** C-7.1, C-7.3, C-12.2, S-1.2, S-2.9, S-10.2, S-10.5, S-10.8, S-10.24.

### S-10.27 A model whose entry is removed by an apply

**Status:** planned, not yet built
**What it does.** When an applied edit (S-2.9) removes a `[[local_model]]` entry, the model it named can no longer be loaded under that name (a model found on disk keeps its own name, S-9.8). If it is loaded, it is unloaded as soon as it has no request in progress, as an unload without `force`, so replies in progress finish. If it is loading, its load is cancelled (S-10.9). Its remembered load settings (S-10.6) are forgotten. A changed entry instead shows `reload_required` until its next load (S-10.7).
**Inputs.** An applied edit.
**Outputs.** The model unloaded once idle.
**Errors.** None reported to the apply.
**Related.** S-2.9, S-9.8, S-10.6, S-10.7, S-10.9, S-10.20.

### S-10.28 Statuses and codes of loads and unloads

**Status:** planned, not yet built
**What it does.** Every load failure and refusal uses the contract's envelope (C-11.1) with a code, and a status by S-4.19's rule (the contract's row where it has one; otherwise one the Harness client reads the same way as the condition, C-4.4), on the load and unload routes, `POST /models/load` and `POST /models/unload`, and every request that loads a model. After the failures marked "yes", the model's state is `failed`, with the message as its `error`; the others leave its earlier state, or `unloaded` when room was being made for it.

| Condition | Status | `type` | `code` | `failed` |
|---|---|---|---|---|
| Body not JSON or not an object, `model` missing or not a string, a flag not `true` or `false` | 400 | `invalid_request_error` | `malformed_request` | no |
| An online model | 400 | `invalid_request_error` | `model_not_local` | no |
| No such model | 404 | `invalid_request_error` | `model_not_found` | no |
| Load settings refused (S-11) | 400 | `invalid_request_error` | `invalid_load_settings` | no |
| A chat template given as text refused (S-11) | 400 | `invalid_request_error` | `invalid_chat_template` | no |
| Graphics cards refused (S-12) | 400 | `invalid_request_error` | `invalid_gpus` | no |
| The model's file is missing (S-1.7) | 400 | `invalid_request_error` | `model_file_missing` | yes |
| The model is answering: an unload without `force`, or starting it again with other settings (S-10.7, S-10.8) | 409 | `invalid_request_error` | `model_busy` | no |
| `co_residency = "always"` and no room (S-10.12), on the load and validate routes | 409 | `invalid_request_error` | `co_residency_refused` | no |
| The same, on a request that loads | 503, `Retry-After: 5` | `server_error` | `co_residency_refused` | no |
| No room: every model occupying room is busy (S-10.11) | 503, `Retry-After: 5` | `server_error` | `model_busy` | no |
| Not loaded, and loading on request is off (S-10.3) | 503, `Retry-After: 5` | `server_error` | `model_not_loaded` | no |
| Still loading, in a load the request does not wait for (S-10.3) | 503, `Retry-After: 5` | `server_error` | `model_loading` | no |
| Still downloading (S-10.3, S-18.34) | 503, `Retry-After: 5` | `server_error` | `model_provisioning` | no |
| The model's engine is not installed, or this computer can no longer run it (planned, S-22.14) | 409 | `invalid_request_error` | `engine_not_installed`, `engine_unsupported` | no |
| The model's source is one its engine cannot serve, or a full model has no engine (planned, S-22.14) | 400 | `invalid_request_error` | `engine_format_mismatch`, `engine_required` | no |
| The load was cancelled by an unload (S-10.9) | 503 | `server_error` | `load_cancelled` | no |
| The model server exited during the load, made no progress, was too slow, could not be started, no model server program was found, the download failed, or another error while loading (S-1.4, S-1.7, S-1.10, S-1.11, S-18) | 502 | `server_error` | `model_load_failed` | yes |

The messages are those of the entries named. On the Anthropic routes these come in Anthropic's shape (S-4.8); a streamed request whose early stream has already opened gets the error as S-8.2's event.
**Inputs.** None.
**Outputs.** None of its own.
**Errors.** As the table says.
**Related.** C-4.4, C-11.1, C-11.2, C-11.3, S-1.4, S-1.7, S-1.10, S-1.11, S-4.8, S-4.19, S-8.2, S-10.3, S-10.5, S-10.7 to S-10.12, S-11, S-12, S-18.

### S-10.29 Leaving every layer to llama.cpp: `gpu_layers = -1`

**Status:** planned, not yet built
**What it does.** A load (from its `[[local_model]]` entry or the load route) with `gpu_layers` set to -1 asks llama.cpp to place the model itself, with no help from the Gateway: the context set for the model is never shortened, the Gateway chooses no graphics card and makes no plan, and llama.cpp's own fitting decides what goes on the card. The load report then shows no plan (`max_context` and S-12's fitting fields are `null`). The other values of `gpu_layers` are section 11's.
**Inputs.** `gpu_layers = -1`.
**Outputs.** A model placed by llama.cpp alone.
**Errors.** As any load (S-10.28).
**Related.** S-10.25, S-10.28, S-11, S-12.

### S-10.30 A caller's own Hugging Face token on the load route

**Status:** planned, not yet built
**What it does.** When a call to `POST /admin/load-model` (or `POST /models/load`) must first download the model's files (S-18), the Hugging Face token sent in its `X-Runvil-HF-Token` header (surrounding spaces removed; when not empty) is used for that download in place of the token it would otherwise get (the Gateway's own with the sign-in cookie, none with the key; S-3.8, S-18.13). The header is never stored, logged or passed to a model server. A load whose files are already on the computer is not a download and ignores it.
**Inputs.** The `X-Runvil-HF-Token` header.
**Outputs.** The download made with that token.
**Errors.** A token Hugging Face refuses: as S-18 says.
**Related.** S-3.8, S-10.5, S-18.

## 11. Load settings and model server options

This section covers each local model's load settings: the keys of its `[[local_model]]` entry and the fields of the load route, their checks, and the options and environment they give the model server. It also covers asking the installed model server which options it knows, extra options and their checks, a chat template given at load and its check, the model server's start-up defaults, GPU layers per load, and the context size used when none is given. Memory estimates and automatic fitting are section 12's, helper models and adapters 15's, and picture and audio projector files 14's.

### S-11.1 The load settings and where they are set

**Status:** built, tested with the fake server only
**What it does.** A local model's load settings are keys of its `[[local_model]]` entry (S-2.26), changed by staging and applying an edit (S-2.7, S-2.9). Some of them may also be given in a call to `POST /admin/load-model` (S-10.5), with the same names; what a call gives is kept for the model's later loads as S-10.6 says. A changed setting takes effect at the model's next load; until then a running model shows `reload_required` (S-10.7).

| Key | Value | Left out | Load route | Described in |
|---|---|---|---|---|
| `context` | Context size in tokens, 1 to 1,048,576 | Picked by the Gateway | no | S-11.4 |
| `parallel` | Request slots, 1 to 64 | The model server's own number | no | S-11.5 |
| `gpu_layers` | `"auto"`, or a whole number from -1 to 2147483647 | `"auto"` | yes | S-11.6, S-11.7 |
| `flash_attention` | `true` or `false` | `true` | no | S-11.8 |
| `cache_type_k`, `cache_type_v` | Memory format of the conversation memory's keys and values | The model server's own (`f16`) | yes | S-11.8 |
| `n_batch` | Batch size, 1 to 65536 | The model server's own | yes | S-11.9 |
| `n_ubatch` | Micro-batch size, 1 to 65536 | The model server's own | yes | S-11.9 |
| `ctx_checkpoints` | Conversation checkpoints, 0 (off) to 256 | The model server's own | yes | S-11.9 |
| `cache_ram` | Prompt cache size in MiB, -1 (no limit), 0 (off) or up to 1048576 | The model server's own | yes | S-11.9 |
| `memory_mapping` | `auto`, `none`, `mmap`, `mlock`, `mmap-mlock` or `direct-io` | `auto` | yes | S-11.10 |
| `chat_template` | A chat template as text | The model's own template | yes | S-11.18 |
| `chat_template_file` | A chat template file on this computer | The model's own template | no | S-11.19 |
| `n_predict` | Longest reply the model server writes, -1 (no limit) to 2147483647 | Not passed | no | S-11.25 |
| `extra_args` | Extra model server options, a list of text | `[]` | no | S-11.3, S-11.15, S-11.16 |
| `env` | Extra environment variables, a table of text | `{}` | no | S-11.23, S-11.24 |
| `reasoning_budget`, `reasoning_budget_message` | Thinking budget | No limit | no | S-6 |
| `n_cpu_moe`, `gpus`, `tensor_split` | Experts kept in the computer's memory; graphics cards | None | yes | S-12 |
| `adapters`, `[local_model.speculative]` | Adapters; helper-model decoding | None | as S-15 says | S-15 |
| `images`, `[local_model.multimodal_projector]` | Pictures and audio | As S-14 says | as S-14 says | S-14 |
| `engine` | Which engine runs the model: `llama-cpp`, `sglang`, `vllm` or `npu` (planned) | `llama-cpp` | yes | S-22.14 |

The entry's other keys are not load settings: `name` and `source` (S-9, S-18, S-19), `kind`, `description`, `thinking`, `max_output`, `parallel_tool_calls` (S-9), the sampling defaults (S-6), `sha256` (S-18), `vram_gb` and `dominion` (S-11.25). The load route takes only the settings marked "yes" (and those its section allows); any other field in its body is ignored (S-10.5). `"auto"` for `gpu_layers` is the same as leaving it out. A `gateway.toml` written by the existing Gateway keeps loading (C-12.3), and a key it leaves out takes the "Left out" value above, not the existing Gateway's own default (the owner's decision; for example the full-size conversation memory format, not a compressed one, and automatic card placement, not 99 layers).
**Inputs.** `[[local_model]]` entries; load route calls.
**Outputs.** The settings each load uses; `load_settings` in the model's details (S-9.17).
**Errors.** The checks of S-11.2.
**Related.** S-2.7, S-2.9, S-2.26, S-6, S-9.17, S-10.5, S-10.6, S-10.7, S-12, S-14, S-15.

### S-11.2 Checks on load setting values

**Status:** built, tested with the fake server only
**What it does.** Each load setting's value is checked wherever it is given: in `gateway.toml` at start-up, in a staged edit and again at apply (S-2.4), and in a load route call before anything is stopped or loaded. Every problem is reported, not only the first. The messages:
- a whole number out of its range (S-11.1): `` `<key>` must be a whole number from <low> to <high> ``;
- `true` or `false` where a number belongs: `` `<key>`: Expected a number, got a boolean. ``;
- `cache_type_k` or `cache_type_v` not text: `` `<key>` must be a string ``. Text that is not one of `f16`, `bf16`, `q8_0`, `q4_0`, `q4_1`, `q5_0`, `q5_1`, `iq4_nl` or `f32` (surrounding spaces removed, any letter case) is accepted but not passed to the model server;
- `memory_mapping` not one of its values (surrounding spaces removed, any letter case): `` `memory_mapping` must be one of auto, none, mmap, mlock, mmap-mlock, direct-io ``;
- `gpu_layers` neither `"auto"` nor a whole number in its range: `` `gpu_layers` must be "auto" or a whole number from -1 to 2147483647 ``;
- `flash_attention` not `true` or `false`: `` `flash_attention` must be true or false ``;
- `chat_template`: S-11.18; `chat_template_file`: S-11.19; `extra_args`: S-11.15, S-11.16; `env`: S-11.23.
The other sections' settings have their own checks (S-6, S-12, S-14, S-15).
**Inputs.** The values.
**Outputs.** Accepted settings, or the problems.
**Errors.** In the configuration: a problem of S-2.4, written `local_model "<name>": <message>` (start-up stops, or 422 `config_write_rejected` when staging or applying). On the load route: 400, type `invalid_request_error`, code `invalid_load_settings`, the messages joined by `; `, and nothing is stopped, loaded or remembered (S-10.6, S-10.28).
**Related.** S-2.4, S-2.7, S-2.9, S-10.5, S-10.6, S-10.28.

### S-11.3 How the load settings reach the model server

**Status:** built and tested with a real model
**What it does.** A model server's command line is the Gateway's fixed start (S-1.7), then the options this section and sections 6, 12, 14 and 15 give for the load, then the model's `extra_args`, last. The model server takes the last of an option given twice, so an option in `extra_args` always wins over the Gateway's own, except where S-11.10 takes options out of `extra_args`. Where the Gateway itself gives an option twice (section 12's plan after the default `--fit on`), the later one counts. Each option the Gateway adds for a setting is left out when `extra_args` already set it, as each entry says. An option that depends on the model server build is given only when the build has it, as read from its help (S-11.13). Two sets of load settings that would start the model server with the same command line and environment count as the same (they do not set `reload_required` or start a model again, S-10.7).
**Inputs.** The load settings in effect (S-10.6); the model server build (S-11.13).
**Outputs.** The model server's command line and environment.
**Errors.** The model server refusing an option: S-11.17.
**Related.** S-1.7, S-6, S-10.6, S-10.7, S-11.10, S-11.13, S-11.17, S-12, S-14, S-15.

### S-11.4 The context size, and when none is given

**Status:** built and tested with a real model
**What it does.** With `context` set, the model server is started with `-c <context>`; a context set this way is never shortened (S-12). `context` may be left out of a `[[local_model]]` entry (the existing format requires it, C-12.3; here it is optional): the Gateway then picks the size itself by section 12's fitting, the largest that fits on the graphics card within the model's own context; when no plan is made (layers set by hand, S-11.6; no card to measure; a header that cannot be read; S-12), no `-c` is passed and the model server uses its own. `-c` or `--ctx-size` in `extra_args` counts as a set context. A model found on disk that has no `[[local_model]]` entry loads with a context of 8,192 tokens, as a set context (S-19). Whatever was picked, `GET /v1/models` reports the model's `context` as a whole number above 0 (C-5.1, S-9).
**Inputs.** `context`; `extra_args`; section 12's plan.
**Outputs.** The `-c` option, or none.
**Errors.** As S-11.2.
**Related.** C-5.1, C-5.2, C-12.3, S-9, S-10.25, S-11.6, S-12, S-19.

### S-11.5 Request slots: `parallel`

**Status:** built and tested with a real model
**What it does.** With `parallel` set, the model server is started with `--parallel <n>`, and the model takes that many requests at once (S-8). Left out, no `--parallel` is passed and the model server chooses (4 slots sharing one memory pool on current builds); the number it reports is used (S-8). `-np`, `--parallel` and `--n-parallel` may not be given in a checked `extra_args` list (S-11.15).
**Inputs.** `parallel`.
**Outputs.** The `--parallel` option, or none.
**Errors.** As S-11.2.
**Related.** S-8, S-11.15, S-12.

### S-11.6 GPU layers in a model's entry

**Status:** built, tested with the fake server only
**What it does.** `gpu_layers` in a `[[local_model]]` entry says how much of the model goes on the graphics card for loads that use the entry's value (S-11.7 says which):
- `"auto"`, or left out: section 12's fitting places the model (its plan, or `--fit on` when no plan is made).
- A whole number from 1 up: layers chosen by hand: `--n-gpu-layers <n> --fit off`, with no plan and no fitting (S-12).
- `0`, the processor only: `--n-gpu-layers 0 --fit off`, and `CUDA_VISIBLE_DEVICES=-1` in the model server's environment unless the model's `env` sets that variable, so no NVIDIA card is used.
- `-1`: S-10.29.
`-ngl`, `--gpu-layers`, `--n-gpu-layers`, `--fit` or `-fit` in `extra_args` also count as layers chosen by hand (S-12).
**Inputs.** `gpu_layers`; `env`; `extra_args`.
**Outputs.** The layer options and environment.
**Errors.** As S-11.2.
**Related.** S-10.29, S-11.7, S-11.23, S-12.

### S-11.7 GPU layers per load: the load route decides its own

**Status:** built and tested with a real model
**What it does.** Every call to `POST /admin/load-model` decides the model's GPU layers for that load, whatever the entry's `gpu_layers` says: `gpu_layers` a whole number from 0 up gives those layers as in S-11.6 (with `n_cpu_moe` applying, S-12); `"auto"`, `null`, or left out, gives section 12's fitting (with no `n_cpu_moe`); `-1` gives S-10.29. This holds for a call that gives no other load setting too: such a call sets the layers and leaves the other remembered settings as they were (S-10.6). The call's choice is kept for the model's later loads and put back if the call fails, as S-10.6 says, so a plain call to a running model whose layers came from its entry starts it again with fitting. Loads started by a request or by the start-up profile use the kept choice of the last successful call, else the entry's `gpu_layers` (S-11.6). On the load route `gpu_layers` is read as a whole number when it is a JSON whole number, a number with no fraction (`7.0`), or text holding one: spaces around it, a leading `+` or `-`, `_` only between digits, and a `.` followed only by zeros (`" 7 "`, `"7.00"`, `"1_000"`); a fraction, other text, or a number beyond 64 bits is refused.
**Inputs.** The call's `gpu_layers`.
**Outputs.** The load's layers.
**Errors.** As S-11.2: 400 `invalid_load_settings`, `` `gpu_layers` must be "auto" or a whole number from -1 to 2147483647 ``, or `` `gpu_layers`: Expected a number, got a boolean. ``
**Related.** S-10.5, S-10.6, S-10.29, S-11.2, S-11.6, S-12.

### S-11.8 Flash attention and the conversation memory's format

**Status:** built and tested with a real model
**What it does.**
- **Flash attention:** the model server is started with `--flash-attn on` (a bare `--flash-attn` when its help shows the option takes no value) when its build has the option, unless `extra_args` set `-fa` or `--flash-attn`. Section 12's out-of-memory retries may turn it off. `flash_attention = false`: S-11.25.
- **Memory formats:** `cache_type_k` (surrounding spaces removed, lower case, one of the formats of S-11.2) gives `--cache-type-k <it>` unless `extra_args` set `-ctk` or `--cache-type-k`; `cache_type_v` likewise gives `--cache-type-v <it>` unless they set `-ctv` or `--cache-type-v`. When flash attention is off (the build has none, `extra_args` or `flash_attention = false` turn it off, or a retry did), a quantized value format (anything but `f16`, `bf16` and `f32`) is given as `f16`, which llama.cpp needs. The Settings page sets both to the same format. Section 12's estimates count them.
**Inputs.** `cache_type_k`, `cache_type_v`, `flash_attention`; `extra_args`; the build's help.
**Outputs.** The options above.
**Errors.** As S-11.2.
**Related.** S-11.2, S-11.13, S-11.25, S-12.

### S-11.9 Batch sizes, checkpoints and the prompt cache

**Status:** built, tested with the fake server only
**What it does.**
- `n_batch`: `--batch-size <the largest of n_batch, 2 and the model's request slots>` (the model server stops below 2 or below its slots).
- `n_ubatch`: `--ubatch-size <n>`.
- `ctx_checkpoints`: `--ctx-checkpoints <n>`, or `--swa-checkpoints <n>` on a build that has only that older name; left out, with an information line in the log, on a build that has neither.
- `cache_ram`: `--cache-ram <n>` when the build has the option; else left out with an information line.
Section 12's estimates count the micro-batch size; the batch size does not change an estimate.
**Inputs.** Those settings; the build's help.
**Outputs.** The options above.
**Errors.** As S-11.2.
**Related.** S-11.2, S-11.12, S-11.13, S-12.

### S-11.10 Keeping a model in the computer's memory

**Status:** built, tested with the fake server only
**What it does.** `[local] pin_in_memory`, `[local] reserve_ram` (S-2.23) and the model's `memory_mapping` decide how the model file is held in memory, in this order:
- **`pin_in_memory = true` and `reserve_ram = true`:** `--mlock`, `--no-mmap`, `--mmap`, `--direct-io`, `-dio`, `--no-direct-io`, and `--load-mode` or `-lm` with its value, are taken out of `extra_args`. Then, unless the model is wholly on a card of its own (S-11.12; it is then kept by never being unloaded for idleness, S-10.17), `--load-mode mmap+mlock` when the build's help lists `--load-mode`, else `--mlock` when the help was read, else nothing. `memory_mapping` is not used.
- **`reserve_ram = false`** (whatever `pin_in_memory` says): `--mlock`, `--no-mmap`, `--no-direct-io`, and `--load-mode` or `-lm` with `none`, `mlock` or `mmap+mlock`, are taken out of `extra_args`, and a `memory_mapping` of `none`, `mlock` or `mmap-mlock` is not used. On Windows, for a model wholly on a card of its own on a build listing `--load-mode`: `--load-mode dio`. Otherwise `memory_mapping` applies as below.
- **Otherwise, `memory_mapping`:** `auto` gives nothing; any other value gives `--load-mode <value>`, with `mmap-mlock` written `mmap+mlock` and `direct-io` written `dio`, when the build's help lists `--load-mode` or could not be read; on a build without it, `none` gives `--no-mmap`, `mlock` gives `--no-mmap --mlock`, `mmap-mlock` gives `--mlock`, and `mmap` and `direct-io` give nothing.
- **Environment:** while `pin_in_memory` is `true` or `reserve_ram` is `false`, the variables `LLAMA_ARG_MLOCK`, `LLAMA_ARG_MMAP`, `LLAMA_ARG_NO_MMAP`, `LLAMA_ARG_LOAD_MODE`, `LLAMA_ARG_DIO` and `LLAMA_ARG_DIRECT_IO` inherited from the Gateway's own environment are removed from the model server's (the model's `env` still sets them, S-11.23).
**Inputs.** `[local] pin_in_memory`, `[local] reserve_ram`; `memory_mapping`; `extra_args`; the build's help.
**Outputs.** The options and environment above.
**Errors.** As S-11.2.
**Related.** S-2.23, S-10.17, S-11.2, S-11.12, S-11.13, S-11.23.

### S-11.11 The model server's start-up defaults

**Status:** built and tested with a real model
**What it does.** Every model server is also started with `--metrics` (its statistics, S-4, S-21), unless `extra_args` have `--metrics` or `--no-metrics`, and with these, each only when the build's help was read and lists the option:
- `--no-context-shift`, unless `extra_args` have `--context-shift` or `--no-context-shift`: a full context is an error instead of the start of the conversation being dropped quietly;
- `--slot-save-path <home>/.runvil/runtime/llama-slots` (as an absolute path; the folder is created before the start, readable by its owner only on Linux and macOS), the folder saved conversations go to (S-10.18), except on Windows when that path is not plain ASCII. `--slot-save-path` may not be given in a checked `extra_args` list (S-11.15), so the folder cannot be moved.
`--jinja` is always given (S-1.7).
**Inputs.** The build's help; `extra_args`.
**Outputs.** The options above.
**Errors.** None of its own.
**Related.** S-1.7, S-4, S-10.18, S-11.13, S-11.15, S-21.

### S-11.12 Defaults on Windows for a model wholly on a card of its own

**Status:** built, tested with the fake server only
**What it does.** A model is **wholly on a card of its own** when, at this try of its start, section 12's plan put every layer on the graphics card (a retry has not undone it), every card it uses reports that it does not share the computer's memory, and `extra_args` do not name `--device` or `-dev`. On Windows such a model is also started with `--threads 2` (unless `extra_args` set `-t` or `--threads`), and with `cache_ram` 0 and `ctx_checkpoints` 0 (passed as S-11.9 says) when its load settings and `extra_args` do not set them. Not for layers chosen by hand, cards sharing the computer's memory (built-in graphics), or other systems.
**Inputs.** Section 12's plan; the cards; `extra_args`.
**Outputs.** The options above.
**Errors.** None of its own.
**Related.** S-11.9, S-11.10, S-12.

### S-11.13 What the installed model server accepts

**Status:** built and tested with a real model
**What it does.** The Gateway learns which options the model server program accepts by running it with `--help` (10-second limit) and reading the answer, once per program file (its path, change time and size), again when the file changes. An option counts when it is named in the option column of a line beginning with `-`. When the help cannot be read, the options of S-11.8 and S-11.9 and `memory_mapping`'s `--load-mode` (S-11.10) are given as if the build had them, while the locking of `pin_in_memory` (S-11.10) and the defaults of S-11.11 (`--metrics` aside) and S-11.12 are not given. The same reading feeds `GET /admin/llama/options` (S-11.14).
**Inputs.** The model server program (S-13).
**Outputs.** The options it accepts.
**Errors.** None reported: an unreadable help is treated as above.
**Related.** S-11.8 to S-11.12, S-11.14, S-13.

### S-11.14 Options this model server accepts: `GET /admin/llama/options`

**Status:** built and tested with a real model
**What it does.** Lists the options the model server in use accepts, for an editor of extra options. Reachable from this computer only, with the key or the sign-in cookie (S-3.4, S-3.6). It never fails because of the model server.
**Inputs.** Query parameter `managed_only` (`true`, `false`, `1`, `0`, `yes`, `no`, `on`, `off`; default `false`).
**Outputs.** 200 `{"flags", "managed", "switch_flags", "max_bytes", "windows_command_budget", "default_parallel_slots", "parallel_slots_clamped", "probe_ok"}`:
- `flags`: every option name (each alias apart, `-c` and `--ctx-size` alike) with its description, from the help (S-11.13). An option's block starts at a line beginning with `-`; its names are the leading words that look like `-x` or `--long-name` (a letter first), separated by commas and spaces, up to the first other word; the description is the rest of that line after the names and any value placeholder, joined with the block's following indented lines by single spaces, up to a blank line or the next block. Blocks whose description says "argument has been removed" are left out; lines such as `----- common params -----` name nothing.
- `switch_flags`: the names in `flags` that take no value (the first word after the last name is a value placeholder only when exactly one space separates them).
- `managed`: the options a checked `extra_args` list may not hold (S-11.15), sorted.
- `max_bytes`: 24576 on Windows, else 32768. `windows_command_budget`: 24575 on Windows, else 0.
- `default_parallel_slots`: the model server's own number of slots when `parallel` is not set, 4; 1 when the help does not list `--kv-unified`, and then `parallel_slots_clamped` is `true`.
- `probe_ok`: whether the help was read. When it was not (no model server, a program that prints none, a time-out), `flags` and `switch_flags` are empty and `parallel_slots_clamped` is `false`, so a caller says "unverified", not "unknown". With `managed_only=true` the model server is not asked: `flags` is empty and `probe_ok` is `false`.
**Errors.** A `managed_only` that is not one of its values: 400 `malformed_request`. A keyless request: 401 (S-3.2). Another computer: 403 (S-3.4).
**Related.** S-3.2, S-3.4, S-3.6, S-11.13, S-11.15.

### S-11.15 Checks on extra options

**Status:** built, tested with the fake server only
**What it does.** A checked `extra_args` list (S-11.16 says which lists are checked) is refused at its first problem, in this order:
1. More than 256 items: `too many extra llama-server args (limit 256 tokens)`; more than `max_bytes` (S-11.14) in UTF-8: `extra llama-server args are too large (limit <n> bytes)`.
2. Walking the list, where an item is an option when it starts with `-`, is not just `-` or `--`, and is not a number (a second character that is a digit or `.`); its name is the part before any `=`, with `_` read as `-` in `--` names, and `-np` followed by digits read as `-np`:
   - a NUL or a control character other than tab and line feed: `extra llama-server args cannot contain control characters`;
   - an option the Gateway manages: `llama-server flag '<option>' is managed by the Gateway and cannot be passed as an extra arg` (for `-np`, `--parallel` and `--n-parallel`, followed by `; set parallel instead`). These are: the model and slots (`-np`, `--parallel`, `--n-parallel`, `-m`, `--model`, `-a`, `--alias`, `-mu`, `--model-url`, `-dr`, `--docker-repo`, `-hf`, `-hfr`, `--hf-repo`, `-hff`, `--hf-file`, `-hfv`, `-hfrv`, `--hf-repo-v`, `-hffv`, `--hf-file-v`, `-hft`, `--hf-token`, `-mmu`, `--mmproj-url`); network and keys (`--host`, `--port`, `--path`, `--api-prefix`, `--reuse-port`, `--api-key`, `--api-key-file`, `--ssl-key-file`, `--ssl-cert-file`); the model server's own web page (`--webui`, `--no-webui`, `--ui`, `--no-ui`, `--ui-config`, `--webui-config`, `--ui-config-file`, `--webui-config-file`, `--ui-mcp-proxy`, `--webui-mcp-proxy`, `--no-ui-mcp-proxy`, `--no-webui-mcp-proxy`); router mode (`--models-dir`, `--models-preset`, `--models-max`, `--models-autoload`, `--no-models-autoload`); model type and tools (`--embedding`, `--embeddings`, `--rerank`, `--reranking`, `--pooling`, `--tools`, `-ag`, `--agent`, `-no-ag`, `--no-agent`, `--tools-runtime`, `--mcp-servers-config`, `--mcp-servers-json`); cross-site access (`--cors-origins`, `--cors-headers`, `--cors-methods`, `--cors-credentials`, `--no-cors-credentials`); files the model server writes (`--media-path`, `--log-file`, `--log-disable`, `--slot-save-path`); and options that only print and exit (`-h`, `--help`, `--usage`, `--version`, `--list-devices`, `-cl`, `--cache-list`, `--completion-bash`);
   - a value with no option before it: `extra llama-server args cannot contain a bare value ('<its first 64 characters>'); every value must follow its flag`;
   - spaces around an option: `llama-server does not accept the spaces around '<item>': write it as '<option>'`;
   - `--option=value`: `llama-server does not read an attached value: write '<option>' and '<value, first 32 characters>' as two separate arguments, not '<item, first 64 characters>'`.
3. Each option may be followed by one value, except `--control-vector-layer-range`, which must be followed by two: `llama-server flag '--control-vector-layer-range' takes two values` (also when the list ends after one).
4. On Windows: the list's length as one Windows command line (each item quoted the Windows way: in quotes when it has a space or tab or is empty, a quote preceded by a backslash, backslashes before a quote or the closing quote doubled), counted in characters, above 24575: `extra llama-server args are too long for a Windows command line (<n> characters after quoting, limit 24575)`.
5. Values the Gateway reads, each at its last use (the one the model server takes): `-c` or `--ctx-size` missing or not a whole number: `llama-server flag '<option>' requires an integer value`, negative: `... requires a non-negative integer value`; `-ngl`, `--gpu-layers` or `--n-gpu-layers` not `auto`, `all` or a whole number: `llama-server GPU layers flag requires an integer value, auto, or all`, below -1: `... requires an integer value of at least -1`; `-ts` or `--tensor-split` with S-12's messages; `--reasoning-budget` with S-6's messages.
6. **Files on other computers and in other apps' folders:** for `-mm`, `--mmproj`, `--spec-draft-model`, `-md`, `--model-draft`, `-mv`, `--model-vocoder`, `--lora`, `--lora-scaled`, `--control-vector`, `--control-vector-scaled`, `--chat-template-file`, `--grammar-file`, `-jf`, `--json-schema-file`, `-lcs`, `--lookup-cache-static`, `-lcd`, `--lookup-cache-dynamic`, `--log-prompts-dir` and `--video-ffmpeg-dir`, a value any of whose `,`-separated parts is a network or device path (S-2.18): `llama-server flag '<option>' names a network or device path ('<value, first 64 characters>'); only files on this computer's drives may be given (Windows would contact the computer it names)`; inside another app's private folder (S-2.19): `llama-server flag '<option>' names a file inside another app's private folder, which the Gateway never reads or writes`. These options are otherwise accepted (as are `--rpc`, `-hfd` and `-hfrd`, whose values are addresses or repositories), so a key holder may name a file on this computer.
An option the model server does not know is not refused here; S-11.17 explains it if the model server refuses it.
**Inputs.** An `extra_args` list.
**Outputs.** The list accepted, or the first problem.
**Errors.** As S-11.2 (a problem of S-2.4 when staging, `local_model "<name>": <message>`).
**Related.** S-2.4, S-2.18, S-2.19, S-6, S-11.2, S-11.14, S-11.16, S-11.17, S-12.

### S-11.16 Which `extra_args` lists are checked

**Status:** planned, not yet built
**What it does.** Every program holding the key may stage edits (S-2.11), so an `extra_args` list that a staged edit adds or changes, compared with `gateway.toml` as it is on disk now (a new entry's list included), gets every check of S-11.15. A list written by hand in `gateway.toml` is the owner's: at start-up, and while a staged edit leaves it as it is, it gets only step 6 of S-11.15 (files on other computers and in other apps' private folders), applied also to the `--option=value` form; options the Gateway manages may stay in it (for example `--embeddings`, S-9.16). The load route takes no `extra_args` (S-11.1).
**Inputs.** The staged edit; `gateway.toml` on disk.
**Outputs.** Which checks apply.
**Errors.** As S-11.15.
**Related.** S-2.4, S-2.7, S-2.11, S-9.16, S-11.15.

### S-11.17 The model server refusing an option at start

**Status:** built and tested with a real model
**What it does.** When a model server exits while starting and its output holds `error: invalid argument: <arg>`, the load fails with `llama-server does not recognise the argument '<arg>'. Check it in this model's extra arguments, or reinstall llama.cpp if you did not set it.` When it holds `error while handling argument "<arg>": <why>`, with `llama-server rejected the value for '<arg>': <why>. Fix it in the extra arguments for this model.`, where a `<why>` naming `stoi`, `stof`, `stod`, `stol`, `stoul`, `stoull` or `invalid_argument` becomes `the value is not a number`. Either message is followed by `Last output:` and the model server's last lines, and the load fails as other load failures do (502 `model_load_failed`, S-10.28). Other start failures are unchanged (section 12's out-of-memory retries still see them).
**Inputs.** The model server's output while starting.
**Outputs.** The failure message.
**Errors.** As S-10.28.
**Related.** S-1.10, S-10.28, S-11.15, S-12.

### S-11.18 A chat template given as text: `chat_template`

**Status:** built and tested with a real model
**What it does.** `chat_template` is a chat template used in place of the model's own. It may be set in the entry or given by a load route call (kept as S-10.6 says).
- **Checks:** blank or only spaces: not set (the model's own template is used); not text: `` `chat_template` must be a string ``; above 524,288 bytes in UTF-8: `Chat template exceeds the 524288-byte limit.` The template's contents are checked by S-11.20, when S-11.21 says.
- **At launch:** unless `extra_args` name `--chat-template` or `--chat-template-file` (those win), the text is written to `<home>/.runvil/runtime/chat-templates/override-<name>-<h>.jinja`, where `<name>` is the model's name with every character other than letters, digits, `-` and `.` made `_`, and `<h>` the first 8 hexadecimal digits of the SHA-256 of the name; the file is rewritten only when its text changed, and passed as `--chat-template-file <that path>`. It takes the place of `chat_template_file` (S-11.19) and of the corrected Gemma 4 template (S-6). If the file cannot be written, a warning is logged and the model starts with its own template.
- **Reload:** a model running with another template (or none) shows `reload_required` and is started again by the next load route call (S-10.7).
- **When the model stops** (unload, making room, idle unload, a crash, the Gateway stopping), that file is deleted; never a file the settings name.
**Inputs.** `chat_template`.
**Outputs.** The template file and the option.
**Errors.** As S-11.2; content: S-11.21.
**Related.** S-5.12, S-6, S-10.6, S-10.7, S-11.19 to S-11.21.

### S-11.19 A chat template file: `chat_template_file`

**Status:** planned, not yet built
**What it does.** `chat_template_file`, the existing format's key (C-12.3), names a chat template file on this computer. Unless `extra_args` name `--chat-template` or `--chat-template-file`, or `chat_template` is set (S-11.18), the model server is started with `--chat-template-file <the path as written>`, in place of the corrected Gemma 4 template (S-6). The file is read by the model server itself; its contents are not checked by S-11.20, and the Gateway never writes or deletes it. Blank means not set. A value starting `builtin:` (the existing Gateway's names for its bundled template families) is accepted and has no effect; a log line at start-up says so once for each model. A changed value shows `reload_required` until the next load (S-10.7).
**Inputs.** `chat_template_file`.
**Outputs.** The option.
**Errors.** Not text: `` `chat_template_file` must be a string ``; a path on another computer or a device (S-2.18) or in another app's private folder (S-2.19): their messages. Each is a problem of S-2.4. A file that does not exist fails the load when the model server cannot read it (S-10.28).
**Related.** C-12.3, S-2.18, S-2.19, S-5.12, S-6, S-10.7, S-11.18.

### S-11.20 The chat template check

**Status:** built, tested with the fake server only
**What it does.** Decides whether a chat template given as text can be used, without running it. A blank template passes. Otherwise:
1. `{% generation %}` and `{% endgeneration %}` (with `-` or `+` whitespace marks) are read as a block, since both Jinja and llama.cpp's template engine accept them.
2. The template is parsed as Jinja, with loop controls and macros. A parse error gives `Line <n>: syntax error: <the parser's description of the problem>`, for example `Line 3: syntax error: unknown statement endif`; `<n>` counts from 1. Any character may appear: a curly quote (`‘`, `’`) or other text outside plain ASCII inside a tag gives a syntax error with its line, never a dropped connection.
3. A `with`, `autoescape`, `do`, `block`, `extends`, `include`, `import`, `from` or `raw` statement anywhere gives `Line <n>: '<statement>' can't be used: llama-server's template engine doesn't support it (only set, if, for, macro, call, filter, break, continue, and generation).` (the first one found). llama.cpp's own engine (`common/jinja/` in https://github.com/ggml-org/llama.cpp) knows only those nine statements and stops on any other after the model's weights have been read; this check catches them first. Text, comments and strings that only mention these words pass.
Not caught: unknown filters or tests, and `break` outside a loop. A template of the largest allowed size made of 20,000 tags is checked within 3 seconds, and checking never holds up other requests.
**Inputs.** A template.
**Outputs.** Pass, or `Line <n>: ...`.
**Errors.** None of its own; its users answer as S-11.21 and S-11.22 say.
**Related.** S-11.18, S-11.21, S-11.22.

### S-11.21 When a chat template is checked

**Status:** built, tested with the fake server only
**What it does.** A `chat_template` is checked by S-11.20:
- when a load route call gives one: a template that fails is one of the call's problems (S-11.2), `Chat template can't be used: Line <n>: ...`, and nothing is stopped, loaded or remembered;
- when a staged edit adds or changes one (compared with `gateway.toml` on disk now): a problem of S-2.4, `local_model "<name>": Chat template can't be used: Line <n>: ...`;
- before every load (by a request, a load route call or the start-up profile), for the template that load would use (the entry's or the one a call left behind): a template that fails refuses the load before any model is unloaded to make room and before the model server is started.
A template written by hand in `gateway.toml` does not stop start-up; only its model's loads are refused. Templates named by `--chat-template` or `--chat-template-file` in `extra_args`, by `chat_template_file`, and a model file's own template are not checked (the model server reads them itself).
**Inputs.** The template; the moment.
**Outputs.** The load or edit goes on, or is refused.
**Errors.** Before a load: 400, type `invalid_request_error`, code `invalid_chat_template`, `The chat template given for '<model>' can't be used: Line <n>: ...`; the model's state is unchanged (S-10.28). On the load route: 400 `invalid_load_settings` (S-11.2). Staging: 422 `config_write_rejected` (S-2.7).
**Related.** S-2.4, S-2.7, S-10.5, S-10.28, S-11.2, S-11.18, S-11.20.

### S-11.22 Checking a template before use: `POST /admin/validate-chat-template`

**Status:** built, tested with the fake server only
**What it does.** Checks a chat template by S-11.20 for the Settings page, without loading or saving anything. Reachable from any computer with the key or the sign-in cookie (S-3.4, S-3.6).
**Inputs.** A JSON object `{"template": <text>}`.
**Outputs.** 200 `{"valid": true, "error": null}` when the template passes, is blank, or `template` is missing or `null`; 200 `{"valid": false, "error": "Line <n>: <message>"}` when it does not.
**Errors.** The body is not JSON: 400, type `invalid_request_error`, code `malformed_request`; `template` not text: 400 `malformed_request`, `` `template` must be a string ``; above 524,288 bytes: 422, type `invalid_request_error`, code `chat_template_too_large`, `Chat template exceeds the 524288-byte limit.` A keyless request: 401 (S-3.2).
**Related.** S-3.2, S-3.4, S-3.6, S-11.20, S-20.

### S-11.23 A model's environment: `env`

**Status:** built, tested with the fake server only
**What it does.** A model server inherits the Gateway's environment, with these changes, later winning: the model server's own key `LLAMA_API_KEY` (S-1.7); the variables other settings remove or add (S-11.10 removes the memory variables; S-12 adds the card choice; S-15 adds helper-model variables); `CUDA_VISIBLE_DEVICES=-1` for the processor only, unless `env` sets it (S-11.6); then each entry of the model's `env`, which replaces a variable of the same name, `LLAMA_API_KEY` included. The Gateway's own key and callers' headers are never put in a model server's environment (S-1.7). A changed `env` shows `reload_required` until the next load (S-10.7).
**Inputs.** `env`, a table of names to text values.
**Outputs.** The model server's environment.
**Errors.** `env` not a table, or a value not text: `` local_model "<name>".env must be a table of text values ``, a problem of S-2.4.
**Related.** S-1.7, S-10.7, S-11.6, S-11.10, S-11.24, S-12, S-15.

### S-11.24 `env` is changed only by editing `gateway.toml`

**Status:** planned, not yet built
**What it does.** A model's `env` can set variables the model server reads as its own options (for example its listening address or its key), which the checks of S-11.15 keep out of `extra_args`. So, like the settings of S-2.11, it is changed only by editing `gateway.toml` by hand: a staged edit that adds, changes or removes an entry's `env`, compared with `gateway.toml` on disk now, is refused (a new entry may have none), and `GET /admin/config` shows it with `changeable: false`. Hand edits take effect at the next start. The load route takes no `env` (S-11.1).
**Inputs.** The staged edit; `gateway.toml` on disk.
**Outputs.** None of its own.
**Errors.** 422 `config_write_rejected`, `these settings can only be changed by editing gateway.toml: local_model.<name>.env` (S-2.7).
**Related.** S-2.6, S-2.7, S-2.11, S-11.15, S-11.23.

### S-11.25 The existing format's other load keys

**Status:** planned, not yet built
**What it does.** A `[[local_model]]` entry written for the existing Gateway (C-12.3) keeps loading, with its keys read as follows; where its defaults differ, this specification's apply.
- `flash_attention = false`: `--flash-attn off` (unless `extra_args` set `-fa` or `--flash-attn`), so a quantized value format is given as `f16` (S-11.8). `true` or left out: S-11.8.
- `cache_type_k` and `cache_type_v` may name different formats; each is passed as S-11.8 says. Left out, neither is passed (the model server's own, `f16`).
- `n_predict`: other than -1, `--n-predict <n>`, the model server's longest reply. Left out: not passed (a request's own reply length applies, S-4).
- `gpu_layers`: a number such as `99` means layers chosen by hand (S-11.6); left out means `"auto"`.
- `parallel` left out means the model server's own number (S-11.5); `context` may be left out (S-11.4).
- `sha256` is the download's checksum pin (S-18). `vram_gb` and `dominion` are accepted and have no effect here (S-2.5; graphics card memory is planned as section 12 says).
**Inputs.** Those keys.
**Outputs.** As above.
**Errors.** `flash_attention` not `true` or `false`, or `n_predict` out of range: problems of S-2.4 with the messages of S-11.2. `sha256`'s checks: S-18.
**Related.** C-12.3, S-2.5, S-4, S-11.4 to S-11.6, S-11.8, S-12, S-18.

## 12. Graphics cards, memory and fitting

This section covers finding the graphics cards the model server can use and showing them, choosing which cards a model runs on, estimating a model's memory before it is loaded (for a configured model and for a downloaded version on disk), fitting each load to the card with retries after running out of memory, experts of mixture-of-experts models kept in the computer's memory, the experimental offload planner, and the Windows virtual-memory warning. Letting requests in by memory is S-8.15; the load settings themselves are section 11's. MiB and GiB are 2²⁰ and 2³⁰ bytes; GB in messages is 10⁹ bytes.

### S-12.1 Which model server build is in use

**Status:** built and tested with a real model
**What it does.** The Gateway tells which graphics library the model server program in use (S-13) was built with by the file names in its folder (lower-cased, a leading `lib` ignored; only names ending `.dll` or `.dylib`, or containing `.so`, count), first match wins: a name starting `ggml-cuda`: `cuda`; `ggml-hip` or `ggml-rocm`: `rocm`; `ggml-vulkan`: `vulkan`; `ggml-metal`, or the Gateway runs on Apple Silicon: `metal`; `ggml-sycl`: `sycl`; any other name starting `ggml`: `cpu`; otherwise, or when the folder cannot be read: `unknown`. The library names are llama.cpp's own (https://github.com/ggml-org/llama.cpp, `ggml/src/`).
**Inputs.** The model server program's folder.
**Outputs.** The build: `cuda`, `rocm`, `vulkan`, `metal`, `sycl`, `cpu` or `unknown`.
**Errors.** None.
**Related.** S-12.2, S-12.14, S-12.15, S-13.

### S-12.2 Which tool is asked about the cards

**Status:** built, tested with the fake server only
**What it does.** The cards listed are the ones the model server's build can use, numbered its way, so the tool asked depends on the build (S-12.1):

| Build | Asked first | When that fails |
|---|---|---|
| `cuda` | `nvidia-smi` (S-12.3) | the model server's device list (S-12.6) |
| `rocm` | `amd-smi` (S-12.4) | the device list |
| `vulkan` | llama.cpp's Vulkan library (S-12.5) | the device list (also when it finds no device) |
| `metal`, `sycl`, `cpu`, `unknown` | the device list | none |
| no model server program found | `nvidia-smi`, then `amd-smi` (the first that finds a card) | none |

Every tool runs without a console window and with standard input closed, and is stopped when it runs too long: `nvidia-smi` 10 seconds, `amd-smi` 10 seconds per command, the Vulkan reading 15 seconds, the device list 30 seconds. When the first tool fails, the reason is kept for the `note` of S-12.10.
**Inputs.** The build; the tools' answers.
**Outputs.** A list of cards (S-12.9) and how it was found.
**Errors.** None of its own (S-12.9).
**Related.** S-12.1, S-12.3 to S-12.10.

### S-12.3 NVIDIA cards: `nvidia-smi`

**Status:** built, untested
**What it does.** The program is the value of `RUNVIL_NVIDIA_SMI` when set and not empty; else `nvidia-smi` (`nvidia-smi.exe` on Windows) on `PATH`; else, on Windows, `%ProgramFiles%\NVIDIA Corporation\NVSMI\nvidia-smi.exe`, then `%SystemRoot%\System32\nvidia-smi.exe`. It is run as `nvidia-smi --query-gpu=index,name,memory.total,memory.free --format=csv,noheader,nounits` (NVIDIA's documented query, https://docs.nvidia.com/deploy/nvidia-smi/index.html). Exit code 6 (nothing found) is an empty list, not a failure. Each line is split at commas and trimmed; lines with fewer than 4 parts or a first part that is not a number are skipped; the name is every part between the first and the last two, joined with `, `; memory parts are MiB, and anything that is not a number (such as `[N/A]`) is 0; free memory is capped at the total when the total is above 0; rows named `NVIDIA NPU` (any letter case) are skipped. When the Gateway's own environment sets `CUDA_VISIBLE_DEVICES` to a comma-separated list of whole numbers, only those cards are kept, in that list's order (numbers not found are dropped); any other value (such as UUIDs) keeps every card. Each card: `index` from `nvidia-smi`, `device` `CUDA<its position in the kept list>`, `vendor` `nvidia`, `backend` `cuda`, `integrated` `false`.
**Inputs.** `RUNVIL_NVIDIA_SMI`; `CUDA_VISIBLE_DEVICES`; the tool's output.
**Outputs.** NVIDIA cards.
**Errors.** Failures (kept as the reason, S-12.2): `nvidia-smi was not found`; another non-zero exit: `nvidia-smi failed (exit code <n>): <output>`.
**Related.** S-12.2, S-12.9, S-12.15.

### S-12.4 AMD cards: `amd-smi`

**Status:** built, untested
**What it does.** Allowed always on Linux and macOS; on Windows only when `RUNVIL_ENABLE_AMD_SMI` is `1`, `true`, `yes` or `on` (any letter case), because the tool can open a Windows permission prompt. The program is the value of `RUNVIL_AMD_SMI` when set and not empty, else `amd-smi` on `PATH`. It runs `amd-smi metric --json` (memory; a non-zero exit is a failure), then `amd-smi static --asic --json` (names; any failure there only means no names) (AMD's documented commands, https://rocm.docs.amd.com/projects/amdsmi/en/latest/). The JSON starts at the first `[` or `{` of the output and may be a list, an object holding a list under `gpu_data`, `gpus` or `gpu` (the first found), or one object. Each entry's id is its `gpu`, `gpu_id` or `id` (a number, a number in text, or `{"value": n}`, rounded), else its position. Memory comes from `mem_usage`, else `vram`, else `fb_memory_usage`: used from `used_vram`, `vram_used` or `used`, total from `total_vram`, `vram_total` or `total`; a value is a number (MB), text such as `8192 MB`, or `{"value", "unit"}`, with units containing GiB or GB × 1024, KiB or KB ÷ 1024, B, byte or bytes ÷ 1,048,576, otherwise MiB. An entry without both numbers, or with a total of 0, is skipped; free = total − used, not below 0. Each card: `index` the id, `device` `ROCm<position>`, `vendor` `amd`, `backend` `rocm`, `name` the matching id's `asic.market_name`, else `AMD GPU <id>`, `integrated` `null`.
**Inputs.** `RUNVIL_ENABLE_AMD_SMI`, `RUNVIL_AMD_SMI`; the tool's output.
**Outputs.** AMD cards.
**Errors.** Failures (kept as the reason): `amd-smi is off on Windows unless RUNVIL_ENABLE_AMD_SMI=1 (it can pop up a permission prompt)`; `amd-smi was not found`; a failed memory command.
**Related.** S-12.2, S-12.9, S-12.15.

### S-12.5 Cards through llama.cpp's Vulkan library

**Status:** built and tested with a real model
**What it does.** For a Vulkan build, the Gateway asks llama.cpp's own libraries in the model server's folder (`ggml-base` and `ggml-vulkan`: `.dll` on Windows, `libggml-base.so` and `libggml-vulkan.so` or a versioned name beginning with that and a dot on Linux) for each Vulkan device's free and total memory, its description (else its name), and, when the libraries can tell it, whether it is a graphics chip built into the processor (llama.cpp's device type "integrated GPU", `ggml-backend.h` in https://github.com/ggml-org/llama.cpp). This reading runs in a separate process, so a graphics driver that crashes or hangs never stops the Gateway; on Windows the system's error dialog for a library that fails to load is turned off for it. It takes at most 15 seconds. A library missing or not loadable, a crash, or no answer in time is a failure, which leads to the device list (S-12.6); finding no device leads there too. Free memory is capped at the total (some drivers report more). Each card: `index` the device number, `device` `Vulkan<index>`, `backend` `vulkan`, `vendor` from its name (S-12.8), `integrated` as read, or `null` when the type could not be read. The outcome of each reading (devices found, none found, timed out, crashed, other error) is also used by the processor fallback (S-13).
**Inputs.** The model server's folder.
**Outputs.** Vulkan cards, or a failure.
**Errors.** Failures (kept as the reason): `the Vulkan probe failed (exit code <n>): <its message>` and the like.
**Related.** S-12.2, S-12.6, S-12.8, S-12.9, S-13.

### S-12.6 Cards from the model server's device list

**Status:** built, tested with the fake server only
**What it does.** Runs the model server program with `--list-devices` (llama.cpp's option) and reads its standard output and error together. Each trimmed line of the form `<device>: <name> (<total> MiB, <free> MiB free)`, where `<device>` has no space and `<name>` is everything before the last ` (`, is a card: `index` the digits in the device name (0 when none); `backend` from the device name's start (`CUDA`: `cuda`, `ROCm` or `HIP`: `rocm`, `Vulkan`: `vulkan`, `MTL` or `Metal`: `metal`, `SYCL`: `sycl`, else `unknown`); free capped at the total; `vendor` from its name (S-12.8) and `integrated` `null`, except Metal devices (S-12.7). Other lines are ignored. For example `Vulkan0: Intel(R) Arc(TM) 140V GPU (8GB) (9074 MiB, 8364 MiB free)` is one card.
**Inputs.** The model server program.
**Outputs.** Cards, possibly none.
**Errors.** None of its own: no program, a time-out or a failure gives no cards (S-12.9).
**Related.** S-12.2, S-12.7, S-12.8, S-12.9.

### S-12.7 Apple Silicon

**Status:** built, untested
**What it does.** A Metal build is asked through its device list (S-12.6). A Metal device is a card with `vendor` `apple`, `backend` `metal` and `integrated` `true`: its memory is the computer's own, and the total it reports is Metal's own budget for it. There is only one such card; its number is 0. It is budgeted as any card that shares the computer's memory (S-12.26).
**Inputs.** The device list of a Metal build.
**Outputs.** One Apple card.
**Errors.** As S-12.6.
**Related.** S-12.6, S-12.13, S-12.14, S-12.26.

### S-12.8 A card's maker from its name

**Status:** built, tested with the fake server only
**What it does.** For the Vulkan reading and the device list, the maker is read from the card's name in lower case: containing `nvidia`, `geforce`, `quadro`, `tesla` or `rtx`: `nvidia`; else `amd`, `radeon` or `instinct`: `amd`; else `intel`, `arc(`, `iris` or `uhd graphics`: `intel`; else `apple`: `apple`; else `other`.
**Inputs.** The name.
**Outputs.** `vendor`.
**Errors.** None.
**Related.** S-12.5, S-12.6.

### S-12.9 Detection never fails, and how fresh it is

**Status:** built, tested with the fake server only
**What it does.** Card detection never refuses anything: when every tool fails, the list is empty and the reasons are kept. Each card is `{"index", "device", "vendor", "backend", "name", "total_bytes", "free_bytes", "integrated"}` (memory in bytes). The cards are detected afresh at every load that is planned (S-12.33) or names cards (S-12.13); `GET /admin/system` (S-12.10) and the memory estimate (S-12.19) use a detection at most 5 seconds old, made again otherwise.
**Inputs.** The tools.
**Outputs.** The card list and the reasons.
**Errors.** None.
**Related.** S-12.2 to S-12.8, S-12.10, S-12.13, S-12.19, S-12.33.

### S-12.10 The computer and its cards: `GET /admin/system`

**Status:** planned, not yet built
**What it does.** Reports the computer's memory, processor, free disk space where the program writes, and every graphics card, for the Settings page. It answers the existing Gateway's route (C-8.5), reachable from this computer only (C-10.4, S-3.4), with the key or the sign-in cookie (S-3.6).
**Inputs.** None.
**Outputs.** 200 with:
- `cpu`: `{"logical_cores", "physical_cores"}`, each `null` when the system does not say;
- `ram`: `{"total_bytes", "free_bytes"}` (free meaning available), or `null` when it cannot be read;
- `disk`: the drive with the least free space among the program's own folders: the models folder (`[local] model_storage_dir`), the llama.cpp folder (`<cache_dir>/llama.cpp`) and the download folder beside it, `~/.runvil/runtime` and `~/.runvil/logs`. Each is taken as an absolute path at itself or its nearest existing parent and matched to the drive whose mount point is its longest prefix; one reading per drive (space free to this user); the least free (compared in GB rounded to 2 places, the first on a tie) is shown as `{"path", "total_gb", "free_gb", "percent_used"}`: `path` the located folder (empty text for key holders, S-3.9), `total_gb` and `free_gb` in GB with 2 decimals, `percent_used` (total − free) ÷ total × 100 with 1 decimal (0 for a total of 0). When a folder on the way cannot be read or no drive holds it, all four are `null`. Nothing is created, listed or walked, and the Hugging Face cache is not measured;
- `gpu_backend`: the build (S-12.1); `gpu_source`: `nvidia-smi`, `amd-smi`, `vulkan-probe`, `list-devices` or `none`, the tool that gave the list; `gpu_note`: why the first tool did not answer, or `null`; `gpus`: the cards (S-12.9);
- `hub`: the download source in effect (S-18).
**Errors.** A keyless request: 401 (S-3.2). Another computer: 403 (S-3.4).
**Related.** C-8.5, C-10.4, S-3.2, S-3.4, S-3.6, S-3.9, S-12.1, S-12.2, S-12.9, S-18, S-20.

### S-12.11 Choosing cards: `gpus` and `tensor_split`

**Status:** built, tested with the fake server only
**What it does.** A local model can be told which graphics cards to run on and how to share the model between them.
- `gpus`: a list of card numbers, as `index` in S-12.10 shows them. Empty or left out: no choice; the model server decides.
- `tensor_split`: a list of numbers, each card's share of the model, in `gpus` order (or over every card when `gpus` is empty).
Both are keys of a `[[local_model]]` entry (S-2.26, S-11.1) and fields of the load route (S-10.5), whose values are kept for the model's later loads as S-10.6 says (a call giving `gpus: []` and no `tensor_split` clears the choice). `POST /admin/validate-model` and `POST /admin/estimate-memory` take them for that answer only.
**Inputs.** `gpus`, `tensor_split`.
**Outputs.** The cards each load uses (S-12.14 to S-12.16).
**Errors.** S-12.12, S-12.13.
**Related.** S-2.26, S-9.20, S-10.5, S-10.6, S-11.1, S-12.12 to S-12.17, S-12.19.

### S-12.12 Checks on a card choice, without the cards

**Status:** built, tested with the fake server only
**What it does.** Checked in `gateway.toml` at start-up, in a staged edit (S-2.4), and on the load, validate and estimate routes before the cards are looked at:
- `gpus` not a list of whole numbers: `` `gpus` must be a list of whole numbers ``; `tensor_split` not a list of numbers: `` `tensor_split` must be a list of numbers ``;
- a number given twice: `Invalid gpus [<list>]: duplicate GPU IDs are not allowed.`;
- a negative number: `Invalid gpus [<list>]: GPU IDs must be non-negative. Rejected IDs: [<those>].`;
- a `tensor_split` entry not finite or below 0: `tensor_split entries must be finite and non-negative`; a total of 0 or less: `tensor_split must have a positive total`; when `gpus` names cards, a different number of entries: `tensor_split must have one entry per GPU in gpus (<n>)`.
The same `tensor_split` messages answer `-ts` and `--tensor-split` in a checked `extra_args` list (S-11.15, step 5), read as numbers separated by `,` or `/`.
**Inputs.** The values.
**Outputs.** Accepted, or the problem.
**Errors.** On the load, validate and estimate routes: 400, type `invalid_request_error`, code `invalid_gpus`, and nothing is stopped, loaded or remembered (S-10.6, S-10.28). In the configuration: a problem of S-2.4, `local_model "<name>": <message>`.
**Related.** S-2.4, S-9.20, S-10.5, S-10.28, S-11.15, S-12.11, S-12.13.

### S-12.13 Checks on a card choice, against the cards

**Status:** built, tested with the fake server only
**What it does.** At every load whose model has cards chosen, and on the load, validate and estimate routes before anything changes, the cards are detected afresh (S-12.9) and the build read (S-12.1). On Vulkan builds only S-12.12's checks apply (the model server checks its own device numbers; its refusal is a failed load). On other builds, in order:
1. On a `cuda` or `rocm` build, when the Gateway's environment sets `CUDA_VISIBLE_DEVICES` and any of its comma-separated entries is not a whole number: `Invalid gpus [<list>]: explicit physical GPU IDs are unsupported when CUDA_VISIBLE_DEVICES uses non-numeric or subdevice entries ("<value>"). Omit gpus to use the parent-visible devices.`
2. A duplicate or a negative number: S-12.12's message followed by ` Parent-visible GPUs: [<the detected indexes>]`.
3. A number not among the detected cards' indexes (Metal: only 0): `Invalid gpus [<list>]: requested GPUs [<those>] are outside the parent-visible set [<indexes>]`.
**Inputs.** The choice; the detected cards; `CUDA_VISIBLE_DEVICES`.
**Outputs.** Accepted, or the problem.
**Errors.** On the routes: 400 `invalid_gpus`, nothing changed. At a load by a request or the start-up profile (a card removed since it was chosen, say): the load fails with 400 `invalid_gpus` and the model's state is `failed` with the message. The model server refusing a Vulkan device: 502 `model_load_failed` with its last output (S-10.28).
**Related.** S-9.20, S-10.5, S-10.28, S-12.1, S-12.9, S-12.11, S-12.12.

### S-12.14 Running on the chosen cards: Vulkan and other builds

**Status:** built and tested with a real model
**What it does.** When `gpus` names cards, the model server is started on them: on a Vulkan build with `--device Vulkan<n>,Vulkan<n>,...` in the given order; on a `sycl`, `cpu` or `unknown` build with `--device` and the detected cards' device names; on a Metal build with nothing (one card). These options come after the Gateway's own and before the model's `extra_args`, so a `--device` or `--main-gpu` there still wins (S-11.3). `--device` is llama.cpp's option (llama-server README, https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md).
**Inputs.** `gpus`; the build.
**Outputs.** The options above.
**Errors.** As S-12.13.
**Related.** S-11.3, S-12.11, S-12.13, S-12.15, S-12.16.

### S-12.15 Running on the chosen cards: NVIDIA and AMD builds

**Status:** built, untested
**What it does.** On a `cuda` build, `CUDA_VISIBLE_DEVICES=<the numbers joined by commas>` in the model server's environment; on a `rocm` build, both `CUDA_VISIBLE_DEVICES` and `HIP_VISIBLE_DEVICES` set to them. These are added to the model's `env` (S-11.23). The variables are NVIDIA's (CUDA Programming Guide, "CUDA Environment Variables", https://docs.nvidia.com/cuda/cuda-c-programming-guide/index.html#env-vars) and AMD's (ROCm "GPU isolation", https://rocm.docs.amd.com/en/latest/conceptual/gpu-isolation.html).
**Inputs.** `gpus`; the build.
**Outputs.** The environment above.
**Errors.** As S-12.13.
**Related.** S-11.23, S-12.11, S-12.13, S-12.16.

### S-12.16 One model on several cards

**Status:** built, untested
**What it does.** With two or more cards chosen, or any `tensor_split`, the model server is also started with `--split-mode layer`; a `tensor_split` adds `--tensor-split <the numbers joined by commas, each written shortest, for example 3,1.5>`, and on a `cuda` build `CUDA_DEVICE_ORDER=PCI_BUS_ID` in its environment, so the numbering matches `nvidia-smi`'s. Memory estimates and fitting count each card used (S-12.23, S-12.26).
**Inputs.** `gpus`, `tensor_split`; the build.
**Outputs.** The options and environment above.
**Errors.** As S-12.12, S-12.13.
**Related.** S-12.11, S-12.14, S-12.15, S-12.23, S-12.26.

### S-12.17 Changing a model's cards

**Status:** built, tested with the fake server only
**What it does.** The cards are load settings: a running model whose cards differ from those it would start with now shows `reload_required` (S-10.7), and a load route call naming other cards starts it again on them (409 `model_busy` while it answers, S-10.7); the same cards start nothing again. The cards a running model was started on are in its load report as `gpus` (S-12.37).
**Inputs.** `gpus`, `tensor_split`.
**Outputs.** `reload_required`; the model started again.
**Errors.** As S-10.7 and S-12.13.
**Related.** S-10.7, S-12.11, S-12.37.

### S-12.18 Reading a model file's header

**Status:** built and tested with a real model
**What it does.** The estimate, fitting and the offload planner read only the GGUF header of a model file, never its weights (GGUF specification, https://github.com/ggml-org/ggml/blob/master/docs/gguf.md): the magic `GGUF`, a version (2 or later; 1 is refused as too old), the tensor count, the number of key/value pairs, then each pair (value types 0 to 12 as the specification lists them). Floats are not kept. A list of text, or a list of more than 1,048,576 numbers, keeps only its count. With `general.architecture` naming the architecture `<a>`, these keys are read: `<a>.context_length`, `block_count`, `attention.head_count`, `attention.head_count_kv` (a number, or a list per layer whose largest entry is also the overall count), `embedding_length`, `attention.key_length`, `attention.value_length` and their `_swa` forms, `attention.sliding_window`, `attention.sliding_window_pattern` (a list of true or false per layer, or a number P meaning layer i, counting from 0, slides unless i + 1 is a multiple of P), `full_attention_interval`, `attention.kv_lora_rank`, `attention.key_length_mla`, `attention.shared_kv_layers`, `ssm.inner_size`, `ssm.state_size`, `ssm.group_count`, `ssm.conv_kernel`, `feed_forward_length`, `expert_count`, `expert_used_count`, `expert_feed_forward_length` (a list: its largest entry), `expert_shared_feed_forward_length`, `expert_shared_count`, `moe_latent_size`, `embedding_length_per_layer_input`, `leading_dense_block_count`, `nextn_predict_layers`; also `split.count`, and the vocabulary size as the count of `tokenizer.ggml.tokens`. Negative numbers are ignored. For the offload planner the tensor list is read too: each tensor's name, dimensions and type.
**Inputs.** A model file.
**Outputs.** The header values.
**Errors.** A file not starting with `GGUF`, or empty: not GGUF. A file ending inside the header, an unknown value type, a list inside a list, or a text over 16 MiB: damaged. Each is reported by its user (S-12.29, S-12.33).
**Related.** S-9.16, S-12.19 to S-12.25, S-12.41.

### S-12.19 The memory estimate: `POST /admin/estimate-memory`

**Status:** built and tested with a real model
**What it does.** Says how much graphics-card memory and computer memory a local model would use with its load settings, and whether it fits, from its file's header alone: nothing is loaded or downloaded. Reachable from any computer with the key or the sign-in cookie (S-3.4, S-3.6). A body with `repo` and `version` instead of `model` asks about a downloaded version on disk (S-12.30).
**Inputs.** A JSON object: `model` (required; named as S-9.11 says, an alias followed); optionally `context` (0 to 16,777,216; 0 means the model's own), `parallel` (1 to 64), `cache_type_k` and `cache_type_v` (each one of `f32`, `f16`, `bf16`, `q8_0`, `q5_1`, `q5_0`, `q4_1`, `q4_0`, `iq4_nl`, any letter case), `gpus` and `tensor_split` (S-12.12; only `gpus` changes the numbers), `n_cpu_moe` (S-12.39), `images` (S-14) and `speculative` with its `type` (S-15; `off` counts no helper model). Every value left out comes from the model's load settings in effect (S-10.6, S-11), read as they would reach the model server:
- context: the body's, else `-c` or `--ctx-size` in `extra_args`, else `context`; none or 0 means the header's context length;
- slots: `parallel`, else 1;
- memory formats: the body's, else `-ctk`/`--cache-type-k` and `-ctv`/`--cache-type-v` in `extra_args`, else `cache_type_k` and `cache_type_v`, else `f16`;
- flash attention: `-fa`/`--flash-attn` in `extra_args` (`off`, `0` or `false` meaning off), else off when `flash_attention = false`, else on;
- micro-batch: `-ub`/`--ubatch-size` in `extra_args`, else `n_ubatch`, else 512;
- GPU layers: `-ngl`/`--gpu-layers`/`--n-gpu-layers` in `extra_args` (`all` or `auto` meaning all), else `gpu_layers` (`"auto"` meaning all);
- `-nkvo` or `--no-kv-offload` keeps the conversation memory off the card, and `--no-mmproj-offload` keeps the projector off it.
When an option is repeated, the last counts. The files: the model's file (every part of a split model), its projector (S-14) unless pictures are off for this estimate, its adapters (S-15) and the helper-model file a launch would open (S-15).
**Outputs.** S-12.29.
**Errors.** S-12.29.
**Related.** S-3.4, S-3.6, S-9.11, S-9.20, S-10.6, S-11, S-12.20 to S-12.30, S-14, S-15.

### S-12.20 Conversation memory: the units

**Status:** built and tested with a real model
**What it does.** Rules the estimate follows when pricing conversation memory:
- Each stored value costs the real size of its memory format: `f32` 4 bytes; `f16` and `bf16` 2; `q8_0` 34/32; `q5_1` 24/32; `q5_0` 22/32; `q4_1` 20/32; `q4_0` and `iq4_nl` 18/32 (llama.cpp's published block sizes, https://github.com/ggml-org/llama.cpp).
- When the key and value formats differ, both are priced at the larger of the two.
- Without flash attention, a value never costs less than 2 bytes, since llama.cpp then keeps values unquantized (S-11.8).
- The number of cells priced is the context rounded up to a multiple of 256 (**Flag: only source is Studio (for the later legal check)**), as one pool shared by every slot, whether or not the model server's slots share memory (S-8.15).
**Inputs.** The memory formats, flash attention, the context.
**Outputs.** The units S-12.21 and S-12.22 use.
**Errors.** None.
**Related.** S-8.15, S-11.8, S-12.21, S-12.22.

### S-12.21 Conversation memory of hybrid models

**Status:** built and tested with a real model
**What it does.** A model whose header gives `ssm.inner_size` and `full_attention_interval` N counts as hybrid. Its conversation memory must cover two parts:
- **Attention layers:** one layer in every N (rounded up) keeps a cache; each such layer stores, for every cell and every head, one key and one value of the header's key and value lengths, priced at the units of S-12.20. When the header gives no key and value lengths, each is taken as width ÷ attention heads, both priced at the key's unit.
- **Recurrent state:** every other layer keeps, for each slot, its convolution state ((kernel − 1) × (inner + 2 × groups × state) values) and its scan state (state × inner values), at 4 bytes per value, whatever the memory format.
Heads here are the KV heads, else the attention heads, else 1.
**Inputs.** The header (S-12.18); the units (S-12.20); slots.
**Outputs.** `kv_bytes` for such a model.
**Errors.** None.
**Related.** S-12.18, S-12.20, S-12.22.

### S-12.22 Conversation memory of other models

**Status:** built, tested with the fake server only
**What it does.** For every other model, the conversation memory must follow these rules. Layers that reuse another layer's cache (`attention.shared_kv_layers`) keep none of their own, but at least one layer always counts. Heads are as in S-12.21; a per-layer head list gives each layer its own count. The first kind that matches the model applies:
1. **Latent attention** (`attention.kv_lora_rank` present): each layer with a cache (with heads above 0, when a list is given) stores one compressed entry per cell and KV head, as long as the key length (else rank + `attention.key_length_mla`, taken as 64 when missing), priced at the key's unit.
2. **Hybrid:** S-12.21.
3. **Sliding window** W above 0, with key and value lengths: a sliding layer never keeps more than the last W cells per slot plus a margin of 512, rounded up to 256, and never more than all the cells; the other layers keep every cell; each layer at its own heads and its own (sliding or normal) key and value lengths. Without a layer pattern in the header, a quarter of the layers (at least 1) count as global and the rest slide.
4. **Key and value lengths given:** every layer with a cache keeps each cell's keys and values at those lengths, plus any recurrent state (S-12.21).
5. **Otherwise:** keys and values are each width ÷ attention heads long (128 when unknown).
Without flash attention, value rows are priced at the widest layer's length. When the header does not say enough (no layer count; or no latent rank, no key and value lengths, and no width with a head count), the conversation memory is 0 and `kv_estimable` is `false`. The 64, the quarter of global layers and the 512 margin: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** The header; the units; slots.
**Outputs.** `kv_bytes`, `kv_estimable`.
**Errors.** None.
**Related.** S-12.18, S-12.20, S-12.21.

### S-12.23 Working memory

**Status:** built and tested with a real model
**What it does.** The model server's working memory (compute buffers) is estimated from the header, following these rules (all numbers below are the Gateway's estimate, not llama.cpp's own):
- **A fixed part** must cover a 512-token batch of the model's widest intermediate values at 4 bytes each, the widest being the largest of 12 × embedding, 4 × feed-forward, for a mixture-of-experts model experts used × (2 × (latent size, else embedding) + 3 × expert feed-forward) + 3 × shared feed-forward, and for a recurrent model 4 × (inner + 2 × groups × state), with the per-layer input width × layers added on; plus the output scores of min(512, slots) tokens over the whole vocabulary at 4 bytes each; plus one slot's recurrent state. This fixed part carries a 10% margin. A sliding-window model adds its attention mask: (W × slots + 512, rounded up to 256) × 512 values at 2 bytes.
- **A part per token of context** must cover 512 × 2 bytes (× 4 without flash attention), plus 2 × KV heads × (key + value length) when either half of the memory format is quantized, plus 512 × heads × 4 bytes without flash attention.
- **Several cards** (N above 1) cost more: 1 GiB for each card after the first, the per-token part once per card with 3 extra mask copies each, and 4 × embedding × 512 × 4 bytes per card for the split.
- **Not enough to go on:** a header lacking the width or the vocabulary (an unknown vocabulary counts as 262,144) gives a flat 5 GiB instead.
The whole rule set and its numbers (12, 4, 3, 10%, 512, the mask copies, 1 GiB per extra card, 262,144, 5 GiB): **Flag: only source is Studio (for the later legal check)**.
**Inputs.** The header; slots; the memory formats; flash attention; the cards used.
**Outputs.** `compute_bytes`, and its per-card part (used by S-12.42).
**Errors.** None.
**Related.** S-12.18, S-12.25, S-12.42.

### S-12.24 Projector, adapters and helper models in the estimate

**Status:** built, tested with the fake server only
**What it does.**
- **Projector:** its file size, plus 40% of it as working memory (**Flag: only source is Studio (for the later legal check)**). Not counted when pictures are off for the load (S-14) or the load would not start one.
- **Adapters:** the adapter and control-vector files the launch names (the model's adapters, then `--lora`, `--lora-scaled`, `--control-vector`, `--control-vector-scaled` in `extra_args`, also as `--option=value`; values split at `,`, empty parts skipped; on the `-scaled` options each part `FILE:SCALE` with one `:`, a file and a number, else skipped, and the older form `FILE SCALE` when nothing was attached with `=`), each file once, counted whole. When a named file cannot be read, no adapter is counted and `adapters_unsized` is `true` (the total is then a lower bound).
- **Helper model:** the helper file a launch would open for helper-model decoding (S-15), assuming a graphics card and no partial offload, counted whole (every file of a set), reported as `draft_bytes` (0 without one) and `draft_path` (or `null`).
Adapters and the helper add their size to the files and their size × the GPU share (S-12.25), rounded down, to the card.
**Inputs.** The load's projector, adapters and helper.
**Outputs.** Their parts of the estimate.
**Errors.** None of its own.
**Related.** S-12.19, S-12.25, S-14, S-15.

### S-12.25 What goes on the card and what stays in the computer's memory

**Status:** built and tested with a real model
**What it does.** The estimate splits the total between the card and the computer's memory by these rules:
- **GPU share** f: the share of the model's layers placed on the card, GPU layers ÷ (layers + 1), never above 1; all layers (`-1`, `all`, `auto`) means 1.
- **On the card:** the share f of the model files and, when f is above 0, the share f of the conversation memory (unless it is kept off the card) and all the working memory; the projector file and its working memory (unless kept off the card); the adapter and helper parts (S-12.24).
- **Total:** every part counted once: model files, projector file and its working memory, conversation memory, working memory, adapters and helper.
- **Computer memory:** the total less what is on the card.
**Inputs.** S-12.19 to S-12.24.
**Outputs.** `gpu_fraction`, `gpu_bytes`, `ram_bytes`, `total_bytes`.
**Errors.** None.
**Related.** S-12.19 to S-12.24, S-12.27.

### S-12.26 Usable card memory: `[local] vram_fraction`

**Status:** built and tested with a real model
**What it does.** Each card's usable memory, with budget B = `[local] vram_fraction` (S-2.23, default 0.97):
- a card with its own memory: free − the larger of (1 − B) × total and the smaller of 512 MiB and 3% of the total, not below 0;
- a card that shares the computer's memory (`integrated` true, Apple included): first free − 1 GiB, then the smaller of that × B and that − the smaller of 512 MiB and 3% of that, not below 0.
The cards are those of `gpus` (the estimate's, else the model's), else every card; their usable memory is added up. For fitting at load, free memory is first taken next to the models already loaded (S-12.32), and 320 MiB is kept back on `cuda` and `rocm` builds (S-12.33). The 0.97 default, 512 MiB, 3%, 1 GiB and 320 MiB: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** The cards (S-12.9); `[local] vram_fraction`; `gpus`.
**Outputs.** Usable memory per card and in total.
**Errors.** `vram_fraction` out of range: S-2.23.
**Related.** S-2.23, S-12.9, S-12.11, S-12.27, S-12.32, S-12.33.

### S-12.27 Whether it fits, and the largest context that does

**Status:** built and tested with a real model
**What it does.** `fits`: with no cards, `ram` when the total fits in the computer's free memory, else `no`; when the card part fits in the usable memory, `gpu`; else, unless every card used shares the computer's memory, `partial` when the total fits in usable plus free computer memory; else `no`. `max_context`: the largest multiple of 256, from 256 up to the model's own context, whose card part fits in the usable memory; `null` when none does or nothing is usable.
**Inputs.** S-12.25, S-12.26; free computer memory.
**Outputs.** `fits`, `max_context`.
**Errors.** None.
**Related.** S-12.25, S-12.26, S-12.29.

### S-12.28 Experts kept in the computer's memory are not priced

**Status:** built and tested with a real model
**What it does.** The estimate does not price experts kept in the computer's memory: its numbers stay as if they were on the card, and the answer's `moe_offload_unpriced` is `true` when layers are set by hand (0 or more) and `n_cpu_moe` is above 0, or when the options as launched (load settings, adapters, `extra_args`) hold `-ot`/`--override-tensor`, `-cmoe`/`--cpu-moe`, or a positive `-ncmoe`/`--n-cpu-moe` or `-ncffn`/`--n-cpu-ffn` (also as `--option=value`). `gpu_bytes` then reads high. Fitting (S-12.33) and the room check of S-10.12 do not run for layers set by hand, so they are not affected.
**Inputs.** The load's settings and options.
**Outputs.** `moe_offload_unpriced`.
**Errors.** None.
**Related.** S-10.12, S-12.29, S-12.33, S-12.39.

### S-12.29 The estimate's answer and errors

**Status:** built and tested with a real model
**What it does.** Answers the estimate of S-12.19.
**Inputs.** As S-12.19.
**Outputs.** 200 `{"model", "available": true, "reason": null, "architecture", "layer_count", "context", "native_context", "parallel", "cache_type_k", "cache_type_v", "flash_attention", "kv_estimable", "gpu_fraction", "weights_bytes", "kv_bytes", "compute_bytes", "projector_bytes", "gpu_bytes", "ram_bytes", "total_bytes", "gpus", "gpu_usable_bytes", "ram_free_bytes", "vram_fraction", "fits", "max_context", "moe_offload_unpriced", "adapters_unsized", "draft_bytes", "draft_path"}`: `model` its name as the model lists show it (S-9.9); `context` the estimated context and `native_context` the header's; `weights_bytes` the model files, projector file, adapters and helper; `projector_bytes` the projector's working memory; `gpus` one `{"index", "name", "integrated", "free_bytes", "usable_bytes"}` per card counted; `draft_path` a location shown to key holders as its code (S-3.9). When there is nothing to estimate: 200 `{"model", "available": false, "reason", "message"}`, `reason` one of `not_downloaded` (a Hugging Face model not wholly on disk, or a missing file), `not_gguf`, `unsizable` (a damaged header) and `unsupported_source` (no file at all).
**Errors.** The body is not JSON or not an object, or has neither `model` nor `repo`, or both: 400 `malformed_request`. A value out of range or not one of its values: 400 `invalid_load_settings`, every problem listed, joined by `; ` (for example `` `parallel` must be a whole number from 1 to 64 ``). Cards refused: 400 `invalid_gpus` (S-12.12, S-12.13). No such model: 404 `model_not_found`. An online model: 400 `model_not_local`, `` `<name>` is an online model; memory is only estimated for local models``. A keyless request: 401 (S-3.2).
**Related.** S-3.2, S-3.9, S-9.9, S-9.20, S-9.21, S-12.12, S-12.13, S-12.19 to S-12.28.

### S-12.30 The estimate for a downloaded version on disk

**Status:** built and tested with a real model
**What it does.** `POST /admin/estimate-memory` with `repo` and `version` (and no `model`) estimates one version of a Hugging Face repo whose files are already on the computer, for the Settings page's list of a repo's versions (S-17). Nothing is fetched from Hugging Face. The files are `<repo>:<version>` looked up on disk without asking Hugging Face, as S-19 finds a downloaded version (the version label in any letter case); the projector is S-12.31's. Numbers: context = `context`, else the header's; slots `parallel`, else 1; memory formats `cache_type_k` and `cache_type_v`, else `f16`; flash attention unless `flash_attention` is `false`; micro-batch `n_ubatch`, else 512; one device, every layer on the card, conversation memory on the card, the projector on the card unless `mmproj_offload` is `false`; then S-12.20 to S-12.23 and S-12.25.
**Inputs.** A JSON object: `repo` (`org/repo`) and `version` (a quant label), both required; optionally `context` (1 to 16,777,216), `parallel` (1 to 64), `n_ubatch` (1 to 1,048,576), `cache_type_k` and `cache_type_v` (S-12.19's values), `flash_attention`, `images` and `mmproj_offload` (`true` or `false`), `speculative` with its `type` (any text).
**Outputs.** 200 `{"weights_bytes", "kv_bytes", "native_context", "context", "projector_bytes", "gpu_bytes", "compute_bytes", "total_bytes", "gpu_floor_bytes", "context_given", "speculative_unpriced"}`: `weights_bytes` the version's files (every part, not the projector); `kv_bytes` `null` when 0; `projector_bytes` the projector file × 1.4, rounded down (**Flag: only source is Studio (for the later legal check)**), `null` without a projector, with `images` false, or with it kept off the card; `gpu_bytes` on the card (files, conversation memory, working memory, projector with its working memory); `gpu_floor_bytes` the card part at a 256-token context, at most `gpu_bytes`; `context_given` whether `context` was given; `speculative_unpriced` `true` when `speculative.type` names a DSpark or DFlash helper (S-15), whose helpers are not priced. When there is nothing to estimate (an invalid repo, a label that cannot be named, the version's files not all on disk, an unreadable header, no context), every field is `null` except `speculative_unpriced`.
**Errors.** `version` missing: 400 `malformed_request`, `` `version` is required ``. A value out of range or not one of its values: 400 `invalid_load_settings`, naming the field. A keyless request: 401 (S-3.2).
**Related.** S-3.2, S-12.19, S-12.20 to S-12.25, S-12.31, S-15, S-17, S-19, S-20.

### S-12.31 Which projector the version estimate counts

**Status:** built, tested with the fake server only
**What it does.** Unless `images` is `false`, S-12.30 counts the repo's projector on disk for that version: the one the version's download record lists, when its file is there (S-18); else the one picked from the projector files found by name beside the version's files in the program's models folder and the Hugging Face cache (read only): F16, else BF16, else F32, else the first. A version downloaded without the projector still counts the repo's projector on disk.
**Inputs.** The files on disk; the download record.
**Outputs.** The projector priced.
**Errors.** None.
**Related.** S-12.30, S-14, S-18, S-19.

### S-12.32 Memory free next to the models already loaded

**Status:** built and tested with a real model
**What it does.** For fitting (S-12.33), the offload planner (S-12.42) and the room check of S-10.12, each running model holds card memory by its plan: its whole card part when its plan put every layer on the card, and at most the budget when the model server spread it; split evenly over the cards it was planned on. A model with layers set by hand, a model running on the processor (S-13), the default embedding model (S-10.13) and an entry's `vram_gb` (S-11.25) hold nothing. For each card that does not share the computer's memory and reports a total, free memory = the smaller of its measured free memory and its total − what the other running models hold on it. Cards that share the computer's memory keep their measured free memory, which already counts the other models. Then S-12.26 applies. `vram_gb` in `GET /admin/status` (S-10.24) is the sum of what running models hold, in GB.
**Inputs.** The running models' plans; the cards.
**Outputs.** Free memory per card next to the loaded models; the held memory.
**Errors.** None.
**Related.** S-10.12, S-10.13, S-10.24, S-11.25, S-12.26, S-12.33, S-12.42, S-13.

### S-12.33 When a load is fitted

**Status:** built and tested with a real model
**What it does.** Every load of a local model (by a request, a load route call or the start-up profile) is fitted to the graphics card, unless its layers are set by hand (S-11.6, S-11.7: a whole number from 0 up, or `-ngl`, `--gpu-layers`, `--n-gpu-layers`, `--fit` or `-fit` in `extra_args`), `gpu_layers` is −1 (S-10.29), or it runs on the processor (S-13). To fit, the cards are detected afresh (S-12.9) and narrowed to the model's `gpus`; the budget is the total usable memory next to the loaded models (S-12.26, S-12.32), less 320 MiB on `cuda` and `rocm` builds. No plan is made when no card is left, the model file's header cannot be read, an adapter file cannot be read, or the budget is 0: the model server then starts with its own fitting (`--fit on`) and, unless a context is set, its own context (S-11.4).
**Inputs.** The load's settings; the cards; the header.
**Outputs.** A plan (S-12.34, S-12.35), or none.
**Errors.** None: fitting never refuses a load.
**Related.** S-10.29, S-11.4, S-11.6, S-11.7, S-12.9, S-12.26, S-12.32, S-12.34 to S-12.38, S-13.

### S-12.34 The plan when no context is set

**Status:** built and tested with a real model
**What it does.** Memory needs are worked out as S-12.25 with a GPU share of 1 and the load's slots, memory formats, flash attention, micro-batch and offload options; the card count is the cards used. Ceiling = the model's own context (header), else the set context, else 8,192; floor = the smaller of 8,192 and the ceiling. With no context set (no `context`, no `-c` or `--ctx-size` in `extra_args`): for slots from the asked-for number (`parallel`, else 1) down to 1, the largest multiple of 256 up to the ceiling whose card part fits the budget is found; the first that reaches the floor wins, and the model starts with that context, those slots, and every layer on the card. When none does, it starts with the floor as its context and the model server's own fitting, `fit` is `partial`, and the warning is `This model does not fit fully in the graphics card's memory, so llama.cpp will keep part of it in RAM and generation will be slower.`; `max_context` is then the largest that fits with the asked-for slots, or `null`. The 8,192 floor: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** As S-12.33.
**Outputs.** The planned context, slots and placement.
**Errors.** None.
**Related.** S-11.4, S-12.25, S-12.33, S-12.37.

### S-12.35 The plan when a context is set

**Status:** built and tested with a real model
**What it does.** A context C that is set (S-11.4) is never shortened. For slots from the asked-for number down to 1, when C's card part fits the budget, the model starts with C, those slots and every layer on the card. When none fits, it starts with C and the model server's own fitting, `fit` is `partial`, with S-12.36's warning. When a plan fits, `max_context` is the largest multiple of 256 up to the larger of the ceiling and C that fits with the chosen slots.
**Inputs.** As S-12.33.
**Outputs.** The planned slots and placement.
**Errors.** None.
**Related.** S-11.4, S-12.33, S-12.36, S-12.37.

### S-12.36 The warning when a set context does not fit

**Status:** built, tested with the fake server only
**What it does.** `A context of <C> tokens does not fit in this GPU's memory with this model. The largest that fits is <M> tokens. The GPU cannot hold it, so layers will be moved to the CPU and generation will be slower. Lower the context to <M> or less, or leave it unset.` (numbers with thousands separators); when nothing fits, without the sentence naming M and without "to <M> or less" (`... with this model. The GPU cannot hold it, so ...`). When the memory format is `f16` and C would fit with `q8_0`, followed by ` Setting the KV cache to q8_0 makes this context fit without shortening it.` The warning is also written to the log.
**Inputs.** The plan.
**Outputs.** `memory_warning` (S-12.37).
**Errors.** None.
**Related.** S-12.35, S-12.37.

### S-12.37 How a plan reaches the model server, and the load report

**Status:** built and tested with a real model
**What it does.** The planned context is passed as `-c`; fewer slots as `--parallel`; every layer on the card as `--n-gpu-layers all --fit off`, after the Gateway's default `--fit on` and before `extra_args` (whose own options still win, S-11.3). These are llama.cpp's options (llama-server README). The load route's answer (S-10.5), the model's entry in `/admin/status` (S-10.25) and its library row (S-9.7) carry:
- `fit`: `gpu` when every layer was put on the card and that start worked; `partial` when a plan was made otherwise; `null` without a plan or on the processor (S-13);
- `memory_warning`: the plan's warning, then any other section's (S-12.44, S-12.46, the refused-token notice of S-17.7, S-17.34, S-18.39) after a space, or `null`;
- `fit_retries`: S-12.38's steps used, in order;
- `context` and `max_context` (S-10.25); `gpus`: the cards the model was started on, or `null`;
- `n_cpu_moe` and `expert_layer_count` (S-12.39); `offload_plan` (S-12.43).
For a model that is not running these are `null` (and `[]`).
**Inputs.** The plan.
**Outputs.** The options and report fields above.
**Errors.** None.
**Related.** S-9.7, S-10.5, S-10.25, S-11.3, S-11.12, S-12.34 to S-12.36, S-12.38, S-12.39, S-12.43, S-12.44, S-13.

### S-12.38 Retries after running out of graphics memory

**Status:** built, tested with the fake server only
**What it does.** A start counts as out of memory when the model server exits during the load and a line of its last output (lower-cased) holds one of `out of memory`, `failed to allocate`, `cudamalloc failed`, `hiperroroutofmemory`, `vk_error_out_of_device_memory` and one of `cuda`, `hiperror`, `hipmalloc`, `ggml_backend_hip`, `rocm`, `vulkan`, `vk_`, `metal`, `sycl`, `oneapi`, `musa`, `gpu`, `device memory` (words from the vendors' own errors, such as Vulkan's `VK_ERROR_OUT_OF_DEVICE_MEMORY`; the choice of words: **Flag: only source is Studio (for the later legal check)**). It is then started again with the next of these steps that applies, each keeping the earlier ones, at most 3 retries (4 starts) in all: (1) when every layer was put on the card, that is dropped (`fit_on`); else, when the model server's own fitting was on, `--fit off` (`fit_off`); (2) with more than one slot, `--parallel 1` (`one_slot`); (3) `--flash-attn off` (`flash_attention_off`); (4) with a projector, `--no-mmproj-offload` (`projector_on_cpu`). A start with an offload plan that fails is retried as S-12.43 says, counting among these. Any other failure, or out of memory with no step left, fails the load (502 `model_load_failed` with the model server's last output, S-10.28). A start with a helper model that fails, for any reason, is first started once more without the helper (S-15.25), before any of these steps; the processor replay comes after all of them (S-13.37). The order of the steps: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** The model server's exit and output.
**Outputs.** Starts with safer settings; `fit_retries`.
**Errors.** As S-10.28.
**Related.** S-10.28, S-11.8, S-12.37, S-12.43, S-13, S-15.

### S-12.39 Experts kept in the computer's memory: `n_cpu_moe`

**Status:** built and tested with a real model
**What it does.** `n_cpu_moe`, a whole number from 0 to 2147483647, is how many of a mixture-of-experts model's expert layers keep their experts in the computer's memory while the rest of each layer goes on the card; 0 means none. It is a key of the model's entry and a load route field (S-11.1, kept as S-10.6 says). It applies only when the load's layers are set by hand (S-11.6, S-11.7); otherwise nothing is passed and fitting decides. Expert layers: `block_count` less `leading_dense_block_count` (0 when absent) when `expert_count` is above 0, else 0. At launch, right after `--n-gpu-layers <n> --fit off`: `--n-cpu-moe <leading dense layers + the smaller of n_cpu_moe and the expert layers>` (llama.cpp counts from layer 0, and the leading dense layers have no experts); nothing when `n_cpu_moe` is 0, the model has no expert layers or its header cannot be read. `--n-cpu-moe`, `-ncmoe`, `--cpu-moe` or `-ot` in `extra_args` are still passed after it and win. The load report has `n_cpu_moe` (the number asked for when `--n-cpu-moe` was passed, else 0) and `expert_layer_count` (0 for a dense model or an unreadable header). `n_cpu_moe` counts toward `reload_required` (S-10.7) only while layers are set by hand; 0 and left out are the same.
**Inputs.** `n_cpu_moe`; the header.
**Outputs.** The option; the report fields.
**Errors.** Not a whole number in range: `` `n_cpu_moe` must be a whole number from 0 to 2147483647 ``; `true` or `false`: `` `n_cpu_moe`: Expected a number, got a boolean. `` On the load route 400 `invalid_load_settings` (S-11.2); in the configuration a problem of S-2.4.
**Related.** S-2.4, S-10.6, S-10.7, S-11.1, S-11.2, S-11.6, S-11.7, S-12.28, S-12.37.

### S-12.40 The offload planner: when it runs

**Status:** built, tested with the fake server only
**What it does.** An experimental planner, off by default, that keeps every layer on the card and moves only some blocks' experts to the computer's memory, for a model that does not fit wholly on the card. It is on when the environment variable `RUNVIL_SMART_OFFLOAD` is `1`, `true`, `yes`, `on` or `enabled` (letter case and surrounding spaces ignored), read at each load; otherwise loads are exactly as without it. It runs only when a load's plan is `partial` (S-12.34, S-12.35). It declines, the load going on with the model server's own fitting and a log line saying why, when: the build is Metal; any card used shares the computer's memory; `extra_args` or the environment (the model's `env`, then the Gateway's) already place tensors or devices (`-ot`/`--override-tensor`, `-cmoe`/`--cpu-moe`, a positive `-ncmoe`/`--n-cpu-moe` or `-ncffn`/`--n-cpu-ffn`, `-ngl`/`--gpu-layers`/`--n-gpu-layers`, `--device`/`-dev`, `--main-gpu`/`-mg`, `-devd`/`--device-draft`/`--spec-draft-device`, `-sm`/`--split-mode` `row` or `tensor`, `--fit`/`-fit`, a non-empty `--rpc`, `-fitt`/`--fit-target`; or `LLAMA_ARG_OVERRIDE_TENSOR`, `LLAMA_ARG_CPU_MOE` on, a positive `LLAMA_ARG_N_CPU_MOE` or `LLAMA_ARG_N_CPU_FFN`, `LLAMA_ARG_N_GPU_LAYERS`, `LLAMA_ARG_DEVICE`, `LLAMA_ARG_MAIN_GPU`, `LLAMA_ARG_SPLIT_MODE` `row`, `tensor` or `none`, `LLAMA_ARG_FIT`, `LLAMA_ARG_RPC`, `LLAMA_ARG_FIT_TARGET`); `--parallel`, `-np` or `--n-parallel` in `extra_args` above the planned slots; the Gateway cannot tell well enough what the model, its conversation memory, the cards, the free computer memory, the card shares (`-ts`/`--tensor-split`, else `tensor_split`, unreadable or fewer shares than cards) or the adapters need (S-12.41); adapters or a helper model are present with more than one card; or `-C`/`--cpu-mask`/`-Cr`/`--cpu-range` are in `extra_args`, or `-t`/`--threads` is above the computer's physical cores.
**Inputs.** `RUNVIL_SMART_OFFLOAD`; the plan; the options and environment.
**Outputs.** The planner runs or declines.
**Errors.** None: declining is never an error.
**Related.** S-12.34, S-12.35, S-12.41 to S-12.43.

### S-12.41 The offload planner: the model's layout

**Status:** built, tested with the fake server only
**What it does.** What the planner may move, and when it must stay out:
- **Movable:** only the routed-expert weights of whole layer blocks (the GGUF tensors `blk.<i>.ffn_up_exps.weight`, `ffn_gate_exps.weight`, `ffn_down_exps.weight`, `ffn_gate_up_exps.weight` and their `chexps` forms); for a model without experts, a block's feed-forward weights (`ffn_up.weight`, `ffn_gate.weight`, `ffn_down.weight`); and, last of all, the output head (`output.weight`). Everything else in a block stays on the card; the input embeddings stay in the computer's memory, as llama.cpp places them. Tensor names follow llama.cpp's GGUF naming (https://github.com/ggml-org/llama.cpp).
- **Stays out (declines, S-12.40):** a split model (`split.count` above 1), and any model whose header and tensor list do not let the Gateway size every tensor, the layers and the conversation memory with confidence (for example a per-layer list of KV heads, a tensor type llama.cpp does not list, or sizes too large to be real).
The sizes it works from are those of the memory estimate (S-12.20 to S-12.23) and the file's own tensor list.
**Inputs.** The header and tensor list.
**Outputs.** The layout, or incomplete.
**Errors.** None.
**Related.** S-12.18, S-12.21, S-12.40, S-12.42.

### S-12.42 The offload planner: the plan and the launch

**Status:** built, tested with the fake server only
**What it does.** What the planner decides and guarantees:
- **Never worse on quality:** the context is the one the plan starts with (at most the model's own) and is never shortened; the memory format is never made smaller.
- **Room to spare:** the plan must leave each card the same safety room as the fit check (S-12.26, next to the models already loaded, S-12.32) plus what the model server needs there as the context fills (S-12.23), and must account for the projector (unless `--no-mmproj-offload`), adapters, a helper model and the extra cost of each card after the first. With several cards, each card must fit its own share of the layers as llama.cpp splits them (by free memory, or by the shares given).
- **Moves little:** when everything fits, nothing moves; otherwise it moves the movable weights of as few whole blocks as it reasonably can, and the output head only when blocks alone are not enough.
- **Or stays out:** when even moving everything movable would not fit, nothing moves and the planner declines (the load goes on with the model server's own fitting).
How the blocks are chosen, and the exact budget, are the builder's design. When something moves, the launch has `--n-gpu-layers all --fit off` and one `-ot <pattern>=CPU` per pattern (llama.cpp's `--override-tensor`), after the Gateway's own `--fit on` and before `extra_args`: `^blk\.(<i>|<j>|...)\.ffn_(up|gate|down|gate_up)_(exps|chexps)\.weight$` for the chosen blocks (`ffn_(up|gate|down)\.weight$` for a model without experts; `\d+` instead of the list when every movable block moves and none were left out), and `^output\.weight$` for the output head. Such a launch is not "wholly on a card of its own" (S-11.12).
**Inputs.** The layout; the cards; the plan.
**Outputs.** The options above, or no plan.
**Errors.** None.
**Related.** S-11.12, S-12.22, S-12.23, S-12.26, S-12.32, S-12.40, S-12.41, S-12.43.

### S-12.43 The offload planner: report and retry

**Status:** built, tested with the fake server only
**What it does.** The load report's `offload_plan` (S-12.37; `null` without one) is `{"context", "override_tensor_patterns", "blocks_in_ram", "output_head_in_ram", "gpu_bytes", "ram_bytes", "predicted_slowdown_ms", "reason"}`: `gpu_bytes` needed less moved; `ram_bytes` the input and per-layer embeddings plus the moved bytes (plus the conversation memory with `-nkvo`); `reason` a short explanation. `fit` stays `partial`, with S-12.34's or S-12.36's warning. `predicted_slowdown_ms` is a rough prediction, in milliseconds per generated token, of what moving those weights costs, from a simple cost model of the builder's design; it must grow with the bytes moved (counting, for experts, only the share used per token), and with fewer processor threads (`-t`/`--threads` when set, else the physical cores). A launch with a plan that fails while starting, for any reason, is started again without it, with the model server's own fitting: `fit_retries` gets `offload_plan_dropped` and `offload_plan` is `null`; later failures follow S-12.38's later steps, within its 4 starts.
**Inputs.** The plan; the start's outcome.
**Outputs.** `offload_plan`; the retry.
**Errors.** As S-12.38.
**Related.** S-12.34, S-12.36 to S-12.38, S-12.42.

### S-12.44 The Windows virtual-memory warning

**Status:** built, tested with the fake server only
**What it does.** On Windows, after a model has started on the card (not on the processor, S-13) with a `cuda`, `rocm` or `vulkan` build, the Gateway reads the model server's private commit less its private working set ("untouched", in MiB, rounded down) and the system's commit limit less the commit in use ("headroom", in MiB), from Windows' own figures for the process's private commit and working set and the system's commit limit and total (available on Windows 10 1809 or later). When untouched is at least 2,048 and headroom below 4,096, `memory_warning` (after the plan's warning and a space, or alone) gets: `On Windows the GPU driver reserves system commit for the model's GPU memory: llama-server holds about <untouched ÷ 1024, 1 decimal> GiB of commit it never uses in RAM, and only <headroom ÷ 1024, 1 decimal> GiB of commit is left on this system. The Gateway cannot release it, and when the commit limit runs out other apps can fail to start or crash. Let Windows manage the page file size, or raise it by at least <untouched ÷ 1024, rounded up> GiB, under System > About > Advanced system settings > Performance > Advanced > Virtual memory.` It is also logged. Anything unreadable: no warning; a load never fails because of it. Other systems: nothing is measured. The 2,048 and 4,096 MiB thresholds: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** Windows' memory counters.
**Outputs.** The warning, or none.
**Errors.** None.
**Related.** S-12.37, S-13.

### S-12.45 AMD built-in graphics that share the computer's memory

**Status:** planned, not yet built
**What it does.** A graphics chip built into an AMD processor is recognized as sharing the computer's memory, as Intel's and Apple's are (S-12.26), so its estimates, fitting and offload decisions budget it from the computer's free memory instead of treating it as a card with memory of its own.
**Inputs.** The detected cards.
**Outputs.** `integrated: true` for such chips, and the shared-memory budget.
**Errors.** None.
**Related.** S-12.4 to S-12.6, S-12.26, S-12.46.

### S-12.46 Advice to give built-in graphics more memory

**Status:** planned, not yet built
**What it does.** When a model does not fit on an AMD processor's built-in graphics because little memory is set aside for it, the load report's `memory_warning` advises raising the graphics memory set aside in the computer's firmware (BIOS or UEFI) settings.
**Inputs.** The cards; the plan.
**Outputs.** The advice in `memory_warning`.
**Errors.** None.
**Related.** S-12.37, S-12.45.

### S-12.47 Live card use

**Status:** planned, not yet built
**What it does.** For NVIDIA and AMD cards, each card in `GET /admin/system` also shows how busy it is (percent), its temperature and its power draw, read live; `null` for other cards.
**Inputs.** The cards.
**Outputs.** Live fields per card.
**Errors.** None.
**Related.** S-12.3, S-12.4, S-12.10.

### S-12.48 Splitting one model across cards by tensors

**Status:** planned, not yet built
**What it does.** A per-model choice `split_mode` (`layer`, the default with several cards, or `tensor`) lets one model be split across several cards by tensors instead of by layers (llama.cpp's `--split-mode`), which is faster on several cards; the estimate and fitting count it.
**Inputs.** `split_mode`; the chosen cards.
**Outputs.** The model split as chosen.
**Errors.** A value other than `layer` or `tensor`: a problem of S-2.4 or 400 `invalid_load_settings`.
**Related.** S-12.16, S-12.50.

### S-12.49 The fewest cards that fit

**Status:** planned, not yet built
**What it does.** When no cards are chosen and several are detected, fitting tries the fewest cards first (one, then two, and so on) and starts the model on the smallest set it fits on wholly, so a small model stays on one card.
**Inputs.** The cards; the plan.
**Outputs.** The cards used, shown in the load report's `gpus`.
**Errors.** None.
**Related.** S-12.16, S-12.33, S-12.37.

### S-12.50 More of the estimate

**Status:** planned, not yet built
**What it does.** The memory estimate also prices helper-model decoding (its helper's draft depth and memory format, and its working memory), conversation checkpoints, the batch size, splitting by tensors (S-12.48), memory pools per slot or shared, full sliding-window caches, and the model server's own slot count as the default; and the version estimate (S-12.30) also takes a folder or file in place of a repo. Today those parts are not priced and the fields are ignored.
**Inputs.** The extra settings.
**Outputs.** Extra figures in the estimate.
**Errors.** As S-12.29.
**Related.** S-12.19, S-12.29, S-12.30, S-12.48.

### S-12.51 An estimate before downloading

**Status:** planned, not yet built
**What it does.** The version estimate (S-12.30) gives real numbers for a version that is not downloaded yet, from its GGUF header read from Hugging Face (the first part of the file only), so a user can see whether a version fits before downloading it.
**Inputs.** `repo` and `version`.
**Outputs.** As S-12.30, for a version not on disk.
**Errors.** As S-12.30; Hugging Face unreachable: every figure `null`.
**Related.** S-12.30, S-17, S-18.

## 13. llama.cpp: install, update, builds, fallback

This section covers where the Gateway finds the model server program, and how it installs, checks, updates and switches its own copy of llama.cpp, taken only from llama.cpp's official releases on GitHub, never from a fork's or another app's builds. Nothing outside the program's own llama.cpp folder is ever installed into, replaced or deleted, and nothing in it changes unless someone starts an install, update or switch, with one exception: when no model server program is found at all, the Gateway installs llama.cpp by itself into that folder while it is empty (S-13.41). It also covers the processor fallback: one retry on the processor when an automatically chosen graphics-card build crashes or hangs while a model starts. The command-line option is S-1.6, the install route behind the Settings page's button S-13.42; which graphics library a build uses is S-12.1.

### S-13.1 Where the model server program is looked for

**Status:** planned, not yet built
**What it does.** The Gateway picks the model server program once, at start-up (S-1.1, S-1.4), and again after an install, update or switch (S-13.25, S-13.33, S-13.41, S-13.42). The program is `llama-server.exe` on Windows and `llama-server` elsewhere. The first of these that applies wins:
1. `[local] llama_server_path`: used if it is a file; set but missing is an error (no fallback).
2. `RUNVIL_LLAMA_SERVER` (ignored if empty), standing in for the setting when the file leaves it out (S-2.2): used if it is a file; otherwise read as a folder and searched in `<dir>/`, `<dir>/build/bin/`, `<dir>/build/bin/Release/`, in that order; nothing there is an error (no fallback).
3. The program's own llama.cpp install (S-13.2): the program its install record names, when the record exists and that file is there.
4. Each folder on `PATH`, in order.
The Gateway never looks in another app's install folder or private folder: a setting or variable naming one is refused (S-2.19), and a `PATH` folder inside one is skipped without being read. The paths in steps 1 and 2 also get S-2.18's check. The choice is logged as `using llama-server at <path>`.
**Inputs.** `[local] llama_server_path`, `RUNVIL_LLAMA_SERVER`, `<cache_dir>/llama.cpp`, `PATH`.
**Outputs.** The program in use, and where it came from (S-13.22).
**Errors.** The setting names no file: `local.llama_server_path is set to <path> but no file is there`. The variable finds nothing: `RUNVIL_LLAMA_SERVER is set to <path> but no llama-server is there`. Nothing found: `could not find llama-server: set [local] llama_server_path in gateway.toml or the RUNVIL_LLAMA_SERVER environment variable`. None of these stops the Gateway; each becomes the reason local loads fail (S-1.4).
**Related.** S-1.1, S-1.4, S-2.2, S-2.18, S-2.19, S-13.2, S-13.22.

### S-13.2 The program's own llama.cpp install and its record

**Status:** built and tested with a real model
**What it does.** The program's own llama.cpp install is the folder `<cache_dir>/llama.cpp` (S-2.16), which only a hand edit can move (S-2.11) and which may not overlap the Hugging Face cache (S-2.20). An install writes a record, `runvil-llama.json`, inside it: `tag` (the release), `backend` (`cpu`, `cuda`, `rocm`, `vulkan` or `metal`), `asset` (the build file's name), `sha256`, `size_bytes`, `binary` (the program's path relative to the folder, with `/`), `installed_at` (UTC, `YYYY-MM-DDTHH:MM:SSZ`), `backend_choice` (S-13.19) and, when set, `backend_choice_unavailable: true`. Beside the folder, and only there, the Gateway uses three working folders of its own: `<cache_dir>/llama.cpp.download`, `<cache_dir>/llama.cpp.staging` and `<cache_dir>/llama.cpp.rollback`.
**Inputs.** `[local] cache_dir`.
**Outputs.** The install and its record.
**Errors.** None of its own; a record that is missing or cannot be read means the folder is not counted as an install (S-13.1).
**Related.** S-2.11, S-2.16, S-2.20, S-13.1, S-13.14, S-13.19.

### S-13.3 Builds come only from llama.cpp's official releases

**Status:** planned, not yet built
**What it does.** Every build the Gateway installs comes from the official llama.cpp project's releases on GitHub, `https://github.com/ggml-org/llama.cpp/releases`: the release list and release details from `<api>/repos/ggml-org/llama.cpp/releases` (S-13.8), and the files from those releases' own download addresses. Builds published by a fork of llama.cpp, by another app, or anywhere else are never installed, and a program in another app's folder is never used (S-13.1).
**Inputs.** None.
**Outputs.** None of its own.
**Errors.** None of its own.
**Related.** S-13.4, S-13.7, S-13.8.

### S-13.4 Which release is installed

**Status:** planned, not yet built
**What it does.** llama.cpp publishes its ready-made builds in releases tagged `b<number>`. Unless a tag is asked for (`--llama-tag`, S-1.6), "the latest release" is the newest release tagged `b<number>`, by publication date, that is not a draft and has at least one build file. GitHub marks these releases as prereleases, so that mark is not used. "Update available" and updates follow this newest build release, not a slower stable channel (the owner's decision). A tag asked for must name such a release; a tag with characters other than ASCII letters, digits, `.`, `_` and `-` is refused without asking GitHub. A switch (S-13.33) reads the installed release itself by its tag, however old.
**Inputs.** `--llama-tag`; for a switch, the record's `tag`.
**Outputs.** One release and its files.
**Errors.** No such release: `llama.cpp has no published release` or `no published llama.cpp release is tagged <tag>` (a draft, or a release without build files, counts as missing).
**Related.** S-1.6, S-13.3, S-13.8, S-13.33.

### S-13.5 Looking at this computer's graphics hardware

**Status:** built and tested with a real model
**What it does.** Before choosing a build, the Gateway looks at the graphics hardware once per run (not on macOS): `nvidia-smi --query-gpu=compute_cap --format=csv,noheader` gives each NVIDIA card's generation, and when there is one, plain `nvidia-smi` gives the driver's CUDA version (the first `CUDA ... Version: X.Y`); on Windows, the names of the display adapters Windows reports (15-second limit); on Linux, each `/sys/class/drm/*/device/vendor` (`0x8086` Intel, `0x1002` AMD, `0x10de` NVIDIA). A name containing `intel` means Intel; `amd` or `radeon` means AMD (letter case ignored). For AMD, `hipinfo` (on `PATH`, Windows) or `rocminfo` (on `PATH`, else `/opt/rocm/bin/rocminfo`) is run, and every `gfx...` word in its output is an AMD target. A tool that is missing, fails or times out adds nothing. `RUNVIL_NVIDIA_SMI` names `nvidia-smi` as in S-12.3.
**Inputs.** The tools above.
**Outputs.** NVIDIA generations and CUDA version; whether Intel or AMD graphics are present; AMD targets.
**Errors.** None.
**Related.** S-12.3, S-13.6.

### S-13.6 Choosing the backend

**Status:** built and tested with a real model
**What it does.** The backend is the one asked for (`--backend`, or the routes' `backend`), else the remembered choice (S-13.19), else automatic: macOS: `metal`; any NVIDIA card: `cuda`; AMD with a target ROCm's tools see: `rocm`; Intel or AMD: `vulkan`; otherwise `cpu`. On macOS with Apple Silicon, `cpu` means `metal`. `auto` asks for the automatic choice. On the owner's laptop (Intel Arc 140V) the automatic choice is `vulkan`.
**Inputs.** The hardware (S-13.5); the backend asked for; the record.
**Outputs.** One of `cpu`, `cuda`, `rocm`, `vulkan`, `metal`.
**Errors.** Another value: `unknown llama.cpp backend "<x>"; choose one of auto, cpu, cuda, rocm, vulkan, metal`. CUDA without an NVIDIA card `nvidia-smi` can see: `a CUDA build needs an NVIDIA card that nvidia-smi can see`. ROCm without an AMD target: `a ROCm build needs an AMD card that ROCm's tools (rocminfo or hipinfo) can see`.
**Related.** S-13.5, S-13.7, S-13.19.

### S-13.7 Picking the build file from the release

**Status:** planned, not yet built
**What it does.** The release's build files are named `llama-<tag>-bin-<system>.zip` or `.tar.gz` (llama.cpp's own names). For the backend chosen (S-13.6) the `<system>` part is:

| Computer | `cpu` | `vulkan` | `cuda` | `rocm` | `metal` |
|---|---|---|---|---|---|
| Windows x64 | `win-cpu-x64` | `win-vulkan-x64` | `win-cuda-<version>-x64` | `win-rocm-<version>-x64` | none |
| Windows arm64 | `win-cpu-arm64` | `win-vulkan-arm64` | `win-cuda-<version>-arm64` | none | none |
| Linux x64 | `ubuntu-x64` | `ubuntu-vulkan-x64` | `ubuntu-cuda-<version>-x64` | `ubuntu-rocm-<version>-x64` | none |
| Linux arm64 | `ubuntu-arm64` | `ubuntu-vulkan-arm64` | `ubuntu-cuda-<version>-arm64` | none | none |
| macOS arm64 | `macos-arm64` | none | none | none | `macos-arm64` |
| macOS x64 | `macos-x64` | none | none | none | `macos-x64` |

Among CUDA builds, the one with the highest CUDA version whose major number is at most the driver's (S-13.5); among ROCm builds, the highest version. When the backend was chosen automatically and the release has no such build for this computer, the next of `vulkan`, then `cpu`, that it has is used. A CUDA build comes with NVIDIA's libraries (S-13.17). The update check's `update_size_bytes` (S-13.24) is the size of the build this rule would pick from the latest release for the installed backend.
**Inputs.** The release's files; the backend; the operating system and processor.
**Outputs.** One build file (and, for CUDA, its libraries' file).
**Errors.** A backend asked for or remembered that has no build: `no <backend> build of llama.cpp is published for this computer (<os> <arch>) in release <tag>`. A file listed but not downloadable: `release <tag> lists <asset> but doesn't have it`.
**Related.** S-13.4, S-13.6, S-13.11, S-13.17, S-13.24.

### S-13.8 Asking GitHub

**Status:** built and tested with a real model
**What it does.** The GitHub API address is `https://api.github.com`, or `RUNVIL_GITHUB_API_URL` (for tests). A token in `GH_TOKEN` or `GITHUB_TOKEN` is sent as a bearer token only to `api.github.com` itself, over https on port 443, never to another host and never with a file download. Requests ask for `application/vnd.github+json`.
**Inputs.** `GH_TOKEN`, `GITHUB_TOKEN`, `RUNVIL_GITHUB_API_URL`.
**Outputs.** Release lists and details.
**Errors.** 403 or 429: `GitHub refused the request (<status>); it may be rate limiting. Set GH_TOKEN to a GitHub token and try again`. Other failures: `GitHub answered <status> ...`.
**Related.** S-13.4, S-13.9.

### S-13.9 GitHub's rate limit

**Status:** built, tested with the fake server only
**What it does.** A GitHub API answer 403 or 429 starts a hold when it is a rate limit: a 429, a `Retry-After` header, `X-RateLimit-Remaining: 0`, or (a 403 without either) `rate limit` or `abuse detection` in the first 2048 bytes of the body, letter case ignored. Its length: `Retry-After` seconds, else `X-RateLimit-Reset` less now, else 15 minutes (also when a number cannot be read), kept between 0 and 1 hour; a hold is never shortened. While it lasts, the update check, the build list, the switch's release lookup and the release notes do not call GitHub. The installs' own lookups (the command, the update, the switch's install step) do not check it.
**Inputs.** GitHub's answers.
**Outputs.** The hold.
**Errors.** The latest-release lookup's error during a hold: `GitHub is rate limiting the Gateway's requests; asking again in <s> s` (kept 60 seconds, as S-13.23).
**Related.** S-13.8, S-13.23, S-13.28.

### S-13.10 The large-download confirmation

**Status:** planned, not yet built
**What it does.** A build whose download (with its libraries, S-13.17) is over 1,000,000,000 bytes is not downloaded unless the install is confirmed: `--confirm-large` on the command line, `confirm_large: true` on the routes (update, switch and install, S-13.25, S-13.32, S-13.42). Nothing is downloaded before this check. A switch to the build already installed is not checked. The automatic first install (S-13.41) is not checked either: it asks nobody and never waits for an answer, so it downloads the build it picked whatever its size, and its size is shown in its progress.
**Inputs.** The build's size; the confirmation.
**Outputs.** None of its own.
**Errors.** `the <backend> build is <N> GB, over the 1 GB limit; ask again with confirm_large to download it`.
**Related.** S-1.6, S-13.25, S-13.32, S-13.41, S-13.42.

### S-13.11 Checking the download against GitHub's checksum

**Status:** planned, not yet built
**What it does.** Each file is checked against the SHA-256 GitHub publishes for that release file (its `digest`, `sha256:<64 hex digits>`, in the release details), compared in lower case. A file whose checksum differs is downloaded once more; still different, it is refused and the download folder removed. A file without a published SHA-256 is never installed.
**Inputs.** The release details; the downloaded bytes.
**Outputs.** Checked files.
**Errors.** `no published SHA-256 for <asset>; not installing an unchecked build`. `<asset> checksum mismatch after retry: expected=<x> actual=<y>`.
**Related.** S-13.7, S-13.12.

### S-13.12 Downloading and unpacking

**Status:** built and tested with a real model
**What it does.** The files are downloaded into `<cache_dir>/llama.cpp.download` (emptied first), with progress, then unpacked into `<cache_dir>/llama.cpp.staging` (emptied first): `.zip` (Unix permissions kept) or `.tar.gz`/`.tgz`. An entry that would land outside the staging folder is refused. The download folder is then removed.
**Inputs.** The build files.
**Outputs.** The unpacked build in the staging folder.
**Errors.** A download or unpacking failure ends the install, with the old install left in place (S-13.14).
**Related.** S-13.11, S-13.13, S-13.14.

### S-13.13 Trying the new build

**Status:** built and tested with a real model
**What it does.** The shallowest `llama-server` program in the staging folder (searched breadth first, folders in name order) is run with `--version` (60-second limit). Only a build that starts is put in place; the record (S-13.2) is then written in the staging folder.
**Inputs.** The staging folder.
**Outputs.** A tried build.
**Errors.** No program: `the build has no llama-server`. It fails to start: the staging folder is removed; `the new llama-server failed to start (<status>): <output>`.
**Related.** S-13.2, S-13.12, S-13.14.

### S-13.14 Putting the new build in place safely

**Status:** built and tested with a real model
**What it does.** An old `<cache_dir>/llama.cpp.rollback` is removed; the current install folder, if any, is renamed to `llama.cpp.rollback`; the staging folder is renamed to `llama.cpp`; then the rollback folder is removed. If the second rename fails, the old install is renamed back. Each rename or removal is retried up to 8 times over about 6 seconds while the system answers "access denied" or "in use" (an antivirus, or Windows still releasing a program just run). These are the only folders an install deletes.
**Inputs.** The staging folder; the current install.
**Outputs.** The new build in `<cache_dir>/llama.cpp`.
**Errors.** `moving the old build aside (<reason>); is a llama-server from it still running?`; `putting the new build in place at <folder> (<reason>)`, with the old build put back.
**Related.** S-13.2, S-13.13, S-13.15.

### S-13.15 Repairing an interrupted install

**Status:** built, tested with the fake server only
**What it does.** At start-up (step 6 of S-1.1) and before every install, when `<cache_dir>/llama.cpp` does not exist but `<cache_dir>/llama.cpp.rollback` holds an install record, the rollback folder is renamed back to `llama.cpp`, before anything else, and a warning is logged. So a crash between the two renames of S-13.14 never leaves the program without its build.
**Inputs.** The two folders.
**Outputs.** The earlier install back in place.
**Errors.** A failed rename is logged and nothing else changes.
**Related.** S-1.1, S-13.14.

### S-13.16 What the install command prints

**Status:** built and tested with a real model
**What it does.** `runvil-gateway --install-llama-cpp` (S-1.6) runs S-13.4 to S-13.15 and prints, in order: `looking at this computer's graphics hardware...`, `llama.cpp <tag> (<backend> build, <asset>, <MB> MB) into <folder>`, `downloading <asset> (<MB> MB)`, progress every 10%, `unpacking`, `trying the new llama-server`, `switching to the new build`, `installed llama.cpp <tag> (<backend>)`, `installed: <path>`. It keeps or replaces the remembered choice as S-13.19 says; `--backend auto` asks for the automatic choice. It never starts serving.
**Inputs.** S-1.6's options.
**Outputs.** The lines above; exit status 0.
**Errors.** Any failure: its message and exit status 1, with the old install left in place.
**Related.** S-1.6, S-13.4 to S-13.15, S-13.19.

### S-13.17 NVIDIA's libraries with a CUDA build

**Status:** planned, not yet built
**What it does.** llama.cpp's CUDA builds need NVIDIA's CUDA runtime libraries, which each release publishes as a separate file for the same CUDA version (`cudart-llama-bin-win-cuda-<version>-<arch>.zip` on Windows, `cudart-llama-<tag>-bin-ubuntu-cuda-<version>-<arch>.tar.gz` on Linux). A CUDA install downloads, checks (S-13.11) and unpacks that file beside the program in the same install folder, so the build runs without NVIDIA's toolkit installed. The record also names it (`runtime_asset`, `runtime_sha256`).
**Inputs.** The release's files.
**Outputs.** A CUDA install that runs.
**Errors.** The release has no libraries file for that CUDA version: that CUDA build counts as not published (S-13.7).
**Related.** S-13.7, S-13.10, S-13.11.

### S-13.18 Building llama.cpp from source

**Status:** planned, not yet built
**What it does.** When the release has no ready-made build that fits this computer, or the ready-made build fails its try (S-13.13), the Gateway can build llama.cpp from that same official release's source code, so unusual computers still get a working model server. It needs build tools already on the computer (a C++ compiler and CMake; for CUDA, NVIDIA's toolkit) and never installs them. The result is tried and put in place like a ready-made build (S-13.13, S-13.14), and the record says it was built here.
**Inputs.** The release's source; the build tools.
**Outputs.** A working install.
**Errors.** Build tools missing or the build failing: the install fails with the reason, and the old install stays.
**Related.** S-13.7, S-13.13, S-13.14.

### S-13.19 Remembering the chosen build

**Status:** built and tested with a real model
**What it does.** The record keeps `backend_choice`: the backend asked for, or `auto`. An install that names no backend (the command without `--backend`, the update without `backend`) uses the remembered choice when it is not `auto`. If the release or this computer has no build for it, the automatic build is installed (logged; the command prints `the <b> backend chosen earlier isn't available here; installing the automatic choice`) and the record keeps the choice with `backend_choice_unavailable: true`, so a later update tries it again. An install that names a backend, or `auto`, records it. A record whose `backend_choice` is `auto`, or with `backend_choice_unavailable: true`, counts as automatic for the processor fallback (S-13.35).
**Inputs.** The record; the backend asked for.
**Outputs.** The record's choice.
**Errors.** A remembered choice not among `cpu`, `cuda`, `rocm`, `vulkan`, `metal`: `this install records an unsupported llama.cpp backend choice ("<x>"); install with --backend to replace it`.
**Related.** S-13.2, S-13.6, S-13.20, S-13.35.

### S-13.20 Old records, and nothing changes unless asked

**Status:** planned, not yet built
**What it does.** An install record without `backend_choice` (written before the choice was recorded) counts, for updates, the install command and switching, as a choice of the backend it records, so an update keeps that build instead of choosing again; for the processor fallback (S-13.35) it counts as automatic. Nothing ever installs, updates, replaces or deletes a llama.cpp build unless someone starts it: the install command (S-1.6), the install route (S-13.42), an update (S-13.25) or a switch (S-13.32). The one exception is the automatic first install (S-13.41), which runs only when no model server program is found at all and only into an empty folder, so it never replaces or deletes a build. The Gateway never updates by itself, at start-up or on a schedule; the update check (S-13.24) only reports. Only the program's own folder and its three working folders (S-13.2) are changed, and no other llama.cpp install on the computer is changed or deleted. An install replaces whatever is in `<cache_dir>/llama.cpp`, including builds the existing Gateway placed there.
**Inputs.** The record.
**Outputs.** None of its own.
**Errors.** None of its own.
**Related.** S-1.6, S-13.2, S-13.19, S-13.24, S-13.25, S-13.32, S-13.35, S-13.41, S-13.42.

### S-13.21 `[local] llama_backend` from the existing format

**Status:** planned, not yet built
**What it does.** An existing `gateway.toml` may hold `[local] llama_backend` (`auto`, `cuda-blackwell`, `cuda` or `vulkan`), with which the existing Gateway chose the build it downloaded at start (C-12.3). It is accepted, kept when the file is written, and has no effect, since builds are installed only when someone asks (S-13.20); a log line at start-up says so once. The existing Gateway's own `cuda-blackwell` build is never installed or used, since it is not an official llama.cpp release (the owner's decision: official releases only, R-51); NVIDIA cards get the official `cuda` builds of S-13.7.
**Inputs.** `[local] llama_backend`.
**Outputs.** A log line.
**Errors.** Another value: a problem of S-2.4, `local.llama_backend must be auto, cuda-blackwell, cuda, or vulkan`.
**Related.** C-12.3, S-2.4, S-2.5, S-13.20.

### S-13.22 Where the program in use came from

**Status:** planned, not yet built
**What it does.** The Gateway records where the program in use came from (S-13.1): `config_file` (`[local] llama_server_path`), `env` (`RUNVIL_LLAMA_SERVER`), `own` (the program's own install), `path` or `none`. Only `own` can be updated or switched; only `path` and `none` can be installed by the install route (S-13.42). Otherwise the reason is: `config_file`: `llama_server_path in gateway.toml names the llama-server to use; the Gateway only updates its own install`; `env`: `RUNVIL_LLAMA_SERVER names the llama-server to use; the Gateway only updates its own install`; `path` or `none`: `the Gateway has no llama.cpp install of its own; install one from the Settings page or with runvil-gateway --install-llama-cpp`.
**Inputs.** S-13.1's result.
**Outputs.** `source` and `reason` in S-13.24 and S-13.31.
**Errors.** None of its own.
**Related.** S-13.1, S-13.24, S-13.25, S-13.31, S-13.32.

### S-13.23 The latest release, kept for a day

**Status:** built and tested with a real model
**What it does.** The latest release (S-13.4) and its build files are looked up only for the Gateway's own install (`own`), kept 24 hours after success and 60 seconds after a failure; `force_refresh=true` asks again (except during a hold, S-13.9). After an update or switch the kept answer is dropped.
**Inputs.** `force_refresh`.
**Outputs.** The latest release.
**Errors.** A failure is kept as the lookup's `error`.
**Related.** S-13.4, S-13.9, S-13.24.

### S-13.24 Is an update available: `GET /admin/llama/update`

**Status:** built and tested with a real model
**What it does.** Reports whether the program's own llama.cpp is out of date. Reachable from this computer only (S-3.4), with the key or the sign-in cookie (S-3.6).
**Inputs.** Query `force_refresh` (`true` or `false`, optional).
**Outputs.** 200 with `supported`, `reason` (null when supported), `source` (S-13.22), `release_repo` (`ggml-org/llama.cpp`), `installed_tag`, `installed_at`, `backend` (from the record, or null), `latest_tag`, `update_available`, `stale`, `age_days`, `update_size_bytes` (S-13.7), `error` and `job` (S-13.26). The latest release is looked up only when supported; if that fails, `error` holds the reason and the rest stays null or false.
- `update_available`: no when either tag is empty or both are the same; the build number is the digits after a leading `b`; when both have one and they differ, yes only if the latest's is higher (never a downgrade); with the same number, yes only if the latest tag is not the plain `b<number>`; when either has none, yes.
- `age_days`: whole days from the record's `installed_at` to today (UTC dates). `stale`: an update is available and `age_days` is at least 3 (**Flag: only source is Studio (for the later legal check)**: the 3 days).
**Errors.** A keyless request: 401 (S-3.2). Another computer: 403 (S-3.4).
**Related.** S-3.2, S-3.4, S-3.6, S-13.7, S-13.22, S-13.23, S-13.26.

### S-13.25 Updating while running: `POST /admin/llama/update`

**Status:** built and tested with a real model
**What it does.** Installs the latest release into the program's own folder while the Gateway runs, and uses it from then on. Loopback only, with the key or the cookie (S-3.4, S-3.6). It refuses while a local model is answering unless `force`; otherwise it marks the job running (operation `update`), refuses new loads (S-13.27), unloads every local model (with force, cutting off any reply), and answers. In the background it looks at the hardware (once per run) and runs the install (S-13.4 to S-13.15, S-13.19) with `backend` and `confirm_large`. On success every later load uses the new program; models load with it the next time they are needed.
**Inputs.** JSON body, may be empty: `backend` (`auto`, `cpu`, `cuda`, `rocm`, `vulkan`, `metal`; left out: the remembered choice), `force` and `confirm_large` (booleans).
**Outputs.** 200 `{"started": true, "job": <job>}` once the models are unloaded. The job (S-13.26) ends `success` with `to_tag`, `reload_required: true` and the message `Updated llama.cpp from <from> to <to> (<backend>). Reload your model to use it.`, or `error` with the reason and `The update failed; the installed build was kept.`. Either way loads are allowed again, `finished_at` is set, and the kept latest release is dropped.
**Errors.** In order, each with the error envelope (C-11.1) and type `invalid_request_error`: another key in the body, or a value of the wrong kind: 400 `malformed_request`; an unknown backend: 400 `malformed_request`, `unknown llama.cpp backend ...`; not `own`: 409 `llama_update_unsupported` with S-13.22's reason; an update or switch running: 409 `llama_update_running`, `llama.cpp is already being updated`; requests in progress on a local model and no `force`: 409 `model_busy`, `<N> request(s) are being answered; wait, or update with force (which cuts them off)`. Keyless: 401; another computer: 403.
**Related.** C-11.1, S-3.4, S-3.6, S-13.19, S-13.22, S-13.26, S-13.27, S-13.34.

### S-13.26 The llama.cpp job

**Status:** planned, not yet built
**What it does.** One llama.cpp job runs at a time, shared by installs (automatic or from the install route, S-13.41, S-13.42), updates and switches, and is shown in `GET /admin/llama/update` and `GET /admin/llama/backend`: `{"state": "idle" | "running" | "success" | "error", "operation": "install" | "update" | "switch", "requested_backend", "message", "from_tag", "to_tag", "reload_required", "error", "progress", "phase", "started_at", "finished_at"}`, `idle` with nulls before the first job. `progress` goes from 0 to 0.9 while downloading (by bytes), 0.9 unpacking, 0.95 trying, 0.98 putting in place, 1.0 done; `phase` and `message` follow the install's steps (S-13.16).
**Inputs.** None.
**Outputs.** The job.
**Errors.** None of its own.
**Related.** S-13.16, S-13.24, S-13.25, S-13.31, S-13.33, S-13.41, S-13.42.

### S-13.27 Loads during an update or switch

**Status:** built, tested with the fake server only
**What it does.** While an update or switch is stopping models and installing, every new load of a local model (by a request, the load routes or `POST /models/load`) is refused; loads are allowed again as soon as the job ends, whether it succeeded or failed.
**Inputs.** None.
**Outputs.** None of its own.
**Errors.** 503, `Retry-After: 5`, type `server_error`, code `model_busy`, `llama.cpp is being updated; try again shortly` (S-10.28).
**Related.** S-10.28, S-13.25, S-13.33.

### S-13.28 Release notes: `GET /admin/llama/release-notes`

**Status:** built and tested with a real model
**What it does.** Shows what the newest release changes over the installed one, before updating. Loopback only, with the key or the cookie.
**Inputs.** Query `force_refresh` (`true`/`false`, `1`/`0`, `yes`/`no`, `on`/`off`, `t`/`f`, `y`/`n`, any letter case); `installed_tag` and `latest_tag` (optional, at most 200 characters each).
**Outputs.** 200 `{"matched", "installed_tag", "latest_tag", "changes": [{"summary", "links": [{"label", "url"}]}], "total_changes", "truncated", "release_url", "error"}`, by default `false`, null, null, `[]`, 0, `false`, null, null. Not `own`, or no record: the defaults. Otherwise `installed_tag` is the record's tag and the latest release is S-13.23's (not refreshed by `force_refresh`); if it cannot be read, only `installed_tag` is given; when the installed release is not behind it (S-13.24's rule), the answer stops there. When the query gives both tags and its `installed_tag` equals the installed one, its `latest_tag` replaces the latest. `release_url` is the newest release's page under `https://github.com/`. The changes are S-13.29's. Each release read is kept 24 hours after success; after a failure it is not asked again for 60 seconds (a copy under 24 hours old is used meanwhile); `force_refresh` asks again at most once every 30 seconds per release, and never during a hold (S-13.9). Each read has a 6-second limit; an answer over 4 MiB, not a JSON object, or not 2xx counts as no release.
**Errors.** A bad `force_refresh`: 400 `malformed_request`, `force_refresh: must be true or false`, `param` `force_refresh`. A tag over 200 characters: 400 `malformed_request`, `<name>: must be at most 200 characters`. Keyless: 401; another computer: 403.
**Related.** S-3.4, S-3.6, S-13.9, S-13.23, S-13.24, S-13.29, S-13.30.

### S-13.29 What counts as a change in the release notes

**Status:** planned, not yet built
**What it does.** Each llama.cpp build release carries one change, named on the first line of its notes. The changes listed are those of every build release published after the installed one, up to and including the newest, newest first: `summary` is that first line as plain text (Markdown links replaced by their label, backticks and `**` removed, runs of white space made one space), and `links` are the release's own page (labelled with its tag) and the `https://github.com/...` links written in that line. At most 50 are listed; `total_changes` counts them all and `truncated` is true when there are more than 50. `matched` is true when the releases between could be read; otherwise `error` is `release_notes_unavailable`.
**Inputs.** The releases between the installed and the newest.
**Outputs.** `changes`, `total_changes`, `truncated`, `matched`, `error`.
**Errors.** As above.
**Related.** S-13.28, S-13.30.

### S-13.30 Release notes are data

**Status:** built, tested with the fake server only
**What it does.** GitHub's text is returned only as JSON data (`application/json`), never as a page, so a script written in a release note stays text. Only links to `https://github.com/` are returned as links; any other link is plain text.
**Inputs.** GitHub's text.
**Outputs.** As above.
**Errors.** None.
**Related.** S-3.14, S-13.28, S-13.29.

### S-13.31 The builds this computer can use: `GET /admin/llama/backend`

**Status:** built and tested with a real model
**What it does.** Lists each backend and whether the latest release has a build of it for this computer. Loopback only, with the key or the cookie.
**Inputs.** None.
**Outputs.** 200 `{"supported", "reason", "backend" (installed), "automatic" (S-13.6's automatic choice here), "installed_tag", "backend_choice" (the remembered choice; `auto` without a record), "backend_choice_applied", "options": [{"backend", "available", "unavailable_reason", "release_tag", "asset", "download_size_bytes"}], "error", "job"}`. `options` has one entry per backend, in the order `cpu`, `cuda`, `rocm`, `vulkan`, `metal`, from S-13.7 against the latest release (empty when it cannot be read). `backend_choice_applied` is true without a record; for a backend, when it is the installed `backend`; for `auto`, when the automatic choice against the latest release is the installed `backend`.
**Errors.** Keyless: 401; another computer: 403.
**Related.** S-13.6, S-13.7, S-13.19, S-13.22, S-13.26.

### S-13.32 Switching builds: `POST /admin/llama/backend`

**Status:** built and tested with a real model
**What it does.** Switches the program's own llama.cpp to another build of the installed release (for example from the Vulkan build to the processor-only one, or back with `auto`), and remembers the choice. Loopback only, with the key or the cookie. A switch is not refused while a model answers (S-13.33).
**Inputs.** A JSON object: `backend` (`auto`, `cpu`, `cuda`, `rocm` or `vulkan`, exact text); `confirm_large` (optional boolean or null, S-13.10); other keys ignored.
**Outputs.** Always 200 `{"started", "reason", "message", "job"}`. Steps, in order: (1) a job running: `started: false`, `reason` `llama_switch_running`, `Another llama.cpp install is already running.`, the job unchanged. (2) The job is taken: `running`, operation `switch`, `requested_backend`, message `Checking the <b> llama.cpp build...`, `started_at`. Each refusal below ends it (`error`, or `success` with `progress` 1 for `llama_backend_selected`; `message` and `error` the refusal's message; `finished_at` set) and answers `started: false` with its `reason` and `message`: (3) the program comes from `[local] llama_server_path`: `llama_path_configured`, `llama_server_path in gateway.toml names the llama-server to use; the Gateway won't replace it. Switch that build yourself, or remove the setting to use the Gateway's own install.`; from `RUNVIL_LLAMA_SERVER`: `llama_path_configured`, `RUNVIL_LLAMA_SERVER names the llama-server to use; the Gateway won't replace it. Switch that build yourself, or unset it to use the Gateway's own install.`; otherwise not `own`: `llama_not_managed`, `This llama.cpp was not installed by the Gateway, so its backend cannot be switched from here. Install the Gateway's own copy with runvil-gateway --install-llama-cpp.`. (4) The latest release is looked up again (forced); failing: `llama_release_unavailable`, `Could not verify the available llama.cpp backends. Try again online.`. (5) S-13.7's build for `<b>` (or the automatic choice) against it; none: `llama_backend_unavailable`, `No <b> llama.cpp build is available for this machine.`. (6) The remembered choice equals `<b>` and is applied (S-13.31): `llama_backend_selected`, `llama.cpp is already set to <b>.`. (7) Started: message `Installing the <b> llama.cpp build...`, `from_tag` the installed tag; `started: true`, `reason` and `message` null.
**Errors.** Not a JSON object: 400 `malformed_request`, `Invalid JSON in request body: ...`; `backend` missing: 400 `malformed_request`, `backend: required field is missing`; another value: 400 `malformed_request`, `backend: must be one of auto, cpu, cuda, rocm, vulkan`; `confirm_large` not a boolean: 400 `malformed_request`, `confirm_large: must be true or false`; each with `param`, and nothing else happens. Keyless: 401; another computer: 403.
**Related.** S-3.4, S-3.6, S-13.10, S-13.19, S-13.22, S-13.26, S-13.31, S-13.33, S-13.34.

### S-13.33 The switch in the background

**Status:** built and tested with a real model
**What it does.** First, with no model stopped: the installed release is read by its tag (S-13.4), its build for `<b>` is picked (S-13.7), the large-download rule applied (S-13.10, unless it is the build already installed), and the choice and backend the record would hold are checked to be `<b>`. Any failure ends the job (`error`, `Could not switch llama.cpp to <b>; no model was stopped.`, the reason in `error`, `reload_required` false), with loads still allowed. Only then are new loads refused (S-13.27) and every local model the Gateway started unloaded with force, cutting off replies in progress; nothing else is stopped. If the build picked is the one installed, only the record is rewritten (`backend_choice` `<b>`, no `backend_choice_unavailable`; written to a new file renamed over the record). Otherwise the install runs (S-13.11 to S-13.15). **Success:** later loads use the new program; job `success`, `progress` 1, `phase` `done`, `to_tag`, `reload_required` true when a model had been loaded, message `llama.cpp is now running on <backend>.` plus ` Reload your model to use it.` when a model had been loaded. **Failure:** job `error`, message `Could not switch llama.cpp to <b>.`, the reason in `error`; the old build stays. Either way `finished_at` is set, loads are allowed again and the kept latest release is dropped.
**Inputs.** The job from S-13.32.
**Outputs.** The new build, the record, the job.
**Errors.** As above.
**Related.** S-13.4, S-13.7, S-13.10 to S-13.15, S-13.19, S-13.27, S-13.32.

### S-13.34 A request dropped before the change starts

**Status:** built, tested with the fake server only
**What it does.** If the request that started a switch ends before its background step starts, the job ends as `error` with `The request that started this llama.cpp change ended before the change began; nothing was installed.`. The same holds for an update whose request ends while it is unloading models, and loads are allowed again. So a dropped request never leaves a job running.
**Inputs.** The client going away.
**Outputs.** The job ended.
**Errors.** None of its own.
**Related.** S-13.25, S-13.32.

### S-13.35 Processor fallback: when it can happen

**Status:** built, tested with the fake server only
**What it does.** A load of a local model may fall back to the processor only when all of these hold: the program in use is the program's own install (`own`); that build is Vulkan (S-12.1); its record counts as automatic (S-13.19, S-13.20); and the placement is automatic: no `gpu_layers` set, no `gpus` (or an empty list), no `tensor_split`, `n_cpu_moe` 0 or unset, none of these llama.cpp options in `extra_args` (also written `--flag=value`, `_` read as `-`): `-sm`, `--split-mode`, `-ts`, `--tensor-split`, `-ngl`, `--gpu-layers`, `--n-gpu-layers`, `-fit`, `--fit`, `-ncmoe`, `--n-cpu-moe`, `-cmoe`, `--cpu-moe`, `--device`, `-dev`, `--main-gpu`, `-mg`, `-ot`, `--override-tensor`, `-otd`, `--override-tensor-draft`, `--spec-draft-override-tensor`, `--spec-draft-device`, `-devd`, `--device-draft`, `--spec-draft-ngl`, `-ngld`, `--gpu-layers-draft`, `--n-gpu-layers-draft`, `--mmproj-offload`, `--no-mmproj-offload`; and none of these set and not empty in the model server's environment (the model's `env`, else the Gateway's): `LLAMA_ARG_CPU_MOE`, `LLAMA_ARG_N_CPU_MOE`, `LLAMA_ARG_N_GPU_LAYERS`, `LLAMA_ARG_TENSOR_SPLIT`, `LLAMA_ARG_FIT`, `LLAMA_ARG_FIT_TARGET`, `LLAMA_ARG_FIT_CTX`, `LLAMA_ARG_DEVICE`, `LLAMA_ARG_MAIN_GPU`, `LLAMA_ARG_SPLIT_MODE`, `LLAMA_ARG_OVERRIDE_TENSOR`, `LLAMA_ARG_N_GPU_LAYERS_DRAFT`, `LLAMA_ARG_MMPROJ_OFFLOAD`, `GGML_BACKEND_PATH` (llama.cpp's own option and variable names). A program named by the setting, the variable or `PATH`, and a build chosen by hand, never fall back.
**Inputs.** The program in use, its record, the load's settings and environment.
**Outputs.** Whether the load may fall back.
**Errors.** None.
**Related.** S-11, S-12.1, S-13.19, S-13.20, S-13.36.

### S-13.36 Processor fallback: the Vulkan reading and the time limits

**Status:** built, tested with the fake server only
**What it does.** For a load that may fall back, the outcome of the Vulkan reading (S-12.5) is `devices` (at least one found), `none` (it ran and found none), `timeout` (no answer within 15 seconds), `crashed` (it died of a fault: on Windows an exit code of 0xC0000000 or above, elsewhere a signal) or `error`. After `timeout` or `crashed` the load is "suspect". With W = `[timeouts] load_stall_seconds` and T = `[timeouts] load_max_seconds`, each start on the card of such a load uses: after a suspect reading, for the first start, a no-progress window of the smaller of W and 300 seconds and a total limit of the larger of that window and 60 seconds per GiB of the model file; later starts keep W, with the same total-limit rule; after any other outcome, the window W and a total limit of the larger of 3 × W and 180 seconds per GiB. The total never exceeds T. After a suspect reading only memory growth of more than 1 MiB over the highest reading counts as progress; new output lines do not (a model server prints its start-up lines before a driver hangs). Other starts keep S-1.11's limits and signals. (**Flag: only source is Studio (for the later legal check)**: the 300 seconds, the 60 and 180 seconds per GiB, and 3 × W.)
**Inputs.** The Vulkan reading; the two time settings; the model file's size.
**Outputs.** The limits for each start.
**Errors.** None of their own (S-13.37).
**Related.** S-1.11, S-12.5, S-13.35, S-13.37.

### S-13.37 Processor fallback: when a start is replayed on the processor

**Status:** built, tested with the fake server only
**What it does.** After the retry without a helper model (S-15.25), the offload plan's retry (S-12.43) and the out-of-memory retries (S-12.38), a start of a load that may fall back, not yet on the processor and not cancelled, is replayed once on the processor (S-13.38) when it (a) crashed hard: on Windows an exit code of 0xC0000000 or above (an access violation and the like) or 3 (a failed assert); elsewhere killed by SIGILL, SIGABRT, SIGBUS, SIGFPE or SIGSEGV (a kill, such as running out of memory or a stop, or an ordinary error exit, is not a hard crash); or (b) after a suspect reading, showed no loading progress for its window (not the total limit). A warning is logged: `The auto-selected Vulkan build hard-crashed (stopped making progress) during startup; retrying once with llama.cpp devices disabled`. When the start had been retried without a helper model, the start with the helper is replayed first, if the replay can keep its helper off the card, then the one without it. A reading that found no device (`none`) starts the load on the processor at once. A replay that fails ends the load with its error; there is never a second round.
**Inputs.** The start's exit, its progress, the Vulkan reading.
**Outputs.** A replay on the processor, with its reason (S-13.40).
**Errors.** A failed replay: 502 `model_load_failed` with its error (S-10.28). A start on the card that ends by its limits without a replay: `model "<name>": llama-server did not finish starting on the auto-selected Vulkan build (<no loading progress | startup time limit reached>). If this keeps happening, switch llama.cpp to the processor-only build (from the Settings page, or runvil-gateway --install-llama-cpp --backend cpu) to run models without the Vulkan driver. Last output:` and its last lines.
**Related.** S-10.28, S-12.38, S-12.43, S-13.36, S-13.38, S-13.40, S-15.

### S-13.38 Processor fallback: the processor-only copy

**Status:** built, tested with the fake server only
**What it does.** A replay runs from a folder `<home>/.runvil/runtime/llama-cpu-<16 hex digits>` holding links (copies where linking fails) of the model server program and every shared library beside it (`.dll`, `.dylib`, or a name containing `.so`) except the graphics ones (names starting `ggml-` or `libggml-` followed by `cann`, `cuda`, `hip`, `metal`, `musa`, `opencl`, `sycl`, `virtgpu` or `vulkan`, any letter case: llama.cpp's own library names), plus the owner file `runvil-gateway-owner.pid` holding the Gateway's process id. Without a processor library (`ggml-cpu*` or `libggml-cpu*`) the folder is removed and no replay is made. The replay uses the load's options, less "every layer on the card" and any offload plan (S-12), plus `--gpu-layers 0 --fit off --device none`; then `--no-mmproj-offload` with a projector (no replay when the program's help is read and does not list it); then, when the start opens a separate helper model (`--model-draft`, `-md`, `--spec-draft-model`), the first of `--spec-draft-ngl`, `-ngld`, `--gpu-layers-draft`, `--n-gpu-layers-draft` that the help lists (`--gpu-layers-draft` when the help cannot be read; no replay when it lists none) with `0 --device-draft none`. S-11.12's Windows defaults are not used. The folder is removed when that model server stops (retried for 3 seconds while Windows holds the files), when the replay fails, and at start-up as S-1.16 says; the owner file is always removed last. A retry on the processor always makes a new copy, never reusing one being removed.
**Inputs.** The install's folder; the load's options; the program's help (S-11.13).
**Outputs.** A processor-only copy and the replay's start.
**Errors.** No copy can be made: no replay (the load fails with the start's own error).
**Related.** S-1.16, S-11.12, S-11.13, S-12, S-13.37.

### S-13.39 Processor fallback: kept for the model, then forgotten

**Status:** built, tested with the fake server only
**What it does.** A model running on the processor after a crash (`vulkan_startup_crash`) starts on the processor straight away when it is started again without being unloaded: a restart after its model server died (S-1.17) and a reload by the load route (changed settings or `reload`), while the build may still fall back and the placement is still automatic or `gpu_layers` 0. The other reasons are decided again at each start. Unloading (the unload routes, making room, idle unload, a change of cards) forgets it, so the next load tries the card again; so does a failed load, including one refused or failing before any model server starts.
**Inputs.** The model's state.
**Outputs.** Starts on the processor, or on the card again.
**Errors.** The copy cannot be made again: 502 `model_load_failed`, `The earlier processor fallback could not be set up again; reinstall the Gateway's llama.cpp (runvil-gateway --install-llama-cpp) to repair it.`, and the kept reason is forgotten.
**Related.** S-1.17, S-10.5, S-10.8, S-10.14, S-13.37, S-13.38.

### S-13.40 Processor fallback: what is reported

**Status:** built, tested with the fake server only
**What it does.** The load report (S-10.25: the load route's answer and the model's entry in `/admin/status`) has `cpu_fallback`: `vulkan_startup_crash`, `vulkan_startup_stall`, `vulkan_no_device`, or `null` (also while the model is not running). On the processor, `fit` is `null` and the model holds no card memory for other loads (S-12.32, S-12.37); `memory_warning`, `context` and `fit_retries` stay as the load made them. The fallback is logged at warning level.
**Inputs.** None.
**Outputs.** `cpu_fallback`.
**Errors.** None.
**Related.** S-10.5, S-10.25, S-12.32, S-12.37.

### S-13.41 Installing llama.cpp automatically when no model server program is found

**Status:** planned, not yet built
**What it does.** When the look at start-up (S-13.1) finds nothing at all (neither `[local] llama_server_path` nor `RUNVIL_LLAMA_SERVER` is set, the program's own llama.cpp folder holds no install, and no `PATH` folder has the program) and the program's own llama.cpp folder `<cache_dir>/llama.cpp` does not exist or is empty, the Gateway installs llama.cpp by itself. It does so at step 7 of S-1.1: after it is already answering (C-2.3) and after the start-up clean-up, which may put back an interrupted install (S-13.15). It installs the latest release (S-13.4) with the automatic backend choice (S-13.6, recorded as `auto`, S-13.19), by the same steps as any install (S-13.5 to S-13.15, S-13.17), as the llama.cpp job with operation `install` (S-13.26). It asks nobody: the large-download confirmation does not apply (S-13.10). Like the other installs, its GitHub lookups do not check the rate-limit hold (S-13.9). The log says `installing llama.cpp automatically: no llama-server found`, then the install's steps (S-13.16).
While it runs:
- the job shows its `progress`, `phase` and `message` (S-13.26), and `/admin/status` and the progress stream (C-7.2, C-7.4) are busy with the text `Installing llama.cpp <tag> (<backend> build): <n>%` while downloading and `Installing llama.cpp <tag>: <phase>` after;
- start-up models wait for it (S-1.2); a request naming one, and any other load of a local model (by a request, the load routes or `POST /models/load`), is answered 503 `model_provisioning`, `Retry-After: 5`, `llama.cpp is being installed; try again shortly` (C-11.3);
- the install route, an update and a switch are refused as while any llama.cpp job runs (S-13.25, S-13.32, S-13.42).
On success the program is picked again (S-13.1; its source is now `own`), the job ends `success` with `to_tag`, `reload_required` false and the message `Installed llama.cpp <tag> (<backend>).`, the progress summary is no longer busy, and the start-up models load (S-1.2).
When `<cache_dir>/llama.cpp` exists and is not empty but holds no install record (for example builds the existing Gateway placed there), nothing is installed automatically and nothing in that folder is changed: local loads fail with S-13.1's reason, and the Settings page offers its install button, which replaces that folder only when the owner asks (S-13.42).
**Inputs.** S-13.1's result; the folder `<cache_dir>/llama.cpp`; the latest release.
**Outputs.** An installed llama.cpp; the job; the progress summary; log lines.
**Errors.** A failed install (no connection, GitHub refusing, no build for this computer, a checksum mismatch, a build that does not start): the Gateway keeps serving; the job ends `error` with the message `The automatic llama.cpp install failed.` and the reason in `error`; the reason is logged at error level; nothing is tried again by itself until the next start; local loads fail with `llama.cpp could not be installed automatically (<reason>); install it from the Settings page or with runvil-gateway --install-llama-cpp`.
**Related.** C-2.3, C-7.2, C-7.4, C-11.3, S-1.1, S-1.2, S-1.4, S-13.1, S-13.4 to S-13.17, S-13.19, S-13.20, S-13.26, S-13.42, S-20.31.

### S-13.42 Installing from the Settings page: `POST /admin/llama/install`

**Status:** planned, not yet built
**What it does.** Installs the latest release into the program's own llama.cpp folder while the Gateway runs, when the Gateway has no install of its own (source `path` or `none`, S-13.22), and uses it from then on (the program's own install comes before `PATH`, S-13.1). The Settings page's install button calls it (S-20.31). Loopback only, with the key or the cookie (S-3.4, S-3.6). It marks the job running (operation `install`) and answers; in the background it runs the install (S-13.4 to S-13.15, S-13.17, S-13.19) with `backend` and `confirm_large`, showing its progress as S-13.41 does. Nothing is unloaded: a model already running from a program on `PATH` keeps running and uses the new install the next time it loads.
**Inputs.** JSON body, may be empty: `backend` (`auto`, `cpu`, `cuda`, `rocm`, `vulkan`, `metal`; left out: `auto`), `confirm_large` (boolean, S-13.10) and `replace` (boolean: replace what is in `<cache_dir>/llama.cpp` when it holds files but no install record).
**Outputs.** 200 `{"started": true, "job": <job>}`. The job (S-13.26) ends `success` with `to_tag`, `reload_required` true when a local model was loaded at the time, and the message `Installed llama.cpp <tag> (<backend>).`, or `error` with the reason and `The install failed; the llama.cpp folder was left as it was.` (S-13.14). A build over the size limit without `confirm_large` ends the job `error` with S-13.10's message. Either way `finished_at` is set and the kept latest release is dropped (S-13.23).
**Errors.** In order, each with the error envelope (C-11.1) and type `invalid_request_error`: another key in the body, or a value of the wrong kind: 400 `malformed_request`; an unknown backend: 400 `malformed_request`, `unknown llama.cpp backend ...`; source `config_file` or `env`: 409 `llama_update_unsupported` with S-13.22's reason; source `own`: 409 `llama_already_installed`, `llama.cpp is already installed; update it or switch its build instead`; a llama.cpp job running: 409 `llama_update_running`, `llama.cpp is already being installed or updated`; the folder holds files but no install record and `replace` is not true: 409 `llama_folder_not_empty`, `<folder> holds files that are not the Gateway's own llama.cpp install; install again with replace to replace them`. Keyless: 401; another computer: 403.
**Related.** C-11.1, S-3.4, S-3.6, S-13.1, S-13.10, S-13.14, S-13.19, S-13.20, S-13.22, S-13.26, S-13.41, S-20.31.

## 14. Pictures, audio and video in chats

This section covers pictures, recordings and video clips sent to a local model inside a chat: what counts as each on each route, the checks made before a model is loaded and once it runs, picture links fetched by the Gateway itself (refused addresses, proxies, size and time limits), pictures converted into formats the model server reads, the memory budget for picture decodes, recordings decoded into WAV, clips checked and passed on, the refusals for a model that cannot take a kind of content, and the projector file a vision or audio model needs. Unknown content parts are refused by section 5 (S-5.8) before anything here runs; online models get none of this (section 16).

### S-14.1 What counts as a picture, a recording and a clip

**Status:** built and tested with a real model
**What it does.** For a local model only (requests to online models are passed on unchanged, section 16):
- **`POST /v1/chat/completions`:** a picture is any content part `{"type": "image_url"}` in any message; a recording is a part `{"type": "input_audio", "input_audio": {"data": ...}}` with a non-empty `data`; a clip is any part `{"type": "video_url", "video_url": {"url": ...}}` (`video_url` may also be the link as text). An app's own `input_video` part is refused by S-5.8.
- **`POST /v1/messages` and `POST /v1/messages/count_tokens`:** a picture is a block `{"type": "image"}` in a message's `content`, or inside a `tool_result` block's `content` list. These routes take pictures only.
- **`POST /v1/responses`:** a picture is a part `{"type": "input_image"}` in an `input` item's `content` or `output` list. This route takes pictures only.
- **Pictures in tool results** (used by S-14.9): `image_url` parts of a chat message whose `role` is `tool`; Anthropic `image` blocks inside a `tool_result` block's `content` list; Responses `input_image` parts in an `input` item's `output` list.
`input_audio` is OpenAI's own chat part ([OpenAI chat API](https://platform.openai.com/docs/api-reference/chat/create)); `video_url` and `input_video` are the model server's own ([llama-server README](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)).
**Inputs.** The request's messages, blocks or items.
**Outputs.** The pictures, recordings and clips the later entries act on.
**Errors.** None of its own.
**Related.** S-4.5 to S-4.9, S-5.8, S-14.2, S-14.9, S-16.

### S-14.2 The order of the media steps

**Status:** built and tested with a real model
**What it does.** For a request carrying pictures, recordings or clips (S-14.1), after section 5's checks (S-5.1, the unknown parts of S-5.8 included):
1. **Before any load,** whatever the model and whether or not it runs (chat only): the recording checks (S-14.3), then the clip checks (S-14.4).
2. **Before a load,** only when the model is not running and would be loaded for this request (every route of S-14.1): the model must be able to take the media (S-14.5); then its inline pictures are decoded (S-14.6; not on the token count).
3. **The model is loaded** if needed (S-10), and counts a request in progress from here (S-14.37).
4. **Once the model runs,** in this order: on a chat, audio or video with tools (S-14.7); pictures in tool results on a model that cannot see (S-14.9); other pictures on such a model (S-14.8); pictures fetched and converted (S-14.10, S-14.11; the token count: S-14.12); on a chat, recordings (S-14.27 to S-14.32), then clips (S-14.33).
The first refusal answers; a refusal in steps 1 and 2 loads, unloads and downloads nothing. Only then does the request go on (S-8, S-4.2).
**Inputs.** The request; the model's state.
**Outputs.** The request as the model server gets it, or the first refusal.
**Errors.** As the entries named; statuses and codes: S-14.38.
**Related.** S-4.2, S-5.1, S-5.8, S-8, S-10, S-14.3 to S-14.38.

### S-14.3 Recording checks before any load

**Status:** built, tested with the fake server only
**What it does.** On `POST /v1/chat/completions`, whatever the model, in this order:
- an `input_audio` part on a message whose `role` is not `user`: `Audio input is supported on a user message, not on a '<role>' one.`;
- more than 8 `input_audio` parts on user messages: `At most 8 audio recordings per request are supported, and this one carries <n>.`;
- one that is not on the latest `user` message: `Audio input is supported on the latest user message, and this one carries it on an earlier turn. Re-send the recording on the current turn.`;
- the recordings' `data` strings together longer than 34,952,536 characters plus 64 for each recording after the first: `Audio file is too large (max ~25 MB).` (one recording) or `Audio files are too large (max ~25 MB per message, all files together).` (several).
**Flag: only source is Studio (for the later legal check)** (8 recordings; 34,952,536 characters, which is 25 MiB written as base64; the 64 per extra recording).
**Inputs.** The chat's `input_audio` parts.
**Outputs.** The request goes on, or the refusal.
**Errors.** The first three: 400 `unsupported_parameter`; the size: 413 (S-14.38).
**Related.** S-14.2, S-14.27, S-14.38.

### S-14.4 Clip checks

**Status:** built, tested with the fake server only
**What it does.** On `POST /v1/chat/completions`, whatever the model, before any load, and once more after the model runs (S-14.33):
- more than 4 clips: `Too many videos in one request (max 4).`;
- then each clip's link, in order:
  - starting `http://` or `https://` (any letter case): `Remote video URLs are not supported. Send the clip as a data URI instead.`;
  - starting `data:` (any letter case): each `data:` header in turn, up to its `,`, is skipped (a `,` not found within 256 characters: `Unsupported video payload in data URI. Send the clip as base64 data.`); when the next 17 characters then hold a `:`, the remote message above if they start `http://` or `https://`, else the "Unsupported video payload" message;
  - otherwise a `:` within its first 17 characters: `Unsupported video URL scheme ('<scheme>:'). Send the clip as a data URI.`;
  - nothing left after the header: `Could not read the provided video file.`;
  - its base64 (after the header) longer than 89,478,488 characters: `Video file is too large (max 64 MB).`;
- all clips' base64 together longer than 89,478,488 characters: `Videos are too large (max 64 MB per request).`
**Flag: only source is Studio (for the later legal check)** (4 clips; 89,478,488 characters, 64 MiB written as base64; the 256 and 17 characters).
**Inputs.** The chat's `video_url` parts.
**Outputs.** The request goes on, or the refusal.
**Errors.** 400, the two size messages 413 (S-14.38).
**Related.** S-14.2, S-14.33, S-14.38.

### S-14.5 A model that is not running and cannot take the media

**Status:** built, tested with the fake server only
**What it does.** When the request's model is not running and would be loaded for it, before anything is loaded: the model can take the request's media when it has a projector (S-14.34: a `[local_model.multimodal_projector]` with a `source`, `"auto"` included, or a projector found with it on disk) and, for pictures, a projector file that is not on disk yet or takes pictures (S-14.35). `images = false` (S-14.36) is not looked at here: such a model is loaded, and its pictures are then refused by S-14.8. Pictures that are all in tool results do not count when the model could not take pictures (S-14.9). Otherwise the request is refused and nothing is loaded, unloaded or downloaded.
**Inputs.** The request's media (S-14.1); the model's projector.
**Outputs.** The request goes on, or the refusal.
**Errors.** 400, type `invalid_request_error`, code `malformed_request`, `"param": "model"`, `The requested model does not support the <kinds> input in this request.`, where `<kinds>` names only what was attached, in the order `image`, `audio`, `video`, joined by ` or `. On the Anthropic routes in Anthropic's shape, without `param` (S-4.8).
**Related.** S-4.8, S-10, S-14.8, S-14.9, S-14.34 to S-14.36.

### S-14.6 Inline pictures decoded before a load

**Status:** built and tested with a real model
**What it does.** When the model would be loaded for the request and can take its pictures (S-14.5), every inline picture is put through the picture conversion first (S-14.20 to S-14.23): on a chat, `image_url` links starting `data:`; on `/v1/messages`, `base64` sources (also with an empty `data`) and `url` sources starting `data:`; on `/v1/responses`, `input_image` `image_url` strings starting `data:`. Links are not fetched here, and the token count (S-14.12) decodes nothing.
**Inputs.** The request's inline pictures.
**Outputs.** The request goes on, or the refusal.
**Errors.** A picture the conversion refuses: 400 `Failed to process image.`, and nothing is loaded.
**Related.** S-14.2, S-14.5, S-14.20 to S-14.23.

### S-14.7 Audio or video with tools

**Status:** built, tested with the fake server only
**What it does.** On `POST /v1/chat/completions`, once the model runs (after it is loaded for the request, when it was not running), first of all: a tool-or-format request (S-5.1) carrying a recording is refused with `Audio input is not supported together with guided decoding or client-supplied tools yet.`; one carrying a clip with `Video input is not supported together with guided decoding or client-supplied tools yet.` So a model may be loaded (and another unloaded to make room) for a request that is then refused.
**Inputs.** The tool-or-format test; the request's recordings and clips.
**Outputs.** The request goes on, or the refusal.
**Errors.** 400 (S-14.38).
**Related.** S-5.1, S-14.2, S-14.38.

### S-14.8 Pictures on a running model that cannot see

**Status:** built and tested with a real model
**What it does.** Once the model runs, on every route of S-14.1: when its model server was started without a projector that takes pictures (S-14.35; also because of `images = false`, S-14.36), a picture anywhere but in a tool result (S-14.9) is refused.
**Inputs.** The request's pictures; the running model's projector.
**Outputs.** The request goes on, or the refusal.
**Errors.** 400 `Image provided but current GGUF model does not support vision.` (Anthropic's shape on the Anthropic routes, S-4.8).
**Related.** S-4.8, S-14.2, S-14.9, S-14.35, S-14.36.

### S-14.9 Pictures in tool results on a model that cannot see

**Status:** built, tested with the fake server only
**What it does.** Agent apps put screenshots in tool results; a model that cannot see gets a note in their place instead of a refusal.
- **Before a load:** when every picture of the request is in a tool result (S-14.1) and the model could not take pictures, pictures do not count for S-14.5 (recordings and clips still do).
- **Once the model runs,** when it does not take pictures: each picture in a tool result becomes a text part, `{"type": "text", "text": "[a picture was here, but this model cannot see pictures]"}` (on Responses `{"type": "input_text", ...}`). A result whose parts are then all text (type `text`, or on Responses `input_text`, `output_text` or `text`, each with a string `text`) becomes one string, the texts joined by line breaks: the chat message's `content`, the `tool_result`'s `content`, the Responses item's `output`.
- A model that takes pictures gets them as S-14.10 to S-14.12 say.
The note's wording is the Gateway's own. **Flag: only source is Studio (for the later legal check)** (the idea of a note the model reads in place of the picture).
**Inputs.** Pictures in tool results; the model's projector.
**Outputs.** The request with notes in place of those pictures.
**Errors.** None of its own.
**Related.** S-14.1, S-14.5, S-14.8.

### S-14.10 Chat pictures once the model runs

**Status:** built and tested with a real model
**What it does.** On `POST /v1/chat/completions`, each `image_url` part in turn (any message, in order): its link is `image_url.url`, or `image_url` given as text. Bare base64 (S-14.13) is left as it is. Any other link that does not start `data:` is fetched (S-14.13 to S-14.19) and becomes a `data:` URL. A `data:` URL, given or fetched, is converted (S-14.20 to S-14.23) and the part's link is replaced by the result; the part's other fields (such as `detail`) are kept, and `image_url` given as text becomes `{"url": ...}`. So the model server never fetches a link itself and only gets pictures it can read.
**Inputs.** The chat's `image_url` parts.
**Outputs.** The parts with `data:` URLs.
**Errors.** The first failure, fetch or conversion, answers as S-14.13 to S-14.23 say.
**Related.** S-14.2, S-14.13 to S-14.23.

### S-14.11 Anthropic and Responses pictures once the model runs

**Status:** built, tested with the fake server only
**What it does.**
- **`POST /v1/messages`:** each image block in turn (also inside tool results), read as a link: a `base64` source with a non-empty `data` as `data:<media_type, or image/jpeg when missing or empty>;base64,<data>`; a `url` source with a non-empty `url` as that link. It is fetched when it is a link (S-14.13 to S-14.19), then converted (S-14.20 to S-14.23), and its source becomes `{"type": "base64", "media_type": <the result's type>, "data": <the result's base64>}`. Blocks with another or an empty source, and bare base64 links, are left as they are.
- **`POST /v1/responses`:** each `input_image` whose `image_url` is a string is fetched when it is a link, then converted, and its `image_url` replaced by the result.
**Inputs.** The pictures of the two routes.
**Outputs.** The pictures as the model server reads them.
**Errors.** As S-14.13 to S-14.23, in Anthropic's shape on `/v1/messages` (S-4.8).
**Related.** S-4.6, S-4.8, S-4.9, S-14.13 to S-14.23.

### S-14.12 Picture links in Anthropic token counts

**Status:** built, tested with the fake server only
**What it does.** On `POST /v1/messages/count_tokens` to a local model, a count decodes and fetches nothing, yet a link must never reach the model server, which would fetch it. Before a load, S-14.5 applies; once the model runs, S-14.9 and S-14.8 apply. Then each image block whose `source.type` is `url` (also inside tool results), in order: a `url` starting `data:`, or bare base64 (S-14.13), stays; a scheme other than `https` is refused; an `https` link becomes `{"type": "base64", "media_type": "image/png", "data": <a 1×1 PNG>}`, without fetching anything. `base64` sources stay as they are. The count then goes on as S-4.7 says.
**Inputs.** The count's image blocks.
**Outputs.** The count's body, with no link left.
**Errors.** 400 `Unsupported image URL scheme ('<scheme>:'). Send the image over https, or as a base64 data URL.`, in Anthropic's shape (S-4.8).
**Related.** S-4.7, S-4.8, S-14.5, S-14.8, S-14.9, S-14.13.

### S-14.13 Picture links: the scheme and the budget per request

**Status:** built, tested with the fake server only
**What it does.** Each request has one budget for its picture links: 8 links, 33,554,432 bytes (32 MiB), and 60 seconds counted from its first fetch.
- **The scheme:** control characters and spaces at the link's start are skipped; when its first 64 characters hold no `:` and only base64 characters (letters, digits, `+`, `/`, `=`, `_`, `-`, spaces), it is bare base64 and is left as it is; otherwise the scheme is the text before the first `:` (at most its first 16 characters), in lower case.
- **Refusals before fetching:** no links left in the budget: `Too many remote image URLs in one request (max 8).`; no bytes left: the fetch refusal of S-14.16; a scheme other than `https` (the link still counts): `Unsupported image URL scheme ('<scheme>:'). Send the image over https, or as a base64 data URL.`
**Flag: only source is Studio (for the later legal check)** (8 links, 32 MiB, 60 seconds, the 64 and 16 characters).
**Inputs.** The link; what is left of the request's budget.
**Outputs.** A link to fetch, bare base64 left alone, or the refusal.
**Errors.** 400 (S-14.38).
**Related.** S-14.10 to S-14.12, S-14.14 to S-14.19.

### S-14.14 Picture links: which addresses are refused

**Status:** built and tested with a real model
**What it does.** Before the first request of a fetch and after each redirect, the link's host is looked up (an address written in the link, in any of its IPv4 forms such as `2130706433`, `0x7f000001`, `0177.0.0.1` or `127.1`, is itself), and every address found must be public. Refused when any address is in: IPv4 `0.0.0.0/8`, `10.0.0.0/8`, `100.64.0.0/10`, `127.0.0.0/8`, `169.254.0.0/16`, `172.16.0.0/12`, `192.0.0.0/24` (except `192.0.0.9` and `192.0.0.10`), `192.0.2.0/24`, `192.168.0.0/16`, `198.18.0.0/15` (but see S-14.15), `198.51.100.0/24`, `203.0.113.0/24`, `224.0.0.0/4`, `240.0.0.0/4`; IPv6 `::`, `::1`, `::ffff:0:0/96`, `64:ff9b:1::/48`, `100::/64`, `2001::/23` (except `2001:1::1`, `2001:1::2`, `2001:3::/32`, `2001:4:112::/48`, `2001:20::/28`, `2001:30::/28`), `2001:db8::/32`, `2001:10::/28`, `2002::/16`, `3fff::/20`, `fc00::/7`, `fe80::/10`, `ff00::/8`, and the reserved blocks `::/8`, `100::/8`, `200::/7`, `400::/6`, `800::/5`, `1000::/4`, `4000::/3`, `6000::/3`, `8000::/3`, `a000::/3`, `c000::/3`, `e000::/4`, `f000::/5`, `f800::/6`, `fe00::/9`. The connection then goes only to the addresses checked, never to a fresh look-up of the name (so a name that changes its address between the check and the connection cannot reach this computer or the home network), and the certificate is checked against the name.
The list is every block in IANA's special-purpose address registries ([IANA IPv4](https://www.iana.org/assignments/iana-ipv4-special-registry/), [IANA IPv6](https://www.iana.org/assignments/iana-ipv6-special-registry/)) whose "Globally Reachable" column is not "True", the unassigned and reserved IPv6 blocks listed above, plus `2002::/16` (6to4, [RFC 3056](https://www.rfc-editor.org/rfc/rfc3056)) and `3fff::/20` (documentation, [RFC 9637](https://www.rfc-editor.org/rfc/rfc9637)).
**Inputs.** The link's host.
**Outputs.** The checked addresses, or the refusal.
**Errors.** The fetch refusal of S-14.16.
**Related.** S-14.13, S-14.15, S-14.16, S-14.17.

### S-14.15 Picture links: names on a proxy tool's made-up addresses

**Status:** built, tested with the fake server only
**What it does.** Proxy tools in "fake-IP" mode answer every name with an address in `198.18.0.0/15`. Such an address is accepted (instead of refused by S-14.14) when both:
- the link's host is a public name: it holds no `:`, its last label (trailing dots ignored) starts with a letter, it is not `localhost`, it holds a dot, and it does not end with `.local`, `.localhost`, `.internal`, `.lan`, `.home`, `.home.arpa`, `.corp` or `.intranet` (any letter case);
- the computer's resolver is a fake-IP one: a made-up name `runvil-<24 random hex digits>.com` (port 443) resolves to at least one address, every one in `198.18.0.0/15`. Any failure, or the request's 60 seconds running out, means no. The answer is kept 60 seconds, for all requests. The made-up name is asked only when a public name resolved into that range.
The host's other addresses must still be public, and an address in that range written in the link is still refused.
`198.18.0.0/15` is the benchmarking range ([RFC 2544](https://www.rfc-editor.org/rfc/rfc2544)); `.local` is [RFC 6762](https://www.rfc-editor.org/rfc/rfc6762)'s, `.localhost` [RFC 6761](https://www.rfc-editor.org/rfc/rfc6761)'s, `.home.arpa` [RFC 8375](https://www.rfc-editor.org/rfc/rfc8375)'s. **Flag: only source is Studio (for the later legal check)** (the rest of the suffix list, the probe and its 60 seconds).
**Inputs.** The link's host and its addresses.
**Outputs.** The addresses accepted, or the refusal.
**Errors.** The fetch refusal of S-14.16.
**Related.** S-14.14, S-14.16.

### S-14.16 Picture links: requests, redirects, time and size

**Status:** built and tested with a real model
**What it does.** A fetch makes at most 4 requests: a `GET` with a common desktop browser's `User-Agent` (one of a short fixed list, chosen at random for each fetch), directly to a checked address (S-14.14) or through a proxy (S-14.17 to S-14.19).
- **Redirects:** 301, 302, 303, 307 or 308 with a `Location`: the new link is joined to the current one, must again be `https`, and its host's addresses are checked again (S-14.14, S-14.15); its request chooses a proxy again. Any other status than 200, or a fifth request, is refused.
- **Time:** each request (connecting and waiting for the reply's head) and each read of the reply's body has 15 seconds, or what is left of the request's 60 when less; each look-up of a host's addresses has all that is left of the 60.
- **Size:** the limit is the smaller of 10,485,760 bytes (10 MiB) and the bytes left in the request's budget. A `Content-Length` of digits above it is refused; a body read past it is refused.
- **Result:** `data:<type>;base64,<body>`, where `<type>` is the reply's `Content-Type` (before any `;`, lower case) when it starts `image/`, else `image/png`. The body's bytes are taken from the request's budget.
**Flag: only source is Studio (for the later legal check)** (4 requests, 15 seconds, 10 MiB, the browser `User-Agent` list).
**Inputs.** A link that passed S-14.13.
**Outputs.** The picture as a `data:` URL.
**Errors.** Every failure (an address refused, a scheme, a status, too many redirects, too big, too slow, a proxy failure, a broken connection): 400 `Could not fetch the remote image URL. Send the image as a base64 data URL instead.` The Gateway's log names the host and the reason, never the whole link.
**Related.** S-14.10 to S-14.15, S-14.17 to S-14.19, S-21.

### S-14.17 Picture links: the proxy settings read

**Status:** built, tested with the fake server only
**What it does.** Picture fetches honour the computer's usual proxy settings:
- **Environment:** the conventional `<scheme>_proxy` variables (`https_proxy`, `http_proxy`, `no_proxy` and the like), in lower or upper case; a variable set to empty text counts as not set. On Windows, where variable names ignore letter case, the two spellings are one variable; elsewhere, when both spellings are present, the lower-case one decides, and an empty lower-case one means no entry for that scheme.
- **Windows' Internet settings,** only when the environment gives no proxy entry at all: `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Internet Settings`, read (never written) at each fetch. Nothing unless `ProxyEnable` is non-zero (or non-empty text). Then a `ProxyServer` with no `=` and no `;` is the proxy for `http`, `https` and `ftp`; otherwise its `;`-separated `protocol=address` parts in order (a part without `=` ends the reading, keeping those before it). An address not starting `<scheme>://` gets `http://` for `http`, `https` and `ftp`, and `socks://` for `socks`; a `socks` entry is used for `http` and `https` when they have none. Settings of an unusual type count as missing.
On other systems only the environment is read. Only picture fetches use these settings; the Gateway's other outgoing calls are as their own sections say.
**Inputs.** The environment; on Windows, the Internet settings.
**Outputs.** The proxy table used by S-14.18.
**Errors.** None of its own.
**Related.** S-14.18, S-14.19.

### S-14.18 Picture links: when a proxy is used

**Status:** built, tested with the fake server only
**What it does.** Before each request of a fetch, after its address check: the proxy is the table's `https` entry (S-14.17), unless the bypass list names the host. The host here is the link's host name, plus `:<port>` when the link gives a port other than 443.
- **Bypass with the environment:** `no_proxy` `*` bypasses every host; otherwise its comma-separated names (spaces and leading dots removed, any letter case), each matching when it equals the host or the host without its port, or when either ends with `.<name>`.
- **Bypass with Windows' Internet settings** (only when `ProxyEnable` is on and `ProxyOverride` is not empty): its `;`-separated entries (spaces removed): `<local>` matches a host without a dot; any other entry is a wildcard pattern (`*`, `?`, `[...]` with `!` and ranges, any letter case) matched against the host without its port.
- When a proxy is chosen, the list is asked again with the first checked address (`[...]` for IPv6, with the link's port when it gives one); when it names it, the request goes directly to that address.
**Inputs.** The proxy table; the link.
**Outputs.** A proxy, or a direct request.
**Errors.** None of its own.
**Related.** S-14.14, S-14.17, S-14.19.

### S-14.19 Picture links: a request through a proxy

**Status:** built, tested with the fake server only
**What it does.** The proxy setting is read as `[scheme:][//][user[:password]@]host[:port][/...]` (`scheme:/` without the second `/`, or a port that is not a number, is unreadable); its scheme is not used, and its port is 443 when none is given. The proxy's own address is not checked (a proxy tool usually runs on this computer). The Gateway sends it `CONNECT <first checked address>:<port> HTTP/1.1` with `Host: <the same>` and, when both user and password are non-empty, `Proxy-Authorization: Basic <base64 of user:password>` (each percent-decoded), so the proxy is told the address that was checked, never the name. Any answer but 200 ends the fetch. Through the tunnel: TLS with the link's host name (sent as SNI, certificate checked against it with the system's certificate store; HTTP/1.1), then `GET <path?query>` with `Host: <host[:port]>`, the browser `User-Agent` (S-14.16) and `Accept: */*`. The reply is handled as S-14.16 says.
**Inputs.** The chosen proxy; the checked address; the link.
**Outputs.** The reply, as a direct request's.
**Errors.** A proxy that cannot be read, reached, or refuses, and a TLS failure through it: S-14.16's fetch refusal. The log never shows the link or the proxy's user and password.
**Related.** S-14.16, S-14.17, S-14.18.

### S-14.20 Picture conversion: reading the picture

**Status:** built and tested with a real model
**What it does.** A `data:` URL's text after its first `,` is decoded as base64 (characters outside the alphabet skipped; wrong padding fails), whatever its header says. The format is recognised from its first bytes: PNG, JPEG, GIF, WebP, BMP, ICO, TIFF, PNM (`P1` to `P6`), QOI or DDS; anything else fails (PAM `P7`, TGA, PSD, HEIC and AVIF among them; see S-14.41). A JPEG must reach its end marker through its markers and scans. A width or height of 0, more than 178,956,970 pixels (width × height), a decode needing more than 1,431,655,760 bytes, or more than the picture budget allows (S-14.26) fails. An animated picture is read as its first frame. The orientation is the EXIF orientation (1 to 8) of a JPEG or PNG, or a TIFF's orientation tag; a WebP's is ignored, and a malformed EXIF block counts as none. A 16-bit grayscale PNG (bit depth 16, colour type 0) has its transparency key dropped.
These two limits protect against small files that would expand to huge pictures. **Flag: only source is Studio (for the later legal check)** (178,956,970 pixels; 1,431,655,760 bytes, 8 bytes for each of those pixels).
**Inputs.** A picture as a `data:` URL.
**Outputs.** The decoded picture and its orientation, for S-14.21.
**Errors.** No `,`, bad base64, or a picture that cannot be read: 400 `Failed to process image.`
**Related.** S-14.6, S-14.10 to S-14.12, S-14.21 to S-14.26, S-14.41.

### S-14.21 Picture conversion: what the model server gets

**Status:** built and tested with a real model
**What it does.** After S-14.20, in order:
1. The picture is turned upright by its orientation (2 mirror, 3 half turn, 4 flip, 5 transpose, 6 quarter turn clockwise, 7 transverse, 8 quarter turn anticlockwise).
2. If it has an alpha channel and any pixel's alpha (at 8 bits) is below 255: flattened (S-14.23) and written as PNG.
3. Else, if it was turned: a JPEG the model server reads (S-14.22) is written again as JPEG (gray stays gray; no chroma subsampling) at a quality (1 to 100) matching the original's as closely as can be told from its luminance quantization table, compared with the JPEG standard's example table scaled to each quality on the usual IJG 1-to-100 scale (75 when the original has no luminance table); anything else is flattened and written as PNG.
4. Else a PNG or a JPEG the model server reads (S-14.22) passes unchanged, its type taken from its bytes, not from what the header said.
5. Else flattened and written as PNG.
The result is `data:image/png;base64,...` or `data:image/jpeg;base64,...`. Formats the model server cannot read (WebP, GIF, BMP, TIFF and the rest) become PNG, transparent pictures read clearly, and sideways phone photos arrive upright. The example quantization tables are the JPEG standard's (ITU-T T.81 Annex K); the 1-to-100 quality scale is the Independent JPEG Group's ([IJG](https://www.ijg.org/)).
**Inputs.** The decoded picture.
**Outputs.** The picture as a `data:` URL.
**Errors.** As S-14.20 and S-14.26.
**Related.** S-14.20, S-14.22, S-14.23, S-14.26.

### S-14.22 Which PNG and JPEG files the model server reads

**Status:** built and tested with a real model
**What it does.** The model server reads pictures with the stb_image library ([stb_image.h](https://github.com/nothings/stb/blob/master/stb_image.h)), so only files it reads may pass unchanged (S-14.21):
- **A JPEG** (starting `FF D8`) when, walking its markers from byte 2 (each `FF xx` with a two-byte length; fill bytes `FF FF` skipped), a frame header `C0` to `CF` (not `C4`, `C8` or `CC`) comes before `D9` or `DA`, the frame is `C0`, `C1` or `C2`, and it says 8-bit precision, a non-zero height and width, and 1 or 3 components.
- **A PNG** when, walking its chunks after the signature: IHDR comes first, only first, and is 13 bytes long; no chunk runs past the end; every chunk other than IHDR, PLTE, IDAT and IEND is ancillary (first letter lower case); the IDAT data inflates (zlib) without error to no more than `2 × height × ((width × bits per pixel + 7) ÷ 8 + 1) + 64` bytes (bits per pixel = bit depth × 1 for colour types 0 and 3, × 3 for 2, × 2 for 4, × 4 for 6 or any other); and the zlib stream has ended when IEND is reached.
**Inputs.** A PNG or JPEG file.
**Outputs.** Whether it passes unchanged.
**Errors.** None of its own.
**Related.** S-14.21.

### S-14.23 Flattening a picture

**Status:** built and tested with a real model
**What it does.** A flattened picture is 8-bit RGB: 16-bit gray is scaled to 8 bits, rounding to the nearest value; a picture without alpha, or with alpha that is opaque everywhere, keeps its colours. With transparency, the background is chosen so the picture reads clearly: when the visible parts are mostly light (their average brightness, weighted by how opaque each pixel is, is above half of full brightness; brightness per ITU-R BT.601's luma weights, 0.299 R + 0.587 G + 0.114 B), the background is black (light ink on transparency, such as a dark-mode logo), else white; a fully transparent picture gets white. Each pixel is then blended onto the background in proportion to its alpha (ordinary "over" compositing), rounding to the nearest value. **Flag: only source is Studio (for the later legal check)** (the choice between a black and a white background, and the half-brightness threshold).
**Inputs.** The decoded picture.
**Outputs.** An 8-bit RGB picture.
**Errors.** None.
**Related.** S-14.21.

### S-14.24 Converted pictures remembered

**Status:** built, tested with the fake server only
**What it does.** A picture sent again is not converted again while it is among the most recent conversions (about the last 256, within about 64 MiB of converted pictures in all; the oldest are forgotten first), so a conversation that repeats its pictures each turn is not slowed by them. A picture that failed is tried again each time. How results are recognised and stored is the builder's choice, but a different picture must never get another picture's result. **Flag: only source is Studio (for the later legal check)** (about 256 results, about 64 MiB).
**Inputs.** Each picture converted.
**Outputs.** The remembered results.
**Errors.** None.
**Related.** S-14.20, S-14.21.

### S-14.25 How many decodes run at once

**Status:** built, tested with the fake server only
**What it does.** Every picture conversion (before a load and once the model runs) and every request's recording preparation (S-14.27 to S-14.32) starts only once one of N places is free, N = the smaller of 32 and the number of processors the operating system reports + 4 (**Flag: only source is Studio (for the later legal check)**). The rest wait in turn; a request that ends while waiting gives up its turn. Decoding never holds up the Gateway's other requests. Answers are unchanged; only when they come.
**Inputs.** Decodes from all requests.
**Outputs.** At most N decodes at a time.
**Errors.** None.
**Related.** S-14.20, S-14.26, S-14.27.

### S-14.26 The picture memory budget

**Status:** built, tested with the fake server only
**What it does.** A safety decision of the owner, kept deliberately tighter than the program this was modeled on, so that pictures can never use more than about 2 GiB together on a 16 GB laptop (DECISIONS.md). Every picture conversion (inside S-14.25's places) holds, from just before its decode until its `data:` URL is written, a share of one budget of 2,147,483,648 bytes (2 GiB) shared by all requests. The share is worked out from the picture's header before decoding, as the largest of these, with P = width × height, W = width, H = height and B = the decoded format's bytes per pixel (1 to 8):
- the decode: P × (B + the decoder's own: 0 for a PNG that is not interlaced; 1 for a JPEG, or 2 × its components + 1 for a progressive one; 5 for WebP; B + 1 for GIF; B for TIFF, an interlaced PNG and every other format);
- the picture with its 8-bit RGB canvas: P × (B + 3);
- the canvas turned: P × 6;
- the PNG written: 3 × P + N, then N + the base64 length of N bytes, where N (the PNG's largest size) = R + R ÷ 1024 + 1,024 + 57 + 12 for each 262,144-byte piece of R, with R = H × (3 × W + 1);
- a picture passed unchanged: the base64 length of its file;
- a JPEG written again after turning (S-14.21 step 3): 2 × B × P, then B × P + A, then A + the base64 length of A bytes, with the allowance A = 2 × B × P + 65,536;
plus 2,097,152 and (3 × B + 16) × W. A share above the whole budget is refused before decoding, and so is a turned JPEG whose new file would pass its allowance. A picture whose share does not fit beside those already held waits until enough is given back. Pictures refused before decoding hold nothing. The conversion stays within its share. Recordings do not use this budget (they have S-14.25's limit only).
**Inputs.** Each picture's header; the shares held.
**Outputs.** The picture converted when its share fits, or the refusal.
**Errors.** A share above the budget: 400 `Failed to process image.` (as S-14.20).
**Related.** S-14.20, S-14.21, S-14.25.

### S-14.27 Recordings on a running model

**Status:** built and tested with a real model
**What it does.** On `POST /v1/chat/completions`, once the model runs and after its pictures (S-14.2): a request with recordings on a model whose projector does not take audio (S-14.35) is refused. Otherwise its recordings are prepared in order: a `data` string starting exactly `data:` (lower case) loses everything up to its first `,` (with no `,`, nothing is left); each is decoded as base64 (characters outside the alphabet skipped). Then S-14.28 to S-14.32.
**Inputs.** The chat's recordings.
**Outputs.** The recordings' bytes, for S-14.28.
**Errors.** No audio: 400 `Audio provided but current GGUF model does not support audio input.`; wrong padding: 400 `Could not decode the provided audio file.`
**Related.** S-14.2, S-14.25, S-14.28 to S-14.32, S-14.35.

### S-14.28 Recordings passed on as they are

**Status:** built and tested with a real model
**What it does.** A recording that is WAV (`RIFF....WAVE`) or MP3 (after an ID3v2 tag, a frame header `FF Ex` whose MPEG version is not "reserved" and whose layer is III) **and** whose length comes from its headers (S-14.29) is passed on as it is. This is checked for every recording before any is decoded: one over 1,800 seconds is refused. Any other recording, including a WAV or MP3 without a length from its headers (a non-PCM WAV such as A-law, mu-law or ADPCM; no `data` chunk; MP3 frames that do not walk to the end), is decoded (S-14.30).
**Inputs.** Each recording's bytes.
**Outputs.** Recordings passed on, and those to decode.
**Errors.** Over 1,800 seconds: 413 `Audio is too long (max 30 minutes).` **Flag: only source is Studio (for the later legal check)** (1,800 seconds).
**Related.** S-14.29, S-14.30, S-14.31.

### S-14.29 A recording's length from its headers

**Status:** built, tested with the fake server only
**What it does.**
- **WAV:** a PCM or float `fmt ` chunk (also `WAVE_FORMAT_EXTENSIBLE` with a PCM or float sub-format): bytes per second = rate × channels × bits ÷ 8 (the block size for odd bit depths; the declared byte rate when that is 0); the length is the smaller of the `data` chunk's size (when not 0) and the bytes actually there, divided by the bytes per second ([`WAVEFORMATEX`](https://learn.microsoft.com/en-us/windows/win32/api/mmreg/ns-mmreg-waveformatex), [`WAVEFORMATEXTENSIBLE`](https://learn.microsoft.com/en-us/windows/win32/api/mmreg/ns-mmreg-waveformatextensible)).
- **MP3:** the frames are walked (1,152 samples each for MPEG-1, 576 for MPEG-2 and 2.5; bitrate and rate from each frame header, ISO/IEC 11172-3 and 13818-3); after the last frame the rest must be an ID3v1 `TAG` (128 bytes), an ID3v2 tag, an APE tag, or fewer than 4 bytes.
Anything else has no length from its headers.
**Inputs.** A WAV or MP3 recording.
**Outputs.** Its length in seconds, or none.
**Errors.** None of its own.
**Related.** S-14.28.

### S-14.30 Other recordings decoded

**Status:** built and tested with a real model
**What it does.** Each recording to decode, in order: a playlist (the test of S-14.33) is refused. Otherwise the container is recognised from its bytes (WAV, AIFF, CAF, FLAC, Ogg, Matroska and WebM, MP4 and M4A, ADTS AAC, MPEG audio) and its default audio track decoded (PCM including A-law and mu-law, ADPCM, FLAC, Vorbis, AAC-LC, ALAC, MPEG layers I to III); a damaged packet is skipped, and a file cut short keeps what came before the cut. Each frame's channels are averaged into one (samples from −1 to 1), at the track's own rate (that of its first decoded block).
- **Samples one recording may decode:** the request's first recording up to rate × 1,800 and at most 86,400,000; a later one up to rate × min(1,800, ⌈1,800 − the seconds before it⌉) and at most min(86,400,000 × that ÷ 1,800, 86,400,000 − the samples decoded before it), rounded down, where "before it" counts every earlier recording's seconds (passed on or decoded) and only decoded recordings' samples. When either part left is 0 or less, or the recording goes over while decoding, it is refused as too long.
Opus, WMA, AMR, AC-3, HE-AAC and other codecs are not decoded (planned: S-14.40).
**Flag: only source is Studio (for the later legal check)** (86,400,000 samples, which is 48 kHz for 30 minutes).
**Inputs.** The recordings to decode.
**Outputs.** Mono samples and a rate for each.
**Errors.** Too long: 413 `Audio is too long (max 30 minutes).`; a playlist, no recognised container, no audio track, a codec it cannot decode, no samples, or a rate of 0: 400 `Could not decode the provided audio file.`
**Related.** S-14.28, S-14.31, S-14.33, S-14.40.

### S-14.31 Recording lengths and fitting into 25 MiB

**Status:** built, tested with the fake server only
**What it does.**
- **Lengths:** each recording in order, passed on or decoded (samples ÷ rate): under 0.001 seconds is refused as too short; the running total over 1,800 seconds as too long.
- **Size:** the WAV budget is 26,214,400 bytes (25 MiB) minus the bytes of the recordings passed on. With one decoded recording: kept as it is when 44 + 2 × samples fits the budget; else its new rate is ⌊max(1, ⌊(budget − 44) ÷ 2⌋) ÷ seconds⌋, at most its own rate, refused below 8,000, and the samples are resampled to it (refused if they still do not fit). With several: the highest rate R (searched by halving between 0 and the highest of their rates) at which the sum, over them, of 44 + 2 × (samples when R is at least its rate, else max(1, round(samples ÷ rate × R))) fits the budget; each recording above R is resampled to R; refused when R is under 8,000.
- **Resampling** (linear): the new length is round(samples ÷ old rate × new rate) (halves to even), at least 1; new sample i is read at time i × (duration ÷ new length) on the straight line between the two old samples around it (old sample j at j × (duration ÷ old length)), the last old sample past the end.
**Flag: only source is Studio (for the later legal check)** (0.001 seconds, 25 MiB, 8,000 Hz).
**Inputs.** The recordings' lengths and samples.
**Outputs.** Decoded recordings that fit.
**Errors.** 400 `Audio is too short (min 1 ms).`; 413 `Audio is too long (max 30 minutes).`; a rate below 8,000: 400 `Could not decode the provided audio file.`
**Related.** S-14.28, S-14.30, S-14.32.

### S-14.32 The WAV written, and where recordings go

**Status:** built and tested with a real model
**What it does.** Each decoded recording becomes a WAV with a 44-byte header (`RIFF`; a 16-byte `fmt `: PCM, 1 channel, its rate, 2 bytes a sample, 16 bits; `data`): samples that are not a number or are infinite become 0; when the loudest is over 1, all are divided by it; each is multiplied by 32,767 and cut toward zero to 16 bits. A rate whose byte rate (rate × 2) does not fit in 32 bits is refused. Then every `input_audio` part is removed from every message, and each recording, in order, is added at the end of the latest `user` message's content as `{"type": "input_audio", "input_audio": {"data": <base64, without any header>, "format": "wav" or "mp3"}}` (text content first becomes a text part).
**Inputs.** The prepared recordings.
**Outputs.** The chat with its recordings on the latest user turn.
**Errors.** 400 `Could not decode the provided audio file.`
**Related.** S-14.27 to S-14.31.

### S-14.33 Clips on a running model

**Status:** built, tested with the fake server only
**What it does.** On `POST /v1/chat/completions`, once the model runs, after its recordings: a request with clips on a model that does not take video (S-14.35) is refused. The clip checks run again (S-14.4). For each clip, only as much of its base64 as gives its first 1,048,576 bytes is decoded; it is a playlist when, after a byte-order mark, spaces, tabs and line breaks, it starts `#EXTM3U` or `ffconcat`, or when, before its first zero byte, it holds `<mpd` and `dash:profile` or `3gpp:pss:profile:dash1` (any letter case), and a playlist is refused (it would make the model server open the files it names). Each clip part then becomes `{"type": "input_video", "input_video": {"data": <base64, without its header>}}`. Clips are passed on as they came (shrinking them is planned: S-14.39). HLS playlists are [RFC 8216](https://www.rfc-editor.org/rfc/rfc8216)'s, `ffconcat` is FFmpeg's [concat format](https://ffmpeg.org/ffmpeg-formats.html#concat), DASH manifests are ISO/IEC 23009-1's. **Flag: only source is Studio (for the later legal check)** (the 1 MiB looked at).
**Inputs.** The chat's clips; the running model.
**Outputs.** `input_video` parts.
**Errors.** No video: 400 `Video provided but the current GGUF model cannot take video input. It needs an mmproj with video support, and ffmpeg/ffprobe installed.`; a playlist: 400 `Could not process the provided video file.`; the clip checks' refusals (S-14.4).
**Related.** S-14.4, S-14.35, S-14.39.

### S-14.34 The projector

**Status:** built and tested with a real model
**What it does.** A vision or audio model needs a second file beside its model file, its multimodal projector. A local model's projector is set in its entry's `[local_model.multimodal_projector]` table with `source`:
- a GGUF file on this computer (a path on another computer or a device is refused, S-2.18);
- `"auto"`: the projector of the model's Hugging Face repo, downloaded with the model and chosen as S-18 says, for a model whose `source` is `org/repo:QUANT`;
- an `https` link pinned by `sha256`, as the existing format allows: downloaded as S-18 says (planned there).
A model found on disk may have a projector found with it (S-19). The projector is set only in the entry, not on the load route. At start, the model server gets `--mmproj <file>` (unless S-14.36 leaves it out); when no projector is passed, `--no-mmproj-auto` is passed instead, so the model server never picks one beside the model file by itself. A projector given in `extra_args` (`--mmproj`, `-mm`; S-11.15) counts too: the last one on the command line is the one the model runs with. The projector is counted in memory estimates and fitting (S-12.24) and may be kept off the card (`--no-mmproj-offload`, S-12). These are llama.cpp's own options ([llama-server README](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)).
**Inputs.** The entry's projector table; `extra_args`.
**Outputs.** The projector the model server starts with.
**Errors.** `source = "auto"` on a model whose `source` is not `org/repo:QUANT`: a problem of S-2.4, `` local_model "<name>": multimodal_projector source "auto" needs a model source of the form org/repo:QUANT; give the projector's file instead ``. A repo with no projector: S-18. Other path checks: S-2.18, S-2.19.
**Related.** S-2.4, S-2.18, S-2.19, S-9.16, S-11.15, S-12.24, S-14.35, S-14.36, S-18, S-19.

### S-14.35 What a model can take

**Status:** built and tested with a real model
**What it does.**
- **Pictures:** a projector takes pictures when its header says `clip.has_vision_encoder` true, or does not say `clip.has_audio_encoder` true (an older or unreadable file counts as taking pictures). **Audio:** when its header says `clip.has_audio_encoder` true. These are the header keys of llama.cpp's multimodal projectors ([`tools/mtmd/clip-impl.h`](https://github.com/ggml-org/llama.cpp/blob/master/tools/mtmd/clip-impl.h)).
- **A running model** takes pictures and audio by the projector on its model server's command line (S-14.34); none passed, none taken. It takes video when the model server's `GET /props` said `modalities.video` true, read once when the model became ready.
- **A model not running** is judged by S-14.5; a projector file not on disk yet counts as able.
**Inputs.** The projector file's header; the model server's `/props`.
**Outputs.** Whether the model takes pictures, audio and video.
**Errors.** None: an unreadable header counts as pictures.
**Related.** S-4.11, S-14.5, S-14.8, S-14.27, S-14.33, S-14.34.

### S-14.36 Turning pictures off: `images`

**Status:** built and tested with a real model
**What it does.** `images = false` turns a model's vision off without removing its projector. It is set in the model's `[[local_model]]` entry or given on the load route (`"images": false`), kept as other load settings are (S-10.6); `true` and leaving it out are the same.
- **At start:** when it is `false` and the projector takes pictures (S-14.35), no `--mmproj` is passed (and so `--no-mmproj-auto` is, S-14.34); a projector that takes only audio is still passed. A projector set as `"auto"` is still downloaded.
- **Reload:** a running model started with the other value shows `reload_required`, and the load route starts it again (S-10.7).
- **Estimates:** a projector the load would not start is not counted (S-12.24); the estimate's body may give `images` (S-12.19).
- **Model list:** its `images` capability is `false` (S-9.2).
- A picture sent to such a model loads it and is then refused (S-14.5, S-14.8).
**Inputs.** `images`.
**Outputs.** The projector passed or left out.
**Errors.** Not `true` or `false`: `` `images` must be true or false `` (a problem of S-2.4, or on the load route 400 `invalid_load_settings`, S-11.2).
**Related.** S-9.2, S-10.6, S-10.7, S-11.1, S-11.2, S-12.19, S-12.24, S-14.5, S-14.8, S-14.34.

### S-14.37 Media requests are in progress, and can be stopped

**Status:** built, tested with the fake server only
**What it does.** From the moment a request carrying pictures, recordings or clips is about to make its model ready until the model server's reply has begun, the model counts one more request in progress (S-10.10), so idle unload and making room leave it alone while links are fetched and pictures and recordings converted. A cancel by the request's ids (S-8.18, S-8.19) stops its picture fetches and conversions at once, with the usual answer of a stopped request (S-8.21).
**Inputs.** Requests with media; cancels.
**Outputs.** As above.
**Errors.** As S-8.21.
**Related.** S-8.18 to S-8.21, S-10.10, S-10.14.

### S-14.38 Statuses and codes of the media refusals

**Status:** planned, not yet built
**What it does.** Every refusal of this section uses the contract's envelope (C-11.1), type `invalid_request_error`, always with a code (S-4.19):

| Refusal | Status | `code` |
|---|---|---|
| Recordings on the wrong message, too many recordings (S-14.3) | 400 | `unsupported_parameter` |
| A model not running that cannot take the media (S-14.5) | 400 | `malformed_request`, with `"param": "model"` |
| A running model that cannot take pictures, audio or video; audio or video with tools (S-14.7, S-14.8, S-14.27, S-14.33) | 400 | `unsupported_content` |
| Too large or too long: recordings, clips (S-14.3, S-14.4, S-14.28, S-14.30, S-14.31) | 413 | `request_too_large` |
| Every other refusal: too many clips or links, a link's scheme, a fetch, a picture, recording or clip that cannot be read, too short, a playlist | 400 | `malformed_request` |

On the Anthropic routes the same status and message come in Anthropic's shape (S-4.8).
**Inputs.** None.
**Outputs.** None of its own.
**Errors.** As the table says.
**Related.** C-4.4, C-11.1, S-4.8, S-4.19, S-14.3 to S-14.33.

### S-14.39 Shrinking video clips

**Status:** planned, not yet built
**What it does.** When FFmpeg's programs (`ffmpeg`, `ffprobe`) are available, a clip larger than 640 × 360 pixels or shorter than 1 second is made smaller before the model server reads it: at most 640 × 360, at most 4 frames a second, at least 1 second long. Video is refused for a model whose model server cannot find FFmpeg's programs, with S-14.33's "cannot take video input" message, instead of being passed on to fail in the model server. Looking for those programs never reads another app's private folders (S-2.19). **Flag: only source is Studio (for the later legal check)** (640 × 360, 4 frames a second, 1 second).
**Inputs.** Clips; FFmpeg's programs.
**Outputs.** Smaller clips.
**Errors.** As S-14.33.
**Related.** S-2.19, S-14.33.

### S-14.40 Phone and browser audio formats

**Status:** planned, not yet built
**What it does.** Recordings in Opus (in Ogg or WebM, what browsers and many phones record), WMA, AMR, AC-3 and E-AC-3, and HE-AAC are decoded into WAV as S-14.30 to S-14.32 say, instead of being refused with `Could not decode the provided audio file.`
**Inputs.** Such recordings.
**Outputs.** WAV recordings the model server reads.
**Errors.** As S-14.30 to S-14.32.
**Related.** S-14.30.

### S-14.41 Phone photo formats

**Status:** planned, not yet built
**What it does.** HEIC and AVIF photos (what many phones take) are converted as S-14.20 to S-14.23 say, instead of being refused with `Failed to process image.`
**Inputs.** Such pictures.
**Outputs.** PNG or JPEG pictures the model server reads.
**Errors.** As S-14.20 to S-14.26.
**Related.** S-14.20, S-14.21.

## 15. Adapters, helper models and embeddings

This section covers three companions of a local model: fine-tune adapters (LoRA) attached at load, helper models and other ways of drafting tokens ahead that make replies faster (speculative decoding), and embeddings, with the default embedding model the Gateway adds by itself; it also covers rerank. The contract's embeddings and rerank routes are C-15.1 and C-15.2, which the owner kept; who may call them is section 3's (both need the key or the sign-in cookie, S-3.2, S-3.6). Memory estimates for adapters and helpers are section 12's (S-12.24, S-12.30), downloads in general section 18's, and the rule that the default embedding model never pushes other models out is S-10.13.

### S-15.1 Adapters as a load setting: `adapters`

**Status:** built, tested with the fake server only
**What it does.** A local model may run with up to 8 fine-tune adapters. `adapters` is a list of `{"path": "<adapter file>", "scale": <number>}`; in `gateway.toml`, `adapters = [{ path = "<file>", scale = 1.0 }]` on a `[[local_model]]` entry. It is set in the entry (S-2.26) or given in a call to `POST /admin/load-model` (S-10.5), and a call's list is kept for later loads as S-10.6 says. Left out or `null`: not set; `[]`: no adapters, replacing a list set earlier. `scale` left out or `null` is 1. The list is checked wherever it is given, every problem reported:
- not a list, or an item not an object: `` `adapters` must be a list of {"path": "<adapter file>", "scale": <0 to 2>} objects ``; an item key other than `path` and `scale`: `` `adapters`: `<key>` is not an adapter field (use `path` and `scale`) ``;
- `path` missing, not text, or (surrounding spaces removed) empty or over 512 characters: ``each LoRA needs a `path` of 1 to 512 characters``;
- `scale` not a number from 0 to 2: ``LoRA '<path>': `scale` must be a number from 0 to 2``;
- more than 8 items: `` `adapters` may name at most 8 adapters ``; the same `path` text twice: `duplicate LoRA path '<path>'; list each adapter at most once`.
The limits (0 to 2, at most 8, each once): **Flag: only source is Studio (for the later legal check)**.
**Inputs.** `adapters` in the entry or the load route's body.
**Outputs.** The adapters each load uses.
**Errors.** In `gateway.toml`: a problem of S-2.4, written `local_model "<name>": <message>` (start-up stops, or 422 `config_write_rejected` when staging or applying). On the load route: 400 `invalid_load_settings`, the problems joined by `; ` (S-11.2), and nothing is stopped, loaded or remembered.
**Related.** S-2.4, S-2.26, S-10.5, S-10.6, S-11.1, S-11.2, S-15.2 to S-15.9.

### S-15.2 How adapters reach the model server

**Status:** built and tested with a real model
**What it does.** At each start of the model server, after the projector option (S-14) and before the other load settings and `extra_args` (S-11.3), each adapter in order gives: nothing when its scale is 0; `--lora <file>` when its scale is exactly 1; otherwise `--lora-scaled <file>:<scale>`, the scale written in its shortest form (`0.5`, `1.5`). These are llama.cpp's options (llama-server README). The model server splits a list of adapters at `,` and `FILE:SCALE` at every `:`, so before anything is stopped or started:
- a path holding `,` is refused: `LoRA '<path>': llama-server splits adapter lists at ',', so the path can't contain one`;
- for a scale other than 1, a path holding `:` is refused: `LoRA '<path>': llama-server reads a scale as FILE:SCALE and can't split this path at ':'. Use scale 1, or keep the adapter on the same drive as the Gateway's working folder`; except on Windows a path `X:\rest` or `X:/rest` with no other `:`, where `X` is the drive of the Gateway's working folder (letter case ignored), which the model server shares: it is passed as `\rest`.
`--lora` and `--lora-scaled` written in a hand-written `extra_args` list are passed as written, after these (S-11.16).
**Inputs.** The adapters in effect; the Gateway's working folder.
**Outputs.** The model server's adapter options.
**Errors.** The two refusals above: 400 `invalid_load_settings` on the load route; 400 `invalid_adapter` on any other load (S-15.10); a problem of S-2.4 in `gateway.toml`.
**Related.** S-11.3, S-11.16, S-14, S-15.1, S-15.10.

### S-15.3 Who may name an adapter file

**Status:** built, tested with the fake server only
**What it does.** Every holder of the key or the sign-in cookie may name any adapter file on this computer, in an entry or a load route call, inside or outside the Gateway's folders (keyless requests can neither load nor stage, S-3.2, S-3.6). Two kinds of path are refused from the text alone, before any file call, wherever adapters are named (`gateway.toml` at start-up, a staged edit, a load route call, and before every load, for adapters set earlier): a path on another computer or a device (S-2.18; this refusal is kept on purpose, because Windows would send the owner's sign-in details to the computer it names), and a path inside another app's private folder (S-2.19).
**Inputs.** Each adapter's `path`.
**Outputs.** The path accepted, or refused.
**Errors.** `LoRA '<path>' is a network or device path; only files on this computer's drives may be named (Windows would contact the computer it names)`; `LoRA '<path>' is inside another app's private folder, which the Gateway never reads or writes.` Statuses: a problem of S-2.4 in `gateway.toml` or a staged edit; 400 `invalid_load_settings` on the load route; 400 `invalid_adapter` before any other load.
**Related.** S-2.18, S-2.19, S-3.2, S-3.6, S-15.1, S-15.4, S-15.5.

### S-15.4 Adapters a load route call names are checked first

**Status:** planned, not yet built
**What it does.** The owner's decision (a bug fix): an adapter named in the call to `POST /admin/load-model` (or `POST /models/load`) that starts this load gets the checks of S-15.5, in the same order and with the same messages, before anything is unloaded to make room and before a running copy of the same model is stopped (S-10.7). So a path that is not a usable adapter (missing, a folder, unreadable, not a GGUF file, another kind of adapter) is refused while every loaded model is still running. A path the adapter list (S-15.11) shows as a PEFT folder gets S-15.12's refusal, also before anything is stopped. Beyond these, S-15.1 to S-15.3 and S-15.6 apply; a file that passes and still fails at the model server's start fails the load as any failed start does (S-10.28, S-15.8).
**Inputs.** The load route call's `adapters`.
**Outputs.** The adapters accepted, or the first problem.
**Errors.** A refused adapter: 400 `invalid_adapter` (S-15.10). A failed start: 502 `model_load_failed` (S-10.28, S-15.8).
**Related.** S-10.5, S-10.7, S-10.28, S-12.24, S-15.5, S-15.8, S-15.10, S-15.12.

### S-15.5 Adapters set in an entry are checked

**Status:** built, tested with the fake server only
**What it does.** Adapters that a staged edit adds or changes in a `[[local_model]]` entry (S-2.7), and, before each load, the adapters that load takes from the model's entry rather than from the load route call that started it (loads started by a request, by the start-up profile, or by a load route call that gave no `adapters`), get these checks, each adapter with a scale above 0, in this order, before anything is unloaded or started. Each message names only the path as written and a plain reason; nothing read from the file is ever shown:
1. a folder: `LoRA '<path>' is a folder, not a GGUF adapter file`;
2. not there: `LoRA '<path>' is no longer present on disk`;
3. a file that cannot be opened for reading: `LoRA '<path>' can't be read`;
4. its GGUF header's key-value part cannot be read whole, or does not say `general.type` = `adapter`: `LoRA '<path>' is not a GGUF LoRA adapter (its header doesn't say general.type = adapter)`;
5. its header does not say `adapter.type` = `lora`, the only kind the model server loads: `LoRA '<path>' is not a LoRA adapter llama-server can load (its header doesn't say adapter.type = lora)`.
Adapters a load route call names get the same checks (S-15.4). A file cut off after the header's key-value part passes and is refused by the model server at start (S-15.8). The header keys are llama.cpp's own (GGUF specification, https://github.com/ggml-org/ggml/blob/master/docs/gguf.md; llama.cpp's adapter loading).
**Inputs.** The adapters of a staged edit or of the model's entry.
**Outputs.** The adapters accepted, or the first problem per adapter.
**Errors.** When staging: 422 `config_write_rejected` with the messages (S-2.7). Before a load: 400 `invalid_adapter` (S-15.10).
**Related.** S-2.7, S-10.28, S-15.4, S-15.8, S-15.10.

### S-15.6 The same adapter file twice

**Status:** built, tested with the fake server only
**What it does.** Two adapters with a scale above 0 that are the same file, judged from their spellings alone (each made absolute against the Gateway's working folder, `.` and `..` worked out, letter case ignored on Windows; the disk is not asked, so links are not followed), are refused wherever adapters are named and before every load: `LoRA '<second path>' is the same file as '<first path>'; list each adapter at most once`.
**Inputs.** The adapters.
**Outputs.** The list accepted, or refused.
**Errors.** As S-15.3's statuses.
**Related.** S-15.1, S-15.3.

### S-15.7 A model file that is itself an adapter

**Status:** built, tested with the fake server only
**What it does.** Before every load, a model whose file exists and whose GGUF header says `general.type` = `adapter` is refused before anything is unloaded or started; a model downloaded from Hugging Face gets the same check once its file is on disk (S-18).
**Inputs.** The model's file header (S-9.16).
**Outputs.** None of its own.
**Errors.** 400 `invalid_adapter`, `This GGUF is a LoRA adapter and needs a matching base model. Select a full model GGUF for chat, or use this adapter with its base model.`
**Related.** S-9.16, S-15.10, S-18.

### S-15.8 Error texts never show a file's contents

**Status:** built and tested with a real model
**What it does.** The model server writes to its output every header value of an adapter or GGUF file it reads, the value it did not expect, and the first bytes of a file that is not a GGUF file, and a failed load's error quotes the model server's last lines (S-1.12, S-10.28). So, in every error text a caller can see (the load's answer, a request that started the load, the model's `error` in `/admin/status`), the lines where the model server quotes a file are left out: each line naming one of llama.cpp's adapter or GGUF reading functions (a word starting `llama_adapter_`, `llama_lora_adapter_` or `gguf_`, followed by `:`), together with the lines after it up to the next line that starts like a model server line (after an optional time stamp of digits and dots, then a capital letter and a space: up to two words, then a name of letters, digits, `_` and `.`, then `:` followed by a space or the line's end). The error quotes the last 20 of the remaining lines, after the line `(N line(s) where llama-server quotes what it read from an adapter or GGUF file left out here; the load log has them)` when any were left out. The model server's log file (S-1.12, readable only by the owner's pages, S-21) keeps every line.
**Inputs.** The model server's last output.
**Outputs.** The error text.
**Errors.** None of its own.
**Related.** S-1.12, S-10.25, S-10.28, S-15.4, S-15.5, S-21.

### S-15.9 Adapters and starting a model again

**Status:** built, tested with the fake server only
**What it does.** Adapters count among the load settings S-10.7 compares, as the model server would see them: adapters with scale 0 are left out (a list of only such adapters is the same as none, and adding or removing one starts nothing again). A running model whose adapters change shows `reload_required` and is started again by the next load route call (S-10.7). The model's details show its adapters in `load_settings` (S-9.17).
**Inputs.** The adapters in effect and those it runs with.
**Outputs.** `reload_required`; a restart at the next load.
**Errors.** None of its own.
**Related.** S-9.17, S-10.7, S-11.3.

### S-15.10 Statuses and codes of adapter refusals

**Status:** planned, not yet built
**What it does.** Refusals of adapters use the contract's envelope (C-11.1) and S-4.19's rule for statuses: in `gateway.toml` at start-up, a problem of S-2.4 (start-up stops); when staging or applying, 422 `config_write_rejected`; on the load route (and `POST /models/load`), the list's own problems (S-15.1 to S-15.3, S-15.6) are 400 `invalid_load_settings`; any other refusal before a load (S-15.2 to S-15.7, S-15.12), on the load route or a request that loads, is 400, type `invalid_request_error`, code `invalid_adapter`, and leaves the model's state as it was (not `failed`). A start the model server refuses is 502 `model_load_failed` (S-10.28). On the Anthropic routes these come in Anthropic's shape (S-4.8).
**Inputs.** None.
**Outputs.** None of its own.
**Errors.** As above.
**Related.** C-11.1, S-2.4, S-2.7, S-4.8, S-4.19, S-10.28, S-11.2.

### S-15.11 Listing adapters: `GET /admin/adapters`

**Status:** built and tested with a real model
**What it does.** Lists the fine-tune adapters found on this computer, for the Settings page. Reachable from this computer only, with the key or the sign-in cookie (S-3.4, S-3.6). It looks in the models folder (`[local] model_storage_dir`) with all its subfolders, then in each scan folder (`[local] scan_dirs`, S-19) with its own `subfolders` setting, never entering the models folder from a scan folder nor any refused place (S-2.18, S-2.19); a folder searched counts too. Entries are visited in name order; at most 2,000 entries are looked at in each place searched (the models folder with everything under it is one place, each scan folder with its subfolders another). What counts: `.gguf` files (any letter case) whose header says `general.type` = `adapter`; and folders that look like a PEFT adapter (holding `adapter_config.json`, or a file whose name starts `adapter_model` and ends `.safetensors` or `.bin`, letter case ignored). Each path once (letter case ignored on Windows), newest modification time first, then by path.
**Inputs.** None.
**Outputs.** 200 `{"adapters": [...], "model_storage_dir": "<the models folder's full path>"}`, each entry:
- `title`: the path from the folder searched, `/` between parts, `.gguf` removed (the folder's own name for the folder itself);
- `path`: the full path (a Windows `\\?\` prefix removed), as it may be given in `adapters`; paths are shown as they are to every caller this route admits;
- `base_model`: S-15.12's, or `null`;
- `source`: `model_storage_dir` or `scan_folder`;
- `format`: `gguf` for a GGUF adapter, `peft` for a PEFT folder;
- `size_bytes`: a file's size, or a folder's files added up (at most 2,000 entries);
- `features`: `null` for a GGUF adapter; for a PEFT folder, S-15.12's.
**Errors.** A keyless request: 401 (S-3.2). Another computer: 403 (S-3.4).
**Related.** S-2.18, S-2.19, S-3.2, S-3.4, S-3.6, S-15.12, S-19.

### S-15.12 Base models and PEFT folders in the list

**Status:** built, tested with the fake server only
**What it does.** For each entry of S-15.11:
- **A GGUF adapter's base model:** its header's `general.base_model.0.repo_url` when that is `https://huggingface.co/<org>/<name>` (giving `<org>/<name>`); else `base_model` in an `export_metadata.json` in its folder, then in the folder above (**Flag: only source is Studio (for the later legal check)**: that file is written by one fine-tuning tool's GGUF export); else `base_model_name_or_path` in an `adapter_config.json` beside it; else the header's `general.base_model.0.name`.
- **A PEFT folder's base model:** `base_model_name_or_path` in its `adapter_config.json`.
- **A PEFT folder's `features`**, from its `adapter_config.json` (`null` without one): `dora` (`use_dora` true, or `fine_tune_type` `dora` in any letter case); `full_state` (true when `full_state_modules` or `modules_to_save` is a non-empty list or object; otherwise from `adapter_model.safetensors`: true when any tensor name lacks `.lora_`; else from `adapters.safetensors`: true when any tensor name does not end in `.lora_a`, `.lora_b` or `.m`, `__metadata__` left out; `null` when neither can be read); `moe_target_parameters` (`target_parameters` not empty); `non_uniform` (`rank_pattern` or `alpha_pattern` not empty, or one of the per-module rank and scale keys an MLX fine-tuning export writes, whose names are listed in REQUIREMENTS.md).
- **A PEFT folder named as an adapter** to load (one the list shows) is refused, since the model server loads only GGUF adapters: `LoRA '<path>' is a PEFT adapter folder; llama-server loads only GGUF adapters (convert it with llama.cpp's convert_lora_to_gguf.py)`.
JSON files may start with a byte-order mark. The keys are Hugging Face PEFT's (https://huggingface.co/docs/peft) and MLX-LM's adapter files; the base-model header keys are GGUF's. Which keys make `full_state` and `non_uniform`: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** The adapter files and folders.
**Outputs.** `base_model`, `features`; the PEFT refusal.
**Errors.** The PEFT refusal: as S-15.10.
**Related.** S-15.4, S-15.10, S-15.11, S-15.13.

### S-15.13 An adapter's base model by its path: `GET /admin/adapters/base-model?path=`

**Status:** built, tested with the fake server only
**What it does.** Tells which base model a PEFT adapter folder needs, from the path alone (the list is not consulted; a relative path is read from the Gateway's working folder). Reachable from this computer only, with the key or the sign-in cookie (S-3.4, S-3.6). A path refused by S-2.18 or S-2.19, from its text or where it resolves, gets the 404 below without any other file call. It answers only when the path is a folder holding `adapter_config.json`, or a file named `adapter_model*.safetensors` or `adapter_model*.bin` (letter case ignored, first 2,000 entries), and then:
1. with `adapter_config.json`: read as UTF-8 (a leading byte-order mark skipped), it must be a JSON object, else 404; a non-empty text `base_model_name_or_path` is the answer;
2. otherwise the folder's own name, read as a training-run folder name: split at its last `_`; the part after must be 6 or more ASCII digits, optionally followed by `-` and 2 or more digits; in the part before, the last `__project-` that is not the escaped `__project--`, and everything after it, are cut off, then `__project--` becomes `__project-`; what is left must start with a fixed prefix followed by `_`, and the rest must be 1 to 96 of `A-Z a-z 0-9 _ . -`, without `--` or `..`, not starting or ending with `-` or `.`, not ending `.git`; the answer is `<organisation>/<rest>`. The prefix and the Hugging Face organisation are one fine-tuning tool's and are given in REQUIREMENTS.md (**Flag: only source is Studio (for the later legal check)**).
A GGUF adapter, listed or not, gets the 404 (its base model is in the list, S-15.12).
**Inputs.** Query parameter `path` (required).
**Outputs.** 200 `{"path": "<path as given>", "base_model": "<name>"}`.
**Errors.** `path` missing or empty: 400 `malformed_request`. Anything else (a GGUF file, a folder without adapter files, a name that does not read, a refused path): 404, type `invalid_request_error`, code `base_model_not_found`, `Could not determine base model for LoRA: <path>`. A keyless request: 401 (S-3.2). Another computer: 403 (S-3.4).
**Related.** S-2.18, S-2.19, S-3.2, S-3.4, S-3.6, S-15.11, S-15.12.

### S-15.14 Helper-model decoding: `[local_model.speculative]`

**Status:** built, tested with the fake server only
**What it does.** Each local model chooses how its model server drafts tokens ahead (speculative decoding), with the existing format's companion table (C-12.3):

| Key | Value | Left out |
|---|---|---|
| `type` | `auto`, `off`, `mtp`, `dspark`, `dflash`, `eagle3`, `ngram`, `mtp-ngram` or `ngram-simple` | `auto` |
| `draft_max` | Tokens a helper drafts per step, a whole number from 1 to 16 | S-15.21 |

`type` is read with surrounding spaces removed and in any letter case; blank is `auto`. Other spellings are read as these: `default` as `auto`; `draft-mtp` (the existing format's and llama.cpp's spelling) as `mtp`; `draft-dspark`, `draft-dflash`, `draft-eagle3` as `dspark`, `dflash`, `eagle3`; `ngram-mod` as `ngram`; `mtp+ngram` as `mtp-ngram`; `none`, `disable` and `disabled` as `off`; a comma list (such as `ngram-mod,draft-mtp`) as `mtp-ngram` when it holds both an MTP and an n-gram spelling, `mtp` or `ngram` when it holds one, else `auto`; any other text as `auto` (a misspelling falls back to the safe choice). The same keys may be given in a load route call as `"speculative": {"type": ..., "draft_max": ...}` and are kept for later loads as S-10.6 says. A running model whose `type` or `draft_max` changes shows `reload_required` (S-10.7); `auto` and left out count as the same.
**Inputs.** The entry's table; the load route's `speculative`.
**Outputs.** The mode and depth each load uses.
**Errors.** `type` not text: `` `speculative.type` must be a string ``; `draft_max` `true` or `false`: `` `speculative.draft_max`: Expected a number, got a boolean. ``; otherwise not a whole number from 1 to 16: `` `speculative.draft_max` must be a whole number from 1 to 16 ``. In `gateway.toml`: a problem of S-2.4 (`local_model "<name>": <message>`); on the load route: 400 `invalid_load_settings` (S-11.2).
**Related.** C-12.3, S-2.26, S-10.6, S-10.7, S-11.1, S-11.2, S-15.15 to S-15.30.

### S-15.15 What the model server build offers

**Status:** built and tested with a real model
**What it does.** The choice of options depends on what the installed model server accepts, read from its help (S-11.13), using the `--spec-type` option's block of help lines (its line and the description lines after it; without such a block, every help line naming `--spec-type`):
- MTP: `draft-mtp` when that text is in the block, else `mtp` when that word is (not inside a longer name); none when the help could not be read or has no `--spec-type` block. DSpark, DFlash and EAGLE-3: `draft-dspark`, `draft-dflash`, `draft-eagle3` as words in the block, with a readable help only.
- An option is "real" when the help names it and its block does not say "argument has been removed". N-gram settings: the current names when `--spec-ngram-mod-n-match`, `--spec-ngram-mod-n-min` and `--spec-ngram-mod-n-max` are all real; the older ones when `--spec-ngram-size-n`, `--draft-max` and `--draft-min` are; else none. The depth option: `--spec-draft-n-max` when real, else `--draft-max` when real, else `--spec-draft-n-max`.
- The help is "inconclusive" when it could not be read or is empty. Whether `--no-spec-draft-backend-sampling` is real is noted.
The option names are llama.cpp's (llama-server README).
**Inputs.** The model server's help.
**Outputs.** The types and options this build offers.
**Errors.** None: an unreadable help gives "inconclusive".
**Related.** S-11.13, S-15.18 to S-15.22.

### S-15.16 Helper files beside a model: names and pairing

**Status:** built and tested with a real model
**What it does.** Helper files are looked for beside the model's file (for a downloaded model, beside its downloaded file; helpers recorded with its download come first, S-15.27). F is the model's folder; the search root R is F, or F's parent when F's name is a quant label (such as `Q4_K_M` or `UD-Q4_K_XL`, optionally followed by `-<n>bpw`). Names are compared in lower case.
- A helper's *family* is its file name without `.gguf`, without its kind's `<kind>-` prefix, a shard suffix `-NNNNN-of-NNNNN`, a trailing `-<KIND>`, a trailing quant label (an optional `UD-`, then one of `MXFP<n>…`, `NVFP<n>…`, `IQ<n>_<X>…`, `TQ<n>_<n>` or `PTQ<n>_<n>`, `Q<n>_K_<X>`, `Q<n>_<n>` with an optional `_G<n>` or `PQ…`, `Q<n>_K`, `BF16`, `F16`, `F32`, optionally followed by `-<n>bpw`), and, for MTP, a trailing `-shared`. A helper *pairs* with a model file when the model's file name starts with the family and the next character, if any, is not a letter or digit.
- A helper named `<x>-NNNNN-of-MMMMM.gguf` is used through its first file, only when every file of the set is in the same folder; its size is the whole set's.
The naming rules and the quant label list: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** The model's file and folder.
**Outputs.** Candidate helper files, used by S-15.17 to S-15.19.
**Errors.** None.
**Related.** S-15.17 to S-15.19, S-15.27.

### S-15.17 MTP head files

**Status:** built, tested with the fake server only
**What it does.** A model whose header has `<arch>.nextn_predict_layers` above 0 carries its own MTP head, and no head file is looked for (one beside it is never passed). Otherwise the head file is: a file in F, `F/assets` or R named `mtp-*.gguf` that pairs (S-15.16), the most specific family (the longest) first, else by name; or a file in a folder named `mtp` (any letter case) inside those, named `mtp-*.gguf` or `*-mtp.gguf`, that pairs, ranked by family, then precision (`Q8_0`, `Q6_K`, `Q5_K`, `Q4_K` or `Q4_0`, `BF16` or `F16`, others), then names with `-shared-` last, then size, then name; a folder copy is used only when its family is more specific than the best top-level one. A head file the model server cannot open on its own (its tensor list has no `token_embd.weight` and its header does not say `<arch>.nextn_shared_target_tensors` = true; an unreadable file counts as fine) is dropped with a warning in the log and remembered as "unloadable" (S-15.18). The header keys are llama.cpp's.
**Inputs.** The model's header; files beside it.
**Outputs.** The MTP head file, or none, or "unloadable".
**Errors.** None.
**Related.** S-15.16, S-15.18, S-15.20.

### S-15.18 DSpark and DFlash helper files

**Status:** built and tested with a real model
**What it does.**
- **DSpark helper:** files in F, `F/assets`, R, and a folder named `dspark` in each, named `dspark-*.gguf` or with a name (without shard suffix) ending `-dspark`, that pair; ranked by family, then precision (`Q8_0`, `Q4_0`, `BF16` or `F16`, others), size, name.
- **DFlash helper:** files named `dflash-*.gguf` in F and R only. One whose family pairs with another GGUF file in those folders, and not with this model, is left out. Ranked: those that pair with this model first (most specific family first), then the rest; then precision as for DSpark, size, name. The first whose header says `general.architecture` = `dflash` is used.
**Inputs.** Files beside the model.
**Outputs.** The DSpark and DFlash helpers, or none.
**Errors.** None.
**Related.** S-15.16, S-15.20.

### S-15.19 What counts as an MTP model

**Status:** built and tested with a real model
**What it does.** For the choice of options (S-15.20), a model is an *MTP model* when its header has `nextn_predict_layers` above 0, or its name (the `org/repo` of a downloaded model, else its file's path) or file name holds `-mtp` or matches `gemma[-_]?4[-_]` (Gemma 4 ships its head as a separate file), or an MTP head file was found or dropped as unloadable (S-15.17). It is *too small* when its name gives fewer than 3 billion parameters (the first of `a<n>b`, `e<n>b` or `<n>b` between `-`, `_`, `/` or the ends; `m` in place of `b` means millions) and there is no MTP head file. Its *head is missing* when there is no head file and no own head, and it has a Gemma 4 name or an unloadable head. These rules (the name patterns and the 3 billion): **Flag: only source is Studio (for the later legal check)**.
**Inputs.** The model's names and header; S-15.17's result.
**Outputs.** MTP model, too small, head missing.
**Errors.** None.
**Related.** S-15.17, S-15.20.

### S-15.20 The options for each mode

**Status:** built and tested with a real model
**What it does.** At each start of the model server, the speculative options go after the Gateway's own options and before `extra_args` (S-11.3). D is the depth option and its value (S-15.21). "N-gram" means `--spec-type ngram-mod --spec-ngram-mod-n-match 24 --spec-ngram-mod-n-min 48 --spec-ngram-mod-n-max 64` (older builds: `--spec-ngram-size-n 24 --draft-min 48 --draft-max 64`), or nothing with reason `build_outdated` on a build without n-gram settings (S-15.15). "Default" means `--spec-default` (llama-server's own default strategy), added whatever the build lists, so on a build without that option a load in `auto` fails at start until the model is set to `off` (S-11.17). "The fallback" (head missing) is n-gram when the build has n-gram settings, else default, with reason `helper_unloadable` (an unloadable head) or `helper_not_found`. "MTP" is, when the build has no MTP type, default with reason `build_lacks_type` (none when the help is inconclusive); else `[--model-draft <head file>] --spec-type <draft-mtp or mtp> D`, and *chained* with n-gram the type is `ngram-mod,<draft-mtp or mtp>` followed by the n-gram settings (older builds: only `--spec-ngram-size-n 24`). "A helper file" of kind K (dspark, dflash) is `--model-draft <file> --spec-type draft-K D`. By mode:
- `off`: nothing. `ngram-simple`: `--spec-type ngram-simple`. `ngram`: n-gram. `eagle3`: default, reason `helper_not_found` (or `build_lacks_type` when the build has no `draft-eagle3`).
- `dspark`, `dflash`: the build has no such type: default, reason `build_lacks_type`; no helper found: default, reason `helper_not_found`; else the helper file.
- `mtp`, `mtp-ngram`: not an MTP model: default for `mtp`, n-gram for `mtp-ngram`; head missing: the fallback; else MTP (chained for `mtp-ngram`).
- `auto`, the first that applies: (1) a model with its own head and hybrid layers (`ssm.inner_size` and `full_attention_interval` in its header), no head file, a graphics card found, some layers off the card (the load's plan is partial, S-12.37, or `gpu_layers` is set below the layer count) and an MTP type in the build: `--spec-type none`, reason `mtp_partial_offload`; (2) a DSpark helper and the build has DSpark: that helper; (3) a DFlash helper and the build has DFlash, unless a projector is loaded and the model's header has M-RoPE sections (`rope.dimension_sections` with an entry above 0) while the helper's does not: that helper; (4) a model with its own head and `attention.kv_lora_rank` (MLA), no head file, architecture not `glm5next` or `glm5-next`, and the environment variable `RUNVIL_MLA_MTP` not `1`, `true`, `yes` or `on`: n-gram when the build has it, else nothing; reason `mla_mtp_disabled`; (5) an MTP model, not too small: head missing: the fallback; else MTP, chained with n-gram when no graphics card was found; (6) an MTP model, too small: head missing: the fallback; else n-gram when the build has it, else nothing; (7) any other model: default.
- On a Vulkan build (S-12.1), when the options run a helper type (anything but `none` and the n-gram types), the model's vocabulary size is not a multiple of 64 and the build has the option: `--no-spec-draft-backend-sampling` after them.
The option names are llama.cpp's. The n-gram numbers (24, 48, 64), the order of `auto`'s steps and the Vulkan rule: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** The mode; S-15.15 to S-15.19; the load's plan and the cards found (S-12).
**Outputs.** The speculative options, a fallback reason.
**Errors.** None of its own: a start that fails is S-15.25.
**Related.** S-11.3, S-11.17, S-12.1, S-12.37, S-15.14 to S-15.19, S-15.21 to S-15.25.

### S-15.21 Draft depth

**Status:** built and tested with a real model
**What it does.** The depth passed with a helper or MTP (S-15.20) is `draft_max` when set, otherwise 2 when a graphics card was found and 3 when none was (3 for DSpark either way). The defaults: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** `draft_max`; the cards found (S-12).
**Outputs.** The depth.
**Errors.** None.
**Related.** S-12, S-15.14, S-15.20.

### S-15.22 Options and variables that set speculation themselves

**Status:** built, tested with the fake server only
**What it does.** When the model's `extra_args` hold `--spec-type` or `--spec-default` (also written `--option=value`), the Gateway adds no speculative options of its own and reports `speculative_type` as `null` (S-15.24). Otherwise the model server is started without the environment variables `LLAMA_ARG_SPEC_DRAFT_MODEL`, `LLAMA_ARG_SPEC_DRAFT_HF_REPO`, `LLAMA_ARG_SPEC_TYPE`, `LLAMA_ARG_MODEL_DRAFT` and `LLAMA_ARG_HFD_REPO` (llama.cpp's own), whether inherited from the Gateway or named in the model's `env` (S-11.23), so the mode chosen here is the one that runs. A staged `extra_args` list cannot hold the model server's draft-model options for a file on another computer or in another app's folder (S-11.15).
**Inputs.** `extra_args`; the environment and `env`.
**Outputs.** The model server's options and environment.
**Errors.** None of its own.
**Related.** S-11.15, S-11.16, S-11.23, S-15.20, S-15.24.

### S-15.23 Helpers in the memory estimate and fitting

**Status:** built, tested with the fake server only
**What it does.** The helper file a start would open (chosen as S-15.20 does, assuming a graphics card and no partial offload; helpers recorded with the download first, else found beside the file) is counted in the memory estimate, the room check between models (S-10.12), fitting and the offload planner, as S-12.24 says; `type = "off"` counts none. The estimate's body may give `speculative` with `type` (checked as S-15.14). The offload planner declines to run with a helper file and several cards (S-12.40).
**Inputs.** The mode; the helper file.
**Outputs.** `draft_bytes` and `draft_path` in the estimate (S-12.24).
**Errors.** As S-12.29.
**Related.** S-10.12, S-12.24, S-12.30, S-12.40, S-15.20.

### S-15.24 Helper-model fields in the load report

**Status:** built and tested with a real model
**What it does.** The load route's answer (S-10.5), the model's entry in `/admin/status` (S-10.25) and its library row while loaded (S-9.7) carry, each `null` while the model is not running:
- `speculative_type`: the mode asked for (`auto` when not set; `null` when `extra_args` set speculation themselves, S-15.22);
- `speculative_draft_max`: `draft_max` when set, else `null`;
- `speculative_helper`: `dspark` or `dflash` when that helper was chosen or that mode asked for, `eagle3` for that mode, else `mtp`; `null` for `off`, `ngram-simple` and speculation set by `extra_args`;
- `speculative_fallback_reason`: one of `helper_unloadable`, `helper_not_found`, `build_lacks_type`, `build_outdated`, `mtp_partial_offload`, `mla_mtp_disabled`, `runtime_error` (S-15.20, S-15.25, S-15.26), else `null`;
- `speculative_launched`: what the model server runs: `draft-mtp`, `draft-dflash`, `draft-dspark`, `ngram-mod`, `ngram-simple`, `default`, `none`, or `null`;
- `speculative_draft_path`: the `--model-draft` file, or `null`.
The log names the choice, the helper file and the reason.
**Inputs.** The options chosen.
**Outputs.** The fields above.
**Errors.** None.
**Related.** S-9.7, S-10.5, S-10.25, S-15.20, S-15.22, S-15.25, S-15.26.

### S-15.25 A start that fails with a helper

**Status:** built, tested with the fake server only
**What it does.** When the model server, started with the Gateway's own options for a helper type (`draft-mtp` or `mtp`, `draft-dspark`, `draft-dflash`, `draft-eagle3`), exits while starting or refuses an option, for any reason, it is started once more with `--spec-default` in place of those options. `speculative_fallback_reason` is then `build_outdated` when its output said `unknown model architecture`, else `runtime_error`; `speculative_launched` is `default` and `speculative_draft_path` `null`. Later failures of that load follow S-12.38's retries and the processor fallback (S-13.37, which replays the start with the helper first when it can keep the helper off the card).
**Inputs.** The model server's exit and output while starting.
**Outputs.** One more start without the helper.
**Errors.** When the start without the helper fails too: as S-12.38, S-13.37 and S-10.28 say.
**Related.** S-10.28, S-12.38, S-13.37, S-15.20, S-15.24.

### S-15.26 MTP crashing while running

**Status:** built, tested with the fake server only
**What it does.** When a loaded model's model server, started with an MTP type in its command line (from the Gateway's options or from `extra_args`), exits by itself, the model is started again without speculative decoding: at once (the Gateway checks every second, one such restart at a time, without holding up idle unloads), or by the next request (S-1.17), whichever comes first. That start uses `off`, and the model's `extra_args` lose their speculative options when they ask for MTP (`--spec-type`, `--spec-default`, `--model-draft`, `-md`, `--spec-draft-model`, the draft repository options, the depth and draft-probability options and the n-gram settings). The load report keeps the mode asked for, with `speculative_helper` `mtp` and `speculative_fallback_reason` `runtime_error`. Restarts after further crashes stay without it; a fresh load (after an unload, or the first load of a run) tries MTP again. A deliberate stop (an unload, making room, idle unload, shutdown) never causes it: once the restart holds the model's load turn, it goes ahead only if the model still has that exited model server, so a model unloaded meanwhile is never loaded again (the log says it was stopped deliberately).
**Inputs.** The model server's exit; its command line.
**Outputs.** The model running again without MTP.
**Errors.** The request that was being answered when the model server died gets S-1.17's one retry after the restart, or an error if the restart comes too late for it.
**Related.** S-1.17, S-1.18, S-10.8, S-10.11, S-10.14, S-15.24.

### S-15.27 Helpers fetched with a downloaded model

**Status:** built, tested with the fake server only
**What it does.** When a load of a model whose `source` is `org/repo:QUANT` has its model (and projector) on disk, the Gateway fetches its helpers, unless the mode is `off` or `extra_args` set speculation themselves:
- the MTP head, when the mode is `auto`, `mtp` or `mtp-ngram` and the model's file has no own head: the first top-level `mtp-*.gguf` by name whose split set is complete;
- a DSpark helper, when the mode is `auto` or `dspark` and the build has DSpark: any helper of that kind (by name or in a `dspark/` folder), `Q8_0` first, then by name;
- a DFlash helper, when the mode is `auto` or `dflash` and the build has DFlash (for `auto`, not when a DSpark helper was fetched): a top-level `dflash-*.gguf` whose complete set is smaller in all than the model's files, ranked against the model's file name (pairing first, then naming no model, then naming another model; then precision and name).
Each is found or downloaded as the model's own files are (the models folder, the Hugging Face cache read only, then a download, S-18), and its size is added to the load's progress total (S-10.22). A helper that cannot be downloaded leaves the load without it, with a warning in the log; cancelling the load stops it as before. A downloaded DFlash file whose header does not say `dflash` is not used. The helpers fetched or found are recorded in the version's download record (`.runvil-<QUANT>.json`, S-18) as `"helpers": [{"kind": "mtp" | "dspark" | "dflash", "files": [...]}]` (left out when none; an older record without it reads as none). Without a network, the recorded helpers whose files are all still on disk are used, by loads and by the estimate. Which helper files are fetched: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** The mode; the repo's file list; the build (S-15.15).
**Outputs.** Helper files on disk and in the record.
**Errors.** None of its own: a failed helper download is a warning.
**Related.** S-10.22, S-15.15, S-15.16, S-15.20, S-15.28, S-15.29, S-18.

### S-15.28 A model downloaded from the Settings page brings its helpers

**Status:** built, tested with the fake server only
**What it does.** A download started from the download routes (S-18) fetches with the model the MTP head and a DFlash helper chosen as S-15.27 does (whatever the build offers), never a DSpark helper, and records them the same way. Their sizes are part of the version's download size in the version list (S-17).
**Inputs.** A download of `org/repo:QUANT`.
**Outputs.** The helpers downloaded beside the model.
**Errors.** As S-18.
**Related.** S-15.27, S-17, S-18.

### S-15.29 Helper files are never a model

**Status:** built, tested with the fake server only
**What it does.** A GGUF file whose name starts `mtp-`, `dspark-`, `dflash-`, `eagle3-` or `lilicorr-`, that sits in a folder named `mtp` or `dspark`, or whose name ends `-dspark-<quant>` (optionally followed by `-NNNNN-of-NNNNN`) and `.gguf`, is never chosen as a quant's model file, and is left out of a repo's list of versions (S-17). A repo whose only `Q8_0` file is a helper has no `Q8_0` version.
**Inputs.** A repo's file names.
**Outputs.** Model files without helpers.
**Errors.** None.
**Related.** S-15.27, S-17, S-18.

### S-15.30 The existing format's helper `source`

**Status:** planned, not yet built
**What it does.** A `[local_model.speculative]` table written for the existing Gateway (C-12.3) keeps loading: its `type = "draft-mtp"` is read as `mtp` (S-15.14), its `draft_max` as S-15.14 says, and its `source` names the helper file (a path on this computer, or an `https` address with a `sha256` pin, downloaded as S-18 downloads a pinned file) used in place of the files S-15.17 and S-15.18 would find. With a `source`, S-15.20's choice treats that file as the model's MTP head (or as the DSpark or DFlash helper when `type` asks for that kind). A path is refused as S-15.3 refuses adapter paths. The table on an entry whose `kind` is `embedding` or `classifier` is a problem of S-2.4, as in the existing format.
**Inputs.** `source`, `sha256`.
**Outputs.** The named helper used.
**Errors.** `local_model "<name>".speculative.source` on another computer or in another app's folder: S-2.18, S-2.19. A failed download: the load fails as S-18 says. `local_model "<name>": speculative decoding is only for chat models`.
**Related.** C-12.3, S-2.4, S-2.18, S-2.19, S-15.14, S-15.17, S-15.18, S-15.20, S-18.

### S-15.31 Embeddings: `POST /v1/embeddings`

**Status:** built and tested with a real model
**What it does.** The OpenAI embeddings route (C-15.1, C-16.1). Only key and sign-in cookie holders may call it (S-3.2, S-3.6). Before any model is chosen, set up or loaded, the request's input is checked (each refusal 400):
- `input` present but not text or a list: `'input' must be a string or array.`;
- `input` missing, `null`, `""` or `[]`: `'input' is required for embeddings.`;
- each item (the text itself; a list of whole numbers, which is one item of tokens; or each element of another list) must be non-empty text or a non-empty list of whole numbers: `'input' must be a non-empty string or an array of non-empty strings.`;
- `encoding_format` other than `null`, `float` or `base64`: `'encoding_format' must be 'float' or 'base64'.`;
- `truncate` other than `true` or `false`: `'truncate' must be a boolean.`.
When the request's model cannot be chosen (no `model` and several models, or an unknown name) and its input fails these checks, the input's error is given. The model is then chosen as S-15.32 says. For an online model the request goes to its provider (S-16). For a local model, `truncate` and `dimensions` are taken out (S-15.34, S-15.35), and the request is passed to `/v1/embeddings` on its model server as S-4.2 passes requests: it waits for a request slot (S-8; it costs one slot's share when letting requests in by memory, S-8.15), gets a request id (S-8.17), and counts as in progress on its model from the first answer to the last retry's (S-10.10). It is not listed among replies in progress (S-8.22). The answer's status, headers and body are the model server's (with its length worked out again): `{"object": "list", "data": [{"object": "embedding", "index", "embedding"}], "model", "usage"}`, each vector a list of numbers, or with `encoding_format: "base64"` a base64 text of 32-bit floats. A model not `ready` is loaded or refused as S-10.2 and S-10.3 say.
**Inputs.** `model`, `input`, `encoding_format`, `dimensions`, `truncate`; other fields pass to the model server as S-4.2 says (S-5.31).
**Outputs.** The model server's embeddings answer.
**Errors.** The input checks: 400, type `invalid_request_error`, code `malformed_request`, the messages above. Others: S-15.38.
**Related.** C-15.1, C-16.1, S-3.2, S-3.6, S-4.2, S-5.31, S-8.15, S-8.17, S-8.22, S-10.2, S-10.3, S-10.10, S-15.32 to S-15.38, S-16.

### S-15.32 Which model answers an embeddings request

**Status:** built and tested with a real model
**What it does.** Before the usual rules (S-4.1, S-9.10), on `POST /v1/embeddings`:
- `model` names the default embedding model (its name, its GGUF repo, or `<GGUF repo>:<QUANT>`, letter case ignored; S-15.36) and no model has exactly that name: the default embedding model (S-15.37).
- `model` names a local model (or an alias of one) known not to make embeddings (S-9.16: its header is readable and says no): the default embedding model; the named model is not loaded. So the answer always comes from an embedding model, as C-15.1 asks.
- `model` missing or empty: the first loaded, `ready` local model that makes embeddings; else, when the Gateway knows exactly one model (local or online) and it is not known not to make embeddings, that one; else the default embedding model.
- Anything else: the usual rules (names as S-9.11 says; an unknown name is 404 `model_not_found`).
A model *makes embeddings* when S-9.16 says it is an embedding model; it is unknown when its header cannot be read yet (for example, not downloaded) and is then asked as named.
**Inputs.** `model`; the models known and their state.
**Outputs.** The model that answers.
**Errors.** As S-4.1 and S-9.10.
**Related.** C-15.1, S-4.1, S-9.10, S-9.11, S-9.16, S-15.36, S-15.37.

### S-15.33 Embedding models start in embedding mode

**Status:** built and tested with a real model
**What it does.** When a local model's model server is started (S-1.7), `--embeddings` is added after the Gateway's own options and before `extra_args`, when S-9.16 says the model is an embedding model, unless `extra_args` already hold `--embedding` or `--embeddings` (which only a hand-written list may, S-11.16). The log says so. A chat model is never started in embedding mode by its name alone when its entry sets `kind = "chat"` (S-9.16).
**Inputs.** The model's entry and header (S-9.16).
**Outputs.** `--embeddings` on the command line.
**Errors.** None.
**Related.** S-1.7, S-9.16, S-11.3, S-11.16.

### S-15.34 Inputs too long are shortened and sent again

**Status:** built and tested with a real model
**What it does.** With `truncate` true (the default), when the model server answers 400 or 500 with an error message holding `input (N tokens) is too large to process. increase the physical batch size (current batch size: B)` (limit B), `input (N tokens) is larger than the max context size (C tokens)` (limit C) or `request (N tokens) exceeds the available context size (C tokens)` (limit C − 1) (llama-server's own messages), the inputs are cut and sent again, at most twice; each retry uses the smallest limit seen. Per item of the original input (text counts as one item; a list holding anything but text and lists is not cut): a list of tokens is kept; text that is ASCII and whose length plus 8 is at most the limit is kept; otherwise it is tokenized by the model (`/tokenize` with `add_special` true, remembered across retries) and kept when within the limit; else it is tokenized again without special tokens, and when the plain tokens appear inside the full ones (starting at a position from 0 up to the number of special tokens) and the limit is larger than the number of special tokens, it becomes a list of tokens: the special tokens before, the first (limit − special tokens) plain tokens, the special tokens after. When nothing was cut, or a tokenize call failed, the refusal is answered as it came. The answer's `usage` is the model server's for the last try. With `truncate: false` the model server's refusal is answered as it came (S-4.18). The ASCII shortcut and its 8: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** `truncate`; the model server's refusal.
**Outputs.** The answer for the shortened inputs.
**Errors.** The model server's refusal, when nothing can be cut: S-4.18.
**Related.** S-4.10, S-4.18, S-15.31.

### S-15.35 `dimensions`

**Status:** built, tested with the fake server only
**What it does.** The model server makes vectors of the model's own width, so `dimensions` is not passed to it. When `dimensions` is given (not `null`) and the answer is 200, the first vector's width must equal it: a list's length, or, for a base64 vector, its decoded length in bytes (its length without trailing `=`, times 3, divided by 4, in whole bytes) divided by 4. No vector, or a base64 text with other characters, counts as not equal.
**Inputs.** `dimensions`; the answer.
**Outputs.** The answer unchanged when the width matches.
**Errors.** Otherwise: 400, type `invalid_request_error`, code `unsupported_parameter`, `'dimensions' is not supported by <model name>.`
**Related.** S-15.31.

### S-15.36 The default embedding model

**Status:** built and tested with a real model
**What it does.** `[local] embedding_model` (S-2.23) names the model that answers embeddings when no other does (S-15.32). Left out, it is the built-in default: the F16 GGUF build of BAAI's `bge-small-en-v1.5` (https://huggingface.co/BAAI/bge-small-en-v1.5; about 70 MB, 384 numbers per vector), whose Hugging Face name and GGUF repo are given in REQUIREMENTS.md (**Flag: only source is Studio (for the later legal check)**: the choice of model and of GGUF repo). Its **GGUF repo**: for the default, that GGUF repo; for a name holding `gguf` as a whole word (split at anything not a letter or digit, any letter case), the name's own repo; else `<repo>-GGUF`. **What is downloaded:** `<GGUF repo>:<QUANT>`, the quant from the name's `:QUANT`, else `F16`. A configured local model whose name equals the embedding model's name answers as configured; otherwise the Gateway adds the helper of S-15.37.
**Inputs.** `[local] embedding_model`.
**Outputs.** The embedding model's name, GGUF repo and download.
**Errors.** The name's checks: S-15.39.
**Related.** S-2.23, S-15.32, S-15.37, S-15.39.

### S-15.37 The embedding helper

**Status:** built, tested with the fake server only
**What it does.** When no configured model answers for the embedding model (S-15.36), the Gateway adds a local model on first need: its name is the embedding model's name (S-9.8), its `source` what is downloaded (S-15.36), and it has no other settings. It loads as any `org/repo:QUANT` model does (downloaded into the models folder on first load, or read from the Hugging Face cache, S-18, S-19) and starts in embedding mode (S-15.33), with `--n-gpu-layers <n> --fit off`, where n follows `[local] embedding_device`: `gpu`: -1 (every layer on the card); `cpu`: 0; `auto`: -1 when some graphics card the model server reports (S-12.6) has at least 1,073,741,824 bytes (1 GiB) free, or is an Apple chip, else 0. `auto` is decided when the helper is added and kept until it is removed. It is listed like other models while ready (S-9) and is forgotten when the Gateway stops. It sits beside the other models as S-10.13 says. Requests arriving together on first use wait for one another, so all get the same helper. When an applied edit (S-2.9) changes `[local] embedding_model` or `[local] embedding_device` so that the helper no longer matches (its name, its download or its device setting), the helper is first taken off the model list and then unloaded, even mid-reply, as the unload route's `force` does; a request still holding it that would need to start it again gets S-10.13's 503. The 1 GiB rule: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** `[local] embedding_model`, `[local] embedding_device`; the cards.
**Outputs.** The helper model.
**Errors.** Its load's failures: S-10.28.
**Related.** S-2.9, S-2.23, S-9, S-9.8, S-10.13, S-10.28, S-12.6, S-15.33, S-15.36, S-18, S-19.

### S-15.38 Statuses and codes of the embeddings route

**Status:** planned, not yet built
**What it does.** Failures on `POST /v1/embeddings` use the contract's envelope (C-11.1) and S-4.19's rule: input refusals 400 `malformed_request` (S-15.31); a `dimensions` mismatch 400 `unsupported_parameter` (S-15.35); no such model 404 `model_not_found`; an online model: as section 16 says; loads, waiting and time limits as sections 8 and 10 say; the model server's own errors as S-4.18 says; a keyless request 401 (S-3.2).
**Inputs.** None.
**Outputs.** None of its own.
**Errors.** As above.
**Related.** C-11.1, S-3.2, S-4.18, S-4.19, S-8, S-10.28, S-15.31, S-15.32, S-15.35, S-16.

### S-15.39 Choosing the embedding model and its device

**Status:** planned, not yet built
**What it does.** The embedding model and its device are settings, `[local] embedding_model` and `[local] embedding_device` (S-2.23), changed by staging and applying an edit (S-2.7, S-2.9), like any other setting. Writing the default's name, or leaving the key out, means the default; `embedding_device` left out is `auto`. When a staged edit changes `embedding_model` to a name other than the default, the name is checked and verified before anything is staged:
1. Its shape: text that, with surrounding spaces removed, is 1 to 512 characters without control characters, else `local.embedding_model must be a Hugging Face repo id of 1 to 512 characters`; and `org/repo` or `org/repo:QUANT`, else `local.embedding_model: the Gateway runs embedding models as GGUF files in the model server; give org/repo or org/repo:QUANT`. These are problems of S-2.4 (also at start-up for a hand-written value).
2. Unless the staging request carries `"force": true` beside `config`: when the name's repo does not say GGUF (S-15.36), Hugging Face's model page for it must carry an embedding tag, read as S-9.18 reads one (no answer counts as no); and the files to download must be found (as S-15.41's answer, with no `error`).
At apply, a helper that no longer matches is removed (S-15.37).
**Inputs.** The staged `[local] embedding_model` and `[local] embedding_device`; `force`.
**Outputs.** The choice staged.
**Errors.** Step 1: 422 `config_write_rejected` (S-2.7). Step 2: 422, type `invalid_request_error`, code `embedding_model_unverified`, `Could not verify "<name>" as an embedding model on Hugging Face (it may be the wrong model type, gated, or you may be offline).`, or with S-15.41's `error` text; nothing is staged. `embedding_device` not `auto`, `cpu` or `gpu`: S-2.23's problem.
**Related.** S-2.4, S-2.7, S-2.9, S-2.23, S-9.18, S-15.36, S-15.37, S-15.41.

### S-15.40 The embedding model's state: `GET /admin/embedding-model`

**Status:** built, tested with the fake server only
**What it does.** Tells which model answers embeddings by default and whether it runs. Reachable from any admitted peer with the key or the sign-in cookie (S-3.4, S-3.6).
**Inputs.** None.
**Outputs.** 200 `{"embedding_model", "gguf_repo", "default_model", "default_gguf_repo", "custom", "loaded", "helper_loaded", "device"}`: the embedding model in effect and its GGUF repo (S-15.36); the built-in default and its GGUF repo; `custom`, whether `[local] embedding_model` names another model; `loaded`, whether the model that answers for it is running and `ready`; `helper_loaded`, whether that model or the helper the Gateway added (S-15.37) is running; `device`: `auto`, `cpu` or `gpu`.
**Errors.** A keyless request: 401 (S-3.2).
**Related.** S-3.4, S-3.6, S-15.36, S-15.37.

### S-15.41 What a choice would download: `GET /admin/embedding-model/resolve?model=`

**Status:** built, tested with the fake server only
**What it does.** Tells, without downloading anything, what choosing a model as the embedding model would download and use: the files of its download (S-15.36), planned as a download plans them (the file list from the download source in use, S-17; files found in the models folder or the Hugging Face cache, S-18, S-19). Reachable from any admitted peer with the key or the sign-in cookie.
**Inputs.** Query parameter `model` (required), checked as S-15.39's step 1.
**Outputs.** 200 `{"model", "repo", "files", "on_disk", "size_bytes", "error"}`: the name as given; the GGUF repo; the files' paths in the repo; whether all are already on disk; their total size, or `null` when all are on disk; `error` `null`. When the files cannot be planned (no such repo, no file for the quant, no network): `repo`, `files` and `size_bytes` `null`, `on_disk` `false`, and `error` `No GGUF embedder found for "<name>" in <repo>: <reason>`.
**Errors.** An invalid name: 400 `malformed_request` with S-15.39's step 1 message. A keyless request: 401 (S-3.2).
**Related.** S-15.36, S-15.39, S-17, S-18, S-19.

### S-15.42 Unloading the embedding helper: `POST /admin/embedding-model/unload`

**Status:** built, tested with the fake server only
**What it does.** Unloads the helper the Gateway added (S-15.37), even mid-reply (as the unload route's `force`, S-10.8); the next request that needs it starts it again. A configured model that answers for the setting is not touched (the unload route unloads it). Reachable from any admitted peer with the key or the sign-in cookie.
**Inputs.** None.
**Outputs.** 200 with S-15.40's answer.
**Errors.** A keyless request: 401 (S-3.2).
**Related.** S-10.8, S-10.13, S-15.37, S-15.40.

### S-15.43 Rerank: `POST /v1/rerank`

**Status:** planned, not yet built
**What it does.** Scores documents against a query, in the shape C-15.2 names (llama-server's, Jina's and Cohere's rerank shape). Only key and sign-in cookie holders may call it (S-3.2, S-3.6). The body is a JSON object: `model` (text, not empty), `query` (text, not empty after surrounding spaces are removed), `documents` (a list of text, not empty), optional `top_n` (a whole number from 0 up; left out, the model server's default); other fields pass through unchanged, but none may repeat those four names. The model is named as on `POST /v1/embeddings` (S-9.11: exact name, alias, public name, and forgiving names for key holders) and must be of kind `classifier`: a local model whose entry says `kind = "classifier"` (S-9.2, S-15.44), or an online model of that kind, whose request goes to its provider (S-16). A local model not `ready` is loaded or refused as S-10.2 and S-10.3 say; the request waits for a request slot and counts as in progress (S-8, S-10.10), and is passed to `/v1/rerank` on its model server. The answer is the model server's, `{"model", "results": [{"index", "relevance_score", ...}], ...}`, with `model` set to the name the request used; fields beside these (such as `usage`, or a result's `document`) pass through.
**Inputs.** `model`, `query`, `documents`, `top_n`.
**Outputs.** The ranked results.
**Errors.** Body not a JSON object, a field of the wrong kind, an empty `model`, `query` or `documents`, or a repeated name: 400 `malformed_request`. No such model: 404 `model_not_found`. A model not of kind `classifier`: 400 `kind_mismatch` (C-11.2, C-11.3). A result without `index` or `relevance_score`, or not an object: 502 `upstream_protocol`. Loads, waiting and the model server's own errors: sections 8 and 10, S-4.18. A keyless request: 401 (S-3.2).
**Related.** C-11.2, C-11.3, C-15.2, C-16.1, S-3.2, S-3.6, S-4.16, S-4.18, S-8, S-9.2, S-9.11, S-10.2, S-10.3, S-10.10, S-15.44, S-16.

### S-15.44 Rerank models start in rerank mode

**Status:** planned, not yet built
**What it does.** A local model whose entry says `kind = "classifier"` is started with `--reranking` (llama.cpp's option) after the Gateway's own options and before `extra_args`, unless a hand-written `extra_args` already holds `--rerank` or `--reranking` (S-11.16). It is never started in embedding mode (S-9.16 counts a model with `kind` set to anything but `embedding` as not an embedding model). It is listed in `GET /v1/models` with `kind: "classifier"` while ready (S-9.2), which sets `ready` for the `Rerank` row of `/admin/status`'s `endpoints` (S-10.24).
**Inputs.** The entry's `kind`.
**Outputs.** `--reranking` on the command line.
**Errors.** None.
**Related.** S-9.2, S-9.16, S-10.24, S-11.3, S-11.16, S-15.43.

## 16. Online providers

This section covers models served by online providers and by other OpenAI-compatible servers (another computer's model server, Ollama, LM Studio): connections (`[[endpoint]]`) and online models (`[[model]]`) in the existing Gateway's format (C-12.3), how each kind of request reaches a provider and how its reply comes back, the translation of OpenAI chats to and from Anthropic's and Google's own formats, provider keys, the endpoint routes the Settings page uses, and the Runvil cloud model sheet (C-14.1, C-14.2). Requests to online models pass their fields through unchanged (owner's decision). Who may use online models is section 3's (S-3.6, S-3.7), where keys are stored section 2's (S-2.12 to S-2.14), keep-alives, early streams, time limits and a provider's "try again in N seconds" section 8's (S-8.1, S-8.2, S-8.5, S-8.6, S-8.9, S-8.31), and the model list's rows section 9's (S-9.3). S-16.33 to S-16.54 are planned and not yet built: the provider catalogue, managing connections, address safety, readable errors, and the features that need paid keys to try.

### S-16.1 Connections: `[[endpoint]]`

**Status:** built, tested with the fake server only
**What it does.** Each `[[endpoint]]` entry is one connection to a provider, with these keys:
- `id`: text, not empty, unique among endpoints;
- `protocol`: `openai` (the default), `anthropic` or `gemini`. `openai` covers every OpenAI-compatible server (OpenAI, OpenRouter, Groq, Ollama, LM Studio, vLLM, another llama-server or Gateway);
- `base_url`: for `openai`, the address that `/chat/completions` hangs off, usually ending in `/v1` (`https://api.openai.com/v1`); for `anthropic`, `https://api.anthropic.com/v1`; for `gemini`, `https://generativelanguage.googleapis.com/v1beta`. A trailing `/` is removed. Checked as S-16.24 says;
- `api_key` (optional): a literal, a `${VAR}` reference (S-2.3), or none in the file and a key saved from the Settings page, stored encrypted (S-2.13); which value wins: S-2.2. It is a secret (S-2.12);
- `headers` (optional): a table of header name to text, sent with every request to this endpoint;
- `dominion`: accepted and kept, with no effect (S-2.5).
For `anthropic`, the header `anthropic-version: 2023-06-01` (Anthropic's API version, https://docs.anthropic.com/en/api/versioning) is sent unless `headers` sets `anthropic-version` itself. Changes take effect at apply (S-2.9).
**Inputs.** `[[endpoint]]` entries.
**Outputs.** The connections in effect.
**Errors.** Problems of S-2.4: `an [[endpoint]] has an empty id`; `endpoint id "<id>" is used more than once`; `endpoint "<id>".protocol: one of openai, anthropic, gemini`; `endpoint "<id>": bad header name "<name>"`; `endpoint "<id>": bad value for header "<name>"`; the address problems of S-16.24; a `${VAR}` that is not set (S-2.3).
**Related.** C-12.3, S-2.2 to S-2.5, S-2.9, S-2.12, S-2.13, S-2.27, S-16.24.

### S-16.2 Online models: `[[model]]`

**Status:** planned, not yet built
**What it does.** Each `[[model]]` entry is one online model, with the existing format's keys (C-12.3):
- `name`: the public name requests use (unique among every model's name, S-2.4);
- `kind`: `chat`, `embedding`, `classifier` or `speech`;
- `description`: text;
- `context`: a whole number from 1 up (tokens);
- `thinking`: `never`, `always` or `switchable` (chat models only);
- `upstream`: the provider's own name for the model; when left out, `name`;
- `endpoints`: a list of endpoint ids, at least one. The first serves every request; the others are accepted and kept, and not used;
- the capability fields `max_output`, `default_temperature`, `images`, `parallel_tool_calls`, `effort_levels`, `default_effort`, `adaptive_thinking`, `voices` and `provider`, written in the entry (or in a `[model.capabilities]` table, the existing format's other spelling). They are shown in the model list (S-9.3) and do not change requests.
`default_max_tokens` and `tool_dialect` are accepted and kept with no effect. `tool_dialect = "gemma3_tool_code"` (the existing Gateway's emulated tools for models without a tool list) is on the "later" list (the owner's decision): a log line at start-up says, once per model, that it is ignored. A `speech` model is accepted and kept, but not listed and not served (speech output is on the "later" list, C-15.3).
**Inputs.** `[[model]]` entries.
**Outputs.** The online models in effect.
**Errors.** Problems of S-2.4: `model "<name>" has no endpoints`; `model "<name>" names endpoint "<id>", which is not defined`; `model "<name>".kind: one of chat, embedding, classifier, speech`; `model "<name>".context: a whole number from 1 up`; `model "<name>".thinking: one of never, always, switchable`; `model "<name>".thinking: only chat models have it`; `model "<name>".default_effort: needs effort_levels`; `model "<name>".default_effort: must be one of effort_levels`; `model "<name>": effort fields need thinking other than never`; `model "<name>".max_output: not above context`; `model "<name>".provider: lower-case letters, digits, ".", "_" and "-" only`; `model "<name>".voices: only speech models have it`. A name used twice: S-2.4.
**Related.** C-5.1, C-12.3, C-15.3, S-2.4, S-2.5, S-9.3.

### S-16.3 Which online models can answer now

**Status:** built, tested with the fake server only
**What it does.** Every `[[model]]` of kind `chat`, `embedding` or `classifier` can answer now, and is listed in `GET /v1/models` (S-9.1, S-9.3) with `owned_by` set to the id of the endpoint that serves it, whether or not its provider is reachable and whether or not its key can be read (S-16.13). Building the list never contacts a provider. An online model needs no load: it is never in `/admin/status`'s `loading_models`, the load and unload routes refuse it (S-10), and a profile cannot name it (S-2.5). Keyless callers see online models in the list too (S-3.7). (A connection turned off: S-16.39.)
**Inputs.** `[[model]]` and `[[endpoint]]` in effect.
**Outputs.** The online models' entries in the list.
**Errors.** None of its own.
**Related.** C-5.1, S-2.5, S-3.7, S-9.1, S-9.3, S-10, S-16.39.

### S-16.4 Which routes an online model serves

**Status:** built, tested with the fake server only
**What it does.** A request whose chosen model (S-4.1) is online goes by its endpoint's `protocol`:

| Route (`POST`) | `openai` | `anthropic` | `gemini` |
|---|---|---|---|
| `/v1/chat/completions` | passed on (S-16.6) | translated (S-16.15 to S-16.17) | translated (S-16.18 to S-16.20) |
| `/v1/completions`, `/v1/embeddings`, `/v1/responses` | passed on (S-16.6) | refused | refused |
| `/v1/messages`, `/v1/messages/count_tokens` | refused (planned: S-16.44) | passed on natively (S-16.14) | refused |
| `/v1/rerank` | passed on (S-16.5) | refused | refused |

Routes for local models only (`/tokenize`, `/detokenize`, `/props`, `/metrics`, `/slots`, the router routes) answer as S-4.10 to S-4.13 say; the load routes as S-10 says.
**Inputs.** The route; the model's endpoint and its `protocol`.
**Outputs.** The request goes on, or the refusal.
**Errors.** A refused route: 400, type `invalid_request_error`, code `route_unsupported`, `` `<path>` is not available for the online model `<name>` ``, before anything is sent. Local-only routes: 400 `model_not_local` (S-4.19).
**Related.** S-4.1, S-4.10 to S-4.13, S-4.19, S-10, S-16.5, S-16.6, S-16.14 to S-16.20, S-16.44.

### S-16.5 Kinds, embeddings and rerank for online models

**Status:** planned, not yet built
**What it does.** An online model answers only the routes of its `kind`: chat completions, old-style completions, Anthropic messages and token counting, and Responses need `chat`; `POST /v1/embeddings` needs `embedding`; `POST /v1/rerank` needs `classifier` (C-15.1, C-15.2, C-11.3). The kind is checked after S-16.4's route check and before anything is sent. On embeddings, S-15.31's input checks come first; the request is then passed on as S-16.6 says, `truncate`, `dimensions` and every other field unchanged. On rerank, S-15.43's checks come first; the request is passed to `<base_url>/rerank` as S-16.6 says, and the answer is checked and has its `model` set as S-15.43 says.
**Inputs.** The route; the model's `kind`.
**Outputs.** The request goes on, or the refusal.
**Errors.** A model of another kind: 400, type `invalid_request_error`, code `kind_mismatch`, `` The model `<name>` is a <kind> model; this route needs a <kind> model.`` (C-11.2, C-11.3).
**Related.** C-11.2, C-11.3, C-15.1, C-15.2, S-15.31, S-15.43, S-16.4, S-16.6.

### S-16.6 The request sent to an OpenAI-compatible endpoint

**Status:** built and tested with a real model
**What it does.** For a route an `openai` endpoint passes on (S-16.4):
- **Address:** `base_url` plus the route's path with its leading `/v1` dropped: `https://api.openai.com/v1` and `/v1/chat/completions` give `https://api.openai.com/v1/chat/completions`; `http://localhost:11434/v1` and `/v1/embeddings` give `http://localhost:11434/v1/embeddings`.
- **Body:** the request's JSON with `model` replaced by the model's `upstream` and the Gateway's own fields of S-8.17 removed; every other field is passed on unchanged (S-16.8), keys in the caller's order (S-5.16).
- **Headers:** `Content-Type: application/json`, the endpoint's `headers`, and its key in the endpoint's style: `openai` `Authorization: Bearer <key>`, `anthropic` `x-api-key: <key>`, `gemini` `x-goog-api-key: <key>`; no key header when the endpoint has no usable key (S-16.13). Nothing from the caller's headers is sent (S-16.11).
- **Connection:** requests to providers use the system's proxy settings (`HTTPS_PROXY`, `HTTP_PROXY`, `NO_PROXY` and their lower-case forms); requests to model servers never do. Connecting has 10 seconds; then the time limits of S-8.5 and S-8.6 apply.
**Inputs.** The request; the model's `upstream`; the endpoint.
**Outputs.** The request sent to the provider.
**Errors.** Body checks: S-4.2. Failures reaching the provider: S-16.21.
**Related.** S-4.2, S-5.16, S-8.5, S-8.6, S-8.17, S-16.4, S-16.8, S-16.11, S-16.13, S-16.21.

### S-16.7 The reply from an OpenAI-compatible endpoint

**Status:** built and tested with a real model
**What it does.** A 2xx reply is passed on as it arrives: the provider's status and `Content-Type` are kept and its other headers are not (S-3.12); an event-stream reply also gets `Cache-Control: no-cache` and `X-Accel-Buffering: no`; every reply carries the headers of S-3.20 and the request id of S-8.17. The body is passed on byte for byte, so its `model` is the provider's own name for the model, not the Gateway's. A reply that is not 2xx: S-16.21.
**Inputs.** The provider's reply.
**Outputs.** The reply, relayed.
**Errors.** S-16.21.
**Related.** C-4.2, S-3.12, S-3.20, S-8.17, S-16.21.

### S-16.8 Fields pass through unchanged

**Status:** built, tested with the fake server only
**What it does.** The owner's decision: a request to an online model keeps every field it was sent with. None of the clean-up for local models applies: no fixed field list (S-5.13), default reply length or seed handling (S-5.14, S-5.15), schema rules (S-5.17 to S-5.20), history tidying, prefill or control words (S-5.21 to S-5.26), sampling or thinking fill-in (section 6), tool-call repair or second tries (section 7), picture, audio and video handling (section 14), or shortening a conversation that is too long (S-8.23 to S-8.30). Fields named like the Gateway's local-model extensions (`tool_call_repair`, `tool_call_retry`, `trim_context`) are not read for online models and pass on like any other field. The only changes are `model` (S-16.6), the fields of S-8.17, the refusals of S-16.9, Anthropic `system` turns (S-5.7), and the translations of S-16.15 and S-16.18. The Harness client's fields (C-4.1) all reach the provider. Fields a provider refuses are not fixed or dropped either (the owner's decision; K-73).
**Inputs.** A request to an online model.
**Outputs.** The same fields at the provider.
**Errors.** None of its own.
**Related.** C-4.1, S-5.7, S-5.13 to S-5.26, S-6, S-7, S-8.17, S-8.23 to S-8.30, S-14, S-16.6, S-16.9, S-16.15, S-16.18.

### S-16.9 Checks on a chat to an online model

**Status:** built, tested with the fake server only
**What it does.** A `POST /v1/chat/completions` request to an online model, of any protocol, is checked in this order, and the first problem is the answer: (1) the body is a JSON object (S-4.2); (2) `n` (S-5.2); (3) the model is chosen (S-4.1), so an unknown name gets 404 first; (4) `logprobs` and `top_logprobs` (S-5.10); (5) a request without the key or the cookie is refused (S-3.7); (6) `n` above 1 is refused, streamed or not; (7) content parts the Gateway does not know (S-5.8); then the route and kind checks (S-16.4, S-16.5). Nothing is sent to the provider before all of them pass. `n` of 1 and `logprobs` `false` are passed on as sent. On `POST /v1/messages` and `/v1/messages/count_tokens`, `system` turns are moved first (S-5.7), as for local models.
**Inputs.** The request.
**Outputs.** The request goes on, or the first refusal.
**Errors.** `n` above 1: 400 `unsupported_parameter`, `param` `n`, `n > 1 is not supported for external provider chat completions.` The others as the named entries say.
**Related.** S-3.7, S-4.1, S-4.2, S-5.2, S-5.7, S-5.8, S-5.10, S-5.11, S-16.4, S-16.5.

### S-16.10 Online requests never wait in a line

**Status:** built, tested with the fake server only
**What it does.** Online requests take no request slot and wait in no model's line (S-8.11 to S-8.16 are for local models); any number run at once. (Limits shared by the endpoints of one `[[dominion]]` are on the "later" list, S-2.5.) They get a request id (S-8.17), keep-alive comments and early streams (S-8.1, S-8.2), both time limits (S-8.5, S-8.6) and the split-character rule (S-8.9), and they stop when the caller goes away (S-8.10) or is stopped by its cancel ids (S-8.18 to S-8.21).
**Inputs.** Requests to online models.
**Outputs.** As the named entries say.
**Errors.** As the named entries say.
**Related.** S-2.5, S-8.1, S-8.2, S-8.5, S-8.6, S-8.9 to S-8.21.

### S-16.11 Keys sent to providers

**Status:** built, tested with the fake server only
**What it does.** A request to a provider carries only the key of the endpoint that serves it, in that endpoint's style (S-16.6): never another endpoint's key, never the Gateway's key, a named key or the sign-in cookie (those are the caller's credentials and are never forwarded), and never any of the caller's own headers. Provider keys are never sent to a model server, never written to a log (S-3.15) and never shown (S-2.12). A request without the key or the cookie never causes a provider key to be used (S-3.7).
**Inputs.** The endpoint's key; the caller's headers.
**Outputs.** The headers sent.
**Errors.** None.
**Related.** S-2.12, S-3.6, S-3.7, S-3.15, S-16.6, S-16.12.

### S-16.12 Redirects never carry a key elsewhere

**Status:** planned, not yet built
**What it does.** A provider's key and the endpoint's `headers` go only to the endpoint's own place: the same scheme, the same host (letter case aside) and the same port (443 for `https` and 80 for `http` when none is written) as `base_url`, with a path inside `base_url`'s path as whole segments. When a provider answers with a redirect, the Gateway follows it itself; once a redirect leaves that place, the key and the endpoint's headers are not sent again for that request (the same rule as the Hugging Face token's, S-17).
**Inputs.** `base_url`; the provider's redirects.
**Outputs.** Requests with or without the key.
**Errors.** None of its own; the redirected address's answer is handled as any reply.
**Related.** S-16.11, S-17.

### S-16.13 An endpoint without a usable key

**Status:** built, tested with the fake server only
**What it does.** When an endpoint has no `api_key`, or its saved key must be entered again (S-2.14), its requests are sent with no key header, which servers that need none (Ollama or LM Studio on this computer, say) accept. A provider that needs a key refuses, and that refusal reaches the caller as S-16.21 says. The endpoint's models stay listed (S-16.3), and `GET /admin/endpoints` shows the key's `status` as `missing` or `reenter` (S-16.26).
**Inputs.** The endpoint's key.
**Outputs.** Requests without a key header.
**Errors.** The provider's own: S-16.21.
**Related.** S-2.14, S-16.3, S-16.21, S-16.26.

### S-16.14 Anthropic's own format to an Anthropic endpoint

**Status:** built, tested with the fake server only
**What it does.** `POST /v1/messages` and `POST /v1/messages/count_tokens` naming a model on an `anthropic` endpoint are passed on in Anthropic's format, so Claude Code can use a Claude model through the Gateway with the Gateway's key. After `system` turns are moved (S-5.7):
- **Address:** `base_url` plus `/messages` or `/messages/count_tokens` (`https://api.anthropic.com/v1/messages`).
- **Body:** `model` replaced by `upstream`, the fields of S-8.17 removed, every other field unchanged.
- **Headers:** `x-api-key: <key>`, `anthropic-version` (S-16.1) and the endpoint's `headers`; no `Authorization`. The caller's own headers, `anthropic-version` and `anthropic-beta` included, are not forwarded.
- **Reply:** status, `Content-Type` and body unchanged, streamed events with their `event:` names; an event stream gets `Cache-Control: no-cache` and `X-Accel-Buffering: no`. `/v1/messages` gets the request id and the handling of S-16.10; `/v1/messages/count_tokens` gets neither.
**Inputs.** An Anthropic request.
**Outputs.** The provider's answer, relayed.
**Errors.** The provider's own error answer passes on with its status as it came, since it is already in Anthropic's shape; the Gateway's own errors on these routes come in Anthropic's shape (S-4.8). Failures reaching the provider: S-16.21.
**Related.** C-16.1, S-4.6 to S-4.8, S-5.7, S-8.17, S-16.1, S-16.10, S-16.21.

### S-16.15 OpenAI chat to Anthropic's format: the request

**Status:** built, tested with the fake server only
**What it does.** `POST /v1/chat/completions` naming a model on an `anthropic` endpoint becomes `POST <base_url>/messages`, with the headers of S-16.14. Streaming is used when the request's `stream` is `true`. The body (Anthropic's Messages API, https://docs.anthropic.com/en/api/messages):

| OpenAI request | Anthropic request |
|---|---|
| (the model) | `model`: the model's `upstream` |
| messages with role `system` or `developer` | joined with a blank line into the string `system` (left out when there are none); list content: the `text` of each part, joined with a line break; other parts ignored |
| role `assistant` | an assistant message: string content becomes `{"type": "text", "text": ...}` (an empty string is dropped); each `tool_calls[i]` is added as `{"type": "tool_use", "id": <its id>, "name": <function.name>, "input": <function.arguments read as JSON; {} when missing or not JSON>}` |
| role `tool` | a user message with `{"type": "tool_result", "tool_use_id": <tool_call_id>, "content": <the text of content; list parts' text joined with a line break>}` |
| any other role | a user message from the content's blocks |
| part `text` | `{"type": "text", "text": ...}` |
| part `image_url` with a `data:<type>;base64,<data>` address | `{"type": "image", "source": {"type": "base64", "media_type": <type>, "data": <data>}}`; a `data:` address without `;base64,` drops the part |
| part `image_url` with another address (`image_url` an object with `url`, or a plain string) | `{"type": "image", "source": {"type": "url", "url": ...}}` |
| other known parts (S-5.8) | dropped |
| (merging) | a message with no blocks left is skipped; consecutive messages of the same role are merged into one, blocks in order (so a tool result followed by a user turn is one user message) |
| `max_completion_tokens`, else `max_tokens` | `max_tokens`; **4096** when neither is given (Anthropic requires it) |
| `temperature`, `top_p`, `stream` | copied when not `null` |
| `stop`: a string / a list | `stop_sequences`: `[stop]` / `stop` |
| `tools` (entries with `type` `function` only) | `tools`: `{"name", "description" (default ""), "input_schema": <parameters when an object, else {"type": "object"}>}`; present whenever the request has a `tools` list, even one left empty |
| `tool_choice` `"auto"` / `"none"` / `"required"` / `{"type": "function", "function": {"name": N}}` | `{"type": "auto"}` / `{"type": "none"}` / `{"type": "any"}` / `{"type": "tool", "name": N}`; any other value: left out |

Other OpenAI fields (for example `seed`, `response_format`, `presence_penalty`, `top_k`, `user`, `metadata`) have no place in Anthropic's format and are left out. `stream_options.include_usage: true` asks for the usage chunk of S-16.17.
**Inputs.** An OpenAI chat request.
**Outputs.** The Anthropic request sent.
**Errors.** S-16.9's checks first; failures: S-16.21.
**Related.** S-5.8, S-16.9, S-16.14, S-16.16, S-16.17, S-16.21.

### S-16.16 Anthropic's reply to an OpenAI chat completion

**Status:** built, tested with the fake server only
**What it does.** A 2xx plain reply is rewritten as 200 `application/json`: `id` (Anthropic's `id`), `object: "chat.completion"`, `created` (now, in Unix seconds), `model` (the Gateway's public name), and `choices: [{"index": 0, "message", "finish_reason"}]`, where `message` has `role: "assistant"`; `content`, every `text` block joined (`null` when there is no text and there are tool calls, else a string, possibly `""`); `reasoning_content`, every `thinking` block joined, only when not empty; and `tool_calls`, only when there are `tool_use` blocks, each `{"id": <block id>, "type": "function", "function": {"name", "arguments": <input as compact JSON text>}}`. Other block types are ignored. `finish_reason` from `stop_reason`: `max_tokens` gives `length`, `tool_use` gives `tool_calls`, `refusal` gives `content_filter`, anything else or none gives `stop`. `usage` is `{"prompt_tokens": <input_tokens>, "completion_tokens": <output_tokens>, "total_tokens": <their sum>}`, a missing count being 0.
**Inputs.** Anthropic's reply.
**Outputs.** An OpenAI chat completion.
**Errors.** A body that is not JSON: S-16.21.
**Related.** S-16.15, S-16.21.

### S-16.17 Anthropic's stream to OpenAI chunks

**Status:** built, tested with the fake server only
**What it does.** A 2xx event stream becomes a 200 OpenAI stream (`Content-Type: text/event-stream`, the headers of S-16.7, the request id). Each chunk is `data: {"id", "object": "chat.completion.chunk", "created", "model": <the Gateway's public name>, "choices": [{"index": 0, "delta", "finish_reason"}]}` and a blank line, with no `event:` names. `id` is `chatcmpl-anthropic` until `message_start` gives the message's id; `created` is fixed when the stream starts. An event's kind is its `event:` name, else its data's `type`.

| Anthropic event | Sent |
|---|---|
| `message_start` | its id and `message.usage.input_tokens` are kept; delta `{"role": "assistant", "content": ""}` |
| `content_block_start` of type `tool_use` | the next tool index (0, 1, ... in order of tool blocks) is given to the block; delta `{"tool_calls": [{"index": i, "id": <block id>, "type": "function", "function": {"name": <name>, "arguments": ""}}]}` |
| `content_block_delta`: `text_delta` / `thinking_delta` | delta `{"content": <text>}` / `{"reasoning_content": <thinking>}` |
| `content_block_delta`: `input_json_delta` | delta `{"tool_calls": [{"index": <the block's tool index, 0 if unknown>, "function": {"arguments": <partial_json>}}]}` |
| `message_delta` | its `stop_reason` (mapped as S-16.16) and `usage.output_tokens` are kept; nothing sent |
| `message_stop` | the ending below |
| `error` | S-16.22 |
| anything else (`ping`, `content_block_stop`, other deltas) | nothing |

The ending, sent once, at `message_stop` or when the provider's stream ends without one: a chunk with delta `{}` and the kept `finish_reason` (else `stop`); when the request asked for `stream_options.include_usage`, a chunk with `"choices": []` and `usage` as S-16.16 counts it; then `data: [DONE]`.
**Inputs.** Anthropic's event stream.
**Outputs.** OpenAI chunks.
**Errors.** S-16.21, S-16.22; a broken connection: S-8.7.
**Related.** C-4.2, S-8.7, S-8.9, S-16.7, S-16.16, S-16.21 to S-16.23.

### S-16.18 OpenAI chat to Google's Gemini format: the request

**Status:** built, tested with the fake server only
**What it does.** `POST /v1/chat/completions` naming a model on a `gemini` endpoint becomes `POST <base_url>/models/<upstream>:generateContent`, or, when `stream` is `true`, `<base_url>/models/<upstream>:streamGenerateContent?alt=sse` (Google's Gemini API, https://ai.google.dev/api/generate-content), with `x-goog-api-key` and the endpoint's `headers`. The body carries neither `model` nor `stream`:

| OpenAI request | Gemini request |
|---|---|
| roles `system` and `developer` | `systemInstruction: {"parts": [{"text": <their texts joined with a blank line>}]}`; left out when there are none |
| role `assistant` | a `contents` entry `{"role": "model", "parts": [...]}`: the text as `{"text": ...}`; each tool call as `{"functionCall": {"name": <function.name>, "args": <arguments read as JSON; {} when not JSON>}}` |
| role `tool` | `{"role": "user", "parts": [{"functionResponse": {"name": <the name of the earlier call with this tool_call_id, else "">, "response": {"content": <the text of content>}}}]}` |
| other roles | `{"role": "user", "parts": [...]}` |
| part `text` | `{"text": ...}` |
| part `image_url` with a `data:<type>;base64,<data>` address in `image_url.url` | `{"inline_data": {"mime_type": <type>, "data": <data>}}`; other addresses and a string `image_url` are dropped |
| (merging) | empty part lists are skipped; consecutive entries of the same role are merged |
| `temperature`, `top_p` | `generationConfig.temperature`, `generationConfig.topP` |
| `max_completion_tokens`, else `max_tokens` | `generationConfig.maxOutputTokens` (no default) |
| `stop` (a string or a list) | `generationConfig.stopSequences`, always a list |
| none of these four | `generationConfig` left out |
| `tools` (`type` `function` only) | `tools: [{"functionDeclarations": [{"name", "description" (default ""), "parameters": <the cleaned schema, only when parameters is an object>}]}]` |
| `tool_choice` `"none"` / `"required"` / `{"type": "function", "function": {"name": N}}` | `toolConfig: {"functionCallingConfig": {"mode": "NONE"}}` / `{"mode": "ANY"}` / `{"mode": "ANY", "allowedFunctionNames": [N]}`; `"auto"` or anything else: left out |

Cleaning a schema removes the keys `$schema`, `additionalProperties`, `$id`, `$defs` and `strict` at every depth and inside lists, wherever an object has a key of that name (property names inside `properties` included), since Gemini refuses them. Other OpenAI fields are left out.
**Inputs.** An OpenAI chat request.
**Outputs.** The Gemini request sent.
**Errors.** S-16.9's checks first; failures: S-16.21.
**Related.** S-16.9, S-16.19, S-16.20, S-16.21.

### S-16.19 Gemini's reply to an OpenAI chat completion

**Status:** built, tested with the fake server only
**What it does.** Only `candidates[0].content.parts` is read. A 2xx plain reply becomes 200 JSON: `id` `chatcmpl-gemini-<Unix seconds>`, `object: "chat.completion"`, `created` (now), `model` (the Gateway's public name), and `choices[0].message` with `content` (the parts with `text` and without `thought: true`, joined; `null` when there is no text and there are function calls), `reasoning_content` (the parts with `thought: true`, joined; only when not empty) and `tool_calls` (each `functionCall` part as `{"id": "call_<i>", "type": "function", "function": {"name", "arguments": <args as compact JSON text>}}`, `i` counting from 0 in the reply). `finish_reason` is `tool_calls` whenever there are function calls; otherwise from `candidates[0].finishReason`: `MAX_TOKENS` gives `length`; `SAFETY`, `RECITATION`, `BLOCKLIST`, `PROHIBITED_CONTENT` and `SPII` give `content_filter`; anything else or none gives `stop`. `usage` is `{"prompt_tokens": <usageMetadata.promptTokenCount>, "completion_tokens": <usageMetadata.candidatesTokenCount>, "total_tokens": <their sum>}`, a missing count being 0.
**Inputs.** Gemini's reply.
**Outputs.** An OpenAI chat completion.
**Errors.** A body that is not JSON: S-16.21.
**Related.** S-16.18, S-16.21.

### S-16.20 Gemini's stream to OpenAI chunks

**Status:** built, tested with the fake server only
**What it does.** Each `data:` JSON object of a 2xx stream becomes OpenAI chunks, in the envelope and with the headers of S-16.17; `id` is `chatcmpl-gemini-<Unix seconds>`. For each event: data that is not JSON is ignored; data with an `error` object is S-16.22's; otherwise, in order: on the first event only, delta `{"role": "assistant", "content": ""}`; when there are thought parts, delta `{"reasoning_content": <their text joined>}`; when there is text, delta `{"content": <text joined>}`; for each `functionCall`, delta `{"tool_calls": [{"index": i, "id": "call_<i>", "type": "function", "function": {"name", "arguments": <the whole args as JSON text>}}]}`, `i` counting across the whole stream; then its `finishReason` (mapped as S-16.19) and its latest `usageMetadata` are kept. When the provider's stream ends, once: a chunk with delta `{}` and `finish_reason` `tool_calls` when any call was sent, else the kept reason, else `stop`; when the request asked for `stream_options.include_usage` and usage was seen, a chunk with `"choices": []` and `usage`; then `data: [DONE]`.
**Inputs.** Gemini's event stream.
**Outputs.** OpenAI chunks.
**Errors.** S-16.21, S-16.22; a broken connection: S-8.7.
**Related.** C-4.2, S-8.7, S-16.17, S-16.19, S-16.21 to S-16.23.

### S-16.21 Errors from providers

**Status:** planned, not yet built
**What it does.** Every failure on a request to an online model uses the contract's envelope (C-11.1), always with a code, and a status by C-11.2 and C-4.4:

| Condition | Status | `type` | `code` |
|---|---|---|---|
| The provider cannot be reached (connection refused, name lookup failed, no connection within 10 seconds): `could not reach the provider for model <name>: <detail>` | 502 | `server_error` | `upstream_connect` |
| The provider's reply headers are late (S-8.5) | 504 | `server_error` | `first_token_timeout` |
| A translated reply's body breaks off before it is read whole | 502 | `server_error` | `upstream_transport` |
| A translated reply's body is not JSON: `could not read the reply from the provider for model <name>: <detail>` | 502 | `server_error` | `upstream_protocol` |
| The provider's own error answer (any status that is not 2xx) | its status | 401 and 403 `authentication_error`; 429 `rate_limit_error`; other 4xx `invalid_request_error`; 5xx `server_error` | 429 `upstream_rate_limited`; other 4xx `upstream_client_error`; 5xx `upstream_error` |

For the provider's own error answer, `message` is the provider's `error.message` when its body is JSON with one (OpenAI's, Anthropic's and Google's error bodies all have it), else its body text; line breaks become spaces and the message is cut at 4,096 characters, so the words a caller looks for (context length, quota, overloaded, content policy) reach it (C-4.4). This holds for passed-on and translated requests alike, and for streamed requests too: the answer is JSON, not a stream, since nothing has been sent yet (unless S-8.2 has already opened the stream: then it is S-8.2's error event). A provider's `Retry-After`: S-8.31. On `/v1/messages` to an Anthropic endpoint the provider's answer passes on as S-16.14 says.
**Inputs.** The provider's answer, or the failure to get one.
**Outputs.** The error answer.
**Errors.** As the table says.
**Related.** C-4.3, C-4.4, C-11.1, C-11.2, S-4.18, S-4.19, S-8.2, S-8.5, S-8.31, S-16.14.

### S-16.22 Provider errors inside a translated stream

**Status:** planned, not yet built
**What it does.** An `error` event in Anthropic's stream, or an event whose data has an `error` object in Gemini's, becomes one event in the contract's shape, `data: {"error": {"message", "type", "code"}}` and a blank line (C-4.3), and the stream ends; no `data: [DONE]` follows, and nothing more from the provider is sent. `message` is the provider's `error.message` (default `provider error`). `type` and `code` follow S-16.21's rule, read from the error's numeric `code` when it has one, otherwise from its type: Anthropic's `rate_limit_error` and Google's `RESOURCE_EXHAUSTED` count as 429; Anthropic's `authentication_error`, `permission_error`, `invalid_request_error`, `not_found_error` and `request_too_large`, and Google's `UNAUTHENTICATED`, `PERMISSION_DENIED`, `INVALID_ARGUMENT`, `NOT_FOUND`, `FAILED_PRECONDITION` and `OUT_OF_RANGE` count as 4xx (the first two of each list as 401 and 403); anything else (`overloaded_error`, `api_error`, `UNAVAILABLE`, `INTERNAL`, ...) as 5xx. Sources: https://docs.anthropic.com/en/api/errors and https://ai.google.dev/gemini-api/docs/troubleshooting.
**Inputs.** The provider's error event.
**Outputs.** One error event, then the end of the stream.
**Errors.** None of its own.
**Related.** C-4.3, C-11.1, S-8.8, S-16.17, S-16.20, S-16.21.

### S-16.23 Reading a provider's stream

**Status:** built, tested with the fake server only
**What it does.** The translations of S-16.17 and S-16.20 read the provider's stream the same way whatever its chunking: `\r\n` and `\r` count as `\n`; events are separated by a blank line; `event:` sets the event's name (spaces trimmed); each `data:` line is taken with one leading space removed, and several `data:` lines are joined with `\n`; comment lines and other fields are ignored, and a block with neither a name nor data is not an event. A last block without a closing blank line is read when the stream ends. Characters split across chunks arrive whole (S-8.9). Events are written out as `data: <json>` and a blank line, the end marker as `data: [DONE]` and a blank line.
**Inputs.** The provider's bytes.
**Outputs.** Events.
**Errors.** None of its own.
**Related.** S-8.9, S-16.17, S-16.20.

### S-16.24 The address check

**Status:** planned, not yet built
**What it does.** Every endpoint address, in `gateway.toml` and from the endpoint routes (S-16.27), is checked: it must be a URL, start with `http://` or `https://`, and have a host, and the host must not be a cloud metadata service, which hands out the machine's own credentials: the names `metadata.google.internal`, `metadata.goog` and `metadata` (letter case and a trailing `.` ignored), any IPv4 link-local address (`169.254.0.0/16`, which holds `169.254.169.254`), `100.100.100.200`, any IPv6 link-local address (`fe80::/10`) and `fd00:ec2::254`. Addresses on this computer and the home network (local servers such as Ollama and LM Studio: `http://localhost:11434/v1`, `http://192.168.1.10:1234/v1`) are allowed only when written in `gateway.toml` by hand (the owner's decision). An address from a route or a staged edit (S-2.7, S-16.26 to S-16.28, S-16.36) that is on this computer or the home network is refused, unless it is the connection's address already in the file, left unchanged. (Looking the name up and pinning it: S-16.42.)
**Inputs.** `base_url`; where it came from (the file, or a route or staged edit).
**Outputs.** The address accepted, or refused.
**Errors.** `endpoint "<id>".base_url: <value> is not a URL`; `... must start with http:// or https://`; `... has no host`; `... points at a cloud metadata address, which is not allowed`; from a route or staged edit only, `... is on this computer or the home network: such an address can only be written in gateway.toml by hand`. In `gateway.toml` the first four are problems of S-2.4; from a route, 400 `malformed_request` with the same reason; in a staged edit through the configuration routes, 422 `config_write_rejected` (S-2.7).
**Related.** S-2.4, S-16.1, S-16.27, S-16.42.

### S-16.25 The built-in list of providers

**Status:** built, tested with the fake server only
**What it does.** The Settings page offers these providers by name; connecting one needs only its key (S-16.27). The list comes from the owner's page design.

| `id` | `protocol` | `base_url` |
|---|---|---|
| `openai` | `openai` | `https://api.openai.com/v1` |
| `anthropic` | `anthropic` | `https://api.anthropic.com/v1` |
| `gemini` | `openai` (Google's OpenAI-compatible address) | `https://generativelanguage.googleapis.com/v1beta/openai` |
| `openrouter` | `openai` | `https://openrouter.ai/api/v1` |
| `groq` | `openai` | `https://api.groq.com/openai/v1` |
| `deepseek` | `openai` | `https://api.deepseek.com/v1` |
| `mistral` | `openai` | `https://api.mistral.ai/v1` |
| `xai` | `openai` | `https://api.x.ai/v1` |
| `moonshot` | `openai` | `https://api.moonshot.ai/v1` |
| `qwen` | `openai` | `https://dashscope-intl.aliyuncs.com/compatible-mode/v1` |
| `nvidia` | `openai` | `https://integrate.api.nvidia.com/v1` |
| `minimax` | `openai` | `https://api.minimax.io/v1` |
| `stepfun` | `openai` | `https://api.stepfun.com/v1` |
| `meta` | `openai` | `https://api.llama.com/compat/v1` |
| `cohere` | `openai` | `https://api.cohere.ai/compatibility/v1` |

A provider not in the list is connected with its own address. Google's own format (`protocol = "gemini"`, S-16.18) is chosen by writing the endpoint in `gateway.toml`.
**Inputs.** None.
**Outputs.** The list, in `GET /admin/endpoints` (S-16.26).
**Errors.** None.
**Related.** S-16.18, S-16.26, S-16.27, S-20.

### S-16.26 The endpoint list: `GET /admin/endpoints`

**Status:** built, tested with the fake server only
**What it does.** Shows the connections in effect, for the Settings page, without any key.
**Inputs.** None.
**Outputs.** 200 `{"supported": {"<id>": "<protocol>", ...}, "endpoints": [{"id", "protocol", "base_url", "status", "hint", "models": [{"name", "upstream"}]}]}`: `supported` is the list of S-16.25, sorted by `id`; `endpoints` has every `[[endpoint]]` in effect, sorted by `id`, with its key's `status` (`set`, `missing` or `reenter`) and `hint` as S-2.12 says, and the online models it serves.
**Errors.** Access: this computer only (S-3.4), with the key or the sign-in cookie (S-3.6).
**Related.** S-2.12, S-2.14, S-3.4, S-3.6, S-16.25.

### S-16.27 Connecting a provider or adding models: `POST /admin/endpoints/{id}`

**Status:** planned, not yet built
**What it does.** Stages a new endpoint, or new models on an existing one, as a settings edit (S-2.7) that takes effect when applied (S-2.9). The change is made on top of the staged edit when one exists, else on `gateway.toml`, and the result is staged and checked as `PUT /admin/config` stages and checks (S-2.4, S-2.5, S-2.7). In order:
1. The `id` must be letters, digits, `-` and `_`.
2. The address: the body's `base_url` when given (with the `protocol` of S-16.25 when the id is in that list, else `openai`); else the list's entry; else the endpoint's current address and protocol. It is checked as S-16.24 says.
3. The key: the body's `api_key` with surrounding spaces removed, when not empty, is a new key, held encrypted (S-2.13); otherwise the endpoint's current key (in the file or saved) is kept, except when step 2 changes an existing endpoint's address: changing the address clears the key (S-2.7), so a new key must be given in the same request.
4. The models: the endpoint's current models, then each new one not already present, in order (none is removed here; removing: S-16.40). Each new model is named `<id>/<upstream>` and gets `endpoints = ["<id>"]`. An item of `models` is the provider's name for the model (text) or an object with `upstream` and any `[[model]]` keys of S-16.2. Missing keys are filled from the cloud model sheet's entry for that provider and model as S-16.32 says, otherwise `kind = "chat"`, `description = ""` and `thinking = "never"`; `context` must come from the item or the sheet.
**Inputs.** `{"api_key": <text>?, "base_url": <text>?, "models": [<text or object>]?}`.
**Outputs.** 200 `{"staged": [<path of each staged file written>], "endpoint": {"id", "protocol", "base_url", "status", "hint", "models": [{"name", "upstream"}]}}`, describing the endpoint as it will be once applied.
**Errors.** A body that is not JSON or of the wrong shape, or a bad id: 400 `malformed_request` (`endpoint ids are letters, digits, - and _`). No address: 400 `malformed_request`, `` `<id>` is not a known provider: send its base_url``. The address check: 400 `malformed_request` with S-16.24's reason. No key given and none kept: 400 `malformed_request`, `an API key is needed to connect this provider`; an address change without a new key: 400 `malformed_request`, ``changing the address of `<id>` clears its saved API key: enter the key again`` (for a key with the `stage` scope, the connection is staged with its key `missing` instead, ENHANCEMENTS.md E-3.5); a kept key that cannot be read: 400 `malformed_request`, ``the saved API key for `<id>` can't be read and must be entered again``. A new model with no `context` from the item or the sheet: 422 `config_write_rejected`, `` `<id>/<model>`: context is required (the cloud model sheet gives none for this model)``. Any other failed check, a name already in use included: 422 `config_write_rejected` (S-2.4). A staged file that cannot be written: 500 `config_write_error`. Nothing is staged on a refusal. Access: as S-16.26.
**Related.** S-2.4, S-2.5, S-2.7, S-2.9, S-2.13, S-2.14, S-16.2, S-16.24 to S-16.26, S-16.32, S-16.40.

### S-16.28 Disconnecting: `DELETE /admin/endpoints/{id}`

**Status:** planned, not yet built
**What it does.** Stages the removal of an endpoint (S-2.7), on top of the staged edit when one exists, else on `gateway.toml`: the `[[endpoint]]` entry; its saved key (deleted when applied, S-2.13); every `[[model]]` that only it serves (a model that also names other endpoints keeps them and loses this one); and every `[[alias]]` naming a removed model. It takes effect when applied (S-2.9).
**Inputs.** The endpoint's `id`.
**Outputs.** 200 `{"staged": [<paths>], "removed": {"endpoint": "<id>", "models": [<names>], "aliases": [<names>]}}`.
**Errors.** No such endpoint (in the staged edit, else the file): 404, type `invalid_request_error`, code `endpoint_not_found`, ``no endpoint `<id>` ``. A staged file that cannot be written: 500 `config_write_error`. Access: as S-16.26.
**Related.** S-2.7, S-2.9, S-2.13, S-9.12, S-16.26.

### S-16.29 The cloud model sheet at start-up and its copy on disk

**Status:** planned, not yet built
**What it does.** Beyond C-14.1: the copy is `<home>/.runvil/cloud-provider-models.json`. Once the Gateway is serving (never delaying start-up, C-2.3), the copy is read; one that parses and has `schema_version` 1 is used at once. A download starts in the background when the copy is missing, cannot be read or parsed, has another schema version, or its `generated_at` is more than 7 days old. Only one download runs at a time, at start-up or from a refresh (S-16.31). A download is an anonymous `GET` (no key, no identifying header) of the sheet's address or `RUNVIL_MODELS_SHEET_URL`, with 10 seconds to connect; its body may be at most 4 MiB (an announced larger length is refused before reading), must parse, and must have `schema_version` 1. Only then is it written to a temporary file renamed over the copy, and only after that is it used. A failed download keeps the sheet in use, logs a warning, and is remembered as the last error until a download succeeds. A copy that cannot be read or has another version is treated as absent and replaced by the next good download. The sheet's schema file the publisher checks (C-14.2) is kept with the Gateway's sources (REQUIREMENTS.md).
**Inputs.** The copy on disk; the sheet's address; `RUNVIL_MODELS_SHEET_URL`.
**Outputs.** The sheet in use; the copy on disk.
**Errors.** Logged; answered by S-16.30 and S-16.31.
**Related.** C-2.3, C-14.1, C-14.2, S-16.30, S-16.31.

### S-16.30 The sheet: `GET /admin/cloud-models`

**Status:** planned, not yet built
**What it does.** Answers the sheet in use, as published (C-14.1).
**Inputs.** None.
**Outputs.** 200 with the sheet's JSON.
**Errors.** No sheet yet and no failed download: 503, type `server_error`, code `cloud_models_loading`, `the cloud model sheet is still downloading` (the Settings page asks again every second). No sheet and the last download failed: 502, type `server_error`, code `cloud_models_unavailable`, with that failure (for example `cloud model sheet download from <address> failed: <detail>`). Access: this computer only (C-10.4), with the key or the sign-in cookie.
**Related.** C-10.4, C-11.2, C-14.1, S-16.29.

### S-16.31 Downloading the sheet again: `POST /admin/cloud-models/refresh`

**Status:** planned, not yet built
**What it does.** Starts a download whatever the copy's age (S-16.29) and waits for it; a refresh that arrives while a download runs waits for that one instead of starting another.
**Inputs.** None.
**Outputs.** 200 with the new sheet.
**Errors.** 502, type `server_error`: `cloud_models_body_too_large` (`the cloud model sheet announced <n> bytes, more than the 4194304 allowed`), `cloud_models_schema_version` (`the cloud model sheet has schema version <n>; this Gateway reads version 1`), `cloud_models_unavailable` (the download, parsing or writing the copy failed, with the reason). The download cannot start yet (before start-up has reached it): 503 `cloud_models_loading`. A failed refresh keeps the sheet in use. Access: as S-16.30.
**Related.** C-8.4, C-11.2, C-14.1, S-16.29, S-16.30.

### S-16.32 Adding a model from the sheet

**Status:** planned, not yet built
**What it does.** The Settings page (S-20) offers the sheet's providers and their models, and adding one stages, like any edit (S-2.7), an `[[endpoint]]` and a `[[model]]`:
- **The endpoint**, unless one with the provider's sheet name as `id` exists (then it is used): `id` the provider's name, `protocol = "openai"`, `base_url` the provider's `openai_base_url`, and `api_key` either a key the owner types (stored encrypted, S-2.13) or `${<name>}`, where `<name>` is the provider's `env_vars` entry whose `role` is `key` (left out for a provider with none).
- **The model:** `name` the owner's choice (default the entry's `display_name`); `kind` the entry's `kind`; `description` (default the entry's `display_name`); `context` the entry's `context_window`, or a number the owner gives when the sheet has none; `thinking` `never` when the entry's `thinking.supported` is false, `switchable` when `thinking.enabled` is true, else `always`; `upstream` the entry's `id`; `endpoints` `[<provider>]`; `images`, `adaptive_thinking` (from `thinking.adaptive`) and `effort_levels` from the entry; `max_output` and `default_effort` when the entry gives them.
The same filling is used for models named on `POST /admin/endpoints/{id}` (S-16.27).
**Inputs.** The sheet; the owner's choices.
**Outputs.** A staged edit.
**Errors.** A provider with no `openai_base_url`: `<display name> has no OpenAI-compatible endpoint`, and nothing is staged. No context from the sheet or the owner: `context is required: the sheet reports no context window for <id>`. Otherwise as S-2.7.
**Related.** C-14.1, S-2.7, S-2.13, S-16.1, S-16.2, S-16.27, S-20.

### S-16.33 What each provider can do, and suggested models

**Status:** planned, not yet built
**What it does.** Before connecting, the owner can see, for each known provider, whether it handles pictures, tools and streamed replies, with short notes about it, and a few suggested models to start with, so sensible models are offered without looking them up. `GET /admin/providers` answers that list; the Settings page shows it when connecting (S-20). Access: this computer only (S-3.4), with the key or the sign-in cookie.
**Inputs.** None.
**Outputs.** The known providers with their abilities, notes and suggested models.
**Errors.** None of its own.
**Related.** S-3.4, S-16.25, S-20.

### S-16.34 Prices

**Status:** planned, not yet built
**What it does.** The owner can see what a request to an online model costs: `GET /admin/providers/prices` answers a price table per model (prompt and reply tokens), and the Settings page shows it beside each model. Access: as S-16.33.
**Inputs.** None.
**Outputs.** The price table.
**Errors.** None of its own.
**Related.** S-16.33, S-20.

### S-16.35 The catalogue of online models

**Status:** planned, not yet built
**What it does.** The owner can see context sizes and abilities of online models, even when offline: `GET /admin/providers/catalog` answers the public models.dev catalogue (https://models.dev), fetched by the Gateway and kept as a copy in the program's folder under `<home>/.runvil`, which is answered when the catalogue cannot be fetched. It is separate from the Runvil cloud model sheet (C-14.1, S-16.29), which it does not replace. Access: as S-16.33.
**Inputs.** None.
**Outputs.** The catalogue.
**Errors.** No copy and the catalogue cannot be fetched: an error saying so.
**Related.** C-14.1, S-16.29, S-16.33.

### S-16.36 Changing a connection in place

**Status:** planned, not yet built
**What it does.** The owner can change a connection (its address, its name, its other settings) without disconnecting it: `PUT /admin/endpoints/{id}` stages the change like any edit (S-2.7), keeping the connection's models, and its key unless the address changes: changing the address clears the key, which must be entered again (S-2.7, S-16.27). Access: as S-16.26.
**Inputs.** The changed fields.
**Outputs.** A staged edit.
**Errors.** As S-16.27.
**Related.** S-2.7, S-16.27.

### S-16.37 Several connections of one kind

**Status:** planned, not yet built
**What it does.** The owner can connect two accounts of the same provider side by side (a work and a personal OpenAI account, say), each its own connection with its own key, address and models, and choose which provider from the list of S-16.25 each one is.
**Inputs.** The connections.
**Outputs.** Both connections, side by side.
**Errors.** As S-16.27.
**Related.** S-16.25, S-16.27.

### S-16.38 Extra headers from the Settings page

**Status:** planned, not yet built
**What it does.** Providers that need an extra header (an organisation id, say) work from the page: the owner can add, change and remove a connection's `headers` (S-16.1) on the Settings page, staged like any edit.
**Inputs.** Header names and values.
**Outputs.** A staged edit.
**Errors.** A bad name or value: as S-16.1.
**Related.** S-16.1, S-20.

### S-16.39 Turning a connection off

**Status:** planned, not yet built
**What it does.** The owner can turn a connection off without deleting it and its key: `[[endpoint]] enabled` (`true` or `false`, default `true`), staged like any setting and taking effect at apply. While it is off, the models it serves are not listed (S-16.3) and a request naming one is refused; its key and models are kept.
**Inputs.** `[[endpoint]] enabled`.
**Outputs.** The connection's models offered or not.
**Errors.** A request naming a model of a connection that is off: 400, type `invalid_request_error`, code `model_unavailable` (C-11.2), `` The model `<name>` is served by the connection `<id>`, which is turned off.``
**Related.** C-11.2, S-2.9, S-16.3.

### S-16.40 Choosing which models a connection offers

**Status:** planned, not yet built
**What it does.** The owner can keep a connection's model list short: models can be removed as well as added (S-16.27), staged like any edit.
**Inputs.** The models to keep.
**Outputs.** A staged edit.
**Errors.** As S-2.7.
**Related.** S-2.7, S-16.27.

### S-16.41 Clearing or replacing a key

**Status:** planned, not yet built
**What it does.** The owner can clear a connection's key, or replace it, on its own, without disconnecting; the change is staged like any key (S-2.7, S-2.13). A cleared key shows `status` `missing` (S-16.26).
**Inputs.** The new key, or none.
**Outputs.** A staged edit.
**Errors.** As S-2.7.
**Related.** S-2.7, S-2.13, S-16.26.

### S-16.42 Address safety

**Status:** planned, not yet built
**What it does.** A provider address that came from a route or a staged edit cannot be used to reach this computer or the home network behind it: the Gateway looks the address's name up once, checks that what it finds is a public address, and then connects only to that checked address, so the name cannot be pointed somewhere else after the check. Local servers written in `gateway.toml` by hand stay allowed (the owner's decision, S-16.24): for those, the name is still looked up once and only that address is used, but it may be on this computer or the home network.
**Inputs.** `base_url`; where it came from.
**Outputs.** Connections only to the checked address.
**Errors.** An address from a route or staged edit that is not public: refused, with the reason.
**Related.** S-16.24.

### S-16.43 Readable provider errors

**Status:** planned, not yet built
**What it does.** When a provider fails, the caller sees a plain message such as `The server rejected the API key` or `Couldn't reach <host>:<port>` instead of a raw error, with the provider's own message after it, so the words a caller looks for still reach it (C-4.4). Statuses and codes stay as S-16.21 says.
**Inputs.** The provider's failure.
**Outputs.** The readable message.
**Errors.** None of its own.
**Related.** C-4.4, S-16.21.

### S-16.44 Claude Code's and Codex's formats for every provider

**Status:** planned, not yet built
**What it does.** Anthropic's format (`/v1/messages`, `/v1/messages/count_tokens`, used by Claude Code) is translated for `openai` and `gemini` endpoints, with thinking settings carried over and errors in Anthropic's shape (S-4.8), and OpenAI's Responses format (`/v1/responses`, used by Codex) is translated for `anthropic` and `gemini` endpoints, so both apps can use any connected provider. Until then those routes are refused for those endpoints (S-16.4).
**Inputs.** Anthropic or Responses requests to online models.
**Outputs.** The provider's reply, in the format asked for.
**Errors.** As S-16.21, in each format's shape.
**Related.** S-4.6 to S-4.9, S-16.4, S-16.21.

### S-16.45 More ready-made providers

**Status:** planned, not yet built
**What it does.** More providers can be connected by name, including self-hosted servers (vLLM, Ollama, llama.cpp) and a "custom" entry for any other address.
**Inputs.** None.
**Outputs.** More entries in the list of S-16.25.
**Errors.** None of its own.
**Related.** S-16.25.

### S-16.46 A provider's real model list

**Status:** planned, not yet built
**What it does.** The owner picks from a provider's real models instead of typing names: `GET /admin/endpoints/{id}/models` asks the provider for its model list, leaving out entries that don't help (speech models, embedding models, dated copies). Access: as S-16.26.
**Inputs.** The connection.
**Outputs.** The provider's models.
**Errors.** The provider's failures, as S-16.21 says.
**Related.** S-16.21, S-16.26.

### S-16.47 What each provider model can do

**Status:** planned, not yet built
**What it does.** `GET /admin/endpoints/{id}/model-capabilities` tells, for each of a connection's models, what it can do (pictures, tools, thinking), so the page can show it. Access: as S-16.26.
**Inputs.** The connection.
**Outputs.** Each model's abilities.
**Errors.** As S-16.46.
**Related.** S-16.46.

### S-16.48 Testing a connection

**Status:** planned, not yet built
**What it does.** `POST /admin/test-endpoint` tries an address, protocol and key without saving anything, and tells the owner at once whether they work, with a readable reason when they don't (S-16.43). Access: as S-16.26.
**Inputs.** An address, a protocol and a key.
**Outputs.** Whether the connection works.
**Errors.** None of its own; the result carries the provider's failure.
**Related.** S-16.24, S-16.43.

### S-16.49 Headers some providers ask for

**Status:** planned, not yet built
**What it does.** Providers that ask callers to identify themselves with extra headers (OpenRouter, for one) get them without the owner writing them.
**Inputs.** The connection's provider.
**Outputs.** The extra headers sent.
**Errors.** None.
**Related.** S-16.1, S-16.6.

### S-16.50 Chats through OpenAI's Responses API per connection

**Status:** planned, not yet built
**What it does.** A connection can be set to send its chats through OpenAI's newer Responses API, which some newer OpenAI models need; callers still use chat completions.
**Inputs.** The connection's setting.
**Outputs.** Chats sent as Responses requests, replies translated back.
**Errors.** As S-16.21.
**Related.** S-16.6, S-16.21.

### S-16.51 Thinking style and reply length per connection

**Status:** planned, not yet built
**What it does.** The owner can set, per connection, how much the models think and how long their replies may be, used when a request does not say.
**Inputs.** The connection's settings.
**Outputs.** Those values in requests that leave them out.
**Errors.** None of its own.
**Related.** S-16.8.

### S-16.52 A provider for one request without saving it

**Status:** planned, not yet built
**What it does.** A program holding the key can name a provider's address and key in one request and use it for that request only; nothing is saved.
**Inputs.** The request's provider details.
**Outputs.** The provider's reply.
**Errors.** As S-16.21; the address check (S-16.24) applies.
**Related.** S-3.6, S-16.21, S-16.24.

### S-16.53 Providers' thinking markers kept between turns

**Status:** planned, not yet built
**What it does.** The hidden markers Gemini and Anthropic attach to a model's thinking and tool calls are kept and sent back in later turns, so agents can go on using tools with those providers.
**Inputs.** The providers' replies and the next request.
**Outputs.** The markers carried between turns.
**Errors.** None of its own.
**Related.** S-16.15 to S-16.20.

### S-16.54 Thinking kept apart from the answer in providers' replies

**Status:** planned, not yet built
**What it does.** Thinking that a provider's reply mixes into its answer is split off into `reasoning_content`, as for local models (S-6.17), so apps show it apart from the answer.
**Inputs.** The provider's reply.
**Outputs.** Thinking and answer apart.
**Errors.** None of its own.
**Related.** C-4.2, S-6.17.

## 17. Finding models

This section covers finding models before they are downloaded: which source models are listed from (Hugging Face or ModelScope), a repo's file list and which files make up each of its versions, the Hugging Face token (where it may go, whose token a request uses, what happens when Hugging Face refuses it, and the routes that save and check it), browsing Hugging Face and ModelScope through the Gateway, and the list of a repo's versions with their sizes and what is already on the computer. The contract's Hugging Face routes for the Settings page (C-8.5) are kept. Downloading is section 18, models already on the computer section 19, and the Discover screen itself section 20.

### S-17.1 Where models are listed and downloaded from

**Status:** built, tested with the fake server only
**What it does.** The download source is Hugging Face or ModelScope. `[downloads] hub` (S-2.24) chooses it. Left out, the Gateway chooses: ModelScope when `[hf] base_url` is exactly `https://huggingface.co` (a trailing `/` ignored) and the automatic choice says so, otherwise Hugging Face. The automatic choice: `RUNVIL_MODELSCOPE_FALLBACK` (surrounding spaces removed) set to `1` means ModelScope and `0` means Hugging Face; otherwise ModelScope is chosen when the computer's time zone is mainland China's or one of its DNS servers is a mainland Chinese public resolver (S-17.2). The time zone is read once per run: `TZ` (a leading `:` dropped) when it is set; on Windows the zone `tzutil /g` reports; elsewhere `/etc/timezone`, else the part after `zoneinfo/` in where the link `/etc/localtime` leads. It is mainland China's when it is `Asia/Shanghai`, `Asia/Chongqing`, `Asia/Chungking`, `Asia/Harbin`, `Asia/Urumqi`, `Asia/Kashgar`, `PRC` or `China Standard Time` (any letter case; a path ending in `/<zone>` counts too). The source in effect is used from the next file list (S-17.3) or download (S-18) and is reported as `hub` in `GET /admin/system` (S-12.10). The Hugging Face token never goes to ModelScope (S-17.4).
**Inputs.** `[downloads] hub`; `[hf] base_url`; `RUNVIL_MODELSCOPE_FALLBACK`; the time zone; the DNS servers.
**Outputs.** The source in effect: `huggingface` or `modelscope`.
**Errors.** None of its own (the check on `[downloads] hub` is S-2.24's).
**Related.** S-2.24, S-2.25, S-12.10, S-17.2, S-17.3, S-18.

### S-17.2 The DNS check for mainland China

**Status:** built, tested with the fake server only
**What it does.** For the automatic choice (S-17.1), the Gateway reads this computer's DNS servers once per run, without any network request: on Windows the IPv4 DNS servers of the network adapters that are up; elsewhere every line that is exactly `nameserver <address>` in `/etc/resolv.conf` and in `/run/systemd/resolve/resolv.conf`. The check is true when one of them is, matched whole, one of: `223.5.5.5`, `223.6.6.6`, `119.29.29.29`, `119.28.28.28`, `182.254.116.116`, `114.114.114.110`, `114.114.114.114`, `114.114.114.115`, `114.114.114.119`, `114.114.115.110`, `114.114.115.114`, `114.114.115.115`, `114.114.115.119`, `180.76.76.76`, `1.2.4.8`, `210.2.4.8`, `100.100.2.136`, `100.100.2.138`, `183.60.82.19`, `183.60.82.98`, `183.60.83.19`, `183.60.83.98`. Tests give a stand-in list and never read the computer's own servers (REQUIREMENTS.md). The list of resolvers: **Flag: only source is Studio (for the later legal check)** (they are addresses of public DNS services run in mainland China, but the list was not checked against those services' own pages).
**Inputs.** The computer's DNS servers.
**Outputs.** Whether one of them matches.
**Errors.** None: servers that cannot be read count as none.
**Related.** S-17.1.

### S-17.3 A repo's file list

**Status:** built and tested with a real model
**What it does.** Reads the file list of a repo `org/repo` from the download source in effect (S-17.1), without downloading any file. The version list (S-17.17), the questions about a repo that is not on the computer (S-9.18, S-15.41), loads (S-10) and downloads (S-18) use it.
- **Hugging Face:** `GET <[hf] base_url>/api/models/<org>/<repo>/tree/main?recursive=true`, each path part percent-encoded on its own. While an answer has a `Link` header part marked `rel="next"`, that address is fetched next. Only entries with `"type": "file"` are kept; an entry with `lfs` gives its size and SHA-256 as `lfs.size` and `lfs.oid`, any other its `size` and no checksum. The token: S-17.5 (and S-17.6 when it is refused). 15 seconds to connect and 60 seconds for each read.
- **ModelScope:** `GET <ModelScope>/api/v1/models/<name>/repo/files?Revision=master&Recursive=true`, with no token; the entries of `Data.Files` whose `Type` is not `tree`, each with `Path`, `Size` and `Sha256` (lower case; empty means no checksum). `<ModelScope>` is `https://www.modelscope.cn`, or `RUNVIL_MODELSCOPE_URL` with a trailing `/` removed. `<name>` is the repo's own name, except for repos ModelScope keeps under another name (letter case ignored): `MiniMaxAI/MiniMax-H3` → `MiniMax/MiniMax-H3`, `MiniMaxAI/MiniMax-Music3` → `MiniMax/MiniMax-Music3`, `OpenMOSS-Team/MOSS-TTS-Local-Transformer-v1.5` → `openmoss/MOSS-TTS-Local-Transformer-v1.5`, `OpenMOSS-Team/MOSS-TTS-Nano-100M` → `openmoss/MOSS-TTS-Nano-100M`, `OpenMOSS-Team/MOSS-Audio-Tokenizer-v2` → `openmoss/MOSS-Audio-Tokenizer-v2`, `OpenMOSS-Team/MOSS-Audio-Tokenizer-Nano` → `openmoss/MOSS-Audio-Tokenizer-Nano`, `Shakker-Labs/FLUX.1-dev-ControlNet-Union-Pro` → `AI-ModelScope/FLUX.1-dev-ControlNet-Union-Pro`, and two speech-recognition repos listed in REQUIREMENTS.md (both kept on ModelScope under `ggml-org`). The files keep their Hugging Face names on the computer (S-18). The table: **Flag: only source is Studio (for the later legal check)**.
Every request sends `User-Agent: runvil-gateway/<version>`.
**Inputs.** The repo's name; the source in effect; the token.
**Outputs.** The files, each with its path, size and SHA-256 (or none).
**Errors.** Texts that the calling route puts in its own answer: from Hugging Face, 401 or 403: `Hugging Face refused access to <repo> (<status>). If it is gated or private, accept its license on huggingface.co and save a Hugging Face token in Settings or set HF_TOKEN.`; 404: `<repo> was not found on Hugging Face (404)`; another status: `Hugging Face answered <status> for <repo>`; no answer: `contacting Hugging Face: <reason>`. From ModelScope, 401, 403 or 404, or an answer without a `Data.Files` list: `<repo> is not on ModelScope. Switch the model source to Hugging Face in Settings to use it.`; another status: `ModelScope answered <status> for <repo>`.
**Related.** S-9.18, S-10, S-15.41, S-17.1, S-17.5, S-17.6, S-17.16, S-17.17, S-18.

### S-17.4 The Hugging Face token goes only to the Hugging Face address

**Status:** built, tested with the fake server only
**What it does.** A Hugging Face token (the Gateway's own or a caller's) is sent only to an address with the same scheme, the same host (letter case aside) and the same port (443 for `https` and 80 for `http` when none is written) as `[hf] base_url`, with a path inside `base_url`'s path as whole segments. The Gateway follows redirects itself (301, 302, 303, 307 and 308 with a `Location`, at most 20, the method kept); once a redirect leaves the Hugging Face address, the token is not sent again for that request, so a file host never sees it. No token of any kind is sent to ModelScope. This holds for every request the Gateway makes to Hugging Face: file lists, downloads, the relay, the token check and the search and model routes.
**Inputs.** `[hf] base_url`; each request's address and its redirects.
**Outputs.** Requests with or without the token.
**Errors.** None of its own.
**Related.** S-2.25, S-16.12, S-17.3, S-17.5, S-17.9, S-17.11, S-17.13, S-17.14, S-18.

### S-17.5 Which Hugging Face token a request uses

**Status:** built, tested with the fake server only
**What it does.** S-3.8's rule holds for every route of this section that asks Hugging Face: the relay (S-17.11), the token check (S-17.9), the search and model routes (S-17.13, S-17.14) and the version list (S-17.17). The token is the caller's `X-Runvil-HF-Token` header (surrounding spaces removed) when it sends a non-empty one; else, for a request with the sign-in cookie (the owner's page), the Gateway's own token (`[hf] token`, `HF_TOKEN` or the one saved from the page, S-2.2); else, for a request with the key, none. Requests without the key or the cookie reach none of these routes (S-3.2, S-3.6). The header is never stored, never logged (S-3.15) and never sent anywhere but the Hugging Face address (S-17.4). Asking about a repo not on the computer (S-9.18) follows the same rule (the owner's decision).
**Inputs.** `X-Runvil-HF-Token`, at most 512 characters as sent; the request's credentials; the Gateway's token.
**Outputs.** The token sent, or none.
**Errors.** A header that is not text or is longer than 512 characters: 400, type `invalid_request_error`, code `malformed_request`, `The X-Runvil-HF-Token header must be text of at most 512 characters.`, before anything is sent.
**Related.** S-2.2, S-3.2, S-3.3, S-3.6, S-3.8, S-3.15, S-9.18, S-17.4, S-17.9, S-17.11, S-17.13, S-17.14, S-17.17, S-18.

### S-17.6 A refused token: reading again without it

**Status:** built, tested with the fake server only
**What it does.** When Hugging Face refuses the token in use (an expired or revoked one), public models still load, download and can be asked about, read without it. This applies within each load of a model whose `source` is `org/repo:QUANT` (its file list and each file's download, including the Xet check, S-18), each download from the download routes (S-18), each question about a repo not on the computer (S-9.18) and each version list (S-17.17); each keeps its own record, forgotten when it ends. It does not apply to the relay or the token check (Hugging Face's answer is passed on as it came), nor to the checks a download started by a request makes before it starts (S-18).
- A read sent with the token that gets 401 (whatever its message) is sent again at once without `Authorization`, with the same method, range and time limit. If that answer is below 400, it is used, the record notes "read without the token", and the log gets the warning `Hugging Face refused the credential (401); read anonymously instead. Update or clear the Hugging Face token.` If it is a 404 with `X-Error-Code: EntryNotFound` (a file that is not there), it is used and noted the same way, without the log line. Anything else (another refusal, a 5xx, no answer): the first 401 is used, the record notes "refused, and the read without it failed too", and the log gets, at info level, `Hugging Face refused the credential (401); the anonymous retry failed too: <kind>`, where `<kind>` is `HTTP <status>`, `timeout`, `connection error` or `request error`.
- Once the record notes "read without the token": in a load, a repo question or a version list, later reads go without the token first, and only a 401 sends them again with it (a 401 then notes "failed too"); in a download, later reads never carry the token again, and the log gets once `Hugging Face rejected the saved token (HTTP 401); downloading without it. Update or remove the token in Settings if it has expired or been revoked.`
- A read sent without a token, or made outside these places, is sent once.
**Inputs.** Hugging Face's answers; the token in use.
**Outputs.** Reads without the token; the record; log lines.
**Errors.** As S-17.7.
**Related.** S-9.18, S-10, S-17.3, S-17.7, S-17.17, S-18.

### S-17.7 What a load or download shows after a refused token

**Status:** built, tested with the fake server only
**What it does.**
- A load that read without the token (S-17.6): its `memory_warning` (in the load route's answer and in `/admin/status` while the model runs, until its next load; S-10.25, S-12.37) ends with `Hugging Face rejected the saved token (it may be expired or revoked), so this public model was read without it. Update or clear the token in Settings to keep access to gated and private models.`, after the load's own warnings with one space between, or alone when there are none.
- A load that fails on Hugging Face's 401 after "failed too" (for example a gated or private repo that also refuses a read without a token), with no earlier download on the computer to fall back to: 400, type `invalid_request_error`, code `hf_token_rejected`, `Hugging Face rejected the saved token (HTTP 401); it may be expired or revoked. Update or clear it in Settings, then try again.`; the log gets `Load of <repo>:<quant> failed: Hugging Face rejected the token`. Nothing is downloaded and no model server starts. Any other failure is S-10.28's; with no token at all, a refusal is S-10.28's failure too.
- A load whose files are already on the computer falls back to them when Hugging Face refuses everything (S-10), without the warning.
- A download that read without the token finishes as usual, and its row shows nothing more (S-18). A repo question answers as with a good token.
**Inputs.** The record of S-17.6.
**Outputs.** The warning; the refusal.
**Errors.** As above.
**Related.** S-10.25, S-10.28, S-12.37, S-17.6, S-18.

### S-17.8 Saving the Hugging Face token: `GET`, `PUT`, `DELETE /admin/hf/token`

**Status:** planned, not yet built
**What it does.** Lets the Settings page see whether a Hugging Face token is in use, and save or clear the one kept by the Gateway (`[hf] token`, S-2.25), without ever showing it (S-2.12). `PUT` and `DELETE` stage the change like any setting (S-2.7): nothing changes until the edit is applied (S-2.9), and the new token is used from the next request to Hugging Face. `PUT` stages `[hf] token` as a new key, held encrypted (S-2.13), on top of the staged edit when there is one, else of `gateway.toml` as it is; at apply it replaces the file's value for `[hf] token`. `DELETE` stages the removal of both the file's value and the saved key. `HF_TOKEN` in the environment is never changed; it still stands in when no token is set (S-2.2).
**Inputs.** `GET`. `PUT` with `{"token": "<text>"}`: surrounding spaces, then surrounding `"` and `'` characters, then surrounding spaces again are removed, and what is left must be 1 to 512 characters. `DELETE`.
**Outputs.** `GET`: 200 `{"status", "hint", "source", "stored"}`: `status` and `hint` describe the token in use (S-2.12); `source` is where it comes from (`file`, `environment` or `stored`, S-2.2), or null when there is none; `stored` is the saved key's own status (`set`, `missing` or `reenter`, S-2.14). `PUT` and `DELETE`: S-2.7's answer, 200 `{"staged": [...]}`.
**Errors.** `PUT` with a body that is not JSON, has no text `token`, or is empty or longer than 512 characters once trimmed: 400, type `invalid_request_error`, code `malformed_request`. Staging refused or failed: as S-2.7. Access: this computer only (S-3.4), with the key or the sign-in cookie.
**Related.** S-2.2, S-2.7, S-2.9, S-2.12 to S-2.14, S-2.25, S-3.4.

### S-17.9 Checking a token: `POST /admin/hf/token/validate`

**Status:** built, tested with the fake server only
**What it does.** Says whether Hugging Face accepts a token. Without a token in the request, it checks the Gateway's own token for the owner's page and no token for a program with the key (S-17.5).
**Inputs.** The header `X-Runvil-HF-Token` (S-17.5; empty counts as not sent). No body.
**Outputs.** 200 `{"status", "retry_after_seconds"}`, `status` one of:
- `missing`: no token;
- `valid`: `GET <[hf] base_url>/api/whoami-v2` with `Authorization: Bearer <token>` answered 2xx;
- `invalid`: it answered 401;
- `rate_limited`: it answered 429, or this caller has used up its checks (S-17.10); `retry_after_seconds` is Hugging Face's `Retry-After` read as seconds (at least 1), or null without one;
- `unavailable`: any other answer, no answer within 10 seconds, or no connection.
`retry_after_seconds` is null except with `rate_limited`. Redirects are followed as S-17.4 says.
**Errors.** A bad header: S-17.5's 400. Access: this computer only (S-3.4), with the key or the sign-in cookie.
**Related.** S-3.4, S-17.4, S-17.5, S-17.10.

### S-17.10 What the token check remembers, and its limits

**Status:** built, tested with the fake server only
**What it does.**
- **Answers kept:** per SHA-256 of the token and the Hugging Face address (the token itself is not kept): `valid` and `invalid` for an hour, the others for 15 seconds, or for Hugging Face's `Retry-After` when that is longer. A kept answer is given without using a check. At most 4,096 answers are kept: expired ones are dropped first; when it is still full, the new one is not kept.
- **Limit per caller:** at most 3 checks that reach Hugging Face per caller address in any hour; the fourth answers `rate_limited` with `retry_after_seconds` = the seconds until the oldest of the three is an hour old, plus 1 (at least 1). At most 4,096 caller addresses are tracked; beyond that (after old ones are dropped) a new address gets `rate_limited` with 3600.
- **One check at a time:** while a token is being checked at an address, another request for the same one waits for it (at most 30 seconds, then `unavailable`) and takes its answer.
All of this belongs to the running Gateway and is lost when it stops.
**Inputs.** The check's requests.
**Outputs.** As S-17.9.
**Errors.** None of their own.
**Related.** S-17.9.

### S-17.11 The Hugging Face relay: `GET` and `HEAD /admin/hf/relay/{tag}/{path}`

**Status:** built and tested with a real model
**What it does.** Fetches `<address>/<path>?<query>` from Hugging Face, or from the mirror named in `[hf] base_url`, and streams the answer back, so the Settings page can browse a mirror, and gated or private repos with the owner's token, through the Gateway. `<address>` is the Hugging Face address in use and `<tag>` its tag, both as S-4.15 defines them; `/health` publishes the relay's path only when the address is not Hugging Face's own, but the relay answers the current tag whatever the address.
- **Checks, in order:** the tag must be the current address's tag; then every `/`-separated part of `<path>`, as sent, is percent-decoded and split at `/` again, and a part that is `.` or `..` or holds a `\` is refused. Nothing refused reaches Hugging Face.
- **The request to Hugging Face:** the same method (`HEAD` stays `HEAD`); the address followed by `<path>` exactly as sent (still encoded) and the query exactly as sent; `Accept` as the caller sent it, else `*/*`; no cookies; `User-Agent: runvil-gateway/<version>`; 10 seconds to connect and 30 seconds for each read; `Authorization: Bearer <token>` with the token of S-17.5, when there is one, and only as S-17.4 allows.
**Inputs.** The tag, path and query; `Accept`; `X-Runvil-HF-Token`; the request's credentials.
**Outputs.** S-17.12.
**Errors.** In the error envelope (C-11.1): a tag that is not the current one: 409, type `invalid_request_error`, code `hf_address_changed`, `The Hugging Face address changed. Reload to browse it.`; a bad path part: 400 `malformed_request`, `Invalid path.`; Hugging Face cannot be reached: 502, type `server_error`, code `upstream_connect`, `The Hugging Face address could not be reached (<kind>).`, where `<kind>` is `connect error`, `connect timeout`, `read timeout`, `too many redirects`, `invalid address` or `request error`. A bad token header: S-17.5's 400. Access: this computer only (C-10.4, S-3.4), with the key or the sign-in cookie (S-3.6).
**Related.** C-10.4, C-11.1, S-3.4, S-3.6, S-4.15, S-17.4, S-17.5, S-17.12, S-20.

### S-17.12 The relay's answer

**Status:** built and tested with a real model
**What it does.** Passes Hugging Face's answer on as it comes: its status and body (streamed), including its 4xx and 5xx answers, which are never turned into the Gateway's own errors. Of its headers only `Content-Type`, `ETag`, `Last-Modified`, `Cache-Control`, `X-Repo-Commit`, `X-Linked-Etag`, `X-Linked-Size`, `X-Error-Code`, `X-Error-Message` and `X-Total-Count` are passed on, and `X-Runvil-HF-Upstream: 1` is added, so the page knows the answer is Hugging Face's own (a 401 then concerns the Hugging Face token, not the Gateway's key). A `Link` header is rewritten so that "next page" links come back through the relay: each `<url>` part becomes `<http://<Host><relay path><url's path><?query>>`, where a path inside the address's own path loses that prefix and `<relay path>` is `/admin/hf/relay/<tag>`; parts not inside `<...>` are kept as they are, and the parts are joined with `, `.
**Inputs.** Hugging Face's answer; the request's `Host`.
**Outputs.** The answer above.
**Errors.** None of its own.
**Related.** S-17.11.

### S-17.13 Searching Hugging Face: `GET /admin/hf/search`

**Status:** planned, not yet built
**What it does.** Searches Hugging Face's models for the Settings page (the contract's route, C-8.5): `GET <[hf] base_url>/api/models` with the fields below, the token of S-17.5 (sent as S-17.4 allows), and a 30-second limit for the whole request. Hugging Face's JSON body is passed back unchanged with its status and `Content-Type`; each result keeps Hugging Face's own `gated` and `private` (S-17.15). Nothing is kept.
**Inputs.** Query fields, each at most once; any other field is ignored: `q` (sent as Hugging Face's `search`); `filter` (only `gguf`); `sort` (`downloads`, `trendingScore` or `lastModified`); `direction` (only `-1`); `limit` (a whole number from 1 to 100); `full` (only `true`, which asks for each result's file list); `pipeline_tag` (one of `text-generation`, `feature-extraction`, `sentence-similarity`, `text-classification`, `automatic-speech-recognition`, `text-to-image`, `text-to-speech`).
**Outputs.** Hugging Face's answer.
**Errors.** Before anything is sent, 400 `malformed_request`: a field given twice (`duplicate query field <name>`; `pipeline_tag must appear at most once`), a value outside its set (`unsupported <name> value "<value>"`; `unsupported pipeline_tag "<value>"`), or a bad `limit` (`limit must be an integer from 1 through 100`). Hugging Face refuses: the contract's upstream codes (C-11.2: a 4xx keeps its status as `upstream_client_error`, 429 is `upstream_rate_limited`, a 5xx is 502 `upstream_error`), with up to 2,000 characters of its answer in the message. No answer: 502 `upstream_transport`. A bad token header: S-17.5's 400. Access: this computer only (C-10.4), with the key or the sign-in cookie.
**Related.** C-8.5, C-10.4, C-11.2, S-17.4, S-17.5, S-17.15, S-20.

### S-17.14 A model's page and its model card: `GET /admin/hf/model/{owner}/{name}` and `.../readme`

**Status:** planned, not yet built
**What it does.** The contract's two model routes (C-8.5), for the Settings page:
- `GET /admin/hf/model/{owner}/{name}`: Hugging Face's model page, `GET <[hf] base_url>/api/models/<owner>/<name>?blobs=true` (so its file list carries exact sizes), passed back unchanged with its status and `Content-Type`.
- `GET /admin/hf/model/{owner}/{name}/readme`: the repo's model card, `GET <[hf] base_url>/<owner>/<name>/raw/main/README.md`, answered 200 as `text/markdown; charset=utf-8`, at most 1 MiB (1,048,576 bytes; a longer card is cut there). A repo without a card: 404 with an empty body. The page shows the card only after cleaning it (S-3.14).
Both use the token of S-17.5 (as S-17.4 allows) and a 30-second limit, and keep nothing.
**Inputs.** `owner` and `name`: each not empty, made of letters, digits, `-`, `_` and `.`, and not only dots.
**Outputs.** As above.
**Errors.** A bad `owner` or `name`: 400 `malformed_request`, ``repo `<owner>/<name>` is not an owner/name pair of path-safe segments``. Hugging Face refuses or does not answer: as S-17.13. Access: as S-17.13.
**Related.** C-8.5, C-10.4, S-3.14, S-17.4, S-17.5, S-17.13, S-17.15, S-20.

### S-17.15 Whether a repo is gated or private

**Status:** built and tested with a real model
**What it does.** The Gateway adds no field of its own for this: whether a repo is gated (its licence must be accepted on Hugging Face first) or private is Hugging Face's own `gated` (`false`, `"auto"` or `"manual"`) and `private` in its search results and model pages, which the relay (S-17.11), the search route (S-17.13) and the model route (S-17.14) pass on unchanged; ModelScope's are given in the same fields (S-17.29). The Settings page shows the badges (S-20). Reading a gated repo's files without an accepted licence and a token gets Hugging Face's own refusal, which the relay passes on marked `X-Runvil-HF-Upstream: 1` (S-17.12).
**Inputs.** Hugging Face's answers.
**Outputs.** `gated` and `private` as Hugging Face sends them.
**Errors.** None of its own.
**Related.** S-17.11 to S-17.14, S-17.29, S-20.

### S-17.16 Which files make up each version of a repo

**Status:** built and tested with a real model
**What it does.** Rules on a repo's file list (S-17.3), used by the version list (S-17.17), loads (S-10) and downloads (S-18).
- **Model files:** paths ending `.gguf` (any letter case) none of whose `/`-separated parts is empty, `.` or `..` or holds a `\`, that are not projectors (`mmproj` anywhere in the file name, any letter case), not helper files (S-15.29), and not calibration files (a file name part `imatrix` at the start or end of the name without `.gguf`, unless a quant comes before it, or a name ending `.imatrix`).
- **Versions:** each model file is labelled as S-9.14 says; there is one version per label (letter case ignored), named by the label of the first file listed with it. A label that is not a valid version name (empty, a space at either end, over 512 characters, a control character, or an empty, `.` or `..` part between `/` or `\`), or for which no file is picked below, has no version.
- **A version's files**, for label Q: the candidates are the model files whose full path holds Q as a whole word, letter case ignored: the character before it is the start or one of `-`, `_`, `.`, `/`, and the character after it is the end or one of `-`, `.`, `/` (not `_`). So `Q4_K_M` matches `X-Q4_K_M.gguf` and `Q4_K_M/Big-Q4_K_M-00001-of-00002.gguf`, while `Q4_K` does not match `X-Q4_K_M.gguf`. When a candidate's file name is `<prefix>-00001-of-<NNNNN>.gguf` (five digits), the first such candidate in listing order wins and the version is all its parts, `<prefix>-00001-of-<NNNNN>.gguf` to `<prefix>-<NNNNN>-of-<NNNNN>.gguf`, in the same folder, each of which must be listed. Otherwise the version is the candidate with the shortest path, ties broken alphabetically (so with `X-Q4_K_M.gguf` and `X-UD-Q4_K_M.gguf`, `Q4_K_M` picks the first and `UD-Q4_K_M` the second).
- **The projector** a download brings: the first projector whose file name in lower case holds `-f16.`, else `-bf16.`, else `-f32.`, else the first projector listed. The helper files a download from the download routes brings: S-15.28.
**Inputs.** The file list.
**Outputs.** The versions and their files.
**Errors.** Texts used by loads and downloads: a label with no candidate: `no GGUF file for quant "<Q>". Files in the repo: <the model files' paths, sorted, or none>`; a part of a split version not listed: `split model is missing shard <path>`.
**Related.** S-9.14, S-10, S-15.28, S-15.29, S-17.3, S-17.17, S-18.

### S-17.17 A repo's versions: `GET /admin/hf/model/{owner}/{name}/versions`

**Status:** built and tested with a real model
**What it does.** Lists a repo's GGUF versions (S-17.16) with their sizes and what is already on the computer, without downloading anything, for the Settings page's Discover screen (S-20). The file list (S-17.3) comes from the download source in effect, read with the token of S-17.5 (and S-17.6 when it is refused); no model file is fetched.
**Inputs.** `owner` and `name` in the path; the header `X-Runvil-HF-Token`. Query fields are ignored.
**Outputs.** 200 `{"repo", "versions", "vision", "default_version", "from_disk"}`:
- `repo`: `<owner>/<name>`; `vision`: whether the repo lists a projector; `from_disk`: `false` (S-17.22);
- `default_version`: among the versions whose file is at the repo's top level (all versions when none is), the preferred label of S-9.14; null when there are none;
- `versions`: one row per version, the largest `size_bytes` first (ties in listing order): `file` (the path in the repo of the version's first file), `quant` (its label), `size_bytes` (its files added up), `download_bytes` (what a download fetches: its files, plus the repo's projector when it has one, plus the helper files of S-15.28), and the marks of S-17.19 to S-17.21.
A repo without GGUF files answers 200 with no rows. With these sizes, the cards in `GET /admin/system` (S-12.10) and, for a version on the computer, the estimate of S-12.30, the page draws its "fits on this computer" marks (S-20).
**Errors.** Before anything is sent, 400 `malformed_request`: a repo name that is not valid (each part 1 to 96 characters of letters, digits, `.`, `_` and `-`, starting and ending with a letter, digit or `_`; no `--` or `..`; not ending `.git`): `Invalid repo: '<owner>/<name>'`; a bad token header: S-17.5's. When the file list cannot be read and nothing of the repo is on the computer (S-17.22): Hugging Face's refusal read as Hugging Face's own client reads it: `X-Error-Code` `RepoNotFound`, `RevisionNotFound` or `EntryNotFound`, or a 401 whose `X-Error-Message` is not `Invalid credentials in Authorization header` (Hugging Face's answer for a missing or private repo): 404, code `model_not_found`; `X-Error-Code` `GatedRepo`, or 403: 403, code `model_access_denied`; any other 4xx: that status, code `upstream_client_error`; each with the message `Hugging Face answered <status> for <repo>`. ModelScope's "not on ModelScope": 404 `model_not_found` with S-17.3's message. No answer, or a 5xx: 502, type `server_error`, code `model_lookup_failed`, `Could not list the versions of <repo>: <reason>`. Access: this computer only (C-10.4, S-3.4), with the key or the sign-in cookie.
**Related.** C-10.4, S-3.4, S-9.14, S-12.10, S-12.30, S-15.28, S-17.3, S-17.5, S-17.6, S-17.16, S-17.18 to S-17.22, S-20.

### S-17.18 Copies on the computer that the version list counts

**Status:** built, tested with the fake server only
**What it does.** A listed file has a counted copy when a file of exactly its listed size is at `<model_storage_dir>/<org>/<repo>/<path>` in the program's models folder, or at `models--<org>--<repo>/snapshots/<any snapshot>/<path>` in the Hugging Face cache (read only, never written), and that copy is not known to be another version: when the file list gives a SHA-256 and the copy's identity is a different SHA-256, it does not count. A copy's identity: in the models folder, the SHA-256 that the newest download record (by its file's modification time) listing that path at that size gives (S-18); in the Hugging Face cache, the name of the blob the snapshot file links to, when it is a link and that name is 64 hexadecimal digits; otherwise only its size, and such a copy counts. The models folder is looked at first, then each snapshot. Downloads use the same rule to decide what to fetch (S-18).
**Inputs.** The file list; the models folder; the Hugging Face cache; download records.
**Outputs.** Which files have a counted copy.
**Errors.** None.
**Related.** S-2.16, S-2.17, S-17.17, S-17.19, S-17.21, S-18, S-19.

### S-17.19 Downloaded, partly downloaded, and what is left

**Status:** built, tested with the fake server only
**What it does.** Each row of the version list carries:
- `downloaded`: true when every file of the version, every helper file of S-15.28 and, when the repo lists a projector, any one projector have a counted copy (S-17.18); or else when every file of the version is present by name in one place (the models folder, or one snapshot of the Hugging Face cache), whatever its size, those sizes adding up to at least 99% of the listed total, every such helper file is present by name somewhere, and, when the repo lists a projector, some projector is present by name. A version with a download mark (S-18) is never downloaded. The 99%: **Flag: only source is Studio (for the later legal check)**.
- `partly_downloaded`: true when the version is not downloaded and one of its own files (not a projector or helper shared with other versions) has a counted copy or an unfinished `<file>.part` or `<file>.xet.part` in the models folder, or the version has a download mark (S-18).
- `remaining_bytes`: only for a partly downloaded version, the bytes still to fetch: each file a download would fetch counts 0 when it has a counted copy, its size less the length of its `.part` file when the models folder has one, else its size; the projector counts 0 when any projector of the repo is on the computer. Otherwise null.
- `missing_helper_file` and `missing_helper_bytes`: when the version's files and a projector are on the computer and exactly one helper file of S-15.28 is not, its path in the repo and its size; otherwise null and 0.
**Inputs.** As S-17.18; unfinished files; download marks.
**Outputs.** The four marks.
**Errors.** None.
**Related.** S-15.28, S-17.17, S-17.18, S-17.20, S-18.

### S-17.20 An unfinished download's way of fetching, in the version list

**Status:** built, tested with the fake server only
**What it does.** For a partly downloaded version, `unfinished_transport` is the transport written in its download mark (S-18) when there is one; else `http` when one of its own unfinished files is a `.part` file in the models folder; else `xet` when one is a `.xet.part` file; else null. `resumable` is true only when `unfinished_transport` is `http` and such a `.part` file is there (only a plain download picks up where it stopped, S-18). For any other version they are null and false.
**Inputs.** Unfinished files; download marks.
**Outputs.** `unfinished_transport`, `resumable`.
**Errors.** None.
**Related.** S-17.17, S-17.19, S-18.

### S-17.21 Update available

**Status:** built, tested with the fake server only
**What it does.** `has_update` is true only for a downloaded version one of whose files is listed with a SHA-256 that no copy on the computer has, looking at the version's own files, the projector a download would bring (S-17.16) and the MTP helper files a download brings (S-15.28). For each such file every copy at its path is looked at, in any place and of any size: the file is up to date when a copy's identity (S-17.18) is that SHA-256, or a copy known only by its size has the listed size; otherwise the version has an update. Files listed without a SHA-256 are not looked at. So a file published again with the same size is seen in the models folder (its download record has the old SHA-256) and in a Hugging Face cache that links its blobs, but missed in a cache known only by sizes; one published again with another size is seen while the old copy is within 1% of the new size (beyond that the version no longer counts as downloaded). Updating is downloading the version again (S-18).
**Inputs.** The file list; the copies.
**Outputs.** `has_update`.
**Errors.** None.
**Related.** S-15.28, S-17.16, S-17.18, S-17.19, S-18.

### S-17.22 The version list when Hugging Face cannot be read

**Status:** built, tested with the fake server only
**What it does.** When the file list cannot be read (any refusal or no answer) and the models folder or the Hugging Face cache holds GGUF files of the repo, the answer is built from them instead: one row per label found there whose files are all present, with `size_bytes` and `download_bytes` the sizes on the computer, `downloaded` true, `partly_downloaded` false, `remaining_bytes` null; `vision` from the projectors on the computer; `from_disk` true. A log warning names the repo. When nothing of the repo is on the computer, S-17.17's errors apply.
**Inputs.** The files on the computer.
**Outputs.** The list built from them.
**Errors.** As S-17.17.
**Related.** S-17.17 to S-17.19, S-19.

### S-17.23 Browsing ModelScope through the Gateway: `/admin/modelscope/relay/{path}`

**Status:** built and tested with a real model
**What it does.** Answers ModelScope's models in Hugging Face's API shapes, read only, so the Settings page can search and browse models when ModelScope is the download source (S-17.1). Every method is accepted at `/admin/modelscope/relay` and below; S-17.24 to S-17.29 give what each path answers. Repos are named by their Hugging Face names and read on ModelScope under the names of S-17.3. ModelScope's address is S-17.3's. Requests to ModelScope: at most 8 at once; 10 seconds to connect and 20 seconds in all; `User-Agent: runvil-gateway/<version>`; no token of any kind. Answers kept for the times given below (at most 512 in all; when full, all are dropped) belong to the running Gateway and are lost when it stops.
- **Repo names:** owner and name each 1 to 128 characters of letters, digits, `.`, `_` and `-`, starting with a letter or digit, and no `..` in the name.
- **Writes:** any `POST`, `PUT`, `PATCH` or `DELETE` below the prefix other than S-17.27's path details.
- **The repo's page:** `GET .../relay/<owner>/<name>` answers 307 to `<ModelScope>/models/<name>`.
**Inputs.** The path, query and method.
**Outputs.** As S-17.24 to S-17.29.
**Errors.** Answers in Hugging Face's own error shape, so programs that read Hugging Face's errors read these the same way: `{"error": "<message>"}` with `X-Error-Message`, and `X-Error-Code` where one is named. A request to ModelScope that fails: 502 `ModelScope request failed: <kind>` (logged); an answer other than 200 (404 aside): 502 `ModelScope answered <status>`; JSON that cannot be read: 502 `ModelScope answered with invalid JSON`. A bad repo name: 400 `Invalid repository id.` A write: 403 `Uploading is unavailable while ModelScope is the model source. Switch to Hugging Face in Settings to upload.` Datasets (`.../relay/api/datasets...`): 404 `Not found.`; any other path: 404 `Not Found`. Access: this computer only (S-3.4), with the key or the sign-in cookie (S-3.6); the Gateway's own refusals keep the contract's shapes (C-11.1).
**Related.** C-11.1, S-3.4, S-3.6, S-17.1, S-17.3, S-17.24 to S-17.29.

### S-17.24 A repo's branches and commits on ModelScope

**Status:** built, tested with the fake server only
**What it does.** Rules the other ModelScope paths use.
- **Branches** (kept a minute): `GET <ModelScope>/<name>.git/info/refs?service=git-upload-pack` with `User-Agent: git/2.45.0`, read as git's list of refs.
- **A revision:** 40 hexadecimal digits are used as they are (in lower case); `main`, `master`, `HEAD`, `refs/heads/main`, `refs/heads/master` or empty mean the `HEAD` ref, else `refs/heads/master`; any other name (less a leading `refs/heads/` or `refs/tags/`) means that branch, else that tag.
- **A commit's files** (kept 5 minutes): `GET <ModelScope>/api/v1/models/<name>/repo/files?Revision=<sha>&Recursive=true`; folders (`Type` `tree`) left out; each file's `Size`, `Sha256` and `IsLFS`.
- **`GET .../relay/api/models/<owner>/<name>/auth-check`:** 200 `{}` when ModelScope has the repo (its branches can be read).
**Inputs.** The repo and revision.
**Outputs.** The commit and its files.
**Errors.** Branches: 401, 403 or 404: 404, `X-Error-Code: RepoNotFound`, `<repo> is not on ModelScope. Switch the model source to Hugging Face in Settings to use it.`; another status: 502 `ModelScope refs answered <status>`; no refs: 502 `ModelScope advertised no refs`. No such revision: 404, `X-Error-Code: RevisionNotFound`, `Revision <revision> not found on ModelScope.` A commit's files answering 404: the branches are read (so a missing repo is `RepoNotFound`), then 404 `RevisionNotFound`, `ModelScope's copy of <repo> has no commit <sha>. Switch the model source to Hugging Face in Settings to use this revision.`
**Related.** S-17.23, S-17.26 to S-17.28.

### S-17.25 Searching ModelScope: `GET /admin/modelscope/relay/api/models`

**Status:** built and tested with a real model
**What it does.** Searches ModelScope's models and answers a JSON list of entries in Hugging Face's shape (S-17.29). It asks `GET <ModelScope>/openapi/v1/models?page_number=<p>&page_size=50`, with `search`, `author` and `sort` when given (kept a minute), and takes `data.models`. With `filter` or `pipeline_tag`, only entries whose tags (or library) hold every filter and whose tags (or pipeline tag) hold the pipeline tag are kept, reading up to 4 pages until one has a match. While more pages remain (`p × 50` is below ModelScope's `total_count`), the answer has `Link: <http://<Host>/admin/modelscope/relay/api/models?<the same query with p set to the next page>>; rel="next"`.
**Inputs.** Query: `search`, `author`, `sort` (`downloads`, `likes`, or `lastModified`, sent as ModelScope's `last_modified`; any other value leaves ModelScope's own order), `p` (the page, at least 1; not a number: 1), `filter` (may be repeated) and `pipeline_tag`.
**Outputs.** The list, and `Link` while more pages remain.
**Errors.** As S-17.23.
**Related.** S-17.23, S-17.29.

### S-17.26 A ModelScope model's page

**Status:** built and tested with a real model
**What it does.** `GET /admin/modelscope/relay/api/models/<owner>/<name>` and `.../api/models/<owner>/<name>/revision/<revision>` answer ModelScope's `GET <ModelScope>/openapi/v1/models/<name>` (kept 5 minutes) as one entry in Hugging Face's shape (S-17.29), with `id` the repo asked for. Unless `expand` is given without asking for `sha` or `siblings`, the entry also has `sha` (the revision when it is a full commit, else the commit S-17.24 finds) and `siblings` (the commit's files, S-17.29).
**Inputs.** The repo; the revision (default `main`); `expand`.
**Outputs.** The entry.
**Errors.** ModelScope answers 404 or without `data`: 404, `X-Error-Code: RepoNotFound`, S-17.24's message. Others: S-17.23, S-17.24.
**Related.** S-17.23, S-17.24, S-17.29.

### S-17.27 ModelScope file trees and path details

**Status:** built, tested with the fake server only
**What it does.**
- `GET /admin/modelscope/relay/api/models/<owner>/<name>/tree/<revision>[/<path>]`: the entries directly in `<path>` (the repo's top when left out), or all below it with `recursive` `1` or `true`; folders are worked out from the files' paths; in name order.
- `POST .../api/models/<owner>/<name>/paths-info/<revision>` with the form field `paths` (repeatable, `application/x-www-form-urlencoded`): the tree entries of the paths that are files or folders, each once, in the order asked.
Entries are in S-17.29's tree shape. Only the tree route was tried against the real ModelScope.
**Inputs.** The repo, revision and path; `recursive`; `paths`.
**Outputs.** Lists of tree entries.
**Errors.** A `<path>` that is not a folder: 404, `X-Error-Code: EntryNotFound`, `<path> not found in <repo>.` Others: S-17.23, S-17.24.
**Related.** S-17.23, S-17.24, S-17.29.

### S-17.28 ModelScope files

**Status:** built, tested with the fake server only
**What it does.** `GET` and `HEAD /admin/modelscope/relay/<owner>/<name>/resolve/<revision>/<path>` answer one file of the commit (S-17.24), with the headers `X-Repo-Commit` (as `sha` in S-17.26), `ETag` and `X-Linked-Etag` (`"<sha256>"`), `X-Linked-Size` and `Accept-Ranges: bytes`. A `GET` of a file of at most 16 MiB: the file is fetched from `<ModelScope>/models/<name>/resolve/<sha>/<path>` (redirects followed) and passed on with its `Content-Type` (else `application/octet-stream`). A bigger file, and every `HEAD`: 302 to that address with the same headers, and nothing is fetched. Nothing is written to the computer either way. Only a `HEAD` was tried against the real ModelScope.
**Inputs.** The repo, revision and path.
**Outputs.** The file or the redirect.
**Errors.** A path over 1,024 characters, holding a `\`, an empty, `.` or `..` part, or a control character: 400 `Invalid file path.` A path not among the commit's files: 404, `X-Error-Code: EntryNotFound`. Fetching answers other than 200: 502 `ModelScope answered <status>`. Others: S-17.23, S-17.24.
**Related.** S-17.23, S-17.24, S-17.26.

### S-17.29 ModelScope answers in Hugging Face's shapes, and the relay's root

**Status:** built and tested with a real model
**What it does.**
- **A model entry:** `_id` and `id` (the repo), `author` (the part before `/`), `private`, `gated` (`"manual"` or `false`), `downloads` and `downloadsAllTime`, `likes`, `lastModified` (ModelScope's `last_modified`, else `created_at`, else 1970-01-01), `createdAt`, `tags` (from ModelScope's `library:` tags, with `transformer` read as `transformers`, its `license:` tags whole, its `custom_tag:` values, then its tasks; each once), `modelId`, `pipeline_tag` (the first task: ModelScope's `tasks`, else its `task:` tags), `library_name` (`transformers` when listed, else the first library), `config.model_type` (from a `model_type:` tag), and `gguf` `{"total": <parameters>, "architecture"}` for a GGUF library with a parameter count, else `safetensors` `{"total", "parameters": {"BF16"}}`.
- **A file in `siblings`:** `{"rfilename", "size", "blobId"}`, plus `lfs` `{"sha256", "size", "pointerSize": 134}` for a large file.
- **A tree entry:** `{"type": "file", "oid", "size", "path"}`, plus `lfs` `{"oid", "size", "pointerSize": 134}` for a large file; a folder: `{"type": "directory", "oid": "", "size": 0, "path"}`.
- **The root:** `GET` or `HEAD /admin/modelscope/relay` (or with a trailing `/`) answers 200 with no body when ModelScope answers `GET <ModelScope>/openapi/v1/models?page_size=1` below 500 (kept 30 seconds), else 503 with no body.
These are Hugging Face's public model API shapes ([Hub API](https://huggingface.co/docs/hub/api)).
**Inputs.** ModelScope's answers.
**Outputs.** The shapes above.
**Errors.** None of their own.
**Related.** S-17.15, S-17.23, S-17.25 to S-17.28.

### S-17.30 The Hugging Face address in `/health`

**Status:** planned, not yet built
**What it does.** Beside `hf_relay` (S-4.15), `/health` also reports `hf_base_url`, the Hugging Face address in use, so the Settings page knows which site it is browsing. A caller on another computer is shown Hugging Face's own address instead when the address in use is on this computer or the home network, so it learns nothing of the owner's network.
**Inputs.** `[hf] base_url`; the caller's address.
**Outputs.** `hf_base_url` in `/health`.
**Errors.** None.
**Related.** S-2.25, S-4.15, S-17.11.

### S-17.31 More of the version list

**Status:** planned, not yet built
**What it does.** The version list (S-17.17) can also: answer from the computer only, without asking Hugging Face; prefer the copies already on the computer; list the versions of a folder or file on the computer in place of a repo, saying which of them can be loaded; give versions found in named folders a readable label; give the extra memory some architectures need for their lookup tables, read from the files' headers; and list repos in other formats than GGUF where an engine for them exists (section 22). Where each copy of a version sits can be shown too, as S-3.9 allows.
**Inputs.** Options on the version list.
**Outputs.** The extra answers.
**Errors.** As S-17.17.
**Related.** S-3.9, S-17.17, S-22.

### S-17.32 The version list and chosen download folders

**Status:** planned, not yet built
**What it does.** Following the owner's decisions on download folders (S-18: a folder inside the models folder is accepted and remembered, and each version in a chosen folder has its own subfolder), the version list also counts the copies in every remembered download folder, so a version downloaded there reads as downloaded, partly downloaded or updatable like one in the models folder.
**Inputs.** The remembered download folders.
**Outputs.** The marks of S-17.19 to S-17.21 for those copies.
**Errors.** None of its own.
**Related.** S-17.18 to S-17.21, S-18.

### S-17.33 What "auto" would pick for a download: `GET /admin/download-transport`

**Status:** planned, not yet built
**What it does.** Without `repo`, the route tells the Settings page how downloads would be fetched now: whether plain downloads and Xet are each available, what `[downloads] transport = "auto"` would pick and why, whether unfinished downloads can resume, and whether a speed limit is in force (S-2.24). With `repo` (and `version`) the same route answers for one unfinished download (S-18).
**Inputs.** None.
**Outputs.** The answer above.
**Errors.** Access: this computer only (S-3.4), with the key or the sign-in cookie.
**Related.** S-2.24, S-3.4, S-18.

### S-17.34 A notice when Hugging Face refuses a repo already on the computer

**Status:** planned, not yet built
**What it does.** When Hugging Face refuses a repo (for example after its access was withdrawn) and a load runs the copy already on the computer instead (S-10), the load's `memory_warning` says so: Hugging Face refused the repo, the Gateway is running the copy already downloaded, and it will not receive updates until access is restored. The check that a model would load (S-9.20) gives the same notice, and S-17.7's notice, in its message.
**Inputs.** Hugging Face's refusal; the copy on the computer.
**Outputs.** The notice.
**Errors.** None of its own.
**Related.** S-9.20, S-10, S-17.7.

## 18. Downloads

This section covers fetching a model's files onto the computer: downloads a load starts for a model whose `source` is a Hugging Face model, the download routes the Settings page and programs use, and downloads started by a request naming a model that is not on the computer. It also covers how each file is fetched (plain HTTP with resume, Xet, ModelScope, the speed limit, checksums), which Hugging Face token is used, the free-space check, the projector and helper files a download brings, a folder per download, progress read from the disk, unfinished downloads across a restart, updates, and how downloads feed the contract's progress stream and command queue. Which files make up a version and which copies on the computer count are section 17's (S-17.16, S-17.18); models already on the computer, Remove from disk and "clear" are section 19's.

### S-18.1 Where downloads go, and what they write

**Status:** built and tested with a real model
**What it does.** A download of `org/repo:QUANT` writes each file of the version at `<model_storage_dir>/<org>/<repo>/<path in the repo>` (subfolders kept), in the program's models folder (S-2.16), unless a folder was chosen for it (S-18.22). Beside the files, in `<model_storage_dir>/<org>/<repo>/`, it writes the version's download record `.runvil-<QUANT>.json` (S-18.6) and, when it is cancelled, its mark `.runvil-<QUANT>.cancelled` (S-18.29). An unfinished file is `<path>.part` (plain HTTP, S-18.3) or `<path>.xet.part` (Xet, S-18.10). Files keep their Hugging Face names whatever the source (S-17.1). Folders are created as needed. The Hugging Face cache is read only: copies found there are used where they are (S-17.18) and nothing is ever created, changed or deleted in it; an outdated copy there is passed over and the new file goes into the models folder (S-18.30). Nothing is written in or deleted from other apps' folders (S-2.19), and no download deletes anything outside the models folder (a kept decision, DECISIONS.md). Every request to Hugging Face or ModelScope sends `User-Agent: runvil-gateway/<version>`, allows 15 seconds to connect and 60 seconds for each read, and follows redirects as S-17.4 says.
**Inputs.** The version's files (S-17.16); `[local] model_storage_dir`.
**Outputs.** Files, records and marks in the models folder.
**Errors.** A folder that cannot be created or a file that cannot be renamed fails the download with an error naming the path (`saving <path>: <reason>`).
**Related.** S-2.16, S-2.17, S-2.19, S-17.1, S-17.4, S-17.16, S-17.18, S-18.3, S-18.6, S-18.10, S-18.22, S-18.29, S-18.30.

### S-18.2 A load that downloads its model first

**Status:** built and tested with a real model
**What it does.** A local model's `source` is a GGUF file on this computer, an `https` link with a `sha256` pin (S-18.37), or a Hugging Face model `org/repo:QUANT`. For `org/repo:QUANT`, each load (from a request, a load route or the start-up profile, S-1.2, S-10) first makes sure the version's files are on the computer:
1. The repo's file list is read from the download source in effect (S-17.3) and the version's files, and the projector when the model's projector `source` is `"auto"` (S-14.34), are picked as S-17.16 says.
2. Each file with a counted copy (S-17.18: the models folder first, then the Hugging Face cache) is used where it is; a copy in the Hugging Face cache is passed to the model server as it is, never copied.
3. The other files are downloaded into the models folder (S-18.3 to S-18.12), model files first (every part of a split version), the projector last.
4. The download record is written (S-18.6), any download mark of the version is removed (S-18.29), and the model file is checked for being an adapter (S-15.7). Then the helper files are fetched (S-15.27) and the model server is started with the first file (the first part of a split version) and `--mmproj <projector>` when there is one.
During steps 1 to 3 the model's state is `downloading` (S-10.1), even when nothing needs fetching; `GET /admin/load-progress` (S-10.22) shows `bytes_total` as the sizes of all chosen files and `bytes_loaded` as the bytes already on the computer plus those fetched so far (counted as they arrive, and counted again from a `.part` file at each try). An unload (S-10.9) or the stop sequence cancels the download at once: what was fetched stays in the `.part` file and the next load resumes it (S-18.4). When the file list cannot be read or the version cannot be picked, S-18.7 is tried before the load fails. A load whose version another download is writing: S-18.21.
**Inputs.** `source`; `[local_model.multimodal_projector] source`; the file list; the copies on the computer.
**Outputs.** The files on the computer; the started model server.
**Errors.** `source` that does not have the shape `org/repo:QUANT` when it is not a path or a link: problems of S-2.4, prefixed `local_model "<name>": `. The shape: split at the last `:`; the part before must be exactly two `/`-separated parts and the part after one part; every part not empty, not `.` or `..`, and only ASCII letters, digits, `-`, `_` and `.`. Messages: no `:`: `"<text>" should look like org/repo:QUANT (for example ggml-org/gemma-3-1b-it-GGUF:Q4_K_M)`; a bad repo: `"<text>" is not a Hugging Face repo name (org/repo)`; a bad quant: `"<text>" is not a quant name (for example Q4_K_M)`. A projector `source` of `"auto"` on a repo with no projector: the load fails, `multimodal_projector source is "auto" but the repo has no mmproj file`. Any failure to list, pick or fetch: 502, type `server_error`, code `model_load_failed`, `model "<name>": <the reasons, outermost first>` (S-10.28), the state becomes `failed`, and no model server starts; a refused token: S-17.7. Cancelled: 503 `load_cancelled` (S-10.9).
**Related.** C-11.3, S-1.2, S-2.4, S-10.1, S-10.9, S-10.22, S-10.28, S-14.34, S-15.7, S-15.27, S-17.3, S-17.7, S-17.16, S-17.18, S-18.3 to S-18.7, S-18.21, S-18.29, S-18.37.

### S-18.3 Fetching one file over plain HTTP

**Status:** built and tested with a real model
**What it does.** A file from Hugging Face is fetched with `GET <[hf] base_url>/<org>/<repo>/resolve/main/<path>`, with the token of S-18.13 (sent only as S-17.4 allows). The data is written to `<target>.part`; when the expected length has arrived, the file is checked (S-18.5) and `<target>.part` is renamed to the target's name. Files of one download are fetched one after another. The number of bytes received counts toward the download's progress as they arrive.
**Inputs.** The file's path, size and SHA-256 (S-17.3); the token.
**Outputs.** The finished file.
**Errors.** As S-18.4 and S-18.5.
**Related.** S-17.3, S-17.4, S-18.4, S-18.5, S-18.13.

### S-18.4 Resuming and retrying a plain download

**Status:** built, tested with the fake server only
**What it does.**
- **Resuming:** when `<target>.part` exists, its length is where the download picks up: the request carries `Range: bytes=<length>-`. A `.part` file longer than the expected size is deleted and the file fetched from the start. When the answer is 200 (the range ignored), the `.part` file is emptied and the file fetched from the start. So a download cancelled, cut off by a stop or a crash, or interrupted by a dropped connection continues where it stopped, at the next try, load or download.
- **Retries:** at most 4 tries per file in all, waiting 0.5, 1.0 and 1.5 seconds before the second, third and fourth. Retried: a dropped connection, a body that ended with the wrong length (`download ended early`), and an HTTP error other than 401, 403 and 404. Not retried: 401, 403, 404, a cancel, a failed checksum.
**Inputs.** The `.part` file; the answers.
**Outputs.** The file, resumed where possible.
**Errors.** Every try used: `downloading <path> gave up after 4 tries: <last error>`. 401 or 403 while listing or fetching: S-17.3's refusal text; for a download made with a caller's own token (S-18.13), its advice ends `accept its license on huggingface.co and send a Hugging Face access token in the X-Runvil-HF-Token header` instead. A refused token first goes through S-17.6.
**Related.** S-17.3, S-17.6, S-18.3, S-18.5, S-18.13.

### S-18.5 Checksums

**Status:** built and tested with a real model
**What it does.** A finished file whose file list gave a SHA-256 is read in full and its SHA-256 compared with the listed one, letter case ignored, before it gets its final name; a file listed without one is checked by its length only. A file that fails is never used and the model server is never started with it.
**Inputs.** The finished `.part` (or `.xet.part`) file; the listed SHA-256.
**Outputs.** The file renamed into place, or discarded.
**Errors.** A mismatch: the unfinished file is deleted and the download fails, `<path> failed its checksum (expected sha256 <listed>, got <found>); the download was discarded`. Not retried; the next try starts the file over.
**Related.** S-17.3, S-18.3, S-18.10.

### S-18.6 The download record

**Status:** built and tested with a real model
**What it does.** Once every file of a version is on the computer (downloaded or found), the Gateway writes `<model_storage_dir>/<org>/<repo>/.runvil-<QUANT>.json` (the folder is created when needed, also when every file came from the Hugging Face cache), as indented JSON: `{"model": [{"path", "size", "sha256"}, ...], "mmproj": {"path", "size", "sha256"} or null, "helpers": [...]}`, with each `path` the file's path in the repo, `size` in bytes and `sha256` the listed checksum or null; `helpers` as S-15.27 says. It is rewritten with the new checksums after an update (S-18.30). A failure to write it is ignored. The record tells which copies in the models folder are which version (S-17.18), lets a load work without Hugging Face (S-18.7), and names the projector a version was downloaded with (S-12.31, S-19).
**Inputs.** The version's files.
**Outputs.** The record.
**Errors.** None reported.
**Related.** S-12.31, S-15.27, S-17.18, S-18.7, S-18.30, S-19.

### S-18.7 Loading without Hugging Face

**Status:** built, tested with the fake server only
**What it does.** When a load of `org/repo:QUANT` cannot list the repo or pick the version, for any reason (no answer, a refusal, an unknown quant), the Gateway reads the version's download record (S-18.6). When every file it names has a copy of its recorded size (the models folder first, then the Hugging Face cache), those files are used, a log warning says the load used the files already on the computer, and the load goes on. Otherwise the original error stands.
**Inputs.** The record; the copies.
**Outputs.** The load from the files on the computer.
**Errors.** As S-18.2.
**Related.** S-17.7, S-17.34, S-18.2, S-18.6.

### S-18.8 Downloading from ModelScope

**Status:** built and tested with a real model
**What it does.** When the download source is ModelScope (S-17.1), the file list is ModelScope's (S-17.3) and each file is fetched with `GET <ModelScope>/models/<name>/resolve/master/<path>` (`<ModelScope>` and `<name>` as S-17.3 says), with no token of any kind, the resume, retries, speed limit and checksum of S-18.3 to S-18.5 and S-18.12, and never through Xet. Everything else is as for Hugging Face: the version's files, the copies reused (S-17.18), where the files go (under their Hugging Face names) and the record.
**Inputs.** The source in effect.
**Outputs.** As S-18.2.
**Errors.** A file answered 401, 403, 404 or 500: not retried, `<repo> is not on ModelScope. Switch the model source to Hugging Face in Settings to use it.`; other failures retried as S-18.4.
**Related.** S-17.1, S-17.3, S-17.18, S-18.3 to S-18.6, S-18.12.

### S-18.9 When Xet is used

**Status:** built and tested with a real model
**What it does.** Hugging Face stores many files in its Xet storage, which can be fetched in pieces ([Hugging Face's Xet documentation](https://huggingface.co/docs/xet)). For each file a download must fetch, Xet is tried only when the source is Hugging Face, no speed limit is set (S-18.12; only plain HTTP can be paced), and `[downloads] transport` (S-2.24) is `xet`, or `auto` (the default) while Xet is not switched off (S-18.11). With `http` it is never tried. Xet is tried as S-18.10 says; a file that is not in Xet storage goes over plain HTTP.
**Inputs.** `[downloads] transport`; `[downloads] speed_limit_mbps`; the source.
**Outputs.** Xet or plain HTTP for each file.
**Errors.** None of its own.
**Related.** S-2.24, S-18.10 to S-18.12.

### S-18.10 A Xet transfer

**Status:** built and tested with a real model
**What it does.** Hugging Face's published Xet protocol ([huggingface.co/docs/xet](https://huggingface.co/docs/xet)):
1. `HEAD <[hf] base_url>/<org>/<repo>/resolve/main/<path>`, without following redirects, with the token of S-18.13: an `X-Xet-Hash` header holds the file's Xet hash. Without it, or on 401, 403 or 404, the file goes over plain HTTP.
2. `GET <[hf] base_url>/api/models/<org>/<repo>/xet-read-token/main` with the token: JSON `accessToken`, `exp`, `casUrl`.
3. `GET <casUrl>/v2/reconstructions/<hash>` with `Authorization: Bearer <accessToken>`: `offset_into_first_range`, `terms` (each the `hash` of a xorb, its `unpacked_length` and its `range` of chunk indexes, the end not included) and `xorbs` (for each xorb hash, a list of `{url, ranges: [{chunks: {start, end}, bytes: {start, end}}]}`, chunk ends not included, byte ends included). Each term is matched to the first address of its xorb whose ranges together hold all its chunks.
4. Each address the terms need, in the order first needed, at most 4 at a time: `GET <url>` with `Range: bytes=<s1>-<e1>,<s2>-<e2>,...`. With several ranges, a `multipart/byteranges` answer is split at its boundary; otherwise the body is cut into the ranges' lengths in order.
5. Each range's bytes hold its chunks in order, starting at `chunks.start`. A chunk is: byte 0 the version (must be 0), bytes 1 to 3 the compressed size (little-endian), byte 4 the kind, bytes 5 to 7 the unpacked size (little-endian), then the data. Kind 0: stored as is; 1: an LZ4 frame; 2: an LZ4 frame of byte-grouped data (the unpacked data split into 4 groups, bytes 0, 4, 8, ..., bytes 1, 5, 9, ..., and so on, one after another, the first (length mod 4) groups one byte longer), put back in place.
6. The terms are written in order, each the chunks joined, the first `offset_into_first_range` bytes skipped, to `<target>.xet.part`, always from the start (a Xet transfer never resumes). Up to 8 fetched addresses are kept for terms that use earlier chunks again; one needed again after being let go is fetched again.
7. The file's length must be the listed size and its checksum must pass (S-18.5); then it gets its final name.
Bytes written count toward the progress. Any failure deletes the `.xet.part` file and takes its bytes back out of the progress.
**Inputs.** The file; the token.
**Outputs.** The file rebuilt from its pieces.
**Errors.** Step 2 answering 401, 403 or 404: the download fails, `Hugging Face refused a Xet token for <repo> (<status>)`, with no plain HTTP fallback. A non-success status at step 3 or 4, no bytes for 30 seconds while fetching (`RUNVIL_GATEWAY_TEST_XET_STALL_SECONDS` sets it in tests), a chunk of another version or kind, data shorter than stated, an unpacked size other than stated, a term whose chunks do not add up to its `unpacked_length`, or no address holding a term's chunks: S-18.11.
**Related.** S-17.4, S-18.5, S-18.9, S-18.11, S-18.13.

### S-18.11 Xet failures fall back to plain HTTP

**Status:** built, tested with the fake server only
**What it does.** A Xet transfer that fails for any reason other than a cancel or a refused token is logged and counted, and that file is fetched over plain HTTP (S-18.3, with resume). Two Xet failures in a row, with no Xet success between, switch Xet off for 24 hours under `auto`; a success resets the count. The switch belongs to the running Gateway and is forgotten when it stops. Under `xet`, Xet is tried even while switched off. The 30-second stall, the two failures and the 24 hours: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** Xet failures and successes.
**Outputs.** Plain HTTP for that file; Xet switched off for a while.
**Errors.** A cancel or a refused token: the download fails as for plain HTTP.
**Related.** S-18.3, S-18.9, S-18.10.

### S-18.12 The speed limit

**Status:** built, tested with the fake server only
**What it does.** `[downloads] speed_limit_mbps` (S-2.24) limits each download to the value × 125,000 bytes a second. The limit in effect when a download (or a load that downloads) starts applies to all of its files; running downloads keep theirs. While each try of a file is received, the download pauses whenever more bytes have arrived than the rate allows for the time since that try began; a cancel still works during a pause. A limit makes every file go over plain HTTP (S-18.9). 0 means no limit.
**Inputs.** `[downloads] speed_limit_mbps`.
**Outputs.** Paced downloads.
**Errors.** The setting's checks: S-2.24.
**Related.** S-2.24, S-18.9.

### S-18.13 Which Hugging Face token a download uses

**Status:** planned, not yet built
**What it does.** Programs holding the key never download with the owner's saved token:
- **The download routes** (S-18.15, into the models folder or a chosen folder): S-3.8's rule: the caller's `X-Runvil-HF-Token` header when it sends a non-empty one; else, for a request with the sign-in cookie, the Gateway's own token (`[hf] token`, `HF_TOKEN` or the one saved from the page, S-2.2); else none.
- **A download started by a request** (S-18.31): only the request's own `X-Runvil-HF-Token`; without it, none, also for a request with the sign-in cookie. The Gateway's own token is never used for these downloads.
- **A load's download** (S-18.2): the `X-Runvil-HF-Token` header of the request or load route call that started the load, when it sends a non-empty one (S-10.30 for the load route); otherwise the Gateway's own token for a load started with the sign-in cookie or by the Gateway itself (the start-up profile, the default embedding model), and none for a load started by any other request or load route call (the owner's decision: the saved token is never used for a program holding the key, a deliberate difference from the program this was modeled on).
- **The progress route and the version list:** S-17.5.
The header is checked as S-17.5 says (text of at most 512 characters, surrounding spaces removed), never stored or logged, never passed to a model server, and sent only as S-17.4 allows. No token goes to ModelScope.
**Inputs.** `X-Runvil-HF-Token`; the request's credentials; the Gateway's token.
**Outputs.** The token sent, or none.
**Errors.** A bad header: S-17.5's 400, before anything starts.
**Related.** S-2.2, S-3.8, S-10.30, S-17.4, S-17.5, S-18.2, S-18.15, S-18.31.

### S-18.14 A token Hugging Face refuses during a download

**Status:** built, tested with the fake server only
**What it does.** S-17.6 applies to each load's file list and file downloads (the Xet check included) and to each download from the download routes, which, once Hugging Face has refused the token, never sends it again for the rest of that download and logs the line S-17.6 gives once. What a load or download then shows is S-17.7: a load's notice ends its `memory_warning`, the field S-12.37 names; a download's row shows nothing more. Downloads started by a request do their checks without this retry (S-18.32).
**Inputs.** Hugging Face's refusals.
**Outputs.** As S-17.6 and S-17.7.
**Errors.** As S-17.7.
**Related.** S-12.37, S-17.6, S-17.7, S-18.32.

### S-18.15 Starting a download: `POST /admin/downloads`

**Status:** built and tested with a real model
**What it does.** Starts a download of one version as a job that runs by itself, not tied to a load. In order: the `X-Runvil-HF-Token` header is checked (S-18.13); the body is read; `source` is checked; a load of the same repo in progress is refused (S-18.21); `target_dir` is checked (S-18.22); when a job for the same `source` (letter case ignored) is running, that job is answered and nothing new starts (`mmproj` and `target_dir` ignored). Otherwise a job is created and runs: the file list is read (S-17.3), the files picked (S-17.16, with the projector and helpers of S-18.19), the free space checked (S-18.20), any download mark of the version removed (S-18.29), then the missing files fetched (S-18.3 to S-18.12), with the token of S-18.13. Reachable from this computer only (S-3.4), with the key or the sign-in cookie (S-3.6).
**Inputs.** A JSON object: `source` (required, `org/repo:QUANT`, S-18.2's shape); `mmproj` (`true`, `false` or null; S-18.19); `target_dir` (text, S-18.22). The header `X-Runvil-HF-Token`.
**Outputs.** 202 with the new job (S-18.16), or 200 with the running job of the same `source`.
**Errors.** Body not JSON or not an object, `source` missing or not text: 400 `malformed_request`. A bad `source`: 400 `malformed_request` with S-18.2's message. S-18.21's 409; S-18.22's 400s. A bad token header: S-17.5's 400. A keyless request: 401 (S-3.2); another computer: 403 (S-3.4). Failures while the job runs do not fail this request: the job ends `failed` with the reasons in `error` (Hugging Face's refusals, S-17.3; checksum, S-18.5; free space, S-18.20; folder errors, S-18.22).
**Related.** S-3.2, S-3.4, S-3.6, S-17.3, S-17.5, S-17.16, S-18.2 to S-18.13, S-18.16, S-18.19 to S-18.22, S-18.29.

### S-18.16 The download list: `GET /admin/downloads`

**Status:** built, tested with the fake server only
**What it does.** Lists every running job and the 50 newest finished ones (older finished jobs are forgotten when a new one starts), in the order they were created, then one row for each model whose load is fetching files right now (its state is `downloading` and bytes are still to come). Jobs are numbered from 1 in each run and kept only while the Gateway runs; after a restart the list is empty (S-18.29 for what survives on disk). Reachable as S-18.15.
**Inputs.** None.
**Outputs.** 200 `{"downloads": [<row>, ...]}`, each row:

| Field | Meaning |
|---|---|
| `id` | The job's number; `null` for a load's row |
| `source` | `org/repo:QUANT` (for a load's row, the model's `source`) |
| `status` | `running`, `done`, `failed` or `cancelled` (a load's row: `running`) |
| `error` | The failure's reasons, or `null` |
| `bytes_done` | Bytes on the computer so far, those already there included |
| `bytes_total` | All the job's bytes, set once the file list is read |
| `fraction` | `bytes_done ÷ bytes_total`, at most 1.0; `null` while `bytes_total` is 0 |
| `bytes_per_second` | While running, `bytes_done` ÷ seconds since the job started (a load's row: since its load began fetching), rounded; else 0 |
| `eta_seconds` | `(bytes_total − bytes_done) ÷ bytes_per_second`, rounded, when the speed is above 0 and bytes remain; else `null` |
| `model` | When done, the model it became (S-18.18); a load's row, the model's name; else `null` |
| `started_by` | `download` for a job, `load` for a load's row |

A load's row cannot be cancelled here (its `id` is `null`); unloading the model cancels it (S-10.9). For a request with the key, a `model` that is a location is given as its location code and paths in `error` are replaced (S-3.9, S-3.10).
**Errors.** A keyless request: 401 (S-3.2); another computer: 403 (S-3.4).
**Related.** S-3.2, S-3.4, S-3.9, S-3.10, S-10.9, S-18.15, S-18.18, S-18.29.

### S-18.17 Cancelling a download: `DELETE /admin/downloads/{id}`

**Status:** built, tested with the fake server only
**What it does.** Cancels a running job at once: its unfinished files stay (an HTTP `.part` resumes next time, S-18.4), its mark is written (S-18.29), no model is added, and it ends `cancelled`. A job that has already ended is left as it is and the answer is the same. Reachable as S-18.15.
**Inputs.** The job's number in the path.
**Outputs.** 200 `{"cancelled": true, "id": <n>}`.
**Errors.** No such job: 404, type `invalid_request_error`, code `download_not_found`, `no download <id>`. A keyless request: 401 (S-3.2); another computer: 403 (S-3.4).
**Related.** S-3.2, S-3.4, S-18.4, S-18.15, S-18.29.

### S-18.18 What a finished download becomes

**Status:** built, tested with the fake server only
**What it does.** A job that fetched every file ends `done`, its record written (S-18.6) and its mark removed (S-18.29). A version downloaded into the models folder is then a model found on disk (S-19), named `org/repo:QUANT` (S-9.8), with the projector its record lists, and loads with the context S-11.4 gives models found on disk; nothing is written to `gateway.toml` (S-2.7). The job's `model` is that name, or the name of the `[[local_model]]` entry whose `source` is exactly the job's `source`, when there is one. A version downloaded into a chosen folder: S-18.24.
**Inputs.** The finished job.
**Outputs.** The model, listed in `GET /admin/library` (S-9.7) and loadable.
**Errors.** None of its own.
**Related.** S-2.7, S-9.7, S-9.8, S-11.4, S-18.6, S-18.24, S-18.29, S-19.

### S-18.19 The projector and helper files a download brings

**Status:** built, tested with the fake server only
**What it does.** A download from the download routes brings, beside the version's files:
- **the projector:** with `mmproj` left out or null, the repo's projector whenever it has one, chosen as S-17.16 says; with `true`, the same, and a repo without one fails the job; with `false`, none;
- **helper files:** the MTP head and DFlash helper of S-15.28, recorded as S-15.27 says.
The projector and helpers count in the job's sizes and in the free-space check (S-18.20). A download started by a request brings the projector when the repo has one, and the same helpers (S-18.33).
**Inputs.** `mmproj`; the file list.
**Outputs.** The projector and helpers on the computer and in the record.
**Errors.** `mmproj: true` and no projector: the job fails, `mmproj is true but the repo has no mmproj file`. A helper that cannot be fetched is left out with a log warning (S-15.27).
**Related.** S-15.27, S-15.28, S-17.16, S-18.6, S-18.20, S-18.33.

### S-18.20 Free space before a download

**Status:** built, tested with the fake server only
**What it does.** Before a job from the download routes fetches anything, once the file list is read, the bytes still to fetch are worked out: for each file of the version, its projector (when brought) and its helper files without a counted copy (S-17.18), its size less the length of its `.part` file (which will resume). When the free space on the drive of the folder the files go to (the models folder or the chosen folder, at itself or its nearest existing parent) is less than that, the job ends `failed` before anything is fetched or written. When the file list, the version or the free space cannot be read, the download goes on, so an estimate never blocks a real download. The job's `bytes_total` and `bytes_done` are set at this step. Downloads started by a request make their own check (S-18.32); loads make none (S-18.39).
**Inputs.** The file list; the copies; the free space.
**Outputs.** The job going on, or failed.
**Errors.** `Not enough disk space to download <org/repo>: need about <N> GB free in <folder>, but only <M> GB is available. Free up space and try again.` (GB of 10⁹ bytes, one decimal; `<folder>` the absolute folder, replaced for key holders, S-3.10).
**Related.** S-3.10, S-17.18, S-18.15, S-18.32, S-18.39.

### S-18.21 A download and a load of the same repo

**Status:** built, tested with the fake server only
**What it does.**
- **A download while a load runs:** `POST /admin/downloads` for a repo (any version) one of whose models is loading (fetching files or starting its model server) is refused, after `source` is checked and before a running job is joined.
- **A load while a download runs:** a load of `org/repo:QUANT` while a job is writing that same version, or another version of the repo when this version is not complete on the computer, fails before fetching anything. A version complete on the computer loads while another version of its repo downloads.
**Inputs.** Running loads and jobs.
**Outputs.** The refusals.
**Errors.** The download: 409, type `invalid_request_error`, code `model_load_in_progress`, `A model load for '<org/repo>' is in progress and may be downloading it. Wait for the load to finish (or cancel it), then start the download.` The load: 502 `model_load_failed`, `model "<name>": '<org/repo>' is currently being downloaded by the download manager` (S-10.28).
**Related.** S-10.28, S-18.2, S-18.15, S-18.16.

### S-18.22 Choosing a folder for a download: `target_dir`

**Status:** built, tested with the fake server only
**What it does.** A download from `POST /admin/downloads` may go into a folder the owner names instead of the models folder. `target_dir` not sent, null or only spaces means the models folder. Otherwise, after `source` and S-18.21's check, and before anything is created, written or fetched, the folder is checked in this order:
1. At most 4,096 characters as sent.
2. Surrounding spaces are removed. A path naming another computer or a device (S-2.18) is refused, judged from the text as sent, after a leading `~` is read as the home folder, and after `.` and `..` are worked out. A path inside another app's private folder (S-2.19) is refused, judged from the text and again where it leads once resolved in step 4. A folder that is, or is inside, one of the program's own folders `<home>/.runvil/run`, `<home>/.runvil/logs`, `<home>/.runvil/runtime` or `<cache_dir>/llama.cpp` (S-2.16), as written or as it resolves, is refused.
3. It must be absolute; `.` and `..` are worked out from the text; a drive root or `/` is refused.
4. It is taken as the disk names it (links followed as far as it exists; its parent's real name when only the parent exists). Inside a system folder, or with a part named as a credential or configuration folder (S-2.19): refused.
5. The folder, or the repo's folder in it, inside the Hugging Face cache (S-2.17), or inside that cache's home when the cache's own folder is named `hub`: refused.
6. Its parent must exist.
7. The folder is created when missing (only it, not its parents), and an empty test file `.runvil-write-test-<process id>-<time>` is written in it and removed at once.
8. The models folder itself (the same path, letter case ignored on Windows) means an ordinary download into the models folder. A folder inside the models folder is accepted (S-18.24).
Callers: those of `POST /admin/downloads` (the key or the sign-in cookie, S-18.15). What the download then does there: S-18.23 to S-18.25.
**Inputs.** `target_dir`.
**Outputs.** The folder, checked and created.
**Errors.** Each a 400, type `invalid_request_error`, code `invalid_folder`, with nothing created, written or fetched. Step 1: `` `target_dir` must be at most 4096 characters``. Step 2: `A network or device path can't be a download folder: only folders on this computer's drives may be named (Windows would contact the computer it names).`; `target_dir (<path>) is inside another app's private folder, which the Gateway never reads or writes.`; `The download folder can't be inside the Gateway's own <run, logs, runtime or llama.cpp> folder (<folder>).` Step 3: `The download folder must be an absolute path.`; `The download folder is invalid.`; `Choose a folder inside the filesystem or drive root.` Step 4: `System folders cannot be used for model downloads.`; `Credential or config folders cannot be used for model downloads.` Step 5: `The Hugging Face cache can't be a download folder: the Gateway never writes there.` Step 6: `The parent folder does not exist.` Step 7: `The Gateway does not have permission to write to this folder.`, or `The Gateway cannot use this folder: <the system's reason>`.
**Related.** S-2.16 to S-2.19, S-18.15, S-18.21, S-18.23 to S-18.25.

### S-18.23 Downloading into a chosen folder

**Status:** built, tested with the fake server only
**What it does.** A download into a chosen folder works as any download (S-18.3 to S-18.20), with that folder in place of the models folder: its files, unfinished files, record and mark are written there, laid out as S-18.25 says, and the projector and helper files are included. Only copies already complete in that folder are reused: the models folder and the Hugging Face cache are not looked at. The free-space check reads that folder's drive and names it. A running download of the same `source` is joined, whatever folder each names (S-18.15). A failure, a cancel or a refusal for space leaves the files there; a later download into the same folder resumes them. What the finished download becomes: S-18.24.
**Inputs.** The checked folder (S-18.22).
**Outputs.** The version's files in that folder.
**Errors.** As any download (S-18.15).
**Related.** S-18.3 to S-18.20, S-18.22, S-18.24, S-18.25.

### S-18.24 Chosen folders are remembered, and their models listed

**Status:** planned, not yet built
**What it does.** The owner's decision (item 10, DECISIONS.md): a download folder is accepted, even inside the program's own models folder, and remembered, so the models downloaded there are always listed.
- Each folder a download is started into is remembered in `<home>/.runvil/download-folders.toml`, a list `folders` (each folder once, letter case ignored on Windows; at most 64, the one used longest ago dropped when full). This is the Gateway's own record, not a setting: `gateway.toml` and `[local] scan_dirs` are not changed, so no staged edit is needed (S-2.7).
- The models downloaded into a remembered folder are listed (S-9.7, S-19) whether or not the folder is also a scan folder, each by the full path of its first file (a location, S-9.8), with the projector its record lists; the same files are never listed twice. A folder inside the models folder is listed this way too, although the models folder's own listing does not look that deep.
- The job's `model`, when done, is the name of the model found there (a location code for key holders, S-3.9); when none is found, `null`, and the log says so.
- The version list (S-17.32), progress from the disk (S-18.26), the transport route (S-18.28) and updates (S-18.30) look at remembered folders as well as the models folder and the Hugging Face cache.
- A remembered folder that is gone, or that a check of S-18.22 now refuses, is skipped without being read. When a folder leaves the list, and whether Remove from disk deletes in it, are section 19's.
**Inputs.** The folders downloads went into.
**Outputs.** The remembered list; the models listed.
**Errors.** A failure to write the list is logged; the download goes on.
**Related.** S-2.7, S-3.9, S-9.7, S-9.8, S-17.32, S-18.22, S-18.23, S-18.26, S-18.28, S-18.30, S-19.

### S-18.25 Each version in its own subfolder in a chosen folder

**Status:** planned, not yet built
**What it does.** The owner's decision (item 13, DECISIONS.md): in a chosen download folder, each version of a repo is kept in its own subfolder, one for each published revision of the repo (Hugging Face's commit), under the repo's folder. So an update (S-18.30) puts the new version beside the old one and replaces nothing: no file in a chosen folder is ever replaced or deleted by a download. Files that did not change between the two revisions are not fetched again. Both versions stay on the computer and listed (S-18.24) until the owner removes the older one (section 19). A version's unfinished files, record and mark sit in its own subfolder.
**Inputs.** A download into a chosen folder.
**Outputs.** The new version beside the old one.
**Errors.** As any download.
**Related.** S-17.21, S-18.23, S-18.24, S-18.30, S-19.

### S-18.26 Progress read from the disk: `GET /admin/download-progress`

**Status:** built and tested with a real model
**What it does.** A version's download progress from what is on the computer, whoever downloaded it. The files of the version come from the first of these that works:
1. The file list from the download source in effect (every page; S-17.3), kept 60 seconds per Hugging Face address, repo and token (a failure to read it is kept too): the version's own files (S-17.16), the projector a download brings when the repo has one, and the helper files of S-15.28. The expected total is their sizes added up (`expected_bytes` is not used). A projector counts as done when any projector of the repo is on the computer (S-17.19).
2. The version's download record (S-18.6): its files; the expected total is the larger of their sizes added up and `expected_bytes`.
3. The files on the computer by name: the version's own GGUF files and their unfinished files, plus, when any of those is there, every projector and helper file of the repo on the computer. The expected total is `expected_bytes`; completed bytes are capped at it when it is above 0; `complete` is false.
Completed bytes are the sizes of the files with a counted copy (S-17.18); bytes in progress the lengths of the `.part` and `.xet.part` files of the files not yet complete; downloaded bytes the two added up. `complete` is true when every file is complete (by 1 or 2), a projector is on the computer for a repo that has one, and the version has no download mark (S-18.29).
**Inputs.** Query: `repo` (required, surrounding spaces removed); `version` (optional, likewise; left out or empty: the whole repo, S-18.27); `expected_bytes` (optional whole number, default 0; below 0 counts as 0). The header `X-Runvil-HF-Token` (the token of S-17.5; a refused token: S-17.6).
**Outputs.** 200 `{"downloaded_bytes", "completed_bytes", "complete", "expected_bytes", "fraction", "folder"}`, plus `location_code` for key holders and `version_present` when a version is asked:
- with an expected total of 0: the bytes as read, `complete` false, `expected_bytes` 0, `fraction` 0.0; else with nothing downloaded: zeros, `expected_bytes` the total, `fraction` 0.0; else `fraction` 1.0 when `complete`, otherwise downloaded ÷ expected, at most 0.99, rounded to 3 decimals;
- `folder`: the repo's folder in the models folder when it exists, else the repo's folder in the Hugging Face cache when it exists, as an absolute path for the sign-in cookie; for a request with the key, `""`, with the folder's `location_code` (S-3.9, S-3.11); `null` (and no code) when neither exists;
- `version_present`: whether any of the version's own files is complete or has an unfinished file.
**Errors.** No `repo`: 400 `malformed_request`, `` `repo` is required``. `expected_bytes` not a whole number: 400 `malformed_request`, `` `expected_bytes` must be a whole number``. A bad token header: S-17.5's 400. A repo name that is not valid (S-17.17's rule) or a version name that is not valid (S-17.16): 200 with the empty reading `{"downloaded_bytes": 0, "completed_bytes": 0, "complete": false, "expected_bytes": <expected_bytes>, "fraction": 0.0, "folder": null}`. Access: this computer only (S-3.4), with the key or the sign-in cookie (S-3.6).
**Related.** S-3.4, S-3.6, S-3.9, S-3.11, S-15.28, S-17.3, S-17.5, S-17.6, S-17.16 to S-17.19, S-18.6, S-18.27, S-18.29.

### S-18.27 Progress of a whole repo

**Status:** built, tested with the fake server only
**What it does.** `GET /admin/download-progress` without `version` reads every GGUF file of the repo: completed bytes are the sizes of the repo's GGUF files on the computer (the models folder and the Hugging Face cache, one copy per path); bytes in progress the lengths of the unfinished files in the repo's folder whose finished file is not there; the expected total is `expected_bytes`; `complete` is false; there is no `version_present`. Progress of a full (non-GGUF) download: S-18.43.
**Inputs.** As S-18.26, without `version`.
**Outputs.** As S-18.26.
**Errors.** As S-18.26.
**Related.** S-18.26, S-18.43.

### S-18.28 How an unfinished download would continue: `GET /admin/download-transport?repo=`

**Status:** built and tested with a real model
**What it does.** For one repo, says whether a version (or, without `version`, any file of the repo) has an unfinished download, which way it was being fetched, and whether it would pick up where it stopped. Read from the disk only; nothing is asked of Hugging Face. Without `repo`, the route gives the general answer of S-17.33.
**Inputs.** Query: `repo` (surrounding spaces removed); `version` (optional, likewise; empty means the whole repo). The header `X-Runvil-HF-Token` is checked as S-17.5 says but not used.
**Outputs.** 200 `{"unfinished", "transport", "resumable"}`: `unfinished` true when the version has a download mark (S-18.29) or a `.part` or `.xet.part` file of one of its own files (of any file, for the whole repo) is in the repo's folder; `transport` the mark's transport when there is one, else `http` when one of those files is a `.part` file, else `xet` when one is a `.xet.part` file, else `null`; `resumable` true only when `transport` is `http` and such a `.part` file is there (only a plain download picks up where it stopped, S-18.4).
**Errors.** A repo or version name that is not valid: 200 `{"unfinished": false, "transport": null, "resumable": false}`. A bad token header: S-17.5's 400. Access: this computer only (S-3.4), with the key or the sign-in cookie (S-3.6).
**Related.** S-3.4, S-3.6, S-17.5, S-17.20, S-17.33, S-18.4, S-18.29.

### S-18.29 The download mark: unfinished downloads across a restart

**Status:** built, tested with the fake server only
**What it does.** The download list lives only while the Gateway runs (S-18.16). What survives a restart is on disk: the unfinished files, and a mark beside the version's files, so the version still reads as unfinished and starting it again picks up where it stopped.
- **The file:** `.runvil-<QUANT>.cancelled` in the repo's folder (in the chosen folder for a download into one), JSON `{"format": 1, "repo", "quant", "transport", "cancelled_at"}` (`cancelled_at` in seconds since 1970), written through a temporary file and a rename; a failure to write it is only logged.
- **When:** any mark of the version is removed when a job starts, once its free-space check has passed (S-18.20); nothing is written then. The mark is written when a job ends cancelled: by `DELETE /admin/downloads/{id}` (S-18.17) or the command queue (S-18.36), or because the Gateway is stopping, when every running job is cancelled and given up to 5 seconds to write it (S-1.25). A job that finishes or fails removes it, as does any load or download that makes every file of the version present (S-18.6). A load's own download writes no mark: its `.part` files resume at the next load (S-18.4). After a crash nothing is marked; the `.part` files still make the version read as unfinished (S-17.19).
- **Its transport:** `http` when a `.part` file of the version's own files is in the folder, else `xet` when a `.xet.part` one is, else the transport the rules of S-18.9 would pick now.
- **What it changes** (looked for in the models folder, the version's name in any letter case; a mark that cannot be read still counts, with no transport): the version list (S-17.19, S-17.20), the transport route (S-18.28) and the progress route (`complete` false, so `fraction` at most 0.99; S-18.26).
- **Picking up:** starting the download again (or a load) resumes a plain `.part` file and starts a Xet file over (S-18.4, S-18.10); the mark goes when it finishes.
**Inputs.** Cancels and stops; finished downloads.
**Outputs.** The mark; the version read as unfinished.
**Errors.** None reported.
**Related.** S-1.25, S-17.19, S-17.20, S-18.4, S-18.6, S-18.9, S-18.10, S-18.16, S-18.17, S-18.20, S-18.26, S-18.28, S-18.36.

### S-18.30 Updates fetch only the files that changed

**Status:** built, tested with the fake server only
**What it does.** When Hugging Face publishes a version again, the version list marks it `has_update` (S-17.21). Updating is downloading the version again (`POST /admin/downloads` with the same `source`) or loading it (a load reads the file list each time, S-18.2). Files with a counted copy (S-17.18: a copy known to be another version does not count) are reused; the others are fetched (S-18.3 to S-18.5) and renamed over the older file, only ever in the program's models folder; the record is rewritten with the new checksums (S-18.6). An outdated copy in the Hugging Face cache is passed over: the new file goes into the models folder and the cache is never written. If the model is running from the older file and the system refuses the replacement, the download fails with S-18.1's `saving <path>` error and the older file stays. In a chosen folder nothing is replaced: S-18.25.
**Inputs.** The file list; the copies.
**Outputs.** The changed files fetched; the record rewritten.
**Errors.** As any download.
**Related.** S-17.18, S-17.21, S-18.1 to S-18.6, S-18.25.

### S-18.31 Downloading the model a request names

**Status:** built and tested with a real model
**What it does.** A request may start the download of a model that is not on the computer, so a program can name any GGUF repo. It applies to `POST /v1/chat/completions`, `/v1/completions`, `/v1/embeddings`, `/v1/messages`, `/v1/messages/count_tokens` and `/v1/responses` when all of these hold: the request's `model` (after an alias, S-9.12) matches no model by S-9.10 (a known repo without the named quant counts as no match), so its answer would be 404 `model_not_found` (S-9.15); the request has the key or the sign-in cookie (never a keyless one, S-3.2); `[downloads] on_request` and `[local] load_on_request` (S-2.23, S-2.24) are both `true` (both are `false` by default); and the request has passed its own checks (S-5.1, and the old-style completions' own), so a broken request never starts a download. `/tokenize`, `/detokenize` and the load routes never download.
**Names that can be downloaded** (otherwise the usual answer, and Hugging Face is not asked): the name is split at its last `:` (surrounding spaces removed from it and its parts); a part after it holding `/` or `\` counts as a quant only when the part before is a valid repo, otherwise the whole name is the repo. The repo is `owner/name`, each part 1 to 96 characters of letters, digits, `.`, `_` and `-`, starting and ending with a letter, digit or `_`, with no `--` or `..`, not ending `.git`. A quant, when given, is at most 512 printable characters, with no empty, `.` or `..` part between `/`. A quant that looks like one (S-9.14) names a version; anything else (`latest`, for example) means the preferred version.
Then S-18.32's checks run and S-18.33's download starts.
**Inputs.** The request's `model`; its credentials; the two settings.
**Outputs.** As S-18.32 and S-18.33.
**Errors.** As S-18.32 and S-18.33.
**Related.** S-2.23, S-2.24, S-3.2, S-5.1, S-9.10, S-9.12, S-9.14, S-9.15, S-18.32, S-18.33.

### S-18.32 The checks before a download a request names

**Status:** built, tested with the fake server only
**What it does.** These checks use only the request's own `X-Runvil-HF-Token` (S-18.13) and send each read once (no S-17.6 retry). With ModelScope as the source (S-17.1), check 1's model page and check 2 are skipped, and "not on ModelScope" counts as 404.
- **Remembered misses:** a repo Hugging Face says is not there, or that has no GGUF weights, is remembered for 10 minutes, per repo (lower case), token (the first 16 hexadecimal digits of its SHA-256, or none) and Hugging Face address; at most 256 are kept (all forgotten when full). While remembered, a name without a quant that looks like one gets the usual answer at once.
- **One such download at a time** (kept while the Gateway runs), before anything is asked: the same repo (letter case ignored) as the download in hand: still being checked: 503 `Downloading '<repo>'. Retry shortly. Track it on the Settings page.`; its job running: the same with `'<repo>:<quant>' (<p>% done)` (bytes on the computer ÷ all bytes, rounded; no percentage while the total is not known); its job failed: 502 `model_download_failed`, `Downloading '<the name as requested>' failed: <the job's error>`, said once, after which the next request starts again; done: `(100% done)`; cancelled: no percentage. Another repo: its file list is read (within 8 seconds); when it cannot be read or has no GGUF weights, the usual answer; otherwise 503 `Already downloading '<label>'. Retry '<the name as requested>' once it finishes.` (`<label>`: `<repo>:<quant>`, or `<repo>` while it is still being checked). A failed download stops holding this place against other repos 90 seconds after it failed. None: this repo takes the place and the checks below run; any answer other than "downloading" gives it up.
- **The checks, in order:**
  1. `GET <[hf] base_url>/api/models/<repo>` (8 seconds), then the file list (S-17.3; all its pages within 8 seconds). When the model page's `id` is the repo in another letter case, that spelling is used from then on. A refusal is read as S-17.17 reads one (not found → 404, gated → 403, other 4xx as sent); 401 → the 401 below; 403 → check 2's 403; 404 → remembered, then the usual answer, or, with a quant that looks like one, the 404 below; no answer in time, a 5xx or anything else → 503 `model_lookup_failed`.
  2. When the model page's `gated` is not `false` or missing and `GET <[hf] base_url>/api/models/<repo>/auth-check` (8 seconds) answers 401 or 403: 403. Any other answer leaves it to the download itself.
  3. **Versions** (S-17.16). None: remembered, then the usual answer, or, with a quant that looks like one, the 400 `not_gguf`.
  4. **Code that runs on load:** each of `config.json`, `tokenizer_config.json`, `preprocessor_config.json`, `processor_config.json` and `video_preprocessor_config.json` the repo lists is read (`resolve/main`; at most 4 MiB each, a file declared bigger refused without reading, reading stopped once past 4 MiB; 20 seconds for all). A non-empty `auto_map` object or list at any depth up to 12 (the [Transformers documentation](https://huggingface.co/docs/transformers/custom_models) describes `auto_map` as how a repo names its own code), or a non-empty `model_file` at the top: 403. A file that cannot be read or parsed, or the time running out: the same 403, saying it could not be checked. The list of files and `model_file`: **Flag: only source is Studio (for the later legal check)**.
  5. **The version:** a quant matching a version's label (letter case ignored) is that version; a quant that looks like one and matches none: the 404 below; no quant, or a tag like `latest`: the preferred version (S-9.14).
  6. **Pictures or recordings** in the request (as section 14 finds them) and the repo has no projector: 400.
  7. **Disk:** the bytes of the version's files, its projector (when the repo has one) and its helper files (S-15.28; an MTP head is counted even when the model turns out to carry its own) that have no counted copy (S-17.18), plus 5 GiB, against the free space on the models folder's drive (at its nearest existing folder); when that cannot be read, the download goes ahead. The 5 GiB: **Flag: only source is Studio (for the later legal check)**.
  8. A job for `<repo>:<quant>` already running (letter case ignored), or a model of that name: 503.
**Inputs.** The request; Hugging Face's answers.
**Outputs.** A refusal, or S-18.33's download.
**Errors.** In the error envelope (C-11.1), on the Anthropic routes in Anthropic's shape (S-4.8); the 503s carry `Retry-After: 30`:
- 401, type `authentication_error`, code `model_access_denied`: `Hugging Face rejected the token sent for '<repo>'. Replace the X-Runvil-HF-Token header with a valid token; retrying will not help.`
- 403, type `authentication_error`, code `model_access_denied`: `'<repo>' is gated on Hugging Face. Accept its licence, then retry with your own token in the X-Runvil-HF-Token header: automatic download never uses this server's Hugging Face identity.`
- 404, type `invalid_request_error`, code `model_not_found`: `'<repo>' was not found on Hugging Face, or is not accessible. If it is private, send a token in the X-Runvil-HF-Token header.`; or `'<repo>' has no quant '<quant>'. Available quants: <the labels sorted, the first 8 joined by ", ", then " and <n> more" when there are more>.`
- 400, type `invalid_request_error`, code `not_gguf`: `'<repo>' has no GGUF weights. Automatic download serves GGUF only.`; code `malformed_request`: `'<repo>:<quant>' ships no mmproj companion, so it cannot answer the image or audio input in this request. It was not downloaded.`
- 403, type `authentication_error`, code `custom_code_refused`: `'<repo>' ships custom code that runs on load. Automatic download refuses such repos; download it from the Settings page instead.`, or `'<repo>' could not be checked for custom code. Automatic download refuses such repos; download it from the Settings page instead.`
- 507, type `server_error`, code `insufficient_disk_space`: `'<repo>:<quant>' needs <x> GB plus 5.4 GB headroom, but only <y> GB is free.` (GB of 10⁹ bytes, one decimal).
- 503, type `server_error`, code `model_provisioning`: the "downloading" answers above, and check 8's `'<repo>' is already being downloaded or loaded. Retry shortly.`
- 503, type `server_error`, code `model_lookup_failed`: `Could not reach Hugging Face to look up '<repo>'. Retry shortly.`
- 502, type `server_error`, code `model_download_failed`: as above.
**Related.** C-11.1, S-4.8, S-9.14, S-15.28, S-17.1, S-17.3, S-17.6, S-17.16 to S-17.18, S-18.13, S-18.31, S-18.33.

### S-18.33 The download a request starts, and its answer

**Status:** built and tested with a real model
**What it does.** When the checks pass, a job like one from `POST /admin/downloads` starts (S-18.15): `source` `<repo>:<quant>`, the projector when the repo has one, the helper files of S-15.28, the request's own token only (S-18.13), into the models folder (never the Hugging Face cache); it is listed in `GET /admin/downloads` and can be cancelled there. The request is answered at once: 503, type `server_error`, code `model_provisioning`, `Retry-After: 30`, `Downloading '<repo>:<quant>' (<the size of its files, projector and helpers> GB). Retry shortly. Track it on the Settings page.` Once the job is done, the model is found on disk as `<repo>:<quant>` (S-18.18), so a later request naming it (exactly, or by the forgiving names of S-9.13) loads it (S-10.2) and is answered. The place of S-18.32 is checked every 2 seconds and given up when the job is done or cancelled; a failure is kept, with its error, for the next request naming the repo; after 24 hours it is checked every minute instead. Such a request is never turned into an early stream: a streamed request gets the same status, body and `Retry-After` as a plain one (S-8.2). The request monitor records it (S-21).
**Inputs.** The checked request.
**Outputs.** The job; the 503 answer.
**Errors.** As S-18.32.
**Related.** S-8.2, S-9.13, S-10.2, S-15.28, S-18.13, S-18.15, S-18.18, S-18.32, S-21.

### S-18.34 A model that is still downloading: `model_provisioning`

**Status:** planned, not yet built
**What it does.** A request naming a local model that is `downloading` in a load it does not wait for (S-10.3: a load the start-up profile started, or, with `[local] load_on_request` off, a load route's) is answered at once, as the contract asks for a configured model still being downloaded (C-2.3, C-11.3), before any stream starts and without loading anything: 503 `model_provisioning`, naming the model and its progress, with `Retry-After`, so a program knows to try again (the Harness client reads 503 as "overloaded", C-4.4). `/admin/status` lists the model in `loading_models` meanwhile (S-10.24).
**Inputs.** The request's model; its state.
**Outputs.** The refusal.
**Errors.** 503, type `server_error`, code `model_provisioning`, `Retry-After: 5`, `model is downloading: <name>`, followed by ` (<p>% done)` while its total is known (`<p>` the whole percent, rounded down).
**Related.** C-2.3, C-4.4, C-11.3, S-1.2, S-10.3, S-10.24, S-10.28.

### S-18.35 Downloads in the progress stream

**Status:** planned, not yet built
**What it does.** Downloads feed the contract's progress summary (`{busy, text}`, C-7.4), shown by `GET /admin/status` (`progress`), `GET /admin/progress`, Workshop's status bar and the tray's status line (C-3.9). While a download runs, the summary is busy with the text `Downloading <name>`, or `Downloading <name> <p>%` while its total is known and its fraction below 1, `<p>` the whole percent rounded down; the text changes when `<p>` does. `<name>` is the job's `source` (`org/repo:QUANT`) for a job from the download routes or a request, the model's public name (S-9.9) for a load's download, and the file's name for a pinned link (S-18.37). Several things at once follow S-10.23's rule (the one that started last; idle when the last ends). The text never holds a path, a folder or a key.
**Inputs.** Running downloads and their fractions.
**Outputs.** Progress events (C-7.4).
**Errors.** None.
**Related.** C-3.9, C-7.2, C-7.4, S-9.9, S-10.23, S-18.37.

### S-18.36 The command queue: `POST /admin/queue/cancel` and `POST /admin/queue/cancel-pending`

**Status:** planned, not yet built
**What it does.** The contract's command queue (C-7.2, C-8.5) holds the jobs from the download routes and from requests (S-18.15, S-18.33) and a running apply (S-2.9); loads are not in it (they show in `loading_models`, S-10.24), and replies are stopped only by S-8.19. Jobs run side by side. `queue` in `GET /admin/status` (S-10.24) is `{"active": <the running command that started last, or null>, "pending": [<every other running or waiting command, oldest first>]}`, with `{"name", "started_at"}` for `active` and `{"name", "queued_at"}` for the others, times in seconds since 1970 (`queued_at` the time it was queued or started) and `name` the progress text's name (S-18.35; `applying settings` for an apply). So the command `active` names is the one whose text the progress stream shows.
- `POST /admin/queue/cancel` cancels the `active` command, as `DELETE /admin/downloads/{id}` (S-18.17) or a cancelled apply (S-2.9) would.
- `POST /admin/queue/cancel-pending` with `{"index": <n>}` cancels `pending[n]` (counting from 0).
Both are reachable from any admitted peer with the key or the sign-in cookie (C-8.5, S-3.6), as in the existing Gateway.
**Inputs.** `POST /admin/queue/cancel`: no body. `POST /admin/queue/cancel-pending`: `{"index": <whole number>}`.
**Outputs.** 200 `{"cancelled": <true when a command was cancelled>}`; `false` when there was none at that place.
**Errors.** `cancel-pending` with a body that is not JSON or has no whole-number `index`: 400 `malformed_request`. A keyless request: 401 (S-3.2).
**Related.** C-7.2, C-8.5, S-2.9, S-3.2, S-3.6, S-8.19, S-10.24, S-18.15, S-18.17, S-18.33, S-18.35.

### S-18.37 Files named by an `https` link with a `sha256` pin

**Status:** planned, not yet built
**What it does.** As the existing Gateway's format allows (C-12.3), a `[[local_model]]` `source`, a `[local_model.multimodal_projector] source` (S-14.34) and a `[local_model.speculative] source` (S-15.30) may be an `https://` link, each with a `sha256` key in the same table holding the file's SHA-256 (64 hexadecimal digits, any letter case). On the model's first load the file is downloaded into the models folder, one place per link (two links whose files share a name never collide), with the resume, retries, speed limit, progress and cancel of plain downloads (S-18.3, S-18.4, S-18.12; an unfinished file begun from another link is never resumed), and checked against its pin before it is used (S-18.5). A copy already downloaded is used as long as it matches its pin; one that no longer does is fetched again. No Hugging Face token is sent unless the link is the Hugging Face address (S-17.4). Such files are never fetched through Xet. A `sha256` given with a `source` that is a path is checked before each load.
**Inputs.** `source` and `sha256` in those tables.
**Outputs.** The pinned file on the computer.
**Errors.** Problems of S-2.4, prefixed `local_model "<name>": `: a plain `http://` link, even with a pin: `<link> is plain http; only https links with a sha256 pin may be downloaded`; an `https` link without a pin: `an https source needs a sha256 pin`; a pin that is not 64 hexadecimal digits: `sha256 must be 64 hexadecimal digits`; a pin on an `org/repo:QUANT` source: `sha256 pins a link or a file; an org/repo:QUANT source is checked against Hugging Face's own checksums`. At load: a download that fails or does not match its pin, or a path that does not match: 502 `model_load_failed` (S-10.28) with S-18.4's or S-18.5's reason (`<path> does not match its sha256 pin` for a path).
**Related.** C-12.3, S-2.4, S-10.28, S-14.34, S-15.30, S-17.4, S-18.3 to S-18.5, S-18.12.

### S-18.38 Unfinished downloads listed after a restart

**Status:** planned, not yet built
**What it does.** After a restart, `GET /admin/downloads` also lists one row for each version with a download mark (S-18.29) in the models folder or a remembered download folder (S-18.24), with `status` `unfinished`, `id` `null`, its bytes on the computer and its transport, so the owner sees what was left half done and can start it again (`POST /admin/downloads` with the same `source`, which picks up where it stopped). The row goes when the version is downloaded again or its files are removed.
**Inputs.** The marks on disk.
**Outputs.** The extra rows.
**Errors.** None of its own.
**Related.** S-18.15, S-18.16, S-18.24, S-18.29.

### S-18.39 The free-space check before a load downloads

**Status:** planned, not yet built
**What it does.** Before a load of `org/repo:QUANT` fetches anything, it checks the bytes it must fetch against the free space where they would go, as S-18.20 does for the download routes. When the version does not fit, the load picks the largest smaller version of the repo that does fit and loads that instead, saying so in its `memory_warning` (S-12.37); when no version fits, the load fails before anything is fetched, naming the space needed and the space free.
**Inputs.** The file list; the free space.
**Outputs.** The load, perhaps of a smaller version, with a notice.
**Errors.** No version fits: 507, type `server_error`, code `insufficient_disk_space`, `Not enough disk space to download any version of <org/repo>: need about <N> GB free in <folder>, but only <M> GB is available.`
**Related.** S-12.37, S-18.2, S-18.20.

### S-18.40 More of the download manager

**Status:** planned, not yet built
**What it does.** The download list and routes (S-18.15 to S-18.17) can also say, for each job, which run of the download it is (`attempt`, counting restarts after failures), which way it is fetching now and which it would fall back to (`transport`, `fallback_transport`), and whether a load is waiting for it (`load_waiting`); a job's progress can count only the bytes the job itself fetches, leaving out files shared with other versions that were already on the computer when it started; and a job can be cancelled by its `source` as well as by its number.
**Inputs.** As S-18.15 to S-18.17.
**Outputs.** The extra fields.
**Errors.** As S-18.15 to S-18.17.
**Related.** S-18.15 to S-18.17.

### S-18.41 Checking copies known only by their size

**Status:** planned, not yet built
**What it does.** A copy whose identity is only its size (S-17.18: in a Hugging Face cache without links, as on Windows) is read once to work out its SHA-256, and the result is kept until the file changes, so a version published again with the same size shows `has_update` (S-17.21) and the update fetches it (S-18.30), as already happens for copies whose checksum is known.
**Inputs.** Copies known only by their size.
**Outputs.** Their checksums.
**Errors.** None of its own.
**Related.** S-17.18, S-17.21, S-18.30.

### S-18.42 An unfinished file left by an older version

**Status:** planned, not yet built
**What it does.** When a `.part` file was begun for an older version of a file (its published checksum has changed since), it is dropped before the download resumes, so the new version is fetched from the start at once instead of being resumed, failing its checksum (S-18.5) and starting over at the next try.
**Inputs.** The `.part` file; the listed checksum.
**Outputs.** A clean start for the new version.
**Errors.** None of its own.
**Related.** S-18.4, S-18.5, S-18.30.

### S-18.43 Downloading full models

**Status:** planned, not yet built
**What it does.** For the other engines (section 22), a repo in another format than GGUF can be downloaded whole (all its files, with the resume, checksums, speed limit, folders and tokens of GGUF downloads), and `GET /admin/download-progress` without `version` then gives that whole download's progress.
**Inputs.** A repo.
**Outputs.** The repo's files on the computer.
**Errors.** As S-18.15.
**Related.** S-18.15, S-18.26, S-18.27, S-22.

## 19. Models already on the computer

This section covers the GGUF models the Gateway finds on the computer without being told about them: in its own models folder, in the Hugging Face cache (read only), in other apps' folders (LM Studio, Ollama, Hermes; read only), in scan folders and in remembered download folders. It also covers the folder suggestions and folder browser used to pick scan folders, Remove from disk and its preview, a model's path and "Show in Explorer", and the cache sizes with "clear". The library route that lists every model is S-9.7, the names models get are S-9.8 and S-9.9, which files make up a version and which copies count are S-17.16 and S-17.18, and downloads (including the list of remembered download folders) are section 18's.

### S-19.1 Where the Gateway looks, and in what order

**Status:** built, tested with the fake server only
**What it does.** Beside the `[[local_model]]` entries, the Gateway finds models in these places, looked at in this order: the models folder (`[local] model_storage_dir`, S-19.7, S-19.8), the Hugging Face cache (S-19.6), LM Studio's folders (S-19.10), Ollama's folders (S-19.11), Hermes' folders (S-19.13), the remembered download folders (S-19.19), then the scan folders (S-19.15 to S-19.18). This order is the library's (S-9.7). A place whose text names another computer or a device (S-2.18), or that is, or leads into, another app's private folder (S-2.19), is skipped before any file call. Each list of folders keeps the folders that exist, once each (by the path the disk gives), spelled as listed. A file found a second time (a scan folder that is another app's folder, holds the Hugging Face cache or holds the models folder) is listed only where it was found first; two Ollama tags sharing one file are two models. Everything outside the models folder is only read: nothing there is created, written, renamed or deleted (S-2.16, S-2.17).
**Inputs.** `[local] model_storage_dir`, `[hf] cache_dir`, `[local] scan_dirs`, `--scan-dir`; the remembered download folders (S-18.24); the home folder and the variables named below.
**Outputs.** The models found on disk.
**Errors.** None of its own; a place that cannot be read gives no models (a scan folder reports why, S-19.18).
**Related.** S-2.16 to S-2.19, S-9.7, S-18.24, S-19.6 to S-19.19.

### S-19.2 When the lists follow the disk

**Status:** built, tested with the fake server only
**What it does.** The models found on disk are brought up to date with the disk at start-up (after the `[[local_model]]` entries are read and the `--scan-dir` folders added), at the start of every `GET /admin/library` (S-9.7) and of every `GET /admin/config` (for the scan folders' report, S-19.18), after an apply that changes `[local] model_storage_dir`, `[local] scan_dirs` or `[hf] cache_dir` (S-2.9), and when a download finishes (S-18.18). One update runs at a time. A model found for the first time is added; a model added this way whose file is no longer found is unloaded and removed once it is answering nothing (until then it stays, and a later update removes it). `GET /v1/models` does not look at the disk (S-9.5): it lists the models known at the last update that are ready.
**Inputs.** The disk.
**Outputs.** The models found on disk, added or removed.
**Errors.** None of its own.
**Related.** S-2.9, S-9.5, S-9.7, S-18.18, S-19.18.

### S-19.3 One model per thing

**Status:** built, tested with the fake server only
**What it does.** A model found on disk is not added when: a model of the same name is already known (a `[[local_model]]` entry always wins, then the earlier place in S-19.1's order); a `[[local_model]]` entry already runs the same file (same path; letter case ignored on Windows); or, for a version found by its repo name (`org/repo:QUANT`), a `[[local_model]]` entry's `source` is that same reference (letter case ignored). So no name is ever shared by two models (S-9.8).
**Inputs.** The known models; the models found.
**Outputs.** The models added.
**Errors.** None.
**Related.** S-9.8, S-19.1.

### S-19.4 How a model found on disk loads

**Status:** built and tested with a real model
**What it does.** A model found on disk loads as a `[[local_model]]` whose `source` is its file: from the file where it was found (the Hugging Face cache's own files included, without asking Hugging Face and without fetching anything), with the projector found with it (S-14), and with a context of 8,192 tokens (S-11.4). An Ollama tag loads through links (S-19.12). Load settings and sampling defaults saved for it on the Settings page are staged as a new `[[local_model]]` entry (S-2.7). A GGUF file found on disk that is itself an adapter is listed but refused when loaded (S-15.7).
**Inputs.** The model found.
**Outputs.** A running model.
**Errors.** As any load (S-10.28).
**Related.** S-2.7, S-10, S-11.4, S-14, S-15.7, S-19.12.

### S-19.5 Hidden models

**Status:** built, tested with the fake server only
**What it does.** Helper models that other features download are left out of everything found on disk (the models folder, the Hugging Face cache, other apps' folders, remembered download folders and scan folders); `[[local_model]]` entries are never hidden. A found model is hidden when its name, its repo (for a version found by repo), its file's path or its snapshot folder matches:
- **a hidden repo**, compared whole and ignoring letter case, for values shaped `owner/name` (a letter or digit first, then letters, digits, `_`, `.`, `-`): `ggml-org/models` (llama.cpp's test models, https://huggingface.co/ggml-org/models); the embedding model in use (S-15.36, its name without `:QUANT`) and its GGUF repo; `audio-cpp/audio.cpp-GGUF`; the built-in default embedding model's repos and the speech-recognition repos listed in REQUIREMENTS.md; and these 30 repos: `convaiinnovations/laya`, `Cloudflare/clef-flash`, `Cloudflare/clef`, `mlx-community/clef-omni-8bit`, `ggml-org/Kev-0.8B-GGUF`, `ggml-org/Kev-4B-GGUF`, `ggml-org/Kev-9B-GGUF`, `ggml-org/lev-GGUF`, `ggml-org/Bespoke-Nimble-9B-v3-GGUF`, `ggml-org/OpenJev-GGUF`, `ggml-org/Laya-GGUF`, `ggml-org/Julia-1-GGUF`, `LiquidAI/d1-omni-600M-GGUF`, `LiquidAI/d1-2B-GGUF`, `LiquidAI/d1-Omni-2B-GGUF`, `LiquidAI/d1-3B-GGUF`, `nativ-community/decider-2b`, `ggml-org/Clef-Flash-GGUF`, `ggml-org/Clef-GGUF`, `SupersonicLabs/Julia-1`, `interfaze-ai/lev`, `jaredpalmer/kev-0.8b`, `jaredpalmer/kev-4b`, `jaredpalmer/kev-9b`, `bespokelabs/Bespoke-Nimble-9B-v3`, `openjev/openjev-MLX`, `LiquidAI/d1-omni-600M-MLX-8bit`, `LiquidAI/d1-2B-MLX-8bit`, `LiquidAI/d1-Omni-2B-MLX-8bit`, `LiquidAI/d1-3B-MLX-8bit`;
- **for any other value** (a path; `\` read as `/`, letter case ignored): its last part is `stories260k.gguf` (llama.cpp's tiny test model, from https://huggingface.co/karpathy/tinyllamas); its last part is `bge-small-en-v1.5` or starts with it followed by `-`, `_` or `.`; one of its parts is `models--<owner>--<name>` of a hidden repo, or two parts in a row are a hidden repo's owner and name; or the file's own folder, or the `snapshots/*` folders of a cache repo, hold a `config.json` (at most 4 MiB read) whose `model_type` is `whisper` or whose `architectures` include `WhisperForConditionalGeneration` (Transformers' names, https://huggingface.co/docs/transformers/model_doc/whisper).
Which repos and names are hidden: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** The models found; `[local] embedding_model`.
**Outputs.** Hidden models left out.
**Errors.** None.
**Related.** S-15.36, S-19.1.

### S-19.6 Models in the Hugging Face cache (read only)

**Status:** built and tested with a real model
**What it does.** Every GGUF model in the Hugging Face cache the Gateway is set to (S-2.17; only that folder) is listed and loads from the cache's own files. Nothing in the cache is ever created, written, renamed or deleted, and Hugging Face is never asked.
- **Repos:** each entry of the cache folder, in name order (at most 2,000 looked at), that is a folder named `models--<rest>` where `<rest>`, with each `--` read as `/`, is a valid repo name (S-17.17's rule). Other entries (`datasets--...`, files) are skipped.
- **Snapshot:** the folder in `<repo folder>/snapshots` modified last (on a tie, the greater path). A repo without one is skipped. Only its files are used; older snapshots are not listed.
- **Versions:** the `.gguf` files under the snapshot, at any depth, labelled into versions with their files by S-17.16's rules (projectors, helper files and calibration files are not model files). A version whose files are not all there (a missing part of a split model) is left out.
- **Each version is a model** named `<org>/<repo>:<label>` (the repo as the folder spells it, S-9.8); its file is the version's first file in the snapshot; its projector, when the snapshot holds one, is chosen by S-17.16's projector rule.
A change of `[hf] cache_dir` takes effect at the next update (S-19.2). A cache refused by S-2.18 or S-2.19 is never read.
**Inputs.** The Hugging Face cache.
**Outputs.** The versions found there.
**Errors.** None of its own.
**Related.** S-2.17, S-9.8, S-17.16, S-17.17, S-19.2, S-19.14.

### S-19.7 Downloaded models in the models folder

**Status:** planned, not yet built
**What it does.** A version downloaded into the models folder (S-18.1) is found there, not saved in `gateway.toml` (S-18.18): each download record `<model_storage_dir>/<org>/<repo>/.runvil-<QUANT>.json` (S-18.6) whose files all have a copy (in the models folder, or in the Hugging Face cache as S-17.18 finds them) is a model named `<org>/<repo>:<QUANT>`, with the projector the record lists. In an `<org>/<repo>` folder, GGUF files no record lists are labelled into versions as S-17.16 says, and each version whose files are all there is a model too, with S-17.16's projector, so a download whose record could not be written is still listed. A version with a download mark (S-18.29) is not listed.
**Inputs.** The models folder's `<org>/<repo>` folders and records.
**Outputs.** The downloaded versions, listed with `added_by` `download` (S-19.14).
**Errors.** None of its own.
**Related.** S-17.16, S-17.18, S-18.1, S-18.6, S-18.18, S-18.29, S-19.14.

### S-19.8 Files put into the models folder by hand

**Status:** built, tested with the fake server only
**What it does.** The GGUF files directly in the models folder and those directly in each folder directly inside it (not deeper, so the downloads in `<org>/<repo>/` are not among them) are found, entries in name order, at most 2,000 counted together, with S-19.9's rules for each folder. Each is a model named by its file's full path (a location, S-9.8; public name S-9.9).
**Inputs.** The models folder.
**Outputs.** The files found.
**Errors.** None of its own.
**Related.** S-9.8, S-9.9, S-19.9, S-19.14.

### S-19.9 GGUF files in a folder

**Status:** built, tested with the fake server only
**What it does.** Rules for the GGUF files found in one folder of the models folder (S-19.8), a scan folder (S-19.17) or LM Studio's folders (S-19.10): entries in name order; files whose name ends `.gguf` (any letter case) count; files whose name starts with `mmproj` (any letter case) are projectors, the others models; a model whose name holds `-of-` counts only when it holds `-00001-of-` (the first part of a split model, which names it); when the folder holds exactly one model and some projectors, that model gets the first projector whose name holds `-f16.`, else `-bf16.`, else `-f32.` (any letter case), else the first in name order; with several models, none gets a projector. At most 200 models per scan folder.
**Inputs.** A folder's entries.
**Outputs.** Models with their projectors.
**Errors.** None.
**Related.** S-19.8, S-19.10, S-19.17.

### S-19.10 LM Studio's models (read only)

**Status:** built, tested with the fake server only
**What it does.** LM Studio's folders are: the `downloadsFolder` text in `~/.lmstudio/settings.json` (read with or without a byte-order mark; a missing or unreadable file, or a value that is not text, is ignored), `~/.lmstudio/models` and `~/.cache/lm-studio/models`. In each, the GGUF files directly in it, directly in each folder in it, and directly in each folder inside those (LM Studio's `publisher/model` layout) are found, at most 2,000 entries looked at, with S-19.9's rules for each folder. Each is a model named by its file's full path (S-9.8). Sources: LM Studio's default models folder `~/.lmstudio/models` and its `publisher/model` layout (https://lmstudio.ai/docs/app/basics/download-model); the older `~/.cache/lm-studio/models` and the `downloadsFolder` setting: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** The home folder; LM Studio's settings file.
**Outputs.** LM Studio's models.
**Errors.** None of its own.
**Related.** S-9.8, S-9.23, S-19.9, S-19.14.

### S-19.11 Ollama's models (read only)

**Status:** built, tested with the fake server only
**What it does.** Ollama's folders are `OLLAMA_MODELS` (when set and not empty), `~/.ollama/models`, `/usr/share/ollama/.ollama/models` and `/var/lib/ollama/.ollama/models`. In each that has a `manifests` folder, every file under `manifests` (any depth, name order; folders reached through a link or junction are not entered) is read as the manifest of `<host>/<namespace...>/<repo>/<tag>` (at least three parts). The repo is: for host `registry.ollama.ai` with namespace `library`, the rest (`tiny`); for `registry.ollama.ai` otherwise, namespace and name; for another host, the host too (`hf.co/org/repo`).
- **Skipped:** not JSON (a byte-order mark is allowed) or not an object; `config` present but not an object; a config file that exists but is not a JSON object; `layers` not a list; a layer whose `mediaType` is not one of `application/vnd.ollama.image.` followed by `model`, `projector`, `license`, `template`, `params`, `system`, `messages`, `prompt`, `draft` or `embed`; a model or projector layer whose file is missing; no model layer. A layer's file is `<folder>/blobs/<algorithm>-<value>` for a digest `<algorithm>:<value>`, its name only letters, digits, `.`, `_`, `+`, `-`.
- **Each tag is a model** named `ollama/<repo>:<tag>` (S-9.8); its file is the model layer's file and its projector the projector layer's file, both read where they are (sizes, estimates).
Sources: Ollama's model folders and `OLLAMA_MODELS` (https://github.com/ollama/ollama/blob/main/docs/faq.md, "Where are models stored?"); the manifest, layer and blob layout and media types (Ollama's own code, https://github.com/ollama/ollama, `server/images.go`). `/var/lib/ollama/.ollama/models`: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** `OLLAMA_MODELS`; the home folder.
**Outputs.** Ollama's tags.
**Errors.** None of its own.
**Related.** S-9.8, S-19.12, S-19.14.

### S-19.12 Running an Ollama model through links

**Status:** built, tested with the fake server only
**What it does.** Before the model server starts for an Ollama tag, links named `<repo with each / as ->-<tag>.gguf` (and `...-mmproj.gguf` for the projector) are made in a folder of the Gateway's own under `<home>/.runvil/runtime` (its name and layout are the builder's choice, as long as links for different Ollama folders or different tags never collide), never in Ollama's folder and never as a copy: a symbolic link, else a hard link (same drive). A link is never seen half-made; an existing link that is already the same file as the blob is kept (a hard link included); when the tag has no projector, an older projector link of that tag is removed (only the link). The model server is started with the links. Old links are not cleaned up otherwise ("clear" can empty them, S-19.38).
**Inputs.** The tag's files.
**Outputs.** The links; the model server started with them.
**Errors.** When no link can be made, the load fails, 502 `model_load_failed` (S-10.28), with `Invalid Ollama manifest: could not materialize model blob` (or `... projector blob`, or `... link directory is unavailable`).
**Related.** S-10.28, S-19.11, S-19.38.

### S-19.13 Hermes' models (read only)

**Status:** built, tested with the fake server only
**What it does.** Hermes' own home is, on Windows, `%LOCALAPPDATA%\hermes` (else `~/AppData/Local/hermes`), elsewhere `~/.hermes`. Its root is that home when `HERMES_HOME` is unset, empty or inside that home; the folder above `profiles` when `HERMES_HOME` is `.../profiles/<name>`; else `HERMES_HOME` itself. Its folders are `<root>/models` and `<home>/models`. In each, its own `*.gguf` files (not deeper), in name order, that are not projectors (`mmproj` in the name), helper files (S-15.29) or calibration files (S-17.16); a split model once, as its first part, and only when every part is there. Each is a model named by its file's full path (S-9.8). Hermes' folders and variable: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** `HERMES_HOME`, `LOCALAPPDATA`; the home folder.
**Outputs.** Hermes' models.
**Errors.** None of its own.
**Related.** S-9.8, S-15.29, S-17.16, S-19.14.

### S-19.14 Library rows of models found on disk

**Status:** built, tested with the fake server only
**What it does.** The fields of `GET /admin/library` (S-9.7) for each kind of model found on disk:

| Found in | `added_by` | `location` | `removable` | `title` | `author` | `quant` |
|---|---|---|---|---|---|---|
| A download in the models folder (S-19.7) | `download` | `gateway`, or `hf_cache` when a file is in the cache | true for `gateway` | The repo's name | Its owner | The label |
| A file in the models folder (S-19.8) | `models_folder` | `gateway` | false (S-19.43) | The file's name without `.gguf` | `local file` | `GGUF` |
| The Hugging Face cache (S-19.6) | `hf_cache` | `hf_cache` | false | The repo's name | Its owner | The label |
| LM Studio (S-19.10) | `lmstudio` | `path` | false | The file's name without `.gguf` | `local file` | `GGUF` |
| Ollama (S-19.11) | `ollama` | `path` | false | `<repo>:<tag>` | `ollama` | The config file's `file_type`, else `GGUF` |
| Hermes (S-19.13) | `hermes` | `path` | false | The file's name without `.gguf` and without a split suffix | `local file` | `GGUF` |
| A remembered download folder (S-19.19) | `download_folder` | `path` | false | The repo's name | Its owner | The label |
| A scan folder (S-19.17) | `scan_folder` | `path` | false | The file's name without `.gguf` | `local file` | `GGUF` |

`files` lists the model's files and projector as found (an Ollama tag's blob files), `""` each for a request with the key (S-3.9); `repo` is `org/repo:QUANT` for a download, else `null`.
**Inputs.** The models found.
**Outputs.** Their rows.
**Errors.** None.
**Related.** S-3.9, S-9.7, S-19.6 to S-19.19, S-19.24.

### S-19.15 Scan folders: `[local] scan_dirs` and `--scan-dir`

**Status:** planned, not yet built
**What it does.** Scan folders are extra folders the owner chooses, whose models are listed and loadable and never deleted. They are `[local] scan_dirs` (S-2.23): each item a folder (its subfolders not searched) or `{ path = "<folder>", subfolders = true }`. The Settings page adds, changes and removes them by staging an edit and applying it (S-2.7, S-2.9); there is no separate scan-folder route. A folder given with `--scan-dir` counts for that run only and is never written to `gateway.toml` (S-1.5, S-2.2). At apply, a new folder's models are found (S-19.2); a removed folder's models are unloaded once answering nothing and leave the lists; its files are never touched. A folder that later goes missing (an unplugged drive) stays in the list and reports `missing` (S-19.18).
**Inputs.** `[local] scan_dirs`; `--scan-dir`.
**Outputs.** The scan folders in effect.
**Errors.** A folder that fails a check: S-19.16.
**Related.** S-1.5, S-2.2, S-2.7, S-2.9, S-2.23, S-19.2, S-19.16 to S-19.18.

### S-19.16 Checking a scan folder

**Status:** built, tested with the fake server only
**What it does.** A scan folder's text is checked in this order, each failure with the message shown:
1. Surrounding spaces removed; empty: `Path cannot be empty`.
2. Another computer or a device (S-2.18), judged from the text before any file call: `A network or device path can't be a scan folder: only folders on this computer's drives may be named (Windows would contact the computer it names).`
3. Another app's private folder (S-2.19), from the text and again where the folder leads once resolved: S-2.19's message.
4. A leading `~`, alone or followed by `/` or `\`, is the home folder.
5. Resolved to a full path, following links (on Windows without a `\\?\` prefix). Not found: `Path does not exist`.
6. Not a folder: `Path must be a directory, not a file`.
7. A bare drive or `/`: `The filesystem root cannot be registered`.
8. A part named as a credential or configuration folder (S-2.19): `Credential or configuration directories are not allowed`.
9. Equal to or inside a system folder (S-2.19): `Path under <folder> is not allowed`.
10. Its entries cannot be listed: `Path is not readable`.
Steps 1 to 4, 7 and 8 apply to every folder, at start-up and in every staged edit; steps 5, 6, 9 and 10 only to a folder a staged edit adds or changes (compared with `gateway.toml` on disk) and to `--scan-dir` folders, so a saved folder that is missing now is kept and reported (S-19.18). A folder already in the list (letter case ignored on Windows) is not added twice.
**Inputs.** A folder's text.
**Outputs.** The folder, or a refusal.
**Errors.** In a staged edit: 422 `config_write_rejected` with `local.scan_dirs (<folder>): <message>` among its problems (S-2.7). In `gateway.toml` at start-up: an invalid configuration (S-2.4). For `--scan-dir`: the folder is skipped with a warning (S-1.5).
**Related.** S-1.5, S-2.4, S-2.7, S-2.18, S-2.19.

### S-19.17 What a scan folder holds

**Status:** built, tested with the fake server only
**What it does.** In each scan folder, looked at in this order, each file found once, at most 200 models per folder:
1. **Hugging Face caches inside it** (the folder itself, and its `hub` folder), read as S-19.6 reads the cache, each version named **by the full path of its first file** (a location, S-9.8; public name `org/repo`, S-9.9), also checked against hidden models by its repo and snapshot (S-19.5);
2. **the Gateway's download records** in each `<org>/<repo>` folder two levels down (with or without `subfolders`): each record whose files are all there at their recorded sizes is a model with the record's projector, named by its first file's full path, and its files are left out of the next steps;
3. **the GGUF walk:** the folder's files, and with `subfolders` every folder below it, at most 2,000 entries looked at, with S-19.9's rules for each folder; files and folders inside the models folder are skipped;
4. **LM Studio's layout:** GGUF files one and two folders down, as S-19.10, also when `subfolders` is off;
5. **an Ollama layout** in it, as S-19.11 (named `ollama/<repo>:<tag>`, loaded through links, S-19.12).
The walk never enters another app's private folder (S-2.19), the program's own folder of links to Ollama's files (S-19.12), or another app's link folder named in REQUIREMENTS.md.
**Inputs.** The scan folder and its `subfolders` setting.
**Outputs.** The scan folder's models (`added_by` `scan_folder`, S-19.14).
**Errors.** None of its own (S-19.18 reports what could not be read).
**Related.** S-2.19, S-9.8, S-9.9, S-19.5, S-19.6, S-19.9 to S-19.12, S-19.14.

### S-19.18 A scan folder's status and models

**Status:** built, tested with the fake server only
**What it does.** `GET /admin/config` (S-2.6) reports each scan folder in effect under `settings["local.scan_dirs"]`, beside `value`, as `folders`: one row per folder, `{"path", "subfolders", "source", "status", "models"}`. `path` is the folder as written (it is in `config` anyway, which every admitted caller reads as it is, S-3.9); `source` is `file` or `command_line` (S-1.5); `models` the names of the scan-folder models whose file is inside the folder (an Ollama tag by its blob), given as the library gives them (location codes for a request with the key, S-3.9, S-3.11). `status` is worked out each time by opening the folder and then its folders, depth first, two levels down (a `snapshots` folder one level more, a `hub` folder at the top as deep again), at most 64 opens, never opening another app's private folder:
- `ok`: everything opened (also when the 64 opens ran out first);
- otherwise the first refusal: `missing` (gone; on Windows the system errors 2, 3, 15, 20, 21, 53, 55, 67, 161, 206 and 267), `permission_denied` (5, 65 or 1314, or access denied elsewhere) or `unreadable` (any other error);
- but `partial` when the refusal was inside the folder and models were found in it.
A folder that vanishes during the walk is passed over.
**Inputs.** The scan folders in effect.
**Outputs.** The report.
**Errors.** None of its own.
**Related.** S-1.5, S-2.6, S-3.9, S-3.11, S-19.17.

### S-19.19 Models in remembered download folders

**Status:** planned, not yet built
**What it does.** The owner's decisions (items 10 and 13, DECISIONS.md): each folder a download went into is remembered (S-18.24), and its models are always listed, whether or not it is also a scan folder, and also when it sits inside the models folder. In each remembered folder, the versions downloaded there (each in its own revision subfolder, S-18.25, so an older and a newer version of one file can both be listed) are found by their download records, each whose files are all there being a model named by the full path of its first file (a location, S-9.8), with the projector its record lists, `added_by` `download_folder` (S-19.14). Their files are left out of every later place, so a remembered folder that is also a scan folder lists them once. A remembered folder that is gone, or that a check of S-18.22 now refuses, is skipped without being read and stays remembered; a folder leaves the list only as S-18.24 says. Their files are never deleted by the Gateway (S-19.26).
**Inputs.** The remembered folders (S-18.24).
**Outputs.** Their models.
**Errors.** None of its own.
**Related.** S-9.8, S-18.22, S-18.24, S-18.25, S-19.14, S-19.26.

### S-19.20 Suggested folders: `GET /admin/folders/suggested`

**Status:** built, tested with the fake server only
**What it does.** Suggests folders other apps keep models in, for the Settings page's scan-folder chips (S-20).
**Inputs.** None.
**Outputs.** 200 `{"folders": [<path>, ...]}`: LM Studio's folders (S-19.10), then `OLLAMA_MODELS`, `~/.ollama/models`, `/usr/share/ollama/.ollama/models` and `/var/lib/ollama/.ollama/models` (not Hermes'), each as the disk names it and once, when it is a folder that can be listed and holds a downloaded model: an Ollama layout (`manifests` and `blobs`) with a manifest naming a model layer whose file is there; or, breadth first (folders whose name starts with `.` skipped, at most 4,000 entries looked at), a `.gguf` file that is not a calibration file (S-17.16), a `.safetensors` file, or a weights `.bin` file (named `pytorch_model*`, `model*`, `adapter_model*` or `consolidated*`). Places refused by S-2.18 or S-2.19 are never suggested. Paths are shown to every caller this route admits.
**Errors.** Access: this computer only (S-3.4), with the key or the sign-in cookie (S-3.6).
**Related.** S-2.18, S-2.19, S-3.4, S-3.6, S-19.10, S-19.11, S-20.

### S-19.21 The folder browser: `GET /admin/folders`

**Status:** built, tested with the fake server only
**What it does.** Lists a folder's subfolders so the owner can pick a scan folder by browsing instead of typing its path, inside allowed places only. **Allowed places** (as the disk names them, those that are folders): the home folder; Windows' drive roots that answer within 2 seconds (all probed at once); the Hugging Face cache in use and `~/.cache/huggingface/hub`; the scan folders; and the well-known folders: LM Studio's, Ollama's and Hermes' folders (S-19.10, S-19.11, S-19.13), `~/.cache/huggingface/hub`, `~/models` and `~/Models`. Another app's private folder is never one. A bare `/` allows only itself.
**Inputs.** `path` (optional; empty means the home folder; `~` and `~/...` the home folder; a relative path is taken from the Gateway's working folder; `.` and `..` are worked out from the text); `show_hidden` (`true` or `1`, `false` or `0`, any letter case; default false).
**Outputs.** As S-19.23.
**Errors.** As S-19.22. Access: this computer only (S-3.4), with the key or the sign-in cookie (S-3.6).
**Related.** S-3.4, S-3.6, S-19.10, S-19.11, S-19.13, S-19.22, S-19.23.

### S-19.22 The folder browser's checks

**Status:** built, tested with the fake server only
**What it does.** The `path` is checked in this order:
1. Another computer or a device (S-2.18), as given or worked out: 403, `A network or device path can't be browsed: only folders on this computer's drives may be (Windows would contact the computer it names).`
2. Another app's private folder (S-2.19), from the text: 403, S-2.19's message.
3. It does not exist: 403 with step 5's message when it is not inside an allowed place, else 404 `Path does not exist: <name>`.
4. Where it really leads (links followed) is another app's private folder: step 2's 403.
5. Not inside an allowed place: 403, `Path is not in the browseable allowlist. Add it as a scan folder first, or pick a folder under your home folder.`
6. A part named as a credential or configuration folder (S-2.19): 403, `Credential or configuration directories are not browseable.`
7. Inside a system folder (S-2.19): 403, `System directories are not browseable.`
8. Not a folder: 400, `Not a directory: <name>`.
9. It cannot be listed: 403 `Permission denied reading <name>`, or 500 `Could not read <name>`.
`show_hidden` that is not one of its words: 400.
**Inputs.** As S-19.21.
**Outputs.** A refusal, or S-19.23's answer.
**Errors.** 403: type `authentication_error`, code `folder_not_browsable`. 404: type `invalid_request_error`, code `folder_not_found`. 400: type `invalid_request_error`, code `invalid_folder` (step 8) or `malformed_request` (`show_hidden`). 500: type `server_error`, code `folder_read_error`.
**Related.** S-2.18, S-2.19, S-19.21, S-19.23.

### S-19.23 The folder browser's answer

**Status:** built, tested with the fake server only
**What it does.** 200 `{"current", "parent", "entries", "suggestions", "truncated", "model_files_here"}`:
- `current`: the folder, as the disk names it;
- `entries`: its subfolders (links followed), at most 2,000 entries looked at (`truncated` true when there were more), each `{"name", "has_models", "hidden"}`. For each entry the name filters run first: hidden names (starting with `.`) only with `show_hidden`; never a credential or configuration folder name, another app's private folder, or a link or junction whose stored target (read, not followed; `\??\` and `\\?\` local forms read as local paths) names another computer, a device or another app's private folder, or cannot be read; only then is the entry asked whether it is a folder, and one leading into a system folder is left out. `has_models`: the name starts with `models--`, or among its first 64 entries is a `.gguf` or `.safetensors` file, a `config.json` or `adapter_config.json`, or a `models--...` folder, or a folder for which one of those holds among its own first 64 entries. Sorted: folders with models, then plain, then hidden; by name, letter case ignored;
- `parent`: the folder above, when it is inside an allowed place; else null (also at a drive's top);
- `suggestions`: the home folder, the drive roots, `~/.cache/huggingface/hub`, the scan folders and the well-known folders (S-19.21), as the disk names them, folders only, not system folders, each once;
- `model_files_here`: the `.gguf` and `.safetensors` files among the folder's first 200 entries.
Paths are shown to every caller this route admits.
**Inputs.** The checked folder (S-19.22).
**Outputs.** The answer above.
**Errors.** As S-19.22.
**Related.** S-2.18, S-2.19, S-19.21, S-19.22.

### S-19.24 Remove from disk: `POST /admin/library/remove`

**Status:** built, tested with the fake server only
**What it does.** Unloads a model and deletes its files, only inside the program's own models folder, for the Settings page's Remove from disk button (which asks for confirmation first, S-20). Steps: the model is unloaded (not forced); the targets are its files and its download record (when there is one); for each target that still exists, its resolved path is checked again to be inside the resolved models folder, its size is added, and it is deleted, with its `<file>.part` when present (errors on that ignored); a target that another listed model also uses (compared where it really leads) is kept and not counted (S-19.25). Empty folders are left. A model with a `[[local_model]]` entry stays listed, now `downloaded: false`; a model found on disk leaves the list at the next update (S-19.2).
**Inputs.** `{"model": "<name>"}`.
**Outputs.** 200 `{"removed": "<name>", "freed_bytes": <n>}`.
**Errors.**
- Body not JSON, not an object, or no text `model`: 400 `malformed_request`.
- No such model: 404 `model_not_found`, `The model '<name>' does not exist.`
- Nothing on disk: 409 `not_on_disk`, `'<name>' has no files on disk`.
- Not removable (S-19.26), each 409 `not_removable`, nothing deleted: a file named by a `[[local_model]]` path: `'<name>' was not removed: it is a file you set in gateway.toml; the Gateway does not delete it`; in the Hugging Face cache: `'<name>' was not removed: it is stored in the Hugging Face cache, outside the Gateway's models folder; it is not removed here`; a file put into the models folder by hand: `'<name>' was not removed: it is a file put into the models folder by hand; the Gateway does not delete it` (until S-19.43); another app's: `'<name>' was not removed: it belongs to <LM Studio|Ollama|Hermes>; the Gateway never deletes another app's files`; a scan folder's or a remembered download folder's: `'<name>' was not removed: it is in a folder you chose; the Gateway does not delete files there`; the models folder missing: `the models folder does not exist`; a target resolving outside the models folder: `<path> is outside the models folder` (earlier targets may already be deleted).
- The model is answering: 409 `model_busy`, nothing deleted (S-10.28).
- A deletion fails: 500, type `server_error`, code `model_remove_error`, `could not delete <path>: <reason>`.
Every type is `invalid_request_error` unless given. Access: this computer only (S-3.4), with the key or the sign-in cookie (S-3.6).
**Related.** S-3.4, S-3.6, S-10.28, S-19.2, S-19.25, S-19.26, S-19.43, S-20.

### S-19.25 Remove from disk keeps shared files

**Status:** built, tested with the fake server only
**What it does.** A file that another listed model also uses (compared where each really leads) is neither deleted nor counted in `freed_bytes`; the last model using it deletes it. So removing one version of a repo whose projector another version uses frees only that version's own files and record, and the preview (S-19.28) promises the same.
**Inputs.** The other listed models' files.
**Outputs.** Shared files kept.
**Errors.** None.
**Related.** S-19.24, S-19.28.

### S-19.26 What is never deleted

**Status:** built, tested with the fake server only
**What it does.** A kept decision (DECISIONS.md): the Gateway deletes models only inside its own models folder. It never deletes from the Hugging Face cache, other apps' folders (LM Studio, Ollama, Hermes), scan folders, remembered download folders (also one that sits inside the models folder), or a file a `[[local_model]]` entry names by its path. Remove from disk refuses those (S-19.24), the preview counts them as 0 (S-19.28), and "clear" never empties them (S-19.38). An Ollama link the Gateway made in its own folder is only a link: removing it never touches Ollama's file.
**Inputs.** None.
**Outputs.** None of its own.
**Errors.** As S-19.24.
**Related.** S-2.16, S-2.17, S-19.12, S-19.24, S-19.28, S-19.38.

### S-19.27 Unused companion files: `GET /admin/orphans`

**Status:** built, tested with the fake server only
**What it does.** Answers the existing Gateway's route (C-8.5) with the unused companion files a "free up space" screen would offer. Companion files are the shared parts of image and video models, which the Gateway does not list, so the list is always empty and nothing is ever removed.
**Inputs.** None.
**Outputs.** 200 `{"orphans": [], "total_bytes": 0}`.
**Errors.** Access: this computer only (C-10.4, S-3.4), with the key or the sign-in cookie (S-3.6).
**Related.** C-8.5, C-10.4, S-3.4, S-3.6.

### S-19.28 What Remove from disk would free: `POST /admin/library/remove-preview`

**Status:** built, tested with the fake server only
**What it does.** Says, before the owner confirms, how many bytes Remove from disk would free for a repo or one of its versions. Nothing is deleted. The models counted are the listed models whose repo (the `org/repo` of a `[[local_model]]` `source` or of a download, or of a version found in the Hugging Face cache) equals `repo`, letter case ignored, and, with `version`, whose quant label equals it, letter case ignored. For each such model that Remove from disk would delete (`removable`, S-19.14), its files and its download record count, each once (where it really leads, inside the models folder) and only when no other listed model uses it (S-19.25). Every other model counts 0 (S-19.26).
**Inputs.** `{"repo": "<org>/<repo>", "version": "<label>"}`; `version` optional, and blank after trimming means the whole repo.
**Outputs.** 200 `{"repo": <as sent>, "version": <trimmed, or null>, "freed_bytes": <n>}`; 0 when no model matches.
**Errors.** 400 `malformed_request`: the body is not JSON or has no text `repo`; `repo` not a valid repo name (`name` or `owner/name`, each part as S-17.17's rule): `Invalid repo: '<repo>'`; `version` not a valid version name (1 to 512 characters, no control character, no surrounding spaces, no empty, `.` or `..` part between `/`): `Invalid version: '<version>'`. Access: this computer only (S-3.4), with the key or the sign-in cookie (S-3.6).
**Related.** S-3.4, S-3.6, S-17.17, S-19.14, S-19.24 to S-19.26.

### S-19.29 A repo's or version's place

**Status:** built, tested with the fake server only
**What it does.** Used by S-19.30 and S-19.31. `model` is `<org>/<repo>` (the repo) or `<org>/<repo>:<label>` (one version), the repo checked as S-19.28 checks it.
- When neither `<model_storage_dir>/<org>/<repo>` nor the Hugging Face cache's `models--<org>--<repo>` folder exists: not found.
- With a version: the version's first file (the first part of a split model), found without asking Hugging Face, as a load finds it (its download record, else matching names; the models folder first, then the cache, S-17.18); none: not found.
- Without: `<model_storage_dir>/<org>/<repo>` when it is a folder; else the cache's newest snapshot of the repo (S-19.6); else the cache's repo folder.
- A place that is, or leads into, another app's private folder (S-2.19) is refused.
**Inputs.** `model`.
**Outputs.** The place, and whether it is a folder.
**Errors.** As S-19.30 and S-19.31 give them.
**Related.** S-2.19, S-17.18, S-19.6, S-19.28, S-19.30, S-19.31.

### S-19.30 A model's path: `GET /admin/model-path?model=`

**Status:** built, tested with the fake server only
**What it does.** Gives where a repo or version sits on the computer (S-19.29). The path is given to every caller this route admits (S-3.9).
**Inputs.** `model`: `<org>/<repo>` or `<org>/<repo>:<label>`.
**Outputs.** 200 `{"path": "<the place, as found>", "folder": <true when it is a folder>}`.
**Errors.** `model` missing or not a valid repo or version: 400 `malformed_request` (`Invalid repo: '<repo>'`, `Invalid version: '<version>'`). Not found: 404 `model_not_found`, `Model not found on the computer` or `Version <label> not found on the computer for <org>/<repo>`. Another app's private folder: 403, type `authentication_error`, code `not_revealable`, S-2.19's message. Access: this computer only (S-3.4), with the key or the sign-in cookie (S-3.6).
**Related.** S-2.19, S-3.4, S-3.6, S-3.9, S-19.29.

### S-19.31 "Show in Explorer": `POST /admin/reveal`

**Status:** built, tested with the fake server only
**What it does.** Opens the computer's file manager at a model's file (selected) or folder (S-19.32), for the Settings page's "Show in Explorer" button. It answers the existing Gateway's route (C-8.5). The body takes one of two forms:
- **By repo:** `{"model": "<org>/<repo>"}` or `{"model": "<org>/<repo>:<label>"}`: the place of S-19.29.
- **By file:** `{"path": "<file>", "model": "<name>"}` (`model` optional): a listed model outside the Hugging Face cache (a `[[local_model]]` file, a file in the models folder, a scan folder, a remembered download folder, LM Studio, Ollama, Hermes), named by the path it runs from. Checks in order: `path` blank: refused; another computer or a device (S-2.18): refused; another app's private folder (S-2.19), from the text: refused; then the listed models (not those found in the Hugging Face cache) whose file, compared where it really leads when it exists (else made absolute; letter case ignored on Windows), equals `path`, and whose name equals `model` when it is sent: more than one (Ollama tags sharing a file): refused; none: not found; the file really leads into another app's private folder: refused; the file is gone: not found.
Nothing is written or deleted. Paths are shown to every caller this route admits (S-3.9).
**Inputs.** The body above.
**Outputs.** 200 `{"path": "<the place opened>"}`.
**Errors.** Body not JSON, or neither `path` nor `model` given: 400 `malformed_request`, `path or model is required`. A bad repo or version: as S-19.30. Several models share the file: 400 `malformed_request`, `Several models share this path; pass its model`. Another computer: 403, type `authentication_error`, code `not_revealable`, `A network or device path can't be opened: only files on this computer's drives may be (Windows would contact the computer it names).` Another app's private folder: the same status and code with S-2.19's message. Not found: 404 `reveal_path_not_found`, `Model not found on the computer`. The file manager cannot be started: 500 `reveal_error`, `Failed to open file manager`. Access: this computer only (C-10.4, S-3.4), with the key or the sign-in cookie (S-3.6).
**Related.** C-8.5, C-10.4, C-11.2, S-2.18, S-2.19, S-3.4, S-3.6, S-3.9, S-19.29, S-19.32.

### S-19.32 How the file manager is opened

**Status:** built, untested
**What it does.** The file manager is started and not waited for. Windows: a file with `explorer /select,"<file>"` (the folder above when the name holds `"`), a folder with `explorer <folder>`. macOS: `open -R <file>`, `open <folder>`. Elsewhere: `xdg-open` on the file's folder, or on the folder (S-19.47 plans selecting the file). Tests replace the file manager with a stand-in program and never open a window (REQUIREMENTS.md).
**Inputs.** The place.
**Outputs.** A file manager window.
**Errors.** It cannot be started: S-19.31's 500.
**Related.** S-19.31, S-19.47.

### S-19.33 The caches listed

**Status:** built, tested with the fake server only
**What it does.** The cache sizes list (S-19.36) shows other programs' caches, the Hugging Face caches and the program's own folders (S-19.34), measured read only. "The usual cache folder for `<name>`" is, on Windows, `%LOCALAPPDATA%\<name>\Cache` (`LOCALAPPDATA`, else `<home>\AppData\Local`); on macOS `<home>/Library/Caches/<name>`; elsewhere `$XDG_CACHE_HOME/<name>` (else `<home>/.cache/<name>`). A variable counts when it is set and not blank. In order, each row's `key`, `group` and folders:

| `key` | `group` | Folders | Source |
|---|---|---|---|
| `uv` | `packages` | `UV_CACHE_DIR`, else the usual folder for `uv` | https://docs.astral.sh/uv/concepts/cache/ |
| `pip` | `packages` | `PIP_CACHE_DIR`, else the usual folder for `pip` | https://pip.pypa.io/en/stable/topics/caching/ |
| `npm` | `packages` | `<base>/_cacache` and `<base>/_npx`; `<base>` is `npm_config_cache`, else `NPM_CONFIG_CACHE`, else on Windows `<LOCALAPPDATA>\npm-cache`, else `<home>/.npm` | https://docs.npmjs.com/cli/configuring-npm/folders |
| `bun` | `packages` | `BUN_INSTALL_CACHE_DIR`, else `<home>/.bun/install/cache` | https://bun.sh/docs/install/cache |
| `torch_inductor` | `compile` | `TORCHINDUCTOR_CACHE_DIR`, else `<temporary folder>/torchinductor_<user>` (`USERNAME`, else `USER`, else `unknown_user`; `\ / : * ? " < > \|` made `_`) | PyTorch's Inductor settings (https://pytorch.org/docs/stable/torch.compiler_troubleshooting.html) |
| `torch_extensions` | `compile` | `TORCH_EXTENSIONS_DIR`, else on Windows `<LOCALAPPDATA>\torch_extensions\torch_extensions\Cache`, else the usual folder for `torch_extensions` | https://pytorch.org/docs/stable/cpp_extension.html |
| `triton` | `compile` | `TRITON_CACHE_DIR`, else `<home>/.triton/cache` | Triton's own code (https://github.com/triton-lang/triton) |
| `cuda` | `compile` | `CUDA_CACHE_PATH`, else on Windows `<APPDATA or <home>\AppData\Roaming>\NVIDIA\ComputeCache`, on macOS `<home>/Library/Application Support/NVIDIA/ComputeCache`, else `<home>/.nv/ComputeCache` | https://docs.nvidia.com/cuda/cuda-c-programming-guide/ (CUDA environment variables) |
| `numba` | `compile` | `NUMBA_CACHE_DIR`, else the usual folder for `numba` | https://numba.readthedocs.io/en/stable/reference/envvars.html |
| `matplotlib` | `compile` | `MPLCONFIGDIR`, else on Windows `<home>\.matplotlib` when it exists, else `<LOCALAPPDATA>\matplotlib` (when that variable is set) or `<home>\.matplotlib`; on macOS `<home>/.matplotlib`; else `<XDG cache>/matplotlib`. Where the folder also holds settings (a set `MPLCONFIGDIR`, Windows, macOS) only entries named `fontlist-*.json`, `tex.cache` and `ttfcache` count | https://matplotlib.org/stable/install/environment_variables_faq.html |
| `vllm` | `compile` | `VLLM_CACHE_ROOT`, else `<XDG cache>/vllm` | https://docs.vllm.ai/en/latest/configuration/env_vars.html |
| `hf_xet` | `models` | The Hugging Face cache's Xet folder (S-2.17's `xet_dir`) | https://huggingface.co/docs/huggingface_hub/package_reference/environment_variables |
| `hf_assets` | `models` | `HF_ASSETS_CACHE`, else `<HF_HOME or <XDG cache>/huggingface>/assets` | As above |
| `hf_datasets` | `models` | `HF_DATASETS_CACHE`, else `.../datasets` as for assets | https://huggingface.co/docs/datasets/cache |
| `hf_hub` | `models` | The Hugging Face cache (S-2.17) | As `hf_xet` |
| `gateway_models`, `gateway_runtime`, `gateway_llama_cpp`, `gateway_logs` | `gateway` | S-19.34 | |

`hf_datasets`, `hf_hub` and `gateway_models` are `opt_in`: never part of a "clear everything" choice, only cleared when named (and the Hugging Face rows never are, S-19.38). A folder that is, or is inside, another app's private folder (S-2.19), as written or where it leads, is left out of every row. Other programs' caches are listed so the owner sees their sizes; the Gateway never clears them (S-19.38). Which caches are listed and the Windows folders for `torch_extensions` and `matplotlib`: **Flag: only source is Studio (for the later legal check)**.
**Inputs.** The variables above; the home folder; the computer's temporary folder.
**Outputs.** The rows and their folders.
**Errors.** None of its own.
**Related.** S-2.17, S-2.19, S-19.34 to S-19.38.

### S-19.34 The program's own folders in the list, and which are caches

**Status:** planned, not yet built
**What it does.** The owner's decision (item 12, DECISIONS.md): "clear" empties the program's own caches as the program this was modeled on does, never other programs' caches, the Hugging Face cache or other apps' folders. The program's own rows, group `gateway`:

| `key` | Folder (S-2.16) | A cache? | `opt_in` |
|---|---|---|---|
| `gateway_runtime` | `<home>/.runvil/runtime`: processor-only copies of the model server (S-1.16), links to other apps' model files (S-19.12), saved conversations (S-10.18) | Yes: it is remade when needed | false |
| `gateway_models` | `<model_storage_dir>`: downloaded models | Yes, only when named: downloaded models, cleared only when the owner ticks them | true |
| `gateway_llama_cpp` | `<cache_dir>/llama.cpp`: the llama.cpp install | No: listed for its size, never cleared | true |
| `gateway_logs` | `<home>/.runvil/logs` | No: listed for its size, never cleared | true |

The settings (`gateway.toml` and its companions, `secret.key`, the remembered lists), the logs and the llama.cpp install are never cleared. `clearable` (S-19.36) is true for `gateway_runtime` and `gateway_models` only, and `clear_size_bytes` and `clear_entry_count` say what a clear would remove now (what S-19.38 skips left out).
**Inputs.** The program's folders.
**Outputs.** The four rows.
**Errors.** None of its own.
**Related.** S-1.16, S-2.16, S-10.18, S-19.12, S-19.33, S-19.36, S-19.38.

### S-19.35 Measuring, read only

**Status:** built, tested with the fake server only
**What it does.** A row's `paths` are its folders that are folders now, each once (by where they really lead), in order. Before a folder is measured it must pass these checks, the first failure's message becoming the row's `blocked_reason` and the folder being neither measured nor cleared: absolute (`Cache root is not an absolute path: <p>`); not a link or junction (`Cache root is a symlink: <p>`); resolvable (`Cache root cannot be resolved: <p>`); at least two folders deep (`Cache root is too close to the filesystem root: <p>`); a folder (`Cache root is not a directory: <p>`); not a protected place (`Refusing to delete a protected location: <p>`) and not holding one (`Refusing to empty <p>: it contains the protected location <q>`); not inside one of the program's folders (`Refusing to empty <p>: it sits inside the protected folder <q>`); not holding another opt-in or pattern-limited row's folder (`Refusing to empty <p>: it holds the opt-in cache <q>, which is only ever cleared when it is asked for by name`, or `... the matplotlib cache`). Protected places: the home folder, `<home>/.runvil` and the program's folders (S-2.16), every known Hugging Face home and its `token`, `HF_HOME` and its `token`, and `HF_TOKEN_PATH`. The program's own rows are checked only against the home folder and the known Hugging Face homes. So a cache variable set to the home folder never has the home folder walked.
- **A walk:** every file below the folder, links and junctions not followed, other apps' private folders never entered; `entry_count` is the number of entries directly in the folder (that match the row's patterns). On Linux and macOS a file with several hard links counts once all of them were seen, and in the Hugging Face rows each file counts once; on Windows every file counts.
- **Hugging Face rows** measure `measured_paths`: the row's folder plus the same folder in every known Hugging Face home (for `hf_hub`, every known hub folder: the cache in use, each earlier location of S-2.17, and `<known home>/hub`), each existing, passing the checks, and none inside another (the outer one kept). Known homes: the cache's home (S-2.17), each earlier location's home (the folder above it when it is named `hub`), and `<home>/.cache/huggingface`, each once (letter case ignored on Windows). `system_disk_bytes`: the bytes of those on the drive the system runs from (Windows: `%SystemDrive%`; elsewhere the device of `/`). Other rows: `measured_paths` is `paths` and `system_disk_bytes` is null.
- Sizes are kept a minute per row and set of places, then measured again when asked.
**Inputs.** The rows' folders.
**Outputs.** Sizes and entry counts.
**Errors.** None of their own; a failed check is the row's `blocked_reason`.
**Related.** S-2.16, S-2.17, S-2.19, S-19.33, S-19.36.

### S-19.36 Cache sizes: `GET /admin/caches`

**Status:** built, tested with the fake server only
**What it does.** Lists the caches of S-19.33 and S-19.34 with their sizes, for the Settings page.
**Inputs.** `refresh` (optional; `1`, `true`, `yes`, `on`, `t` or `y`, any letter case, measures every row again; `0`, `false`, `no`, `off`, `f`, `n` or absent does not).
**Outputs.** 200 `{"caches": [<row>, ...], "total_bytes", "clearable_bytes", "free_bytes", "total_disk_bytes", "refreshing": false}`. Each row: `key`, `group`, `opt_in`, `paths`, `measured_paths`, `size_bytes`, `entry_count`, `system_disk_bytes`, `present` (any `paths` or `measured_paths`), `clearable`, `clear_size_bytes`, `clear_entry_count`, `blocked_reason`. `clearable` is false, and `clear_size_bytes` and `clear_entry_count` 0, for every row except the program's own caches (S-19.34); `blocked_reason` is a failed check (S-19.35), else for the four Hugging Face rows `The Gateway never deletes from the Hugging Face cache.`, for other programs' rows `This cache belongs to another program; the Gateway only clears its own.`, for `gateway_llama_cpp` `The Gateway never clears its llama.cpp install.`, for `gateway_logs` `The Gateway never clears its logs.`, else null. `total_bytes` adds up `size_bytes` of present rows; `clearable_bytes` adds up `clear_size_bytes` of present, clearable rows that are not `opt_in`. `free_bytes` and `total_disk_bytes` are those of the drive of `<home>/.runvil`, else of the home folder; null when neither can be read. Paths are shown to every caller this route admits (S-3.9).
**Errors.** `refresh` not one of its words: 400 `malformed_request`. Access: this computer only (S-3.4), with the key or the sign-in cookie (S-3.6).
**Related.** S-3.4, S-3.6, S-3.9, S-19.33 to S-19.35, S-19.37, S-19.38.

### S-19.37 One cache in detail: `GET /admin/caches/{key}`

**Status:** built, tested with the fake server only
**What it does.** Lists what is directly in a Hugging Face cache row's measured folders, for the page's detail view. Read only.
**Inputs.** `key`: one of `hf_xet`, `hf_assets`, `hf_datasets`, `hf_hub`.
**Outputs.** 200 `{"entries": [{"name", "path", "size_bytes"}, ...]}`: every entry directly in each measured folder (links, junctions and other apps' private folders left out), a folder's size being its walk (S-19.35), each file counted once across the answer; largest first, then by path. Nothing in it can be deleted (S-19.26).
**Errors.** Any other key: 400 `malformed_request`, `Only Hugging Face caches have a directory breakdown.` Access: this computer only (S-3.4), with the key or the sign-in cookie (S-3.6).
**Related.** S-3.4, S-3.6, S-19.26, S-19.33, S-19.35.

### S-19.38 Clearing the program's own caches: `POST /admin/caches/clear`

**Status:** planned, not yet built
**What it does.** The owner's decision (item 12, DECISIONS.md). Empties the named caches that are the program's own (S-19.34) and refuses every other, so the owner can free space from the Settings page.
- **`gateway_runtime`:** everything in `<home>/.runvil/runtime` is deleted, except what a model server that is starting or running uses (its processor-only copy, its Ollama links) and a save being written. The kept saved conversations (S-10.20) are dropped. Ollama's own files are never touched (S-19.26).
- **`gateway_models`** (only when named): everything in the models folder is deleted (downloaded models, their records, marks and unfinished files, and files put there by hand), except anything inside a scan folder or a remembered download folder that lies within it (S-19.26) and the files of a model that is loading, loaded or being downloaded. A model with a `[[local_model]]` entry stays listed, `downloaded: false`; models found on disk leave the list at the next update (S-19.2).
- **Every other key** is not cleared: its result carries its `blocked_reason` (S-19.36). The Hugging Face cache, other programs' caches, other apps' folders, the logs, the settings and the llama.cpp install are never cleared.
Each refusal and each file that could not be deleted is logged. Nothing outside the named rows' folders is touched.
**Inputs.** `{"keys": ["<key>", ...]}`; a key named twice counts once.
**Outputs.** 200 `{"results": [{"key", "freed_bytes", "removed_entries", "errors": [<text>, ...]}, ...], "freed_bytes", "sizes": <the answer of S-19.36, measured again>}`. An entry kept because it is in use is reported in `errors` (`<path> is in use`).
**Errors.** 400 `malformed_request`: body not JSON; `keys` not a list of text; empty, or longer than the number of rows: `` `keys` must name 1 to <N> caches``; a key not listed: `Unknown cache key: '<key>'`. Access: this computer only (S-3.4), with the key or the sign-in cookie (S-3.6).
**Related.** S-2.16, S-3.4, S-3.6, S-10.20, S-19.2, S-19.26, S-19.34, S-19.36.

### S-19.39 The existing Gateway's cache routes

**Status:** planned, not yet built
**What it does.** On the "later" list (owner's decision 9): the existing Gateway's file cache by checksum, `GET /v1/cache` and `DELETE /v1/cache/{sha256}` (C-8.4, C-8.5) and the download `POST /v1/cache` (C-15.5), is not part of the first release. The Settings page does not call them; until they are built, the Gateway answers them as unknown paths (S-4.17).
**Inputs.** None.
**Outputs.** None.
**Errors.** 404 `route_not_found` (S-4.17).
**Related.** C-8.4, C-8.5, C-15.5, S-4.17.

### S-19.40 Models in other Hugging Face caches

**Status:** planned, not yet built
**What it does.** Besides the cache in use, the models in Hugging Face caches the Gateway knows of are listed too, read only as S-19.6 says: the default cache (`<home>/.cache/huggingface/hub`) when another one is set, an older cache location some tools used, and the earlier cache locations remembered in S-2.17. A model downloaded by another tool before the cache was moved then stays listed.
**Inputs.** Those caches.
**Outputs.** Their models.
**Errors.** None of its own.
**Related.** S-2.17, S-19.6.

### S-19.41 A slow scan folder

**Status:** planned, not yet built
**What it does.** A scan folder whose scan takes too long (a network folder that hangs, a sleeping drive) is given up on and reported with the status `slow` (S-19.18), so the library still answers; each folder's last status is kept between scans.
**Inputs.** The scan folders.
**Outputs.** The `slow` status.
**Errors.** None of its own.
**Related.** S-19.17, S-19.18.

### S-19.42 Models in other formats, and folders as one model

**Status:** planned, not yet built
**What it does.** For the other engines (section 22), other apps' folders and scan folders also list `.safetensors` checkpoints, adapters and image-model folders, and a folder holding a `config.json` and weights is listed as one model.
**Inputs.** The folders.
**Outputs.** Those models.
**Errors.** None of its own.
**Related.** S-19.10 to S-19.17, S-22.

### S-19.43 Removing files put into the models folder

**Status:** planned, not yet built
**What it does.** Remove from disk also deletes a GGUF file put into the models folder by hand (S-19.8), with its projector when no other listed model uses it (S-19.25): its row reads `removable: true`, and the preview counts it (S-19.28). The route then also takes the file's location code (S-3.11), since a program with the key sees that code in place of the file's name.
**Inputs.** As S-19.24.
**Outputs.** As S-19.24.
**Errors.** As S-19.24.
**Related.** S-3.11, S-19.8, S-19.24, S-19.25, S-19.28.

### S-19.44 More rows from the Hugging Face cache

**Status:** planned, not yet built
**What it does.** The library also shows, from the Hugging Face cache, unfinished downloads (a version partly there, or a repo whose version must be chosen), repos without GGUF files (full models, for the other engines, section 22), and text-to-speech GGUF repos as speech models rather than chat models.
**Inputs.** The Hugging Face cache.
**Outputs.** Those rows.
**Errors.** None of its own.
**Related.** S-9.7, S-19.6, S-22.

### S-19.45 oMLX's folders, and external drives on Linux and macOS

**Status:** planned, not yet built
**What it does.** The oMLX app's model folders (macOS) are read like the other apps' folders, read only, and the folder browser can start from Linux's and macOS's external-drive places (`/media`, `/mnt`, `/Volumes` and the like). macOS `._` metadata files are left out of every list.
**Inputs.** Those folders.
**Outputs.** Their models; more allowed places.
**Errors.** None of its own.
**Related.** S-19.1, S-19.21.

### S-19.46 Reading an Ollama tag again at load

**Status:** planned, not yet built
**What it does.** When an Ollama model's load starts, its manifest is read again, so a tag pulled again since the list was made loads the new file; one tag's links are made at a time.
**Inputs.** The tag's manifest.
**Outputs.** Links to the current files.
**Errors.** As S-19.12.
**Related.** S-19.11, S-19.12.

### S-19.47 Showing the file selected on Linux

**Status:** planned, not yet built
**What it does.** On Linux, "Show in Explorer" opens the desktop's file manager with the file selected (through the desktop's standard file-manager call), and under WSL opens Windows' Explorer, before falling back to opening the folder (S-19.32).
**Inputs.** The place.
**Outputs.** A file manager window with the file selected.
**Errors.** As S-19.31.
**Related.** S-19.31, S-19.32.

### S-19.48 Asking pip and npm where their caches are

**Status:** planned, not yet built
**What it does.** Other programs' caches are listed but never cleared (S-19.33, S-19.38). The `pip` and `npm` rows ask those programs where their caches are (`pip cache dir`, `npm config get cache`) when they are installed, so a pip or npm set up with another cache folder is measured where it really is.
**Inputs.** pip and npm.
**Outputs.** The two rows' folders.
**Errors.** None of its own; a program that does not answer leaves the row as S-19.33 places it.
**Related.** S-19.33.

### S-19.49 Measuring big caches in the background

**Status:** planned, not yet built
**What it does.** A cache whose last measuring took over 2 seconds is answered with its last size and measured again in the background, with `refreshing` true in S-19.36's answer until it is done.
**Inputs.** The rows.
**Outputs.** Faster answers; `refreshing`.
**Errors.** None of its own.
**Related.** S-19.35, S-19.36.

### S-19.50 More places counted with the Hugging Face sizes

**Status:** planned, not yet built
**What it does.** The Hugging Face rows also count the remembered download folders (S-18.24), and a folder's share of another drive in the same storage pool.
**Inputs.** Those folders.
**Outputs.** Fuller sizes.
**Errors.** None of its own.
**Related.** S-18.24, S-19.35.

## 20. The web pages

This section covers the Settings page at `/config/`: a page built from the owner's own design (the screens Model hub, Add a model with Discover and the providers list, Profiles, Secrets and Settings, with the product named Runvil Gateway), opened either in a browser through the sign-in link or inside Workshop's panel through the bridge. The page's address, its files, panel mode, the bridge, the sign-in link and what Workshop's proxy forwards are part of the contract (C-8.1 to C-8.4), and its browser protections are section 3's (S-3.13, S-3.14); the behaviors below name those items and describe the screens, the routes each one calls, and what the page does on errors. The page calls only `/admin/...` routes defined in this specification (and, in a browser only, `POST /shutdown`); settings it changes are staged, reviewed, then applied (S-2.7 to S-2.10), while loading and unloading take effect at once.

### S-20.1 The page and its files

**Status:** planned, not yet built
**What it does.** `GET /config/` serves the Settings page and `GET /config` redirects to it, as C-8.1 says: the document's title is `Runvil Gateway Config`, and the page loads everything else by relative paths (`app.js`, `app.css`, `icons/runvil-icon.png`, `icons/runvil-icon@2x.png`), so Workshop can serve the same files under `/gateway/config/`. The page holds no secret: nothing is written into it for being opened (S-3.3). All its script is in `app.js`: the HTML has no inline `<script>` and no inline event handlers (`onclick=` and the like), because inside Workshop's panel the page runs under Workshop's own policy, which runs only script files from Workshop's address. Its styles may be inline. The page and its files are sent with S-3.13's headers. Loading the page needs no key from this computer (S-3.2); its calls need the sign-in cookie or, in Workshop's panel, the key Workshop adds (S-20.2).
**Inputs.** `GET /config`, `GET /config/`, `GET /config/<file>`.
**Outputs.** The page and its files.
**Errors.** Another computer: 403 (C-8.1, S-3.4). A file the page does not have: 404 (S-4.17).
**Related.** C-8.1, C-8.4, S-3.2 to S-3.4, S-3.13, S-4.17, S-20.2.

### S-20.2 Two ways to open the page

**Status:** planned, not yet built
**What it does.** The page works in one of two modes, chosen from its address when it starts:
- **In a browser** (no `mode=panel` in the address): opened from the tray's Settings item, `--browser`, `--print-url` or a second launch, all through the sign-in link (C-8.3, S-3.3). Every call is a request to the page's own address, for example `/admin/library`, carrying the sign-in cookie the browser keeps; the page never sends an `Authorization` or `x-api-key` header and never asks for a key.
- **In Workshop's panel** (`?mode=panel&bridge=<Workshop's origin>`): every call goes through Workshop by message (S-20.4); Workshop adds the key (C-8.4). The Gateway therefore treats the panel like any program holding the key: file paths are shown empty and models named by their location are shown by location code (S-3.9, S-3.11), downloads and Discover get no saved Hugging Face token (S-3.8), and the public address cannot be turned on from there (S-3.21).
Differences in panel mode: no stop button (S-20.28), no downloads roll-up in the title bar (S-20.8), no "Show in Explorer" for a file named only by its path (S-20.34), and the actions of S-20.4 are announced to Workshop.
**Inputs.** The page's address.
**Outputs.** The mode.
**Errors.** As S-20.3, S-20.4 and S-20.6.
**Related.** C-8.2 to C-8.4, S-3.3, S-3.8, S-3.9, S-3.11, S-3.21, S-20.3, S-20.4.

### S-20.3 Signing in, and a page that is not signed in

**Status:** planned, not yet built
**What it does.** In a browser, the page is signed in only by the sign-in link the tray opens (S-3.3): there is no key box, no password and no other way. When any call is answered 401 (the page was opened at `/config/` directly, the browser was closed and reopened, or the Gateway restarted or its key changed, which makes the cookie stop working, S-3.3), the page stops asking the Gateway for anything and shows one plain message at the top, marked as an alert: "This page isn't signed in to the Gateway. Open Settings from the Gateway's tray icon. (After the Gateway restarts, open it again from there.)" It never reloads itself to try again. In Workshop's panel a 401 means Workshop's key was refused; the page shows "Workshop's key for the Gateway was refused." and stops asking.
**Inputs.** 401 answers.
**Outputs.** The message.
**Errors.** None of its own.
**Related.** C-8.3, S-3.1 to S-3.3, S-20.2.

### S-20.4 Panel mode: calls through Workshop

**Status:** planned, not yet built
**What it does.** The bridge of C-8.2, as the page does it:
- **The bridge origin.** `bridge` must be an `http://` or `https://` origin (scheme, host, optional port, nothing after) whose host is `localhost`, an address in `127.0.0.0/8` or `[::1]`. Otherwise, or with `bridge` missing, the page stays inert: it shows its frame with the note "Waiting for Workshop: the Gateway's data isn't available here." and makes no call and no request.
- **Start.** With a good origin, the page posts `{type: "rv-bridge-ready"}` to its parent window, addressed to that origin only (never `"*"`), and accepts messages only from that exact origin; any other message is ignored.
- **Context.** `{type: "rv-context", theme, route}` opens the screen whose address is `route` (S-20.7; `""` or an unknown one opens `#/local`). The page has one look, the owner's dark design, whatever `theme` says.
- **Calls.** Each call is posted as `{type: "rv-api", id, method, path, body}`: `id` a text unique among the page's calls, `path` the route with its query (always under `/admin/`, C-8.4), `body` the JSON text or `null`. The reply `{type: "rv-api-result", id, status, body, contentType}` with the same `id` is read as that call's answer; a reply with an unknown `id` is ignored. `status` 0 means Workshop could not reach the Gateway (S-20.6). The page sets no time limit of its own on a call (Workshop bounds its wait, C-8.4).
- **Actions.** After `POST /admin/config-apply` answers 200 with `applied` true, the page posts `{type: "rv-action", action: "apply"}`; after `POST /admin/config-revert` answers 200, `revert`; after `POST /admin/downloads` answers 200 or 202, `download-started`.
- **Never in panel mode:** `GET /admin/progress`, any overall progress line, any network request of its own (pictures aside, S-20.29), or the stop button. The log routes and the request monitor are not called either: they are for the sign-in cookie only and Workshop's calls arrive with the key (S-21.2), so the log viewer shows a line saying to open Settings in a browser from the tray (S-20.36).
- **Counted as a program holding the key** (the owner's decision). Because its calls arrive with the key, the panel gets what any key holder gets: location codes in place of paths (S-3.9), no saved Hugging Face token for downloads and Discover (S-3.8), and no turning on the public address (S-3.21). In a browser opened from the tray, everything works (KNOWN-ISSUES.md K-19).
**Inputs.** The address's `mode` and `bridge`; messages from Workshop.
**Outputs.** Messages to Workshop.
**Errors.** As S-20.6.
**Related.** C-8.2, C-8.4, S-20.6, S-20.7, S-20.29.

### S-20.5 The routes the page calls

**Status:** planned, not yet built
**What it does.** The page calls only these routes, by the names in this specification, and in panel mode only through the bridge:

| Screen | Routes |
|---|---|
| Every screen | `GET /admin/system` (S-12.10), `GET /admin/downloads` (S-18.16), `GET /admin/config-dirty` (S-2.8) |
| Model hub, Local (S-20.9 to S-20.13) | `GET /admin/library` (S-9.7), `GET /admin/model-info?model=` (S-9.17), `POST /admin/load-model` (S-10.5), `GET /admin/load-progress?model=` (S-10.22), `POST /admin/unload-model` (S-10.8), `POST /admin/library/remove-preview` (S-19.28), `POST /admin/library/remove` (S-19.24), `POST /admin/downloads` (S-18.15) |
| Model hub, Remote (S-20.14) | `GET /admin/config` (S-2.6), `GET /admin/endpoints` (S-16.26) |
| Discover (S-20.15 to S-20.18) | `GET /admin/hf/search` (S-17.13), `GET /admin/hf/model/{owner}/{name}` and `.../readme` (S-17.14), `GET /admin/hf/model/{owner}/{name}/versions` (S-17.17), `POST /admin/downloads` (S-18.15), `DELETE /admin/downloads/{id}` (S-18.17) |
| Add a model, Remote (S-20.19, S-20.20) | `GET /admin/cloud-models` (S-16.30), `POST /admin/cloud-models/refresh` (S-16.31), `GET /admin/endpoints`, `POST /admin/endpoints/{id}` (S-16.27), `DELETE /admin/endpoints/{id}` (S-16.28) |
| Changes waiting to be applied (S-20.21) | `GET /admin/config-pending` (S-2.8), `PUT /admin/config` (S-2.7), `POST /admin/config-apply` (S-2.9), `POST /admin/config-revert` (S-2.10) |
| Profiles (S-20.22) | `GET /admin/profiles` (C-7.1), `GET /admin/status` (C-7.2, S-10.24), `POST /admin/switch-profile` (C-7.3), `GET /admin/config`, `PUT /admin/config` |
| Secrets (S-20.23) | `GET /admin/endpoints`, `POST /admin/endpoints/{id}`, `GET`, `PUT` and `DELETE /admin/hf/token` (S-17.8), `GET /admin/config`, `PUT /admin/config`, `GET /admin/env` (S-2.3) |
| Settings (S-20.24 to S-20.27) | `GET /admin/config`, `PUT /admin/config`, `GET /admin/system`, `GET /admin/endpoints`, `DELETE /admin/endpoints/{id}`, `GET /admin/status` |
| Stop button, in a browser only (S-20.28) | `POST /shutdown` (C-3.7) |
| Planned screens (S-20.30 to S-20.43) | The routes each entry names |

It never calls a `/v1/...` route (Workshop's proxy does not forward them, C-8.4), `GET /admin/progress`, `GET /v1/cache` or `DELETE /v1/cache/{sha256}` (S-19.39), and never fetches anything from another site: Hugging Face is reached only through the Gateway's routes. Lists are asked for again only while the page is showing (the browser tab or Workshop's panel is visible).
**Inputs.** None.
**Outputs.** The calls above.
**Errors.** A route that answers 404 or 405 (S-4.17): its message is shown as S-20.6 says.
**Related.** C-3.7, C-7.1 to C-7.3, C-8.4, C-8.5, S-4.17, S-20.6.

### S-20.6 What the page shows on errors

**Status:** planned, not yet built
**What it does.** For every call:
- An answer with the error envelope (C-11.1): a red notice with `error.message`, shown as text; the screen stays as it was. Where an entry names a code, it says what else happens.
- A 401: S-20.3.
- A bare 403 (no envelope; C-11.1): the notice "The Settings page works only on the computer the Gateway runs on."
- No answer (the Gateway is not running, or in panel mode `status` 0): a banner "Can't reach the Gateway. Is it running?" that stays until an answer arrives; the regular lists keep asking every 5 seconds meanwhile.
- An answer that is not the JSON expected: the notice "The Gateway sent an answer this page can't read (<status>)."
Successes that finish something the owner asked for (a download done, a model removed, an edit applied) get a green notice. Confirmations, choices and typed values are asked in the page's own panels, never in the browser's `alert`, `confirm` or `prompt` boxes, which Workshop's frame does not show.
**Inputs.** The answers.
**Outputs.** Notices and banners.
**Errors.** None of its own.
**Related.** C-8.2, C-11.1, S-20.3, S-20.4.

### S-20.7 The frame, the screens and their addresses

**Status:** planned, not yet built
**What it does.** The page keeps the owner's layout: a title bar (the Runvil icon, "Runvil Gateway", the current screen's name with a "← Back" button on the Add a model screens, the downloads bar and four hardware pills, S-20.8); a narrow rail that can be widened, with Model hub, Profiles, Secrets and Settings; and the screen. Each screen has an address in the URL's hash, so Workshop's `route` (S-20.4) and the browser's back button work: `#/local` (Model hub, Local tab), `#/remote` (Model hub, Remote tab), `#/discover` (Add a model, Local), `#/providers` (Add a model, Remote), `#/profiles`, `#/secrets`, and `#/settings/<section>` with `system`, `gateway`, `workshop`, `dominions`, `endpoints`, `tools` or `about` (`#/settings` alone is `system`). An unknown address opens `#/local`. "＋ Add a model" on the Model hub opens Discover from the Local tab and the providers list from the Remote tab; "← Back" returns to the Model hub. The design's sample data (sample models, sample profiles, the built-in copy of the providers list, made-up hardware numbers) is not part of the page: everything shown comes from the Gateway.
**Inputs.** The hash; clicks.
**Outputs.** The screens.
**Errors.** None of its own.
**Related.** S-20.4, S-20.8.

### S-20.8 The title bar: hardware and downloads

**Status:** built, tested with the fake server only
**What it does.** The four pills show, from `GET /admin/system` (S-12.10): the first graphics card's total memory as "<n> GiB VRAM" ("—" with no card); the computer's memory as "<n> GiB RAM"; the free space of `disk` as "<n> GiB free"; and the processor as "<physical>/<logical> CPU". They are read only. The page asks at start, every 15 seconds while showing, and after a load, unload, removal or download ends; a value the answer leaves out keeps the last one shown. The downloads bar, in a browser only, appears while any row of `GET /admin/downloads` is `running`: a spinner, the name (the row's `source`, cut at 26 characters with "…", or "<n> downloads" when several run), a bar and the average of their `fraction` as a percentage. `GET /admin/downloads` is asked every second while a row runs, else every 5 seconds; when a job ends, a notice says it finished, failed (with its `error`) or was cancelled.
**Inputs.** `GET /admin/system`, `GET /admin/downloads`.
**Outputs.** The pills and the bar.
**Errors.** As S-20.6.
**Related.** S-12.9, S-12.10, S-18.16, S-20.2, S-20.6.

### S-20.9 Model hub, Local tab: the list

**Status:** built, tested with the fake server only
**What it does.** Lists every local model from `GET /admin/library` (S-9.7), in its order, with filters All, Downloaded (`downloaded` true) and Available (`downloaded` false) and the count of rows shown. Each row: a mark (the publisher's picture for a model with a `repo`, S-20.29, else the page's own mark), the `title` (cut at 30 characters with "…", the whole title on hover), the `author`, a "● Loaded" chip while `loaded`, and "Loading…" or "Downloading…" while its `state` says so. The list is asked for every 5 seconds while showing and redrawn only when the answer changed, so a click is never lost to a redraw. A selected row stays selected across redraws while it is listed.
**Inputs.** `GET /admin/library`.
**Outputs.** The list.
**Errors.** As S-20.6.
**Related.** S-9.7, S-20.6, S-20.10.

### S-20.10 Model hub, Local tab: a model's details

**Status:** built, tested with the fake server only
**What it does.** The selected model's panel shows its `title` and `author`; a "Vision" tag and its context ("<n>k context") from `GET /admin/model-info?model=<name>` (S-9.17: `vision`, `native_context`), asked once per selection; and one row with its `quant`, its size (`size_bytes` in GB) and a fit badge. The badge follows the owner's design: with need = size × 1.2, "Fits GPU" when need is below the first card's free memory, "Partial offload" when below its total memory, "CPU only" when below the computer's free memory, else "Too large" (memory from S-20.8). When the finer "fits on this computer" marks of S-20.40 are built, they replace this badge here and in Discover's version table (S-20.16) (the owner's decision). The row's button is "Load" (or "✓ Loaded" while loaded, S-20.11) for a downloaded model; for one not downloaded, "↓ Download" when it has a `repo` (S-20.18), else the note "File not found". Below: "Unload" while loaded (S-20.11), "Remove from disk" with "Frees <n> GB" (S-20.12), and, when the model's `state` is `failed`, its `error`.
**Inputs.** The library row; `GET /admin/model-info`.
**Outputs.** The panel.
**Errors.** `GET /admin/model-info` failing leaves the tags out; nothing else changes.
**Related.** S-9.7, S-9.17, S-20.8, S-20.11, S-20.12, S-20.18.

### S-20.11 Loading and unloading from the page

**Status:** built, tested with the fake server only
**What it does.** "Load" sends `POST /admin/load-model` with `{"model": "<name>"}` and nothing else, so the model loads with the settings it would use now (S-10.5). Until the answer, the page asks `GET /admin/load-progress?model=<name>` (S-10.22) every 0.7 seconds and shows "Downloading… <p>%" while its `phase` is `downloading`, else "Loading… <p>%" (no percentage while `fraction` is null). On 200 the button reads "✓ Loaded"; when `evicted` is not empty, a notice says "Unloaded <names> to make room." "Unload", or pressing "✓ Loaded", sends `POST /admin/unload-model` with `{"model": "<name>"}`. Both take effect at once, not through stage and apply. The list and the title bar are refreshed afterwards.
**Inputs.** Clicks.
**Outputs.** The calls and their results.
**Errors.** As S-20.6, with the load's and unload's own messages (S-10.28; for example 409 `model_busy` when the model is answering, which leaves it loaded).
**Related.** S-10.5, S-10.8, S-10.22, S-10.28, S-20.6.

### S-20.12 Remove from disk

**Status:** built, tested with the fake server only
**What it does.** "Remove from disk" is greyed out, with the note "Stored outside the Gateway's models folder; not removed here.", when the row's `removable` is false. Otherwise the page first asks in its own panel, "Remove <title> <quant> from disk? This frees <n> GB." (S-20.13), with Remove and Cancel; Remove sends `POST /admin/library/remove` with `{"model": "<name>"}` (S-19.24). On 200 a notice says "Removed <title>: <freed_bytes in GB> GB freed", and the list and the free space are refreshed.
**Inputs.** Clicks.
**Outputs.** The removal.
**Errors.** As S-20.6, with S-19.24's messages (409 `not_removable`, `not_on_disk`, `model_busy`; 500 `model_remove_error`); nothing is removed by a refused call.
**Related.** S-19.24, S-19.26, S-20.6, S-20.13.

### S-20.13 What the confirmation says it will free

**Status:** planned, not yet built
**What it does.** For a model with a `repo` (`org/repo:QUANT`), the number in Remove from disk's confirmation and in "Frees <n> GB" comes from `POST /admin/library/remove-preview` with `{"repo": "<org/repo>", "version": "<QUANT>"}` (S-19.28), so a file another model still uses is not promised; for any other model, or when the preview fails, it is the row's `size_bytes`.
**Inputs.** The row; the preview.
**Outputs.** The number shown.
**Errors.** None of its own (a failed preview falls back to the size).
**Related.** S-19.25, S-19.28, S-20.12.

### S-20.14 Model hub, Remote tab

**Status:** built, tested with the fake server only
**What it does.** Lists the online models in effect: the `[[model]]` entries of `GET /admin/config`'s `config` (S-2.6, S-16.2), with their endpoint's key `status` and `hint` from `GET /admin/endpoints` (S-16.26). Filters: All, Chat, Image, Video, Speech to text, Text to speech, Embedding and Classify, each with its count, by the model's `kind`. Each row shows the model's `name`, its endpoint (`<endpoint id> · key set` when the key's `status` is `set`) and its context. The panel shows its name, tags (its context, "Vision" when `images` is true, its kind), "API", its `upstream` name, and "＋ Add API key" (which opens Secrets, S-20.23) when its endpoint's key is `missing` or `reenter`. The design's "Use model" / "In use" button is left out (the owner's decision): it has no meaning in the Gateway, where every connected model is always available. Removing models and connections: S-20.20, S-20.26, S-20.43.
**Inputs.** `GET /admin/config`, `GET /admin/endpoints`.
**Outputs.** The list and panel.
**Errors.** As S-20.6.
**Related.** S-2.6, S-16.2, S-16.26, S-20.20, S-20.23.

### S-20.15 Discover: searching Hugging Face through the Gateway

**Status:** planned, not yet built
**What it does.** The search box ("Search models, or paste a Hugging Face URL or user/repo") runs 0.3 seconds after the last key press:
- A pasted `https://huggingface.co/...` or `https://hf.co/...` link opens that repo: the first two path parts, or the second and third when the first is `models`, `datasets`, `spaces`, `collections`, `blog`, `docs` or `posts`; other links are searched as words. Text shaped `owner/name` (letters, digits, `_`, `.`, `-`) opens that repo too. Opening a repo calls `GET /admin/hf/model/{owner}/{name}` (S-17.14) and shows it as the only result; a refusal shows "No GGUF models match that search."
- Anything else calls `GET /admin/hf/search` (S-17.13) with `q`, `filter=gguf`, `sort` (`downloads` for "Most downloads", `trendingScore` for "Trending", `lastModified` for "Newest"), `direction=-1`, `limit=100` and `full=true`. Each ticked type chip adds one search with its `pipeline_tag` (Chat `text-generation`; Embedding `feature-extraction` and `sentence-similarity`; Reranker `text-classification`; STT `automatic-speech-recognition`; Image `text-to-image`; TTS `text-to-speech`), and the results are merged, a repo once. "All" unticks the others. Opening Discover searches with an empty box.
The format box shows GGUF, with MLX, ONNX and Safetensors shown but not choosable ("Only GGUF runs on the Gateway today"). The list's head says "Searching Hugging Face…", "<n> results", or "Top <n> results" when 100 came back; each row shows the publisher's picture, the repo's name, its owner, "✓ Downloaded" when a library row's `repo` is a version of it and is downloaded, its likes, downloads and last update date. Empty: "No GGUF models match that search."
**Inputs.** The box, the sort, the chips.
**Outputs.** The results.
**Errors.** A failed search: the list shows the error's message in place of results (S-20.6). In Workshop's panel the searches carry no saved Hugging Face token (S-3.8), so gated and private repos are refused there.
**Related.** S-3.8, S-17.13, S-17.14, S-20.6, S-20.16, S-20.17.

### S-20.16 Discover: a repo's versions, its card and the download button

**Status:** planned, not yet built
**What it does.** Selecting a result shows its name, owner, "✓ Already downloaded" when S-20.15's mark applies, its downloads, likes and update date, and up to 14 of its tags (from `GET /admin/hf/model/{owner}/{name}`, S-17.14). Then "Available GGUF quantizations", from `GET /admin/hf/model/{owner}/{name}/versions` (S-17.17), smallest first, one row per version: its `quant` (with "Recommended", S-20.17, and "<n> parts" when its `file`'s name ends `-00001-of-<n>`), its size (`size_bytes` in MiB below 1 GiB, else GiB), the fit badge of S-20.10, and an action: a progress bar with its percentage and a cancel ✕ while a running download row has this `source` (S-20.18); "✓ Downloaded" when the version's `downloaded` mark is set; "No disk space" when its `download_bytes` exceed the free space of S-20.8; else "↓ Download". While the versions load: "Loading quant sizes…"; none: "No GGUF files listed in this repo."; a failure: "Could not load quant sizes for this repo." Then "README": the repo's card from `GET /admin/hf/model/{owner}/{name}/readme`, with its leading front matter removed, rendered from Markdown (headings, lists, tables, code, emphasis, links, pictures) and cleaned as S-3.14 says before it is shown; wide tables and code scroll sideways with the hint "Scroll sideways for more". A card that answers 404 is left out. Links in the card open in a new browser tab (in Workshop's panel the frame cannot open them).
**Inputs.** The selected repo.
**Outputs.** The panel.
**Errors.** As above and S-20.6.
**Related.** S-3.14, S-17.14, S-17.17, S-17.19, S-20.10, S-20.17, S-20.18.

### S-20.17 Discover: "Fits my machine" and "Recommended"

**Status:** planned, not yet built
**What it does.** Following the owner's design, with the memory of S-20.8 and need = size × 1.2:
- **Recommended:** the largest version whose need is below the first card's free memory; else the largest whose need is below its total memory; else none.
- **"Fits my machine"** (a toggle): hides results too large for this computer. Until a result's sizes are known, its size is guessed from a number of billions of parameters in its name ("<n>B" × 0.6 GB) and it is hidden only when that guess × 1.2 exceeds the card's total memory (a name without one stays shown). The page then asks `GET /admin/hf/model/{owner}/{name}` for each result, six at a time, and hides a result when its smallest GGUF version (files of one quant label added up, calibration and projector files left out) × 1.2 exceeds the card's total memory. The list's head says "Checking sizes… <n> of <m> so far" until all are known, then "<n> of <m> fit this machine". In the selected repo's table, versions marked "Too large" are hidden, with "<n> too large, hidden".
**Inputs.** The toggle; the sizes; S-20.8's memory.
**Outputs.** The filtered list and the mark.
**Errors.** A result whose sizes cannot be read stays shown.
**Related.** S-17.14, S-20.8, S-20.10, S-20.16, S-20.40.

### S-20.18 Downloads from the page: progress and cancel

**Status:** built, tested with the fake server only
**What it does.** "↓ Download" (in Discover, or on a not-downloaded local model) sends `POST /admin/downloads` with `{"source": "<owner>/<name>:<quant>"}` (S-18.15) and nothing else, so the repo's projector and helpers come too (S-18.19) and the files go into the models folder. Progress comes from `GET /admin/downloads` (S-20.8): the version's row shows a bar and the job's percentage; ✕ sends `DELETE /admin/downloads/{id}` (S-18.17), after which the row offers "↓ Download" again (a later download resumes, S-18.4). When the job is `done`, a notice says so and the model appears in the Local tab (S-20.9); `failed` shows its `error` (for example S-18.20's free-space message); `cancelled` says "Download cancelled". In Workshop's panel the page announces `download-started` (S-20.4).
**Inputs.** Clicks.
**Outputs.** The calls; the progress.
**Errors.** As S-20.6, with S-18.15's refusals (for example 409 `model_load_in_progress`, S-18.21).
**Related.** S-18.4, S-18.15 to S-18.21, S-20.4, S-20.8, S-20.9.

### S-20.19 Add a model, Remote: the providers of the cloud model sheet

**Status:** planned, not yet built
**What it does.** The providers list comes from the Runvil cloud model sheet, `GET /admin/cloud-models` (C-14.1, S-16.30); while it answers 503 `cloud_models_loading`, the page shows "Loading the cloud model sheet…" and asks again every second. The top line reads "Sheet generated <the sheet's `generated_at`, as date, time and UTC>", with "Refresh", which calls `POST /admin/cloud-models/refresh` (S-16.31) and redraws with the new sheet. Kind chips (All, Chat, Image, Video, Speech to text, Text to speech, Embedding, Classify), each with the number of providers that have a model of that kind, filter the list. Each provider row: its mark, `display_name`, a tier chip (`prime` "Prime", `subprime` "Subprime", `niche` "Niche", `aggregator` "Aggregator"), "<n> models" (or "no models"), "· stale" when its `status` is `stale`, and "No models yet" when it has none. Selecting one shows its name, tier, count and "live" or "stale"; "Catalog is stale. Models will populate once this provider is refreshed." for a stale one; then a type box (the kinds it has, Chat first when present), a family box ("All families" and its models' `family` values), "＋ Add selected (<n> of <m>)", "✓ Key set" with "Remove" when connected (S-20.20), and its models, newest `released_at` first: a tick box, `display_name`, kind, release date, context ("<n>K ctx" or "<n>M ctx") and ability chips ("Vision" for `images`, "Docs" for `pdf_input`, "Audio" for `audio_input`, "Tools" for `tool_calling`, "Thinking" for `thinking.supported`). A model that is a dated snapshot or variant of another listed one (`variant_of`) is grouped under it behind "+<n> snapshots", labelled by its `variant`. A model already added shows "✓ Added" instead of a tick box.
**Inputs.** The sheet; clicks.
**Outputs.** The providers screen.
**Errors.** No sheet (502 `cloud_models_unavailable`): the message, with "Refresh". A failed refresh: the notice, and the sheet in use stays (S-16.31).
**Related.** C-14.1, S-16.29 to S-16.32, S-20.20.

### S-20.20 Connecting a provider and adding its models

**Status:** planned, not yet built
**What it does.** "＋ Add selected" for a provider without a connection opens the key field: "<provider> API key", a hidden-text box ("Paste your <provider> API key"), Connect and Cancel, and "The key is kept by the Gateway, encrypted, and never shown again." Connect with an empty box shows "Enter a key to connect." Otherwise it sends `POST /admin/endpoints/{id}` (S-16.27) with `id` the provider's sheet name, `base_url` its `openai_base_url`, `api_key` the typed key, and `models` the ticked models' `id`s, which the Gateway fills from the sheet (S-16.32). For a provider already connected, "＋ Add selected" sends only `models`. "Remove" asks in the page's own panel, then sends `DELETE /admin/endpoints/{id}` (S-16.28). These are staged edits: on 200 the box is cleared, the change shows in the changes bar (S-20.21), and the provider, its models and its key take effect only when applied; until then "✓ Added" and "✓ Key set" follow what is in effect.
**Inputs.** The key, the ticked models.
**Outputs.** A staged edit.
**Errors.** As S-20.6, with S-16.27's and S-16.32's refusals shown in the key field or as a notice (for example `<display name> has no OpenAI-compatible endpoint`, or a model with no context); nothing is staged by a refusal, and a typed key is never shown back.
**Related.** S-2.7, S-2.13, S-16.27, S-16.28, S-16.32, S-20.21, S-20.29.

### S-20.21 Changes waiting to be applied: review, apply, revert

**Status:** planned, not yet built
**What it does.** Every change the page makes to settings (connections and their keys, the Hugging Face and web search keys, profiles, the models folder, the Settings sections) is staged, never applied at once (S-2.7):
- **Building on what is staged.** Before staging, the page reads `GET /admin/config-pending`; when an edit is staged, the new change is made on its `config`, else on `GET /admin/config`'s, and the whole document is sent to `PUT /admin/config` (or to the route that stages that change, S-16.27, S-16.28, S-17.8), so earlier staged changes are never lost. Saved keys stay `"***"` unless the owner typed a new one.
- **The changes bar.** While `GET /admin/config-dirty` (asked every 5 seconds, and after each staging) says `dirty`, every screen shows a bar: "Changes not applied yet", with Review, Apply and Revert.
- **Review** shows `GET /admin/config-pending`'s `changes`: one line per setting or entry, its value now, its value after, and when it takes effect ("at once", "next request", "next load", "next download", "next start"); a key shows only "(new key)", "(removed)" or "(unchanged)". When `restart_required` is true it says "Some of these take effect when the Gateway restarts."
- **Apply** sends `POST /admin/config-apply` and shows "Applying…" until the answer; on 200 a notice says "Settings applied", the screens are read again, and in Workshop's panel the page announces `apply` (S-20.4). **Revert**, after a confirmation in the page's own panel, sends `POST /admin/config-revert` (announced as `revert` in the panel).
- **Restart notice.** After an apply whose `restart_required` is true, and after a profile switch that needs one (S-20.22), a notice stays until the page is reopened: "Restart the Gateway for these changes: Quit it from the tray and start it again." The page never restarts the Gateway.
**Inputs.** The staged edit; clicks.
**Outputs.** Staged, applied or reverted edits.
**Errors.** 422 `config_write_rejected`: the review shows the message (every problem, S-2.4) and the edit stays staged for correction or revert. 500 `apply_reload_failed` or `config_write_error`, and 503 `apply_cancelled`: the message, the edit stays staged (S-2.9). Otherwise as S-20.6.
**Related.** C-8.2, S-2.4, S-2.7 to S-2.10, S-16.27, S-16.28, S-17.8, S-20.4, S-20.22.

### S-20.22 Profiles

**Status:** planned, not yet built
**What it does.** Lists the profiles of `GET /admin/profiles` (C-7.1) as cards, with the note "A profile is the set of models loaded when the Gateway starts. Models can still be loaded and unloaded while it runs." Each card shows the profile's name; "Active" for the running profile (`profile` in `GET /admin/status`); "Starts next time" for the saved selection when it differs (`profile` in `GET /admin/config-pending`, S-2.8); and its models (its `[[profile]]` `models` from `GET /admin/config`), each with "local" or "speech". "Activate" sends `POST /admin/switch-profile` with `{"name": "<profile>"}` (C-7.3); when the answer's `restart_required` is true, the restart notice of S-20.21 says "Restart the Gateway to start profile <name>." Nothing loads or unloads at once (S-10.26). "＋ New profile" and "Edit" open a panel with the name and a tick list of the local and speech models (`[[local_model]]` and `[[stt_model]]` entries; online models cannot be in a profile, S-2.5); Save stages the `[[profile]]` change (S-20.21). The design's description line on each card and its sample profile of online models are left out (the owner's decision: a profile holds only a name and local or speech models); a description setting for profiles is on the "later" list.
**Inputs.** Clicks.
**Outputs.** The switch, or a staged edit.
**Errors.** `POST /admin/switch-profile` refusals (400 `switch_failed`, 404 `profile_not_found`): the message (C-7.3). A staged profile that breaks a rule (S-2.4, S-2.5): 422, shown as S-20.21 says.
**Related.** C-7.1 to C-7.3, C-12.2, S-2.5, S-2.8, S-10.26, S-20.21.

### S-20.23 Secrets

**Status:** planned, not yet built
**What it does.** Lists the keys the Gateway holds, with the note "API keys for online providers and services. The Gateway keeps them encrypted and never shows them again." (the owner's decision: this replaces the design's "never exposed to any other process", which is not true with one shared key, REQUIREMENTS.md R-85). One row each for: every connection (`GET /admin/endpoints`), the Hugging Face token (`GET /admin/hf/token`, S-17.8), and the web search key (`[tools.web_search] api_key`, its status and hint as `GET /admin/config` reports them, S-2.12; when web search is set up). Each row shows a mark, the name, the key's `hint` (or, without one, the models it serves), a chip ("Key set", "No key", or "Enter again" for `reenter`), and "＋ Add key" or "Replace". Adding or replacing opens a hidden-text box; Save stages the key: a connection's through `POST /admin/endpoints/{id}` with only `api_key` (S-16.27), the Hugging Face token through `PUT /admin/hf/token` (and "Remove" through `DELETE /admin/hf/token`), the web search key through `PUT /admin/config` (S-2.7). The box is cleared once the answer comes. "＋ Add a key" offers the rows without a key. A key set in `gateway.toml` as `${NAME}` shows "From the environment variable <NAME>". Below, read only, the variables of the `.env` file from `GET /admin/env` (S-2.3): each name, whether it is set, its hint and the settings that use it.
**Inputs.** Clicks; typed keys.
**Outputs.** Staged keys.
**Errors.** As S-20.6 and S-20.21; S-17.8's 400 for a token that is empty or longer than 512 characters.
**Related.** S-2.3, S-2.7, S-2.12 to S-2.14, S-16.26, S-16.27, S-17.8, S-20.21, S-20.29.

### S-20.24 Settings: System

**Status:** planned, not yet built
**What it does.** The Settings screen has a side list: System, Gateway, Workshop, Dominions, Endpoints, Tools and About. System shows four cards from `GET /admin/system` (S-12.10), each with a bar: GPU (the first card's name, "· <n> cards" when there are several, its total memory, the bar its used share), CPU (logical and physical cores), RAM (used of total, from `ram`) and DISK (used of total in GiB, from `disk`, with its `path` when shown). Below, "Storage": "Models folder" with the value of `local.model_storage_dir` (S-2.16), the note "Where downloaded models live. Changing this does not move existing files.", and Save, which stages the change (S-20.21).
**Inputs.** `GET /admin/system`, `GET /admin/config`.
**Outputs.** The cards and the field.
**Errors.** As S-20.6 and S-20.21 (the folder's checks are S-2.16 to S-2.20).
**Related.** S-2.16 to S-2.20, S-12.10, S-20.21.

### S-20.25 Settings: Gateway, Workshop, Dominions and Tools

**Status:** planned, not yet built
**What it does.** Gateway lists the settings of `[server]`, `[timeouts]`, `[local]`, `[downloads]`, `[hf]` and `[ui]` from `GET /admin/config`'s `settings` (S-2.6), and Tools the web search settings (`[tools.web_search]`, C-6, S-2.27) as `config` holds them: each with its value, its default, when a change takes effect, and where its value comes from. A setting with `changeable` false is read only, with "Change this by editing gateway.toml" (S-2.11) or "Set by an environment variable"; a secret shows only its status and hint (S-2.12). A changed value is staged (S-20.21). Settings with a report show it: the Hugging Face cache's place, whether it exists and its free space (S-2.17); home-network access's addresses (S-2.28); the public address's state, address and error (S-3.21), whose switch can be turned on only in a browser (in Workshop's panel it shows "Turn this on from Settings opened from the tray."). Workshop says the Gateway keeps no Workshop settings (a `[workshop]` section in the file is kept and has no effect, S-2.5). Dominions says dominions are not used yet and lists any in the file, read only (S-2.5).
**Inputs.** `GET /admin/config`; edits.
**Outputs.** The lists; staged edits.
**Errors.** As S-20.21 (the checks of S-2.4 and of each setting); `sign_in_required` (S-3.21) shown as its message.
**Related.** S-2.4 to S-2.6, S-2.11, S-2.12, S-2.17, S-2.21 to S-2.31, S-3.21, S-20.21.

### S-20.26 Settings: Endpoints

**Status:** planned, not yet built
**What it does.** Lists the connections in effect from `GET /admin/endpoints` (S-16.26): each `id`, `protocol`, `base_url`, key chip and `hint`, and its models (`name` and `upstream`). "Remove" stages its removal (S-16.28, S-20.20); "＋ Add" opens the providers screen (S-20.19).
**Inputs.** `GET /admin/endpoints`.
**Outputs.** The list.
**Errors.** As S-20.6 and S-20.21.
**Related.** S-16.26, S-16.28, S-20.19 to S-20.21, S-20.43.

### S-20.27 Settings: About

**Status:** planned, not yet built
**What it does.** Shows the Gateway's version (`version` in `GET /admin/status`, S-4.14) and the license it is published under.
**Inputs.** `GET /admin/status`.
**Outputs.** The version and license.
**Errors.** As S-20.6.
**Related.** S-4.14, S-10.24.

### S-20.28 The stop button, in a browser only

**Status:** planned, not yet built
**What it does.** In a browser (not in Workshop's panel, which has Workshop's own Quit and does not forward `/shutdown`, C-8.4), the Settings screen's Gateway section has "Stop the Gateway". It asks first in the page's own panel ("Stop the Gateway? Programs using it lose their models until it is started again."), then sends `POST /shutdown` (C-3.7, S-1.26) with the sign-in cookie. On 202 the page stops asking for anything and shows "The Gateway has stopped. Start it again, then open Settings from its tray icon." (Workshop, when running, starts it again by itself, C-3.8.)
**Inputs.** Clicks.
**Outputs.** The stop.
**Errors.** A refusal: its status as S-20.6 says.
**Related.** C-3.7, C-3.8, C-8.4, S-1.24, S-1.26, S-20.2.

### S-20.29 Keys, outside text and outside sites on the page

**Status:** planned, not yet built
**What it does.** Rules that hold on every screen:
- **Keys.** The page never holds the Gateway's key. A key the owner types goes only into the body of the call that stages it (S-20.20, S-20.23); the box is a hidden-text field with autofill off and is cleared when the answer comes; the key is never kept in the browser's storage (local or session storage, IndexedDB, cookies), never put in an address, and never shown back. Saved keys appear only as their status and hint (S-2.12).
- **Outside text.** Everything that comes from outside the page (model and repo names, owners, tags, sheet entries, file and quant names, error messages) is shown as text, never as HTML. The only HTML shown from outside is a model card, after S-3.14's cleaning. No value is ever placed into script.
- **Outside sites.** The page makes no request to another site: Hugging Face is reached only through the Gateway's routes (S-20.5). The one exception is pictures: publishers' pictures (`https://huggingface.co/api/avatars/<owner>`, falling back to the page's own mark when one fails) and pictures in model cards are loaded by the browser from their sites, as S-3.13's policy allows (the owner's decision: kept as the design has them, although it tells those sites the computer's address and what is browsed). An option to show only the page's own marks and turn card pictures into links is on the "later" list.
**Inputs.** None.
**Outputs.** None of their own.
**Errors.** None.
**Related.** S-2.12, S-3.13, S-3.14, S-20.5, S-20.20, S-20.23.

### S-20.30 A model's own settings on the page

**Status:** planned, not yet built
**What it does.** For a local model, the owner can see and change its load settings (S-11.1) and sampling defaults (S-6.9), with the page's layout to be decided by the owner. What it shows: the settings it would load with (`load_settings` of `GET /admin/model-info`, S-9.17), its recommended sampling (S-6.11), and before loading whether it would fit and what it would unload (`POST /admin/validate-model`, S-9.20, S-9.21). One choice sets both conversation-memory formats (`cache_type_k` and `cache_type_v`, S-11.8); extra options are checked against `GET /admin/llama/options` (S-11.14); a chat template typed in is checked with `POST /admin/validate-chat-template` (S-11.22) before it can be saved; adapters are picked from `GET /admin/adapters` (S-15.11). Saving stages the change (S-20.21); for a model found on disk without an entry, the page stages a new entry (S-2.7) that also holds `context = 8192` unless the owner set a context, so the model keeps loading as before (S-11.4). The model shows `reload_required` until it is loaded again (S-10.7).
**Inputs.** The routes above.
**Outputs.** Staged edits.
**Errors.** As S-20.6 and S-20.21; a template that fails the check shows `error` and cannot be saved.
**Related.** S-2.7, S-6.9, S-6.11, S-9.17, S-9.20, S-9.21, S-10.7, S-11.1, S-11.4, S-11.8, S-11.14, S-11.22, S-15.11, S-20.21.

### S-20.31 llama.cpp on the page

**Status:** planned, not yet built
**What it does.** The owner can see the installed llama.cpp release and build, whether an update is available, how big it is and how old the installed one is (`GET /admin/llama/update`, S-13.24); read what the newer release changes (`GET /admin/llama/release-notes`, S-13.28); update (`POST /admin/llama/update`, S-13.25); see which builds this computer can use and switch to another (`GET` and `POST /admin/llama/backend`, S-13.31, S-13.32). When the Gateway has no llama.cpp install of its own (`source` `path` or `none`, S-13.22), the view shows an **Install llama.cpp** button, with a choice of build (automatic by default), that calls `POST /admin/llama/install` (S-13.42); when the route answers `llama_folder_not_empty`, the page says the folder's present contents will be replaced and asks first, then sends `replace`. The automatic first install (S-13.41) shows here as a running job, like one started from the button. While the job runs, its `message` and `progress` are shown (asked every second, S-13.26); at the end the page says to load models again when `reload_required`. An install or update needing confirmation for a large download asks in the page's own panel and sends `confirm_large` (S-13.10). Updating while models answer asks first and sends `force`.
**Inputs.** The routes above.
**Outputs.** The llama.cpp view.
**Errors.** As S-20.6, with S-13.25's, S-13.32's and S-13.42's refusals shown as their messages.
**Related.** S-13.10, S-13.22, S-13.24 to S-13.26, S-13.28, S-13.31, S-13.32, S-13.37, S-13.41, S-13.42.

### S-20.32 Choosing the embedding model on the page

**Status:** planned, not yet built
**What it does.** The owner can see which model answers embeddings and whether it runs (`GET /admin/embedding-model`, S-15.40), see what another choice would download (`GET /admin/embedding-model/resolve?model=`, S-15.41), choose a model and device (staged, S-15.39, S-20.21; "Use it anyway" sends `force` after an `embedding_model_unverified` refusal), and unload it (`POST /admin/embedding-model/unload`, S-15.42).
**Inputs.** The routes above.
**Outputs.** The chooser.
**Errors.** As S-20.6 and S-20.21.
**Related.** S-15.39 to S-15.42, S-20.21.

### S-20.33 Cache sizes and "clear" on the page

**Status:** planned, not yet built
**What it does.** Under Settings, System, the owner sees the caches with their sizes and total, and the free space (`GET /admin/caches`, with "Refresh" sending `refresh=1`, S-19.36); a Hugging Face row opens its contents (`GET /admin/caches/{key}`, S-19.37). Only the program's own caches can be ticked, the models folder only by hand; every other row shows its `blocked_reason`. "Clear" asks first, listing what will be deleted and that it cannot be undone, then sends `POST /admin/caches/clear` (S-19.38) and shows what was freed and any errors.
**Inputs.** The routes above.
**Outputs.** The cache view.
**Errors.** As S-20.6.
**Related.** S-19.33 to S-19.38.

### S-20.34 "Show in Explorer" on the page

**Status:** planned, not yet built
**What it does.** A local model's panel has "Show in Explorer" (named for the computer's file manager), which opens the file manager at the model's file: `POST /admin/reveal` with `{"model": "<repo>"}` for a model with a `repo`, else `{"path": <its first file>, "model": "<name>"}` (S-19.31). In Workshop's panel the second form is not offered, since paths are not shown there (S-3.9).
**Inputs.** Clicks.
**Outputs.** The file manager opened.
**Errors.** As S-20.6, with S-19.31's refusals.
**Related.** S-3.9, S-19.31, S-20.2.

### S-20.35 Favourite models on the page

**Status:** planned, not yet built
**What it does.** A star on a model's row and panel marks it as a favourite; favourites come first, in their order, in the page's model lists (S-2.30). Starring stages `[ui] favorite_models` (S-20.21) and shows once applied (the owner's decision, S-2.30).
**Inputs.** Clicks.
**Outputs.** A staged edit; the order.
**Errors.** As S-20.21.
**Related.** S-2.30, S-20.21.

### S-20.36 The log viewer

**Status:** planned, not yet built
**What it does.** The owner can see why a model failed to load from the page: a Logs view in Settings lists the log sources (`GET /admin/logs/sources`), shows the chosen one (`GET /admin/logs?source=`) and, while "Follow" is on, adds new lines as they come, and "Export" saves the logs as a file (`GET /admin/logs/export`); keys are masked in what is shown (section 21). Its address is `#/settings/logs`. It works only when the page is opened in a browser from the tray's sign-in link: the log routes are for the sign-in cookie only, and inside Workshop's panel the page's requests arrive with the key (S-21.2, C-8.4), so there the Logs view shows only a line saying to open Settings in a browser from the tray.
**Inputs.** The log routes (section 21).
**Outputs.** The log view; an exported file.
**Errors.** As S-20.6, with the log routes' refusals (section 21).
**Related.** C-8.4, S-3.6, S-3.15, S-20.4, S-20.5, S-21.2.

### S-20.37 Sharing a model's load settings as a link

**Status:** planned, not yet built
**What it does.** The owner can copy a link that carries a model's load settings; opening it on the Settings page shows those settings for that model, ready to load or save (S-20.30).
**Inputs.** A model's load settings.
**Outputs.** A link.
**Errors.** A link whose settings fail S-11.2's checks shows the problems and fills nothing.
**Related.** S-11.2, S-20.30.

### S-20.38 More Discover filters, recent searches and lists

**Status:** planned, not yet built
**What it does.** Discover gains filters by uploader, size and format, remembers recent searches, and offers ready-made lists (for example trending models).
**Inputs.** The filters.
**Outputs.** Narrower results.
**Errors.** As S-20.15.
**Related.** S-17.13, S-20.15.

### S-20.39 Low-disk warnings

**Status:** planned, not yet built
**What it does.** The page warns when the free space where models are saved (S-20.8) falls below 20 GB, and more strongly below 5 GB. **Flag: only source is Studio (for the later legal check)** (the 20 GB and 5 GB thresholds).
**Inputs.** `disk` of `GET /admin/system`.
**Outputs.** The warnings.
**Errors.** None of its own.
**Related.** S-12.10, S-20.8.

### S-20.40 "Fits on this computer" marks

**Status:** planned, not yet built
**What it does.** Each version in Discover and each local model shows whether it fits on this computer: its size × 1.15, plus 1 GB, compared with the graphics card's budget (S-12.26), using the sizes of S-17.17, the cards of `GET /admin/system` (S-12.10) and, for a version on the computer, the estimate of `POST /admin/estimate-memory` (S-12.30). **Flag: only source is Studio (for the later legal check)** (the factor 1.15 and the 1 GB). When built, these marks replace the design's rough fit badge (S-20.10, S-20.16) (the owner's decision).
**Inputs.** Sizes, cards, estimates.
**Outputs.** The marks.
**Errors.** None of their own; a size that cannot be read gives no mark.
**Related.** S-12.10, S-12.26, S-12.30, S-17.17, S-20.10, S-20.17.

### S-20.41 The scan-folder screen

**Status:** planned, not yet built
**What it does.** The owner can see the scan folders with their status (`ok`, `missing`, `permission_denied`, `unreadable`, `partial`) and how many models each holds (`settings["local.scan_dirs"].folders` in `GET /admin/config`, S-19.18); add one by typing its path, by one click on a suggested folder chip (`GET /admin/folders/suggested`, S-19.20), or by browsing in a folder window (`GET /admin/folders?path=&show_hidden=`, S-19.21 to S-19.23); switch "include subfolders"; and remove one. Each change stages `[local] scan_dirs` (S-19.15, S-20.21). A folder given with `--scan-dir` shows as "for this run only" and cannot be removed here.
**Inputs.** The routes above.
**Outputs.** Staged edits.
**Errors.** As S-20.6 and S-20.21, with S-19.16's and S-19.22's messages.
**Related.** S-1.5, S-19.15 to S-19.23, S-20.21.

### S-20.42 "Gated" and "Private" badges

**Status:** planned, not yet built
**What it does.** Discover's results and a repo's panel show "Gated" when Hugging Face's `gated` is `"auto"` or `"manual"` (its licence must be accepted on Hugging Face first) and "Private" when `private` is true, from the search and model routes (S-17.15).
**Inputs.** `gated` and `private`.
**Outputs.** The badges.
**Errors.** None of their own.
**Related.** S-17.13 to S-17.15, S-20.15, S-20.16.

### S-20.43 More controls for connections

**Status:** planned, not yet built
**What it does.** With the planned features of section 16, the page shows, when connecting, what each provider can do and its suggested models (S-16.33), prices beside each online model (S-16.34) and the catalogue's context sizes and abilities (S-16.35); and on Settings, Endpoints, lets the owner change a connection in place (S-16.36; changing its address asks for its key again, since the change clears it), edit its extra headers (S-16.38), turn it off and on (S-16.39), remove single models (S-16.40) and clear or replace its key on its own (S-16.41), each staged (S-20.21).
**Inputs.** Section 16's planned routes.
**Outputs.** Those controls.
**Errors.** As S-20.6 and S-20.21.
**Related.** S-16.33 to S-16.41, S-20.19, S-20.26.

### S-20.44 The simple test page at `/`

**Status:** planned, not yet built
**What it does.** On the "later" list: a small chat page at `/` (choose a model, type a message, watch the streamed reply with the model's thinking shown apart, and stop it) is not part of the first release; the Settings page replaces it. Until it is built, `GET /` answers as an unknown path (S-4.17).
**Inputs.** None.
**Outputs.** None.
**Errors.** As S-4.17.
**Related.** S-4.17.

## 21. Logs, monitoring and statistics

This section covers the logs the Gateway keeps and the routes that read them, the hiding of keys in what those routes return, the request monitor (recent requests and replies with their timings, kept in memory), and the speed lines written to the log. The Gateway's own log file is the contract's (C-12.5), keys never reach any log (S-3.15), and the model server log files are S-1.12's; the behaviors below name those items and describe what goes beyond them. Other monitoring is described where it lives: `/metrics` and `/slots` (S-4.12), the list of replies in progress and stopping them (S-8.19, S-8.22), loads and models in `GET /admin/status` (C-7.2, S-10.24) and the progress stream (C-7.4). The log viewer on the Settings page is S-20.36.

### S-21.1 The Gateway's own log file

**Status:** planned, not yet built
**What it does.** The Gateway writes its own log to `<home>/.runvil/logs/gateway.log` from the start, also to standard output, rotating the previous run's file at each start, as C-12.5 says; the folder is fixed and not a setting (S-2.16). Every line has keys hidden before it is written (S-3.15), with the same rules as the log routes (S-21.11 to S-21.13, S-21.26). The lines other sections name (a model server starting and becoming ready, S-1.7 and S-1.10; a failed start-up model, S-1.3; the stop sequence, S-1.24; and the like) and the speed lines (S-21.25) go to this file. `RUST_LOG` sets how much is written (C-12.5). The file can be read through the log routes (S-21.4) and is counted, never cleared, in the cache sizes (S-19).
**Inputs.** Everything the Gateway logs.
**Outputs.** `gateway.log` and its rotated copies.
**Errors.** None reported to callers. A failure before the Gateway serves goes to this file with its reason (S-1.1).
**Related.** C-12.5, S-1.1, S-2.16, S-3.15, S-19, S-21.4, S-21.25.

### S-21.2 Who may use the log routes and the request monitor

**Status:** planned, not yet built
**What it does.** `GET /admin/logs/sources`, `GET /admin/logs`, `GET /admin/logs/export`, `GET /admin/requests`, `GET /admin/requests/{id}` and `DELETE /admin/requests` answer only requests from this computer (S-3.4) that carry the Settings page's sign-in cookie (S-3.3): only the Settings page can read the request monitor and the load logs. The key alone, the Gateway's or a named key of any scope, is never enough, so programs holding the key can neither read stored conversations or logs nor clear them; programs without a key never reach them either, even with `trust_loopback` on. Inside Workshop's panel the page's requests arrive with the key, not the cookie (C-8.4), so the monitor and the log viewer work only when the page is opened in a browser from the tray's sign-in link (S-20.36). Paths in these routes (the log folder, each log's path, model names) are shown as they are: S-3.9's hiding does not apply here, as the logs themselves name files.
**Inputs.** The peer address; the request's credentials.
**Outputs.** None of its own.
**Errors.** From another computer: 403 with an empty body (S-3.4). With the key but without the cookie: 403, type `authentication_error`, code `sign_in_required`, `Only the Settings page can read this: open it in a browser from the tray.` Without any credential: 401, type `authentication_error`, code `unauthorized`, with S-3.2's message.
**Related.** C-8.4, S-3.1 to S-3.4, S-3.6, S-3.9, S-3.16, S-20.36.

### S-21.3 Which model server logs are log sources

**Status:** built, tested with the fake server only
**What it does.** The model server logs offered by the log routes are the files in `<home>/.runvil/logs` named `llama-*.log` (S-1.12) that are regular files (symbolic links and other links are skipped): the 10 most recently changed, newest first. Each has an id, `llama-server:` followed by the first 16 lower-case hexadecimal digits of the SHA-256 of its full path. An id sent by a caller is only ever compared with the ids of a list made afresh for that request; it is never turned into a path, so no file outside this list, and nothing outside the log folder, can be read.
**Flag: only source is Studio (for the later legal check)** (the 10 logs).
**Inputs.** The log folder's files.
**Outputs.** The model server sources, used by S-21.5 to S-21.10.
**Errors.** None of its own; an id that matches nothing: S-21.9.
**Related.** S-1.12, S-21.4, S-21.5, S-22.20 (the other engines' log families, planned).

### S-21.4 The Gateway's own log as a log source

**Status:** planned, not yet built
**What it does.** `gateway.log` and its rotated copies (C-12.5) in `<home>/.runvil/logs` are log sources too, with the family `gateway`, newest first, listed after the model server logs. Each has an id, `gateway:` followed by the first 16 lower-case hexadecimal digits of the SHA-256 of its full path, treated as S-21.3 says. They are read, followed and exported like the model server logs, with the same hiding of keys.
**Inputs.** The log folder's files.
**Outputs.** The Gateway's own sources.
**Errors.** As S-21.9 and S-21.10.
**Related.** C-12.5, S-21.1, S-21.3, S-21.5.

### S-21.5 The list of logs: `GET /admin/logs/sources`

**Status:** built, tested with the fake server only
**What it does.** Lists the log sources (S-21.3, S-21.4).
**Inputs.** None.
**Outputs.** 200 `{"sources": [...], "default_source_id": <id or null>, "log_dir": "<home>/.runvil/logs"}`. Each source: `{"id", "family": "llama-server" | "gateway" (and the other engines' families, planned, S-22.20), "label": <file name>, "path": <full path>, "size_bytes", "modified_at": <seconds since 1970>, "is_current": <true when a running model server writes it, or for the current gateway.log>}`. The default is the newest log of a running model server, else the newest model server log, else `gateway.log`, else `null`.
**Errors.** None of its own. Access: S-21.2.
**Related.** S-21.2 to S-21.4, S-21.6.

### S-21.6 Reading a log: `GET /admin/logs`

**Status:** built and tested with a real model
**What it does.** Returns the end of one log, so the owner can see why a model failed to load: the model server's command line (S-1.12) and its last words. With no `cursor`, or one that does not fit (S-21.7), the reply holds the log's last `lines` whole lines, taken from within its last 1 MiB (starting at a line boundary when the file is longer), with `reset: true` and `reset_reason`: `initial` (no cursor), `cursor_stale` (not a cursor this Gateway made), `rotated` (made for another file) or `truncated` (pointing past the file's end). `truncated_head` is true when lines before them were left out. The lines are prepared as S-21.8 says.
**Flag: only source is Studio (for the later legal check)** (1,000 and 2,000 lines, 1 MiB).
**Inputs.** Query `source` (a source id; left out: the default of S-21.5), `cursor` (optional), `lines` (a whole number from 1 to 2000; default 1000).
**Outputs.** 200 `{"status": "ok" | "empty" | "unreadable", "reason": <text or null>, "source_id", "path", "lines": [...], "cursor": <for the next read>, "reset", "reset_reason", "dropped_bytes", "truncated_head", "more_pending", "size_bytes"}`. The `cursor` is `c1.` followed by hexadecimal digits; it names the file and a place in it, and callers treat it as opaque.
**Errors.** `lines` that is not a whole number from 1 to 2000: 400, type `invalid_request_error`, code `malformed_request`. Others: S-21.9. Access: S-21.2.
**Related.** S-1.12, S-10.28, S-21.5, S-21.7 to S-21.9, S-20.36.

### S-21.7 Following a log with a cursor

**Status:** built, tested with the fake server only
**What it does.** A caller "follows" a log by sending back the `cursor` of its last read. When the cursor fits (this Gateway made it, for this file, and it does not point past the file's end), the reply holds only the whole lines added since: at most 512 KiB (when more was added, the older added bytes are skipped and counted in `dropped_bytes`) and at most `lines` lines (`more_pending: true` when there are more; the next read goes on from there), with `reset: false`, `reset_reason: null` and a new cursor. Nothing is pushed: following is reading again, which also works through Workshop's bridge (C-8.2).
**Flag: only source is Studio (for the later legal check)** (512 KiB).
**Inputs.** `source`, `cursor`, `lines`.
**Outputs.** The new lines and the next cursor.
**Errors.** A cursor that does not fit: answered as S-21.6 with `reset: true` and its reason, never an error.
**Related.** C-8.2, S-21.6, S-21.8.

### S-21.8 How lines are returned

**Status:** built, tested with the fake server only
**What it does.** For every read and every export: a last line without its line break is held back for the next read (so a half-written line is never shown); a line longer than 32 KiB comes as several lines; terminal colour codes (escape sequences) are removed; every line has keys hidden (S-21.11 to S-21.13, S-21.26).
**Flag: only source is Studio (for the later legal check)** (32 KiB).
**Inputs.** The log's bytes.
**Outputs.** The lines.
**Errors.** None.
**Related.** S-21.6, S-21.7, S-21.10 to S-21.13.

### S-21.9 Unknown, empty and unreadable logs

**Status:** built, tested with the fake server only
**What it does.** Says what `GET /admin/logs` answers when it cannot return lines.
**Inputs.** `source`.
**Outputs.** No log files at all: 200 with `status: "empty"`, `reason: "No log files have been written yet."` and no lines. An empty file: 200 with `status: "empty"`. A file that cannot be read: 200 with `status: "unreadable"` and the reason (keys hidden).
**Errors.** A `source` that matches no listed source: 404, type `invalid_request_error`, code `log_source_not_found`, `Unknown log source.`
**Related.** S-21.3 to S-21.6.

### S-21.10 Exporting the logs: `GET /admin/logs/export`

**Status:** built, tested with the fake server only
**What it does.** Packs the listed logs into one ZIP file for the owner to save or send. Each listed log is one member, `llama-server/<file name>` or `gateway/<file name>` (other engines' logs: S-22.20): its last 8 MiB at most, with no more than 32 MiB for all logs together, starting at a line boundary, with `[skipped the first N bytes of this log]` as its first line when the start was left out; every line is prepared as S-21.8 says. Logs that could not be read or did not fit are named (by member name only) in a member `EXPORT_WARNINGS.txt`. One export is built at a time.
**Flag: only source is Studio (for the later legal check)** (8 MiB, 32 MiB).
**Inputs.** None.
**Outputs.** 200, `Content-Type: application/zip`, `Content-Disposition: attachment; filename="runvil-gateway-logs-YYYYmmdd-HHMMSS.zip"` (the time in UTC), `Cache-Control: no-store, no-cache, must-revalidate, private`, `Pragma: no-cache`.
**Errors.** An export asked for while another is being built: 429, type `rate_limit_error`, code `log_export_running`, `A log export is already running. Wait for it to finish and try again.` Building it fails: 500, type `server_error`, code `log_export_failed`. Access: S-21.2.
**Related.** S-21.3, S-21.4, S-21.8, S-20.36.

### S-21.11 Keys hidden in logs: names, options and addresses

**Status:** built, tested with the fake server only
**What it does.** Every line a log route returns or exports, and every line of `gateway.log` (S-3.15), has these replaced by `<redacted>`, names compared ignoring letter case:
- the value after the options `--api-key`, `--hf-token`, `--token`, `--password` and `--secret`, written after a space or `=`;
- the value of `api_key`, `access_token`, `token`, `secret`, `password`, `passwd`, `authorization`, `cookie` and `sig`, written as `<name>=<value>` or `<name>: <value>`, up to the next white space, `&`, `,`, `;` or quote;
- the value after `Bearer `;
- the password in `<user>:<password>@` inside an address;
- the key shapes of S-21.13 and S-21.26.
**Flag: only source is Studio (for the later legal check)** (the lists of options and names).
**Inputs.** A line.
**Outputs.** The line with keys hidden.
**Errors.** None.
**Related.** S-3.15, S-21.12, S-21.13.

### S-21.12 Keys hidden in logs: quoted name-value pairs

**Status:** built, tested with the fake server only
**What it does.** Before S-21.11's rules: a name in double quotes that is, ignoring letter case, `api_key`, `api-key`, `apikey`, `access_token`, `hf_token`, `token`, `secret`, `password`, `passwd`, `authorization` or `cookie` (each optionally starting `x-`), then `:` with any spaces around it, then a value in double quotes (backslash escapes allowed inside): the value becomes `<redacted>`, keeping both quotes. The same with single quotes. So `{"api_key": "abc123"}` becomes `{"api_key": "<redacted>"}`, a single-quoted `hf_token` value is hidden the same way, several keys in one object are all hidden, and an object with no such name is left alone.
**Flag: only source is Studio (for the later legal check)** (the list of names).
**Inputs.** A line.
**Outputs.** The line with keys hidden.
**Errors.** None.
**Related.** S-21.11.

### S-21.13 Keys hidden in logs: well-known key shapes

**Status:** built, tested with the fake server only
**What it does.** Wherever they appear in a line, these key shapes are replaced by `<redacted>` (each prefix followed by at least 16 letters, digits, `_` or `-`, taken to the end of that run, unless a length is given):
- Hugging Face tokens, `hf_` (https://huggingface.co/docs/hub/security-tokens);
- OpenAI-style keys, `sk-`, which also covers Anthropic's `sk-ant-` (https://platform.openai.com/docs/api-reference/authentication);
- GitHub tokens, `ghp_`, `gho_`, `ghu_`, `ghs_`, `ghr_` and `github_pat_` (https://github.blog/2021-04-05-behind-githubs-new-authentication-token-formats/);
- GitLab personal access tokens, `glpat-` (https://docs.gitlab.com/ee/security/tokens/);
- Slack tokens, `xox` followed by one letter and `-` (https://api.slack.com/authentication/token-types);
- Google API keys, `AIza` followed by 35 letters, digits, `_` or `-` (https://cloud.google.com/docs/authentication/api-keys);
- AWS access key ids, `AKIA` or `ASIA` followed by 16 capital letters and digits (https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_identifiers.html);
- JSON web tokens: three base64url parts joined by `.`, the first starting `eyJ` (https://www.rfc-editor.org/rfc/rfc7519).
Two more shapes: S-21.26.
**Inputs.** A line.
**Outputs.** The line with keys hidden.
**Errors.** None.
**Related.** S-3.15, S-21.11, S-21.26.

### S-21.14 The request monitor: what it records

**Status:** built and tested with a real model
**What it does.** While `[server] request_monitor` is `true` (the default; a change takes effect from the next request, S-2.21), every request to `POST /v1/chat/completions`, `POST /v1/completions`, `POST /v1/messages` and `POST /v1/responses` whose body is a JSON object is recorded, for local and online models alike and whoever sent it (keyless requests included), from its arrival until its reply has been sent. Requests the route refuses after arrival are recorded with their error (for example a model a request asked to download, S-18.33). The record is kept in memory only: nothing is written to disk, and a restart empties it. Not recorded: embeddings, rerank, token counts, `/tokenize` and `/detokenize`, and the Gateway's own readings of model servers (S-21.25). With `request_monitor` off, new requests are not recorded and the routes still answer.
**Inputs.** The requests and their replies; `[server] request_monitor`.
**Outputs.** One row per request (S-21.15).
**Errors.** None; recording never changes a request or its reply.
**Related.** S-2.21, S-18.33, S-21.15 to S-21.25.

### S-21.15 A monitor row

**Status:** built and tested with a real model
**What it does.** Each recorded request has a row:
- `id` (`mon-` followed by 32 lower-case hexadecimal digits), `route` (the path asked), `method` (`POST`), `model` (the `model` the request sent, or `null`), `with_key` (true when the request came with the key or the sign-in cookie, false for a keyless request), `kind` (`request`);
- `status`: `running`, then `completed`, `error` or `cancelled` (S-21.19);
- `started_at`, `updated_at`, `finished_at` (seconds since 1970, with fractions; `finished_at` is `null` while running) and `duration_ms` (to the end, or to now while running);
- `prompt_preview` and `reply_preview`: the first 360 characters of the prompt (S-21.16) and of the reply (S-21.17), longer text cut to 357 characters followed by `...`; `prompt_truncated` (the preview is shorter than the prompt, or the full prompt was let go, S-21.20) and `reply_truncated` (the reply passed 12,000 characters);
- `prompt_tokens`, `completion_tokens`, `total_tokens`, `tokens_per_second`, `prompt_tokens_per_second`, `decode_ms` and `first_token_ms` (S-21.18);
- `stop_reason`: the first choice's `finish_reason`, or Anthropic's `stop_reason`; `error`: the error's message, at most 1,000 characters (cut with `...`).
**Flag: only source is Studio (for the later legal check)** (360 and 357 characters, 1,000 characters).
**Inputs.** The request and its reply.
**Outputs.** The row.
**Errors.** None.
**Related.** S-21.14, S-21.16 to S-21.21.

### S-21.16 The prompt as text

**Status:** built, tested with the fake server only
**What it does.** The monitor keeps the prompt as readable text, never the request body: an Anthropic `system` field or a Responses `instructions` field first, as `system: <text>`, then each message (or each Responses `input` item) as `<role>: <text>`, joined by blank lines. Text parts of a message are joined by line breaks; picture parts (`image_url`, `input_image`, `image`) become `[image]` and other parts `[<their type>]`; an assistant turn with tool calls and no text becomes `[tool calls]`. Old-style completions keep their `prompt` as it was (a prompt that is not text, as its JSON). Headers, keys and pictures' data are never kept.
**Inputs.** The request body.
**Outputs.** The prompt text.
**Errors.** None.
**Related.** S-21.15, S-21.20.

### S-21.17 The reply as gathered

**Status:** built and tested with a real model
**What it does.** The reply is gathered as it passes to the caller, without delaying it: chat text (`choices[0].delta.content` in a stream, `message.content` in a whole reply), old-style completion text, Anthropic `text_delta` pieces and text blocks, and Responses `output_text` pieces; each tool call adds `Tool call: <name>(<arguments>`. At most 12,000 characters are kept (cut with `...`).
**Flag: only source is Studio (for the later legal check)** (12,000 characters).
**Inputs.** The reply.
**Outputs.** The reply text.
**Errors.** None.
**Related.** S-21.15.

### S-21.18 Token counts and speeds in a row

**Status:** built and tested with a real model
**What it does.** `prompt_tokens` and `completion_tokens` come from the reply's `usage` (OpenAI's `prompt_tokens` and `completion_tokens`, or Anthropic's `input_tokens` and `output_tokens`), else from the model server's `timings` (`prompt_n` plus `cache_n`, and `predicted_n`), so a stream whose caller did not ask for usage is still counted; `null` when unknown. `total_tokens` is their sum when either is known. `tokens_per_second`, `prompt_tokens_per_second` and `decode_ms` are the model server's `timings` (`predicted_per_second`, `prompt_per_second`, `predicted_ms`), else `null`. `first_token_ms` is, for a stream, the milliseconds from the request's arrival (waiting in line included) to the first event with text; for a plain reply, `null`.
**Inputs.** The reply's `usage` and `timings`.
**Outputs.** The row's numbers.
**Errors.** None.
**Related.** C-4.2, S-21.15.

### S-21.19 How a row ends

**Status:** built, tested with the fake server only
**What it does.** A row is `running` until its reply has been sent, then:
- `completed`: the reply ended normally;
- `error`: the reply's status was not 2xx, the stream carried an `error` event, or the stream broke;
- `cancelled`: the stream carried S-8.7's `request_cancelled` event, the reply was S-8.21's 499 `request_cancelled`, or the caller went away before the reply ended (S-8.10).
**Inputs.** The reply.
**Outputs.** The row's `status`, `finished_at` and `error`.
**Errors.** None.
**Related.** S-8.7, S-8.10, S-8.21, S-21.15.

### S-21.20 What the monitor keeps

**Status:** built, tested with the fake server only
**What it does.** The monitor keeps every running row and the newest 50 finished rows, newest first, finished rows ordered by when they finished; finished rows beyond those 50 are dropped. Full prompts are kept up to 64 MiB for all rows together, newest first: an older row past that keeps only its preview, its full prompt is let go, and `prompt_truncated` becomes true.
**Flag: only source is Studio (for the later legal check)** (50 rows, 64 MiB).
**Inputs.** The rows.
**Outputs.** The kept rows.
**Errors.** None.
**Related.** S-21.15, S-21.16.

### S-21.21 Reading the monitor: `GET /admin/requests`

**Status:** built and tested with a real model
**What it does.** Shows the recent requests and what the local models are doing.
**Inputs.** None.
**Outputs.** 200 `{"status", "server_time", "active_model", "context_length", "active_requests", "queue", "enabled", "entries"}`:
- `status`: `generating` when any row is running, else `ready` when a local model is loaded, else `idle`;
- `server_time`: seconds since 1970; `active_model`: the first loaded local model's name (helper models left out), or `null`; `context_length`: its context as the model server reports it, or `null`;
- `active_requests`: how many rows are running; `queue`: `{"capacity", "active", "queued", "free"}`, the slots, running requests, waiting requests and free slots summed over the loaded local models' waiting lines (S-8.11 to S-8.13), or `null` when none is loaded;
- `enabled`: `[server] request_monitor`; `entries`: the rows (S-21.15), newest first, without their full prompt and reply.
**Errors.** None of its own. Access: S-21.2.
**Related.** S-8.11 to S-8.13, S-8.22, S-21.2, S-21.15.

### S-21.22 One request in full: `GET /admin/requests/{id}`

**Status:** built, tested with the fake server only
**What it does.** Returns one row with everything kept for it.
**Inputs.** The row's `id` in the path; query `include_prompt` (`true` or `false`, default `true`).
**Outputs.** 200, the row (S-21.15) plus `reply` (the gathered reply, S-21.17) and `prompt` (the prompt text, S-21.16, or `null` when `include_prompt=false` or the full prompt was let go, S-21.20).
**Errors.** An id the monitor does not hold: 404, type `invalid_request_error`, code `request_not_found`, `Monitor entry not found`. Access: S-21.2.
**Related.** S-21.2, S-21.15 to S-21.17, S-21.20.

### S-21.23 Clearing the monitor: `DELETE /admin/requests`

**Status:** built, tested with the fake server only
**What it does.** Drops every finished row; running rows stay and are recorded to their end.
**Inputs.** None.
**Outputs.** 200 `{"cleared": true}`.
**Errors.** None of its own. Access: S-21.2.
**Related.** S-21.2, S-21.14.

### S-21.24 The monitor id on replies

**Status:** built, tested with the fake server only
**What it does.** Every reply to a recorded request carries the header `X-Runvil-Monitor-Id: <the row's id>`, so the owner can find the row of a reply a program got (S-21.22). It is separate from `X-Runvil-Request-Id` (S-8.17), which names the request for stopping it.
**Inputs.** A recorded request.
**Outputs.** The header.
**Errors.** None.
**Related.** S-8.17, S-21.15, S-21.22.

### S-21.25 Speed lines in the log

**Status:** built, tested with the fake server only
**What it does.** Every `[local] stats_interval_seconds` seconds (default 10; 0 turns it off; a change applies at once, S-2.23), for each loaded local model run by llama.cpp (models on other engines: S-22.23, on the "later" list), the Gateway reads its model server's `GET /metrics` (with the model server's key, a 3-second limit) and, when `llamacpp:requests_processing` is above 0, its `GET /slots`. From `/metrics` it reads the `llamacpp:<name> <value>` lines (labels in braces ignored) `tokens_predicted_total`, `prompt_tokens_total`, `n_decode_total`, `requests_processing` and `requests_deferred`; from `/slots`, the sum of `next_token[0].n_decoded` over the slots with `is_processing` true. From two readings of the same running model server (the first reading after a load writes nothing), it writes one information line to the log (S-21.1): `model_speed`, with `model` (the model's name) and `generated_tokens_per_second=<g> prompt_tokens_per_second=<p> running=<requests_processing> waiting=<requests_deferred> decode_calls_per_second=<d>`. `g` is the tokens generated per second by the slots at work (from `/slots`), else from the growth of `tokens_predicted_total` (which the model server moves only when a reply ends), and is left out when neither grew; `p` is the growth of `prompt_tokens_total` per second, left out when it did not grow; `d` is the growth of `n_decode_total` per second. Numbers have one decimal. Nothing is written when nothing was generated, no prompt was read, nothing runs or waits, and the decode count did not move. These readings are not requests: the request monitor does not record them (S-21.14), and they never hold up or change a caller's request. Model servers are started with statistics on (S-11), so only a model whose own options turn them off has no speed lines.
**Flag: only source is Studio (for the later legal check)** (10 seconds, 3 seconds).
**Inputs.** `[local] stats_interval_seconds`; each loaded local model's `/metrics` and `/slots`.
**Outputs.** Speed lines in `gateway.log`.
**Errors.** A reading that fails is skipped; after 3 failures in a row for a model, a debug line `model speed: reading /metrics keeps failing, still trying`. Never reported to callers.
**Related.** S-2.23, S-4.12, S-11, S-21.1, S-21.14.

### S-21.26 Keys hidden in logs: Groq and xAI key shapes

**Status:** planned, not yet built
**What it does.** Two more common key shapes are replaced by `<redacted>` as S-21.13's are: Groq keys, `gsk_` (https://console.groq.com/docs/quickstart), and xAI keys, `xai-` (https://docs.x.ai/docs/overview), each followed by at least 16 letters, digits, `_` or `-`.
**Inputs.** A line.
**Outputs.** The line with keys hidden.
**Errors.** None.
**Related.** S-3.15, S-21.13.

## 22. Other engines

Besides llama.cpp, the Gateway can serve local models through other engines: SGLang and vLLM, which run full Hugging Face models (not GGUF) fast on NVIDIA cards, and an engine for the AI chip (NPU) of AMD Ryzen AI processors. None of them is installed until the owner installs it with one click; on Windows, SGLang and vLLM run inside a private Linux environment under WSL that the Gateway sets up for itself. Everything here is planned and describes only what the owner and programs see; an engine model is otherwise a local model like any other (sections 9, 10 and 21), and the differences are listed below.

### S-22.1 The engines, and what each needs

**Status:** planned, not yet built
**What it does.** Three engines can be added beside llama.cpp, each with an id used in routes and settings:

| Id | Name | Serves | Runs on | Needs |
|---|---|---|---|---|
| `sglang` | SGLang | Full Hugging Face models (safetensors weights with a `config.json`) | Linux; Windows through WSL (S-22.9) | An NVIDIA card of compute capability 8.0 or newer (2020's Ampere generation onward) and an NVIDIA driver of version 580 or newer (S-22.8) |
| `vllm` | vLLM | Full Hugging Face models, as SGLang | Linux; Windows through WSL, NVIDIA only | An NVIDIA card of compute capability 7.0 or newer, or on Linux an AMD card vLLM supports with ROCm (S-22.13) |
| `npu` | AMD NPU | Small models made for the NPU, from the NPU engine's own catalog (S-22.19) | Windows | An AMD Ryzen AI processor with an NPU the engine supports, and AMD's NPU driver (S-22.18) |

None is offered on macOS. llama.cpp stays the engine of every GGUF model, and nothing about llama.cpp models changes when an engine is installed. Every engine and everything it downloads is placed in the program's own folder, under `<cache_dir>/engines/<id>` (S-2.16), with the NPU engine's models under `<model_storage_dir>/npu`. The Gateway never uses, changes, updates or removes a copy of SGLang, vLLM, Python, Lemonade, FastFlowLM or a WSL distribution that the owner or another program installed; nothing is installed, replaced or deleted except by an install, roll back or removal the owner starts (S-22.3, S-22.6, S-22.7, S-22.11).
SGLang's driver minimum is the one CUDA 13 needs (NVIDIA's CUDA Toolkit release notes, https://docs.nvidia.com/cuda/cuda-toolkit-release-notes/index.html). vLLM's card minimums are vLLM's own (https://docs.vllm.ai/en/latest/getting_started/installation/gpu.html).
**Flag: only source is Studio (for the later legal check)** (SGLang's compute capability 8.0 minimum; SGLang offered for NVIDIA cards only).
**Inputs.** None.
**Outputs.** The engines `GET /admin/engines` lists (S-22.2).
**Errors.** None of its own.
**Related.** S-2.16, S-12, S-13, S-22.2 to S-22.19.

### S-22.2 The engine list: `GET /admin/engines`

**Status:** planned, not yet built
**What it does.** Shows each engine of S-22.1, whether this computer can run it and why not, whether it is installed, and the engine job (S-22.4). Reachable from this computer only (S-3.4), with the key or the sign-in cookie (S-3.6). Answering runs no installer and starts no engine; the hardware is looked at once per run, as for llama.cpp (S-13.5), plus the NVIDIA driver version `nvidia-smi` reports and, on Windows, the Windows version and whether WSL is installed.
**Inputs.** None.
**Outputs.** 200 `{"engines": [...], "wsl_environment": <object or null>, "job": <the engine job, S-22.4>}`. Each engine: `{"id", "name", "supported": <bool>, "unsupported_reason": <text or null>, "needs_wsl": <bool>, "installed": <bool>, "version": <installed version or null>, "available_version": <the version this Gateway installs>, "update_available": <installed and the versions differ>, "rollback_version": <the previous install's version, or null>, "download_bytes": <about how much an install downloads>, "models_running": [<names of models running on it>]}`. `wsl_environment` (Windows only; `null` elsewhere): `{"wsl_installed": <bool>, "restart_needed": <bool, S-22.9>, "installed": <the private environment exists, S-22.10>, "size_bytes": <its size on disk, or null>}`.
**Errors.** None of its own. Another computer: 403 (S-3.4). Keyless: 401 (S-3.2).
**Related.** S-3.2, S-3.4, S-3.6, S-13.5, S-22.1, S-22.4, S-22.8 to S-22.10.

### S-22.3 Installing an engine: `POST /admin/engines/{id}/install`

**Status:** planned, not yet built
**What it does.** Starts installing the engine in the background (the "Install engine" button) and answers at once. The steps, each shown in the job (S-22.4): the hardware check (S-22.8, S-22.13 or S-22.18), before anything is downloaded or changed; on Windows for SGLang and vLLM, WSL and the private environment (S-22.9, S-22.10) when they are not there yet; the free-space check; the downloads, each checked against a published or pinned checksum, so an unchecked file is never installed; the install into a new folder beside the current one; and the checks that the new install works (every package present, the card reachable from the engine, the engine starting and printing its version). Only then does the new install become the active one, and the one it replaces is kept for roll back (S-22.7); an older kept install is removed. A failure or a cancel (S-22.5) leaves the active install, if any, exactly as it was, and removes what the failed install had put down. Installing an engine that is already installed installs `available_version` again in the same way (an update when the versions differ).
**Inputs.** The engine id in the path; a JSON body, may be empty: `confirm_large` (boolean; needed when `download_bytes` is over 1,000,000,000 bytes, as for llama.cpp, S-13.10) and `allow_wsl_install` (boolean; needed on Windows when WSL is not installed, since installing it changes Windows settings, S-22.9).
**Outputs.** 200 `{"started": true, "job": <job>}`.
**Errors.** In order, each with the envelope (C-11.1): an id not in S-22.1: 404, `invalid_request_error`, `engine_not_found`, `Unknown engine "<id>". Engines: sglang, vllm, npu.`; a body field of the wrong kind: 400 `malformed_request`; an engine job already running: 409 `engine_job_running`, `An engine job is already running (<operation> <engine>); wait for it or cancel it.`; this computer cannot run it: 409 `engine_unsupported` with the reason of S-22.8, S-22.13 or S-22.18; a large download not confirmed: 409 `large_download_unconfirmed`, `Installing <name> downloads about <N> GB; ask again with confirm_large to go ahead.`; WSL missing and `allow_wsl_install` not true: 409 `wsl_install_unconfirmed`, `<name> runs inside WSL, which is not installed. Installing it shows one Windows permission prompt and may need a restart; ask again with allow_wsl_install to go ahead.`; a model running on this engine (an update): 409 `engine_in_use`, `<N> model(s) run on <name>; unload them first.` Failures after the start end the job with `error` (S-22.4), among them too little free space (`insufficient_disk_space`, with the space needed and free). Keyless: 401; another computer: 403.
**Flag: only source is Studio (for the later legal check)** (the sizes behind `download_bytes`: about 4.4 GB for SGLang's first install, of which about 357 MB for the Ubuntu image, about 17 MB for the `uv` installer and about 4 GB for about 200 packages).
**Related.** C-11.1, S-3.4, S-3.6, S-13.10, S-22.2, S-22.4, S-22.5, S-22.7 to S-22.10, S-22.13, S-22.18.

### S-22.4 The engine job, and its progress

**Status:** planned, not yet built
**What it does.** One engine job runs at a time, for all engines together (they share the private environment): an install, a roll back, a removal, or a removal of the private environment. It is shown in `GET /admin/engines` as `{"engine": <id or "wsl-environment">, "operation": "install" | "rollback" | "remove", "state": "idle" | "running" | "success" | "error" | "cancelled" | "restart_needed", "phase", "message", "progress": <0 to 1, or null when not known>, "error": <text or null>, "started_at", "finished_at"}`, `idle` with nulls before the first job. `phase` is one of `checking`, `installing-wsl`, `preparing-environment`, `downloading`, `installing`, `testing`, `finishing`, `removing`; `message` says the step in words (for example `Downloading SGLang's packages (1.2 of 4.1 GB)`); `progress` follows the bytes while downloading. `restart_needed` ends an install that must wait for a Windows restart (S-22.9). The job also feeds the progress summary (C-7.4, S-10.23): busy, with the text `Installing <name>` or `Installing <name> <p>%` (whole percent), and `Removing <name>`; the text never holds a path or a key. The job's own log is S-22.21.
**Inputs.** None.
**Outputs.** The job; progress events.
**Errors.** None of its own.
**Related.** C-7.4, S-10.23, S-22.2, S-22.3, S-22.5 to S-22.7, S-22.11, S-22.21.

### S-22.5 Cancelling an install: `POST /admin/engines/{id}/cancel`

**Status:** planned, not yet built
**What it does.** Stops the running install of that engine as soon as its current step allows; the job ends `cancelled`, what the install had put down is removed, and the active install, if any, is left exactly as it was. WSL itself, once Windows has installed it, stays installed. Cancelling when no install of that engine runs does nothing and succeeds.
**Inputs.** The engine id.
**Outputs.** 200 `{"cancelled": <true when a running install was asked to stop>}`.
**Errors.** Unknown id: 404 `engine_not_found`. Keyless: 401; another computer: 403.
**Related.** S-22.3, S-22.4.

### S-22.6 Removing an engine: `DELETE /admin/engines/{id}`

**Status:** planned, not yet built
**What it does.** Deletes the engine's active install and its kept previous install (and, for the NPU engine, asks whether to keep its downloaded models: they are kept unless `remove_models` is true). Models set to run on it stay in `gateway.toml` and can no longer be loaded until it is installed again (S-22.14). With `force`, models running on it are unloaded first (as an unload with `force`, S-10.8). Removing SGLang or vLLM leaves the private environment (S-22.10) in place for the other.
**Inputs.** The engine id; query `force` and `remove_models` (`true` or `false`, default `false`).
**Outputs.** 200 `{"started": true, "job": <job>}`; the job ends `success`, and the engine reads `installed: false`.
**Errors.** Unknown id: 404 `engine_not_found`. Not installed: 409 `engine_not_installed`, `<name> is not installed.` An engine job running: 409 `engine_job_running`. A model running on it and no `force`: 409 `engine_in_use`, `<N> model(s) run on <name>; unload them first, or remove with force.` Keyless: 401; another computer: 403.
**Related.** S-10.8, S-22.4, S-22.10, S-22.14, S-22.19.

### S-22.7 Going back to the previous install: `POST /admin/engines/{id}/rollback`

**Status:** planned, not yet built
**What it does.** Makes the kept previous install (S-22.3) the active one again and removes the install that was active, so there is then nothing more to go back to (`rollback_version` becomes `null`). Models load with the restored version from their next load.
**Inputs.** The engine id; query `force` (as S-22.6).
**Outputs.** 200 `{"started": true, "job": <job>}`.
**Errors.** Unknown id: 404 `engine_not_found`. No previous install: 409 `engine_rollback_unavailable`, `There is no earlier <name> install to go back to.` An engine job running: 409 `engine_job_running`. A model running on it and no `force`: 409 `engine_in_use`. Keyless: 401; another computer: 403.
**Related.** S-22.3, S-22.4, S-22.6.

### S-22.8 SGLang's hardware check

**Status:** planned, not yet built
**What it does.** Before anything is downloaded, and on Windows before WSL is looked at or touched, SGLang is checked against S-22.1: Linux, or Windows 10 version 21H2 or newer, or Windows 11, on a 64-bit Intel or AMD processor (the Windows versions NVIDIA supports for CUDA under WSL, https://docs.nvidia.com/cuda/wsl-user-guide/index.html); at least one NVIDIA card of compute capability 8.0 or newer; and an NVIDIA driver of version 580 or newer. The same check makes `supported` and `unsupported_reason` in `GET /admin/engines` (S-22.2). On a computer without such a card, such as the owner's laptop (Intel Arc 140V), SGLang reads `supported: false`.
**Flag: only source is Studio (for the later legal check)** (the check comes before WSL; compute capability 8.0).
**Inputs.** The system, the cards and the driver version.
**Outputs.** `supported`, `unsupported_reason`.
**Errors.** The reasons: `Requires an NVIDIA GPU with compute capability 8.0 or newer and driver 580 or newer.`; `Requires Windows 10 version 21H2 or newer on a 64-bit Intel or AMD processor.`; `SGLang is not available on macOS.`
**Related.** S-12.3, S-13.5, S-22.1, S-22.2, S-22.3.

### S-22.9 SGLang and vLLM on Windows: WSL

**Status:** planned, not yet built
**What it does.** On Windows, SGLang and vLLM run inside WSL (Microsoft's Windows Subsystem for Linux). When an install finds WSL missing (and `allow_wsl_install` was sent, S-22.3), the Gateway installs it with Microsoft's own command, `wsl --install --no-distribution` (https://learn.microsoft.com/windows/wsl/basic-commands), which shows one Windows permission prompt; no Linux distribution of Microsoft's is added. When Windows says a restart is needed, the job ends `restart_needed` with the message `Windows needs a restart to finish installing WSL. Restart the computer, then click Install again.`, and `wsl_environment.restart_needed` is true until then. Known problems end the job with their own message: virtualization turned off in the computer's firmware (`Turn on virtualization (VT-x or AMD-V) in the computer's BIOS or UEFI settings, then try again.`), Windows features WSL needs that are missing or turned off, the permission prompt refused, and WSL blocked by an organisation's policy. Turning features on or changing firmware settings is left to the owner.
**Inputs.** The install.
**Outputs.** WSL installed, or the job's message.
**Errors.** As above; each ends the job with `error` (or `restart_needed`) and changes nothing else.
**Related.** S-22.3, S-22.4, S-22.8, S-22.10.

### S-22.10 The private Linux environment

**Status:** planned, not yet built
**What it does.** On Windows, SGLang and vLLM are installed into a Linux environment of the Gateway's own: a WSL distribution named `runvil-gateway`, made from a fixed Ubuntu 24.04 image downloaded from Ubuntu's published WSL images and checked against its checksum, with its disk stored in `<cache_dir>/engines/wsl`. It is created by the first such install and shared by both engines. The Gateway may ask WSL which distributions exist (so as not to clash with a name), but it never starts, changes, reads inside or removes any distribution but its own, and never changes WSL's own settings. Before installing an engine there, it checks that the NVIDIA driver reaches inside the environment; when it does not, the job ends `error` with `The NVIDIA driver is not visible inside WSL. Update the NVIDIA driver for Windows, then try again.`
**Flag: only source is Studio (for the later legal check)** (Ubuntu 24.04).
**Inputs.** The install.
**Outputs.** The private environment; `wsl_environment.installed`.
**Errors.** A failed download, a checksum mismatch, or a failed import end the job with `error`, and a half-made environment is removed.
**Related.** S-2.16, S-22.3, S-22.9, S-22.11.

### S-22.11 Removing the private environment: `DELETE /admin/engines/wsl-environment`

**Status:** planned, not yet built
**What it does.** Removes the Gateway's own WSL distribution and its disk folder, and with them every engine installed there (SGLang and vLLM read `installed: false`). WSL itself and every other distribution are left untouched. With `force`, models running on those engines are unloaded first.
**Inputs.** Query `force` (as S-22.6).
**Outputs.** 200 `{"started": true, "job": <job>}`.
**Errors.** Not on Windows, or no private environment: 409 `wsl_environment_not_installed`, `There is no private WSL environment to remove.` An engine job running: 409 `engine_job_running`. A model running on SGLang or vLLM and no `force`: 409 `engine_in_use`. Keyless: 401; another computer: 403.
**Related.** S-22.4, S-22.6, S-22.10.

### S-22.12 SGLang on Linux

**Status:** planned, not yet built
**What it does.** On Linux, SGLang is installed straight into `<cache_dir>/engines/sglang`, with no WSL, by the same steps, checks, cancel, roll back and removal (S-22.3 to S-22.7). Nothing is installed outside the program's folder and no system package is changed; when a system part SGLang needs is missing (for example a compiler), the job ends `error` naming it, for the owner to install.
**Flag: only source is Studio (for the later legal check)** (the version installed: SGLang 0.5.20 with PyTorch built for CUDA 13, every package pinned by checksum; on Windows the same inside the private environment).
**Inputs.** The install.
**Outputs.** SGLang installed.
**Errors.** As S-22.3 and S-22.4.
**Related.** S-22.3 to S-22.8.

### S-22.13 vLLM

**Status:** planned, not yet built
**What it does.** vLLM is installed, updated, cancelled, rolled back and removed as SGLang is (S-22.3 to S-22.7, S-22.9 to S-22.12), at a fixed version pinned by checksum. Its hardware check: Linux with an NVIDIA card of compute capability 7.0 or newer and a driver the pinned version needs, or with an AMD card vLLM supports with ROCm; or Windows (as S-22.8's Windows versions) through WSL with such an NVIDIA card. AMD cards are not offered under WSL.
**Inputs.** The install.
**Outputs.** vLLM installed.
**Errors.** As S-22.3. Unsupported reasons: `Requires an NVIDIA GPU with compute capability 7.0 or newer, or on Linux an AMD GPU supported by vLLM with ROCm.`; `vLLM is not available on macOS.`
**Related.** S-22.1, S-22.3 to S-22.12.

### S-22.14 Choosing the engine for a model: `engine`

**Status:** planned, not yet built
**What it does.** Which engine runs a local model is its `engine` setting: `llama-cpp` (the default), `sglang`, `vllm` or `npu`. It is a key of the model's `[[local_model]]` entry (staged and applied as any setting, S-2.7, S-2.9) and a load setting the load route takes (S-10.5, S-11.1), remembered as S-10.6 says. What the model's `source` means follows the engine: with `llama-cpp` a GGUF file or `org/repo:QUANT` (sections 9 and 18); with `sglang` or `vllm` a Hugging Face repo `org/repo` (its full weights, downloaded whole on first load, S-18.43) or a folder on this computer holding a `config.json` and its weights (S-19.42); with `npu` a model name from the NPU engine's catalog (S-22.19). A full model with no `engine` set, found on disk (S-19.42, S-19.44), is listed but cannot be loaded until an engine is chosen. For an engine model, the load settings are `engine`, `context` (the longest context, passed to the engine; left out: the engine's own choice), `gpus` (S-22.15), `extra_args` (passed to the engine after its own options) and `env`; the llama.cpp-only settings of S-11.1 are refused.
**Inputs.** `engine` in the entry or the load route body; the model's `source`.
**Outputs.** The engine each load uses; `engine` in the model's details (S-9.17) and rows (S-22.16).
**Errors.** As S-10.28's `invalid_load_settings` (400), every problem listed: `local_model "<name>".engine: one of llama-cpp, sglang, vllm, npu`; `` `<setting>` is a llama.cpp setting and does not apply to models on <name> ``. At load: the engine not installed: 409, `invalid_request_error`, `engine_not_installed`, `` `<model>` runs on <name>, which is not installed. Install it first (POST /admin/engines/<id>/install). ``; a source the engine cannot serve (a GGUF file on SGLang or vLLM, a full model on llama.cpp): 400 `engine_format_mismatch`, `` `<model>` is a <GGUF | full | NPU> model; <name> cannot serve it. ``; a full model with no engine: 400 `engine_required`, `` `<model>` is a full model; set its engine to sglang or vllm. ``; this computer cannot run the engine any more (for example a card removed): 409 `engine_unsupported` with S-22.8's reason. None of these marks the model `failed`.
**Related.** S-2.7, S-2.9, S-9.17, S-10.5, S-10.6, S-10.28, S-11.1, S-18.43, S-19.42, S-19.44, S-22.15, S-22.16, S-22.19.

### S-22.15 Loading and unloading a model on an engine

**Status:** planned, not yet built
**What it does.** A model on an engine loads, unloads and makes room as any local model (S-10): by the load and unload routes, by a request when `load_on_request` is on, by the start-up profile, and by idle unload (`idle_unload_save_slots` does not apply: conversations are not saved). A load downloads the model's files first when needed (S-18.43), then starts the engine (inside the private environment on Windows) and waits until it answers its health check; the model is then `ready`. The first start of a model can take a long time while the engine prepares itself for the card: the load fails only after 1 hour with no new output from the engine, or 4 hours in all (these replace S-1.11's limits for engine models). While it starts, the progress summary shows `Starting <name>` (S-10.23) and `GET /admin/load-progress` has `fraction: null` until the model is ready. The engine runs on the cards in `gpus`, numbered as `GET /admin/system` numbers them (S-12.10; under WSL the Gateway matches them to WSL's own numbers), or on every card it can use when `gpus` is left out; it may use at most `[local] vram_fraction` of each card's memory (S-12), and making room (S-10.11, S-10.12) counts that share as the model's use of each of those cards. An unload stops every process of the engine for that model, in the private environment too. Models on engines also load and unload during a llama.cpp update or switch, which concerns llama.cpp models only (S-13.27).
**Flag: only source is Studio (for the later legal check)** (1 hour without output, 4 hours in all).
**Inputs.** As S-10.
**Outputs.** As S-10: the load route's answer, the model's state, `evicted`.
**Errors.** As S-10.28; an engine that exits during its start, or stays silent or slow past the limits, is `model_load_failed` (502) with the engine's last 20 log lines, keys hidden (S-22.22).
**Related.** S-1.11, S-10, S-10.23, S-10.28, S-12, S-12.10, S-13.27, S-18.43, S-22.14, S-22.22.

### S-22.16 Engine models in the lists and the status

**Status:** planned, not yet built
**What it does.** A ready engine model is listed in `GET /v1/models` as any local model (S-9.1, S-9.2): `context` is the context the engine reports it runs with (always above 0, or the model is left out, C-5.2), and `thinking` follows S-6.21 from the model's own chat template. Every engine model's entry in `GET /v1/models`, `GET /admin/status` (S-10.25) and `GET /admin/library` (S-9.7) also carries `engine` (the id; `llama-cpp` for llama.cpp models). In the library, full models found on disk have `quant: null`, and NPU models `added_by: "npu"`. An engine model's states are those of S-10.1.
**Inputs.** The engine models.
**Outputs.** The entries and rows with `engine`.
**Errors.** None of its own.
**Related.** C-5.1, C-5.2, S-6.21, S-9.1, S-9.2, S-9.7, S-10.1, S-10.25.

### S-22.17 Requests to an engine model

**Status:** planned, not yet built
**What it does.** Engine models answer `POST /v1/chat/completions` and `POST /v1/completions` (streamed or not), with the same checks before the model is used (S-5.1), recommended sampling and sampling defaults (S-6), tool-call repair (S-7), keep-alives, waiting and cancelling (S-8), and the contract's stream format (C-4.2), so the Harness client works with them unchanged. The request monitor records them (S-21.14): token counts come from the reply's `usage` (S-21.18); the speed fields that come from llama.cpp's `timings` are `null`; `first_token_ms` is measured as usual. Requests to engine models count in `GET /admin/requests`' `active_model`, `context_length` and `queue` as local models do (S-21.21).
**Inputs.** Chat and completion requests naming an engine model.
**Outputs.** The engine's answer, relayed.
**Errors.** Any other model route naming an engine model (Anthropic messages and token counts, Responses, embeddings, rerank, `/tokenize`, `/detokenize`, `/props`, `/slots`, `/metrics`): 400, `invalid_request_error`, `engine_route_unsupported`, `` `<model>` runs on <name>, which answers only chat completions and completions. ``
**Related.** C-4.2, S-5.1, S-6, S-7, S-8, S-21.14, S-21.18, S-21.21.

### S-22.18 The AMD NPU engine

**Status:** planned, not yet built
**What it does.** The `npu` engine runs small models on the AI chip of AMD Ryzen AI processors, which uses less power than the graphics card. It is AMD's Lemonade server with its FastFlowLM backend (https://github.com/lemonade-sdk/lemonade, https://github.com/FastFlowLM/FastFlowLM), installed into `<cache_dir>/engines/npu` with the steps, checks, cancel, roll back and removal of S-22.3 to S-22.7 (no WSL). Its hardware check: Windows, an AMD Ryzen AI processor whose NPU FastFlowLM supports, and AMD's NPU driver at the version FastFlowLM's documentation requires. On other processors, the owner's laptop's Intel NPU among them, it reads `supported: false`.
**Inputs.** The install.
**Outputs.** The NPU engine installed.
**Errors.** As S-22.3. Unsupported reasons: `Requires an AMD Ryzen AI processor with a supported NPU.`; `Requires AMD's NPU driver <version> or newer.`; `The NPU engine is available on Windows only.`
**Related.** S-22.1, S-22.3 to S-22.7, S-22.19.

### S-22.19 NPU models: `GET /admin/engines/npu/models`

**Status:** planned, not yet built
**What it does.** Lists the models of the NPU engine's own catalog, each with whether it is downloaded; a model is downloaded with `POST /admin/engines/npu/download` (shown in the download list, S-18.16, and cancelled as any download, S-18.17) into `<model_storage_dir>/npu`. Downloaded NPU models appear in the library (S-9.7, `engine: "npu"`) and load, answer and unload as S-22.15 and S-22.17 say (no card is used, so `gpus` and `vram_fraction` do not apply), and are removed with Remove from disk (S-19.24). The NPU engine must be installed for both routes.
**Inputs.** `POST /admin/engines/npu/download` with `{"model": "<catalog name>"}`.
**Outputs.** 200 `{"models": [{"name", "size_bytes", "context", "downloaded"}]}`; the download: 202 with the download job (S-18.15).
**Errors.** Not installed: 409 `engine_not_installed`. A name not in the catalog: 404 `model_not_found`. Too little space: `insufficient_disk_space` (S-18.20). Keyless: 401; another computer: 403.
**Related.** S-9.7, S-18.15 to S-18.17, S-18.20, S-19.24, S-22.15, S-22.17, S-22.18.

### S-22.20 Engine logs as log sources

**Status:** planned, not yet built
**What it does.** Each start of an engine model writes a log, as a model server start does (S-1.12): `<home>/.runvil/logs/<id>-<safe name>-<n>.log` (`sglang-`, `vllm-` or `npu-`), where `<n>` tells starts apart. Its first line is `# <program> <arguments>` with keys never in it (S-22.22), and every line the engine writes follows. These files are log sources (S-21.3) in families `sglang`, `vllm` and `npu`, and the engine jobs' logs (S-22.21) in family `engine-install`: per family, the 10 most recently changed regular files, newest first, listed after the model server logs and before `gateway.log` (S-21.4), with ids `<family>:` followed by the first 16 lower-case hexadecimal digits of the SHA-256 of the full path, treated as S-21.3 says. A running engine model's log counts as a running model server's for `is_current` and the default source (S-21.5). They are read, followed and exported as S-21.6 to S-21.10 say; in the export each is the member `<family>/<file name>`.
**Inputs.** The log folder's files.
**Outputs.** The extra sources in `GET /admin/logs/sources`, `GET /admin/logs` and the export.
**Errors.** As S-21.9 and S-21.10.
**Related.** S-1.12, S-21.3 to S-21.10, S-22.21, S-22.22.

### S-22.21 Engine job logs

**Status:** planned, not yet built
**What it does.** Each engine job (S-22.4) writes `<home>/.runvil/logs/engine-install-<id>.log` (`<id>` the engine or `wsl-environment`), emptied when a new job for it starts: the time and step of each phase, the commands run (keys never in them), their output, and the outcome. A job's `error` names the file, so the owner can open it in the log viewer (S-20.36, family `engine-install`, S-22.20).
**Inputs.** The engine jobs.
**Outputs.** The job log.
**Errors.** None reported to callers.
**Related.** S-20.36, S-22.4, S-22.20.

### S-22.22 Keys stay out of engine command lines and logs

**Status:** planned, not yet built
**What it does.** Each engine start gets a new random key, as a model server does (S-1.7), and the Gateway's Hugging Face token (S-2.25) when the model needs one; both reach the engine only through its environment, never its command line, so neither is in a log's first line or in the process list. Every line of an engine's log and of a job log, when read, followed or exported, and the log lines quoted in load errors, have keys hidden by S-21.11 to S-21.13 and S-21.26, as model server logs do. The Gateway's own key and callers' headers never reach an engine.
**Inputs.** Engine starts; log lines.
**Outputs.** Logs and command lines without keys.
**Errors.** None.
**Related.** S-1.7, S-2.25, S-3.15, S-21.11 to S-21.13, S-21.26, S-22.15, S-22.20, S-22.21.

### S-22.23 Speed lines for engine models

**Status:** planned, not yet built
**What it does.** On the "later" list (owner's standing rule: no extras): not part of the first release. Until it is built, SGLang, vLLM and NPU models write no speed lines (S-21.25 covers llama.cpp models only). What it would add: every `[local] stats_interval_seconds` (S-21.25), each loaded SGLang or vLLM model's engine is read at its own `/metrics` with the same limits as S-21.25, and the same `model_speed` line is written to `gateway.log` from two readings: `generated_tokens_per_second` from the growth of the generated-token counter (`sglang:generation_tokens_total`, `vllm:generation_tokens_total`), `prompt_tokens_per_second` from the prompt-token counter (`sglang:prompt_tokens_total`, `vllm:prompt_tokens_total`), `running` and `waiting` from the running and waiting request gauges (`sglang:num_running_reqs` and `sglang:num_queue_reqs`; `vllm:num_requests_running` and `vllm:num_requests_waiting`); `decode_calls_per_second` is left out. Names are those of SGLang's and vLLM's metrics documentation (https://docs.sglang.ai/references/production_metrics.html, https://docs.vllm.ai/en/latest/usage/metrics.html). The same rules apply for when nothing is written and for failed readings. NPU models write no speed lines.
**Inputs.** `[local] stats_interval_seconds`; each engine's `/metrics`.
**Outputs.** Speed lines in `gateway.log`.
**Errors.** As S-21.25.
**Related.** S-21.1, S-21.25.

### S-22.24 Engine processes when the Gateway starts and stops

**Status:** planned, not yet built
**What it does.** Engine processes are recorded with the model servers (S-1.14), end with the Gateway as model servers do (S-1.22, S-1.23, S-1.24), and those left by an earlier Gateway that crashed are stopped at the next start by S-1.15's rules, so a process that is not provably one the Gateway started is never touched. An engine model whose engine dies while it is `ready` is treated as S-1.17 and S-1.18 say. A running engine job is stopped by the Gateway's stop as a cancel (S-22.5).
**Inputs.** Gateway start and stop; engine processes.
**Outputs.** No engine process outlives the Gateway.
**Errors.** None reported to callers.
**Related.** S-1.14, S-1.15, S-1.17, S-1.18, S-1.22 to S-1.24, S-22.5.

### S-22.25 Engines on the Settings page

**Status:** planned, not yet built
**What it does.** The Settings page has an Engines screen at `#/settings/engines` (placed there until the owner's layout says otherwise, S-20.7) that shows `GET /admin/engines` (S-22.2): each engine with its state, version and why it cannot run here; "Install engine" (S-22.3), asking first in the page's own panel when the download is large or WSL must be installed, and sending `confirm_large` and `allow_wsl_install`; the job's message and progress while it runs, asked every second (S-22.4), with Cancel (S-22.5); "Roll back" when a previous install is kept (S-22.7); "Remove engine" (S-22.6) and, on Windows, "Remove WSL environment" (S-22.11), each after a confirmation in the page's own panel; and the NPU catalog with Download (S-22.19). On a model's panel (S-20.10), the engine can be chosen among the installed engines that can serve it (S-22.14), staged as any setting. It works in a browser and in Workshop's panel alike.
**Inputs.** The routes named.
**Outputs.** The screen.
**Errors.** Each route's error `message` is shown.
**Related.** S-20.4, S-20.6, S-20.7, S-20.10, S-22.2 to S-22.7, S-22.11, S-22.14, S-22.19.
