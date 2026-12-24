# Root-relative minimum height

## Lesson mission

Rem values scale with the root font size.

## What this example does

Rem values scale with the root font size. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Root-relative minimum height: min-height computes to 128px.

## Your variation

Change the root font size and inspect the new result.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the root font size and inspect the new result.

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

### CSS line 15: min-height: 8rem

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "8rem". Rem values scale with the root font size.

```css
min-height: 8rem
```

## Watch for this

The illustrated min-height rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
