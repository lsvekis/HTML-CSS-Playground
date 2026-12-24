# A group transform

## Lesson mission

A group transform moves several shapes together without changing their individual coordinates.

## What this example does

A group transform moves several shapes together without changing their individual coordinates. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A group transform: the required semantic element is present

## Your variation

Change the group translation while retaining child coordinates.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the group translation while retaining child coordinates.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <svg>

Define local vector artwork with an appropriate accessible name when meaningful. Attributes in this example: class="target", viewBox="0 0 200 120", width="200", height="120", role="img", aria-labelledby="image-title".

```html
<svg class="target" viewBox="0 0 200 120" width="200" height="120" role="img" aria-labelledby="image-title">
<title id="image-title">Local illustration</title>
<g transform="translate(50 20)">
<rect width="100" height="80" fill="#16704a"/>
<circle cx="50" cy="40" r="20" fill="white"/></g></svg>
```

### HTML line 2: <title>

Name SVG artwork when referenced through aria-labelledby. Attributes in this example: id="image-title".

```html
<title id="image-title">Local illustration</title>
```

### HTML line 3: <g>

Use this native element according to its HTML or SVG content model. Attributes in this example: transform="translate(50 20)".

```html
<g transform="translate(50 20)">
<rect width="100" height="80" fill="#16704a"/>
<circle cx="50" cy="40" r="20" fill="white"/></g>
```

### HTML line 4: <rect>

Use this native element according to its HTML or SVG content model. Attributes in this example: width="100", height="80", fill="#16704a".

```html
<rect width="100" height="80" fill="#16704a"/>
```

### HTML line 5: <circle>

Use this native element according to its HTML or SVG content model. Attributes in this example: cx="50", cy="40", r="20", fill="white".

```html
<circle cx="50" cy="40" r="20" fill="white"/>
```

## Watch for this

Keep text alternatives consistent with meaningful image content. Decoration should not be announced twice.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
