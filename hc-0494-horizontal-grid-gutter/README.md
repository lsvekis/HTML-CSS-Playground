# Horizontal grid gutter

## Lesson mission

Column gap separates columns independently of rows.

## What this example does

Column gap separates columns independently of rows. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Horizontal grid gutter: column-gap computes to 20px.

## Your variation

Compare with row-gap.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Compare with row-gap.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <main>

Identify the primary content of this preview. Attributes in this example: class="demo".

```html
<main class="demo">
<div class="target" style="width:300px">
<div class="item">A</div>
<div class="item">B</div>
<div class="item">C</div>
<div class="item">D</div>
</div>
</main>
```

### HTML line 2: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="target", style="width:300px".

```html
<div class="target" style="width:300px">
<div class="item">A</div>
<div class="item">B</div>
<div class="item">C</div>
<div class="item">D</div>
</div>
```

### HTML line 3: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="item".

```html
<div class="item">A</div>
```

### HTML line 4: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="item".

```html
<div class="item">B</div>
```

### HTML line 5: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="item".

```html
<div class="item">C</div>
```

### HTML line 6: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="item".

```html
<div class="item">D</div>
```

### CSS line 15: display: grid

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "grid". Compare its contribution with the other declarations in this rule.

```css
display: grid
```

### CSS line 16: grid-template-columns: 1fr 1fr

Define two-dimensional tracks or place an item relative to track lines. Here the source value is "1fr 1fr". Compare its contribution with the other declarations in this rule.

```css
grid-template-columns: 1fr 1fr
```

### CSS line 20: column-gap: 20px

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "20px". Column gap separates columns independently of rows.

```css
column-gap: 20px
```

## Watch for this

The illustrated column-gap rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
