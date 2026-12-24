# An explicit popover hide action

## Lesson mission

A hide action makes the close control explicit.

## What this example does

A hide action makes the close control explicit. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

An explicit popover hide action: the required semantic element is present

## Your variation

Use the native control in the preview, then change its initial markup and rerun.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use the native control in the preview, then change its initial markup and rerun.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <button>

Use native button semantics. A type controls whether it submits, resets or requires a custom scripted action. Attributes in this example: popovertarget="panel".

```html
<button popovertarget="panel">Open panel</button>
```

### HTML line 2: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: id="panel", popover="".

```html
<div id="panel" popover>
<p>Review this detail.</p>
<button popovertarget="panel" popovertargetaction="hide">Close</button></div>
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Review this detail.</p>
```

### HTML line 4: <button>

Use native button semantics. A type controls whether it submits, resets or requires a custom scripted action. Attributes in this example: popovertarget="panel", popovertargetaction="hide".

```html
<button popovertarget="panel" popovertargetaction="hide">Close</button>
```

## Watch for this

Native initial attributes and live control state are different. Rerunning starts a fresh preview.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
