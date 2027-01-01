Title: Theme button
Category: Tools
Tags: OMN-Addon, Theme
FileName: Tools/OMN-Go/add-ons/ThemeButton

<!--- DESCRIPTION:
v27.01.2
Switch the color scheme of one page. OMN-Go remembers the choice for that page.
--->

<!-- OMN-ADDON
{
  "format": 3,
  "id": "theme-button",
  "name": "Theme button",
  "version": "27.01.2",
  "filename": "ThemeButton",
  "description": "Switch the color scheme of one page. OMN-Go remembers the choice for that page.",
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
<details><summary>Test</summary>
<button type="button" class="omn-theme-cycle" data-demo="theme-button" onclick="omnAddon('theme-button',this)" aria-label="Change theme"><i class="material-icons">brightness_auto</i></button>
</details>
<details><summary>Usage</summary>
<p>Keep the data-omn-addon attribute so the button restores the setting when you open the note. Pages with this button start in Auto and follow the system theme until you choose Light or Dark.</p>
<pre><code id="oa-example">&lt;button type="button" class="omn-theme-cycle" data-omn-addon="theme-button" onclick="omnAddon('theme-button',this)" aria-label="Change theme"&gt;&lt;i class="material-icons"&gt;brightness_auto&lt;/i&gt;&lt;/button&gt;</code></pre>
<button data-do="example">Copy example</button>
</details>
<details><summary>Changelog</summary>
<div><b>27.01.2</b> · Selecting Auto clears the saved theme for this page. Only Light and Dark are saved.</div>
<div><b>27.01.1</b> · Start in Auto when no choice is saved. Remember Auto, Light and Dark independently for each page.</div>
<div><b>26.12.3</b> · Load the theme module on demand and restore the saved theme with data-omn-addon.</div>
<div><b>26.12.2</b> · Format 2 derives the block names from the add-on ID and resource type.</div>
<div><b>26.12.1</b> · This page now works as an OMN-Go add-on. The CSS and JavaScript blocks use standard add-on markers.</div>
</details>
</div>

<details><summary>CSS source</summary>

<!-- OMN-RESOURCE css -->

```css
/* ====OMN-THEME-BUTTON-CSS-BEGIN==== */
/* The CSS of the theme button. The ThemeButton page put this block
   into the file. Do not edit the block. Remove it with the ThemeButton page. */
/* Theme button: a square, 44 by 44 pixels. */
.omn-theme-cycle {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    box-sizing: border-box;
    width: 44px;
    height: 44px;
    padding: 0;
    border: 2px solid var(--omn-text);
    border-radius: 6px;
    background: var(--omn-bg-surface);
    color: var(--omn-text);
    cursor: pointer;
}
.omn-theme-cycle:hover { background: var(--omn-bg-hover); }
/* ====OMN-THEME-BUTTON-CSS-END==== */
```

</details>

<details><summary>JS source</summary>

<!-- OMN-RESOURCE js -->

```js
const key='omn-theme:'+location.pathname;
const icons={auto:'brightness_auto',dark:'dark_mode',light:'light_mode'};
const root=document.documentElement;
function paint() {
  const icon=icons[root.dataset.theme] || icons.auto;
  document.querySelectorAll('[data-omn-addon="theme-button"] .material-icons,[data-demo="theme-button"] .material-icons').forEach(el=>el.textContent=icon);
}
export function init() {
  const saved=localStorage.getItem(key);
  root.dataset.theme=saved==='light' || saved==='dark' ? saved : 'auto';
  paint();
}
export default function cycle() {
  const next=({auto:'dark',dark:'light',light:'auto'})[root.dataset.theme] || 'dark';
  root.dataset.theme=next;
  if (next==='auto') localStorage.removeItem(key);
  else localStorage.setItem(key,next);
  paint();
  return next;
}
```

</details>


<script type="module">
const root=document.getElementById('oam');
// The test can appear before installation. Avoid preloading a missing module.
const demo=root.querySelector('[data-demo="theme-button"] .material-icons');
const saved=localStorage.getItem('omn-theme:'+location.pathname);
document.documentElement.dataset.theme=saved==='light' || saved==='dark' ? saved : 'auto';
demo.textContent=({light:'light_mode',dark:'dark_mode'})[document.documentElement.dataset.theme] || 'brightness_auto';
const get=id=>document.getElementById('oa-'+id);
root.querySelectorAll('[data-do]').forEach(b=>b.onclick=async()=>{
  try { await window.omnGoCopyText(get(b.dataset.do).textContent); window.omnNotice('Copied'); }
  catch (_) { window.omnNotice('Select and copy the example manually.'); }
});

(async()=>{
try {
  const mod=await import('/js/omn-go-addons.js?v='+Date.now());
  const api=await mod.default().mount({});

} catch (error) { console.warn(error); }
})();
</script>
