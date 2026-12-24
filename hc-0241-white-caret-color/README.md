# White caret color

## Lesson mission

Caret color styles the text insertion cursor in an editable control.

## What this example does

Caret color styles the text insertion cursor in an editable control. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

White caret color: caret-color computes to rgb(255, 255, 255).

## Your variation

Use a dark input background so the caret remains visible.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use a dark input background so the caret remains visible.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>Practice text <input class="target" value="Edit this local field"></label>
```

### HTML line 1: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: class="target", value="Edit this local field".

```html
<input class="target" value="Edit this local field">
```

### CSS line 15: caret-color: #ffffff

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "#ffffff". Caret color styles the text insertion cursor in an editable control.

```css
caret-color: #ffffff
```

## Watch for this

The illustrated caret-color rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
