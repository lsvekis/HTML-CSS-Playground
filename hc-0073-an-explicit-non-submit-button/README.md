# An explicit non-submit button

## Lesson mission

An explicit button type prevents an accidental form submission; this HTML-only example deliberately has no scripted action.

## What this example does

An explicit button type prevents an accidental form submission; this HTML-only example deliberately has no scripted action. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

An explicit non-submit button: attribute type equals "button"

## Your variation

Explain what JavaScript would be needed for a custom action.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Explain what JavaScript would be needed for a custom action.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <form>

Group controls for an intended data operation. This preview prevents submission.

```html
<form>
<button type="button">Local action placeholder</button></form>
```

### HTML line 2: <button>

Use native button semantics. A type controls whether it submits, resets or requires a custom scripted action. Attributes in this example: type="button".

```html
<button type="button">Local action placeholder</button>
```

## Watch for this

A native control still needs a persistent name. Its type is not a backend or proof that entered information is correct.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
