# Allow flex wrapping

## Lesson mission

Wrap lets items form additional flex lines when needed.

## What this example does

Wrap lets items form additional flex lines when needed. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Allow flex wrapping: flex-wrap computes to wrap.

## Your variation

Increase item widths to force a new line.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Increase item widths to force a new line.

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

Configure a one-dimensional layout or the way one item shares available space. Here the source value is "wrap". Wrap lets items form additional flex lines when needed.

```css
flex-wrap: wrap
```

### CSS line 20: flex-wrap: wrap

Configure a one-dimensional layout or the way one item shares available space. Here the source value is "wrap". Wrap lets items form additional flex lines when needed.

```css
flex-wrap: wrap
```

## Watch for this

Wrapping changes line formation; it does not fix an unbreakable child intrinsic minimum by itself.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
