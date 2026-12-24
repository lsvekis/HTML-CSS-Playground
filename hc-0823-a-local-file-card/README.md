# A local file card

## Lesson mission

An icon and text can align without making the decorative abbreviation part of the accessible name.

## What this example does

An icon and text can align without making the decorative abbreviation part of the accessible name. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A local file card: align-items computes to center.

## Your variation

Add a real descriptive download link only when a file exists.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a real descriptive download link only when a file exists.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <article>

Represent independently meaningful content. Attributes in this example: class="panel target".

```html
<article class="panel target">
<div aria-hidden="true">TXT</div>
<div>
<h1>lesson-notes.txt</h1>
<p>Fictional file · 2 KB</p></div>
</article>
```

### HTML line 2: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: aria-hidden="true".

```html
<div aria-hidden="true">TXT</div>
```

### HTML line 3: <div>

Group blocks when a more specific semantic element is not warranted.

```html
<div>
<h1>lesson-notes.txt</h1>
<p>Fictional file · 2 KB</p></div>
```

### HTML line 4: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>lesson-notes.txt</h1>
```

### HTML line 5: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Fictional file · 2 KB</p>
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

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "center". An icon and text can align without making the decorative abbreviation part of the accessible name.

```css
align-items: center
```

## Watch for this

Compare item size with the available cross-axis area. A definite size can prevent stretching.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
