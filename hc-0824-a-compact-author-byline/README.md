# A compact author byline

## Lesson mission

Wrapping prevents a byline from overflowing when names or dates become longer.

## What this example does

Wrapping prevents a byline from overflowing when names or dates become longer. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A compact author byline: flex-wrap computes to wrap.

## Your variation

Test at a phone width with a longer fictional name.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Test at a phone width with a longer fictional name.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: class="target".

```html
<p class="target">
<strong>Maya Jo</strong>
<span>Fictional contributor</span>
<time datetime="2026-04-03">April 3</time></p>
```

### HTML line 2: <strong>

Mark importance, not merely a desired bold appearance.

```html
<strong>Maya Jo</strong>
```

### HTML line 3: <span>

Group inline content without adding an invented semantic role.

```html
<span>Fictional contributor</span>
```

### HTML line 4: <time>

Pair a readable time label with its machine-readable value. Attributes in this example: datetime="2026-04-03".

```html
<time datetime="2026-04-03">April 3</time>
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

### CSS line 23: flex-wrap: wrap

Configure a one-dimensional layout or the way one item shares available space. Here the source value is "wrap". Wrapping prevents a byline from overflowing when names or dates become longer.

```css
flex-wrap: wrap
```

### CSS line 24: gap: 8px 16px

Reserve gutters between layout items without adding exterior edge spacing. Here the source value is "8px 16px". Compare its contribution with the other declarations in this rule.

```css
gap: 8px 16px
```

### CSS line 25: align-items: baseline

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "baseline". Compare its contribution with the other declarations in this rule.

```css
align-items: baseline
```

## Watch for this

Wrapping changes line formation; it does not fix an unbreakable child intrinsic minimum by itself.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
