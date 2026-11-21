# Enhancements

This file describes Vinnie's enhancements to the new Gateway, from his assessment in `runvil-design`'s research notes (2026-11-09, sections 5 and 6, above all the three layers of section 6.4), as behavior seen from outside: routes, fields, settings, files and messages. It builds on [SPEC.md](SPEC.md), which describes everything else the Gateway does, and must keep every connection in [COMPATIBILITY.md](COMPATIBILITY.md) working unchanged; where this file and the contract ever disagree, the contract wins, and where this file and SPEC.md disagree, this file describes the change and names the `S-` item it changes.

The three layers, built in this order:
1. **A complete admin API** (section 1): every setting and model entry that SPEC.md's settings and model sections manage can be read and changed through its own route under `/admin/`, with dry runs, revision checks so two editors cannot overwrite each other, structured errors, write-only secrets, scoped API keys, a change log, a capabilities route, and export and import.
2. **Docs generated from the code** (section 2): an OpenAPI document and a configuration schema made from the same definitions as the routes, so they cannot drift, and a docs page.
3. **Agent tools** (section 3): a small set of MCP tools that let an AI agent prepare configuration changes, which only take effect after the owner confirms them.

## How to read this file

- **Every item here is planned, not yet built.** Nothing in this file was built by the earlier proof of concept.
- Each item has an ID `E-<section>.<n>`, for example `E-1.4`, and says what it does, its inputs, its outputs, its errors, and which `S-` and `C-` items it builds on. IDs are never reused.
- Settings changes stay what SPEC.md section 2 makes them: **staged, reviewed, then applied** (S-2.7 to S-2.10). Every write in section 1 only stages; the one apply route (S-2.9) is the only thing that changes the running configuration. Loading and unloading models, downloads, profile switching and named keys stay instant, as SPEC.md describes them (S-10, S-18, C-7.3, S-3.16).
- Names follow SPEC.md's style: management routes under `/admin/` in lower-case kebab-case, collections as plural nouns, one item by a path id where ids are simple and by a query parameter where a name can hold `/` or `:`; JSON fields and error codes in snake_case; error types from the contract's four (C-11.1).
- "Configuration write" means any route that stages, applies or reverts a settings edit: `PUT /admin/config` (S-2.7), `POST /admin/config-apply` (S-2.9), `POST /admin/config-revert` (S-2.10), the endpoint routes (S-16.27, S-16.28, S-16.36), the Hugging Face token route's `PUT` and `DELETE` (S-17.8), and every write route in section 1.
- Workshop's Settings panel reaches the Gateway through the bridge and Workshop's proxy, which carry only a method, a path (with its query) and a body, and hand back only a status, a body and its content type (C-8.2, C-8.4). So everything this file lets a caller send in a header can also be sent in the path's query, and everything it returns in a header is also in the body.

---

## 1. The complete admin API

### E-1.1 The configuration's revision

**What it does.** The configuration has one revision: a short text that changes every time the configuration, applied or staged, changes. It changes when a configuration write stages something, when a revert deletes a staged edit, when an apply succeeds, when the Gateway notices that `gateway.toml` was changed by hand (it looks whenever a configuration route runs), and at every start. It does not change for loads, unloads, downloads, profile switches (C-7.3, which write `gateway.state.toml`, not the configuration) or named keys. Callers compare revisions for equality only.
**Inputs.** None.
**Outputs.** The revision is up to 64 letters, digits and `-`. Every route that reads configuration answers with the header `ETag: "<revision>"` and, except `GET /admin/profiles` (whose body is the contract's, C-7.1), a top-level `revision` field in its JSON body: `GET /admin/config` (S-2.6), `GET /admin/config-pending` and `GET /admin/config-dirty` (S-2.8), `GET /admin/endpoints` (S-16.26), `GET /admin/hf/token` (S-17.8), and the read routes of E-1.7 to E-1.14. Every successful configuration write answers with the new `revision` in its body.
**Errors.** None of its own.
**Builds on.** S-2.1, S-2.6, S-2.8, S-2.9, S-2.10, C-7.1, C-7.3, C-8.2, C-8.4.

### E-1.2 Revision checks on configuration writes

**What it does.** Every configuration write must say which revision it was made against, so the Settings page, a program and an agent can never silently overwrite each other's edits. The write goes ahead only when that revision is the current one. Dry runs (E-1.4) need no revision but are checked when they carry one. The one configuration write that needs none is the revert, `POST /admin/config-revert` (S-2.10), as today (E-1.16): it only throws away what is staged, and is checked when it carries one. Writes that are not configuration writes need none: loads and unloads, downloads, `POST /admin/switch-profile` (C-7.3, which Workshop calls as it does today), the queue and reply cancels, and the named-key routes.
**Inputs.** The header `If-Match: "<revision>"` (the quotes may be left out), or the query parameter `?revision=<revision>` (for Workshop's panel, which cannot send headers). When both are sent they must agree. `If-Match: *` counts as no revision.
**Outputs.** The write's own answer, with the new `revision`.
**Errors.** In the error envelope (C-11.1), with nothing staged, applied or reverted:
- no revision: 428, type `invalid_request_error`, code `config_revision_required`, `Send the revision you read: If-Match: "<revision>" or ?revision=<revision>.`;
- a revision that is not the current one: 412, type `invalid_request_error`, code `config_revision_stale`, `The settings changed since you read them (now at revision <revision>): read them again and redo the change.`, with the current revision also in `error.revision`;
- `If-Match` and `?revision=` disagree: 400 `malformed_request`.
**Builds on.** S-2.7, S-2.9, S-2.10, S-16.27, S-16.28, S-16.36, S-17.8, C-7.3, C-11.1, E-1.1.

### E-1.3 Hand edits are never overwritten by an apply

**What it does.** A staged edit is a whole configuration (S-2.7), so applying one made before a hand edit of `gateway.toml` would undo the hand edit. The Gateway remembers which content of `gateway.toml` each staged edit was made against; when the file has changed on disk since, the review says so and the apply is refused until the edit is staged again (each staging write rebuilds it on top of the file as it is now) or reverted.
**Inputs.** `gateway.toml` on disk; the staged edit.
**Outputs.** `GET /admin/config-pending` adds `file_changed_since_staged` (true or false).
**Errors.** `POST /admin/config-apply` while `file_changed_since_staged` is true: 409, type `invalid_request_error`, code `config_file_changed`, `gateway.toml was changed by hand after these changes were staged: stage them again or revert them.`; nothing is written.
**Builds on.** S-2.1, S-2.7, S-2.8, S-2.9.

### E-1.4 Dry run on every staging write

**What it does.** Every configuration write that stages (all but apply and revert) can be tried without staging anything: it runs every check a real write runs (S-2.4, S-2.5 and the route's own) and answers what the staged edit would then be. Nothing is written, the revision does not move, and nothing is logged (E-1.19).
**Inputs.** The query parameter `?dry_run=true` on the write.
**Outputs.** 200 `{"dry_run": true, "revision", "changes", "restart_required"}`: `revision` is the current one; `changes` and `restart_required` are what `GET /admin/config-pending` would answer after this write (E-1.15), rows for secrets showing only `"***"` or null.
**Errors.** The same refusals as the real write (with the same statuses, codes and structured list, E-1.5), except that no revision is needed (E-1.2).
**Builds on.** S-2.4, S-2.5, S-2.7, S-2.8, E-1.2, E-1.5, E-1.15.

### E-1.5 Structured errors

**What it does.** Refusals from the admin routes list every problem found, each pointing at the field it is about and saying how to fix it, inside the contract's error envelope so every reader of `error.message` keeps working. The serving routes keep their own standard error shapes (C-4.3, C-16.1).
**Inputs.** A refused request to an `/admin/` route.
**Outputs.** The envelope `{"error": {"message", "type", "code"}}` (C-11.1), with `Content-Type: application/json`, plus `error.errors`: a list with one object per problem, `{"pointer", "message", "hint"}`. `pointer` is a JSON Pointer (RFC 6901) into the request body as sent (`/config/local/max_loaded_models` for `PUT /admin/config`, `/context` for a model entry), or `""` when the problem is about the request as a whole; `message` is that problem's own message as SPEC.md gives it; `hint` is one sentence on how to fix it, or null. `error.message` stays the joined message SPEC.md gives (S-2.4). This applies to 400 `malformed_request` and 422 `config_write_rejected` answers and to the other 4xx answers of section 1.
**Errors.** None of its own.
**Builds on.** S-2.4, S-2.5, S-2.7, C-4.3, C-11.1, C-16.1.

### E-1.6 Rules shared by the resource routes

**What it does.** Sections E-1.7 to E-1.14 give each part of the configuration its own routes. They all work the same way:
- **Reads show what the configuration will be.** An item is shown as it will be once the staged edit is applied (as it is now, when nothing is staged), with `pending` saying how it differs from what is running: `added`, `changed`, `removed` or null. A removed item is still listed, with `pending: "removed"`. Reading one item also gives `running`: the item as in effect now, or null.
- **Writes only stage.** `POST` creates an item, `PUT` replaces one whole, `PATCH` changes some of its fields, `DELETE` removes it. Each makes its change on top of the staged edit when there is one, else on `gateway.toml`, and stages the result exactly as `PUT /admin/config` does (S-2.7: every check of S-2.4 and S-2.5, the hand-edit-only rule of S-2.11, the files written). Nothing takes effect until the apply (S-2.9). Every write needs the revision (E-1.2) and takes `?dry_run=true` (E-1.4).
- **`PATCH` is JSON Merge Patch** (RFC 7396): a field left out is unchanged, a field set to null is removed (returning to its default), objects merge. The body is read as a merge patch whether its `Content-Type` is `application/merge-patch+json`, `application/json` or absent.
- **Secret fields are write-only.** In every answer a secret field is `{"status", "hint"}` as S-2.12 says, never a value. In a write it takes S-2.7's forms: `"***"` keeps the current key, `"${NAME}"` writes a reference, other text is a new key held encrypted (S-2.13), null removes it.
- **Writes answer** 200 (201 for `POST`) `{"staged": [<paths of the staged files written>], "revision", "<item>": <the item as staged>}`; a `DELETE` answers the item's name and anything removed with it.
- **Removing an entry never deletes files.** Files are removed only by Remove from disk (S-19.24).
**Inputs.** As each route says.
**Outputs.** As above.
**Errors.** As S-2.7 (400 `malformed_request`, 422 `config_write_rejected`, 500 `config_write_error`), with the structured list (E-1.5); E-1.2's 412 and 428. Access: this computer only (S-3.4), with a key whose scope allows it (E-1.18) or the sign-in cookie (S-3.3).
**Builds on.** S-2.4, S-2.5, S-2.7, S-2.9, S-2.11, S-2.12, S-2.13, S-3.3, S-3.4, S-19.24, E-1.2, E-1.4, E-1.5, E-1.18.

### E-1.7 Settings sections: `/admin/settings/{section}`

**What it does.** Reads and changes one settings section of `gateway.toml`. `{section}` is one of `server`, `timeouts`, `local`, `downloads`, `hf`, `ui`, `stt` and `tools.web_search` (S-2.21 to S-2.27, S-2.31, S-23.2, S-23.8). In a `PUT`, keys left out are removed (they return to their defaults), except the hand-edit-only settings of S-2.11, which keep their value on disk; changing one of those is refused as S-2.7 says. Scan folders are the `scan_dirs` key of `local` (S-2.23).
**Inputs.** `GET /admin/settings/{section}`; `PUT /admin/settings/{section}` with `{"<key>": <value>, ...}`; `PATCH /admin/settings/{section}` with a merge patch of the same.
**Outputs.** `GET`: 200 `{"revision", "section", "settings": {"<key>": {...}}}`, each key's entry as in `GET /admin/config`'s `settings` (S-2.6: `value`, `default`, `source`, `applies`, `changeable`, and for secrets `status` and `hint`), plus `staged` (the staged value) when a staged edit changes it. Writes: as E-1.6, with `"section"`.
**Errors.** An unknown section: 404, type `invalid_request_error`, code `settings_section_not_found`, listing the sections. Others as E-1.6.
**Builds on.** S-2.6, S-2.7, S-2.11, S-2.21 to S-2.31, E-1.6.

### E-1.8 Local model entries: `/admin/local-models`

**What it does.** Reads and changes `[[local_model]]` entries: each model's source, load settings, sampling defaults and companions (S-2.26, S-11, S-6, S-14, S-15). Models found on disk without an entry are listed by `GET /admin/library` (S-9.7), not here; creating an entry for one follows S-2.7's rule (its listed `name` and `source`, and `context = 32768`, `cache_type_k = "q8_0"` and `cache_type_v = "q8_0"` unless they are given). Removing an entry also removes its name from every profile's `models` and every alias pointing at it, so the result stays valid (S-2.5, S-9.12); a loaded model whose entry is removed is unloaded once it is answering nothing, at apply (S-10.27). It never deletes the model's files.
**Inputs.** `GET /admin/local-models`; `POST /admin/local-models` with an entry (its `name` included); `GET`, `PUT`, `PATCH` and `DELETE /admin/local-models?name=<name>`.
**Outputs.** List: 200 `{"revision", "local_models": [<entry with "pending">]}` in file order. One: 200 `{"revision", "local_model", "running"}`. Writes: as E-1.6; `DELETE` answers `{"staged", "revision", "removed": {"local_model": "<name>", "profiles": [<names changed>], "aliases": [<names removed>]}}`.
**Errors.** `POST` with a name already used by any model entry: 409, type `invalid_request_error`, code `local_model_exists`. A `name` that matches no entry: 404, type `invalid_request_error`, code `local_model_not_found`. Others as E-1.6, with the checks of S-11, S-6 and S-15.
**Builds on.** S-2.5, S-2.7, S-2.26, S-6, S-9.7, S-9.12, S-10.27, S-11, S-14, S-15, E-1.6.

### E-1.9 Online model entries: `/admin/models`

**What it does.** Reads and changes `[[model]]` entries, the online models (S-16.2), with every key of S-16.2. Removing one also removes every alias pointing at it, as disconnecting does (S-16.28). Connecting a provider and adding its models from the cloud model sheet stays `POST /admin/endpoints/{id}` (S-16.27).
**Inputs.** `GET /admin/models`; `POST /admin/models` with an entry; `GET`, `PUT`, `PATCH` and `DELETE /admin/models?name=<name>`.
**Outputs.** List: 200 `{"revision", "models": [<entry with "pending">]}`. One: 200 `{"revision", "model", "running"}`. Writes: as E-1.6; `DELETE` answers `{"staged", "revision", "removed": {"model": "<name>", "aliases": [<names>]}}`.
**Errors.** A name already used: 409 `model_entry_exists`. No such entry: 404 `model_entry_not_found` (both type `invalid_request_error`; `model_not_found` stays the serving routes' code, C-11.3). Others as E-1.6, with S-16.2's checks.
**Builds on.** S-9.12, S-16.2, S-16.27, S-16.28, E-1.6.

### E-1.10 Connections: more of `/admin/endpoints`

**What it does.** Completes the endpoint routes SPEC.md already has (list, connect or add models, change in place, disconnect: S-16.26 to S-16.28, S-16.36) with reading one connection and changing some of its fields. All of them, old and new, follow E-1.2 and E-1.4 and answer with the revision. The key stays write-only (S-2.12). A change of `base_url` clears the connection's key unless the same write carries new key text, as S-2.7 says, so the key must be entered again.
**Inputs.** `GET /admin/endpoints/{id}`; `PATCH /admin/endpoints/{id}` with a merge patch of the `[[endpoint]]` keys of S-16.1 (`api_key` in S-2.7's forms).
**Outputs.** `GET`: 200 `{"revision", "endpoint", "running"}`, where `endpoint` has the fields of S-16.26's list rows plus `headers` and `pending`. `PATCH`: as E-1.6.
**Errors.** No such endpoint: 404 `endpoint_not_found` (S-16.28). Others as S-16.27 and E-1.6.
**Builds on.** S-2.12, S-16.1, S-16.26 to S-16.28, S-16.36, E-1.2, E-1.4, E-1.6.

### E-1.11 Aliases: `/admin/aliases`

**What it does.** Reads and changes `[[alias]]` entries (S-9.12), each with `name` and `model`.
**Inputs.** `GET /admin/aliases`; `POST /admin/aliases` with `{"name", "model"}`; `GET`, `PUT`, `PATCH` and `DELETE /admin/aliases/{name}`.
**Outputs.** List: 200 `{"revision", "aliases": [<entry with "pending">]}`. One: 200 `{"revision", "alias", "running"}`. Writes: as E-1.6.
**Errors.** A name already used: 409 `alias_exists`. No such alias: 404 `alias_not_found` (both type `invalid_request_error`). Others as E-1.6, with S-9.12's checks.
**Builds on.** S-9.12, E-1.6.

### E-1.12 Profiles: `/admin/profiles/{name}`

**What it does.** Reads and changes `[[profile]]` entries: each profile's `name` and the local and speech models it loads at start-up (C-7, S-2.5). `GET /admin/profiles` stays exactly the contract's (C-7.1): `{"profiles": [<names>]}`, with the revision only in its `ETag`. Choosing which profile starts stays `POST /admin/switch-profile` (C-7.3), unchanged and instant. Changes to the running profile take effect at the next start (S-2.9). Removing the saved profile leaves `gateway.state.toml` alone; the next start then boots with no profile, as C-12.2 says.
**Inputs.** `POST /admin/profiles` with `{"name", "models": [<names>]}`; `GET`, `PUT`, `PATCH` and `DELETE /admin/profiles/{name}`.
**Outputs.** One: 200 `{"revision", "profile", "running"}`. Writes: as E-1.6.
**Errors.** A name already used: 409, type `invalid_request_error`, code `profile_exists`. No such profile: 404 `profile_not_found` (C-11.2). Others as E-1.6, with S-2.4's and S-2.5's profile checks.
**Builds on.** C-7.1, C-7.3, C-12.2, S-2.4, S-2.5, S-2.9, S-10.26, E-1.6.

### E-1.13 Live transcription models: `/admin/stt-models`

**What it does.** Reads and changes `[[stt_model]]` entries (live transcription, C-9, S-2.27, S-23.3); the `[stt]` section itself is `/admin/settings/stt` (E-1.7). Changes take effect at the next start (S-2.9). Removing an entry also removes it from every profile's `models`.
**Inputs.** `GET /admin/stt-models`; `POST /admin/stt-models` with an entry; `GET`, `PUT`, `PATCH` and `DELETE /admin/stt-models?name=<name>`.
**Outputs.** List: 200 `{"revision", "stt_models": [...]}`. One: 200 `{"revision", "stt_model", "running"}`. Writes: as E-1.6; `DELETE` answers the profiles changed.
**Errors.** 409 `stt_model_exists`; 404 `stt_model_not_found` (both type `invalid_request_error`). Others as E-1.6.
**Builds on.** C-9, S-2.9, S-2.27, E-1.6, E-1.7.

### E-1.14 Write-only secrets: `/admin/secrets`

**What it does.** One place to see every secret setting's state and to set or clear any of them, without any route ever giving a value back (S-2.12). The secrets are `server.api_key` (shown, never changeable here, S-2.11), `endpoint.<id>.api_key` for each connection, `tools.web_search.api_key` and `hf.token`. Setting or clearing one stages the change like any setting (S-2.7) and keys entered here are stored encrypted when applied (S-2.13). The routes that already stage single secrets keep working and act on the same staged change: `/admin/hf/token` (S-17.8), and an endpoint's `api_key` through `/admin/endpoints/{id}` (S-16.27). `.env` stays read only (S-2.3).
**Inputs.** `GET /admin/secrets`; `PUT /admin/secrets/{name}` with `{"value": "<new key>"}` or `{"variable": "<NAME>"}` (written to the file as `${NAME}`); `DELETE /admin/secrets/{name}`.
**Outputs.** `GET`: 200 `{"revision", "secrets": [{"name", "status", "hint", "variable", "used_by", "changeable", "pending"}]}`: `status` and `hint` as S-2.12 (as they will be after the staged edit); `variable` is the environment variable a `${NAME}` reference names, or null; `used_by` the models or feature that use it. Writes: as E-1.6, with the secret's entry.
**Errors.** An unknown name, or a connection that does not exist: 404, type `invalid_request_error`, code `secret_not_found`. `server.api_key`: 422 `config_write_rejected` (S-2.11). A value that is empty or holds a line break, or `hf.token` beyond S-17.8's limits: 400 `malformed_request`. A key whose scope cannot send keys: E-1.18. Others as E-1.6.
**Builds on.** S-2.3, S-2.7, S-2.11 to S-2.14, S-16.27, S-17.8, E-1.6, E-1.18.

### E-1.15 The change set: what is staged, field by field, and by whom

**What it does.** The staged edit is the change set that every write in this section adds to and the owner reviews. Changes staged by agents (E-3) join this same change set, not a separate one per agent, and the owner confirms them on the Settings page's Review with the rest (the owner's decision, E-3.4). `GET /admin/config-pending` (S-2.8) already shows it field by field; it gains who staged each change, whether a change needs a key the owner has not entered, a restart mark per change, and the revision. `GET /admin/config-dirty` gains the revision, so a page polling it notices other editors at once.
**Inputs.** `GET /admin/config-pending`; `GET /admin/config-dirty`.
**Outputs.** `GET /admin/config-pending`: S-2.8's answer, plus `revision`, `file_changed_since_staged` (E-1.3), and on each row of `changes`: `staged_by` (who last staged that change, shaped as the change log's `by`, E-1.19), `restart_required` (true when its `applies` is `next_start`), and `needs_secret` (true for a connection whose key will be `missing` once applied, E-3.5). `GET /admin/config-dirty`: S-2.8's answer plus `revision`.
**Errors.** As S-2.8.
**Builds on.** S-2.8, E-1.1, E-1.3, E-1.19, E-3.5.

### E-1.16 Applying only what was reviewed

**What it does.** `POST /admin/config-apply` (S-2.9) applies the staged edit only when it is still the one the applier reviewed: it needs the revision (E-1.2), so a change staged by anyone after the review makes the apply fail and the review is shown again. Only an `admin` caller may apply (E-1.18): the sign-in cookie, the Gateway's own key, or a named key with scope `admin`. A revert (S-2.10) needs no revision, as today, but a `stage` key may revert only its own changes (E-3.6). Each apply and revert is logged (E-1.19).
**Inputs.** `POST /admin/config-apply` with `If-Match` or `?revision=`.
**Outputs.** S-2.9's answer plus the new `revision`.
**Errors.** S-2.9's, E-1.2's 412 and 428, E-1.3's 409, E-1.18's 403.
**Builds on.** S-2.9, S-2.10, E-1.2, E-1.3, E-1.18, E-1.19, E-3.6.

### E-1.17 Scoped API keys

**What it does.** Named keys (S-3.16) get a scope, so a program can be given only the powers it needs. The scopes are `read`, `stage` and `admin` (E-1.18). A key's scope is chosen when it is created and never changes (revoke it and make another). Keys made without a scope are `admin`, which is what S-3.16's keys open today. The Gateway's own key (`[server] api_key`) and the sign-in cookie are always `admin`. The list also shows when each key was last used. Keys are still created at once, not staged, and only an `admin` caller may create, list or revoke them.
**Inputs.** `POST /admin/api-keys` with S-3.16's body plus `"scope": "read" | "stage" | "admin"` (optional); `GET /admin/api-keys`; `DELETE /admin/api-keys/{id}`.
**Outputs.** As S-3.16, with `scope` added to the create answer and to each list row, and `last_used_at` (when the key last admitted a request, to the minute; null if never) added to each list row.
**Errors.** As S-3.16; a `scope` that is not one of the three: 400 `malformed_request`.
**Builds on.** S-3.1, S-3.6, S-3.16, E-1.18.

### E-1.18 What each scope may do

**What it does.** The Gateway, not the caller, decides what a key may do, before the route runs:

| Scope | May use |
|---|---|
| `read` | Every `GET` and `HEAD` route the key's address may reach (S-3.4), except `GET /admin/api-keys` and the log and request-monitor routes (below); every serving route that answers a model request (`/v1/...`, `/tokenize`, `/detokenize`, `/props`, but not `POST /models/load` or `POST /models/unload`); the checks that change nothing: `POST /admin/validate-model`, `POST /admin/estimate-memory`, `POST /admin/validate-chat-template`, `POST /admin/library/remove-preview`, `POST /admin/hf/token/validate`; and every dry run (E-1.4) |
| `stage` | Everything `read` may, plus the configuration writes that stage (E-1.6 to E-1.13, `PUT /admin/config`, the endpoint routes), as long as the write carries no new key (E-3.5), and a revert of its own changes only (E-3.6) |
| `admin` | Everything, as S-3.6 says: applying, secrets, loads and unloads, downloads, Remove from disk, clearing caches, llama.cpp and engine jobs, cancels, profile switches, named keys, `/shutdown` |

So a `stage` key can never apply a change, write a key, or change anything at once. No key of any scope reaches the request monitor or the load logs (`/admin/requests*`, `/admin/logs*`): only the Settings page's sign-in cookie does (S-21.2); inside Workshop's panel the page's requests arrive with the key, so the monitor and the log viewer work only when the page is opened in a browser from the tray's sign-in link. Keyless programs on this computer keep exactly the narrow list of S-3.2, which already reaches no `/admin/` route but the identity proof.
**Inputs.** The key's scope; the route.
**Outputs.** None of its own.
**Errors.** A route the scope does not allow: 403, type `authentication_error`, code `api_key_scope_refused`, `This API key's scope (<scope>) does not allow this: <what was asked>.`, before the route runs; nothing changes.
**Builds on.** S-3.2, S-3.4, S-3.6, S-3.16, S-21.2, E-1.4, E-1.6, E-1.17, E-3.5, E-3.6.

### E-1.19 The change log: `GET /admin/config-log`

**What it does.** Records every change to the configuration, who made it and what changed, without any secret. An entry is written for each staging write, revert and apply, each named key created or revoked, and each hand edit of `gateway.toml` the Gateway notices (at start-up, when the file differs from what the Gateway last read or wrote, or later while running). The log is kept in `<home>/.runvil/config-log.jsonl`, one JSON object per line, written by appending; the newest 1,000 entries are kept. Dry runs and refused writes are not logged.
**Inputs.** `GET /admin/config-log?limit=<1 to 1000>` (default 100).
**Outputs.** 200 `{"entries": [...]}`, newest first. Each entry: `at` (RFC 3339 time); `action` (`stage`, `revert`, `apply`, `api_key_create`, `api_key_revoke` or `file_changed`); `by`: `{"kind", "name", "via"}`, where `kind` is `page` (the sign-in cookie), `gateway_key` (the Gateway's own key, which Workshop's panel also uses, C-8.4), `named_key` (with its `name`) or `file` (a hand edit), and `via` is `admin_api` or `mcp` (E-3.1); `revision` (after the change); `changes`: rows shaped as E-1.15's, secrets only as `"***"` or null (empty for `file_changed` and the key actions); for key actions, the key's `id`, `name` and `scope`.
**Errors.** `limit` out of range: 400 `malformed_request`. The log cannot be read: 500, type `server_error`, code `config_log_error`. A log that cannot be written never blocks a change; a warning goes to `gateway.log`. Access: this computer only (S-3.4), `read` scope or more (E-1.18).
**Builds on.** C-8.4, C-12.5, S-2.7, S-2.9, S-2.10, S-2.12, S-3.4, S-3.16, E-1.15, E-1.18, E-3.1.

### E-1.20 Capabilities: `GET /admin/capabilities`

**What it does.** Tells a program or an agent what this Gateway can do, in one call: its version, which request formats it speaks, which provider formats it can connect to, which llama.cpp build it found, which optional features are on, its limits, and where its docs and agent tools are.
**Inputs.** None.
**Outputs.** 200 `{"version", "apis", "endpoint_protocols", "llama_server", "features", "limits", "docs"}`: `version` as in the discovery file (C-1.2, S-4.14); `apis`: the request formats served (`openai_chat`, `openai_completions`, `openai_responses`, `openai_embeddings`, `rerank`, `anthropic_messages`, `llama_server`, `realtime_transcription`), each true or false; `endpoint_protocols`: `["openai", "anthropic", "gemini"]` (S-16.1); `llama_server`: `{"found", "release", "backend"}` as S-13.22 reports them (null fields when none is found); `features`: `web_search`, `live_transcription`, `load_on_request`, `lan_access`, `public_tunnel`, `mcp_server`, `named_keys`, each true or false as now in effect; `limits`: `max_request_mb` (S-2.29), `max_loaded_models` and `max_queue` (S-2.23); `docs`: `{"openapi": "/openapi.json", "config_schema": "/admin/schema", "docs_page": "/docs", "mcp": "/mcp"}`, with `mcp` null while the agent tools are off (E-3.1). It shows no path and no secret.
**Errors.** Access: any peer the listener admits, with a key of any scope or the sign-in cookie.
**Builds on.** C-1.2, S-2.23, S-2.29, S-3.4, S-4.14, S-13.22, S-16.1, E-2.1, E-2.3, E-2.4, E-3.1.

### E-1.21 Export and import

**What it does.** The whole configuration can be saved and restored, for backup or to copy settings to another computer, through the whole-document routes SPEC.md already has. Export is `GET /admin/config`'s `config` (S-2.6): keys written in the file show as `"***"` and keys saved from the page are absent, so an export never holds a secret. Import is `PUT /admin/config` (S-2.7) with `?import=true`, which differs from a normal staging write in two ways: a secret given as `"***"` with no current key on this computer is staged without a value (its status becomes `missing`, to be entered on the Settings page) instead of being refused; and the hand-edit-only settings of S-2.11 that differ from this computer's are kept as they are on disk and reported, instead of refusing the whole import. Like every staging write it needs the revision, can be a dry run, and takes effect only when applied.
**Inputs.** `GET /admin/config`; `PUT /admin/config?import=true` with `{"config": <an export>}`.
**Outputs.** The import answers S-2.7's answer plus `revision`, `secrets_missing` (the secret settings staged without a value) and `kept_from_disk` (the hand-edit-only settings left as they were).
**Errors.** As S-2.7, E-1.2 and E-1.5.
**Builds on.** S-2.6, S-2.7, S-2.11, S-2.12, E-1.2, E-1.4, E-1.5.

### E-1.22 Comments and hand layout survive an apply

**What it does.** The owner's decision (Vinnie's wish list): when an apply writes `gateway.toml` (S-2.9), everything the edit does not change stays as the owner wrote it: comments, blank lines, the order of sections, keys and entries, and how each value is written (quoting, `${VAR}` references). A changed value keeps the comment on its line; a removed entry or key takes its own comments with it; a new key goes at the end of its section; a new entry goes after the last entry of its kind; a new section goes where S-2.1's order puts it. A first-run file (C-12.1) is written in S-2.1's order.
**Inputs.** The staged edit; `gateway.toml` as on disk.
**Outputs.** The new `gateway.toml`.
**Errors.** As S-2.9.
**Builds on.** C-12.1, S-2.1, S-2.3, S-2.9.

### E-1.23 The log level and the cloud model sheet's address as settings

**What it does.** Two values that today only an environment variable sets become settings (Vinnie's wish list, kept by the owner's decision), so every part of the Gateway can be read and changed through routes:
- `[server] log_level`: `error`, `warn`, `info`, `debug` or `trace` (default `info`), how much `gateway.log` records (C-12.5). When `RUST_LOG` is set it decides instead, as the contract says, and the setting shows `source: "environment"` and `changeable: false`. Takes effect at apply.
- `[server] cloud_models_url`: the address the cloud model sheet is downloaded from (default the contract's, C-14.1); it must be an `https://` address. When `RUNVIL_MODELS_SHEET_URL` is set it decides instead, as the contract says, shown the same way. Takes effect at the next download of the sheet (`POST /admin/cloud-models/refresh`, S-16.31, or the next start); its `applies` is `next_download` (S-2.6).
**Inputs.** The two keys.
**Outputs.** Their entries in `GET /admin/config`'s `settings` (S-2.6) and `/admin/settings/server` (E-1.7).
**Errors.** Problems of S-2.4: `server.log_level must be error, warn, info, debug, or trace`; `server.cloud_models_url must be an https:// address`. While the environment variable decides: 422, code `set_by_environment`, as S-2.7 says for `[hf] cache_dir`.
**Builds on.** C-12.5, C-14.1, S-2.2, S-2.4, S-2.6, S-2.7, S-2.21, S-16.29 to S-16.31, E-1.7.

---

## 2. Docs generated from the code

### E-2.1 The OpenAPI document: `GET /openapi.json`

**What it does.** Describes every route the Gateway serves, in OpenAPI 3.1, made by the program from the same definitions it builds its routes from, so a route cannot exist without its description and the description cannot differ from the route. It covers the serving routes, the contract's routes, every `/admin/` route, `/mcp`, `/docs`, `/llms.txt` and itself: each method and path once, with its parameters, request body, every answer's status and body, the error envelope (C-11.1) and its structured list (E-1.5), and the ways to authenticate (bearer key, `x-api-key`, the sign-in cookie; none for the keyless routes of S-3.2 and for `/health`). Secret fields are marked `writeOnly`. `info.version` is the Gateway's version.
**Inputs.** None.
**Outputs.** 200, `Content-Type: application/json`, the document.
**Errors.** Access: any peer the listener admits, with a key of any scope or the sign-in cookie.
**Builds on.** C-11.1, C-16.1, S-3.1 to S-3.3, E-1.5, E-2.2.

### E-2.2 Operations written for model readers

**What it does.** Every operation in the document is written so a language model can pick and call it correctly:
- an `operationId` in snake_case, unique (for example `stage_local_model`, `apply_staged_changes`);
- a description of three to five sentences that says what it does, its side effects, and when not to use it (for example "To remove the files, use remove_model_files instead");
- at least one example request (body and query) and one example answer;
- `tags` grouping operations by SPEC.md's sections;
- marks: `x-scope` (the lowest scope that may call it: `none`, `read`, `stage` or `admin`, E-1.18); `x-applies` (`none` for reads, `staged` for writes that take effect at apply, `at_once` for everything else that changes something); `x-restart` (true when a change it makes can need a restart, such as live transcription settings, the running profile's models, or a profile switch); `x-destructive` (true when it deletes files or data, discards staged changes, revokes a key, cancels work or stops the Gateway); `x-this-computer-only` (true for the routes of S-3.4).
**Inputs.** None.
**Outputs.** The document's operations.
**Errors.** None of its own.
**Builds on.** S-2.6, S-2.9, S-3.4, E-1.18, E-2.1.

### E-2.3 The configuration schema: `GET /admin/schema`

**What it does.** Describes `gateway.toml` in JSON Schema (2020-12), in the JSON shape `GET /admin/config` shows and `PUT /admin/config` takes (S-2.6, S-2.7), made from the same definitions the Gateway checks the configuration with. Every section and key has its type, a description, its default, its allowed values or range, `x-applies` (S-2.6's values), `x-changeable: false` for the settings of S-2.11, `writeOnly: true` for secrets (S-2.12), and `x-no-effect: true` for the keys accepted and kept with no effect (S-2.5). The OpenAPI document refers to it for every configuration body.
**Inputs.** None.
**Outputs.** 200, `Content-Type: application/schema+json`, the schema.
**Errors.** Access: any peer the listener admits, with a key of any scope or the sign-in cookie.
**Builds on.** S-2.1, S-2.4 to S-2.7, S-2.11, S-2.12, S-2.21 to S-2.31, E-2.1.

### E-2.4 The docs page: `GET /docs`

**What it does.** A page built into the program that shows the API reference from `/openapi.json` (operations grouped by their tags, with descriptions, examples and marks, and a filter box) and the settings reference from `/admin/schema`. It loads nothing from another site (no outside scripts, styles or fonts), so it works offline, and is served with the Settings page's headers (S-3.13). Like the Settings page it is for this computer only and is opened with the sign-in cookie: after the owner opens Settings from the tray, `/docs` works in the same browser. Settings, About (S-20.27) shows an "API reference" link that opens `/docs` in a new browser tab, only when the page is opened in a browser; Workshop's panel does not show it, because Workshop's proxy forwards only `/admin/` routes (C-8.4).
**Inputs.** `GET /docs`; the cookie.
**Outputs.** The page.
**Errors.** Without the cookie: the page says to open Settings from the tray first. From another computer: 403 (S-3.4).
**Builds on.** C-8.1, C-8.4, S-3.3, S-3.4, S-3.13, S-20.3, S-20.27, E-2.1, E-2.3.

### E-2.5 Checks that keep the docs true

**What it does.** The Gateway's source repository holds committed copies of both documents, `docs/openapi.json` and `docs/config.schema.json`, and its test suite fails when:
- either copy differs from what the program makes (one documented command refreshes both);
- a route the Gateway answers is missing from the document, or the document lists a route the Gateway does not answer;
- a changeable setting in the schema cannot be written through some operation in the document;
- the Settings page calls a route that is not in the document (S-20.5);
- an operation lacks a description of three to five sentences, an example, or its marks (E-2.2);
- a change to the document removes or renames an operation, field or value that the last release's copy had (a breaking change), unless the change is marked as intended.
**Inputs.** The source and the committed copies.
**Outputs.** Test results.
**Errors.** Not applicable.
**Builds on.** C-16.1, C-16.2, S-20.5, E-2.1 to E-2.3.

---

## 3. Agent tools

### E-3.1 The MCP endpoint: `/mcp`

**What it does.** Serves a small set of tools (E-3.2) over the Model Context Protocol (specification 2026-07-28, HTTP transport without sessions), so agent apps that connect to MCP servers, such as the Harness's MCP pack or Claude Code, can configure the Gateway. It is off until the owner turns it on with `[server] mcp_server` (`true` or `false`, default `false`; takes effect at apply), and no tool can apply a change or handle a key (E-3.4, E-3.5) (the owner's decision). It is for this computer only (S-3.4), checks `Host` (S-3.5) and `Origin` (S-3.18) like every route, and needs a key with scope `stage` or `admin` (E-1.17); the sign-in cookie and keyless callers are not accepted. No tool applies a change, whatever the key's scope (E-3.4). Every change a tool stages is logged with `via: "mcp"` (E-1.19). Like any key holder, a tool sees model files by their location codes, not their paths (S-3.9).
**Inputs.** JSON-RPC requests by `POST /mcp`: `initialize`, `tools/list`, `tools/call`, `resources/list`, `resources/read`.
**Outputs.** JSON-RPC answers. A tool's result has the answer as JSON in `structuredContent` and the same as text in `content`.
**Errors.** While `mcp_server` is off: 404, type `invalid_request_error`, code `mcp_server_off`, `The agent tools are off: turn on server.mcp_server in Settings.` A key with scope `read`, or no key: 401 or 403 as S-3.1 and E-1.18 say. `GET` or `DELETE /mcp`: 405. A request that is not JSON-RPC: a JSON-RPC parse error. A tool that fails: E-3.7.
**Builds on.** S-2.21, S-3.1, S-3.4, S-3.5, S-3.9, S-3.18, E-1.17 to E-1.19, E-3.2, E-3.4, E-3.7.

### E-3.2 The tools

**What it does.** Thirteen tools, each shaped around a task rather than a route, each built on the routes of SPEC.md and section 1 and bound by the caller's scope (E-1.18). Read tools are marked `readOnlyHint: true`; `remove_model` and `discard_changes` are marked `destructiveHint: true`.

| Tool | Scope | What it does | Routes it uses |
|---|---|---|---|
| `gateway_status` | read | The running profile, loaded and loading models, running downloads, and a summary of what is staged (count, revision, restart needed) | `GET /admin/status` (C-7.2, S-10.24), `GET /admin/downloads` (S-18.16), `GET /admin/config-dirty` (E-1.15) |
| `list_models` | read | Every model the Gateway knows, local and online, with its kind, whether it can answer now, whether it is loaded, its size and quant, its context, and whether it has an entry; plus aliases | `GET /admin/library` (S-9.7), `GET /admin/models` (E-1.9), `GET /admin/aliases` (E-1.11) |
| `search_hub_models` | read | Searches Hugging Face for models | `GET /admin/hf/search` (S-17.13) |
| `plan_add_local_model` | stage | Lists a repo's versions with their sizes and whether each fits this computer; with a chosen version, stages a `[[local_model]]` entry for it (downloaded at its first load, S-18.2) and returns the staged changes | `GET /admin/hf/model/{owner}/{name}/versions` (S-17.17), `POST /admin/estimate-memory` (S-12.19), `POST /admin/local-models` (E-1.8) |
| `add_remote_model` | stage | Stages a provider connection and its models, filled from the cloud model sheet, without a key | `GET /admin/cloud-models` (S-16.30), `POST /admin/endpoints/{id}` (S-16.27) |
| `update_model` | stage | Stages changes to one model's settings (load settings, sampling defaults, context, description) | `PATCH /admin/local-models?name=` (E-1.8) or `/admin/models?name=` (E-1.9) |
| `remove_model` | stage | Stages removing one model's entry; never deletes its files | `DELETE /admin/local-models?name=` or `/admin/models?name=` |
| `update_settings` | stage | Stages changes to one settings section | `PATCH /admin/settings/{section}` (E-1.7) |
| `update_profile` | stage | Stages creating, changing or removing a profile; never switches profiles | `/admin/profiles/{name}` (E-1.12) |
| `review_changes` | read | Everything staged, field by field, with who staged each change and what needs a key | `GET /admin/config-pending` (E-1.15) |
| `request_apply` | read | Prepares the owner's confirmation: what to tell the owner and where to confirm; applies nothing | `GET /admin/config-pending` |
| `discard_changes` | stage | Reverts the staged edit, only when every staged change is this key's own | `POST /admin/config-revert` (E-3.6) |
| `job_status` | read | Progress of a download or a load | `GET /admin/downloads` (S-18.16), `GET /admin/load-progress` (S-10.22) |

**Inputs.** `tools/list`; `tools/call`.
**Outputs.** `tools/list` lists the thirteen tools with their input schemas, descriptions (E-3.7) and hints.
**Errors.** As each tool says (E-3.3).
**Builds on.** C-7.2, S-9.7, S-10.22, S-10.24, S-12.19, S-16.27, S-16.30, S-17.13, S-17.17, S-18.2, S-18.16, E-1.7 to E-1.12, E-1.15, E-1.18, E-3.3, E-3.6, E-3.7.

### E-3.3 Each tool's inputs and outputs

**What it does.** The tools take and give these fields (each answer also has `revision` where configuration is involved):
- `gateway_status`: no input. Answers `{"version", "profile", "models": [{"name", "state"}], "downloads": [{"id", "repo", "state", "progress"}], "staged": {"pending", "changes", "restart_required"}, "revision"}`.
- `list_models`: `{"kind": "local" | "online" | "all"}` (default `all`), `{"ready_only": bool}` (default false). Answers `{"models": [{"name", "kind", "where": "local" | "online", "ready", "loaded", "size_bytes", "quant", "context", "has_entry"}], "aliases": [{"name", "model"}]}`.
- `search_hub_models`: `{"query"}` (required), `{"limit": 1 to 50}` (default 10). Answers `{"results": [{"repo", "downloads", "likes", "gated", "updated_at"}]}`.
- `plan_add_local_model`: `{"repo": "org/name"}` (required), `{"version": "<quant>"}`, `{"name"}`, `{"context"}`, `{"dry_run": bool}`. Answers `{"options": [{"version", "size_bytes", "fits", "largest_context_that_fits"}], "staged": bool, "entry", "changes", "revision"}`. Without `version`, or with `dry_run`, nothing is staged.
- `add_remote_model`: `{"provider": "<endpoint id>"}` (required), `{"models": ["<provider's model name>"]}` (required), `{"base_url"}` (for a provider not on the built-in list, S-16.25). Answers `{"endpoint", "needs_secret", "changes", "revision"}`.
- `update_model`: `{"name"}` (required), `{"changes": {<merge patch>}}` (required). Answers `{"entry", "changes", "revision"}`. A model found on disk with no entry gets one, as E-1.8 says.
- `remove_model`: `{"name"}` (required). Answers `{"removed", "changes", "revision"}`.
- `update_settings`: `{"section"}` (required), `{"changes": {<merge patch>}}` (required). Answers `{"settings", "changes", "revision"}`.
- `update_profile`: `{"name"}` (required), `{"models": [<names>]}`, `{"remove": bool}`. Answers `{"profile", "changes", "revision"}`.
- `review_changes`: no input. Answers E-1.15's `GET /admin/config-pending` answer.
- `request_apply`: `{"revision"}` (required: the revision the agent reviewed). Answers `{"revision", "summary": [<one plain sentence per change>], "needs_secret": [<connections that need a key>], "restart_required", "review_url", "message_for_owner"}`. `review_url` is `http://127.0.0.1:<port>/config/#/changes` (E-3.4); `message_for_owner` tells the owner, in plain words, to open Runvil Gateway's Settings from the tray (or Workshop's Gateway panel), check the changes under Review, enter any key that is needed, and press Apply.
- `discard_changes`: `{"revision"}` (required). Answers `{"reverted": [<paths>], "revision"}`.
- `job_status`: `{"download_id"}` or `{"model"}` (one required). Answers the download's row (S-18.16) or the load's progress (S-10.22).
Every staging tool takes `{"dry_run": bool}` and sends the current revision itself, read just before it stages.
**Inputs.** As above.
**Outputs.** As above.
**Errors.** E-3.7. `request_apply` with nothing staged: `[nothing_staged]`; with a revision that is no longer current: `[config_revision_stale]`, so the agent reviews again before asking the owner.
**Builds on.** S-9.7, S-10.22, S-16.25, S-18.16, E-1.4, E-1.8, E-1.15, E-3.4, E-3.7.

### E-3.4 The owner confirms every change

**What it does.** An agent can only prepare changes; the owner applies them, on the Settings page, after seeing the Gateway's own description of them (not the agent's). No tool applies, and a `stage` key cannot call the apply route (E-1.18). The Settings page's review (S-20.21) is the confirmation page:
- the changes bar says how many changes are staged and, when some were staged by a key other than the page, by whom ("3 changes staged by agent key <name>"), from `staged_by` (E-1.15);
- Review shows `staged_by` on each line, and "Needs an API key" with an "Add key" button (opening that connection's row on Secrets, S-20.23) on each line with `needs_secret`;
- a new screen address, `#/changes`, opens Review (added to S-20.7's list), so `request_apply`'s link lands there; opened in a browser without the sign-in cookie, the page says to open it from the tray (S-20.3);
- Apply sends the revision of the review it shows (E-1.16); when something was staged since, the apply is refused with 412 and the page shows the new review.
**Inputs.** The staged edit; the owner's clicks.
**Outputs.** Applied, or reverted, changes.
**Errors.** As S-2.9, E-1.2 and E-1.16.
**Builds on.** S-2.8, S-2.9, S-20.3, S-20.7, S-20.21, S-20.23, E-1.15, E-1.16, E-1.18.

### E-3.5 Keys never pass through an agent

**What it does.** No tool takes or returns a key, and a key with scope `stage` cannot send one: on every configuration write, a secret field holding new key text (not `"***"`, not a `${NAME}` reference, not null) is refused for a `stage` key, and the secret routes (E-1.14, S-17.8) are `admin` only. To add a provider, the agent stages the connection without a key: for a `stage` key, `POST /admin/endpoints/{id}` (S-16.27) stages the connection with its key `missing` instead of refusing with "an API key is needed" (the same holds when a `stage` key changes a connection's address, which clears its key, S-2.7), and the review marks it `needs_secret` (E-1.15) until the owner enters the key on the Settings page. A connection applied without a key answers as S-16.13 says until one is entered.
**Inputs.** Writes from `stage` keys.
**Outputs.** Connections staged without keys; `needs_secret` marks.
**Errors.** New key text from a `stage` key: 403 `api_key_scope_refused` (E-1.18), `Keys can't be sent with this API key: the owner enters keys on the Settings page.`
**Builds on.** S-2.7, S-2.12, S-16.13, S-16.27, S-17.8, E-1.14, E-1.15, E-1.18.

### E-3.6 Discarding only the agent's own changes

**What it does.** The staged edit is shared, so a revert would also drop changes the owner staged. A `stage` key may revert (`POST /admin/config-revert`, and the `discard_changes` tool) only when every staged change's `staged_by` is that same key (E-1.15); `admin` callers revert as S-2.10 says.
**Inputs.** `POST /admin/config-revert` from a `stage` key.
**Outputs.** S-2.10's answer.
**Errors.** Changes staged by someone else: 409, type `invalid_request_error`, code `config_staged_by_others`, `Some staged changes were made by someone else: ask the owner to review or revert them.`; nothing is reverted.
**Builds on.** S-2.10, E-1.15, E-1.18.

### E-3.7 Tool descriptions and tool errors

**What it does.** Each tool's description is written for the model that reads it: at least three sentences saying what it does, its side effects (what it stages, that it needs the owner's Apply, that it never deletes files or sends keys), when not to use it and what to use instead, and how long it can take; with at least one example input. A tool that fails returns a result marked as an error whose text starts with the Gateway's error code in brackets, then the message, then a hint, for example `[config_revision_stale] The settings changed since you read them. Hint: call review_changes, then try again.` A wait the agent should make is given in the bracket, as `[model_loading retry_after=5]` (C-11.3).
**Inputs.** None.
**Outputs.** The descriptions in `tools/list`; error results.
**Errors.** Not applicable.
**Builds on.** C-11.1, C-11.3, E-1.5, E-3.2.

### E-3.8 Task recipes

**What it does.** Short step-by-step guides for common tasks, served as MCP resources and summed up in the tool descriptions, each naming the tools to call in order and what the owner must do: "Add a local model" (search, plan, stage, ask the owner to apply; the model downloads at its first load), "Add a cloud provider" (stage the connection and models, ask the owner to enter the key and apply), "Free disk space" (list models and their sizes, stage removing entries, ask the owner to use Remove from disk on the Settings page, since no tool deletes files), and "Switch profile" (stage profile changes if needed, then ask the owner to choose the profile and restart, since switching is the owner's).
**Inputs.** `resources/list`; `resources/read` with `gateway://recipes/add-local-model`, `gateway://recipes/add-cloud-provider`, `gateway://recipes/free-disk-space` or `gateway://recipes/switch-profile`.
**Outputs.** The recipe as plain text.
**Errors.** An unknown resource: a JSON-RPC error.
**Builds on.** C-7.3, S-18.2, S-19.24, E-3.1, E-3.2.

### E-3.9 A pointer for coding agents: `GET /llms.txt`

**What it does.** A short plain-text file that tells coding agents what the Gateway is and where its machine-readable descriptions are: `/openapi.json`, `/admin/schema`, `/mcp` (and whether it is on), `/docs` and the task recipes.
**Inputs.** None.
**Outputs.** 200, `Content-Type: text/plain; charset=utf-8`.
**Errors.** Access: any peer the listener admits, with a key of any scope or the sign-in cookie (it is not on the keyless list of S-3.2; the owner's decision keeps it off that list).
**Builds on.** S-3.2, E-2.1, E-2.3, E-2.4, E-3.1, E-3.8.

---

## Not in this file

From the assessment, left out here and why:
- **Restarting from a route** (`/admin/restart` without a supervisor): on the owner's "later" list (C-15.6).
- **Deleting unused companion files:** the list is always empty in this Gateway (S-19.27), so there is nothing to delete.
- **Routes for `[[dominion]]`:** dominions are accepted with no effect and are on the "later" list (S-2.5, C-15.7).
- **A Workshop `gateway` pack** that keeps the key inside Workshop's server: Workshop's work, not the Gateway's.
- **Asking for confirmation inside the agent app** (an MCP "input required" answer or a Harness approval step): the owner confirms on the Settings page instead (E-3.4), because a confirmation inside the agent's own app could be answered by the agent.
- **A `set_secret` tool:** keys never pass through an agent (E-3.5).
- **Hiding tools by caller:** every caller of `/mcp` sees the same thirteen tools; the scope decides what they may do (E-1.18).
- **Keyless programs limited to read-only routes:** already narrower in SPEC.md (S-3.2).
- **Profile switching and the queue routes refused to other computers:** they stay reachable from any admitted peer with the key, as the contract says (C-7, C-8.5).
- **Publishing the reference in `runvil-docs`:** a documentation task outside the Gateway.
