# A local stacking context

## Lesson mission

Isolation can keep a component stacking order independent of outside content.

## What this example does

Isolation can keep a component stacking order independent of outside content. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A local stacking context: isolation computes to isolate.

## Your variation

Place overlapping descendants inside two isolated components.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Place overlapping descendants inside two isolated components.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <main>

Identify the primary content of this preview. Attributes in this example: class="demo".

```html
<main class="demo">
<section class="target">
<h1>Local stack</h1>
<div class="item">An internal layer</div>
</section>
<p>Outside comparison content.</p></main>
```

### HTML line 2: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: class="target".

```html
<section class="target">
<h1>Local stack</h1>
<div class="item">An internal layer</div>
</section>
```

### HTML line 3: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Local stack</h1>
```

### HTML line 4: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="item".

```html
<div class="item">An internal layer</div>
```

### HTML line 6: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Outside comparison content.</p>
```

### CSS line 15: isolation: isolate

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "isolate". Isolation can keep a component stacking order independent of outside content.

```css
isolation: isolate
```

### CSS line 19: position: relative

Choose how the element participates in normal flow and offset positioning. Here the source value is "relative". Compare its contribution with the other declarations in this rule.

```css
position: relative
```

### CSS line 23: position: relative

Choose how the element participates in normal flow and offset positioning. Here the source value is "relative". Compare its contribution with the other declarations in this rule.

```css
position: relative
```

### CSS line 24: z-index: 2

This declaration belongs to .target .item; inspect whether that selector or condition currently matches. Here the source value is "2". Compare its contribution with the other declarations in this rule.

```css
z-index: 2
```

## Watch for this

The illustrated isolation rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
