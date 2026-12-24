# A return-to-top destination

## Lesson mission

A clear fragment destination makes a return link work without JavaScript.

## What this example does

A clear fragment destination makes a return link work without JavaScript. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A return-to-top destination: the required semantic element is present

## Your variation

Add a focus-visible style to make keyboard use clear.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a focus-visible style to make keyboard use clear.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <h1>

Name the main topic with a heading rather than using a styled paragraph. Attributes in this example: id="top".

```html
<h1 id="top">Lesson notes</h1>
```

### HTML line 2: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Practice with a small source example.</p>
```

### HTML line 3: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#top".

```html
<a href="#top">Back to lesson heading</a>
```

## Watch for this

Keep destinations valid and link text meaningful. The learning preview blocks navigation to external resources.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
