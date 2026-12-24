# A current navigation item

## Lesson mission

Aria-current identifies the current destination while the link retains native semantics.

## What this example does

Aria-current identifies the current destination while the link retains native semantics. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A current navigation item: the required semantic element is present

## Your variation

Add a visible current-state style.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a visible current-state style.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <nav>

Group navigation links and give repeated navigation areas distinguishable names. Attributes in this example: aria-label="Chapters".

```html
<nav aria-label="Chapters">
<a href="#intro">Intro</a> <a href="#layout" aria-current="page">Layout</a></nav>
```

### HTML line 2: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#intro".

```html
<a href="#intro">Intro</a>
```

### HTML line 2: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#layout", aria-current="page".

```html
<a href="#layout" aria-current="page">Layout</a>
```

### HTML line 3: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: id="intro".

```html
<section id="intro"><h2>intro</h2><p>Aria-current identifies the current destination while the link retains native semantics.</p></section>
```

### HTML line 3: <h2>

Introduce a major section beneath the main topic.

```html
<h2>intro</h2>
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Aria-current identifies the current destination while the link retains native semantics.</p>
```

### HTML line 4: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: id="layout".

```html
<section id="layout"><h2>layout</h2><p>Aria-current identifies the current destination while the link retains native semantics.</p></section>
```

### HTML line 4: <h2>

Introduce a major section beneath the main topic.

```html
<h2>layout</h2>
```

## Watch for this

Keep destinations valid and link text meaningful. The learning preview blocks navigation to external resources.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
