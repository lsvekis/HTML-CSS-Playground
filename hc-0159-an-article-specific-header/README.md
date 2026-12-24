# An article-specific header

## Lesson mission

A header inside an article introduces that article rather than the entire website.

## What this example does

A header inside an article introduces that article rather than the entire website. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

An article-specific header: the required semantic element is present

## Your variation

Add relevant content while preserving the named relationships and heading structure.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add relevant content while preserving the named relationships and heading structure.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <main>

Identify the primary content of this preview.

```html
<main>
<article>
<header>
<h1>Spacing investigation</h1>
<p>By a fictional learner</p></header>
<p>Inspect padding.</p></article>
</main>
```

### HTML line 2: <article>

Represent independently meaningful content.

```html
<article>
<header>
<h1>Spacing investigation</h1>
<p>By a fictional learner</p></header>
<p>Inspect padding.</p></article>
```

### HTML line 3: <header>

Introduce a document or a section; nesting affects its landmark meaning.

```html
<header>
<h1>Spacing investigation</h1>
<p>By a fictional learner</p></header>
```

### HTML line 4: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Spacing investigation</h1>
```

### HTML line 5: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>By a fictional learner</p>
```

### HTML line 6: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Inspect padding.</p>
```

## Watch for this

Use unique IDs and coherent heading levels; visual boxes do not each need a new landmark.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
