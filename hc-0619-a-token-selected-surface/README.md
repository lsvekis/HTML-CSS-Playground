# A token-selected surface

## Lesson mission

Surface tokens can vary visual themes without changing markup.

## What this example does

Surface tokens can vary visual themes without changing markup. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A token-selected surface: background-color computes to rgb(219, 234, 254).

## Your variation

Define a second theme selector with a different token.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Define a second theme selector with a different token.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <main>

Identify the primary content of this preview. Attributes in this example: class="demo".

```html
<main class="demo">
<div style="width:320px">
<article class="target">A fixed-width parent makes the math observable.</article>
</div>
</main>
```

### HTML line 2: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: style="width:320px".

```html
<div style="width:320px">
<article class="target">A fixed-width parent makes the math observable.</article>
</div>
```

### HTML line 3: <article>

Represent independently meaningful content. Attributes in this example: class="target".

```html
<article class="target">A fixed-width parent makes the math observable.</article>
```

### CSS line 15: --surface: #dbeafe

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "#dbeafe". Compare its contribution with the other declarations in this rule.

```css
--surface: #dbeafe
```

### CSS line 16: background-color: var(--surface)

Set one or more surface layers and their placement. Here the source value is "var(--surface)". Surface tokens can vary visual themes without changing markup.

```css
background-color: var(--surface)
```

## Watch for this

Opacity, images and ancestor surfaces can change the effective background behind text.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
