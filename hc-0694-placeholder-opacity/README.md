# Placeholder opacity

## Lesson mission

An explicit opacity can counter browser placeholder fading where the color remains readable.

## What this example does

An explicit opacity can counter browser placeholder fading where the color remains readable. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Placeholder opacity: opacity computes to 1.

## Your variation

Change the decoration while keeping meaningful content in the HTML.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the decoration while keeping meaningful content in the HTML.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>Name <input class="target" placeholder="Example: Maya"></label>
```

### HTML line 1: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: class="target", placeholder="Example: Maya".

```html
<input class="target" placeholder="Example: Maya">
```

### CSS line 15: opacity: 1

This declaration belongs to .target::placeholder; inspect whether that selector or condition currently matches. Here the source value is "1". An explicit opacity can counter browser placeholder fading where the color remains readable.

```css
opacity: 1
```

## Watch for this

Parent opacity fades all descendants together and can reduce text contrast.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
