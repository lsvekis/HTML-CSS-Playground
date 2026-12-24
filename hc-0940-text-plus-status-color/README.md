# Text plus status color

## Lesson mission

The written status retains meaning without color perception.

## What this example does

The written status retains meaning without color perception. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Text plus status color: the required semantic element is present

## Your variation

Add a needs-work state with a meaningful written description.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a needs-work state with a meaningful written description.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>
<strong>Status:</strong> <span style="color:#166534">Ready for review</span></p>
```

### HTML line 2: <strong>

Mark importance, not merely a desired bold appearance.

```html
<strong>Status:</strong>
```

### HTML line 2: <span>

Group inline content without adding an invented semantic role. Attributes in this example: style="color:#166534".

```html
<span style="color:#166534">Ready for review</span>
```

## Watch for this

Automated checks cover only specific issues. Keyboard, zoom, screen-reader and contrast review remain necessary.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
