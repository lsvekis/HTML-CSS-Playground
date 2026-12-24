# A visible contact block

## Lesson mission

Address describes contact information for the surrounding document or article. The preview does not send email.

## What this example does

Address describes contact information for the surrounding document or article. The preview does not send email. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A visible contact block: attribute href equals "mailto:hello@example.test"

## Your variation

Add a contact role without including private information.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a contact role without including private information.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <footer>

Provide closing information for the surrounding document or article.

```html
<footer>
<address>Workshop contact: <a href="mailto:hello@example.test">hello@example.test</a></address></footer>
```

### HTML line 2: <address>

Use this native element according to its HTML or SVG content model.

```html
<address>Workshop contact: <a href="mailto:hello@example.test">hello@example.test</a></address>
```

### HTML line 2: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="mailto:hello@example.test".

```html
<a href="mailto:hello@example.test">hello@example.test</a>
```

## Watch for this

Choose elements for meaning rather than default font size; use CSS for presentation.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
