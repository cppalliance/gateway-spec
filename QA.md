# QA checklist: what has not been tried for real

This file lists every behavior of [SPEC.md](SPEC.md) and [COMPATIBILITY.md](COMPATIBILITY.md) that has never been tried on real hardware, a real operating system, a real model or a real paid service, as a checklist for a QA engineer (REQUIREMENTS.md R-38, R-87).

**Only one machine has been used so far:** the owner's laptop (Windows 11, Intel Core Ultra with Intel Arc 140V graphics built into the processor, run through llama.cpp's Vulkan build, 16 GB RAM, no NVIDIA or AMD card, WSL not installed, no paid API keys). Everything the earlier proof of concept tried for real was tried there. Everything else is in this file.

## How to use this file

- Items are grouped by **what the tester needs**, so someone with one kind of setup (an NVIDIA computer, a Mac, a paid key, Workshop installed, ...) can do a whole group in one sitting. Group A needs nothing special; several of its items can also become real tests in the new Gateway's own real suite on the owner's laptop.
- Each item has an ID `Q-<n>`, the `S-`, `C-` or `E-` IDs it covers, what it is, what is needed, the steps, what should happen, and a **priority**: **high** = most users will meet it; **medium** = common setups; **low** = rare setups or a nice-to-have.
- **Status** says how far the earlier proof of concept got, in SPEC.md's tags: "untested" (built, never tried), "fake only" (tried only against a stand-in model server or stand-in services), "planned" (never built: check it once the new Gateway has it). The exact rules, fields and messages are in the entries named; when this file and SPEC.md differ, SPEC.md is right.
- Tick the box when an item passes. If it fails, write down what happened, with `~/.runvil/logs/gateway.log` and the model server's log, and tell the owner.

## Contents

- [Before you start (every group)](#before-you-start-every-group)
- [A. Any computer, with a real model in place of the stand-in](#a-any-computer-with-a-real-model-in-place-of-the-stand-in)
- [B. Large downloads and the real Hugging Face](#b-large-downloads-and-the-real-hugging-face)
- [C. A second drive, a USB stick, or a nearly full drive](#c-a-second-drive-a-usb-stick-or-a-nearly-full-drive)
- [D. Models from other apps, and an existing Hugging Face cache](#d-models-from-other-apps-and-an-existing-hugging-face-cache)
- [E. Everyday apps and browsers](#e-everyday-apps-and-browsers)
- [F. A second computer, a shared folder, a proxy, the public internet](#f-a-second-computer-a-shared-folder-a-proxy-the-public-internet)
- [G. Paid provider keys and real online providers](#g-paid-provider-keys-and-real-online-providers)
- [H. A computer with an NVIDIA graphics card](#h-a-computer-with-an-nvidia-graphics-card)
- [I. A computer with an AMD graphics card or AMD built-in graphics](#i-a-computer-with-an-amd-graphics-card-or-amd-built-in-graphics)
- [J. A computer with two or more graphics cards](#j-a-computer-with-two-or-more-graphics-cards)
- [K. Linux](#k-linux)
- [L. A Mac with Apple Silicon](#l-a-mac-with-apple-silicon)
- [M. Windows desktop: tray, registry, Explorer](#m-windows-desktop-tray-registry-explorer)
- [N. Workshop installed](#n-workshop-installed)
- [O. WSL and the other engines](#o-wsl-and-the-other-engines)
- [P. An audio or video model](#p-an-audio-or-video-model)
- [Q. Unusual computers](#q-unusual-computers)
- [R. A computer in mainland China](#r-a-computer-in-mainland-china)
- [Summary table](#summary-table)

## Before you start (every group)

1. Install the new Gateway and start it (from the tray, or `runvil-gateway --no-tray` in a terminal). Its port and key are in `~/.runvil/run/gateway.json` (`port`, `api_key`, C-1.2). Add `-H "Authorization: Bearer <api_key>"` to every `curl` below that calls a route other than chat, the model list or `/health` (S-3.2, S-3.6).
2. The Settings page opens from the tray's **Settings** item, or from the link `runvil-gateway --print-url` prints (C-8.3). Settings are changed on that page (staged, reviewed, applied: S-2.7 to S-2.9) or by editing `~/.runvil/gateway.toml` by hand and restarting.
3. Logs: the Gateway's own in `~/.runvil/logs/gateway.log`; each model server start in `~/.runvil/logs/llama-<name>-<port>.log`, whose first lines show the command line it was started with (S-1.12). Send these back with any failure.
4. A small model that loads anywhere (about 800 MB), used below as `small`:
   ```toml
   [[local_model]]
   name = "small"
   source = "ggml-org/gemma-3-1b-it-GGUF:Q4_K_M"
   ```
5. A quick chat:
   ```
   curl http://127.0.0.1:<port>/v1/chat/completions -H "Content-Type: application/json" -d "{\"model\": \"small\", \"messages\": [{\"role\": \"user\", \"content\": \"Say hello\"}]}"
   ```
6. Loading and unloading by hand: `POST /admin/load-model` with `{"model": "<name>"}` (S-10.5), `POST /admin/unload-model` (S-10.8); the state of every model is in `GET /admin/status` (S-10.24, S-10.25).

---

## A. Any computer, with a real model in place of the stand-in

No special hardware: any Windows, Linux or macOS computer that runs a small model. These behaviors were tried only against a stand-in model server (or with test-made files); each needs one check with the real `llama-server` and a real model.

- [ ] **Q-1. Loading and unloading with a real model server** — covers S-1.11, S-1.13, S-1.17, S-1.18, S-1.19, S-10.4, S-10.6 to S-10.10, S-10.22, S-10.25 — priority **high**
  - *Status:* fake only (S-1.17 real).
  - *What:* load time limits that follow progress, two loads of one model at once, a load abandoned by its caller, an unload that cancels a load, a model whose server died, load progress and the status entry.
  - *Needs:* `small`, and a model of 2 GB or more (slow enough to interrupt).
  - *Steps:*
    1. Start two `POST /admin/load-model` calls for the big model at the same moment; poll `GET /admin/load-progress?model=<name>` while it loads.
    2. Start a load and close the calling terminal (Ctrl+C) half-way; read `GET /admin/status?model=<name>`.
    3. Start a load and send `POST /admin/unload-model` half-way.
    4. With the model loaded, end its `llama-server` process from Task Manager or `kill`, then send a chat.
    5. Change a load setting (for example `parallel`) in its entry, apply, and read its status; load it again with `"reload": true`.
  - *Expected:* step 1 starts one model server; both calls get the same answer; progress moves steadily to ready. Step 2 and 3 end the load as S-10.9 and S-1.19 say, with no model server left running. Step 4: the chat is answered after a restart, and the status entry's restart count goes up by 1 (S-1.17, S-1.18). Step 5: `reload_required` until the reload, then gone (S-10.7).

- [ ] **Q-2. Tool-call repair against real models that write calls as text** — covers S-7.1 to S-7.17, S-7.21, S-7.22; also S-7.23 to S-7.25 — priority **high**
  - *Status:* fake only. In every real test the model server read the model's calls itself, so repair never had anything to fix.
  - *What:* when a local model writes a tool call as text (Gemma 4's, Mistral's, near-JSON and the other formats of S-7.2), the Gateway turns it into a real call on chat completions, Anthropic Messages and Responses, plain and streamed.
  - *Needs:* a small Gemma 4 or Mistral GGUF on a `llama-server` build that does not read that model's calls itself (an older llama.cpp release, or a model whose chat template it does not recognise). Several models help.
  - *Steps:*
    1. Send `POST /v1/chat/completions` with a `get_weather` tool (one `city` parameter) and "What is the weather in Oslo? Use the tool.", plain and with `"stream": true`.
    2. The same on `POST /v1/messages` (Anthropic `tools`, `max_tokens` 300), plain and streamed, and on `POST /v1/responses`.
    3. Ask for a reply that contains a code block with call-like text in it.
    4. With `tool_choice` set to `none`, to one named tool, and (on Messages and Responses) to their own values (S-7.17, S-7.19).
  - *Expected:* each reply has a real call (`tool_calls`, a `tool_use` block, a `function_call` item) to `get_weather` with `{"city": "Oslo"}` and no call text left in the answer; text inside code stays text (S-7.3); `tool_choice` rules as S-7.17 and S-7.19; at most one call when the request asks for one at a time (S-7.21, S-7.22). If the model never writes calls as text with the build used, write that down. The second try for a broken call (S-7.23 to S-7.25) can't be caused on purpose with a real model; note it if seen.

- [ ] **Q-3. Gemma 4's corrected chat template, and thinking moved out of replies** — covers S-6.12, S-6.16, S-6.17, S-6.19, S-6.20 — priority **medium**
  - *Status:* fake only; no Gemma 4 model was ever run.
  - *Needs:* the smallest Gemma 4 GGUF (about 4 GB of disk and memory).
  - *Steps:*
    1. Load it; open its model server log.
    2. Send "What is 17 + 25?" with thinking on, then off, plain and streamed.
    3. Set a small thinking budget (`reasoning_budget`) and ask a hard question.
  - *Expected:* the log's command line passes the corrected template S-6.20 names for that size; thinking on gives the working-out in `reasoning_content` and "42" in `content`; thinking off gives no `reasoning_content`; the budget ends thinking with S-6.19's message; streamed replies split thinking as S-6.17 says.

- [ ] **Q-4. Recommended sampling for other model families** — covers S-6.2, S-6.4, S-6.5, S-6.7, S-6.9, S-6.11 — priority **low**
  - *Status:* fake only (only one family checked with a real model).
  - *Needs:* a Gemma 3 and a Llama GGUF (2 to 3 GB each).
  - *Steps:* add each; read `GET /admin/recommended-sampling?model=<name>`; chat with each, and send one old-style `POST /v1/completions`.
  - *Expected:* each family gets S-6.4's values (for example Gemma 3: temperature 1.0, top_k 64, top_p 0.95); the load report shows the recommendation (S-6.11); chats answer normally.

- [ ] **Q-5. Request checks and history tidying with a real model server** — covers S-4.12, S-4.13, S-5.2, S-5.3, S-5.5, S-5.6, S-5.9 to S-5.11, S-5.14, S-5.18, S-5.20, S-5.21, S-5.25, S-5.26 — priority **medium**
  - *Status:* fake only.
  - *What:* the checks made before a model switch, reply length and seed checks, `logprobs` refused, the default reply length, a schema the model server cannot compile, history tidying, tools that carry control words.
  - *Needs:* `small` and a second model (so a request can switch models).
  - *Steps:* with model A loaded, send to model B a request that each check refuses (S-5.3, S-5.5, S-5.9 to S-5.11); send a long conversation with mixed and empty turns (S-5.21); a `response_format` schema with features the model server rejects (S-5.20); a tool whose description holds the model's control words (S-5.25); a request with no reply length (S-5.14); `GET /metrics` and `GET /slots` (S-4.12).
  - *Expected:* each refusal comes before anything is unloaded (model A stays ready); the others answer as the entries say.

- [ ] **Q-6. Several answers in one request** — covers S-5.2, S-5.27 to S-5.30 — priority **low**
  - *Status:* fake only; cancelling several answers by conversation or by request id never tested.
  - *Steps:* send a chat with `"n": 3`, then with a fixed `seed`, then streamed; cancel one with `POST /admin/replies/cancel` by its conversation and by its request id.
  - *Expected:* three answers combined as S-5.29 says, seeds as S-5.28, the cancel stopping every answer (S-5.30).

- [ ] **Q-7. Waiting line, time limits and streams that must wait** — covers S-8.2, S-8.4 to S-8.6, S-8.9, S-8.14 to S-8.16, S-8.20, S-8.23, S-8.25 — priority **medium**
  - *Status:* fake only (S-8.9 unit tests only).
  - *Needs:* a model with `parallel = 1`; a script that sends several requests at once.
  - *Steps:*
    1. Send five streamed chats at once; watch the raw stream of the last one (`curl -N`) and `GET /admin/status`.
    2. Send a cancel for a request id before its request arrives (S-8.20).
    3. Send several long replies at once on a model with a small shared context (S-8.23, S-8.25).
    4. Ask for text in a language with multi-byte characters, streamed (S-8.9).
  - *Expected:* waiting streams get their headers and comment lines at once (S-8.2); the waiting line appears in status (S-8.16); time limits as S-8.5, S-8.6, S-8.14; requests let in by memory as S-8.15; the "out of room" explanation of S-8.25; no broken characters.

- [ ] **Q-8. Idle unload, pinned models and the kept conversation save** — covers S-10.15 to S-10.17, S-10.20 — priority **medium**
  - *Status:* fake only. The 60-second minimum makes each try take over a minute.
  - *Steps:* set `[local] idle_unload_seconds = 60`; chat, wait two minutes, read status, chat again. Repeat with `idle_unload_requested_only = true` and a model loaded by `POST /admin/load-model`, then with `pin_in_memory = true`.
  - *Expected:* the model unloads after about a minute and the next chat continues the conversation from its save, which is then deleted (S-10.20); a model loaded by the route stays with `idle_unload_requested_only`; a pinned model never unloads for idleness.

- [ ] **Q-9. Memory estimates for other kinds of model** — covers S-12.20, S-12.22, S-12.24, S-12.31 — priority **medium**
  - *Status:* only a hybrid model was compared with a real model server; the others against hand-worked numbers.
  - *Needs:* a sliding-window model (a Gemma 3), an ordinary one (a Llama 3.2 3B), and, with a big disk, an MLA model (DeepSeek-V2-Lite); a vision model with its projector.
  - *Steps:* `POST /admin/estimate-memory` for each with `context` 8192; load each with `-lv 4` in `extra_args`; compare with the "KV buffer size" lines of its log; for the vision model, compare with its projector counted.
  - *Expected:* the conversation memory in the estimate within about 20% of the model server's KV buffers for each; projector, adapters and helpers counted as S-12.24 says.

- [ ] **Q-10. Load settings and chat template checks with a real model server** — covers S-11.1, S-11.2, S-11.6, S-11.9, S-11.15, S-11.20 to S-11.23; planned S-11.16, S-11.19, S-11.24, S-11.25 — priority **medium**
  - *Status:* fake only, or planned.
  - *Steps:* load `small` with each setting of S-11.1's table at a legal value and once out of range; give a broken chat template and check it with `POST /admin/validate-chat-template`; use `extra_args` options S-11.15 blocks; set `env`; (once built) `chat_template_file` and an existing-format entry with `flash_attention = false` and different K and V formats.
  - *Expected:* each value reaches the model server's command line as S-11.3 says; bad values are refused before anything is unloaded; the template check answers as S-11.22.

- [ ] **Q-11. The default embedding model beside a chat model, another embedding model, processor only** — covers S-10.13, S-15.35, S-15.37, S-15.40 to S-15.42; planned S-15.39 — priority **medium**
  - *Status:* fake only (the default embedding model itself was tried for real).
  - *Needs:* a chat model; about 150 MB of downloads.
  - *Steps:*
    1. With `max_loaded_models = 1`, chat with the chat model, then send `POST /v1/embeddings` with `{"input": "hello world"}` and no `model`; read `GET /admin/status` and `GET /admin/embedding-model`; chat again.
    2. Change `[local] embedding_model` to `nomic-ai/nomic-embed-text-v1.5-GGUF:Q8_0` and apply; repeat the embeddings call; set `embedding_device = "cpu"`, apply, repeat; ask `dimensions` smaller than the model's.
    3. `POST /admin/embedding-model/unload`.
  - *Expected:* step 1: the default model answers and both models are ready; the chat answers at once with no reload. Step 2: 768 numbers per text from nomic; with `cpu`, the log shows no layers on the card. Step 3: the helper unloads; the chat model stays.

- [ ] **Q-12. Your own fine-tune as an adapter** — covers S-15.1, S-15.3, S-15.5 to S-15.7, S-15.9, S-15.12, S-15.13; planned S-15.10 — priority **medium**
  - *Status:* one small public adapter was tried for real; the rest fake only or test-made folders.
  - *Needs:* a GGUF model and a GGUF adapter made for it (from a fine-tuning tool's GGUF export, or converted with llama.cpp's `convert_lora_to_gguf.py`); a PEFT training folder with and without `adapter_config.json`.
  - *Steps:*
    1. Put the adapter in the models folder; read `GET /admin/adapters`.
    2. Load the base model with `"adapters": [{"path": "<file>", "scale": 1}]`, ask a question the fine-tune was trained for; load without it; then with scale 1.5 and 0.5.
    3. Name the same adapter twice; name a text file renamed `.gguf`; name another model's adapter.
    4. `GET /admin/adapters/base-model?path=<PEFT folder>`, and with the GGUF adapter.
  - *Expected:* listed with its base model; answers follow the fine-tune only with it; scales give stronger and weaker effects; the bad cases fail as S-15.6 and S-15.8 say with no file contents in any error; the base-model route answers for PEFT folders and 404 for the GGUF file (S-15.13).

- [ ] **Q-13. MTP head files, MTP crash recovery, and speculation on other models** — covers S-15.14, S-15.17, S-15.22, S-15.23, S-15.25 to S-15.29 — priority **medium**
  - *Status:* fake only (a model with its own MTP head and n-gram and DFlash helpers ran for real; MTP was not faster on the owner's laptop).
  - *Needs:* a Gemma 4 repo that ships an `mtp-*.gguf` head beside its models; a repo with a `dflash-*.gguf` helper; a computer with a graphics card of its own helps.
  - *Steps:*
    1. Download a Gemma 4 version from the Settings page (or by `source`); check the head file landed beside it and the load passes it (log command line, `speculative_draft_path`).
    2. Compare reply speed with `[local_model.speculative]` off.
    3. While it answers with MTP, end its `llama-server` process.
    4. Use an embedding model, `"n": 2` and a fixed `seed` with speculation left at its default.
    5. `POST /admin/estimate-memory` with and without `"speculative": {"type": "off"}`.
  - *Expected:* step 1 as S-15.17 and S-15.28; step 2 faster with MTP on a card of its own (write down the numbers either way); step 3: the model is ready again within seconds without speculation, `speculative_fallback_reason` `runtime_error` (S-15.26); step 4 behaves as without speculation; step 5: the estimate grows by the helper (S-15.23).

- [ ] **Q-14. Keeping a model in the computer's memory** — covers S-10.17, S-11.10 — priority **low**
  - *Status:* fake only (only the command line was checked).
  - *Needs:* a computer with at least twice the model's size in RAM (for example 32 GB and a 4 GB model).
  - *Steps:* set `[local] pin_in_memory = true`; load the model; check the log's command line; keep the computer busy with other programs for a while; chat again.
  - *Expected:* the memory-locking option of S-11.10 on the command line; the model's memory stays in use and the next answer starts without a pause to read the model back in.

- [ ] **Q-15. Pictures: real photos, links on other sites, and the memory budget** — covers S-14.11 to S-14.13, S-14.24 to S-14.26; planned S-14.41 — priority **medium**
  - *Status:* fake only, or test-made pictures; one real link and a few test-made pictures on a real vision model.
  - *Needs:* a vision model with its projector; the internet; Task Manager or `top`.
  - *Steps:*
    1. Send picture links from Wikimedia, GitHub and an image CDN; the same picture twice (S-14.24); Anthropic and Responses picture parts and an Anthropic token count with a picture link (S-14.11, S-14.12).
    2. Send real files: a phone photo taken sideways, a transparent screenshot, an animated GIF, a photo over 20 megapixels, a HEIC and an AVIF photo.
    3. Send ten 100-megapixel PNGs as `data:` URLs from several requests at once; watch the Gateway's memory.
  - *Expected:* step 1: each described; step 2: the photo the right way up, transparency readable, a GIF read as its first frame, HEIC and AVIF refused with `Failed to process image.` until S-14.41 is built (then described); step 3: every picture answered, later ones slower, and the Gateway's memory rising by at most about 2 GiB for pictures (S-14.25, S-14.26).

- [ ] **Q-16. Request monitor, log routes and key masking with a real model server** — covers S-21.2, S-21.3, S-21.5, S-21.7 to S-21.13, S-21.16, S-21.19, S-21.20, S-21.22 to S-21.25 — priority **low**
  - *Status:* fake only (reading a real failed load's log and the monitor after a real chat were tried).
  - *Steps:* run a few chats (plain, streamed, cancelled, failed); read `GET /admin/requests`, one row in full, `DELETE /admin/requests`; follow a model server log with `GET /admin/logs` and a cursor; export with `GET /admin/logs/export`; put a made-up key in an endpoint's settings and in `extra_args` and look for it in every log. These routes need the Settings page's sign-in cookie, not the key (S-21.2): open Settings in a browser from the tray, then call them from that browser (the address bar, or its developer tools); also call one with only the key and expect 403 `sign_in_required`.
  - *Expected:* rows end as S-21.19 says, with the monitor id on replies (S-21.24); speed lines in the log match the model server's own `/metrics` and `/slots` (S-21.25); the made-up key appears nowhere (S-21.11 to S-21.13).

---

## B. Large downloads and the real Hugging Face

Any computer with the internet and 10 to 20 GB free; a free Hugging Face account (a "read" token) for some items. Only downloads of about 100 MB were tried for real.

- [ ] **Q-17. A multi-gigabyte download, resumed after a dropped connection and after an unload** — covers S-18.2 to S-18.5, S-10.9 — priority **high**
  - *Status:* real for small files; never a multi-gigabyte download.
  - *Steps:*
    1. Add a model of 5 GB or more (for example `source = "Qwen/Qwen3-8B-GGUF:Q4_K_M"`) and load it; poll `GET /admin/load-progress?model=<name>` every minute.
    2. Half-way, turn off the network for 10 seconds, then back on.
    3. Later, `POST /admin/unload-model`, then load again.
  - *Expected:* state `downloading` with `bytes_loaded` growing; the network drop does not restart from zero (retries, S-18.4); after the unload the `.part` file keeps the progress and the new load continues; at the end the checksum passes, the model is ready and answers. Nothing in the Hugging Face cache changed.

- [ ] **Q-18. A large download through Xet, Xet on a gated model, and Xet falling back to HTTP** — covers S-18.9 to S-18.12 — priority **medium**
  - *Status:* real for one 105 MB file; the stall fallback fake only.
  - *Needs:* a Hugging Face token and a gated repo whose license you accepted.
  - *Steps:* with `[downloads] transport = "auto"`, download a 5 GB version and time it; Remove from disk, set `transport = "http"`, download again; with the token, download a gated model on `auto`; set `speed_limit_mbps` and watch the speed.
  - *Expected:* all finish and answer; the log says which way each file came; a Xet failure falls back to HTTP with the reason logged (S-18.11); the speed stays near the limit (S-18.12).

- [ ] **Q-19. Download jobs on a real Hub: the list, cancelling, the projector and helpers, a load of the same repo** — covers S-18.15 to S-18.19, S-18.21, S-18.27, S-20.18 — priority **medium**
  - *Status:* fake only for the projector, helpers, a load's row and the conflicts.
  - *Steps:*
    1. `POST /admin/downloads` with `{"source": "<a small vision repo>:Q4_K_M"}`; watch `GET /admin/downloads`; cancel once with `DELETE /admin/downloads/{id}`, start again, let it finish; load it and send a picture.
    2. Load a model whose `source` is not downloaded yet; while it downloads, read `GET /admin/downloads` and try `POST /admin/downloads` for the same repo.
    3. Do step 1 from the Settings page (progress and cancel).
  - *Expected:* the projector lands beside the model and pictures work; the load's row appears in the list; the second download is refused as S-18.21 says; the page shows progress and cancels.

- [ ] **Q-20. Unfinished downloads across a restart and a crash** — covers S-18.29, S-17.19, S-17.20; planned S-18.38, S-18.42 — priority **medium**
  - *Status:* fake only.
  - *Steps:* start a download of a few hundred MB, cancel half-way, stop the Gateway, start it; read the repo's versions (`GET /admin/hf/model/{owner}/{name}/versions`) and `GET /admin/download-transport?repo=<repo>`; start it again. Repeat, ending the Gateway from Task Manager or `kill -9` instead of cancelling.
  - *Expected:* the version reads as partly downloaded with the way it was fetched; HTTP downloads pick up where they stopped, Xet ones start the file over; afterwards no mark is left (S-18.29). Once built, the download list shows the unfinished one after the restart (S-18.38).

- [ ] **Q-21. "Update available" and updates that fetch only what changed** — covers S-17.21, S-18.30; planned S-17.34, S-18.41 — priority **medium**
  - *Status:* fake only. Needs a model the publisher has re-uploaded since you downloaded it.
  - *Steps:* for such a version (check its file history on huggingface.co), read its row in the versions list; download it again; watch which files are fetched; read the row again. If possible, do it while the model is loaded.
  - *Expected:* `has_update` true, then false; only changed files fetched, replaced only in the models folder; the Hugging Face cache untouched; a loaded model handled as S-18.30 says.

- [ ] **Q-22. A model downloaded because a request named it** — covers S-18.31 to S-18.33; planned S-10.30, S-18.13 — priority **medium**
  - *Status:* real with a small model and a script; apps, streaming, gated, big repos and two at once never tried.
  - *Needs:* an app where you type a model name (Open WebUI, Continue, Claude Code); a Hugging Face account.
  - *Steps:*
    1. Turn on `[local] load_on_request` and `[downloads] on_request`.
    2. From the app (streaming on), name a small repo you don't have; retry until it answers.
    3. Name a gated repo without, then with, your token in `X-Runvil-HF-Token`.
    4. Name a repo of a few GB and, while it downloads, another repo.
    5. From a program without the key.
  - *Expected:* 503 `model_provisioning` with `Retry-After: 30` and S-18.33's message (never inside a stream), then an answer; files in the models folder only; gated: the refusal of S-18.32 without the token, a download with it (the Gateway's own token never used); two at once refused as S-18.32 says; no key: "not found", nothing downloaded.

- [ ] **Q-23. A real token check, and gated or private repos through the relay** — covers S-3.8, S-17.4, S-17.5, S-17.9 to S-17.11, S-17.15; planned S-17.8 — priority **medium**
  - *Status:* fake only for the token check and gated repos; the relay was tried on the real huggingface.co without a token.
  - *Steps:* `POST /admin/hf/token/validate` with your token in `X-Runvil-HF-Token`, with `hf_wrong`, and with none; save your token (on the Settings page); through `/admin/hf/relay/{tag}/...`, fetch a gated repo's file list and `config.json` with the key, without and with your own token header, and from the Settings page.
  - *Expected:* valid, invalid, missing, and rate-limited after too many new tokens (S-17.10); a key holder never gets the saved token (S-3.8, Hugging Face's refusal comes back marked with `X-Runvil-HF-Upstream`); the page gets it.

- [ ] **Q-24. A token Hugging Face refuses** — covers S-17.6, S-17.7, S-18.14 — priority **medium**
  - *Status:* fake only.
  - *Steps:* save the made-up token `hf_wrong`; load a public model by `source`; download another public model; try a gated model; read `GET /admin/status`.
  - *Expected:* public models load and download without the token, with S-17.7's warning in the load report and one log line per download; the gated model fails with the refused-token message; remove the token afterwards.

- [ ] **Q-25. Version lists on split, helper-file and gated repos, and with Hugging Face unreachable** — covers S-12.30, S-12.31, S-17.16 to S-17.22, S-18.7 — priority **low**
  - *Status:* real for one plain repo; split, gated, half-done and unreachable fake only; helper-file repos never.
  - *Steps:* read the versions of a repo whose big versions are split into several files, of a repo with MTP helper files, of a gated repo (without and with your token); download a small version, stop it half-way, read the list, finish, read it again, ask `POST /admin/estimate-memory` with `repo` and `version`; turn the network off and read the list and load the downloaded model.
  - *Expected:* largest first, split sizes summed, helpers not listed as versions but counted in the download size; half-way shows what is left; offline: the list from disk (S-17.22) and the model still loads (S-18.7).

---

## C. A second drive, a USB stick, or a nearly full drive

Any computer with a second drive or a USB stick; for some items a drive with little free space.

- [ ] **Q-26. A download into a folder you choose, also on another drive** — covers S-18.22, S-18.23, S-19.16 to S-19.18; planned S-17.32, S-18.24, S-18.25, S-19.19 — priority **medium**
  - *Status:* fake only; the remembering and per-version subfolders are planned.
  - *Steps:*
    1. `POST /admin/downloads` with `source` and `target_dir` a new folder in Documents; load it by the name the job gives; chat.
    2. The same on a USB stick; then unplug the stick and read the library and scan-folder statuses.
    3. Try a protected system folder, a folder inside the Hugging Face cache, and a drive letter mapped to a network share.
    4. Try Remove from disk on the downloaded model.
  - *Expected:* files under the chosen folder as S-18.23 says, nothing in the models folder; listed and loads; the stick's models read as missing while it is out; system folder and Hugging Face cache refused with S-18.22's messages; the mapped drive letter works like any folder if Windows can reach it (write down what happens); Remove from disk refused (S-19.26). Once built: each version in its own subfolder, and the folder remembered (S-18.24, S-18.25).

- [ ] **Q-27. A really full disk** — covers S-18.20; planned S-18.39 — priority **medium**
  - *Status:* fake only.
  - *Steps:* set `[local] model_storage_dir` to a drive with less free space than a model; start a download of it; then load a model whose `source` needs downloading there.
  - *Expected:* the job fails at once with S-18.20's message and nothing written; once built, the load is refused the same way before fetching (S-18.39).

- [ ] **Q-28. Saved conversations on a nearly full disk** — covers S-10.18, S-10.21 — priority **low**
  - *Status:* fake only (the limit was made larger than any disk).
  - *Needs:* the home folder (where `~/.runvil/runtime/llama-slots` lives) on a drive with under 1 GiB free, or a test account whose home is on a small drive.
  - *Steps:* turn on idle unload at 60 seconds; chat; wait two minutes; look in the save folder and the log; repeat with plenty of room.
  - *Expected:* nothing saved when short of room, and the log says why; with room, one save file per slot used, deleted by the next chat.

- [ ] **Q-29. Free disk space with the program's folders on two drives** — covers S-12.10 — priority **low**
  - *Status:* planned in its new shape; tried on one drive only.
  - *Steps:* put `[local] model_storage_dir` on a second drive; read `GET /admin/system` with the key and from the Settings page.
  - *Expected:* `disk` is the fuller drive, in GB, with `path` empty for the key and the folder for the page.

---

## D. Models from other apps, and an existing Hugging Face cache

A computer with LM Studio and/or Ollama installed and a small model in each, and some GGUF models already in the Hugging Face cache from another tool. Before starting, write down the size and date of the files in those apps' folders: nothing there may change.

- [ ] **Q-30. Models already in the Hugging Face cache** — covers S-19.1 to S-19.3, S-19.5, S-19.6; planned S-19.40, S-19.44 — priority **medium**
  - *Status:* real on the owner's laptop's own cache (one model); blob links, several snapshots, split models, hidden models and big caches fake only.
  - *Needs:* a cache with blob links (Linux, macOS, or Windows with Developer Mode), a repo downloaded twice at different times, a split model, ideally hundreds of repos.
  - *Steps:* read `GET /admin/library`; chat with a cache model by its name and by `org/repo`; try Remove from disk; time the library call on a big cache.
  - *Expected:* one row per quant (newest snapshot), loads from the cache's own files, nothing written or downloaded; Remove from disk refused; hidden models (llama.cpp's test models, dictation models) not listed (S-19.5); the list answers quickly.

- [ ] **Q-31. LM Studio, Ollama and Hermes models** — covers S-19.10 to S-19.14; planned S-9.23, S-19.46 — priority **medium**
  - *Status:* fake only; never with the real apps.
  - *Steps:* read `GET /admin/library`; chat with the Ollama model by its name and with the LM Studio model by its name; look in the Gateway's own Ollama link folder; try Remove from disk on each; repeat with Ollama's folder on another drive than the home folder; stop the Gateway and compare the apps' folders with your notes.
  - *Expected:* one row per model each app has; both answer; an Ollama model runs through a link, not a copy (free space does not drop); Remove from disk refused; across drives, the load as S-19.12 says; nothing in the apps' folders changed.

- [ ] **Q-32. Files put into the models folder, and Remove from disk** — covers S-19.8, S-19.9, S-19.24 to S-19.28; planned S-19.7, S-19.43 — priority **medium**
  - *Status:* fake only.
  - *Steps:* copy a GGUF (with its `mmproj` file, one folder down) into the models folder; refresh the library; chat; download a vision model in two quants, ask `POST /admin/library/remove-preview` for one quant, then Remove from disk; delete the copied file by hand and refresh.
  - *Expected:* the copied file listed and answers; the preview counts that quant's file and record, not the shared projector; Remove from disk frees the same and keeps the projector and the other quant (S-19.25); a hand-deleted file leaves the list.

- [ ] **Q-33. Suggested folders and the folder browser on a real computer** — covers S-19.20 to S-19.23 — priority **low**
  - *Status:* fake only.
  - *Steps:* `GET /admin/folders/suggested`; `GET /admin/folders` with no path, a suggested folder, a drive root, another app's private folder, a disconnected network drive, a folder of thousands of entries.
  - *Expected:* only folders that hold models are suggested; the browser lists allowed places only, never system or other apps' private folders (refused), answers quickly, and skips a drive that does not answer within 2 seconds.

- [ ] **Q-34. Cache sizes and the Hugging Face cache setting on a real computer** — covers S-2.17, S-19.33, S-19.35 to S-19.37; planned S-19.34, S-19.38, S-19.48 to S-19.50 — priority **low**
  - *Status:* fake only, or planned.
  - *Steps:* from the Settings page, `GET /admin/caches?refresh=true` and compare a few sizes with the file manager; `GET /admin/caches/{key}` for the Hugging Face cache; change `[hf] cache_dir` to an empty folder, a read-only folder, then back; set `HF_HOME` and restart; once built, "clear" the program's own caches.
  - *Expected:* sizes agree with the file manager's "Size"; nothing is created in the chosen cache folder; `HF_HOME` reported as the source; "clear" empties only the program's own caches, never the Hugging Face cache or other programs' (S-19.38).

---

## E. Everyday apps and browsers

Any computer with the apps people use with the Gateway: Claude Code, Codex, Open WebUI, Continue, and Chrome, Edge, Firefox and Safari.

- [ ] **Q-35. Claude Code against a local model** — covers S-4.8, S-5.7, S-7.19, S-7.22, S-14.9 — priority **medium**
  - *Status:* fake only; never tried in Claude Code itself.
  - *Steps:* point Claude Code at the Gateway (`ANTHROPIC_BASE_URL=http://127.0.0.1:<port>`, `ANTHROPIC_API_KEY` the key); start it with a model name the Gateway doesn't have and send a message; start it with a real local model, send a message, press Esc while it answers; on a model that cannot see pictures, ask it to read a screenshot with a tool.
  - *Expected:* Claude Code shows the Gateway's "not found" message, not only a status number; the first message of a session is answered (its system turn handled, S-5.7); Esc stops cleanly; the screenshot is replaced by the placeholder of S-14.9 and the reply goes on.

- [ ] **Q-36. Apps that list models and let you type names** — covers S-3.9 to S-3.11, S-9.8 to S-9.14 — priority **medium**
  - *Status:* fake only, or three name forms on a real small model; no real app.
  - *Needs:* Open WebUI or another app with a model picker; a small GGUF copied into two scan folders under the same file name; an alias.
  - *Steps:* read `GET /v1/models` with the key, without it, and from the Settings page; pick the model in the app; type names the way people do (repo in lower case, with a quant, with `:latest`, the file's name); name a missing quant and a misspelt name; load the second copy by its location code from `GET /admin/library`.
  - *Expected:* one row named by the file's name, no folder anywhere for the key or the app (location codes instead, S-3.11); the model answers by that name (the real model server answers by its alias); missing quant and misspelling: "not found" with S-9.13's messages; aliases work (S-9.12).

- [ ] **Q-37. Everyday apps' chat requests with unknown content parts** — covers S-5.8 — priority **low**
  - *Status:* fake only; which real apps send such parts was never checked.
  - *Steps:* in each app, chat, attach a picture, attach a PDF or other file.
  - *Expected:* chats and pictures work; an app that sends a part type the Gateway doesn't know gets S-5.8's 400. Note every app that breaks this way.

- [ ] **Q-38. The Settings page in everyday browsers** — covers S-3.3, S-3.13, S-3.14, S-20.1 to S-20.3, S-20.29 — priority **medium**
  - *Status:* planned (the earlier page was checked only in one Chromium browser).
  - *Steps:* in Chrome, Edge, Firefox and Safari, open the page from the tray's Settings link; click through every screen with the browser's console open; restart the Gateway with the page open; open `http://127.0.0.1:<port>/config/` directly without the link.
  - *Expected:* every screen works; no Content Security Policy errors in the console; after a restart the page asks to be opened again from the tray (S-20.3); without the link it is not signed in and asks for nothing.

- [ ] **Q-39. The agent tools with a real agent app** — covers E-3.1 to E-3.9 (and the scoped keys of E-1.17, E-1.18 they rely on) — priority **low**
  - *Status:* planned (ENHANCEMENTS.md); never tried with a real agent app. Connecting one is the owner's call.
  - *Needs:* an agent app that connects to MCP servers (Claude Code, or the Harness's MCP pack); a named API key with scope `stage`.
  - *Steps:* turn on `[server] mcp_server` and apply; connect the app to `/mcp` with the `stage` key; ask it for the Gateway's status and models, to stage a setting change, to add a provider (with no key), and to apply; open the Settings page's Review; ask it to discard its own changes; read `GET /llms.txt`.
  - *Expected:* read tools answer; the change is staged, shown in Review as staged by that key, and applied only by the owner on the page (no tool applies, E-3.4); the provider is staged with "Needs an API key" and no key passes through the agent (E-3.5); discarding drops only the agent's own changes (E-3.6); with `mcp_server` off, `/mcp` answers 404 `mcp_server_off`.

---

## F. A second computer, a shared folder, a proxy, the public internet

- [ ] **Q-40. Home-network access from a phone or another computer** — covers C-1.6, C-10.2, C-10.4, S-2.28, S-3.4, S-3.5 — priority **medium**
  - *Status:* planned.
  - *Needs:* a second computer or a phone on the same network.
  - *Steps:* turn on `[server] lan_access` and apply; read the addresses in `GET /admin/config`; from the second computer, chat with and without the key, open `/config/`, call `/admin/system`; point a Harness client at `http://<address>:<port>/v1` with the key.
  - *Expected:* chats need the key (401 without); routes for this computer only answer 403; the Harness client runs a model round; turning it off stops the extra listener at apply.

- [ ] **Q-41. Paths on another computer refused without contacting it** — covers S-2.18, S-15.3 — priority **medium**
  - *Status:* fake only (a test's own named pipe).
  - *Needs:* Windows on a network with a shared folder; Resource Monitor's Network tab or Wireshark.
  - *Steps:* stage `[local] model_storage_dir`, `[hf] cache_dir` and a scan folder as `\\<host>\<share>`; start the Gateway with `--scan-dir \\<host>\<share>`; load a model with an adapter at `\\<host>\share\a.gguf`; `target_dir` on the share; `--chat-template-file` on the share in `extra_args`.
  - *Expected:* each refused at once with S-2.18's "network or device path" message; `--scan-dir` skipped with a warning; no connection to the share's host appears in the monitor.

- [ ] **Q-42. Picture links through a real proxy, a proxy tool's made-up addresses, and a name whose address changes** — covers S-14.14 to S-14.19 — priority **low**
  - *Status:* fake only; TLS through a proxy never tried.
  - *Needs:* a network with an HTTPS proxy; a proxy tool with a "fake-IP" mode (Clash, sing-box); a DNS-rebinding test name and a small web server on this computer that logs requests.
  - *Steps:* set `HTTPS_PROXY` and send a picture link; remove it, turn on the system proxy setting, send again; add the site to the proxy's exceptions; with the fake-IP tool on, send a link; send a link whose name sometimes resolves to `127.0.0.1`.
  - *Expected:* pictures fetched through the proxy (its log shows a `CONNECT` to an address), not with the exception; fetched under fake-IP; the rebinding name either refused or fetched from the public address, never from the local server.

- [ ] **Q-43. A public address through Cloudflare** — covers S-3.21, S-3.22 — priority **medium**
  - *Status:* planned; never turned on in tests (only stand-ins).
  - *Needs:* the internet; a phone on mobile data.
  - *Steps:* from the Settings page opened in a browser, stage and apply `public_tunnel = true`; read the address in `GET /admin/config`; from the phone, chat with and without the key, open `/config/`; try turning it on with the key alone (curl) and from Workshop's panel; turn it off.
  - *Expected:* `cloudflared` downloaded once into `~/.runvil/cloudflared/`; state `running` with a `trycloudflare.com` address; the phone needs the key (401 without), routes for this computer only answer 403, no cookie accepted; turning on with the key alone refused (403 `sign_in_required`); off stops the tunnel.

---

## G. Paid provider keys and real online providers

Online models were tested only against stand-in servers and a second copy of the program serving a real model. Use keys with a small spending limit; each item costs a few cents. Connect a provider on the Settings page (Endpoints) or with an `[[endpoint]]` entry and `[[model]]` entries (S-16.1, S-16.2).

- [ ] **Q-44. OpenAI** — covers S-3.7, S-16.1, S-16.3, S-16.4, S-16.6 to S-16.11, S-16.13, S-16.23 — priority **high**
  - *Status:* fake only (S-16.6, S-16.7 against a second copy of the program).
  - *Steps:* connect OpenAI; send the quick chat to one of its models, plain and streamed, with fields a local model would not take; without the key from this computer; with a wrong saved key.
  - *Expected:* normal answers, streamed word by word, fields passed through unchanged (S-16.8); online models need the key (S-3.7); a wrong key gives the provider's refusal (401), not a crash.

- [ ] **Q-45. Anthropic through OpenAI-style chat, with tools** — covers S-16.15 to S-16.17 — priority **high**
  - *Status:* fake only.
  - *Steps:* connect Anthropic; chat plain and streamed; send a request with a `get_weather` tool asking for the weather in Paris.
  - *Expected:* normal answers in OpenAI's shape; with the tool, `tool_calls` naming `get_weather` with a city.

- [ ] **Q-46. Claude Code through the Gateway to Anthropic** — covers S-16.14 — priority **medium**
  - *Status:* fake only.
  - *Steps:* with Q-45's setup, start Claude Code with `ANTHROPIC_BASE_URL` set to the Gateway and an Anthropic model name the Gateway lists; ask it to read a file.
  - *Expected:* it works as it does directly against Anthropic.

- [ ] **Q-47. Gemini through Google's own API** — covers S-16.18 to S-16.20 — priority **medium**
  - *Status:* fake only.
  - *Steps:* connect a Gemini endpoint; chat plain and streamed; send the tool request of Q-45.
  - *Expected:* as Q-45.

- [ ] **Q-48. The other built-in providers, connected from the Settings page** — covers S-16.25, S-16.26; planned S-16.27, S-16.28, S-20.19, S-20.20 — priority **medium**
  - *Status:* the addresses were taken from providers' documents and never tried; connecting from the page is planned.
  - *Needs:* a key for any of the built-in providers (OpenRouter alone reaches many models).
  - *Steps:* on the page, connect the provider, add one model, review and apply; chat with it; disconnect.
  - *Expected:* the model appears in `/v1/models` and answers; the key is never shown again by any route or page (S-2.12); disconnecting removes its models and key at apply. Note any provider that fails, with its error.

- [ ] **Q-49. The Runvil cloud model sheet from its real address** — covers C-14.1, S-16.29 to S-16.32 — priority **medium**
  - *Status:* planned.
  - *Needs:* the internet; a key for one provider on the sheet.
  - *Steps:* start with no copy of the sheet on disk; read `GET /admin/cloud-models`; `POST /admin/cloud-models/refresh`; add a model from the sheet; stop, turn the network off, start again.
  - *Expected:* the sheet downloaded in the background without delaying start-up, kept in `~/.runvil/cloud-provider-models.json`; refresh joins a running download; the added model answers; offline, the copy on disk is used.

- [ ] **Q-50. Provider errors, rate limits, redirects and the address check** — covers S-8.31, S-16.12, S-16.21, S-16.22, S-16.24 — priority **medium**
  - *Status:* fake only, or planned.
  - *Steps:* send a request the provider refuses (a bad model name, too many tokens), plain and streamed through a translated route (Anthropic or Gemini from OpenAI chat); send requests fast enough to be rate-limited; point an endpoint at an address that redirects.
  - *Expected:* errors in the contract's envelope with codes (S-16.21, S-16.22); the provider's "try again in N seconds" passed on (S-8.31); redirects never carry the key to another host (S-16.12).

- [ ] **Q-51. The planned paid-key features** — covers S-16.5, S-16.33 to S-16.54 — priority **low**
  - *Status:* planned.
  - *Steps:* once built, for each feature in S-16.33 to S-16.54 (prices, the catalogue, several connections of one kind, extra headers, testing a connection, Responses per connection, thinking kept between turns, online embeddings and rerank in S-16.5, ...), try it against a real provider with a key.
  - *Expected:* as each entry says.

---

## H. A computer with an NVIDIA graphics card

Windows or Linux with the NVIDIA driver installed (`nvidia-smi` works in a terminal). Nothing here has been tried on a real NVIDIA card.

- [ ] **Q-52. Card detection** — covers S-12.2, S-12.3, S-12.9; planned S-12.10 — priority **high**
  - *Status:* S-12.3 untested; S-12.2, S-12.9 fake only.
  - *Needs:* the program's own CUDA build of llama.cpp (Q-57).
  - *Steps:* read `GET /admin/system`; compare with `nvidia-smi`; with two or more cards, restart with `CUDA_VISIBLE_DEVICES=0` and read it again.
  - *Expected:* `gpu_source` `nvidia-smi`, `gpu_backend` `cuda`, one entry per card with vendor `nvidia`, the same name, memory within a few hundred MB of `nvidia-smi`; `gpu_note` null; with the variable, only card 0.

- [ ] **Q-53. Choosing a card** — covers S-12.11 to S-12.13, S-12.15, S-12.17 — priority **medium**
  - *Status:* S-12.15 untested; the others fake only.
  - *Steps:* `POST /admin/load-model` with `{"model": "small", "gpus": [0]}`; run `nvidia-smi`; with two cards, `[1]`; then `[5]`.
  - *Expected:* the model loads on the chosen card only (its environment has `CUDA_VISIBLE_DEVICES` as S-12.15 says); changing cards restarts it (S-12.17); `[5]` refused at once with the cards that exist, and the running model is left as it was.

- [ ] **Q-54. Memory estimate on a card with memory of its own** — covers S-12.19, S-12.23, S-12.25 to S-12.29 — priority **high**
  - *Status:* real only on built-in graphics that share the computer's memory.
  - *Needs:* a model that fits and one that doesn't (for example an 8B and a 32B model on a 12 GB card).
  - *Steps:* `POST /admin/estimate-memory` for each; load the one that fits with `-lv 4` in `extra_args`; compare with the log's "projected to use", "KV buffer size" and "compute buffer size" lines and `nvidia-smi`.
  - *Expected:* the small model fits on the card, the big one partly or not at all; graphics memory within about 15% of llama.cpp's projection and of `nvidia-smi`; conversation memory within about 20%.

- [ ] **Q-55. Automatic fitting, out-of-memory retries and the warning for a set context** — covers S-12.33 to S-12.38 — priority **high**
  - *Status:* real only on built-in graphics; S-12.36, S-12.38 fake only.
  - *Steps:* load both models of Q-54 with no `context`; load one that barely fits with a large `context` and `gpu_layers` 99.
  - *Expected:* the one that fits loads wholly on the card; the other partly in the computer's memory with a smaller context and a `memory_warning`; the barely-fitting one retries with safer settings and lists them in `fit_retries` (S-12.38), or warns as S-12.36 says.

- [ ] **Q-56. Two models side by side on one card** — covers S-10.11, S-10.12, S-12.32 — priority **medium**
  - *Status:* real only on built-in graphics.
  - *Steps:* set `co_residency = "fit"` and `max_loaded_models = 0`; load two models that fit together, then a third that doesn't; repeat with `always`; compare `nvidia-smi` with what the Gateway assumed.
  - *Expected:* the first two stay; the third unloads the least recently used one (`fit`), or is refused with nothing unloaded (`always`), as S-10.12 says.

- [ ] **Q-57. Installing, updating and switching the CUDA build of llama.cpp** — covers S-1.6, S-13.5, S-13.6, S-13.12 to S-13.14, S-13.24 to S-13.27, S-13.31 to S-13.33; planned S-13.3, S-13.7, S-13.11, S-13.17 — priority **high**
  - *Status:* real only with the Vulkan and processor builds; CUDA never; official-release-only and NVIDIA's libraries planned.
  - *Steps:*
    1. `runvil-gateway --install-llama-cpp` (once with `--llama-tag` an older release); check the build it chose against the driver's CUDA version (`nvidia-smi`).
    2. Start the Gateway, load a model, check `nvidia-smi` lists `llama-server`.
    3. `GET /admin/llama/update`, then `POST /admin/llama/update`; follow the job; load again.
    4. `POST /admin/llama/backend` with `{"backend": "cpu"}`, load; then `{"backend": "cuda"}`, load; `GET /admin/llama/backend` after each.
  - *Expected:* a CUDA build from llama.cpp's official releases matching the driver, with NVIDIA's runtime libraries beside it, checked against GitHub's checksum, in the program's own llama.cpp folder; models run on the card; the update keeps the CUDA choice; each switch ends with the job's message and the choice kept (S-13.19).

- [ ] **Q-58. Processor only, memory formats, and the Windows defaults for a model wholly on the card** — covers S-11.6, S-11.8, S-11.12 — priority **low**
  - *Status:* fake only (a stand-in NVIDIA card).
  - *Steps:* give a model `gpu_layers = 0`, chat, run `nvidia-smi` while it answers; set `cache_type_k`/`cache_type_v` to `q8_0` and compare the estimate with the log; on Windows, load `small` with no `gpu_layers` and read its command line.
  - *Expected:* with 0 layers no `llama-server` uses the card; estimate and log within about a fifth; on Windows the command line has the defaults of S-11.12 (2 threads, no prompt cache, no checkpoints).

- [ ] **Q-59. A big mixture-of-experts model with its experts in the computer's memory** — covers S-11.7, S-12.28, S-12.39 — priority **medium**
  - *Status:* real only with a 39 MB toy model on built-in graphics.
  - *Needs:* a mixture-of-experts GGUF a few GB bigger than the card (for example a Qwen3-30B-A3B version on an 8 to 12 GB card) and enough RAM.
  - *Steps:* load with `gpu_layers` 99 and `n_cpu_moe` 0; then `n_cpu_moe` at half the expert layers; adjust until it loads; chat; ask the estimate.
  - *Expected:* the command line has the `--n-cpu-moe` value of S-12.39; with more experts in RAM the card holds less and the model answers more slowly; the estimate says experts in RAM are not priced (S-12.28).

- [ ] **Q-60. The experimental offload planner** — covers S-12.40 to S-12.43 — priority **low**
  - *Status:* fake only.
  - *Steps:* load Q-59's model with no settings and time a chat; restart with `RUNVIL_SMART_OFFLOAD=1`, load again, time it; read `offload_plan` and the command line.
  - *Expected:* the plan shown and the card nearly full but not over; the model answers (slower is not a fault); a crash at start retried without the plan (`offload_plan_dropped` in `fit_retries`).

- [ ] **Q-61. The Windows virtual-memory warning** — covers S-12.44 — priority **low**
  - *Status:* fake only (the reading was taken on the owner's laptop; the warning only with made-up numbers).
  - *Needs:* Windows, a model that fills most of the card, a small fixed page file.
  - *Steps:* set a 1 GB fixed page file, restart Windows, load the model, read `memory_warning`; set "Automatically manage" again and reload.
  - *Expected:* S-12.44's warning with the small page file; none with Windows managing it.

- [ ] **Q-62. Live card use** — covers S-12.47 — priority **low**
  - *Status:* planned.
  - *Steps:* read `GET /admin/system` while a model answers and while idle.
  - *Expected:* busy percent, temperature and power draw per NVIDIA card, matching `nvidia-smi`.

---

## I. A computer with an AMD graphics card or AMD built-in graphics

On Windows, the AMD tool needs `RUNVIL_ENABLE_AMD_SMI=1` set before starting, because it can open a Windows permission prompt.

- [ ] **Q-63. Card detection** — covers S-12.4 to S-12.6 — priority **medium**
  - *Status:* S-12.4 untested; S-12.5 real only on Windows with Intel graphics; S-12.6 fake only.
  - *Needs:* an AMD card; `amd-smi` (comes with ROCm on Linux); a ROCm or Vulkan build.
  - *Steps:* read `GET /admin/system` (on Windows with the variable set); compare with `amd-smi metric` and `amd-smi static --asic`; on Windows start once without the variable.
  - *Expected:* ROCm build: `gpu_source` `amd-smi`, vendor `amd`, the card's marketing name, memory matching; Vulkan build: `vulkan-probe`, and a laptop chip shown as built in; Windows without the variable: no permission prompt, the device list used, and `gpu_note` says why.

- [ ] **Q-64. Choosing a card on a ROCm build** — covers S-12.15 — priority **low**
  - *Status:* untested.
  - *Steps and expected:* as Q-53; check with `amd-smi` or `rocm-smi` that only the chosen card is used (both visibility variables set, S-12.15).

- [ ] **Q-65. Memory estimate and fitting on an AMD card** — covers S-12.19, S-12.33 to S-12.38 — priority **medium**
  - *Status:* real only on Intel built-in graphics.
  - *Steps and expected:* as Q-54 and Q-55, comparing with `amd-smi metric`.

- [ ] **Q-66. Installing and switching the ROCm and Vulkan builds** — covers S-1.6, S-13.5, S-13.6, S-13.31 to S-13.33 — priority **medium**
  - *Status:* real only for Vulkan and processor builds on Intel graphics.
  - *Steps:* `runvil-gateway --install-llama-cpp`, then with `--backend vulkan` and `--backend rocm`; load a model after each; `POST /admin/llama/backend` to `vulkan`, `rocm`, `auto`; update when a newer release is out.
  - *Expected:* a ROCm build matching the card's family when ROCm reports the card's `gfx` target, else Vulkan; `rocm` refused when no build fits; an update keeps a `vulkan` choice.

- [ ] **Q-67. AMD built-in graphics that share the computer's memory** — covers S-12.45, S-12.46 — priority **medium**
  - *Status:* planned.
  - *Needs:* a laptop or desktop with an AMD processor's built-in graphics (for example a Ryzen with Radeon graphics), Vulkan build.
  - *Steps:* read `GET /admin/system`; estimate and load a model that fits and one that doesn't.
  - *Expected:* the chip shown as sharing the computer's memory and budgeted from free RAM; when a model doesn't fit because little memory is set aside, `memory_warning` advises raising it in the BIOS or UEFI settings.

---

## J. A computer with two or more graphics cards

- [ ] **Q-68. One model on two cards, and two models on different cards** — covers S-10.12, S-12.11, S-12.16, S-12.32 — priority **medium**
  - *Status:* S-12.16 untested; the rest fake only or real on one card.
  - *Needs:* two cards of the same kind (two NVIDIA, or two Vulkan sees); a model of a few GB.
  - *Steps:*
    1. Load it with `"gpus": [0, 1]`; note each card's memory.
    2. Load again with `"tensor_split": [3, 1]`.
    3. In `co_residency = "fit"`, load model A with `"gpus": [0]` and model B with `"gpus": [1]`, then a third on card 0.
  - *Expected:* step 1: both cards hold part of the model, about evenly (`--split-mode layer` on the command line); step 2: the model restarts and card 0 holds about three times card 1; step 3: A and B both stay, and the third unloads A, not B, if card 0 has no room.

- [ ] **Q-69. The fewest cards that fit, and splitting by tensors** — covers S-12.48, S-12.49 — priority **medium**
  - *Status:* planned.
  - *Steps:* with no cards chosen, load a small model; then set `split_mode = "tensor"` on a model across two cards and compare speed with `layer`.
  - *Expected:* the small model goes on one card only; tensor split works, is counted by the estimate, and is faster on several cards (write down the numbers).

---

## K. Linux

Any Linux computer (a graphics card is needed only where said).

- [ ] **Q-70. Stopping model servers cleanly** — covers S-1.21, S-1.24 — priority **high**
  - *Status:* S-1.21 untested.
  - *Steps:* load `small`; press Ctrl+C in the Gateway's terminal (or Quit in the tray); `ps aux | grep llama-server`.
  - *Expected:* the Gateway exits within a few seconds (the model server gets SIGTERM, then SIGKILL after 5 seconds if needed) and no `llama-server` is left.

- [ ] **Q-71. Model servers end with the Gateway, and clean-up at the next start** — covers S-1.15, S-1.23 — priority **high**
  - *Status:* S-1.23 untested; S-1.15 fake only.
  - *Steps:* load `small`; `kill -9 <the Gateway's pid>` (from `gateway.json`); `ps aux | grep llama-server`. Start a `llama-server` by hand on another port, start the Gateway again.
  - *Expected:* no `llama-server` of the Gateway's left after the kill; at the next start, any leftover of an earlier Gateway is stopped (the log says how many) and the one started by hand is left alone.

- [ ] **Q-72. Owner-only files** — covers C-1.3, S-2.13, S-11.11 — priority **medium**
  - *Status:* fake only (owner-only modes were never checked on Linux or macOS).
  - *Steps:* save a provider key on the Settings page and apply; `ls -l ~/.runvil/secret.key ~/.runvil/run/gateway.json`; `ls -ld ~/.runvil/runtime/llama-slots`.
  - *Expected:* the key file and `gateway.json` are `-rw-------`; the save folder is readable by its owner only.

- [ ] **Q-73. System and credential folders refused** — covers S-2.19 — priority **low**
  - *Status:* fake only.
  - *Steps:* stage scan folders `/etc`, `/proc`, `~/.ssh`, then a normal folder of `.gguf` files.
  - *Expected:* each of the first three refused with a reason; the normal folder accepted.

- [ ] **Q-74. The Vulkan reading on Linux** — covers S-12.5 — priority **medium**
  - *Status:* real only on Windows.
  - *Needs:* any graphics card with Vulkan drivers; the Vulkan build.
  - *Steps:* read `GET /admin/system`; compare with `vulkaninfo --summary`.
  - *Expected:* `gpu_source` `vulkan-probe`, `gpu_note` null, cards and memory matching.

- [ ] **Q-75. Installing llama.cpp on Linux** — covers S-1.6, S-13.6, S-13.12, S-13.13 — priority **medium**
  - *Status:* real only on Windows.
  - *Steps:* `runvil-gateway --install-llama-cpp` (with `--backend cpu` on a computer without a card); start the Gateway; load a model.
  - *Expected:* the right Linux build unpacked into the program's own llama.cpp folder with `llama-server` executable; the model loads.

- [ ] **Q-76. Show in the file manager, and external drives** — covers S-19.32; planned S-19.45, S-19.47 — priority **low**
  - *Status:* S-19.32 untested (never opened on any system).
  - *Steps:* on a Linux desktop, `POST /admin/reveal` for a downloaded model; browse `GET /admin/folders` from `/media` or `/mnt` with a USB stick in; (under WSL) the same.
  - *Expected:* the file manager opens at the model's folder (once S-19.47 is built: with the file selected; under WSL, Windows' Explorer); external-drive places can be browsed.

- [ ] **Q-77. The tray, Launch at Login and the desktop entry on Linux** — covers C-3.9, C-3.10, C-3.11 — priority **medium**
  - *Status:* checked by hand only (tests check the menu's layout).
  - *Steps:* start the Gateway on a desktop; open the tray menu; turn on Launch at Login, look at `~/.config/autostart/runvil-gateway.desktop`, log out and in; turn it off; after installing, use the "Runvil Gateway Settings" desktop entry.
  - *Expected:* the menu as C-3.9; the autostart file appears with `--login` and starts the Gateway without opening a browser; it goes when turned off; the desktop entry opens the Settings page.

---

## L. A Mac with Apple Silicon

A Mac with M1 or later.

- [ ] **Q-78. Stopping model servers cleanly** — covers S-1.21, S-1.24 — priority **high**
  - *Status:* untested.
  - *Steps and expected:* as Q-70, using Activity Monitor or `ps aux | grep llama-server`.

- [ ] **Q-79. Model servers left after a hard kill, stopped at the next start** — covers S-1.15, S-1.23 — priority **medium**
  - *Status:* untested.
  - *Steps:* load `small`; `kill -9` the Gateway; check `llama-server` is still running; start the Gateway again.
  - *Expected:* macOS keeps it running after the kill; the new start stops it (S-1.15).

- [ ] **Q-80. Owner-only files, and scan folders on macOS** — covers C-1.3, S-2.13, S-2.19, S-11.11, S-19.16 — priority **medium**
  - *Status:* fake only.
  - *Steps:* as Q-72; then stage a scan folder in the home folder, then `/System`.
  - *Expected:* as Q-72; the home folder's models appear in the library; `/System` refused.

- [ ] **Q-81. Apple detection** — covers S-12.6, S-12.7 — priority **medium**
  - *Status:* untested.
  - *Needs:* the Metal build.
  - *Steps:* read `GET /admin/system`.
  - *Expected:* one card, vendor `apple`, backend `metal`, built in, `gpu_source` `list-devices`, total about two thirds to three quarters of the Mac's RAM (Metal's own budget).

- [ ] **Q-82. Memory estimate and fitting on a Mac** — covers S-12.26, S-12.33 to S-12.35, S-12.40 — priority **medium**
  - *Status:* real only on Intel built-in graphics.
  - *Steps:* estimate a model; load it with no context; compare with Activity Monitor; set `RUNVIL_SMART_OFFLOAD=1` and load a model that doesn't fit.
  - *Expected:* fits on the card with a context within the usable memory S-12.26 gives; the model answers; the offload planner declines on Metal (log line).

- [ ] **Q-83. Installing llama.cpp for macOS** — covers S-1.6, S-13.6, S-13.12, S-13.13 — priority **medium**
  - *Status:* real only on Windows.
  - *Steps:* `runvil-gateway --install-llama-cpp`; start; load a model.
  - *Expected:* the macOS arm64 build installed in the program's own folder and working.

- [ ] **Q-84. Show in Finder, oMLX folders and external drives** — covers S-19.32; planned S-19.45 — priority **low**
  - *Status:* untested, or planned.
  - *Steps:* `POST /admin/reveal` for a downloaded model and for a repo folder; with oMLX installed, read the library; browse `/Volumes` with a USB stick in.
  - *Expected:* Finder opens with the file selected, or at the folder; oMLX models listed read only; `/Volumes` can be browsed; no `._` files listed.

- [ ] **Q-85. The app bundle, the tray and the login item on macOS** — covers C-3.1, C-3.9, C-3.10 — priority **medium**
  - *Status:* checked by hand only.
  - *Steps:* install the Gateway's app bundle beside Workshop's; start it; open the tray menu; check the Dock; turn Launch at Login on, log out and in; turn it off.
  - *Expected:* Workshop finds the executable inside the bundle (C-3.1); the menu as C-3.9; no Dock icon; the login item registered and the Gateway starts at login without a window (on unsigned builds Launch at Login may not work: write down what happens).

---

## M. Windows desktop: tray, registry, Explorer

Any Windows computer; these touch the real registry, tray and Explorer, which tests replace with stand-ins.

- [ ] **Q-86. Model servers end with the Gateway after a hard kill** — covers S-1.22 — priority **high**
  - *Status:* fake only.
  - *Steps:* load `small`; end the Gateway from Task Manager (End task) or `taskkill /F /PID <pid>`; look for `llama-server.exe` and try its port.
  - *Expected:* no `llama-server.exe` left; its port closes within 5 seconds.

- [ ] **Q-87. "Show in Explorer"** — covers S-19.31, S-19.32 — priority **medium**
  - *Status:* S-19.32 untested (Explorer never opened); S-19.31 fake only.
  - *Steps:* `POST /admin/reveal` for a downloaded model's version, for its repo, for a model named by its file path; for `C:\Windows\notepad.exe`.
  - *Expected:* Explorer opens with the file selected, or at the folder; the answer as S-19.31; the system file refused, with no window.

- [ ] **Q-88. The tray, Launch at Login and the installer's hand-offs** — covers C-3.9, C-3.10, C-3.11 — priority **medium**
  - *Status:* checked by hand only.
  - *Steps:* open the tray menu (with and without `runvil-workshop.exe` beside the Gateway); turn on Launch at Login and look at `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` value `RunvilGateway`; sign out and in; turn it off; install with "Speech to Text" off and first-run the Gateway.
  - *Expected:* menu as C-3.9 (Workshop greyed out when absent); the value holds the path and `--login`, the Gateway starts at sign-in without a browser, the value goes when turned off; with `InstallSTT` 0 the generated configuration has no speech models.

---

## N. Workshop installed

A computer with Runvil Workshop and the new Gateway installed side by side (any system; Windows first, as most users have it). The contract with Workshop has its own automated tests (C-17); these are the checks that need the real app.

- [ ] **Q-89. Workshop finds, launches and supervises the Gateway** — covers C-1.4, C-2.2, C-2.3, C-3.2 to C-3.5, C-3.8, S-1.1, S-1.2 — priority **high**
  - *Status:* planned.
  - *Steps:* with no Gateway running, start Workshop; with a profile whose model is still downloading, start Workshop; while attached, end the Gateway from Task Manager; start a second `runvil-gateway` by hand.
  - *Expected:* Workshop starts the Gateway with no arguments and attaches within 30 seconds, even while the model downloads (the model answers 503 until ready, C-11.3); after the kill Workshop brings it back serving the same profile; the second launch opens the Settings page and exits, with one Gateway running.

- [ ] **Q-90. The Settings page in Workshop's panel** — covers C-8.1, C-8.2, C-8.4, C-8.5, S-20.2, S-20.4 — priority **high**
  - *Status:* planned.
  - *Steps:* open the Gateway panel in Workshop; click through every screen; stage and apply a change; start a download; compare with the page in a browser.
  - *Expected:* the page works through Workshop's bridge with no request of its own; paths shown empty and location codes used (key holder rules); no stop button, no progress line; the Logs view says to open Settings in a browser from the tray (S-20.36); apply, revert and download announced to Workshop.

- [ ] **Q-91. Profiles and progress from Workshop** — covers C-7.1 to C-7.4; planned S-10.23, S-10.26 — priority **high**
  - *Status:* planned.
  - *Steps:* define two profiles; switch from Workshop's model menu; watch Workshop's status bar during a load and a download.
  - *Expected:* the switch saves the choice; the models of the new profile load; the status bar shows loads and downloads as progress events (C-7.4); the profile reported in `/admin/status` is the new one.

- [ ] **Q-92. Workshop's model picker and chats** — covers C-5.1, C-5.2; planned S-6.21, S-9.1 to S-9.6 — priority **high**
  - *Status:* planned.
  - *Steps:* with local, online and alias models, open Workshop's model picker; chat with each; unload one and reopen the picker.
  - *Expected:* only ready models listed, each with `context` and `thinking`, no repeated names; chats work; an unloaded model leaves the list.

- [ ] **Q-93. Quit and stop** — covers C-3.7, S-1.24, S-1.26, S-20.28 — priority **medium**
  - *Status:* planned (S-1.24 real).
  - *Steps:* use Workshop's "Quit everything" while a model answers and a download runs; start again; stop from the Settings page in a browser (stop button).
  - *Expected:* the Gateway stops cleanly (download cancelled, `gateway.json` removed, no `llama-server` left); the browser page shows its stopped message; Workshop, if running, starts it again.

- [ ] **Q-94. Workshop dictation** — covers C-9.1 to C-9.3 — priority **medium**
  - *Status:* planned.
  - *Needs:* a microphone; a speech-to-text model configured.
  - *Steps:* dictate a few sentences in Workshop, with pauses; cancel one dictation half-way.
  - *Expected:* text appears as you speak and is finished at the end; no event dropped by Workshop (its log); cancelling clears it.

- [ ] **Q-103. The first llama.cpp install with no command line** — covers S-1.1, S-1.4, S-13.10, S-13.41, S-13.42, S-20.31 — priority **high**
  - *Status:* planned.
  - *Needs:* a computer with no `llama-server` on `PATH` and an empty or missing `~/.runvil/llama.cpp`; a profile with one small local model; a second try with that folder holding an older llama.cpp folder without the Gateway's record (as the existing Gateway leaves it).
  - *Steps:*
    1. Start Workshop (so it launches the Gateway); watch Workshop's progress line and `GET /admin/status`; chat with the model while the install runs and after.
    2. Repeat with the network cut, then open the Settings page in Workshop's panel and press **Install llama.cpp**.
    3. Repeat with the older folder in place.
  - *Expected:* step 1: Workshop attaches within 30 seconds; the progress line shows the install's percentage; chats answer 503 `model_provisioning` until the install ends, then the start-up model loads and answers; no confirmation is asked even for a build over 1 GB. Step 2: the automatic install fails, the Gateway keeps serving, loads give the "could not be installed automatically" reason; the button installs once the network is back. Step 3: nothing is installed by itself and the folder is untouched; the button asks before replacing it.

---

## O. WSL and the other engines

None of section 22 was ever built. Needs: for SGLang and vLLM, an NVIDIA RTX 30-series card or newer (or a data-centre card of that age), driver 580 or newer, administrator rights for one prompt, and about 20 GB free.

- [ ] **Q-95. SGLang on Windows through WSL** — covers S-22.1 to S-22.12, S-22.14 to S-22.17, S-22.20 to S-22.25 — priority **medium**
  - *Status:* planned.
  - *Needs:* Windows 10 21H2 or later or Windows 11, without WSL installed at first.
  - *Steps:*
    1. Read `GET /admin/engines`; install SGLang (`POST /admin/engines/sglang/install`, with `allow_wsl_install`); follow the job; restart Windows if asked and install again.
    2. Download a small full Hugging Face model, set its `engine = "sglang"`, load it, chat, read status and the engine's log.
    3. Cancel an install half-way; roll back after an update; remove the engine, then the private Linux environment.
  - *Expected:* WSL installed with one permission prompt and no Microsoft distribution added; the engine in `<cache_dir>/engines/sglang`; the model answers chat and old-style completions; keys never in command lines or logs (S-22.22); cancel and failure leave the active install untouched; removal leaves WSL and other distributions alone.

- [ ] **Q-96. SGLang and vLLM on Linux, vLLM on an AMD card** — covers S-22.12, S-22.13 — priority **low**
  - *Status:* planned.
  - *Needs:* Linux with an RTX 30-series card or newer; for the AMD part, Linux with an AMD card vLLM supports with ROCm.
  - *Steps and expected:* as Q-95 without WSL; on the AMD computer, vLLM installs and serves; under WSL, AMD cards are not offered.

- [ ] **Q-97. The AMD NPU engine** — covers S-22.18, S-22.19 — priority **low**
  - *Status:* planned.
  - *Needs:* Windows with an AMD Ryzen AI processor and AMD's NPU driver.
  - *Steps:* install the `npu` engine; list `GET /admin/engines/npu/models`; download one; load and chat.
  - *Expected:* installed into the program's own folder; models under `<model_storage_dir>/npu`; the model answers. (On other processors, including the owner's Intel NPU, it reads `supported: false`.)

---

## P. An audio or video model

Any computer with about 2.5 GB free; for video, FFmpeg's `ffmpeg` and `ffprobe` and a model whose projector reads video.

- [ ] **Q-98. Real recordings in chats** — covers S-14.3, S-14.7, S-14.27 to S-14.32; planned S-14.40 — priority **medium**
  - *Status:* real only with a few synthesized-speech samples (WAV, FLAC, FLAC in Ogg); MP3 and real human speech never; several formats never decoded from real files.
  - *Needs:* an audio model (for example `ggml-org/ultravox-v0_5-llama-3_2-1b-GGUF:Q4_K_M` with its projector).
  - *Steps:* send `input_audio` parts of real human speech as WAV, MP3, a phone voice memo (M4A), an Audacity FLAC, OGG Vorbis, AIFF, a 24-bit and an A-law WAV, a recording longer than 30 minutes, an Opus recording from a browser or phone; a recording on an earlier turn and with `tools`.
  - *Expected:* each answered with what was said; over 30 minutes 413; Opus refused with `Could not decode the provided audio file.` until S-14.40 is built (then answered); placement and tools rules as S-14.3 and S-14.7.

- [ ] **Q-99. Video clips** — covers S-14.4, S-14.5, S-14.33; S-14.39 is on the "later" list — priority **low**
  - *Status:* fake only (no FFmpeg and no video model ever).
  - *Steps:* with FFmpeg installed and a video model, send a short clip as a `video_url` `data:` URL; send one to a model that can't take video; remove FFmpeg from `PATH` and send again.
  - *Expected:* the clip described; `GET /props` shows video; the refusals of S-14.33; without FFmpeg, the model server's own error; if S-14.39 is built later, large clips are shrunk first and video is refused without FFmpeg.

---

## Q. Unusual computers

- [ ] **Q-100. The processor fallback when the Vulkan driver crashes, hangs or finds no device** — covers S-13.35 to S-13.40 — priority **medium**
  - *Status:* fake only; a real driver crash can't be caused on purpose.
  - *Needs:* a computer whose Vulkan driver crashes or hangs while llama.cpp starts (often older Intel or AMD built-in graphics with an old driver), or Vulkan installed with no usable device (a virtual machine, a remote desktop session); the program's own llama.cpp installed with `--install-llama-cpp` and no `--backend`.
  - *Steps:* load a small model; chat; unload and load again; end its `llama-server` and chat; reinstall with `--backend vulkan` and load.
  - *Expected:* the load works on the processor with `cpu_fallback` `vulkan_startup_crash`, `vulkan_startup_stall` or `vulkan_no_device` and the warning of S-13.37 in the log; a processor-only copy exists while it runs and goes on unload; the next load tries the card again; a build chosen by hand never falls back. A QA engineer may also write a real test of this against a copy of a real Vulkan install.

- [ ] **Q-101. Building llama.cpp from source** — covers S-13.18 — priority **low**
  - *Status:* planned; on the "later" list (DECISIONS.md D-138). Until it is built, check only that such a computer gets S-13.7's or S-13.13's error and keeps its old install.
  - *Needs:* a computer with no fitting ready-made build (or one whose build fails its try), with a C++ compiler and CMake already installed (NVIDIA's toolkit for CUDA).
  - *Steps:* install llama.cpp; load a model.
  - *Expected:* built from the same official release's source, tried and put in place like a ready-made build, the record saying it was built here; nothing installed that wasn't there.

---

## R. A computer in mainland China

- [ ] **Q-102. ModelScope chosen automatically, by time zone and by DNS server** — covers S-17.1, S-17.2, S-17.23 to S-17.28, S-18.8 — priority **low**
  - *Status:* S-17.1, S-17.2, S-17.24, S-17.27, S-17.28 fake only (ModelScope browsing and downloads were tried for real from outside China).
  - *Needs:* a computer in mainland China, or any computer whose network uses 223.5.5.5 as its DNS server; nothing set for `[downloads] hub`.
  - *Steps:* with China's time zone, read `GET /admin/system` (`hub`); load a model by `source`; with another time zone but the China DNS server, start and read again; move to other DNS servers and restart; set `RUNVIL_MODELSCOPE_FALLBACK=0`; name a model ModelScope doesn't have; search through `/admin/modelscope/relay/api/models?search=Qwen`.
  - *Expected:* `modelscope` with the time zone or the DNS server, `huggingface` without either (checked once per start); the variable switches it off; a missing model says to switch the source to Hugging Face; files and searches come from modelscope.cn in Hugging Face's shapes.

---

## Summary table

| Group | Items | High | Medium | Low |
|---|---|---|---|---|
| A. Any computer, with a real model in place of the stand-in | 16 (Q-1 to Q-16) | 2 | 10 | 4 |
| B. Large downloads and the real Hugging Face | 9 (Q-17 to Q-25) | 1 | 7 | 1 |
| C. A second drive, a USB stick, or a nearly full drive | 4 (Q-26 to Q-29) | 0 | 2 | 2 |
| D. Models from other apps, and an existing Hugging Face cache | 5 (Q-30 to Q-34) | 0 | 3 | 2 |
| E. Everyday apps and browsers | 5 (Q-35 to Q-39) | 0 | 3 | 2 |
| F. A second computer, a shared folder, a proxy, the public internet | 4 (Q-40 to Q-43) | 0 | 3 | 1 |
| G. Paid provider keys and real online providers | 8 (Q-44 to Q-51) | 2 | 5 | 1 |
| H. A computer with an NVIDIA graphics card | 11 (Q-52 to Q-62) | 4 | 3 | 4 |
| I. A computer with an AMD graphics card or AMD built-in graphics | 5 (Q-63 to Q-67) | 0 | 4 | 1 |
| J. A computer with two or more graphics cards | 2 (Q-68 to Q-69) | 0 | 2 | 0 |
| K. Linux | 8 (Q-70 to Q-77) | 2 | 4 | 2 |
| L. A Mac with Apple Silicon | 8 (Q-78 to Q-85) | 1 | 6 | 1 |
| M. Windows desktop: tray, registry, Explorer | 3 (Q-86 to Q-88) | 1 | 2 | 0 |
| N. Workshop installed | 7 (Q-89 to Q-94, Q-103) | 5 | 2 | 0 |
| O. WSL and the other engines | 3 (Q-95 to Q-97) | 0 | 1 | 2 |
| P. An audio or video model | 2 (Q-98 to Q-99) | 0 | 1 | 1 |
| Q. Unusual computers | 2 (Q-100 to Q-101) | 0 | 1 | 1 |
| R. A computer in mainland China | 1 (Q-102) | 0 | 0 | 1 |
| **Total** | **103** | **18** | **59** | **26** |
