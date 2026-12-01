# ProcessWire AdminThemeUikit Markup & CSS Patterns Reference

Canonical HTML templates and scoped CSS recipes for `AdminThemeUikit` (Konkat theme). Always use `--pw-*` CSS variables and UIkit 3 classes — never hardcode hex colors or leak global selectors.

## 1. Domain A: `Process` Module Workspace Template

```html
<div class="ProcessReportManager pw-wrap pw-module-workspace">
  <!-- 1. Primary Navigation Tabs -->
  <ul class="uk-tab pw-module-tabs" aria-label="Module sections">
    <li class="uk-active"><a href="./">Dashboard</a></li>
    <li><a href="./entries/">Entries</a></li>
    <li><a href="./moderation/">Moderation <span class="uk-badge">3</span></a></li>
    <li><a href="./settings/">Settings</a></li>
  </ul>

  <!-- 2. Header & Top Actions -->
  <div class="pw-module-head uk-flex uk-flex-between uk-flex-middle uk-flex-wrap uk-margin-bottom">
    <div>
      <h3 class="uk-h3 uk-margin-remove-bottom">Entries Management</h3>
      <p class="uk-text-muted uk-margin-remove-top">Review content, system state, and recent activity.</p>
    </div>
    <div class="pw-module-actions uk-flex uk-flex-middle">
      <a href="./export/" class="uk-button uk-button-default">Export CSV</a>
      <a href="./add/" class="uk-button uk-button-primary">Create Entry</a>
    </div>
  </div>

  <!-- 3. Stat / KPI Cards (Optional) -->
  <div class="uk-grid-small uk-child-width-1-3@m pw-stat-grid uk-margin" uk-grid>
    <div>
      <div class="uk-card uk-card-default uk-card-small uk-card-body">
        <span class="uk-text-meta">Published</span>
        <strong class="pw-stat-value uk-display-block uk-h3 uk-margin-remove">128</strong>
      </div>
    </div>
    <div>
      <div class="uk-card uk-card-default uk-card-small uk-card-body">
        <span class="uk-text-meta">Pending</span>
        <strong class="pw-stat-value uk-display-block uk-h3 uk-margin-remove">3</strong>
      </div>
    </div>
    <div>
      <div class="uk-card uk-card-default uk-card-small uk-card-body">
        <span class="uk-text-meta">This Month</span>
        <strong class="pw-stat-value uk-display-block uk-h3 uk-margin-remove">24</strong>
      </div>
    </div>
  </div>

  <!-- 4. Filter Panel -->
  <form class="pw-filter-panel uk-margin" method="get" action="./">
    <div class="pw-filter-row uk-grid-small uk-flex-middle" uk-grid>
      <div class="uk-width-expand@s">
        <input class="uk-input" type="search" name="q" placeholder="Search entries...">
      </div>
      <div class="uk-width-auto@s">
        <select class="uk-select" name="status">
          <option value="">Any status</option>
          <option value="published">Published</option>
          <option value="pending">Pending</option>
        </select>
      </div>
      <div class="uk-width-auto@s">
        <button class="uk-button uk-button-primary" type="submit">Filter</button>
        <a href="./" class="uk-button uk-button-default">Clear</a>
      </div>
    </div>
  </form>

  <!-- 5. Bulk Action Form + Responsive Data Table Panel (Include $this->wire()->session->CSRF->renderInput()) -->
  <form method="post" action="./">
    <!-- <?= $this->wire()->session->CSRF->renderInput() ?> -->
    <div class="pw-bulk-bar uk-flex uk-flex-middle uk-margin-small-bottom">
      <span class="uk-label uk-margin-small-right">2 selected</span>
      <button class="uk-button uk-button-default uk-button-small" type="submit" name="action" value="publish">Publish</button>
      <button class="uk-button uk-button-danger uk-button-small" type="submit" name="action" value="delete">Delete</button>
    </div>

    <div class="pw-table-panel uk-overflow-auto">
      <table class="uk-table uk-table-divider uk-table-hover uk-table-middle uk-table-small">
        <thead>
          <tr>
            <th class="uk-table-shrink"><input class="uk-checkbox" type="checkbox" aria-label="Select all"></th>
            <th>Title</th>
            <th>Type</th>
            <th>Status</th>
            <th>Modified</th>
            <th class="uk-text-right">Actions</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td><input class="uk-checkbox" type="checkbox" name="ids[]" value="101"></td>
            <td>
              <a href="./edit/?id=101">Welcome Guide</a>
              <div class="uk-text-small uk-text-muted">Started by admin</div>
            </td>
            <td><span class="uk-label">Article</span></td>
            <td><span class="uk-label uk-label-success">Published</span></td>
            <td>Today, 10:42</td>
            <td class="uk-text-right">
              <ul class="PageListActions actions">
                <li><a href="./edit/?id=101">Edit</a></li>
                <li><a href="./view/?id=101">View</a></li>
              </ul>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
  </form>

  <!-- 6. Empty State (When no records match) -->
  <div class="pw-empty-state uk-text-center uk-padding uk-margin-top">
    <span uk-icon="icon:file-text;ratio:1.5"></span>
    <h4 class="uk-h4">No matching entries</h4>
    <p class="uk-margin-small-top">Clear the filters or create your first entry.</p>
    <a href="./add/" class="uk-button uk-button-primary">Add Entry</a>
  </div>
</div>
```

## 2. Domain B: Native `Inputfield` Wrapper HTML

```html
<ul class="Inputfields">
  <li id="wrap_Inputfield_title" class="Inputfield InputfieldText Inputfield_title InputfieldStateRequired">
    <label class="InputfieldHeader ui-widget-header" for="Inputfield_title">
      <i class="toggle-icon fa fa-fw fa-angle-down"></i>Title
    </label>
    <div class="InputfieldContent ui-widget-content">
      <input id="Inputfield_title" class="uk-input" type="text" name="title" value="Home Page">
      <p class="description">Required page title.</p>
      <!-- Error State (when validation fails) -->
      <!-- <p class="InputfieldError ui-state-error"><i class="fa fa-fw fa-flash"></i><span>Field is required.</span></p> -->
    </div>
  </li>
</ul>
```

## 3. Domain C: `Markup` Components (`pw-button-dropdown-wrap`, `PageListActions actions`, Alerts & Notes)

```html
<!-- Save Button with Split Dropdown -->
<span class="pw-button-dropdown-wrap">
  <button class="uk-button uk-button-primary ui-button ui-widget ui-state-default pw-head-button pw-button-dropdown-main" type="submit" name="submit_save">
    <span class="ui-button-text">Save</span>
  </button>
  <button class="uk-button uk-button-primary ui-button ui-widget ui-state-default pw-head-button pw-dropdown-toggle pw-button-dropdown-toggle" type="button" aria-haspopup="true">
    <i class="fa fa-angle-down"></i>
  </button>
</span>

<!-- Compact Inline Page Actions (wire/modules/Process/ProcessPageEdit/PageBookmarks.php) -->
<ul class="PageListActions actions">
  <li><a href="./edit/?id=1">Edit</a></li>
  <li><a href="./view/?id=1">View</a></li>
</ul>

<!-- Dashboard Alerts & Inline Notes -->
<div class="uk-alert uk-alert-primary" uk-alert>Notice information.</div>
<div class="uk-alert uk-alert-success" uk-alert>Operation completed successfully.</div>
<div class="uk-alert uk-alert-warning" uk-alert>Requires administrator attention.</div>
<div class="uk-alert uk-alert-danger" uk-alert>An error occurred.</div>
<div class="pw-notes"><strong>Note:</strong> Configuration takes effect on next request.</div>
```

## 4. Scoped Module CSS Example

```css
.ProcessReportManager.pw-module-workspace .pw-module-actions,
.ProcessReportManager.pw-module-workspace .pw-bulk-bar {
  gap: 0.5rem;
}
.ProcessReportManager.pw-module-workspace .pw-table-panel > table {
  min-width: 680px;
}
.ProcessReportManager.pw-module-workspace .pw-empty-state {
  background: var(--pw-blocks-background);
  border: 1px dashed var(--pw-border-color);
}
.ProcessReportManager .report-badge {
  background-color: var(--pw-main-color);
  color: var(--pw-blocks-background);
}
```
