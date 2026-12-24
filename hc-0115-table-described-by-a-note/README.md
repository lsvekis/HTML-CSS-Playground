# Table described by a note

## Lesson mission

A description reference adds context without replacing the table caption.

## What this example does

A description reference adds context without replacing the table caption. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Table described by a note: the required semantic element is present

## Your variation

Add a second description ID and verify both exist.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a second description ID and verify both exist.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: id="note".

```html
<p id="note">All counts are fictional.</p>
```

### HTML line 2: <table>

Represent related row and column data, not decorative page layout. Attributes in this example: aria-describedby="note".

```html
<table aria-describedby="note">
<caption>Counts</caption>
<tr>
<th>Ready</th>
<td>4</td></tr>
</table>
```

### HTML line 3: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>Counts</caption>
```

### HTML line 4: <tr>

Create one table row.

```html
<tr>
<th>Ready</th>
<td>4</td></tr>
```

### HTML line 5: <th>

Label data cells; scope or headers should express the relationship.

```html
<th>Ready</th>
```

### HTML line 6: <td>

Contain one data value or an explicitly named interactive control.

```html
<td>4</td>
```

## Watch for this

Preserve header relationships when changing spans or columns. Do not use a data table for page composition.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
