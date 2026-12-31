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
| CSS or JavaScript installed for use across notes | [Format 3 add-on](#format-3-add-ons) |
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

## Format 3 add-ons

Distribute one Markdown note per add-on. Require OMN-Go v26.12.7 and the
installed Add-on Manager. Use only Format 3. Do not migrate old notes.

- Keep Title, Category (Tools), Tags (include OMN-Addon) and FileName
  (Tools/OMN-Go/add-ons/Stem), then a DESCRIPTION with vX.Y.Z and summary.
  Use one literal `<!-- OMN-ADDON` JSON comment closed by `-->`.
- Include format 3, unique lower-case hyphenated id (start with a letter,
  up to 63 ASCII letters, digits and hyphens), name, UpperCamelCase filename
  stem, version, description, minimum core version and resources.
- Use `"js": {}` for a native module with one default function, optional
  init() for early loading. No markers. Use `"css": {}` for static CSS.
  Precede each matching fenced source with `<!-- OMN-RESOURCE js -->`
  or its css equivalent and a blank line. Use exact paired CSS markers
  `/* ====OMN-DETAIL-SWITCH-CSS-BEGIN==== */` and matching END derived
  from the ID. Use `"css": {"generated":true}` with a page generator
  instead of a static fence for configurable CSS.
- Use the shared mount and themed controls from the published example.
  Keep a visible Manager link when Core is missing. Keep Color schemes
  controls inside How this page works. Keep test and usage examples usable
  offline. Ordinary notes call `await omnAddon(id, ...args)`. Add
  `data-omn-addon="theme-button"` for early initialization when needed.
- The standalone Manager at Tools/OMN-Go/AddonManager embeds and repairs
  js/omn-go-addons.js (same version) and a separately versioned marked
  loader in js/omn-go-custom.js. Ordinary notes load only the loader and
  requested js/add-ons/<id>.js files. Keep discovery tag-based. Do not
  add a catalog to the manager or run received scripts during discovery.
- Confirm page and static assets together. Recheck ownership and content,
  verify saves, then tag the incoming copy OMN-Addon-Processed and link
  the installed version on the incoming index. Keep history and settings.
  Report generated CSS as Present in Manager. Check rules on the page.
  Preserve unrelated bytes. Use local temporary delete permission and
  digest-bound prepare/confirm to move matching JS to Trash. Never grant
  permission automatically. Leave changed files for review.


### Example distribution

```text
Title: Detail switch
Category: Tools
Tags: OMN-Addon, Tools
FileName: Tools/OMN-Go/add-ons/DetailSwitch

<!--- DESCRIPTION:
v1.0.0
Toggle all disclosures in a section.
--->

<!-- OMN-ADDON
{
  "format": 3,
  "id": "detail-switch",
  "name": "Detail switch",
  "filename": "DetailSwitch",
  "version": "1.0.0",
  "description": "Toggle all disclosures in a section.",
  "core": "3.0.0",
  "resources": { "css": {}, "js": {} }
}
-->
```

Keep the ID, filename and changelog. Use vYY.MM.release for Manager and
add-on releases, starting at 1 each month. Omit the v in JSON. Switch
existing add-ons on their next functional or content change. Do not
release an add-on solely to renumber it. The format number
and minimum Core version are independent of the page version.
Preserve the permanent page and its settings on removal. Use
`OMN-Addon-Manager` and `OMN-ADDON-MANAGER` for Manager itself. Keep
the distribution free of processed tags. Only share permanent pages.
Reject conflicting IDs, unexpected paths and malformed marker pairs.
Keep incoming history in the notes and the index. Do not copy it to a
registry. Check the real feature from another note before release.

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
- After editing `ThemeButton.md`, `ColorPicker.md`, `ColorSchemes.md` or
  `LegacyPageAdapter.md`,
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
  for a Format 3 add-on. Supply actual note paths. Run with Node.js available
  for script syntax checks. Check the packaged examples and guide recipes.
- **Notes.** Review scripts before opening. Import into real OMN-Go and
  check rendering, narrow screens, themes, inputs, clipboard failure, offline
  use, reload and repeat import. Check data survival and cancellation.
- **Add-ons.** Test manager and add-on installation, resource status,
  a working example in another note, update, cancellation, marker validation,
  malformed blocks, removal and reinstall. Verify unrelated bytes survive.
  Distinguish desktop browser tests from Android WebView tests.
- **Delivery.** Check the diff and run `git diff --check`. For manual
  publication provide a numbered unified Git patch and a matching separate
  commit message with a `Co-authored-by` trailer. Use `git diff --binary`
  for ZIP or other binary changes. Verify application against the stated
  base revision. Leave committing and pushing to the maintainer unless asked.
