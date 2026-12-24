# A row-spanning category

## Lesson mission

Rowspan connects one category cell with multiple rows; the rowgroup scope names that relationship.

## What this example does

Rowspan connects one category cell with multiple rows; the rowgroup scope names that relationship. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A row-spanning category: the required semantic element is present

## Your variation

Extend the group to three exercises and update rowspan.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Extend the group to three exercises and update rowspan.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <table>

Represent related row and column data, not decorative page layout.

```html
<table>
<caption>Practice sessions</caption>
<tr>
<th scope="col">Topic</th>
<th scope="col">Exercise</th></tr>
<tr>
<th rowspan="2" scope="rowgroup">Layout</th>
<td>Flexbox</td></tr>
<tr>
<td>Grid</td></tr>
</table>
```

### HTML line 2: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>Practice sessions</caption>
```

### HTML line 3: <tr>

Create one table row.

```html
<tr>
<th scope="col">Topic</th>
<th scope="col">Exercise</th></tr>
```

### HTML line 4: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="col".

```html
<th scope="col">Topic</th>
```

### HTML line 5: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="col".

```html
<th scope="col">Exercise</th>
```

### HTML line 6: <tr>

Create one table row.

```html
<tr>
<th rowspan="2" scope="rowgroup">Layout</th>
<td>Flexbox</td></tr>
```

### HTML line 7: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: rowspan="2", scope="rowgroup".

```html
<th rowspan="2" scope="rowgroup">Layout</th>
```

### HTML line 8: <td>

Contain one data value or an explicitly named interactive control.

```html
<td>Flexbox</td>
```

## Watch for this

Preserve header relationships when changing spans or columns. Do not use a data table for page composition.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
