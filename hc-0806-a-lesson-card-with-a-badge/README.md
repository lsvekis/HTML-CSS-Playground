# A lesson card with a badge

## Lesson mission

An inline-block badge can have padding while remaining with nearby text flow.

## What this example does

An inline-block badge can have padding while remaining with nearby text flow. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A lesson card with a badge: display computes to inline-block.

## Your variation

Create a different level badge with a written name.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Create a different level badge with a written name.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <article>

Represent independently meaningful content. Attributes in this example: class="panel".

```html
<article class="panel">
<span class="target">Beginner</span>
<h1>Learn spacing</h1>
<p>Compare margin and padding.</p></article>
```

### HTML line 2: <span>

Group inline content without adding an invented semantic role. Attributes in this example: class="target".

```html
<span class="target">Beginner</span>
```

### HTML line 3: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Learn spacing</h1>
```

### HTML line 4: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Compare margin and padding.</p>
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

### CSS line 22: display: inline-block

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "inline-block". An inline-block badge can have padding while remaining with nearby text flow.

```css
display: inline-block
```

### CSS line 23: padding: 4px 10px

Reserve interior space between the content and its border. Here the source value is "4px 10px". Compare its contribution with the other declarations in this rule.

```css
padding: 4px 10px
```

### CSS line 24: border-radius: 999px

Define boundary ink that can contribute to the box dimensions. Here the source value is "999px". Compare its contribution with the other declarations in this rule.

```css
border-radius: 999px
```

### CSS line 25: background: #dbeafe

Set one or more surface layers and their placement. Here the source value is "#dbeafe". Compare its contribution with the other declarations in this rule.

```css
background: #dbeafe
```

## Watch for this

A layout mode affects direct children. Extra wrapper elements can change which boxes become grid or flex items.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
