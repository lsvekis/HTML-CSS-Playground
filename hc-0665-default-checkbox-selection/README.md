# Default checkbox selection

## Lesson mission

Default refers to the originally defaulted control state rather than every current change.

## What this example does

Default refers to the originally defaulted control state rather than every current change. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Default checkbox selection: outline-color computes to rgb(36, 79, 156).

## Your variation

Change the relevant native state or selector and compare the match.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the relevant native state or selector and compare the match.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>
<input class="target" type="checkbox" checked> Practice choice</label>
```

### HTML line 2: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: class="target", type="checkbox", checked="".

```html
<input class="target" type="checkbox" checked>
```

### CSS line 15: outline-color: #244f9c

Paint an additional boundary without reserving layout space. Here the source value is "#244f9c". Default refers to the originally defaulted control state rather than every current change.

```css
outline-color: #244f9c
```

## Watch for this

State selectors depend on actual native state. Focus checks may need a manually focused preview document.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
