# Pricing option card

## Lesson mission

A column flex layout keeps content and an action aligned as a reusable pricing-style card.

## What this example does

A column flex layout keeps content and an action aligned as a reusable pricing-style card. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Pricing option card: flex-direction computes to column.

## Your variation

Compare two cards with unequal description lengths.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Compare two cards with unequal description lengths.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <article>

Represent independently meaningful content. Attributes in this example: class="panel target".

```html
<article class="panel target">
<h1>Practice plan</h1>
<p>
<strong>$0</strong> fictional price</p>
<ul>
<li>Local examples</li>
<li>No account</li>
</ul>
<a href="#details">Read plan details</a></article>
```

### HTML line 2: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Practice plan</h1>
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>
<strong>$0</strong> fictional price</p>
```

### HTML line 4: <strong>

Mark importance, not merely a desired bold appearance.

```html
<strong>$0</strong>
```

### HTML line 5: <ul>

Group related items without implying a required order.

```html
<ul>
<li>Local examples</li>
<li>No account</li>
</ul>
```

### HTML line 6: <li>

Represent one list item; nested lists belong inside it.

```html
<li>Local examples</li>
```

### HTML line 7: <li>

Represent one list item; nested lists belong inside it.

```html
<li>No account</li>
```

### HTML line 9: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#details".

```html
<a href="#details">Read plan details</a>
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

### CSS line 23: flex-direction: column

Configure a one-dimensional layout or the way one item shares available space. Here the source value is "column". A column flex layout keeps content and an action aligned as a reusable pricing-style card.

```css
flex-direction: column
```

### CSS line 24: gap: 12px

Reserve gutters between layout items without adding exterior edge spacing. Here the source value is "12px". Compare its contribution with the other declarations in this rule.

```css
gap: 12px
```

### CSS line 28: margin-top: auto

Reserve outer space; normal-flow vertical margins can collapse. Here the source value is "auto". Compare its contribution with the other declarations in this rule.

```css
margin-top: auto
```

## Watch for this

Changing the main axis also changes how main-axis and cross-axis alignment rules are interpreted.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
