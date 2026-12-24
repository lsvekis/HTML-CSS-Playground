# Horizontal-only scaling

## Lesson mission

ScaleX stretches only the painted horizontal dimension.

## What this example does

ScaleX stretches only the painted horizontal dimension. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Horizontal-only scaling: transform computes to matrix(1.5, 0, 0, 1, 0, 0).

## Your variation

Use a decorative shape instead of distorting required text.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use a decorative shape instead of distorting required text.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <main>

Identify the primary content of this preview. Attributes in this example: class="demo".

```html
<main class="demo">
<article class="target" tabindex="0">
<h2>Build something useful</h2>
<p>Small changes in HTML and CSS create clear, reusable interfaces.</p>
<a href="#practice">Explore the example</a></article>
<p id="practice">Change one rule, then compare the result.</p></main>
```

### HTML line 2: <article>

Represent independently meaningful content. Attributes in this example: class="target", tabindex="0".

```html
<article class="target" tabindex="0">
<h2>Build something useful</h2>
<p>Small changes in HTML and CSS create clear, reusable interfaces.</p>
<a href="#practice">Explore the example</a></article>
```

### HTML line 3: <h2>

Introduce a major section beneath the main topic.

```html
<h2>Build something useful</h2>
```

### HTML line 4: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Small changes in HTML and CSS create clear, reusable interfaces.</p>
```

### HTML line 5: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#practice".

```html
<a href="#practice">Explore the example</a>
```

### HTML line 6: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: id="practice".

```html
<p id="practice">Change one rule, then compare the result.</p>
```

### CSS line 15: transform: scaleX(1.5)

Change the painted coordinate system without ordinarily reserving new flow space. Here the source value is "scaleX(1.5)". ScaleX stretches only the painted horizontal dimension.

```css
transform: scaleX(1.5)
```

## Watch for this

Transforms change painting rather than normal-flow dimensions and can create a stacking context.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
