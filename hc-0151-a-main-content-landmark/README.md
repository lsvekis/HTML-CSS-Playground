# A main content landmark

## Lesson mission

Main identifies the page’s primary content, distinct from repeated site navigation.

## What this example does

Main identifies the page’s primary content, distinct from repeated site navigation. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A main content landmark: the required semantic element is present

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
<p>Workshop</p></header>
```

### HTML line 2: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Workshop</p>
```

### HTML line 3: <main>

Identify the primary content of this preview.

```html
<main>
<h1>Main lesson</h1>
<p>Primary content belongs here.</p></main>
```

### HTML line 4: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Main lesson</h1>
```

### HTML line 5: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Primary content belongs here.</p>
```

### HTML line 6: <footer>

Provide closing information for the surrounding document or article.

```html
<footer>
<p>DiscoveryVIP practice</p></footer>
```

### HTML line 7: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>DiscoveryVIP practice</p>
```

## Watch for this

Use unique IDs and coherent heading levels; visual boxes do not each need a new landmark.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
