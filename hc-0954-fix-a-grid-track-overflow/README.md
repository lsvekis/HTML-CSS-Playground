# Fix a grid track overflow

## Lesson mission

Zero-minimum fractional tracks avoid an automatic min-content floor.

## What this example does

Zero-minimum fractional tracks avoid an automatic min-content floor. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Fix a grid track overflow: grid-template-columns does not compute to none.

## Your variation

Repair the Starter first, then: Compare with plain 1fr tracks.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Repair the Starter first, then: Compare with plain 1fr tracks.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <main>

Identify the primary content of this preview. Attributes in this example: class="demo target".

```html
<main class="demo target">
<article class="item">First region</article>
<article class="item">Second region with long content</article>
</main>
```

### HTML line 2: <article>

Represent independently meaningful content. Attributes in this example: class="item".

```html
<article class="item">First region</article>
```

### HTML line 3: <article>

Represent independently meaningful content. Attributes in this example: class="item".

```html
<article class="item">Second region with long content</article>
```

### CSS line 15: max-width: 680px

This declaration belongs to .panel; inspect whether that selector or condition currently matches. Here the source value is "680px". Compare its contribution with the other declarations in this rule.

```css
max-width: 680px
```

### CSS line 16: padding: 20px

Reserve interior space between the content and its border. Here the source value is "20px". Compare its contribution with the other declarations in this rule.

```css
padding: 20px
```

### CSS line 17: border: 1px solid #94a3b8

Define boundary ink that can contribute to the box dimensions. Here the source value is "1px solid #94a3b8". Compare its contribution with the other declarations in this rule.

```css
border: 1px solid #94a3b8
```

### CSS line 18: border-radius: 12px

Define boundary ink that can contribute to the box dimensions. Here the source value is "12px". Compare its contribution with the other declarations in this rule.

```css
border-radius: 12px
```

### CSS line 22: display: grid

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "grid". Compare its contribution with the other declarations in this rule.

```css
display: grid
```

### CSS line 23: width: 300px

Set an inline physical size; box-sizing determines what the declared length includes. Here the source value is "300px". Compare its contribution with the other declarations in this rule.

```css
width: 300px
```

### CSS line 24: gap: 8px

Reserve gutters between layout items without adding exterior edge spacing. Here the source value is "8px". Compare its contribution with the other declarations in this rule.

```css
gap: 8px
```

### CSS line 28: grid-template-columns: minmax(0,1fr) minmax(0,1fr)

Define two-dimensional tracks or place an item relative to track lines. Here the source value is "minmax(0,1fr) minmax(0,1fr)". Zero-minimum fractional tracks avoid an automatic min-content floor.

```css
grid-template-columns: minmax(0,1fr) minmax(0,1fr)
```

## Watch for this

Long unbroken content can force an automatic minimum wider than the available track. Consider minmax(0,1fr) where appropriate.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
