# A wrapping action row

## Lesson mission

Wrapping keeps action labels accessible at narrow widths.

## What this example does

Wrapping keeps action labels accessible at narrow widths. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A wrapping action row: flex-wrap computes to wrap.

## Your variation

Edit the illustrated rule, use the native controls, and check the result without submitting data.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Edit the illustrated rule, use the native controls, and check the result without submitting data.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <form>

Group controls for an intended data operation. This preview prevents submission. Attributes in this example: class="panel target".

```html
<form class="panel target">
<label>Name <input id="name" name="name" required placeholder="Example: Maya"></label>
<label>Email <input type="email" name="email" required></label>
<p id="hint">Use fictional details only.</p>
<div class="actions">
<button type="submit">Check locally</button>
<button type="reset">Reset</button></div>
</form>
```

### HTML line 2: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>Name <input id="name" name="name" required placeholder="Example: Maya"></label>
```

### HTML line 2: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: id="name", name="name", required="", placeholder="Example: Maya".

```html
<input id="name" name="name" required placeholder="Example: Maya">
```

### HTML line 3: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>Email <input type="email" name="email" required></label>
```

### HTML line 3: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: type="email", name="email", required="".

```html
<input type="email" name="email" required>
```

### HTML line 4: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: id="hint".

```html
<p id="hint">Use fictional details only.</p>
```

### HTML line 5: <div>

Group blocks when a more specific semantic element is not warranted. Attributes in this example: class="actions".

```html
<div class="actions">
<button type="submit">Check locally</button>
<button type="reset">Reset</button></div>
```

### HTML line 6: <button>

Use native button semantics. A type controls whether it submits, resets or requires a custom scripted action. Attributes in this example: type="submit".

```html
<button type="submit">Check locally</button>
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

### CSS line 27: display: flex

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "flex". Compare its contribution with the other declarations in this rule.

```css
display: flex
```

### CSS line 28: gap: 12px

Reserve gutters between layout items without adding exterior edge spacing. Here the source value is "12px". Compare its contribution with the other declarations in this rule.

```css
gap: 12px
```

### CSS line 32: flex-wrap: wrap

Configure a one-dimensional layout or the way one item shares available space. Here the source value is "wrap". Wrapping keeps action labels accessible at narrow widths.

```css
flex-wrap: wrap
```

## Watch for this

Wrapping changes line formation; it does not fix an unbreakable child intrinsic minimum by itself.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
