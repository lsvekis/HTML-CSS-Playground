# A fixed table layout

## Lesson mission

Fixed table layout uses declared sizing rather than content measuring for every column.

## What this example does

Fixed table layout uses declared sizing rather than content measuring for every column. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A fixed table layout: table-layout computes to fixed.

## Your variation

Change one presentation rule while preserving the written labels and underlying data.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change one presentation rule while preserving the written labels and underlying data.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: class="panel".

```html
<section class="panel">
<table class="target">
<caption>Fictional practice results</caption>
<thead>
<tr>
<th scope="col">Topic</th>
<th scope="col">Count</th></tr>
</thead>
<tbody>
<tr>
<th scope="row">HTML</th>
<td>12</td></tr>
<tr>
<th scope="row">CSS</th>
<td>18</td></tr>
</tbody>
<tfoot>
<tr>
<th scope="row">Total</th>
<td>30</td></tr>
</tfoot></table>
<p class="source">Source: authored local sample.</p></sectio
```

### HTML line 2: <table>

Represent related row and column data, not decorative page layout. Attributes in this example: class="target".

```html
<table class="target">
<caption>Fictional practice results</caption>
<thead>
<tr>
<th scope="col">Topic</th>
<th scope="col">Count</th></tr>
</thead>
<tbody>
<tr>
<th scope="row">HTML</th>
<td>12</td></tr>
<tr>
<th scope="row">CSS</th>
<td>18</td></tr>
</tbody>
<tfoot>
<tr>
<th scope="row">Total</th>
<td>30</td></tr>
</tfoot></table>
```

### HTML line 3: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>Fictional practice results</caption>
```

### HTML line 4: <thead>

Group table header rows.

```html
<thead>
<tr>
<th scope="col">Topic</th>
<th scope="col">Count</th></tr>
</thead>
```

### HTML line 5: <tr>

Create one table row.

```html
<tr>
<th scope="col">Topic</th>
<th scope="col">Count</th></tr>
```

### HTML line 6: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="col".

```html
<th scope="col">Topic</th>
```

### HTML line 7: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="col".

```html
<th scope="col">Count</th>
```

### HTML line 9: <tbody>

Group related table data rows.

```html
<tbody>
<tr>
<th scope="row">HTML</th>
<td>12</td></tr>
<tr>
<th scope="row">CSS</th>
<td>18</td></tr>
</tbody>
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

### CSS line 31: table-layout: fixed

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "fixed". Fixed table layout uses declared sizing rather than content measuring for every column.

```css
table-layout: fixed
```

## Watch for this

The illustrated table-layout rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
