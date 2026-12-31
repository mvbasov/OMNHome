# Create an OMN-Go add-on

A Format 3 add-on is one Markdown note. Install [Add-on Manager](https://mvbasov.github.io/OMNHome/add-ons/#addon-manager) first on OMN-Go v26.12.7 or later. For a tool used in one note only, see the [page guide](https://mvbasov.github.io/OMNHome/pages/create.html).

## Understand Format 3

Use the [authoring package](https://mvbasov.github.io/OMNHome/add-ons/files/create-omn-go-addon.zip) with Python 3 and Node.js. The manager reads the OMN-Addon tag and the JSON comment in each note. Keep the ID and filename stable across releases. Increase the version for every published change. The core field specifies the minimum compatible library version. Never add your ID to Manager.

Manager installs Core in `js/omn-go-addons.js` and a small shared loader in `js/omn-go-custom.js`. A call to `await omnAddon('color-picker', '#FF0000', options)` loads `js/add-ons/color-picker.js` once per page and returns the default function's result. The loader shares concurrent imports. A missing module opens a dialog and returns null. Use `data-omn-addon="theme-button"` to load on page startup and run an optional exported `init()` once. Ordinary notes do not load Core.

Core supplies Check, Share, Install, Update and Remove. It verifies the complete module file and the matching block in `css/omn-go-custom.css`. Leave these operations to Core. Use OMN-Go theme tokens and keep functional sample colors intact. Preserve other files, settings and unrelated CSS. Never request deletion permission in a note script.


## Prepare the files

Create a folder named `DetailSwitch`. Put the following files inside. These files are local inputs to `scripts/addon.py build`. Only the resulting Markdown goes into OMN-Go. Treat the inputs as code. Review any supplied script before using it. Do not put credentials, remote dependencies or automatic changes on page load into the note.

### Detail switch

`addon.json` is a build recipe. The builder creates the smaller Format 3 manifest itself.

```json
{
  "id": "detail-switch",
  "filename": "DetailSwitch",
  "name": "Detail switch",
  "version": "1.0.0",
  "description": "Open or close all details in one section of a note.",
  "tags": ["Tools"]
}
```

`custom.css` contains bare rules. Scope them to the feature, including media queries. Use `--omn-*` variables for interface colors. Preserve meaningful color data such as a selected swatch.

```css
.omn-detail-switch > button {
  background: var(--omn-bg-surface);
  color: var(--omn-text);
  border: 1px solid var(--omn-border-strong);
  border-radius: 4px;
  min-height: 44px;
  padding: 6px 12px;
}
```

`custom.js` exports one default function. Keep helpers private to the module. Avoid global side effects.

```js
export default function toggle(button) {
  const section = button.closest('.omn-detail-switch');
  if (!section) return;
  const items = Array.from(section.querySelectorAll('details'));
  const open = items.some(item => !item.open);
  items.forEach(item => { item.open = open; });
};
```

`test.html` contains working HTML. For this example use the same content in `usage.txt`, which contains literal Markdown or HTML copied into a user's note. Do not add a redundant copy icon in the test. The usage section already provides Copy example.

```html
<div class="omn-detail-switch">
<button type="button" onclick="omnAddon('detail-switch',this)">Toggle all</button>
<details><summary>First</summary>One</details>
<details><summary>Second</summary>Two</details>
</div>
```

## Generated CSS

For configurable CSS replace `custom.css` with `generate.js`. Keep `custom.js` only if the feature needs it. The builder also accepts `settings.html`. Avoid blank lines inside raw HTML and use unique IDs. For example, put `<input id="oa-size" type="number" min="1" max="6" value="2">` in a label in settings.html and supply this generator.

```js
function generate(r, text, reset) {
  const input = get('size');
  const begin = text.indexOf(r.start), end = text.indexOf(r.end);
  if (reset && begin >= 0 && end > begin) {
    const saved = text.slice(begin, end).match(/border-width: ([1-6])px/);
    if (saved) input.value = saved[1];
  }
  if (!/^[1-6]$/.test(input.value)) throw Error('Choose a width from 1 to 6.');
  const rule = '.omn-detail-switch > button { border-width: ' + input.value + 'px; }';
  r.block = [r.start, rule, r.end].join('\n');
}
```

Keep the generator free of writes. Core passes the current CSS and the marker pair. It refreshes the comparison when settings change. For an embedded interface use the Color schemes note as a working example of `api.apply(value)` and `api.apply(null)`. Never duplicate installation code.

## Build and verify

From the extracted package folder run the following commands. Use a fresh output folder.

```sh
python3 scripts/addon.py build DetailSwitch --out out
python3 scripts/addon.py check out/DetailSwitch-1.0.0.md
```

Review the complete source before importing. The validator checks structure and JavaScript syntax without running the note. Use a disposable installation for functional tests.

1. With Manager missing, check that the note links to Manager. Install Manager. Receive the note, check the review screen and cancel once. Confirm installation and check the processed tag and incoming link.
2. Open the permanent note in Tools/OMN-Go/add-ons. Try Test and copy Usage into an ordinary note. Check a narrow screen, both themes, offline use and reload.
3. Receive a newer version and test Update. Verify that edited modules and duplicate CSS markers stop automatic replacement. Check generated CSS on its own page. Manager reports Present when it finds the block.
4. Test removal with permission off. Then allow temporary deletion for `html/js/add-ons` locally in Config. Remove and check Trash. Disable permission. Verify unrelated bytes, settings and the installed note survive. Reinstall and reload.

## Use these instructions as a skill

Download the [complete package](https://mvbasov.github.io/OMNHome/add-ons/files/create-omn-go-addon.zip) for the template, builder and checks. For an assistant that accepts instructions only, copy this guide and supply the package files when requesting a build. Follow the [repository rules](https://github.com/mvbasov/OMNHome/blob/master/AGENTS.md) if a snapshot differs.
