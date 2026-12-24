# Indeterminate checkbox style

## Lesson mission

Indeterminate is a live property set by behavior; this check explicitly applies it for investigation.

## What this example does

Indeterminate is a live property set by behavior; this check explicitly applies it for investigation. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Indeterminate checkbox style: accent-color computes to rgb(126, 34, 206).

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
<input class="target" type="checkbox" > Practice choice</label>
```

### HTML line 2: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: class="target", type="checkbox".

```html
<input class="target" type="checkbox" >
```

### CSS line 15: accent-color: #7e22ce

This declaration belongs to .target:indeterminate; inspect whether that selector or condition currently matches. Here the source value is "#7e22ce". Indeterminate is a live property set by behavior; this check explicitly applies it for investigation.

```css
accent-color: #7e22ce
```

## Watch for this

State selectors depend on actual native state. Focus checks may need a manually focused preview document.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
