# First-line emphasis

## Lesson mission

First-line depends on actual wrapping, so the affected text changes with width.

## What this example does

First-line depends on actual wrapping, so the affected text changes with width. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

First-line emphasis: color computes to rgb(36, 79, 156).

## Your variation

Change the decoration while keeping meaningful content in the HTML.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the decoration while keeping meaningful content in the HTML.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: class="target", data-note="Practice".

```html
<p class="target" data-note="Practice">Build small examples and compare their source carefully. This paragraph has enough text to wrap across lines.</p>
```

### CSS line 15: color: #244f9c

Choose text ink; compare it with the actual background. Here the source value is "#244f9c". First-line depends on actual wrapping, so the affected text changes with width.

```css
color: #244f9c
```

## Watch for this

A computed color alone does not establish readable contrast against the actual background.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
