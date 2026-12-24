# Checklist card

## Lesson mission

A roomy checklist remains a semantic list instead of decorative text rows.

## What this example does

A roomy checklist remains a semantic list instead of decorative text rows. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Checklist card: line-height computes to 32px.

## Your variation

Keep spacing usable with larger text.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Keep spacing usable with larger text.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <article>

Represent independently meaningful content. Attributes in this example: class="panel".

```html
<article class="panel">
<h1>Before publishing</h1>
<ul class="target">
<li>Review headings</li>
<li>Test keyboard focus</li>
<li>Check narrow layouts</li>
</ul>
</article>
```

### HTML line 2: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Before publishing</h1>
```

### HTML line 3: <ul>

Group related items without implying a required order. Attributes in this example: class="target".

```html
<ul class="target">
<li>Review headings</li>
<li>Test keyboard focus</li>
<li>Check narrow layouts</li>
</ul>
```

### HTML line 4: <li>

Represent one list item; nested lists belong inside it.

```html
<li>Review headings</li>
```

### HTML line 5: <li>

Represent one list item; nested lists belong inside it.

```html
<li>Test keyboard focus</li>
```

### HTML line 6: <li>

Represent one list item; nested lists belong inside it.

```html
<li>Check narrow layouts</li>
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

### CSS line 22: padding-inline-start: 24px

Reserve interior space between the content and its border. Here the source value is "24px". Compare its contribution with the other declarations in this rule.

```css
padding-inline-start: 24px
```

### CSS line 23: line-height: 2

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "2". A roomy checklist remains a semantic list instead of decorative text rows.

```css
line-height: 2
```

## Watch for this

Fixed line heights may overlap when font size grows; unitless values scale with the text.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
