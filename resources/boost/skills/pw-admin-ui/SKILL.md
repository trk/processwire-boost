---
name: pw-admin-ui
description: "Use when designing, structuring, or rendering HTML for ProcessWire Admin interfaces, custom Process modules, or Inputfields."
risk: safe
source: processwire-boost
date_added: "2026-04-09"
---

# ProcessWire AdminThemeUikit Design System

ProcessWire's backend (`AdminThemeUikit` with the Konkat theme) is a native, token-aware design system built on UIkit 3.x and ProcessWire CSS variables (`--pw-*`), guaranteeing automatic Light/Dark mode adaptability via CSS `light-dark()`.

- **Full HTML & Scoped CSS Templates:** Read `references/markup-and-css-patterns.md` when authoring custom workspace HTML (`.pw-module-workspace`, tabs, KPI cards, filter/bulk tables, `<ul class="Inputfields">`, `pw-button-dropdown-wrap`, `PageListActions actions`, alerts, and scoped CSS).
- **Core Sources of Truth:** `wire/modules/AdminTheme/AdminThemeUikit/themes/default/KONKAT_THEME.md`, `wire/modules/AdminTheme/AdminThemeUikit/uikit-pw/pw/`, `wire/core/Inputfield/InputfieldWrapper.php`, `wire/modules/Inputfield/InputfieldForm/InputfieldForm.module`.

---

## 1. Official Design Tokens (`--pw-*`)

**Never use explicit hex codes** (`#fff`, `#333`, `#eb1d61`) or custom `@media (prefers-color-scheme: dark)` queries, and **do NOT invent fake tokens** (`--pw-input-bg-color`, `--pw-card-bg`). Use only official tokens:

| Token | Purpose / Context |
|---|---|
| `--pw-main-color` | Primary accent (active tabs, primary links, key highlights) |
| `--pw-text-color` / `--pw-muted-color` | High-contrast neutral text / secondary muted text & captions |
| `--pw-border-color` | Panel, input, table, and divider borders |
| `--pw-main-background` / `--pw-blocks-background` | Page canvas / panel, card, dropdown, and form block backgrounds |
| `--pw-inputs-background` | Input fields, striping, inactive icon buttons |
| `--pw-button-background` / `--pw-button-color` | Solid primary button fill (`uk-button-primary` / plain `uk-button`) & text |
| `--pw-button-muted-background` | Muted button fill (`uk-button-secondary`) |
| `--pw-button-hover-background` / `--pw-button-hover-color` | Action button hover background & text |
| `--pw-button-radius` / `--pw-input-radius` | `99999px` pill buttons / `0` boxy inputs |
| `--pw-alert-primary` / `-success` / `-warning` / `-danger` | Semantic alert and badge backgrounds |
| `--pw-error-inline-text-color` / `--pw-notes-background` | Inline errors & required `*` / notes highlight background |
| `--pw-code-color` / `--pw-code-background` / `--pw-spacing` | Code formatting & spacing (`25px` desktop / `20px` tablet / `15px` mobile) |

---

## 2. The 3 Admin UI Domains & Native `InputfieldForm` Recipe

- **Domain A (`Process` Workspaces):** Wrap in `<div class="Process<Name> pw-wrap pw-module-workspace">`. In Konkat (`KONKAT_THEME.md`), `.uk-button-primary` (or plain `.uk-button`) is the solid primary button, whereas `.uk-button-default` is the bordered secondary button. Use core classes `uk-*`, `pw-wrap`, `pw-button-dropdown-wrap`, `pw-notes`, and `PageListActions actions`. See `references/markup-and-css-patterns.md` for full HTML templates.
- **Domain B (`Inputfield` & Settings Forms):** Always prefer ProcessWire's `InputfieldForm` API (renders native `<ul class="Inputfields">` wrappers automatically with built-in CSRF validation):

```php
/** @var InputfieldForm $form */
$form = $this->wire()->modules->get('InputfieldForm');
$form->action = './';
$form->method = 'post';

/** @var InputfieldText $titleField */
$titleField = $this->wire()->modules->get('InputfieldText');
$titleField->name = 'title';
$titleField->label = $this->_('Title');
$titleField->required = true;
$titleField->description = $this->_('The primary title of this record.');
$form->add($titleField);

/** @var InputfieldFieldset $fieldset */
$fieldset = $this->wire()->modules->get('InputfieldFieldset');
$fieldset->label = $this->_('Settings');

/** @var InputfieldSelect $statusField */
$statusField = $this->wire()->modules->get('InputfieldSelect');
$statusField->name = 'status';
$statusField->label = $this->_('Status');
$statusField->addOptions(['published' => 'Published', 'hidden' => 'Hidden']);
$fieldset->add($statusField);

$form->add($fieldset);
return $form->render();
```

- **Domain C (`Markup` Components):** Use `pw-button-dropdown-wrap` for split save buttons, `PageListActions actions` for inline row links, `uk-alert-*` for dashboard alerts, and `.pw-notes` for inline notices (full HTML in `references/markup-and-css-patterns.md`).

---

## 3. Responsive, CSS Isolation & Admin Chrome Hooks

- **Responsive (`< 640px`):** Stack `.pw-module-head`, expand `.pw-module-actions` buttons and filter inputs to `100%`, and wrap tables in `.pw-table-panel` or `<div class="uk-overflow-auto">` with `min-width: 680px`.
- **CSS Scoping:** Scope all custom rules under `.Process<Name>.pw-module-workspace ...`, use `var(--pw-*)`, prefer UIkit utility classes first, and never style bare `table`, `button`, `input`, or `.uk-card` globally.
- **Hiding Headline & Breadcrumbs (`Process` Modules):** `AdminThemeFramework::___renderFile` is hookable (`getHeadline()` is not):

```php
public function init(): void
{
	parent::init();
	$wire = $this->wire();

	$wire->addHookBefore('AdminThemeFramework::renderFile', function (HookEvent $event): void {
		if (!($event->wire()->process instanceof self)) {
			return;
		}
		if (basename((string) $event->arguments(0)) !== '_content-head.php') {
			return;
		}
		$event->replace = true;
		$event->return = '';
	});

	$wire->addHookBefore('AdminThemeUikit::renderBreadcrumbs', function (HookEvent $event): void {
		if (!($event->wire()->process instanceof self)) {
			return;
		}
		$event->replace = true;
		$event->return = '';
	});
}
```

- **AJAX Partial Endpoints (`___executePartial`):** Verify `$this->wire()->config->ajax` and validate `$this->wire()->session->CSRF->validate()` on `POST` mutations:

```php
public function ___executePartial(): string
{
	$config = $this->wire()->config;
	$sanitizer = $this->wire()->sanitizer;

	if (!$config->ajax) {
		$this->wire()->session->location('./');
		return '';
	}

	$label = $sanitizer->entities($this->_('Updated panel content'));
	header('Content-Type: text/html; charset=utf-8');
	echo "<div class='pw-panel-body'>{$label}</div>";
	exit; // Prevents AdminTheme from wrapping partial output in admin chrome
}
```

---

## Anti-Patterns to Avoid

- ❌ **DO NOT** mix unprefixed Bootstrap or Tailwind classes into native `AdminThemeUikit` views.
- ❌ **DO NOT** use hardcoded hex colors or `@media (prefers-color-scheme: dark)` queries — `var(--pw-*)` + `light-dark()` handle themes automatically.
- ❌ **DO NOT** recreate Inputfields with `uk-card` markup — use the `InputfieldForm` API.
- ❌ **DO NOT** invent fake token names (`--pw-input-bg-color`, `--pw-card-bg`) or omit horizontal scroll wrappers (`.pw-table-panel` / `uk-overflow-auto`) on data tables.
