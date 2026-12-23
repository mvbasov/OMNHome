Title: Hercules Mono Generator v2
Category: Notes
Tags: Colour, Theme, OMN-Go

<!-- DESCRIPTION:
v2
Choose one hue for both light and dark OMN-Go palettes. Preview them side by side, check text contrast and export the scheme as JSON. The starting hue is amber (36°).
-->

<style>
.hm35{--paper:#fbfcfc;--ink:#172d3c;--sub:#4f6876;--rim:#cfdde0;--mut:#e9eff0;--ac:#00695d;--on:#fff;--f:14px;--sp:10px;--btn:40px;position:relative;box-sizing:border-box;isolation:isolate;margin:auto;width:100%;max-width:1020px;background:var(--paper);color:var(--ink);padding:var(--sp);font:var(--f)/1.25 system-ui,sans-serif;letter-spacing:normal;font-variant-numeric:tabular-nums;display:flex;flex-direction:column;gap:var(--sp);-webkit-tap-highlight-color:transparent;-webkit-text-size-adjust:100%}
.hm35 *{box-sizing:border-box;min-width:0;min-height:0}
.hm35 [hidden]{display:none!important}
.hm35 .line{display:flex;align-items:center;justify-content:space-between;gap:.42em}
.hm35 .title{font-size:1.4em;letter-spacing:-.04em;font-weight:750}
.hm35 button,.hm35 input,.hm35 textarea{appearance:none;-webkit-appearance:none;box-shadow:none;border:1px solid var(--rim);border-radius:.55em;background:var(--paper);margin:0;color:var(--ink);padding:0 .7em;line-height:1;letter-spacing:normal;font:600 1em system-ui,sans-serif;text-transform:none;height:var(--btn)}
.hm35 button{cursor:pointer;touch-action:manipulation;white-space:nowrap;display:inline-flex;align-items:center;justify-content:center}
.hm35 button:hover{border-color:var(--ac)}
.hm35 button:active{opacity:.7}
.hm35 button.mainkey{background:var(--ac);color:var(--on);border-color:transparent}
.hm35 .tools{display:flex;gap:.45em}
.hm35 .tools button{font-size:.9em}
.hm35 .work{display:grid;flex:1;gap:var(--sp);grid-template-rows:auto 1fr}
.hm35 .setting{display:flex;flex-direction:column;align-items:stretch;justify-content:center;gap:1.04em;padding:0 4px 5px}
.hm35:not(.wide) .pick{gap:.76em}
.hm35 .pick{display:grid;gap:1em;text-align:center}
.hm35 .cap{color:var(--sub);font-weight:650;font-size:.89em}
.hm35 .deg{flex:1;display:flex;align-items:center;justify-content:center;font-weight:700;font-size:1.5em}
.hm35 input.num{width:2.25em;font:inherit;padding:0;border:none;text-align:center;appearance:textfield;-moz-appearance:textfield;background:var(--mut);border-radius:.3em}
.hm35 .num::-webkit-inner-spin-button,.hm35 .num::-webkit-outer-spin-button{appearance:none}
.hm35 .step button{flex:1;max-width:3em;padding:0;font-size:1.18em}
.hm35 input.spectrum{display:block;width:100%;height:1em;border:none;cursor:pointer;touch-action:none;padding:0;background:linear-gradient(90deg,#f00,#ff0,#0f0,#0ff,#00f,#f0f,#f00)}
.hm35 .spectrum::-webkit-slider-thumb{appearance:none;width:1.55em;height:1.55em;border-radius:50%;background:var(--chosen);border:3px solid white;box-shadow:0 0 0 1.5px #16293b}
.hm35 .spectrum::-moz-range-thumb{border-radius:50%;background:var(--chosen);border:3px solid white;box-shadow:0 0 0 1.5px #16293b}
.hm35 .strip{display:flex;overflow:hidden;height:1.65em;border-radius:.38em}
.hm35 .strip span{flex:1}
.hm35 .jump{display:grid;grid-template-columns:repeat(6,1fr);gap:.4em}.hm35 .jump button{height:2.14em;background:var(--swatch);color:var(--colour);font-size:.84em;border:0;padding:0;font-weight:700}.hm35 .jump button[aria-pressed=true]{outline:2px solid var(--ink);outline-offset:1px}.hm35 .preview{display:grid;grid-template-rows:auto 1fr auto;gap:var(--sp)}
.hm35 .tabs{display:flex;gap:.2em;background:var(--mut);border-radius:.65em;padding:3px}
.hm35 .tabs button{flex:1;height:calc(var(--btn) - 6px);padding:0 .25em;font-size:.92em;border:0;color:var(--sub);background:none}
.hm35 .tabs button[aria-pressed=true]{background:var(--paper);color:var(--ac);box-shadow:0 1px 3px #172d3c20}
.hm35 .pair{display:grid;grid-template-columns:1fr 1fr;gap:.42em}
.hm35 .sample{display:flex;flex-direction:column;background:var(--bg);color:var(--text);overflow:hidden;border-radius:.7em;font:1em/1.35 ui-monospace,monospace}
.hm35 .band{background:var(--bg-band);color:var(--text-strong);font-weight:700;display:flex;align-items:center;justify-content:space-between;padding:.58em .7em;gap:.15em}
.hm35 .icons{display:flex;gap:.25em}
.hm35 .icons i{display:grid;place-items:center;width:1.75em;height:1.6em;background:var(--info);color:var(--on-accent);border-radius:4px;font-style:normal}
.hm35 .icons i+i{background:var(--secondary)}
.hm35 .icons svg{width:1.1em;height:1.1em;fill:none;stroke:currentColor;stroke-width:1.9;stroke-linecap:round;stroke-linejoin:round}
.hm35 .inside{display:flex;flex-direction:column;justify-content:space-evenly;gap:.32em;flex:1;padding:.45em .65em}
.hm35 .sample .hd{font-size:1.05em;font-weight:bold;color:var(--text-strong)}
.hm35 .sample .smalltxt{color:var(--text-muted);font-size:.88em}
.hm35 .tag{display:inline-block;font-size:.8em;border-radius:5px;padding:.25em .44em;background:var(--tag-selected);color:var(--bg-surface)}
.hm35 .chip{background:var(--tag-bg);border:1px solid var(--tag-border);color:var(--text)}
.hm35 .hit{background:var(--search-hit-bg);color:var(--search-hit-text)}
.hm35 .tile{border-radius:.36em;padding:.48em;text-align:center;background:var(--start-notes-bg);color:var(--start-btn-text);font-weight:bold}
.hm35 .code{background:var(--code-bg);color:var(--code-text);padding:.6em;font-size:.92em;line-height:1.65;border-radius:.35em}
.hm35 .label{font-size:.81em;background:var(--bg-band);color:var(--text-faint);padding:.45em .85em}
.hm35 .level{font-size:.85em;color:var(--sub)}
.hm35 .level button{height:2em;font-size:1em}
.hm35 .out{display:grid;gap:.5em;border-top:1px solid var(--rim);padding-top:var(--sp)}
.hm35 .name{font:700 1em/1.2 ui-monospace,monospace;text-align:center;overflow-wrap:anywhere}
.hm35 .export{display:flex;gap:.5em}
.hm35 .export button{flex:1;padding:0 .35em}
.hm35 .export .mainkey{flex:1.4}
.hm35 .pane{position:absolute;z-index:3;inset:0;overflow:auto;overscroll-behavior:contain;color:var(--ink);padding:1em;background:var(--paper);line-height:1.5;border-radius:.5em}
.hm35 .pane .line{position:sticky;top:-1em;background:var(--paper);padding:.45em 0;z-index:1}
.hm35 .para{margin:.9em 0}
.hm35 textarea{width:100%;height:50%;font:13px/1.45 monospace;padding:.5em;resize:vertical}
.hm35 .rows{font: .9em/1.4 monospace}
.hm35 .rows>div{display:grid;grid-template-columns:1.45fr 1fr 1fr;gap:.3em;align-items:center;border-bottom:1px solid var(--rim);padding:.4em 0;overflow-wrap:anywhere}
.hm35 .rows span{display:flex;gap:.3em;align-items:center}
.hm35 .rows i{height:1.4em;width:1.4em;flex:none;border-radius:4px;outline:1px solid var(--rim)}
.hm35 .toast{position:absolute;left:50%;bottom:calc(var(--btn) + 1.5em);transform:translateX(-50%);width:max-content;max-width:96%;background:var(--ink);color:var(--paper);padding:.65em 1em;border-radius:.5em;z-index:5;pointer-events:none;text-align:center}
.hm35.wide .work{grid-template-columns:1fr 1.42fr;grid-template-rows:1fr}
.hm35.wide .setting{padding:0 1em .8em}
.hm35.wide .out{grid-template-columns:1fr 1fr;align-items:center}
.hm35.compact .setting{gap:.64em;padding-bottom:.25em}
.hm35.compact .pick{gap:.63em}
.hm35.compact .jump button{height:2.35em}
.hm35.short .setting{gap:.48em}
.hm35.short .jump button{height:2.05em}
.hm35.short .pick{gap:.47em}
.hm35.compact .strip{height:1.05em}
.hm35.compact .inside{padding:.2em .55em;gap:.18em}
.hm35.compact .band,.hm35.compact .label{padding:.25em .55em}
.hm35.compact .code{line-height:1.25;padding:.32em}
.hm35.compact .tile{padding:.26em}
.hm35.compact .level{font-size:.82em}
.hm35.compact .out{gap:.3em;padding-top:.38em}
.hm35.wide.compact .pick{display:grid;grid-template-columns:1fr;gap:.5em}
.hm35.wide.compact .setting{padding-bottom:.4em}
.hm35.night{--paper:#11212a;--ink:#ecf4f6;--mut:#213844;--rim:#405864;--sub:#bcd0d8;--ac:#83ddc5;--on:#102c24;color-scheme:dark}
</style>
<div class="hm35">
<div class="line"><div class="title">Hercules Mono</div><div class="tools"><button class="reset" type="button">Amber 36°</button><button type="button" class="help" aria-label="How to use">?</button></div></div>
<div class="work">
<div class="setting">
<div class="pick">
<div class="cap">Base hue · HSL</div>
<div class="line step"><button type="button" class="minus" aria-label="Decrease hue">−</button><div class="deg"><input class="num" type="number" inputmode="numeric" min="0" max="359" step="1" value="36" aria-label="Hue in degrees">°</div><button type="button" class="plus" aria-label="Increase hue">+</button></div>
<input class="spectrum" type="range" min="0" max="359" step="1" value="36" aria-label="Hue spectrum">
<div class="strip" aria-label="Theme tones"></div>
</div>
<div class="jump" aria-label="Hue presets"></div>
</div>
<div class="preview">
<div class="tabs" role="group" aria-label="Preview page"><button type="button">Note</button><button type="button">Start</button><button type="button">Code</button><button type="button">Dialog</button></div>
<div class="pair"></div>
<div class="line level"><span class="score"></span><button type="button" class="inspect">89 colours</button></div>
</div>
</div>
<div class="out"><div class="name"></div><div class="export"><button type="button" class="mainkey copy">Copy JSON</button><button type="button" class="show">View JSON</button><button type="button" class="save">Download</button></div></div>
<div class="pane" hidden><div class="line"><b class="caption"></b><button type="button" class="close">Close</button></div><div class="body"></div></div>
<div class="toast" role="status" hidden></div>
</div>
<script>
(()=>{
'use strict';
const root=document.currentScript.previousElementSibling,q=s=>root.querySelector(s);
const ref={"name":"Hercules Mono Amber (H 35\u00b0)","font":{"main":"ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, 'Courier New', monospace","mainSize":"14px","code":"Consolas, 'Courier New', monospace","codeSize":"16px"},"light":{"bg":"#dcc8ac","bg-surface":"#ead6ba","bg-band":"#ceba9e","bg-inset":"#d5c1a5","bg-metadata":"#d0bca0","bg-toc":"#e3cfb3","bg-hover":"#d0b794","text":"#2c2214","text-strong":"#1e1406","text-heading":"#3a260a","text-muted":"#493a25","text-faint":"#23190b","text-dim":"#554631","border":"#725e42","border-soft":"#b7a387","border-card":"#a99579","border-strong":"#624e32","border-title":"#8d795d","accent":"#6c3f00","accent-hover":"#482a00","link":"#603800","link-visited":"#4c3d28","link-hover":"#331f03","success":"#503208","success-hover":"#3e2502","danger":"#1b1103","info":"#613e0d","secondary":"#493f31","file-app":"#6c3f00","file-alert":"#1b1103","file-keep":"#3e2a0e","file-derived":"#4e3a1e","file-plain":"#53442f","start-notes-bg":"#6c3f00","start-bookmarks-bg":"#503714","start-btn-text":"#fcedd8","tag-bg":"#cbb79b","tag-border":"#685438","tag-selected":"#583504","table-border":"#746044","table-th-bg":"#d0b794","table-th-text":"#1e1406","table-row-odd":"#dbc7ab","table-row-even":"#ebd7bb","table-text":"#2c2214","search-hit-bg":"#faa52e","search-hit-text":"#100b04","overlay-bg":"#0f0a039c","shadow":"#0f0a0321","shadow-soft":"#0f0a0311","shadow-strong":"#0f0a033c","code-bg":"#cbb79b","code-text":"#241a0c","code-comment":"#52432e","code-punctuation":"#483418","code-string":"#603800","code-variable":"#2d2315","code-literal":"#563302","code-built-in":"#4d2f05","code-meta":"#4d391d","code-meta-string":"#603800","code-tag-name":"#4a2c02","code-tag-attr":"#3e2a0e","on-accent":"#fcedd8","files-source-bg":"#4c3d28","state-ok":"#4f3b1f","state-warn":"#784600","state-info":"#52340a","state-off":"#6c6254","state-error":"#0e0902","state-alert":"#1a1002","console-bg":"#cfbb9f","console-text":"#251b0d","console-line":"#3a2b16","console-warn":"#6c3f00","console-error":"#190f01","console-border":"#5b472b","console-head-bg":"#d1b895","console-head-text":"#19140d","console-clear":"#4e3a1e","console-button":"#603800","console-shadow":"#0f0a037e","bookmark-special-bg":"#dab786","bookmarks-bg":"#dcc8ac","mark-yellow":"#f7a737","mark-aqua":"#eed0a6","mark-red":"#1c1204","mark-green":"#5c3908","mark-ink":"#0e0902"},"dark":{"bg":"#1d1811","bg-surface":"#231e17","bg-band":"#29241d","bg-inset":"#2c2214","bg-metadata":"#312719","bg-toc":"#1f1a13","bg-hover":"#392f21","text":"#eed0a6","text-strong":"#fae6ca","text-heading":"#fed69e","text-muted":"#e1be8d","text-faint":"#d3b58b","text-dim":"#b7996f","border":"#8f7653","border-soft":"#413729","border-card":"#53442f","border-strong":"#a98b61","border-title":"#6e5a3e","accent":"#e19b39","accent-hover":"#fab452","link":"#e9ad59","link-visited":"#bd9a69","link-hover":"#fdc679","success":"#f6bf72","success-hover":"#facd8e","danger":"#feeace","info":"#e6c392","secondary":"#bba27f","file-app":"#e19b39","file-alert":"#feeace","file-keep":"#f6bf72","file-derived":"#e7ba7b","file-plain":"#b7996f","start-notes-bg":"#e19b39","start-bookmarks-bg":"#e6c392","start-btn-text":"#16110a","tag-bg":"#33291b","tag-border":"#9a815e","tag-selected":"#da993e","table-border":"#93754b","table-th-bg":"#362c1e","table-th-text":"#fce8cc","table-row-odd":"#231e17","table-row-even":"#1d1811","table-text":"#eed0a6","search-hit-bg":"#f8a32c","search-hit-text":"#100b04","overlay-bg":"#0d0801b6","shadow":"#0d080150","shadow-soft":"#0d080133","shadow-strong":"#0d080176","code-bg":"#16110a","code-text":"#fadcb2","code-comment":"#c6a372","code-punctuation":"#ebbe7f","code-string":"#f4a940","code-variable":"#fae1be","code-literal":"#f9c275","code-built-in":"#fab452","code-meta":"#f3cb93","code-meta-string":"#f7b65b","code-tag-name":"#f8ad44","code-tag-attr":"#ebb973","on-accent":"#16110a","files-source-bg":"#bba27f","state-ok":"#e7a13f","state-warn":"#f3bc6f","state-info":"#cdaa79","state-off":"#7f705b","state-error":"#fff5e7","state-alert":"#f6e7d2","console-bg":"#151009","console-text":"#f1a63d","console-line":"#f1c991","console-warn":"#fcc06c","console-error":"#feeace","console-border":"#9d7f55","console-head-bg":"#2d2315","console-head-text":"#fad29a","console-clear":"#b4966c","console-button":"#ec9c2c","console-shadow":"#0d0801a1","bookmark-special-bg":"#382e20","bookmarks-bg":"#1d1811","mark-yellow":"#f6a636","mark-aqua":"#d7b98f","mark-red":"#feeace","mark-green":"#de9d42","mark-ink":"#0e0902"}};
const pairs=[["text", "bg"], ["text", "bg-surface"], ["text-strong", "bg"], ["text-heading", "bg-surface"], ["text-muted", "bg-surface"], ["text-faint", "bg"], ["text-dim", "bg-band"], ["text", "bg-inset"], ["text", "bg-band"], ["text", "bg-metadata"], ["text", "bg-toc"], ["accent", "bg-surface"], ["link", "bg"], ["link-visited", "bg"], ["link-hover", "bg"], ["link", "bg-surface"], ["on-accent", "accent"], ["on-accent", "success"], ["on-accent", "success-hover"], ["on-accent", "danger"], ["on-accent", "info"], ["on-accent", "secondary"], ["text", "tag-bg"], ["text-strong", "bg-band"], ["accent-hover", "bg-hover"], ["table-th-text", "table-th-bg"], ["table-text", "table-row-odd"], ["table-text", "table-row-even"], ["search-hit-text", "search-hit-bg"], ["start-btn-text", "start-notes-bg"], ["start-btn-text", "start-bookmarks-bg"], ["on-accent", "files-source-bg"], ["file-app", "bg-surface"], ["file-alert", "bg-surface"], ["file-keep", "bg-surface"], ["file-derived", "bg-surface"], ["file-plain", "bg-surface"], ["code-text", "code-bg"], ["code-comment", "code-bg"], ["code-string", "code-bg"], ["code-variable", "code-bg"], ["code-literal", "code-bg"], ["code-built-in", "code-bg"], ["code-meta", "code-bg"], ["code-meta-string", "code-bg"], ["code-tag-name", "code-bg"], ["code-tag-attr", "code-bg"], ["console-text", "console-bg"], ["console-line", "console-bg"], ["console-warn", "console-bg"], ["console-error", "console-bg"], ["mark-ink", "mark-yellow"], ["mark-ink", "mark-aqua"]];
const wrap=h=>(Math.round(h)%360+360)%360;
const lin=v=>v<=.04045?v/12.92:Math.pow((v+.055)/1.055,2.4);
const lum=([r,g,b])=>.2126*lin(r)+.7152*lin(g)+.0722*lin(b);
function rgb(h,s,l){
 const a=s*Math.min(l,1-l);
 return [0,8,4].map(n=>{let k=(n+h/30)%12;return l-a*Math.max(-1,Math.min(k-3,9-k,1))})
}
const parse=c=>c.slice(1,7).match(/../g).map(v=>parseInt(v,16)/255);
const specs=new Map();
for(const c of new Set([...Object.values(ref.light),...Object.values(ref.dark)])){
 const [r,g,b]=parse(c),l=(r+b)/2;
 specs.set(c,{s:(r-b)/(2*Math.min(l,1-l)),target:lum([r,g,b]),a:c.length===9?parseInt(c.slice(-2),16)/255:1})
}
const fix=x=>+x.toFixed(5);
function generate(h){
 const lut=new Map(),scheme={name:h===35?ref.name:'Hercules Mono (H '+h+'°)',font:ref.font,light:{},dark:{}},values={light:{},dark:{}};
 for(const [c,{s,target,a}] of specs){
  let lo=0,hi=1;
  for(let i=0;i<21;i++){
   const l=(hi+lo)/2;
   if(lum(rgb(h,s,l))<target)lo=l;else hi=l
  }
  const sat=fix(s*100),light=fix((hi+lo)*50);
  const value=h===35?c:(a===1?'hsl(':'hsla(')+h+', '+sat+'%, '+light+'%'+(a===1?'':', '+fix(a))+')';
  const channels=(h===35?parse(c):rgb(h,sat/100,light/100)).map(v=>Math.round(v*255));
  lut.set(c,{value,y:lum(channels.map(v=>v/255))+.05,hex:'#'+channels.map(x=>x.toString(16).padStart(2,'0')).join('')+c.slice(7)})
 }
 for(const mode of ['light','dark'])for(const [key,c] of Object.entries(ref[mode])){
  let v=lut.get(c);scheme[mode][key]=v.value;values[mode][key]=v
 }
 return {scheme,values}
}
const num=q('.num'),bar=q('.spectrum');
const defaultHue=Number(num.defaultValue);
let hue=defaultHue,theme,values,view=0,timer,back;
for(let k=0;k<360;k+=30){
 let btn=document.createElement('button');btn.type='button';btn.textContent=k+'°';btn.style.setProperty('--swatch','hsl('+k+',76%,77%)');btn.style.setProperty('--colour','hsl('+k+',80%,15%)');btn.onclick=()=>change(k);q('.jump').append(btn)
}
const tabs=[...root.querySelectorAll('.tabs button')],modes=['light','dark'];
const views=[
 '<div class="hd">Display notes</div><div><span class="tag chip">Lab</span> <span class="tag">Test</span></div><div>Find the <span class="hit">hue</span>.</div><div style="color:var(--link);text-decoration:underline">Open manual</div><div class="smalltxt">Edited today</div>',
 '<div class="hd">Welcome</div><div class="tile">Quick Notes</div><div class="tile" style="background:var(--start-bookmarks-bg)">Bookmarks</div><div class="tile" style="background:var(--files-source-bg)">Source</div>',
 '<div class="hd">Script</div><div class="code"><span style="color:var(--code-comment)">// Display</span><br><span style="color:var(--code-built-in)">const</span> h = <span class="hnum" style="color:var(--code-literal)"></span>;<br>log(<span style="color:var(--code-string)">"Hue"</span>);</div><div class="smalltxt">Output saved</div>',
 '<div class="hd">Delete note?</div><div style="color:var(--danger)">Cannot undo.</div><div class="tile" style="background:var(--bg-inset);color:var(--text);border:1px solid var(--border)">Cancel</div><div class="tile" style="background:var(--danger);color:var(--on-accent)">Delete</div>'
];
const icons='<div class="icons" aria-hidden="true"><i><svg viewBox="0 0 24 24"><path d="M5 3h10l4 4v14H5z M14 3v6h5 M9 15h6 M12 12v6"/></svg></i><i><svg viewBox="0 0 24 24"><path d="M20 10a8 8 0 1 0 0 5 M20 4v6h-6"/></svg></i></div>';
const previews=modes.map(m=>{
 const node=document.createElement('div');node.className='sample';
 node.innerHTML='<div class="band">'+(m==='light'?'Light':'Dark')+icons+'</div><div class="inside"></div><div class="label"></div>';q('.pair').append(node);return node
});
function select(i){
 view=i;tabs.forEach((b,n)=>b.setAttribute('aria-pressed',n===i));
 for(let p of previews){p.querySelector('.inside').innerHTML=views[i];let e=p.querySelector('.hnum');if(e)e.textContent=hue}
}
tabs.forEach((b,i)=>b.onclick=()=>select(i));
function ratio(m,k,b){let x=values[m][k].y,y=values[m][b].y;return Math.max(x,y)/Math.min(x,y)}
function change(n,editing=false){
 hue=wrap(n);if(!editing)num.value=hue;bar.value=hue;
 const output=generate(hue);theme=output.scheme;values=output.values;
 q('.name').textContent=theme.name;
 [...q('.jump').children].forEach((btn,i)=>btn.setAttribute('aria-pressed',i*30===hue));
 root.style.setProperty('--chosen','hsl('+hue+',100%,50%)');
 q('.strip').innerHTML=['bg','bg-band','text-muted','info','accent','success','text','danger'].map(k=>'<span style="background:'+theme.dark[k]+'"></span>').join('');
 let min=Infinity;
 modes.forEach((m,i)=>{
  const p=previews[i];
  for(let [k,v] of Object.entries(theme[m]))p.style.setProperty('--'+k,v);
  p.querySelector('.label').textContent='Text '+ratio(m,'text','bg').toFixed(2)+':1';
  if(view===2)p.querySelector('.hnum').textContent=hue;
  for(let [a,b] of pairs)min=Math.min(min,ratio(m,a,b))
 });
 q('.score').textContent='Lowest contrast '+min.toFixed(2)+':1';
}
q('.minus').onclick=()=>change(hue-1);q('.plus').onclick=()=>change(hue+1);
q('.reset').onclick=()=>{change(defaultHue);select(0)};
bar.oninput=()=>change(+bar.value);
num.onfocus=()=>num.select();
num.oninput=()=>{if(num.value!==''&&Number.isFinite(+num.value))change(+num.value,true)};
num.onblur=()=>num.value=hue;num.onkeydown=e=>{if(e.key==='Enter')num.blur()};
function toast(s){let node=q('.toast');node.textContent=s;node.hidden=false;clearTimeout(timer);timer=setTimeout(()=>node.hidden=true,2400)}
function open(title,html){
 back=document.activeElement;q('.body').innerHTML=html;q('.caption').textContent=title;q('.pane').hidden=false;
 q('.pane').scrollTop=0;q('.close').focus({preventScroll:true})
}
function close(){q('.pane').hidden=true;if(back)back.focus({preventScroll:true})}
q('.close').onclick=close;root.addEventListener('keydown',e=>{if(e.key==='Escape'&&!q('.pane').hidden)close()});
const instructions='<div class="para"><b>Import into OMN-Go</b></div><div class="para">Copy JSON. Open Color schemes → Import schemes. Paste the JSON, press Import the pasted JSON and confirm. Press Apply on the scheme. Importing a scheme with the same name replaces the saved copy.</div>';
q('.help').onclick=()=>open('How to use','<div class="para">Drag the rainbow slider, enter a hue or tap one of the 12 presets. Use − and + to move one degree. The strip shows eight colours from the dark theme. Tap Amber 36° to reset.</div><div class="para">The same hue applies to all 89 settings in both modes. Each setting keeps its original saturation. The generator adjusts lightness to keep its brightness close to the amber original. At 35° it restores the original colours, fonts and name.</div><div class="para">The four tabs illustrate the same controls in both modes. The ratio below each example compares main text and paper. Lowest contrast covers the 53 text pairs per mode in Color schemes.</div>'+instructions+'<div class="para">Download saves a JSON file in supported browsers. On Android use Copy JSON or View JSON. This page never changes your active scheme.</div>');
function json(){return JSON.stringify({schemes:[theme]},null,2)}
function showJSON(){
 open('Theme JSON','<textarea readonly spellcheck="false" aria-label="Theme JSON"></textarea><div class="line"><button class="all" type="button">Select all</button><button type="button" class="again mainkey">Copy JSON</button></div>'+instructions);
 let ta=q('textarea');ta.value=json();q('.all').onclick=()=>{ta.focus();ta.select()};q('.again').onclick=copy
}
async function copy(){
 const s=json(),copiedHue=hue;
 try{await navigator.clipboard.writeText(s);toast('Copied · H '+copiedHue+'°');return}catch{}
 if(q('.pane').hidden)showJSON();
 let ta=q('textarea');ta.value=s;ta.focus();ta.select();let ok=false;
 try{ok=document.execCommand('copy')}catch{}
 toast(ok?'JSON copied':'Text selected. Use Copy.')
}
q('.copy').onclick=copy;q('.show').onclick=showJSON;
q('.save').onclick=()=>{
 try{
  const url=URL.createObjectURL(new Blob([json()],{type:'application/json'})),a=document.createElement('a');
  a.setAttribute('href',url);a.download='hercules-mono-'+hue+'.json';root.append(a);a.click();a.remove();setTimeout(()=>URL.revokeObjectURL(url),30000)
 }catch{showJSON()}
};
q('.inspect').onclick=()=>{
 open('89 colours · H '+hue+'°','<div class="para">Approximate screen HEX values. The exported HSL keeps your selected hue before RGB rounding. Eight digits include opacity.</div><div class="rows"><div><b>Setting</b><b>Light</b><b>Dark</b></div>'+Object.keys(theme.light).map(k=>'<div><span>'+k+'</span>'+modes.map(m=>'<span><i style="background:'+theme[m][k]+'"></i>'+values[m][k].hex+'</span>').join('')+'</div>').join('')+'</div>')
};
const dark=matchMedia('(prefers-color-scheme:dark)');
function layout(){
 const docMode=document.documentElement.getAttribute('data-theme');
 root.classList.toggle('night',docMode==='dark'||(docMode!=='light'&&dark.matches));
 const w=root.clientWidth,host=root.closest('#omn-preview');
 let room=host&&host.clientHeight&&getComputedStyle(host).overflowY==='auto'?host.clientHeight-24:innerHeight-Math.max(0,root.getBoundingClientRect().top+scrollY)-12;
 const wide=w>=655||w>=460&&room<w*.74;
 let h=Math.max(wide?222:382,Math.min(room,wide?650:870));
 let f=Math.max(10,Math.min(16,w/(wide?47:24),h/(wide?27:41)));
 root.classList.toggle('wide',wide);root.classList.toggle('short',h<(wide?300:490));root.classList.toggle('compact',h<(wide?470:615));
 root.style.height=h+'px';root.style.setProperty('--f',f+'px');
 root.style.setProperty('--sp',Math.max(4,Math.min(14,(h-(wide?250:330))/35))+'px');
 root.style.setProperty('--btn',Math.min(44,Math.max(25,h/(wide?12:17)))+'px');
}
let frame;
function schedule(){if(frame)return;frame=requestAnimationFrame(()=>{frame=0;if(root.isConnected)layout()})}
window.addEventListener('resize',schedule);dark.addListener(schedule);
if(window.ResizeObserver){const obs=new ResizeObserver(schedule);obs.observe(root);const host=root.closest('#omn-preview');if(host)obs.observe(host)}
select(0);change(defaultHue);layout();schedule();
})();
</script>
