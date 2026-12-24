# A local skip link

## Lesson mission

A skip link provides a route past repeated navigation to a named main area.

## What this example does

A skip link provides a route past repeated navigation to a named main area. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A local skip link: the required semantic element is present

## Your variation

Keep the link visible on focus if you later conceal it visually.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Keep the link visible on focus if you later conceal it visually.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#main".

```html
<a href="#main">Skip to main content</a>
```

### HTML line 2: <nav>

Group navigation links and give repeated navigation areas distinguishable names. Attributes in this example: aria-label="Primary".

```html
<nav aria-label="Primary">
<a href="#main">Lesson</a></nav>
```

### HTML line 3: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#main".

```html
<a href="#main">Lesson</a>
```

### HTML line 4: <main>

Identify the primary content of this preview. Attributes in this example: id="main", tabindex="-1".

```html
<main id="main" tabindex="-1">
<h1>Lesson content</h1></main>
```

### HTML line 5: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Lesson content</h1>
```

## Watch for this

Automated checks cover only specific issues. Keyboard, zoom, screen-reader and contrast review remain necessary.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
