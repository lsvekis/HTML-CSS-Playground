# Empty element outline

## Lesson mission

Empty ignores comments but not ordinary text nodes such as spaces.

## What this example does

Empty ignores comments but not ordinary text nodes such as spaces. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Empty element outline: outline-color computes to rgb(185, 28, 28).

## Your variation

Change the relevant native state or selector and compare the match.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the relevant native state or selector and compare the match.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="target", style="width:120px;height:60px".

```html
<div class="target" style="width:120px;height:60px"></div>
```

### CSS line 15: outline-color: #b91c1c

Paint an additional boundary without reserving layout space. Here the source value is "#b91c1c". Empty ignores comments but not ordinary text nodes such as spaces.

```css
outline-color: #b91c1c
```

## Watch for this

State selectors depend on actual native state. Focus checks may need a manually focused preview document.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
