# A selectable text area

## Lesson mission

Textarea can expose multiline reference source as selectable text.

## What this example does

Textarea can expose multiline reference source as selectable text. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A selectable text area: the required semantic element is present

## Your variation

Use the native control in the preview, then change its initial markup and rerun.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use the native control in the preview, then change its initial markup and rerun.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>Copy this sample <textarea readonly rows="3">.card { padding: 1rem; }</textarea></label>
```

### HTML line 1: <textarea>

Provide multiline editable text with a persistent label. Attributes in this example: readonly="", rows="3".

```html
<textarea readonly rows="3">.card { padding: 1rem; }</textarea>
```

## Watch for this

Native initial attributes and live control state are different. Rerunning starts a fresh preview.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
