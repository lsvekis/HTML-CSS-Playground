# A structured lesson page

## Lesson mission

Page landmarks, article structure and headings work together while CSS remains independent.

## What this example does

Page landmarks, article structure and headings work together while CSS remains independent. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A structured lesson page: the required semantic element is present

## Your variation

Add relevant content while preserving the named relationships and heading structure.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add relevant content while preserving the named relationships and heading structure.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <header>

Introduce a document or a section; nesting affects its landmark meaning.

```html
<header>
<p>DiscoveryVIP</p></header>
```

### HTML line 2: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>DiscoveryVIP</p>
```

### HTML line 3: <nav>

Group navigation links and give repeated navigation areas distinguishable names. Attributes in this example: aria-label="Lesson".

```html
<nav aria-label="Lesson">
<a href="#mission">Mission</a></nav>
```

### HTML line 4: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#mission".

```html
<a href="#mission">Mission</a>
```

### HTML line 5: <main>

Identify the primary content of this preview.

```html
<main>
<article id="mission">
<h1>Build a profile</h1>
<section>
<h2>Try it</h2>
<p>Edit the markup.</p></section>
</article>
</main>
```

### HTML line 6: <article>

Represent independently meaningful content. Attributes in this example: id="mission".

```html
<article id="mission">
<h1>Build a profile</h1>
<section>
<h2>Try it</h2>
<p>Edit the markup.</p></section>
</article>
```

### HTML line 7: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Build a profile</h1>
```

### HTML line 8: <section>

Group a thematic region, usually with a meaningful heading.

```html
<section>
<h2>Try it</h2>
<p>Edit the markup.</p></section>
```

## Watch for this

Use unique IDs and coherent heading levels; visual boxes do not each need a new landmark.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
