# Product summary card

## Lesson mission

Numeric font features help align changing prices while text remains actual content.

## What this example does

Numeric font features help align changing prices while text remains actual content. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Product summary card: font-variant-numeric computes to tabular-nums.

## Your variation

Add a unit price label rather than an unexplained number.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a unit price label rather than an unexplained number.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <article>

Represent independently meaningful content. Attributes in this example: class="panel".

```html
<article class="panel">
<h1>Demo notebook</h1>
<p>Fictional item for a layout exercise.</p>
<p class="target">$12.50</p></article>
```

### HTML line 2: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Demo notebook</h1>
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Fictional item for a layout exercise.</p>
```

### HTML line 4: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: class="target".

```html
<p class="target">$12.50</p>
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

### CSS line 22: font-variant-numeric: tabular-nums

Control typography; readable sizing and line spacing still require testing. Here the source value is "tabular-nums". Numeric font features help align changing prices while text remains actual content.

```css
font-variant-numeric: tabular-nums
```

### CSS line 23: font-weight: 700

Control typography; readable sizing and line spacing still require testing. Here the source value is "700". Compare its contribution with the other declarations in this rule.

```css
font-weight: 700
```

## Watch for this

The illustrated font-variant-numeric rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
