# A table of contents

## Lesson mission

Visible labeling connects a navigation landmark to its heading.

## What this example does

Visible labeling connects a navigation landmark to its heading. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A table of contents: the required semantic element is present

## Your variation

Verify every fragment points to exactly one section.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Verify every fragment points to exactly one section.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <nav>

Group navigation links and give repeated navigation areas distinguishable names. Attributes in this example: aria-labelledby="toc".

```html
<nav aria-labelledby="toc">
<h2 id="toc">On this page</h2>
<ol>
<li>
<a href="#html">HTML</a></li>
<li>
<a href="#css">CSS</a></li>
</ol>
</nav>
```

### HTML line 2: <h2>

Introduce a major section beneath the main topic. Attributes in this example: id="toc".

```html
<h2 id="toc">On this page</h2>
```

### HTML line 3: <ol>

Express a meaningful sequence using native list structure.

```html
<ol>
<li>
<a href="#html">HTML</a></li>
<li>
<a href="#css">CSS</a></li>
</ol>
```

### HTML line 4: <li>

Represent one list item; nested lists belong inside it.

```html
<li>
<a href="#html">HTML</a></li>
```

### HTML line 5: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#html".

```html
<a href="#html">HTML</a>
```

### HTML line 6: <li>

Represent one list item; nested lists belong inside it.

```html
<li>
<a href="#css">CSS</a></li>
```

### HTML line 7: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#css".

```html
<a href="#css">CSS</a>
```

### HTML line 10: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: id="html".

```html
<section id="html">
<h2>HTML</h2></section>
```

## Watch for this

Keep destinations valid and link text meaningful. The learning preview blocks navigation to external resources.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
