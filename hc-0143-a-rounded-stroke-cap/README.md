# A rounded stroke cap

## Lesson mission

Round line caps extend the endpoint shape beyond a square cutoff.

## What this example does

Round line caps extend the endpoint shape beyond a square cutoff. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A rounded stroke cap: the required semantic element is present

## Your variation

Compare round and butt caps.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Compare round and butt caps.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <svg>

Define local vector artwork with an appropriate accessible name when meaningful. Attributes in this example: class="target", viewBox="0 0 200 120", width="200", height="120", role="img", aria-labelledby="image-title".

```html
<svg class="target" viewBox="0 0 200 120" width="200" height="120" role="img" aria-labelledby="image-title">
<title id="image-title">Local illustration</title>
<line x1="35" y1="60" x2="165" y2="60" stroke="#244f9c" stroke-width="20" stroke-linecap="round"/></svg>
```

### HTML line 2: <title>

Name SVG artwork when referenced through aria-labelledby. Attributes in this example: id="image-title".

```html
<title id="image-title">Local illustration</title>
```

### HTML line 3: <line>

Use this native element according to its HTML or SVG content model. Attributes in this example: x1="35", y1="60", x2="165", y2="60", stroke="#244f9c", stroke-width="20", stroke-linecap="round".

```html
<line x1="35" y1="60" x2="165" y2="60" stroke="#244f9c" stroke-width="20" stroke-linecap="round"/>
```

## Watch for this

Keep text alternatives consistent with meaningful image content. Decoration should not be announced twice.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
