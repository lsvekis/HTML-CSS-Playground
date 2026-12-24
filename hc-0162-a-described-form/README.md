# A described form

## Lesson mission

A description reference supplies form guidance without replacing field labels.

## What this example does

A description reference supplies form guidance without replacing field labels. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A described form: the required semantic element is present

## Your variation

Add relevant content while preserving the named relationships and heading structure.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add relevant content while preserving the named relationships and heading structure.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: id="instructions".

```html
<p id="instructions">Use fictional details only.</p>
```

### HTML line 2: <form>

Group controls for an intended data operation. This preview prevents submission. Attributes in this example: aria-describedby="instructions".

```html
<form aria-describedby="instructions">
<label>Name <input name="name"></label></form>
```

### HTML line 3: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>Name <input name="name"></label>
```

### HTML line 3: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: name="name".

```html
<input name="name">
```

## Watch for this

Use unique IDs and coherent heading levels; visual boxes do not each need a new landmark.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
