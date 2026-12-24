# Switch decoration below 600px

## Lesson mission

A width media query changes text-decoration-line at one explicit breakpoint. The reference includes both narrow and wide expectations.

## What this example does

A width media query changes text-decoration-line at one explicit breakpoint. The reference includes both narrow and wide expectations. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Above 600px: text-decoration-line uses underline.
At 600px or below: text-decoration-line uses none.

## Your variation

Compare 375px and 800px previews, then move the breakpoint and update your prediction.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Compare 375px and 800px previews, then move the breakpoint and update your prediction.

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

### CSS line 16: gap: 20px

Reserve gutters between layout items without adding exterior edge spacing. Here the source value is "20px". Compare its contribution with the other declarations in this rule.

```css
gap: 20px
```

### CSS line 17: border: 2px solid #64748b

Define boundary ink that can contribute to the box dimensions. Here the source value is "2px solid #64748b". Compare its contribution with the other declarations in this rule.

```css
border: 2px solid #64748b
```

### CSS line 18: text-decoration-line: underline

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "underline". A width media query changes text-decoration-line at one explicit breakpoint. The reference includes both narrow and wide expectations.

```css
text-decoration-line: underline
```

### CSS line 23: text-decoration-line: none

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "none". A width media query changes text-decoration-line at one explicit breakpoint. The reference includes both narrow and wide expectations.

```css
text-decoration-line: none
```

## Watch for this

The reported CSS viewport controls the media query. A visually zoomed preview is not the same as editing its breakpoint.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
