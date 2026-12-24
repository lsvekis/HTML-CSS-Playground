# A decorative SVG

## Lesson mission

A redundant decorative icon can be hidden from assistive technology when adjacent text conveys its meaning.

## What this example does

A redundant decorative icon can be hidden from assistive technology when adjacent text conveys its meaning. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A decorative SVG: the required semantic element is present

## Your variation

Explain when the icon would instead need its own name.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Explain when the icon would instead need its own name.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>
<svg aria-hidden="true" viewBox="0 0 20 20" width="20" height="20">
<circle cx="10" cy="10" r="8" fill="#16704a"/></svg> Lesson ready</p>
```

### HTML line 2: <svg>

Define local vector artwork with an appropriate accessible name when meaningful. Attributes in this example: aria-hidden="true", viewBox="0 0 20 20", width="20", height="20".

```html
<svg aria-hidden="true" viewBox="0 0 20 20" width="20" height="20">
<circle cx="10" cy="10" r="8" fill="#16704a"/></svg>
```

### HTML line 3: <circle>

Use this native element according to its HTML or SVG content model. Attributes in this example: cx="10", cy="10", r="8", fill="#16704a".

```html
<circle cx="10" cy="10" r="8" fill="#16704a"/>
```

## Watch for this

Keep text alternatives consistent with meaningful image content. Decoration should not be announced twice.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
