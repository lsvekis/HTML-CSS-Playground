# Two shares of free flex space

## Lesson mission

A larger grow factor matters relative to the sibling factors rather than assigning a fixed width.

## What this example does

A larger grow factor matters relative to the sibling factors rather than assigning a fixed width. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Two shares of free flex space: flex-grow computes to 2.

## Your variation

Compare factors one and two on neighboring items.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Compare factors one and two on neighboring items.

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

### CSS line 15: flex-grow: 2

Configure a one-dimensional layout or the way one item shares available space. Here the source value is "2". A larger grow factor matters relative to the sibling factors rather than assigning a fixed width.

```css
flex-grow: 2
```

## Watch for this

The illustrated flex-grow rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
