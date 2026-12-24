# A text field with suggestions

## Lesson mission

Suggestions supplement typing without restricting values.

## What this example does

Suggestions supplement typing without restricting values. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A text field with suggestions: the required semantic element is present

## Your variation

Use the native control in the preview, then change its initial markup and rerun.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use the native control in the preview, then change its initial markup and rerun.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>Framework-free topic <input list="suggestions"></label>
```

### HTML line 1: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: list="suggestions".

```html
<input list="suggestions">
```

### HTML line 2: <datalist>

Use this native element according to its HTML or SVG content model. Attributes in this example: id="suggestions".

```html
<datalist id="suggestions">
<option value="HTML">
<option value="CSS"></datalist>
```

### HTML line 3: <option>

Define one choice and its initial selected state. Attributes in this example: value="HTML".

```html
<option value="HTML">

```

### HTML line 4: <option>

Define one choice and its initial selected state. Attributes in this example: value="CSS".

```html
<option value="CSS">
```

## Watch for this

Native initial attributes and live control state are different. Rerunning starts a fresh preview.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
