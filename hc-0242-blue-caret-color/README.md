# Blue caret color

## Lesson mission

An explicit caret color should contrast with the editing surface.

## What this example does

An explicit caret color should contrast with the editing surface. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Blue caret color: caret-color computes to rgb(36, 79, 156).

## Your variation

Apply it to an input rather than a noneditable article.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Apply it to an input rather than a noneditable article.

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

### CSS line 15: caret-color: #244f9c

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "#244f9c". An explicit caret color should contrast with the editing surface.

```css
caret-color: #244f9c
```

## Watch for this

The illustrated caret-color rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
