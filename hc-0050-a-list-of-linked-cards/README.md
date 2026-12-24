# A list of linked cards

## Lesson mission

A list groups cards while each card keeps a heading and descriptive destination.

## What this example does

A list groups cards while each card keeps a heading and descriptive destination. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A list of linked cards: the required semantic element is present

## Your variation

Avoid nested interactive elements inside each card link.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Avoid nested interactive elements inside each card link.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <ul>

Group related items without implying a required order.

```html
<ul>
<li>
<article>
<h2>
<a href="#one">Spacing lab</a></h2>
<p>Practice padding.</p></article>
</li>
<li>
<article>
<h2>
<a href="#two">Grid lab</a></h2>
<p>Practice tracks.</p></article>
</li>
</ul>
```

### HTML line 2: <li>

Represent one list item; nested lists belong inside it.

```html
<li>
<article>
<h2>
<a href="#one">Spacing lab</a></h2>
<p>Practice padding.</p></article>
</li>
```

### HTML line 3: <article>

Represent independently meaningful content.

```html
<article>
<h2>
<a href="#one">Spacing lab</a></h2>
<p>Practice padding.</p></article>
```

### HTML line 4: <h2>

Introduce a major section beneath the main topic.

```html
<h2>
<a href="#one">Spacing lab</a></h2>
```

### HTML line 5: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#one".

```html
<a href="#one">Spacing lab</a>
```

### HTML line 6: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Practice padding.</p>
```

### HTML line 8: <li>

Represent one list item; nested lists belong inside it.

```html
<li>
<article>
<h2>
<a href="#two">Grid lab</a></h2>
<p>Practice tracks.</p></article>
</li>
```

### HTML line 9: <article>

Represent independently meaningful content.

```html
<article>
<h2>
<a href="#two">Grid lab</a></h2>
<p>Practice tracks.</p></article>
```

## Watch for this

Keep destinations valid and link text meaningful. The learning preview blocks navigation to external resources.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
