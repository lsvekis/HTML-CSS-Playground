# Set a grid item stack level

## Lesson mission

Grid items can use z-index without separate positioning.

## What this example does

Grid items can use z-index without separate positioning. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Set a grid item stack level: z-index computes to 2.

## Your variation

Overlap two grid items and inspect their paint order.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Overlap two grid items and inspect their paint order.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <main>

Identify the primary content of this preview. Attributes in this example: class="demo".

```html
<main class="demo">
<div style="display:grid;grid-template-columns:repeat(3,80px);grid-template-rows:repeat(3,60px);gap:8px">
<div class="target item">Target</div>
<div class="item">B</div>
<div class="item">C</div>
</div>
</main>
```

### HTML line 2: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: style="display:grid;grid-template-columns:repeat(3,80px);grid-template-rows:repeat(3,60px);gap:8px".

```html
<div style="display:grid;grid-template-columns:repeat(3,80px);grid-template-rows:repeat(3,60px);gap:8px">
<div class="target item">Target</div>
<div class="item">B</div>
<div class="item">C</div>
</div>
```

### HTML line 3: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="target item".

```html
<div class="target item">Target</div>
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

### CSS line 15: z-index: 2

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "2". Grid items can use z-index without separate positioning.

```css
z-index: 2
```

## Watch for this

The illustrated z-index rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
