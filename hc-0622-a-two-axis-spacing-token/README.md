# A two-axis spacing token

## Lesson mission

Separate axis tokens document why two spacing values differ.

## What this example does

Separate axis tokens document why two spacing values differ. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A two-axis spacing token: padding computes to 12px 24px.

## Your variation

Swap the values and inspect the box.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Swap the values and inspect the box.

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

### CSS line 15: --block: 12px

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "12px". Compare its contribution with the other declarations in this rule.

```css
--block: 12px
```

### CSS line 16: --inline: 24px

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "24px". Compare its contribution with the other declarations in this rule.

```css
--inline: 24px
```

### CSS line 17: padding: var(--block) var(--inline)

Reserve interior space between the content and its border. Here the source value is "var(--block) var(--inline)". Separate axis tokens document why two spacing values differ.

```css
padding: var(--block) var(--inline)
```

## Watch for this

Padding is inside the border; margin is outside. A fixed content-box width adds padding to the outer size.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
