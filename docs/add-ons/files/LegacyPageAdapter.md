Title: Legacy page adapter
Category: Tools
Tags: OMN-Addon, CSS, Theme
FileName: Tools/OMN-Go/add-ons/LegacyPageAdapter

<!--- DESCRIPTION:
v26.12.3
Restore colors and styles in older notes. Select the old CSS names that your notes use.
--->

<!-- OMN-ADDON
{
  "format": 3,
  "id": "legacy-adapter",
  "name": "Legacy page adapter",
  "version": "26.12.3",
  "filename": "LegacyPageAdapter",
  "description": "Restore colors and styles in older notes. Select the old CSS names that your notes use.",
  "resources": {
    "css": {
      "generated": true
    }
  },
  "core": "3.0.0"
}
-->

<div id="oam">
<div class="actions"><button type="button" id="oam-check">Check</button><button type="button" id="oam-share" hidden>Share</button><a href="/Tools/OMN-Go/AddonManager.html">Add-on Manager</a></div>
<div class="notice" role="status" id="oam-notice">Install or repair Add-on Manager first.</div>
<div id="oam-body"></div>
<fieldset id="oa-settings"><legend>CSS groups</legend>
<label><input type="checkbox" id="oa-tokens" checked>Variables</label>
<label><input type="checkbox" id="oa-classes" checked>Classes</label>
</fieldset>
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
<details><summary>Generated CSS</summary><pre id="oa-generated"></pre></details>
<details><summary>Changelog</summary>
<div><b>26.12.3</b> · Use Add-on Core to compare and apply the generated CSS.</div>
<div><b>26.12.2</b> · Format 2 derives the block names from the add-on ID and resource type.</div>
<div><b>26.12.1</b> · This page now works as an OMN-Go add-on. The generated CSS uses standard add-on markers.</div>
</details>
</div>

<script type="module">
const root=document.getElementById('oam');
const get=id=>document.getElementById('oa-'+id);
const request=url=>fetch(url,{cache:'no-store'});
function requireOk(ok,reason) { if (!ok) throw Error(reason); }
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

(async()=>{
try {
  const mod=await import('/js/omn-go-addons.js?v='+Date.now());
  const api=await mod.default().mount({generate,changed:testAdapter});
  get('settings').onchange=api.refresh;
  get('test').ontoggle=testAdapter;
  document.querySelector('link[href*="omn-go-custom.css"]')?.addEventListener('load',testAdapter);
  testAdapter();
} catch (error) { console.warn(error); }
})();
</script>
