# OMNHome contributor instructions

This file is the **source of truth** for the OMNHome website, OMN-Go pages
and OMN-Go add-ons. It applies throughout this repository. Read it before
creating, updating, reviewing or publishing a note, even if you have an
installed authoring skill.

## Keep one set of rules

- Change a project rule here first. Treat the README, tutorials, published
  Markdown, skill packages and installed skills as supporting material.
  If they disagree with this file, follow this file and flag the discrepancy.
- For a rule change, update the affected guides, examples, templates and
  checks in the same change. See [Authoring guides](#authoring-guides).
  An ordinary page or add-on release does not require a rules change.
- Check actual app behavior against the target version of
  [OMN-Go](https://github.com/mvbasov/OMN-Go). Start with
  `backend/frontend/md/ScriptRules.md`, `backend/frontend/md/UserManual.md`
  and `doc/API.md`. If a rule is incompatible with the app, explain the
  conflict before changing the contract. Keep OMN-Go source out of site work.
- Preserve existing user edits. Keep private notes, settings, credentials
  and test data out of the site. Publishing a note requires an explicit
  request. A request to create a note alone is for private delivery.

## Choose the deliverable

| User needs | Create |
| --- | --- |
| Text, reference material or an answer saved as a note | [Plain Markdown page](#ordinary-pages) |
| A tool that runs inside one note | [Interactive page](#interactive-pages) |
| CSS or JavaScript installed for use across notes | [Format 2 add-on](#format-2-add-ons) |
| A catalogue, tutorial or other website change | [Static site files](#website) |

Deliver the finished UTF-8 `.md` directly. Use a ZIP for a note only on
request or if the delivery channel changes its bytes. Check that the
extracted note is identical. Skill ZIPs are authoring tools.

## Ordinary pages

Use a stable `UpperCamelCase.md` name for a new plain or interactive page.
Put the version inside the note. For example, `ReviewChecklist.md` starts
with exactly four fields in this order, a blank line, a literal description
comment, another blank line and the content.

```markdown
Title: Review checklist
Date: 2026-12-30 09:11:39
Tags: Writing, Review
Author: ChatGPT

<!-- DESCRIPTION:
v1.0.0
Check a note before sharing it.
-->

## Before sharing

- Check the title and links.
- Remove private information.
```

- Replace the example timestamp with the creation time in **UTC**. Use
  `date -u '+%Y-%m-%d %H:%M:%S'`. Write no `Z`, offset or zone label.
  See [OMN-Go decision 0023](https://github.com/mvbasov/OMN-Go/blob/master/doc/decisions/0023-write-each-time-in-utc.md).
- Use relevant comma-separated tags and the actual credited author.
  Keep the description under 1,000 characters. Explain any data changes.
  Preserve literal comment delimiters and line breaks.
- For plain notes use Markdown only after the description. Use fenced code
  blocks for examples. The app supplies typography, layout and colors.
- When editing, preserve the original filename, creation date, authorship,
  metadata, links, data and behavior outside the requested change. Keep
  existing version conventions. Update the description and visible version
  together for a release. Leave `Imported` and `Modified` to OMN-Go and omit
  device-specific timestamps from public distribution copies.

## Interactive pages

- Keep the tool self-contained and usable offline. Use separate top-level
  blocks for `<style>`, a unique root element and `<script type="module">`.
  Separate blocks with blank lines. Avoid blank lines inside raw HTML blocks.
  Goldmark can end a raw container at the first blank line.
- Scope every CSS selector, DOM query, event and generated control to the
  tool. Include resets, comma-separated selectors and media rules. Reserve
  `omn-` IDs and classes for the app. Inherit the font. Leave the app header,
  metadata, scrolling and footer intact.
- Use semantic `--omn-*` colors for surfaces, text, controls and status.
  Pair `--omn-accent` with `--omn-on-accent`. Use `currentColor` in icons.
  Respect light, dark, automatic and custom themes. Preserve meaningful
  colors in samples, gradients, checkerboards and exported graphics.
- Support Chromium 85 WebView. Provide fallbacks for newer features such as
  `:has()`, nesting and `color-mix()`. Use real labels, keyboard focus,
  wrapping controls and touch targets around 44 px. Give icon buttons names.
- Use module scope or isolate classic scripts in a block or closure. Export
  only intentional public functions on `window`. Initialize safely on every
  visit. Keep opening and checking a note read-only.
- Use `window.omnGoCurrentNoteName()` for the open copy, including incoming
  notes. Call `await window.omnGoCopyText(text)` on a user action and offer
  manual copying if it fails. Use `window.omnDialog` and handle cancellation.
- Validate imports. Render untrusted text with `textContent`. Keep persistent
  data separate from note source. Document storage and backup. Confirm
  destructive changes, reread before writing, stop on a conflicting edit,
  preserve unrelated records and verify the saved result.

## Format 2 add-ons

Use the following distribution header and exactly one JSON manifest in a
literal `OMN-ADDON` comment. This format has its own metadata rules.
Here is the start of `DetailSwitch.md`.

```markdown
Title: Detail switch
Category: Tools
Tags: OMN-Addon, Tools
FileName: Tools/OMN-Go/add-ons/DetailSwitch

<!--- DESCRIPTION:
v1.0.0
Open or close all details in one section of a note.
--->

<!-- OMN-ADDON
{
  "format": 2,
  "id": "detail-switch",
  "name": "Detail switch",
  "filename": "DetailSwitch",
  "version": "1.0.0",
  "description": "Open or close all details in one section of a note.",
  "resources": { "css": {}, "js": {} },
  "dependencies": []
}
-->
```

- Choose a unique lower-kebab-case ID and an ASCII UpperCamelCase filename
  stem. Keep both stable. Use three numeric version parts. Increment the
  version for updates and keep the manifest, description, visible version
  and release notes consistent. Preserve settings and data.
- Declare only resources supplied. Use `{}` for static CSS or JS and
  `{"generated":true}` for generated CSS. Leave dependencies empty.
  Keep marker names, functions and checks out of the manifest. Do not add
  new resource kinds, old marker checks or migration code to an add-on.
- Derive each marker from the uppercase ID and resource type. Place each
  marker on its own line. Include each static block exactly once in the
  distribution. For example, the JavaScript pair is
  `/* ====OMN-DETAIL-SWITCH-JS-BEGIN==== */` and
  `/* ====OMN-DETAIL-SWITCH-JS-END==== */`. Substitute `CSS` for `JS` for
  styles. The builder adds these lines to bare inputs.
- Keep shared CSS specific to its feature. Isolate shared classic JS and
  expose only its public API. Scope the installer UI as for interactive
  pages. Detect unmarked implementations and refuse ambiguous edits to
  duplicate, damaged, reversed or nested blocks.

### Installation and management

1. Make every add-on usable without the manager. Put **Install**, **Check**,
   **Update**, **Remove**, **Share** at the top in that order. Show page and
   resource status, version, instructions, a realistic test and a copyable
   usage example. Avoid extra copy controls in the test. Check on open.
2. Install the received page from `incoming/` to
   `md/Tools/OMN-Go/add-ons/<Stem>.md`. Verify that copy first. Then tag
   the received note `OMN-Addon-Processed` and mark its row once in
   `incoming/incoming.md` with the installed link. Keep the received copy.
   Share the permanent note. Installing a page leaves custom files untouched.
3. For `css/omn-go-custom.css`, confirm the operation, reread, change only
   the owned block and verify the result. For generated CSS, recover saved
   settings and compare the regenerated rules on the add-on page.
4. For `js/omn-go-custom.js`, let the user edit and save. Offer Copy JS
   and Edit JS as applicable. Place the cursor at the end for installation.
   For update or removal select the complete block including both markers.
   Tell external editor users how to select it manually. Never save custom
   JS directly. Recheck after save and reload.
5. Keep page updates separate from resource updates. Show differences before
   replacing local edits. Removing resources leaves the installed note.
6. Keep `md/Tools/OMN-Go/AddonManager.md` separate. It uses the
   `OMN-Addon-Manager` tag and `OMN-ADDON-MANAGER` manifest. Discover add-ons
   by tag and manifest. Never add a list of known add-ons to the manager.
   Derive history from processed incoming notes. For static resources,
   **Installed** means the marked text matches after newline normalization.
   For generated CSS, **Present** means the block exists. The add-on checks
   the actual rules. Report unknown resource kinds as **Unsupported**.

## Website

- GitHub Pages serves `master` from `docs/` at `/OMNHome/`. Keep the site
  static with relative internal links, local assets and no build step.
  Preserve `.nojekyll`. Use `docs/css/omn-home.css` and `docs/js/omn-home.js`.
  Follow adjacent pages for metadata, navigation, active tab, theme startup
  and footer. Keep text concise and controls accessible.
- Publish pages in `docs/pages/files/` and add-ons in `docs/add-ons/files/`.
  Use stable download names even if a builder emits `Stem-1.0.0.md`.
  Update the corresponding `index.html` entry, jump link, version, size in
  KiB, description, download, copy and source links. Keep Add-on Manager
  first. Check affected home page links and preserve existing anchors.
- After editing `ThemeButton.md`, `ColorPicker.md` or `LegacyPageAdapter.md`,
  copy the canonical add-on bytes to `docs/pages/files/`. Keep old page
  fragment redirects and their plain links working.
- Keep scheme JSON in `docs/pages/files/schemes/`. Use
  `tools/scheme-preview.py` for previews and `tools/subset-icons.py` for
  new icon glyphs. The documentation viewer reads upstream OMN-Go documents
  using `docs/js/omn-docs.js`. See the [README](README.md) for procedures.

### Authoring guides

For each affected library, maintain the following together under `docs/`.

| Library | Web guide | Instruction and package stem |
| --- | --- | --- |
| Pages | `pages/create.html` | `pages/files/create-omn-go-page` |
| Add-ons | `add-ons/create.html` | `add-ons/files/create-omn-go-addon` |

The `.md` serves both Download Markdown and Copy instructions. Escape example
code in the HTML. Each `.zip` contains a folder with `SKILL.md` and its tools,
references and assets. Update all affected parts from the rules here. Never
replace this file with an installed skill. Published ZIPs and personal
installations are snapshots. Report which copies changed and which still
need refreshing.

## Verify the change

Run the checks relevant to the files changed. Report what passed and what
you could not test. Use disposable data for runtime tests.

- **Site.** Serve over HTTP under `/OMNHome/`. Check links and fragments,
  mobile and desktop layout, theme switching, downloads and copied bytes.
- **Packages.** Extract into fresh directories. From the respective package
  roots run `python3 scripts/check.py ReviewChecklist.md` for a new page
  (use `--existing` for old pages) and `python3 scripts/addon.py check File.md`
  for a Format 2 add-on. Supply actual note paths. Run with Node.js available
  for script syntax checks. Check the packaged examples and guide recipes.
- **Notes.** Review scripts before opening. Import into real OMN-Go and
  check rendering, narrow screens, themes, inputs, clipboard failure, offline
  use, reload and repeat import. Check data survival and cancellation.
- **Add-ons.** Test standalone and manager installation, resource status,
  a working example in another note, update, cancellation, marker selection,
  malformed blocks, removal and reinstall. Verify unrelated bytes survive.
  Distinguish desktop browser tests from Android WebView tests.
- **Delivery.** Check the diff and run `git diff --check`. For manual
  publication provide a numbered unified Git patch and a matching separate
  commit message with a `Co-authored-by` trailer. Use `git diff --binary`
  for ZIP or other binary changes. Verify application against the stated
  base revision. Leave committing and pushing to the maintainer unless asked.
