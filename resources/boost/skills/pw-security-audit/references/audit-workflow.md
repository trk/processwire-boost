# Full Audit Workflow: Surface Inventory, Refutation & Bounded Local Proof

Load this reference when performing a **full module or application security audit** (not needed for quick single-file reviews). Keep all evidence source-grounded and locally verifiable.

## Phase A: Surface Inventory & Explicit Coverage Tracking

Before hunting for bugs, map every trust boundary and entry surface in the target module or site. Do not assume uninspected paths are safe.

1. **HTTP & Routing Surfaces:**
   - URL/Path hooks (`addHook('/...')` in `site/ready.php`, `init()`, `ready()`), template controllers (`site/templates/*.php`), JSON/AJAX/Inertia/Headless endpoints, and inbound webhooks.
2. **Admin & UI Surfaces:**
   - `Process::execute*` actions, `getModuleConfigInputfields()` / config save hooks, `Inputfield::processInput()`, `Markup*` renderers, and `MarkupAdminDataTable` instances.
3. **Data, Persistence & Cache Surfaces:**
   - `Fieldtype::sanitizeValue()` / `sleepValue()` / `wakeupValue()`, raw `$database` SQL queries, `$pages->findRaw()` / `getRaw()`, `Entries` blueprints/queries, `WireCache`, and `Session` keys.
4. **Hooks & Side-Effect Surfaces:**
   - `addHookBefore` / `addHookAfter` listeners, `$event->replace = true` overrides, file upload/download/image-resize handlers, and outbound HTTP/webhook callers.
5. **Non-HTTP Execution Surfaces:**
   - CLI commands (`commands/*`), MCP tools/handlers, background `queue/*` jobs, `schedule/*` cron tasks, `migrations/*`, and `seeders/*`.
6. **Configuration & Deployment Boundaries:**
   - `site/config.php` (`httpHosts`, `protectCSRF`, `demo`, `debug`, `sessionForceIP`, `chmodFile`), reverse proxy/CDN headers, and web-server upload execution rules (`site/assets/files`).

Track every enumerated surface in a concise coverage table with one of four states:
- `covered` — reviewed end-to-end with no unresolved boundary violation
- `finding` — linked to one or more `confirmed` findings
- `needs_validation` — blocked on an external/deployment fact outside the repository
- `out_of_scope` — explicitly excluded from this audit pass (never mark as `covered`)

## Phase B: Independent Refutation Pass

Never report a first-impression suspicion as `confirmed`. Before finalizing any candidate finding, run an explicit **refutation pass** (ideally using a fresh independent subagent for high-stakes audits):

1. **Verify the full trace:** Confirm the entry point is genuinely reachable by the claimed lower-trust principal, trace every intermediate sanitizer/normalizer, and verify the exact sink line.
2. **Reconstruct the strongest controls:** Check ProcessWire core defaults (`InputfieldForm::processInput` auto-CSRF, `Template` access rules, `$page->of(true)` `TextformatterEntities`, `Session::login()` throttling and `CSRF::resetAll()`). If a visible control blocks exploitation, mark the candidate `rejected`.
3. **Compare parallel doors:** When one UI route enforces a check (e.g., `Process::executeEdit`), inspect alternate routes to the same mutation (AJAX, URL hook, JSON API, bulk action, CLI). The effective security posture is the weakest reachable path.
4. **Filter self-impact and checklist noise:** Same-principal self-impact (e.g., a superuser modifying their own config) or a missing hardening header without a concrete cross-boundary exploit is not a `confirmed` High/Critical vulnerability.
5. **Respect source visibility:** If exploitation depends on Nginx/Apache config, CDN cache rules, external IdP settings, or unversioned production `site/config.php`, classify the candidate as `needs_validation` (no severity) with the exact missing fact and safe owner check.

## Phase C: Bounded Local Proof (Pest / CLI)

Static source reading establishes the path; bounded local execution proves behavior without touching live infrastructure:

- **Use isolated local tests:** Verify `confirmed` findings with a minimal Pest test (`php vendor/bin/wire test <test-file>`) or read-only CLI check (`php vendor/bin/wire ... --dry-run --json`) using dummy users (`guest` or a temporary low-privilege role) and dummy pages cleaned up in `finally` (or via `php cleanup.php`).
- **Stop at the minimum boundary effect:** Prove the wrong return value, unauthorized dummy-page read/write, bypassed CSRF check, injected selector match, or unescaped output string. Never build post-exploitation chains or test availability against live/shared services.
- **Keep production untouched:** Never probe deployed URLs, external webhooks, production identities, or real user data.

## Phase D: Audit Anti-Patterns & Smallest Effective Fix

Avoid these six common audit failures:
1. **Checklist-as-vulnerability:** Reporting raw `$_SERVER` or missing defense-in-depth as High/Critical without a reachable trust-boundary break.
2. **Severity on `needs_validation`:** Guessing severity for an unverified deployment hypothesis instead of leaving severity unset.
3. **Assuming invisible infrastructure:** Claiming a proxy, CDN, or IdP is misconfigured when its config is outside the repository.
4. **Inflating self-impact:** Treating an already-authorized principal's intended capability as privilege escalation.
5. **Skipping coverage disclosure:** Implying a whole module is "secure" when CLI, hooks, queues, or secondary endpoints were never inspected.
6. **Speculative over-fixing:** Recommending wide architectural rewrites instead of enforcing the broken invariant at the **last trusted decision point** with the smallest ProcessWire-native fix and a targeted Pest regression test.
