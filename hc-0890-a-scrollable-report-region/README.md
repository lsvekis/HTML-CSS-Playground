# A scrollable report region

## Lesson mission

Horizontal scroll preserves full table data in a constrained viewport.

## What this example does

Horizontal scroll preserves full table data in a constrained viewport. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A scrollable report region: overflow-x computes to auto.

## Your variation

Change one presentation rule while preserving the written labels and underlying data.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change one presentation rule while preserving the written labels and underlying data.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="panel target".

```html
<div class="panel target">
<table>
<caption>Workshop scores</caption>
<thead>
<tr>
<th scope="col">Learner</th>
<th scope="col">Score</th></tr>
</thead>
<tbody>
<tr>
<th scope="row">Maya</th>
<td>8</td></tr>
<tr>
<th scope="row">Jo</th>
<td>9</td></tr>
</tbody>
</table>
</div>
```

### HTML line 2: <table>

Represent related row and column data, not decorative page layout.

```html
<table>
<caption>Workshop scores</caption>
<thead>
<tr>
<th scope="col">Learner</th>
<th scope="col">Score</th></tr>
</thead>
<tbody>
<tr>
<th scope="row">Maya</th>
<td>8</td></tr>
<tr>
<th scope="row">Jo</th>
<td>9</td></tr>
</tbody>
</table>
```

### HTML line 3: <caption>

Name the table so its purpose is clear before interpreting values.

```html
<caption>Workshop scores</caption>
```

### HTML line 4: <thead>

Group table header rows.

```html
<thead>
<tr>
<th scope="col">Learner</th>
<th scope="col">Score</th></tr>
</thead>
```

### HTML line 5: <tr>

Create one table row.

```html
<tr>
<th scope="col">Learner</th>
<th scope="col">Score</th></tr>
```

### HTML line 6: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="col".

```html
<th scope="col">Learner</th>
```

### HTML line 7: <th>

Label data cells; scope or headers should express the relationship. Attributes in this example: scope="col".

```html
<th scope="col">Score</th>
```

### HTML line 9: <tbody>

Group related table data rows.

```html
<tbody>
<tr>
<th scope="row">Maya</th>
<td>8</td></tr>
<tr>
<th scope="row">Jo</th>
<td>9</td></tr>
</tbody>
```

### CSS line 15: max-width: 680px

This declaration belongs to .panel; inspect whether that selector or condition currently matches. Here the source value is "680px". Compare its contribution with the other declarations in this rule.

```css
max-width: 680px
```

### CSS line 16: padding: 20px

Reserve interior space between the content and its border. Here the source value is "20px". Compare its contribution with the other declarations in this rule.

```css
padding: 20px
```

### CSS line 17: border: 1px solid #94a3b8

Define boundary ink that can contribute to the box dimensions. Here the source value is "1px solid #94a3b8". Compare its contribution with the other declarations in this rule.

```css
border: 1px solid #94a3b8
```

### CSS line 18: border-radius: 12px

Define boundary ink that can contribute to the box dimensions. Here the source value is "12px". Compare its contribution with the other declarations in this rule.

```css
border-radius: 12px
```

### CSS line 22: border-collapse: separate

Define boundary ink that can contribute to the box dimensions. Here the source value is "separate". Compare its contribution with the other declarations in this rule.

```css
border-collapse: separate
```

### CSS line 26: padding: 8px

Reserve interior space between the content and its border. Here the source value is "8px". Compare its contribution with the other declarations in this rule.

```css
padding: 8px
```

### CSS line 27: text-align: left

This declaration belongs to th,td; inspect whether that selector or condition currently matches. Here the source value is "left". Compare its contribution with the other declarations in this rule.

```css
text-align: left
```

### CSS line 31: min-width: 500px

This declaration belongs to table; inspect whether that selector or condition currently matches. Here the source value is "500px". Compare its contribution with the other declarations in this rule.

```css
min-width: 500px
```

### CSS line 35: overflow-x: auto

Choose how excess content is painted or made scrollable. Here the source value is "auto". Horizontal scroll preserves full table data in a constrained viewport.

```css
overflow-x: auto
```

## Watch for this

The illustrated overflow-x rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
