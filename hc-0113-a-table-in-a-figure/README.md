# A table in a figure

## Lesson mission

A figure caption can explain the context while the table retains its own name.

## What this example does

A figure caption can explain the context while the table retains its own name. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A table in a figure: the required semantic element is present

## Your variation

Avoid repeating the same sentence in both captions.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Avoid repeating the same sentence in both captions.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <figure>

Group self-contained media or data with a caption.

```html
<figure>
<table>
<caption>Sample result</caption>
<tr>
<th>Pass</th>
<td>8</td></tr>
</table>
<figcaption>Fictional data for a layout lesson.</figcaption></figure>
```

### HTML line 2: <table>

Represent related row and column data, not decorative page layout.

```html
<table>
<caption>Sample result</caption>
<tr>
<th>Pass</th>
<td>8</td></tr>
</table>
```

### HTML line 3: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>Sample result</caption>
```

### HTML line 4: <tr>

Create one table row.

```html
<tr>
<th>Pass</th>
<td>8</td></tr>
```

### HTML line 5: <th>

Label data cells; scope or headers should express the relationship.

```html
<th>Pass</th>
```

### HTML line 6: <td>

Contain one data value or an explicitly named interactive control.

```html
<td>8</td>
```

### HTML line 8: <figcaption>

Explain the figure in visible text.

```html
<figcaption>Fictional data for a layout lesson.</figcaption>
```

## Watch for this

Preserve header relationships when changing spans or columns. Do not use a data table for page composition.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
