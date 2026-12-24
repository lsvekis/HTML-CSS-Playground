# A card with an end-aligned action

## Lesson mission

A grid item can align its action independently of the main prose.

## What this example does

A grid item can align its action independently of the main prose. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A card with an end-aligned action: display computes to grid.

## Your variation

Switch action alignment to start and compare.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Switch action alignment to start and compare.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <article>

Represent independently meaningful content. Attributes in this example: class="panel target".

```html
<article class="panel target">
<h1>Continue learning</h1>
<p>Read the next lesson after this exercise.</p>
<a href="#next">Next lesson</a></article>
```

### HTML line 2: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Continue learning</h1>
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Read the next lesson after this exercise.</p>
```

### HTML line 4: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#next".

```html
<a href="#next">Next lesson</a>
```

### HTML line 5: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: id="next".

```html
<section id="next"><h2>next</h2><p>A grid item can align its action independently of the main prose.</p></section>
```

### HTML line 5: <h2>

Introduce a major section beneath the main topic.

```html
<h2>next</h2>
```

### HTML line 5: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>A grid item can align its action independently of the main prose.</p>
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

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "grid". A grid item can align its action independently of the main prose.

```css
display: grid
```

### CSS line 23: gap: 12px

Reserve gutters between layout items without adding exterior edge spacing. Here the source value is "12px". Compare its contribution with the other declarations in this rule.

```css
gap: 12px
```

### CSS line 27: justify-self: end

This declaration belongs to .target a; inspect whether that selector or condition currently matches. Here the source value is "end". Compare its contribution with the other declarations in this rule.

```css
justify-self: end
```

## Watch for this

A layout mode affects direct children. Extra wrapper elements can change which boxes become grid or flex items.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
