
# HTML – Beginner Level

---

## 1. What is HTML?

HTML (HyperText Markup Language) is a markup language used to structure content on the web.

HTML:

* Defines structure
* Defines meaning (semantics)
* Is parsed by the browser
* Builds the DOM

HTML does NOT:

* Perform logic
* Execute calculations
* Control behavior

---

## 2. Basic HTML Document Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>My First Page</title>
</head>
<body>
  <h1>Hello World</h1>
</body>
</html>
```

---

## Syntax Breakdown

`<!DOCTYPE html>`
→ Declares HTML5 document.

`<html>`
→ Root element.

`<head>`
→ Metadata (not visible on page).

`<body>`
→ Visible content.

---

## 3. Elements and Tags

### Tag

```
<p>
</p>
```

Opening and closing markers.

### Element

```
<p>Hello</p>
```

Tag + content + closing tag.

---

## 4. Block vs Inline Elements

### Block Elements

* Take full width
* Start on new line

Examples:

```
<div>
<p>
<h1>
<section>
```

### Inline Elements

* Take only required width
* Do not start new line

Examples:

```
<span>
<a>
<strong>
<img>
```

---

## 5. Attributes

Attributes provide extra information.

Example:

```html
<a href="https://example.com" target="_blank">Visit</a>
```

* `href` → destination
* `target` → how link opens

---

## 6. Important Basic Tags

### Headings

```html
<h1> to <h6>
```

`<h1>` is most important (SEO impact).

---

### Paragraph

```html
<p>This is text</p>
```

---

### Anchor (Link)

```html
<a href="https://example.com">Click</a>
```

---

### Image

```html
<img src="image.jpg" alt="Description" />
```

`alt` is mandatory for accessibility and SEO.

---

### Lists

Unordered:

```html
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
</ul>
```

Ordered:

```html
<ol>
  <li>Step 1</li>
  <li>Step 2</li>
</ol>
```

---

## 7. HTML Comments

```html
<!-- This is a comment -->
```

Not visible in browser.

---

## 8. Common Beginner Mistakes

* Forgetting `alt` in images
* Using `<br>` for spacing instead of CSS
* Nesting block elements incorrectly
* Forgetting closing tags
* Using multiple `<h1>` improperly

---

## 9. Edge Cases

### Self-closing elements

```
<img />
<input />
<br />
<hr />
```

### Boolean attributes

```
<input disabled>
<input required>
```

Value not required.

---

Now create:

