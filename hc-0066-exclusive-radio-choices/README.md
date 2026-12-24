# Exclusive radio choices

## Lesson mission

A shared radio name ensures only one choice in the group is checked.

## What this example does

A shared radio name ensures only one choice in the group is checked. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Two radio choices share the same group name.

## Your variation

Select Visual in the preview, then compare with the checked attribute.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Select Visual in the preview, then compare with the checked attribute.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <fieldset>

Group related form controls under one legend.

```html
<fieldset>
<legend>Lesson format</legend>
<label>
<input type="radio" name="format" value="text" checked>Text</label>
<label>
<input type="radio" name="format" value="visual">Visual</label></fieldset>
```

### HTML line 2: <legend>

Name the surrounding fieldset group.

```html
<legend>Lesson format</legend>
```

### HTML line 3: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>
<input type="radio" name="format" value="text" checked>Text</label>
```

### HTML line 4: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: type="radio", name="format", value="text", checked="".

```html
<input type="radio" name="format" value="text" checked>
```

### HTML line 5: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>
<input type="radio" name="format" value="visual">Visual</label>
```

### HTML line 6: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: type="radio", name="format", value="visual".

```html
<input type="radio" name="format" value="visual">
```

## Watch for this

A native control still needs a persistent name. Its type is not a backend or proof that entered information is correct.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
