Title: Color picker
Category: Tools
Tags: OMN-Addon, Color
FileName: Tools/OMN-Go/add-ons/ColorPicker

<!--- DESCRIPTION:
v3.0.0
Pick a color in HSL or RGB. Use the result in a note or compare a camera color with its white balance correction.
--->

<!-- OMN-ADDON
{
  "format": 3,
  "id": "color-picker",
  "name": "Color picker",
  "version": "3.0.0",
  "filename": "ColorPicker",
  "description": "Pick a color in HSL or RGB. Use the result in a note or compare a camera color with its white balance correction.",
  "resources": {
    "css": {},
    "js": {}
  },
  "core": "3.0.0"
}
-->

<div id="oam">
<div class="actions"><button type="button" id="oam-check">Check</button><button type="button" id="oam-share" hidden>Share</button><a href="/Tools/OMN-Go/AddonManager.html">Add-on Manager</a></div>
<div class="notice" role="status" id="oam-notice">Install or repair Add-on Manager first.</div>
<div id="oam-body"></div>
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
  const color = await window.omnAddon('color-picker', this.textContent);
  if (color === null) return;
  this.textContent = color;
  this.style.borderLeft = '24px solid ' + color;
};
&lt;/script&gt;</code></pre>
<div class="oa-actions"><button type="button" class="oa-action" data-do="example"><i class="material-icons" aria-hidden="true">content_copy</i>Copy example</button></div>
<div class="oa-info">For a white balance comparison, use this call inside an async function.</div>
<pre><code class="nohighlight" id="oa-example-wb">const color = await window.omnAddon('color-picker',
  {name:'Oak', hex:'#B4875A', original:'#C88750'},
  {mode:'rgb', applyLabel:'Choose'}
);</code></pre>
<div class="oa-actions"><button type="button" class="oa-action" data-do="example-wb"><i class="material-icons" aria-hidden="true">content_copy</i>Copy white balance example</button></div>
</details>
<details><summary>Function reference</summary>
<div class="oa-info"><code>await window.omnAddon('color-picker', initial, options)</code> returns an uppercase <code>#RRGGBB</code> string on Apply. Cancel, Escape, a tap outside the panel or a second call while the picker is open returns <code>null</code>.</div>
<div class="oa-info">Use a HEX, RGB or HSL string, a HEX and RGB pair from WhatColorIsThis, or one version 1 JSON or Markdown record. An invalid or missing color starts at neutral gray.</div>
<div class="oa-info">For white balance, pass an object with <code>hex</code>, <code>original</code> and an optional <code>name</code>. Each color has its own draft and undo history. Options include <code>title</code>, <code>mode</code> (hsl or rgb) and <code>applyLabel</code>.</div>
<div class="oa-info">Type a value and press Set or Enter. Undo reverses the last change. Reset restores the starting color. H advances to the next 30° step. S alternates between 50% and 100%. L sets 50%.</div>
</details>
<details><summary>Changelog</summary>
<div><b>3.0.0</b> · Use omnAddon to open the picker and return the selected color.</div>
<div><b>2.0.0</b> · Format 2 derives the block names from the add-on ID and resource type.</div>
<div><b>1.1.0</b> · This page now works as an OMN-Go add-on. The picker follows the active OMN-Go theme. Only the CSS changed from version 1.0.0.</div>
</details>
</div>

<details><summary>CSS source</summary>

<!-- OMN-RESOURCE css -->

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

<details><summary>JS source</summary>

<!-- OMN-RESOURCE js -->

```js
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
  export default async function pickColor(initial = '#808080', options = {}) {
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
```

</details>


<script type="module">
const root=document.getElementById('oam');
const get=id=>document.getElementById('oa-'+id);
root.querySelectorAll('[data-do]').forEach(b=>b.onclick=async()=>{
  try { await window.omnGoCopyText(get(b.dataset.do).textContent); window.omnNotice('Copied'); }
  catch (_) { window.omnNotice('Select and copy the example manually.'); }
});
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
    if (typeof window.omnAddon !== 'function') {
      output.textContent = 'Install the custom JS and CSS, then reload this page.';
      return null;
    }
    const color = await window.omnAddon('color-picker', start, options);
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

(async()=>{
try {
  const mod=await import('/js/omn-go-addons.js?v='+Date.now());
  const api=await mod.default().mount({});

} catch (error) { console.warn(error); }
})();
</script>
