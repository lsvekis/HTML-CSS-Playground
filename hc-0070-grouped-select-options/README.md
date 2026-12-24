# Grouped select options

## Lesson mission

Optgroup labels related options within one select.

## What this example does

Optgroup labels related options within one select. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Two labeled option groups are present.

## Your variation

Add another style option to the correct group.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add another style option to the correct group.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship. Attributes in this example: for="lesson".

```html
<label for="lesson">Lesson</label>
```

### HTML line 2: <select>

Offer a bounded native choice list. Attributes in this example: id="lesson".

```html
<select id="lesson">
<optgroup label="Markup">
<option>Headings</option>
<option>Forms</option></optgroup>
<optgroup label="Styles">
<option>Grid</option></optgroup></select>
```

### HTML line 3: <optgroup>

Name a related subset of select options. Attributes in this example: label="Markup".

```html
<optgroup label="Markup">
<option>Headings</option>
<option>Forms</option></optgroup>
```

### HTML line 4: <option>

Define one choice and its initial selected state.

```html
<option>Headings</option>
```

### HTML line 5: <option>

Define one choice and its initial selected state.

```html
<option>Forms</option>
```

### HTML line 6: <optgroup>

Name a related subset of select options. Attributes in this example: label="Styles".

```html
<optgroup label="Styles">
<option>Grid</option></optgroup>
```

### HTML line 7: <option>

Define one choice and its initial selected state.

```html
<option>Grid</option>
```

## Watch for this

A native control still needs a persistent name. Its type is not a backend or proof that entered information is correct.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
