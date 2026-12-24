# A hidden secondary draft

## Lesson mission

Hidden excludes content from normal display; it should not contain a control users still need to operate.

## What this example does

Hidden excludes content from normal display; it should not contain a control users still need to operate. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A hidden secondary draft: the required semantic element is present

## Your variation

Add relevant content while preserving the named relationships and heading structure.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add relevant content while preserving the named relationships and heading structure.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <article>

Represent independently meaningful content.

```html
<article>
<h1>Current draft</h1>
<p>Visible content.</p></article>
```

### HTML line 2: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Current draft</h1>
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Visible content.</p>
```

### HTML line 4: <article>

Represent independently meaningful content. Attributes in this example: hidden="".

```html
<article hidden>
<h2>Archived draft</h2></article>
```

### HTML line 5: <h2>

Introduce a major section beneath the main topic.

```html
<h2>Archived draft</h2>
```

## Watch for this

Use unique IDs and coherent heading levels; visual boxes do not each need a new landmark.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
