# A wrapping tile gallery

## Lesson mission

Wrapping flex supports content-driven rows of independent tiles.

## What this example does

Wrapping flex supports content-driven rows of independent tiles. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A wrapping tile gallery: display computes to flex.

## Your variation

Change the illustrated rule, then inspect reading order and overflow at phone width.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the illustrated rule, then inspect reading order and overflow at phone width.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <main>

Identify the primary content of this preview. Attributes in this example: class="panel target".

```html
<main class="panel target">
<header>
<h1>Build a useful page</h1>
<p>Understand the structure before changing the layout.</p></header>
<article>
<h2>Main lesson</h2>
<p>Read the source, predict a result, then make one deliberate change.</p>
<p>Use a wider and narrower preview to test your decisions.</p></article>
<aside>
<h2>Practice note</h2>
<p>Keep content accessible.</p></aside>
<footer>Fictional demonstration pa
```

### HTML line 2: <header>

Introduce a document or a section; nesting affects its landmark meaning.

```html
<header>
<h1>Build a useful page</h1>
<p>Understand the structure before changing the layout.</p></header>
```

### HTML line 3: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Build a useful page</h1>
```

### HTML line 4: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Understand the structure before changing the layout.</p>
```

### HTML line 5: <article>

Represent independently meaningful content.

```html
<article>
<h2>Main lesson</h2>
<p>Read the source, predict a result, then make one deliberate change.</p>
<p>Use a wider and narrower preview to test your decisions.</p></article>
```

### HTML line 6: <h2>

Introduce a major section beneath the main topic.

```html
<h2>Main lesson</h2>
```

### HTML line 7: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Read the source, predict a result, then make one deliberate change.</p>
```

### HTML line 8: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Use a wider and narrower preview to test your decisions.</p>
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

### CSS line 22: margin-inline: auto

Reserve outer space; normal-flow vertical margins can collapse. Here the source value is "auto". Compare its contribution with the other declarations in this rule.

```css
margin-inline: auto
```

### CSS line 26: display: flex

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "flex". Wrapping flex supports content-driven rows of independent tiles.

```css
display: flex
```

### CSS line 27: flex-wrap: wrap

Configure a one-dimensional layout or the way one item shares available space. Here the source value is "wrap". Compare its contribution with the other declarations in this rule.

```css
flex-wrap: wrap
```

### CSS line 28: gap: 16px

Reserve gutters between layout items without adding exterior edge spacing. Here the source value is "16px". Compare its contribution with the other declarations in this rule.

```css
gap: 16px
```

### CSS line 32: display: flex

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "flex". Wrapping flex supports content-driven rows of independent tiles.

```css
display: flex
```

## Watch for this

A layout mode affects direct children. Extra wrapper elements can change which boxes become grid or flex items.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
