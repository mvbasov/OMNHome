Title: Color picker
Category: Tools
Tags: Colors, OMN-Go user

<!--- DESCRIPTION:
v1.0.0
Install and check the shared OMN-Go color picker. Try it here and copy examples into your own pages.
--->

<style>
.cp-tools {display:flex;align-items:center;flex-wrap:wrap;gap:.45rem;margin:.55rem 0}
.cp-tools button,#picker-demo button {min-height:42px;padding:.45em .75em;cursor:pointer}
.cp-tools button:disabled {opacity:.55;cursor:default}
.cp-state {display:block;border-left:3px solid currentColor;padding:.35em .7em;margin:.6em 0;overflow-wrap:anywhere}
.cp-tools span {font-size:.9em}
details[id^="cp-"] summary {cursor:pointer}
details[id^="cp-"] pre {max-height:45vh;overflow:auto}
</style>

# Color picker

**v1.0.0** · Install once, then use the picker in any note. Open this page again to check the files or remove the picker.

<div class="cp-tools"><button type="button" id="cp-check">Check both files</button><span id="cp-live" role="status">Checking the picker…</span></div>

## 1. Stylesheet

<div class="cp-state" id="cp-css-state" role="status">Checking CSS…</div>
<div class="cp-tools">
<button type="button" id="cp-add" disabled>Add CSS</button>
<button type="button" id="cp-remove" disabled>Remove CSS</button>
<a href="/css/omn-go-custom.css?edit=true">Edit CSS</a>
</div>

**Add CSS** writes one marked block to `css/omn-go-custom.css`. Only the admin can save. Keep your own rules outside the block. Avoid editing the file elsewhere during a save.

<div class="cp-tools">
<button type="button" data-cp="css">Copy CSS</button>
<span id="cp-css-copy" role="status"></span>
</div>
<details id="cp-css-code">
<summary>Show CSS</summary>

```css
/* ====OMN-COLOR-PICKER-CSS-BEGIN==== */
/* OMN-Go color picker | append to /css/omn-go-custom.css */
dialog.omn-color-picker {
  padding:0; margin:0; border:0; background:transparent; overflow:hidden;
  width:100%; height:100%; max-width:none; max-height:none;
}
dialog.omn-color-picker::backdrop { background:transparent }

dialog.omn-color-picker * { box-sizing:border-box }
dialog.omn-color-picker { --text:#192c29; --sub:#586a66; --accent:#115e50; --line:#d8e0dc; --pale:#eff4f1; --paper:#fff; --primary-text:white }
dialog.omn-color-picker { margin:0; color:var(--text); font:15px/1.35 system-ui,sans-serif }
dialog.omn-color-picker button,
dialog.omn-color-picker input { font:inherit; color:inherit }
dialog.omn-color-picker button { background:var(--paper); border:1px solid var(--line); border-radius:9px; min-height:42px; font-size:14px; font-weight:550; cursor:pointer; padding:0 12px; touch-action:manipulation }
dialog.omn-color-picker button:disabled { opacity:.44; cursor:default }
dialog.omn-color-picker button:hover:enabled { border-color:var(--accent) }
dialog.omn-color-picker button:active:enabled { filter:brightness(.93) }
dialog.omn-color-picker :focus-visible { outline:3px solid #42a89a; outline-offset:2px }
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
dialog.omn-color-picker #omncp-shade { position:fixed; inset:0; justify-content:center; background:#0c211e57; display:flex; align-items:flex-end }
dialog.omn-color-picker #omncp-sheet { background:var(--paper); border-radius:22px 22px 0 0; width:100%; max-width:480px; max-height:97%; overscroll-behavior:contain; overflow-y:auto; padding:10px 17px 16px; box-shadow:0 -4px 28px #10221c15 }
dialog.omn-color-picker .omncp-title { min-height:47px; margin-bottom:6px }
dialog.omn-color-picker .omncp-icon { border:none; min-width:36px; min-height:36px; padding:0; background:transparent; font-size:23px; color:var(--sub); font-weight:400 }
dialog.omn-color-picker .omncp-pair { display:grid; grid-template-columns:1fr 1fr; gap:3px }
dialog.omn-color-picker .omncp-paint { height:clamp(66px,11vh,104px); box-shadow:inset 0 0 0 1px #8883; border-radius:9px 0 0 9px }
dialog.omn-color-picker #omncp-draft { border-radius:0 9px 9px 0 }
dialog.omn-color-picker .omncp-label { gap:2px; font-size:12px; color:var(--sub); padding:6px 0 4px; flex-wrap:wrap }
dialog.omn-color-picker .omncp-pair>div:first-child .omncp-label { padding-right:7px }
dialog.omn-color-picker .omncp-pair>div+div .omncp-label { padding-left:7px }
dialog.omn-color-picker code,
dialog.omn-color-picker output { font:14px/1.3 ui-monospace,monospace; letter-spacing:-.4px; color:var(--text); font-variant-numeric:tabular-nums }
dialog.omn-color-picker .omncp-wb { margin:8px 0 12px; min-height:56px; padding:7px 10px; background:var(--pale); border-radius:10px; width:100%; border:0; text-align:left }
dialog.omn-color-picker .omncp-wb small { display:block; font-size:12px; color:var(--sub); font-weight:400; margin-top:2px }
dialog.omn-color-picker .omncp-switch { width:41px; height:24px; border-radius:18px; background:#77827d; flex-shrink:0; padding:3px }
dialog.omn-color-picker .omncp-switch:before { content:''; display:block; width:18px; height:18px; background:white; border-radius:100%; transition:transform .12s }
dialog.omn-color-picker [aria-checked=true] .omncp-switch { background:var(--accent) }
dialog.omn-color-picker [aria-checked=true] .omncp-switch:before { transform:translateX(17px) }
dialog.omn-color-picker .omncp-group { background:var(--pale); padding:3px; gap:2px; border-radius:10px; margin:7px 0 4px }
dialog.omn-color-picker .omncp-group button { background:none; min-height:36px; flex:1; border:0; color:var(--sub) }
dialog.omn-color-picker .omncp-group [aria-pressed=true] { color:var(--accent); background:var(--paper); box-shadow:0 1px 4px #182d2526; border-radius:8px; font-weight:700 }
dialog.omn-color-picker .omncp-track { height:50px; gap:7px }
dialog.omn-color-picker .omncp-track b { font-size:14px; width:13px }
dialog.omn-color-picker .omncp-track output { text-align:right; width:39px }
dialog.omn-color-picker .omncp-track button { font-size:20px; font-weight:450; padding:0; min-height:37px; width:37px; flex:none }
dialog.omn-color-picker input[type=range] { min-width:0; flex:1; appearance:none; -webkit-appearance:none; background:transparent; margin:0 3px; height:40px; cursor:pointer }
dialog.omn-color-picker input[type=range]::-webkit-slider-runnable-track { height:11px; border-radius:7px; background:var(--gradient); box-shadow:inset 0 0 0 1px #8886 }
dialog.omn-color-picker input[type=range]::-webkit-slider-thumb { -webkit-appearance:none; width:21px; height:21px; background:white; box-shadow:0 1px 3px #0004; border:2px solid #233a32; border-radius:50%; margin-top:-5px }
dialog.omn-color-picker input[type=range]::-moz-range-track { height:11px; border-radius:7px; background:var(--gradient) }
dialog.omn-color-picker input[type=range]::-moz-range-thumb { width:18px; height:18px; background:white; border:2px solid #233a32; border-radius:50% }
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
html[data-theme="dark"] dialog.omn-color-picker {
  --text:#edf6f3; --sub:#bbc9c4; --accent:#8cdcc9; --line:#485b53;
  --pale:#293934; --paper:#182420; --primary-text:#10221c;
}
@media (prefers-color-scheme:dark) {
  html:not([data-theme="light"]) dialog.omn-color-picker {
  --text:#edf6f3; --sub:#bbc9c4; --accent:#8cdcc9; --line:#485b53;
  --pale:#293934; --paper:#182420; --primary-text:#10221c;
}
}
/* ====OMN-COLOR-PICKER-CSS-END==== */
```

</details>

## 2. JavaScript

<div class="cp-state" id="cp-js-state" role="status">Checking JavaScript…</div>

Copy the complete block below. Open [omn-go-custom.js in the editor](/js/omn-go-custom.js?edit=true), paste on a new line at the end and save. Reload this page. If an older copy exists, replace it first. This page never writes JavaScript.

<div class="cp-tools">
<button type="button" data-cp="js">Copy JavaScript</button>
<span id="cp-js-copy" role="status"></span>
</div>
<details id="cp-js-code">
<summary>Show JavaScript</summary>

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

## 3. Try the installed picker

Tap a color to change it. This example keeps your choices until you reload the page.

<div id="picker-demo">
<button type="button" data-color="#115E50">Background</button>
<button type="button" data-color="#F6F4E7">Text</button>
<p id="picker-sample" style="padding:1.25em;border-radius:8px;text-align:center">The quick brown fox jumps over the lazy dog.</p>
<button type="button" id="picker-wb">Try white balance</button>
<output id="picker-result" aria-live="polite"></output>
</div>

<script>
(() => {
  const demo = document.getElementById('picker-demo');
  const preview = demo.querySelector('#picker-sample');
  const output = demo.querySelector('#picker-result');
  const buttons = demo.querySelectorAll('[data-color]');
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
</script>


## 4. Add a button to a note

Copy this example into your Markdown source. Give each button a unique ID. Call the function from the click handler because OMN-Go loads the custom script after the note.

<div class="cp-tools">
<button type="button" data-cp="example">Copy button example</button>
<span id="cp-example-copy" role="status"></span>
</div>
<details id="cp-example-code">
<summary>Show button example</summary>

```html
<button type="button" id="my-swatch">#B4875A</button>
<script>
document.getElementById('my-swatch').onclick = async function () {
  const color = await window.omnGoPickColor(this.textContent);
  if (color === null) return;
  this.textContent = color;
  this.style.borderLeft = '24px solid ' + color;
};
</script>
```

</details>

## Function reference

`await window.omnGoPickColor(initial, options)` returns an uppercase `#RRGGBB` string on Apply. The close button, Escape and a tap outside the panel return `null`. A second call while the picker is open returns `null`. Each call starts a fresh editing session.

- Omit `initial` for neutral grey. Invalid initial colors also start at `#808080`.
- A string can be `#abc`, `#12AB34`, `12AB34`, `RGB(18, 171, 52)`, `HSL(120°, 100%, 50%)`, or the paired HEX and RGB copied by WhatColorIsThis. The picker can also extract the final HEX from a single version 1 JSON or Markdown record.
- For WB comparison pass an object with `hex` (corrected), `original` (camera) and an optional `name`. Each WB position keeps its own draft and undo history. The result is the active color.
- The optional second argument accepts `title`, `mode` ('hsl' or 'rgb') and `applyLabel`.

<div class="cp-tools">
<button type="button" data-cp="wb">Copy white balance example</button>
<span id="cp-wb-copy" role="status"></span>
</div>
<details id="cp-wb-code">
<summary>Show white balance example</summary>

```js
const color = await window.omnGoPickColor(
  {name:'Oak', hex:'#B4875A', original:'#C88750'},
  {mode:'rgb', applyLabel:'Choose'}
);
```

</details>

## Editing a color

Type or paste a value and press Set or Enter to update the draft. Apply also accepts a typed value directly. Undo reverses the last change. Reset restores the active starting color. The hue preset advances to the next multiple of 30° and wraps to 0°. The saturation preset alternates between 50% and 100%. The lightness preset sets 50%.

The picker does not request clipboard access, import records or write to notes. The calling page decides how to use or save the selected color. The demo updates only the open page.

## Update or remove

- To update, open the newer version of this page. Check both files. Update the CSS here and replace the marked JavaScript in the editor.
- To remove, first remove calls from your notes. Delete the JavaScript between the picker markers, including both markers. Then press **Remove CSS** and reload.
- If you installed the earlier unmarked files, leave them in place when they match. To switch to marked blocks, replace only the original picker code. Never paste a second copy.

<script>
(() => {
  'use strict';
  const el = id => document.getElementById('cp-' + id);
  const norm = s => s.replace(/\r\n?/g,'\n').trim();
  const code = id => norm(el(id + '-code').querySelector('pre code, pre').textContent);
  const files = {css:'css/omn-go-custom.css',js:'js/omn-go-custom.js'};
  const say = (k,t) => { el(k + '-state').textContent = t; };
  const showLive = () => {
    const js = typeof window.omnGoPickColor === 'function';
    const test = document.createElement('dialog');
    test.className = 'omn-color-picker';
    document.body.append(test);
    const css =
      (getComputedStyle(test).getPropertyValue('--paper').trim() && getComputedStyle(test).getPropertyValue('--primary-text').trim());
    test.remove();
    el('live').textContent = js && css ? 'Picker loaded' : 'Waiting for ' + [!css && 'CSS', !js && 'JavaScript'].filter(Boolean).join(' and ') + '. Reload after installation.';
    document.querySelectorAll('#picker-demo button').forEach(b => b.disabled = !js || !css);
  };
  for (const button of document.querySelectorAll('[data-cp]')) {
    button.onclick = async () => {
      const k = button.dataset.cp;
      try {
        const text = code(k);
        if (window.omnGoCopyText) await window.omnGoCopyText(text);
        else await navigator.clipboard.writeText(text);
        el(k + '-copy').textContent = 'Copied';
      } catch (_) {
        el(k + '-code').open = true;
        el(k + '-copy').textContent = 'Select and copy the code below.';
      }
    };
  }
  async function read(k) {
    const res = await fetch('/' + files[k] + '?t=' + Date.now(), {cache:'no-store',redirect:'error'});
    if (!res.ok || /text\/html/i.test(res.headers.get('content-type') || '')) throw Error('Cannot read ' + files[k] + ' (HTTP ' + res.status + ').');
    const text = await res.text();
    if (/^\s*</.test(text)) throw Error('Unexpected file response. Check the file in the editor.');
    return text;
  }
  function inspect(k,text) {
    const expected = code(k);
    const tag = '/* ====OMN-COLOR-PICKER-' + k.toUpperCase();
    const begin = tag + '-BEGIN==== */', end = tag + '-END==== */';
    if (!expected.startsWith(begin) || !expected.endsWith(end)) throw Error('Cannot read the block on this page.');
    const a = text.indexOf(begin), b = text.indexOf(end);
    const signature = k === 'css' ? /dialog\.omn-color-picker\s*\{/ : /window\.omnGoPickColor\s*=/;
    if (text.split(tag).length !== (a < 0 && b < 0 ? 1 : 3) ||
        (a < 0) !== (b < 0) || (a >= 0 && (a >= b || a !== text.lastIndexOf(begin) || b !== text.lastIndexOf(end)))) {
      throw Error('Missing or duplicate picker markers. Repair the file in the editor.');
    }
    const after = b + end.length;
    const outside = a < 0 ? text : text.slice(0,a) + text.slice(after);
    if (signature.test(outside)) {
      const exact = norm(outside).includes(norm(expected.slice(begin.length,-end.length)));
      return {state:'manual',msg:a >= 0 ? 'Extra picker code outside the block. Check the file manually.' :
        exact ? 'Installed without markers. The code matches.' : 'Unmarked picker code found. Review it in the editor.'};
    }
    if (a < 0) return {state:'missing',msg:'Not installed.'};
    const same = norm(text.slice(a,after)) === expected;
    return {state:same ? 'same' : 'old',a,after,msg:same ? 'Installed and up to date.' : 'The installed block differs. Review before replacing it.'};
  }
  let busy = false;
  function buttons(state) {
    el('add').disabled = !['missing','old'].includes(state);
    el('remove').disabled = !['same','old'].includes(state);
    el('add').textContent = state === 'old' ? 'Update CSS' : 'Add CSS';
  }
  async function check(k) {
    try {
      const info = inspect(k,await read(k));
      say(k,k.toUpperCase() + ' · ' + info.msg);
      if (k === 'css') buttons(info.state);
    } catch (error) {
      say(k,error.message);
      if (k === 'css') buttons('');
    }
  }
  async function run(action) {
    if (busy) return;
    busy = true;
    el('check').disabled = true;
    buttons('');
    try {
      if (action === 'check') {
        await Promise.all([check('css'),check('js')]);
        return;
      }
      const current = await read('css');
      const info = inspect('css',current);
      const remove = action === 'remove';
      if (info.state === 'manual' || (remove && info.a === undefined) || (!remove && info.state === 'same')) {
        say('css',info.msg);
        buttons(info.state);
        return;
      }
      if ((remove || info.state === 'old') && !window.confirm(remove ? 'Remove the picker CSS from all pages?' : 'Replace the marked picker CSS?')) {
        buttons(info.state);
        return;
      }
      const block = code('css');
      const next = info.a === undefined ? current + (current && !current.endsWith('\n') ? '\n' : '') + block + '\n' :
        current.slice(0,info.a) + (remove ? '' : block) + current.slice(info.after);
      if (await read('css') !== current) throw Error('CSS changed. Check both files again.');
      const res = await fetch('/api/save',{method:'POST',redirect:'error',body:new URLSearchParams({name:files.css,content:next})});
      if (!res.ok || (await res.text()).trim() !== 'Saved') throw Error('Save unconfirmed. Check admin access and recheck the file.');
      if (norm(await read('css')) !== norm(next)) throw Error('Saved CSS differs. Inspect it in the editor.');
      const link = document.querySelector('link[href*="omn-go-custom.css"]');
      if (link) {
        link.addEventListener('load',showLive,{once:true});
        link.href = '/' + files.css + '?v=' + Date.now();
      }
      await check('css');
    } catch (error) { say('css', error.message); buttons(''); }
    finally { busy = false; el('check').disabled = false; showLive(); }
  }
  for (const action of ['check','add','remove']) el(action).onclick = () => run(action);
  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded',showLive,{once:true});
  else showLive();
  run('check');
})();
</script>
