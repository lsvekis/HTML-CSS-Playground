# A collapsible list

## Lesson mission

A disclosure can contain a structured task list without extra script.

## What this example does

A disclosure can contain a structured task list without extra script. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A collapsible list: the required semantic element is present

## Your variation

Use the native control in the preview, then change its initial markup and rerun.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use the native control in the preview, then change its initial markup and rerun.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <details>

Provide a functional native disclosure without a learner script.

```html
<details>
<summary>Three practice tasks</summary>
<ol>
<li>Predict</li>
<li>Edit</li>
<li>Explain</li>
</ol>
</details>
```

### HTML line 2: <summary>

Supply the native keyboard-operable disclosure control.

```html
<summary>Three practice tasks</summary>
```

### HTML line 3: <ol>

Express a meaningful sequence using native list structure.

```html
<ol>
<li>Predict</li>
<li>Edit</li>
<li>Explain</li>
</ol>
```

### HTML line 4: <li>

Represent one list item; nested lists belong inside it.

```html
<li>Predict</li>
```

### HTML line 5: <li>

Represent one list item; nested lists belong inside it.

```html
<li>Edit</li>
```

### HTML line 6: <li>

Represent one list item; nested lists belong inside it.

```html
<li>Explain</li>
```

## Watch for this

Native initial attributes and live control state are different. Rerunning starts a fresh preview.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
