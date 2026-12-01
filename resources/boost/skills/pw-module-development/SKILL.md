---
name: pw-module-development
description: "Use when building, scaffolding, structuring, or refactoring any ProcessWire module — backend Module or ConfigurableModule services, Process admin controllers, Fieldtype and Inputfield pairs, Textformatter filters, FileValidatorModule upload scanners, Markup renderers, or core API scoping and native PHP replacements."
risk: safe
source: processwire-boost
date_added: "2026-04-08"
---

# ProcessWire Module Development

Authoritative playbook for building, refactoring, and packaging ProcessWire 3 modules using PHP 8.3+ and strict typing. Scaffold modules via `php vendor/bin/wire make:module <ModuleName> --type=module|process|fieldtype|inputfield`.

## Mandatory Step 1: Specialized Module & Core Reference Routing

Every module obeys the rules below. Read the matching sibling reference in `references/` before writing code:

| Topic / Module Family | Scope & Naming | Mandatory Reference File |
|---|---|---|
| **Core Runtime, Boot & Native APIs** | Boot guarantees, cross-namespace scoping, `$input`, `$session->CSRF`, `$files`, `WireHttp`, `WireUpload` | Read `references/core-runtime-and-scoping.md` |
| **Fieldtype & Inputfield** | `Fieldtype<Base>` + `Inputfield<Base>` + `<Base>Field.php` | Read `references/fieldtype-inputfield.md` |
| **Process (Admin Controller)** | `Process<Name> extends Process` (`___execute*`, RBAC, admin page) | Read `references/process.md` (and `pw-admin-ui` for UI) |
| **Textformatter** | `Textformatter<Name> extends Textformatter` (`format(&$str): void`) | Read `references/textformatter.md` |
| **FileValidator** | `FileValidator<Name> extends FileValidatorModule` (`isValidFile($filename)`) | Read `references/filevalidator.md` |
| **Backend / Service / Markup** | `WireData implements Module` (and optional `ConfigurableModule`) | Covered directly below |

## Boot Contract & 6-Context API Scoping

1. **Guaranteed Non-Null Booted Core APIs:** ProcessWire preloads core classes via `wire/core/WireClassLoader/boot.php` and populates `wire`, `classLoader`, `hooks`, `config`, `urls`, `notices`, `log`, `sanitizer`, `datetime`, `files`, `mail`, `database`, `cache`, `modules`, `fieldtypes`, `fields`, `fieldgroups`, `templates`, `pages`, `permissions`, `roles`, `users`, `session` (`$session->CSRF`), `user`, and `input` before `statusInit`. Access them directly (`$this->wire()->session`, `$this->wire()->sanitizer`) — **never** guard them with `if ($session instanceof Session)`, `if ($this->wire()->modules)`, `$this->wire()?->...`, or `method_exists($csrf, ...)`. Reserve null checks strictly for optional/lifecycle vars (`$languages`, `$adminTheme`, `$pagesVersions`, `$profiler`, `$page` before `statusReady`, and custom module Fuel vars).
2. **6-Context Scoping & Cross-Namespace Matrix:**

| Context | Canonical Pattern |
|---|---|
| `Wire`-derived module/class | `$this->wire()->pages` (never `$this->pages`, `$this->wire('pages')`, or global `wire()`) |
| Child `Wire` object instantiated by module | `$this->wire(new ChildService())` (binds `$_wire` and runs `wired()`) |
| Non-`Wire` POPO in `Vendor\<Module>` | Constructor-inject `private readonly ProcessWire $wire`; import `use function ProcessWire\__;` if translating |
| `HookEvent` callback | `$event->wire()->pages` |
| CLI command / migration / static helper | `\ProcessWire\wire()->pages` (property access, not `wire('pages')`) |
| Template (`site/templates/*.php`) | `$page`, `$pages` or Functions API (`pages()`, `wirePages()` — templates only, never modules) |

## ProcessWire Native API vs. Raw PHP Prohibition

Never bypass ProcessWire's core APIs with raw PHP (see `references/core-runtime-and-scoping.md` for full signatures and the 4 narrow exceptions: bounded `php://input`, custom `$_SERVER['HTTP_*']` headers, binary crypto, streaming HTTP):

| Forbidden Raw PHP | Mandatory ProcessWire Native API |
|---|---|
| `$_GET`, `$_POST`, `$_REQUEST` | `$input->get()` / `$input->post()` / `$input->post->text('name')` |
| `$_COOKIE`, `setcookie()` | `$input->cookie->text('k')`, `$input->cookie->set($k, $v, [...])`, `$input->cookie->remove($k)` |
| `$_SESSION` | `$session->getFor($this, $k)` / `$session->setFor($this, $k, $v)` / `$session->removeFor($this, $k)` |
| `$_FILES` | `$this->wire(new WireUpload($name))` + `$sanitizer->validateFile($path)` |
| `$_SERVER['REQUEST_METHOD'\|'HTTPS'\|'HTTP_HOST'\|'REMOTE_ADDR']` | `$input->requestMethod()` / `$input->is('post')`, `$config->https`/`ajax`/`cli`/`httpHost`, `$session->getIP()` |
| Custom CSRF token/header validators | `$session->CSRF` (`renderInput`, `validate`, `hasValidToken`, `getSingleUseToken`, AJAX `X-<TOKEN_NAME>`) |
| `header('Location: ...'); exit;` | `$session->redirect($url, 302\|303\|307)` / `$session->location($url)` |
| `htmlspecialchars()`, `filter_var()` | `$sanitizer->entities()` / `entities1()`, `$sanitizer->email/url/httpUrl/int/float/bool/option()` |
| `mkdir()`, `rmdir()`, `unlink()`, `file_put_contents()`, `copy()`, `rename()` | `$files->mkdir/rmdir/unlink/filePutContents/copy/rename()` + `$files->tempDir($this)` |
| `curl_init()`, `file_get_contents('https://...')`, `mail()` | `$this->wire(new WireHttp())`, `$mail->new()->to()->from()->subject()->body()->send()` |

## Universal Module Architecture

1. **Strict Typing & Formatting:** Start every PHP file with `declare(strict_types=1);` and `namespace ProcessWire;` (or `Vendor\<Module>` under `src/`), using **tabs** and curly braces `{ ... }` on all control structures.
2. **Single-Point Namespace Autoloading (`WireClassLoader`):** Place internal classes in `src/` under `Vendor\<Module>` and register the namespace **once** in the primary module's `__construct()` after `parent::__construct()`: `$this->wire()->classLoader->addNamespace('Vendor\\CustomLogger', __DIR__ . '/src/');`. Never scatter `require_once`, `class_exists`, or `class_alias` shims.
3. **Autoload, Lazy Boot & Hooks:** Default to `'autoload' => false` or `'autoload' => 'template=admin'`. Keep `init()` / `ready()` lightweight. Prefix hookable methods with `___` and add `@method` PHPDoc. Never narrow parent parameter types, drop optional defaults, or rely on `#pw-internal` methods.

## Canonical Backend / Configurable Module Pattern (PHP 8.3+)

```php
<?php

declare(strict_types=1);

namespace ProcessWire;

class CustomLogger extends WireData implements Module, ConfigurableModule
{
	public string $logChannel = 'custom-logger';

	public function __construct()
	{
		parent::__construct();
		$this->wire()->classLoader->addNamespace('Vendor\\CustomLogger', __DIR__ . '/src/');
	}

	public static function getModuleInfo(): array
	{
		return [
			'title' => 'Custom Logger',
			'version' => 100,
			'summary' => 'Logs page state transitions for target templates.',
			'autoload' => 'template=admin',
			'singular' => true,
			'requires' => [
				'ProcessWire>=3.0.210',
				'PHP>=8.3.0',
			],
			'icon' => 'history',
		];
	}

	public function init(): void
	{
		$this->addHookAfter('Pages::saved', $this, 'hookPageSaved');
	}

	protected function hookPageSaved(HookEvent $event): void
	{
		/** @var Page $page */
		$page = $event->arguments(0);
		if ($page->template->name !== 'article') {
			return;
		}

		$log = $event->wire()->log;
		$user = $event->wire()->user;
		$log->save($this->logChannel, sprintf('Page %d (%s) saved by %s', $page->id, $page->title, $user->name));
	}

	public function getModuleConfigInputfields(InputfieldWrapper $inputfields): void
	{
		/** @var InputfieldText $f */
		$f = $this->wire()->modules->get('InputfieldText');
		$f->name = 'logChannel';
		$f->label = $this->_('Log Channel Name');
		$f->val($this->logChannel);
		$inputfields->add($f);
	}
}
```

## Markup Renderer (`Markup<Name>`), Database, Memory & Lifecycle Hygiene

- **`Markup*` Modules:** `WireData implements Module`, `'autoload' => false`, typed `render(...): string` escaping every dynamic value via `$this->wire()->sanitizer->entities()`, caching expensive output via `$this->wire()->cache->getFor($this, ...)`, with zero POST mutations or DB writes.
- **Database & Large Datasets:** Use `$this->wire()->database->prepare()` + `bindValue()`, `$database->escapeTable()` / `escapeCol()`, and `beginTransaction()` / `commit()` / `rollBack()`. Use `$pages->findMany($selector)` for chunked iteration and `$pages->count($selector)` for totals.
- **Safe Dynamic Plugin Loading:** Validate class names with regex, reject symlinks (`!is_link($file)`), verify `realpath($file)` starts with `rtrim($realBaseDir, DIRECTORY_SEPARATOR) . DIRECTORY_SEPARATOR`, and verify `ReflectionClass::isInstantiable()` + `isSubclassOf(ExpectedContract::class)` **before** instantiating.
- **Zero-Orphan `___install()` / `___uninstall()` & Packaging:** Remove all SQL tables (`DROP TABLE IF EXISTS`), permissions, `WireCache` namespaces, `pages_meta` keys, and `site/assets/` directories (`$files->rmdir($dir, true, ['limitPath' => true])`). Keep `composer.json` synced with `getModuleInfo()`; ignore caches/`vendor/` in `.gitignore` and mark dev files `export-ignore` in `.gitattributes`.

## Anti-Patterns & Rationalization Counter-Table

| Temptation / Rationalization | Reality & Required Pattern |
|---|---|
| `"Adding if ($session instanceof Session) makes PHPStan happy."` | `$this->wire()->session` is already typed `Session`. Calling `$this->wire('session')` (string key) caused `mixed` — switch to property access. |
| `"$_POST / setcookie / mkdir is shorter than PW APIs."` | Raw superglobals and FS calls bypass `WireInput` sanitization, HTTPS cookie flags, `$config->chmodDir`, and `limitPath` guards. |
| `"AJAX endpoints need a custom CSRF token/header."` | `$session->CSRF->hasValidToken()` natively validates `X-<TOKEN_NAME>` headers on `$config->ajax` requests and supports named/single-use/signed tokens. |
| `"I'll just instantiate new MyWireHelper() inside src/."` | Unwired `Wire` objects have `$_wire = null`, skip `wired()`, and break multi-instance. Use `$this->wire(new MyWireHelper())` or inject `ProcessWire $wire`. |
| `"I'll call __('Label', __FILE__) in Vendor\\MyModule."` | Bare `__()` resolves to `Vendor\MyModule\__()` (undefined). Extend `Wire` and call `$this->_()` or import `use function ProcessWire\__;`. |
