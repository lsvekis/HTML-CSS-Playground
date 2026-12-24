# A named graphic description

## Lesson mission

A longer description can explain a graphic relationship beyond a short title.

## What this example does

A longer description can explain a graphic relationship beyond a short title. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A named graphic description: the required semantic element is present

## Your variation

Add the underlying numeric data as visible text.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add the underlying numeric data as visible text.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <svg>

Define local vector artwork with an appropriate accessible name when meaningful. Attributes in this example: role="img", aria-labelledby="title description", viewBox="0 0 200 120", width="200", height="120".

```html
<svg role="img" aria-labelledby="title description" viewBox="0 0 200 120" width="200" height="120">
<title id="title">Two practice levels</title>
<desc id="description">The second bar is twice the height of the first.</desc>
<rect x="40" y="70" width="40" height="30" fill="#244f9c"/>
<rect x="120" y="40" width="40" height="60" fill="#16704a"/></svg>
```

### HTML line 2: <title>

Name SVG artwork when referenced through aria-labelledby. Attributes in this example: id="title".

```html
<title id="title">Two practice levels</title>
```

### HTML line 3: <desc>

Explain a longer SVG relationship beyond a short title. Attributes in this example: id="description".

```html
<desc id="description">The second bar is twice the height of the first.</desc>
```

### HTML line 4: <rect>

Use this native element according to its HTML or SVG content model. Attributes in this example: x="40", y="70", width="40", height="30", fill="#244f9c".

```html
<rect x="40" y="70" width="40" height="30" fill="#244f9c"/>
```

### HTML line 5: <rect>

Use this native element according to its HTML or SVG content model. Attributes in this example: x="120", y="40", width="40", height="60", fill="#16704a".

```html
<rect x="120" y="40" width="40" height="60" fill="#16704a"/>
```

## Watch for this

Keep text alternatives consistent with meaningful image content. Decoration should not be announced twice.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
