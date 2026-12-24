# An inline flex container

## Lesson mission

Inline-flex participates as an inline-level box while laying out its children with flex.

## What this example does

Inline-flex participates as an inline-level box while laying out its children with flex. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

An inline flex container: display computes to inline-flex.

## Your variation

Compare its surrounding text flow with flex.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Compare its surrounding text flow with flex.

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

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "flex". Inline-flex participates as an inline-level box while laying out its children with flex.

```css
display: flex
```

### CSS line 16: flex-wrap: wrap

Configure a one-dimensional layout or the way one item shares available space. Here the source value is "wrap". Compare its contribution with the other declarations in this rule.

```css
flex-wrap: wrap
```

### CSS line 20: display: inline-flex

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "inline-flex". Inline-flex participates as an inline-level box while laying out its children with flex.

```css
display: inline-flex
```

## Watch for this

A layout mode affects direct children. Extra wrapper elements can change which boxes become grid or flex items.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
