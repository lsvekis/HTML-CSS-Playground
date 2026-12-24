# Natural replaced-content size

## Lesson mission

None keeps natural replaced content sizing within the box.

## What this example does

None keeps natural replaced content sizing within the box. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Natural replaced-content size: object-fit computes to none.

## Your variation

Compare with scale-down.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Compare with scale-down.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <img>

Provide an image source, appropriate alternative text and useful dimension hints. Attributes in this example: class="target", width="200", height="140", alt="Blue sample", src="data:image/svg+xml,%3Csvg xmlns=%27http://www.w3.org/2000/svg%27 width=%27200%27 height=%27120%27%3E%3Crect width=%27200%27 height=%27120%27 fill=%27%23244f9c%27/%3E%3C/svg%3E".

```html
<img class="target" width="200" height="140" alt="Blue sample" src="data:image/svg+xml,%3Csvg xmlns=%27http://www.w3.org/2000/svg%27 width=%27200%27 height=%27120%27%3E%3Crect width=%27200%27 height=%27120%27 fill=%27%23244f9c%27/%3E%3C/svg%3E">
```

### CSS line 15: object-fit: none

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "none". None keeps natural replaced content sizing within the box.

```css
object-fit: none
```

## Watch for this

Object-fit affects replaced content such as images. It does not change the image element box dimensions.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
