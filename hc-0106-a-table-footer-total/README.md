# A table footer total

## Lesson mission

Tfoot identifies a summary group such as a total.

## What this example does

Tfoot identifies a summary group such as a total. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A table footer total: the required semantic element is present

## Your variation

Change the inputs and update the authored total to match.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the inputs and update the authored total to match.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <table>

Represent related row and column data, not decorative page layout.

```html
<table>
<caption>Study hours</caption>
<thead>
<tr>
<th scope="col">Day</th>
<th scope="col">Hours</th></tr>
</thead>
<tbody>
<tr>
<th scope="row">Mon</th>
<td>2</td></tr>
<tr>
<th scope="row">Tue</th>
<td>3</td></tr>
</tbody>
<tfoot>
<tr>
<th scope="row">Total</th>
<td>5</td></tr>
</tfoot></table>
```

### HTML line 2: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>Study hours</caption>
```

### HTML line 3: <thead>

Group table header rows.

```html
<thead>
<tr>
<th scope="col">Day</th>
<th scope="col">Hours</th></tr>
</thead>
```

### HTML line 4: <tr>

Create one table row.

```html
<tr>
<th scope="col">Day</th>
<th scope="col">Hours</th></tr>
```

### HTML line 5: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="col".

```html
<th scope="col">Day</th>
```

### HTML line 6: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="col".

```html
<th scope="col">Hours</th>
```

### HTML line 8: <tbody>

Group related table data rows.

```html
<tbody>
<tr>
<th scope="row">Mon</th>
<td>2</td></tr>
<tr>
<th scope="row">Tue</th>
<td>3</td></tr>
</tbody>
```

### HTML line 9: <tr>

Create one table row.

```html
<tr>
<th scope="row">Mon</th>
<td>2</td></tr>
```

## Watch for this

Preserve header relationships when changing spans or columns. Do not use a data table for page composition.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
