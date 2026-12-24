# Dates inside a table

## Lesson mission

A date cell can contain a time element with a machine-readable value.

## What this example does

A date cell can contain a time element with a machine-readable value. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Dates inside a table: the required semantic element is present

## Your variation

Keep the visible date synchronized with datetime.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Keep the visible date synchronized with datetime.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <table>

Represent related row and column data, not decorative page layout.

```html
<table>
<caption>Review dates</caption>
<tr>
<th>Item</th>
<th>Date</th></tr>
<tr>
<td>Card</td>
<td>
<time datetime="2026-04-03">3 April</time></td></tr>
</table>
```

### HTML line 2: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>Review dates</caption>
```

### HTML line 3: <tr>

Create one table row.

```html
<tr>
<th>Item</th>
<th>Date</th></tr>
```

### HTML line 4: <th>

Label data cells; scope or headers should express the relationship.

```html
<th>Item</th>
```

### HTML line 5: <th>

Label data cells; scope or headers should express the relationship.

```html
<th>Date</th>
```

### HTML line 6: <tr>

Create one table row.

```html
<tr>
<td>Card</td>
<td>
<time datetime="2026-04-03">3 April</time></td></tr>
```

### HTML line 7: <td>

Contain one data value or an explicitly named interactive control.

```html
<td>Card</td>
```

### HTML line 8: <td>

Contain one data value or an explicitly named interactive control.

```html
<td>
<time datetime="2026-04-03">3 April</time></td>
```

## Watch for this

Preserve header relationships when changing spans or columns. Do not use a data table for page composition.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
