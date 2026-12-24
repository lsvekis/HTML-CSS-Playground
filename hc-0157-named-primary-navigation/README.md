# Named primary navigation

## Lesson mission

A navigation name distinguishes it when the page has multiple navigation areas.

## What this example does

A navigation name distinguishes it when the page has multiple navigation areas. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Named primary navigation: the required semantic element is present

## Your variation

Add relevant content while preserving the named relationships and heading structure.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add relevant content while preserving the named relationships and heading structure.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <nav>

Group navigation links and give repeated navigation areas distinguishable names. Attributes in this example: aria-label="Primary".

```html
<nav aria-label="Primary">
<a href="#learn">Learn</a> <a href="#practice">Practice</a></nav>
```

### HTML line 2: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#learn".

```html
<a href="#learn">Learn</a>
```

### HTML line 2: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#practice".

```html
<a href="#practice">Practice</a>
```

### HTML line 3: <main>

Identify the primary content of this preview. Attributes in this example: id="learn".

```html
<main id="learn">
<h1>Learning area</h1></main>
```

### HTML line 4: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Learning area</h1>
```

### HTML line 5: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: id="practice".

```html
<section id="practice"><h2>practice</h2><p>A navigation name distinguishes it when the page has multiple navigation areas.</p></section>
```

### HTML line 5: <h2>

Introduce a major section beneath the main topic.

```html
<h2>practice</h2>
```

### HTML line 5: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>A navigation name distinguishes it when the page has multiple navigation areas.</p>
```

## Watch for this

Use unique IDs and coherent heading levels; visual boxes do not each need a new landmark.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
