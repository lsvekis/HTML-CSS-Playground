# Safe new-tab intent

## Lesson mission

The text announces a new-tab intent and rel restricts opener/referrer relationships when deployed. Preview links remain local-only.

## What this example does

The text announces a new-tab intent and rel restricts opener/referrer relationships when deployed. Preview links remain local-only. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Safe new-tab intent: the required semantic element is present

## Your variation

Explain why same-tab navigation may be easier for some learners.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Explain why same-tab navigation may be easier for some learners.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="https://example.test", target="_blank", rel="noopener noreferrer".

```html
<a href="https://example.test" target="_blank" rel="noopener noreferrer">Example resource (new tab)</a>
```

## Watch for this

Keep destinations valid and link text meaningful. The learning preview blocks navigation to external resources.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
