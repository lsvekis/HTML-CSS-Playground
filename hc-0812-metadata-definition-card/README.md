# Metadata definition card

## Lesson mission

A definition list can become a two-column settings view without table markup.

## What this example does

A definition list can become a two-column settings view without table markup. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Metadata definition card: display computes to grid.

## Your variation

Keep long values wrapping in the second track.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Keep long values wrapping in the second track.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <article>

Represent independently meaningful content. Attributes in this example: class="panel".

```html
<article class="panel">
<h1>Build settings</h1>
<dl class="target">
<dt>Layout</dt>
<dd>Grid</dd>
<dt>Theme</dt>
<dd>Light</dd></dl></article>
```

### HTML line 2: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Build settings</h1>
```

### HTML line 3: <dl>

Pair terms with descriptions. Attributes in this example: class="target".

```html
<dl class="target">
<dt>Layout</dt>
<dd>Grid</dd>
<dt>Theme</dt>
<dd>Light</dd></dl>
```

### HTML line 4: <dt>

Supply a term or name within a description list.

```html
<dt>Layout</dt>
```

### HTML line 5: <dd>

Supply the associated explanation.

```html
<dd>Grid</dd>
```

### HTML line 6: <dt>

Supply a term or name within a description list.

```html
<dt>Theme</dt>
```

### HTML line 7: <dd>

Supply the associated explanation.

```html
<dd>Light</dd>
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

### CSS line 22: display: grid

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "grid". A definition list can become a two-column settings view without table markup.

```css
display: grid
```

### CSS line 23: grid-template-columns: max-content 1fr

Define two-dimensional tracks or place an item relative to track lines. Here the source value is "max-content 1fr". Compare its contribution with the other declarations in this rule.

```css
grid-template-columns: max-content 1fr
```

### CSS line 24: gap: 8px 20px

Reserve gutters between layout items without adding exterior edge spacing. Here the source value is "8px 20px". Compare its contribution with the other declarations in this rule.

```css
gap: 8px 20px
```

### CSS line 28: margin: 0

Reserve outer space; normal-flow vertical margins can collapse. Here the source value is "0". Compare its contribution with the other declarations in this rule.

```css
margin: 0
```

## Watch for this

A layout mode affects direct children. Extra wrapper elements can change which boxes become grid or flex items.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
