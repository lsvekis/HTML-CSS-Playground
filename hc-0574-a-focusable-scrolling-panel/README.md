# A focusable scrolling panel

## Lesson mission

A visible outline offset can support keyboard focus on a scrolling region with tabindex zero.

## What this example does

A visible outline offset can support keyboard focus on a scrolling region with tabindex zero. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A focusable scrolling panel: outline-offset computes to 3px.

## Your variation

Add a visible focus outline and keyboard-test the panel.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a visible focus outline and keyboard-test the panel.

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

### CSS line 15: outline-offset: 3px

Paint an additional boundary without reserving layout space. Here the source value is "3px". A visible outline offset can support keyboard focus on a scrolling region with tabindex zero.

```css
outline-offset: 3px
```

## Watch for this

The illustrated outline-offset rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
