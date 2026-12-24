# A visible nonmodal dialog

## Lesson mission

Open alone does not create the focus behavior of showModal. This example honestly demonstrates a nonmodal dialog.

## What this example does

Open alone does not create the focus behavior of showModal. This example honestly demonstrates a nonmodal dialog. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A visible nonmodal dialog: the required semantic element is present

## Your variation

Use the native control in the preview, then change its initial markup and rerun.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use the native control in the preview, then change its initial markup and rerun.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <dialog>

Represent a dialog; open alone demonstrates a nonmodal state. Attributes in this example: open="", aria-labelledby="dialog-title".

```html
<dialog open aria-labelledby="dialog-title">
<h1 id="dialog-title">Preview dialog</h1>
<p>This open attribute creates a nonmodal example.</p></dialog>
```

### HTML line 2: <h1>

Name the main topic with a heading rather than using a styled paragraph. Attributes in this example: id="dialog-title".

```html
<h1 id="dialog-title">Preview dialog</h1>
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>This open attribute creates a nonmodal example.</p>
```

## Watch for this

Native initial attributes and live control state are different. Rerunning starts a fresh preview.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
