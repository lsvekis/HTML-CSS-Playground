# Space between flex items

## Lesson mission

Space-between puts free space between items without outer free-space gaps.

## What this example does

Space-between puts free space between items without outer free-space gaps. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Space between flex items: justify-content computes to space-between.

## Your variation

Compare with a fixed gap value.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Compare with a fixed gap value.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <main>

Identify the primary content of this preview. Attributes in this example: class="demo".

```html
<main class="demo">
<div class="target" style="width:300px;min-height:180px">
<div class="item">A</div>
<div class="item">B</div>
<div class="item">C</div>
</div>
</main>
```

### HTML line 2: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="target", style="width:300px;min-height:180px".

```html
<div class="target" style="width:300px;min-height:180px">
<div class="item">A</div>
<div class="item">B</div>
<div class="item">C</div>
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

### CSS line 15: display: flex

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "flex". Compare its contribution with the other declarations in this rule.

```css
display: flex
```

### CSS line 16: flex-wrap: wrap

Configure a one-dimensional layout or the way one item shares available space. Here the source value is "wrap". Compare its contribution with the other declarations in this rule.

```css
flex-wrap: wrap
```

### CSS line 20: justify-content: space-between

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "space-between". Space-between puts free space between items without outer free-space gaps.

```css
justify-content: space-between
```

## Watch for this

This aligns free space on the main or inline axis. It is not interchangeable with align-items.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
