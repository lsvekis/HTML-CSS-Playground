# A surface token card

## Lesson mission

A custom property separates the theme color from the component styling rule.

## What this example does

A custom property separates the theme color from the component styling rule. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A surface token card: background-color computes to rgb(239, 246, 255).

## Your variation

Add a second theme that overrides only the token.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a second theme that overrides only the token.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <article>

Represent independently meaningful content. Attributes in this example: class="panel target".

```html
<article class="panel target">
<h1>Theme-aware surface</h1>
<p>Change the surface token in one place.</p></article>
```

### HTML line 2: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Theme-aware surface</h1>
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Change the surface token in one place.</p>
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

### CSS line 22: --surface: #eff6ff

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "#eff6ff". Compare its contribution with the other declarations in this rule.

```css
--surface: #eff6ff
```

### CSS line 23: background-color: var(--surface)

Set one or more surface layers and their placement. Here the source value is "var(--surface)". A custom property separates the theme color from the component styling rule.

```css
background-color: var(--surface)
```

## Watch for this

Opacity, images and ancestor surfaces can change the effective background behind text.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
