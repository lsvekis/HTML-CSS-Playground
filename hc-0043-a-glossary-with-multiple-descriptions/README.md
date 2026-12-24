# A glossary with multiple descriptions

## Lesson mission

A term can legitimately have multiple description entries in a definition list.

## What this example does

A term can legitimately have multiple description entries in a definition list. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A glossary with multiple descriptions: the required semantic element is present

## Your variation

Add another term with one concise definition.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add another term with one concise definition.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <dl>

Pair terms with descriptions.

```html
<dl>
<dt>Flow</dt>
<dd>Normal document layout.</dd>
<dd>The order in which blocks are placed.</dd></dl>
```

### HTML line 2: <dt>

Supply a term or name within a description list.

```html
<dt>Flow</dt>
```

### HTML line 3: <dd>

Supply the associated explanation.

```html
<dd>Normal document layout.</dd>
```

### HTML line 4: <dd>

Supply the associated explanation.

```html
<dd>The order in which blocks are placed.</dd>
```

## Watch for this

Keep destinations valid and link text meaningful. The learning preview blocks navigation to external resources.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
