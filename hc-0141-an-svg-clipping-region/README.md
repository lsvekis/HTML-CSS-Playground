# An SVG clipping region

## Lesson mission

ClipPath limits the visible region of another shape without changing its underlying geometry.

## What this example does

ClipPath limits the visible region of another shape without changing its underlying geometry. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

An SVG clipping region: the required semantic element is present

## Your variation

Replace the clipping circle with a rounded rectangle.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Replace the clipping circle with a rounded rectangle.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <svg>

Define local vector artwork with an appropriate accessible name when meaningful. Attributes in this example: class="target", viewBox="0 0 200 120", width="200", height="120", role="img", aria-labelledby="image-title".

```html
<svg class="target" viewBox="0 0 200 120" width="200" height="120" role="img" aria-labelledby="image-title">
<title id="image-title">Local illustration</title>
<defs>
<clipPath id="cut">
<circle cx="100" cy="60" r="45"/></clipPath></defs>
<rect width="200" height="120" fill="#244f9c" clip-path="url(#cut)"/></svg>
```

### HTML line 2: <title>

Name SVG artwork when referenced through aria-labelledby. Attributes in this example: id="image-title".

```html
<title id="image-title">Local illustration</title>
```

### HTML line 3: <defs>

Use this native element according to its HTML or SVG content model.

```html
<defs>
<clipPath id="cut">
<circle cx="100" cy="60" r="45"/></clipPath></defs>
```

### HTML line 4: <clipPath>

Use this native element according to its HTML or SVG content model. Attributes in this example: id="cut".

```html
<clipPath id="cut">
<circle cx="100" cy="60" r="45"/></clipPath>
```

### HTML line 5: <circle>

Use this native element according to its HTML or SVG content model. Attributes in this example: cx="100", cy="60", r="45".

```html
<circle cx="100" cy="60" r="45"/>
```

### HTML line 6: <rect>

Use this native element according to its HTML or SVG content model. Attributes in this example: width="200", height="120", fill="#244f9c", clip-path="url(#cut)".

```html
<rect width="200" height="120" fill="#244f9c" clip-path="url(#cut)"/>
```

## Watch for this

Keep text alternatives consistent with meaningful image content. Decoration should not be announced twice.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
