# A plain key-value table

## Lesson mission

Each row header labels a setting value; this differs from a decorative page layout table.

## What this example does

Each row header labels a setting value; this differs from a decorative page layout table. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A plain key-value table: the required semantic element is present

## Your variation

Explain when a definition list would be simpler.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Explain when a definition list would be simpler.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <table>

Represent related row and column data, not decorative page layout.

```html
<table>
<caption>Build settings</caption>
<tbody>
<tr>
<th scope="row">Theme</th>
<td>Light</td></tr>
<tr>
<th scope="row">Width</th>
<td>Responsive</td></tr>
</tbody>
</table>
```

### HTML line 2: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>Build settings</caption>
```

### HTML line 3: <tbody>

Group related table data rows.

```html
<tbody>
<tr>
<th scope="row">Theme</th>
<td>Light</td></tr>
<tr>
<th scope="row">Width</th>
<td>Responsive</td></tr>
</tbody>
```

### HTML line 4: <tr>

Create one table row.

```html
<tr>
<th scope="row">Theme</th>
<td>Light</td></tr>
```

### HTML line 5: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="row".

```html
<th scope="row">Theme</th>
```

### HTML line 6: <td>

Contain one data value or an explicitly named interactive control.

```html
<td>Light</td>
```

### HTML line 7: <tr>

Create one table row.

```html
<tr>
<th scope="row">Width</th>
<td>Responsive</td></tr>
```

### HTML line 8: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="row".

```html
<th scope="row">Width</th>
```

## Watch for this

Preserve header relationships when changing spans or columns. Do not use a data table for page composition.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
