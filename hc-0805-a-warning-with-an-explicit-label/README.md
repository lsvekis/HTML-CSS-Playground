# A warning with an explicit label

## Lesson mission

A written warning heading provides meaning independently of the accent color.

## What this example does

A written warning heading provides meaning independently of the accent color. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A warning with an explicit label: border-top-width computes to 4px.

## Your variation

Make the warning visually clear without using motion.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Make the warning visually clear without using motion.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <aside>

Separate complementary content from the primary reading flow. Attributes in this example: class="panel target".

```html
<aside class="panel target">
<h1>Warning: sample data only</h1>
<p>Do not enter personal information in this exercise.</p></aside>
```

### HTML line 2: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Warning: sample data only</h1>
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Do not enter personal information in this exercise.</p>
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

### CSS line 22: border-top: 4px solid #b45309

Define boundary ink that can contribute to the box dimensions. Here the source value is "4px solid #b45309". Compare its contribution with the other declarations in this rule.

```css
border-top: 4px solid #b45309
```

### CSS line 23: background: #fff7ed

Set one or more surface layers and their placement. Here the source value is "#fff7ed". Compare its contribution with the other declarations in this rule.

```css
background: #fff7ed
```

## Watch for this

The illustrated border-top-width rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
