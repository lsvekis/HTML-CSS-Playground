# The smaller line length

## Lesson mission

A maximum may itself be chosen by a math function.

## What this example does

A maximum may itself be chosen by a math function. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

The smaller line length: max-width computes to min(240px, 100%).

## Your variation

Make the parent narrower than the maximum.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Make the parent narrower than the maximum.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <main>

Identify the primary content of this preview. Attributes in this example: class="demo".

```html
<main class="demo">
<div style="width:320px">
<article class="target">A fixed-width parent makes the math observable.</article>
</div>
</main>
```

### HTML line 2: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: style="width:320px".

```html
<div style="width:320px">
<article class="target">A fixed-width parent makes the math observable.</article>
</div>
```

### HTML line 3: <article>

Represent independently meaningful content. Attributes in this example: class="target".

```html
<article class="target">A fixed-width parent makes the math observable.</article>
```

### CSS line 15: max-width: min(240px, 100%)

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "min(240px, 100%)". A maximum may itself be chosen by a math function.

```css
max-width: min(240px, 100%)
```

## Watch for this

A fallback is used for an unavailable variable, not as a universal recovery from every invalid substituted value.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
