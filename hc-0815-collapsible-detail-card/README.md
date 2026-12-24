# Collapsible detail card

## Lesson mission

A native disclosure creates a functional expandable card without a script.

## What this example does

A native disclosure creates a functional expandable card without a script. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Collapsible detail card: border-radius computes to 12px.

## Your variation

Add a second independent disclosure.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add a second independent disclosure.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <details>

Provide a functional native disclosure without a learner script. Attributes in this example: class="panel target".

```html
<details class="panel target">
<summary>Inspect the lesson plan</summary>
<ol>
<li>Discover</li>
<li>Build</li>
<li>Explain</li>
</ol>
</details>
```

### HTML line 2: <summary>

Supply the native keyboard-operable disclosure control.

```html
<summary>Inspect the lesson plan</summary>
```

### HTML line 3: <ol>

Express a meaningful sequence using native list structure.

```html
<ol>
<li>Discover</li>
<li>Build</li>
<li>Explain</li>
</ol>
```

### HTML line 4: <li>

Represent one list item; nested lists belong inside it.

```html
<li>Discover</li>
```

### HTML line 5: <li>

Represent one list item; nested lists belong inside it.

```html
<li>Build</li>
```

### HTML line 6: <li>

Represent one list item; nested lists belong inside it.

```html
<li>Explain</li>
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

Define boundary ink that can contribute to the box dimensions. Here the source value is "12px". A native disclosure creates a functional expandable card without a script.

```css
border-radius: 12px
```

### CSS line 22: border-radius: 12px

Define boundary ink that can contribute to the box dimensions. Here the source value is "12px". A native disclosure creates a functional expandable card without a script.

```css
border-radius: 12px
```

### CSS line 26: cursor: pointer

This declaration belongs to .target summary; inspect whether that selector or condition currently matches. Here the source value is "pointer". Compare its contribution with the other declarations in this rule.

```css
cursor: pointer
```

### CSS line 27: font-weight: 700

Control typography; readable sizing and line spacing still require testing. Here the source value is "700". Compare its contribution with the other declarations in this rule.

```css
font-weight: 700
```

## Watch for this

A radius changes the border and background shape but does not automatically clip overflowing child content.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
