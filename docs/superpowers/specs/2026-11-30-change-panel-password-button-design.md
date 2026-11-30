# Change Panel Password Button — Design (short)

## Intent
Customers click "GO TO CONTROL PANEL", try their WHMCS credentials, fail (the
panel account has its own password), and don't read the explanation. A visible
"Change Panel Password" button next to the panel button makes the separate
panel password discoverable at the exact point where they get stuck.

## Goals
- A button `CHANGE PANEL PASSWORD` immediately to the left of the
  `GO TO CONTROL PANEL` button (`pterosync/templates/overview.tpl:16`).
- Clicking opens a modal (same pattern as the FTP Details modal) showing:
  the panel username and email, a note that the panel does not use the billing
  password and that the change applies to all their servers on this panel,
  a new-password field and a confirm field, Save and Close. Customer-facing
  text says "billing password" (never "WHMCS password") in the note and
  everywhere else in the new strings.
- Saving calls a new client-area AJAX action `changePanelPassword`
  (`modop=custom&a=changePanelPassword`) that PATCHes the Pterodactyl user with
  the new password, using the same logic as `pterosync_ChangePassword`
  (`pterosync.php:785`). That logic moves into one shared helper used by both,
  so behaviour stays identical.
- Validation, client side and server side: not empty, confirmation matches,
  minimum 8 characters (Pterodactyl's own minimum). Clear success/error message
  in the modal.

## Non-goals / anti-goals
- No password generator, no "reset to random", no verifying the old password
  (the panel API cannot).
- No change to the existing WHMCS "Change Password" sidebar item or its
  behaviour.
- The password must never be logged (module log, `logModuleCall`) or echoed back.
- Not part of the disk addon work.

## Constraints
- The button and the action honour `enable_client_area_password_changer`
  (`config.json`): when `false` the button is hidden and the action refuses
  server-side, matching `pterosync_ChangePassword`.
- Language keys follow the existing pattern (`$LANG.KEY`); PHP 8.0+; existing code
  style; no AI/assistant attribution anywhere in code, docs, commits or PR text.

## Approaches
1. **Modal with customer-chosen password (chosen).** Smallest new surface, reuses the
   modal and AJAX action patterns already in the page, and the note in the modal
   answers "why doesn't my WHMCS password work".
2. One-click random password shown once. Rejected: users who don't read can close
   the popup before copying and are stuck again.
3. Link to the built-in WHMCS Change Password page. Rejected: leaves the page, and
   the page is missing when `enable_client_area_password_changer` is `false`.

## My calls (not asked for, correct me)
- Button hidden when `enable_client_area_password_changer` is `false`.
- Modal shows panel username and email.
- After a successful change, clear the WHMCS-stored `username`/`password` for the
  service exactly as `pterosync_ChangePassword` already does.
- New language keys added to all 10 files in `pterosync/lang/` using English text
  as the placeholder where there is no translation.

## Left to the builder
- Exact wording, modal styling, and bootstrap-3 vs bootstrap-4 markup differences
  (`clientarea.tpl` and `clientarea-bootstrap-3.3.7.tpl`).
- Whether the AJAX POST needs an explicit CSRF token field: the existing actions use
  plain `$.post`; verify against WHMCS behaviour and include the token for this
  state-changing action if required.
- Where the shared helper lives (`helper.php` is the obvious home).
