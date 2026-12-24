# A long label that wraps

## Lesson mission

A wrapping label avoids clipping important action wording in narrow layouts.

## What this example does

A wrapping label avoids clipping important action wording in narrow layouts. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A long label that wraps: white-space computes to normal.

## Your variation

Increase browser text size and check that the label remains available.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Increase browser text size and check that the label remains available.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <button>

Use native button semantics. A type controls whether it submits, resets or requires a custom scripted action. Attributes in this example: class="target", type="button".

```html
<button class="target" type="button">A deliberately longer descriptive control label</button>
```

### HTML line 2: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>This example demonstrates wrapping and has no custom scripted action.</p>
```

### CSS line 15: max-width: 680px

This declaration belongs to .panel; inspect whether that selector or condition currently matches. Here the source value is "680px". Compare its contribution with the other declarations in this rule.

```css
max-width: 680px
```

### CSS line 16: padding: 20px

Reserve interior space between the content and its border. Here the source value is "20px". Compare its contribution with the other declarations in this rule.

```css
padding: 20px
```

### CSS line 17: border: 1px solid #94a3b8

Define boundary ink that can contribute to the box dimensions. Here the source value is "1px solid #94a3b8". Compare its contribution with the other declarations in this rule.

```css
border: 1px solid #94a3b8
```

### CSS line 18: border-radius: 12px

Define boundary ink that can contribute to the box dimensions. Here the source value is "12px". Compare its contribution with the other declarations in this rule.

```css
border-radius: 12px
```

### CSS line 22: white-space: normal

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "normal". A wrapping label avoids clipping important action wording in narrow layouts.

```css
white-space: normal
```

### CSS line 23: max-width: 250px

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "250px". Compare its contribution with the other declarations in this rule.

```css
max-width: 250px
```

## Watch for this

Preserving spaces or preventing wrapping can cause overflow. Test a long line and a narrow viewport.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
