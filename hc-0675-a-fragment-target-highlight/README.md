# A fragment target highlight

## Lesson mission

Target matches the element named by the current document fragment. The check sets a local fragment.

## What this example does

Target matches the element named by the current document fragment. The check sets a local fragment. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A fragment target highlight: background-color computes to rgb(219, 234, 254).

## Your variation

Change the relevant native state or selector and compare the match.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the relevant native state or selector and compare the match.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#destination".

```html
<a href="#destination">Highlight destination</a>
```

### HTML line 2: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: id="destination", class="target".

```html
<p id="destination" class="target">Destination</p>
```

### CSS line 15: background-color: #dbeafe

Set one or more surface layers and their placement. Here the source value is "#dbeafe". Target matches the element named by the current document fragment. The check sets a local fragment.

```css
background-color: #dbeafe
```

## Watch for this

Opacity, images and ancestor surfaces can change the effective background behind text.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
