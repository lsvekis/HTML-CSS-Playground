# Named secondary navigation

## Lesson mission

Different navigation names clarify which links each landmark contains.

## What this example does

Different navigation names clarify which links each landmark contains. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Named secondary navigation: the required semantic element is present

## Your variation

Add relevant content while preserving the named relationships and heading structure.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add relevant content while preserving the named relationships and heading structure.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <nav>

Group navigation links and give repeated navigation areas distinguishable names. Attributes in this example: aria-label="Primary".

```html
<nav aria-label="Primary">
<a href="#home">Home</a></nav>
```

### HTML line 2: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#home".

```html
<a href="#home">Home</a>
```

### HTML line 3: <nav>

Group navigation links and give repeated navigation areas distinguishable names. Attributes in this example: aria-label="Lesson sections".

```html
<nav aria-label="Lesson sections">
<a href="#code">Code</a></nav>
```

### HTML line 4: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#code".

```html
<a href="#code">Code</a>
```

### HTML line 5: <main>

Identify the primary content of this preview. Attributes in this example: id="code".

```html
<main id="code">
<h1>Code</h1></main>
```

### HTML line 6: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Code</h1>
```

### HTML line 7: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: id="home".

```html
<section id="home"><h2>home</h2><p>Different navigation names clarify which links each landmark contains.</p></section>
```

### HTML line 7: <h2>

Introduce a major section beneath the main topic.

```html
<h2>home</h2>
```

## Watch for this

Use unique IDs and coherent heading levels; visual boxes do not each need a new landmark.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
