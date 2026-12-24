# Text selection ink

## Lesson mission

Selected foreground and background must remain a readable pair.

## What this example does

Selected foreground and background must remain a readable pair. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Text selection ink: color computes to rgb(23, 37, 56).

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

### CSS line 15: color: #172538

Choose text ink; compare it with the actual background. Here the source value is "#172538". Selected foreground and background must remain a readable pair.

```css
color: #172538
```

## Watch for this

A computed color alone does not establish readable contrast against the actual background.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
