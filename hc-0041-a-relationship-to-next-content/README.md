# A relationship to next content

## Lesson mission

Rel can describe a relationship between linked resources; it does not implement a learning path by itself.

## What this example does

Rel can describe a relationship between linked resources; it does not implement a learning path by itself. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A relationship to next content: the required semantic element is present

## Your variation

Add a matching previous link in chapter two.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a matching previous link in chapter two.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#chapter-two", rel="next".

```html
<a href="#chapter-two" rel="next">Continue to chapter two</a>
```

### HTML line 2: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: id="chapter-two".

```html
<section id="chapter-two">
<h2>Chapter two</h2></section>
```

### HTML line 3: <h2>

Introduce a major section beneath the main topic.

```html
<h2>Chapter two</h2>
```

## Watch for this

Keep destinations valid and link text meaningful. The learning preview blocks navigation to external resources.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
