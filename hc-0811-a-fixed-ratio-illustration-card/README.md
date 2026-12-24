# A fixed-ratio illustration card

## Lesson mission

Aspect-ratio reserves a predictable media region without fixed pixel height.

## What this example does

Aspect-ratio reserves a predictable media region without fixed pixel height. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A fixed-ratio illustration card: aspect-ratio computes to 16 / 9.

## Your variation

Change to a portrait ratio and compare the card height.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change to a portrait ratio and compare the card height.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <article>

Represent independently meaningful content. Attributes in this example: class="panel".

```html
<article class="panel">
<div class="target" role="img" aria-label="Abstract blue illustration"></div>
<h1>Design study</h1>
<p>A generated CSS illustration needs an appropriate text alternative when meaningful.</p></article>
```

### HTML line 2: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="target", role="img", aria-label="Abstract blue illustration".

```html
<div class="target" role="img" aria-label="Abstract blue illustration"></div>
```

### HTML line 3: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Design study</h1>
```

### HTML line 4: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>A generated CSS illustration needs an appropriate text alternative when meaningful.</p>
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

### CSS line 22: aspect-ratio: 16/9

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "16/9". Aspect-ratio reserves a predictable media region without fixed pixel height.

```css
aspect-ratio: 16/9
```

### CSS line 23: background: linear-gradient(45deg,#244f9c,#38bdf8)

Set one or more surface layers and their placement. Here the source value is "linear-gradient(45deg,#244f9c,#38bdf8)". Compare its contribution with the other declarations in this rule.

```css
background: linear-gradient(45deg,#244f9c,#38bdf8)
```

### CSS line 24: border-radius: 8px

Define boundary ink that can contribute to the box dimensions. Here the source value is "8px". Compare its contribution with the other declarations in this rule.

```css
border-radius: 8px
```

## Watch for this

The illustrated aspect-ratio rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
