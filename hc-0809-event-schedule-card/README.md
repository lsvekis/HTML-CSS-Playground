# Event schedule card

## Lesson mission

Flex alignment groups a date block and event information without a layout table.

## What this example does

Flex alignment groups a date block and event information without a layout table. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Event schedule card: gap computes to 24px.

## Your variation

Keep the date readable when the card stacks.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Keep the date readable when the card stacks.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <article>

Represent independently meaningful content. Attributes in this example: class="panel target".

```html
<article class="panel target">
<time datetime="2026-04-03">
<strong>03</strong>
<br>April</time>
<div>
<h1>Layout workshop</h1>
<p>14:00 UTC · Fictional event</p></div>
</article>
```

### HTML line 2: <time>

Pair a readable time label with its machine-readable value. Attributes in this example: datetime="2026-04-03".

```html
<time datetime="2026-04-03">
<strong>03</strong>
<br>April</time>
```

### HTML line 3: <strong>

Mark importance, not merely a desired bold appearance.

```html
<strong>03</strong>
```

### HTML line 4: <br>

Use this native element according to its HTML or SVG content model.

```html
<br>
```

### HTML line 5: <div>

Group blocks when a more specific semantic element is not warranted.

```html
<div>
<h1>Layout workshop</h1>
<p>14:00 UTC · Fictional event</p></div>
```

### HTML line 6: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Layout workshop</h1>
```

### HTML line 7: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>14:00 UTC · Fictional event</p>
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

### CSS line 23: gap: 24px

Reserve gutters between layout items without adding exterior edge spacing. Here the source value is "24px". Flex alignment groups a date block and event information without a layout table.

```css
gap: 24px
```

### CSS line 24: align-items: start

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "start". Compare its contribution with the other declarations in this rule.

```css
align-items: start
```

### CSS line 28: padding: 12px

Reserve interior space between the content and its border. Here the source value is "12px". Compare its contribution with the other declarations in this rule.

```css
padding: 12px
```

### CSS line 29: background: #dbeafe

Set one or more surface layers and their placement. Here the source value is "#dbeafe". Compare its contribution with the other declarations in this rule.

```css
background: #dbeafe
```

### CSS line 30: text-align: center

This declaration belongs to .target time; inspect whether that selector or condition currently matches. Here the source value is "center". Compare its contribution with the other declarations in this rule.

```css
text-align: center
```

## Watch for this

Gap needs an appropriate layout context. It creates internal gutters, not automatic spacing at the outside edges.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
