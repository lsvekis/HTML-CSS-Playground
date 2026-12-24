# A headed section

## Lesson mission

A visible heading names a thematic section.

## What this example does

A visible heading names a thematic section. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A headed section: the required semantic element is present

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
<h1>Workshop</h1>
<section aria-labelledby="goal">
<h2 id="goal">Goal</h2>
<p>Learn spacing.</p></section>
</main>
```

### HTML line 2: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Workshop</h1>
```

### HTML line 3: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: aria-labelledby="goal".

```html
<section aria-labelledby="goal">
<h2 id="goal">Goal</h2>
<p>Learn spacing.</p></section>
```

### HTML line 4: <h2>

Introduce a major section beneath the main topic. Attributes in this example: id="goal".

```html
<h2 id="goal">Goal</h2>
```

### HTML line 5: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Learn spacing.</p>
```

## Watch for this

Use unique IDs and coherent heading levels; visual boxes do not each need a new landmark.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
