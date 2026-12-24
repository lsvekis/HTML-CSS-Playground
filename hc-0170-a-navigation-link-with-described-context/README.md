# A navigation link with described context

## Lesson mission

A description adds context while link text remains its primary name.

## What this example does

A description adds context while link text remains its primary name. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A navigation link with described context: the required semantic element is present

## Your variation

Add relevant content while preserving the named relationships and heading structure.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add relevant content while preserving the named relationships and heading structure.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: id="hint".

```html
<p id="hint">Opens the markup section in this preview.</p>
```

### HTML line 2: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#markup", aria-describedby="hint".

```html
<a href="#markup" aria-describedby="hint">Markup notes</a>
```

### HTML line 3: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: id="markup".

```html
<section id="markup">
<h1>Markup</h1></section>
```

### HTML line 4: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Markup</h1>
```

## Watch for this

Use unique IDs and coherent heading levels; visual boxes do not each need a new landmark.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
