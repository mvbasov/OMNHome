Title: Add-on Manager
Category: Tools
Tags: OMN-Addon-Manager, Tools
FileName: Tools/OMN-Go/AddonManager

<!--- DESCRIPTION:
v2.0.0
Check add-ons, install received pages and manage their CSS and JavaScript. Open the received manager and press Install manager.
--->

<!-- OMN-ADDON-MANAGER
{
  "format": 2,
  "id": "addon-manager",
  "name": "Add-on Manager",
  "version": "2.0.0",
  "filename": "AddonManager"
}
-->

<style>
#oam {max-width:48rem;margin:0 auto;padding:0 4px;line-height:1.45;color:var(--omn-text);overflow-wrap:anywhere}
#oam [hidden] {display:none!important}
#oam .row,#oam .actions,#oam .state,#oam button,#oam a.btn,#oam .mast {display:flex;align-items:center;gap:6px;flex-wrap:wrap}
#oam .mast {justify-content:space-between;margin:2px 0 12px}
#oam .row {justify-content:space-between;align-items:baseline}
#oam .state {font-size:.875em;gap:4px}
#oam .actions {gap:7px}
#oam .material-icons {font-size:20px;vertical-align:middle}
#oam button,#oam a.btn {font:inherit;font-size:.92em;cursor:pointer;min-height:40px;padding:5px 10px;box-sizing:border-box;color:var(--omn-text-strong);background:var(--omn-bg-surface);border:1px solid var(--omn-border-strong);border-radius:5px;text-decoration:none}
#oam .primary {color:var(--omn-on-accent);background:var(--omn-accent);border-color:var(--omn-accent)}
#oam .icon {width:42px;justify-content:center;padding:0}
#oam .icon i {font-size:23px}
#oam button:enabled:hover,#oam a.btn:hover {background:var(--omn-bg-hover);color:var(--omn-text-strong)}
#oam button:disabled {opacity:.45;cursor:default}
#oam .danger {color:var(--omn-danger)}
#oam :focus-visible {outline:2px solid var(--omn-accent);outline-offset:2px}
#oam summary {cursor:pointer;list-style:none;padding:11px 0;display:flex;gap:6px;align-items:center;color:var(--omn-text-strong)}
#oam summary::-webkit-details-marker {display:none}
#oam summary::before {font:20px/1 'Material Icons';content:"chevron_right";color:var(--omn-text-muted)}
#oam details[open]>summary::before {content:"expand_more"}
#oam details {border-top:1px solid var(--omn-border-soft)}
#oam .group>summary {font-weight:bold}
#oam .count {margin-left:auto;color:var(--omn-text-muted);font-size:.9em}
#oam .item>summary {padding:9px 0 9px 6px}
#oam .item>summary>span {min-width:0;flex:1}
#oam .item>summary strong {font-weight:600}
#oam .item>summary small {font-size:.82em;color:var(--omn-text-muted)}
#oam .body {padding:0 2px 12px 32px}
#oam .text,#oam .sub {font-size:.9em;margin:0 0 9px}
#oam .sub {color:var(--omn-text-muted)}
#oam .block {margin:12px 0 0}
#oam .block .state {margin:0 0 6px}
#oam .good {color:var(--omn-success)}
#oam .warn {color:var(--omn-accent)}
#oam .muted {color:var(--omn-text-faint)}
#oam .error {color:var(--omn-danger)}
#oam .notice:not(:empty) {padding:9px 12px;border-left:3px solid var(--omn-accent);background:var(--omn-bg-inset);margin:0 0 12px}
#oam pre {background:var(--omn-code-bg);color:var(--omn-code-text);font-family:var(--omn-code-font,monospace);white-space:pre-wrap;overflow-wrap:anywhere;max-height:46vh;overflow:auto;padding:10px;font-size:.85em}
#oam .body>details {margin-top:8px;font-size:.94em}
#oam .resource {display:flex;flex-wrap:wrap;gap:4px 12px;margin-top:3px}
#oam .resource .state {font-size:.82em}
#oam .solo {margin:14px 0}
#oam .body .actions>* {font-size:.87em}
</style>

<div id="oam">
<div class="mast"><div class="actions"><button type="button" class="primary" id="oam-check"><i class="material-icons" aria-hidden="true">fact_check</i>Check all</button><a class="btn icon" href="/incoming/incoming.html" aria-label="Incoming notes" title="Incoming notes"><i class="material-icons" aria-hidden="true">inbox</i></a><button type="button" class="icon" title="Share manager" aria-label="Share manager" id="oam-share" hidden><i class="material-icons" aria-hidden="true">share</i></button></div><span class="state">v2.0.0</span></div>
<div class="notice" role="status" id="oam-notice">Checking pages…</div>
<div id="oam-body"></div>
<details class="group"><summary>How to use this page</summary>
<div class="text">Receive an add-on through Incoming notes. Press Check all. Open Incoming and select the add-on. Review its source. Install only pages that you trust. Note scripts can change your files.</div>
<div class="text">Install the page first. Then add its resources. For JavaScript, press Copy JS, then Edit JS. The internal editor selects the block for updates and removal. For installation, it puts the cursor at the end. Check the selection before you paste or delete. Press Save to return. In an external editor, select the block manually. For CSS, review the marked block before you confirm the change.</div>
<div class="text">To update a page, receive a newer version and press Check all. Keep a copy of local edits before you replace the page. A different block can contain local edits.</div>
<div class="text">Installed means the marked source matches. Open the add-on page to test its functions and check for unmarked code before adding a missing block. The manager groups each page by the resources it supports.</div>
<div class="text">For generated CSS, Present means that the manager found the block. Open the add-on page to check its rules.</div>
<div class="text">History lists the received copies that you processed. The installation mark links to the permanent page. Removing a resource keeps the page and its data.</div>
<div class="sub">Format 2 · The manager reads the OMN-Addon tag and the two custom files. It checks local pages only. Use the individual page for generated resources and special settings.</div>
</details>
</div>

<script type="module">
const root = document.getElementById('oam');
const ui = key => document.getElementById('oam-' + key);
const here = window.omnGoCurrentNoteName();
const home = 'Tools/OMN-Go/AddonManager.md';
const folder = 'Tools/OMN-Go/add-ons/';
const index = 'incoming/incoming.md';
const processed = 'OMN-Addon-Processed';
const files = {css:'css/omn-go-custom.css',js:'js/omn-go-custom.js'};
const groups = ['Incoming','Problems','Available','Installed','Unsupported','History'];
const permanent = here === home;
let busy = false;
function element(tag,cls='',text='') {
  const el = document.createElement(tag);
  el.className = cls;
  el.textContent = text;
  return el;
}
function icon(name,cls='') {
  const el = element('i','material-icons ' + cls,name);
  el.setAttribute('aria-hidden','true');
  return el;
}
function notice(text) { ui('notice').textContent = text; }
function button(text,run,cls='') {
  const el = element('button',cls,text);
  el.type='button';
  el.onclick = () => locked(run);
  return el;
}
function link(text,path,cls='') {
  const el = element('a','btn '+cls,text);
  el.href = '/' + path;
  return el;
}
function pageLink(text,path,cls='') {
  return link(text,path.slice(0,-3).split('/').map(encodeURIComponent).join('/') + '.html',cls);
}
function details(label,cls='') {
  const d = element('details',cls);
  d.append(element('summary','',label));
  return d;
}
function sourceView(label,text) {
  const d = details(label);
  d.append(element('pre','',text));
  return d;
}
function badge(text,style='muted') {
  const el = element('span','state');
  el.append(icon(({good:'check_circle',present:'description',muted:'radio_button_unchecked',warn:'info',error:'warning'})[style],style),document.createTextNode(text));
  return el;
}
async function locked(run) {
  if (busy) return;
  busy = true;
  root.setAttribute('aria-busy','true');
  ui('check').disabled=true;
  try { await run(); }
  catch (err) {
    notice((err.message || String(err)) + ' Press Check all to refresh.');
    ui('notice').scrollIntoView({block:'nearest'});
  } finally {
    busy = false;
    root.setAttribute('aria-busy','false');
    ui('check').disabled=false;
  }
}
async function confirmAction(title,text,label,danger=false) {
  const choice = await window.omnDialog({title,text,buttons:[
    {label,value:'yes',danger},{label:'Cancel',value:'no',cancel:true,default:true}]});
  return choice.value === 'yes';
}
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
function compare(a,b) {
  const x = a.split('.').map(Number), y = b.split('.').map(Number);
  return x[0]-y[0] || x[1]-y[1] || x[2]-y[2];
}
function canonical(text, mode, dest) {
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
function validPath(path) {
  return typeof path === 'string' && path.endsWith('.md') && path.split('/').every(s => s && !/^[.]{1,2}$/.test(s) && !/[\x00-\x1f\\?#]/.test(s));
}
function received(path) {
  return validPath(path) && path.startsWith('incoming/') && path !== index;
}
function parse(path,text,manager=false) {
  requireOk(text && validPath(path),'Cannot read this note.');
  const tags = tagsOf(header(text)[0]);
  const re = manager ? /\x3c!-- OMN-ADDON-MANAGER\s+([\s\S]*?)-->/g : /\x3c!-- OMN-ADDON\s+([\s\S]*?)-->/g;
  const found = Array.from(text.matchAll(re));
  requireOk(found.length===1 && tags.includes(manager?'OMN-Addon-Manager':'OMN-Addon'),'Check the add-on tag and manifest.');
  const m = JSON.parse(found[0][1]);
  requireOk(m && m.format===2 && typeof m.id==='string' && /^[a-z][a-z0-9-]{0,62}$/.test(m.id) &&
    typeof m.filename==='string' && /^[a-zA-Z][a-zA-Z0-9_-]{0,63}$/.test(m.filename) &&
    typeof m.version==='string' && /^\d{1,8}\.\d{1,8}\.\d{1,8}$/.test(m.version) &&
    typeof m.name==='string' && m.name.trim() && m.name.length<=100,'Check the format (2), add-on ID, filename, version and name.');
  if (manager) requireOk(m.id==='addon-manager' && m.filename==='AddonManager','Invalid manager manifest.');
  requireOk(!m.dependencies || (Array.isArray(m.dependencies) && m.dependencies.length===0),'Check this add-on’s dependencies on its page.');
  const dest = manager ? home : folder + m.filename + '.md';
  const resources = [];
  if (!manager) {
    requireOk(m.resources && typeof m.resources==='object' && !Array.isArray(m.resources),'Missing resource list.');
    for (const [kind,r] of Object.entries(m.resources)) {
      requireOk(/^[a-z][a-z0-9_-]*$/.test(kind) && r && typeof r==='object' && !Array.isArray(r),'Check the resource type and options.');
      if (kind!=='css' && kind!=='js') {
        resources.push({kind,unsupported:true});
        continue;
      }
      requireOk(!('marker' in r) && !('function' in r) && (r.generated===undefined || typeof r.generated==='boolean'),'Use format 2 resource options.');
      const marker = 'OMN-' + m.id.toUpperCase() + '-' + kind.toUpperCase();
      const start = '/* ===='+marker+'-BEGIN==== */', end = '/* ===='+marker+'-END==== */';
      const a = text.indexOf(start), b = text.indexOf(end);
      const generated = r.generated===true;
      let block=null;
      if (!generated) {
        requireOk(a>=0 && b>a && a===text.lastIndexOf(start) && b===text.lastIndexOf(end),'Missing or duplicate source markers.');
        block = text.slice(a,b+end.length);
        requireOk(block.slice(start.length,-end.length).trim() && !/[\w-]+-(?:BEGIN|END)\b/.test(block.slice(start.length,-end.length)),'Empty or nested source block.');
        // A fenced JS template can contain HTML, including code elements.
        const fenced = kind==='js' && /(?:^|\n)```js\n$/.test(text.slice(0,a)) && /^\n```(?:\n|$)/.test(text.slice(b+end.length));
        requireOk(!/<\/?(?:pre|script|style)\b/i.test(block) && (fenced || !/<\/?code\b/i.test(block)),'Check the marked source in the add-on page.');
      }
      resources.push({kind,marker,start,end,block});
    }
    requireOk(resources.length,'No resources declared.');
  }
  return {path,text,manager,m,dest,resources,done:tags.includes(processed)};
}
function indexChange(item,text) {
  const here=item.path, dest=item.dest, version=item.m.version;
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
async function saveNote(item,name,before,after) {
  requireOk(received(item.path) && [item.path,item.dest,index].includes(name),'Invalid destination.');
  requireOk(await readNote(name) === before, name + ' changed. Press Check and try again.');
  if (before === after) return;
  const res = await request('/api/save',{method:'POST',body:new URLSearchParams({name,content:after})});
  requireOk(res.ok && (await res.text()).trim() === 'Saved','Cannot confirm the save of ' + name);
  const saved = await readNote(name);
  requireOk(saved && withoutStamp(saved) === withoutStamp(after),'Cannot verify ' + name + '. Press Check.');
}
function classify(item,old,idx) {
  if (old) requireOk(old.m.id===item.m.id && old.dest===item.dest && old.path===item.dest,'A different note uses the destination.');
  const out = {item,old};
  if (item.done && old) {
    if (indexChange(item,idx)===idx) return {...out,group:'History',state:'Processed'};
    return {...out,group:'Problems',state:'Index incomplete',op:'Repair index',repair:true};
  }
  indexChange(item,idx);
  if (!old) return {...out,group:'Incoming',state:'New page',op:'Install page'};
  const order = compare(item.m.version,old.m.version);
  if (order>0) return {...out,group:'Incoming',state:'Update available',op:'Update page'};
  if (order<0) return {...out,group:'Incoming',state:'Older copy'};
  if (canonical(item.text)===canonical(old.text)) return {...out,group:'Incoming',state:'Already installed',op:'Mark as processed',same:true};
  return {...out,group:'Problems',state:'Same version, different content'};
}
async function install(row) {
  const {item,old,same,repair,op}=row;
  const label = item.manager && !repair && !same ? (old?'Update manager':'Install manager') : op;
  const question = repair ? 'Restore the installation mark on the Incoming notes page?' :
    same ? 'The permanent page matches this copy. Mark the received copy as processed?' :
    (old ? 'Replace v'+old.m.version+' and its local edits with v'+item.m.version+'?' : 'Save v'+item.m.version+' in '+item.dest+'?') +
    '\n\nInstall only notes that you trust. The received copy stays in Incoming notes. This step leaves the custom files unchanged.';
  if (!await confirmAction(label,item.m.name+'\n\n'+question,label,!!old&&!same&&!repair)) return;
  requireOk(await readNote(item.path)===item.text,'The received copy changed.');
  const idx=await readNote(index), next=indexChange(item,idx);
  requireOk(await readNote(item.dest)===(old?.text ?? null),'The permanent page changed.');
  if (!repair) {
    if (!same) await saveNote(item,item.dest,old?.text ?? null,canonical(item.text,'install',item.dest));
    const saved=await readNote(item.dest);
    requireOk(saved && canonical(saved)===canonical(item.text),'Cannot verify the permanent page.');
    await saveNote(item,item.path,item.text,canonical(item.text,'tag'));
  }
  await saveNote(item,index,idx,next);
  await scan(false,item.dest);
  notice(repair?'Index repaired.':same?'Received copy marked as processed.':item.m.name+' v'+item.m.version+' installed. '+(item.manager?'Open the installed manager.':'Check the resources below.'));
  ui('notice').scrollIntoView({block:'nearest'});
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
  if (i>=0 && /[\w-]+-(?:BEGIN|END)\b/.test(text.slice(i+start.length,j))) return issue('Nested markers');
  if (!block) return i<0 ? {state:'Missing',tone:'muted'} : {state:'Present',tone:'present'};
  if (i<0) return {state:'Missing',tone:'muted',op:'Add'};
  const actual=text.slice(i,stop);
  if (actual!==block) return {state:'Different',tone:'warn',op:'Update',actual,i,stop};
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
  const text=item.m.name+'\n\n'+(remove?'Remove this marked block from all pages?':info.actual?'Replace this marked block and its local edits?':'Add this marked block to the custom CSS file? Check the add-on page first if you may have unmarked CSS.')+'\n\n'+r.marker;
  if (!await confirmAction(label,text,label,!!info.actual)) return;
  requireOk(await readNote(item.path)===item.text && await custom('css')===before,'The page or CSS changed.');
  const res=await request('/api/save',{method:'POST',body:new URLSearchParams({name:file,content:after})});
  requireOk(res.ok && (await res.text()).trim()==='Saved' && await custom('css')===after,'Cannot verify the CSS. Inspect the file in the editor.');
  const sheet=document.querySelector('link[href*="omn-go-custom.css"]');
  if (sheet) sheet.href='/'+file+'?t='+Date.now();
  await scan(false,item.path);
  notice('CSS saved and verified.');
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
    'Press Copy JS, then Edit JS. '+(r.info.actual?'Check the selected block before you paste over it.':'Check the add-on page first if you may have unmarked code. Paste at the end of the file.');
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
function resourcePanel(item,r) {
  const k=r.kind.toUpperCase(), info=r.info;
  const box=element('div','block'), actions=element('div','actions');
  if (item.resources.length>1) box.append(badge(k+' · '+info.state,info.tone));
  if (r.unsupported) {
    box.append(element('div','text',k+' is unsupported here. Open the add-on page to manage it.'));
    return box;
  }
  if (!r.block) {
    box.append(element('div','text','Open the add-on page to check, configure or change the generated '+k+'.'));
    return box;
  }
  box.append(actions);
  const change=async remove=>{
    if (r.kind==='css') return cssChange(item,r,remove);
    const source=await custom('js');
    const now=inspect(r,source);
    requireOk(now.state===info.state && now.actual===info.actual && await readNote(item.path)===item.text,'The file or page changed.');
    await jsSteps(r,remove,source);
  };
  if (info.op) actions.append(button(info.op+' '+k,()=>change(false),'primary'));
  if (info.actual) actions.append(button('Remove '+k,()=>change(true),'danger'));
  if (!info.actual && !info.op) actions.append(link('Edit '+k,files[r.kind]+'?edit=true'));
  if (info.actual && info.actual!==r.block) box.append(sourceView('Current '+k,info.actual));
  if (r.block) box.append(sourceView('Page '+k,r.block));
  return box;
}
async function tagPaths(force) {
  const res=await request('/OMNGoTags.html'+(force?'?refresh=true':''));
  requireOk(res.ok,'Cannot open the Tags page.');
  const template=document.createElement('template');
  template.innerHTML=await res.text();
  const doc=template.content;
  requireOk(doc.querySelector('.omn-tags-cloud'),'Cannot read the Tags page.');
  const names=new Set();
  for (const h of doc.querySelectorAll('h2.omn-tags-section')) {
    if (h.textContent.replace(/\s+\(\d+\)$/,'')!=='OMN-Addon') continue;
    const ul=h.nextElementSibling;
    if (ul?.tagName!=='UL') continue;
    for (const a of ul.querySelectorAll('a[href]')) {
      const href=a.getAttribute('href');
      if (!href.endsWith('.html')) continue;
      const path=href.slice(0,-5)+'.md';
      if (validPath(path)) names.add(path);
    }
  }
  return [...names];
}
function fault(path,reason) {
  return {group:'Problems',name:path,reason,state:'Review required'};
}
async function discover(force) {
  const [paths,idx,js,css]=await Promise.all([tagPaths(force),readNote(index),custom('js'),custom('css')]);
  const rows=[], pages=new Map(), incoming=[], owners=new Map(), resources=new Set();
  const queue=paths.slice();
  async function load() {
    while (queue.length) {
      const path=queue.shift();
      let text;
      try {
        text=await readNote(path);
        const item=parse(path,text);
        if (received(path)) incoming.push(item);
        else if (item.dest!==path) rows.push(fault(path,'Expected '+item.dest));
        else pages.set(path,item);
      } catch (e) {
        // Keep processed receipts in History even when their page cannot be opened.
        if (received(path) && text && /^Tags:[^\n]*\bOMN-Addon-Processed\b/im.test(text.split('\n\n',1)[0])) {
          rows.push({group:'History',name:path,state:'Processed',reason:e.message});
        } else rows.push(fault(path,e.message));
      }
    }
  }
  await Promise.all(Array.from({length:4},load));
  const collision=new Set(), ids=new Map(), filenames=new Map();
  for (const item of [...pages.values(),...incoming.filter(x=>!x.done)]) {
    const id=item.m.id, name=item.dest.toLowerCase();
    if (ids.has(id) && ids.get(id)!==item.dest) collision.add(id);
    if (filenames.has(name) && filenames.get(name)!==id) {
      collision.add(id);
      collision.add(filenames.get(name));
    }
    ids.set(id,item.dest);
    filenames.set(name,id);
  }
  for (const item of pages.values()) {
    if (collision.has(item.m.id)) { rows.push(fault(item.path,'Conflicting add-on ID or filename.')); continue; }
    for (const r of item.resources) {
      if (r.unsupported) {
        r.info={state:'Unsupported',tone:'warn'};
        continue;
      }
      resources.add(r.kind+':'+r.marker);
      r.info=inspect(r,r.kind==='js'?js:css);
    }
    const states=item.resources.filter(r=>!r.unsupported).map(r=>r.info.state);
    const group=!states.length?'Unsupported':states.every(x=>x==='Installed'||x==='Present')?'Installed':states.every(x=>x==='Missing')?'Available':'Problems';
    rows.push({item,group,state:group});
  }
  for (const item of incoming) {
    try {
      requireOk(item.done || !collision.has(item.m.id),'Conflicting add-on ID or filename.');
      let old=pages.get(item.dest);
      if (!old) {
        if (!owners.has(item.dest)) owners.set(item.dest,await readNote(item.dest));
        const source=owners.get(item.dest);
        requireOk(source===null,'The destination already contains an unrecognized note.');
      }
      rows.push(classify(item,old,idx));
    } catch (e) { rows.push(fault(item.path,e.message)); }
  }
  for (const [k,text] of Object.entries({js,css})) {
    const keys=new Set(Array.from(text.matchAll(/\b(OMN-[A-Z0-9_-]+-(?:CSS|JS))-(?:BEGIN|END)\b/g),m=>m[1]));
    for (const marker of keys) {
      if (!resources.has(k+':'+marker)) rows.push({group:'Problems',name:marker,state:'No matching page',reason:'No format 2 page owns this block. Check '+files[k]+'.',file:files[k]});
    }
  }
  return rows;
}
function draw(row,focus) {
  const {item,old,group,state,reason}=row;
  const d=details('','item'), summary=d.firstElementChild, body=element('div','body');
  const name=element('span'), status=element('span','resource');
  name.append(element('strong','',item?.m.name || row.name));
  if (item) name.append(element('small','','  v'+item.m.version));
  if (item && item.path===item.dest) {
    for (const r of item.resources) status.append(badge(r.kind.toUpperCase()+' '+r.info.state,r.info.tone));
  } else {
    status.append(badge(state,group==='Problems'?'error':group==='History'?'good':'warn'));
  }
  name.append(status);
  summary.append(name);
  if (reason) body.append(element('div','text',reason));
  if (row.file) body.append(link('Open editor',row.file+'?edit=true'));
  if (item) {
    const actions=element('div','actions');
    if (item.m.description) body.append(element('div','text',String(item.m.description)));
    if (old) body.append(element('div','sub','Permanent page · v'+old.m.version));
    if (item.path!==item.dest) {
      body.append(element('div','sub',item.path));
      if (row.op) actions.append(button(row.op,()=>install(row),'primary'));
      if (old) actions.append(pageLink('Open installed page',item.dest));
      body.append(actions,sourceView('Review received source',item.text));
      if (old && group!=='History') body.append(sourceView('Review installed source',old.text));
    } else {
      actions.append(pageLink('Open page',item.path),button('Share',()=>window.omnGoSendNote(item.path)));
      body.append(actions);
      for (const r of item.resources) body.append(resourcePanel(item,r));
    }
    d.open=item.path===focus;
  }
  d.append(body);
  return d;
}
function dashboard(rows,focus) {
  const box=ui('body');
  box.textContent='';
  const active=rows.filter(r=>r.group!=='History');
  if (!active.length) box.append(element('div','text','No add-ons found. Receive a page through Incoming notes, then press Check all.'));
  for (const group of groups) {
    const list=rows.filter(r=>r.group===group);
    if (group==='Unsupported' && !list.length) continue;
    const section=details(group,'group');
    section.firstElementChild.append(element('span','count',String(list.length)));
    section.open=group!=='History' && list.length>0;
    if (!list.length) section.append(element('div','sub','No pages in this section.'));
    for (const row of list.sort((a,b)=>(a.item?.m.name||a.name).localeCompare(b.item?.m.name||b.name) ||
      compare(b.item?.m.version || '0.0.0',a.item?.m.version || '0.0.0'))) {
      section.append(draw(row,focus));
    }
    box.append(section);
  }
}
async function scan(force=false,focus='') {
  notice('Checking pages…');
  const box=ui('body');
  box.textContent='';
  if (permanent) {
    ui('share').hidden=false;
    dashboard(await discover(force),focus);
  } else {
    requireOk(received(here),'Receive the manager through Incoming notes or save it as '+home);
    const item=parse(here,await readNote(here),true);
    const previous=await readNote(home);
    const old=previous===null?null:parse(home,previous,true);
    const row=classify(item,old,await readNote(index));
    box.append(element('div','text',row.state==='Processed'?'This copy is in Incoming notes. Open the installed manager to check your add-ons.':'Install the manager to check add-ons on this device. The received copy stays in Incoming notes.'));
    const actions=element('div','actions solo');
    if (row.op) actions.append(button(row.same||row.repair?row.op:old?'Update manager':'Install manager',()=>install(row),'primary'));
    if (old) actions.append(pageLink('Open installed manager',home));
    box.append(actions,element('div','sub',row.state+' · '+home));
  }
  notice('');
}
ui('check').onclick=()=>locked(()=>scan(true));
ui('share').onclick=()=>window.omnGoSendNote(home);
window.addEventListener('pageshow',e=>{ if (e.persisted) locked(()=>scan()); });
locked(()=>scan());
</script>
