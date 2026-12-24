# A named table caption

## Lesson mission

A caption names the data and scope clarifies header relationships.

## What this example does

A caption names the data and scope clarifies header relationships. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A named table caption: the required semantic element is present

## Your variation

Add a row and keep all headers meaningful.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a row and keep all headers meaningful.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <table>

Represent related row and column data, not decorative page layout.

```html
<table>
<caption>Fictional practice scores</caption>
<tr>
<th scope="col">Name</th>
<th scope="col">Score</th></tr>
<tr>
<th scope="row">Maya</th>
<td>8</td></tr>
</table>
```

### HTML line 2: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>Fictional practice scores</caption>
```

### HTML line 3: <tr>

Create one table row.

```html
<tr>
<th scope="col">Name</th>
<th scope="col">Score</th></tr>
```

### HTML line 4: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="col".

```html
<th scope="col">Name</th>
```

### HTML line 5: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="col".

```html
<th scope="col">Score</th>
```

### HTML line 6: <tr>

Create one table row.

```html
<tr>
<th scope="row">Maya</th>
<td>8</td></tr>
```

### HTML line 7: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="row".

```html
<th scope="row">Maya</th>
```

### HTML line 8: <td>

Contain one data value or an explicitly named interactive control.

```html
<td>8</td>
```

## Watch for this

Automated checks cover only specific issues. Keyboard, zoom, screen-reader and contrast review remain necessary.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
