# A two-name animation list

## Lesson mission

Multiple names can animate independent effects on the same element. The shared reduced-motion rule can shorten or stop motion; inspect your system preference.

## What this example does

Multiple names can animate independent effects on the same element. The shared reduced-motion rule can shorten or stop motion; inspect your system preference. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A two-name animation list: the declared animation control is applied.

## Your variation

Change one timeline control and compare it with the actual keyframe definitions.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Change one timeline control and compare it with the actual keyframe definitions.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <main>

Identify the primary content of this preview. Attributes in this example: class="demo".

```html
<main class="demo">
<article class="target" tabindex="0">
<h2>Build something useful</h2>
<p>Small changes in HTML and CSS create clear, reusable interfaces.</p>
<a href="#practice">Explore the example</a></article>
<p id="practice">Change one rule, then compare the result.</p></main>
```

### HTML line 2: <article>

Represent independently meaningful content. Attributes in this example: class="target", tabindex="0".

```html
<article class="target" tabindex="0">
<h2>Build something useful</h2>
<p>Small changes in HTML and CSS create clear, reusable interfaces.</p>
<a href="#practice">Explore the example</a></article>
```

### HTML line 3: <h2>

Introduce a major section beneath the main topic.

```html
<h2>Build something useful</h2>
```

### HTML line 4: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>Small changes in HTML and CSS create clear, reusable interfaces.</p>
```

### HTML line 5: <a>

Provide a real link destination and descriptive text. External navigation is blocked in the learning preview. Attributes in this example: href="#practice".

```html
<a href="#practice">Explore the example</a>
```

### HTML line 6: <p>

Represent one paragraph rather than using repeated line breaks. Attributes in this example: id="practice".

```html
<p id="practice">Change one rule, then compare the result.</p>
```

### CSS line 16: opacity: 0.6

This declaration belongs to from; inspect whether that selector or condition currently matches. Here the source value is "0.6". Compare its contribution with the other declarations in this rule.

```css
opacity: 0.6
```

### CSS line 19: opacity: 1

This declaration belongs to to; inspect whether that selector or condition currently matches. Here the source value is "1". Compare its contribution with the other declarations in this rule.

```css
opacity: 1
```

### CSS line 25: outline-offset: 0

Paint an additional boundary without reserving layout space. Here the source value is "0". Compare its contribution with the other declarations in this rule.

```css
outline-offset: 0
```

### CSS line 28: outline-offset: 6px

Paint an additional boundary without reserving layout space. Here the source value is "6px". Compare its contribution with the other declarations in this rule.

```css
outline-offset: 6px
```

### CSS line 33: animation-name: practice-pulse

Connect an element to keyframes and configure its timeline. Here the source value is "practice-pulse". Multiple names can animate independent effects on the same element. The shared reduced-motion rule can shorten or stop motion; inspect your system preference.

```css
animation-name: practice-pulse
```

### CSS line 34: animation-duration: 1s

Connect an element to keyframes and configure its timeline. Here the source value is "1s". Compare its contribution with the other declarations in this rule.

```css
animation-duration: 1s
```

### CSS line 35: animation-play-state: paused

Connect an element to keyframes and configure its timeline. Here the source value is "paused". Compare its contribution with the other declarations in this rule.

```css
animation-play-state: paused
```

### CSS line 36: animation-name: practice-pulse, practice-outline

Connect an element to keyframes and configure its timeline. Here the source value is "practice-pulse, practice-outline". Multiple names can animate independent effects on the same element. The shared reduced-motion rule can shorten or stop motion; inspect your system preference.

```css
animation-name: practice-pulse, practice-outline
```

## Watch for this

Animations need keyframes and timing. Honor reduced-motion preferences and avoid requiring motion to understand information.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
