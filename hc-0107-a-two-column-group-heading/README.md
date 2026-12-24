# A two-column group heading

## Lesson mission

Colspan lets one heading cover two related columns.

## What this example does

Colspan lets one heading cover two related columns. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A two-column group heading: the required semantic element is present

## Your variation

Add a second day with two columns.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a second day with two columns.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <table>

Represent related row and column data, not decorative page layout.

```html
<table>
<caption>Weekly plan</caption>
<tr>
<th colspan="2" scope="colgroup">Monday</th></tr>
<tr>
<th scope="col">Morning</th>
<th scope="col">Afternoon</th></tr>
<tr>
<td>Read</td>
<td>Build</td></tr>
</table>
```

### HTML line 2: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>Weekly plan</caption>
```

### HTML line 3: <tr>

Create one table row.

```html
<tr>
<th colspan="2" scope="colgroup">Monday</th></tr>
```

### HTML line 4: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: colspan="2", scope="colgroup".

```html
<th colspan="2" scope="colgroup">Monday</th>
```

### HTML line 5: <tr>

Create one table row.

```html
<tr>
<th scope="col">Morning</th>
<th scope="col">Afternoon</th></tr>
```

### HTML line 6: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="col".

```html
<th scope="col">Morning</th>
```

### HTML line 7: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="col".

```html
<th scope="col">Afternoon</th>
```

### HTML line 8: <tr>

Create one table row.

```html
<tr>
<td>Read</td>
<td>Build</td></tr>
```

## Watch for this

Preserve header relationships when changing spans or columns. Do not use a data table for page composition.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
