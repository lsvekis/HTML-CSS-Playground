# Valid input background

## Lesson mission

Valid describes a field satisfying its native constraints, not business approval.

## What this example does

Valid describes a field satisfying its native constraints, not business approval. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Valid input background: background-color computes to rgb(220, 252, 231).

## Your variation

Change the relevant native state or selector and compare the match.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the relevant native state or selector and compare the match.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>Name <input class="target" required value="Maya"></label>
```

### HTML line 1: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: class="target", required="", value="Maya".

```html
<input class="target" required value="Maya">
```

### CSS line 15: background-color: #dcfce7

Set one or more surface layers and their placement. Here the source value is "#dcfce7". Valid describes a field satisfying its native constraints, not business approval.

```css
background-color: #dcfce7
```

## Watch for this

Opacity, images and ancestor surfaces can change the effective background behind text.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
