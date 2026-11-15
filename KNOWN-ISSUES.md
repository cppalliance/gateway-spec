# Known issues

Known bugs and limits, kept apart from the behavior spec (SPEC.md). They were found in the earlier proof of concept, in Runvil's other programs, and in the outside programs the Gateway runs (llama-server, online providers, the operating system). Each entry names the S- (SPEC.md) and C- (COMPATIBILITY.md) IDs it touches.

Each entry gives a verdict:

- **Avoid:** a bug. The spec does not require it, and the builder must not reproduce it. A test idea is given where one helps.
- **Kept as specified:** a gap in the behavior SPEC.md describes on purpose (to match the reference behavior the owner chose, or until the owner decides). It is listed so nobody mistakes it for a bug to fix without the owner, and so nobody is surprised by it.
- **Live with:** a limit of llama-server, a provider, the operating system or another Runvil program. The Gateway cannot remove it; it can only avoid making it worse.

IDs `K-<n>` are never reused. The last group holds general lessons for writing reliable tests.

## 1. Bugs the rewrite must not repeat

### K-1 The embedding model changed while its old helper is still loading

- **Related:** S-15.37, S-15.39, S-10.9
- **What goes wrong:** when the default embedding model setting changes while the old embedding helper is still loading (waiting for room), the unload's cancel can be missed. The old model then loads fully, and meanwhile every embeddings request and every setting change waits.
- **When:** a setting change landing in the short window while the old helper waits for room.
- **Rewrite:** Avoid. An unload must never be able to miss a load that is waiting.
- **Test idea:** make a fake helper load slowly, change the embedding model during the load, and check the old load is cancelled and the new model answers.

### K-2 Programs without a key could load models and change settings

- **Related:** S-3.2, S-3.6, C-10.2
- **What goes wrong:** in the earlier proof of concept, a program on this computer with no key could still load models with any chat template or load mode and change some owner settings (for example the request monitor switch or the models folder).
- **When:** keyless local access turned on.
- **Rewrite:** Avoid. Keyless programs get only the routes S-3.2 lists; everything else needs the key or the sign-in cookie (S-3.6).
- **Test idea:** with a client that truly sends no key (see K-82), call every `/admin/` route and the load and unload routes and expect 401 `unauthorized`.

### K-3 Reading a log read the whole file

- **Related:** S-21.6, S-21.7
- **What goes wrong:** reading or following a log loaded the whole file into memory to return only its last MiB. A large verbose model server log then cost that much memory on every poll.
- **When:** the log viewer open on a large log.
- **Rewrite:** Avoid. Read only the end of the file.
- **Test idea:** a 500 MB log file; reading it must not raise the process's memory by more than a few MiB.

### K-4 A request arriving just as its model server is stopped

- **Related:** S-10.10, S-10.11, S-10.18, S-1.13, S-1.17
- **What goes wrong:** between the check "this model is not busy" and the model server being stopped (idle unload, making room), a new request can be handed the server that is about to stop. The single retry then reloads the model. Also, another model's load can stop a model in the middle of saving its conversations before an idle unload; that save is thrown away.
- **When:** rare timing, mostly with one model at a time and frequent switches.
- **Rewrite:** Avoid. The "not busy" check and the stop should be one step that a new request cannot slip into, and a save in progress should finish or be cancelled cleanly, not lost.
- **Test idea:** hold a fake model server's stop for a moment, send a request in that moment, and check it is never sent to the stopping server.

### K-5 Load progress shows a finished load for an unloaded model (kept as specified)

- **Related:** S-10.22
- **What it is:** load progress numbers are not reset by an unload, so a model once loaded shows `fraction` 1.0 while unloaded. A page that polls progress should read `phase` (`unloaded`) as well as `fraction`.
- **When:** any page that polls progress after an unload.
- **Rewrite:** Kept as specified: S-10.22 describes the behavior as it was built (the conductor's settlement, DECISIONS.md D-91).
- **Test idea:** load, unload, read the progress route: `phase` is `unloaded` and `fraction` is 1.0, as S-10.22 says.

### K-6 Early cancels kept without any limit

- **Related:** S-8.20
- **What goes wrong:** cancel values that match no running request are kept for 30 seconds with no limit on their number, and each may be as long as a request body. A burst holds that much memory for 30 seconds.
- **When:** a buggy or hostile key holder sending many cancels.
- **Rewrite:** Avoid. S-8.20 caps the store: at most 1,024 kept values, each at most 256 characters (DECISIONS.md D-95).
- **Test idea:** send 1,025 unmatched cancels and check the first is no longer kept; send one of 257 characters and check it is not kept.

### K-7 The one-call rule can let two calls through in a stream

- **Related:** S-7.21, S-7.11
- **What goes wrong:** with `parallel_tool_calls: false`, when a call repaired from text and a later real call both stream, the rule keeps only the pieces of call index 0, so both calls could pass.
- **When:** rare; both kinds of call in one streamed reply.
- **Rewrite:** Avoid. One call means one call, whichever way it was made.
- **Test idea:** a fake model server stream with a text call followed by a real `tool_calls` delta; the client must see exactly one call.

### K-8 A plain reply over 64 MiB is undefined

- **Related:** S-7.10
- **What goes wrong:** tool-call repair reads a plain reply up to 64 MiB; what happens beyond that was never described.
- **When:** a huge non-streamed reply.
- **Rewrite:** Avoid undefined behavior: give such a reply a defined answer (a clear error, or the reply passed on unrepaired).
- **Test idea:** a fake model server answering 65 MiB of text.

### K-9 A picture waiting for the budget keeps waiting after its request ended

- **Related:** S-14.25, S-14.26, S-14.37
- **What goes wrong:** a picture waiting for room in the picture memory budget still holds one of the decode places, and when its request ends (caller gone, cancel) the wait is not given up.
- **When:** a large picture waiting while its caller gives up.
- **Rewrite:** Avoid. A request that ends gives up its place and its wait. (The lack of fairness itself is K-48, kept.)
- **Test idea:** fill the budget, start a large-picture request, cancel it, and check its place is freed at once.

### K-10 A link inside a local folder can still lead to another computer

- **Related:** S-2.18, S-19.21, S-19.22
- **What goes wrong:** paths on other computers are refused by their text. A symbolic link or junction inside a local folder that leads to `\\host\share` is still followed wherever a folder is resolved, including in the folder browser, so Windows may contact that computer (and normally send the user's Windows sign-in hash).
- **When:** a link or junction placed in a scan folder, a browsed folder or another chosen folder.
- **Rewrite:** Avoid where it can be done without contacting the other computer (for example by reading where the link points before following it). If it cannot, ask the owner.
- **Test idea:** a junction to a UNC path inside a browsed folder; the browser must not open a network connection. Needs the right to make links on the test computer.

### K-11 Redirects from providers and key headers

- **Related:** S-16.12, S-16.11
- **What goes wrong:** the earlier proof of concept's documents don't say whether a provider redirect to another host kept `x-api-key` or `x-goog-api-key` attached. Common HTTP libraries drop only `Authorization` on a cross-host redirect.
- **When:** a provider (or a hostile endpoint address) answering with a redirect to another host.
- **Rewrite:** Avoid. S-16.12 sets the rule: no key header ever follows a redirect to another host.
- **Test idea:** a fake provider redirecting to a second fake host; the second host must receive no key header of any kind.

### K-12 Copies known only by their size are trusted

- **Related:** S-17.18, S-17.21, S-18.41
- **What goes wrong:** a file published again with the same size is missed in a Hugging Face cache without blob links (common on Windows), so an update is not seen.
- **When:** a same-size re-publish.
- **Rewrite:** Avoid: build S-18.41 (planned) rather than the size-only rule.

### K-13 An unfinished file left by an older version fails its checksum once

- **Related:** S-18.42
- **What goes wrong:** a `.part` file left by an older version fails its checksum once before the download starts over.
- **Rewrite:** Avoid: build S-18.42 (planned).

### K-14 Scans have no time limit

- **Related:** S-19.41, S-19.11, S-9.7
- **What goes wrong:** a slow or sleeping drive in a scan folder slows every library listing. The Ollama manifest walk has no entry cap.
- **Rewrite:** Avoid: build S-19.41 (planned). The entry cap for the Ollama walk is on no list (the reference behavior has none); ask the owner before adding one.

### K-15 Video clips sent to a model server without FFmpeg

- **Related:** S-14.33, S-14.39
- **What goes wrong:** clips are passed on as they came even to a model server that cannot find FFmpeg, which then fails with its own error.
- **Rewrite:** Kept as specified: the refusal comes with S-14.39, which is on the "later" list (the owner's item 60, "video stays left out"; DECISIONS.md D-92). Until then the model server's own error reaches the caller (S-4.18).

### K-16 Browser microphone recordings and phone photos refused

- **Related:** S-14.30, S-14.40, S-14.41, S-14.20
- **What goes wrong:** Opus recordings (what a web page records from the microphone) get a 400; HEIC and AVIF photos are refused.
- **Rewrite:** Avoid: build S-14.40 and S-14.41 (planned). Rarer picture formats (TGA, PSD, PCX, SGI, ICNS, JPEG 2000, EPS, XBM, XPM, arithmetic-coded and 12-bit JPEGs) stay refused; they are on the "later" list (S-14.42, the owner's decision).

### K-17 Fitting uses every card and ignores loads in progress

- **Related:** S-12.33, S-12.32, S-12.38, S-12.49
- **What goes wrong:** fitting uses every chosen or detected card (no search for the fewest cards that fit), does not count memory planned by other models that are still loading, and leaves no extra margin after running out of memory while serving.
- **When:** several cards, or two loads at once.
- **Rewrite:** Avoid the fewest-cards gap by building S-12.49 (planned). The other two are kept as specified until the owner decides.

## 2. Gaps the spec keeps for now

These are the Gateway's own behavior as SPEC.md describes it. They are not bugs to fix without the owner, but the builder and testers should know them.

### K-18 One shared key gives full powers

- **Related:** S-3.1, S-3.6, S-3.16, S-8.19, S-8.22, C-10.1
- **What it is:** any program given the key (or able to read `gateway.json` or `gateway.toml`) has the owner's full powers: paid provider keys, downloads, settings, and stopping any reply. Only the request monitor and the load logs are kept from it (Settings page's sign-in cookie only, S-21.2). Reply ids `req-<n>` are guessable, and a program can stop another app's reply by its `conversation_id` or in advance with a `cancel_token`.
- **Rewrite:** Kept as specified until named keys (S-3.16, ENHANCEMENTS.md) exist.

### K-19 Workshop's panel counts as a program holding the key

- **Related:** S-3.8, S-3.9, S-3.21, S-20.4, S-20.36, S-21.2, C-8.4
- **What it is:** Workshop's proxy forwards only the bearer key, so the Gateway cannot tell the owner's Settings panel inside Workshop from any program with the key. In the panel, real paths show as location codes (and empty file paths), downloads and Discover get no saved Hugging Face token (gated repos refused), the public address cannot be turned on, the log viewer and the request monitor do not work (the owner's decision: Settings page's sign-in cookie only; they work in a browser opened from the tray), and "Show in Explorer" does not work for a file without a repo. Workshop's proxy also adds the Gateway's own key (scope `admin`) to every `/admin/` call, so anything that can reach Workshop's proxy bypasses key scopes, and the change log records the panel as the Gateway key, not the page.
- **Rewrite:** Kept as specified (the owner's decision: inside Workshop's panel the page counts as a program holding the key; everything works in a browser opened from the tray). A tighter Workshop-side bridge is Workshop's work.

### K-20 An open Settings page stops working after a restart

- **Related:** S-3.3, S-20.3, S-20.28, C-3.8
- **What it is:** the sign-in cookie is made with a secret chosen at each start, so after a restart an open page stops working until it is opened again from the tray. The page shows a plain message.
- **Rewrite:** Kept as specified.

### K-21 Saving the Hugging Face token for key holders on two routes

- **Related:** S-9.18, S-17.5, S-18.13, S-10.30, S-3.8
- **What it is:** asking about a Hugging Face repo not on the computer, and a load that must first download its model when the request sends no token, use the owner's saved token even for a program holding the key. The gated-repo refusal's wording ("automatic download never uses this server's Hugging Face identity") is true of the download, not of the load that follows.
- **Rewrite:** Avoid (the owner's decision): neither uses the saved token for a program holding the key any more (S-9.18, S-18.13, planned).

### K-22 `/health` lists model names to everyone

- **Related:** S-4.15, S-3.4, C-2.1
- **What it is:** `/health` is open to every caller, also through the home-network listener, and lists the configured and active models' public names. Only `version` is kept to admitted callers.
- **Rewrite:** Kept as specified.

### K-23 `/props` loads the model it is asked about

- **Related:** S-4.11, S-10.2
- **What it is:** where a model server's own `/props` only describes what is running, the Gateway's loads the model asked about; an app that asks `/props` first starts a load (or gets the refusal when loading on request is off).
- **Rewrite:** Kept as specified.

### K-24 Anthropic-shaped errors only after the route starts

- **Related:** S-4.8, S-3.1
- **What it is:** on the Anthropic routes, refusals made before the route runs (401 from the key checks, 403s) keep the contract's error shape, not Anthropic's.
- **Rewrite:** Kept as specified.

### K-25 Counting a chat's tokens needs `model` when several are loaded

- **Related:** S-4.5, S-4.1
- **What it is:** with several models loaded, the count asks for `model` rather than guess.
- **Rewrite:** Kept as specified.

### K-26 Request clean-up covers OpenAI chats only

- **Related:** S-5.31, S-5.13, S-5.17, S-5.21, S-5.24
- **What it is:** the field list, safe tool schemas, history tidying and control-word disarming apply to OpenAI chats only. Anthropic Messages and Responses requests (Claude Code, Codex) reach the model server with only the Gateway's own fields removed, so user text there is not disarmed and tool schemas there are not made safe.
- **Rewrite:** Avoid: build S-5.32 (planned; the owner's decision: Anthropic and Responses requests are cleaned up as chats are).

### K-27 Smaller differences in request clean-up

- **Related:** S-5.1, S-5.7, S-5.12, S-5.23, S-5.24, S-5.26
- **What it is:** `stream_options.include_usage` is not forced on, `top_k: -1` is not turned into 0, and no date line is added to the system message (on the "later" list, S-5.33, the owner's decision). Control words split across two text parts are not caught; ids made equal by disarming are not renumbered; Gemma's `tool_responses` field is not handled; rewritten tool-call arguments keep non-ASCII characters as they are; a continued reply of thinking only is not refused on older llama.cpp builds. The tool-support test of a template is a text search, not a reading of its syntax. The fallback control-word list is the one the spec gives. Unusual numbers (such as `1e+20`) inside a non-text block of a moved system turn may be written differently from the original. An unknown model gets 404 before its body is checked.
- **Rewrite:** Kept as specified.

### K-28 Model families matched anywhere in the name or path

- **Related:** S-6.3, S-6.4, S-6.5
- **What it is:** family matching looks for the pattern anywhere in the name, and a file model is matched by its full path, so a folder name can pick a family (a path holding `seed` or `kimi`, for example).
- **Rewrite:** Kept as specified.

### K-29 Thinking checks are text searches

- **Related:** S-6.14, S-6.16, S-6.18, S-6.21, S-11.13
- **What it is:** the thinking split and the template checks are plain text searches of the template. Budget options are not checked against what the installed llama-server knows, so an older llama-server refuses to start instead of giving a clear refusal. `effort_levels` and `default_temperature` are not reported for local models in `/v1/models`, although the contract allows them.
- **Rewrite:** Kept as specified.

### K-30 Order of repair and thinking split differs between plain and streamed replies

- **Related:** S-7.10, S-7.11, S-6.16, S-6.17
- **What it is:** in a plain reply, repair runs before the thinking split, so a call written inside `<think>` text may be repaired; in a stream the split comes first and it is not. Real llama-server usually splits thinking itself.
- **Rewrite:** Kept as specified.

### K-31 Tool-call repair: ids, Gemma 4 values, typing

- **Related:** S-7.2, S-7.7, S-7.8, S-7.10, S-5.24
- **What it is:** repaired chat call ids (`call_repaired_0`, `_1`, ...) repeat from reply to reply. In Gemma 4's bare values, a value containing `, key:` is split there (`{query:find a, b:c}` gives two arguments). Whole-reply bare JSON calls are not repaired (the owner's decision, S-7.2), so text copied from a web page or file cannot become a call that way. Schema typing turns the text `no` into `false` for a boolean (meant) and leaves numbers that can't be kept exactly as text.
- **Rewrite:** Kept as specified.

### K-32 One call at a time, Anthropic and Responses

- **Related:** S-7.22, S-7.19
- **What it is:** Anthropic `disable_parallel_tool_use` is not applied when llama-server itself streams several `tool_use` blocks; Responses `parallel_tool_calls: false` limits only repaired calls, and only in plain replies.
- **Rewrite:** Kept as specified (the model server makes those calls itself).

### K-33 Streaming: headers, cut-offs and keep-alives

- **Related:** S-8.1, S-8.2, S-8.7, S-8.10, S-8.21, C-4.3
- **What it is:** an early stream loses headers the finished answer would have had (for example `Retry-After` on a 503), because its status was already sent. Plain replies cut off by a time limit, a cancel or a forced unload end mid-body with no error text. Keep-alives are sent only between events, so a model server that stalls in the middle of an event gets none. On `/v1/responses`, the Gateway's own mid-stream errors use the chat form `data: {"error": ...}`, not `response.failed` (only an early stream's error uses `response.failed`).
- **Rewrite:** Kept as specified. The first two come from HTTP itself (a status cannot change once sent).

### K-34 Shortening a conversation is an estimate

- **Related:** S-8.26, S-8.27, S-8.28, S-8.29
- **What it is:** each cut estimates size as characters divided by 4, not tokens, so all four sends can still be refused. Each request is cut afresh; nothing is remembered between requests. `trim_context: "middle"` acts as `"off"` on an ordinary chat without saying so.
- **Rewrite:** Kept as specified.

### K-35 Memory admission is strictly first come, first served

- **Related:** S-8.15, S-8.12
- **What it is:** one large request waiting for the whole shared memory pool holds up small ones behind it.
- **Rewrite:** Kept as specified.

### K-36 Names: forgiving matches, shared public names, aliases

- **Related:** S-9.9, S-9.10, S-9.12, S-9.13, S-9.17, S-9.19, S-9.20, S-9.1
- **What it is:** forgiving names take the first match in the library's order, so a folder or file name can win over the model the caller meant. Two files with the same public name: programs reach only one by name (the loaded one, else the first), and they share one set of per-model settings; the other needs its location code, which only the load, unload and status routes take, so the details, chat-template and validate routes cannot ask about it. Aliases match ignoring letter case, but `/v1/models` ids are exact text (an alias written `Fast` lists as `Fast` and also answers `fast`).
- **Rewrite:** Kept as specified.

### K-37 Found models have an empty description

- **Related:** S-9.2
- **What it is:** `description` is `""` for every local model without a `description` key (all models found on disk). Workshop and the Harness client accept it; a model picker may show nothing under the name.
- **Rewrite:** Kept as specified (the owner's decision: an empty description, nothing automatic).

### K-38 Some BERT embedding models are missed

- **Related:** S-9.16, S-15.33
- **What it is:** plain `bert` architecture counts as "not embedding" unless the file's pooling type says otherwise; a BERT embedding model without a pooling key is missed unless its entry says it is an embedding model.
- **Rewrite:** Kept as specified.

### K-39 Two apps on two models with one model at a time

- **Related:** S-10.2, S-10.11, S-10.18
- **What it is:** with `max_loaded_models = 1` and `load_on_request` on, each switch reloads the whole model and loses its conversation memory (only idle unloads save it). When the other model is mid-reply, the request gets 503 `model_busy` at once instead of waiting.
- **Rewrite:** Kept as specified.

### K-40 Loading and unloading: smaller gaps

- **Related:** S-10.4, S-10.15, S-10.16, S-10.17, S-10.19, S-10.28
- **What it is:** restoring saved conversations happens before the model is marked ready (up to 30 s per slot) while the request that caused the load waits. A load that fails is retried by each request that waited on it, one after another, so a slow failing model is read several times. A model the owner loaded counts as loaded by a request once a request restarts it after a crash, so `idle_unload_requested_only` no longer spares it. `pin_in_memory` stops idle unload only; pinned models are still unloaded to make room. With the defaults (`load_on_request` off) idle unload never happens even with `idle_unload_seconds` set. `model_not_loaded` carries `Retry-After: 5` although the model will not load by itself while loading on request is off.
- **Rewrite:** Kept as specified.

### K-41 Saved conversations

- **Related:** S-10.18, S-10.20, S-10.21
- **What it is:** saved conversation files hold the conversation text; on Windows the folder gets no extra protection. Setting the idle time to 0, or turning on `pin_in_memory`, does not delete kept saves.
- **Rewrite:** Kept as specified.

### K-42 Load settings that fail only at load

- **Related:** S-11.13, S-11.17, S-11.19, S-11.20, S-11.7
- **What it is:** the template check covers only templates given as text; a template named by `chat_template_file` or `--chat-template-file`, or the model file's own, is read by the model server and fails only at load. An option the model server does not know is not refused when saved; it fails the load after room was made, so with one model at a time the working model has already been unloaded. When the model server's help cannot be read, options are passed as if the build had them. A plain load route call (no `gpu_layers`) of a running model whose layers came from its entry starts it again with automatic fitting.
- **Rewrite:** Kept as specified.

### K-43 The memory estimate reads high or low

- **Related:** S-12.20, S-12.24, S-12.28, S-15.23, S-11.5
- **What it is:** experts kept in the computer's memory (`n_cpu_moe`, `-ot`, `--cpu-moe`) are not priced, so the card figure reads high and says so (`moe_offload_unpriced`). A helper model's own working memory is not priced (reads low); DSpark and DFlash helpers are not priced in the version estimate. Slots count as one pool whatever the model server does, and 1 slot is assumed when `parallel` is unset (the model server's own default is 4 sharing).
- **Rewrite:** Kept as specified.

### K-44 Card checks and the offload planner

- **Related:** S-12.14, S-12.40, S-12.41, S-12.42
- **What it is:** on Vulkan builds the Gateway does not check card numbers, so a wrong number fails the load at the model server (502) after room was made. The offload planner is experimental, off by default, never runs on shared-memory cards, was slower than llama.cpp's own fitting in most measurements, and its plans are unproven on a real card.
- **Rewrite:** Kept as specified.

### K-45 llama.cpp updates and switches

- **Related:** S-13.7, S-13.9, S-13.14, S-13.25, S-13.32, S-13.35 to S-13.37
- **What it is:** a switch cuts off replies in progress; the update refuses while a reply runs unless `force`. The switch answers 200 with `started: false` for refusals while the update answers 409: two styles side by side. The rate-limit hold does not cover the installs' own GitHub lookups. The record checks after the swap are only a last guard: if one trips, the job says `error` while the new build is already in place. CUDA builds are picked by the driver's CUDA major version only, so a very new card with an older driver may get a build without code for it. The processor fallback has never run with a real crashing or hanging driver; after a reading that was not suspect, a real driver hang ends at the total time limit with advice, not a replay.
- **Rewrite:** Kept as specified.

### K-46 Converted pictures and decoded recordings differ slightly

- **Related:** S-14.20, S-14.21, S-14.23, S-14.30
- **What it is:** converted pictures can differ from another converter's by a colour level here and there, and PNG and JPEG files differ byte for byte; a re-written sideways JPEG is usually larger; a picture's colour profile (ICC) is not copied into a converted PNG. A JPEG lacking only its end marker is refused. Which pictures count as transparent can differ for rare files (for example a 32-bit BMP without an alpha mask). Decoded recordings can differ by a sample or two in length and slightly in value; channels are averaged equally; a recording whose rate changes midway is read at its first rate.
- **Rewrite:** Kept as specified.

### K-47 Media limits that meet each other

- **Related:** S-2.29, S-14.4, S-14.35
- **What it is:** the default 64 MiB request limit is below the 64 MB clip limit written in base64 (about 85 MiB), so the request limit refuses such a clip first. Whether a model takes audio comes from the projector's header only.
- **Rewrite:** Kept as specified.

### K-48 The picture budget has no fairness, and recordings are outside it

- **Related:** S-14.25, S-14.26, S-14.30
- **What it is:** a large picture can keep waiting while small ones keep fitting. The share counts the decoders' own memory by format (partly measured, partly from how the formats work); the operating system's own heap overhead is not counted. Recordings are not under the picture budget: 12 recording decodes at once could still need several GB.
- **Rewrite:** Kept as specified ("taking turns" is on the later list). See K-9 for the part that is a bug.

### K-49 Proxy settings read for picture links

- **Related:** S-14.17, S-14.18
- **What it is:** a `no_proxy` entry `host:443` does not match a link that writes `:443`; on macOS the system's proxy settings are not read (only the environment); Windows `ProxyOverride` is matched against the name only.
- **Rewrite:** Kept as specified.

### K-50 Adapters: checks and duplicates

- **Related:** S-15.4, S-15.5, S-15.6, S-15.20
- **What it is:** an adapter a load route call names was not checked before the model server started, so a bad path failed only after other models were unloaded to make room and a running copy of the same model was stopped; the owner's decision fixes this (S-15.4, planned). The same adapter twice is judged from spellings only: two names for one file through a link or a Windows short (8.3) name are not caught, and the model server applies it twice. `--spec-default` is added to every `auto` load without checking the build lists it; on a model server without it every `auto` load fails until the model is set to `off`.
- **Rewrite:** Kept as specified.

### K-51 Disk checks ask for more room than used

- **Related:** S-18.32, S-18.39, S-18.20, S-15.27
- **What it is:** the disk check before a download a request names counts an MTP head from the file list, even when the model carries its own head. Free-space checks give way when the space cannot be read.
- **Rewrite:** Kept as specified.

### K-52 Downloads: Xet and updates on Windows

- **Related:** S-18.9, S-18.10, S-18.11, S-18.26, S-18.30
- **What it is:** Xet transfers never resume (a cut-off Xet file starts over), and the 24-hour "Xet off" switch is forgotten at a restart. A real Xet download showed 0% and then 100% (its bytes are counted late). On Windows an update can fail while the model runs from the older file.
- **Rewrite:** Kept as specified.

### K-53 Translations to other providers drop what they can't carry

- **Related:** S-16.15, S-16.17, S-16.18, S-16.19, S-16.13
- **What it is:** the Anthropic translation leaves out fields Anthropic's format has no place for (`seed`, `response_format`, `top_k`, `presence_penalty`, ...) without saying so; Gemini drops picture links that are not `data:` addresses; Gemini tool-call ids are made up (`call_<i>`). An Anthropic stream that ends cleanly without `message_stop` is closed as if finished, so a provider-side cut looks like a complete reply. An endpoint whose saved key can't be read still serves its models with no key header, and the caller sees the provider's 401.
- **Rewrite:** Kept as specified.

### K-54 The Hugging Face and ModelScope relays

- **Related:** S-17.11, S-17.12, S-17.3, S-17.24, S-17.28, S-3.21
- **What it is:** relay next-page links always start `http://`; harmless while the relay is for this computer only (the public address cannot reach it). The ModelScope relay reads whole answers into memory with no size cap, so a file bigger than ModelScope's list claims is held in full. ModelScope downloads and the version list read revision `master`, while the relay resolves the repo's `HEAD`; a repo whose default branch is not `master` lists differently in the two.
- **Rewrite:** Kept as specified.

### K-55 Models on disk: Ollama links, devices, junctions, removal, sizes

- **Related:** S-2.18, S-19.4, S-19.11, S-19.12, S-19.24, S-19.35, S-19.38, S-15.7
- **What it is:** on Windows, Ollama models usually run through hard links; an old hard link keeps the blob's disk space in use after Ollama deletes or re-pulls the model, and old links are removed only by "clear". Windows device names (`CON`, `NUL`, `COM1`, ...) in paths are not refused; a path ending in one could make a request wait on a device. Junctions are never entered in the Ollama walk. In Remove from disk, when a later target resolves outside the models folder, earlier targets may already be deleted. Windows cache sizes count each hard-linked file every time it is seen, so sizes can read high. GGUF adapters in scan folders are listed as models and refused only when loaded.
- **Rewrite:** Kept as specified.

### K-56 Settings: hand edits, the cache overlap and lost keys

- **Related:** S-2.9, S-2.14, S-2.20, E-1.3
- **What it is:** hand edits made to `gateway.toml` while an edit is staged are overwritten by the next apply (ENHANCEMENTS.md E-1.3 plans the fix). The overlap check depends on `HF_HUB_CACHE` and `HF_HOME`; if one changes later so that it overlaps, the configuration becomes invalid and the Gateway will not start. Keys saved under a lost `secret.key` stay unreadable until entered again.
- **Rewrite:** Kept as specified.

### K-57 Model server logs pile up

- **Related:** S-1.12, S-19.38, S-21.3
- **What it is:** each model server start writes a new log file per name and port, and nothing cleans old ones; "clear" never empties the log folder, so it can grow without limit.
- **Rewrite:** Kept as specified. A clean-up rule for old model server logs is on the "later" list (the conductor's settlement, DECISIONS.md D-97; S-1.12).

### K-58 Log hiding misses bare keys

- **Related:** S-21.11, S-21.12, S-21.13, S-21.26, S-3.15, S-21.2
- **What it is:** key hiding misses bare keys with no prefix and no name beside them (the Gateway's own key, named keys, Mistral and Together keys) and conversation text a model server writes in verbose mode. The Gateway's own keys never reach model server logs, so this matters only for keys a user puts into `extra_args`, `env` or a prompt. Key holders see real paths in the log routes and inside the logs, unlike the routes of S-3.9 (these routes are for this computer only).
- **Rewrite:** Kept as specified.

### K-59 The design's fit badge is a rough guess

- **Related:** S-20.9, S-20.17, S-20.40
- **What it is:** the badge (size × 1.2 against free card memory) is rough; better "fits on this computer" marks are planned. Speech models are not in the library route, so they appear on Profiles only, not on the Local tab.
- **Rewrite:** Kept as specified until the marks of S-20.40 are built; they then replace the badge (the owner's decision).

### K-60 Other engines can't run on the owner's laptop

- **Related:** S-22.1, S-22.8, S-22.9, S-22.12
- **What it is:** the owner's laptop (Intel Arc 140V, no NVIDIA or AMD card, Intel NPU, no WSL) can run none of the engines; only refusals and route shapes can be tried there, with fakes standing in. Installing WSL changes Windows settings (one permission prompt, perhaps a restart), so the spec asks for `allow_wsl_install`. SGLang's first install is large (about 4.4 GB of downloads, probably 10 GB or more on disk, an estimate) and a model's first start can take up to hours. The pinned versions (SGLang 0.5.20, CUDA 13, Ubuntu 24.04) will age.
- **Rewrite:** Kept as specified; planned behavior.

## 3. Limits of llama-server and other outside programs

### K-61 "Required" lets the model write text before the forced call

- **Related:** S-7.18, S-7.19, S-7.17
- **What the limit is:** llama-server's `tool_choice: "required"` (the only way to force a call, and what it does with Anthropic's `{"type": "tool"}`) forces a call before the reply ends, not at its start. The model may write text first; with a small `max_tokens` the text can use up the room and no call comes (the reply stops by length). If the question doesn't suit the forced tool, the model may explain itself at length first. Seen on a real Qwen3.5-4B (b12246): a 70-odd-token paragraph, then the forced call; read in llama.cpp's own source (`common/chat-auto-parser-generator.cpp`).
- **When:** forcing one tool, especially with a small reply limit.
- **Rewrite:** Live with.
- **Test idea:** force a tool the question doesn't suit, with room for 2,000 tokens, and expect the call to come (text beside it allowed).

### K-62 llama-server can't read a `tool_choice` object

- **Related:** S-7.17, S-7.18
- **What the limit is:** llama-server quietly treats a `tool_choice` object as "auto". So a named tool that is not offered goes on unchanged and is not forced.
- **Rewrite:** Live with.

### K-63 A model server's own port is reachable by local web pages

- **Related:** S-1.7, S-1.8, S-3.12
- **What the limit is:** each model server listens on this computer only, on a random port, protected by a random key; a web page in the owner's browser can still find the port by scanning, and llama-server's `/health` answers without the key. If the key ever leaked, a web page could use the model server directly.
- **Rewrite:** Live with. Keep the key random, passed in the environment (never on the command line) and out of every log.

### K-64 Another program can take a model server's port

- **Related:** S-1.8, S-1.9
- **What the limit is:** the 60-second rule only stops the Gateway handing out a port twice; another program (or the Gateway's own outgoing connections) can still take the port before the model server starts, which shows as a failed load. A test of it cannot fail on Windows.
- **Rewrite:** Live with (the operating system hands out ports).

### K-65 Older llama.cpp builds lack some routes and options

- **Related:** S-4.18, S-11.13, S-11.17, S-15.20, S-6.18
- **What the limit is:** an older llama.cpp without `/v1/messages` or `/v1/responses` answers its own 404, which the caller gets as the model server's error (the Gateway does not translate formats for local models). An older build without an option the Gateway passes (budget options, `--spec-default`) refuses to start.
- **Rewrite:** Live with.

### K-66 llama-server splits `FILE:SCALE` at every colon

- **Related:** S-15.2
- **What the limit is:** on Windows, a weighted adapter (scale other than 1) on a drive other than the Gateway's working folder's cannot be passed, because llama-server splits `FILE:SCALE` at every `:`. The Gateway refuses it.
- **Rewrite:** Live with.

### K-67 llama-server loads only GGUF adapters

- **Related:** S-15.12, S-15.7
- **What the limit is:** PEFT adapter folders are listed but cannot be loaded; the refusal points to llama.cpp's converter.
- **Rewrite:** Live with.

### K-68 The file-content filter depends on llama.cpp's function names

- **Related:** S-15.8
- **What the limit is:** error texts are cleaned by recognising llama.cpp's own function names; a future llama.cpp that quotes a file from another function would get through.
- **Rewrite:** Live with; recheck with each llama.cpp release.
- **Test idea:** a real test loading a text file and a non-adapter GGUF as adapters, checking no file text reaches the reply.

### K-69 Speed lines depend on llama-server's metric names

- **Related:** S-21.25, S-4.12
- **What the limit is:** speed lines read llama-server's metric names (`llamacpp:tokens_predicted_total` and the like) and its `/slots` fields; a release that renames them silently stops the lines.
- **Rewrite:** Live with; recheck with each llama.cpp release.

### K-70 Saved conversations need a plain-ASCII folder on Windows

- **Related:** S-10.18, S-11.11
- **What the limit is:** on Windows, when the save folder's path is not plain ASCII, no `--slot-save-path` is passed, so idle unloads save nothing.
- **Rewrite:** Live with (the spec treats it as a model server limit).

### K-71 MTP was not faster on the test laptop

- **Related:** S-15.14, S-15.20
- **What the limit is:** in the one real run, MTP was no faster than `off` (12.5 against 13.6 tokens a second, 95% of drafts accepted), with a much slower prompt step. Cause not known.
- **Rewrite:** Live with (llama.cpp's performance); one run only.

### K-72 Card tools: amd-smi, nvidia-smi, Jetson, MIG

- **Related:** S-12.2, S-12.3, S-12.4
- **What the limit is:** on Windows, running `amd-smi` can raise a permission prompt, so AMD cards are not read with it unless `RUNVIL_ENABLE_AMD_SMI` is set. NVIDIA without `nvidia-smi` (no driver-library fallback), Jetson and MIG partitions, and AMD's numbering differences between amd-smi and HIP are not handled.
- **Rewrite:** Live with.

### K-73 Providers that refuse fields they don't know

- **Related:** S-16.8, S-16.21, C-4.1
- **What the limit is:** fields pass to providers unchanged (owner's decision), so a provider that refuses unknown fields can fail a request. The Harness client sends `chat_template_kwargs` to models marked `switchable`; an online model marked `switchable` whose provider refuses unknown fields would fail every Harness round.
- **Rewrite:** Live with. The owner's decision: the Gateway does not fix or drop fields a provider refuses (that would break "pass through unchanged", S-16.8).

### K-74 Hard links on Windows keep disk space

- **Related:** S-19.12, S-19.35
- **What the limit is:** symbolic links usually need Developer Mode on Windows, so hard links are the usual fallback; a hard link keeps a file's space in use after the other app deletes it, and size tools count each link again.
- **Rewrite:** Live with (see K-55).

## 4. Limits of Runvil's other programs

### K-75 The model list must stay under 64 KiB

- **Related:** C-2.2, S-9.5, S-9.1
- **What the limit is:** Workshop's discovery code reads the `/v1/models` body with a 64 KiB cap (and a 16 KiB head, `Content-Length` framing only). A larger list makes a live Gateway look stale. The list holds only models ready now, and S-9.5 drops extra fields first, but very many online models and aliases could still pass 64 KiB (no model is cut; a warning is logged).
- **Rewrite:** Live with.
- **Test idea:** many online models and aliases; check the body size and the warning.

### K-76 The Harness client reads error words

- **Related:** C-4.3, C-4.4, S-8.25, S-8.24
- **What the limit is:** the Harness client classifies errors by words in the message. The "out of room" explanation contains "Context Length", so a streamed out-of-room event reads as context overflow, which may make a Host shorten a conversation when the real cause was other replies sharing memory. The plain 500 reads as a server error.
- **Rewrite:** Live with (the wording is specified; changing it is the owner's call).

### K-77 The Harness client's timing and size limits

- **Related:** C-4.5
- **What the limit is:** the client needs headers, then each next chunk, within 120 s, and a reply under 16 MiB. A local prompt read that sends nothing for over 120 s fails the round unless progress or keep-alives are sent.
- **Rewrite:** Live with.

### K-78 Workshop's panel frame and bridge

- **Related:** C-8.2, C-8.4, S-20.1, S-20.6, S-20.16, S-20.36, S-21.10, S-3.13
- **What the limit is:** Workshop's panel frame allows scripts and same-origin only, so browser dialogs (`confirm`, `prompt`, `alert`) are blocked (the page draws its own) and links cannot open a new tab. The bridge carries bodies as text, so a binary file such as the log export's ZIP could arrive damaged; the log viewer works only in a browser anyway (S-21.2). Workshop relays only the body and `Content-Type` and adds its own policy and `Cache-Control`, so the Gateway's page headers apply only in a browser; this is why the page may have no inline script.
- **Rewrite:** Live with (Workshop's code).

### K-79 Workshop's proxy waits at most 30 seconds for headers

- **Related:** C-8.4, S-16.31
- **What the limit is:** `POST /admin/cloud-models/refresh` waits for the download; through Workshop's proxy a slow download fails at Workshop after 30 s while it still finishes in the Gateway. Any `/admin/` route that answers slowly has the same problem.
- **Rewrite:** Live with; keep `/admin/` routes answering quickly.

### K-80 A hand-configured Workshop without a key

- **Related:** C-1.6, C-10.2, S-3.2
- **What the limit is:** a Workshop configured by hand with a loopback `base_url` and no key would lose its status bar and profile menu, since those routes now need the key.
- **Rewrite:** Live with (open for the owner).

### K-81 Moving from the existing Gateway

- **Related:** S-13.20, S-13.2, S-13.41, S-13.42, S-6.20, C-12.3, C-13.3
- **What the limit is:** after an upgrade from the existing Gateway, its pinned llama.cpp in `~/.runvil/llama.cpp/<release>-<platform>/` has no record of this spec's kind, so it is not found. Because that folder is not empty, the automatic install does not run (it never replaces anything, S-13.41), and local models fail until the owner presses the Settings page's **Install llama.cpp** button (or runs the install command); that install asks first, then replaces the folder (S-13.42). Workshop warns when the Gateway's version is below its pinned minimum (0.3.1 today). The existing Gateway's corrected Gemma 4 templates say in their own header that they were made for an AGPL program, so they are neither copied nor used as a source (REQUIREMENTS.md R-15, R-62); the builder writes them from Google's own template. The owner may want to tell the existing Gateway's maintainer that an AGPL-derived file may sit in a Boost-licensed project.
- **Rewrite:** Live with.

### K-93 What does not work inside Workshop's Settings panel (expect it when testing)

- **Related:** S-3.8, S-3.9, S-3.21, S-17.8, S-20.4, S-20.36, S-21.2, C-8.4, K-19
- **What the limit is:** asked for by the owner, so it is expected when testing. Inside Workshop's Settings panel, the page's requests reach the Gateway through Workshop's proxy with the Gateway's key, not the page's sign-in cookie (C-8.4), so the panel counts as a program holding the key (S-20.4, K-19). There, four things do not work: the request monitor and the load logs (the log viewer) answer only the sign-in cookie (S-21.2, S-20.36); real file locations show as codes instead (S-3.9); and the owner's saved Hugging Face token is not used, so downloads, Discover and repo questions get no token and gated repos are refused (S-3.8, S-17.8). The public address cannot be turned on there either (S-3.21). All of these work in a browser opened from the tray's sign-in link.
- **Rewrite:** Live with (the owner's decisions, DECISIONS.md D-79, D-83 and D-86; a bridge that tells the panel apart is Workshop's work).

## 5. Lessons for writing reliable tests

General traps to avoid in the builder's own tests. None names a real test.

### K-82 "Without a key" tests that send a key

- **Related:** S-3.2, S-3.6, S-21.2
- **The trap:** a test meant to check a caller with no key can still send one (for example through a shared client that adds it by default), so it really checks the key; and a "needs the key" test can end up checking a wrong key instead of a missing one.
- **Lesson:** keyless tests use a client that cannot send a key; check both the missing-key and the wrong-key answers.

### K-83 Limits of a few seconds on a busy machine

- **Related:** S-1.11, S-10.14
- **The trap:** a test whose outcome depends on a limit of one to a few seconds of wall time passes alone but fails when the machine is busy (a parallel run, a laptop under load), or on the first start of a freshly built test program while antivirus software scans it.
- **Lesson:** don't make a few seconds' wall time the thing under test; wait for states the fake reports, use generous ceilings only as a hang guard, and warm up new test programs once before timed tests.

### K-84 Ports handed out twice between parallel tests

- **Related:** S-1.8, S-1.9
- **The trap:** picking a free port, releasing it and handing it on lets another test take it first; checking "the port is closed" can be fooled when another test's server opens the same port.
- **Lesson:** never infer a server's state from a port alone; let fakes report the port they bound, and avoid port reuse between tests.

### K-85 A kept-open connection closed just as a request goes out

- **Related:** S-1.13
- **The trap:** a server that drops idle connections after a few seconds (llama-server does, after about 5) can close one at the moment it is reused, and heavy load from other tests running at the same time makes this more likely.
- **Lesson:** never run the fast and real suites at the same time; real tests run one at a time; test the Gateway's idle-connection rule with a fake that closes idle connections.

### K-86 One failure causing the next

- **Related:** S-4.5, S-4.19
- **The trap:** a test that fails can leave a model loaded or a request running, so the next test fails too; when a test reports only the status, the cause is lost.
- **Lesson:** every unexpected status prints the reply body; each real test starts from a clean state whatever the previous test did.

### K-87 Settings shared across tests in one test program

- **Related:** S-12.2, S-21.25
- **The trap:** process-wide settings such as environment variables are seen by every test running at the same time in that program, not only the one that set them.
- **Lesson:** pass test settings to each Gateway instance, not through the shared environment; if that is impossible, run those tests one at a time.

### K-88 Reading state that a background task changes

- **Related:** S-10.14, S-21.25
- **The trap:** state that background work changes on its own clock (an idle unload, periodic statistics) can change between a test's action and its check; a file still being written can end in a half-written line.
- **Lesson:** wait for the state you need; read records with a reader that tolerates a half-written last line; set `stats_interval_seconds = 0` except when testing speed lines.

### K-89 Hidden limits and pauses used for ordering

- **Related:** S-1.11, S-10.9, S-10.11
- **The trap:** a test can run into a limit it does not know about (a fake that stays silent meets a stall limit); short pauses used to put events in order flip under load; a read with no time limit turns a failure into a hang.
- **Lesson:** fakes make every condition explicit; order events by signals, not sleeps; every wait in a test has a limit and fails when it is reached.

### K-90 A precondition that silently didn't happen

- **Related:** S-9.20, S-9.21, S-10.10
- **The trap:** a test that waits a while for a precondition (such as a reply being in progress) and carries on when it does not appear passes or fails for the wrong reason on a slow or fast machine.
- **Lesson:** hold a fake reply until the test releases it, and fail when a precondition is not reached.

### K-91 Lost test output

- **The trap:** when a run's two output streams are captured or filtered separately, lines (even a result line) can seem to go missing.
- **Lesson:** keep both output streams of every run in full and record each test program's exit code.

### K-92 Tests that cannot fail

- **Related:** S-5.16, S-14.26, S-8.2, S-7.18, S-15.8, S-19.6
- **The trap:** a check can be built so it always passes: comparisons that ignore key order cannot see reordered keys; measuring only what a budget reserved can never exceed the budget; "at once" with no margin cannot be told from "after the first keep-alive"; a forced-tool question the tool suits anyway proves nothing; a fake that prints exactly what a filter matches tests only itself; an empty cache folder hides what a full one does. A suite not rerun after changes it depends on also proves nothing.
- **Lesson:** compare raw bytes where order matters; measure real memory; give "at once" a margin shorter than the keep-alive; make forced-tool questions unsuitable; check filters against real llama.cpp output; give fast tests a populated cache and real tests a cache of their own; rerun the whole real suite after any change to what it relies on.
