# Relational parent selector

## Lesson mission

The selector section:has(input:checked) chooses the demonstrated element. Matching is separate from the property value; specificity and source order resolve competing rules.

## What this example does

The selector section:has(input:checked) chooses the demonstrated element. Matching is separate from the property value; specificity and source order resolve competing rules. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Relational parent selector: color computes to rgb(36, 79, 156).

## Your variation

Change which element matches while retaining the color declaration.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change which element matches while retaining the color declaration.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <main>

Identify the primary content of this preview.

```html
<main>
<section id="panel" class="demo">
<h2 class="heading">Selector laboratory</h2>
<p class="target note" data-state="ready" lang="en-GB">Matched practice text</p>
<p class="note">Another paragraph</p>
<ul>
<li>First</li>
<li class="chosen">Second</li>
<li>Third</li>
</ul>
<label>
<input type="checkbox" checked>Selected</label>
<a href="#target">Practice link</a>
<p id="target">Destination</p></section>
</main>
```

### HTML line 2: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: id="panel", class="demo".

```html
<section id="panel" class="demo">
<h2 class="heading">Selector laboratory</h2>
<p class="target note" data-state="ready" lang="en-GB">Matched practice text</p>
<p class="note">Another paragraph</p>
<ul>
<li>First</li>
<li class="chosen">Second</li>
<li>Third</li>
</ul>
<label>
<input type="checkbox" checked>Selected</label>
<a href="#target">Practice link</a>
<p id="target">Destination</p></section>
```

### HTML line 3: <h2>

Introduce a major section beneath the main topic. Attributes in this example: class="heading".

```html
<h2 class="heading">Selector laboratory</h2>
```

### HTML line 4: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: class="target note", data-state="ready", lang="en-GB".

```html
<p class="target note" data-state="ready" lang="en-GB">Matched practice text</p>
```

### HTML line 5: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: class="note".

```html
<p class="note">Another paragraph</p>
```

### HTML line 6: <ul>

Group related items without implying a required order.

```html
<ul>
<li>First</li>
<li class="chosen">Second</li>
<li>Third</li>
</ul>
```

### HTML line 7: <li>

Represent one list item; nested lists belong inside it.

```html
<li>First</li>
```

### HTML line 8: <li>

Represent one list item; nested lists belong inside it. Attributes in this example: class="chosen".

```html
<li class="chosen">Second</li>
```

### CSS line 15: color: #244f9c

Choose text ink; compare it with the actual background. Here the source value is "#244f9c". The selector section:has(input:checked) chooses the demonstrated element. Matching is separate from the property value; specificity and source order resolve competing rules.

```css
color: #244f9c
```

## Watch for this

A computed color alone does not establish readable contrast against the actual background.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
