# Allow intrinsic width shrink

## Lesson mission

A zero minimum allows long content to shrink within a flex item.

## What this example does

A zero minimum allows long content to shrink within a flex item. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Allow intrinsic width shrink: min-width computes to 0px.

## Your variation

Add a long unbroken word and overflow-wrap.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a long unbroken word and overflow-wrap.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <main>

Identify the primary content of this preview. Attributes in this example: class="demo".

```html
<main class="demo">
<div style="display:flex;width:300px;min-height:150px;gap:8px">
<div class="item target">Target</div>
<div class="item">Neighbor</div>
<div class="item">Other</div>
</div>
</main>
```

### HTML line 2: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: style="display:flex;width:300px;min-height:150px;gap:8px".

```html
<div style="display:flex;width:300px;min-height:150px;gap:8px">
<div class="item target">Target</div>
<div class="item">Neighbor</div>
<div class="item">Other</div>
</div>
```

### HTML line 3: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="item target".

```html
<div class="item target">Target</div>
```

### HTML line 4: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="item".

```html
<div class="item">Neighbor</div>
```

### HTML line 5: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="item".

```html
<div class="item">Other</div>
```

### CSS line 15: min-width: 0

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "0". A zero minimum allows long content to shrink within a flex item.

```css
min-width: 0
```

## Watch for this

The illustrated min-width rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
