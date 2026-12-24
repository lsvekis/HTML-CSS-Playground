# Disabled control opacity

## Lesson mission

Disabled matches the native disabled state rather than a decorative class.

## What this example does

Disabled matches the native disabled state rather than a decorative class. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Disabled control opacity: opacity computes to 0.5.

## Your variation

Change the relevant native state or selector and compare the match.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the relevant native state or selector and compare the match.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>Field <input class="target" disabled></label>
```

### HTML line 1: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: class="target", disabled="".

```html
<input class="target" disabled>
```

### CSS line 15: opacity: 0.5

This declaration belongs to .target:disabled; inspect whether that selector or condition currently matches. Here the source value is "0.5". Disabled matches the native disabled state rather than a decorative class.

```css
opacity: 0.5
```

## Watch for this

Parent opacity fades all descendants together and can reduce text contrast.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
