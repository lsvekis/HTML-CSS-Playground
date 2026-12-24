# Column styling hook

## Lesson mission

Colgroup provides structural column hooks for the limited properties columns support.

## What this example does

Colgroup provides structural column hooks for the limited properties columns support. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Column styling hook: the required semantic element is present

## Your variation

Style the amount column background with CSS.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Style the amount column background with CSS.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <table>

Represent related row and column data, not decorative page layout.

```html
<table>
<caption>Small inventory</caption>
<colgroup>
<col>
<col class="amount"></colgroup>
<tr>
<th>Item</th>
<th>Count</th></tr>
<tr>
<td>Books</td>
<td>12</td></tr>
</table>
```

### HTML line 2: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>Small inventory</caption>
```

### HTML line 3: <colgroup>

Use this native element according to its HTML or SVG content model.

```html
<colgroup>
<col>
<col class="amount"></colgroup>
```

### HTML line 4: <col>

Use this native element according to its HTML or SVG content model.

```html
<col>
```

### HTML line 5: <col>

Use this native element according to its HTML or SVG content model. Attributes in this example: class="amount".

```html
<col class="amount">
```

### HTML line 6: <tr>

Create one table row.

```html
<tr>
<th>Item</th>
<th>Count</th></tr>
```

### HTML line 7: <th>

Label data cells; scope or headers should express the relationship.

```html
<th>Item</th>
```

### HTML line 8: <th>

Label data cells; scope or headers should express the relationship.

```html
<th>Count</th>
```

## Watch for this

Preserve header relationships when changing spans or columns. Do not use a data table for page composition.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
