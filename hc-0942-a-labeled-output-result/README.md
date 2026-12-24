# A labeled output result

## Lesson mission

A result remains meaningful when its label and unit are explicit.

## What this example does

A result remains meaningful when its label and unit are explicit. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A labeled output result: the required semantic element is present

## Your variation

Keep a static result honest rather than implying automatic calculation.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Keep a static result honest rather than implying automatic calculation.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship. Attributes in this example: for="result".

```html
<label for="result">Estimated total</label>
```

### HTML line 2: <output>

Identify an output result; static HTML does not calculate new values by itself. Attributes in this example: id="result".

```html
<output id="result">25 fictional units</output>
```

## Watch for this

Automated checks cover only specific issues. Keyboard, zoom, screen-reader and contrast review remain necessary.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
