# Advanced ProcessWire Threat Domains

Load this reference when auditing targets that include multi-step transactional workflows, multi-tenant or derived data, federated/token authentication, AI/MCP tool calling, or heavy file/image/batch workloads.

## 1. Business Logic, State Machines & Race Conditions (TOCTOU)

Standard scanners miss workflow and concurrency flaws; trace every state transition by hand:
- **Check-then-act races (TOCTOU):** Coupon/voucher redemption, booking/charter option holds, inventory/seat decrements, license activations, and single-use token consumption MUST enforce atomicity at the database layer (`$database->beginTransaction()` + `SELECT ... FOR UPDATE`, or conditional `UPDATE ... WHERE status = :expected` verifying `rowCount() === 1`). Never rely on PHP-level `if ($item->available)` checks across concurrent requests.
- **State machine violations:** Verify callers cannot skip steps (e.g., jumping from `draft` to `paid`/`approved`), replay completed transitions, or leave partial state committed when step 2 of 3 fails.
- **Numeric & currency manipulation:** Reject negative/zero quantities, integer overflow, and floating-point rounding drift (enforce integer minor units for monetary arithmetic and server-side price recalculation — never trust client-submitted totals).
- **Time-boundary & timezone bugs:** Inspect expiry comparisons (`<` vs `<=`), option-hold expiration jobs, rate-limit windows, and timezone normalization between PHP, MySQL, and scheduled tasks.

## 2. Data Isolation, Multi-Tenancy & Derived-Copy Lifecycle

Follow one protected `Page` or `Entry` across every primary store, derived copy, and lifecycle transition:
- **Owner/tenant enforcement on every path:** Storing a `created_users_id` or `tenant_id` field is not isolation. Verify the enforcing predicate exists on direct lookup (`get`), list/search (`find`, `findRaw`), count, bulk actions, relation traversals, exports, and background jobs.
- **Derived-copy ACL drift:** When a record is unpublished, trashed, deleted, or has its role/ACL restricted, verify that `WireCache` entries, search indexes, RSS/XML sitemaps, previews, generated thumbnails, signed share links, and queued workers do not continue exposing stale data or stale authority.
- **Export/backup as exfiltration:** Verify exports, CSV/PDF reports, and backups enforce per-item authorization after selection, exclude unpublished/trashed/other-user records and secret fields, and authorize download of the generated artifact.
- **Import/restore as injection (including Zip-Slip):** Treat imported JSON/CSV/XML/ZIP payloads as untrusted. Enforce the same ACLs and schema validation as UI forms, prevent overwriting unrelated records, and validate every archive entry path against traversal (`..`, absolute paths, symlinks) before extraction.
- **Enumeration & aggregate oracles:** Check whether `sort=hidden_field`, filter parameters, `count()` totals, or distinct error messages (`not found` vs `forbidden`) disclose protected records or private field values.

## 3. HTTP Protocol, Caching & Federated Identity

Access control asks *whether* a principal may act; this domain asks whether HTTP or identity layers can confuse *which* principal, session, or assurance level is acting:
- **Host, proxy & cache boundaries:** Trace `Host`, `Forwarded`, `X-Forwarded-Host/Proto/For`, `Origin`, and `Referer` wherever they build password-reset links, OAuth callbacks, tenant routing, or IP allowlists. Check for unkeyed cache poisoning and private-response cache deception on authenticated routes missing `Cache-Control: private, no-store` and `Vary`.
- **Session lifecycle transitions:** Confirm session identifiers rotate on login, MFA completion, impersonation, and privilege changes, and that sessions/refresh tokens are invalidated on logout, password reset, account disable, and role downgrade.
- **JWT verification & claim binding:** Verify signature validation with server-pinned algorithm and key source (reject `alg: none` and untrusted `kid`/`jku`/`x5u` selectors), then validate `exp`, `nbf`, `iss`, and `aud`. Never accept a token minted for another audience/service.
- **OAuth / OIDC & account linking:** Enforce exact `redirect_uri` ownership, session-bound `state`, PKCE, and ID-token `nonce`/`iss`/`aud`/signature checks. Account linking (adding an external IdP, email, or passkey) MUST require an active authenticated session, verified ownership of the new identity, and callback state bound to the initiating user.
- **WebAuthn / Passkeys & MFA step-up:** Bind registration and authentication challenges to the initiating session, expected `rpId`, origin, credential ownership, userHandle, and one-time consumption. Enrolling, replacing, or disabling MFA/recovery codes must require fresh step-up assurance.
- **API keys & PATs:** Bind scopes, tenant, and environment server-side (never overridable by request body), store only strong hashes, compare with `hash_equals()`, invalidate cached revocations, and keep secrets out of URLs, logs, and client props.

## 4. AI, LLM & MCP Tool-Calling Security

When auditing AI integrations, agent runners, or MCP servers:
- **Indirect prompt injection:** Treat `Page` content, user inputs, uploaded files, and external web/API responses injected into prompts as untrusted data — never assume prompt instructions enforce security boundaries.
- **Server-side tool & MCP capability enforcement:** Every tool/MCP handler MUST enforce ProcessWire RBAC (`$user->hasPermission(...)`), selector sanitization (`$sanitizer->selectorValue()`), protected-entity blocks, and path confinement server-side, independent of model output.
- **RAG / vector / memory isolation:** Filter retrieved embeddings, semantic search chunks, and persistent agent memory by the active caller's current tenant and `viewable()` permissions before adding them to model context.

## 5. Resource Exhaustion & Availability (Bounded Work)

Verify untrusted requests cannot exhaust shared CPU, memory, disk, workers, or paid external quotas:
- **Query & batch caps:** Enforce positive top-level `limit=N` on `$pages->find()`, cap pagination depth/page sizes, and bound bulk/export/webhook batch counts.
- **Media & archive decompression bombs:** Validate pixel dimensions and file size before `Pageimage::size()` / GD / Imagick transforms; enforce uncompressed byte limits, entry counts, and ratio caps before extracting ZIP/gzip archives.
- **Input & regex bounds:** Enforce raw request body size limits before JSON/form parsing, avoid catastrophic backtracking (ReDoS) on user-supplied patterns, and apply rate limiting to expensive endpoints (login, password reset, search, export, AI inference).
