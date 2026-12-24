# Datalist suggestions

## Lesson mission

Datalist suggests values while allowing other text; it does not restrict input to the suggestions.

## What this example does

Datalist suggests values while allowing other text; it does not restrict input to the suggestions. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Datalist suggestions: attribute list equals "skills"

## Your variation

Type a value not present in the suggestion list.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Type a value not present in the suggestion list.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship. Attributes in this example: for="skill".

```html
<label for="skill">Skill</label>
```

### HTML line 2: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: id="skill", list="skills".

```html
<input id="skill" list="skills">
```

### HTML line 3: <datalist>

Use this native element according to its HTML or SVG content model. Attributes in this example: id="skills".

```html
<datalist id="skills">
<option value="HTML">
<option value="CSS">
<option value="Accessibility"></datalist>
```

### HTML line 4: <option>

Define one choice and its initial selected state. Attributes in this example: value="HTML".

```html
<option value="HTML">

```

### HTML line 5: <option>

Define one choice and its initial selected state. Attributes in this example: value="CSS".

```html
<option value="CSS">

```

### HTML line 6: <option>

Define one choice and its initial selected state. Attributes in this example: value="Accessibility".

```html
<option value="Accessibility">
```

## Watch for this

A native control still needs a persistent name. Its type is not a backend or proof that entered information is correct.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
