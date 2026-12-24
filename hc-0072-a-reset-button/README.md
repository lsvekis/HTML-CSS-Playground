# A reset button

## Lesson mission

A reset button restores control defaults; it does not clear every field to an empty value.

## What this example does

A reset button restores control defaults; it does not clear every field to an empty value. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A reset button: attribute type equals "reset"

## Your variation

Edit the field and activate Restore default.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Edit the field and activate Restore default.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <form>

Group controls for an intended data operation. This preview prevents submission.

```html
<form>
<label>Name <input name="name" value="Guest"></label>
<button type="reset">Restore default</button></form>
```

### HTML line 2: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>Name <input name="name" value="Guest"></label>
```

### HTML line 2: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: name="name", value="Guest".

```html
<input name="name" value="Guest">
```

### HTML line 3: <button>

Use native button semantics. A type controls whether it submits, resets or requires a custom scripted action. Attributes in this example: type="reset".

```html
<button type="reset">Restore default</button>
```

## Watch for this

A native control still needs a persistent name. Its type is not a backend or proof that entered information is correct.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
