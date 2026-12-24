# Local date and time

## Lesson mission

Datetime-local captures wall-clock fields without an offset.

## What this example does

Datetime-local captures wall-clock fields without an offset. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Local date and time: attribute type equals "datetime-local"

## Your variation

Change the initial value and inspect the native control.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the initial value and inspect the native control.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <form>

Group controls for an intended data operation. This preview prevents submission.

```html
<form>
<label for="value">Local date and time</label>
<input id="value" name="value" type="datetime-local" value="2026-04-03T14:30"></form>
```

### HTML line 2: <label>

Give a form control an accessible name through nesting or an exact for/id relationship. Attributes in this example: for="value".

```html
<label for="value">Local date and time</label>
```

### HTML line 3: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: id="value", name="value", type="datetime-local", value="2026-04-03T14:30".

```html
<input id="value" name="value" type="datetime-local" value="2026-04-03T14:30">
```

## Watch for this

A native control still needs a persistent name. Its type is not a backend or proof that entered information is correct.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
