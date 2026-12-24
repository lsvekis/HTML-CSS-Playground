# A persistent visible input label

## Lesson mission

An actual label remains visible after typing and supplies an input name.

## What this example does

An actual label remains visible after typing and supplies an input name. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A persistent visible input label: the required semantic element is present

## Your variation

Remove the placeholder and confirm the purpose remains clear.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Remove the placeholder and confirm the purpose remains clear.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship. Attributes in this example: for="name".

```html
<label for="name">Your fictional name</label>
```

### HTML line 2: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: id="name", name="name", placeholder="Example: Maya".

```html
<input id="name" name="name" placeholder="Example: Maya">
```

## Watch for this

Automated checks cover only specific issues. Keyboard, zoom, screen-reader and contrast review remain necessary.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
