Title: Add-on Manager
Category: Tools
Tags: OMN-Addon-Manager, Tools
FileName: Tools/OMN-Go/AddonManager

<!--- DESCRIPTION:
v26.12.4
Check add-ons, install received pages and manage their CSS and JavaScript. Open the received manager and press Install manager.
--->

<!-- OMN-ADDON-MANAGER
{
  "format": 3,
  "id": "addon-manager",
  "name": "Add-on Manager",
  "version": "26.12.4",
  "filename": "AddonManager"
}
-->

<div id="oam">
<div class="mast"><div class="actions"><button type="button" class="primary icon" title="Check all" aria-label="Check all" id="oam-check"><i class="material-icons" aria-hidden="true">fact_check</i></button><a class="btn icon" href="/incoming/incoming.html" aria-label="Incoming notes" title="Incoming notes"><i class="material-icons" aria-hidden="true">inbox</i></a><button type="button" class="icon" title="Share manager" aria-label="Share manager" id="oam-share" hidden><i class="material-icons" aria-hidden="true">share</i></button></div><span class="state">v26.12.4</span></div>
<div class="notice" role="status" id="oam-notice">Checking pages…</div>
<div id="oam-infra"></div>
<div id="oam-body"></div>
<details class="group"><summary>How to use this page</summary>
<div class="text">Hold the pointer over an icon to see its action. The trash icon in the top row removes Core and the loader. The trash icon in an add-on row removes only its resources. Receive an add-on through Incoming notes. Press Check all. Open Incoming and select the add-on. Review its source. Install only pages that you trust. Note scripts can change your files.</div>
<div class="text">Install this manager first. Each static add-on installs its page and resources together. For generated CSS, open the installed page and choose your settings.</div>
<div class="text">To remove a module, temporarily allow Add-on scripts (html/js/add-ons) in Config. Removing Core needs html/js. Only grant access while using trusted pages. Disable permission after use. Removed files go to local Trash. Reload open notes after changes.</div>
<div class="text">Repair restores Core and the loader. Removing them keeps add-on files but disables their use on reload. Reopen this manager to repair them.</div>
<div class="text">To update a page, receive a newer version and press Check all. Keep a copy of local edits before you replace the page. A different block can contain local edits.</div>
<div class="text">Installed means the marked source matches. Open the add-on page to test its functions and check for unmarked code before adding a missing block. The manager groups each page by the resources it supports.</div>
<div class="text">For generated CSS, Present means that the manager found the block. Open the add-on page to check its rules.</div>
<div class="text">History lists the received copies that you processed. The installation mark links to the permanent page. Removing a resource keeps the page and its data.</div>
</details>
</div>

<script type="module">
function installLoader() {
  const modules = new Map();
  let dialog;
  function load(id) {
    if (typeof id !== 'string' || id.length>63 || !/^[a-z][a-z0-9]*(?:-[a-z0-9]+)*$/.test(id))
      return Promise.reject(Error('Invalid add-on ID'));
    if (!modules.has(id)) {
      const ready = import('/js/add-ons/'+id+'.js?v='+Date.now()).then(async mod=>{
        if (typeof mod.default !== 'function') throw Error('Missing default function');
        if (mod.init) await mod.init();
        return mod.default;
      }).catch(async error=>{
        console.warn(id,error);
        if (!dialog) dialog=window.omnDialog({title:'Cannot load '+id,text:'Check the add-on in Add-on Manager.',buttons:[
          {value:'open',label:'Open manager'},{value:'cancel',label:'Cancel',cancel:true}
        ]}).then(choice=>{
          if (choice.value==='open') location.assign('/Tools/OMN-Go/AddonManager.html');
        }).finally(()=>{dialog=null;});
        await dialog;
        modules.delete(id);
        return null;
      });
      modules.set(id,ready);
    }
    return modules.get(id);
  }
  window.omnAddon=async (id,...args)=>{
    const run=await load(id);
    return run ? run(...args) : null;
  };
  window.omnAddon.version='1.0.0';
  function preload() {
    document.querySelectorAll('[data-omn-addon]').forEach(el=>load(el.dataset.omnAddon).catch(console.warn));
  }
  if (document.readyState==='loading') document.addEventListener('DOMContentLoaded',preload,{once:true});
  else preload();
}
function makeCore() {
  const version='26.12.4';
  const styles="#oam {max-width:48rem;margin:0 auto;padding:0 4px;line-height:1.45;color:var(--omn-text);overflow-wrap:anywhere}\n#oam [hidden] {display:none!important}\n#oam .row,#oam .actions,#oam .state,#oam button:not(.omn-theme-cycle),#oam a.btn,#oam .mast {display:flex;align-items:center;gap:6px;flex-wrap:wrap}\n#oam .mast {justify-content:space-between;margin:2px 0 12px}\n#oam .row {justify-content:space-between;align-items:baseline}\n#oam .state {font-size:.875em;gap:4px}\n#oam .actions {flex-wrap:nowrap;gap:6px;max-width:100%;margin:4px 0 8px}\n#oam .material-icons {font-size:20px;vertical-align:middle}\n#oam button:not(.omn-theme-cycle),#oam a.btn {font:inherit;font-size:.92em;cursor:pointer;min-height:40px;padding:5px 10px;box-sizing:border-box;color:var(--omn-text-strong);background:var(--omn-bg-surface);border:1px solid var(--omn-border-strong);border-radius:5px;text-decoration:none}\n#oam .primary {color:var(--omn-on-accent);background:var(--omn-accent);border-color:var(--omn-accent)}\n#oam .actions .icon,#oam a.btn.icon {flex:0 1 44px;min-width:0;width:44px;height:44px;padding:0;justify-content:center;flex-wrap:nowrap}\n#oam .actions .primary {background:var(--omn-accent);color:var(--omn-on-accent);border-color:var(--omn-accent)}\n#oam .actions .danger {color:var(--omn-danger)}\n#oam .actions .icon:focus-visible {outline:2px solid var(--omn-accent);outline-offset:1px}\n#oam .icon i {font-size:23px}\n#oam button:not(.omn-theme-cycle):enabled:hover,#oam a.btn:hover {background:var(--omn-bg-hover);color:var(--omn-text-strong)}\n#oam button:not(.omn-theme-cycle):disabled {opacity:.45;cursor:default}\n#oam .danger {color:var(--omn-danger)}\n#oam :focus-visible {outline:2px solid var(--omn-accent);outline-offset:2px}\n#oam summary {cursor:pointer;list-style:none;padding:11px 0;display:flex;gap:6px;align-items:center;color:var(--omn-text-strong)}\n#oam summary::-webkit-details-marker {display:none}\n#oam summary::before {font:20px/1 'Material Icons';content:\"chevron_right\";color:var(--omn-text-muted)}\n#oam details[open]>summary::before {content:\"expand_more\"}\n#oam details {border-top:1px solid var(--omn-border-soft)}\n#oam .group>summary {font-weight:bold}\n#oam .count {margin-left:auto;color:var(--omn-text-muted);font-size:.9em}\n#oam .item>summary {padding:9px 0 9px 6px}\n#oam .item>summary>span {min-width:0;flex:1}\n#oam .item>summary strong {font-weight:600}\n#oam .item>summary small {font-size:.82em;color:var(--omn-text-muted)}\n#oam .body {padding:0 2px 12px 32px}\n#oam .text,#oam .sub {font-size:.9em;margin:0 0 9px}\n#oam .sub {color:var(--omn-text-muted)}\n#oam .block {margin:12px 0 0}\n#oam .block .state {margin:0 0 6px}\n#oam .good {color:var(--omn-success)}\n#oam .warn {color:var(--omn-accent)}\n#oam .muted {color:var(--omn-text-faint)}\n#oam .error {color:var(--omn-danger)}\n#oam .notice:not(:empty) {padding:9px 12px;border-left:3px solid var(--omn-accent);background:var(--omn-bg-inset);margin:0 0 12px}\n#oam pre {background:var(--omn-code-bg);color:var(--omn-code-text);font-family:var(--omn-code-font,monospace);white-space:pre-wrap;overflow-wrap:anywhere;max-height:46vh;overflow:auto;padding:10px;font-size:.85em}\n#oam .body>details {margin-top:8px;font-size:.94em}\n#oam .resource {display:flex;flex-wrap:wrap;gap:4px 12px;margin-top:3px}\n#oam .resource .state {font-size:.82em}\n#oam .solo {margin:14px 0}\n#oam .body .actions>* {font-size:.87em}\n#oam input[type=text],#oam input:not([type]){color:var(--omn-text);background:var(--omn-bg-inset);border:1px solid var(--omn-border);padding:8px;max-width:100%;box-sizing:border-box}\n";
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
  const glyphs={
    'Open page':'open_in_new','Open installed page':'open_in_new','Open installed manager':'open_in_new',
    'Open editor':'edit','Add-on Manager':'extension',Check:'fact_check',Share:'share',
    Install:'file_download','Install manager':'file_download',Update:'system_update_alt',
    'Update manager':'system_update_alt',Repair:'build','Repair index':'build',
    'Mark as processed':'done_all',Remove:'delete','Remove Core and loader':'delete'
  };
  function actionIcon(el,label) {
    const glyph=glyphs[label];
    if (!glyph) return el;
    el.title=label;
    el.setAttribute('aria-label',label);
    el.classList.add('icon');
    if (glyph==='delete') el.classList.add('danger');
    el.replaceChildren(icon(glyph));
    return el;
  }
  function button(text,run,cls='') {
    const el = element('button',cls,text);
    el.type='button';
    el.onclick = () => locked(run);
    return actionIcon(el,text);
  }
  function link(text,path,cls='') {
    const el = element('a','btn '+cls,text);
    el.href = '/' + path;
    return actionIcon(el,text);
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
      notice((err.message || String(err)) + ' Press Check to refresh.');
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
    requireOk(m && m.format===3 && typeof m.id==='string' && m.id.length<=63 && /^[a-z][a-z0-9]*(?:-[a-z0-9]+)*$/.test(m.id) &&
      typeof m.filename==='string' && /^[A-Z][a-zA-Z0-9]{0,63}$/.test(m.filename) &&
      typeof m.version==='string' && /^\d{1,8}\.\d{1,8}\.\d{1,8}$/.test(m.version) &&
      typeof m.name==='string' && m.name.trim() && m.name.length<=100,'Check the format (3), add-on ID, filename, version and name.');
    if (manager) requireOk(m.id==='addon-manager' && m.filename==='AddonManager','Invalid manager manifest.');
    requireOk(!m.dependencies || (Array.isArray(m.dependencies) && m.dependencies.length===0),'Check this add-on’s dependencies on its page.');
    const dest = manager ? home : folder + m.filename + '.md';
    const resources = [];
    if (!manager) {
      requireOk(m.resources && typeof m.resources==='object' && !Array.isArray(m.resources),'Missing resource list.');
      for (const [kind,r] of Object.entries(m.resources)) {
        requireOk(/^[a-z][a-z0-9_-]*$/.test(kind) && r && typeof r==='object' && !Array.isArray(r),'Check the resource type and options.');
        requireOk(['js','css'].includes(kind) && Object.keys(r).every(k=>kind==='css' && k==='generated' && r[k]===true),'Unsupported resource.');
        const generated=!!r.generated;
        const desc={kind,generated,file:kind==='css'?files.css:'js/add-ons/'+m.id+'.js'};
        if (kind==='css') Object.assign(desc,markers('OMN-'+m.id.toUpperCase()+'-CSS'));
        if (!generated) {
          const prefix='\x3c!-- OMN-RESOURCE '+kind+' -->\n\n```'+kind+'\n';
          const parts=text.split(prefix);
          requireOk(parts.length===2,'Check the '+kind+' source fence.');
          const stop=parts[1].search(/\n```(?:\n|$)/);
          requireOk(stop>0,'Missing resource source.');
          const source=parts[1].slice(0,stop);
          if (kind==='css') validateBlock(desc,source);
          else requireOk(/\bexport\s+default\b/.test(source),'Missing default export.');
          desc.block=source+(kind==='js'?'\n':'');
        }
        resources.push(desc);
      }
      requireOk(resources.length && m.id!=='addon-manager' && m.id!=='addon-loader','Missing resources or reserved ID.');
      requireOk(typeof m.core==='string' && /^\d{1,8}\.\d{1,8}\.\d{1,8}$/.test(m.core) && compare(version,m.core)>=0,'Requires Add-on Core '+m.core+'. Update Manager.');
    }
    return {path,text,manager,m,dest,resources,done:tags.includes(processed)};
  }
  function markers(marker) {
    return {marker,start:'/* ===='+marker+'-BEGIN==== */',end:'/* ===='+marker+'-END==== */'};
  }
  function validateBlock(r,block) {
    const body=block.slice(r.start.length,-r.end.length);
    requireOk(block.startsWith(r.start+'\n') && block.endsWith('\n'+r.end) && body.trim() && !/[\w-]+-(?:BEGIN|END)\b/.test(body),'Invalid or nested CSS markers.');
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
    if (!old) return {...out,group:'Incoming',state:'New page',op:'Install'};
    const order = compare(item.m.version,old.m.version);
    if (order>0) return {...out,group:'Incoming',state:'Update available',op:'Update'};
    if (order<0) return {...out,group:'Incoming',state:'Older copy'};
    if (canonical(item.text)===canonical(old.text)) return {...out,group:'Incoming',state:'Already installed',op:'Mark as processed',same:true};
    return {...out,group:'Problems',state:'Same version, different content'};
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
    if (!block && i>=0) return {state:'Present',tone:'present',actual:text.slice(i,stop),i,stop};
    if (!block) return i<0 ? {state:'Missing',tone:'muted'} : {state:'Present',tone:'present'};
    if (i<0) return {state:'Missing',tone:'muted',op:'Add'};
    const actual=text.slice(i,stop);
    if (actual!==block) return {state:'Different',tone:'warn',op:'Update',actual,i,stop};
    return {state:'Installed',tone:'good',actual,i,stop};
  }
  const library='js/omn-go-addons.js';
  function infrastructure(manager) {
    function extract(name) {
      const start='\nfunction '+name+'() {';
      const parts=manager.text.split(start);
      requireOk(parts.length===2 && parts[1].includes('\n}\n'),'Incomplete manager source.');
      return start.slice(1)+parts[1].split('\n}\n')[0]+'\n}';
    }
    const loader=markers('OMN-ADDON-LOADER-JS');
    return [
      {kind:'Core',file:library,block:'export default '+extract('makeCore')+'\n'},
      {...loader,kind:'Loader',file:files.js,block:[loader.start,'('+extract('installLoader')+')();',loader.end].join('\n')}
    ];
  }
  async function asset(file,reload=false) {
    const res=await request('/'+file+(reload?'':'?check='+Date.now()),{cache:reload?'reload':'no-store'});
    if (res.status===404 && file!==files.css && file!==files.js) return null;
    requireOk(res.ok && !/text\/html/i.test(res.headers.get('content-type')||''),'Cannot read '+file);
    return new TextDecoder('utf-8',{fatal:true,ignoreBOM:true}).decode(await res.arrayBuffer());
  }
  async function status(r,text) {
    r.before=text===undefined?await asset(r.file):text;
    if (r.marker) {
      r.info=inspect(r,r.before);
      if (r.info.actual && r.same?.(r.info.actual,r.block)) r.info={...r.info,state:'Installed',tone:'good'};
    } else {
      r.info=r.before===null?{state:'Missing',tone:'muted'}:r.before===r.block?{state:'Installed',tone:'good'}:{state:'Different',tone:'warn'};
      r.info.actual=r.before;
    }
    return r;
  }
  async function write(file,expected,next) {
    requireOk(await asset(file)===expected,file+' changed. Check again.');
    if (next===null) {
      requireOk(file===library || /^js\/add-ons\/[a-z][a-z0-9-]*\.js$/.test(file),'Unexpected module path.');
      const name='html/'+file;
      const directory=name.slice(0,name.lastIndexOf('/'));
      requireOk(window.OMN?.deletePrepare && OMN.deleteConfirm && OMN.sha256,'Use OMN-Go v26.12.7 or later on the local device.');
      try {
        const token=await OMN.deletePrepare(name,await OMN.sha256(expected));
        const result=await OMN.deleteConfirm(name,token);
        requireOk(result.moved && result.name===name && result.id,'Unconfirmed move.');
      } catch (e) {
        throw Error(e.message+' Check the file and Trash. In Config, grant temporary local delete permission for '+directory+' before retrying.');
      }
    } else {
      const res=await request('/api/save',{method:'POST',body:new URLSearchParams({name:file,content:next})});
      requireOk(res.ok && (await res.text()).trim()==='Saved','Save failed for '+file);
    }
    requireOk(await asset(file,true)===next,'Check '+file+' and Trash. Cannot verify the saved state.');
    if (file===files.css) {
      const sheet=document.querySelector('link[href*="omn-go-custom.css"]');
      if (sheet) sheet.href='/'+file+'?v='+Date.now();
    }
  }
  function plan(resources,remove,old,repair=false) {
    const changes=[];
    for (const r of resources) {
      const {info,before,block,file}=r;
      requireOk(info.tone!=='error',file+' · '+info.state);
      if (r.generated && !block) continue;
      if (remove ? info.state==='Missing' : info.state==='Installed') continue;
      requireOk(remove || !r.empty,'Choose settings first.');
      const previous=old?.resources.find(v=>v.kind===r.kind)?.block;
      if (info.state==='Different' && !r.generated && info.actual!==previous)
        requireOk(repair && !remove,'Local changes in '+file+'. Back up and review the differences first.');
      let next=remove?null:block;
      if (r.marker) {
        next=info.actual ? before.slice(0,info.i)+(remove?'':block)+before.slice(info.stop)
          : before+(before && !before.endsWith('\n')?'\n':'')+block;
      }
      const action=remove?(r.marker?'Remove block':'Move to Trash'):info.state==='Missing'?'Install':'Replace';
      changes.push({file,before,next,label:action+' · '+file});
    }
    return changes.sort((a,b)=>Number(a.before===null)-Number(b.before===null) || Number(b.next===null)-Number(a.next===null));
  }
  async function commit(changes,finish=async()=>{}) {
    const saved=[];
    try {
      for (const c of changes) {
        await write(c.file,c.before,c.next);
        saved.push(c);
      }
      await finish();
    } catch (e) {
      const warnings=[];
      for (const c of saved.reverse()) {
        try {
          if (c.before===null) warnings.push('Already created '+c.file+'. Retry installation.');
          else await write(c.file,c.next,c.before);
        } catch (_) { warnings.push('Check partial change in '+c.file); }
      }
      throw Error([e.message,...warnings].join(' '));
    }
  }
  async function install(row) {
    const {item,old,same,repair,op}=row;
    const label=item.manager && !repair && !same ? (old?'Update manager':'Install manager') : op;
    const resources=item.manager?infrastructure(item):item.resources;
    if (old?.manager) old.resources=infrastructure(old);
    if (old && !item.manager) requireOk(old.resources.every(r=>resources.some(v=>v.kind===r.kind && v.generated===r.generated)),'Resource types changed. Review the installed page first.');
    const changes=repair||same?[]:plan(await Promise.all(resources.map(r=>status(r))),false,old);
    const question=repair?'Repair the incoming index?':same?'Mark this matching copy as processed?':
      [(old?'Replace v'+old.m.version+' and its local edits with ':'Install ')+'v'+item.m.version+' · '+item.dest,
      ...changes.map(c=>c.label),resources.some(r=>r.generated)?'Configure CSS on the installed page.':'','Install only notes you trust.'].join('\n');
    if (!await confirmAction(label,question,label,!!old)) return;
    requireOk(await readNote(item.path)===item.text && await readNote(item.dest)===(old?.text??null),'The page changed.');
    const idx=await readNote(index), next=indexChange(item,idx);
    if (!repair) {
      if (!same) await commit(changes,async()=>{
        requireOk(await readNote(item.path)===item.text,'The received copy changed.');
        for (const r of resources) if (!r.generated) requireOk((await status(r)).info.state==='Installed','Check '+r.file);
        await saveNote(item,item.dest,old?.text??null,canonical(item.text,'install',item.dest));
      });
      requireOk(canonical(await readNote(item.dest))===canonical(item.text),'Cannot verify the permanent page.');
      try { await saveNote(item,item.path,item.text,canonical(item.text,'tag')); }
      catch (e) { throw Error('Installed. Retry marking the received copy. '+e.message); }
    }
    try { await saveNote(item,index,idx,next); }
    catch (e) { throw Error('Installed. Repair the incoming index. '+e.message); }
    await scan(true,item.dest);
    notice(repair?'Index repaired.':item.m.name+' installed. Open the permanent page. Reload other open notes.');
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
    const [paths,idx,css]=await Promise.all([tagPaths(force),readNote(index),asset(files.css)]);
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
        resources.add(r.kind+':'+r.marker);
        await status(r,r.kind==='css'?css:undefined);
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
    for (const [k,text] of Object.entries({css})) {
      const keys=new Set(Array.from(text.matchAll(/\b(OMN-[A-Z0-9_-]+-(?:CSS|JS))-(?:BEGIN|END)\b/g),m=>m[1]));
      for (const marker of keys) {
        if (!resources.has(k+':'+marker)) rows.push({group:'Problems',name:marker,state:'No matching page',reason:'No Format 3 page owns this block. Check '+files[k]+'.',file:files[k]});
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
        controls(body,item,actions);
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
  let hooks={}, current, admin;
  async function change(item,remove=false,value,repair=false) {
    const resources=item.resources;
    const proposed=[];
    for (const original of resources) {
      const r=await status({...original});
      requireOk(r.before===original.before,r.file+' changed. Check again.');
      if (r.generated && !hooks.generate) continue;
      if (r.generated && !remove) {
        await hooks.generate(r,r.before,false,value);
        requireOk(!r.empty,'Choose settings first.');
        validateBlock(r,r.block);
        await status(r,r.before);
      }
      proposed.push(r);
    }
    const changes=plan(proposed,remove,null,repair);
    if (!changes.length) { notice('No changes needed.'); return; }
    const label=remove?'Remove':repair?'Repair':'Apply';
    const review=changes.map(c=>c.label).join('\n')+(remove?'\nKeep the page and its data.':'')+
      (repair?'\nThis replaces the listed files or blocks, including local edits.':'');
    if (!await confirmAction(item.m.name,review,label,remove||repair)) return;
    requireOk(await readNote(item.path)===item.text,'The installed page changed.');
    await commit(changes);
    await scan(true,item.dest);
    notice('Changes saved. Reload open notes to use the new resources.');
    if (hooks.changed) await hooks.changed();
  }
  function controls(box,item,actions) {
    const managed=item.resources.filter(r=>!r.generated || hooks.generate);
    if (managed.some(r=>r.info.tone==='error')) {
      box.append(element('div','text','Check the marker lines before changing resources.'));
      return;
    }
    const conflict=managed.some(r=>r.info.state==='Different' && !r.generated);
    if (managed.some(r=>r.info.state!=='Installed' && !r.empty) && (!conflict || item.manager)) {
      const label=item.manager?'Repair':managed.some(r=>r.info.state!=='Missing')?'Update':'Install';
      actions.append(button(label,()=>change(item,false,undefined,item.manager),'primary'));
    }
    if (managed.some(r=>r.info.actual) && !conflict) actions.append(button(item.manager?'Remove Core and loader':'Remove',()=>change(item,true)));
    if (conflict && !item.manager) box.append(element('div','text','Local changes. Review the differences and restore the expected source before managing this file.'));
    for (const r of managed) {
      if (r.info.state==='Different') {
        const diff=details('Show differences · '+r.file);
        diff.append(sourceView('Current',r.info.actual),sourceView('Expected',r.block));
        box.append(diff);
      }
    }
  }
  const toolbar=ui('check').parentElement;
  const fixedActions=Array.from(toolbar.children);
  async function scan(force=false,focus='') {
    for (const action of Array.from(toolbar.children)) {
      if (!fixedActions.includes(action)) action.remove();
    }
    notice('Checking…');
    if (!admin && force) current=null;
    const box=ui('body');
    box.textContent='';
    const managerText=await readNote(home);
    if (admin && !permanent) {
      requireOk(received(here),'Receive the manager through Incoming notes.');
      const item=parse(here,await readNote(here),true);
      requireOk(item.m.version===version,'Reload the received manager.');
      const row=classify(item,managerText===null?null:parse(home,managerText,true),await readNote(index));
      if (row.op) toolbar.append(button(row.same||row.repair?row.op:row.old?'Update manager':'Install manager',()=>install(row),'primary'));
      if (row.old) toolbar.append(pageLink('Open installed manager',home));
      box.append(element('div','sub',row.state+' · '+home));
      notice('');
      return;
    }
    requireOk(managerText,'Install Add-on Manager first.');
    const manager=parse(home,managerText,true);
    requireOk(manager.m.version===version,'Open the installed manager and repair Core. Then reload.');
    manager.resources=await Promise.all(infrastructure(manager).map(r=>status(r)));
    const ready=manager.resources.every(r=>r.info.state==='Installed');
    if (admin) {
      ui('share').hidden=false;
      const panel=ui('infra');
      panel.textContent='';
      for (const r of manager.resources) panel.append(badge(r.kind+' v'+(r.kind==='Core'?version:'1.0.0')+' · '+r.info.state,r.info.tone));
      controls(panel,manager,toolbar);
      if (!ready) { notice('Repair the infrastructure to manage add-ons.'); return; }
      dashboard(await discover(force),focus);
    } else {
      requireOk(ready,'Repair Core and loader in Add-on Manager.');
      const item=parse(here,await readNote(here));
      const rows=received(here)?await discover(true):[{item}];
      const row=rows.find(row=>row.item?.path===here);
      requireOk(row && row.item.text===item.text,rows.find(r=>r.name===here)?.reason || 'Check this page in Add-on Manager.');
      box.append(element('strong','',item.m.name+' v'+item.m.version+(row.state?' · '+row.state:'')));
      if (received(here)) {
        if (row.op) toolbar.append(button(row.op,()=>install(row),'primary'));
        if (row.old) toolbar.append(pageLink('Open installed page',item.dest));
      } else {
        requireOk(item.dest===here && !item.done,'Open the installed page.');
        if (force || !current) {
          const paths=await tagPaths(true);
          await Promise.all(paths.filter(p=>p!==here && p.startsWith(folder)).map(async p=>{
            const other=await readNote(p);
            let found;
            try { found=parse(p,other); } catch (_) { return; }
            requireOk(found.m.id!==item.m.id && found.dest.toLowerCase()!==here.toLowerCase(),'Conflicting add-on ID or filename.');
          }));
        }
        for (const r of item.resources) {
          const text=await asset(r.file);
          if (r.generated) {
            requireOk(hooks.generate,'Missing CSS generator.');
            await hooks.generate(r,text,!current || force);
          }
          await status(r,text);
          box.append(badge(r.kind.toUpperCase()+' '+(r.empty && r.info.actual?'Check settings':r.info.state),r.info.tone));
        }
        controls(box,item,toolbar);
        current=item;
        ui('share').hidden=false;
      }
    }
    notice('');
  }
  async function mount(options={}) {
    admin=here===home || !!ui('infra');
    hooks=options;
    if (!admin) {
      for (const action of fixedActions) {
        if (action.tagName==='A') action.classList.add('btn');
        actionIcon(action,action.textContent.trim());
      }
    }
    root.prepend(element('style','',styles));
    ui('check').onclick=()=>locked(()=>scan(true));
    ui('share').onclick=()=>window.omnGoSendNote(here);
    window.addEventListener('pageshow',e=>{ if (e.persisted) locked(()=>scan(true)); });
    await locked(()=>scan(true));
    return {
      refresh:()=>locked(()=>scan()),
      apply:value=>locked(()=>{
        requireOk(current,'Install the page and open the installed copy first.');
        return change(current,value===null,value);
      })
    };
  }
  return {mount};
}
makeCore().mount();
</script>
