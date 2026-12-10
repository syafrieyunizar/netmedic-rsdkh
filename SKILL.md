---
name: netmedic-sidepanel-ui
description: Applies the Netmedic AI light clinical dashboard system to the Netmedic RSDKH Chrome Side Panel. Use when creating, modifying, or reviewing this extension's UI and UX.
---

# Netmedic AI Side Panel UI

## Source Of Truth

Read `DESIGN.md` before changing any visible UI. The supplied Netmedic RSDKH HTML reference defines the visual direction. `DESIGN.md` defines its approved Side Panel adaptation and tokens.

## Product Context

- Product: Netmedic RSDKH.
- Surface: Chrome MV3 Side Panel.
- Audience: clinicians and medical reviewers.
- Stack: vanilla HTML, CSS, and JavaScript.
- Language: Indonesian.
- Mode: light clinical dashboard.

## Required Visual System

- Use locally bundled Manrope at weights 400–700.
- Use `#f9f9f9` canvas, white cards, teal `#006874` primary, and `#c4c6d0` borders.
- Use a 4px spacing rhythm and 12–16px radii.
- Use a sticky top app bar, sticky pill tabs with a sliding indicator, an input card, a full-screen result view, and bottom status bar.
- Keep segmented tabs compact at approximately 30px content height and provide contextual `i` help beside each form heading.
- Use outline SVG icons with consistent 2px stroke.
- Keep all interactive targets at least 44x44px.

## Implementation Rules

1. Reuse existing semantic HTML and JavaScript IDs before adding markup.
2. Use CSS variables from `sidepanel.css`; do not introduce raw colors inside component rules.
3. Apply every component treatment to both Magic SOAP and Kronologi.
4. Preserve editable AI outputs and copy-per-field behavior.
5. Preserve API configuration security and all validation states.
6. Prefer native controls and native `<dialog>`; do not add a framework or UI dependency.
7. Keep font and other runtime assets local for MV3 CSP and offline use.
8. Do not modify legacy application runtime code. A shared, idempotent database migration may be mirrored across related repositories only when the user explicitly requests it.
9. Keep `app_id: netmedic-rsdkh` on every shared backend request; never infer it from visible UI text.
10. Keep provider API keys server-side. Version 2.1 uses only the admin API path; the user connection page shows only the bordered AI login, plain-language connection status, and one `Aktifkan AI` action. Legacy personal-key values remain stored but hidden and unused.

## Component Contract

### App Shell

- The header must show Netmedic RSDKH, the cached `Token bersama` Rupiah amount, and compact support/history/settings buttons.
- Desktop drawer navigation from the reference must collapse into segmented tabs.
- The content canvas must remain scrollable without horizontal overflow.
- The bottom status bar must remain visible without covering content.
- Place a compact `Support` action beside History. It opens the support dialog manually without changing the local 14-day automatic reminder timestamp.
- Gate both tabs behind one shared anonymous identity form that requires age plus explicit gender or a recognized honorific such as `Tn.`/`Ny.`. Once confirmed, replace it with a sticky patient bar and a red change-patient action; never render a second identity field inside either tab.

### Cards

- Inputs must live in a top-level card; results must not be rendered below that card.
- Card title anatomy: teal kicker, heading, divider.
- A card must use white surface, subtle border, 16px radius, and low shadow.
- Do not place cards inside cards.

### Forms

- Every field must have a visible associated label.
- Focus must use the teal focus ring defined in `DESIGN.md`.
- Validation errors must appear in the nearest live status region.
- Provider-specific settings must use progressive disclosure.
- Settings must open as a full-height hub with separate Koneksi AI, Kamus Produk RSDKH, and Panel Admin subpages. Preserve a visible back action and contextual save controls.
- Keep the optional clinical-photo action attached to Objective. Store only its generated text in the draft; never persist the image itself.
- Apply the bundled Manrope stack explicitly to every field and label so no SOAP section falls back to a browser control font.

### Actions

- Generate and Save are primary teal commands.
- Clear and Cancel are outlined secondary commands.
- Delete API key is destructive red.
- Loading must disable the initiating button and replace its label with progress text.
- Keep the result-level `Input SOAP` action exclusive to Magic SOAP. Require a compact patient-status choice before sending the current editable S/O/A/P values directly to the active RSDKH content script without another AI parsing call. Map inpatient to `Diagnosa Awal` and outpatient to `Primary / utama`; do not branch any other automation step.

### e-Resep Automation

- Keep e-Resep UI and selectors in `hospital/rsdkh/`; never place hospital DOM automation in shared side-panel code.
- Use a native dialog with three prescription modes, editable repeated item cards, inline warnings, and a clinician confirmation gate.
- Name the emergency replacement mode `Resep Pergantian IGD`. Rawat Jalan must ask an optional number of treatment days and clearly state the 10-pcs fallback.
- Calculate Qty deterministically after catalog matching: infusion by tpm, injection by dose/frequency versus package strength, solid oral medicine by frequency and duration, and syrup as one bottle by default.
- Keep the editable RSDKH term dictionary in Settings and storage local; bundled aliases provide defaults but must never modify the source product catalog.
- Never auto-select an ambiguous product or silently skip a failed item.
- Insert products serially, wait until Angular enables Tambah, and verify row/reset state before one automatic retry. Preserve completed-item state so retry cannot duplicate successful rows.
- Do not bump the extension version until generation and one complete live eRM insertion have both been verified.

### API Settings

- The user connection page must not reveal provider, endpoint, API key, or model details. Keep those controls exclusively in the authenticated owner panel.
- All AI generation uses the public `netmedic-rsdkh` admin config and a registered, device-bound user session.
- The header shows `Token bersama` only after AI access is active and a current cached snapshot exists. It opens a compact detail dialog without fetching. Snapshot periods follow global WITA boundaries every three hours. The backend blocks provider calls after the inclusive end date set by the owner. The backend selects the active key at zero or above and the passive key below zero.
- AI failures stay on the current screen, show the backend/provider message and elapsed time, and offer sanitized `Salin detail`; session failures also offer `Login ulang`.
- Owner validate/save/reset actions require main admin credentials and must send them only to the shared Edge Function.
- Reset is destructive, requires confirmation, and must leave the provider inactive until a new key is saved.
- Owner user management reuses the shared global account table and supports list, create, password reset, and confirmed deletion without persisting passwords locally.
- Never reveal owner API or user controls before `login` succeeds. The unauthenticated panel contains only username, password, login action, and inline status.
- The authenticated owner panel contains `API Key`, `Pengguna`, `Katalog`, and `Token` tabs. The Token tab edits rates, pulse, and calculation start date, while usage totals remain read-only.

### Results

- Open the matching full-screen result view immediately after a successful generate.
- Provide a predictable Kembali action that preserves the form and restores focus.
- Do not render per-tab Lihat hasil terakhir actions; use the shared patient history slide.
- Animate forward and backward navigation with transform/opacity and respect reduced motion.
- Results must remain editable after generation.
- Editable result textareas auto-grow to their content and must not expose manual resize handles.
- Warning/JKN metadata is not an editable field; show one red conditional alert only when content exists.
- Magic SOAP chronology metadata is not an editable field; show one yellow conditional alert only when chronology is required.
- The yellow alert provides `Buat kronologi`, which transfers the chronology effect into editable Kronologi input without clearing its scenario draft.
- Copy remains per output field for this MVP.

### Patient History

- Place one compact full-width pastel-green Pasien baru action below the tabs.
- Starting a new patient asks for anonymous identity, clears both drafts, and starts a new episode.
- Persist generated SOAP and Kronologi output under the active episode in chrome.storage.local.
- Open history from an app-bar icon as a right-side slide with identity list and combined episode details.
- Retain history for at most 60 days from its last update and provide a confirmed 30x30px destructive trash action per episode.
- Copy success must be visible and announced without layout shift.

### Support Reminder

- Show the support dialog automatically on first use and then at most once every 14 days, keyed only by a local timestamp.
- The modal contains the approved maintainer message, a donation link, a green WhatsApp `Kontak` action, and `Tutup`.
- Opening the modal manually from the header must not postpone the next automatic reminder.

### Duty Shift Dashboard

- Keep each patient's workflow checklist manual-only; eRM observation and AI generation must never activate an item.
- Render the workflow toggles in the approved order from `Ketikan WA` through `Resep Ranap` and persist them per encounter.
- Allow one optional user-named `Lain-lain` toggle per encounter and keep the workflow controls at a compact 31px visual height.
- Do not restore the legacy operational-status dropdown or automatic Pengkajian IGD indicator.
- Pair the round completion action with a per-encounter `Rencana?` selector for rawat inap or rawat jalan.
- Use a green check to complete a patient and a red X to return a completed patient to active status; announce both actions in a top-right toast.

## Interaction States

Every interactive component must define:

- default
- hover
- focus-visible
- active
- disabled
- loading when applicable
- success/error when applicable

State may use color only as reinforcement. A text label, icon, dot, or disabled semantic must also communicate the state.

## Responsive Behavior

- Test at 320px, 375px, and 600px widths.
- Test short landscape height with the Settings hub and each subpage open.
- Collapse the API status label below 370px while keeping its accessible name.
- Use two columns only from 520px when content remains readable.
- Stack action buttons when the available width cannot hold them safely.

## Accessibility Gates

- WCAG 2.2 AA contrast.
- Visible keyboard focus.
- Arrow-key navigation for tabs.
- Correct `aria-selected`, `aria-controls`, labels, and live regions.
- Icon-only controls must have accessible names and tooltips.
- `prefers-reduced-motion` must remove non-essential animation.
- No text clipping, control overlap, or horizontal scroll.

## Never Do

- Do not restore the previous black/green/yellow theme.
- Do not use Poppins for this interface.
- Do not import Tailwind, Material Symbols, remote fonts, or other runtime libraries.
- Do not create a desktop sidebar inside the Side Panel.
- Do not add marketing sections, decorative gradients, glass effects, or oversized hero text.
- Do not change clinical prompts while performing UI work.

## Delivery Check

Run:

```powershell
node --check sidepanel.js
node --check background.js
node sidepanel.js
```

Then verify Magic SOAP, Kronologi, settings, API validation states, copy actions, and responsive layout in Chromium before delivery.

## Release Packaging

Whenever a new feature or behavior change is completed, or the user asks to bump the extension version:

1. Increment the patch version in `manifest.json` and update every visible version label.
2. Run the delivery checks, commit, and push the source changes.
3. Run `powershell -ExecutionPolicy Bypass -File .\build-release.ps1` after the commit.
4. Verify and report the ZIP path and embedded manifest version.

The Chrome Web Store package must be named `netmedic-rsdkh-v<version>.zip` and stored in the repository root. Never place it beside the repository or include `.git` in the archive.
