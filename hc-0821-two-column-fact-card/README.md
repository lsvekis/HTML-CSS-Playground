# Two-column fact card

## Lesson mission

A small grid presents related facts while explicit units clarify their meaning.

## What this example does

A small grid presents related facts while explicit units clarify their meaning. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Two-column fact card: text-align computes to center.

## Your variation

Add a third fact and adjust the track template.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a third fact and adjust the track template.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <article>

Represent independently meaningful content. Attributes in this example: class="panel".

```html
<article class="panel">
<h1>Session summary</h1>
<div class="target">
<p>
<strong>6</strong>
<br>Examples</p>
<p>
<strong>25</strong>
<br>Minutes</p></div>
</article>
```

### HTML line 2: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Session summary</h1>
```

### HTML line 3: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="target".

```html
<div class="target">
<p>
<strong>6</strong>
<br>Examples</p>
<p>
<strong>25</strong>
<br>Minutes</p></div>
```

### HTML line 4: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>
<strong>6</strong>
<br>Examples</p>
```

### HTML line 5: <strong>

Mark importance, not merely a desired bold appearance.

```html
<strong>6</strong>
```

### HTML line 6: <br>

Use this native element according to its HTML or SVG content model.

```html
<br>
```

### HTML line 7: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>
<strong>25</strong>
<br>Minutes</p>
```

### HTML line 8: <strong>

Mark importance, not merely a desired bold appearance.

```html
<strong>25</strong>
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

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "grid". Compare its contribution with the other declarations in this rule.

```css
display: grid
```

### CSS line 23: grid-template-columns: 1fr 1fr

Define two-dimensional tracks or place an item relative to track lines. Here the source value is "1fr 1fr". Compare its contribution with the other declarations in this rule.

```css
grid-template-columns: 1fr 1fr
```

### CSS line 24: text-align: center

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "center". A small grid presents related facts while explicit units clarify their meaning.

```css
text-align: center
```

### CSS line 25: gap: 20px

Reserve gutters between layout items without adding exterior edge spacing. Here the source value is "20px". Compare its contribution with the other declarations in this rule.

```css
gap: 20px
```

## Watch for this

Text alignment affects inline content inside a box; it does not center the box itself.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
