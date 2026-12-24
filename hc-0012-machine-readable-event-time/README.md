# Machine-readable event time

## Lesson mission

Time pairs readable date text with a machine-readable timestamp.

## What this example does

Time pairs readable date text with a machine-readable timestamp. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Machine-readable event time: attribute datetime equals "2026-04-03T14:00:00Z"

## Your variation

Change the event date in both the attribute and visible text.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the event date in both the attribute and visible text.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Workshop starts <time datetime="2026-04-03T14:00:00Z">April 3 at 14:00 UTC</time>.</p>
```

### HTML line 1: <time>

Pair a readable time label with its machine-readable value. Attributes in this example: datetime="2026-04-03T14:00:00Z".

```html
<time datetime="2026-04-03T14:00:00Z">April 3 at 14:00 UTC</time>
```

## Watch for this

Choose elements for meaning rather than default font size; use CSS for presentation.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
