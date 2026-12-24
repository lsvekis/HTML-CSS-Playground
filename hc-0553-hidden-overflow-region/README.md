# Hidden overflow region

## Lesson mission

Hidden clips overflow while creating a scroll container; clipped controls may become hard to reach.

## What this example does

Hidden clips overflow while creating a scroll container; clipped controls may become hard to reach. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Hidden overflow region: overflow computes to hidden.

## Your variation

Avoid hiding required content without another access route.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Avoid hiding required content without another access route.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <main>

Identify the primary content of this preview. Attributes in this example: class="demo".

```html
<main class="demo">
<div class="target" style="width:220px;height:110px;border:2px solid #64748b">
<p>Long content remains part of the document even when the box is constrained.</p>
<p>Second paragraph with a verylongunbreakablecomponentidentifier.</p>
<p>Third paragraph for scrolling.</p></div>
</main>
```

### HTML line 2: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="target", style="width:220px;height:110px;border:2px solid #64748b".

```html
<div class="target" style="width:220px;height:110px;border:2px solid #64748b">
<p>Long content remains part of the document even when the box is constrained.</p>
<p>Second paragraph with a verylongunbreakablecomponentidentifier.</p>
<p>Third paragraph for scrolling.</p></div>
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Long content remains part of the document even when the box is constrained.</p>
```

### HTML line 4: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Second paragraph with a verylongunbreakablecomponentidentifier.</p>
```

### HTML line 5: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Third paragraph for scrolling.</p>
```

### CSS line 15: overflow: hidden

Choose how excess content is painted or made scrollable. Here the source value is "hidden". Hidden clips overflow while creating a scroll container; clipped controls may become hard to reach.

```css
overflow: hidden
```

## Watch for this

Hiding overflow may conceal required content or keyboard controls. Test actual access before clipping.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
