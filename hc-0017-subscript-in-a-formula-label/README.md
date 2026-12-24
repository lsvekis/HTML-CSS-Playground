# Subscript in a formula label

## Lesson mission

Subscript changes baseline position for content whose conventional notation requires it.

## What this example does

Subscript changes baseline position for content whose conventional notation requires it. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Subscript in a formula label: the required semantic element is present

## Your variation

Add CO2 with its own subscript.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add CO2 with its own subscript.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Water is written H<sub>2</sub>O.</p>
```

### HTML line 1: <sub>

Use this native element according to its HTML or SVG content model.

```html
<sub>2</sub>
```

## Watch for this

Choose elements for meaning rather than default font size; use CSS for presentation.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
