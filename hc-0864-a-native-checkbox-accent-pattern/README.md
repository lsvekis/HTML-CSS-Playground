# A native checkbox accent pattern

## Lesson mission

Accent color preserves native checkbox behavior while adjusting its selected ink.

## What this example does

Accent color preserves native checkbox behavior while adjusting its selected ink. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A native checkbox accent pattern: accent-color computes to rgb(22, 112, 74).

## Your variation

Edit the illustrated rule, use the native controls, and check the result without submitting data.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Edit the illustrated rule, use the native controls, and check the result without submitting data.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <form>

Group controls for an intended data operation. This preview prevents submission. Attributes in this example: class="panel".

```html
<form class="panel">
<label>
<input class="target" type="checkbox" checked> Enable practice notes</label></form>
```

### HTML line 2: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>
<input class="target" type="checkbox" checked> Enable practice notes</label>
```

### HTML line 3: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: class="target", type="checkbox", checked="".

```html
<input class="target" type="checkbox" checked>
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

### CSS line 22: display: grid

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "grid". Compare its contribution with the other declarations in this rule.

```css
display: grid
```

### CSS line 23: gap: 12px

Reserve gutters between layout items without adding exterior edge spacing. Here the source value is "12px". Compare its contribution with the other declarations in this rule.

```css
gap: 12px
```

### CSS line 27: accent-color: #16704a

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "#16704a". Accent color preserves native checkbox behavior while adjusting its selected ink.

```css
accent-color: #16704a
```

## Watch for this

A decorative validation style does not itself validate the field. Keep native constraints and written messages accurate.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
