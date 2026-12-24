# Fix an off-center inline element

## Lesson mission

Inline-block permits dimensions and padding while participating in inline flow.

## What this example does

Inline-block permits dimensions and padding while participating in inline flow. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Fix an off-center inline element: display computes to inline-block.

## Your variation

Repair the Starter first, then: Compare with a normal inline span.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Repair the Starter first, then: Compare with a normal inline span.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <main>

Identify the primary content of this preview. Attributes in this example: class="demo".

```html
<main class="demo">
<article class="target" tabindex="0">
<h1>Investigate the layout</h1>
<p>VeryLongComponentIdentifierWithoutOrdinaryBreaks</p>
<p>Change the source and compare the corrected behavior.</p></article>
</main>
```

### HTML line 2: <article>

Represent independently meaningful content. Attributes in this example: class="target", tabindex="0".

```html
<article class="target" tabindex="0">
<h1>Investigate the layout</h1>
<p>VeryLongComponentIdentifierWithoutOrdinaryBreaks</p>
<p>Change the source and compare the corrected behavior.</p></article>
```

### HTML line 3: <h1>

Name the main topic with a heading rather than using a styled paragraph.

```html
<h1>Investigate the layout</h1>
```

### HTML line 4: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>VeryLongComponentIdentifierWithoutOrdinaryBreaks</p>
```

### HTML line 5: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Change the source and compare the corrected behavior.</p>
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

### CSS line 22: width: 280px

Set an inline physical size; box-sizing determines what the declared length includes. Here the source value is "280px". Compare its contribution with the other declarations in this rule.

```css
width: 280px
```

### CSS line 23: padding: 20px

Reserve interior space between the content and its border. Here the source value is "20px". Compare its contribution with the other declarations in this rule.

```css
padding: 20px
```

### CSS line 24: border: 1px solid #64748b

Define boundary ink that can contribute to the box dimensions. Here the source value is "1px solid #64748b". Compare its contribution with the other declarations in this rule.

```css
border: 1px solid #64748b
```

### CSS line 28: display: inline-block

Choose the formatting context; the effect applies to direct layout children where relevant. Here the source value is "inline-block". Inline-block permits dimensions and padding while participating in inline flow.

```css
display: inline-block
```

## Watch for this

A layout mode affects direct children. Extra wrapper elements can change which boxes become grid or flex items.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
