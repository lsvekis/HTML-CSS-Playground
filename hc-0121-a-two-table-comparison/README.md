# A two-table comparison

## Lesson mission

Separate captions distinguish comparison tables without merging unrelated cells.

## What this example does

Separate captions distinguish comparison tables without merging unrelated cells. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A two-table comparison: the required semantic element is present

## Your variation

Place the sections side by side using CSS Grid.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Place the sections side by side using CSS Grid.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <section>

Group a thematic region, usually with a meaningful heading.

```html
<section>
<h2>Before</h2>
<table>
<caption>Before correction</caption>
<tr>
<th>Count</th>
<td>3</td></tr>
</table>
</section>
```

### HTML line 2: <h2>

Introduce a major section beneath the main topic.

```html
<h2>Before</h2>
```

### HTML line 3: <table>

Represent related row and column data, not decorative page layout.

```html
<table>
<caption>Before correction</caption>
<tr>
<th>Count</th>
<td>3</td></tr>
</table>
```

### HTML line 4: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>Before correction</caption>
```

### HTML line 5: <tr>

Create one table row.

```html
<tr>
<th>Count</th>
<td>3</td></tr>
```

### HTML line 6: <th>

Label data cells; scope or headers should express the relationship.

```html
<th>Count</th>
```

### HTML line 7: <td>

Contain one data value or an explicitly named interactive control.

```html
<td>3</td>
```

### HTML line 10: <section>

Group a thematic region, usually with a meaningful heading.

```html
<section>
<h2>After</h2>
<table>
<caption>After correction</caption>
<tr>
<th>Count</th>
<td>4</td></tr>
</table>
</section>
```

## Watch for this

Preserve header relationships when changing spans or columns. Do not use a data table for page composition.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
