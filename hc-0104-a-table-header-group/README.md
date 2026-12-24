# A table header group

## Lesson mission

Thead groups header rows separately from the data body.

## What this example does

Thead groups header rows separately from the data body. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A table header group: the required semantic element is present

## Your variation

Inspect how the header structure differs from a styled first data row.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Inspect how the header structure differs from a styled first data row.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <table>

Represent related row and column data, not decorative page layout.

```html
<table>
<caption>Header and data groups</caption>
<thead>
<tr>
<th scope="col">Topic</th>
<th scope="col">Count</th></tr>
</thead>
<tbody>
<tr>
<td>Grid</td>
<td>4</td></tr>
</tbody>
</table>
```

### HTML line 2: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>Header and data groups</caption>
```

### HTML line 3: <thead>

Group table header rows.

```html
<thead>
<tr>
<th scope="col">Topic</th>
<th scope="col">Count</th></tr>
</thead>
```

### HTML line 4: <tr>

Create one table row.

```html
<tr>
<th scope="col">Topic</th>
<th scope="col">Count</th></tr>
```

### HTML line 5: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="col".

```html
<th scope="col">Topic</th>
```

### HTML line 6: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="col".

```html
<th scope="col">Count</th>
```

### HTML line 8: <tbody>

Group related table data rows.

```html
<tbody>
<tr>
<td>Grid</td>
<td>4</td></tr>
</tbody>
```

### HTML line 9: <tr>

Create one table row.

```html
<tr>
<td>Grid</td>
<td>4</td></tr>
```

## Watch for this

Preserve header relationships when changing spans or columns. Do not use a data table for page composition.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
