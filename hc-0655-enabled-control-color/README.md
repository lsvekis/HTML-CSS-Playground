# Enabled control color

## Lesson mission

Enabled excludes controls disabled by native form semantics.

## What this example does

Enabled excludes controls disabled by native form semantics. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Enabled control color: color computes to rgb(36, 79, 156).

## Your variation

Change the relevant native state or selector and compare the match.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change the relevant native state or selector and compare the match.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship. Attributes in this example: class="group".

```html
<label class="group">Practice field <input class="target" type="text" value="Ready"></label>
```

### HTML line 1: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: class="target", type="text", value="Ready".

```html
<input class="target" type="text" value="Ready">
```

### CSS line 15: color: #244f9c

Choose text ink; compare it with the actual background. Here the source value is "#244f9c". Enabled excludes controls disabled by native form semantics.

```css
color: #244f9c
```

## Watch for this

A computed color alone does not establish readable contrast against the actual background.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
