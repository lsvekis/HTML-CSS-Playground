# A breadcrumb trail

## Lesson mission

A named navigation and ordered trail communicate the route to the current location.

## What this example does

A named navigation and ordered trail communicate the route to the current location. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A breadcrumb trail: the required semantic element is present

## Your variation

Keep separators decorative rather than part of link names.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Keep separators decorative rather than part of link names.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <nav>

Group navigation links and give repeated navigation areas distinguishable names. Attributes in this example: aria-label="Breadcrumb".

```html
<nav aria-label="Breadcrumb">
<ol>
<li>
<a href="#home">Home</a></li>
<li>
<span aria-current="page">Forms</span></li>
</ol>
</nav>
```

### HTML line 2: <ol>

Express a meaningful sequence using native list structure.

```html
<ol>
<li>
<a href="#home">Home</a></li>
<li>
<span aria-current="page">Forms</span></li>
</ol>
```

### HTML line 3: <li>

Represent one list item; nested lists belong inside it.

```html
<li>
<a href="#home">Home</a></li>
```

### HTML line 4: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#home".

```html
<a href="#home">Home</a>
```

### HTML line 5: <li>

Represent one list item; nested lists belong inside it.

```html
<li>
<span aria-current="page">Forms</span></li>
```

### HTML line 6: <span>

Group inline content without adding an invented semantic role. Attributes in this example: aria-current="page".

```html
<span aria-current="page">Forms</span>
```

### HTML line 9: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: id="home".

```html
<section id="home"><h2>home</h2><p>A named navigation and ordered trail communicate the route to the current location.</p></section>
```

### HTML line 9: <h2>

Introduce a major section beneath the main topic.

```html
<h2>home</h2>
```

## Watch for this

Keep destinations valid and link text meaningful. The learning preview blocks navigation to external resources.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
