# First child emphasis

## Lesson mission

First-child depends on the sibling position, not the element type alone.

## What this example does

First-child depends on the sibling position, not the element type alone. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

First child emphasis: font-weight computes to 700.

## Your variation

Change the relevant native state or selector and compare the match.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the relevant native state or selector and compare the match.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <section>

Group a thematic region, usually with a meaningful heading.

```html
<section>
<p class="target">Matching child</p></section>
```

### HTML line 2: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: class="target".

```html
<p class="target">Matching child</p>
```

### CSS line 15: font-weight: 700

Control typography; readable sizing and line spacing still require testing. Here the source value is "700". First-child depends on the sibling position, not the element type alone.

```css
font-weight: 700
```

## Watch for this

State selectors depend on actual native state. Focus checks may need a manually focused preview document.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
