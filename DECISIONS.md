# The owner's decisions

This file holds the owner's decisions for the new Gateway, in the owner's own words. [SPEC.md](SPEC.md) says what the Gateway does, [COMPATIBILITY.md](COMPATIBILITY.md) what every Runvil program relies on, [ENHANCEMENTS.md](ENHANCEMENTS.md) Vinnie's additions and [REQUIREMENTS.md](REQUIREMENTS.md) the rules for the builder; where they mention "the owner's decision", this file has the words.

## How to read this file

- Each decision has an ID `D-<n>`, numbered through the whole file. IDs are never reused; a later decision adds a new number.
- **Text in a quote block is the owner's, word for word.** Line breaks are joined; nothing else is changed. Where only part of a sentence or list is quoted, the left-out part is marked `[...]`. Each quote gives its date and its item number in the owner's log of instructions (kept with the earlier proof of concept, which the builder never sees). Where a quote is marked "Reworded by the owner, 2026-11-15 (item 68)", the owner's own new wording replaces words that named inside details (part 6).
- Where a later instruction of the owner's changed an earlier one, only the version that wins is quoted. From D-100 on, an earlier decision that a later one changes keeps its quote, with a note under it naming the later decision, which wins.
- **"Conductor's summary"** marks text that is *not* the owner's words: a plain statement of what the decision means for the new Gateway, written by the spec's conductor. Where the two seem to differ, the owner's words win, and the builder asks the owner (R-5).
- Terms used in this file: "Studio" (in the owner's quotes and in part 2's list) and "the modeled program" (in the conductor's text) are the program the earlier proof of concept was modeled on; "the earlier proof of concept" is the owner's private first-pass port; "the existing Gateway" is `cppalliance/runvil-gateway` (C-16.3). In the owner's quotes, the earlier proof of concept appears as "the proof of concept", "our proof of concept", "this project" or "the old repo".
- Some quotes named the earlier proof of concept, the modeled program's folders or files, or other inside details. The owner reworded them on 2026-11-15 (item 68); [part 6](#6-flagged-for-rewording) lists each change.

Contents: [1. Standing rules](#1-standing-rules) · [2. Deliberately different from Studio](#2-deliberately-different-from-studio) · [3. Decisions for the rewrite](#3-decisions-for-the-rewrite) · [4. Settled by the conductor](#4-settled-by-the-conductor-the-owner-may-overrule) · [5. Open questions](#5-open-questions-for-the-owner) · [6. Flagged for rewording](#6-flagged-for-rewording)

---

## 1. Standing rules

### D-1 How this file is written
2026-11-15, item 65:
> DECISIONS.md: my decisions in my own words, including the "deliberately different from Studio" list and my standing rule ("I want answers that match Studio, but I don't want to make design decisions that could be layered on later once the software is done, unless they are must-haves from Vinnie"). Use my exact words. If any of my words describe the inner workings of Studio or of our proof of concept, don't edit them: flag them for me to reword.

*Reworded by the owner, 2026-11-15 (item 68).*

### D-2 "Match Studio", without extra design (the owner's words)
2026-11-14, item 60 (the owner's standing rule):
> I want answers that match Studio, but I don't want to make design decisions that could be layered on later once the software is done, unless they are must-haves from Vinnie.

> Anything extra goes on the planned list instead of being built.

> Follow my standing rule: match Studio, and put anything extra on the planned list.

*Conductor's summary:* the new Gateway does what the spec describes and nothing more; anything else useful goes on the "later" list, not into the first release, unless Vinnie names it as a must-have (R-3).

### D-3 The priority order
2026-11-15, item 66:
> following my priority order (compatibility first, then Studio plus Vinnie's wish list, and no weight for the existing Gateway's behavior)

*Conductor's summary:* compatibility with every Runvil caller (COMPATIBILITY.md, including "The owner's answers") comes first; then the behavior in SPEC.md and Vinnie's wish list (ENHANCEMENTS.md); the existing Gateway's own behavior counts for nothing where no Runvil program depends on it (R-2).

### D-4 "What matches Studio most closely" (the owner's words)
2026-11-13, item 48:
> I want to do what matches Studio most closely.

2026-11-13, item 49:
> My decision "I want to do what matches Studio most closely" still applies to everything else.

2026-11-13, item 53:
> Match Studio most closely unless my decisions say otherwise.

*Conductor's summary:* where the owner's other decisions don't say otherwise, SPEC.md describes the matching behavior as closely as it can, and the builder follows SPEC.md. "Everything else" in item 49 means everything except the password sign-in (D-22).

### D-5 Plain language
2026-11-10, item 1 (repeated at the start of most later instructions):
> I'm not a developer, so explain anything you need from me in plain language.

### D-6 The owner's own words come first
2026-11-11, item 20:
> Read my decisions (DECISIONS.md) along with the spec. My words there outrank any summary of them. Where I later changed an instruction, the later one wins.

*Reworded by the owner, 2026-11-15 (item 68).*

*Conductor's summary:* for the new Gateway, this file holds the owner's words; they outrank any summary of them, including the conductor's summaries here and the other documents.

### D-7 Never delete from the Hugging Face cache
2026-11-10, item 4:
> Approved. One addition: don't modify, delete, or stop anything belonging to my existing Studio install and its folder or its running processes, and never delete files from the Hugging Face cache. Only stop or clean up processes this project started itself.

*Reworded by the owner, 2026-11-15 (item 68).*

2026-11-11, item 11:
> Never delete files from the Hugging Face cache.

2026-11-11, item 24:
> 2. Keep my rule: never delete from the Hugging Face cache. Mark Studio's cache-deleting features "deliberately different" in the list of deliberate differences from Studio.

*Reworded by the owner, 2026-11-15 (item 68).*

*Conductor's summary:* the new Gateway reads the Hugging Face cache but never deletes, clears or changes anything in it, from any route, page or command; its tests never touch the real cache (R-41).

### D-8 Never touch other apps' folders or the owner's existing install
2026-11-11, item 11:
> Never modify, delete, or stop anything belonging to my Studio install and its folder or its processes. Only stop processes this project started.

*Reworded by the owner, 2026-11-15 (item 68).*

2026-11-13, item 55:
> Reminder for all helpers: a helper just listed the contents of Studio's own folder. My rule is never to touch that folder, including reading or listing it.

*Reworded by the owner, 2026-11-15 (item 68).*

2026-11-15, item 65:
> (my rule: no deleting in other apps' folders)

*Conductor's summary:* the new Gateway never deletes anything in another app's folders (LM Studio, Ollama and the like, and scan folders), and never reads, lists, changes or runs anything in the owner's existing install folder (REQUIREMENTS.md R-55) or touches its processes.

### D-9 Only stop processes the program started
2026-11-10, item 4:
> Only stop or clean up processes this project started itself.

*Conductor's summary:* the new Gateway stops, or cleans up after, only processes it started and recorded itself (its model servers and helpers), never any other program's.

### D-10 Tests use temporary folders only
2026-11-11, item 18:
> Tests use only temporary folders, never the project's real folders.

2026-11-11, item 25:
> This is the second time a test used the program's real settings folder. Please add a safeguard so it can't happen again: for example, have tests fail outright if they would touch the program's real settings or model folders, plus a check that every test passes its own temporary folders.

*Reworded by the owner, 2026-11-15 (item 68).*

2026-11-15, item 65:
> Tests use temporary folders only, with the safeguard as a concrete rule.

*Conductor's summary:* every test works in its own temporary folders; a safeguard built into test builds makes a test fail outright if it would touch the program's real folders (R-40 to R-43).

### D-11 Never run the fast and real test suites at the same time
2026-11-11, item 32:
> Add "don't run the fast and real test suites at the same time" to the testing rules.

*Reworded by the owner, 2026-11-15 (item 68).*

2026-11-15, item 65:
> Never run the fast and real test suites at the same time.

### D-12 Intermittent test failures are recorded, not just rerun
2026-11-12, item 34:
> If any test fails intermittently (fails once, then passes), don't just rerun it: record which test, what it printed, and what else was running, in the list of known problems.

*Reworded by the owner, 2026-11-15 (item 68).*

*Conductor's summary:* in the new Gateway's repository, such a failure is recorded with the test, its output and what else was running (R-45), not just rerun.

### D-13 Online providers need the API key
2026-11-11, item 24:
> 1. Fix the weak spot (saved provider keys usable without an API key) first, as a bug fix, with a test.

2026-11-12, item 43 (the part that still stands):
> while outside apps still need the API key for providers, downloads, /slots, /metrics, and choosing the embedding model.

*Conductor's summary:* a request without the Gateway's key can never use a saved provider key. In the new Gateway this is covered by D-47: programs without the key reach only chat, the model list and web search, and keyless chat is for local models only, so chat with an online model needs the key (S-3.2, S-3.7).

### D-14 The public address through Cloudflare
2026-11-11, item 24:
> The Cloudflare public address: off by default, refuses to start without an API key, and never turned on in tests.

### D-15 Test downloads
2026-11-14, item 60:
> You may download a test model of up to 3 GB without asking: check for at least 5 GB free first, use a temporary folder, delete it afterward, and confirm it's gone.

*Conductor's summary:* given to the sessions that built the earlier proof of concept; REQUIREMENTS.md reuses the same numbers for the new Gateway's tests (R-44), as the owner confirmed (D-83, question 46).

### D-16 When to stop and ask the owner
2026-11-14, item 60:
> Stop and ask me, in plain language, before going on if: my standing rule doesn't settle a decision; something could change my own install, files or settings; a download is over 3 GB; a helper is blocked or fails twice at the same thing.

---

## 2. Deliberately different from Studio

Studio features the new Gateway does on purpose differently, by the owner's decision. Each gives the owner's words, then the conductor's one-line statement of what the new Gateway does.

The owner's decision that kept four of them (unknown names, settings kept to the file, deleting in other folders, desktop sign-in), 2026-11-11, item 26:
> For the four decisions, keep the earlier choice on all of them and mark them "deliberately different" in the list of deliberate differences from Studio.

*Reworded by the owner, 2026-11-15 (item 68).*

### D-17 The Hugging Face cache is never deleted from
Owner's words: D-7 (items 4, 11 and 24).
*Conductor's summary:* Studio can delete models from the Hugging Face cache and clear it; the new Gateway never deletes from or clears it (S-19.26, S-19.38).

### D-18 Unknown model names answer "not found"
Owner's words: item 26, quoted above.
*Conductor's summary:* Studio answers a request naming an unknown model with the model it has loaded; the new Gateway answers 404 `model_not_found`, so typing mistakes show and online model names stay apart (S-9.15).

### D-19 Three settings changed only by editing the file
Owner's words: item 26, quoted above.
*Conductor's summary:* Studio lets its signed-in owner change the llama.cpp folder, the Hugging Face address and keyless access while running; in the new Gateway they change only by editing `gateway.toml` by hand (`[local] cache_dir`, `[hf] base_url`, `[server] trust_loopback`, S-2.11), because programs holding the key could otherwise make the Gateway run another program, send the Hugging Face token elsewhere, or open keyless access.
*Note (2026-11-15, after the gap check):* SPEC.md S-2.11 makes three more settings hand-edit only for other reasons (`[server] bind`, `[server] api_key` and `[local] llama_server_path`, six in all), plus each model's `env` table; this decision covers the three above.

### D-20 No deleting models in other folders
Owner's words: item 26, quoted above, and D-8 (item 65: "no deleting in other apps' folders").
*Conductor's summary:* Studio can delete models in other folders; the new Gateway never deletes in scan folders or other apps' folders (LM Studio, Ollama and the like) (S-19.26).

### D-21 No desktop app sign-in
Owner's words: item 26, quoted above.
*Conductor's summary:* Studio's sign-in for desktop apps is not built.

### D-22 No password sign-in
2026-11-13, item 49:
> Studio's password sign-in is a part of Studio I've chosen not to copy; whether the clean-room version has a sign-in will be decided there.

*Conductor's summary:* decided for the rewrite by D-48 (item 66, decision 5): no password sign-in; the owner's pages get in only through the sign-in link the tray opens (S-3.3).

### D-23 Adapter paths on other computers are refused
2026-11-14, item 60:
> Item 2: keep refusing adapter paths on other computers (a security fix: Windows could send my login details to that computer).

*Conductor's summary:* an adapter (or any other file or folder) named by a network or device path is refused before anything opens it, wherever it comes in (S-15.3).

### D-24 A tighter memory limit for pictures
2026-11-14, item 60:
> Item 15: keep the tighter memory limit for pictures (a safety fix: a looser limit could freeze my 16 GB laptop).

*Reworded by the owner, 2026-11-15 (item 68).*

*Conductor's summary:* picture conversions from all requests together share one budget of 2 GiB of memory; the rest wait their turn (S-14.26).

### D-25 "Clear" never empties other programs' caches
Owner's words: D-42 (item 65, item 12).
*Conductor's summary:* Studio's Clear button empties other programs' caches by default; the new Gateway's Clear empties only its own caches (S-19.38).

---

## 3. Decisions for the rewrite

### 3.1 What the rewrite is

### D-26 Why there is a clean-room repository
2026-11-11, item 16:
> 1. Keep two separate documents: a behavior spec of the proof of concept, and a design for Vinnie's enhancements (admin API, generated docs, agent tools). The clean-room repo builds both from the start, and includes tests proving every behavior in the spec still works. 2. Before the clean-room builder sees the enhancement design, remove every description of how Studio works internally, so only "what to build" crosses the wall.

*Reworded by the owner, 2026-11-15 (item 68).* The owner's item 15 quote that stood here was dropped by the owner on 2026-11-15 (item 68: "drop it, since it was a rule for the old repo").

*Conductor's summary:* the new Gateway builds both SPEC.md and ENHANCEMENTS.md from the start, with tests proving every behavior (R-35).

### D-27 The wall
2026-11-15, item 65:
> We're starting the clean-room rewrite. Your job is to write the spec: the only thing that crosses the wall to a builder who will never see the proof of concept's or Studio's code. Describe WHAT to build, never HOW either of them does it.

> Strip every description of the inner workings of either: no file names, function names, code, library internals, or line counts from either. Standard public interfaces (OpenAI, Anthropic and llama-server formats) and the existing Runvil Gateway's interface are fine.

> Data copied from Studio (for example recommended settings per model family) needs each value's original source from the model makers. Flag any value whose only source is Studio.

*The first two quotes reworded by the owner, 2026-11-15 (item 68).*

### D-28 Compatible with every Runvil caller
2026-11-15, item 65:
> The rewrite will be the Gateway for Runvil Workshop. It must be as compatible as possible with the existing Gateway (github.com/cppalliance/runvil-gateway). Almost every part of Runvil talks to the Gateway, and every one of those connections must keep working unchanged.

### D-29 Everything the modeled program's server has (Vinnie's wish), with his additions
2026-11-11, item 11:
> Vinnie wants Gateway to have everything Studio has, and he has said he'd be happy to copy Studio's configuration system exactly if it just works.

*Reworded by the owner, 2026-11-15 (item 68).*

2026-11-11, item 23:
> Vinnie wants everything Studio's server has, except what his assessment says to skip.

> He specifically wants Studio's one-click SGLang setup, including WSL on Windows.

2026-11-10, item 1 (the scope of the first pass):
> Skip training, export, image/video/audio generation, the chat UI, and Studio's agent features (tool loop, web search, code execution, MCP, RAG).

2026-11-15, item 65:
> ENHANCEMENTS.md: Vinnie's enhancements from his assessment (Vinnie's assessment of 2026-11-09 in the runvil-design repository): the complete admin API, docs generated from code, and agent tools. Behavior only.

*Reworded by the owner, 2026-11-15 (item 68).*

*Conductor's summary:* the skipped features are agent features that run inside the program itself (its own tool loop, web search, code execution, MCP and RAG). The Gateway's web search route stays, because the Harness client uses it (C-6) and compatibility comes first (D-3). SGLang's one-click setup is in the spec as planned, not yet built (section 22).

### D-30 What is built and what is planned
2026-11-15, item 64:
> I'm stopping the proof of concept and starting the rewrite today. Features it planned but never built go into the spec as planned, not yet built.

*Reworded by the owner, 2026-11-15 (item 68).*

2026-11-15, item 65:
> Tag each one: "built and tested with a real model", "built, tested with the fake server only", "built, untested", or "planned, not yet built" (the proof of concept's last planned parts, Studio's log viewer page, SGLang, vLLM, AMD, the paid-key features, and the Studio features on the planned list). For planned items, describe the behavior the user sees, nothing more. For items 10, 12 and 13, describe my decision, not the proof of concept's behavior, and tag them "planned, not yet built".

*Reworded by the owner, 2026-11-15 (item 68).*

> QA.md: everything untested, mapped to spec IDs.

> KNOWN-ISSUES.md: known bugs and limits, kept separate from the behavior spec.

*Conductor's summary:* the online-provider extras, several named keys, request-origin checks, shutdown from the page, favourites, home-network access, the Cloudflare address and the log viewer page are in SPEC.md as "planned, not yet built"; so are SGLang, vLLM, AMD and the features that need paid keys.

*Changed by D-108 (2026-11-21):* the request-origin check (S-3.18) is required now. The order in which everything is built is in D-100.

### 3.2 Rules for the builder

All 2026-11-15, item 65 (the owner's list for REQUIREMENTS.md). The other two rules in that list (temporary folders; the fast and real suites never at once) are D-10 and D-11.

### D-31 Language, framework, license and conventions
> Written in Rust, using the same framework (axum), the same kinds of libraries, the same license (Boost Software License 1.0) and the same conventions as the existing Gateway, so the two can fit together or merge later. The builder may read the runvil repos to match their interfaces and conventions (for example runvil-harness's AGENTS.md).

*Changed by D-101 (2026-11-21):* the builder no longer reads or matches the existing Gateway's code, layout or conventions, and works from COMPATIBILITY.md and Workshop's code. Rust, the framework (axum), the libraries and the license stay, as REQUIREMENTS.md R-6, R-7 and R-9 state them in full.

### D-32 Compatibility, with tests
> Everything in COMPATIBILITY.md must keep working unchanged, with tests for each item. Passing harness-gateway-client's own tests against the rewrite is a must.

### D-33 Library licenses
> Every library's license must suit the Boost Software License 1.0.

### D-34 llama.cpp builds
> llama.cpp builds come from llama.cpp's official releases, not any other project's builds.

*Reworded by the owner, 2026-11-15 (item 68).*

### D-35 Nothing copied
> No AGPL code and nothing copied from the proof of concept or from Studio.

*Reworded by the owner, 2026-11-15 (item 68).*

### D-36 The owner approves how the code is organized
> The builder proposes how to organize the code for my approval before coding.

### D-37 A test for every ID
> Every spec ID gets at least one test.

### D-38 The Settings page starts from the owner's design
> The UI starts from my original gist (https://gist.github.com/cprevatte/f57166942926204739650e1d0d6c20c8), with the list of security fixes it needs.

### D-39 The owner's laptop
> My Windows laptop's details: Intel Arc 140V, 16 GB RAM.

### 3.3 The four open items (2026-11-15, item 65)

The owner's answer, whole:
> item 9, nothing touches my existing install, and the rewrite matches Studio; item 10, match Studio; item 12, "clear" empties the program's own caches as Studio does, but never other programs' caches (my rule: no deleting in other apps' folders); item 13, match Studio.

### D-40 The owner's existing llama.cpp install (item 9)
> item 9, nothing touches my existing install, and the rewrite matches Studio

*Conductor's summary:* nothing replaces, updates or deletes an existing llama.cpp install except an update the owner starts. When an install's record does not say whether its build was picked by hand or automatically, an update treats the build it names as chosen and keeps it (S-13.19, S-13.20).

### D-41 A download folder inside the program's own models folder (item 10)
> item 10, match Studio

*Conductor's summary:* a download folder chosen inside the program's own models folder is accepted and remembered, so the model downloaded there is listed (S-18.24). Planned, not yet built.

### D-42 "Clear" (item 12)
> item 12, "clear" empties the program's own caches as Studio does, but never other programs' caches (my rule: no deleting in other apps' folders)

*Conductor's summary:* Clear may empty only the program's own caches (for example its downloaded models, when the owner ticks them, and its working files), never other programs' caches, never the Hugging Face cache, never other apps' folders. It asks first and lists what will be deleted (S-19.34, S-19.38). Planned, not yet built.

### D-43 Updating a model in a folder the owner chose (item 13)
> item 13, match Studio

*Conductor's summary:* a chosen download folder holds each version in its own subfolder, so an update puts the new version beside the old one and replaces nothing (S-18.25). Planned, not yet built.

### 3.4 Decisions for the spec (2026-11-15, item 66)

The conductor's report on COMPATIBILITY.md offered 12 decisions, each with a recommendation, and three items it would do "unless you say otherwise". The owner's answer:
> Go with your recommendations for decisions 1, 3, 4, 5, 6, 8, 10 and 12, and your three "unless you say otherwise" items. Changes to the other four, following my priority order (compatibility first, then Studio plus Vinnie's wish list, and no weight for the existing Gateway's behavior):

D-44 to D-58 follow the decisions' numbers. For the eight accepted decisions and the three accepted items, the owner's words are the sentence above, and what follows each heading is the **conductor's summary** of what was accepted, not the owner's words. For decisions 2, 7, 9 and 11 the owner's own words are quoted.

### D-44 Decision 1: the settings file
*Conductor's summary (accepted recommendation):* the new Gateway keeps reading today's `gateway.toml`, `gateway.state.toml` and `.env` (C-12.1 to C-12.3), and its new settings are added to that same file format.

### D-45 Decision 2: settings are staged, reviewed, then applied
2026-11-15, item 66:
> 2. Settings use Vinnie's stage, review, then apply, since his wish list asks for it. Loading and unloading models stays instant, like Studio. Saved keys are never shown again.

*Conductor's summary:* a settings change is staged, shown for review, and takes effect only when applied (section 2 of SPEC.md, E-1.15, E-1.16); loading and unloading a model takes effect at once; no route or page ever shows a saved key again, and keys typed on the page are stored encrypted.

### D-46 Decision 3: profiles
*Conductor's summary (accepted recommendation):* a profile is the set of models loaded at start-up; models can still be loaded and unloaded while the Gateway runs (C-7, C-12.2).

### D-47 Decision 4: programs on this computer without a key
*Conductor's summary (accepted recommendation):* programs on this computer that send no key are admitted by default, but only to chat (every model-round route), the model list and web search, plus `GET /health` and loading the `/config/` page. Every other route needs the key or the Settings page's sign-in cookie (C-10.2 as changed in COMPATIBILITY.md, S-3.2).

### D-48 Decision 5: how the owner's pages get in
*Conductor's summary (accepted recommendation):* the owner's pages get in only through the sign-in link the tray opens (`/auth?key=...` and its cookie, C-8.3, S-3.3). There is no other way in: no password sign-in and no separate pass for the pages.

### D-49 Decision 6: the Settings page
*Conductor's summary (accepted recommendation):* the Settings page is built from the owner's gist, served at `/config/`, with Workshop's panel mode and bridge (C-8.1 to C-8.4); it calls only `/admin/...` routes.

### D-50 Decision 7: names in one style
2026-11-15, item 66:
> 7. No name-by-name decisions: rename every route and setting name taken from Studio into the existing Gateway's style (my decision: all in one style). No name may carry Studio's maker's name; the Hugging Face token header gets a new name too.

*Reworded by the owner, 2026-11-15 (item 68).*

*Conductor's summary:* every route, setting, header, field and environment variable not taken from the existing Gateway or the contract has a new name in the existing Gateway's style (management routes under `/admin/`); SPEC.md uses only the new names.

### D-51 Decision 8: the model list
*Conductor's summary (accepted recommendation):* `/v1/models` lists only the models ready to answer now, with the contract's fields (C-5); every model on the computer appears on the Settings page instead (an `/admin/` library route).

### D-52 Decision 9: existing Gateway routes no Runvil program uses
2026-11-15, item 66:
> 9. Keep rerank (Vinnie names it as a Gateway strength). Put speech relay, batch transcription, cache download and restart on the "later" list, per my standing rule.

*Conductor's summary:* kept: embeddings (C-15.1) and rerank (C-15.2). On the "later" list, not in the first release: speech output and voices (C-15.3), batch transcription (C-15.4), the cache download (C-15.5) and restart (C-15.6). Live transcription, which Workshop uses, is kept (C-9).

### D-53 Decision 10: the Harness client's tests
*Conductor's summary (accepted recommendation):* the new Gateway has its own test set that drives the real Harness client against it, covering C-4, C-5 and C-6; the client's own tests are also run unchanged (C-17.1).

### D-54 Decision 11: start new, without copying the existing Gateway
2026-11-15, item 66:
> 11. Start new, as I decided. In my words: the builder "can reference the existing Gateway's code (cppalliance/runvil-gateway), but should not copy the code, because it could be a pile of AI slop that we don't want to perpetuate." Put that in DECISIONS.md and REQUIREMENTS.md.

*"The gateway code" is written out as "the existing Gateway's code (cppalliance/runvil-gateway)", as the owner confirmed on 2026-11-15 (item 68, D-85).*

*Conductor's summary:* the new Gateway is written from scratch. The builder may read the existing Gateway's code (and the other `runvil` repositories) to match interfaces and conventions, but copies none of it; the shapes, names and formats COMPATIBILITY.md fixes are matched exactly, with fresh code (R-4).

*Changed by D-101 (2026-11-21):* the builder no longer reads the existing Gateway's code at all.

### D-55 Decision 12: an empty key
*Conductor's summary (accepted recommendation):* an empty key is never allowed; the Gateway always has a non-empty key, made at first run if none is configured.

### D-56 "Unless you say otherwise": online-provider extras
*Conductor's summary (accepted):* the Runvil cloud model sheet (C-14) is built; a provider catalogue, prices and suggested models are "planned, not yet built" beside it.

### D-57 "Unless you say otherwise": request fields
*Conductor's summary (accepted):* request fields the model server doesn't know are left out of requests to local models; requests to online providers pass every field through unchanged (S-5.13).

### D-58 "Unless you say otherwise": the first version number
*Conductor's summary (accepted):* the first release's version is at least 0.3.1, the minimum Workshop accepts (C-13.3); the exact number is decided at release.

### 3.5 Earlier decisions about behavior that carry into the rewrite

### D-59 Requests and replies
2026-11-12, item 38:
> - Field order: requests must keep the order the app sent. Add a test that checks order, since comparing data alone can't catch this.
> - Control words: follow Studio and clean up only the words the particular model uses.
> - A tool call followed by an explanation: only repair when the whole reply is the call, as the spec says. Don't turn tool calls inside code examples into real calls.
> - "Message too long": only for llama-server's actual too-long errors.
> - Word probabilities (logprobs) [...]: follow Studio and refuse with a clear error, never silently ignore them. "Shorten from the middle" on an ordinary chat: follow Studio.
> - Downloads: require the API key, matching the embedding-model rule.

*The tool-call line reworded by the owner, 2026-11-15 (item 68).* The left-out words in the logprobs line are about several answers, which D-60 replaced.

### D-60 Several answers in one reply
2026-11-12, item 40:
> - Several answers (n): change to Studio's behavior. Allow several answers where Studio does (a plain chat that isn't streamed) and refuse with a clear error everywhere else.

### D-61 Models named by where their file sits
2026-11-14, item 62:
> Match Studio exactly.

*Conductor's summary:* the question was how to name models found in folders (scan folders, chosen download folders, LM Studio, Hermes): such models are listed by their file's name for everyone, and programs using the key see codes instead of file locations elsewhere.

### D-62 Video, and phone audio and photo formats
2026-11-14, item 60:
> Item 6: video stays left out.

> Item 8: put off phone audio and photo formats; list them as planned.

*Conductor's summary:* shrinking video clips is not built (on the "later" list); recordings in phone formats (Opus and the like) and HEIC and AVIF photos are "planned, not yet built".

### 3.6 Answers to six open questions (2026-11-15, item 67)

The owner answered six of the open questions of [part 5](#5-open-questions-for-the-owner) (the numbers are part 5's). The owner's answer, whole:
> Answers to the most important questions: 25, the Gateway installs llama.cpp itself from llama.cpp's official releases, with a button on the Settings page too, as Studio does. 15, changing a saved provider's address clears its key, so it must be entered again (a security fix). 13, only the Settings page can read the request monitor, not programs with the key, as Studio does and as I decided for the load logs. 21, use the model makers' values wherever they publish them; where only Studio has a value, keep it but flag it for the later legal check. 43, copyright "The C++ Alliance, Inc.", like the other Runvil repos. 44, allow exactly the licenses the other Runvil repos allow.

Each answer was applied to the documents on its own.

### D-77 llama.cpp installed by the Gateway itself (question 25)
> 25, the Gateway installs llama.cpp itself from llama.cpp's official releases, with a button on the Settings page too, as Studio does.

*Conductor's summary:* when no model server program is found at all, the Gateway installs llama.cpp from the official releases by itself, in the background after it is already answering, with its progress in the progress stream and status (S-1.4, S-13.41); the Settings page gets an Install button and its route, `POST /admin/llama/install` (S-13.42, S-20.31). Settled by the conductor within this answer (the owner may overrule): the automatic install asks no large-download question, since it must never wait for an answer (S-13.10); and it runs only into an empty llama.cpp folder, so it never replaces an existing install (D-40), while the button asks first and then may replace one (for example the existing Gateway's builds, K-81). Planned, not yet built.

### D-78 Changing a provider's address clears its key (question 15)
> 15, changing a saved provider's address clears its key, so it must be entered again (a security fix).

*Conductor's summary:* a staged change of a connection's `base_url` removes that connection's key unless the same change carries a new key, so a program holding the Gateway's key cannot send a saved provider key to an address of its choosing; hand edits of `gateway.toml` keep the key (S-2.7, S-2.11, S-16.27, S-16.36, E-1.10, E-3.5). Planned, not yet built.

### D-79 The request monitor and the load logs for the Settings page only (questions 13 and 12)
> 13, only the Settings page can read the request monitor, not programs with the key, as Studio does and as I decided for the load logs.

*Conductor's summary:* the request monitor and the log routes answer only the Settings page's sign-in cookie, never the key alone, of any scope (S-3.6, S-21.2, E-1.18). This also answers question 12 (the load logs) the same way. Inside Workshop's panel the page's requests arrive with the key, so the monitor and the log viewer work only when the page is opened in a browser from the tray's sign-in link (S-20.4, S-20.36, K-19, K-93). Planned, not yet built.

### D-80 The makers' values, and values without a maker's source (questions 21 and 22)
> 21, use the model makers' values wherever they publish them; where only Studio has a value, keep it but flag it for the later legal check.

*Conductor's summary:* in the recommended-settings tables, every value the makers publish is used in place of a different copied value (S-6.4, S-6.5); values without a maker's source are kept, and every such flag now reads **Flag: only source is Studio (for the later legal check)** (SPEC.md's introduction). This also answers question 22: every flagged value stays, for the later legal check. Settled by the conductor within this answer: for `mistral-large` the makers give a range ("below 0.1"), so 0.05 was chosen inside it; for `qwen2.5-math` the makers turn sampling off, read as temperature 0.

### D-81 The copyright line (question 43)
> 43, copyright "The C++ Alliance, Inc.", like the other Runvil repos.

*Conductor's summary:* the Gateway's `LICENSE` names The C++ Alliance, Inc., with the same copyright line as the other Runvil repositories (R-9).

### D-82 Allowed licenses (question 44)
> 44, allow exactly the licenses the other Runvil repos allow.

*Conductor's summary:* libraries may use only the 15 licenses that `runvil-gateway`, `runvil-harness` and `runvil-workshop` all allow in their `deny.toml` (MPL-2.0 included); no other license is used, and where those lists differ only what all three allow counts (R-10, R-11).

### 3.7 The other open questions, the reworded quotes and two notes (2026-11-15, item 68)

The conductor's report after item 67 gave a recommendation for each of the 39 questions still open in [part 5](#5-open-questions-for-the-owner) and a proposed rewording for each of the 22 quotes of [part 6](#6-flagged-for-rewording). "#12" is part 6's row 12 (the item 15 quote in D-26), which the conductor had offered to drop, since it was a rule for the old repository. The owner's answer, whole:
> Accept all your recommendations for the 39 questions and all 22 rewordings, except #12: drop it, since it was a rule for the old repo. Yes, in decision 11, "the gateway code" means the existing Gateway's code (cppalliance/runvil-gateway); write it out that way. Add the Workshop panel limitation (monitor, logs, file locations and the Hugging Face token don't work inside the panel; they do in a browser opened from the tray) to KNOWN-ISSUES.md, so I know to expect it when testing. Then run the gap check, which hasn't been done yet: a fresh helper that wrote none of the documents reads all of them and lists gaps, contradictions, and anything a builder would have to guess. That's different from the wall check. Fix what can be fixed, commit and push, and tell me in plain language what it found, what was fixed, and anything that needs my decision. Then stop.

Each answer was applied to the documents on its own.

### D-83 The recommendations for the 39 open questions (part 5)
> Accept all your recommendations for the 39 questions [...]

*Conductor's summary (the recommendations the owner accepted, in the conductor's words, not the owner's), by question number in part 5:*
- **1:** a favourite needs Apply, like any setting (S-2.30, S-20.35).
- **2 and 41:** an apply keeps the comments and layout of `gateway.toml`, as Vinnie's wish list asks (S-2.1, S-2.9, E-1.22).
- **3:** `.env` is read-only from the Settings page; keys typed there are stored encrypted (S-2.3, S-2.13).
- **4:** settings an old `gateway.toml` leaves out get the spec's defaults (S-11.1, S-11.4 to S-11.8).
- **5:** the design's "Use model" button is left out (S-20.14).
- **6:** profiles have no description and hold no online models; descriptions are on the "later" list (S-20.22).
- **7:** the finer "fits on this computer" marks replace the rough badge when they are built (S-20.40).
- **8:** pictures from other sites are kept as the design has them; an option to turn them off is on the "later" list (S-3.13, S-20.16, S-20.29, R-83).
- **9:** the page says keys are "never shown again" (S-20.23).
- **10:** Workshop's panel counts as a program holding the key (S-3.8, S-3.9, S-3.21, S-20.4, K-19, K-93).
- **11:** the public address is turned on only from the Settings page opened in a browser, or by editing `gateway.toml` (S-3.21).
- **14:** the saved Hugging Face token is never used for a program holding the key, also not for asking about a repo or for a load that must first download (a security fix, deliberately different from the modeled program) (S-3.8, S-9.18, S-18.13, S-10.30).
- **16:** llama-server's own extra fields stay out of local chats (S-5.13).
- **17:** the request clean-up also covers Anthropic and Responses requests, as the modeled program does (planned, S-5.32).
- **18:** the two extra repair kinds (Llama 3's python tag, a reply that is only a JSON call) are dropped, to match the modeled program, and go on the "later" list (S-7.2, S-7.12).
- **19:** models found on disk keep an empty description (S-9.2).
- **20:** a load request's adapter paths are checked before anything is unloaded (a bug fix, S-15.4).
- **23 and 47:** the repos of the organisation named after the modeled program stay in REQUIREMENTS.md, not SPEC.md (R-63 to R-67).
- **24:** "update available" and updates follow the newest build release (S-13.4).
- **26:** the existing Gateway's own CUDA build is not used: official releases only (S-13.21, R-51).
- **27:** local servers are allowed as providers when written in `gateway.toml` by hand (S-2.11, S-16.24, S-16.42).
- **28:** fields a provider refuses are not fixed (S-16.8, K-73).
- **29:** emulated tools stay on the "later" list (S-16.2).
- **30:** Remove from disk may delete models the Gateway itself downloaded into folders the owner chose, as the modeled program does (S-19.19, S-19.24, S-19.26, S-19.28, R-58).
- **31:** "clear" with the models folder ticked empties the whole folder, as the modeled program does, after a confirmation listing what will go (S-19.38, S-20.33).
- **32:** clearing the working files also drops conversations saved at an idle unload (S-10.18, S-19.38).
- **33:** a full model with no engine chosen waits for the owner to choose (S-22.14).
- **34:** engine models answering Anthropic and Responses requests is on the "later" list (S-22.17).
- **35:** the NPU engine stays planned, and is built only after the later legal check (S-22.18, R-14).
- **36:** every never-built extra listed there goes on the "later" list, except rows per account in the request monitor (the Gateway has one owner) (S-5.33, S-6.22, S-7.26, S-10.31, S-11.26, S-12.52, S-14.42, S-15.45, S-17.35, S-21.27).
- **37:** agents' changes join the same staged list as the owner's (E-1.15).
- **38:** the agent tools are off by default and cannot apply a change or handle a key (E-3.1).
- **39:** settled by item 67's answer on the request monitor (D-79); a `read` key may use the other read routes, as written (E-1.18).
- **40:** `/llms.txt` needs the key (E-3.9).
- **42:** the log level and the cloud model sheet's address become settings (E-1.23).
- **45:** the builder writes the Gemma 4 templates from Google's own (R-62).
- **46:** test downloads are at most 3 GB each, and only with 5 GB free (R-44).

### D-84 The reworded quotes (part 6)
> Accept [...] all 22 rewordings, except #12: drop it, since it was a rule for the old repo.

*Conductor's summary:* every quote in parts 1 to 3 that named or described inside details of the earlier proof of concept or of the modeled program now has the owner's new words, each marked "Reworded by the owner, 2026-11-15 (item 68)"; the item 15 quote is removed from D-26. Part 6 lists each change.

### D-85 "The gateway code" in decision 11
> Yes, in decision 11, "the gateway code" means the existing Gateway's code (cppalliance/runvil-gateway); write it out that way.

*Conductor's summary:* D-54's quote and REQUIREMENTS.md R-4 say "the existing Gateway's code (cppalliance/runvil-gateway)".

*Changed by D-101 (2026-11-21):* R-4 now quotes D-101 instead.

### D-86 The Workshop panel limitation in KNOWN-ISSUES.md
> Add the Workshop panel limitation (monitor, logs, file locations and the Hugging Face token don't work inside the panel; they do in a browser opened from the tray) to KNOWN-ISSUES.md, so I know to expect it when testing.

*Conductor's summary:* KNOWN-ISSUES.md K-93: inside Workshop's Settings panel the request monitor, the load logs, real file locations and the saved Hugging Face token don't work, because the panel's requests arrive with the key; they work in a browser opened from the tray's sign-in link.

### D-98 The conductor's settled points kept; local providers by hand only (2026-11-15, item 69)
> Keep all 11 settled points. On question 27, keep "by hand only" for now; adding local providers from the page can go on the "later" list.

*Conductor's summary:* D-87 to D-97 in part 4 are confirmed by the owner. Providers on this computer or the home network can be added only by editing `gateway.toml` by hand (S-16.24, S-16.42); adding them from the Settings page is on the "later" list.

### D-99 The front end in TypeScript (2026-11-18, item 73)
> My front end needs to be in TypeScript.

*Conductor's summary:* REQUIREMENTS.md did not say which language the web pages use; R-91 now requires TypeScript for the Settings page and any other page the Gateway serves, compiled to JavaScript files the Gateway serves itself, with the type check passing in CI.

### D-100 The build order (2026-11-21, items 74 and 75)
2026-11-21, item 74:
> Stages: stage 1 was a small MVP (Workshop connects to the new Gateway, downloads a small public model from Hugging Face, and chats with it). "MVP 2" is the Local page: browse, search and download models with progress, cancel and resume, load and unload, remove from disk, and model descriptions. Both are done. After that come the drop-in basics; then secrets, online providers, the Remote page, web search, embeddings and rerank; then dictation; then everything else and ENHANCEMENTS. I'll choose the detailed [...]

2026-11-21, item 75:
> Decision 1 ends: "I'll choose the detailed order from a roadmap."

> "Drop-in basics": yes, your meaning is right. Everything Runvil's programs rely on (COMPATIBILITY.md) that a later stage doesn't name.

> "Model descriptions": the Hugging Face model card, shown on the Discover screen, as the spec already says. No change to the Local list.

> Vinnie's additions changing earlier behavior later: fine, note it.

*Conductor's summary:* REQUIREMENTS.md R-92 lists the six stages, marks stages 1 and 2 done, and notes that ENHANCEMENTS.md, built last, will change some behaviors built earlier. The detailed order within a stage comes from the owner's roadmap.

*Changed by D-130 (2026-11-23):* the stages are a guide; the owner's roadmap decides the order of all work, and may pull items forward from later stages.

### D-101 Start fresh, without the existing Gateway (2026-11-21, item 75)
> Start fresh: the builder doesn't read or use the existing Gateway's code, layout or conventions; it uses COMPATIBILITY.md and Workshop's code. A later sprint may compare against the old Gateway. Update the rules that say to match the old Gateway (R-4, R-6, R-7, R-16, R-17, R-20, R-26, R-28, R-53, R-69, C-16.3) to match.

*Conductor's summary:* REQUIREMENTS.md R-4 now says the builder reads nothing of the existing Gateway and works from COMPATIBILITY.md and Workshop's code; other Runvil repositories are used only where the documents say so (the Harness client's tests, the cloud model sheet's schema, the speech runtime's download). R-6, R-7, R-16, R-17, R-20 and R-26 keep their rules, written out in full, without "as the existing Gateway"; the toolchain, folder layout, crate names and the architecture-check crate's name are the builder's own, set in the proposal (R-27). R-28 and COMPATIBILITY.md C-16.3 are marked removed. R-53 and R-69 no longer point at the existing Gateway (the speech runtime is fetched by address only; the sheet's schema must equal the one `runvil-cloud-providers` derives). Also changed: R-1, R-8, R-19, R-24, section 4's heading, and two lines of SPEC.md (its naming note and the start of section 23). D-31, D-54 and D-85 carry a note pointing here.

*Changed by D-153 (2026-11-23):* one exception: Vinnie's transcription code, exactly the paths REQUIREMENTS.md R-95 lists, may be read and ported from the existing Gateway.

### D-102 Old bugs from GitHub issues (2026-11-21, item 75)
> The builder may read GitHub issues in the public runvil repos to learn what old bugs were, and test the new Gateway against them, but not the linked fixes or code.

*Conductor's summary:* REQUIREMENTS.md R-93: issues and their comments only, never the pull requests, commits or files they link to; each test made from an issue names the spec ID it checks and the issue's address; where an issue and the documents differ, the documents win, and where the documents say nothing, the builder asks. R-4 names it as its one other exception.

### D-103 Local and Remote as separate pages (2026-11-21, item 75)
> Also: "Local page" and "Remote page" are not tabs. Decision 4 below changes that.

> The model hub becomes two separate pages, Local and Remote, each with its own item in the left menu, instead of one page with tabs. Discover opens from the Local page ("Add a model").

*Conductor's summary:* SPEC.md S-20.7: the rail holds Local, Remote, Profiles, Secrets and Settings; `#/local` and `#/remote` are the two pages (their addresses are unchanged, so Workshop's `route: "#/local"`, C-8.2, still opens the Local page); "＋ Add a model" opens Discover from the Local page and the providers list from the Remote page, and "← Back" returns to the page it came from. S-20.9, S-20.10 and S-20.14 are renamed, and S-20.1 and S-20.5 name the pages. This is an adjustment to the owner's design (R-70), which section 20 now states.

### D-104 Found and downloaded models: 32,768 tokens, 8-bit conversation memory (2026-11-21, item 75)
> Downloaded models get a 32,768-token context with half-size (8-bit) conversation memory, because Workshop's chat requires at least 32,768 tokens. The spec says 8,192.

*Conductor's summary:* SPEC.md S-11.4: a model found on disk with no `[[local_model]]` entry, which every finished download is (S-18.18), loads with a set context of 32,768 tokens and its keys and values in the `q8_0` format (S-11.8, which already falls back to `f16` for values when flash attention is off). The entry the page stages when the owner saves settings for such a model holds the same three values unless the owner set them (S-2.7, S-20.30, ENHANCEMENTS.md E-1.8), and S-19.4 says the same. Section 12's 8,192 floor for fitting a model whose entry sets no context is a different rule and is unchanged.

### D-105 The instance lock before the log's rotation (2026-11-21, item 75)
> Startup order: the "only one Gateway" lock comes before log rotation, as the Workshop contract says; SPEC.md says the reverse.

*Conductor's summary:* SPEC.md S-1.1 now reads: (1) the command line, where `--version`, `--help` and `diagnostics` exit without touching the log; (2) the instance lock (C-3.3: "before any startup side effect"), so a second launch leaves the running Gateway's log alone; (3) logging starts and the previous log is rotated, still before the configuration is read (C-12.5); (4) on, unchanged. A failure before step 3 goes to standard error only. S-21.1 says rotation happens once the lock is held. Other sections' references to steps 4 to 7 are unchanged.

### D-106 The log hides the Gateway's key by its value, and quoted passwords (2026-11-21, item 75)
> The log hides the Gateway's own key by its exact value, and hides passwords written in quotes.

*Conductor's summary:* two new behaviors in SPEC.md section 21. S-21.28: every copy of the Gateway's own key is hidden wherever it appears in a log line, before the other rules run. S-21.29: a password in double or single quotes after `password` or `passwd` (with `=` or `:`) or after `--password` is hidden whole, quotes kept; S-21.11's rule stopped such a value at the quote and so missed it. S-3.15 names both. Quoted values after the other names of S-21.11 (for example `api_key="..."` or `token='...'`) are not covered by this decision.

### D-107 A short `/health` body for now (2026-11-21, item 75)
> The /health reply is {"status":"ok"} until the full version is built.

*Conductor's summary:* SPEC.md S-4.15: until its full body (`models`, `hf_relay`, `version`) is built, `GET /health` answers 200 with exactly `{"status":"ok"}`, still without a key and with the `Host` check. The contract (C-2.1) holds either way, since callers ignore the body. The Settings page learns the Hugging Face relay's path from `hf_relay` (S-17.11), so a page that browses through a Hugging Face address other than Hugging Face's own needs the full body.

### D-108 Required now: cross-site blocking, safe saving, time limits (2026-11-21, item 75)
> Blocking cross-site requests is required now, not "planned". Settings files are saved safely (temporary file, then rename). Requests and calls to other servers have time limits; a chat reply that never starts is ended after 20 minutes (reading a long prompt counts here, so it's never cut short), and one that stalls mid-answer after 2 minutes.

*Conductor's summary:* REQUIREMENTS.md R-92 lists the three as required now, in every stage. SPEC.md S-3.18 (the `Origin` check) says it is required now; its "planned, not yet built" tag only says it was not built before. New S-2.33: every settings file is written to a temporary file in the same folder and renamed into place (several files already said so: S-2.7, S-2.9, S-2.13, S-3.16). The time limits were already in the spec with the owner's numbers: `[timeouts] first_token_seconds` 1200 (S-8.5) and `stream_stall_seconds` 120 (S-8.6), with prompt-reading progress keeping a reply in the "not started" phase (S-8.3, S-8.5), and connect and read limits on calls to model servers, providers, Hugging Face, ModelScope, GitHub, the cloud model sheet and web search in their own sections. D-30's summary, which lists request-origin checks as planned, is changed by this decision.

### D-109 Parts register themselves (2026-11-21, item 75)
> The server follows Vinnie's rule: no file lists every route, page or component; each part registers itself with a generic registry.

*Conductor's summary:* REQUIREMENTS.md R-25 said each area of routes declares its routes "in one registry", which could be read as one central list. It now says no file lists every route, page or component: routes, and the Settings page's screens and components, each register themselves with a generic registry that knows no particular part, and the route list, access rules, page addresses and generated documents are read from the registries. Adding one never means editing a central list. This fits ENHANCEMENTS.md section 2 (documents generated from the code), which reads the same registry.

### D-110 Following the newest llama.cpp release returns in stage 3 (2026-11-21, item 75)
> The MVP pinned one tested llama.cpp build; following the newest build returns with the drop-in basics.

*Conductor's summary:* SPEC.md S-13.4 and REQUIREMENTS.md R-92 (stage 3) record that stages 1 and 2 installed one pinned, tested llama.cpp release, and that from stage 3 the Gateway follows the newest release as S-13.4 says (the owner's earlier decision there, "not a slower stable channel", stands).

### D-114 The list for the later legal check (2026-11-21, item 75)
> For the legal list (record only, for later):

> 15. The page uses Runvil's icon taken from Workshop's public code.

*Conductor's summary:* the spec had no single legal list, only flags spread through it, so REQUIREMENTS.md R-94 now holds one, which points to those flags and the NPU engine's terms. Its first row is the icon. The owner's item 16 (tools used only on the build laptop) arrived cut off and is not recorded yet.


### D-115 Only the five standard build types count as the Gateway's own llama.cpp (2026-11-21, item 76)
> A. Decision: a llama.cpp install record whose build type isn't one of the five standard ones (cpu, cuda, rocm, vulkan, metal) is treated as "not ours", so it's never used. Check that these names match how the Gateway labels its own install records, so no legitimate build is excluded.

> C. Question: the spec says the "cuda-blackwell" build is never used but not how to recognize it. Answer: item A is the rule.

*Conductor's summary:* checked: the install record's `backend` is always one of exactly these five (S-13.2), and the backend choice picks only among them (S-13.6; on Apple Silicon `cpu` is recorded as `metal`), so no build the Gateway installs is left out. SPEC.md S-13.2: a record naming any other build type counts like a missing record: the folder is not the Gateway's own install and is never used (what happens then: S-13.41, S-13.42). S-13.21 says this is how the `cuda-blackwell` build is recognized. The separate reading of a found program's libraries (S-12, which can also say `sycl` or `unknown`) is about programs found elsewhere, not install records, and is unchanged.


### D-116 Several tool calls at once unless the app says otherwise (2026-11-21, item 76)
> B. Question: should the Gateway ask llama.cpp for several tool calls in one reply? (A Runvil user reported a local model never gave several at once.) Answer: follow the app's request; when the app doesn't say, ask for several calls at once, as standard OpenAI behavior does.

*Conductor's summary:* SPEC.md S-5.13 had left `parallel_tool_calls` out of the body sent to the model server, so the model server's own default (one call) applied. Now, when `tools` are sent, the chat body carries the caller's `parallel_tool_calls`, else `true`. S-7.22 adds the same for Responses requests (`true` added when the caller sent none); Anthropic requests already allow several unless `disable_parallel_tool_use` is `true`. One call is still enforced when the app asks for one (S-7.21, S-7.22). Unchanged: the model list's `parallel_tool_calls` capability field (S-9.2), which is the entry's own key and `false` when not set.

*Changed by D-141 (2026-11-23):* the model list's field now defaults to `true` for a chat entry, and an entry that sets `false` is the default for its requests.


### D-117 Build-computer tools on the legal list (2026-11-21, item 76)
> D. Legal list: tools used only on the build laptop, never shipped, whose licenses aren't on the allowed list: npm (Artistic-2.0), Google Chrome, and two small pieces inside Playwright (Blue Oak 1.0.0 and CC-BY-4.0).

*Conductor's summary:* rows 2 to 5 of REQUIREMENTS.md R-94. Recorded only: they are used on the build computer and never shipped, so R-10 to R-12 (licenses of what the Gateway ships and depends on) do not block them; the later legal check looks at them.


### D-118 Rust, axum, the library list and the Boost license stay (2026-11-21, item 76)
> 1. Keep Rust, axum, the library list and the Boost license.

*Conductor's summary:* confirms what D-101's note under D-31 said: REQUIREMENTS.md R-6, R-7 and R-9 stand as written. Nothing changed.

### D-119 The speech runtime still comes from Runvil's release page (2026-11-21, item 76)
> 3. Keep the speech engine download from Runvil's releases page for now (the exception already accepted).

*Conductor's summary:* REQUIREMENTS.md R-53 and SPEC.md S-23.4 stand as written: whisper.cpp release b4938 from the Runvil project's release page, fetched by address and checked by checksum only. Nothing changed.

### D-120 The 20-minute clock restarts with each progress report (2026-11-21, item 76)
> 8. Keep the spec's 20-minute rule (the clock restarts with each progress report).

*Conductor's summary:* SPEC.md S-8.5 stands as written: reading progress restarts the first-word clock (S-8.3), so a long prompt that keeps progressing is never ended. Nothing changed.


### D-121 The dictation details written out (2026-11-21, item 76)
> 2. Write the dictation details (picking a speech build, speech error codes) into the spec now, in the spec's own words, with no details of how the old Gateway does it.

*Conductor's summary:* SPEC.md S-23.4 no longer points to an outside guide: it says how `CUDA_VISIBLE_DEVICES` names cards (by number, by a `GPU-` identifier or its unique start, or a `MIG-` slice, which counts as its card; naming none, empty or `-1` hides all), and that an explicit `cuda` on a computer that cannot run it makes speech fail to load with a plain message pointing to `auto` or `cpu`. New S-23.10 lists every refused client event with its error type, code, `param` and message, and the two failure events of the Gateway's own. Those cases and codes are the ones Workshop's own test files expect (`runvil-workshop`, `crates/workshop/server/tests/fixtures/realtime/`), which the builder may read; S-23.7 points there instead of to the old Gateway's test files. Two limits came with them that S-23.7 had not named: audio more than 2 seconds behind the speech engine (`audio_queue_lag`), and no further appends to a take whose accurate pass has failed (`precommit_transcription_failed`). S-23.4's speech runtime line now cites R-53 instead of the old Gateway.


### D-122 Workshop's 32,768 minimum, smaller models, and models that do not fit (2026-11-21, item 76)
> 4. 32,768 tokens: add Workshop's minimum to COMPATIBILITY.md. If a model's own limit is lower, use its limit and show a plain note that Workshop's chat may not accept it. If a model won't fit in memory at 32,768, don't shrink it: explain plainly and suggest a smaller model.

*Conductor's summary:* new COMPATIBILITY.md C-5.3: Workshop's chat agent declares `min_context: 32768` (`runvil-workshop`, `crates/workshop/agents/agents/chat.md`). SPEC.md S-11.4: a model found on disk loads with 32,768 tokens, or its own smaller limit, with a plain note in the load report's `memory_warning` (S-12.37), which the Local page now shows under the model's row (S-20.10; the page showed no load warnings before). When 32,768 does not fit, the context is never shortened (the retries of S-12.38 never shorten a context either): it loads partly on the CPU with S-12.36's plain warning suggesting a smaller model or quant, and when it cannot load at all, S-12.38's failure begins with a plain sentence saying the same.


### D-123 The ID check counts only the stages built so far (2026-11-21, item 76)
> 5. The test check counts only the stages built so far.

*Conductor's summary:* REQUIREMENTS.md R-36: until the last stage of R-92 is done, the check fails only when an ID of a finished stage has no test; the builder keeps the list of each finished stage's IDs in the new Gateway's repository, and the other IDs without a test are listed in the check's report without failing. R-35 (every ID gets a test) still holds once everything is built.

*Changed by D-130 (2026-11-23):* with the roadmap deciding the order, "the stages built so far" reads as the roadmap's work finished so far; R-36 now says so.


### D-124 The cross-site message names no allow-list until it is built (2026-11-21, item 76)
> 6. The cross-site error message doesn't mention the allow-list until it's built.

*Conductor's summary:* SPEC.md S-3.18: until S-3.19's allow-list (`[server] cors_origins`) is built, the refusal's message is only `Requests from <origin> are not allowed.`; its status, type and code are unchanged.


### D-125 Quoted values after every secret name are hidden (2026-11-21, item 76)
> 7. Log hiding also hides quoted values after other secret names (api_key, token, secret and similar).

*Conductor's summary:* SPEC.md S-21.29 now covers every name of S-21.11's and S-21.12's lists and every option of S-21.11's list, not only passwords: a quoted value after one of them is hidden whole, quotes kept. Names match as whole words only. S-3.15 names it.


### D-130 The roadmap decides the order of work (2026-11-23, item 77)
> 3. Relax R-92: the stage rule is a guide, and my roadmap (ROADMAP-ORDER.md in the build repo) decides the order of work, including pulling items forward from later

*Conductor's summary:* REQUIREMENTS.md R-92 keeps the six stages as a guide only. The owner's roadmap, `ROADMAP-ORDER.md` in the new Gateway's repository, decides the order of all work: it may pull items forward from a later stage (ENHANCEMENTS.md items too, built as that document describes them), leave parts of an earlier stage for later (such as Linux and macOS after Windows), and group work its own way; where it and R-92 differ, the roadmap wins, and it, not R-92, records where the work stands. Unchanged: COMPATIBILITY.md still wins once built (R-2), and the items D-108 made required now stay required in every stage. R-36 (D-123) now counts the roadmap's finished work instead of finished stages, and SPEC.md's "How to read" points to the roadmap. This also answers the builder's question 9.


### D-152 Online providers one type at a time (2026-11-23, item 78)
> For online providers (feature 29a), build one provider type at a time, each ending with a build I can try: OpenAI-style first (it covers OpenAI and the many providers that use the same style), then Anthropic, then Gemini. Update ROADMAP-ORDER.md to match.

*Conductor's summary:* an order of work, which the owner's roadmap holds (R-92, D-130): the online providers' core is built in three parts, each ending with a build the owner can try: `protocol = "openai"` connections first (S-16), then `anthropic`, then `gemini`. Nothing in the spec's behaviors changes; each part builds the S-16 behaviors of its own type, and the behaviors shared by all three (connections, keys, the model list, the cloud sheet) come with the first. The spec side never changes the new Gateway's repository, so the builder updates `ROADMAP-ORDER.md` itself.


### D-153 Vinnie's transcription code is ported from the existing Gateway (2026-11-23, item 79)
> Vinnie wants his voice transcription code from the existing Gateway (github.com/cppalliance/runvil-gateway) migrated into the new Gateway. This is an exception to the start-fresh rule, for that code only.

> [...] the builder may read and port exactly these paths, and nothing else from the old Gateway; it must record which files it read.

*Conductor's summary:* an exception to D-101 and REQUIREMENTS.md R-4, for live transcription (speech to text) only. REQUIREMENTS.md R-95 lists the paths, in `cppalliance/runvil-gateway` at commit `52fd92dbf53d3f5f513ceb8cb05ddfd51de1688d` (2026-11-19): the whole `crates/gateway/stt/` folder (the whisper.cpp binding, the speech engine, the whisper back end and the transcription service with its realtime WebSocket, audio handling and tests), the `[stt]` settings file, the two files that pick the whisper.cpp runtime build, the transcription-only tests in the app crate, and the two build workflows for the whisper runtime. The builder may read, copy and adapt exactly these files and nothing else of that repository; files shared with other features (text to speech, start-up, the configuration as a whole, the Settings page and the like) are not on the list, so the pieces that connect the ported code to the rest of the new Gateway are written fresh. The builder keeps a list in the new Gateway's repository of every file it read from the existing Gateway, with the commit it read it at. Nothing else changes: COMPATIBILITY.md and SPEC.md still say what the Gateway does (R-2), and where the ported code does something different from them, the builder asks the owner (R-5). The existing Gateway's license is the Boost Software License 1.0 with The C++ Alliance, Inc. as copyright holder, the same as the new Gateway's (R-9). The commit history shows the files' current lines are about 97% Vinnie Falco's; the rest are mostly Will Pak's (the whisper runtime builds for Windows and CUDA), with a little from two other contributors. Vinnie's design notes about this code (the existing Gateway's `vibe/` records) are not on the list.

> Keep them all

*Conductor's summary:* the owner's answer (2026-11-23, item 80) when asked whether the files that others helped write stay on the list. Every path in R-95 stays, Will Pak's and the other contributors' parts included. Nothing else changes.

*Re-checked (2026-11-26, item 81):* the owner sent the same request again. The existing Gateway had moved on to commit `c3dcf65b79608fed4389772942b3d2d78940aeb3` (2026-11-25), but none of its changes since `52fd92d` touch transcription, so R-95's list and its commit stay as they are.

---

## 4. Settled by the conductor (the owner may overrule)

**These are not the owner's words.** The conductor settled them from the owner's rules above on 2026-11-15, while the spec was written; the owner may overrule any of them. Copied from the conductor's notes.

- **D-63** "Chat" for keyless programs on this computer means every model-round route (chat completions and its token count, old-style completions, Anthropic messages and token counting, Responses, tokenize, detokenize), the model lists and `/props`; embeddings and rerank need the key (S-3.2).
- **D-64** "Prove it's the real server" works without the key, from this computer only (S-3.17).
- **D-65** The models folder is its own setting, `[local] model_storage_dir`, changeable from the Settings page; the llama.cpp folder (`[local] cache_dir`) stays hand-edit only (S-2.11, S-2.16).
- **D-66** The old test page at `/` goes on the "later" list; the Settings page replaces it (S-20.44).
- **D-67** A model's `context` may be left out of gateway.toml; the Gateway then picks the size, and `/v1/models` always reports a `context` above 0 (S-11.4).
- **D-68** Error statuses follow the contract's table where it has a row; otherwise a status the Harness client reads the same way (for example "not ready yet" as 503 with `Retry-After`) (S-4.19, S-10.28).
- **D-69** Reply field names are snake_case.
- **D-70** A folder given with `--scan-dir` counts for that run only and is never written to gateway.toml (S-1.5, S-19.15).
- **D-71** The model server program is looked for only in the configured path, `RUNVIL_LLAMA_SERVER`, the program's own llama.cpp folder and `PATH`, never in another app's install folder (S-13.1).
- **D-72** The Settings page's stop button shows only when the page is opened in a browser, not in Workshop's panel (Workshop has its own Quit) (S-1.26, S-20.28).
- **D-73** *(Amended by the conductor after the gap check, 2026-11-15: see D-89.)* ~~A profile naming more local models than `max_loaded_models` makes the configuration invalid (S-1.2, S-2.4).~~ A profile naming more local models than `max_loaded_models` is allowed; its local models all load at start (S-1.2, S-10.32).
- **D-74** Files the program writes for itself go under `~/.runvil` (`run/gateway.children.json`, `runtime/`, `logs/llama-<name>-<port>.log`) (S-1.12, S-1.14, S-2.16).
- **D-75** Speed lines for SGLang and vLLM models go on the "later" list (owner's standing rule: no extras) (S-22.23).
- **D-76** The existing Gateway's `GET /admin/model-info?path=` form goes on the "later" list (S-9.17).

**After the gap check (2026-11-15).** The conductor settled these from the owner's priority order (compatibility first) and standing rule, for findings of the gap check that needed a choice. Also not the owner's words; the owner may overrule any of them.

- **D-87** Live transcription and web search work as the existing Gateway's do, because Workshop and the Harness client depend on them (compatibility first): SPEC.md section 23 describes the speech engine (whisper.cpp, from the builds the existing Gateway uses), where its files come from, the `[stt]`, `[[stt_model]]` and `[tools.web_search]` settings, the recommended speech models of the first-run file, and `speech` in `/admin/status`. The builder may read the existing Gateway's code but not copy it (R-4) (S-23).
- **D-88** An existing gateway.toml must load: every key of the existing format is accepted, each with its effect or "accepted, no effect" for keys of features on the "later" list, such as dominions (S-2.5, S-2.32).
- **D-89** An existing profile must keep working: the chosen profile's local models always load at start, even when they are more than `max_loaded_models`; the limit applies to loads after start. This amends D-73 (an existing file has no `max_loaded_models`, so it gets 1, and a profile with two local models would otherwise stop the Gateway from starting) (S-1.2, S-2.4, S-10.11, S-10.32).
- **D-90** Request key order is kept: REQUIREMENTS.md R-7 asks for JSON handling that keeps keys in the order they arrived (S-5.16 wins over the existing Gateway's library setting, which sorts them) (R-7, S-4.2, S-5.16).
- **D-91** Load progress after an unload stays as it was built: the numbers are not reset by an unload, so a model once loaded shows `fraction` 1.0 while `unloaded`; KNOWN-ISSUES.md K-5 now agrees with S-10.22 (S-10.22, K-5).
- **D-92** Shrinking video clips is on the "later" list, not in the first release: the owner's item 60 ("Item 6: video stays left out") is later than item 58's "list video shrinking as planned" (D-62). The refusal of video without FFmpeg goes with it (S-14.33, S-14.39, K-15).
- **D-93** The `HF_TOKEN` environment variable wins over the Hugging Face token saved on the Settings page, as environment variables do for other settings (E-1.23); while it decides, a new token cannot be saved, and the page shows that the variable decides, so a saved token is never ignored silently (S-2.2, S-2.7, S-17.8, S-20.23).
- **D-94** The NPU engine stays planned but is built only after the later legal check of its terms passes (the owner's answer to question 35, D-83). Until then it is left out: the engine list does not show it and its routes answer 404 (S-22.18, S-22.19, R-14).
- **D-95** The early-cancel store keeps at most 1,024 values, each at most 256 characters; when full, the oldest is dropped (the simplest stated limits) (S-8.20, K-6).
- **D-96** The home-network port stays the same across restarts, as configured: `[server] lan_port` has the fixed default 8090 instead of following the main listener's port, which changes at every start with the default `bind` (S-2.28).
- **D-97** A clean-up rule for old model server logs goes on the "later" list; until then they are kept, as built. The Gateway's own log keeps five previous runs, as in the existing Gateway (S-1.12, S-21.1, K-57).

Settled by the conductor on 2026-11-21, answering the builder's questions that the owner passed on with "Questions to answer and record" (item 75); the owner may overrule:

- **D-111** *Question 12, as the owner passed it on: "When Hugging Face returns a server error (5xx), S-17.13 says the Gateway answers 502, but answer 8 says a backend's 5xx keeps its own status. Which applies to Hugging Face?"* S-17.13 applies: 502 `upstream_error`. The owner's answer 8 (COMPATIBILITY.md) is about the model servers and online providers that answer model requests, so that the Harness client can tell context overflow, quota and refusals apart (S-4.18). Hugging Face is not one of them; only the Settings page calls the search route. S-17.13 now says so.
- **D-112** *Question 13: "Two spec sections name the error type differently for an error that arrives after a reply has started. Which is right?"* Two such places were found and both are settled. (a) Running out of room while generating, in a stream: S-8.25's error says `server_error` and `upstream_error`, while S-8.8, which it pointed to for streams, would read the type from the model server's error and could give `invalid_request_error`. S-8.25 is right: the event gets `server_error` and `upstream_error`, the same as a plain answer, since it is not the caller's mistake (S-8.23). S-8.8 and S-8.25 now say so. (b) S-8.8 says it follows S-4.18's rule but left out S-4.18's 401 and 403 (`authentication_error`); S-8.8 now includes them. If the builder meant another pair, the builder asks again with the two IDs.
- **D-113** *Question 14: "The spec contradicts itself on links in a model description that point back at the Gateway's own pages. What should happen? (The build currently shows them as plain text.)"* Plain text, as built. S-3.14 kept "this page's own paths" as links while also saying nothing in a description may send a request carrying the page's sign-in, and a link to a Gateway path would carry it. S-3.14 and R-75 now keep links only to other sites (`http:` and `https:`), anchors within the text and `mailto:`. A path, an address with the Gateway's own scheme, host and port, or a `#/...` screen address is shown as plain text.

Settled by the conductor on 2026-11-23, answering the open questions in the builder's question list (`SPEC-QUESTIONS.md` in the new Gateway's repository) and six from the night's build, at the owner's request (item 77: "Answer every open question in it, one at a time."); the owner may overrule. Where the builder's list records the owner's own choice, the answer says so.

- **D-126** *Builder's question 1: "Write down the order in which a Hugging Face refusal is read (gated repo: 403, as Hugging Face's own client does, not 404)."* Written down. S-17.17 now reads a refusal in a fixed order, the first matching rule deciding: (1) `X-Error-Code: GatedRepo`, whatever the status, is 403 `model_access_denied`; (2) `RepoNotFound`, `RevisionNotFound` or `EntryNotFound` is 404 `model_not_found`; (3) a 401 not saying `Invalid credentials in Authorization header` is 404; (4) any other 403 is 403 `model_access_denied`; (5) any other 4xx keeps its status as `upstream_client_error`. A gated repo is therefore 403, as built and as the owner chose.
- **D-127** *Builder's question 2: "A removal `version` with spaces around it: trimmed and accepted, or refused? The spec says both."* Refused, 400 `malformed_request` (`Invalid version: '<version>'`), as built and as the owner chose. S-19.28 no longer trims: a `version` left out, null, empty or only spaces still means the whole repo; any other `version` is used as sent, and spaces around it are refused by the existing version-name rule. The reply's `version` is the one sent, or null.
- **D-128** *Builder's question 4: "The stall limit's wording: 'once any body bytes have arrived' would cut a long prompt's reading after 2 minutes."* S-8.6 now starts the stall limit at the first word (S-8.5), not at the first body bytes, so progress events while a prompt is read never start it; before the first word only the 20-minute first-word limit applies. This is the owner's decision of item 75 (D-108: "reading a long prompt counts here, so it's never cut short") and what the code does; S-8.6's own wording had not followed.
- **D-129** *Builder's question 5: "Is a model server's comment line its 'first word'?"* No, as built and as the owner chose. S-8.5 now defines the first word: in a streamed reply, the first event carrying `data:` that is not a progress event; comment lines (starting with `:`, such as a model server's or provider's own keep-alives) and blank lines neither count nor restart the first-word clock; in a plain reply, the first body byte. After the first word, any chunk from the model server or provider, comments included, still resets the stall clock (S-8.6); only the Gateway's own keep-alives do not.
- **D-131** *Builder's question 9 (R-92)* is answered by the owner's D-130.
- **D-132** *Builder's question 10: "C-16.3 is removed from the spec's plan (D-101) but still an ID; not-yet-built.txt must be empty before release, yet it can never be built. Drop the ID, or mark it removed so the check skips it?"* Mark it removed; the ID stays, since IDs are never reused. R-36 now says an ID whose heading ends with "(removed)" is skipped by the ID check: it needs no test, is never counted as not yet built (so it leaves the builder's not-yet-built list), and a test naming it fails the check like a test naming an ID that does not exist. C-16.3's heading already ends that way.
- **D-133** *Builder's question 11, the owner's proposal: "let the tray's error line say why serving stopped (for example 'Error - serving stopped: port 52011 in use', or a second greyed line with the reason)."* Accepted, as the second greyed line: the status line stays exactly `Error - serving stopped`, the wording C-3.9 records and Runvil's install guide shows, and a second disabled line right below it gives the reason in one short plain line (for example `Port 52011 is in use`), with no file path or key; the full reason stays in the log. New SPEC.md S-1.28, which also disables the tray's Settings item while serving is stopped. C-3.9 is unchanged: the contract lists the menu's lines and an added line under the status line breaks no caller, since no program reads the tray.
- **D-134** *Builder's question 12: "When the installer declined speech, S-23.3 says profile `default` 'names nothing': does that drop the starter local model too, or only the speech models?"* Only the speech models, confirming the owner's answer A as the builder recorded it. S-23.3 now says: with speech, `default` names the starter local model, then `whisper-base-en` and `whisper-small-en`; without, it names the starter local model alone, which loads at start as usual. The spec had never recorded the starter model itself (S-2.1 said the first-run file holds "only the contract's settings"); S-2.1 now records the owner's choice for the first version, as the builder's plan has it: a `[[local_model]]` with `source` `Qwen/Qwen3-4B-GGUF:Q4_K_M` at 32,768 tokens with `q8_0` conversation memory, named first in `default`. C-12.1's contract items are unchanged; a starter model added to them breaks no caller (Workshop relies on a bare launch working, which it still does).
- **D-135** *Builder's question 13: "When serving stops on an error, does the Gateway stay in the tray (showing 'Error - serving stopped') until the owner chooses Quit, or exit? C-3.9 does not say."* It stays until Quit, confirming the owner's answer B as the builder recorded it, with the builder's trade-off removed: while it stays it stops its model servers, removes its discovery file and releases the instance lock, since it no longer serves (C-3.3's lock is held by a *serving* Gateway), so Workshop's relaunch (C-3.8) can bring up a fresh Gateway; when another Gateway starts, the stopped one leaves the tray and exits by itself, so icons never pile up. Without a tray it logs and exits at once, non-zero. Written into S-1.28; S-1.1's errors now send a listener that cannot be bound at step 5 there instead of always exiting. The owner may prefer plain B (keep the lock, Workshop cannot start a fresh Gateway until Quit).
- **D-136** *Builder's question 14: "S-3.18 refuses an Origin that 'names a website' other than the Gateway's own. Is an Origin of `null` (sandboxed pages, some redirects) or an empty one refused too?"* Refused, as built. S-3.18 now says any `Origin` header that is present is checked, whatever its value; `null` and an empty value never match the Gateway's own address, the allow-list or the public address, so they are refused with the usual 403 `origin_not_allowed`, the message naming `null` or `""`. A `null` origin is exactly what a page trying to hide where it comes from would send. Only a request with no `Origin` header at all is unaffected.
- **D-137** *Builder's question 15: "When the Gateway listens on a non-loopback address the Host check is off, so a DNS-rebinding page could make its Origin match the Host and pass S-3.18 (and keyless trust). Should the Host check (or an allowed-host list) also apply there?"* Yes, as a fixed list of names that earn trust, not as a refusal. C-1.5 says a Gateway bound off loopback does not refuse by `Host`, so requests are still not refused for it; but a `Host` now counts as naming this computer only when it is `127.0.0.1`, `[::1]`, `localhost` or one of this computer's own network addresses, with the listener's port. Only such a `Host` can make an `Origin` the Gateway's own (S-3.18) or let a request in without a key (S-3.2, which answers S-3.2's "browser requests from other sites need a key" otherwise). A rebinding page's made-up name is none of these, so it gets neither model chat nor the model list without a key. S-3.5 names the rule; on loopback, where S-3.5 already refuses other names, nothing changes. A website the owner wants to let in by name waits for the allow-list (S-3.19).
- **D-138** *Builder's question 16: "Building llama.cpp from source (S-13.18): GitHub source archives have no published checksum, so the build cannot meet S-13.11 or the rule that every download is checked; it also needs C++ build tools. Drop S-13.18 for the MVP, or name a way to check the source?"* Drop it from the first release: S-13.18 is now on the "later" list, as the owner already chose for the build (not built, sprint 11). Before it is built, the owner approves a way to check the source. Until then a computer without a fitting ready-made build gets S-13.7's error, a build failing its try gets S-13.13's, and the old install stays. QA.md Q-101 follows. As a later-list ID, R-29 and R-36 say how it is tested (the not-built answer).
- **D-139** *Builder's question 17: "S-19.40 lists models from earlier Hugging Face cache locations (`hf-cache-history.toml`), but S-2.17 says that list is 'used only for cache sizes'. Which one holds?"* S-2.17 holds, as built: the remembered earlier locations count only for cache sizes, and their models are not listed. A cache the owner moved away from is one they chose to leave; a folder they still want listed can be added as a scan folder. S-19.40 now says so.
- **D-140** *Builder's question 18: "S-19.40 also lists 'an older cache location some tools used' without naming it. Which folder is meant?"* None: the line had no folder the spec could name, so it is removed, as built. S-19.40 now lists, besides the cache in use, only the default cache (`<home>/.cache/huggingface/hub`) when another one is set; any other folder can be added as a scan folder.
- **D-141** *Builder's question 19: "The model list shows `parallel_tool_calls: false` for an entry that doesn't set it (S-9.2), but D-116 has the Gateway ask llama.cpp for several tool calls whenever tools are given. Should the list's default follow D-116 (true), or does the field mean something else?"* It follows D-116. The field now has one meaning: whether the Gateway asks the model server for several tool calls in one reply when the caller does not say. S-9.2: the entry's key, else `true` for a `chat` entry and `false` for an `embedding` or `classifier` entry. So the entry's key is no longer only shown: an entry that sets `false` (an old settings file may, for a model that handles one call at a time) makes the Gateway ask for one call and keep one when the caller does not say (S-5.13, S-7.21, and Responses in S-7.22); the caller's own value still wins. Anthropic Messages requests are unchanged (they pass as sent unless `disable_parallel_tool_use` is `true`). D-116 is unchanged for every entry that does not set the key. No Runvil program reads this field, so the new default breaks no caller (C-5.1).
- **D-142** *Builder's question 20: "Please confirm File > Exit never stops or signals the Gateway."* It cannot be confirmed: Workshop's code (`runvil-workshop` at commit `f40a4fc`, `crates/workshop/desktop/src/quit.rs` and `menu.rs`) shows File > Exit is the "quit everything" gesture, shared with the desktop menu's "Quit Runvil and Gateway": it stops Workshop's relaunch supervisor, then posts `POST /shutdown` to the Gateway it launched or attached to on this computer, then closes Workshop. Attached to a Gateway on another computer, it sends nothing. Closing Workshop any other way (`main.rs`'s exit handler) stops only Workshop's supervisor and server, and the Gateway stays in its tray. COMPATIBILITY.md C-3.7 and C-3.9 now say so. Nothing changes in the Gateway: it keeps running when Workshop closes, and stops when it receives `/shutdown`, which is what File > Exit sends. The builder's principle holds for every way of closing Workshop except these two, which ask the Gateway to stop.
- **D-143** *Builder's question 21: "`chat_template_file` is passed to llama-server 'as written' (S-11.19), so a leading `~` is not read as the home folder [...]. Should `~` mean the home folder here, as it does for the Gateway's other folder settings (S-2.18)?"* Yes. S-11.19 now passes the path as written except that a leading `~` or `~/...` becomes the home folder, the same reading S-2.18 already uses when it checks this very key, so the check and the model server see the same file. Old settings files that say `~/templates/chat.jinja` then keep working (C-12.3). Nothing else in the path is changed.
- **D-144** *Builder's question 22: "A `[[local_model]]` entry whose `source` is `org/repo:QUANT` and that also carries a checksum stops start-up as an error (the spec). Do real old Gateway settings files ever contain such entries?"* No. The public guide to the existing settings format (`runvil-docs`, `src/gateway/04-local-models.md`) gives only two kinds of `source`: an `https` link, which must carry a `sha256` pin, or a file path, which may. `org/repo:QUANT` is not part of that format, so an old file cannot hold it with a pin, and S-18.37's refusal stands, as built; C-12.3 is unaffected. One small gap was found on the way: the same guide (`02-configuration-file.md`) says a pin may have upper-case letters and surrounding spaces. S-18.37 already took any letter case; it, and S-23.3 for speech models, now also ignore surrounding spaces, so such old files keep loading.
- **D-145** *Builder's question 23: "Saved keys on a settings round trip: keys saved encrypted are left out of `GET /admin/config`, and `PUT /admin/config` removes any secret left out (S-2.6, S-2.7), so a program that reads the settings and saves them back deletes every saved key. Show saved keys as `\"***\"` (and treat `\"***\"` on the way in as 'keep')?"* Yes, as built and as the owner chose. S-2.6: a key saved encrypted shows as `"***"` at its own place in `config` (`[hf] token`; `[tools.web_search] api_key` when that table is in the file; `api_key` in its own `[[endpoint]]`), a `reenter` key too; the Gateway's own generated key is never shown there, since it cannot be staged. S-2.7: `"***"` keeps the staged key, else the file's, else the saved one, and a `reenter` key stays as it is rather than being refused as "no saved key to keep". S-20.21's "Saved keys stay `***`" already pointed this way.
- **D-146** *Night question 1 (item 77): "Keys stored in endpoint headers or a model's env: should the settings view hide them as '***'? (The build now hides them.)"* Yes. S-2.6: every value in an `[[endpoint]]`'s `headers` and in a `[[local_model]]`'s `env` shows as `"***"` in `config` (a value that is only a `${NAME}` reference as written; an empty one as `""`), names as written, since a key there (`Authorization`, an organisation key, a model server's own key) must never be returned (S-2.12). All values are hidden, not only those with key-like names: a key can sit under any name. In a staged edit `"***"` keeps the current value; `env` stays hand-edit only (S-11.24). S-16.38's header editing shows a saved header as its name with `***`, replaceable or removable.
- **D-147** *Night question 2: "Variables used as keys (like ${OPENAI_API_KEY}): should they be allowed only in hand edits to the settings file? (The build now does this.)"* Yes. S-2.7 had let a staged edit write any `${NAME}` as a key. That would let a program holding the Gateway's key stage a connection to an address of its own with `api_key = "${SOME_OTHER_SECRET}"` and receive any variable of the Gateway's environment. Now a staged secret or `[[endpoint]]` `headers` value may hold a `${...}` reference only where the file already holds that same reference for that setting (kept as written); any other new reference is refused (422 `config_write_rejected`, `<setting>: a ${...} reference can only be added by editing gateway.toml`). References in hand edits work as before (S-2.3), and a reference never survives an address change (D-78).
- **D-148** *Night question 3: "Folder paths set in the .env file appear in the settings view. Is that fine?"* Yes. S-2.12 counted "the values in `.env`" among the secrets, which read as if a folder set there could never be shown. S-2.12 now says: a `.env` value is never listed as the variable's value (`GET /admin/env` still gives names, `set`, `hint` and `used_by` only), but a non-secret setting that takes its value from a variable (`HF_HOME`, `HF_HUB_CACHE`, `RUNVIL_LLAMA_SERVER`, or a `${NAME}` in a folder setting) shows its value in effect as usual, whether the variable came from `.env` or the environment. A folder path is not a key, and S-2.17's cache report already shows those folders. Secret settings stay hidden wherever their value comes from.
- **D-149** *Night question 4: "The item right after a file option is always checked as that option's value. Add this to the spec?"* Yes. S-11.15 step 6 now says the item right after one of its file options is always checked as that option's value, even when it starts with `-`, because the model server reads it that way; otherwise a path written to look like an option would escape the check and still be opened. It holds for hand-written lists too (S-11.16), as does the `--option=value` form.
- **D-150** *Night question 5: "When recovering from an interrupted save, the build also compares saved keys, beyond S-2.9's wording. Update S-2.9?"* Yes. S-2.9's recovery counted step b as finished whenever `gateway.toml` matched the staged file; an edit that changes only keys leaves `gateway.toml` unchanged, so a plain restart would "finish" it and drop the keys unapplied. Now, when keys were staged, step b counts as finished only when `gateway.secrets.toml` also holds the staged keys (the Gateway's own key left out of the comparison). Also written down, as built: a staged keys file left by a stop during staging leaves everything as it is; an edit that changes nothing at all is cleared at the next start, since it cannot be told from an apply stopped after step b.
- **D-151** *Night question 6: "The build treats a model's source as a load setting (changing it asks for a reload). Move source into the load settings?"* Yes. A changed `source` names another file, which a running model server cannot switch to, so it takes effect at the next load and the running model shows `reload_required` until then, like any load setting (S-2.26, S-10.7). S-11.1's table now lists `source` (required; not taken by the load route) and no longer names it among the keys that are not load settings. `name` stays outside the load settings; `sha256`, `vram_gb`, `dominion` and the sampling defaults still take effect at apply.

---

## 5. Open questions for the owner

**All answered (2026-11-15):** every question is marked **Answered**, with its answer in part 3 (D-77 to D-83); the documents now follow those answers. The questions are kept as they were asked. Questions 1 to 36 were gathered on 2026-11-15 from every SPEC.md section's notes, duplicates merged; questions 37 to 47 came from writing ENHANCEMENTS.md and REQUIREMENTS.md afterwards. "As written" was what the documents said when the question was asked.

**Settings and the Settings page**
1. *Favourites.* Starring a favourite model is a setting, so it shows only after Apply. Fine, or should starring save at once, like loading a model? (S-2.30, S-20.35) **Answered (2026-11-15): D-83.**
2. *Comments in gateway.toml.* Applying a change from the page rewrites gateway.toml, and comments in it are lost (the existing Gateway does the same). Accept, or keep comments (a "later" item)? (S-2.1, S-2.9) *(See also question 41: Vinnie's wish list asks to keep them, E-1.22.)* **Answered (2026-11-15): D-83.**
3. *.env from the page.* .env can no longer be edited on the page; keys typed there are stored encrypted instead. Fine? (S-2.3, S-2.13) **Answered (2026-11-15): D-83.**
4. *Old settings files.* An existing gateway.toml keeps loading, but models that leave out some settings get SPEC.md's defaults instead of the current Gateway's (for example full-size conversation memory instead of compressed, automatic card placement instead of "99 layers"). Keep SPEC.md's defaults (as written), or the current Gateway's for those keys? (S-11.1, S-11.4 to S-11.8) **Answered (2026-11-15): D-83.**
5. *"Use model" button.* The design's "Use model" / "In use" button on online models means nothing in the Gateway (every connected model is always available). Leave it out (as written), or give it a meaning such as favourite? (S-20.14) **Answered (2026-11-15): D-83.**
6. *Profiles.* The design gives profiles a description line and a sample profile of online models, but a profile holds only a name and local or speech models. Leave descriptions out and keep online models out of profiles (as written), or add a description setting later? (S-20.22) **Answered (2026-11-15): D-83.**
7. *Two fit marks.* The design's rough "fits" badge is used now and the finer "fits on this computer" marks are planned. Should the planned marks replace the badge when built? (S-20.40) **Answered (2026-11-15): D-83.**
8. *Pictures from other sites.* Publisher pictures and pictures inside model cards load straight from Hugging Face or any https site, which tells those sites the computer's address and what is browsed. Keep (as written), or show only the page's own marks and turn card pictures into links? (S-3.13, S-20.16, S-20.29) **Answered (2026-11-15): D-83.**
9. *Secrets wording.* The page now says keys are "never shown again" instead of the design's "never exposed to any other process" (not true with one shared key). Fine? (S-20.23) **Answered (2026-11-15): D-83.**

**Access, keys and the Hugging Face token**

10. *Workshop's panel counts as a program with the key.* Inside Workshop, the Settings panel's requests arrive with the key, so there it shows file locations as codes, downloads and Discover work without your saved Hugging Face token (gated repos refused), and the public address cannot be turned on. In a browser opened from the tray everything works. Accept, or treat every key holder on this computer as the owner for these? (S-3.8, S-3.9, S-3.21, S-20.4) **Answered (2026-11-15): D-83.**
11. *Public address.* It can be turned on only from the Settings page in a browser or by editing gateway.toml, never by a program with the key or from Workshop's panel. Fine? (S-3.21) **Answered (2026-11-15): D-83.**
12. *Load logs.* The modeled program lets only its signed-in page read the load logs; here the key or the sign-in cookie may (otherwise the log viewer would not work in Workshop's panel). Fine? (S-21.2) **Answered (2026-11-15): D-79.**
13. *Request monitor.* Any program with the key can read every conversation the monitor holds (the last 50, other programs' and online ones included), since all programs share one key. Accept until named keys exist, or keep the monitor to the page's sign-in cookie only (no screen uses it, so nothing in Workshop breaks)? (S-21.2, S-21.21, S-21.22) **Answered (2026-11-15): D-79.**
14. *Your saved Hugging Face token and programs.* Downloads from the download routes never lend programs your saved token, but two things still use it for a program with the key: asking whether a repo not on the computer is a vision model, and a load (load route or chat request) that must first download its model. Keep that (as written), or make both follow the download routes' rule (no saved token for programs)? (S-3.8, S-9.18, S-18.13, S-10.30) **Answered (2026-11-15): D-83.**
15. *Changing a provider connection's address.* Any program with the key can change a connection's address while keeping its saved key, so it could send your provider key to a server of its choosing. Make the address hand-edit or page-sign-in only (like the Hugging Face address), or leave it open to key holders (as written)? (S-16.27, S-2.11) **Answered (2026-11-15): D-78.**

**Requests to local models**

16. *Extra sampling fields.* Local chats leave out llama-server's own extra fields (`grammar`, `mirostat`, `typical_p` and the like). Keep this list (as written), or also let through fields llama-server itself knows? (S-5.13) **Answered (2026-11-15): D-83.**
17. *Clean-up for Claude Code and Codex.* The request clean-up (field list, control words, safe tool schemas, history tidying) covers OpenAI-style chats only; Anthropic and Responses requests reach llama-server with only the Gateway's own fields removed, while the modeled program cleans those too. Keep as built, or add it as planned? (S-5.31) **Answered (2026-11-15): D-83.**
18. *Two extra repair kinds.* Tool-call repair also turns Llama 3's `<|python_tag|>` text and a reply that is only a JSON call into calls, which the modeled program does not do for local models. Keep (they only call tools the app offered), or match the modeled program and drop them? (S-7.2) **Answered (2026-11-15): D-83.**
19. *Description of found models.* Models found on disk show an empty "description" to programs. Fine, or show something automatic (for example the name in the model's file)? (S-9.2) **Answered (2026-11-15): D-83.**
20. *Adapters in a load request.* Adapters named in a load request go to llama-server unchecked, so a wrong path is found only after other models were unloaded; adapters saved in a model's settings are checked first. Keep? (S-15.4, S-15.5) **Answered (2026-11-15): D-83.**

**Model data and names**

21. *Recommended settings that differ from the model makers'.* Many of the spec's recommended values (for example Llama 3 at temperature 1.5) differ from the makers' own. Keep the spec's values, or use the makers' where they exist? (S-6.4 to S-6.6) **Answered (2026-11-15): D-80.**
22. *Values whose only source is Studio.* Every value marked "Flag: only source is Studio" stays unless you say otherwise (control words, schema limits, memory-formula numbers, time limits, log limits, hidden repos, the fit marks, and so on; listed per section below). Keep them all, or review some? The design's own ×1.2 fit badge and paste rules may also have no source but the modeled program. (sections 5 to 9, 12 to 15, 17 to 22) **Answered (2026-11-15): D-80.**
23. *Repos of one Hugging Face organisation.* The default embedding model, two adapter rules, some hidden repos and two ModelScope renames use repos owned by one organisation whose name SPEC.md does not use. The spec keeps those names out and puts them in REQUIREMENTS.md. May SPEC.md name these repos directly (they are model addresses, not copied routes or settings), or keep them in REQUIREMENTS.md? (S-15.12, S-15.13, S-15.36, S-17.3, S-19.5) **Answered (2026-11-15): D-83.**

**llama.cpp**

24. *Which releases "update available" follows.* Every build release (several a day, as written), or only the stable releases, installing the build each one names (fewer, better-tested updates)? (S-13.4) **Answered (2026-11-15): D-83.**
25. *First install from the page.* Only the command line can install llama.cpp the first time; the update and switch routes refuse when nothing is installed, so a Workshop user without a command line (or one upgrading from the existing Gateway) could not run local models. Let the update route do a first install too, or keep it to the command line? (S-1.6, S-13.20, S-13.25) **Answered (2026-11-15): D-77.**
26. *The existing Gateway's own CUDA build for the newest NVIDIA cards (`cuda-blackwell`).* It is not an official llama.cpp release, so it is not used. Keep that? (S-13.7) **Answered (2026-11-15): D-83.**

**Online providers**

27. *Local servers as providers.* Address safety refuses addresses on this computer and the home network, but the built check allows them so Ollama and LM Studio work. Keep local servers allowed (for example only when written in gateway.toml), or refuse them as planned? (S-16.42) **Answered (2026-11-15): D-83.**
28. *Fixing fields some providers refuse.* That would change request fields, against your "pass through unchanged" decision. Leave it out (as written), or allow it later as a per-connection option? (S-16.2) **Answered (2026-11-15): D-83.**
29. *Emulated tools.* The existing Gateway's emulated tools for models without a tool list (`tool_dialect = "gemma3_tool_code"`) are accepted but ignored (on the "later" list). Fine? (S-16.2) **Answered (2026-11-15): D-83.**

**Models on disk**

30. *Remove from disk in folders you chose for downloads.* As written it never deletes there (also inside the models folder, and also an older version kept beside a newer one); you delete those files yourself. Keep, or let Remove from disk delete there too? (S-18.24, S-19.19, S-19.26) **Answered (2026-11-15): D-83.**
31. *"Clear" for downloaded models.* It empties the whole models folder, including GGUF files and adapters you put there yourself (only folders you chose and models in use are kept), Fine, or keep files you put there by hand? (S-19.34, S-19.38) **Answered (2026-11-15): D-83.**
32. *"Clear" for working files.* It also drops conversations saved when a model was unloaded for being idle. Fine? (S-19.38, S-10.18) **Answered (2026-11-15): D-83.**

**Other engines**

33. *A full model with no engine chosen.* Load it on the only installed engine that can serve it, or wait for you to choose (as written)? (S-22.14) **Answered (2026-11-15): D-83.**
34. *Claude Code and Codex on engine models.* Should engine models also answer Anthropic messages and Responses, or is that for the "later" list (as written: refused)? (S-22.17) **Answered (2026-11-15): D-83.**
35. *FastFlowLM's licence.* The NPU engine has its own terms for commercial use (to be checked), and the Gateway would download and run it. Still wanted on those terms? (S-22.18) **Answered (2026-11-15): D-83.**

**Features that were never built and are on no planned list**

36. Put any of these on the "later" list, or leave them out (as written)? Thinking special cases (Inkling's number scale, Muse Spark's levels, DeepSeek-V4's extra level, keeping earlier thinking for a thinking-off replay, small Qwen3.5/3.6 models thinking off by default) and operator settings that force a sampling value on every request (section 6); more tool-call repair formats (DeepSeek, GLM, Kimi, MiniMax, `<function name=...>`) (section 7); plain-chat touches (forcing `include_usage`, `top_k: -1` to 0, today's date in the system message without a key) (section 5); saving conversations on an explicit unload (section 10); `--kv-unified` with several request slots, an automatic limit on saved checkpoints, automatically replacing a conversation-memory format a graphics card cannot run fast, and more load settings (section 11); llama.cpp's own automatic fitting (`--fit-target`, `--fit-ctx`), finer memory estimates (Windows with CUDA, models with MTP layers), faster loads of mixture-of-experts models whose experts stay in the computer's memory, choosing cards on AMD builds, and more automatic retries when a model server crashes while starting (section 12); other rare picture formats (TGA, PSD, PCX, SGI, ICNS, JPEG 2000 and others; HEIC and AVIF are already planned) (section 14); EAGLE-3 helpers, choosing a helper model's own memory format and graphics card, better placement of DFlash helpers across several cards, falling back automatically when a helper does not fit, MTP heads in a repo's `MTP/` folder, removing helper files with Remove from disk, non-GGUF or local-path embedding models, document search (RAG), and the adapter listing's extra folder options (section 15); pinned ModelScope commits for 15 repos (section 17); model loads, unloads and downloads as rows in the request monitor, and per-account rows (section 21). **Answered (2026-11-15): D-83.**

**Vinnie's additions (ENHANCEMENTS.md)**

37. *Agents' changes.* Agents' changes join the same "changes waiting to be applied" as yours, and you confirm them on the Settings page's Review (with "staged by agent key ..." on each line). Fine, or should each agent's changes be kept apart, to apply or discard separately? (E-1.15, E-3.4, E-3.6) **Answered (2026-11-15): D-83.**
38. *Agent tools off by default.* The agent tools are off until you turn them on in Settings, and no tool can apply a change or handle a key. Fine? (E-3.1, E-3.5) **Answered (2026-11-15): D-83.**
39. *What a read-only key can read.* A key with the `read` scope can read everything a read route shows, including recent conversations in the request monitor and the load logs. Fine, or keep those to `admin` keys? (E-1.17, E-1.18) *(The request monitor and the load logs are now for the Settings page only, D-79, so this question is about the other read routes.)* **Answered (2026-11-15): D-83.**
40. *The pointer for coding agents.* `/llms.txt` needs the key, like every route outside your keyless list. Keep, or let programs on this computer read it without a key? (E-3.9) **Answered (2026-11-15): D-83.**
41. *Comments in gateway.toml, Vinnie's way.* Vinnie asks that applying keeps the comments and layout of gateway.toml (E-1.22); this answers question 2 his way. Keep it in? **Answered (2026-11-15): D-83.**
42. *Two more settings.* Vinnie asks for the log level and the cloud model sheet's address as settings (E-1.23); the environment variables still win when set. Keep, or move to the "later" list? **Answered (2026-11-15): D-83.**

**Rules for the builder (REQUIREMENTS.md)**

43. *Copyright line.* The new Gateway's LICENSE names "The C++ Alliance, Inc." as in the existing Gateway (as written), or yours? (R-9) **Answered (2026-11-15): D-81.**
44. *MPL-2.0 libraries.* Allow them as the existing Gateway does, or keep "ask first" (as written)? (R-11) **Answered (2026-11-15): D-82.**
45. *Gemma 4 templates.* Fine for the builder to write them from Google's own template and Google's published fix (as written)? If Google's template license does not fit R-10, the builder asks you first. (R-62) **Answered (2026-11-15): D-83.**
46. *Downloads in tests.* At most 3 GB each and only with 5 GB free (your numbers from D-15, reused as written). Fine? (R-44) **Answered (2026-11-15): D-83.**
47. *The repos in R-63 to R-67.* Question 23 still decides whether these values may move into SPEC.md. **Answered (2026-11-15): D-83.**

---

## 6. Flagged for rewording

**All done (2026-11-15, item 68).** Quotes of the owner's in this file that named or described inside details of the earlier proof of concept or of the modeled program. The owner approved new wording for every row except row 12, which the owner dropped ("drop it, since it was a rule for the old repo"); each quote above now has the new words and the note "Reworded by the owner, 2026-11-15 (item 68)" (D-84). The old words are not kept here. Quotes that only say "match Studio", or name a Studio feature as a user sees it (for example "Studio's password sign-in" or "Studio's one-click SGLang setup"), were not listed.

| # | Where | What the old words named | The owner's new words | Done |
|---|---|---|---|---|
| 1 | D-1 (item 65) | The earlier proof of concept by its name | "the inner workings of Studio or of our proof of concept" | Done |
| 2 | D-6 (item 20) | Two of the earlier proof of concept's files | "Read my decisions (DECISIONS.md) along with the spec." | Done |
| 3 | D-7 (item 4) | The modeled program's product name and its install folder | "my existing Studio install and its folder" | Done |
| 4 | D-7 (item 24) | A file of the earlier proof of concept | "in the list of deliberate differences from Studio" | Done |
| 5 | D-8 (item 11) | The modeled program's product name and its install folder | "my Studio install and its folder" | Done |
| 6 | D-8 (item 55) | The modeled program's install folder | "the contents of Studio's own folder" | Done |
| 7 | D-10 (item 25) | The earlier proof of concept's folder names | "the program's real settings folder"; "the program's real settings or model folders" | Done |
| 8 | D-11 (item 32) | A section of the earlier proof of concept's progress file | "to the testing rules" | Done |
| 9 | D-12 (item 34) | A file of the earlier proof of concept and its section | "in the list of known problems" | Done |
| 10 | Part 2 intro, used by D-18 to D-21 (item 26) | A file of the earlier proof of concept | "in the list of deliberate differences from Studio" | Done |
| 11 | D-24 (item 60) | How much memory the modeled program allows | "a looser limit could freeze my 16 GB laptop" | Done |
| 12 | D-26 (item 15) | The earlier proof of concept by name, and the modeled program's product name | (dropped: a rule for the old repository) | Done: removed from D-26 |
| 13 | D-26 (item 16) | The earlier proof of concept by name, and the modeled program's product name | "a behavior spec of the proof of concept"; "how Studio works internally" | Done |
| 14 | D-27 (item 65) | The earlier proof of concept by name, and the modeled program's maker | "never see the proof of concept's or Studio's code"; "HOW either of them does it"; "the inner workings of either" | Done |
| 15 | D-29 (item 11) | The modeled program's product name, and its configuration system | "everything Studio has"; "Studio's configuration system" | Done |
| 16 | D-29 (item 65) | The modeled program's maker, in the address of Vinnie's assessment | "Vinnie's assessment of 2026-11-09 in the runvil-design repository" | Done |
| 17 | D-30 (item 64) | The earlier proof of concept by name, and its plan's numbering | "I'm stopping the proof of concept and starting the rewrite today. Features it planned but never built go into the spec as planned, not yet built." | Done |
| 18 | D-30 (item 65) | The earlier proof of concept by name, and its plan's numbering | "(the proof of concept's last planned parts, ...)"; "not the proof of concept's behavior" | Done |
| 19 | D-34 (item 65) | The modeled program's maker | "not any other project's builds" | Done |
| 20 | D-35 (item 65) | The earlier proof of concept by name, and the modeled program's maker | "nothing copied from the proof of concept or from Studio" | Done |
| 21 | D-50 (item 66) | A header name of the modeled program | "No name may carry Studio's maker's name; the Hugging Face token header gets a new name too." | Done |
| 22 | D-59 (item 38) | The earlier proof of concept's behavior descriptions | "as the spec says" | Done |

**Settled:** in D-54 (item 66), "the gateway code" meant the existing Gateway's code (`cppalliance/runvil-gateway`), as the owner confirmed (item 68, D-85); D-54's quote and REQUIREMENTS.md R-4 write it out that way.
