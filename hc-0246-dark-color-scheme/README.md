# Dark color scheme

## Lesson mission

A dark scheme requests matching native-control treatment; the surrounding colors must also be designed.

## What this example does

A dark scheme requests matching native-control treatment; the surrounding colors must also be designed. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Dark color scheme: color-scheme computes to dark.

## Your variation

Provide dark background and light text together.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Provide dark background and light text together.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>Practice text <input class="target" value="Edit this local field"></label>
```

### HTML line 1: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: class="target", value="Edit this local field".

```html
<input class="target" value="Edit this local field">
```

### CSS line 15: color-scheme: dark

Choose text ink; compare it with the actual background. Here the source value is "dark". A dark scheme requests matching native-control treatment; the surrounding colors must also be designed.

```css
color-scheme: dark
```

## Watch for this

The illustrated color-scheme rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
