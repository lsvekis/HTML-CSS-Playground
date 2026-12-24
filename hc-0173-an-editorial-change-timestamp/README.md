# An editorial change timestamp

## Lesson mission

An editorial timestamp documents when a text insertion occurred.

## What this example does

An editorial timestamp documents when a text insertion occurred. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

An editorial change timestamp: the required semantic element is present

## Your variation

Add relevant content while preserving the named relationships and heading structure.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add relevant content while preserving the named relationships and heading structure.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Now <ins datetime="2026-04-03">keyboard accessible</ins>.</p>
```

### HTML line 1: <ins>

Use this native element according to its HTML or SVG content model. Attributes in this example: datetime="2026-04-03".

```html
<ins datetime="2026-04-03">keyboard accessible</ins>
```

## Watch for this

Use unique IDs and coherent heading levels; visual boxes do not each need a new landmark.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
