# Bidirectional user text isolation

## Lesson mission

Bdi isolates user text direction so adjacent punctuation and numbers remain understandable.

## What this example does

Bdi isolates user text direction so adjacent punctuation and numbers remain understandable. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Bidirectional user text isolation: the required semantic element is present

## Your variation

Compare a left-to-right and right-to-left contributor name.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Compare a left-to-right and right-to-left contributor name.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Contributor: <bdi>ليلى</bdi> — 3 examples</p>
```

### HTML line 1: <bdi>

Use this native element according to its HTML or SVG content model.

```html
<bdi>ليلى</bdi>
```

## Watch for this

Choose elements for meaning rather than default font size; use CSS for presentation.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
