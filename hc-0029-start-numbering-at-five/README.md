# Start numbering at five

## Lesson mission

The start attribute preserves numbering when a sequence continues elsewhere.

## What this example does

The start attribute preserves numbering when a sequence continues elsewhere. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Start numbering at five: the required semantic element is present

## Your variation

Change the starting step and inspect the marker.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the starting step and inspect the marker.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <ol>

Express a meaningful sequence using native list structure. Attributes in this example: start="5".

```html
<ol start="5">
<li>Review code</li>
<li>Publish after review</li>
</ol>
```

### HTML line 2: <li>

Represent one list item; nested lists belong inside it.

```html
<li>Review code</li>
```

### HTML line 3: <li>

Represent one list item; nested lists belong inside it.

```html
<li>Publish after review</li>
```

## Watch for this

Keep destinations valid and link text meaningful. The learning preview blocks navigation to external resources.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
