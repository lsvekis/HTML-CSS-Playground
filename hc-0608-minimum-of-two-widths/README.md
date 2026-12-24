# Minimum of two widths

## Lesson mission

Min chooses the smallest resolved argument and prevents exceeding the available width.

## What this example does

Min chooses the smallest resolved argument and prevents exceeding the available width. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Minimum of two widths: width computes to 200px.

## Your variation

Shrink the parent below 200 pixels.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Shrink the parent below 200 pixels.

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

### CSS line 15: width: min(200px, 100%)

Set an inline physical size; box-sizing determines what the declared length includes. Here the source value is "min(200px, 100%)". Min chooses the smallest resolved argument and prevents exceeding the available width.

```css
width: min(200px, 100%)
```

## Watch for this

Check box-sizing, padding and intrinsic minimum sizes before assuming a declared width equals the visible outer width.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
