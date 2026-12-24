# A clamped font size

## Lesson mission

Clamp can express a bounded type scale even when this fixture uses fixed arguments.

## What this example does

Clamp can express a bounded type scale even when this fixture uses fixed arguments. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A clamped font size: font-size computes to 20px.

## Your variation

Use a viewport-based preferred value and test several widths.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use a viewport-based preferred value and test several widths.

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

### CSS line 15: font-size: clamp(16px, 20px, 28px)

Control typography; readable sizing and line spacing still require testing. Here the source value is "clamp(16px, 20px, 28px)". Clamp can express a bounded type scale even when this fixture uses fixed arguments.

```css
font-size: clamp(16px, 20px, 28px)
```

## Watch for this

Test enlarged text, wrapping and zoom instead of assuming one font size will fit every content string.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
