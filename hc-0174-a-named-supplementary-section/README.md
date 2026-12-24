# A named supplementary section

## Lesson mission

A supplementary landmark can have an explicit visible name.

## What this example does

A supplementary landmark can have an explicit visible name. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A named supplementary section: the required semantic element is present

## Your variation

Add relevant content while preserving the named relationships and heading structure.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add relevant content while preserving the named relationships and heading structure.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <aside>

Separate complementary content from the primary reading flow. Attributes in this example: aria-labelledby="resources".

```html
<aside aria-labelledby="resources">
<h2 id="resources">Extra practice</h2>
<p>Try another width.</p></aside>
```

### HTML line 2: <h2>

Introduce a major section beneath the main topic. Attributes in this example: id="resources".

```html
<h2 id="resources">Extra practice</h2>
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Try another width.</p>
```

## Watch for this

Use unique IDs and coherent heading levels; visual boxes do not each need a new landmark.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
