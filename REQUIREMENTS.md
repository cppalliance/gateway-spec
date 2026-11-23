# Requirements for the builder

This file holds the rules for whoever builds the new Gateway. [SPEC.md](SPEC.md) says what the Gateway does, [COMPATIBILITY.md](COMPATIBILITY.md) what every Runvil program relies on, and [ENHANCEMENTS.md](ENHANCEMENTS.md) Vinnie's additions. This file says how the work must be done: language, libraries, licenses, conventions, tests, safety, and the data the other documents cannot carry. The owner's decisions in the owner's own words are in [DECISIONS.md](DECISIONS.md); untried items go in [QA.md](QA.md) and known bugs and limits in [KNOWN-ISSUES.md](KNOWN-ISSUES.md).

## How to read this file

- Each rule has an ID `R-<n>`, numbered through the whole file. IDs are never reused; a later change adds new numbers.
- Every rule is meant to be checked: by a test, by a tool run in CI, or by the owner reading the builder's proposal.
- "The new Gateway's repository" is `cprevatte/gateway-v2` (private): the new Gateway's code is written there.
- "The existing Gateway" means `cppalliance/runvil-gateway` (version 0.3.1). The builder does not read it (R-4). "The earlier proof of concept" means the owner's private first-pass port, which the builder never sees. "The fast suite" and "the real suite" are defined in R-46 and R-47.
- Where this file names Unsloth or Unsloth Studio, it does so only to say what must never be used or touched.

---

## 1. What the builder works from

### R-1 The builder's sources
The builder works only from the documents in this repository, the owner's original design (the gist in R-70), the owner's decisions in the owner's own words (DECISIONS.md), and Workshop's code (R-4), plus the existing Gateway's transcription files that R-95 lists. The builder never looks at the earlier proof of concept or at Unsloth Studio's code, data files, install or repositories.

### R-2 Priority order
Compatibility with every Runvil caller comes first (COMPATIBILITY.md, including "The owner's answers"), then the behavior in SPEC.md and ENHANCEMENTS.md. The existing Gateway's own behavior carries no weight where no Runvil program depends on it. Where SPEC.md and the contract disagree, the contract wins; where ENHANCEMENTS.md changes an `S-` item, ENHANCEMENTS.md wins.

### R-3 No extras
The builder builds what the documents describe and nothing more. Following the owner's standing rule (DECISIONS.md), anything else the builder thinks useful is proposed to the owner as an item for the "later" list, not built. Items the documents put on the "later" list are not built in the first release.

### R-4 Starting fresh, without the existing Gateway
The owner's decision (DECISIONS.md D-101), in the owner's words: "the builder doesn't read or use the existing Gateway's code, layout or conventions; it uses COMPATIBILITY.md and Workshop's code." So nothing of `cppalliance/runvil-gateway` is read, copied or matched: no source file, test, template, data file, page, crate layout or convention. The builder may read Workshop's code (`cppalliance/runvil-workshop`) to see how Workshop calls the Gateway. Wire shapes, names, file formats and command-line options that COMPATIBILITY.md fixes are matched exactly, from COMPATIBILITY.md's own description, because they are the contract; the code that produces them is written fresh. Other Runvil repositories are used only where these documents say so: the Harness client and its tests (R-31 to R-33), the cloud model sheet's schema (R-69) and the speech runtime's download (R-53). A later sprint may compare the new Gateway with the existing one; that is the owner's to start. The other exceptions are the GitHub issues of R-93 and Vinnie's transcription code of R-95.

### R-93 Old bugs from GitHub issues
The owner's decision (DECISIONS.md D-102): the builder may read the GitHub issues of the public `cppalliance/runvil*` repositories, the existing Gateway's included, to learn what bugs there were, and test the new Gateway against them. Only the issue itself and its comments are read: never the fixes or code an issue links to (pull requests, commits, files, diffs). A test made from an issue names the spec ID whose behavior it checks (R-35) and gives the issue's address in a comment. Where an issue expects behavior the documents describe differently, the documents win (R-2); where they say nothing, the builder asks the owner (R-5) and builds nothing extra (R-3).

### R-95 Vinnie's transcription code, ported from the existing Gateway
The owner's decision (DECISIONS.md D-153), in the owner's words: "Vinnie wants his voice transcription code from the existing Gateway (github.com/cppalliance/runvil-gateway) migrated into the new Gateway. This is an exception to the start-fresh rule, for that code only." The builder may read, copy and adapt exactly the paths below, in `cppalliance/runvil-gateway` at commit `52fd92dbf53d3f5f513ceb8cb05ddfd51de1688d` (2026-11-19), and nothing else of that repository (R-4). A folder means every file in it.

| # | Path | What it is |
|---|---|---|
| 1 | `crates/gateway/stt/` | The whole transcription folder (202 files): `whisper-ffi/` (the binding to the whisper.cpp runtime), `engine/` (the speech engine and its workers), `backend-whisper/` (the whisper back end, Silero speech detection, prompts, words), `api/` (the transcription service: the realtime WebSocket, audio handling, segmenting, interim and final text, batch transcription, admission, status, with their tests and test data), and `README.md` |
| 2 | `crates/gateway/config/src/config/stt.rs` | The `[stt]` and `[[stt_model]]` settings, the recommended model pair and the pinned Silero model |
| 3 | `crates/gateway/local/src/artifacts/assets/whisper_rows.rs` | The pinned whisper.cpp runtime builds, one per platform |
| 4 | `crates/gateway/local/src/artifacts/assets/whisper_auto.rs` | How the `auto` choice picks the processor or CUDA runtime build |
| 5 | `crates/gateway/app/src/boot/boot_speech_tests.rs` | Tests: loading transcription at start-up |
| 6 | `crates/gateway/app/src/boot/boot_speech_tests-persistence.rs` | Tests: settings changes after transcription has loaded at start-up |
| 7 | `crates/gateway/app/src/runner/stt_tests.rs` | Test: a Gateway without a window refuses an active transcription model |
| 8 | `crates/gateway/app/tests/it/realtime_stt.rs` | Tests: the realtime transcription route through the whole Gateway |
| 9 | `crates/gateway/app/tests/it/realtime_stt/` | The tests that file includes (15 files) |
| 10 | `.github/workflows/whisper-lib.yml` | The workflow that builds and publishes the whisper.cpp runtime (R-53's release) |
| 11 | `.github/workflows/stt-miri.yml` | The workflow that runs the transcription tests under Miri |

Nothing else is read, not even a file these paths name or depend on: other crates of the existing Gateway (its configuration, model-file, progress and protocol crates, its build-limit tool), the files that include the tests above, text to speech, start-up, the Settings page, the design notes in `vibe/`. The pieces that connect the ported code to the rest of the new Gateway are written fresh, from these documents. The builder keeps a list in the new Gateway's repository of every file it read from the existing Gateway, by path, with the commit it read it at; reading any file not in the table above is a stop-and-ask (R-5). The ported code follows the new Gateway's rules like any other code (its conventions, names, the test for every ID, R-35), and COMPATIBILITY.md and SPEC.md still say what the Gateway does (R-2): where the ported code does something different from them, the builder asks the owner (R-5) instead of choosing. The existing Gateway's license and copyright holder are the same as the new Gateway's (R-9).

### R-5 When the documents are unclear
Where a document is unclear, or two documents disagree in a way R-2 does not settle, the builder stops and asks the owner, in plain language (the owner is not a developer). Neither side wins by default. The builder reports to the owner briefly and in plain language.

---

## 2. Language, framework and libraries

### R-6 Rust, with a pinned toolchain
The Gateway is written in Rust, edition 2024. `rust-toolchain.toml` pins a stable toolchain channel, named in the proposal (R-27), with `rustfmt` and `clippy`; `[workspace.package]` states the oldest supported `rust-version`.

### R-7 Framework and libraries
The Gateway uses these libraries for these jobs, at these major versions unless the owner agrees otherwise:
- HTTP server: `axum` 0.8 with `ws` and `multipart`, on `tokio`; `tower` for middleware.
- HTTP client: `reqwest` 0.13 with `rustls` (one crypto backend), the operating system's trust store, and `system-proxy`.
- JSON and settings: `serde`, `serde_json` with `float_roundtrip` and with `preserve_order` (or another way of handling JSON that keeps keys in order), so every request and reply object keeps its keys in the order they arrived, as SPEC S-4.2 and S-5.16 require (DECISIONS.md D-90), `toml` 1, `dotenvy` for `.env`, `schemars` for JSON schemas.
- Command line: `clap` 4 with `derive`.
- Logging: `tracing` and `tracing-subscriber`.
- Errors: `thiserror` 2 (R-21).
- Checksums and keys: `sha2`; `subtle` for comparing keys in constant time; `rand`.
- Archives: `zip`, `tar`, `flate2`. URLs: `url`. Time: `time`.
- Tray: `tray-icon` (with `muda`) on Windows and macOS, `ksni` on Linux.
- WebSocket client, where one is needed: `tokio-tungstenite`.
- Tests: `tempfile`, plus `cargo-nextest` as the test runner.

### R-8 New libraries
A library not listed in R-7 may be added when no listed one does the job and its license meets R-10. Each one is named in the builder's code-organization proposal (R-27) or in the summary of the change that adds it, with its license and the reason.

---

## 3. Licenses

### R-9 The Gateway's own license
The Gateway is released under the Boost Software License 1.0: a `LICENSE` file with the license's text, `license = "BSL-1.0"` in `[workspace.package]`, and every crate inheriting it. The copyright holder is "The C++ Alliance, Inc.", like the other Runvil repositories (the owner's decision); their `LICENSE` files read `Copyright (c) 2024-2026 The C++ Alliance, Inc. (https://cppalliance.org)`, and the Gateway's uses the same line.

### R-10 Licenses every library must have
Every library the Gateway depends on (direct and indirect, with all features and all targets) is under one of these licenses, or offers one of them as a choice. They are exactly the licenses the other Runvil repositories allow (the owner's decision): the `[licenses] allow` lists in the `deny.toml` files of `runvil-gateway`, `runvil-harness` and `runvil-workshop` all hold these 15, in this order: BSL-1.0, MIT, MIT-0, Apache-2.0, Apache-2.0 WITH LLVM-exception, BSD-2-Clause, BSD-3-Clause, ISC, Zlib, MPL-2.0, Unicode-3.0, CDLA-Permissive-2.0 (for data files such as certificate lists), CC0-1.0, Unlicense and 0BSD. The Gateway's `deny.toml` allows the same list, with the same `confidence-threshold = 0.8`.

### R-11 No other license
A library under a license not in R-10 is not used. Where the Runvil repositories' lists differ, only what all three allow counts: `runvil-workshop` also allows `bzip2-1.0.6` (for one shell library of its own), which the Gateway does not; the `runvil` installer repository allows fewer (BSL-1.0, MIT, Apache-2.0, Zlib, Unicode-3.0, Unlicense), which does not narrow the Gateway's list. When a needed library has no allowed license and no allowed alternative exists, the builder asks the owner (R-5); a change to the list is the owner's decision, recorded in DECISIONS.md.

### R-12 Licenses that are never allowed
No code under the AGPL, GPL or LGPL (any version), the SSPL, or a non-commercial or "source available" license, in the Gateway, its tests, its page or its build tools.

### R-13 The license check runs everywhere
`cargo deny check` runs in CI and in the pre-push hook, with `deny.toml` checking licenses (R-10), advisories, banned features and sources: crates.io only, plus the one pinned `cppalliance/runvil-harness` source of R-32.

### R-14 Licenses beyond Rust libraries
R-10 to R-12 also cover the page's scripts, styles and fonts, and every data file shipped with the Gateway (chat templates, tables, icons). For a program the Gateway downloads and runs (llama.cpp, `cloudflared`, the engines of SPEC section 22), the builder records its license in the proposal; one whose terms are not in R-10 (for example the NPU engine's own commercial terms) needs the owner's OK before the download is built. The owner's decision for the NPU engine (S-22.18): it stays planned and is built only after the later legal check of its terms passes. Until then the builder does not build it, not even in part: the first release leaves it out as S-22.18 and S-22.19 say (DECISIONS.md D-94).

### R-15 Nothing copied from the earlier proof of concept or from Unsloth
No AGPL code, and nothing copied from the earlier proof of concept or from Unsloth (Unsloth Studio, its repositories, its install, its data files or its chat templates). This includes files that reached other projects from Unsloth: the existing Gateway's corrected Gemma 4 override templates state in their own header that they were vendored for Unsloth Studio, so they are neither copied nor used as a source (R-62).

### R-94 The list for the later legal check
Things the owner has recorded for the later legal check (DECISIONS.md D-114, D-117). They are not blocked by it; this list only keeps them in one place, beside the other items for that check: the data values flagged "only source is Studio" in SPEC.md, and the NPU engine's own terms (R-14).

| # | Item | Recorded |
|---|---|---|
| 1 | The Settings page uses Runvil's icon, taken from Workshop's public code (`cppalliance/runvil-workshop`) | 2026-11-21 |
| 2 | npm (Artistic-2.0), used only on the build computer, never shipped | 2026-11-21 |
| 3 | Google Chrome, used only on the build computer, never shipped | 2026-11-21 |
| 4 | A small piece inside Playwright under Blue Oak 1.0.0, used only on the build computer, never shipped | 2026-11-21 |
| 5 | A small piece inside Playwright under CC-BY-4.0, used only on the build computer, never shipped | 2026-11-21 |

---

## 4. Conventions

These are the new Gateway's own conventions, written out in full, so the builder needs nothing from the existing Gateway (R-4).

### R-16 Workspace layout
One Cargo workspace (resolver 3), versions and shared dependencies declared once in `[workspace.package]` and `[workspace.dependencies]`, every crate `publish = false` and inheriting version, edition, license and repository from the workspace. The executable is named `runvil-gateway` (C-3.1), and a plain `cargo build` builds it. The folder layout and the crates' names are the builder's own, set in the proposal (R-27).

### R-17 Lints
The workspace lint table is as follows, and every crate has `[lints] workspace = true`:
- Rust: `unsafe_code` and `unsafe_op_in_unsafe_fn` denied; `missing_docs`, `missing_debug_implementations`, `unreachable_pub`, `future_incompatible` and `rust_2018_idioms` warned.
- Rustdoc: broken and private intra-doc links and unescaped backticks denied.
- Clippy: `all` and `pedantic` denied; `unwrap_used`, `expect_used`, `todo`, `exit`, `allow_attributes`, `allow_attributes_without_reason`, `undocumented_unsafe_blocks`, `missing_safety_doc` and the `disallowed_*` lints denied; `dbg_macro` warned; `doc_markdown` and `assert_is_empty` allowed.
- `clippy.toml` allows `unwrap` and `expect` in tests only, and disallows process-wide installers (panic hook, global logger or tracing subscriber, default crypto provider) everywhere but the program's entry point.
- A lint is silenced only with `#[expect(..., reason = "...")]`, never `allow`.

### R-18 Formatting
`rustfmt.toml` sets `style_edition = "2024"`, and `cargo fmt --all --check` passes.

### R-19 Checks before a change is done
Every change passes, locally and in CI:
- `cargo nextest run --locked --workspace --all-features` (the fast suite);
- `CARGO_BUILD_WARNINGS=deny cargo clippy --workspace --all-targets --all-features`;
- `cargo fmt --all --check`;
- `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps --all-features`;
- `cargo deny check` (R-13);
- the architecture checks (R-20);
- a build without default features, if the Gateway has optional features.
Git hooks in `.githooks/` run the formatting check before a commit and the rest before a push; nextest's settings are in `.config/nextest.toml`.

### R-20 Architecture checks
A build-tool crate (named in the proposal, R-27) runs the workspace's architecture checks as ordinary tests, and one command prints the same report. At least these: every crate inherits the workspace lints; only crates on an allowlist may contain `unsafe` code, each block documented; no doctests; no Rust file over 500 lines (split into private child modules); `Debug` spelled one way (`fmt::Debug`). The ID check of R-36 is added beside them.

### R-21 Error handling
- Each library crate reports failures with its own typed errors made with `thiserror`. A third-party error is wrapped so a public error type never names another library's type. `anyhow` is used only in build scripts and tooling.
- No `unwrap`, `expect`, `panic!`, `todo!` or `exit` outside tests and the program's entry point (R-17).
- Every error a route returns uses the contract's envelope (C-11.1) and the status and code SPEC.md or the contract's table give (C-11.2).
- Messages are short, factual and self-contained, and name what is missing or wrong, with what was required and what was found. Where SPEC.md gives a message's text, that text is used word for word.

### R-22 Documentation in the code
Every public item has a doc comment. Each crate has a `README.md` (a paragraph on what it does and what it leaves to others) and, where it has rules a contributor must follow, an `AGENTS.md` of short bullet rules. The root `AGENTS.md` lists the commands of R-19. Comments explain only constraints that are not obvious; a workaround for a platform or outside bug cites the upstream issue's address.

### R-23 Test layout and style
- Unit tests sit at the bottom of the file under test in `#[cfg(test)] mod tests`, or in a sibling file named in kebab case, `<stem>-tests.rs` (split by topic as `<stem>-tests-<topic>.rs`), wired with `#[path]`. Integration tests sit in each crate's `tests/` folder.
- Pseudo-random test input comes only from a fixed seed, which a failure prints.
- A test that needs a state (a model loaded, a reply in progress) polls for it with a generous deadline that matters only when something is wrong; it never races a fixed sleep. A reply that must stay in progress is held by the fake model server until the test releases it.
- Tests that change environment variables (shared by the whole test program) run one at a time.

### R-24 The API principle
Every route follows the public standard it is modeled on, and every addition is named as an extension, documented beside the standard shape, and opt-in (C-16.1).

### R-25 Parts register themselves
Vinnie's rule, which the owner adopted (DECISIONS.md D-109): no file lists every route, page or component. Each part registers itself with a generic registry: each area of routes registers its own routes with their access rules, and each screen and component of the Settings page registers itself with the page's own registry. The registry knows nothing of any particular part. The route list, the access rules (SPEC section 3), the page's screens and their addresses (S-20.7) and the generated documents (ENHANCEMENTS section 2) are all read from the registries, so they come from one place and cannot drift apart. Adding a route, a screen or a component means adding its own file and its registration, never editing a central list.

### R-26 Releases and version
Releases have exactly the tags and files C-13.1 and C-13.2 require. Those are the files `cargo-dist` makes, so `cargo-dist` is the expected tool; the proposal (R-27) may name another only if it makes the same files. The first release's version is at least 0.3.1 (C-13.3); the exact number is decided at release.

---

## 5. Organizing the code

### R-27 A proposal before any code
Before writing code, the builder proposes how to organize it, for the owner's approval: the crates (each with a name and a paragraph on what it owns and what it leaves to others), the main modules of each, which SPEC, COMPATIBILITY and ENHANCEMENTS sections each crate covers, which crates depend on which, the fake programs and test helpers, the test-only settings of R-49, where the ID check of R-36 reads the documents from, and the new libraries of R-8 with their licenses. It is written in plain language. No code is written until the owner approves it; later changes to the organization go to the owner the same way.

### R-28 Fitting with the existing Gateway (removed)
Removed by the owner's decision of 2026-11-21 (DECISIONS.md D-101): the builder starts fresh and does not match the existing Gateway's split of the code (R-4). A later sprint may compare the two.

---

## 6. Compatibility and the Harness client

### R-29 Every contract item keeps working
Everything in COMPATIBILITY.md keeps working unchanged, as its items and "The owner's answers" say. The items the owner put on the "later" list (C-15.3 to C-15.7) are not built in the first release; their tests check what SPEC.md says the first release does instead (for example, an unknown path, S-19.39).

### R-30 A test for every contract item
Every `C-` item has at least one automated test that names it (R-35), normally following the item's "Test idea". Golden JSON for a shape may be taken from the callers' own tests (Workshop, the Harness client), since those shapes are the contract.

### R-31 The Harness client conformance suite (a must)
The Gateway has its own test set that drives the real `harness-gateway-client` crate (`GatewayChat`, `GatewayBroker`, `fetch_model_catalog`, `GatewaySearch`) against a running new Gateway, with a fake model server, a fake online provider and a fake search provider behind it. It covers C-4, C-5 and C-6, plus the errors of C-10 and C-11 those routes give, and every scenario of the crate's own mock tests that a correct Gateway can produce. The client is used as published and never patched for these tests. The client is pointed at the test Gateway explicitly (C-1.6), never through discovery.

### R-32 The Harness client, pinned
`harness-gateway-client` comes from `cppalliance/runvil-harness` pinned to an exact commit (it is not published on crates.io), as a test-only dependency or in a CI job. Moving the pin is a change of its own, made only when R-31 and R-33 both pass on the new commit.

### R-33 The Harness client's own tests, unchanged
The crate's own tests (`cargo test -p harness-gateway-client` in a `runvil-harness` checkout at the pinned commit, C-17.1) run unchanged in CI. A release needs both R-31 and this to pass.

### R-34 The launch while Workshop holds the launch lock
A test holds `gateway.json.lock` in a temporary run folder (C-3.4), starts the built executable as Workshop does (C-3.2: no arguments, no extra environment, standard streams sent to null, detached, an empty temporary home), and expects a live `gateway.json` within 30 seconds. Further tests start two Gateways at once on one temporary home and expect exactly one to serve (C-3.3, C-3.5), and kill a Gateway and check a relaunch comes back with the same profile from its saved files (C-3.8).

---

## 7. A test for every ID

### R-35 Every SPEC, COMPATIBILITY and ENHANCEMENTS ID has a named test
Every `S-`, `C-` and `E-` ID has at least one automated test that names it. The ID goes into the test function's name in lower case, with `_` for `-` and `.`, at the start (for example `s10_12_unload_waits_for_replies`, `c3_4_launch_with_workshop_lock_held`, `e1_2_stale_revision_refused`); one test may name several IDs. This holds whatever the ID's status tag, "planned, not yet built" included.

### R-36 The ID check
An architecture check (R-20) reads every ID from SPEC.md, COMPATIBILITY.md and ENHANCEMENTS.md and fails when an ID has no test naming it, or when a test names an ID that does not exist. IDs a document marks as on the "later" list are tested as R-29 says. An ID whose heading ends with "(removed)" (such as COMPATIBILITY.md C-16.3) is kept, since IDs are never reused, but the check skips it: it needs no test, is never counted as not yet built, and a test naming it fails the check as a test naming an ID that does not exist would. Until all the work of R-92 is done, the check counts only the IDs of the work built so far (the owner's decision, DECISIONS.md D-123; since D-130 the owner's roadmap, not the stages, sets the order): the builder keeps the list of IDs each finished piece of the roadmap covers in the new Gateway's repository, the check fails when one of those has no test, and it lists the other IDs without a test in its report without failing.

### R-37 Tables get a test per row
Where an entry gives a table of cases (errors and their statuses, settings, refusals), each row has its own test or its own case in a test.

### R-38 Behaviors that need other hardware
A behavior that can run for real only on other hardware, another operating system, or with a paid key is tested with fakes, and its real check is listed in QA.md under its ID (R-87).

### R-39 Bugs are fixed test first
A bug is fixed by first writing a test that fails because of it, then fixing it, with every other test still passing. Where KNOWN-ISSUES.md lists a limit the new Gateway avoids, a test shows it is avoided.

---

## 8. Test safety

The owner's rule, in the owner's words (reworded by the owner, 2026-11-15, DECISIONS.md D-10): tests "fail outright if they would touch the program's real settings or model folders", with "a check that every test passes its own temporary folders".

### R-40 Temporary folders only
Every test that writes anything uses a temporary folder made for that test alone and removed when it ends; its name comes from the test's name, the process id and a counter. Every Gateway a test starts gets its own temporary home (the stand-in for `<home>`, so its `.runvil` folder, run folder, log folder, runtime folder and models folder are inside it), its own configuration file, its own llama.cpp folder and its own Hugging Face cache.

### R-41 The safeguard
Every test build contains a safeguard, switched on for every test run without any test having to ask for it, and absent from release builds:
1. Before the Gateway creates, writes, renames or deletes anything, and before it opens, lists or reads anything under a home folder's `.runvil`, a Hugging Face cache or another app's folder, it checks that the place is inside the computer's temporary folder.
2. If it is not, the test fails outright, with a message starting `test safeguard` that names the place, and says so when the place is the user's real `~/.runvil` or real Hugging Face cache.
3. When any Gateway a test starts comes up (inside the test program, or the built executable started as a separate process), every folder and file it would use (home, run folder, configuration file, state file, models folder, llama.cpp folder, logs, runtime folder, Hugging Face cache, download folders, scan folders) is checked at once, before anything is opened, read or cleaned up. A test that forgets to give one of its own folders therefore fails at once.
4. Places are judged after `.` and `..` are worked out, in Windows' long-path (`\\?\`) form as well as the usual one, ignoring letter case on Windows, and where links lead.
5. The safeguard has tests of its own: that it is on in every test build; that a Gateway with the default folders is refused; that each real folder on its own is refused; and that a separately started executable refuses too. A check that a release build does not contain it is part of the release steps.

### R-42 Never the real things
Tests never touch:
- the user's real `~/.runvil`, including a live `gateway.json`: a test never discovers, attaches to or stops a real Gateway, and `RUNVIL_GATEWAY_URL`, `RUNVIL_GATEWAY_API_KEY`, `RUNVIL_GATEWAY_CONFIG`, `RUNVIL_PROFILE`, `HF_TOKEN` and the Hugging Face cache variables are cleared for every test;
- the real Hugging Face cache, or other apps' folders (LM Studio, Ollama, Hermes, oMLX, and the protected folders of R-55 and R-56);
- the Windows registry (Launch at Login, `InstallSTT`), the Linux autostart folder or macOS login items (C-3.10, C-3.11): tests use stand-ins, and the real entries are checked by hand (QA.md);
- the real browser, file manager or tray (stand-in programs; tray tests check the menu's layout only);
- a real `cloudflared` tunnel (S-3.21: a stand-in, never turned on);
- real `wsl.exe`, `nvidia-smi` or AMD tools (stand-ins, for example through `RUNVIL_NVIDIA_SMI`);
- the real computer's DNS servers or proxy settings (stand-ins, R-49);
- real online providers or paid keys: online providers are always fakes.

### R-43 Only the processes a test started
A test stops only the processes it started itself, by the handle or process id it got, never by program name. No test ever stops Unsloth Studio's processes or another app's model servers. Every process a test started is gone when the test ends.

### R-44 Downloads in tests
A test downloads only into its own temporary folder; the folder is deleted afterwards and checked to be gone. No test downloads more than 3 GB, or downloads at all with less than 5 GB free (the owner's numbers, confirmed for the new Gateway's tests); a larger download needs the owner's OK.

### R-45 Intermittent failures
A test that fails once and then passes is not simply run again: which test, what it printed and what else was running are recorded with the project's known problems, and it is fixed by waiting for states (R-23), not by lengthening every wait.

### R-46 The fast suite
The fast suite runs by default (R-19) and needs no graphics card, no model and no network. It uses a fake model server built in the workspace that answers `/health`, chat, completions, embeddings, rerank, tokenize, detokenize, `/props`, `/metrics` and `/slots` with canned replies; can be told to crash, hang, load slowly or hold a reply until released; and records what it received. Fake GitHub (`RUNVIL_GITHUB_API_URL`, shaped like llama.cpp's official releases), fake Hugging Face and ModelScope, fake online providers and a fake search provider stand in for the outside world. Speed readings are off in tests (`stats_interval_seconds = 0`) except in the tests of speed readings (S-21.25).

### R-47 The real suite is opt-in
Tests that use a real model server, a real model or the real network run only when their environment variables are set, and are skipped otherwise. The variables start with `RUNVIL_GATEWAY_TEST_`; at least:
- `RUNVIL_GATEWAY_TEST_LLAMA_SERVER`: a real `llama-server` from llama.cpp's official releases (R-51);
- `RUNVIL_GATEWAY_TEST_GGUF`: a real model file, and `RUNVIL_GATEWAY_TEST_MMPROJ` its projector, for picture tests;
- `RUNVIL_GATEWAY_TEST_NETWORK=1`: tests that talk to the real huggingface.co, modelscope.cn and GitHub (reading, and small downloads under R-44).
Real tests run one at a time among themselves (a nextest test group of one).

### R-48 Never both suites at once
The fast suite and the real suite are never run at the same time (owner's rule): run the fast suite, wait for it to finish, then run the real suite. Together they load the owner's 16 GB laptop enough to make timing-sensitive steps fail. The root `AGENTS.md` says so.

### R-49 Test-only settings
Settings that exist only for tests are environment variables starting `RUNVIL_GATEWAY_TEST_`. They take effect only in test builds; a release build ignores them, so none can weaken a check for users. The proposal (R-27) lists them; they include at least:
- the home folder, the temporary folder and the variables of other apps and caches (`OLLAMA_MODELS`, `HERMES_HOME`, `LOCALAPPDATA`, `HF_HOME`, `HF_HUB_CACHE` and the like), so the Gateway under test never reads the real ones;
- a shorter minimum idle time than S-10.15's 60 seconds, without changing the rule for users;
- the Xet stall time, `RUNVIL_GATEWAY_TEST_XET_STALL_SECONDS` (S-18.11);
- one loopback address standing in for a public host, and a shorter probe time, for picture links (S-14.13, S-14.15);
- stand-in proxy settings and name look-ups (S-14.17), and a stand-in DNS server list (S-17.2);
- stand-in programs for the file manager (S-19.32), the browser, `cloudflared`, the autostart entries and `wsl.exe`.

### R-50 The owner's own setup
The builder never restarts, stops or reconfigures the owner's running Gateway, the existing Runvil Gateway or any other installed program, and never changes the owner's settings or files, without the owner's OK.

---

## 9. llama.cpp and other downloads

### R-51 llama.cpp only from its official releases
llama.cpp builds come only from llama.cpp's official releases at https://github.com/ggml-org/llama.cpp (the `b<number>` build releases, SPEC section 13). Never Unsloth's builds or fork, and never any other fork's, app's or third party's builds, including another app's installed copy and the existing Gateway's own `cuda-blackwell` build (the owner's decision). The model server program is looked for only where S-13.1 says, and never inside a protected folder (R-55, R-56), even when `PATH` names one.

### R-52 Every download checked against its published checksum
Every file the Gateway downloads is checked against the checksum its publisher publishes before it is installed or used: llama.cpp files against the SHA-256 `digest` GitHub publishes for each release file; model files against the SHA-256 Hugging Face or ModelScope publishes, where given (SPEC section 18); `https` links against their `sha256` pin (S-18.37); `cloudflared` against Cloudflare's published checksum. A llama.cpp file without a published checksum is not installed. A mismatch removes the downloaded file and fails with the reason. Adding any download whose source publishes no checksum needs the owner's OK.

### R-53 Programs only from their makers
Programs the Gateway downloads and runs come only from their makers' official releases, over HTTPS: llama.cpp from `ggml-org`, `cloudflared` from Cloudflare's official releases, the engines from the sources SPEC section 22 names. The one exception is the speech runtime: whisper.cpp release b4938 from the builds on the Runvil project's own release page (`cppalliance/runvil-gateway`, tag `whisper-lib-b4938`), so live transcription works as it does today (SPEC S-23.4, DECISIONS.md D-87); its files are checked against the SHA-256 GitHub publishes for them (R-52). They are fetched by their addresses only; nothing else of that repository is read, apart from the transcription files of R-95 (R-4).

### R-54 Tests of installs
The fast suite tests installs against the fake GitHub of R-46. One real test (R-47) installs llama.cpp from the official releases into a temporary folder, never into the owner's folders or `~/.runvil`.

---

## 10. Protected folders and processes

### R-55 Other apps' private folders: never read, listed, searched or written
The Gateway never reads, lists, searches, opens, creates or writes anything inside another app's private folder, and never follows a setting, environment variable, `PATH` folder, link or "is it installed" check into one. The list SPEC.md's S-2.19 refers to (letter case ignored, a path refused when any of its parts has the name):
- `.unsloth`: Unsloth Studio's private folder (`~/.unsloth`), including the llama.cpp builds and settings inside it.

### R-56 Another app's link folder
Walks through folders (S-19) never enter `.studio_links`, Unsloth Studio's folder of model links, nor the Gateway's own folder of links to Ollama's files (SPEC.md S-19.12). Together with R-55, these are the protected folders.

### R-57 No computer-wide searches
The Gateway searches only folders the owner configured and the app folders SPEC section 19 names; it never walks a whole drive or the whole home folder.

### R-58 Deleting
The Gateway deletes only inside its own models folder and its own working folders (S-19.26), plus, by Remove from disk, the versions it downloaded itself into folders the owner chose (each version's own files and download record, the owner's decision, S-19.24). It never deletes from the Hugging Face cache, other apps' folders (LM Studio, Ollama, Hermes, oMLX), scan folders, or anything else in folders the owner chose for downloads. "Clear" empties only the Gateway's own caches, never another program's (S-19.34, the owner's decision).

### R-59 Stopping processes
The Gateway stops only processes it started itself, known from its own record of them (S-1.14) and matched by that record, never by program name. It never stops Unsloth Studio's processes or another app's model servers.

### R-60 The owner's existing installs
Nothing touches the owner's existing installs (the owner's decision): an existing llama.cpp install is never replaced, updated or deleted except by an update, switch or install the owner starts (S-13.20). The automatic first install (S-13.41) runs only into an empty folder, so it never replaces anything.

### R-61 The builder follows the same rules
While building and testing, the builder never reads, lists or searches `~/.unsloth`, never searches the whole computer or the home folder, never deletes from the Hugging Face cache, and never stops a process it did not start.

---

## 11. Data the spec cannot carry

These values carry another program's name, so SPEC.md leaves them out and points here (the owner's decision: the repos of the organisation named after that program, R-63 to R-67, stay here and do not move into SPEC.md). Each is still marked in SPEC.md as **Flag: only source is Studio (for the later legal check)** where it says so.

### R-62 The corrected Gemma 4 chat templates (S-6.20)
- **The GGUF publisher.** The repositories that get a corrected template are `unsloth/gemma-4-<anything>-GGUF` (letter case ignored; a repository written without `org/` counts as `unsloth`'s).
- **Where the templates come from.** The owner's decision: the builder writes the two corrected templates (one for `gemma-4-E2B-it` and `gemma-4-E4B-it` and their `-qat` and `-qat-mobile` forms, one for every other Gemma 4 model) starting from Google's own Gemma 4 chat template in Google's Gemma 4 repositories on Hugging Face (for example https://huggingface.co/google/gemma-4-E4B-it and https://huggingface.co/google/gemma-4-31B-it), including fixes Google's repositories publish (such as the `preserve_thinking` switch proposed in discussion #118 of `google/gemma-4-31B-it`), so that they meet S-6.20 and S-6.14: thinking can be switched on and off, and earlier thinking is handled.
- **Not from:** Unsloth's templates, the earlier proof of concept, or the existing Gateway's Gemma 4 templates (R-15; their header says they were vendored for Unsloth Studio).
- The source template's license (the model repository's) must meet R-10, or the owner agrees first (R-11). Tests render both templates and check the S-6.20 behaviors.

### R-63 The default embedding model (S-15.36)
Its Hugging Face name is `unsloth/bge-small-en-v1.5`, and it is downloaded from the GGUF repository `unsloth/bge-small-en-v1.5-GGUF` (the F16 file). The maker's model is `BAAI/bge-small-en-v1.5` (https://huggingface.co/BAAI/bge-small-en-v1.5); the maker publishes no GGUF.

### R-64 The training-run folder names (S-15.13)
The fixed prefix is `unsloth` and the organisation is `unsloth`: a folder named `unsloth_<model>_<digits>` reads as `unsloth/<model>`.

### R-65 The MLX adapter keys (S-15.12)
The per-module rank and scale keys an MLX fine-tuning export writes are `unsloth_mlx_lora_module_ranks` and `unsloth_mlx_lora_module_scales`.

### R-66 The two ModelScope name-table entries (S-17.3)
`unslothai/Qwen3-ASR-0.6B-GGUF` → `ggml-org/Qwen3-ASR-0.6B-GGUF`, and `unslothai/Qwen3-ASR-1.7B-GGUF` → `ggml-org/Qwen3-ASR-1.7B-GGUF`.

### R-67 The hidden repositories (S-19.5)
Besides those SPEC.md lists, these are hidden (compared whole, ignoring letter case): `unsloth/bge-small-en-v1.5`, `unsloth/bge-small-en-v1.5-GGUF`, `unsloth/whisper-tiny`, `unsloth/whisper-base`, `unsloth/whisper-small`, `unsloth/whisper-large-v3-turbo`, `unsloth/whisper-large-v3`, `unslothai/whisper-tiny-GGUF`, `unslothai/whisper-base-GGUF`, `unslothai/whisper-small-GGUF`, `unslothai/whisper-large-v3-turbo-GGUF`, `unslothai/whisper-large-v3-GGUF`, `unslothai/Qwen3-ASR-0.6B-GGUF`, `unslothai/Qwen3-ASR-1.7B-GGUF`.

### R-68 The protected folder names (S-2.19, S-19)
`.unsloth` (R-55) and `.studio_links` (R-56).

### R-69 The cloud model sheet's schema (C-14.1, C-14.2)
The Gateway's copy of the sheet's types produces a schema file whose `$defs` equal those `runvil-cloud-providers` derives from its own types for schema version 1 (C-14.2), generated from the types and checked by a test. Where the file lives, and so where `runvil-cloud-providers`' pin points, is decided at release (owner's answer 10). Sheet tests use saved copies and fakes; nothing is downloaded from the real sheet in the fast suite.

---

## 12. The Settings page

### R-70 Built from the owner's design
The Settings page at `/config/` starts from the owner's original design, https://gist.github.com/cprevatte/f57166942926204739650e1d0d6c20c8, adjusted only as SPEC section 20 says (panel mode and the bridge, C-8.1 to C-8.4; data from the Gateway's `/admin/` routes). No other page is copied: not the existing Gateway's settings page, not Unsloth Studio's.

### R-71 Everything served by the Gateway
All the page's scripts, styles, fonts and pictures of its own are files the Gateway serves; the page loads nothing from other sites (S-3.13). Scripts are in files only, never inline (S-20.1).

### R-72 Tested in a real browser engine
Every S-20 behavior has a test that runs the page in a real browser engine, in both modes: opened in a browser, and inside a stand-in for Workshop's panel (a parent window speaking the bridge, C-8.2).

### R-91 The front end is written in TypeScript
The owner's decision, in the owner's words (D-99): "My front end needs to be in TypeScript." Every script of the Settings page, and of any other web page the Gateway serves, is written in TypeScript. The browser gets the compiled JavaScript files, which the Gateway serves itself (R-71). The TypeScript type check runs in CI and must pass with no errors.

### R-73 The design's security fixes
The owner's design is a mock-up; served as it is, parts of it would be unsafe. R-74 to R-85 list the fixes. Each has a test.

### R-74 No outside sites from the page
The design talks to Hugging Face straight from the browser (search, model pages, raw model cards, publisher pictures). Searches, model pages and cards go through the Gateway's routes instead (S-17.13, S-17.14, S-17.17); the page's policy allows connections only to its own address (S-3.13), and in Workshop's panel the page makes no request but the bridge (C-8.2).

### R-75 Model cards cleaned safely
The design shows model cards as raw HTML through a cleaner that parses into a live element (so a picture's error handler can run before cleaning), misses several tags, removes only `javascript:` links, keeps `style`, and puts Markdown link addresses in unescaped. Cards are parsed in an inert document; only allow-listed tags and attributes stay; links stay only for `http(s):` addresses of other sites, anchors within the card and `mailto:`, and a link back to the Gateway itself (its paths, its own address, or one of the page's `#/...` screen addresses) is shown as plain text (S-3.14, D-113); every `on…`, `style` and `data-` attribute is dropped (S-3.14).

### R-76 Outside text shown as text
Repo names, owners, tags, provider and model names, descriptions and error texts are joined into the design's HTML unescaped. All of it is shown as text, never as HTML (S-20.29).

### R-77 No values in script
The design writes quant names, repo ids, provider keys and model ids into inline `onclick` handlers. No value ever goes into script.

### R-78 No inline script
The design has one large inline script and about 55 inline event handlers. All script is in the page's script files, with handlers attached from code (S-20.1, S-3.13).

### R-79 Security headers
The design as a file has no Content-Security-Policy, framing protection, `nosniff`, referrer or permissions policy, or `no-store`. The page is served with S-3.13's headers.

### R-80 Keys
A provider key typed into the page goes only into the body of the call that stages it; the field is cleared afterwards; the key is never kept in browser storage (local or session storage, IndexedDB, cookies set by script), never put in an address, and never shown back. The Gateway's own key is never in the page at all (S-3.3, S-20.29).

### R-81 Pasted links checked
A repo taken from a pasted link is sent only as an owner/name pair of path-safe parts, each part encoded (S-17.14).

### R-82 No browser dialogs or editable hardware numbers
The design's hardware figures open `prompt` boxes that change the numbers the fit badges use. Hardware numbers come only from the Gateway (S-20.8), and confirmations are the page's own (Workshop's frame blocks browser dialogs, S-20.6).

### R-83 Pictures from other sites
Publisher pictures and pictures inside model cards load from other https sites, which tells those sites the computer's address and what is browsed. Allowed by S-3.13 and S-20.29 (the owner's decision: kept as the design has them). An option to show only the page's own marks and turn card pictures into links is on the "later" list, not built.

### R-84 No embedded data
The design ships sample providers, models, profiles, hardware and folder values (including a sample user folder). They are removed; everything shown comes from the Gateway (S-20.7, S-20.19).

### R-85 Wording that promises too much
The design's "Keys are stored by the gateway and never exposed to any other process" and Profiles' "Switch profiles to change which models are live without restarting the gateway" are not true of the Gateway. The page uses SPEC section 20's wording, as the owner decided ("never shown again"; a switch takes effect at the next start, C-7.3, S-10.26).

---

## 13. The owner's test laptop and QA

### R-86 The owner's laptop
The owner's test laptop: Windows 11, Intel Core Ultra with Intel Arc 140V graphics (Vulkan; no NVIDIA or AMD card), 16 GB RAM, an Intel NPU, WSL not installed. The fast suite and the real suite both run on it; the real suite uses llama.cpp's official Vulkan build and a model that fits in 16 GB.

### R-87 What cannot be tested there goes to QA.md
Anything that cannot be tried for real on that laptop (CUDA, ROCm, Metal and several cards; Linux and macOS process handling; the other engines of SPEC section 22; paid online services; a real Cloudflare tunnel; the real registry, autostart and login items; browsers other than the one tested) is tested with fakes and listed in QA.md under its ID, with what a tester needs and the steps to follow.

---

## 14. Changing the spec

### R-88 One decision at a time
Once written, the spec documents are changed one decision at a time, never rewritten wholesale (the owner's reviewer handoff: "rewrites blur it"). Each change carries one decision the owner made, logs the owner's words in DECISIONS.md, and edits only the entries that decision touches.

### R-89 IDs stay put
A change never renumbers or reuses an ID. A new behavior gets the next free number in its section; a behavior that is dropped keeps its ID, marked as removed, with the reason.

### R-90 The code never rewrites the spec
When the code and a spec document disagree, the builder says so and asks the owner which is right; the builder never edits a spec document to match the code on its own.

---

## 15. The order of work

### R-92 The build order
The owner's decisions (DECISIONS.md D-100, D-130). The stages below are a guide, not a rule. **The owner's roadmap decides the order of work**: `ROADMAP-ORDER.md` in the new Gateway's repository. It may pull items forward from a later stage, leave parts of an earlier stage for later (for example, building for one operating system first and the others late), and split a stage's work into groups of its own. Where the roadmap and this table differ, the roadmap wins, and the builder needs no change to this document to follow it. The roadmap, not this table, records where the work stands.

| Stage | What it covers |
|---|---|
| 1 | A small first version: Workshop connects to the new Gateway, downloads a small public model from Hugging Face, and chats with it (done) |
| 2 | The Local page (S-20.9 to S-20.13, S-20.15 to S-20.18): browse, search and download models with progress, cancel and resume, load and unload, remove from disk, and model descriptions (the Hugging Face model card on the Discover screen, S-20.16) (done) |
| 3 | The drop-in basics: everything in COMPATIBILITY.md that a later stage does not name; and following the newest llama.cpp release again (SPEC S-13.4), in place of the one tested release pinned in stages 1 and 2 (D-110) |
| 4 | Secrets, online providers, the Remote page, web search, embeddings and rerank |
| 5 | Dictation |
| 6 | Everything else, and ENHANCEMENTS.md |

A stage that comes later is not a lower priority in the sense of R-2: once built, everything in COMPATIBILITY.md wins as R-2 says. ENHANCEMENTS.md, mostly built last, changes some `S-` behaviors (R-2); behaviors built earlier are changed then, with their tests, and the owner has agreed to that. An ENHANCEMENTS.md item the roadmap pulls forward is built as ENHANCEMENTS.md describes it, with the `S-` behaviors it changes. Every behavior's status tag in SPEC.md and ENHANCEMENTS.md says how far earlier work got, not where the new Gateway stands.

**Required now, in every stage, whatever stage their area belongs to** (the owner's decision, DECISIONS.md D-108): blocking cross-site requests (SPEC S-3.18); saving settings files safely (S-2.33); and the time limits on requests and on calls to other servers, among them a reply that never starts ending after 20 minutes, with reading a long prompt counted as not started so it is never cut short (S-8.5, S-8.3), and a reply that stalls mid-answer ending after 2 minutes (S-8.6); the connect and read limits each call to another server has in its own section.
