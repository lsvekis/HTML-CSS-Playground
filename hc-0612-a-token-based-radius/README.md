# A token-based radius

## Lesson mission

A radius token keeps related component corners consistent.

## What this example does

A radius token keeps related component corners consistent. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A token-based radius: border-radius computes to 12px.

## Your variation

Apply the token to a nested button.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Apply the token to a nested button.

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

### CSS line 15: --radius: 12px

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "12px". Compare its contribution with the other declarations in this rule.

```css
--radius: 12px
```

### CSS line 16: border-radius: var(--radius)

Define boundary ink that can contribute to the box dimensions. Here the source value is "var(--radius)". A radius token keeps related component corners consistent.

```css
border-radius: var(--radius)
```

## Watch for this

A radius changes the border and background shape but does not automatically clip overflowing child content.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
