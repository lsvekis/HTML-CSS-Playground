# A quotation with attribution

## Lesson mission

Blockquote identifies quoted material, and the visible caption supplies attribution without relying on a hidden URL.

## What this example does

Blockquote identifies quoted material, and the visible caption supplies attribution without relying on a hidden URL. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A quotation with attribution: the required semantic element is present

## Your variation

Add a second sentence inside the same quotation.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a second sentence inside the same quotation.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <figure>

Group self-contained media or data with a caption.

```html
<figure>
<blockquote>
<p>Build a little, understand a lot.</p></blockquote>
<figcaption>Fictional workshop motto</figcaption></figure>
```

### HTML line 2: <blockquote>

Use this native element according to its HTML or SVG content model.

```html
<blockquote>
<p>Build a little, understand a lot.</p></blockquote>
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Build a little, understand a lot.</p>
```

### HTML line 4: <figcaption>

Explain the figure in visible text.

```html
<figcaption>Fictional workshop motto</figcaption>
```

## Watch for this

Choose elements for meaning rather than default font size; use CSS for presentation.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
