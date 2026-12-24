# A code example table

## Lesson mission

Code semantics remain appropriate inside table cells containing technical names.

## What this example does

Code semantics remain appropriate inside table cells containing technical names. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A code example table: the required semantic element is present

## Your variation

Add a second property with its purpose.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a second property with its purpose.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <table>

Represent related row and column data, not decorative page layout.

```html
<table>
<caption>CSS terms</caption>
<tr>
<th>Property</th>
<th>Purpose</th></tr>
<tr>
<td>
<code>gap</code></td>
<td>Space between layout items</td></tr>
</table>
```

### HTML line 2: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>CSS terms</caption>
```

### HTML line 3: <tr>

Create one table row.

```html
<tr>
<th>Property</th>
<th>Purpose</th></tr>
```

### HTML line 4: <th>

Label data cells; scope or headers should express the relationship.

```html
<th>Property</th>
```

### HTML line 5: <th>

Label data cells; scope or headers should express the relationship.

```html
<th>Purpose</th>
```

### HTML line 6: <tr>

Create one table row.

```html
<tr>
<td>
<code>gap</code></td>
<td>Space between layout items</td></tr>
```

### HTML line 7: <td>

Contain one data value or an explicitly named interactive control.

```html
<td>
<code>gap</code></td>
```

### HTML line 8: <code>

Identify technical source or vocabulary within the document.

```html
<code>gap</code>
```

## Watch for this

Preserve header relationships when changing spans or columns. Do not use a data table for page composition.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
