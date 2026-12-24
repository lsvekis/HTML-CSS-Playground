# A discretionary line break

## Lesson mission

Wbr offers a possible wrapping opportunity without forcing a break at every viewport size.

## What this example does

Wbr offers a possible wrapping opportunity without forcing a break at every viewport size. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A discretionary line break: the required semantic element is present

## Your variation

Change the available width and observe when the opportunity is used.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the available width and observe when the opportunity is used.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: style="max-width:10ch".

```html
<p style="max-width:10ch">component<wbr>architecture</p>
```

### HTML line 1: <wbr>

Use this native element according to its HTML or SVG content model.

```html
<wbr>
```

## Watch for this

Choose elements for meaning rather than default font size; use CSS for presentation.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
