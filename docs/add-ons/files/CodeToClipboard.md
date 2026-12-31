Title: Code to clipboard
Category: Tools
Tags: OMN-Addon, Clipboard
FileName: Tools/OMN-Go/add-ons/CodeToClipboard

<!--- DESCRIPTION:
v3.0.0
Copy a code block to the clipboard.
--->

<!-- OMN-ADDON
{
  "format": 3,
  "id": "code-to-clipboard",
  "name": "Code to clipboard",
  "version": "3.0.0",
  "filename": "CodeToClipboard",
  "description": "Copy a code block to the clipboard.",
  "resources": {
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
<div onclick="omnAddon('code-to-clipboard',this)">
<pre><code>echo "test"</code></pre>
</div><input placeholder="Paste here" aria-label="Paste here">
</details>
<details><summary>Usage</summary>
<pre><code id="oa-example">&lt;div onclick="omnAddon('code-to-clipboard',this)"&gt;
&lt;pre&gt;&lt;code&gt;echo "test"&lt;/code&gt;&lt;/pre&gt;
&lt;/div&gt;</code></pre>
<button data-do="example">Copy example</button>
</details>
<details><summary>Changelog</summary>
<div><b>3.0.0</b> · Load the clipboard module with omnAddon on the first click.</div>
<div><b>2.0.0</b> · Format 2 derives the block names from the add-on ID and resource type.</div>
<div><b>1.2.0</b> · The internal editor selects the block for updates and removal. For installation, it puts the cursor at the end of the file.</div>
<div><b>1.1.0</b> · Use the OMN-Go clipboard function. The test now looks like a code block in a note.</div>
<div><b>1.0.0</b> · Copy the first code block inside the selected element. If there is no code block, copy the text of the element.</div>
</details>
</div>

<details><summary>JS source</summary>

<!-- OMN-RESOURCE js -->

```js
export default async function copy(el) {
  try {
    await window.omnGoCopyText((el.querySelector('code') || el).textContent);
    window.omnNotice('Copied');
    return true;
  } catch (error) {
    window.omnNotice('Failed to copy: '+error.message);
    return false;
  }
}
```

</details>


<script type="module">
const root=document.getElementById('oam');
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
