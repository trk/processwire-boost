# ProcessWire Core Runtime, Boot Guarantees & Cross-Namespace Scoping

Authoritative reference for ProcessWire 3 core boot contracts, multi-instance API scoping across namespaces, and ProcessWire-native replacements for raw PHP superglobals and utilities.

## 1. Boot Contract & API Lifecycle Guarantees

### Preloaded & Guaranteed Non-Null API Variables (`wire/core/WireClassLoader/boot.php` + `ProcessWire::load()`)

Before `statusInit` begins (before any module's `init()` or `ready()` runs), ProcessWire preloads core classes via `wire/core/WireClassLoader/boot.php` and populates these API variables on the booted `ProcessWire` instance:

- **Core Runtime:** `wire`, `classLoader`, `hooks`, `config`, `urls`, `notices`, `log`, `sanitizer`, `datetime`, `files`, `mail`, `database`, `cache`, `modules`
- **Content & Schema:** `fieldtypes`, `fields`, `fieldgroups`, `templates`, `pages`
- **Access & Request:** `permissions`, `roles`, `users`, `session` (and `$session->CSRF` is always `SessionCSRF`), `user`, `input`

Do **not** wrap these in `if ($session instanceof Session)`, `if (!$sanitizer instanceof Sanitizer)`, `if ($this->wire()->modules)`, `$this->wire()?->...`, or `method_exists($csrf, 'getTokenValue')`. Access them directly via typed properties (`$this->wire()->session`, `$this->wire()->input`, `$this->wire()->sanitizer`).

### Lazy-Autoloaded Core Tools (`wire/core/WireClassLoader/classes.php`)

ProcessWire automatically autoloads these core classes via `WireClassLoader` — never add `require_once` or `class_exists()` guards for them:

`WireHttp`, `WireHttpMulti`, `WireRandom`, `WireTempDir`, `WireTextTools`, `WireNumberTools`, `WireUpload`, `Password`, `WireInputDataCookie`, `WireMail`, `WireDatabaseBackup`, `FileLog`, `FileValidatorModule`, `Textformatter`, `ConfigurableModule`, `ModuleJS`, `Tfa`, `Pagefile`, `Pagefiles`, `Pageimage`, `Pageimages`, `Breadcrumb`, `Breadcrumbs`, `AdminThemeFramework`.

### Lifecycle Availability & Genuinely Optional API Variables

| ProcessWire Status | Available API Variables |
|---|---|
| `ProcessWire::statusBoot` | `$wire`, `$hooks`, `$config`, `$classLoader` only |
| `ProcessWire::statusInit` (`init()`) | All guaranteed core API vars above — `$page` is **not** set yet |
| `ProcessWire::statusReady` (`ready()`) | All guaranteed core API vars **plus** `$page` and `$config->admin` |
| `ProcessWire::statusRender` / `statusFinished` | All API variables |
| `ProcessWire::statusFailed` | Exception/404 path — check optional/late vars before use |

Reserve null checks **strictly** for genuinely optional or lifecycle-dependent API variables:
- `$languages` (only present when `LanguageSupport` is installed)
- `$adminTheme` (only present on admin requests)
- `$pagesVersions` (optional core module)
- `$profiler` (only present when a profiler module is active)
- `$page` (unavailable during `statusBoot` / `statusInit`; guaranteed from `statusReady` onward)
- Custom module Fuel variables (e.g., `$this->wire('myService')`)

---

## 2. Six-Context Scoping, Child Wiring & Cross-Namespace Patterns

| Execution Context | Canonical Pattern | Why |
|---|---|---|
| `Wire`-derived module/class | `$this->wire()->pages` | Bound to exact `ProcessWire` instance; typed `@property` return (never `$this->pages` or `$this->wire('pages')`). |
| Child `Wire`-derived object | `$this->wire(new ChildService())` | Attaches `$_wire` and invokes `wired()`; bare `new ChildService()` leaves `$_wire = null` and breaks multi-instance. |
| Non-`Wire` POPO in `Vendor\<Module>` | Constructor-inject `private readonly ProcessWire $wire` | Multi-instance safe, PHPStan Level 8 clean, zero `?ProcessWire` optionality. |
| `HookEvent` callback | `$event->wire()->pages` | Bound to the exact `ProcessWire` instance that triggered the hook. |
| CLI command / migration / static helper | `\ProcessWire\wire()->pages` | Property access returns typed `Pages`; never use `wire('pages')` which returns `mixed`. |
| Template file (`site/templates/*.php`) | `$page`, `$pages` (or `pages()`, `wirePages()`) | Functions API is reserved for templates, **never** inside `site/modules/`. |

### Cross-Namespace `src/` Recipe (`Vendor\<Module>`)

Classes in `src/` live in a custom namespace (`namespace Vendor\MyModule;`), never rely on `FileCompiler`, and must import ProcessWire classes and translation functions explicitly:

```php
<?php

declare(strict_types=1);

namespace Vendor\MyModule;

use ProcessWire\ProcessWire;
use ProcessWire\Wire;
use function ProcessWire\__;

/**
 * Wire-derived child service: instantiate from module via `$this->wire(new ChildWireService())`.
 */
final class ChildWireService extends Wire
{
	private string $cachePath = '';

	public function wired(): void
	{
		$this->cachePath = $this->wire()->config->paths->cache . 'my-module/';
	}

	public function label(): string
	{
		return $this->_('Child Service Ready');
	}
}

/**
 * Non-Wire POPO service: constructor-inject ProcessWire and import ProcessWire\__ for translations.
 */
final class PlainDomainService
{
	public function __construct(
		private readonly ProcessWire $wire,
	) {
	}

	public function greeting(): string
	{
		$user = $this->wire->user;
		return sprintf(__('Hello %s', __FILE__), $this->wire->sanitizer->entities($user->name));
	}
}
```

---

## 3. ProcessWire Native Core Tools Reference

### Request Input & Cookies (`WireInput`, `WireInputData`, `WireInputDataCookie`)

```php
$input = $this->wire()->input;

if ($input->is('post')) {
	// Inline sanitizer proxies (WireInputData) + whitelist + fallback
	$title = $input->post->text('title');
	$pageNum = $input->get('page', 'int', 1);
	$sort = $input->get('sort', ['title', 'created', 'sort'], 'title');
	$tagged = $input->post->find('tag_*', ['sanitizer' => 'text']);
}

// Request metadata without $_SERVER
$method = $input->requestMethod();
$scheme = $input->scheme(); // 'https' or 'http'
$isHttps = (bool) $this->wire()->config->https;
$isAjax = (bool) $this->wire()->config->ajax;
$isCli = (bool) $this->wire()->config->cli;
$clientIp = $this->wire()->session->getIP();
$safeQuery = $input->queryStringClean(['validNames' => ['sort', 'page']]);

// Cookies via WireInputDataCookie (auto-handles HTTPS secure flag, $_COOKIE sync, and headers_sent fallback)
$input->cookie->set('prefs_theme', 'dark', [
	'age' => 86400 * 30,
	'httponly' => true,
	'samesite' => 'Lax',
]);
$theme = $input->cookie->text('prefs_theme');
$input->cookie->remove('prefs_theme');
```

### Session & Complete `SessionCSRF` (`Session`, `SessionCSRF`)

```php
$session = $this->wire()->session;

// Namespaced session storage (prevents collisions across modules)
$session->setFor($this, 'draft_id', 42);
$draftId = (int) $session->getValFor($this, 'draft_id', 0);
$session->removeFor($this, 'draft_id');

// Safe redirects (queues notices and runs finished())
$session->location('../'); // 302 temporary redirect (use after POST)
$session->redirect('/target/', 303); // 303 See Other

// SessionCSRF: default form token, named token, single-use token, and AJAX header
$csrf = $session->CSRF;
$hiddenInput = $csrf->renderInput('checkout');
$csrf->validate('checkout'); // throws WireCSRFException on failure

$oneTime = $csrf->getSingleUseToken('delete-item');
// $oneTime = ['id' => ..., 'name' => 'TOKEN...X...', 'value' => '...', 'time' => ...]
if (!$csrf->hasValidToken('delete-item')) {
	throw new \ProcessWire\WireCSRFException($this->_('Invalid or expired token.'));
}
```

- **AJAX requests:** When `$config->ajax === true`, `SessionCSRF::hasValidToken()` automatically validates the `X-<TOKEN_NAME>: <TOKEN_VALUE>` request header in addition to POST fields — never build a custom CSRF header or token store.
- **Signed mode:** ProcessWire supports `$config->SessionCSRF['mode'] = 'signed'` (`__Host-` binding cookie, rotated on login via `$session->CSRF->resetAll()`).
- **`InputfieldForm`:** Calling `$form->processInput($input->post)` validates `$session->CSRF` automatically.

### Sanitizer & Text Tools (`Sanitizer`, `WireTextTools`)

- **HTML escaping:** Use `$sanitizer->entities($str)` (or `$sanitizer->entities1($str)` to avoid double-encoding) instead of raw `htmlspecialchars()`.
- **Scalar & allowlist validation:** `$sanitizer->email()`, `$sanitizer->url()`, `$sanitizer->httpUrl()`, `$sanitizer->int()`, `$sanitizer->intUnsigned()`, `$sanitizer->float()`, `$sanitizer->bool()`, `$sanitizer->option($val, $allowed)`, `$sanitizer->options($vals, $allowed)`, `$sanitizer->intArray()`.
- **Text utilities:** `$text = $this->wire()->sanitizer->getTextTools();` provides `$text->truncate()`, `$text->markupToText()`, `$text->populatePlaceholders()`, `$text->collapse()`, and `$text->fixUnclosedTags()`.

### Filesystem & Temporary Directories (`WireFileTools`, `WireTempDir`)

```php
$files = $this->wire()->files;
$cacheDir = $this->wire()->config->paths->cache . 'my-module/';

$files->mkdir($cacheDir, true); // applies $config->chmodDir automatically
$files->filePutContents($cacheDir . 'state.json', '{}', LOCK_EX); // applies $config->chmodFile
$files->unlink($cacheDir . 'state.json', true); // true limits deletion to site/assets/
$files->rmdir($cacheDir, true, ['limitPath' => $this->wire()->config->paths->cache]);

// Auto-cleaned temporary directory
$tempDir = $files->tempDir($this);
$workPath = $tempDir->get();

// Safe file download
$files->send($cacheDir . 'report.csv', ['forceDownload' => true]);
```

> **Security caveat on `allowPath()`:** `$files->allowPath($pathname, $limitPath)` rejects `..` traversal and verifies prefix containment, but does **not** resolve symlinks. Whenever a path includes untrusted input, combine `basename()`, `!is_link($candidate)`, and `realpath($candidate)` prefix verification (`rtrim($realBaseDir, DIRECTORY_SEPARATOR) . DIRECTORY_SEPARATOR`).

### Outbound HTTP (`WireHttp`) & Uploads (`WireUpload`)

```php
// Outbound HTTP via WireHttp (autoloaded via classes.php)
$http = $this->wire(new \ProcessWire\WireHttp());
$http->setTimeout(5.0);
$http->setHeaders(['Accept' => 'application/json']);
$payload = $http->getJSON('https://api.example.com/v1/status');
if ($payload === false) {
	$this->wire()->log->error('HTTP failed (' . $http->getHttpCode() . '): ' . $http->getError());
}

// File uploads via WireUpload + FileValidatorModule scan
$upload = $this->wire(new \ProcessWire\WireUpload('document'));
$upload->setMaxFiles(1);
$upload->setMaxFileSize(5 * 1024 * 1024);
$upload->setOverwrite(false);
$upload->setDestinationPath($destPath);
$upload->setValidExtensions(['pdf', 'csv']);
$uploadedFiles = $upload->execute();
foreach ($uploadedFiles as $filename) {
	if (!$this->wire()->sanitizer->validateFile($destPath . $filename)) {
		$this->wire()->files->unlink($destPath . $filename, true);
	}
}
```

> **SSRF caveat on `WireHttp::validateURL()`:** `validateURL()` validates only URL syntax and allowed schemes (`http`/`https`) — it does **not** block private, loopback, link-local, or cloud metadata IPs. For user-supplied URLs, resolve DNS and reject non-public IPs with `FILTER_FLAG_NO_PRIV_RANGE | FILTER_FLAG_NO_RES_RANGE` before calling `WireHttp`.

### Other Core Services (`WireRandom`, `Password`, `WireDateTime`, `WireMailTools`, `WireCache`, `WireLog`)

- **Random tokens & passwords:** `$rand = $this->wire(new \ProcessWire\WireRandom());` (`alphanumeric()`, `base64()`, `integer()`, `pass()`); use `Password` for ProcessWire-compatible password hashing.
- **Dates:** `$datetime = $this->wire()->datetime;` (`date()`, `formatDate()`, `strtotime()`, `relativeTimeStr()`, `elapsedTimeStr()`).
- **Mail:** `$mail = $this->wire()->mail->new();` (`to()`, `from()`, `subject()`, `body()`, `bodyHTML()`, `attachment()`, `send()`) — automatically routes through installed `WireMail` modules.
- **Namespaced cache & logs:** `$cache->getFor($this, $key, $ttl, fn() => ...)` / `$cache->deleteFor($this)` and `$log->save('my-channel', $message)`.

---

## 4. Narrow Legitimate Exceptions to Raw PHP

Only bypass ProcessWire wrappers in these specific cases:
1. **Raw JSON/webhook request bodies:** Bounded `file_get_contents('php://input', false, null, 0, $maxBytes + 1)` followed by `json_decode($raw, true, 64, JSON_THROW_ON_ERROR)`.
2. **Custom non-standard HTTP headers:** Reading `$_SERVER['HTTP_AUTHORIZATION']` or `$_SERVER['HTTP_X_WEBHOOK_SIGNATURE']` when `WireInput` has no header helper (never `REQUEST_METHOD`, `HTTPS`, `HTTP_HOST`, or `REMOTE_ADDR`).
3. **Low-level binary cryptography:** `random_bytes()`, `hash_hmac()`, and `hash_equals()` when fixed-length raw bytes or constant-time MAC verification is required.
4. **Streaming / SSE HTTP transports:** Dedicated streaming clients when `WireHttp` does not support the required transport behavior.
