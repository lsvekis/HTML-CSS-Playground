# A grouped pair of native meters

## Lesson mission

Meter and progress communicate different measurement semantics despite similar visuals.

## What this example does

Meter and progress communicate different measurement semantics despite similar visuals. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A grouped pair of native meters: the required semantic element is present

## Your variation

Use the native control in the preview, then change its initial markup and rerun.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use the native control in the preview, then change its initial markup and rerun.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <section>

Group a thematic region, usually with a meaningful heading.

```html
<section>
<h1>Demo measurements</h1>
<label>Storage <meter value="3" max="10">3 of 10</meter></label>
<label>Tasks <progress value="2" max="5">2 of 5</progress></label></section>
```

### HTML line 2: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Demo measurements</h1>
```

### HTML line 3: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>Storage <meter value="3" max="10">3 of 10</meter></label>
```

### HTML line 3: <meter>

Represent a bounded measurement rather than task completion. Attributes in this example: value="3", max="10".

```html
<meter value="3" max="10">3 of 10</meter>
```

### HTML line 4: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>Tasks <progress value="2" max="5">2 of 5</progress></label>
```

### HTML line 4: <progress>

Represent task completion with a meaningful label and maximum. Attributes in this example: value="2", max="5".

```html
<progress value="2" max="5">2 of 5</progress>
```

## Watch for this

Native initial attributes and live control state are different. Rerunning starts a fresh preview.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
