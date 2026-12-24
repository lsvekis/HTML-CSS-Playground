# Decorative image alternative text

## Lesson mission

An empty alt marks a purely decorative image; omitting alt is not the same choice.

## What this example does

An empty alt marks a purely decorative image; omitting alt is not the same choice. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Decorative image alternative text: the required semantic element is present

## Your variation

Describe a situation where the image would need nonempty alt.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Describe a situation where the image would need nonempty alt.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <img>

Provide an image source, appropriate alternative text and useful dimension hints. Attributes in this example: alt="", width="100", height="60", src="data:image/svg+xml,%3Csvg xmlns=%27http://www.w3.org/2000/svg%27 width=%27100%27 height=%2760%27%3E%3Crect width=%27100%27 height=%2760%27 fill=%27%23dbeafe%27/%3E%3C/svg%3E".

```html
<img alt="" width="100" height="60" src="data:image/svg+xml,%3Csvg xmlns=%27http://www.w3.org/2000/svg%27 width=%27100%27 height=%2760%27%3E%3Crect width=%27100%27 height=%2760%27 fill=%27%23dbeafe%27/%3E%3C/svg%3E">
```

### HTML line 2: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Decorative divider above this paragraph.</p>
```

## Watch for this

Keep text alternatives consistent with meaningful image content. Decoration should not be announced twice.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
