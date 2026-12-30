# Create an OMN-Go add-on

An add-on makes a feature available to other notes. Its own Markdown page installs the feature, checks the installed code and provides a working example. For a tool used only inside one note, follow the [page guide](https://mvbasov.github.io/OMNHome/pages/create.html).

Build a **Detail switch** that opens or closes every disclosure in a section. You will need Python 3 and the [add-on skill package](https://mvbasov.github.io/OMNHome/add-ons/files/create-omn-go-addon.zip) for the automated builder. Node.js enables additional syntax checks. The resulting note runs without those tools.

## Understand Format 2

Choose a unique, stable ID, an ASCII filename stem and a three-part numeric version. For this example the builder creates a distribution called `DetailSwitch-1.0.0.md`. A received copy opens under `incoming/`. The installed page is `md/Tools/OMN-Go/add-ons/DetailSwitch.md`.

The first blank line ends the note header. Keep the description and manifest inside literal HTML comments. Here is the beginning of the generated page.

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

Keep the manager independent of individual add-ons. It discovers pages by the `OMN-Addon` tag and derives block names from the ID and resource type. Keep function names, checks and marker definitions out of the manifest. Declare only resources you supply. Leave dependencies empty.

- **Static CSS or JS.** Use `{}` for each resource. Keep each complete source block in the page once. The manager reports **Installed** when the marked source matches.
- **Generated CSS.** Use `"css": {"generated":true}`. The manager reports **Present** when it finds the block. The add-on itself regenerates the rules, verifies their contents and handles changes.
- **Unknown types.** Manager 2 reports **Unsupported** and continues to manage recognized types. The included generator supports CSS and JavaScript.

## Prepare the files

Extract the ZIP. Keep the template and scripts together. Create a separate working directory and put the following five files in a folder named `recipe` inside it. The generator provides the user interface, marker lines, installation logic and editor controls.

Use one folder per add-on. These files are local inputs to `scripts/addon.py build`. Only the resulting Markdown goes into OMN-Go. Treat the inputs as code. Review any supplied script before using it. Do not put credentials, remote dependencies or automatic changes on page load into the note.

### Example with CSS and JS

`addon.json` is a build recipe. The builder creates the smaller Format 2 manifest itself.

```json
{
  "id": "detail-switch",
  "filename": "DetailSwitch",
  "name": "Detail switch",
  "version": "1.0.0",
  "description": "Open or close all details in one section of a note.",
  "tags": ["Tools"],
  "usage": "Paste this section in a note. Replace its headings and contents.",
  "ready": "typeof window.omnDetailSwitch === 'function'",
  "signatures": {
    "css": ".ds-switch > button",
    "js": "window.omnDetailSwitch ="
  },
  "change": "Control the details in one section."
}
```

`custom.css` contains bare rules. Scope them to the feature, including media queries. Use `--omn-*` variables for interface colors. Preserve meaningful color data such as a selected swatch.

```css
.ds-switch > button {
  background: var(--omn-bg-surface);
  color: var(--omn-text);
  border: 1px solid var(--omn-border-strong);
  border-radius: 4px;
  min-height: 44px;
  padding: 6px 12px;
}
```

`custom.js` contains classic JavaScript. Isolate helpers with a closure or block. Make the entry point unique. Avoid module imports and global lexical declarations.

```js
window.omnDetailSwitch = function (button) {
  const section = button.closest('.ds-switch');
  if (!section) return;
  const items = Array.from(section.querySelectorAll('details'));
  const open = items.some(item => !item.open);
  items.forEach(item => { item.open = open; });
};
```

Save the next snippet in both `test.html` and `usage.txt`. The first is a working test. The second is the example a reader copies. Do not add a redundant copy icon in the test. The usage section already provides Copy example.

```html
<div class="ds-switch">
<button type="button" onclick="window.omnDetailSwitch(this)">Toggle all</button>
<details><summary>First</summary>One</details>
<details><summary>Second</summary>Two</details>
</div>
```

## Build the note

Set `SKILL` to the extracted folder containing `SKILL.md` and `WORK` to the parent of `recipe`. Run these commands in a shell.

```sh
python3 "$SKILL/scripts/addon.py" build "$WORK/recipe" --out "$WORK/out"
python3 "$SKILL/scripts/addon.py" check "$WORK/out/DetailSwitch-1.0.0.md"
```

The builder refuses to overwrite a file. Use a fresh output folder for a new build. Only distribute the resulting Markdown note. To try the example, import it in OMN-Go, press Install and open the installed copy. Add CSS, then copy and paste the JavaScript into the internal editor. Save, press Check and use Toggle all in Test. Both details should open together and close on the next press.

## Preserve the installation workflow

Use the packaged template as the reference if you adapt an existing page. Keep **Install**, **Check**, **Update**, **Remove** and **Share** in that order. Show the version and the status of the page and its declared resources. Use the active theme, accessible labels and OMN-Go dialogs. Run a read-only check on open. Show a realistic test and an example that readers can copy into another note.

1. Make each add-on work independently of the manager. Verify the installed copy before tagging the received note `OMN-Addon-Processed` and marking its row in `incoming/incoming.md`. Share the permanent note.
2. Keep CSS changes inside the marked block in `css/omn-go-custom.css`. Ask for confirmation, reread the file before writing, preserve unrelated content and verify the result.
3. Keep JavaScript edits manual. Offer Copy JS and Edit JS. For installation place the cursor at the end of `js/omn-go-custom.js`. For updates or removal select the complete block including both marker lines. Ask the user to check the selection and save. In external editors explain manual selection. Never directly save custom JS.
4. Detect damaged, duplicate and nested markers. Refuse ambiguous replacements. Keep functional tests and detection of unmarked code on the add-on page. Removing a resource leaves the page available.
5. For updates preserve the ID, filename, data and settings. Increment the version in the manifest, description and visible text. Explain what changed. Compare the marked resources and tell users which ones need updating.

## Variants and optional files

- Keep `id`, `filename`, `name`, `version` and `description` in every recipe. Use one-line strings. Prefer `lower-kebab-case` and a stable ASCII `PascalCase` stem. Use `history` for previous entries, for example `{"1.0.0":"Initial release."}`. Supply a current `change` for an update. Omit unused optional keys.
- Include at least one of `custom.css`, `custom.js` or `generate.js`. Include `ready` only when supplying JS. Make it a synchronous, side-effect-free JS expression. For a registered action use `typeof window.OMN?.action?.('my-action') === 'function'`. Avoid executing custom JS during inspection. Bind example actions on click because OMN-Go can load custom JS after note content.
- Give `signatures` a distinctive literal substring per resource, preferably a definition or scoped selector. The page checks for these outside its block. Omit keys for absent resources. For pattern-based checks, adapt the generated page's `inspect` locally and test for false positives.
- Omit marker lines, code fences and wrapping tags in bare sources. The builder adds both marker lines. For `detail-switch`, the CSS starts with `/* ====OMN-DETAIL-SWITCH-CSS-BEGIN==== */` and ends with `/* ====OMN-DETAIL-SWITCH-CSS-END==== */`. JS uses `-JS-`. Keep each pair unique. Avoid embedding strings that resemble markers or literal pre, script, or style tags inside a resource. Preserve raw payloads between the lines. The manager compares the actual bytes after newline normalization.
- Keep `test.html` and optional `settings.html` free of blank lines so Markdown parsing does not split raw HTML. The latter goes inside a fieldset that rechecks settings on change. Use unique IDs. Avoid `data-do` and `oa-` IDs reserved by the installer, except to deliberately use its `get` helper.
- Put page-only styles in `page.css`, scoped to `#oa`. Put local test wiring in `page.js`. It shares the page module scope, so wrap it in a block. Use `get('test')` and its `checked` event, `get('settings')`, `root`, `window.omnGoCopyText` and `window.omnDialog` as needed. Keep this code read-only on open. Avoid script tags, embedded untrusted HTML and literal HTML link attributes in scripts that OMN-Go could rewrite.
- Replace `custom.css` with `generate.js` for generated styles. Write the body of `async function generateCSS(current, reset)`. Return nonempty, deterministic CSS text without markers. `current` is the installed CSS body or an empty string. `reset` is true on first check and after the custom stylesheet changes. Recover settings from the installed body only on reset. Use the checked values when the user changes them. Do not write files here. Review local edits before using Update.

## Generated CSS example

Use `settings.html` with `<legend>Spacing</legend><label><input id="oa-compact" type="checkbox"> Compact</label>`. Use a scoped element such as `<p class="omn-note-spacing">Sample text</p>` in both the demo and usage. Set the CSS signature to `.omn-note-spacing {`. Supply this `generate.js`.

```js
const option = get('compact');
if (reset && current) option.checked = current.includes('line-height: 1.25');
return '.omn-note-spacing { line-height: ' + (option.checked ? '1.25' : '1.6') + '; }';
```

The manager checks presence. The page regenerates and compares the rules, so it can also identify different CSS. Test both views.

## Verify a distribution

Run `python3 "$SKILL/scripts/addon.py" check path/to/Note.md`. Supply multiple files for a collection. This checks the standard distribution layout, version, manifest, static markers and selected UI/API requirements. With Node installed it also syntax-checks the page module and static JS without running them. It does not evaluate arbitrary notes or prove runtime behavior.

Inspect any check failure in context. The validator targets the standard standalone layout, so a custom layout may require manual verification. Check that the actual controls are accessible and operate correctly. Make sure copied examples use the public API without relying on the page module.

### Disposable OMN-Go test

Use an isolated desktop data directory and a trusted build when available. Start with clean custom files containing unrelated comments. Do not edit the user's installation to run tests. Use the actual Markdown renderer and a browser. Static HTML preview alone misses note imports, custom resources and editor behavior.

1. Import the file into Incoming notes. In desktop builds that support it, POST raw Markdown as `text/markdown` to `/api/import/note?name=Filename.md`. Open the returned note in the app. A name without its suffix maps to `/<name>.html`.
2. Install via the received page. Verify its permanent location, processed tag and the single installation link in `incoming/incoming.md`. Repeat in a clean instance via Add-on Manager 2 when available. Confirm that installing the page alone leaves custom files untouched.
3. Add the CSS and use Copy JS, Edit JS, paste and Save for JS, as applicable. Check the source text, active state and a real action in Test. Paste the copied example into another note. Check light, dark and narrow screen layouts. Check a fresh page load after changes to custom JS.
4. Make a higher patch version with a visible resource change. Review differences and cancel once. Confirm that cancellation preserves both files. Update the page, then the affected resource. Check the selection including both marker lines and surrounding content. For generated CSS change one option, save, reopen and check that the choice persists.
5. Check duplicate, broken, reversed and nested markers. Refuse changes to ambiguous blocks. Check unmarked code and missing functions on the add-on page. For generated resources verify **Present** in the manager and the more specific result on the page.
6. Remove resources. Check unrelated bytes before and after the block, the permanent note, received copy and index mark. Reinstall and check that markers occur only once. Report which runs were actually performed, including whether Android was tested.

## Use these instructions as a skill

Copy this guide into an assistant and describe what you want to make. For a reusable skill, [download the complete ZIP](https://mvbasov.github.io/OMNHome/add-ons/files/create-omn-go-addon.zip). The ZIP includes SKILL.md, the authoring recipe, test checklist, Python builder and page template.

Import the ZIP in an assistant that supports skill packages, or extract it and select the folder that contains `SKILL.md`. Keep the files together. For a custom version, edit a copy of the instructions and keep the name and description in the header of `SKILL.md`. Review the included code before running it.

Only open the finished note in OMN-Go. The ZIP is for the authoring tools.
