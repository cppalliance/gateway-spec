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
