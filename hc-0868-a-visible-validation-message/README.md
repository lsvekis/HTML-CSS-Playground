# A visible validation message

## Lesson mission

A written validation message provides meaning beyond a red border.

## What this example does

A written validation message provides meaning beyond a red border. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A visible validation message: color computes to rgb(185, 28, 28).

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
<label for="name">Name</label>
<input id="name" aria-invalid="true" aria-describedby="error">
<p class="target" id="error">Enter a name before continuing.</p></form>
```

### HTML line 2: <label>

Give a form control an accessible name through nesting or an exact for/id relationship. Attributes in this example: for="name".

```html
<label for="name">Name</label>
```

### HTML line 3: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: id="name", aria-invalid="true", aria-describedby="error".

```html
<input id="name" aria-invalid="true" aria-describedby="error">
```

### HTML line 4: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: class="target", id="error".

```html
<p class="target" id="error">Enter a name before continuing.</p>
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

### CSS line 27: color: #b91c1c

Choose text ink; compare it with the actual background. Here the source value is "#b91c1c". A written validation message provides meaning beyond a red border.

```css
color: #b91c1c
```

## Watch for this

A computed color alone does not establish readable contrast against the actual background.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
