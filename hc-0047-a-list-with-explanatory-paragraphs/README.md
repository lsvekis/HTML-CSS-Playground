# A list with explanatory paragraphs

## Lesson mission

A list item can contain structured explanatory content rather than only a short text line.

## What this example does

A list item can contain structured explanatory content rather than only a short text line. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A list with explanatory paragraphs: the required semantic element is present

## Your variation

Add a code fragment inside one explanation.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a code fragment inside one explanation.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <ul>

Group related items without implying a required order.

```html
<ul>
<li>
<strong>Predict</strong>
<p>Say what should happen before running.</p></li>
<li>
<strong>Explain</strong>
<p>Connect the result to the source.</p></li>
</ul>
```

### HTML line 2: <li>

Represent one list item; nested lists belong inside it.

```html
<li>
<strong>Predict</strong>
<p>Say what should happen before running.</p></li>
```

### HTML line 3: <strong>

Mark importance, not merely a desired bold appearance.

```html
<strong>Predict</strong>
```

### HTML line 4: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Say what should happen before running.</p>
```

### HTML line 5: <li>

Represent one list item; nested lists belong inside it.

```html
<li>
<strong>Explain</strong>
<p>Connect the result to the source.</p></li>
```

### HTML line 6: <strong>

Mark importance, not merely a desired bold appearance.

```html
<strong>Explain</strong>
```

### HTML line 7: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Connect the result to the source.</p>
```

## Watch for this

Keep destinations valid and link text meaningful. The learning preview blocks navigation to external resources.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
