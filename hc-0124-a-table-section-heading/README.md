# A table section heading

## Lesson mission

A section heading groups the report while the caption names its particular table.

## What this example does

A section heading groups the report while the caption names its particular table. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A table section heading: the required semantic element is present

## Your variation

Add a paragraph explaining the measurement.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a paragraph explaining the measurement.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: aria-labelledby="results".

```html
<section aria-labelledby="results">
<h2 id="results">Experiment results</h2>
<table>
<caption>Three trials</caption>
<tr>
<th>Trial</th>
<th>Score</th></tr>
<tr>
<td>1</td>
<td>8</td></tr>
</table>
</section>
```

### HTML line 2: <h2>

Introduce a major section beneath the main topic. Attributes in this example: id="results".

```html
<h2 id="results">Experiment results</h2>
```

### HTML line 3: <table>

Represent related row and column data, not decorative page layout.

```html
<table>
<caption>Three trials</caption>
<tr>
<th>Trial</th>
<th>Score</th></tr>
<tr>
<td>1</td>
<td>8</td></tr>
</table>
```

### HTML line 4: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>Three trials</caption>
```

### HTML line 5: <tr>

Create one table row.

```html
<tr>
<th>Trial</th>
<th>Score</th></tr>
```

### HTML line 6: <th>

Label data cells; scope or headers should express the relationship.

```html
<th>Trial</th>
```

### HTML line 7: <th>

Label data cells; scope or headers should express the relationship.

```html
<th>Score</th>
```

### HTML line 8: <tr>

Create one table row.

```html
<tr>
<td>1</td>
<td>8</td></tr>
```

## Watch for this

Preserve header relationships when changing spans or columns. Do not use a data table for page composition.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
