# A focusable skip link

## Lesson mission

This navigation pattern uses native links and semantic navigation while outline-offset controls the illustrated layout or visual cue.

## What this example does

This navigation pattern uses native links and semantic navigation while outline-offset controls the illustrated layout or visual cue. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A focusable skip link: outline-offset computes to 4px.

## Your variation

Use Tab and Enter to follow a local destination, then change outline-offset without changing the reading order.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use Tab and Enter to follow a local destination, then change outline-offset without changing the reading order.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: class="target", href="#main".

```html
<a class="target" href="#main">Skip to main lesson</a>
```

### HTML line 2: <nav>

Group navigation links and give repeated navigation areas distinguishable names. Attributes in this example: aria-label="Primary".

```html
<nav aria-label="Primary">
<a href="#main">Lesson</a></nav>
```

### HTML line 3: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#main".

```html
<a href="#main">Lesson</a>
```

### HTML line 4: <main>

Identify the primary content of this preview. Attributes in this example: id="main", tabindex="-1".

```html
<main id="main" tabindex="-1">
<h1>Main lesson</h1></main>
```

### HTML line 5: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Main lesson</h1>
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

### CSS line 22: display: inline-block

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "inline-block". Compare its contribution with the other declarations in this rule.

```css
display: inline-block
```

### CSS line 23: padding: 10px

Reserve interior space between the content and its border. Here the source value is "10px". Compare its contribution with the other declarations in this rule.

```css
padding: 10px
```

### CSS line 24: outline-offset: 4px

Paint an additional boundary without reserving layout space. Here the source value is "4px". This navigation pattern uses native links and semantic navigation while outline-offset controls the illustrated layout or visual cue.

```css
outline-offset: 4px
```

## Watch for this

Do not change source order just to imitate a visual layout; keyboard and reading order still follow the document.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
