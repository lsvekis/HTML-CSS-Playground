# A title tooltip caveat

## Lesson mission

Title may show a native pointer tooltip, but a visible expansion is needed for reliable access.

## What this example does

Title may show a native pointer tooltip, but a visible expansion is needed for reliable access. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A title tooltip caveat: the required semantic element is present

## Your variation

Use the native control in the preview, then change its initial markup and rerun.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use the native control in the preview, then change its initial markup and rerun.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <abbr>

Use this native element according to its HTML or SVG content model. Attributes in this example: title="HyperText Markup Language".

```html
<abbr title="HyperText Markup Language">HTML</abbr>
```

### HTML line 2: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>HyperText Markup Language structures this page.</p>
```

## Watch for this

Native initial attributes and live control state are different. Rerunning starts a fresh preview.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
