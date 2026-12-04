# Changelog

## [0.1.66] - 2026-12-04

- Sync from monorepo packages/egress


## [0.1.65] - 2026-12-04

- Sync from monorepo packages/egress


## [0.1.64] - 2026-11-06

- Claude plugin MCP defaults: ``mcp.tokensaver.cloud`` /
  ``mcp-gateway.tokensaver.cloud`` (ADR-023). Persist
  ``TOKENSAVER_MCP_URL`` / ``TOKENSAVER_GATEWAY_URL`` in setup env.


## [0.1.63] - 2026-11-06

- ADR-023 / D9: SaaS defaults use ``api.tokensaver.cloud`` (DP ingest) and
  ``control.tokensaver.cloud`` (auth, loops, agentic-events). New
  ``TOKENSAVER_CONTROL_URL``; DP ingest hosts remap to CP automatically.
- Publish body-integrity + gateway ``budget-precheck`` MITM paths from monorepo.
- NO_PROXY includes ``*.tokensaver.cloud`` (keeps legacy ``*.fr``).
- MITM: open upstream TLS only after authorize / budget / body-integrity.


## [0.1.62] - 2026-10-21

- Auth: virtual keys only (``tsv_…``). Signup/login mint via ``POST /gateway/virtual-keys``; legacy ``ts_…`` rejected.

## [0.1.57] - 2026-10-09

- ``unproxy --sh`` is eval-safe: skip ASCII banner on stdout (and whenever
  stdout is not a TTY) so ``eval "$(tokensaver-egress unproxy --sh)"`` only
  receives ``unset`` lines.

## [0.1.56] - 2026-10-08

- ``tokensaver-egress stop`` now also clears persisted proxy env: Claude
  ``settings.json``, VS Code ``claudeCode.environmentVariables``, shell rc
  snippets, and neutralizes ``client-env.sh`` (fixes ``ECONNREFUSED`` after a
  dead proxy). Use ``--keep-env`` for process-only stop.
- ``unproxy --sh`` also unsets ``NODE_EXTRA_CA_CERTS`` / capture OTEL hooks vars.

## [0.1.55] - 2026-10-08

- Patch sync from monorepo (auto-bump on OSS mirror).

## [0.1.54] - 2026-10-08

- Stamp active Claude ``session_id`` onto MITM egress audits (and agentic API
  envelopes with tokens/cost) so FinOps / Complet can join LLM $ to Projets.
- OTEL capture falls back to the last hook session when the header is missing.


## [0.1.53] - 2026-10-07

- Fix Claude hook ``session_id`` extraction: a ternary precedence bug dropped
  top-level ``session_id`` whenever ``session`` was not a dict, so agentic
  events were stored without a session key (Trace artefacts / causal graph empty).

## [0.1.52] - 2026-10-07

- **Claude capture side-channel** (agentic graph P0): local HTTP on ``:8789``
  (``EGRESS_CAPTURE_PORT``) with ``POST /hooks`` (fail-open) and OTLP relay
  ``POST /v1/logs|metrics|traces``. Common envelope + per-session ``seq``.
- ``tokensaver-egress claude`` / Claude ``settings.json`` inject OTEL endpoint +
  ``TOKENSAVER_CLAUDE_HOOKS_URL``. Plugin hooks forward via ``forward-capture.sh``.
- API captures dual-write agentic envelopes when a Claude ``session_id`` is known.
- Port **8789** avoids clash with local MCP HTTP (8787) / gateway (8788).

## [0.1.51] - 2026-10-07

- Setup persists a pasted/replaced API key to ``~/.tokensaver-egress/env``
  immediately (no longer lost if you quit before the end of guided setup).
- ``status`` reloads the key from that file (source of truth), not a stale
  in-memory value from the interactive session.

## [0.1.50] - 2026-10-07

- ``tokensaver-egress stop`` now frees the egress port even when the proxy was
  started with ``serve`` (or scripts), not only auto-proxy from ``claude`` /
  ``vscode`` / ``run``. Stops via ``serve.pid`` / ``auto-proxy.pid`` and listeners
  on ``EGRESS_PORT`` (default 8888).

## [0.1.49] - 2026-10-03

- Loop precheck ``LOOP_TERMINAL`` no longer bricks Claude / VS Code authenticate:
  the stale ``current-loop.env`` stamp is cleared and the LLM call is allowed.

## [0.1.48] - 2026-10-03

- ``tokensaver-egress vscode`` finds the editor without ``code`` on PATH: bundled
  CLI inside ``Visual Studio Code.app`` / ``Cursor.app`` (system and user
  Applications folders, including extra macOS volumes), then ``open -na`` as fallback.
- Guided setup end: choose Claude CLI, VS Code / Cursor, **proxy only**
  (``serve`` — traces), or skip.

## [0.1.47] - 2026-10-03

- **VS Code + shell proxy setup:** ``setup`` asks Claude CLI / VS Code / both, then
  writes ``HTTPS_PROXY`` + ``NODE_EXTRA_CA_CERTS`` to ``~/.claude/settings.json``,
  VS Code ``claudeCode.environmentVariables``, and an optional guarded ``~/.zshrc``
  snippet (loads ``client-env.sh`` only while the proxy port is listening).
- New commands: ``tokensaver-egress vscode`` (keeps proxy running), ``launch``
  (setup preference), ``ide`` (write settings without launching).
- ``unproxy --ide`` strips Claude / VS Code / shell snippets.
- Skip Claude ``settings.json`` proxy injection when TokenSaver **route**
  (``ANTHROPIC_BASE_URL``) is already set.

## [0.1.46] - 2026-09-26

- Sync / patch release from monorepo (OSS auto-bump).

## [0.1.45] - 2026-09-26

- Sync / patch release from monorepo (OSS auto-bump).

## [0.1.44] - 2026-09-26

- Docs / wizard: **Quick start** with one-shell (``claude``) and two-shell
  (``serve`` + ``claude --no-start``); TOKENSAVER ASCII banner in README;
  ``--loop`` no longer the default path. (0.1.42–0.1.43: OSS auto-bumps)

## [0.1.41] - 2026-09-26

- Guided setup: **Log in to an existing account** (email + password) →
  ``POST /auths/signin`` then ``POST /api-keys`` to mint an egress ``ts_…`` key
  (no console paste required for password accounts).
- Menu: (1) create account · (2) **log in** (default) · (3) paste key · (4) open browser.
- Enterprise mode: login + paste (public signup still hidden).
- Docs: README **Quick start** leads with two terminals (`serve` + `claude --no-start`);
  ``--loop`` no longer pushed as the default path.
- Docs: README account section, runbook, identity V2, PyPI release notes.

## [0.1.40] - 2026-09-26

- Sync / patch release from monorepo (pre-login wizard).

## [0.1.37] - 2026-09-20

- Sync from monorepo packages/egress


## [0.1.36] - 2026-09-20

- Guided setup: **create a free TokenSaver account** from the CLI (name, email,
  password) via ``POST /auths/signup`` with ``create_key=true`` — no need to open
  the console first. Also offers paste-key and open-browser fallbacks.
- Docs: README signup steps + troubleshooting ``verification_failed`` / Developer
  workspace; monorepo runbook §2.1 / §2.2 aligned.

## [0.1.35] - 2026-09-20

- « N tours » labs: mandatory ``tokensaver_loop_iteration`` after **each** tour
  (continue/stop). Ban batching all writes then a single end (was showing 1/N).

## [0.1.34] - 2026-09-20

- Lab ``/goal`` labels (``three_steps == 1``, file tours): start **without**
  ``metric_key``; always end ``work_complete``; never invent metrics or retry
  ``goal_met`` after a successful close. Hook text updated to match.

## [0.1.33] - 2026-09-20

- Remove the Stop hook that injected ``additionalContext``. Claude Code treats
  that as « continue », so ``/goal`` reopened a second Boucle and rewrote the lab.
  Start/end stay in the skill only. Skill: one ``/goal`` = one Boucle; retry
  start once on timeout; never backfill with a second loop.

## [0.1.32] - 2026-09-20

- Skills/hooks: default ``tokensaver_loop_end`` to ``work_complete`` for Claude
  ``/goal`` file labs; ban ``goal_met`` without ``metrics`` (prevents
  ``METRIC_MISSING`` / ``verification_failed`` while Claude shows Goal achieved).

## [0.1.31] - 2026-09-20

- Silent Boucles for Claude users: skill rewrite (no MCP in user prompts) +
  hooks ``UserPromptSubmit`` / ``UserPromptExpansion`` (``/goal``) inject
  start/iterate/end reminders; ``Stop`` reminds to close an open stamp.
- Hook scripts ``remind-boucle.sh`` / ``remind-close-boucle.sh``; hooks.json
  uses the official nested ``hooks`` schema.

## [0.1.30] - 2026-09-20

- Claude skills: egress-aware auto BusinessLoops — start when implementing behind
  egress (or on ``MISSING_LOOP_ID``), reuse ``claude --loop`` stamp, iterate +
  precheck, end clears ``current-loop.env``. Updated ``agentic-loops``,
  ``close-loop``, ``mcp-tools``, ``onboarding``, and ``/loop`` command.

## [0.1.29] - 2026-09-19

- **Fix:** ``setup`` / ``serve`` now prefer ``TOKENSAVER_API_KEY`` +
  ``TOKENSAVER_INGEST_URL`` from ``~/.tokensaver-egress/env`` over a leftover
  shell export (monorepo ``.env`` / Cursor), so changing the key in setup
  actually takes effect.

## [0.1.28] - 2026-09-19

- Skills: clearer end/verification rules (metrics / ``work_complete`` /
  ``stop_signal``) to avoid dual-evaluator ``CLIENT_CLAIM_IGNORED_NO_METRIC``.

## [0.1.27] - 2026-09-19

- Claude-managed Boucles: skills ``tokensaver-agentic-loops`` +
  ``tokensaver-close-loop`` (MCP start/end — no user ``tokensaver loop``).
- ``tokensaver_loop_start`` stamps ``~/.tokensaver-egress/current-loop.env``;
  ``serve`` hot-reloads that file per capture (no ``serve --loop`` required).
- ``install-skills --force`` prefers in-tree plugin over an older wheel.

## [0.1.26] - 2026-09-19

- Keep ``loop_id`` / ``loop_iteration`` inside ``attrs`` as well as top-level when
  shipping ingest (older API schemas that omit top-level ``loop_id`` no longer
  lose the Boucle link). Pair with platform ingest schema that declares these
  fields on ``EgressRecord``.


## [0.1.25] - 2026-09-19

- **Fix:** egress audits were ingested **without** ``loop_id`` → Boucles stayed at
  ``iters: 0`` while Flux showed Anthropic captures. ``_loop_from_headers`` skipped
  the ``TOKENSAVER_LOOP_ID`` env fallback when headers were empty/None; tunnel /
  HTTP-forward paths never stamped. Now always fall back to env, stamp in
  ``AuditSink.record``, and attach on tunnel/http_forward.


## [0.1.24] - 2026-09-19

- **Fix:** ``serve --loop`` created a Boucle + updated ``current-loop.env``
  *before* binding ``:8888``. If an old serve still held the port, ``loop status``
  showed the new loop (iters=0) while Claude hit the old process (often a
  cancelled loop → 403). Now refuse to start when the port is already in use.
- **Fix:** ``serve --loop`` / ``claude --loop`` without ``--goal`` created a
  ``goal_based`` loop that org policy rejects at precheck (``GOAL_REQUIRED``) →
  Claude ``403 Blocked by TokenSaver loop precheck: deny``. Now fail fast with
  a clear error; precheck 403 message includes the reason + restart hint.
- **Docs / UX — residual ``HTTPS_PROXY`` after Claude:** leftover proxy env in the
  parent shell (``source client-env.sh`` or ``--keep-proxy`` then a dead listener)
  makes ``pip``/``curl`` hit ``localhost:8888``. Documented in README + runbook
  §2.1.1; exit hints for ``stop`` / ``unproxy``.


## [0.1.19] - 2026-09-15

- Fix under-counted ``tokens_input`` with Anthropic prompt caching: sum
  ``input_tokens + cache_creation_input_tokens + cache_read_input_tokens``
  (Claude Code often reports ``input_tokens=2`` for the uncached tail only).


## [0.1.18] - 2026-09-14

- MITM: record ``attrs.ttft_ms`` (time to first response body byte after the
  provider request is sent) so the dashboard TTFT KPI works for egress LLM flows.


## [0.1.17] - 2026-09-14

- Fix ``CERT_SIGNATURE_FAILURE`` after CA rotation: purge/reissue host leaf certs
  not signed by the current CA key (``ensure_leaves_match_ca`` on ``serve`` / ``claude``).


## [0.1.16] - 2026-09-14

- ``serve`` refreshes ``client-env.sh`` and prints ``claude --no-start`` (fixes SSL
  when Claude is launched without ``NODE_EXTRA_CA_CERTS``).
- Deduplicate noisy MITM handshake-abort log spam; hint the one-command client launch.
- ``NO_PROXY`` includes ``mcp.tokensaver.fr`` / ``gateway.tokensaver.fr``.


## [0.1.15] - 2026-09-14

- Docs: two-terminal flow (`serve` + ``claude --no-start``) for live proxy logs.


## [0.1.14] - 2026-09-14

- Same as 0.1.13 (OSS auto-bump when ``v0.1.13`` already existed).


## [0.1.13] - 2026-09-14

- ``tokensaver-egress claude`` / ``run``: one-command launch with auto-started proxy
  (no second terminal / no source client-env).


## [0.1.12] - 2026-09-14

- Fix Python 3.10 CI: use ``timezone.utc`` instead of ``datetime.UTC`` (3.11+).


## [0.1.10] - 2026-09-14

- README: public “how it works” principles (client placement, metadata-first, modes, SaaS policies).


## [0.1.9] - 2026-09-14

- Public docs: remove private-repo links; clarify client-only architecture (SaaS holds business logic).


## [0.1.8] - 2026-09-14

- ``tokensaver-egress unproxy`` (+ ``client-unproxy.sh``) to clear ``HTTPS_PROXY``
  after Ctrl+C; stop hint reminds clients so pip/curl are not stuck on a dead proxy.


## [0.1.7] - 2026-09-14

- Detect/fix accidental double-pasted ``TOKENSAVER_API_KEY``; clearer warning on
  policies-bundle ``401 Unauthorized``.


## [0.1.6] - 2026-09-14

- Bundle Claude Code skills (CCR, onboarding, MCP tools) and install via
  ``tokensaver-egress install-skills`` / guided setup — no ``tokensaver-cli`` required.


## [0.1.5] - 2026-09-14

- Interactive guided setup: ``tokensaver-egress setup`` (and menu on bare TTY invoke).
- Walks through API key, ingest URL, MITM CA create/trust, body capture, port; saves ``~/.tokensaver-egress/env`` + ``client-env.sh``.


## [0.1.4] - 2026-09-14

- Expand README: simple how-to, Claude Code / curl examples, troubleshooting.


## [0.1.3] - 2026-09-14

- Bare ``tokensaver-egress`` shows professional help (no auto-serve crash).
- Friendly error when the listen port is already in use.


## [0.1.2] - 2026-09-14

- Show ASCII banner before argparse so ``tokensaver-egress --help`` displays it too.


## [0.1.1] - 2026-09-14

- Show TokenSaver ASCII banner on startup (same logo as CLI; disable with `TOKENSAVER_NO_BANNER=1`).


## [0.1.0] - 2026-09-14

- Initial public release of ``tokensaver-egress`` on PyPI.
- Console entrypoint ``tokensaver-egress`` (``serve``, ``init-ca``).
- Explicit / MITM / transparent capture modes (ACP-4).
