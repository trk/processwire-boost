---
name: pw-security-audit
description: "Use when auditing ProcessWire modules, hooks, templates, URL endpoints, CLI/MCP handlers, or workflows for exploitable trust-boundary violations, ProcessWire-native security bypasses, selector/SQL injection, RBAC/CSRF/SSRF flaws, business-logic races, or data-isolation leaks."
risk: safe
source: processwire-boost
date_added: "2026-04-08"
---

# ProcessWire Security Audit

Audit ProcessWire applications and modules for **exploitable trust-boundary violations**, access-control gaps, and bypasses of ProcessWire-native security layers (`$input`, `$sanitizer`, `$user`, `$page->viewable()`, `$page->editable()`, `$session->CSRF`, `$database->prepare()`, `$files`, `WireUpload`, `FileValidatorModule`, `WireHttp`).

## Operating Modes & Progressive Disclosure

- **Focused Review (default):** For PRs, single files, or targeted security questions, inspect the relevant trust boundary and ProcessWire-native controls directly without extra ceremony.
- **Full Module / App Audit:** For comprehensive audits, read `references/audit-workflow.md` before hunting to build a surface inventory, track explicit coverage, run independent refutation, and back confirmed findings with bounded local Pest tests.
- **Advanced Threat Domains (load on demand):** Read `references/advanced-threat-domains.md` when the target handles multi-step workflows/bookings/payments (business logic & TOCTOU), multi-tenant or derived data/caches/exports (data isolation & lifecycle), JWT/OAuth/Passkeys/MFA/API keys (federated identity), AI/MCP tool calling, or heavy image/archive/batch processing (resource exhaustion).

## Trust-Boundary & Evidence Rules

- **Require a boundary and concrete outcome:** For every finding, name the lower-trust principal, entry point, broken control, sink, and concrete security impact. Never present a bare checklist deviation, defense-in-depth note, or documented narrow exception as a High/Critical vulnerability without a reachable boundary break.
- **Separate certainty from severity (three verdicts):**
  - `confirmed`: Complete source trace (plus bounded local Pest/CLI proof when locally testable) proving unauthorized access, state change, or disclosure. Only `confirmed` records receive a severity rating, and severity cannot exceed demonstrated impact.
  - `needs_validation`: Source-grounded boundary hypothesis blocked by an external/invisible control (web server/proxy rules, CDN cache policy, IdP policy, production `site/config.php`). **Assign no severity**; name the exact missing fact and safe verification check.
  - `rejected`: Disproved by visible controls, impossible prerequisites, or same-principal self-impact.
- **Bounded local testing only:** Reproduce locally with dummy principals/pages (`vendor/bin/wire test`); never probe live/production endpoints or shared accounts.

## Source-of-Truth References

- **Core CLI:** `php index.php docs get-text Sanitizer`, `Session`, `SessionCSRF`, `Users`, `WireInput`, `WireFileTools`, `WireHttp`, `FileValidatorModule`
- **Core Markdown:** `wire/core/Sanitizer/API.md`, `wire/core/Session/API.md`, `wire/core/WireInput/API.md`, `wire/core/WireFileTools/API.md`, `wire/core/WireDatabase/API.md`

## Phase 1: ProcessWire-Native Bypass & Surface Audit

Check whether code bypasses ProcessWire's native security layers before diving into business logic:
- **Raw PHP superglobals & cookies:** `$_GET`, `$_POST`, `$_REQUEST`, `$_COOKIE`, `$_FILES`, `$_SESSION`, raw `setcookie()`, or raw `header('Location:')` (require `$input`, `WireUpload`, `$input->cookie->set()`, `$session->setFor()`, `$session->redirect()` / `location()`). *Narrow legitimate exceptions:* bounded `php://input` JSON stream, custom `$_SERVER['HTTP_AUTHORIZATION' | 'HTTP_X_*']` headers, low-level binary crypto (`random_bytes`, `hash_hmac`, `hash_equals`), and streaming/IP-pinned HTTP transports.
- **Custom CSRF reinventions:** Hand-rolled CSRF tokens, custom headers, or session token checks duplicating `$session->CSRF`.
- **Raw filesystem / HTTP / escaping calls:** Raw `mkdir`/`rmdir`/`unlink` without `$files` (`limitPath`), raw `curl_init`/`file_get_contents('http...')` instead of `WireHttp` (outside documented IP-pinned/streaming transports), or raw `htmlspecialchars()` / unescaped echo instead of `$sanitizer->entities()`.
- **Access & encoding bypasses:** `$pages->get()`, `$pages->findRaw()`, `$pages->getRaw()`, `include=all`, `include=unpublished`, or `check_access=0` without `$page->viewable()`/`editable()` and explicit output escaping; `MarkupAdminDataTable::setEncodeEntities(false)` without per-cell `$sanitizer->entities()`.
- **Dynamic execution & object injection:** `unserialize()` on untrusted data, `$modules->get($untrusted)` without an explicit allowlist, `$files->render($untrustedPath)` without realpath confinement, or serving untrusted SVG/HTML inline.
- **Defensive guards masking broken wiring:** Redundant `if ($session instanceof Session)` or `$this->wire()?->` on booted core APIs (often hides unwired `new WireSubclass()` or string-keyed `$this->wire('session')`).

## Phase 2: Eight ProcessWire Threat Domains

### 1. Selector Injection & Top-Level `limit=N` Clamping
- Every external value interpolated into `$pages->find()`, `findOne()`, `get()`, `count()`, `findRaw()`, or `$page->children()` MUST pass through `$sanitizer->selectorValue()` (or strict `(int)` cast for IDs).
- Enforce a positive `limit=N` (`N >= 1`) at the **top level** of `$pages->find()`: `limit=0` is unlimited, and nested `limit=` inside `[...]` sub-selectors or `(...)` groups does **not** cap the outer query.

### 2. RBAC, Numeric-String ID Trap, Protected Entities & Parallel Paths
- Enforce `$user->isLoggedin()` and `$user->hasPermission('...')` on custom URL hooks and `Process` actions; verify `$page->viewable()` / `$page->editable()` after `$pages->get()`, `findRaw()`, or `include=all`.
- **Parallel-Path, Hook, Queue & Demo Mode Guards:** Verify the same mutation cannot be reached through a weaker alternate path (AJAX, URL hook, JSON/API endpoint, CLI, or `addHookBefore` order gap). Confirm `queue`/`schedule` background jobs do not leak cross-tenant data while running without request-scoped `$user`, and verify mutating endpoints enforce `$config->demo` when demo mode is active.
- **Numeric-String ID Trap:** `$users->get()`, `$roles->get()`, and `$permissions->get()` treat numeric strings (e.g., `'41'`) as page IDs. Reject `ctype_digit($raw)` and verify `$item->name`:

```php
$rawUser = trim((string) $input->post->text('username'));
$cleanUser = $sanitizer->pageName($rawUser);
if ($cleanUser === '' || ctype_digit($cleanUser)) {
	throw new WireException($this->_('Invalid username.'));
}
$account = $users->get('name=' . $sanitizer->selectorValue($cleanUser));
if (!$account->id || $account->name !== $cleanUser) {
	throw new Wire404Exception();
}
```

- **Protected System Entities:** Block destructive operations (`trash`, `delete`, `rename`, `uninstall`, role revocation) on root (`id=1`), admin, trash, 404, RBAC containers (`$config->usersPageID`, `rolesPageID`, `permissionsPageID`), `Page::statusSystem | Page::statusSystemID` pages, `Field::flagSystem | Field::flagPermanent | Field::flagGlobal` fields, `Template::flagSystem` templates, and built-in `superuser` / `guest` accounts and roles.

### 3. Native CSRF (`$session->CSRF`) — Zero Custom Schemes
Every cookie-authenticated state-changing `POST`/`PUT`/`PATCH`/`DELETE` handler MUST validate via `$session->CSRF`:
- **Standard forms:** `$session->CSRF->renderInput()` + `$session->CSRF->validate()` (catches `WireCSRFException`), or `InputfieldForm::processInput($input->post)` (validates automatically).
- **Named / Single-use tokens:** `$session->CSRF->renderInput($id)` / `$session->CSRF->getSingleUseToken($id)` + `$session->CSRF->hasValidToken($id)`.
- **AJAX requests:** When `$config->ajax === true`, `SessionCSRF::hasValidToken()` natively validates the `X-<TOKEN_NAME>: <TOKEN_VALUE>` header. For long-lived forms across session expiry, configure `$config->SessionCSRF['mode'] = 'signed'`.

### 4. Input, Cookies, Uploads, Filesystem & JSON Payload Bounds
- **Cookies:** Set via `$input->cookie->set($name, $val, ['httponly' => true, 'samesite' => 'Lax'])` (`secure` auto-detects HTTPS).
- **Uploads & Downloads:** Handle outside `InputfieldFile` with `$this->wire(new WireUpload($fieldName))` (`setValidExtensions()`, `setMaxFileSize()`, `setOverwrite(false)`), scan with `$sanitizer->validateFile($path)`, and serve untrusted downloads (especially SVG/HTML) via `$files->send($path, ['forceDownload' => true])`.
- **Path Traversal & Symlinks:** Pass `limitPath` to `$files->unlink()` / `$files->rmdir()`. Because `$files->allowPath()` checks `..` and prefix strings but does **not** resolve symlinks, ALWAYS strip untrusted filenames with `basename()`, reject symlinks (`!is_link($candidate)`), and verify `realpath($candidate)` starts with `rtrim($realBaseDir, DIRECTORY_SEPARATOR) . DIRECTORY_SEPARATOR`.
- **JSON Bounds:** Enforce a maximum byte-size check on raw bodies before `json_decode($rawBody, true, 64, JSON_THROW_ON_ERROR)`.

### 5. SQL Injection & Transaction Integrity (`$this->wire()->database`)
- Use `$database->prepare()` + `bindValue()` for all parameters and `$database->escapeTable()` / `$database->escapeCol()` for dynamic identifiers.
- Wrap multi-step raw SQL writes in `$database->beginTransaction()` / `commit()` / `rollBack()` — never run DDL statements inside an active MySQL transaction (implicit commit).

### 6. XSS, Output Formatting (`$page->of()`), Admin Tables & `WireCache`/Session Scoping
- Escape all dynamic HTML/attribute output via `$sanitizer->entities()` (or `entities1()` to avoid double-encoding). Escape `$page->getUnformatted('field')` and `$pages->findRaw()` values explicitly since both bypass `TextformatterEntities`.
- Whenever `$table->setEncodeEntities(false)` is set on `MarkupAdminDataTable`, audit EVERY cell for `$sanitizer->entities()`.
- **Cache & Session Isolation:** Scope `$cache->getFor($this, $key, ...)` keys by `$user->id` / roles / `$language->id` when caching personalized or localized HTML; store module session state via `$session->setFor($this, $key, $val)`. Emit `Cache-Control: private, no-store` (and appropriate `Vary`) on authenticated responses to prevent proxy/CDN cache deception.

### 7. SSRF, Open Redirect & Auth / Timing Hygiene
- **SSRF (`WireHttp`):** `WireHttp::validateURL()` checks only scheme and URL syntax — it does **not** block private/loopback IPs or DNS rebinding. Before fetching user-supplied URLs, resolve DNS, reject non-public IPs with `filter_var($ip, FILTER_VALIDATE_IP, FILTER_FLAG_NO_PRIV_RANGE | FILTER_FLAG_NO_RES_RANGE)`, pin/re-validate redirect targets, and bound response size.
- **Open Redirect:** Validate targets before `$session->redirect()` / `location()` against relative paths (`/` without `//`) or `$config->httpHosts` — never trust raw `$_SERVER['HTTP_HOST']` or unvalidated `return_url` query params.
- **Auth & Constant-Time Checks:** Authenticate via `$session->login()` (enforces login throttling, credential-bound session invalidation, and `CSRF::resetAll()`) and compare secrets/HMACs with `hash_equals()`.

### 8. Deserialization, Dynamic Dispatch & Obvious Exposures
- Never pass untrusted input to `unserialize()` (PHP object injection / Phar streams), `eval()`, or dynamic `$modules->get($name)` / `$files->render($path)` without strict allowlisting.
- Check for hardcoded secrets/API keys/default credentials in source, secrets leaked to `$log` / error responses / client props, and unprotected `$config->debug` or diagnostic/test routes.

## Phase 3: Calibrated Severity & Reporting Format

| Severity | Criteria (`confirmed` findings only — never exceeds demonstrated impact) |
| --- | --- |
| **Critical** | Unauthenticated RCE, SQL injection, authentication bypass, arbitrary account takeover, SSRF to internal metadata/services, arbitrary file read/write |
| **High** | Explicit control defeat with real impact: privilege escalation (`$pages->get()`/`findRaw()` without `viewable()`/`editable()`), cross-tenant read/write, broken/missing CSRF on state-changing action, stored XSS, authenticated RCE |
| **Medium** | Bounded boundary violation: reflected XSS, selector injection, open redirect, cache key poisoning, business-logic/TOCTOU race with limited blast radius |
| **Low / Info** | Non-secret internal disclosure, high-effort/minimal-gain effect, or defense-in-depth / hygiene note (e.g., raw superglobal without exploitable sink) |

*`needs_validation` findings carry **no severity** until the missing external/deployment fact is resolved.*

Report each finding with: **1. Location, Verdict & Severity** (`file:line` + `confirmed|needs_validation` + level if confirmed), **2. Trust Boundary & Trace** (`principal → entrypoint → broken control → sink`), **3. Evidence / Local Proof** (or exact missing fact & safe check), **4. Smallest ProcessWire-Native Fix & Regression Test**.

## Related Skills & References

- `references/audit-workflow.md` — full-audit surface inventory, coverage tracking, independent refutation, and bounded local Pest proof
- `references/advanced-threat-domains.md` — business logic/TOCTOU, data isolation & lifecycle, JWT/OAuth/Passkeys/MFA, AI/MCP, and resource exhaustion
- `pw-module-development` (`pw-module-development/references/core-runtime-and-scoping.md`, `pw-module-development/references/filevalidator.md`)
- `pw-url-routing`, `pw-pages`, `pw-test`
