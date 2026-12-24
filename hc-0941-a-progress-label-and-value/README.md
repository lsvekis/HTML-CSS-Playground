# A progress label and value

## Lesson mission

A native progress indicator needs a meaningful name and task-related values.

## What this example does

A native progress indicator needs a meaningful name and task-related values. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A progress label and value: the required semantic element is present

## Your variation

Make the visible explanation state three of five tasks.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Make the visible explanation state three of five tasks.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship. Attributes in this example: for="progress".

```html
<label for="progress">Tasks complete</label>
```

### HTML line 2: <progress>

Represent task completion with a meaningful label and maximum. Attributes in this example: id="progress", value="3", max="5".

```html
<progress id="progress" value="3" max="5">3 of 5</progress>
```

## Watch for this

Automated checks cover only specific issues. Keyboard, zoom, screen-reader and contrast review remain necessary.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
