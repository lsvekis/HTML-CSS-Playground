# An intentional local token override

## Lesson mission

Later declarations for the same custom property win at equal cascade priority.

## What this example does

Later declarations for the same custom property win at equal cascade priority. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

An intentional local token override: padding computes to 28px.

## Your variation

Remove the later override and predict the restored value.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Remove the later override and predict the restored value.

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

### CSS line 15: --space: 12px

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "12px". Compare its contribution with the other declarations in this rule.

```css
--space: 12px
```

### CSS line 16: --space: 28px

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "28px". Compare its contribution with the other declarations in this rule.

```css
--space: 28px
```

### CSS line 17: padding: var(--space)

Reserve interior space between the content and its border. Here the source value is "var(--space)". Later declarations for the same custom property win at equal cascade priority.

```css
padding: var(--space)
```

## Watch for this

Padding is inside the border; margin is outside. A fixed content-box width adds padding to the outer size.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
