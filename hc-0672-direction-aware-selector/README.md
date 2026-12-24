# Direction-aware selector

## Lesson mission

Dir uses the element resolved direction.

## What this example does

Dir uses the element resolved direction. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Direction-aware selector: text-align computes to end.

## Your variation

Change the relevant native state or selector and compare the match.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the relevant native state or selector and compare the match.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: class="target", dir="rtl".

```html
<p class="target" dir="rtl">مرحبا</p>
```

### CSS line 15: text-align: end

This declaration belongs to .target:dir(rtl); inspect whether that selector or condition currently matches. Here the source value is "end". Dir uses the element resolved direction.

```css
text-align: end
```

## Watch for this

Text alignment affects inline content inside a box; it does not center the box itself.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
