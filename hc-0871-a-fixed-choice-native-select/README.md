# A fixed-choice native select

## Lesson mission

A minimum width keeps short select labels from collapsing but must be tested on small screens.

## What this example does

A minimum width keeps short select labels from collapsing but must be tested on small screens. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A fixed-choice native select: min-width computes to 180px.

## Your variation

Edit the illustrated rule, use the native controls, and check the result without submitting data.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Edit the illustrated rule, use the native controls, and check the result without submitting data.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <label>

Give a form control an accessible name through nesting or an exact for/id relationship. Attributes in this example: class="panel".

```html
<label class="panel">Topic <select class="target">
<option>HTML</option>
<option>CSS</option></select></label>
```

### HTML line 1: <select>

Offer a bounded native choice list. Attributes in this example: class="target".

```html
<select class="target">
<option>HTML</option>
<option>CSS</option></select>
```

### HTML line 2: <option>

Define one choice and its initial selected state.

```html
<option>HTML</option>
```

### HTML line 3: <option>

Define one choice and its initial selected state.

```html
<option>CSS</option>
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

### CSS line 27: min-width: 180px

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "180px". A minimum width keeps short select labels from collapsing but must be tested on small screens.

```css
min-width: 180px
```

## Watch for this

A decorative validation style does not itself validate the field. Keep native constraints and written messages accurate.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
