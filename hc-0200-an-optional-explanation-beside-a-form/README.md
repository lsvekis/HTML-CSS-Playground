# An optional explanation beside a form

## Lesson mission

Optional form help stays near the field while remaining collapsible.

## What this example does

Optional form help stays near the field while remaining collapsible. The HTML supplies the content and relationships; the CSS controls the presentation. Run the reference, interact with any native controls, then change the source yourself.

## Try it

1. Open index.html.
2. Inspect styles.css and the markup in index.html.
3. Compare the actual result with the acceptance steps below.
4. Open starter.html and repair its altered markup or TODO declaration in starter.css.
5. Complete the variation and explain what changed.

## Reference acceptance steps

An optional explanation beside a form: the required semantic element is present

## Your variation

Use the native control in the preview, then change its initial markup and rerun.

## Starter task

Starter keeps the full markup and stylesheet. Repair its one altered markup item or TODO declaration; compare the result with Reference. Then: Use the native control in the preview, then change its initial markup and rerun.

## Detailed code walkthrough

HTML line numbers refer to the body fragment before the standalone file wrapper. CSS line numbers match styles.css.

### HTML line 1: <form>

Group controls for an intended data operation. This preview prevents submission.

```html
<form>
<label>Email <input type="email" required></label>
<details>
<summary>Why is email requested?</summary>
<p>This fictional form demonstrates native email validation and sends nothing.</p></details>
<button>Check locally</button></form>
```

### HTML line 2: <label>

Give a form control an accessible name through nesting or an exact for/id relationship.

```html
<label>Email <input type="email" required></label>
```

### HTML line 2: <input>

Use the native type and constraints appropriate to the expected value. Attributes in this example: type="email", required="".

```html
<input type="email" required>
```

### HTML line 3: <details>

Provide a functional native disclosure without a learner script.

```html
<details>
<summary>Why is email requested?</summary>
<p>This fictional form demonstrates native email validation and sends nothing.</p></details>
```

### HTML line 4: <summary>

Supply the native keyboard-operable disclosure control.

```html
<summary>Why is email requested?</summary>
```

### HTML line 5: <p>

Represent one paragraph rather than using repeated line breaks.

```html
<p>This fictional form demonstrates native email validation and sends nothing.</p>
```

### HTML line 6: <button>

Use native button semantics. A type controls whether it submits, resets or requires a custom scripted action.

```html
<button>Check locally</button>
```

## Watch for this

Native initial attributes and live control state are different. Rerunning starts a fresh preview.

## Explain

What did you change? Why did it affect the result? What still needs manual testing?
