# Avoiding layout tables

## Lesson mission

Page composition uses semantic blocks and CSS layout rather than data-table markup.

## What this example does

Page composition uses semantic blocks and CSS layout rather than data-table markup. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Avoiding layout tables: the required semantic element is present

## Your variation

Arrange article and aside in two columns with CSS.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Arrange article and aside in two columns with CSS.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <main>

Identify the primary content of this preview.

```html
<main>
<h1>Profile layout</h1>
<article>
<h2>Maya</h2>
<p>Frontend learner</p></article>
<aside>
<h2>Practice goal</h2>
<p>Learn Grid</p></aside>
</main>
```

### HTML line 2: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Profile layout</h1>
```

### HTML line 3: <article>

Represent independently meaningful content.

```html
<article>
<h2>Maya</h2>
<p>Frontend learner</p></article>
```

### HTML line 4: <h2>

Introduce a major section beneath the main topic.

```html
<h2>Maya</h2>
```

### HTML line 5: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Frontend learner</p>
```

### HTML line 6: <aside>

Separate complementary content from the primary reading flow.

```html
<aside>
<h2>Practice goal</h2>
<p>Learn Grid</p></aside>
```

### HTML line 7: <h2>

Introduce a major section beneath the main topic.

```html
<h2>Practice goal</h2>
```

### HTML line 8: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Learn Grid</p>
```

## Watch for this

Preserve header relationships when changing spans or columns. Do not use a data table for page composition.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
