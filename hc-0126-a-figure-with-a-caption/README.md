# A figure with a caption

## Lesson mission

Figure and figcaption group an illustration with its visible explanation.

## What this example does

Figure and figcaption group an illustration with its visible explanation. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A figure with a caption: the required semantic element is present

## Your variation

Change the caption to explain a different aspect.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the caption to explain a different aspect.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <figure>

Group self-contained media or data with a caption.

```html
<figure>
<svg class="target" viewBox="0 0 200 120" width="200" height="120" role="img" aria-labelledby="image-title">
<title id="image-title">Local illustration</title>
<rect x="20" y="20" width="160" height="80" fill="#244f9c"/></svg>
<figcaption>A locally drawn blue card.</figcaption></figure>
```

### HTML line 2: <svg>

Define local vector artwork with an appropriate accessible name when meaningful. Attributes in this example: class="target", viewBox="0 0 200 120", width="200", height="120", role="img", aria-labelledby="image-title".

```html
<svg class="target" viewBox="0 0 200 120" width="200" height="120" role="img" aria-labelledby="image-title">
<title id="image-title">Local illustration</title>
<rect x="20" y="20" width="160" height="80" fill="#244f9c"/></svg>
```

### HTML line 3: <title>

Name SVG artwork when referenced through aria-labelledby. Attributes in this example: id="image-title".

```html
<title id="image-title">Local illustration</title>
```

### HTML line 4: <rect>

Use this native element according to its HTML or SVG content model. Attributes in this example: x="20", y="20", width="160", height="80", fill="#244f9c".

```html
<rect x="20" y="20" width="160" height="80" fill="#244f9c"/>
```

### HTML line 5: <figcaption>

Explain the figure in visible text.

```html
<figcaption>A locally drawn blue card.</figcaption>
```

## Watch for this

Keep text alternatives consistent with meaningful image content. Decoration should not be announced twice.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
