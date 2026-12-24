# A required checkbox gate

## Lesson mission

Required on a checkbox requires the user to check it for native form validity.

## What this example does

Required on a checkbox requires the user to check it for native form validity. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A required checkbox gate: the required semantic element is present

## Your variation

Use the native control in the preview, then change its initial markup and rerun.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use the native control in the preview, then change its initial markup and rerun.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <form>

Group controls for an intended data operation. This preview prevents submission.

```html
<form>
<label>
<input type="checkbox" required> Confirm this is fictional data</label>
<button>Check form</button></form>
```

### HTML line 2: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>
<input type="checkbox" required> Confirm this is fictional data</label>
```

### HTML line 3: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: type="checkbox", required="".

```html
<input type="checkbox" required>
```

### HTML line 4: <button>

Use native button semantics. A type controls whether it submits, resets or requires a custom scripted action.

```html
<button>Check form</button>
```

## Watch for this

Native initial attributes and live control state are different. Rerunning starts a fresh preview.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
