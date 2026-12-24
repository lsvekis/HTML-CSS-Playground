# A visible form group legend

## Lesson mission

Legend names a related group of controls rather than one individual field.

## What this example does

Legend names a related group of controls rather than one individual field. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A visible form group legend: the required semantic element is present

## Your variation

Add relevant content while preserving the named relationships and heading structure.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add relevant content while preserving the named relationships and heading structure.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <form>

Group controls for an intended data operation. This preview prevents submission.

```html
<form>
<fieldset>
<legend>Contact preference</legend>
<label>
<input type="radio" name="contact"> Email</label>
<label>
<input type="radio" name="contact"> Phone</label></fieldset>
</form>
```

### HTML line 2: <fieldset>

Group related form controls under one legend.

```html
<fieldset>
<legend>Contact preference</legend>
<label>
<input type="radio" name="contact"> Email</label>
<label>
<input type="radio" name="contact"> Phone</label></fieldset>
```

### HTML line 3: <legend>

Name the surrounding fieldset group.

```html
<legend>Contact preference</legend>
```

### HTML line 4: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>
<input type="radio" name="contact"> Email</label>
```

### HTML line 5: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: type="radio", name="contact".

```html
<input type="radio" name="contact">
```

### HTML line 6: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>
<input type="radio" name="contact"> Phone</label>
```

### HTML line 7: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: type="radio", name="contact".

```html
<input type="radio" name="contact">
```

## Watch for this

Use unique IDs and coherent heading levels; visual boxes do not each need a new landmark.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
