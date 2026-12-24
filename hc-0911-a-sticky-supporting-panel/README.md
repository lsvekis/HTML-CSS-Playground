# A sticky supporting panel

## Lesson mission

A sticky aside needs an inset and enough scrolling range.

## What this example does

A sticky aside needs an inset and enough scrolling range. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A sticky supporting panel: position computes to sticky.

## Your variation

Change the illustrated rule, then inspect reading order and overflow at phone width.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the illustrated rule, then inspect reading order and overflow at phone width.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <main>

Identify the primary content of this preview. Attributes in this example: class="panel".

```html
<main class="panel">
<article>
<h1>Reading flow</h1>
<p>Scroll the page to investigate sticky positioning.</p></article>
<aside class="target">
<h2>Contents</h2>
<p>Sticky supporting information.</p></aside>
</main>
```

### HTML line 2: <article>

Represent independently meaningful content.

```html
<article>
<h1>Reading flow</h1>
<p>Scroll the page to investigate sticky positioning.</p></article>
```

### HTML line 3: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Reading flow</h1>
```

### HTML line 4: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Scroll the page to investigate sticky positioning.</p>
```

### HTML line 5: <aside>

Separate complementary content from the primary reading flow. Attributes in this example: class="target".

```html
<aside class="target">
<h2>Contents</h2>
<p>Sticky supporting information.</p></aside>
```

### HTML line 6: <h2>

Introduce a major section beneath the main topic.

```html
<h2>Contents</h2>
```

### HTML line 7: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Sticky supporting information.</p>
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

### CSS line 26: top: 8px

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "8px". Compare its contribution with the other declarations in this rule.

```css
top: 8px
```

### CSS line 30: position: sticky

Choose how the element participates in normal flow and offset positioning. Here the source value is "sticky". A sticky aside needs an inset and enough scrolling range.

```css
position: sticky
```

## Watch for this

Insets need an appropriate positioning mode and containing block; z-index is local to a stacking context.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
