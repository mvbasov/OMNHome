Title: Code to clipboard
Category: Tools
Tags: OMN-Addon, Clipboard
FileName: Tools/OMN-Go/add-ons/CodeToClipboard

<!--- DESCRIPTION:
v2.0.0
Press a code block to copy its contents to the clipboard. Install the page, then copy the JavaScript into js/omn-go-custom.js.
--->

<!-- OMN-ADDON
{
  "format": 2,
  "id": "code-to-clipboard",
  "name": "Code to clipboard",
  "version": "2.0.0",
  "filename": "CodeToClipboard",
  "description": "Copy a code block to the clipboard.",
  "resources": {
    "js": {}
  },
  "dependencies": []
}
-->

<style>
#ctc {margin:0 auto;max-width:42em;padding:0 4px;line-height:1.45;overflow-wrap:anywhere;color:var(--omn-text)}
#ctc [hidden]{display:none!important}
#ctc .ctc-bar,#ctc .ctc-state,#ctc .ctc-state span,#ctc .ctc-actions,#ctc .ctc-action,#ctc .ctc-example {display:flex;align-items:center;gap:7px;flex-wrap:wrap}
#ctc .ctc-bar,#ctc .ctc-state {justify-content:center}
#ctc .ctc-bar button {display:grid;place-items:center;min-height:42px;width:clamp(39px,14vw,51px);border:1px solid var(--omn-border-strong);color:var(--omn-text-strong);background:var(--omn-bg-surface);border-radius:5px;padding:0}
#ctc .ctc-bar button.ctc-main {background:var(--omn-accent);color:var(--omn-on-accent);border-color:var(--omn-accent)}
#ctc .ctc-bar button[data-do=remove]:enabled {color:var(--omn-danger)}
#ctc button:disabled {opacity:.34;cursor:default}
#ctc button:enabled,#ctc summary {cursor:pointer}
#ctc button:enabled:hover {background:var(--omn-bg-hover);color:var(--omn-text-strong)}
#ctc :focus-visible {outline:2px solid var(--omn-accent);outline-offset:2px}
#ctc .ctc-state {gap:12px;padding:11px 0;font-size:.875em;border-bottom:1px solid var(--omn-border)}
#ctc .ctc-state span {gap:4px}
#ctc .ctc-state i,#ctc .ctc-action i {font-size:19px}
#ctc .ctc-good {color:var(--omn-success)}
#ctc .ctc-attention {color:var(--omn-accent)}
#ctc .ctc-none {color:var(--omn-text-faint)}
#ctc .ctc-alert {color:var(--omn-danger)}
#ctc .ctc-desc {margin:13px 0}
#ctc details {border-top:1px solid var(--omn-border-soft)}
#ctc summary {font-weight:bold;color:var(--omn-text-heading);padding:10px 0;list-style:none}
#ctc summary::-webkit-details-marker {display:none}
#ctc summary::before {font:20px/1 'Material Icons';content:"chevron_right";vertical-align:middle;margin-right:6px;color:var(--omn-text-muted)}
#ctc details[open] summary::before {content:"expand_more"}
#ctc .ctc-label,#ctc .ctc-report,#ctc .ctc-info {font-size:.9em;margin:0 0 10px}
#ctc .ctc-label {color:var(--omn-text-muted)}
#ctc .ctc-report div {display:flex;justify-content:space-between;gap:10px;padding:3px 0}
#ctc .ctc-report b {text-align:right}
#ctc .ctc-action {display:inline-flex;font:inherit;font-size:.92em;font-weight:bold;border:0;border-radius:4px;text-decoration:none;background:transparent;color:var(--omn-accent);padding:8px 3px;box-shadow:none}
#ctc .ctc-actions {margin:0 0 8px;gap:4px 14px}
#ctc pre,#ctc .ctc-example,#ctc pre code {font-family:var(--omn-code-font,monospace);font-size:var(--omn-code-size,.875rem);line-height:1.4;background:var(--omn-code-bg);color:var(--omn-code-text);white-space:pre-wrap;overflow-wrap:anywhere}
#ctc pre,#ctc .ctc-example,#ctc input {width:100%;margin:0 0 10px;padding:11px;border:0;box-sizing:border-box;border-radius:4px}
#ctc pre code,#ctc .ctc-example code {padding:0;background:transparent;color:inherit;font:inherit}
#ctc .ctc-example {display:block;text-align:left}
#ctc input {background:var(--omn-bg-surface);border:1px solid var(--omn-border-strong);font:inherit;color:var(--omn-text);caret-color:var(--omn-accent)}
#ctc input::placeholder {color:var(--omn-text-muted);opacity:1}
#ctc .ctc-msg:not(:empty) {padding:5px 8px;margin:6px 0 10px;border-left:3px solid var(--omn-accent);background:var(--omn-bg-inset)}
#ctc ol {padding-left:1.5em;margin-top:0}
#ctc li {margin-bottom:5px}
</style>

<div id="ctc">
<div class="ctc-bar" role="group" aria-label="Add-on actions"></div>
<div class="ctc-state"><b>v2.0.0</b><span id="ctc-page">Checking…</span><span id="ctc-js"></span></div>
<div id="ctc-message" role="status" class="ctc-msg"></div>
<a id="ctc-installed" class="ctc-action" hidden>Open installed page</a>
<div class="ctc-desc">Press a code block to copy its contents to the clipboard.</div>
<details id="ctc-status"><summary>Status details</summary>
<div class="ctc-report" id="ctc-report"></div>
<div class="ctc-info" id="ctc-next"></div>
<div class="ctc-actions">
<button type="button" class="ctc-action" data-do="compare" hidden>Show differences</button>
<a class="ctc-action" id="ctc-edit" href="/js/omn-go-custom.js?edit=true" hidden>Edit JS</a>
<button type="button" class="ctc-action" data-do="reload" hidden>Reload page</button>
</div>
<pre id="ctc-diff" hidden></pre>
</details>
<details id="ctc-test"><summary>Test</summary>
<div class="ctc-label">Press the code, then paste it below.</div>
<button type="button" data-do="test" class="ctc-example" disabled aria-label="Copy test code"><code>echo "test"</code></button>
<input id="ctc-paste" type="text" aria-label="Paste the test code here" placeholder="Paste here" autocomplete="off" spellcheck="false">
<div class="ctc-info" id="ctc-result" role="status"></div>
</details>
<details id="ctc-usage"><summary>Usage</summary>
<pre><code class="nohighlight" id="ctc-sample">&lt;div onclick="omnCodeToClipboard(this);"&gt;&#10;
&#96;&#96;&#96;
echo "test"
&#96;&#96;&#96;&#10;
&lt;/div&gt;</code></pre>
<div class="ctc-actions"><button type="button" class="ctc-action" data-do="example"><i class="material-icons" aria-hidden="true">content_copy</i>Copy example</button></div>
</details>
<details><summary>Installation instructions</summary>
<ol>
<li>In Incoming notes, open the received page. Press Install to save a permanent copy.</li>
<li>Open the installed page. Press Install again. Press Copy JS, then Edit JS.</li>
<li>Paste at the cursor. Check that the block starts on a new line. Save the file.</li>
<li>Press Check, then try the test.</li>
</ol>
<div class="ctc-info">For an update or removal, press Edit JS in the dialog. The internal editor selects the block with both marker lines. Check the selection before you paste or delete. Press Save to return. In an external editor, select the block manually.</div>
<div class="ctc-info">Removing the block affects each note that calls this function. The add-on page stays available.</div>
</details>
<details id="ctc-source"><summary>JavaScript source</summary>
<div class="ctc-actions"><button type="button" class="ctc-action" data-do="copy"><i class="material-icons" aria-hidden="true">content_copy</i>Copy JS</button><a class="ctc-action" href="/js/omn-go-custom.js?edit=true">Edit JS</a></div>
<pre><code class="nohighlight" id="ctc-code">/* ====OMN-CODE-TO-CLIPBOARD-JS-BEGIN==== */
{
  window.omnCodeToClipboard = async function(el) {
    try {
      const code = el.querySelector('code') || el;
      await window.omnGoCopyText(code.textContent);
    } catch (err) {
      alert('Failed to copy: ' + err);
    }
  }
}
/* ====OMN-CODE-TO-CLIPBOARD-JS-END==== */</code></pre>
</details>
<details><summary>Changelog</summary>
<div class="ctc-info"><b>2.0.0</b> · Format 2 derives the block names from the add-on ID and resource type.</div>
<div class="ctc-info"><b>1.2.0</b> · The internal editor selects the block for updates and removal. For installation, it puts the cursor at the end of the file.</div>
<div class="ctc-info"><b>1.1.0</b> · Use the OMN-Go clipboard function. The test now looks like a code block in a note.</div>
<div class="ctc-info"><b>1.0.0</b> · Copy the first code block inside the selected element. If there is no code block, copy the text of the element.</div>
</details>
<details><summary>About</summary>
<div class="ctc-info">Code to clipboard · code-to-clipboard · Format 2</div>
<div class="ctc-info">Page: Tools/OMN-Go/add-ons/CodeToClipboard.md<br>JavaScript: js/omn-go-custom.js<br>Function: omnCodeToClipboard(el)</div>
<div class="ctc-info">This version uses the OMN-Go clipboard function. If the browser refuses a direct copy, OMN-Go tries a second method.</div>
<div class="ctc-info">The five buttons, from left to right, are Install, Check, Update, Remove and Share. Share sends the permanent page.</div>
</details>
</div>

<script type="module">
const root = document.getElementById('ctc');
const get = id => root.querySelector('#ctc-' + id);
const action = id => root.querySelector('[data-do="' + id + '"]');
const expected = get('code').textContent.trim();
const here = window.omnGoCurrentNoteName();
const dest = 'Tools/OMN-Go/add-ons/CodeToClipboard.md';
const index = 'incoming/incoming.md';
const file = 'js/omn-go-custom.js';
const live = here === dest;
const incoming = here.startsWith('incoming/') && here !== index && here.endsWith('.md');
const version = root.querySelector('.ctc-state b').textContent.slice(1);
const processed = 'OMN-Addon-Processed';
const id = 'code-to-clipboard';
const marker = 'OMN-' + id.toUpperCase() + '-JS';
const openLink = get('installed');
openLink.href = '/' + dest.slice(0,-3) + '.html';
const bar = root.querySelector('.ctc-bar');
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
  requireOk(found.length === 1,'The note must contain one add-on manifest.');
  const m = JSON.parse(found[0][1]);
  requireOk(m && m.format === 2 && m.id === id && m.filename === 'CodeToClipboard' &&
    m.resources?.js && typeof m.resources.js === 'object' && !Array.isArray(m.resources.js) &&
    Object.keys(m.resources).length === 1 && !Object.keys(m.resources.js).length &&
    typeof m.version === 'string' && /^\d{1,8}\.\d{1,8}\.\d{1,8}$/.test(m.version) &&
    tagsOf(header(text)[0]).includes('OMN-Addon'), 'The note is not a compatible Code to clipboard add-on. Check its source.');
  return m;
}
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
  requireOk(source && manifest(source).version === version && source.includes(expected),'The page changed. Reload it before you continue.');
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
    '\n\nThe received note stays in Incoming notes. This step leaves the JavaScript file unchanged.';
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
  message(p.repair ? 'The index link is correct.' : 'Page installed. Open the installed page to check the JavaScript.');
}
function inspectJS(text) {
  const begin = '/* ====' + marker + '-BEGIN==== */';
  const end = '/* ====' + marker + '-END==== */';
  requireOk(expected.startsWith(begin) && expected.endsWith(end),'Check the JavaScript source on this page.');
  const a = text.indexOf(begin), b = text.indexOf(end);
  const count = text.split(marker).length - 1;
  if (count && (count !== 2 || a < 0 || b <= a || a !== text.lastIndexOf(begin) || b !== text.lastIndexOf(end))) {
    return {state:count > 2 ? 'Duplicate markers' : 'Incomplete markers'};
  }
  if (a >= 0 && (text.slice(text.lastIndexOf('\n',a-1)+1,a).trim() || text.slice(b+end.length).split('\n',1)[0].trim())) return {state:'Check marker lines'};
  if (a >= 0 && /[\w-]+-(?:BEGIN|END)\b/.test(text.slice(a+begin.length,b))) return {state:'Nested markers'};
  const outside = a < 0 ? text : text.slice(0,a) + text.slice(b+end.length);
  if (/(?:\bomnCodeToClipboard\s*=|function\s+omnCodeToClipboard\b)/.test(outside)) return {state:'Unmarked code'};
  if (a < 0) return {state:'Missing'};
  const block = text.slice(a,b+end.length);
  return {state:block === expected ? 'Installed' : 'Different',block};
}
async function readJS() {
  const res = await request('/' + file + '?t=' + Date.now());
  requireOk(res.ok && !/text\/html/i.test(res.headers.get('content-type') || ''),'Cannot read ' + file);
  const text = await res.text();
  requireOk(!/^\s*</.test(text),'Unexpected JavaScript response.');
  const source = text.replace(/\r\n?/g,'\n');
  return {...inspectJS(source),source};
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
    b.classList.toggle('ctc-main',b.dataset.do === primary && !b.disabled);
  }
}
async function check(expand) {
  snapshot = null;
  message('');
  controls([],null);
  get('diff').hidden = action('compare').hidden = true;
  action('compare').textContent = 'Show differences';
  get('edit').hidden = action('reload').hidden = openLink.hidden = true;
  action('test').disabled = true;
  get('report').textContent = '';
  get('next').textContent = '';
  get('page').textContent = 'Checking…';
  get('js').textContent = '';
  const p = await inspectPage();
  const js = live ? await readJS() : {state:'Unchecked'};
  const loaded = typeof window.omnCodeToClipboard === 'function';
  const ok = js.state === 'Installed', missing = js.state === 'Missing';
  const different = js.state === 'Different';
  const ready = ok && loaded;
  const enabled = ['check'];
  let main = 'check';
  if (!live) {
    badge('page','inbox','ctc-attention',p.state === 'Processed' ? 'Processed' : 'Incoming');
    badge('js','remove_circle_outline','ctc-none','JS');
    openLink.hidden = !p.old;
    if (p.op) {
      enabled.push(p.op);
      main = p.op;
    }
  } else {
    enabled.push('share');
    badge('page','check_circle','ctc-good','Page');
    if (ok) badge('js','check_circle','ctc-good','JS');
    else if (missing) badge('js','radio_button_unchecked','ctc-none','JS missing');
    else if (different) badge('js','warning','ctc-attention','JS differs');
    else badge('js','error','ctc-alert','Check JS');
    if (missing) { enabled.push('install'); main = 'install'; }
    if (different) { enabled.push('update'); main = 'update'; }
    if (js.block) enabled.push('remove');
    action('test').disabled = !ready;
    action('compare').hidden = !different;
    get('edit').hidden = ok || missing;
    action('reload').hidden = !((ok && !loaded) || (missing && loaded));
  }
  report('Page',p.state);
  if (p.previous) report('Permanent version','v' + p.previous);
  report('JavaScript',js.state);
  if (live) report('Function',loaded ? 'Loaded' : 'Not loaded');
  const hints = {
    'Incoming':'Press Install to save this page in the add-ons directory. You can add the JavaScript later.',
    'Already installed':'Press Install to mark this identical copy as processed.',
    'Index incomplete':'Press Install to repair the link on the Incoming notes page.',
    'Older copy':'The installed page is newer. Open the installed page.',
    'Update available':'Press Update to review the page replacement.',
    'Version conflict':'Both pages have the same version but different content. Review both sources. This page will not replace the installed copy.',
    'Processed':'Use the permanent page to manage the JavaScript.'
  };
  get('next').textContent = !live ? hints[p.state] :
    ready ? 'The block matches this page. Use Test to check the loaded function.' :
    ok ? 'Reload the page. If the function still does not load, check the JavaScript file.' :
    missing ? (loaded ? 'The function is still in memory. Reload the page.' : 'Press Install to add the JavaScript.') :
    different ? 'The installed JavaScript differs from this page. Review the changes before you replace the block.' :
    'Review the file in the editor. Keep one complete block or remove all copies of this function.';
  if (first || !ready) get('test').open = get('usage').open = ready;
  get('status').open = expand || !ready;
  first = false;
  snapshot = {p,js};
  controls(enabled,main);
}
async function copy(text) {
  await window.omnGoCopyText(text);
  window.omnNotice('Copied');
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
async function jsDialog(op,js) {
  const remove = op === 'remove';
  const title = ({install:'Install',update:'Update',remove:'Remove'})[op] + ' JavaScript';
  const steps = op==='install' ?
    'Press Copy JS, then Edit JS. The cursor starts at the end of the file. Paste there and press Save.' :
    (remove ? 'This affects all notes that use the function. Press Edit JS.' : 'Press Copy JS, then Edit JS.') +
    '\n\nThe internal editor selects the complete block. Check both markers before you ' + (remove ? 'delete it.' : 'paste over it.') + ' Then press Save.';
  const payload = op==='install' && js.source && !js.source.endsWith('\n') ? '\n'+expected : expected;
  let copied = false;
  for (;;) {
    const buttons = [{label:'Edit JS',value:'edit'},{label:'Close',value:'close',cancel:true}];
    if (!remove) buttons.unshift({label:'Copy JS',value:'copy'});
    const answer = await window.omnDialog({title,text:(copied ? 'Copied. Open the editor.\n\n' : '')+steps,buttons});
    if (answer.value === 'copy') {
      try {
        await copy(payload);
      } catch (_) {
        get('source').open = true;
        get('source').scrollIntoView({block:'nearest'});
        window.omnNotice('Select and copy the JavaScript manually.');
        return;
      }
      copied = true;
      continue;
    }
    if (answer.value === 'edit') await openJSEditor(marker,js.source,js.block);
    return;
  }
}
async function run(op) {
  if (op === 'check' || op === 'start-check') return check(op === 'check');
  if (op === 'reload') return location.reload();
  if (op === 'example') return copy(get('sample').textContent);
  if (op === 'copy') return copy(expected);
  if (!snapshot) return;
  if (op === 'test') return window.omnCodeToClipboard(action('test'));
  if (op === 'share') return window.omnGoSendNote(dest);
  if (op === 'compare') {
    const diff = get('diff');
    diff.hidden = !diff.hidden;
    action('compare').textContent = diff.hidden ? 'Show differences' : 'Hide differences';
    if (!diff.hidden) {
      const a = snapshot.js.block.split('\n'), b = expected.split('\n');
      const rows = [];
      for (let i=0;i<Math.max(a.length,b.length);i++) {
        if (a[i] !== b[i]) rows.push('Line ' + (i+1) + '\nFile   ' + (a[i] ?? '') + '\nPage   ' + (b[i] ?? ''));
      }
      diff.textContent = rows.join('\n\n');
    }
    return;
  }
  if (incoming && snapshot.p.op === op) return processPage(snapshot.p);
  if (live) {
    const now = await readJS();
    if (now.source !== snapshot.js.source || now.state !== snapshot.js.state) {
      await check(true);
      message('The JavaScript file changed. Review the new status.');
      return;
    }
    if (op==='edit') return openJSEditor(marker,now.source,now.block);
    await jsDialog(op,now);
  }
}
async function dispatch(op) {
  if (busy) return;
  busy = true;
  bar.setAttribute('aria-busy','true');
  try {
    await run(op);
  } catch (e) {
    if (!snapshot) {
      controls(['check'],'check');
      badge('page','error','ctc-alert','Check failed');
      get('status').open = true;
    }
    if (incoming && (op === 'install' || op === 'update')) {
      try { await check(true); } catch (_) { controls(['check'],'check'); }
    }
    if (op === 'copy' || op === 'example') {
      const area = get(op === 'example' ? 'usage' : 'source');
      area.open = true;
      area.scrollIntoView({block:'nearest'});
      window.omnNotice('If copying fails, select the code manually.');
    }
    message(e.message || String(e));
    get('message').scrollIntoView({block:'nearest'});
  } finally {
    busy = false;
    bar.removeAttribute('aria-busy');
  }
}
root.addEventListener('click', e => {
  if (live && e.target.closest('a[href="/js/omn-go-custom.js?edit=true"]') && snapshot &&
      (snapshot.js.block || snapshot.js.state==='Missing')) {
    e.preventDefault();
    e.stopPropagation();
    dispatch('edit');
    return;
  }
  const b = e.target.closest('button[data-do]');
  if (b && !b.disabled) dispatch(b.dataset.do);
});
get('paste').addEventListener('input',e => {
  const text = e.target.value;
  get('result').textContent = !text ? '' : text === action('test').querySelector('code').textContent ? 'The text matches.' : 'The text differs.';
});
window.addEventListener('pageshow',e => { if (e.persisted) dispatch('check'); });
dispatch('start-check');
</script>
