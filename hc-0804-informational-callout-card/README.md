# Informational callout card

## Lesson mission

A pale callout surface distinguishes supplementary guidance.

## What this example does

A pale callout surface distinguishes supplementary guidance. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Informational callout card: background-color computes to rgb(219, 234, 254).

## Your variation

Check contrast before choosing a different surface color.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Check contrast before choosing a different surface color.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <aside>

Separate complementary content from the primary reading flow. Attributes in this example: class="panel target".

```html
<aside class="panel target">
<h1>Keep source visible</h1>
<p>Change one rule before comparing results.</p></aside>
```

### HTML line 2: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Keep source visible</h1>
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Change one rule before comparing results.</p>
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

### CSS line 22: background: #dbeafe

Set one or more surface layers and their placement. Here the source value is "#dbeafe". Compare its contribution with the other declarations in this rule.

```css
background: #dbeafe
```

### CSS line 23: border-left: 5px solid #244f9c

Define boundary ink that can contribute to the box dimensions. Here the source value is "5px solid #244f9c". Compare its contribution with the other declarations in this rule.

```css
border-left: 5px solid #244f9c
```

## Watch for this

Opacity, images and ancestor surfaces can change the effective background behind text.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
