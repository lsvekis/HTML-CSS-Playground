# Single topic select

## Lesson mission

A select presents a bounded choice list with a chosen initial option.

## What this example does

A select presents a bounded choice list with a chosen initial option. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Single topic select: the specified content is present

## Your variation

Add a third option and make it the initial choice.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a third option and make it the initial choice.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship. Attributes in this example: for="topic".

```html
<label for="topic">Topic</label>
```

### HTML line 2: <select>

Offer a bounded native choice list. Attributes in this example: id="topic".

```html
<select id="topic">
<option>HTML</option>
<option selected>CSS</option></select>
```

### HTML line 3: <option>

Define one choice and its initial selected state.

```html
<option>HTML</option>
```

### HTML line 4: <option>

Define one choice and its initial selected state. Attributes in this example: selected="".

```html
<option selected>CSS</option>
```

## Watch for this

A native control still needs a persistent name. Its type is not a backend or proof that entered information is correct.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
