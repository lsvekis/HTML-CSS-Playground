# Profile identity card

## Lesson mission

A two-column card separates a decorative avatar from a meaningful name and role.

## What this example does

A two-column card separates a decorative avatar from a meaningful name and role. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Profile identity card: display computes to grid.

## Your variation

Make the card stack at a narrow breakpoint.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Make the card stack at a narrow breakpoint.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <article>

Represent independently meaningful content. Attributes in this example: class="panel target".

```html
<article class="panel target">
<div class="avatar" aria-hidden="true">MJ</div>
<div>
<h1>Maya Jo</h1>
<p>Frontend learner · Building with semantic HTML</p></div>
</article>
```

### HTML line 2: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="avatar", aria-hidden="true".

```html
<div class="avatar" aria-hidden="true">MJ</div>
```

### HTML line 3: <div>

Group blocks when a more specific semantic element is not warranted.

```html
<div>
<h1>Maya Jo</h1>
<p>Frontend learner · Building with semantic HTML</p></div>
```

### HTML line 4: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Maya Jo</h1>
```

### HTML line 5: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Frontend learner · Building with semantic HTML</p>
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

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "grid". A two-column card separates a decorative avatar from a meaningful name and role.

```css
display: grid
```

### CSS line 23: grid-template-columns: 64px 1fr

Define two-dimensional tracks or place an item relative to track lines. Here the source value is "64px 1fr". Compare its contribution with the other declarations in this rule.

```css
grid-template-columns: 64px 1fr
```

### CSS line 24: gap: 20px

Reserve gutters between layout items without adding exterior edge spacing. Here the source value is "20px". Compare its contribution with the other declarations in this rule.

```css
gap: 20px
```

### CSS line 25: align-items: center

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "center". Compare its contribution with the other declarations in this rule.

```css
align-items: center
```

### CSS line 29: border-radius: 50%

Define boundary ink that can contribute to the box dimensions. Here the source value is "50%". Compare its contribution with the other declarations in this rule.

```css
border-radius: 50%
```

### CSS line 30: background: #dbeafe

Set one or more surface layers and their placement. Here the source value is "#dbeafe". Compare its contribution with the other declarations in this rule.

```css
background: #dbeafe
```

### CSS line 31: padding: 20px 8px

Reserve interior space between the content and its border. Here the source value is "20px 8px". Compare its contribution with the other declarations in this rule.

```css
padding: 20px 8px
```

### CSS line 32: text-align: center

This declaration belongs to .avatar; inspect whether that selector or condition currently matches. Here the source value is "center". Compare its contribution with the other declarations in this rule.

```css
text-align: center
```

## Watch for this

A layout mode affects direct children. Extra wrapper elements can change which boxes become grid or flex items.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
