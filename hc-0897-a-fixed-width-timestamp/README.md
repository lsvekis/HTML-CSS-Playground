# A fixed-width timestamp

## Lesson mission

Preventing wraps can keep a short timestamp together when sufficient space exists.

## What this example does

Preventing wraps can keep a short timestamp together when sufficient space exists. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A fixed-width timestamp: white-space computes to nowrap.

## Your variation

Change one presentation rule while preserving the written labels and underlying data.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change one presentation rule while preserving the written labels and underlying data.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: class="panel".

```html
<p class="panel">Reviewed <time class="target" datetime="2026-04-03T14:00:00Z">April 3, 14:00 UTC</time></p>
```

### HTML line 1: <time>

Pair a readable time label with its machine-readable value. Attributes in this example: class="target", datetime="2026-04-03T14:00:00Z".

```html
<time class="target" datetime="2026-04-03T14:00:00Z">April 3, 14:00 UTC</time>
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

### CSS line 22: border-collapse: separate

Define boundary ink that can contribute to the box dimensions. Here the source value is "separate". Compare its contribution with the other declarations in this rule.

```css
border-collapse: separate
```

### CSS line 26: padding: 8px

Reserve interior space between the content and its border. Here the source value is "8px". Compare its contribution with the other declarations in this rule.

```css
padding: 8px
```

### CSS line 27: text-align: left

This declaration belongs to th,td; inspect whether that selector or condition currently matches. Here the source value is "left". Compare its contribution with the other declarations in this rule.

```css
text-align: left
```

### CSS line 31: white-space: nowrap

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "nowrap". Preventing wraps can keep a short timestamp together when sufficient space exists.

```css
white-space: nowrap
```

## Watch for this

Preserving spaces or preventing wrapping can cause overflow. Test a long line and a narrow viewport.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
