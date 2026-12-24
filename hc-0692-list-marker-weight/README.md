# List marker weight

## Lesson mission

A marker can have typographic emphasis independently of item content.

## What this example does

A marker can have typographic emphasis independently of item content. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

List marker weight: font-weight computes to 700.

## Your variation

Change the decoration while keeping meaningful content in the HTML.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the decoration while keeping meaningful content in the HTML.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <ul>

Group related items without implying a required order.

```html
<ul>
<li class="target">Practice item</li>
</ul>
```

### HTML line 2: <li>

Represent one list item; nested lists belong inside it. Attributes in this example: class="target".

```html
<li class="target">Practice item</li>
```

### CSS line 15: font-weight: 700

Control typography; readable sizing and line spacing still require testing. Here the source value is "700". A marker can have typographic emphasis independently of item content.

```css
font-weight: 700
```

## Watch for this

Generated content is not a reliable place for essential labels, values or instructions.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
