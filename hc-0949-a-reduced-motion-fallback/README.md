# A reduced-motion fallback

## Lesson mission

A prefers-reduced-motion rule can suppress decorative motion without hiding information.

## What this example does

A prefers-reduced-motion rule can suppress decorative motion without hiding information. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A reduced-motion fallback: animation-name computes to none.

## Your variation

Inspect both the keyframes and the reduction rule.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Inspect both the keyframes and the reduction rule.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="target".

```html
<div class="target">Motion is optional</div>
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

### CSS line 22: animation-name: none

Connect an element to keyframes and configure its timeline. Here the source value is "none". A prefers-reduced-motion rule can suppress decorative motion without hiding information.

```css
animation-name: none
```

### CSS line 23: max-width: 250px

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "250px". Compare its contribution with the other declarations in this rule.

```css
max-width: 250px
```

## Watch for this

Animations need keyframes and timing. Honor reduced-motion preferences and avoid requiring motion to understand information.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
