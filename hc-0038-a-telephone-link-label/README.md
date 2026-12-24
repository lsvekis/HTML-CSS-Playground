# A telephone link label

## Lesson mission

A telephone scheme describes a dialing action; preview navigation is disabled and no call is made.

## What this example does

A telephone scheme describes a dialing action; preview navigation is disabled and no call is made. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A telephone link label: the required semantic element is present

## Your variation

Give the link visible contact context.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Give the link visible contact context.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Demo contact: <a href="tel:+15550102030">+1 555 010 2030</a></p>
```

### HTML line 1: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="tel:+15550102030".

```html
<a href="tel:+15550102030">+1 555 010 2030</a>
```

## Watch for this

Keep destinations valid and link text meaningful. The learning preview blocks navigation to external resources.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
