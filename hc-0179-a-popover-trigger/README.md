# A popover trigger

## Lesson mission

Popover provides a native dismissible overlay without student JavaScript in supporting browsers.

## What this example does

Popover provides a native dismissible overlay without student JavaScript in supporting browsers. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A popover trigger: the required semantic element is present

## Your variation

Use the native control in the preview, then change its initial markup and rerun.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use the native control in the preview, then change its initial markup and rerun.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <button>

Use native button semantics. A type controls whether it submits, resets or requires a custom scripted action. Attributes in this example: popovertarget="hint".

```html
<button popovertarget="hint">Show hint</button>
```

### HTML line 2: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: id="hint", popover="".

```html
<div id="hint" popover>Try changing the gap.</div>
```

## Watch for this

Native initial attributes and live control state are different. Rerunning starts a fresh preview.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
