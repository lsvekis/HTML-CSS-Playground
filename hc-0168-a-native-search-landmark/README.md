# A native search landmark

## Lesson mission

Search identifies a search/filter area using native HTML semantics in supporting browsers.

## What this example does

Search identifies a search/filter area using native HTML semantics in supporting browsers. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

A native search landmark: the required semantic element is present

## Your variation

Add relevant content while preserving the named relationships and heading structure.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Add relevant content while preserving the named relationships and heading structure.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <search>

Use this native element according to its HTML or SVG content model.

```html
<search>
<form>
<label>Search lessons <input type="search" name="q"></label>
<button>Search locally</button></form>
</search>
```

### HTML line 2: <form>

Group controls for an intended data operation. This preview prevents submission.

```html
<form>
<label>Search lessons <input type="search" name="q"></label>
<button>Search locally</button></form>
```

### HTML line 3: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>Search lessons <input type="search" name="q"></label>
```

### HTML line 3: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: type="search", name="q".

```html
<input type="search" name="q">
```

### HTML line 4: <button>

Use native button semantics. A type controls whether it submits, resets or requires a custom scripted action.

```html
<button>Search locally</button>
```

## Watch for this

Use unique IDs and coherent heading levels; visual boxes do not each need a new landmark.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
