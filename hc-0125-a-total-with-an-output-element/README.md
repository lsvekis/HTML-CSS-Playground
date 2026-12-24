# A total with an output element

## Lesson mission

Output identifies a result value, but this static example does not calculate new totals automatically.

## What this example does

Output identifies a result value, but this static example does not calculate new totals automatically. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A total with an output element: the required semantic element is present

## Your variation

Explain what script would be needed to derive the output from editable inputs.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Explain what script would be needed to derive the output from editable inputs.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <table>

Represent related row and column data, not decorative page layout.

```html
<table>
<caption>Invoice example</caption>
<tr>
<th>Subtotal cents</th>
<td>2500</td></tr>
<tr>
<th>Total cents</th>
<td>
<output name="total">2500</output></td></tr>
</table>
```

### HTML line 2: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>Invoice example</caption>
```

### HTML line 3: <tr>

Create one table row.

```html
<tr>
<th>Subtotal cents</th>
<td>2500</td></tr>
```

### HTML line 4: <th>

Label data cells; scope or headers should express the relationship.

```html
<th>Subtotal cents</th>
```

### HTML line 5: <td>

Contain one data value or an explicitly named interactive control.

```html
<td>2500</td>
```

### HTML line 6: <tr>

Create one table row.

```html
<tr>
<th>Total cents</th>
<td>
<output name="total">2500</output></td></tr>
```

### HTML line 7: <th>

Label data cells; scope or headers should express the relationship.

```html
<th>Total cents</th>
```

### HTML line 8: <td>

Contain one data value or an explicitly named interactive control.

```html
<td>
<output name="total">2500</output></td>
```

## Watch for this

Preserve header relationships when changing spans or columns. Do not use a data table for page composition.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
