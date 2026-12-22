# Changelog

All notable changes to this project will be documented in this file.

## 2.8.0 - 2026-12-22

### Added

- Bumped `ekko-image-gen` to `0.1.21`. Edit jobs accept a `mask`, a PNG whose transparent pixels mark the area of the first reference image to change. The runner uploads it as a file part and rejects a mask that is not a PNG, has no alpha channel, or differs in size with `invalid_image` before contacting the service. Results report `maskUsed`.
- Saved files report `hasAlpha`, read from the PNG or WebP header, so an agent can tell a transparent image from an opaque one that shows a painted checkerboard.

### Changed

- The generate skill now sets `background`, `output_format`, `output_compression`, or `input_fidelity` on a job when the user's request asks for exactly what the field produces, as it already did for animated GIF. It checks `format` and `hasAlpha` afterwards and reports when the service ignored or refused the field.
- `mask` and `mask[]` can no longer be passed through `extraParams`; use the job field.

### Fixed

- Lossless WebP files now report their dimensions, so `sizeMatched` is no longer `null` for them.

## 2.7.0 - 2026-12-18

### Added

- Bumped `ekko-image-gen` to `0.1.20`, which documents animated GIF output. When the user asks for an animation, the generate skill sets `extraParams: { "output_format": "gif" }` on that job only, and the runner already saves the returned bytes as `.gif` with `format: "image/gif"`. No runner code changed. The service decides whether an animation comes back and its frame count, size, and timing, so the skill checks `format` and reports a refusal or a still image instead of retrying with other formats. The image worker passes assigned `extraParams` through unchanged and reports the saved format. SVG remains unsupported.

## 2.6.2 - 2026-11-22

### Fixed

- Bumped `commit-commands` to `2.0.4`. Its SessionStart hook appended `export CLAUDE_COMMIT_COMMANDS_STATE_FILE=...` to `CLAUDE_ENV_FILE` on every startup, resume, and compaction, and Claude Code never truncates that per-session file, so a long session accumulated duplicate lines until, on Windows, every Bash tool call failed with `unexpected EOF while looking for matching '`. The hook now appends only when the last state-file export in the file differs from the one it would write.

## 2.6.1 - 2026-11-12

### Changed

- Bumped `ekko-image-gen` to `0.1.19`. The generate skill now sets `quality` on every job: an instruction the user gives in the conversation wins and persists until changed; otherwise the agent picks per job, defaulting to `high` for anything delivered and lowering it only for explicit drafts or exploration. `xhigh` and `max` are used only when the user asks for the best and the model supports them, with a fallback to `high` on rejection. A quality-driven review failure raises quality before escalating the model tier.
- The image worker now keeps the quality the parent assigned and reports it.

## 2.6.0 - 2026-11-11

### Added

- Added `extraParams` to `ekko-image-gen`, in the user configuration and on a job, which passes provider-specific request fields through untouched. The runner implements no provider's private fields, so a new option needs a configuration line rather than a plugin release. Fields the runner owns cannot be overridden, image edits accept only string, number, or boolean values, and results list the names sent in `extraParamNames` without echoing values.

### Removed

- Removed the `complexity` and `outputFormat` job fields, the `complexity` configuration field and `EKKO_IMAGE_GEN_COMPLEXITY`, `formatMatched` with its warning, and the generate-skill guidance that recommended them. Both were specific to some providers: `complexity` exists only for GPT Image 2.6, which many endpoints do not serve, and the tested gateway ignored `output_format`. Recommending them let the agent send fields a service may reject. Pass either through a job's `extraParams` where a service supports it; left unset, the service default applies, which for `complexity` is `high`. The generate skill never lowers a quality-related field on its own and never pins one in the user configuration.

### Changed

- Bumped `ekko-image-gen` to `0.1.18`. Each saved file still reports `format`, detected from its bytes.

## 2.5.0 - 2026-11-11

### Added

- Added an optional `outputFormat` (`png`, `jpeg`, `webp`) sent as `output_format`, and the GPT Image 2.6 `complexity` setting (`low`, `medium`, `high`) on the job or in the configuration. Each is sent only when set, so a request without them keeps the shape older services accept.
- Added per-file `format` and `formatMatched` reporting with a warning when the returned format differs from the requested one. File extensions follow the detected bytes rather than the request.
- Added isolated tests for the default request shape, configuration and job complexity, format mismatch reporting, and rejected values.

### Changed

- Bumped `ekko-image-gen` to `0.1.17`, and taught the generate skill when to set an output format or low complexity.

### Not supported

- SVG and animated GIF output are intentionally left out. Only GPT Image 2.6 offers them; the tested gateway refuses GIF and silently returns PNG for SVG, and other providers do not offer either. Accepting SVG would also have required screening returned markup for script before writing it into a project.

## 2.4.0 - 2026-11-09

### Added

- Added service-driven image model resolution to `ekko-image-gen` and removed every hard-coded model name from the runner. The chain is resolved per endpoint from the user's configured `models`, then the model remembered from the last successful run, then the models the service declares as image-capable in its own `GET /v1/models` catalog, newest first.
- Added capability detection that reads declared output modality (`architecture.output_modalities`, `output_modalities`, `modalities.output`, `model_info.mode`, `mode`, `capabilities.image_generation`) instead of model names, so unfamiliar families resolve as readily as familiar ones, and input-only vision models are excluded.
- Added normalized name comparison that ignores a leading namespace segment and a trailing dated snapshot, so a configured `gpt-image-2` matches a gateway entry of `openai/gpt-image-2` while the catalog's literal id is what gets sent.
- Added the `/ekko-image-gen:models` skill, which lists what the configured service actually offers, flags configured models that no longer exist after a provider change, agrees a preferred order with the user, and writes it back through an atomic update that leaves the API key and every other field untouched.
- Added `--list-models` and `--set-models` to the runner so the skill and automatic resolution share one implementation, plus a per-endpoint catalog cache and a `modelDiscovery` switch.
- Added a `model_unresolved` error that carries `details.availableModels` when a catalog declares no modality at all, so the orchestrating agent can choose from the real list instead of the runner guessing.
- Added isolated tests for name normalization, metadata-ranked selection over unfamiliar families, the unresolved catalog path, and remembered-model reuse across runs.

### Changed

- Bumped `ekko-image-gen` to `0.1.16`, and rewrote the generate skill's model-tier guidance to read tiers from the resolved chain rather than from named GPT Image 2.5 models.
- Reported `modelOrigin` and `modelChain` in every run summary so callers can see how a model was chosen.
## 2.3.1 - 2026-10-09

### Changed

- Bumped `ekko-collab-protocol` to `0.1.1` and re-synced its bundled engine with the published `@zaunekko/benchmark@0.1.0` from npm, whose agent protocol wording no longer names private calibration samples. Scoring rules, templates and skill behavior are unchanged.

## 2.3.0 - 2026-10-09

### Added

- Added the `ekko-collab-protocol` plugin with three skills for a software project's Coding Agent collaboration protocol:
  - `/ekko-collab-protocol:init` inspects the project, asks only for team decisions, and creates the entry point, status file, requirement-record convention and ADR index through a deterministic plan that is applied only after the exact digest is confirmed and never overwrites existing files;
  - `/ekko-collab-protocol:score` reports the deterministic static score and a read-only agent semantic score with per-rule evidence;
  - `/ekko-collab-protocol:optimize` ranks objective defects, core gaps and other gaps by expected gain, treats scanner false negatives as benchmark feedback instead of rewriting docs, applies only user-selected items, and reports scores before and after.
- Bundled the offline, dependency-free `@zaunekko/benchmark` 0.1.0 build with a hash-recorded `VENDOR.json` and a sync script.
- Added isolated tests proving that Chinese and English, single-repository, multi-repository and docs-first initialization output passes every applicable benchmark rule, plus digest, no-overwrite, path and symbolic-link safety checks.

## 2.2.0 - 2026-09-11

### Added

- Added `gpt-image-2.5-flare` and `gpt-image-2.5-sunburst` support to `ekko-image-gen`, and made the repository default an ordered `gpt-image-2.5-flare`, `gpt-image-2.5-sunburst`, `gpt-image-2` fallback chain so minimal `baseUrl` plus `apiKey` installations resolve whichever image model their endpoint actually serves.
- Added runtime recovery for gateways that reject the Images API `n` parameter outright: the runner detects the rejection from the upstream error `param` or message, retries the same request with a single image, caps later requests in the same run at one image, and reports the downgrade as a job warning instead of failing.
- Added the GPT Image 2.5 `xhigh` and `max` quality tiers to the accepted `quality` values, which the runner previously rejected locally before the request reached the service.
- Added per-job model-tier guidance so the orchestrating agent assigns `gpt-image-2.5-sunburst` to hero, high-detail, and identity-preserving edit jobs while bulk batch members stay on the default speed tier, and escalates a single job on a quality-driven review failure instead of rewording alone.
- Added the producing model and a quality-tier escalation option to the image worker's structured report, so a parent agent can see silent model fallback and act on precision shortfalls.
- Added a per-run resolved-model memo so the first job that finds a working model in the configured chain spares every later job in that run a repeated failed probe, while a job that names its own `model` or `models` keeps its requested order and its deliberate quality-tier escalation.
- Added isolated tests for the single-image downgrade, for upstream errors that carry only an error `type`, and for resolved-model reuse across jobs.

### Changed

- Bumped `ekko-image-gen` to `0.1.15`.
- Documented that some OpenAI-compatible gateways ignore `size` entirely, returning fixed dimensions and orientation regardless of the requested preset, and instructed the generate skill to report saved dimensions and check `sizeMatched` before claiming a ratio or resolution.

### Fixed

- Classified upstream errors that supply only `error.type` without `error.code`, so gateway responses such as a bare `model_not_found` type are recognized as model-availability failures instead of relying on message-pattern matching alone.
## 2.1.3 - 2026-07-20

### Added

- Added a dependency-free `preview-image.mjs` helper that serves one to four accepted images through tokenized `http://127.0.0.1` URLs and expires automatically after 15 minutes.
- Added isolated preview tests for path and image validation, loopback-only serving, tokenized routes, security headers, detached child startup, and the guarantee that no browser or system viewer is launched.

### Changed

- Bumped `ekko-image-gen` to `0.1.14` and made absolute paths plus temporary Ctrl/Cmd-clickable HTTP preview links the default user-facing result after parent-agent visual acceptance.
- Kept runner `fileUrl` and `directoryUrl` values as compatibility metadata while removing them as the primary click action.

### Fixed

- Replaced non-functional terminal `file://` actions with ordinary loopback HTTP links without automatically popping open a browser, image editor, or system viewer.

## 2.1.2 - 2026-07-20

### Changed

- Bumped `ekko-image-gen` to `0.1.13` and made `Read` previews plus absolute paths the primary portable image results.
- Documented local `file://` image and directory links as host-dependent convenience links rather than guaranteed terminal actions.

### Fixed

- Removed the misleading claim that terminal users can normally Ctrl+click local image links, and instructed the generate skill to offer a platform opener only after an explicit user request.

## 2.1.1 - 2026-07-20

### Changed

- Bumped `ekko-image-gen` to `0.1.12` so version-cached installations receive the portable plugin-root runner path.

### Fixed

- Used the load-time `${CLAUDE_PLUGIN_ROOT}` placeholder in the generate skill and image worker runner commands, instead of relying on an unavailable Bash `$CLAUDE_PLUGIN_ROOT` environment variable that Git Bash resolved under its installation directory.

## 2.1.0 - 2026-07-20

### Added

- Added `ekko-image-gen@zaunekko`, an OpenAI-compatible image generation plugin with one skill command for text-to-image and pasted-reference image editing against localhost or third-party HTTPS endpoints.
- Added context-aware output placement, clickable local file and directory links, direct Claude Code image inspection, bounded parallel leaf workers, parent-agent visual acceptance, and targeted retries.
- Added a dependency-free Node.js runner with JSON/multipart routing, remote-reference host download, collision-safe writes, API-key redaction, partial-success reporting, and a cross-process global concurrency semaphore.
- Added provider-defined model fallback with `gpt-image-2` as the public default, UI-derived aspect-ratio and 1K/2K/4K presets, and actual output-dimension reporting when upstream pixels differ from the requested tier.
- Added isolated tests for generation, image editing, minimal and advanced configuration, output links, collision handling, model fallback, size presets, concurrency limiting, partial success, provider extensions, and secret redaction.
- Added provider-cap-aware logical image counts through optional `maxImagesPerRequest`, automatic bounded follow-up after short responses, serial within-job request splitting, deterministic multi-file naming, per-request usage records, and preservation of files from partially completed jobs.

### Changed

- Bumped `ekko-image-gen` to `0.1.11` so user-scope version-cached installations receive bounded Images API JSON response streaming, non-empty environment override handling, scalar-reference normalization, bounded output downloads, multi-image auto-adaptation, the standard GPT Image request shape, streamed input and timeout limits, official multi-reference multipart fields, 16-aligned presets, secure endpoint validation, strict output-image validation, intra-response partial-file preservation, precise model-fallback classification, correct environment model precedence, and public marketplace documentation.

### Fixed

- Preserved configured aspect-ratio and resolution defaults when a job overrides only one size component, instead of silently falling back to `1:1` or `1k`.
- Stream-limited Images API JSON response bodies before parsing, deriving each request limit from `maxOutputBytes`, request count, base64 expansion, and a bounded metadata allowance; oversized responses fail once with `response_too_large` instead of retrying or switching models.
- Ignored empty or whitespace-only `EKKO_IMAGE_GEN_*` overrides so unfilled shell templates cannot replace valid local JSON endpoint, API-key, or advanced settings.
- Preserved scalar `images` and `referenceImages` values as one-element reference lists instead of silently routing those jobs to text generation.
- Bounded generated base64 images and streamed image-URL downloads with the configurable `maxOutputBytes` limit.
- Returned files already written from an upstream response when a later item in that same response fails decoding, downloading, or writing, reporting the job as `partial` with usage and item-index diagnostics.
- Limited 400/404/422 model fallback to explicit model error codes or strict model-unavailability wording, so content-policy and ordinary parameter errors are not resubmitted to later models.
- Kept request timeouts active until JSON or image response bodies finish streaming, so a server cannot hold a global slot indefinitely after sending headers.
- Rejected non-loopback plain HTTP API endpoints before any bearer key, prompt, or reference image can be transmitted.
- Rejected base64 and URL output payloads whose bytes are not a supported image format instead of writing mislabeled PNG files.
- Made a non-empty `EKKO_IMAGE_GEN_MODEL` override replace a persisted JSON `models` list unless the plural environment override is also set.
- Sent multiple edit references through repeated `image[]` multipart fields while preserving the established single-reference `image` compatibility path.
- Changed the `3:4` and `4:3` 1K presets to `1024x1360` and `1360x1024`, keeping both dimensions divisible by 16 for GPT Image 2 compatibility.
- Omitted the legacy `response_format` field from standard GPT Image generation and edit requests while retaining support for both `b64_json` and URL responses.
- Enforced `maxInputBytes` while streaming chunked remote reference images, aborting before an oversized response can be fully buffered in memory.
- Fixed Windows `commit-commands` wrapper tests to prefer Git Bash from the active Git installation instead of the WSL `bash.exe` shim, while preserving the literal subprocess calls introduced by CodeQL hardening.

## 2.0.3 - 2026-07-17

### Added

- Added a `PreToolUse` Bash guard that blocks direct `git commit` and `git.exe commit` calls inside Claude Code, including common Git global-option forms such as `git -C <path> commit`, so commits cannot bypass dynamic attribution.
- Extended the guard to known Playwright `browser_run_code_unsafe` tool names, blocking observable local-process commit creation and attribution-wrapper execution while leaving normal browser automation and explicit no-commit Git preparation paths available.
- Added `--claude-state-file <path>` to the attribution wrapper for strict detached-session binding; invalid explicit state fails before Git and never falls through to another concurrent session.

### Fixed

- Restored the canonical `claude.ai/code` commit attribution, dynamic current-model/effort rendering, and the requested blank separator when Claude supplies an alternate generated marker, omits `Model:`, or produces no attribution block.
- Changed detached model fallback order to prefer `ANTHROPIC_MODEL` over a low-information settings alias such as `opus` when transcript and SessionStart state are unavailable.

## 0.2.0 - 2026-07-14

### Added

- Added `commit-commands@zaunekko`, a same-name third-party compatibility distribution derived from Anthropic's official `commit-commands` plugin.
- Added per-session model capture, transcript-first model resolution, byte-preserving attribution rendering, and a fail-closed Git commit wrapper.
- Added optional effort metadata from the active `CLAUDE_EFFORT`, with user settings fallback, as a compact suffix on the `Model:` line.
- Added isolated Node.js tests for hooks, resolver, renderer, Git commits, cleanup, existing Git hook failures, and local-only `commit-push-pr` sequencing.
- Added a deterministic `clean_gone` planner/apply script with SHA-256 state validation, explicit confirmation, exact ref/worktree matching, and safety coverage for dirty, locked, current, and unpreserved branches.
- Added Apache-2.0 licensing and detailed upstream provenance for the entire `plugins/commit-commands/` directory.
- Added a documentation center with installation, plugin authoring, layout, troubleshooting, and `commit-commands` user guides.
- Added Simplified Chinese, English, Traditional Chinese, Japanese, and Korean README navigation plus localized contribution, security, conduct, support, and `commit-commands` documentation.
- Added GitHub Issue forms, a Pull Request template, support and security policies, a Code of Conduct, and an automated validation workflow.

### Changed

- Documented the compatibility-distribution exception to the normal `ekko-<specific-purpose>` naming convention.
- Updated marketplace, layout, contribution, development, and mixed-license documentation.
- Consolidated model and effort metadata into `Model: <model> [effort]` while removing legacy standalone `Effort:` lines.
- Separated the Claude Code attribution marker from the compact `Model:` line with a blank line.
- Reworked the marketplace README in the `codex-plugins` information style while translating commands, scopes, hooks, validation, reload, and trust guidance to current Claude Code behavior.
- Documented in-session `/plugin` installation, copyable Agent-assisted installation, CLI scope control, the distinction between marketplace and installed-plugin updates, and `/reload-plugins`.
- Changed `commit-commands` to `2.0.0` and replaced immediate forced gone-branch cleanup with a plan → explicit confirmation → digest-validated apply protocol.
- Removed `ekko-plugin-scaffold` from the active marketplace catalog while retaining its directory as an explicitly unlisted historical layout example.
- Hardened validation with SHA-pinned GitHub Actions, exact Node.js/Python/Claude Code dependencies, catalog-derived active-plugin checks, Windows cleanup coverage, repository link/YAML/LF/mode checks, and a root `.gitattributes` policy.

### Fixed

- Removed locale-dependent `[gone]` parsing, regular-expression branch matching, whitespace-truncated worktree paths, unconditional `git worktree remove --force`, and branch deletion after worktree-removal failure from `clean_gone`.

- Fixed real Claude Code sessions writing `Model: unknown` when `CLAUDE_ENV_FILE` did not propagate `CLAUDE_COMMIT_COMMANDS_STATE_FILE`; the resolver now derives the isolated state path from `CLAUDE_CODE_SESSION_ID` as a safe fallback.
- Added the user's configured default `model` as the final fallback after transcript and SessionStart resolution; when all sources are unavailable, remove the attribution `Model:` line instead of writing `unknown`.
- Replaced embedded control bytes in the JavaScript validation regexes with explicit Unicode escapes so source files remain plain text.

## 0.1.0 - 2026-07-08

### Added

- Initial Claude Code marketplace scaffold.
- Marketplace catalog at `.claude-plugin/marketplace.json`.
- Temporary installable plugin scaffold named `ekko-plugin-scaffold`.
- Plugin manifest at `plugins/ekko-plugin-scaffold/.claude-plugin/plugin.json`.
- Placeholder directories for future skills, agents, hooks, and scripts under `plugins/ekko-plugin-scaffold/`.
- Marketplace-oriented README, license, privacy status, and contribution notes.
