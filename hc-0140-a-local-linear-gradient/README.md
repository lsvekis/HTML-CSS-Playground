# A local linear gradient

## Lesson mission

A local SVG definition can supply a reusable gradient fill without an external image.

## What this example does

A local SVG definition can supply a reusable gradient fill without an external image. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A local linear gradient: the required semantic element is present

## Your variation

Add a middle color stop.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a middle color stop.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <svg>

Define local vector artwork with an appropriate accessible name when meaningful. Attributes in this example: class="target", viewBox="0 0 200 120", width="200", height="120", role="img", aria-labelledby="image-title".

```html
<svg class="target" viewBox="0 0 200 120" width="200" height="120" role="img" aria-labelledby="image-title">
<title id="image-title">Local illustration</title>
<defs>
<linearGradient id="gradient">
<stop stop-color="#244f9c"/>
<stop offset="1" stop-color="#38bdf8"/></linearGradient></defs>
<rect width="200" height="120" fill="url(#gradient)"/></svg>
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
<linearGradient id="gradient">
<stop stop-color="#244f9c"/>
<stop offset="1" stop-color="#38bdf8"/></linearGradient></defs>
```

### HTML line 4: <linearGradient>

Use this native element according to its HTML or SVG content model. Attributes in this example: id="gradient".

```html
<linearGradient id="gradient">
<stop stop-color="#244f9c"/>
<stop offset="1" stop-color="#38bdf8"/></linearGradient>
```

### HTML line 5: <stop>

Use this native element according to its HTML or SVG content model. Attributes in this example: stop-color="#244f9c".

```html
<stop stop-color="#244f9c"/>
```

### HTML line 6: <stop>

Use this native element according to its HTML or SVG content model. Attributes in this example: offset="1", stop-color="#38bdf8".

```html
<stop offset="1" stop-color="#38bdf8"/>
```

### HTML line 7: <rect>

Use this native element according to its HTML or SVG content model. Attributes in this example: width="200", height="120", fill="url(#gradient)".

```html
<rect width="200" height="120" fill="url(#gradient)"/>
```

## Watch for this

Keep text alternatives consistent with meaningful image content. Decoration should not be announced twice.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
