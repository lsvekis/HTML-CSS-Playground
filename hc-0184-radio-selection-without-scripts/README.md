# Radio selection without scripts

## Lesson mission

Radio behavior is built into the browser when names match.

## What this example does

Radio behavior is built into the browser when names match. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Radio selection without scripts: the required semantic element is present

## Your variation

Use the native control in the preview, then change its initial markup and rerun.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use the native control in the preview, then change its initial markup and rerun.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <fieldset>

Group related form controls under one legend.

```html
<fieldset>
<legend>Preview width</legend>
<label>
<input type="radio" name="width" checked> Compact</label>
<label>
<input type="radio" name="width"> Wide</label></fieldset>
```

### HTML line 2: <legend>

Name the surrounding fieldset group.

```html
<legend>Preview width</legend>
```

### HTML line 3: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>
<input type="radio" name="width" checked> Compact</label>
```

### HTML line 4: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: type="radio", name="width", checked="".

```html
<input type="radio" name="width" checked>
```

### HTML line 5: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>
<input type="radio" name="width"> Wide</label>
```

### HTML line 6: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: type="radio", name="width".

```html
<input type="radio" name="width">
```

## Watch for this

Native initial attributes and live control state are different. Rerunning starts a fresh preview.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
