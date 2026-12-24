# Nested lesson outline

## Lesson mission

A child list belongs inside the list item it expands.

## What this example does

A child list belongs inside the list item it expands. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Nested lesson outline: the required semantic element is present

## Your variation

Add another nested topic beneath Typography.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add another nested topic beneath Typography.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <ul>

Group related items without implying a required order.

```html
<ul>
<li>Layout<ul>
<li>Flexbox</li>
<li>Grid</li>
</ul>
</li>
<li>Typography</li>
</ul>
```

### HTML line 2: <li>

Represent one list item; nested lists belong inside it.

```html
<li>Layout<ul>
<li>Flexbox</li>
<li>Grid</li>
</ul>
</li>
```

### HTML line 2: <ul>

Group related items without implying a required order.

```html
<ul>
<li>Flexbox</li>
<li>Grid</li>
</ul>
```

### HTML line 3: <li>

Represent one list item; nested lists belong inside it.

```html
<li>Flexbox</li>
```

### HTML line 4: <li>

Represent one list item; nested lists belong inside it.

```html
<li>Grid</li>
```

### HTML line 7: <li>

Represent one list item; nested lists belong inside it.

```html
<li>Typography</li>
```

## Watch for this

Keep destinations valid and link text meaningful. The learning preview blocks navigation to external resources.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
