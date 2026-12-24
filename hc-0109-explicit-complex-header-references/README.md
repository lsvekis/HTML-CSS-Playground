# Explicit complex-header references

## Lesson mission

Headers references explicit header IDs when relationships need more than simple row and column scope.

## What this example does

Headers references explicit header IDs when relationships need more than simple row and column scope. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Explicit complex-header references: the required semantic element is present

## Your variation

Keep every referenced ID unique and present.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Keep every referenced ID unique and present.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <table>

Represent related row and column data, not decorative page layout.

```html
<table>
<caption>Two measures</caption>
<tr>
<th id="person">Person</th>
<th id="hours">Hours</th></tr>
<tr>
<th id="maya">Maya</th>
<td headers="maya hours">3</td></tr>
</table>
```

### HTML line 2: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>Two measures</caption>
```

### HTML line 3: <tr>

Create one table row.

```html
<tr>
<th id="person">Person</th>
<th id="hours">Hours</th></tr>
```

### HTML line 4: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: id="person".

```html
<th id="person">Person</th>
```

### HTML line 5: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: id="hours".

```html
<th id="hours">Hours</th>
```

### HTML line 6: <tr>

Create one table row.

```html
<tr>
<th id="maya">Maya</th>
<td headers="maya hours">3</td></tr>
```

### HTML line 7: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: id="maya".

```html
<th id="maya">Maya</th>
```

### HTML line 8: <td>

Contain one data value or an explicitly named interactive control. Attributes in this example: headers="maya hours".

```html
<td headers="maya hours">3</td>
```

## Watch for this

Preserve header relationships when changing spans or columns. Do not use a data table for page composition.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
