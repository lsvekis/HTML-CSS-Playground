# A labeled progress indicator

## Lesson mission

Progress measures completion of a task relative to its maximum.

## What this example does

Progress measures completion of a task relative to its maximum. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A labeled progress indicator: attribute max equals "5"

## Your variation

Change the value to five and compare the native indicator.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the value to five and compare the native indicator.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship. Attributes in this example: for="progress".

```html
<label for="progress">Lesson files prepared</label>
```

### HTML line 2: <progress>

Represent task completion with a meaningful label and maximum. Attributes in this example: id="progress", value="3", max="5".

```html
<progress id="progress" value="3" max="5">3 of 5</progress>
```

## Watch for this

A native control still needs a persistent name. Its type is not a backend or proof that entered information is correct.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
