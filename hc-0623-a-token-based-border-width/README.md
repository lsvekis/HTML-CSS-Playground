# A token-based border width

## Lesson mission

A token can supply the width component of a shorthand.

## What this example does

A token can supply the width component of a shorthand. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A token-based border width: border-top-width computes to 3px.

## Your variation

Change stroke while keeping the border color.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change stroke while keeping the border color.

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

### CSS line 15: --stroke: 3px

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "3px". Compare its contribution with the other declarations in this rule.

```css
--stroke: 3px
```

### CSS line 16: border: var(--stroke) solid #244f9c

Define boundary ink that can contribute to the box dimensions. Here the source value is "var(--stroke) solid #244f9c". Compare its contribution with the other declarations in this rule.

```css
border: var(--stroke) solid #244f9c
```

## Watch for this

A fallback is used for an unavailable variable, not as a universal recovery from every invalid substituted value.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
