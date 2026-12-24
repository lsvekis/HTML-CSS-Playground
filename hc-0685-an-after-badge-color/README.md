# An after badge color

## Lesson mission

Decoration color should supplement a visible textual state rather than replace it.

## What this example does

Decoration color should supplement a visible textual state rather than replace it. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

An after badge color: color computes to rgb(22, 112, 74).

## Your variation

Change the decoration while keeping meaningful content in the HTML.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the decoration while keeping meaningful content in the HTML.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: class="target", data-note="Practice".

```html
<p class="target" data-note="Practice">Build small examples and compare their source carefully. This paragraph has enough text to wrap across lines.</p>
```

### CSS line 15: content: ""

This declaration belongs to .target::after; inspect whether that selector or condition currently matches. Here the source value is "\"\"". Compare its contribution with the other declarations in this rule.

```css
content: ""
```

### CSS line 16: display: inline-block

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "inline-block". Compare its contribution with the other declarations in this rule.

```css
display: inline-block
```

### CSS line 20: color: #16704a

Choose text ink; compare it with the actual background. Here the source value is "#16704a". Decoration color should supplement a visible textual state rather than replace it.

```css
color: #16704a
```

## Watch for this

A computed color alone does not establish readable contrast against the actual background.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
