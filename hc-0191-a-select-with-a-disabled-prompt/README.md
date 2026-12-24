# A select with a disabled prompt

## Lesson mission

An empty disabled prompt encourages an explicit required selection.

## What this example does

An empty disabled prompt encourages an explicit required selection. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A select with a disabled prompt: the required semantic element is present

## Your variation

Use the native control in the preview, then change its initial markup and rerun.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use the native control in the preview, then change its initial markup and rerun.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>Topic <select required>
<option value="" disabled selected>Choose a topic</option>
<option value="html">HTML</option>
<option value="css">CSS</option></select></label>
```

### HTML line 1: <select>

Offer a bounded native choice list. Attributes in this example: required="".

```html
<select required>
<option value="" disabled selected>Choose a topic</option>
<option value="html">HTML</option>
<option value="css">CSS</option></select>
```

### HTML line 2: <option>

Define one choice and its initial selected state. Attributes in this example: value="", disabled="", selected="".

```html
<option value="" disabled selected>Choose a topic</option>
```

### HTML line 3: <option>

Define one choice and its initial selected state. Attributes in this example: value="html".

```html
<option value="html">HTML</option>
```

### HTML line 4: <option>

Define one choice and its initial selected state. Attributes in this example: value="css".

```html
<option value="css">CSS</option>
```

## Watch for this

Native initial attributes and live control state are different. Rerunning starts a fresh preview.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
