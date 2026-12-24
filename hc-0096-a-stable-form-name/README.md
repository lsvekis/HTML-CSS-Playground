# A stable form name

## Lesson mission

The name identifies the field in submitted form data. The preview never submits data.

## What this example does

The name identifies the field in submitted form data. The preview never submits data. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A stable form name: attribute name equals "displayName"

## Your variation

Change the id without changing name and explain their different roles.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the id without changing name and explain their different roles.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <form>

Group controls for an intended data operation. This preview prevents submission.

```html
<form>
<label for="field">A stable form name</label>
<input id="field" type="text" name="displayName">
<button type="submit">Check native constraints</button></form>
```

### HTML line 2: <label>

Give a form control an accessible name through nesting or an exact for/id relationship. Attributes in this example: for="field".

```html
<label for="field">A stable form name</label>
```

### HTML line 3: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: id="field", type="text", name="displayName".

```html
<input id="field" type="text" name="displayName">
```

### HTML line 4: <button>

Use native button semantics. A type controls whether it submits, resets or requires a custom scripted action. Attributes in this example: type="submit".

```html
<button type="submit">Check native constraints</button>
```

## Watch for this

Client-side constraints support feedback; a deployed application must validate data at its trusted boundary too.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
