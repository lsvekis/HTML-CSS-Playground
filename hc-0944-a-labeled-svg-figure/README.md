# A labeled SVG figure

## Lesson mission

An SVG image can use a referenced title for its accessible name.

## What this example does

An SVG image can use a referenced title for its accessible name. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A labeled SVG figure: the required semantic element is present

## Your variation

Add a visible caption describing the relationship.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a visible caption describing the relationship.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <svg>

Define local vector artwork with an appropriate accessible name when meaningful. Attributes in this example: role="img", aria-labelledby="graphic", width="160", height="80", viewBox="0 0 160 80".

```html
<svg role="img" aria-labelledby="graphic" width="160" height="80" viewBox="0 0 160 80">
<title id="graphic">Two equal blue blocks</title>
<rect width="60" height="60" x="10" y="10" fill="#244f9c"/>
<rect width="60" height="60" x="90" y="10" fill="#244f9c"/></svg>
```

### HTML line 2: <title>

Name SVG artwork when referenced through aria-labelledby. Attributes in this example: id="graphic".

```html
<title id="graphic">Two equal blue blocks</title>
```

### HTML line 3: <rect>

Use this native element according to its HTML or SVG content model. Attributes in this example: width="60", height="60", x="10", y="10", fill="#244f9c".

```html
<rect width="60" height="60" x="10" y="10" fill="#244f9c"/>
```

### HTML line 4: <rect>

Use this native element according to its HTML or SVG content model. Attributes in this example: width="60", height="60", x="90", y="10", fill="#244f9c".

```html
<rect width="60" height="60" x="90" y="10" fill="#244f9c"/>
```

## Watch for this

Automated checks cover only specific issues. Keyboard, zoom, screen-reader and contrast review remain necessary.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
