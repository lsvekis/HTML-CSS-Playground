# A page banner

## Lesson mission

A top-level header introduces the page without replacing its main content.

## What this example does

A top-level header introduces the page without replacing its main content. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A page banner: the required semantic element is present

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
<h1>Learning workshop</h1>
<p>A practical place to experiment.</p></header>
```

### HTML line 2: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Learning workshop</h1>
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>A practical place to experiment.</p>
```

### HTML line 4: <main>

Identify the primary content of this preview.

```html
<main>
<h2>Today</h2>
<p>Build a card.</p></main>
```

### HTML line 5: <h2>

Introduce a major section beneath the main topic.

```html
<h2>Today</h2>
```

### HTML line 6: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Build a card.</p>
```

## Watch for this

Use unique IDs and coherent heading levels; visual boxes do not each need a new landmark.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
