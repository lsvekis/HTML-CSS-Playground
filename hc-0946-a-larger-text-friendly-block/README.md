# A larger text-friendly block

## Lesson mission

Content-driven height avoids clipping when users enlarge text.

## What this example does

Content-driven height avoids clipping when users enlarge text. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A larger text-friendly block: height does not compute to 0px.

## Your variation

Compare with a short fixed-height box at 200 percent zoom.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Compare with a short fixed-height box at 200 percent zoom.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <article>

Represent independently meaningful content. Attributes in this example: class="target".

```html
<article class="target">
<h1>Room to grow</h1>
<p>This block may grow with larger text.</p></article>
```

### HTML line 2: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Room to grow</h1>
```

### HTML line 3: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>This block may grow with larger text.</p>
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

### CSS line 22: height: auto

Set a physical block size; content can still overflow. Here the source value is "auto". Content-driven height avoids clipping when users enlarge text.

```css
height: auto
```

### CSS line 23: max-width: 250px

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "250px". Compare its contribution with the other declarations in this rule.

```css
max-width: 250px
```

## Watch for this

A fixed height does not make text fit. Enlarge the text and check that required content remains accessible.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
