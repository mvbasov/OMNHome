# Create an OMN-Go page

Build one UTF-8 Markdown file that opens as a note. Keep the page usable offline. Put the styles, controls and behavior for this page in the same file. For a feature that installs shared rules or functions across notes, use the [OMN-Go add-on guide](https://mvbasov.github.io/OMNHome/add-ons/create.html).

## Choose the page type

- **Plain Markdown.** For an answer, guide, reference sheet or other text, use a header, a literal description comment and ordinary Markdown. OMN-Go supplies the layout and theme. Skip the widget instructions.
- **Interactive tool.** For a calculator, visualization or custom interface, add only the HTML, CSS and JavaScript the tool needs.
- **Existing note.** Read the original first. Preserve the filename, header, description, user data and behavior outside the requested change. For a theme fix, compare the before and after source and explain any script changes.

## Start with the note

Choose a short title, a stable filename and a clear description. Preserve the existing name, links, version convention and stored data when updating a page. For every new page, use an UpperCamelCase filename such as `WordCount.md`. Put the version inside the description. Keep spaces, hyphens and version numbers out of the filename.

Start with these four fields in order. Use the actual creation time in **UTC** for `Date`. Write `YYYY-MM-DD HH:MM:SS` without a zone suffix, offset or trailing Z. Keep the original creation date when editing a note. Use relevant comma-separated tags and the credited author. For a new AI-authored example, identify the actual assistant unless the user gives another credit. Replace the sample date and author as appropriate. These are authoring conventions for new pages. OMN-Go can also read existing notes with different headers.

```markdown
Title: Word count
Date: 2026-12-30 09:11:39
Tags: Text, Writing
Author: ChatGPT

<!-- DESCRIPTION:
v1.0.0
Count words separated by whitespace. The text stays on this page until you reload it.
-->
```

Put a blank line after `Author`, then a short literal DESCRIPTION comment, then a blank line before the body. Run `date -u '+%Y-%m-%d %H:%M:%S'` or `python3 scripts/check.py --stamp` for a fresh UTC timestamp. Follow [OMN-Go decision 0023](https://github.com/mvbasov/OMN-Go/blob/master/doc/decisions/0023-write-each-time-in-utc.md). Let OMN-Go maintain `Modified` and `Imported`.

When editing an existing note, preserve any `Category` or `FileName` lines. A received copy goes under `incoming/`. Use its actual open note name when reading data about that copy. Omit local import and save timestamps from a new public distribution.

Write the comment delimiters literally. An escaped `&lt;!--` becomes visible text. The parser also accepts the three-dash comment form used in existing notes. Use the description for the message that accompanies a shared note. Keep it under 1,000 characters. Explain the main action and any effects on files or data. Add visible instructions or an About section for information that readers need on screen. Update the version in the description and visible text together.

## Write a plain Markdown note

Use headings, short paragraphs, lists, tables and fenced code as needed. For example, save this as `ReviewChecklist.md`. Keep markup examples in code fences so the renderer shows them as text.

```markdown
Title: Review checklist
Date: 2026-12-30 09:11:39
Tags: Writing, Review
Author: ChatGPT

<!-- DESCRIPTION:
v1.0.0
Check a draft before sharing it.
-->

## Before you share

- [ ] Verify each link.
- [ ] Remove personal details.
- [ ] Read the draft on a phone.
```

For a plain note, continue with verification and distribution. The following sections describe interactive tools.

## Isolate an interactive tool

Write ordinary content in Markdown. Use raw HTML only where a control or layout needs it. Put a blank line around each top-level HTML block. Keep blank lines out of raw HTML and script blocks. A blank line can end a raw div block in Goldmark. Keep the style block, root element and module as separate top-level siblings, as in the example. Do not wrap a whole HTML document inside the note.

Put interactive content inside a uniquely named element. Scope every CSS selector to it. Reserve the `omn-` prefix for application classes and IDs. Use the built-in theme variables for interface colors. Try `--omn-bg-surface`, `--omn-text`, `--omn-border-strong`, `--omn-accent` and `--omn-on-accent`. Keep actual color samples true to their values.

Scope every branch of a comma-separated selector, including resets, pseudo-elements and rules inside media queries. Avoid global selectors such as `body`, `html`, `:root`, `*` and generic class names outside the tool. Let the root inherit the font. Use `width: 100%` with `box-sizing: border-box`, a sensible maximum width and automatic side margins. A full viewport height can push the app footer out of view. Keep dynamically created elements inside the root or use an OMN-Go dialog.

Use real labels and buttons, visible keyboard focus, readable text and touch targets around 44 pixels high. Let controls wrap on a narrow phone. For an icon button, give the button an accessible name and hide the decorative Material Icons glyph from screen readers.

## Match the active theme

Use semantic variables directly or map them to local names on the tool root. This lets automatic, light, dark and custom themes work without a second theme switcher.

- Use `--omn-bg`, `--omn-bg-surface`, `--omn-bg-inset` and `--omn-bg-hover` for surfaces. Use `--omn-overlay-bg` for overlays.
- Use `--omn-text`, `--omn-text-heading`, `--omn-text-strong`, `--omn-text-muted` and `--omn-link` for text. For code, use `--omn-code-bg` and `--omn-code-text`.
- Choose `--omn-border`, `--omn-border-card` or `--omn-border-strong`. Prefer `--omn-shadow`, `--omn-shadow-soft` or `--omn-shadow-strong` to fixed dark shadows.
- Pair `--omn-accent` with `--omn-on-accent` for filled controls. Check the contrast of hover, focus, success and danger states. Give status messages text as well as color.

Replace fixed decorative gradients, transparent text fills and low-contrast borders. Use `currentColor` for theme-sensitive inline SVG strokes. Preserve color samples, spectrum gradients, transparency checkerboards, exported symbols and other values that carry meaning. Check labels against the actual sample background. Keep exported drawings usable outside OMN-Go.

Target the project's Chromium 85 WebView baseline. Avoid relying on `color-mix()`, CSS nesting or `:has()`. Where newer styling improves the result, supply a working baseline first. Keep native focus indicators for browsers without `:focus-visible`. Test in an actual WebView when available.

## Make the page interactive

For a minimal working example, append these blocks to the header above. Test with two words, a line break and one more word. The result should be 3 words.

```html
<div id="wc-tool">
<label for="wc-input">Type or paste text</label>
<textarea id="wc-input" rows="5"></textarea>
<output for="wc-input" aria-live="polite"></output>
</div>

<script type="module">
const root = document.getElementById('wc-tool');
const field = root.querySelector('textarea');
function refresh() {
  const count = (field.value.match(/\S+/gu) || []).length;
  root.querySelector('output').textContent = count + (count === 1 ? ' word' : ' words');
}
field.addEventListener('input', refresh);
refresh();
</script>
```

Use a module for private variables and deferred execution. For a classic script, use a block or an immediately invoked function. Bind events to elements inside the page. Put only deliberately public functions on `window`. Make initialization safe on every visit. Do not write to storage just because someone opened the page.

Use `textContent` for user input, imported records and error messages. Validate types and limits before accepting a file. Show a short, useful message if a request fails.

## Use OMN-Go helpers

- Call `await window.omnGoCopyText(text)` from a user action. Report success only when it resolves. Provide a manual copy fallback on failure.
- Use `window.omnGoPageTitle()` for the display title, `window.omnGoPageLink()` for a Markdown link and `window.omnGoCurrentNoteName()` for the open note's logical name.
- Use `window.omnDialog` for a choice. Read the returned `value` and handle cancellation. Confirm before deleting or replacing data. For example, use the following inside an async event handler.

```js
const answer = await window.omnDialog({
  title: 'Clear the list?',
  text: 'This removes all entries from this list.',
  buttons: [
    {label:'Clear', value:'clear', danger:true},
    {label:'Cancel', value:'cancel', cancel:true, default:true}
  ]
});
if (answer.value !== 'clear') return;
```

Check the target version's [User Manual](https://github.com/mvbasov/OMN-Go/blob/master/backend/frontend/md/UserManual.md), [script rules](https://github.com/mvbasov/OMN-Go/blob/master/backend/frontend/md/ScriptRules.md) and [API](https://github.com/mvbasov/OMN-Go/blob/master/doc/API.md) before relying on additional helpers. Check optional functions at the point of use. Keep the finished page free of network dependencies.

## Decide what to save

Use memory for temporary state. For a small browser preference, use a namespaced key and handle unavailable storage. Tell readers that browser preferences stay on that device. For durable data, choose a separate file or a named OMN-Go database. Document its location, backup needs and what happens on update or removal.

Keep a page's own data separate from its source. Use the supported application APIs. Before a file change, reread the current contents and stop if they changed since the user reviewed them. Verify the saved result. Preserve unrelated records. Handle access denial without discarding user input. Test with disposable data and keep personal information out of examples.

## Verify and distribute

1. Check the actual UTF-8 bytes after saving. Keep comments and markup literal, preserve line breaks and avoid rich-text round trips. Check the header, version, links, IDs and script syntax. If using the skill package, start from `assets/WordCount.md` for a styled example with Copy count. Run `python3 scripts/check.py MyPage.md` from the package folder. For an existing page use `--existing` to keep its original naming and metadata. The checker verifies date syntax and calendar validity. Only the writer can ensure the source time was UTC. With Node installed, the checker also parses JavaScript without running it.
2. Open the file in a disposable OMN-Go installation. On Android, open or share the file with OMN-Go. On desktop, use Incoming notes and Receive a note. Inspect the rendered page, including its description and controls.
3. Try empty, typical, long and invalid inputs. Use light, dark, automatic and custom themes. Verify that the application header, metadata panel and footer still work. Check a narrow viewport, keyboard navigation, clipboard failure, reload and offline operation. For persistent tools, also test cancellation, malformed data and recovery from a failed save.
4. Import another copy. Confirm that existing data survives and that each action affects only the intended data. Review scripts before opening unfamiliar files. A note script can change other notes.
5. Deliver the raw `.md` file directly for both plain and interactive pages. Use a ZIP only on request or if the delivery method corrupts the file. Verify that extracting the archive reproduces the original bytes. Mention the version, installation steps, data effects and tests actually performed. State any platform you could not test. Keep test fixtures and authoring tools out of the user's notes.

## Use these instructions as a skill

Copy this guide into an assistant and describe what you want to make. For a reusable skill, [download the complete ZIP](https://mvbasov.github.io/OMNHome/pages/files/create-omn-go-page.zip). The ZIP includes SKILL.md, the Word count example and a Python checker.

Import the ZIP in an assistant that supports skill packages, or extract it and select the folder that contains `SKILL.md`. Keep the files together. For a custom version, edit a copy of the instructions and keep the name and description in the header of `SKILL.md`. Review the included code before running it.

Only open the finished note in OMN-Go. The ZIP is for the authoring tools.
