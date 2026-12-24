# A baseline-aligned chart row

## Lesson mission

Bottom alignment makes different bar heights share a common baseline.

## What this example does

Bottom alignment makes different bar heights share a common baseline. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A baseline-aligned chart row: align-items computes to end.

## Your variation

Change one presentation rule while preserving the written labels and underlying data.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change one presentation rule while preserving the written labels and underlying data.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <figure>

Group self-contained media or data with a caption. Attributes in this example: class="panel".

```html
<figure class="panel">
<div class="chart">
<div class="bar target" aria-hidden="true"></div>
<div class="bar" style="height:50px" aria-hidden="true"></div>
</div>
<figcaption>Fictional counts: 8 and 5.</figcaption></figure>
```

### HTML line 2: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="chart".

```html
<div class="chart">
<div class="bar target" aria-hidden="true"></div>
<div class="bar" style="height:50px" aria-hidden="true"></div>
</div>
```

### HTML line 3: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="bar target", aria-hidden="true".

```html
<div class="bar target" aria-hidden="true"></div>
```

### HTML line 4: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="bar", style="height:50px", aria-hidden="true".

```html
<div class="bar" style="height:50px" aria-hidden="true"></div>
```

### HTML line 6: <figcaption>

Explain the figure in visible text.

```html
<figcaption>Fictional counts: 8 and 5.</figcaption>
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

### CSS line 22: border-collapse: separate

Define boundary ink that can contribute to the box dimensions. Here the source value is "separate". Compare its contribution with the other declarations in this rule.

```css
border-collapse: separate
```

### CSS line 26: padding: 8px

Reserve interior space between the content and its border. Here the source value is "8px". Compare its contribution with the other declarations in this rule.

```css
padding: 8px
```

### CSS line 27: text-align: left

This declaration belongs to th,td; inspect whether that selector or condition currently matches. Here the source value is "left". Compare its contribution with the other declarations in this rule.

```css
text-align: left
```

### CSS line 31: display: flex

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "flex". Compare its contribution with the other declarations in this rule.

```css
display: flex
```

### CSS line 32: gap: 16px

Reserve gutters between layout items without adding exterior edge spacing. Here the source value is "16px". Compare its contribution with the other declarations in this rule.

```css
gap: 16px
```

### CSS line 33: align-items: end

This declaration belongs to .chart; inspect whether that selector or condition currently matches. Here the source value is "end". Bottom alignment makes different bar heights share a common baseline.

```css
align-items: end
```

### CSS line 34: height: 120px

Set a physical block size; content can still overflow. Here the source value is "120px". Compare its contribution with the other declarations in this rule.

```css
height: 120px
```

### CSS line 38: width: 32px

Set an inline physical size; box-sizing determines what the declared length includes. Here the source value is "32px". Compare its contribution with the other declarations in this rule.

```css
width: 32px
```

### CSS line 39: height: 80px

Set a physical block size; content can still overflow. Here the source value is "80px". Compare its contribution with the other declarations in this rule.

```css
height: 80px
```

### CSS line 40: background: #244f9c

Set one or more surface layers and their placement. Here the source value is "#244f9c". Compare its contribution with the other declarations in this rule.

```css
background: #244f9c
```

### CSS line 44: align-items: end

This declaration belongs to .chart; inspect whether that selector or condition currently matches. Here the source value is "end". Bottom alignment makes different bar heights share a common baseline.

```css
align-items: end
```

## Watch for this

Compare item size with the available cross-axis area. A definite size can prevent stretching.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
