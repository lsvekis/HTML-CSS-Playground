# A selected card state

## Lesson mission

An outline can emphasize selection without changing the card dimensions.

## What this example does

An outline can emphasize selection without changing the card dimensions. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A selected card state: outline-offset computes to 3px.

## Your variation

Use a real selection control if users must change this state.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use a real selection control if users must change this state.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <article>

Represent independently meaningful content. Attributes in this example: class="panel target", aria-labelledby="chosen".

```html
<article class="panel target" aria-labelledby="chosen">
<h1 id="chosen">Selected lesson: Grid</h1>
<p>The visible text describes the selected state.</p></article>
```

### HTML line 2: <h1>

Name the main topic with a heading rather than using a styled paragraph. Attributes in this example: id="chosen".

```html
<h1 id="chosen">Selected lesson: Grid</h1>
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>The visible text describes the selected state.</p>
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

Paint an additional boundary without reserving layout space. Here the source value is "3px solid #244f9c". Compare its contribution with the other declarations in this rule.

```css
outline: 3px solid #244f9c
```

### CSS line 23: outline-offset: 3px

Paint an additional boundary without reserving layout space. Here the source value is "3px". An outline can emphasize selection without changing the card dimensions.

```css
outline-offset: 3px
```

## Watch for this

The illustrated outline-offset rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
