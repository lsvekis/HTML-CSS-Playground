# Override one list item number

## Lesson mission

A value on an ordered-list item changes that item and following native numbering.

## What this example does

A value on an ordered-list item changes that item and following native numbering. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Override one list item number: the required semantic element is present

## Your variation

Explain the number assigned to the last item.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Explain the number assigned to the last item.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <ol>

Express a meaningful sequence using native list structure.

```html
<ol>
<li>First</li>
<li value="10">Jump to ten</li>
<li>Continue</li>
</ol>
```

### HTML line 2: <li>

Represent one list item; nested lists belong inside it.

```html
<li>First</li>
```

### HTML line 3: <li>

Represent one list item; nested lists belong inside it. Attributes in this example: value="10".

```html
<li value="10">Jump to ten</li>
```

### HTML line 4: <li>

Represent one list item; nested lists belong inside it.

```html
<li>Continue</li>
```

## Watch for this

Keep destinations valid and link text meaningful. The learning preview blocks navigation to external resources.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
