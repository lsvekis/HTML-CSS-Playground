# Focus within a field group

## Lesson mission

Focus-within matches a parent while one of its descendants has focus.

## What this example does

Focus-within matches a parent while one of its descendants has focus. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Focus within a field group: background-color computes to rgb(219, 234, 254).

## Your variation

Change the relevant native state or selector and compare the match.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the relevant native state or selector and compare the match.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship. Attributes in this example: class="target".

```html
<label class="target">Field <input type="text"></label>
```

### HTML line 1: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: type="text".

```html
<input type="text">
```

### CSS line 15: background-color: #dbeafe

Set one or more surface layers and their placement. Here the source value is "#dbeafe". Focus-within matches a parent while one of its descendants has focus.

```css
background-color: #dbeafe
```

## Watch for this

Opacity, images and ancestor surfaces can change the effective background behind text.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
