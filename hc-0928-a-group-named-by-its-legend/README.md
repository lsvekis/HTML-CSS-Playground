# A group named by its legend

## Lesson mission

A native legend names the related radio group.

## What this example does

A native legend names the related radio group. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A group named by its legend: the required semantic element is present

## Your variation

Add a third option in the same group.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a third option in the same group.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <fieldset>

Group related form controls under one legend.

```html
<fieldset>
<legend>Learning preference</legend>
<label>
<input type="radio" name="learn"> Reading</label>
<label>
<input type="radio" name="learn"> Building</label></fieldset>
```

### HTML line 2: <legend>

Name the surrounding fieldset group.

```html
<legend>Learning preference</legend>
```

### HTML line 3: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>
<input type="radio" name="learn"> Reading</label>
```

### HTML line 4: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: type="radio", name="learn".

```html
<input type="radio" name="learn">
```

### HTML line 5: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>
<input type="radio" name="learn"> Building</label>
```

### HTML line 6: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: type="radio", name="learn".

```html
<input type="radio" name="learn">
```

## Watch for this

Automated checks cover only specific issues. Keyboard, zoom, screen-reader and contrast review remain necessary.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
