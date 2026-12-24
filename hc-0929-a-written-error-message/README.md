# A written error message

## Lesson mission

A written message explains the repair instead of relying only on a colored border.

## What this example does

A written message explains the repair instead of relying only on a colored border. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A written error message: the required semantic element is present

## Your variation

Add a correct example value without removing the visible label.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a correct example value without removing the visible label.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship. Attributes in this example: for="name".

```html
<label for="name">Name</label>
```

### HTML line 2: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: id="name", aria-invalid="true", aria-describedby="error".

```html
<input id="name" aria-invalid="true" aria-describedby="error">
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: id="error".

```html
<p id="error">Enter a name before continuing.</p>
```

## Watch for this

Automated checks cover only specific issues. Keyboard, zoom, screen-reader and contrast review remain necessary.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
