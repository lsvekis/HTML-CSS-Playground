# An abbreviation expansion

## Lesson mission

Abbr provides an expansion for a shortened term, while visible prose should still explain unfamiliar terminology.

## What this example does

Abbr provides an expansion for a shortened term, while visible prose should still explain unfamiliar terminology. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

An abbreviation expansion: attribute title equals "Cascading Style Sheets"

## Your variation

Write the full term visibly on first use.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Write the full term visibly on first use.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>
<abbr title="Cascading Style Sheets">CSS</abbr> controls presentation.</p>
```

### HTML line 2: <abbr>

Use this native element according to its HTML or SVG content model. Attributes in this example: title="Cascading Style Sheets".

```html
<abbr title="Cascading Style Sheets">CSS</abbr>
```

## Watch for this

Choose elements for meaning rather than default font size; use CSS for presentation.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
