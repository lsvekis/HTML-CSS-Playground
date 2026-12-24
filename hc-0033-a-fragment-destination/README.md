# A fragment destination

## Lesson mission

A fragment link points to a unique element ID in the same document.

## What this example does

A fragment link points to a unique element ID in the same document. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A fragment destination: the required semantic element is present

## Your variation

Change both the fragment and destination ID together.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change both the fragment and destination ID together.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#answer".

```html
<a href="#answer">Jump to the answer</a>
```

### HTML line 2: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Question: what names a page topic?</p>
```

### HTML line 3: <h2>

Introduce a major section beneath the main topic. Attributes in this example: id="answer".

```html
<h2 id="answer">A heading</h2>
```

## Watch for this

Keep destinations valid and link text meaningful. The learning preview blocks navigation to external resources.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
