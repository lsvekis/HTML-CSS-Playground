# A sticky lesson navigation

## Lesson mission

This navigation pattern uses native links and semantic navigation while position controls the illustrated layout or visual cue.

## What this example does

This navigation pattern uses native links and semantic navigation while position controls the illustrated layout or visual cue. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A sticky lesson navigation: position computes to sticky.

## Your variation

Use Tab and Enter to follow a local destination, then change position without changing the reading order.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use Tab and Enter to follow a local destination, then change position without changing the reading order.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <nav>

Group navigation links and give repeated navigation areas distinguishable names. Attributes in this example: class="panel target", aria-label="A sticky lesson navigation".

```html
<nav class="panel target" aria-label="A sticky lesson navigation">
<a href="#learn" aria-current="page">Learn</a>
<a href="#practice">Practice</a>
<a href="#review">Review</a></nav>
```

### HTML line 2: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#learn", aria-current="page".

```html
<a href="#learn" aria-current="page">Learn</a>
```

### HTML line 3: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#practice".

```html
<a href="#practice">Practice</a>
```

### HTML line 4: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#review".

```html
<a href="#review">Review</a>
```

### HTML line 5: <main>

Identify the primary content of this preview.

```html
<main>
<section id="learn">
<h1>Learn</h1>
<p>Read the source.</p></section>
<section id="practice">
<h2>Practice</h2>
<p>Edit one rule.</p></section>
<section id="review">
<h2>Review</h2>
<p>Explain the effect.</p></section>
</main>
```

### HTML line 6: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: id="learn".

```html
<section id="learn">
<h1>Learn</h1>
<p>Read the source.</p></section>
```

### HTML line 7: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Learn</h1>
```

### HTML line 8: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Read the source.</p>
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

### CSS line 22: display: flex

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "flex". Compare its contribution with the other declarations in this rule.

```css
display: flex
```

### CSS line 23: gap: 16px

Reserve gutters between layout items without adding exterior edge spacing. Here the source value is "16px". Compare its contribution with the other declarations in this rule.

```css
gap: 16px
```

### CSS line 24: align-items: center

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "center". Compare its contribution with the other declarations in this rule.

```css
align-items: center
```

### CSS line 25: position: sticky

Choose how the element participates in normal flow and offset positioning. Here the source value is "sticky". This navigation pattern uses native links and semantic navigation while position controls the illustrated layout or visual cue.

```css
position: sticky
```

### CSS line 29: padding: 10px

Reserve interior space between the content and its border. Here the source value is "10px". Compare its contribution with the other declarations in this rule.

```css
padding: 10px
```

### CSS line 30: color: inherit

Choose text ink; compare it with the actual background. Here the source value is "inherit". Compare its contribution with the other declarations in this rule.

```css
color: inherit
```

### CSS line 34: color: #244f9c

Choose text ink; compare it with the actual background. Here the source value is "#244f9c". Compare its contribution with the other declarations in this rule.

```css
color: #244f9c
```

### CSS line 38: top: 0

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "0". Compare its contribution with the other declarations in this rule.

```css
top: 0
```

### CSS line 39: background: white

Set one or more surface layers and their placement. Here the source value is "white". Compare its contribution with the other declarations in this rule.

```css
background: white
```

## Watch for this

Insets need an appropriate positioning mode and containing block; z-index is local to a stacking context.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
