# A definition-grid report

## Lesson mission

Definition pairs can form a responsive report without table semantics when the data is term-description content.

## What this example does

Definition pairs can form a responsive report without table semantics when the data is term-description content. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A definition-grid report: display computes to grid.

## Your variation

Change one presentation rule while preserving the written labels and underlying data.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change one presentation rule while preserving the written labels and underlying data.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <dl>

Pair terms with descriptions. Attributes in this example: class="panel target".

```html
<dl class="panel target">
<dt>HTML</dt>
<dd>12</dd>
<dt>CSS</dt>
<dd>18</dd></dl>
```

### HTML line 2: <dt>

Supply a term or name within a description list.

```html
<dt>HTML</dt>
```

### HTML line 3: <dd>

Supply the associated explanation.

```html
<dd>12</dd>
```

### HTML line 4: <dt>

Supply a term or name within a description list.

```html
<dt>CSS</dt>
```

### HTML line 5: <dd>

Supply the associated explanation.

```html
<dd>18</dd>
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

### CSS line 31: grid-template-columns: 1fr 1fr

Define two-dimensional tracks or place an item relative to track lines. Here the source value is "1fr 1fr". Compare its contribution with the other declarations in this rule.

```css
grid-template-columns: 1fr 1fr
```

### CSS line 32: gap: 10px

Reserve gutters between layout items without adding exterior edge spacing. Here the source value is "10px". Compare its contribution with the other declarations in this rule.

```css
gap: 10px
```

### CSS line 36: display: grid

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "grid". Definition pairs can form a responsive report without table semantics when the data is term-description content.

```css
display: grid
```

## Watch for this

A layout mode affects direct children. Extra wrapper elements can change which boxes become grid or flex items.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
