# Change Panel Password Button Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Put the existing "Change Panel Password" button directly to the left of "GO TO CONTROL PANEL", and make its modal tell customers the panel does not use their billing password and show the panel username and email.

**Architecture:** The feature already exists on `main` (commit `ec41126`): modal in `templates/overview.tpl`, AJAX action `changePanelPassword` -> `pteroSyncChangePanelPassword` (`helper.php:1127`), JS in `pterosync.js:232-282`, flag `enable_client_area_password_changer`, English fallback for missing language keys. This plan only moves the button, changes copy, adds two read-only fields, and clears stale stored credentials after a successful change.

**Tech Stack:** PHP 8.0+, Smarty templates (WHMCS client area), jQuery/Bootstrap modal, plain-PHP tests.

**Spec:** `docs/superpowers/specs/2026-11-30-change-panel-password-button-design.md`

## Deviations from the spec (decided after finding the feature already exists)
- No shared helper refactor of `pterosync_ChangePassword` / `pteroSyncChangePanelPassword`: both work today, and refactoring working code adds risk for no customer-visible gain.
- No edits to the other 9 language files: `pterosync.php` already falls back to English for missing keys.

## Global Constraints
- Customer-facing text says "billing password"; the word "WHMCS" never appears in the new or changed strings.
- The button and modal exist only inside `{if $allowPanelPasswordChange}` (flag `enable_client_area_password_changer`); the server-side refusal in `pteroSyncChangePanelPassword` stays as is.
- Minimum password length 8, confirmation must match (already implemented, unchanged).
- The password is never logged or echoed (unchanged).
- No AI/assistant attribution anywhere in code, docs, commits or PR text. Commit with `git -c user.name='newbie029' -c user.email='35466184+newbie029@users.noreply.github.com' commit`, no trailers.
- Plain PHP tests in `tests/`, run with `php`; Smarty is not available, so template checks are string/order checks.

## Review Focus
- Flag `false` -> neither button nor modal rendered (Task 1 test: button and modal both sit inside the same `{if $allowPanelPasswordChange}` blocks).
- Panel user missing username or email -> empty read-only fields, no PHP notice (Task 1: `?? ''`).
- Username/email containing `<`, `"` or `&` -> escaped in the template (Task 1 test: `|escape` present).
- Validation failure or panel API error -> stored credentials NOT cleared (Task 2: clearing only after the 200 PATCH).
- Narrow screens: two inline buttons wrap cleanly (manual check, see Task 1).

---

### Task 1: Move the button, new copy, username and email

**Files:**
- Modify: `pterosync/templates/overview.tpl` (button at ~lines 74-80 moves to the `GOTO_PANEL` paragraph at ~line 15-17; modal body ~lines 141-165)
- Modify: `pterosync/lang/english.php` (the `PANEL_PASSWORD_*` block, ~lines 51-61)
- Modify: `pterosync/pterosync.php` (`$overviewVars`, ~line 1100-1125, where `$userAttributes` is already available)
- Create: `tests/panel_password_template_test.php`

**Interfaces:**
- Consumes: `$userAttributes['username']`, `$userAttributes['email']` (Pterodactyl user attributes already read in `pterosync_ClientArea`), `$allowPanelPasswordChange`, `$LANG`.
- Produces: template vars `panelUsername` (string), `panelEmail` (string); lang keys `PANEL_PASSWORD_USERNAME` = "Panel username", `PANEL_PASSWORD_EMAIL` = "Panel email"; changed `PANEL_PASSWORD_INFORMATION` = "The control panel has its own account and does not use your billing password. Changing the password here applies to the control panel and SFTP for every server linked to your panel account."

- [ ] **Step 1: Write the failing test** `tests/panel_password_template_test.php` (same `check()` style as `tests/disk_addons_test.php`, exit 1 on first failure). It reads `overview.tpl`, `english.php`, `pterosync.php` as text and asserts:
  - exactly one occurrence of `data-target="#changePanelPassword"`;
  - that occurrence is at a smaller offset than `{$LANG.GOTO_PANEL}`;
  - the button is inside an `{if $allowPanelPasswordChange}` ... `{/if}` block (the nearest `{if` before it is that one and its `{/if}` comes before `{$LANG.GOTO_PANEL}`);
  - the modal still sits inside `{if $allowPanelPasswordChange}` (the string `id="changePanelPassword"` has that `{if` as nearest preceding `{if`);
  - `overview.tpl` contains `{$panelUsername|escape` and `{$panelEmail|escape`;
  - `english.php` defines `PANEL_PASSWORD_USERNAME`, `PANEL_PASSWORD_EMAIL`, and the `PANEL_PASSWORD_INFORMATION` line contains `billing password` and does not contain `WHMCS`;
  - `pterosync.php` contains `'panelUsername' =>` and `'panelEmail' =>` each followed by `?? ''`.
- [ ] **Step 2: Run** `php tests/panel_password_template_test.php`. Expected: first assertion FAILS (button still after `GOTO_PANEL`).
- [ ] **Step 3: Implement.** In `overview.tpl`, remove the button block from the quick-actions row and put it inside the `GOTO_PANEL` `<p>` immediately before the `<a>`, wrapped in `{if $allowPanelPasswordChange}`, with a small right margin so the pair wraps cleanly; keep the same `data-toggle`/`data-target`, icon and label. In the modal body add two read-only inputs after the info alert, following the FTP modal pattern (label + `form-control copy-text` readonly with `data-clipboard-text`), values `{$panelUsername|escape:'html'}` and `{$panelEmail|escape:'html'}`. In `pterosync.php` add `'panelUsername' => $userAttributes['username'] ?? ''` and `'panelEmail' => $userAttributes['email'] ?? ''` to `$overviewVars`. Update/add the three language entries exactly as in Interfaces.
- [ ] **Step 4: Run** `php tests/panel_password_template_test.php` and `php tests/disk_addons_test.php` and `php -l` on `pterosync.php` and `lang/english.php`. Expected: all PASS, no syntax errors.
- [ ] **Step 5: Commit** `feat: show change panel password button next to go to panel` (author `newbie029`, no trailers).

### Task 2: Clear stale stored credentials after a successful change

**Files:**
- Modify: `pterosync/helper.php` (`pteroSyncChangePanelPassword`, `helper.php:1127`)

**Interfaces:**
- Consumes: `$params['serviceid']`, `Capsule` (already imported in `helper.php`).
- Produces: nothing new; behaviour matches `pterosync_ChangePassword` (`pterosync.php:785`), which blanks `tblhosting.username` and `tblhosting.password` after changing the panel password.

- [ ] **Step 1: Implement.** After the PATCH returns 200 and immediately before `pteroSyncreturnJsonMessage('PANEL_PASSWORD_CHANGED', 200)`, update `tblhosting` where `id = $params['serviceid']` setting `username` and `password` to `''`. Validation failures and non-200 PATCH results return earlier and must not reach this line.
- [ ] **Step 2: Verify** `php -l pterosync/helper.php` ("No syntax errors detected") and re-run both test files (all PASS). This path needs a real WHMCS and panel; it is covered by the manual checklist below, not by automated tests.
- [ ] **Step 3: Commit** `feat: clear stored panel credentials after panel password change`.

## Manual checklist (needs a real WHMCS and panel)
1. With `enable_client_area_password_changer: true`: the button sits left of "GO TO CONTROL PANEL", opens the modal, which shows the billing-password note plus the correct panel username and email; saving a valid password works and the new password logs in to the panel.
2. With the flag `false`: no button, no modal.
3. A too-short password or mismatched confirmation shows the error and changes nothing.
4. Stored service username/password are cleared after a successful change only.
5. On a phone-width screen the two buttons wrap without overlapping.
