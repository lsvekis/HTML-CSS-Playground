# A visibly grouped footer list

## Lesson mission

Related footer links remain a meaningful list even if CSS later displays them in a row.

## What this example does

Related footer links remain a meaningful list even if CSS later displays them in a row. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A visibly grouped footer list: the required semantic element is present

## Your variation

Style the list horizontally without changing its semantics.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Style the list horizontally without changing its semantics.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <footer>

Provide closing information for the surrounding document or article.

```html
<footer>
<h2>Workshop resources</h2>
<ul>
<li>
<a href="#help">Help</a></li>
<li>
<a href="#privacy">Privacy notes</a></li>
</ul>
</footer>
```

### HTML line 2: <h2>

Introduce a major section beneath the main topic.

```html
<h2>Workshop resources</h2>
```

### HTML line 3: <ul>

Group related items without implying a required order.

```html
<ul>
<li>
<a href="#help">Help</a></li>
<li>
<a href="#privacy">Privacy notes</a></li>
</ul>
```

### HTML line 4: <li>

Represent one list item; nested lists belong inside it.

```html
<li>
<a href="#help">Help</a></li>
```

### HTML line 5: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#help".

```html
<a href="#help">Help</a>
```

### HTML line 6: <li>

Represent one list item; nested lists belong inside it.

```html
<li>
<a href="#privacy">Privacy notes</a></li>
```

### HTML line 7: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#privacy".

```html
<a href="#privacy">Privacy notes</a>
```

### HTML line 10: <section>

Group a thematic region, usually with a meaningful heading. Attributes in this example: id="help".

```html
<section id="help"><h2>help</h2><p>Related footer links remain a meaningful list even if CSS later displays them in a row.</p></section>
```

## Watch for this

Keep destinations valid and link text meaningful. The learning preview blocks navigation to external resources.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
