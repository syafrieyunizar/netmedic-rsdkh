# Netmedic AI Side Panel Design System

## Context

Netmedic RSDKH is a Chrome Side Panel for clinicians and medical reviewers. The interface must feel like a compact clinical documentation dashboard: calm, legible, structured, and optimized for repeated form entry.

The supplied `Netmedic RSDKH` HTML mockup is the visual source of truth. Its desktop navigation drawer must be adapted into a compact top app bar and segmented tabs because the product runs inside a narrow Chrome Side Panel.

## Design Direction

- Mode: light only.
- Style: clinical dashboard, functional, low decoration, clear hierarchy.
- Brand: `Netmedic AI`.
- Product title: `Documentation Assistant`.
- Primary language: Indonesian.
- Input remains in a card; editable AI output opens in a dedicated full-screen result view.
- The UI must not look like a marketing page or a generic AI chat.

## Tokens

### Typography

- `font.family.primary`: Manrope
- `font.family.stack`: `Manrope, "Segoe UI", Arial, sans-serif`
- `font.weight.regular`: 400
- `font.weight.medium`: 500
- `font.weight.semibold`: 600
- `font.weight.bold`: 700
- `font.size.label`: 9.9px / 1.25
- `font.size.body-sm`: 10px / 1.5
- `font.size.body`: 12px / 1.5
- `font.size.heading`: 15.5px / 1.35
- Header brand title remains 16px, author remains 10.5px, and the Magic SOAP/Kronologi tabs remain 12px.
- Letter spacing must remain `0`, except uppercase kickers may use the browser default spacing.

Manrope must be bundled locally so the extension works offline and complies with MV3 CSP.

### Colors

- `color.surface`: `#f9f9f9`
- `color.surface.lowest`: `#ffffff`
- `color.surface.low`: `#f3f3f3`
- `color.surface.container`: `#eeeeee`
- `color.surface.high`: `#e8e8e8`
- `color.text.primary`: `#1a1a1a`
- `color.text.secondary`: `#43474e`
- `color.outline`: `#74777f`
- `color.outline.variant`: `#c4c6d0`
- `color.primary`: `#006874`
- `color.primary.hover`: `#005861`
- `color.on-primary`: `#ffffff`
- `color.primary.container`: `#97f0ff`
- `color.secondary.container`: `#cde7ed`
- `color.error`: `#ba1a1a`
- `color.error.container`: `#ffdad6`
- `color.info.container`: `#dae2ff`
- `color.success.container`: `#d5f6e6`

### Geometry

- Spacing must follow a 4px rhythm: `4, 8, 12, 16, 20, 24px`.
- `radius.control`: 12px
- `radius.card`: 16px
- `radius.compact`: 8px
- Segmented tabs and small badges may use `999px` radius.
- `shadow.card`: `0 1px 3px rgba(26, 26, 26, 0.08)`
- `shadow.dialog`: `0 16px 48px rgba(26, 26, 26, 0.22)`
- Interactive transitions must use `200ms ease`.

## Layout

### App Shell

1. Sticky top app bar, 64px high.
2. Product icon and title on the left.
3. A compact `Token bersama` Rupiah amount plus `Support` and history/settings actions on the right.
4. Sticky segmented tabs with equal-width labels and a sliding active indicator immediately below the app bar.
5. Scrollable content canvas that fills the available panel width, with side padding.
6. Sticky 40px status bar at the bottom.

`Support` opens a blocking support dialog with the maintainer message, a donation link, a green WhatsApp contact action, and a close action. The same dialog appears automatically on first use and then no more than once every 14 days using a local timestamp. Manual opening must not reset the automatic reminder schedule.

Before a valid patient context is set, both feature tabs expose one shared identity gate as a manual fallback. On an active RSDKH eRM patient page, the side panel reads the local patient profile and keys its SOAP/Kronologi drafts by medical record number. The pastel-green patient bar shows only the patient name plus a compact editable `BED` control; the hidden form identity remains age and gender only, and that anonymous value is the only identity included in AI prompts. Saving a BED value updates the patient memory and forces the eRM browser-tab title to `<bed> <patient name>` until the patient or route changes.

A compact duty-shift strip sits below the segmented tabs. With no active shift it exposes one `Mulai Jaga` command. During an active shift it shows the start time and patient count plus icon actions for the dashboard and finishing the shift. Starting a shift opens one `dashboard.html` tab at the front of the 🩺 JAGA browser group. Patient tabs opened from the dashboard join the same group. The dashboard is a dense operational surface: patients are sorted by BED, completed patients are separated from active patients, and completed shifts are grouped by their start date. The side panel remains the editor for one active patient; the dashboard remains the overview for the whole shift.

Each dashboard patient row exposes manual toggles, in order, for `Ketikan WA`, `Input SOAP`, `Order Lab`, `Order Rontgen`, `Hasil lab`, `Hasil Rontgen`, `EKG`, `Konsul`, `Advis`, `Resep Pergantian`, and `Resep Ranap`, followed by one optional user-named `Lain-lain` item. These toggles use 31px-high rectangular controls with 6px corners and a clearly defined border, are controlled only by the user, and must never be activated automatically by eRM observation or AI output. The right rail contains a small round green check action plus a `Rencana?` selector for rawat inap, rawat jalan, APS, or referral to another hospital. APS shows a signature status selector. Referral shows a short input for the destination hospital. Both show the saved detail below the field and in shift history. Completing a patient shows a top-right notification and changes the action to a red X. The X returns the patient to active status and announces the change.

The active shift toolbar places `Daftar Pasien IGD` and `PIN Dashboard Jaga` next to `Riwayat Jaga`. The list opens in a new 🩺 JAGA tab on the current eRM host when available, with the public host as the default. Clicking the stethoscope in that list opens the matching registration in a background tab within 🩺 JAGA and keeps the list active. A pinned dashboard sits in the browser's pinned area while patient tabs remain in the group. `Unpin` returns the dashboard to the front of the group.

The Magic SOAP result view exposes one primary `Input SOAP` command after the editable S/O/A/P fields. It first opens a compact required status choice: inpatient maps to `Diagnosa Awal`, while outpatient maps to `Primary / utama`. It then sends the current edited values to the active Pengkajian Dokter IGD page, verifies that age and gender match before writing, confirms any S/O/A overwrite, and fills the same one-page workflow used by the in-page button. Both entry points save the Diagnosis inside ICD 10 FreeText; S, O, and P remain unsaved for clinical review.

The desktop navigation drawer in the reference must not be rendered inside the Side Panel. At narrow widths the header may wrap into two rows, but the full `Token bersama` amount must remain visible without horizontal overflow.

### Content Cards

- Each tab must have one input card. Result content must not appear below the form.
- Card background must use `color.surface.lowest` on `color.surface` canvas.
- Cards must use a 1px `color.outline.variant` border, `radius.card`, and `shadow.card`.
- Card headings must use an uppercase teal kicker, a compact heading, and a bottom divider.
- Cards must not be nested inside other cards. A compact disclosure such as “Pengingat kronologi” may be framed inside the result view.

## Components

### Segmented Tabs

- Container must use `color.surface.low`, a subtle outline, and full radius.
- Active tab must use a shared teal indicator behind white text.
- Inactive tab must use secondary text and surface-high hover.
- The indicator must slide between two symmetrical, equal-width segments using transform only.
- Arrow Left/Right must move between tabs.
- The compact Side Panel variant uses an approximately 30px segment height and equal-width labels.

### Form Fields

- Labels must always remain visible above fields.
- Inputs and textareas must use `color.surface`, 12px radius, and outline-variant border.
- Focus must use teal border plus `0 0 0 2px rgba(0, 104, 116, 0.2)`.
- Required fields must include a visible asterisk and programmatic validation message.
- Textareas must resize vertically and never cause horizontal page overflow.
- The Objective field may expose one compact clinical-photo upload action. Its preview shows the selected thumbnail, filename, removal action, provider disclosure, and never persists the image to extension storage.
- Labels, inputs, selects, and textareas must explicitly use the bundled Manrope stack so Objective and all other SOAP fields render with identical typography.

### e-Resep Automation

- The hospital-specific Resep Elektronik V2 page may expose one compact `e-Resep otomatis` action beside Racikan.
- Its native dialog uses a three-option segmented control, one required medication-depot select, one free-form source field, an editable therapy summary, and repeated 8px-radius prescription item cards. The selected depot is mirrored to the eRM `Ruangan` dropdown before generation and rechecked before insertion.
- Every item exposes product name, Qty in pcs, directions, review warning, and insertion status. Dosage form and strength remain internal matching metadata rather than separate visible fields.
- AI generation never writes directly to eRM. `Masukkan e-Resep` remains disabled until the clinician confirms therapy suitability.
- Rawat Jalan opens a compact optional duration dialog; an empty value means 10 pcs per eligible medicine, while syrup/infusion/injection rules retain their specific calculations.
- Product lookup applies the local RSDKH term dictionary, explicit route, and strength. Ambiguous or missing products stop on the affected card with a recoverable inline error.
- Insertion is strictly serial. The Add action waits for Angular readiness and retries once only after checking that no row was created. Completed cards remain locked and are skipped during retry.
- Product dictionary management lives inside Settings as a collapsible `Kamus Produk RSDKH` section with add, delete, behavior selection, save, and reset controls.

### Contextual Help

- A 30x30px circular `i` action sits at the right side of each input-card heading.
- Magic SOAP and Kronologi open the same compact help dialog with tab-specific instructions.

### Buttons

- Primary commands must use teal background, white text, and an outline SVG icon.
- Secondary commands must use transparent background with outline-variant border.
- Destructive actions must use semantic red and must not share the primary visual treatment.
- All controls must have at least a 44x44px interaction target.
- Pressed state must use opacity only and must not shift layout.

### Status

- The header displays the latest cached Token bersama amount. The server checks live recorded usage and the access deadline before selecting the key.
- Loading uses info-container, an animated dot, disabled submit button, and descriptive text.
- Success uses success-container and a green dot.
- Error uses error-container and a red dot.
- Status changes must be announced through `aria-live`.
- Color must not be the only state indicator; text and dot are both required.

### Result View

- A successful generate must immediately open a full-screen result view over the Side Panel.
- The result view enters from the right and exits to the right using transform and opacity only.
- A visible `Kembali` action returns to the unchanged form and restores focus to the trigger.
- Result reopening is handled through patient history; per-tab `Lihat hasil terakhir` actions must not be rendered.
- Reopening the extension must keep the form as the initial screen; saved results open only on user request.
- AI output must remain editable.
- Editable result textareas must grow to fit their content, hide overflow, and provide no manual resize handle.
- Each result field must have its own copy button.
- The copy button must show a temporary success state without moving nearby content.
- The `Editable` badge must use secondary-container and teal text.
- Kronologi warning and JKN rule are non-editable metadata, rendered together only when either value is present.
- JKN warnings use an error-colored alert with a warning icon and compact 10px text.
- Magic SOAP chronology metadata is non-editable and appears only when `requires_chronology` is true.
- Magic SOAP chronology reminders use a warning-colored alert with the reason and effect when present.
- The chronology reminder includes a bottom-right `Buat kronologi` action.
- `Buat kronologi` closes the result view, opens the Kronologi tab, copies `chronology_effect` into editable `Akibat/cedera`, preserves any existing scenario draft, and focuses the scenario field.

### Settings View

- Use a full-height native `<dialog>` that slides in from the right without a dark backdrop.
- The first view is a compact settings hub with separate entries for `Koneksi AI`, `Kamus Produk RSDKH`, and `Panel Admin`.
- Each entry opens a dedicated subpage with a predictable back button, fixed header, scrollable body, and contextual bottom actions.
- The user-facing `Koneksi AI` page contains a bordered username/password login at the top, one plain-language persistent AI status, and one full-width `Aktifkan AI` action. Its status distinguishes inactive, loading, invalid credentials, expired sessions, connectivity problems, unavailable service, and active states without exposing provider details. Login results may also use the shared transient floating notice, but must not render a second inline status card. Provider-specific fields stay exclusively in the authenticated owner panel; password and owner API key fields use an in-boundary show/hide icon button.
- Save and destructive actions must remain distinct; do not render one global save action across unrelated subpages.
- On failed validation, the existing stored configuration must remain active.
- The server-side admin API is the only source. Personal BYOK controls and technical provider details stay hidden from regular users.
- Admin mode shows the public provider/model status, then requires a registered user login before generation.
- Owner administration uses the dedicated `Panel Admin` subpage. Before authentication, it renders only username, password, login feedback, and `Login Panel Admin`.
- Successful owner login replaces the login form with a memory-only admin session, a `Keluar Admin` command, and `API Key`, `Pengguna`, `Katalog`, and `Token` tabs; no Knowledge interface is rendered.
- The `Token` tab edits input/output price per one million characters, total pulse, and inclusive WITA start/end dates. Usage totals, calculated cost, and balance are read-only. The user-facing header token stays hidden until AI access is active, opens a compact cached-detail dialog, and uses one global three-hour WITA snapshot with the admin-defined informational expiry.
- Closing Settings or choosing `Keluar Admin` clears the owner credentials and requires a fresh login.
- The admin provider key must never be returned to or stored by the extension; only the public provider label/model and `hasApiKey` state may be shown.

### API Administration

- The backend application identifier is always `netmedic-rsdkh`.
- All generation requests use the shared `knowledge-admin` Edge Function with a seven-day, device-bound user session. Legacy personal keys may remain in local storage after upgrade but are never read for generation.
- Shared-token aggregation is isolated to `app_id: netmedic-rsdkh`, counts only successful `api_call` logs, and routes a negative balance to the passive key. The service rejects provider calls after the inclusive end date or when the required key is missing.
- The shared endpoint is deployed without JWT gateway verification and performs its own user-session/owner checks. No Supabase anon key, provider key, owner credential, or user password may be hardcoded.
- The existing shared Edge Function is app-aware and must receive `app_id: netmedic-rsdkh` for config, login, session, generation, validate, save, and reset operations.
- A failed admin session must clear the local session and return the user to the login state.

### Patient Episodes And History

- A full-width compact pastel-green `Pasien baru` control sits directly below the segmented tabs.
- `Pasien baru` opens a compact identity dialog, clears both drafts after confirmation, and starts a new local episode.
- Successful Magic SOAP and Kronologi generations update the currently active episode.
- History is opened from the app bar and slides in from the right.
- History list labels use the format `[Identitas anonim]` and indicate which outputs are available.
- Opening an item shows both Magic SOAP and Kronologi sections, including explicit empty states when one result is not available.
- History remains stored only in `chrome.storage.local`; no history data is sent anywhere except as part of an explicit AI request.
- History expires automatically 60 days after its last update and may also be manually deleted earlier.
- Every history row has a 30x30px red outline trash action; hover uses a red background with a white icon, and deletion requires identity-specific confirmation.
- On first upgrade, an existing saved result draft is migrated once when no history exists.

## Responsive Rules

- Minimum supported width: 320px.
- Default side-panel gutter: 16px.
- At 520px and wider, gutter and card padding increase to 24px and paired metadata fields use two columns.
- At 370px and narrower, header API text collapses and action rows stack when necessary.
- No viewport may have horizontal scrolling.
- Text must wrap naturally and never be scaled from viewport width.

## Accessibility

- Target WCAG 2.2 AA.
- Normal text contrast must be at least 4.5:1.
- Focus-visible must be present on every interactive control.
- Every icon-only button must have an accessible label and tooltip.
- Labels must be explicitly associated with fields.
- Tab order must follow the visual reading order.
- Reduced-motion must disable non-essential animation.
- Disabled controls must use native `disabled` semantics.

## Content Style

- Use concise clinical Indonesian.
- Prefer concrete labels: `Generate`, `Pasien baru`, `Riwayat`, `Simpan`, `Hapus key`.
- Do not use decorative AI language, promotional copy, or ambiguous actions.
- Status text must state what happened and what the user can do next.

## Prohibited Patterns

- Dark or neon theme.
- Purple gradients, glow effects, decorative orbs, or glass cards.
- Oversized headings or marketing hero sections.
- Desktop sidebar inside the Chrome Side Panel.
- Placeholder-only form labeling.
- Read-only AI result without an editable preview.
- Copy-all behavior in the current MVP; copying remains per result field.
- New frameworks or remote runtime assets.

## QA Checklist

- [ ] Manrope loads from a local extension asset.
- [ ] Top app bar, segmented tabs, cards, dialog, and footer share the same tokens.
- [ ] Magic SOAP and Kronologi use identical component styling.
- [ ] API states are visible and announced.
- [ ] Generate is disabled while loading.
- [ ] Every result field can be copied independently.
- [ ] Keyboard tab switching and focus-visible work.
- [ ] Successful generation opens the matching full-screen result view.
- [ ] Kembali preserves form state and restores focus; Escape follows the same behavior.
- [ ] Starting a new patient clears both drafts and creates a new active episode.
- [ ] History groups Magic SOAP and Kronologi by episode identity and opens in a right-side slide.
- [ ] Layout passes at 320px, 375px, 600px, and short landscape height.
- [ ] No horizontal overflow or overlapping controls.
- [ ] Reduced-motion is respected.
