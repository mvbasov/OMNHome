Title: Legacy page adapter
Category: Tools
Tags: OMN-Addon, CSS, Theme
FileName: Tools/OMN-Go/add-ons/LegacyPageAdapter

<!--- DESCRIPTION:
v26.12.2
Restore colors and styles in older notes. Select the old CSS names that your notes use.
--->

<!-- OMN-ADDON
{
  "format": 2,
  "id": "legacy-adapter",
  "name": "Legacy page adapter",
  "version": "26.12.2",
  "filename": "LegacyPageAdapter",
  "description": "Restore colors and styles in older notes. Select the old CSS names that your notes use.",
  "resources": {
    "css": {
      "generated": true
    }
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
#oa fieldset {border:1px solid var(--omn-border);margin:8px 0;padding:6px 12px}
#oa fieldset label {display:block;padding:7px 0}
#oa fieldset input {accent-color:var(--omn-accent);margin-right:8px}
</style>

<div id="oa">
<div class="oa-bar" role="group" aria-label="Add-on actions"></div>
<div class="oa-state"><b>v26.12.2</b><span id="oa-page">Checking…</span><span id="oa-css"></span></div>
<div id="oa-message" role="status" class="oa-msg"></div>
<a id="oa-installed" class="oa-action" hidden>Open installed page</a>
<div class="oa-desc">Restore colors and styles in older notes. Select the old CSS names that your notes use.</div>
<fieldset id="oa-settings"><legend>CSS groups</legend>
<label><input type="checkbox" id="oa-tokens" checked>Variables</label>
<label><input type="checkbox" id="oa-classes" checked>Classes</label>
</fieldset>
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
<div class="oa-info" id="oa-probe" role="status"></div>
<div class="oa-row"><span class="bg-yellow">Old class</span><span class="omn-bg-yellow">Current class</span></div>
<div class="oa-label">With the class rules active, both samples have the same background.</div>
</details>
<details id="oa-usage"><summary>Usage</summary>
<div class="oa-info">Select Variables for notes that use names such as <code>var(--bg)</code>. Select Classes for color marks, the table of contents and configuration panels, including the panel names from OMN-Go 26.11.7 to 26.11.9.</div>
<div class="oa-info">After an OMN-Go update, press Check. The adapter compares the selected rules with the current core and configuration stylesheets. Review differences before you press Update.</div>
<div class="oa-info">The adapter supplies CSS only. In older scripts, change IDs such as <code>preview</code>, <code>content</code>, <code>status</code> and <code>quickPanel</code> to <code>omn-preview</code>, <code>omn-content</code>, <code>omn-page-footer</code> and <code>omn-quick-panel</code>. Use <code>omn-hidden</code> for OMN-Go elements.</div>
</details>
<details><summary>Installation instructions</summary>
<ol>
<li>Open the received page in Incoming notes. Press Install to save a permanent copy.</li>
<li>Open the installed page. Select the groups you need. Press Install and confirm the CSS change.</li>
<li>Press Check and try the test.</li>
</ol>
<div class="oa-info">Review any differences before you press Update. Remove deletes the adapter block. This affects all pages that use it.</div>
</details>
<details id="oa-source-css"><summary>Generated CSS source</summary>
<div class="oa-actions"><button type="button" id="oa-copy-css" class="oa-action" data-do="copy-css"><i class="material-icons" aria-hidden="true">content_copy</i>Copy CSS</button><a class="oa-action" id="oa-edit-css" href="/css/omn-go-custom.css?edit=true" hidden>Edit CSS</a></div>
<pre><code class="nohighlight" id="oa-generated"></code></pre>
</details>
<details><summary>Changelog</summary>
<div class="oa-info"><b>26.12.2</b> · Format 2 derives the block names from the add-on ID and resource type.</div>
<div class="oa-info"><b>26.12.1</b> · This page now works as an OMN-Go add-on. The generated CSS uses standard add-on markers.</div>
</details>
<details><summary>About</summary>
<div class="oa-info">Legacy page adapter · legacy-adapter · Format 2</div>
<div class="oa-info">Tools/OMN-Go/add-ons/LegacyPageAdapter.md<br>CSS · css/omn-go-custom.css</div>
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
const spec = {"id":"legacy-adapter","filename":"LegacyPageAdapter","name":"Legacy page adapter","resources":{"css":{"generated":true}}};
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
  if (/--bg\s*:\s*var\(--omn-bg\)|\.bg-yellow\s*\{[^}]*--omn-mark-yellow/.test(outside)) return issue('Unmarked code');
  if (i>=0 && /[\w-]+-(?:BEGIN|END)\b/.test(text.slice(i+start.length,j))) return issue('Nested markers');
  if (!block) return i<0 ? {state:'Missing',tone:'muted'} : {state:'Present',tone:'present'};
  if (i<0) {
    if (outside.includes(block.slice(start.length,-end.length).trim()) && block.slice(start.length,-end.length).trim()) return issue('Unmarked code');
    return {state:'Missing',tone:'muted',op:'Add'};
  }

  const actual=text.slice(i,stop);
  if (actual!==block && !r.same?.(actual,block)) return {state:'Different',tone:'warn',op:'Update',actual,i,stop};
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
async function generate(r,text,reset) {
  const BLOCK_START=r.start, BLOCK_END=r.end;
  const a=text.indexOf(BLOCK_START), b=text.indexOf(BLOCK_END);
  if (reset && a>=0 && b>a) {
    const body=text.slice(a,b).replace(/\/\*[\s\S]*?\*\//g,'');
    const tokens=/:root\s*\{/.test(body);
    get('tokens').checked=tokens;
    get('classes').checked=(body.match(/\{/g)||[]).length>Number(tokens);
  }
  const useTokens=get('tokens').checked, useClasses=get('classes').checked;
  const [coreCss,configCss]=await Promise.all(['core','config'].map(async name=>{
    const url='/css/OMN-Go/omn-go-'+name+'.css';
    const res=await request(url);
    requireOk(res.ok && /text\/css/i.test(res.headers.get('content-type')||''),'Cannot read '+url);
    return res.text();
  }));
  const SETS = [
    {
      '.hidden': ['.omn-hidden'],
      '.title-arrow': ['.omn-title-arrow'],
      '.tagmarkselected': ['.omn-tagmarkselected'],
      '#TOC': ['#omn-toc'],
      '.TOCEntry': ['.omn-toc-entry'],
      '.TOCLevel1': ['.omn-toc-level1'],
      '.TOCLevel2': ['.omn-toc-level2'],
      '.TOCLevel3': ['.omn-toc-level3'],
      '.TOCLevel4': ['.omn-toc-level4'],
      '.TOCLevel5': ['.omn-toc-level5'],
      '.TOCLevel6': ['.omn-toc-level6'],
      '.bg-yellow': ['.omn-bg-yellow'],
      '.bg-aqua': ['.omn-bg-aqua'],
      '.fg-red': ['.omn-fg-red'],
      '.fg-green': ['.omn-fg-green'],
      '.config-panel': ['.omn-card', '.omn-config-panel'],
      '.config-title': ['.omn-card-title', '.omn-config-title'],
      '.config-field': ['.omn-card-field', '.omn-config-field'],
      '.config-hint': ['.omn-card-hint', '.omn-config-hint'],
      '.config-link-row': ['.omn-card-link-row', '.omn-config-link-row'],
      '.config-link-btn': ['.omn-card-link-btn', '.omn-config-link-btn'],
      '.config-label': ['.omn-config-label'],
      '.config-input': ['.omn-config-input'],
      '.config-checkbox-row': ['.omn-config-checkbox-row'],
      '.config-save-row': ['.omn-config-save-row'],
      '.config-save-btn': ['.omn-config-save-btn']
    },
    {
      '.omn-config-panel': ['.omn-card'],
      '.omn-config-title': ['.omn-card-title'],
      '.omn-config-field': ['.omn-card-field'],
      '.omn-config-hint': ['.omn-card-hint'],
      '.omn-config-link-row': ['.omn-card-link-row'],
      '.omn-config-link-btn': ['.omn-card-link-btn'],
      '.omn-config-label': ['.omn-config-label'],
      '.omn-config-input': ['.omn-config-input'],
      '.omn-config-checkbox-row': ['.omn-config-checkbox-row'],
      '.omn-config-save-row': ['.omn-config-save-row'],
      '.omn-config-save-btn': ['.omn-config-save-btn']
    }
  ];
  /* A copied selector can keep these OMN-Go ids, because each page has them. */
  const PAGE_IDS = new Set(['#omn-preview', '#omn-content', '#omn-main-ui']);
  /* OLD_OF[i] gives the old name of each new name in set i. */
  const OLD_OF = SETS.map((set) => {
    const out = {};
    for (const old of Object.keys(set)) for (const n of set[old]) out[n] = old;
    return out;
  });
  const version = () => (typeof APP_VERSION === 'string' && APP_VERSION) ? APP_VERSION : 'unknown';
  /* ---- Make the adapter ---- */
  /* tokenNames answers the name of each token of the theme maps. */
  function tokenNames(css) {
    const out = [];
    const re = /--omn-(?!light-|dark-)([\w-]+)\s*:\s*var\(--omn-light-/g;
    let m;
    while ((m = re.exec(css)) !== null) if (out.indexOf(m[1]) < 0) out.push(m[1]);
    return out;
  }
  /* cssRules answers each rule of css with its selector, its body and its
     @media or @supports wrapper. It drops @font-face and each other at-rule. */
  function cssRules(css) {
    css = css.replace(/\/\*[\s\S]*?\*\//g, '');
    const out = [];
    const walk = (text, wrap) => {
      let pos = 0;
      for (;;) {
        const open = text.indexOf('{', pos);
        if (open < 0) return;
        let depth = 1, j = open + 1;
        while (j < text.length && depth) {
          if (text[j] === '{') depth++; else if (text[j] === '}') depth--;
          j++;
        }
        let prelude = text.slice(pos, open);
        prelude = prelude.slice(prelude.lastIndexOf(';') + 1).trim();
        const inner = text.slice(open + 1, j - 1);
        if (/^@(media|supports)\b/.test(prelude)) walk(inner, prelude);
        else if (prelude && prelude[0] !== '@') out.push({ wrap: wrap, sel: prelude, body: inner.trim() });
        pos = j;
      }
    };
    walk(css, null);
    return out;
  }
  /* oldSelectors answers the selector with the old names of each set. Each
     OMN-Go name in the selector must be a note name or a page id. */
  function oldSelectors(sel) {
    const out = [];
    for (const map of OLD_OF) {
      let hit = false, ok = true;
      const v = sel.replace(/([.#])(omn-[\w-]+)/g, (all) => {
        if (map[all]) { hit = true; return map[all]; }
        if (!PAGE_IDS.has(all)) ok = false;
        return all;
      });
      if (ok && hit && out.indexOf(v) < 0) out.push(v);
    }
    return out;
  }
  function classRules(css) {
    const lines = [];
    for (const r of cssRules(css)) {
      const sels = [];
      for (const one of r.sel.split(',')) {
        for (const v of oldSelectors(one.trim())) if (sels.indexOf(v) < 0) sels.push(v);
      }
      if (!sels.length) continue;
      const body = r.body.split('\n').map((l) => l.trim()).filter(Boolean).map((l) => '  ' + l).join('\n');
      const rule = sels.join(',\n') + ' {\n' + body + '\n}';
      lines.push(r.wrap ? r.wrap + ' {\n' + rule.replace(/^/gm, '  ') + '\n}' : rule);
    }
    return lines;
  }
  function makeAdapter() {
    const parts = [
      BLOCK_START,
      '/* The adapter for pages made for an older OMN-Go. These pages use the',
      '   old names of the tokens and of the classes. The PageAdapter page made',
      '   this block for OMN-Go ' + version() + '. Do not edit the block. When no page',
      '   uses the old names, remove the block with the PageAdapter page. */'
    ];
    if (useTokens) {
      const names = tokenNames(coreCss);
      parts.push(':root {');
      for (const n of names) parts.push('  --' + n + ': var(--omn-' + n + ');');
      parts.push('}');
    }
    if (useClasses) parts.push(...classRules(coreCss + '\n' + configCss));
    parts.push(BLOCK_END);
    return parts.join('\n');
  }
  /* The part of a block after its head comment. Two blocks with the same
     body give the same result in each OMN-Go version. */
  const bodyOf = (block) => block.replace(BLOCK_START, '').replace(/^\s*\/\*[\s\S]*?\*\//, '').trim();
  requireOk(!useTokens || tokenNames(coreCss).length,'Cannot find the theme variables.');
  requireOk(!useClasses || classRules(coreCss+'\n'+configCss).length,'Cannot find the style rules.');
  r.same=(a,b)=>bodyOf(a)===bodyOf(b);
  r.empty=!useTokens && !useClasses;
  r.block=makeAdapter();
  get('generated').textContent=r.empty?'Select at least one group.':r.block;
}
function testAdapter() {
  const styles=getComputedStyle(document.documentElement);
  const tokens=styles.getPropertyValue('--bg').trim();
  const classes=getComputedStyle(get('test').querySelector('.bg-yellow')).backgroundColor;
  const current=getComputedStyle(get('test').querySelector('.omn-bg-yellow')).backgroundColor;
  const result=[];
  if (get('tokens').checked) result.push(tokens && tokens===styles.getPropertyValue('--omn-bg').trim()?'Variables match':'Check the variables');
  if (get('classes').checked) result.push(classes===current && current!=='rgba(0, 0, 0, 0)'?'Classes match':'Check the classes');
  get('probe').textContent=result.join(' · ');
}
get('test').addEventListener('checked',testAdapter);
document.querySelector('link[href*="omn-go-custom.css"]')?.addEventListener('load',testAdapter);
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
    if (v.generated) {
      await generate(r,text,previousCSS!==text);
      previousCSS=text;
    } else r.block=sourceOf(kind);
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
  const b=e.target.closest('button[data-do]');
  if (b && !b.disabled) dispatch(b.dataset.do);
});
get('settings')?.addEventListener('change',()=>dispatch('settings'));
window.addEventListener('pageshow',e=>{ if (e.persisted) dispatch('check'); });
dispatch('start-check');
</script>
