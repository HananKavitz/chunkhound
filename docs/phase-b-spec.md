# Phase B implementation spec — Pluggable OAuth 2 authentication for ChunkHound

Source of truth: <https://github.com/chunkhound/chunkhound/wiki/Pluggable-OAuth-2-authentication-for-ChunkHound-%E2%80%90>
(revision: HananKavitzAmat, 24 Dec 2026). This document is self-contained: a coder
should not need to open the wiki.

Repo state: **Phase A (the auth core, wiki steps 1–3 + 5) is already merged into
`origin/main`** as `2bfa5852` — PR #745 *"feat(auth): provider-agnostic authentication
core (Delivery 1)"*, merged 24 Dec 2026. Base Phase B work on `origin/main`. The local
`auth-core-fix` branch is fully merged and can be ignored; do not branch off it.

---

## 0. How the phase split was determined (read this first)

The wiki labels phases explicitly in section 10 **Development plan**, and also splits
the same work two other ways. All three were reconciled:

| Source | Split | Phase B content |
| --- | --- | --- |
| Section 10 tables | **Phase A** steps 0–3, **Phase B** steps 4–7, **Phase C** steps 8–10, **Phase D** steps 11–12 | steps **4, 5, 6, 7** |
| Section 10 "Delivery split" | 4 deliveries — D1 steps 1,2,3,5 · D2 steps **0,4** · D3 steps **6,7** · D4 steps 8,9,10 | deliveries **2 and 3** |
| Section 5 "Provider wiring" `Phase` column | Now / Later | every row marked **Now** |

**Phase B = wiki steps 4–7**, i.e. `TrueFoundryAuth`, the registry, the configuration
surface, and the LLM wiring — plus the section 5 rows marked *Now* and the section 9
file targets that are not marked deferred. Everything else is out of scope (§7).

Two attribution conflicts are real and are handled explicitly rather than guessed:

- **Step 0** (`fake TrueFoundry server` fixture + Authlib spike) sits in the Phase A
  table, but the Delivery split assigns steps `0,4` to Delivery 2 (*TrueFoundry
  plugin*), and Phase B step 4's own "done when" cannot be met without the fixture.
  → treated as **in scope** here (requirement **R5**), flagged in §8. The Authlib half
  of step 0 is already resolved: the auth-core branch removed Authlib and uses plain
  `httpx` (commit `5944c548`), which the wiki itself sanctions as the fallback.
- **Step 5** (`Registry`) is a Phase B step *and* part of Delivery 1 (*Auth core*),
  and its API already exists on `auth-core-fix` (`chunkhound/auth/registry.py`).
  → the remaining Phase B work is only the sub-item "*truefoundry* registered in
  code"; requirement **R2** records what is already done vs. missing.

---

## 1. What already exists (do not re-implement)

Verified on `origin/main` (`2bfa5852`):

| Path | State |
| --- | --- |
| `chunkhound/auth/base.py` | `AuthProvider` ABC (`get_token` only), `AuthRequiredError`, `login_hint()`. |
| `chunkhound/auth/static.py` | `ApiKeyAuth`. |
| `chunkhound/auth/token_store.py` | `TokenStore`, `TokenRecord`, `has_credential()`, sync + async file locks, atomic 0600 write via `chunkhound.utils.atomic_write.write_json_atomically`. |
| `chunkhound/auth/oauth.py` | `DeviceFlowOAuthProvider` with the three abstract hooks, `EXPIRY_BUFFER_SECONDS = 300.0`, lock → re-read → exactly-one refresh, `rotates_refresh_token`, `allows_non_expiring_tokens`, `RefreshTokenRejectedError`. |
| `chunkhound/auth/registry.py` | `register_auth_provider`, `get_auth_provider`, `registered_auth_providers`, `discover_entry_point_providers`, `UnknownAuthProviderError` (already lists registered names), `ENTRY_POINT_GROUP = "chunkhound.auth_providers"`. |
| `tests/auth/` | `test_auth_core.py`, `test_auth_oauth.py`, `test_auth_token_store.py`. |
| `pyproject.toml` | `httpx>=0.28.1`, `filelock>=3.20.3,<4`. **No `authlib`.** |

Also already shipped and reusable: `chunkhound/utils/atomic_write.py`
(`write_json_atomically`, used by the store), `TokenStore.has_credential()`, and the
sync/async lock pair. Reuse them; do not re-implement.

Missing for Phase B: `chunkhound/auth/truefoundry.py`, the `truefoundry` registry
entry, `resolve_auth`, the three new `LLMConfig` fields + validation, env/CLI flags,
the `truefoundry` LLM provider spec, and the LLM `api_key` wiring.

---

## 2. Interfaces and contracts to honor

**Provider plugin contract** (already shipped — match it exactly)

```python
class TrueFoundryAuth(DeviceFlowOAuthProvider):
    name = "truefoundry"                     # class var; registry key + config value
    rotates_refresh_token = True             # TrueFoundry rotates; default is fine
    async def request_device_code(self) -> Any: ...
    async def poll_token(self, device: Any) -> Any: ...
    async def refresh(self, refresh_token: SecretStr) -> Any: ...
```

- Constructor is inherited: `__init__(self, store: TokenStore, *, expiry_buffer=300.0)`.
  Wire the token store path in `resolve_auth`, not in the provider.
- A hook payload may be a mapping or an object with public attributes; the base class
  normalises `access_token`, `refresh_token`, `token_type`, `scope`, `expires_at` /
  `expires_in`. Return whichever shape is most natural.
- Raise `AuthRequiredError` (or let `RefreshTokenRejectedError` / a 400·401·403
  `httpx.HTTPStatusError` escape) when a refresh is rejected — the base maps it.
- A third-party provider declares the entry-point group in its **own**
  `pyproject.toml`: `[project.entry-points."chunkhound.auth_providers"]`.

**Config keys** (section 4 of the wiki; new fields on `LLMConfig`)

| Field | Type | Meaning |
| --- | --- | --- |
| `auth_method` | `Literal["api_key","oauth"]`, default `"api_key"` | selects the mode |
| `oauth_provider` | `str \| None` | registered name, e.g. `"truefoundry"`; required when `auth_method="oauth"` |
| `oauth_options` | provider-specific mapping | for TrueFoundry: `control_plane_url`, `tenant`, `verification_hosts` |

**Env vars** — existing pattern (`env_prefix="CHUNKHOUND_LLM_"`,
`env_nested_delimiter="__"`, `case_sensitive=False`):
`CHUNKHOUND_LLM_AUTH_METHOD`, `CHUNKHOUND_LLM_OAUTH_PROVIDER`,
`CHUNKHOUND_LLM_OAUTH_OPTIONS__CONTROL_PLANE_URL`,
`CHUNKHOUND_LLM_OAUTH_OPTIONS__TENANT`
(the wiki's example `CHUNKHOUND_EMBEDDING__AUTH_METHOD=oauth` is the embedding
equivalent; only the `llm` ones are Phase B).

**CLI flags** — pattern of `LLMConfig.add_cli_arguments` / `extract_cli_overrides`:
`--llm-auth-method`, `--llm-oauth-provider`, and the oauth options flagged as needed.
Exact names are not pinned by the wiki — see Q6 in §8.

**Token storage contract**: one JSON file per provider, mode `0600`, atomic write,
cross-process `filelock`, re-read after taking the lock. The wiki writes the path as
`~/.chunkhound/auth/provider.json`; see Q3 in §8 (literal file name vs. one file per
provider). Tokens are `SecretStr` / `TokenRecord`; never logged, never in `repr`.

**TrueFoundry protocol** (section 2 of the wiki — implement inside the three hooks):

| Item | Value |
| --- | --- |
| Device authorize | `POST {control_plane}/api/svc/v1/oauth2/device-authorize` body `{"tenantName": ...}` → `deviceCode`, `userCode`, `verificationURIComplete` |
| Token / refresh | `POST {control_plane}/api/svc/v1/oauth2/token` with `grantType` = `device_code` or `refresh_token`, `returnJWT: true` |
| Pending | HTTP **202** while the user has not approved → poll again after the interval |
| Success | `accessToken` (JWT, ~7 days) + `refreshToken`; refresh **replaces** the refresh token and the old one is then rejected |
| Gateway | OpenAI-compatible, `.../api/llm`; models are named `<virtual-account>/<model>` |
| Expiry | refresh 5 minutes before expiry (base class already does this) |
| v1 limit | refresh token is **one-time use**, therefore refreshes must be serialized (base class already does this) |

> Control-plane URL, gateway URL and tenant seen so far are **dev** values. They are
> configuration, never constants. A grep test that no `http(s)://` literal other than
> a non-secret example appears in `truefoundry.py` is a cheap guard.

---

## 3. Requirements

Every requirement below has a wiki source, file target(s), and an acceptance
criterion. Sub-items are numbered `R<n>.<m>`.

### R1 — `TrueFoundryAuth` provider plugin *(wiki step 4)*

> "**`TrueFoundryAuth`.** Three hooks, verification-URL allowlist, shell-free browser
> open." — done when: "Fake-server tests: pending (202) then success, rotation,
> timeout, unsafe URL refused."

| # | Statement | File target | Acceptance criterion |
| --- | --- | --- | --- |
| R1.1 | Three hooks implemented | **new** `chunkhound/auth/truefoundry.py`; export from `chunkhound/auth/__init__.py` | `get_auth_provider("truefoundry")` (R2.2) returns a concrete subclass of `DeviceFlowOAuthProvider` with all three hooks implemented and `name == "truefoundry"`; unit test drives `get_token()` against the fake server end-to-end |
| R1.2 | Verification-URL allowlist | `chunkhound/auth/truefoundry.py` (module-level helper, e.g. `_open_verification_url`) | A verification URL that is not `https`, or whose host is not in the configured/expected allowlist, raises instead of being opened; a `https` allow-listed host is opened. Test uses a non-https URL and an off-list host |
| R1.3 | Shell-free browser open | same module | The URL is opened with `webbrowser.open(...)` or `subprocess` with an argument list — `shell=True` must not appear anywhere in the module; test monkeypatches the opener and asserts it received the URL as a plain string argument |
| R1.4 | Pending → success | same module + shared fixture (R5) | Fake server returns 202 once then the token: test asserts the CLI/provider polls again and stores the tokens |
| R1.5 | Rotation honoured | same module | The refresh response carries a **new** refresh token; test asserts the stored `refresh_token` changed, that the base class did not fall back to reusing the spent token, and that the provider declares `rotates_refresh_token = True` |
| R1.6 | Timeout path | same module | Polling has a bounded deadline and a clear failure (raising `AuthRequiredError` style guidance, not an infinite loop or a bare `Exception`); test drives an always-202 server and asserts the bounded failure. *(Deadline value is not specified by the wiki — see Q8 in §8.)* |
| R1.7 | Protocol endpoints, payloads, model naming | same module | Fake server asserts the exact request path/body: device-authorize POST with `tenantName`; token POST with `grantType` and `returnJWT: true`; 202 handled as pending. No hard-coded control-plane URL, gateway URL or tenant in the module |
| R1.8 | TLS behavior | same module | A TLS failure aborts immediately with a clear message; a corporate CA is honored via the existing `ssl_verify` / `SSL_CERT_FILE` settings *(wiring for this is not in the base class today — see Q7 in §8)* |

### R2 — Registry wiring *(wiki step 5)*

> "**Registry.**`register_auth_provider`, `get_auth_provider`, `truefoundry`
> registered in code." — done when: "Unknown name gives a clear error; a
> test-registered provider resolves. Entry-point discovery last, deferrable."

| # | Statement | File target | Acceptance criterion |
| --- | --- | --- | --- |
| R2.1 | `register_auth_provider` / `get_auth_provider` exist | `chunkhound/auth/registry.py` — **already done** | `tests/auth/test_auth_core.py` covers registration + lookup; nothing to change |
| R2.2 | `truefoundry` registered in code | `chunkhound/auth/registry.py` (import + `register_auth_provider("truefoundry", TrueFoundryAuth)`), or a side-effect-free import in `chunkhound/auth/__init__.py` | After `import chunkhound.auth` (the import the config layer already performs), `get_auth_provider("truefoundry")` returns `TrueFoundryAuth` without any test registering it. Avoid a new hard dependency cycle — guard the import if needed |
| R2.3 | Unknown name → clear error | `chunkhound/auth/registry.py` — **already done** (`UnknownAuthProviderError` lists known names) | `get_auth_provider("nope")` raises with `"truefoundry"` in the message once R2.2 lands; assert the message lists registered names |
| R2.4 | A test-registered provider resolves from config | `chunkhound/auth/registry.py` + config test | A dummy `DeviceFlowOAuthProvider` registered under a test name is selectable via `oauth_provider` and is what `resolve_auth` returns |
| R2.5 | Entry-point discovery is last and deferrable | `chunkhound/auth/registry.py` — API **already done** (`discover_entry_point_providers`) | The discovery function is callable and registers a provider advertised through the `chunkhound.auth_providers` group (test via monkeypatched `entry_points`). It need not run automatically — see Q1 in §8 for whether `resolve_auth` should invoke it |

### R3 — Configuration *(wiki step 6)*

> "**Config.**`LLMConfig` fields with `description` text (the docs generator fails
> without it), the mutual-exclusion validation, env and CLI flags, `resolve_auth`." —
> done when: "Default config unchanged; every contradictory combination in the table
> above raises a clear error."

| # | Statement | File target | Acceptance criterion |
| --- | --- | --- | --- |
| R3.1 | New `LLMConfig` fields **with `description` text** | `chunkhound/core/config/llm_config.py` | `auth_method` (default `"api_key"`), `oauth_provider`, `oauth_options` present; each carries a `description=` (and `json_schema_extra={"docs": ...}` where the generated table needs it; the wiki's deferred embedding fields use the same shape). `uv run python scripts/generate_config_docs.py` passes and the new options render |
| R3.2 | Mutual-exclusion validation, one shared helper | `chunkhound/core/config/llm_config.py` (helper + `@model_validator`), mirrored in `resolve_auth` | Contradictory settings raise a `ValueError` **when the config loads, before any network call**, on the **final merged config** (so cross-layer conflicts are caught): (a) `auth_method="oauth"` + an `api_key` from file/env/CLI; (b) `auth_method="api_key"` (default) + `oauth_provider`/`oauth_options` set; (c) `auth_method="oauth"` with no `oauth_provider`, or an unregistered one. Exactly one method configured is OK |
| R3.3 | Error message contract | same | Message names the fields, the source when known, and the fix, and **never prints a key value**. Shape: `Conflicting authentication settings for llm: auth_method is "oauth" but an api_key is also set (from CHUNKHOUND_LLM_API_KEY). Use one: remove the api_key, or set auth_method to "api_key".` Test asserts message text and asserts the key value is absent |
| R3.4 | Phase-1 limit: the rule applies to the whole `llm` section | same | Roles in one section that would need different methods (e.g. `utility_provider` on an API-key provider + `synthesis_provider` on TrueFoundry OAuth) are **rejected with a clear message**, never guessed at. Test asserts the rejection |
| R3.5 | Env vars and CLI flags | `chunkhound/core/config/llm_config.py` (`load_from_env`, `add_cli_arguments`, `extract_cli_overrides`), `chunkhound/api/cli/parsers/` if a new flag group is needed | `CHUNKHOUND_LLM_AUTH_METHOD=oauth` and the nested `oauth_options` env vars populate the fields; the CLI flags do the same and appear in `--help`. Test drives env + argv through the normal loader |
| R3.6 | `resolve_auth(config)` written now, repeats the check | **new** module (see Q2 in §8 for the location) + used by `chunkhound/llm_manager.py` | `resolve_auth` returns `ApiKeyAuth` for an api-key config and a concrete OAuth provider instance (with a `TokenStore` at the right path) for an oauth config; it re-runs the mutual-exclusion check so a hand-built config cannot bypass it. Same helper is intended for the embedding factory later (out of scope now) |
| R3.7 | Default config unchanged | `chunkhound/core/config/llm_config.py` | Existing configs load with `auth_method == "api_key"` and behave exactly as before; existing config/CLI tests still pass |
| R3.8 | Parametrized contradictory-combination tests | `tests/config/` (e.g. `tests/config/test_llm_auth_config.py`) | One parametrized test per row of the mutual-exclusion table, plus `api_key` from env or CLI combined with `oauth` from a file; each asserts the raised message |

### R4 — LLM wiring *(wiki step 7, plus the "Now" rows of section 5)*

> "**LLM wiring.**`api_key=auth.get_token`, plus the `truefoundry` spec per the
> registry checklist." — done when: "Existing LLM tests pass; requests carry the
> current token after rotation."

| # | Statement | File target | Acceptance criterion |
| --- | --- | --- | --- |
| R4.1 | OpenAI-compatible LLM takes its key from the auth provider | `chunkhound/providers/llm/openai_compatible_provider.py` (`__init__`, client build at ~line 172–189), `chunkhound/llm_manager.py` (`_create_openai_compatible_provider`, `_create_provider`), `chunkhound/core/config/llm_config.py` (`build_provider_config`) | The static `api_key` capture is replaced by `api_key=auth.get_token` (installed `openai` 2.2.0 accepts an async callable and calls it per request, so no client rebuild is needed). Existing LLM tests pass unchanged |
| R4.2 | `truefoundry` LLM provider spec, per the registry checklist | `chunkhound/core/config/provider_registry.py` (+ the touch-points its module docstring lists: `LLMProviderLiteral`, `CLI_PROVIDER_CHOICES`, `NO_DEFAULT_MODEL`/explicit-model behavior, `tests/unit/llm/test_openai_compatible_provider.py` `SPECS`, `tests/unit/test_provider_registry.py` invariants, `site/src/components/configurator/providers.ts` + `icons.ts`, `scripts/generate_site_provider_catalog.py`, `site/src/content-src/configuration.template.md`, `CHANGELOG.md`) | New `OpenAICompatibleSpec` with an **overridable base URL** and **no baked-in model names** (models are `<virtual-account>/<model>`, so an explicit `llm.model` is required — fail at config-consumption time, the existing pattern). `uv run pytest tests/unit/test_provider_registry.py tests/unit/llm/test_openai_compatible_provider.py tests/site/test_configurator_catalog_drift.py` passes; the generated catalog is regenerated by the script, not hand-edited |
| R4.3 | Sync availability checks use the stored credential | `chunkhound/core/config/llm_config.py` (`get_missing_config_for_roles`, `_provider_requires_api_key`, `is_provider_configured`) + `chunkhound/core/config/config.py` (`validate_*` at ~line 772–812) | When `auth_method="oauth"`, the missing-config check asks whether a stored credential exists (`TokenStore.has_credential()`) and **never triggers a network refresh**. Test: `auth_method="oauth"` + a stored token ⇒ empty missing-config list and zero HTTP calls (a `MockTransport` that would fail the test on any request) |
| R4.4 | Existing LLM tests pass | — | The pre-existing LLM provider/manager tests pass on the change |
| R4.5 | Requests carry the current token after rotation | `chunkhound/providers/llm/openai_compatible_provider.py` + tests | After the stored token is rotated (or forced past the 5-minute buffer), the next request's `Authorization` header carries the **new** token and a single refresh happened. Verified through the fake server / a stubbed transport |

### R5 — Fake TrueFoundry server fixture *(wiki step 0; attribution flagged — see §0)*

> "**Prep and spike.** Branch, add `authlib` and `filelock`, build the fake
> TrueFoundry server as a shared test fixture." — done when: "Fixture works and the
> Authlib decision is made."

| # | Statement | File target | Acceptance criterion |
| --- | --- | --- | --- |
| R5.1 | Shared fake server fixture | `tests/auth/` fixture module (e.g. `tests/auth/conftest.py`) or `tests/fixtures/` | A reusable fake that serves `POST .../oauth2/device-authorize` and `POST .../oauth2/token`, using `httpx.MockTransport` (the wiki: "Only the TrueFoundry server is faked"), supporting: pending 202 then success, rotation, rejection of a spent refresh token, an unsafe verification URL, and an always-pending variant for the timeout test. Reused by R1's tests and available to the Phase C CLI tests |
| R5.2 | Authlib decision recorded | `pyproject.toml` / a comment | Already resolved upstream in PR #745: **Authlib is not used**; plain `httpx` plus the hand-written base class. Do not add `authlib` back. `filelock` is already a dependency. No code change expected |

---

## 4. Test obligations drawn from wiki section 8, mapped

Only these section-8 bullets belong to Phase B (the rest need Phase C/D pieces):

| Section 8 bullet | Covered by |
| --- | --- |
| Default `api_key` mode behaves as before | R3.7, R4.4 |
| Contradictory config, parametrized (incl. env/CLI vs file, oauth without provider, unknown provider); message names fields + fix, never the key | R3.2, R3.3, R3.8 |
| Device flow: authorize, pending (202), token; stored file is 0600 | R1.4, R5.1 (the 0600 assertion already lives in `tests/auth/test_auth_token_store.py`) |
| Refresh rotation: old refresh token rejected after use; concurrent refreshes happen exactly once | R1.5, R5.1 |
| A provider registered via the registry or an entry point works from config | R2.4, R2.5 |
| A non-https or non-allow-listed verification URL is refused | R1.2 |
| Tokens never appear in logs or `repr` | R3.3; base-class behavior already tested in `tests/auth/` — extend to the TrueFoundry path |
| LLM requests carry the current bearer token after rotation | R4.5 |
| Auth is resolved per role: LLM on `oauth` next to embedding on `api_key` works | R3.4 (llm-section limit) + a test that the two sections resolve independently |
| **Not** Phase B: expired refresh token → clean error with login hint and no prompt | wiki step 9 = Phase C |
| **Not** Phase B: manual login against a real TrueFoundry deployment, forced expiry | wiki step 11 = Phase D |

Gates named by the wiki (section 8): `make lint`, `uv run mypy chunkhound`, smoke
tests, then the full suite. Note for this container: the native-extension/contract
family needs `--noconftest` and a full `pytest tests/` is not available locally — see
the `chunkhound-development` skill before quoting a test count.

---

## 5. Out of scope (do not implement — other phases)

**Phase A (steps 0–3) — done, merged to `origin/main` as `2bfa5852`:** `AuthProvider` / `AuthRequiredError`
/ `ApiKeyAuth`; token store (0600, atomic write, file lock); `DeviceFlowOAuthProvider`
(expiry buffer, locking, one refresh under concurrency, login hint on expiry).

**Phase C (steps 8–10):**
1. Step 8 — **CLI** `chunkhound auth login|status|logout`, incl. the new
   `chunkhound/api/cli/commands/auth.py`; browser open, user-code printing, token
   storage; `status` shows who is signed in and the expiry; `logout` removes the file.
2. Step 9 — **Non-interactive path**: expired login gives a clean error with the login
   hint; no prompts and no `print()` in any MCP code path (a stdio MCP server must
   never block).
3. Step 10 — **Documentation**: the `/docs/authentication/` page
   (`site/src/pages/docs/authentication.md` + `site/src/lib/nav.ts` + a pointer from
   `configuration.template.md`), the worked `AcmeSSO` example as a real file
   (`examples/auth/acme_provider.py`) with a test against the fake server, the CLI
   reference including `auth`, the site provider catalog for docs, and the local site
   build (steps 10a–10e).

**Phase D (steps 11–12):** quality gates + the manual test against the **real**
TrueFoundry deployment (login, an LLM synthesis call through the MCP server, forced
token expiry to confirm silent refresh), and the PR.

**Explicitly deferred on the wiki (section 3 "LATER", section 5 "Later", section 12):**
4. `EmbeddingConfig` fields (`auth_method`, `oauth_provider`, `oauth_options`) and
   `chunkhound/core/config/embedding_config.py` / `embedding_factory.py`.
5. OpenAI-compatible **embedding** provider wiring (`providers/embeddings/openai_provider.py`).
6. **Rerank** wiring — raw `httpx` per-request header, and the VoyageAI SDK client
   rebuild (the SDK accepts only a static string).
7. Making `resolve_auth` serve the embedding factory.
8. **Non-interactive OAuth for CI / service accounts** — API-key mode covers CI.
9. Production gateway / control-plane URLs and any real tenant name.
10. A TrueFoundry token for embedding or rerank endpoints (no such endpoints exist).

**Also out of scope for Phase B:** adding `authlib`; touching
`chunkhound/api/cli/commands/` (create the auth command only in Phase C);
`chunkhound/providers/embeddings/*`; unrelated refactors or new abstractions beyond
what R1–R5 need.

---

## 6. Coverage matrix (statement → requirement)

| ID | Wiki statement (section) | Requirement |
| --- | --- | --- |
| B1 | Phase B step 4: `TrueFoundryAuth`, three hooks, allowlist, shell-free open | **R1** |
| B2 | Phase B step 4 "done when": fake-server tests — pending 202, success, rotation, timeout, unsafe URL refused | **R1.4–R1.6, R1.2** |
| B3 | Phase B step 5: registry `register_auth_provider` / `get_auth_provider`, `truefoundry` registered in code | **R2** |
| B4 | Phase B step 5 "done when": unknown name clear error, test-registered provider resolves, entry-point discovery last/deferrable | **R2.3–R2.5** |
| B5 | Phase B step 6: `LLMConfig` fields + description text, mutual-exclusion validation, env and CLI flags, `resolve_auth` | **R3** |
| B6 | Phase B step 6 "done when": default config unchanged, every contradictory combination raises a clear error | **R3.2, R3.7, R3.8** |
| B7 | Phase B step 7: `api_key=auth.get_token` + `truefoundry` spec per the registry checklist | **R4.1, R4.2** |
| B8 | Phase B step 7 "done when": existing LLM tests pass, requests carry the current token after rotation | **R4.4, R4.5** |
| B9 | §2 protocol table (endpoints, `tenantName`, `grantType`, `returnJWT`, 202, ~7-day token, one-time refresh token, `<virtual-account>/<model>`, dev values are config) | **R1.7, R1.5** |
| B10 | §4 config field table + example JSON; §4 env-var pattern | **R3.1, R3.5** |
| B11 | §4 mutual-exclusion table (4 rows), cross-layer catch, one shared check, message contract, Phase-1 section limit | **R3.2, R3.3, R3.4** |
| B12 | §5 row: OpenAI-compatible **LLM** → `api_key=auth.get_token` (Now) | **R4.1** |
| B13 | §5 row: LLM provider `truefoundry` → new `OpenAICompatibleSpec` per the registry checklist, overridable base URL, no baked-in models (Now) | **R4.2** |
| B14 | §5 row: sync availability checks look for a stored credential and never refresh (Now) | **R4.3** |
| B15 | §7 security notes that constrain Phase B code: allowlist/https-only/shell-free open, 0600 + atomic write, lock-then-re-read, TLS abort, no token logging, no `print()` in MCP | **R1.2, R1.3, R1.8, R4.3** (+ already-shipped base/token store) |
| B16 | §8 test bullets that need only Phase B pieces | **§4 of this document** |
| B17 | §9 file targets not marked deferred: `chunkhound/auth/{…,truefoundry}.py`, `core/config/{llm_config,provider_registry}.py`, `llm_manager.py`, `providers/llm/openai_compatible_provider.py`, `resolve_auth` written now, `pyproject.toml` deps, CLI parser, `CHANGELOG.md`, docs/site provider catalog | **R1, R2.2, R3.1, R3.5, R3.6, R4.1, R4.2, R5.2** |
| B18 | §10 delivery split, Delivery 2 (steps 0, 4) and Delivery 3 (steps 6, 7); "contract first" stub PR owned by Delivery 1; integration = steps 11–12 | **R1–R5** (planning notes, not separate requirements — see §0; the stub PR is done: `chunkhound/auth/base.py` + registry signatures exist) |

Everything in §5 (Out of scope) is deliberately **uncovered** and must stay that way.

---

## 7. Interface decisions the implementer must not re-litigate

- Depend on `AuthProvider`, never on a concrete class; consumers call
  `await auth.get_token()` per request.
- One `resolve_auth(config)` helper shared by the LLM manager and (later) the
  embedding factory; it returns `ApiKeyAuth` or the registered OAuth provider.
- `auth_method` defaults to `"api_key"` — backward compatibility is a requirement,
  not a nicety.
- The `truefoundry` LLM provider is selected with `llm.provider = "truefoundry"`;
  `llm.base_url` must remain overridable (per-deployment gateway URL).
- The mutual-exclusion rule is a **config error raised at load time, on the final
  merged config**, before any network call — CLI, index and MCP fail identically.

---

## 8. Open questions / ambiguities (flagged, not guessed)

| # | Question | Impact | Suggested default |
| --- | --- | --- | --- |
| Q1 | Does `resolve_auth` (or config load) invoke `discover_entry_point_providers()` automatically? The wiki says "Entry-point discovery last, **deferrable**" but also shows a third-party provider "works from config". | Decides whether a third-party package works with zero ChunkHound changes | Wire an explicit, cached discovery call in `resolve_auth` behind a try/except that never breaks the built-in path; keep the raw function exported for tests |
| Q2 | Where does `resolve_auth` live? §9 lists it under the **Config** row (`core/config/…`), while §3's diagram puts it inside the new `chunkhound/auth` package. | Import cycles and review noise | Put it in the auth package (it is auth logic and needs the registry) and re-export for config consumers; confirm with the reviewer |
| Q3 | Token file name: the wiki writes `~/.chunkhound/auth/provider.json`, but `chunkhound auth logout truefoundry` and "one file per provider" imply a per-provider name. | Wrong file ⇒ logout leaves credentials behind and two providers collide | One file per provider: `~/.chunkhound/auth/<provider>.json` (0600), created with the directory |
| Q4 | Is the per-role `Phase 1 limit` a hard error only *within* the `llm` section? §4 says roles in one section needing different methods are rejected; §8 wants "LLM on oauth next to embedding on api_key" to work. | Determines whether the common config (oauth synthesis + api-key utility/`base_url`) is allowed at all | Yes — the limit is per section. Flag in the PR body: a single section cannot mix an OAuth provider with an api-key provider sharing the top-level `base_url`/`api_key` |
| Q5 | Is `AuthProvider.login/logout/status` part of the Phase B interface? §3's diagram lists them on the interface, but the shipped `chunkhound/auth/base.py` has only `get_token`, and step 8 (CLI) is Phase C. | If the interface must grow, Phase A code changes too | Keep `AuthProvider` as `get_token` only for Phase B; add login/logout/status as provider methods or module functions **when Phase C needs them**. Do not grow the ABC speculatively |
| Q6 | Exact CLI flag names and whether `oauth_options` is exposed on the CLI at all (the wiki only gives the env example `CHUNKHOUND_EMBEDDING__AUTH_METHOD=oauth`). | User-facing surface | `--llm-auth-method`, `--llm-oauth-provider`, and `--llm-oauth-option KEY=VALUE` (repeatable) if the reviewer wants parity with the env vars |
| Q7 | `oauth_options.verification_hosts` — required, or optional with a safe default? And does the device-flow HTTP client honor `llm.ssl_verify` / `SSL_CERT_FILE`? The base class builds a plain `httpx` client with no TLS configuration. | Security posture; §7 demands both "only allow-listed hosts" and "a corporate CA is honored" | Require `verification_hosts` explicitly (fail closed) and thread the existing `ssl_verify` setting into the provider's HTTP client; if `ssl_verify` cannot be plumbed in Phase B, flag it rather than silently ignoring it |
| Q8 | What is the poll/timeout contract for the device flow (interval source, overall deadline, HTTP 202 vs an error body)? §2 shows "loop every interval seconds" and step 4's "done when" names a timeout test, but no value. | A wrong default hangs `auth login` forever or gives up too fast | Take the interval from the device-authorize response when present, else ~5 s; overall deadline a few minutes; on timeout raise a clear "login not completed" error |
| Q9 | `oauth_options` schema: free-form mapping or a typed model with a `description` (the docs generator needs per-field text)? | Generated config tables and validation quality | A small typed sub-model (`control_plane_url`, `tenant`, `verification_hosts`) with descriptions; it is provider-specific, so a free-form `dict[str, Any]` for other providers is acceptable if the TrueFoundry keys are documented |
| Q10 | Are the site provider catalog, `configuration.template.md` and `CHANGELOG.md` part of Phase B step 7 (they are in the registry checklist the step points to) or Phase C step 10 (docs)? | Scope creep risk in both directions | Include the **mechanical** checklist items required for the drift-guarded catalog test to pass (R4.2); keep the `/docs/authentication/` page and the worked example in Phase C |
| Q11 | `oauth_options` per provider vs. per role: with one flat `oauth_options` on `LLMConfig`, can `utility` and `synthesis` ever use different providers/tenants? | Whether the common "cheap utility model on the same gateway" setup is expressible | No — one section, one method, one option set in Phase 1; document it |

---

## 9. Definition of done for Phase B

1. `chunkhound/auth/truefoundry.py` exists with the three hooks, the allowlist and
   the shell-free open; `truefoundry` is registered in code.
2. `LLMConfig` carries `auth_method` / `oauth_provider` / `oauth_options` with
   description text, the shared mutual-exclusion validator, working env and CLI
   flags, and `resolve_auth`.
3. The OpenAI-compatible LLM path takes its key from `auth.get_token`, and a
   `truefoundry` `OpenAICompatibleSpec` exists with an overridable base URL and no
   baked-in model names.
4. Sync availability checks are credential-based and never refresh.
5. New tests cover R1–R5 and every acceptance criterion above, including the
   negative paths (unsafe URL, contradictory config, unregistered provider, rejected
   refresh, timeout); the pre-existing LLM and auth tests still pass.
6. Nothing in §5 (Out of scope) was touched. Open questions in §8 are either
   resolved in the PR body or explicitly flagged there.
