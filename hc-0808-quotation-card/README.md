# Quotation card

## Lesson mission

The quotation and attribution retain their semantics while a border supplies decoration.

## What this example does

The quotation and attribution retain their semantics while a border supplies decoration. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Quotation card: border-inline-start-width computes to 4px.

## Your variation

Avoid adding fake quote text using essential generated content.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Avoid adding fake quote text using essential generated content.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <figure>

Group self-contained media or data with a caption. Attributes in this example: class="panel target".

```html
<figure class="panel target">
<blockquote>
<p>Small experiments build clear understanding.</p></blockquote>
<figcaption>Fictional workshop motto</figcaption></figure>
```

### HTML line 2: <blockquote>

Use this native element according to its HTML or SVG content model.

```html
<blockquote>
<p>Small experiments build clear understanding.</p></blockquote>
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Small experiments build clear understanding.</p>
```

### HTML line 4: <figcaption>

Explain the figure in visible text.

```html
<figcaption>Fictional workshop motto</figcaption>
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

### CSS line 22: border-inline-start: 4px solid #244f9c

Define boundary ink that can contribute to the box dimensions. Here the source value is "4px solid #244f9c". Compare its contribution with the other declarations in this rule.

```css
border-inline-start: 4px solid #244f9c
```

### CSS line 23: margin-inline: 0

Reserve outer space; normal-flow vertical margins can collapse. Here the source value is "0". Compare its contribution with the other declarations in this rule.

```css
margin-inline: 0
```

## Watch for this

The illustrated border-inline-start-width rule depends on its selector, surrounding structure and available space. Compare a narrow viewport and a larger text size before reusing it.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
