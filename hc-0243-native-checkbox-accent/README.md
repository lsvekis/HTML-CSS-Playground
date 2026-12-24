# Native checkbox accent

## Lesson mission

Accent color gives supporting native controls a consistent highlight.

## What this example does

Accent color gives supporting native controls a consistent highlight. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Native checkbox accent: accent-color computes to rgb(22, 112, 74).

## Your variation

Add a checkbox to observe the accent visually.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a checkbox to observe the accent visually.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>Practice choice <input class="target" type="checkbox" checked></label>
```

### HTML line 1: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: class="target", type="checkbox", checked="".

```html
<input class="target" type="checkbox" checked>
```

### CSS line 15: accent-color: #16704a

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "#16704a". Accent color gives supporting native controls a consistent highlight.

```css
accent-color: #16704a
```

## Watch for this

The illustrated accent-color rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
