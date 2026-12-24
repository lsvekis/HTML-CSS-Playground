# Placeholder-shown hint

## Lesson mission

Placeholder-shown matches a control currently displaying placeholder text.

## What this example does

Placeholder-shown matches a control currently displaying placeholder text. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Placeholder-shown hint: border-top-color computes to rgb(36, 79, 156).

## Your variation

Change the relevant native state or selector and compare the match.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the relevant native state or selector and compare the match.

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

### CSS line 15: border-top-color: #244f9c

Define boundary ink that can contribute to the box dimensions. Here the source value is "#244f9c". Placeholder-shown matches a control currently displaying placeholder text.

```css
border-top-color: #244f9c
```

## Watch for this

State selectors depend on actual native state. Focus checks may need a manually focused preview document.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
