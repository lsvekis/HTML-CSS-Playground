# Postal pattern

## Lesson mission

Pattern supplies a whole-value constraint for a fictional postal code. The preview never submits data.

## What this example does

Pattern supplies a whole-value constraint for a fictional postal code. The preview never submits data. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Postal pattern: attribute pattern equals "[A-Z]{2}[0-9]{3}"

## Your variation

Enter AB123 and then AB12.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Enter AB123 and then AB12.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <form>

Group controls for an intended data operation. This preview prevents submission.

```html
<form>
<label for="field">Postal pattern</label>
<input id="field" type="text" pattern="[A-Z]{2}[0-9]{3}">
<button type="submit">Check native constraints</button></form>
```

### HTML line 2: <label>

Give a form control an accessible name through nesting or an exact for/id relationship. Attributes in this example: for="field".

```html
<label for="field">Postal pattern</label>
```

### HTML line 3: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: id="field", type="text", pattern="[A-Z]{2}[0-9]{3}".

```html
<input id="field" type="text" pattern="[A-Z]{2}[0-9]{3}">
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
