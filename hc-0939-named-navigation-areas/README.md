# Named navigation areas

## Lesson mission

Distinct landmark names help distinguish multiple navigation regions.

## What this example does

Distinct landmark names help distinguish multiple navigation regions. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Named navigation areas: the required semantic element is present

## Your variation

Add a third navigation only if it has a distinct purpose.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a third navigation only if it has a distinct purpose.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <nav>

Group navigation links and give repeated navigation areas distinguishable names. Attributes in this example: aria-label="Primary".

```html
<nav aria-label="Primary">
<a href="#lesson">Lesson</a></nav>
```

### HTML line 2: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#lesson".

```html
<a href="#lesson">Lesson</a>
```

### HTML line 3: <nav>

Group navigation links and give repeated navigation areas distinguishable names. Attributes in this example: aria-label="On this page".

```html
<nav aria-label="On this page">
<a href="#practice">Practice</a></nav>
```

### HTML line 4: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#practice".

```html
<a href="#practice">Practice</a>
```

### HTML line 5: <main>

Identify the primary content of this preview. Attributes in this example: id="lesson".

```html
<main id="lesson">
<h1>Lesson</h1>
<section id="practice">
<h2>Practice</h2></section>
</main>
```

### HTML line 6: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Lesson</h1>
```

### HTML line 7: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: id="practice".

```html
<section id="practice">
<h2>Practice</h2></section>
```

### HTML line 8: <h2>

Introduce a major section beneath the main topic.

```html
<h2>Practice</h2>
```

## Watch for this

Automated checks cover only specific issues. Keyboard, zoom, screen-reader and contrast review remain necessary.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
