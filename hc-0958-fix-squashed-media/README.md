# Fix squashed media

## Lesson mission

Contain preserves the image ratio within a mismatched box.

## What this example does

Contain preserves the image ratio within a mismatched box. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

Fix squashed media: object-fit computes to contain.

## Your variation

Repair the Starter first, then: Compare with fill and cover using the same image.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Repair the Starter first, then: Compare with fill and cover using the same image.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <img>

Provide an image source, appropriate alternative text and useful dimension hints. Attributes in this example: class="target", style="width:200px;height:180px", width="200", height="120", alt="Blue rectangle on a light background", src="data:image/svg+xml,%3Csvg xmlns=%27http://www.w3.org/2000/svg%27 width=%27200%27 height=%27120%27%3E%3Crect width=%27200%27 height=%27120%27 fill=%27%23244f9c%27/%3E%3C/svg%3E".

```html
<img class="target" style="width:200px;height:180px" width="200" height="120" alt="Blue rectangle on a light background" src="data:image/svg+xml,%3Csvg xmlns=%27http://www.w3.org/2000/svg%27 width=%27200%27 height=%27120%27%3E%3Crect width=%27200%27 height=%27120%27 fill=%27%23244f9c%27/%3E%3C/svg%3E">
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

### CSS line 22: object-fit: contain

This declaration belongs to .target; inspect whether that selector or condition currently matches. Here the source value is "contain". Contain preserves the image ratio within a mismatched box.

```css
object-fit: contain
```

## Watch for this

Object-fit affects replaced content such as images. It does not change the image element box dimensions.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
