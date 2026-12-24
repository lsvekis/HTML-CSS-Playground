# Feature card grid

## Lesson mission

Equal fractional tracks create a reusable feature-card layout.

## What this example does

Equal fractional tracks create a reusable feature-card layout. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Feature card grid: display computes to grid.

## Your variation

Add a narrow-screen one-column rule.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a narrow-screen one-column rule.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: class="target".

```html
<section class="target">
<article class="panel">
<h2>Predict</h2>
<p>State an expectation.</p></article>
<article class="panel">
<h2>Experiment</h2>
<p>Change one rule.</p></article>
</section>
```

### HTML line 2: <article>

Represent independently meaningful content. Attributes in this example: class="panel".

```html
<article class="panel">
<h2>Predict</h2>
<p>State an expectation.</p></article>
```

### HTML line 3: <h2>

Introduce a major section beneath the main topic.

```html
<h2>Predict</h2>
```

### HTML line 4: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>State an expectation.</p>
```

### HTML line 5: <article>

Represent independently meaningful content. Attributes in this example: class="panel".

```html
<article class="panel">
<h2>Experiment</h2>
<p>Change one rule.</p></article>
```

### HTML line 6: <h2>

Introduce a major section beneath the main topic.

```html
<h2>Experiment</h2>
```

### HTML line 7: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Change one rule.</p>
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

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "grid". Equal fractional tracks create a reusable feature-card layout.

```css
display: grid
```

### CSS line 23: grid-template-columns: repeat(2,minmax(0,1fr))

Define two-dimensional tracks or place an item relative to track lines. Here the source value is "repeat(2,minmax(0,1fr))". Compare its contribution with the other declarations in this rule.

```css
grid-template-columns: repeat(2,minmax(0,1fr))
```

### CSS line 24: gap: 16px

Reserve gutters between layout items without adding exterior edge spacing. Here the source value is "16px". Compare its contribution with the other declarations in this rule.

```css
gap: 16px
```

## Watch for this

A layout mode affects direct children. Extra wrapper elements can change which boxes become grid or flex items.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
