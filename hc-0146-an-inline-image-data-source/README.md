# An inline image data source

## Lesson mission

A local data image needs meaningful alternative text when it conveys information.

## What this example does

A local data image needs meaningful alternative text when it conveys information. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

An inline image data source: the required semantic element is present

## Your variation

Change alt to match a genuinely different illustration.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change alt to match a genuinely different illustration.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <img>

Provide an image source, appropriate alternative text and useful dimension hints. Attributes in this example: class="target", width="200", height="120", alt="Blue rectangle on a light background", src="data:image/svg+xml,%3Csvg xmlns=%27http://www.w3.org/2000/svg%27 width=%27200%27 height=%27120%27%3E%3Crect width=%27200%27 height=%27120%27 fill=%27%23244f9c%27/%3E%3C/svg%3E".

```html
<img class="target" width="200" height="120" alt="Blue rectangle on a light background" src="data:image/svg+xml,%3Csvg xmlns=%27http://www.w3.org/2000/svg%27 width=%27200%27 height=%27120%27%3E%3Crect width=%27200%27 height=%27120%27 fill=%27%23244f9c%27/%3E%3C/svg%3E">
```

## Watch for this

Keep text alternatives consistent with meaningful image content. Decoration should not be announced twice.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
