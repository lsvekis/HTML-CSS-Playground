# A theme ink token

## Lesson mission

A named ink token separates a theme decision from its consumers.

## What this example does

A named ink token separates a theme decision from its consumers. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A theme ink token: color computes to rgb(36, 79, 156).

## Your variation

Use the token on a border as well.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use the token on a border as well.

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

### CSS line 15: --ink: #244f9c

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "#244f9c". Compare its contribution with the other declarations in this rule.

```css
--ink: #244f9c
```

### CSS line 16: color: var(--ink)

Choose text ink; compare it with the actual background. Here the source value is "var(--ink)". A named ink token separates a theme decision from its consumers.

```css
color: var(--ink)
```

## Watch for this

A computed color alone does not establish readable contrast against the actual background.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
