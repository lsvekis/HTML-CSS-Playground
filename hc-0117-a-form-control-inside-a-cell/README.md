# A form control inside a cell

## Lesson mission

An input in a table cell needs a usable name rather than relying only on visual column position.

## What this example does

An input in a table cell needs a usable name rather than relying only on visual column position. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A form control inside a cell: the required semantic element is present

## Your variation

Add another task with a distinct input name.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add another task with a distinct input name.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <table>

Represent related row and column data, not decorative page layout.

```html
<table>
<caption>Practice estimate</caption>
<tr>
<th>Task</th>
<th>Hours</th></tr>
<tr>
<th scope="row">Build form</th>
<td>
<input aria-label="Build form hours" type="number" value="2" min="0"></td></tr>
</table>
```

### HTML line 2: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>Practice estimate</caption>
```

### HTML line 3: <tr>

Create one table row.

```html
<tr>
<th>Task</th>
<th>Hours</th></tr>
```

### HTML line 4: <th>

Label data cells; scope or headers should express the relationship.

```html
<th>Task</th>
```

### HTML line 5: <th>

Label data cells; scope or headers should express the relationship.

```html
<th>Hours</th>
```

### HTML line 6: <tr>

Create one table row.

```html
<tr>
<th scope="row">Build form</th>
<td>
<input aria-label="Build form hours" type="number" value="2" min="0"></td></tr>
```

### HTML line 7: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="row".

```html
<th scope="row">Build form</th>
```

### HTML line 8: <td>

Contain one data value or an explicitly named interactive control.

```html
<td>
<input aria-label="Build form hours" type="number" value="2" min="0"></td>
```

## Watch for this

Preserve header relationships when changing spans or columns. Do not use a data table for page composition.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
