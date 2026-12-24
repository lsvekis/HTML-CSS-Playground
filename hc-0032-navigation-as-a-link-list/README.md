# Navigation as a link list

## Lesson mission

Related navigation links form a list inside a named navigation landmark.

## What this example does

Related navigation links form a list inside a named navigation landmark. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Navigation as a link list: the required semantic element is present

## Your variation

Add a third section and matching fragment link.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a third section and matching fragment link.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <nav>

Group navigation links and give repeated navigation areas distinguishable names. Attributes in this example: aria-label="Lesson sections".

```html
<nav aria-label="Lesson sections">
<ul>
<li>
<a href="#learn">Learn</a></li>
<li>
<a href="#try">Try</a></li>
</ul>
</nav>
```

### HTML line 2: <ul>

Group related items without implying a required order.

```html
<ul>
<li>
<a href="#learn">Learn</a></li>
<li>
<a href="#try">Try</a></li>
</ul>
```

### HTML line 3: <li>

Represent one list item; nested lists belong inside it.

```html
<li>
<a href="#learn">Learn</a></li>
```

### HTML line 4: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#learn".

```html
<a href="#learn">Learn</a>
```

### HTML line 5: <li>

Represent one list item; nested lists belong inside it.

```html
<li>
<a href="#try">Try</a></li>
```

### HTML line 6: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#try".

```html
<a href="#try">Try</a>
```

### HTML line 9: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: id="learn".

```html
<section id="learn">
<h2>Learn</h2></section>
```

### HTML line 10: <h2>

Introduce a major section beneath the main topic.

```html
<h2>Learn</h2>
```

## Watch for this

Keep destinations valid and link text meaningful. The learning preview blocks navigation to external resources.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
