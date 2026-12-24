# Bottom border separator

## Lesson mission

A bottom edge separates content without creating extra markup.

## What this example does

A bottom edge separates content without creating extra markup. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Bottom border separator: border-bottom computes to 2px solid rgb(148, 163, 184).

## Your variation

Replace a purely decorative hr with this styling.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Replace a purely decorative hr with this styling.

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

### CSS line 15: border-bottom: 2px solid #94a3b8

Define boundary ink that can contribute to the box dimensions. Here the source value is "2px solid #94a3b8". A bottom edge separates content without creating extra markup.

```css
border-bottom: 2px solid #94a3b8
```

## Watch for this

The illustrated border-bottom rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
