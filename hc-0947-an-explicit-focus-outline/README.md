# An explicit focus outline

## Lesson mission

Visible focus helps keyboard users track the active control.

## What this example does

Visible focus helps keyboard users track the active control. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

An explicit focus outline: outline computes to rgb(36, 79, 156) solid 3px.

## Your variation

Tab to the link and verify it remains visibly focused.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Tab to the link and verify it remains visibly focused.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: class="target", href="#practice".

```html
<a class="target" href="#practice">Practice destination</a>
```

### HTML line 2: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: id="practice".

```html
<p id="practice">Destination content</p>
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

### CSS line 22: outline: 3px solid #244f9c

Paint an additional boundary without reserving layout space. Here the source value is "3px solid #244f9c". Visible focus helps keyboard users track the active control.

```css
outline: 3px solid #244f9c
```

### CSS line 23: max-width: 250px

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "250px". Compare its contribution with the other declarations in this rule.

```css
max-width: 250px
```

## Watch for this

Keep keyboard focus visible. An outline does not reserve layout space like a border.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
