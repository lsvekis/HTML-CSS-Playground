# A local symbol reuse

## Lesson mission

Use references a local defined shape so repeated artwork can share its definition.

## What this example does

Use references a local defined shape so repeated artwork can share its definition. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A local symbol reuse: the required semantic element is present

## Your variation

Change the original dot and observe all three uses.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the original dot and observe all three uses.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <svg>

Define local vector artwork with an appropriate accessible name when meaningful. Attributes in this example: class="target", viewBox="0 0 200 120", width="200", height="120", role="img", aria-labelledby="image-title".

```html
<svg class="target" viewBox="0 0 200 120" width="200" height="120" role="img" aria-labelledby="image-title">
<title id="image-title">Local illustration</title>
<defs>
<g id="dot">
<circle r="10" fill="#244f9c"/></g></defs>
<use href="#dot" x="50" y="60"/>
<use href="#dot" x="100" y="60"/>
<use href="#dot" x="150" y="60"/></svg>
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
<g id="dot">
<circle r="10" fill="#244f9c"/></g></defs>
```

### HTML line 4: <g>

Use this native element according to its HTML or SVG content model. Attributes in this example: id="dot".

```html
<g id="dot">
<circle r="10" fill="#244f9c"/></g>
```

### HTML line 5: <circle>

Use this native element according to its HTML or SVG content model. Attributes in this example: r="10", fill="#244f9c".

```html
<circle r="10" fill="#244f9c"/>
```

### HTML line 6: <use>

Use this native element according to its HTML or SVG content model. Attributes in this example: href="#dot", x="50", y="60".

```html
<use href="#dot" x="50" y="60"/>
```

### HTML line 7: <use>

Use this native element according to its HTML or SVG content model. Attributes in this example: href="#dot", x="100", y="60".

```html
<use href="#dot" x="100" y="60"/>
```

### HTML line 8: <use>

Use this native element according to its HTML or SVG content model. Attributes in this example: href="#dot", x="150", y="60".

```html
<use href="#dot" x="150" y="60"/>
```

## Watch for this

Keep text alternatives consistent with meaningful image content. Decoration should not be announced twice.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
