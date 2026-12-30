Title: Color picker
Category: Tools
Tags: OMN-Addon, Color
FileName: Tools/OMN-Go/add-ons/ColorPicker

<!--- DESCRIPTION:
v2.0.0
Pick a color in HSL or RGB. Use the result in a note or compare a camera color with its white balance correction.
--->

<!-- OMN-ADDON
{
  "format": 2,
  "id": "color-picker",
  "name": "Color picker",
  "version": "2.0.0",
  "filename": "ColorPicker",
  "description": "Pick a color in HSL or RGB. Use the result in a note or compare a camera color with its white balance correction.",
  "resources": {
    "css": {},
    "js": {}
  },
  "dependencies": []
}
-->

<style>
#oa {margin:0 auto;max-width:42em;padding:0 4px;line-height:1.45;overflow-wrap:anywhere;color:var(--omn-text)}
#oa [hidden]{display:none!important}
#oa .oa-bar,#oa .oa-state,#oa .oa-state span,#oa .oa-actions,#oa .oa-action,#oa .oa-example {display:flex;align-items:center;gap:7px;flex-wrap:wrap}
#oa .oa-bar,#oa .oa-state {justify-content:center}
#oa .oa-bar button {display:grid;place-items:center;min-height:42px;width:clamp(39px,14vw,51px);border:1px solid var(--omn-border-strong);color:var(--omn-text-strong);background:var(--omn-bg-surface);border-radius:5px;padding:0}
#oa .oa-bar button.oa-main {background:var(--omn-accent);color:var(--omn-on-accent);border-color:var(--omn-accent)}
#oa .oa-bar button[data-do=remove]:enabled {color:var(--omn-danger)}
#oa button:disabled {opacity:.34;cursor:default}
#oa button:enabled,#oa summary {cursor:pointer}
#oa button:enabled:hover {background:var(--omn-bg-hover);color:var(--omn-text-strong)}
#oa :focus-visible {outline:2px solid var(--omn-accent);outline-offset:2px}
#oa .oa-state {gap:12px;padding:11px 0;font-size:.875em;border-bottom:1px solid var(--omn-border)}
#oa .oa-state span {gap:4px}
#oa .oa-state i,#oa .oa-action i {font-size:19px}
#oa .oa-good {color:var(--omn-success)}
#oa .oa-attention {color:var(--omn-accent)}
#oa .oa-none {color:var(--omn-text-faint)}
#oa .oa-alert {color:var(--omn-danger)}
#oa .oa-desc {margin:13px 0}
#oa details {border-top:1px solid var(--omn-border-soft)}
#oa summary {font-weight:bold;color:var(--omn-text-heading);padding:10px 0;list-style:none}
#oa summary::-webkit-details-marker {display:none}
#oa summary::before {font:20px/1 'Material Icons';content:"chevron_right";vertical-align:middle;margin-right:6px;color:var(--omn-text-muted)}
#oa details[open] summary::before {content:"expand_more"}
#oa .oa-label,#oa .oa-report,#oa .oa-info {font-size:.9em;margin:0 0 10px}
#oa .oa-label {color:var(--omn-text-muted)}
#oa .oa-report div {display:flex;justify-content:space-between;gap:10px;padding:3px 0}
#oa .oa-report b {text-align:right}
#oa .oa-action {display:inline-flex;font:inherit;font-size:.92em;font-weight:bold;border:0;border-radius:4px;text-decoration:none;background:transparent;color:var(--omn-accent);padding:8px 3px;box-shadow:none}
#oa .oa-actions {margin:0 0 8px;gap:4px 14px}
#oa pre,#oa .oa-example,#oa pre code {font-family:var(--omn-code-font,monospace);font-size:var(--omn-code-size,.875rem);line-height:1.4;background:var(--omn-code-bg);color:var(--omn-code-text);white-space:pre-wrap;overflow-wrap:anywhere}
#oa pre,#oa .oa-example,#oa input[type=text] {width:100%;margin:0 0 10px;padding:11px;border:0;box-sizing:border-box;border-radius:4px}
#oa pre code,#oa .oa-example code {padding:0;background:transparent;color:inherit;font:inherit}
#oa .oa-example {display:block;text-align:left}
#oa input[type=text] {background:var(--omn-bg-surface);border:1px solid var(--omn-border-strong);font:inherit;color:var(--omn-text);caret-color:var(--omn-accent)}
#oa input[type=text]::placeholder {color:var(--omn-text-muted);opacity:1}
#oa .oa-msg:not(:empty) {padding:5px 8px;margin:6px 0 10px;border-left:3px solid var(--omn-accent);background:var(--omn-bg-inset)}
#oa ol {padding-left:1.5em;margin-top:0}
#oa li {margin-bottom:5px}
#oa #picker-demo button {font:inherit;font-size:.9em;padding:8px;background:var(--omn-bg-surface);color:var(--omn-text);border:1px solid var(--omn-border-strong);border-radius:4px}
#oa #picker-demo button:hover {background:var(--omn-bg-hover)}
#oa #picker-result {display:block;margin:8px 0}
</style>

<div id="oa">
<div class="oa-bar" role="group" aria-label="Add-on actions"></div>
<div class="oa-state"><b>v2.0.0</b><span id="oa-page">Checking…</span><span id="oa-css"></span><span id="oa-js"></span></div>
<div id="oa-message" role="status" class="oa-msg"></div>
<a id="oa-installed" class="oa-action" hidden>Open installed page</a>
<div class="oa-desc">Pick a color in HSL or RGB. Use the result in a note or compare a camera color with its white balance correction.</div>
<details id="oa-status"><summary>Status details</summary>
<div class="oa-report" id="oa-report"></div>
<div class="oa-info" id="oa-next"></div>
<div class="oa-actions">
<button type="button" class="oa-action" data-do="compare" hidden>Show differences</button>
<button type="button" class="oa-action" data-do="reload" hidden>Reload page</button>
</div>
<pre id="oa-diff" hidden></pre>
</details>
<details id="oa-test"><summary>Test</summary>
<div class="oa-label">Change the background or text color. Reload the page to reset the sample.</div>
<div id="picker-demo">
<button type="button" data-color="">Background</button>
<button type="button" data-color="">Text</button>
<p id="picker-sample" style="padding:1.25em;border-radius:8px;text-align:center">The quick brown fox jumps over the lazy dog.</p>
<button type="button" id="picker-wb">Try white balance</button>
<output id="picker-result" aria-live="polite"></output>
</div>
</details>
<details id="oa-usage"><summary>Usage</summary>
<div class="oa-info">Paste the example in a note. Give each button a unique ID.</div>
<pre><code class="nohighlight" id="oa-example">&lt;button type="button" id="my-swatch"&gt;#B4875A&lt;/button&gt;
&lt;script&gt;
document.getElementById('my-swatch').onclick = async function () {
  const color = await window.omnGoPickColor(this.textContent);
  if (color === null) return;
  this.textContent = color;
  this.style.borderLeft = '24px solid ' + color;
};
&lt;/script&gt;</code></pre>
<div class="oa-actions"><button type="button" class="oa-action" data-do="example"><i class="material-icons" aria-hidden="true">content_copy</i>Copy example</button></div>
<div class="oa-info">For a white balance comparison, use this call inside an async function.</div>
<pre><code class="nohighlight" id="oa-example-wb">const color = await window.omnGoPickColor(
  {name:'Oak', hex:'#B4875A', original:'#C88750'},
  {mode:'rgb', applyLabel:'Choose'}
);</code></pre>
<div class="oa-actions"><button type="button" class="oa-action" data-do="example-wb"><i class="material-icons" aria-hidden="true">content_copy</i>Copy white balance example</button></div>
</details>
<details><summary>Function reference</summary>
<div class="oa-info"><code>await window.omnGoPickColor(initial, options)</code> returns an uppercase <code>#RRGGBB</code> string on Apply. Cancel, Escape, a tap outside the panel or a second call while the picker is open returns <code>null</code>.</div>
<div class="oa-info">Use a HEX, RGB or HSL string, a HEX and RGB pair from WhatColorIsThis, or one version 1 JSON or Markdown record. An invalid or missing color starts at neutral gray.</div>
<div class="oa-info">For white balance, pass an object with <code>hex</code>, <code>original</code> and an optional <code>name</code>. Each color has its own draft and undo history. Options include <code>title</code>, <code>mode</code> (hsl or rgb) and <code>applyLabel</code>.</div>
<div class="oa-info">Type a value and press Set or Enter. Undo reverses the last change. Reset restores the starting color. H advances to the next 30° step. S alternates between 50% and 100%. L sets 50%.</div>
</details>
<details><summary>Installation instructions</summary>
<ol>
<li>Open the received page in Incoming notes. Press Install to save a permanent copy.</li>
<li>Open the installed page. Press Install and select Install CSS. Confirm the change.</li>
<li>Press Install again. Press Copy JS, then Edit JS. Paste at the cursor on a new line. Save the file.</li>
<li>Press Check and try the test.</li>
</ol>
<div class="oa-info">If a block already matches, skip that step. To change a block, review any differences and press Update. Remove deletes only the selected block. This affects all pages that use it.</div>
<div class="oa-info">For an update or removal, press Edit JS in the dialog. The internal editor selects the block with both marker lines. Check the selection before you paste or delete. Press Save to return. In an external editor, select the block manually.</div>
</details>
<details id="oa-source-css"><summary>CSS source</summary>
<div class="oa-actions"><button type="button" id="oa-copy-css" class="oa-action" data-do="copy-css"><i class="material-icons" aria-hidden="true">content_copy</i>Copy CSS</button><a class="oa-action" id="oa-edit-css" href="/css/omn-go-custom.css?edit=true" hidden>Edit CSS</a></div>

```css
/* ====OMN-COLOR-PICKER-CSS-BEGIN==== */
/* OMN-Go color picker | append to /css/omn-go-custom.css */
dialog.omn-color-picker {
  padding:0; margin:0; border:0; background:transparent; overflow:hidden;
  width:100%; height:100%; max-width:none; max-height:none;
}
dialog.omn-color-picker::backdrop { background:transparent }

dialog.omn-color-picker * { box-sizing:border-box }
dialog.omn-color-picker { --text:var(--omn-text); --sub:var(--omn-text-muted); --accent:var(--omn-accent); --line:var(--omn-border-strong); --pale:var(--omn-bg-inset); --paper:var(--omn-bg-surface); --primary-text:var(--omn-on-accent) }
dialog.omn-color-picker { margin:0; color:var(--text); font:15px/1.35 system-ui,sans-serif }
dialog.omn-color-picker button,
dialog.omn-color-picker input { font:inherit; color:inherit }
dialog.omn-color-picker button { background:var(--paper); border:1px solid var(--line); border-radius:9px; min-height:42px; font-size:14px; font-weight:550; cursor:pointer; padding:0 12px; touch-action:manipulation }
dialog.omn-color-picker button:disabled { opacity:.44; cursor:default }
dialog.omn-color-picker button:hover:enabled { border-color:var(--accent) }
dialog.omn-color-picker button:active:enabled { filter:brightness(.93) }
dialog.omn-color-picker :focus-visible { outline:3px solid var(--omn-accent); outline-offset:2px }
dialog.omn-color-picker [hidden] { display:none!important }
dialog.omn-color-picker .omncp-title,
dialog.omn-color-picker .omncp-wb,
dialog.omn-color-picker .omncp-group,
dialog.omn-color-picker .omncp-numbers,
dialog.omn-color-picker footer,
dialog.omn-color-picker .omncp-opts,
dialog.omn-color-picker .omncp-track,
dialog.omn-color-picker .omncp-label { display:flex; align-items:center; gap:9px }
dialog.omn-color-picker .omncp-title,
dialog.omn-color-picker .omncp-wb,
dialog.omn-color-picker .omncp-numbers,
dialog.omn-color-picker .omncp-label { justify-content:space-between }
dialog.omn-color-picker h3 { margin:0 }
dialog.omn-color-picker h3 { font-size:18px; line-height:1.35; overflow-wrap:anywhere; letter-spacing:-.3px }
dialog.omn-color-picker #omncp-shade { position:fixed; inset:0; justify-content:center; background:var(--omn-overlay-bg); display:flex; align-items:flex-end }
dialog.omn-color-picker #omncp-sheet { background:var(--paper); border-radius:22px 22px 0 0; width:100%; max-width:480px; max-height:97%; overscroll-behavior:contain; overflow-y:auto; padding:10px 17px 16px; box-shadow:0 -4px 28px var(--omn-shadow-soft) }
dialog.omn-color-picker .omncp-title { min-height:47px; margin-bottom:6px }
dialog.omn-color-picker .omncp-icon { border:none; min-width:36px; min-height:36px; padding:0; background:transparent; font-size:23px; color:var(--sub); font-weight:400 }
dialog.omn-color-picker .omncp-pair { display:grid; grid-template-columns:1fr 1fr; gap:3px }
dialog.omn-color-picker .omncp-paint { height:clamp(66px,11vh,104px); box-shadow:inset 0 0 0 1px var(--omn-border); border-radius:9px 0 0 9px }
dialog.omn-color-picker #omncp-draft { border-radius:0 9px 9px 0 }
dialog.omn-color-picker .omncp-label { gap:2px; font-size:12px; color:var(--sub); padding:6px 0 4px; flex-wrap:wrap }
dialog.omn-color-picker .omncp-pair>div:first-child .omncp-label { padding-right:7px }
dialog.omn-color-picker .omncp-pair>div+div .omncp-label { padding-left:7px }
dialog.omn-color-picker code,
dialog.omn-color-picker output { font:14px/1.3 ui-monospace,monospace; letter-spacing:-.4px; color:var(--text); font-variant-numeric:tabular-nums }
dialog.omn-color-picker .omncp-wb { margin:8px 0 12px; min-height:56px; padding:7px 10px; background:var(--pale); border-radius:10px; width:100%; border:0; text-align:left }
dialog.omn-color-picker .omncp-wb small { display:block; font-size:12px; color:var(--sub); font-weight:400; margin-top:2px }
dialog.omn-color-picker .omncp-switch { width:41px; height:24px; border-radius:18px; background:var(--omn-text-muted); flex-shrink:0; padding:3px }
dialog.omn-color-picker .omncp-switch:before { content:''; display:block; width:18px; height:18px; background:var(--omn-on-accent); border-radius:100%; transition:transform .12s }
dialog.omn-color-picker [aria-checked=true] .omncp-switch { background:var(--accent) }
dialog.omn-color-picker [aria-checked=true] .omncp-switch:before { transform:translateX(17px) }
dialog.omn-color-picker .omncp-group { background:var(--pale); padding:3px; gap:2px; border-radius:10px; margin:7px 0 4px }
dialog.omn-color-picker .omncp-group button { background:none; min-height:36px; flex:1; border:0; color:var(--sub) }
dialog.omn-color-picker .omncp-group [aria-pressed=true] { color:var(--accent); background:var(--paper); box-shadow:0 1px 4px var(--omn-shadow); border-radius:8px; font-weight:700 }
dialog.omn-color-picker .omncp-track { height:50px; gap:7px }
dialog.omn-color-picker .omncp-track b { font-size:14px; width:13px }
dialog.omn-color-picker .omncp-track output { text-align:right; width:39px }
dialog.omn-color-picker .omncp-track button { font-size:20px; font-weight:450; padding:0; min-height:37px; width:37px; flex:none }
dialog.omn-color-picker input[type=range] { min-width:0; flex:1; appearance:none; -webkit-appearance:none; background:transparent; margin:0 3px; height:40px; cursor:pointer }
dialog.omn-color-picker input[type=range]::-webkit-slider-runnable-track { height:11px; border-radius:7px; background:var(--gradient); box-shadow:inset 0 0 0 1px var(--omn-border-strong) }
dialog.omn-color-picker input[type=range]::-webkit-slider-thumb { -webkit-appearance:none; width:21px; height:21px; background:var(--paper); box-shadow:0 1px 3px var(--omn-shadow-strong); border:2px solid var(--omn-text-strong); border-radius:50%; margin-top:-5px }
dialog.omn-color-picker input[type=range]::-moz-range-track { height:11px; border-radius:7px; background:var(--gradient) }
dialog.omn-color-picker input[type=range]::-moz-range-thumb { width:18px; height:18px; background:var(--omn-on-accent); border:2px solid var(--omn-text-strong); border-radius:50% }
dialog.omn-color-picker .omncp-numbers { justify-content:center; color:var(--sub); font:13px monospace; margin:6px 0 12px }
dialog.omn-color-picker .omncp-opts { gap:6px }
dialog.omn-color-picker .omncp-opts button { min-height:40px; padding:0 3px; flex:1; font-size:13px; background:var(--pale); border:0; color:var(--accent) }
dialog.omn-color-picker footer { flex-wrap:wrap; margin-top:15px; border-top:1px solid var(--line); padding-top:13px; gap:6px }
dialog.omn-color-picker .omncp-primary { margin-left:auto; background:var(--accent); color:var(--primary-text); border:0; padding:0 18px; min-height:44px }

@media (max-height:740px) {
dialog.omn-color-picker .omncp-track { height:44px }
dialog.omn-color-picker .omncp-paint { height:65px }
dialog.omn-color-picker #omncp-sheet { padding-top:5px }
dialog.omn-color-picker .omncp-wb { margin:5px 0 8px }
dialog.omn-color-picker .omncp-title { margin-bottom:2px }
dialog.omn-color-picker .omncp-numbers { margin:3px 0 8px }
dialog.omn-color-picker footer { margin-top:10px; padding-top:10px }
}

@media (max-width:365px) {
dialog.omn-color-picker #omncp-sheet { padding-inline:12px }
dialog.omn-color-picker .omncp-track { gap:4px }
dialog.omn-color-picker .omncp-opts button { font-size:12px }
dialog.omn-color-picker .omncp-label code { font-size:12px }
dialog.omn-color-picker footer button { padding:0 9px }
dialog.omn-color-picker .omncp-label { font-size:11px }
dialog.omn-color-picker .omncp-wb small { font-size:11px }
}

dialog.omn-color-picker .omncp-entry { display:flex; gap:6px; margin:8px 0; align-items:center }
dialog.omn-color-picker #omncp-color {
  box-sizing:border-box; background:var(--paper); color:var(--text); border:1px solid var(--line);
  padding:9px; border-radius:8px; font:16px monospace; flex:1; min-width:0; width:100%;
  user-select:text; -webkit-user-select:text;
}
dialog.omn-color-picker #omncp-error { font-size:13px; color:var(--text); margin:4px 0 }
dialog.omn-color-picker #omncp-sheet { padding-bottom:max(16px, env(safe-area-inset-bottom)) }
/* ====OMN-COLOR-PICKER-CSS-END==== */
```

</details>
<details id="oa-source-js"><summary>JavaScript source</summary>
<div class="oa-actions"><button type="button" id="oa-copy-js" class="oa-action" data-do="copy-js"><i class="material-icons" aria-hidden="true">content_copy</i>Copy JS</button><a class="oa-action" id="oa-edit-js" href="/js/omn-go-custom.js?edit=true" hidden>Edit JS</a></div>

```js
/* ====OMN-COLOR-PICKER-JS-BEGIN==== */
/* OMN-Go color picker | append to /js/omn-go-custom.js
 * const hex = await omnGoPickColor('#B4875A'); // #RRGGBB or null
 */
;(() => {
  'use strict';
  const channel = n => Number.isInteger(n) && n >= 0 && n <= 255;
  function toHsl(rgb, fallback = 0) {
    const [r,g,b] = rgb.map(n => n / 255);
    const hi = Math.max(r,g,b), lo = Math.min(r,g,b), delta = hi - lo, l = (hi + lo) / 2;
    const s = delta ? delta / (1 - Math.abs(2*l - 1)) : 0;
    const h = !delta ? 0 : hi === r ? (g-b)/delta : hi === g ? 2+(b-r)/delta : 4+(r-g)/delta;
    return [delta ? (60*h + 360) % 360 : fallback, 100*s, 100*l];
  }
  function rgbOf(hex) {
    return hex.slice(1).match(/../g).map(x => parseInt(x, 16));
  }
  function hexOf(rgb) {
    return '#' + rgb.map(x => Math.round(x).toString(16).padStart(2, '0')).join('').toUpperCase();
  }
  function toRgb([h, s, l]) {
    l /= 100;
    const a = s / 100 * Math.min(l, 1 - l);
    return [0, 8, 4].map(n => {
      const k = (n + h / 30) % 12;
      return Math.round(255 * (l - a * Math.max(-1, Math.min(1, k - 3, 9 - k))));
    });
  }
  function parseColor(text) {
    const value = text.trim();
    if (/^#?[0-9a-f]{6}$/i.test(value)) return '#' + value.slice(-6).toUpperCase();
    if (/^#[0-9a-f]{3}$/i.test(value)) return value.toUpperCase().replace(/[0-9A-F]/g, '$&$&');
    const pair = /^(#[0-9a-f]{6})\s+(rgb\([\d,\s]+\))$/i.exec(value);
    if (pair) return parseColor(pair[2]) === pair[1].toUpperCase() ? pair[1].toUpperCase() : null;
    const rgb = /^rgb\(\s*(\d{1,3})\s*,\s*(\d{1,3})\s*,\s*(\d{1,3})\s*\)$/i.exec(value);
    if (rgb) {
      const channels = rgb.slice(1).map(Number);
      return channels.every(channel) ? hexOf(channels) : null;
    }
    const hsl = /^hsl\(\s*(\d{1,3})°?\s*,\s*(\d{1,3})%\s*,\s*(\d{1,3})%\s*\)$/i.exec(value);
    if (hsl && +hsl[1] <= 360 && +hsl[2] <= 100 && +hsl[3] <= 100) return hexOf(toRgb(hsl.slice(1).map(Number)));
    const block = /^\x60{3}whatcoloristhis\s*([\s\S]+?)\s*\x60{3}$/.exec(value);
    if (block || value.startsWith('{')) {
      try {
        const item = JSON.parse(block ? block[1] : value);
        if (item.version === 1 && typeof item.hex === 'string' && /^#[0-9a-f]{6}$/i.test(item.hex)) {
          return item.hex.toUpperCase();
        }
      } catch (_) {}
    }
    return null;
  }
  // A note supplies a color string or an object with hex and optional original/name.
  window.omnGoPickColor = async function omnGoPickColor(initial = '#808080', options = {}) {
    if (document.querySelector('dialog.omn-color-picker')) return null;
    const input = typeof initial === 'string' ? {hex:initial} : initial || {};
    const m = {
      hex:parseColor(String(input.hex || '')) || '#808080',
      original:parseColor(String(input.original || ''))
    };
    const root = document.createElement('dialog');
    root.className = 'omn-color-picker';
    root.setAttribute('aria-labelledby', 'omncp-heading');
    root.innerHTML = `
<div id="omncp-shade"><section id="omncp-sheet">
<div class="omncp-title"><h3 id="omncp-heading"></h3><button type="button" class="omncp-icon" aria-label="Close editor">×</button></div>
<div class="omncp-pair"><div><div id="omncp-saved" class="omncp-paint"></div><div class="omncp-label">Start <code id="omncp-a"></code></div></div><div><div id="omncp-draft" class="omncp-paint"></div><div class="omncp-label">Draft <code id="omncp-b"></code></div></div></div>
<div id="omncp-controls">
<div class="omncp-entry"><input id="omncp-color" type="text" aria-label="Enter or paste a color" autocomplete="off" spellcheck="false"><button type="button" id="omncp-load">Set</button></div>
<div id="omncp-error" role="status" hidden></div>
<button type="button" class="omncp-wb" role="switch" id="omncp-wb" aria-label="White balance correction"><span><span id="omncp-wbLabel"></span><small id="omncp-ref"></small></span><span class="omncp-switch"></span></button>
<div class="omncp-group"><button type="button" id="omncp-hsl">HSL</button><button type="button" id="omncp-rgb">RGB</button></div>
<div id="omncp-sliders"></div><div id="omncp-numbers" class="omncp-numbers"></div>
<div class="omncp-opts"><button>H next 30°</button><button>S 50 / 100%</button><button>L 50%</button></div>
<footer><button type="button" id="omncp-undo">Undo</button><button type="button" id="omncp-reset">Reset</button><button type="button" class="omncp-primary" id="omncp-save">Apply</button></footer>
</div>
</section></div>`;
    const $ = q => root.querySelector(q);
    const keys = 'HSLRGB', max = [359, 100, 100, 255, 255, 255], units = ['°','%','%','','',''];
    const session = {active:!!m.original, on:makeDraft(m.hex), off:makeDraft(m.original || m.hex)};
    let tab = 0, values, drag = null;
    function current() {
      return session.active ? session.on : session.off;
    }
    // Preserve fractional HSL until the user changes that channel.
    // Each snapshot contains [H, S, L, R, G, B].
    function adjusted(i, n) {
      const v = values.slice();
      v[i] = i === 0 ? (n % 360 + 360) % 360 : Math.min(max[i], Math.max(0, n));
      return i < 3 ? [...v.slice(0, 3), ...toRgb(v)] : [...toHsl(v.slice(3), values[0]), ...v.slice(3)];
    }
    function read(i) {
      return Math.round(values[i]) % (max[i] + 1);
    }
    function preset(i) {
      const x = read(i);
      let next = 50;
      if (i === 0) next = 30 * (Math.floor(x / 30) + 1);
      if (i === 1 && x >= 50 && x < 100) next = 100;
      change(adjusted(i, next));
    }
    function makeDraft(hex) {
      const rgb = rgbOf(hex),
        base = [...toHsl(rgb), ...rgb];
      return {
        base,
        v: base,
        undo: []
      };
    }
    function toggleWB() {
      if (!m.original) return;
      session.active = !session.active;
      drag = null;
      update();
    }
    function change(next) {
      const c = current();
      if (next.some((v, i) => v !== c.v[i])) {
        c.undo.push(c.v);
        c.v = next;
      }
      update();
    }
    function undo() {
      const c = current();
      if (c.undo.length) c.v = c.undo.pop();
      update();
    }
    function mode(t) {
      tab = t;
      drag = null;
      $('#omncp-sliders').replaceChildren();
      for (let i = t; i < t + 3; i++) {
        const row = document.createElement('div');
        row.className = 'omncp-track';
        row.innerHTML = '<b>' + keys[i] + '</b><output></output><button aria-label="Decrease ' + keys[i] +
          '">−</button><input type="range" aria-label="' + keys[i] + '" min="0" max="' + max[i] +
          '"><button aria-label="Increase ' + keys[i] + '">+</button>';
        const [minus, plus] = row.querySelectorAll('button');
        minus.onclick = () => change(adjusted(i, read(i) - 1));
        plus.onclick = () => change(adjusted(i, read(i) + 1));
        const r = row.querySelector('input');
        r.oninput = () => {
          if (!drag) drag = values;
          current().v = adjusted(i, +r.value);
          update();
        };
        r.onchange = () => {
          if (drag) current().undo.push(drag);
          drag = null;
          update();
        };
        $('#omncp-sliders').append(row);
      }
      update();
    }
    function update() {
      const c = current();
      const active = session.active;
      values = c.v;
      const rgb = values.slice(3),
        hex = hexOf(rgb);
      $('#omncp-a').textContent = m.hex;
      $('#omncp-saved').style.background = m.hex;
      $('#omncp-draft').style.background = hex;
      $('#omncp-b').textContent = hex;
      $('#omncp-wb').hidden = !m.original;
      $('#omncp-wb').setAttribute('aria-checked', active);
      $('#omncp-wbLabel').textContent = 'WB correction · ' + (active ? 'On' : 'Off');
      $('#omncp-ref').textContent = active ? 'Corrected · ' + m.hex : 'Before correction · ' + m.original;
      $('#omncp-rgb').setAttribute('aria-pressed', tab === 3);
      $('#omncp-hsl').setAttribute('aria-pressed', tab === 0);
      root.querySelectorAll('.omncp-track').forEach((row, k) => {
        const i = tab + k,
          n = read(i);
        row.querySelector('output').textContent = n + units[i];
        const r = row.querySelector('input');
        r.value = n;
        const stops = Array.from({length:13}, (_, j) => hexOf(adjusted(i, max[i] * j / 12).slice(3)));
        r.style.setProperty('--gradient', 'linear-gradient(90deg,' + stops.join(',') + ')');
        row.children[2].disabled = i > 0 && n === 0;
        row.children[4].disabled = i > 0 && n === max[i];
      });
      $('#omncp-numbers').textContent = tab ? 'HSL   ' + read(0) + '°  /  ' + read(1) + '%  /  ' + read(2) + '%' :
        'RGB   ' + rgb.join('  /  ');
      $('#omncp-undo').disabled = !c.undo.length;
      $('#omncp-reset').disabled = values.every((n, i) => n === c.base[i]);
      $('#omncp-color').value = '';
      $('#omncp-color').placeholder = hex;
      $('#omncp-error').hidden = true;
    }
    const field = $('#omncp-color');
    function load() {
      if (!field.value.trim()) return true;
      const color = parseColor(field.value);
      if (!color) {
        $('#omncp-error').textContent = 'Enter HEX, RGB, HSL or one WhatColorIsThis item.';
        $('#omncp-error').hidden = false;
        field.focus();
        return false;
      }
      if (color !== hexOf(values.slice(3))) change(makeDraft(color).v);
      else update();
      field.blur();
      return true;
    }
    field.onkeydown = e => {
      if (e.key === 'Enter') { e.preventDefault(); load(); }
    };
    $('#omncp-load').onclick = load;
    $('#omncp-heading').textContent = options.title || input.name || 'Choose color';
    $('#omncp-save').textContent = options.applyLabel || 'Apply';
    $('#omncp-wb').onclick = toggleWB;
    $('#omncp-hsl').onclick = () => mode(0);
    $('#omncp-rgb').onclick = () => mode(3);
    root.querySelectorAll('.omncp-opts button').forEach((button,i) => button.onclick = () => preset(i));
    $('#omncp-undo').onclick = undo;
    $('#omncp-reset').onclick = () => change(current().base);
    mode(options.mode === 'rgb' ? 3 : 0);
    return new Promise((resolve, reject) => {
      let result = null;
      root.onclose = () => { root.remove(); resolve(result); };
      $('.omncp-icon').onclick = () => root.close();
      $('#omncp-shade').onclick = e => { if (e.target === $('#omncp-shade')) root.close(); };
      $('#omncp-save').onclick = () => {
        if (!load()) return;
        result = hexOf(values.slice(3));
        root.close();
      };
      document.body.append(root);
      try { root.showModal(); }
      catch (error) { root.remove(); reject(error); }
    });
  };
})();
/* ====OMN-COLOR-PICKER-JS-END==== */
```

</details>
<details><summary>Changelog</summary>
<div class="oa-info"><b>2.0.0</b> · Format 2 derives the block names from the add-on ID and resource type.</div>
<div class="oa-info"><b>1.1.0</b> · This page now works as an OMN-Go add-on. The picker follows the active OMN-Go theme. Only the CSS changed from version 1.0.0.</div>
</details>
<details><summary>About</summary>
<div class="oa-info">Color picker · color-picker · Format 2</div>
<div class="oa-info">Tools/OMN-Go/add-ons/ColorPicker.md<br>CSS · css/omn-go-custom.css<br>JS · js/omn-go-custom.js</div>
<div class="oa-info">The five buttons, from left to right, are Install, Check, Update, Remove and Share. Share sends the permanent page.</div>
</details>
</div>

<script type="module">
const root = document.getElementById('oa');
const get = id => root.querySelector('#oa-' + id);
const action = id => root.querySelector('[data-do="' + id + '"]');
const files = {css:'css/omn-go-custom.css',js:'js/omn-go-custom.js'};
const here = window.omnGoCurrentNoteName();
const index = 'incoming/incoming.md';
const spec = {"id":"color-picker","filename":"ColorPicker","name":"Color picker","resources":{"css":{},"js":{}}};
const markerFor = kind => 'OMN-' + spec.id.toUpperCase() + '-' + kind.toUpperCase();
const dest = 'Tools/OMN-Go/add-ons/'+spec.filename+'.md';
const live = here === dest;
const incoming = here.startsWith('incoming/') && here !== index && here.endsWith('.md');
const version = root.querySelector('.oa-state b').textContent.slice(1);
const processed = 'OMN-Addon-Processed';
const openLink = get('installed');
openLink.href = '/' + dest.slice(0,-3) + '.html';
const bar = root.querySelector('.oa-bar');
function icon(name, cls = '') {
  const i = document.createElement('i');
  i.className = 'material-icons ' + cls;
  i.setAttribute('aria-hidden','true');
  i.textContent = name;
  return i;
}
for (const [label, symbol] of [['Install','file_download'],['Check','fact_check'],['Update','update'],['Remove','delete'],['Share','share']]) {
  const b = document.createElement('button');
  b.type = 'button';
  b.title = label;
  b.setAttribute('aria-label',label);
  b.disabled = true;
  b.dataset.do = label.toLowerCase();
  b.append(icon(symbol));
  bar.append(b);
}
const message = text => { get('message').textContent = text; };
function requireOk(ok, reason) {
  if (!ok) throw Error(reason);
}
function header(text) {
  const pos = text.indexOf('\n\n');
  requireOk(pos > 0, 'Check the note header block.');
  return [text.slice(0,pos).split('\n'),text.slice(pos)];
}
function tagsOf(lines) {
  const tags = lines.filter(l => /^Tags:/i.test(l));
  requireOk(tags.length === 1,'Check the Tags line.');
  return tags[0].slice(5).split(',').map(t => t.trim()).filter(Boolean);
}
function manifest(text) {
  const found = Array.from(text.matchAll(/\x3c!-- OMN-ADDON\s+([\s\S]*?)-->/g));
  requireOk(found.length===1,'The page must contain one add-on manifest.');
  const m=JSON.parse(found[0][1]);
  requireOk(m && m.format===2 && m.id===spec.id && m.filename===spec.filename &&
    typeof m.version==='string' && /^\d{1,8}\.\d{1,8}\.\d{1,8}$/.test(m.version) &&
    tagsOf(header(text)[0]).includes('OMN-Addon'),'Check the page ID, version and tags.');
  return m;
}
function sourcesMatch(text) {
  const m=manifest(text);
  return m.version===version && Object.keys(m.resources).length===Object.keys(spec.resources).length &&
    Object.entries(spec.resources).every(([k,r])=>{
      const v=m.resources[k];
      if (!v || typeof v!=='object' || Array.isArray(v) || 'marker' in v || 'function' in v || v.generated!==r.generated) return false;
      if (r.generated) return true;
      const block=sourceOf(k);
      const marker=markerFor(k);
      return block && text.includes(block) && block.startsWith('/* ===='+marker+'-BEGIN==== */') &&
        block.endsWith('/* ===='+marker+'-END==== */') && ['BEGIN','END'].every(tag=>text.split(marker+'-'+tag).length===2);
    });
}
function sourceOf(k) { return get('source-'+k).querySelector('pre code').textContent.trim(); }
function compare(a,b) {
  const x = a.split('.').map(Number), y = b.split('.').map(Number);
  return x[0]-y[0] || x[1]-y[1] || x[2]-y[2];
}
function canonical(text, mode) {
  const [lines,body] = header(text);
  const tags = tagsOf(lines).filter(t => t !== processed);
  if (mode === 'tag') tags.push(processed);
  const out = [];
  for (const line of lines) {
    if (mode !== 'tag' && /^(Imported|Modified|FileName):/i.test(line)) continue;
    out.push(/^Tags:/i.test(line) ? 'Tags: ' + tags.join(', ') : line);
  }
  if (mode === 'install') out.push('FileName: ' + dest.slice(0,-3));
  return out.join('\n') + body;
}
function withoutStamp(text) {
  const [lines,body] = header(text);
  return lines.filter(l => !/^Modified:/i.test(l)).join('\n') + body;
}
async function request(path, options = {}) {
  const res = await fetch(path,{cache:'no-store', redirect:'error', ...options});
  if (res.status === 403 || res.status === 401) throw Error('This operation needs admin access.');
  return res;
}
async function readNote(name) {
  const q = '?name=' + encodeURIComponent(name);
  // A read through /api/note can create an empty note. Check that the note exists first.
  const test = await request('/api/export/note' + q);
  if (test.status === 404) return null;
  requireOk(test.ok && /^text\/markdown/i.test(test.headers.get('content-type') || ''),'Cannot check ' + name);
  await test.text();
  const res = await request('/api/note' + q);
  requireOk(res.ok && !/text\/html/i.test(res.headers.get('content-type') || ''),'Cannot read ' + name);
  return (await res.text()).replace(/\r\n?/g,'\n');
}
async function saveNote(name,before,after) {
  requireOk([dest,here,index].includes(name) && incoming, 'Invalid page location.');
  requireOk(await readNote(name) === before, name + ' changed. Press Check and try again.');
  if (before === after) return;
  const res = await request('/api/save',{method:'POST',body:new URLSearchParams({name,content:after})});
  requireOk(res.ok && (await res.text()).trim() === 'Saved','Cannot confirm the save of ' + name);
  const saved = await readNote(name);
  requireOk(saved && withoutStamp(saved) === withoutStamp(after),'Cannot verify ' + name + '. Press Check.');
}
function markIndex(text) {
  requireOk(text,'Cannot find the Incoming notes page.');
  const lines = text.split('\n');
  const target = here.slice('incoming/'.length,-3);
  const matches = [];
  lines.forEach((line,i) => {
    const m = line.match(/^\s*[*+-]\s+.*?\]\(([^)]+)\)/);
    if (!m) return;
    let name;
    try { name = decodeURIComponent(m[1]); } catch (_) { return; }
    if (name === target || name === target+'.html' || name === target+'.md') matches.push(i);
  });
  requireOk(matches.length === 1,'Check the link to this copy on the Incoming notes page. Then press Check and retry.');
  const i = matches[0], suffix = ' · [✓ Installed ' + version + '](/' + dest.slice(0,-3) + '.html)';
  if (!lines[i].includes(suffix)) {
    requireOk(!lines[i].includes(' · [✓ '),'The incoming link already has a different mark. Review it first.');
    lines[i] += suffix;
  }
  return lines.join('\n');
}
async function inspectPage() {
  requireOk(live || incoming,'Receive this note through Incoming notes, or save it as ' + dest);
  const source = await readNote(here);
  requireOk(source && sourcesMatch(source),'The page changed. Reload it before you continue.');
  if (live) return {state:'Installed',source};
  const old = await readNote(dest);
  const done = tagsOf(header(source)[0]).includes(processed);
  if (old === null) return {state:'Incoming',source,old,op:'install',label:'Install page'};
  const previous = manifest(old).version;
  const order = compare(version,previous);
  const same = canonical(source) === canonical(old);
  const base = {source,old,previous};
  if (done) {
    const idx = await readNote(index);
    const lineOk = idx && markIndex(idx) === idx;
    if (lineOk) return {...base,state:'Processed'};
    return {...base,state:'Index incomplete',op:'install',label:'Repair index',repair:true};
  }
  if (same) return {...base,state:'Already installed',op:'install',label:'Mark as processed',same};
  if (order === 0) return {...base,state:'Version conflict'};
  if (order < 0) return {...base,state:'Older copy'};
  return {...base,state:'Update available',op:'update',label:'Update page'};
}
async function processPage(p) {
  const explanation = p.repair ? 'Restore the installation mark on the Incoming notes page.' :
    p.same ? 'The permanent page already matches this copy. Mark the received copy as processed.' :
    (p.old ? 'Replace v' + p.previous + ' and its local edits with v' + version + '?' : 'Save a permanent copy in Tools/OMN-Go/add-ons/?') +
    '\n\nThe received note stays in Incoming notes. This step leaves the custom files unchanged.';
  const choice = await window.omnDialog({title:p.label,text:explanation,buttons:[
    {label:p.label,value:'yes',danger:!!p.old && !p.same && !p.repair},{label:'Cancel',value:'no',cancel:true,default:true}]});
  if (choice.value !== 'yes') return;
  requireOk(await readNote(here) === p.source,'The incoming note changed. Reload this page.');
  const idx = await readNote(index);
  const next = markIndex(idx);
  requireOk(await readNote(dest) === p.old,'The permanent page changed. Press Check.');
  if (!p.repair) {
    if (!p.same) await saveNote(dest,p.old,canonical(p.source,'install'));
    const verified = await readNote(dest);
    requireOk(verified && canonical(verified) === canonical(p.source),'The permanent page differs. Press Check.');
    await saveNote(here,p.source,canonical(p.source,'tag'));
  }
  await saveNote(index,idx,next);
  await check(false);
  message(p.repair ? 'The index link is correct.' : 'Page installed. Open the installed page to check the resources.');
}
let snapshot, busy = false, first = true;
function badge(where,symbol,cls,text) {
  const box = get(where);
  box.textContent = '';
  box.append(icon(symbol,cls),document.createTextNode(text));
}
function report(key,value) {
  const row = document.createElement('div'), label = document.createElement('b');
  label.textContent = value;
  row.append(document.createTextNode(key), label);
  get('report').append(row);
}
function controls(enabled,primary) {
  for (const b of bar.children) {
    b.disabled = !enabled.includes(b.dataset.do);
    b.classList.toggle('oa-main',b.dataset.do === primary && !b.disabled);
  }
}
async function copy(text) {
  await window.omnGoCopyText(text);
  window.omnNotice('Copied');
}
async function confirmAction(title,text,label,danger=false) {
  const choice = await window.omnDialog({title,text,buttons:[
    {label,value:'yes',danger},{label:'Cancel',value:'no',cancel:true,default:true}]});
  return choice.value === 'yes';
}
async function custom(k) {
  const res = await request('/'+files[k]+'?t='+Date.now());
  requireOk(res.ok && !/text\/html/i.test(res.headers.get('content-type')||''),'Cannot read '+files[k]);
  const text = (await res.text()).replace(/\r\n?/g,'\n');
  requireOk(!/^\s*</.test(text),'Unexpected content in '+files[k]);
  return text;
}
function inspect(r,text) {
  const {start,end,marker,block} = r;
  const i=text.indexOf(start), j=text.indexOf(end);
  const hits=text.split(marker+'-BEGIN').length+text.split(marker+'-END').length-2;
  const issue = state=>({state,tone:'error'});
  if (hits>2) return issue('Duplicate markers');
  if (hits!==text.split(marker+'-').length-1) return issue('Damaged markers');
  if (hits && (hits!==2 || i<0 || j<=i)) return issue('Damaged markers');
  const stop = j+end.length;
  if (i>=0 && (text.slice(text.lastIndexOf('\n',i-1)+1,i).trim() || text.slice(stop).split('\n',1)[0].trim())) return issue('Check marker lines');
  const outside = i<0 ? text : text.slice(0,i)+text.slice(stop);
  if (r.kind==='css' ? /dialog\.omn-color-picker\b/.test(outside) :
      /\bfunction\s+omnGoPickColor\b|\bomnGoPickColor\s*=/.test(outside)) return issue('Unmarked code');
  if (i>=0 && /[\w-]+-(?:BEGIN|END)\b/.test(text.slice(i+start.length,j))) return issue('Nested markers');
  if (!block) return i<0 ? {state:'Missing',tone:'muted'} : {state:'Present',tone:'present'};
  if (i<0) {
    if (outside.includes(block.slice(start.length,-end.length).trim()) && block.slice(start.length,-end.length).trim()) return issue('Unmarked code');
    return {state:'Missing',tone:'muted',op:'Add'};
  }

  const actual=text.slice(i,stop);
  if (actual!==block && !r.same?.(actual,block)) return {state:'Different',tone:'warn',op:'Update',actual,i,stop};
  if (r.kind==='js' && typeof window.omnGoPickColor!=='function') return {state:'Reload to check',tone:'warn',actual,i,stop};
  return {state:'Installed',tone:'good',actual,i,stop};
}
async function cssChange(item,r,remove) {
  const file=files.css;
  const before=await custom('css');
  const info=inspect(r,before);
  requireOk(info.state===r.info.state && info.actual===r.info.actual && (remove ? info.actual : info.op),'The CSS changed.');
  const label=remove?'Remove CSS':info.op+' CSS';
  const after = info.actual ? before.slice(0,info.i)+(remove?'':r.block)+before.slice(info.stop) :
    before+(before && !before.endsWith('\n')?'\n':'')+r.block+'\n';
  const text=item.m.name+'\n\n'+(remove?'Remove this marked block from all pages?':info.actual?'Replace this marked block and its local edits?':'Add this marked block to the custom CSS file?')+'\n\n'+r.marker;
  if (!await confirmAction(label,text,label,!!info.actual)) return;
  requireOk(await readNote(item.path)===item.text && await custom('css')===before,'The page or CSS changed.');
  const res=await request('/api/save',{method:'POST',body:new URLSearchParams({name:file,content:after})});
  requireOk(res.ok && (await res.text()).trim()==='Saved' && await custom('css')===after,'Cannot verify the CSS. Inspect the file in the editor.');
  const sheet=document.querySelector('link[href*="omn-go-custom.css"]');
  if (sheet) sheet.href='/'+file+'?t='+Date.now();
  await check(false);
  message('CSS saved and verified.');
}
// Treat the internal editor as a separate page. Only the editor can save the file.
async function openJSEditor(marker, before, block) {
  const name = 'js/omn-go-custom.js';
  const base = '/' + name + '?edit=true';
  const url = base + (block ? '&find=' + encodeURIComponent(marker + '-BEGIN') : '');
  const changed = 'The JavaScript file changed. Check it again before editing.';
  const invalid = 'Cannot select one complete block. Check the markers in the editor.';
  const start = block ? before.indexOf(block) : before.length;
  const end = block ? start + block.length : start;
  if (block) {
    requireOk(start >= 0 && start === before.lastIndexOf(block) &&
      before.split(marker).length === 3 &&
      !before.slice(before.lastIndexOf('\n',start-1)+1,start).trim() &&
      !before.slice(end).split('\n',1)[0].trim() &&
      !/[\w-]+-(?:BEGIN|END)\b/.test(block.slice(block.indexOf('\n')+1,block.lastIndexOf('\n'))),invalid);
  } else {
    requireOk(!before.includes(marker),invalid);
  }
  // An external editor receives a redirect. Do not start it in a hidden frame.
  const probe = await fetch(base,{method:'HEAD',redirect:'manual',cache:'no-store'});
  if (probe.type === 'opaqueredirect' || (probe.status >= 300 && probe.status < 400)) {
    if (await window.omnConfirm('Automatic selection needs the internal editor. Open the external editor for manual editing?', 'Open', 'Cancel')) location.href = base;
    return;
  }
  requireOk(probe.ok,'Cannot open the internal editor. Check admin access.');
  const frame = document.createElement('iframe');
  frame.title = 'Edit ' + name;
  frame.style.cssText = 'position:fixed;inset:0;width:100%;height:100%;border:0;z-index:2147483646;background:var(--omn-bg);visibility:hidden';
  const prior = window.omnCloseTopLayer;
  const previous = document.activeElement;
  const waiting = document.createElement('div');
  waiting.className = 'omn-overlay';
  const box = document.createElement('div');
  box.className = 'omn-modal';
  box.textContent = 'Opening the JavaScript editor…';
  const cancel = document.createElement('button');
  cancel.type = 'button';
  cancel.className = 'omn-btn-cancel';
  cancel.style.marginTop = '1em';
  cancel.textContent = 'Cancel';
  box.append(cancel);
  waiting.append(box);
  const completed = await new Promise((resolve,reject) => {
    let editor, observer, closed = false;
    const timeout = setTimeout(()=>finish(Error('The editor did not finish loading.')),15000);
    function finish(error) {
      if (closed) return;
      closed = true;
      clearTimeout(timeout);
      observer?.disconnect();
      if (window.omnCloseTopLayer === back) window.omnCloseTopLayer = prior;
      document.removeEventListener('keydown',escape,true);
      frame.remove();
      waiting.remove();
      previous?.focus({preventScroll:true});
      if (error) reject(error);
      else resolve(!!editor);
    }
    function back() {
      if (!editor) finish();
      else if (!frame.contentWindow.omnCloseDialog?.()) editor.getElementById('omn-editor-cancel')?.click();
      return true;
    }
    function escape(e) {
      if (e.key === 'Escape' && !e.defaultPrevented) {
        e.preventDefault();
        e.stopPropagation();
        back();
      }
    }
    cancel.onclick = ()=>finish();
    document.addEventListener('keydown',escape,true);
    window.omnCloseTopLayer = back;
    function select(doc,ta,dot) {
      if (closed || editor || dot.classList.contains('omn-loading')) return;
      try {
        observer.disconnect();
        requireOk(dot.classList.contains('omn-clean') && !doc.getElementById('omn-editor-save').disabled,'The editor could not read the file.');
        requireOk(ta.value === before,changed);
        // Keep the frame hidden until the editor has the exact range.
        if (block) {
          ta.setSelectionRange(start,start);
          const toggle = doc.getElementById('omn-tool-selection');
          const marked = doc.querySelector('#omn-selection [title="Select the marked block"]');
          if (toggle && marked) {
            toggle.click();
            requireOk(!marked.disabled,invalid);
            marked.click();
            requireOk(ta.value.slice(ta.selectionStart,ta.selectionEnd).trim()===block,invalid);
          }
        }
        ta.setSelectionRange(start,end,'backward');
        requireOk(ta.selectionStart===start && ta.selectionEnd===end && ta.value===before,invalid);
        const colors = getComputedStyle(document.documentElement);
        for (let i=0;i<colors.length;i++) {
          const key = colors[i];
          if (key.startsWith('--omn-')) doc.documentElement.style.setProperty(key,colors.getPropertyValue(key));
        }
        frame.style.visibility = 'visible';
        waiting.remove();
        frame.contentWindow.focus();
        ta.focus();
        ta.setSelectionRange(start,end,'backward');
        // A temporary mirror measures wrapped lines above the selection.
        if (block) {
          const mirror = doc.createElement('div');
          const style = frame.contentWindow.getComputedStyle(ta);
          for (const key of ['font','whiteSpace','overflowWrap','wordBreak','tabSize','lineHeight','padding','letterSpacing']) mirror.style[key] = style[key];
          Object.assign(mirror.style,{position:'fixed',visibility:'hidden',boxSizing:'border-box',width:ta.clientWidth+'px',height:'auto'});
          mirror.textContent = before.slice(0,start);
          const mark = doc.createElement('span');
          mark.textContent = 'x';
          mirror.append(mark);
          doc.body.append(mirror);
          ta.scrollTop = Math.max(0,mark.offsetTop - 2*parseFloat(style.lineHeight));
          mirror.remove();
        } else ta.scrollTop = ta.scrollHeight;
        ta.scrollLeft = 0;
        editor = doc;
        clearTimeout(timeout);
        doc.addEventListener('keydown',escape);
      } catch (e) { finish(e); }
    }
    frame.onload = () => {
      if (closed) return;
      try {
        const doc = frame.contentDocument;
        requireOk(doc,'Cannot access the internal editor.');
        if (editor) {
          finish();
          return;
        }
        if (doc.URL === 'about:blank') return;
        const ta = doc.getElementById('omn-editor-text'), dot = doc.getElementById('omn-editor-dot');
        requireOk(frame.contentWindow.OMN_EDIT_NAME===name && ta && dot && doc.getElementById('omn-editor-cancel'),'The internal editor is unavailable.');
        observer = new MutationObserver(()=>select(doc,ta,dot));
        observer.observe(dot,{attributes:true,attributeFilter:['class']});
        select(doc,ta,dot);
      } catch (e) { finish(e); }
    };
    frame.src = url;
    document.body.append(waiting,frame);
    cancel.focus();
  });
  if (completed) {
    const res = await request('/'+name+'?t='+Date.now());
    requireOk(res.ok && !/text\/html/i.test(res.headers.get('content-type')||''),'Cannot verify the JavaScript file. Reload the page.');
    if ((await res.text()).replace(/\r\n?/g,'\n')!==before) location.reload();
  }
}
async function jsSteps(r,remove,source) {
  const title=remove?'Remove JavaScript':r.info.actual?'Update JavaScript':'Install JavaScript';
  const text=remove?'This affects each note that uses the add-on. Press Edit JS. Check the selected block, then delete it.' :
    'Press Copy JS, then Edit JS. '+(r.info.actual?'Check the selected block before you paste over it.':'Paste at the end of the file. The editor puts the cursor there.');
  const payload=!r.info.actual && source && !source.endsWith('\n') ? '\n'+r.block : r.block;
  let copied=false;
  for (;;) {
    const buttons=[{label:'Edit JS',value:'edit'},{label:'Close',cancel:true,value:'close'}];
    if (!remove) buttons.unshift({label:'Copy JS',value:'copy'});
    const answer=await window.omnDialog({title,text:(copied?'Copied.\n\n':'')+text+'\n\n'+r.marker+'\n\nPress Save to return.',buttons});
    if (answer.value==='copy') {
      await window.omnGoCopyText(payload);
      copied=true;
      continue;
    }
    if (answer.value==='edit') await openJSEditor(r.marker,source,r.info.actual);
    return;
  }
}
(() => {
  const demo = document.getElementById('picker-demo');
  const preview = demo.querySelector('#picker-sample');
  const output = demo.querySelector('#picker-result');
  const buttons = demo.querySelectorAll('[data-color]');
  const canvas=document.createElement('canvas').getContext('2d');
  for (const [i,key] of ['--omn-bg-inset','--omn-text'].entries()) {
    canvas.fillStyle=getComputedStyle(root).getPropertyValue(key).trim();
    buttons[i].dataset.color=canvas.fillStyle.toUpperCase();
  }
  function paint() {
    preview.style.backgroundColor = buttons[0].dataset.color;
    preview.style.color = buttons[1].dataset.color;
    buttons.forEach(button => {
      button.textContent = button.dataset.label + ' ' + button.dataset.color;
      button.style.borderLeft = '18px solid ' + button.dataset.color;
    });
  }
  async function choose(start, options) {
    if (typeof window.omnGoPickColor !== 'function') {
      output.textContent = 'Install the custom JS and CSS, then reload this page.';
      return null;
    }
    const color = await window.omnGoPickColor(start, options);
    output.textContent = color || 'Cancelled';
    return color;
  }
  buttons.forEach((button, i) => {
    button.dataset.label = button.textContent;
    button.onclick = async () => {
      const hex = await choose(button.dataset.color, {title:button.dataset.label, mode:i ? 'rgb' : 'hsl'});
      if (hex) { button.dataset.color = hex; paint(); }
    };
  });
  demo.querySelector('#picker-wb').onclick = () =>
    choose({name:'Oak', hex:'#B4875A', original:'#C88750'}, {applyLabel:'Choose'});
  paint();
})();
let previousCSS;
async function check(expand) {
  snapshot=null;
  controls([],null);
  message('');
  get('report').replaceChildren();
  get('next').textContent='';
  get('diff').hidden=true;
  action('compare').hidden=true;
  action('reload').hidden=true;
  const page=await inspectPage();
  const ok=live || page.state==='Processed';
  badge('page',ok?'check_circle':page.op?'download':'warning',ok?'oa-good':'oa-attention','Page');
  report('Page',page.state);
  openLink.hidden=!page.old;
  const enabled=['check'];
  if (page.op) enabled.push(page.op);
  if (live) enabled.push('share');
  const list=[], diffs=[];
  for (const [kind,v] of Object.entries(spec.resources)) {
    const marker=markerFor(kind);
    const r={kind,marker,start:'/* ===='+marker+'-BEGIN==== */',end:'/* ===='+marker+'-END==== */'};
    list.push(r);
    const key=kind.toUpperCase();
    const text=await custom(kind);
    r.block=sourceOf(kind);
    const info=r.info=inspect(r,text);
    if (r.empty && info.tone!=='error') {
      delete info.op;
      info.state='Select at least one group';
      info.tone='warn';
    }
    const installed=info.state==='Installed';
    const missing=info.state==='Missing';
    badge(kind,installed?'check_circle':missing?'radio_button_unchecked':info.op?'update':'warning',
      installed?'oa-good':missing?'oa-none':info.op?'oa-attention':'oa-alert',key);
    report(key,info.state);
    get('edit-'+kind).hidden=!live;
    get('copy-'+kind).disabled=!!r.empty;
    if (info.op==='Update') diffs.push('Current '+key+'\n'+info.actual+'\n\nPage '+key+'\n'+r.block);
    if (info.state==='Reload to check') action('reload').hidden=false;
    if (live && info.op) enabled.push(missing?'install':'update');
    if (live && info.actual) enabled.push('remove');
  }
  snapshot={page,list};
  const ready=list.every(r=>r.info.state==='Installed');
  const attention=list.some(r=>r.info.tone==='error'||r.info.tone==='warn');
  const primary=enabled.includes('update')?'update':enabled.includes('install')?'install':'';
  controls(enabled,primary);
  get('diff').textContent=diffs.join('\n\n');
  action('compare').hidden=!diffs.length;
  action('compare').textContent='Show differences';
  get('next').textContent=!live ? (page.op ? page.label+' to continue.' : page.old?'Open the installed page to manage its resources.':'Check the destination.') :
    ready?'The installed blocks match this page.':
    list.some(r=>r.info.tone==='error')?'Check the file in the editor. Resolve any code or marker conflicts first.':
    !action('reload').hidden?'Reload this page to load the saved script.':
    list.some(r=>r.empty)?'Select one or both options. Use Remove to delete the adapter.':
    diffs.length?'Review the differences before you replace local changes.':
    'Press Install to add the missing resources.';
  if (first || expand || attention || !ready) get('status').open=expand || attention || !ready || !ok;
  get('test').open=ready;
  get('usage').open=ready;
  get('test').querySelectorAll('button').forEach(b=>b.disabled=!ready);
  first=false;
  get('test').dispatchEvent(new Event('checked'));
}
async function run(op) {
  if (op==='start-check'||op==='check'||op==='settings') return check(op==='check');
  if (op==='reload') return location.reload();
  if (op==='compare') {
    get('diff').hidden=!get('diff').hidden;
    action('compare').textContent=get('diff').hidden?'Show differences':'Hide differences';
    return;
  }
  if (op.startsWith('example')) return copy(get(op).textContent);
  requireOk(snapshot,'Press Check and try again.');
  const {page,list}=snapshot;
  if (op.startsWith('copy-')) return copy(list.find(r=>r.kind===op.slice(5)).block);
  if (!live) {
    requireOk(page.op===op,'Open the installed page.');
    return processPage(page);
  }
  requireOk(await readNote(here)===page.source,'The page changed. Reload this page.');
  if (op==='share') return window.omnGoSendNote(dest);
  const remove=op==='remove';
  const choices=list.filter(r=>remove?r.info.actual:op==='install'?r.info.op==='Add':op==='update'?r.info.op==='Update':op==='edit' && r.kind==='js');
  requireOk(choices.length,'Press Check and try again.');
  let r=choices[0];
  if (choices.length>1) {
    const label=op==='install'?'Install':remove?'Remove':'Update';
    const buttons=choices.map(r=>({label:label+' '+r.kind.toUpperCase(),value:r.kind}));
    buttons.push({label:'Cancel',value:'cancel',cancel:true,default:true});
    const answer=await window.omnDialog({title:label+' resources',text:'Choose one file. Repeat for the other file.',buttons});
    r=choices.find(t=>t.kind===answer.value);
    if (!r) return;
  }
  if (r.kind==='css') return cssChange({m:spec,path:here,text:page.source},r,remove);
  const source=await custom('js');
  const now=inspect(r,source);
  requireOk(now.state===r.info.state && now.actual===r.info.actual,'The JavaScript changed. Press Check.');
  if (op==='edit') return openJSEditor(r.marker,source,now.actual);
  return jsSteps(r,remove,source);
}
async function dispatch(op) {
  if (busy) return;
  busy=true;
  bar.setAttribute('aria-busy','true');
  const settings=get('settings');
  if (settings) settings.disabled=true;
  try {
    await run(op);
  } catch (e) {
    if (!snapshot) {
      controls(['check'],'check');
      badge('page','error','oa-alert','Check failed');
      get('status').open=true;
    }
    if (op==='install'||op==='update'||op==='remove') {
      try { await check(true); } catch (_) { controls(['check'],'check'); }
    }
    message(e.message || String(e));
    get('message').scrollIntoView({block:'nearest'});
  } finally {
    busy=false;
    if (settings) settings.disabled=false;
    bar.removeAttribute('aria-busy');
  }
}
root.addEventListener('click',e=>{
  if (live && e.target.closest('#oa-edit-js') && snapshot?.list.some(r=>r.kind==='js' && (r.info.actual||r.info.op))) {
    e.preventDefault();
    e.stopPropagation();
    dispatch('edit');
    return;
  }
  const b=e.target.closest('button[data-do]');
  if (b && !b.disabled) dispatch(b.dataset.do);
});
get('settings')?.addEventListener('change',()=>dispatch('settings'));
window.addEventListener('pageshow',e=>{ if (e.persisted) dispatch('check'); });
dispatch('start-check');
</script>
