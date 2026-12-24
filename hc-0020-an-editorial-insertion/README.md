# An editorial insertion

## Lesson mission

Del and ins distinguish removed and newly inserted text in a change record.

## What this example does

Del and ins distinguish removed and newly inserted text in a change record. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

An editorial insertion: the required semantic element is present

## Your variation

Add datetime attributes to document when the edit was made.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add datetime attributes to document when the edit was made.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>The session is on <del>Tuesday</del> <ins>Wednesday</ins>.</p>
```

### HTML line 1: <del>

Use this native element according to its HTML or SVG content model.

```html
<del>Tuesday</del>
```

### HTML line 1: <ins>

Use this native element according to its HTML or SVG content model.

```html
<ins>Wednesday</ins>
```

## Watch for this

Choose elements for meaning rather than default font size; use CSS for presentation.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
