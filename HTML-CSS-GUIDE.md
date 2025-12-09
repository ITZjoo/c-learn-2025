# HTML & CSS Learning Guide

## Table of Contents
1. [HTML Basics](#html-basics)
2. [HTML Elements](#html-elements)
3. [HTML Forms](#html-forms)
4. [CSS Basics](#css-basics)
5. [CSS Selectors](#css-selectors)
6. [CSS Box Model](#css-box-model)
7. [CSS Layout](#css-layout)
8. [CSS Flexbox](#css-flexbox)
9. [CSS Grid](#css-grid)
10. [Responsive Design](#responsive-design)

---

## HTML Basics

### Document Structure
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Page Title</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <!-- Content goes here -->
</body>
</html>
```

### Key Points
- `<!DOCTYPE html>` - Declares HTML5 document
- `<html>` - Root element
- `<head>` - Contains metadata
- `<body>` - Contains visible content

---

## HTML Elements

### Text Elements
```html
<!-- Headings (h1 is largest, h6 is smallest) -->
<h1>Main Heading</h1>
<h2>Subheading</h2>
<h3>Section Heading</h3>

<!-- Paragraphs -->
<p>This is a paragraph of text.</p>

<!-- Text Formatting -->
<strong>Bold text</strong>
<em>Italic text</em>
<mark>Highlighted text</mark>
<small>Small text</small>
```

### Links and Images
```html
<!-- Links -->
<a href="https://example.com">External Link</a>
<a href="page2.html">Internal Link</a>
<a href="#section">Jump to Section</a>

<!-- Images -->
<img src="image.jpg" alt="Description of image">
<img src="image.jpg" alt="Image" width="300" height="200">
```

### Lists
```html
<!-- Unordered List -->
<ul>
    <li>Item 1</li>
    <li>Item 2</li>
    <li>Item 3</li>
</ul>

<!-- Ordered List -->
<ol>
    <li>First item</li>
    <li>Second item</li>
    <li>Third item</li>
</ol>

<!-- Description List -->
<dl>
    <dt>Term</dt>
    <dd>Definition</dd>
</dl>
```

### Containers
```html
<!-- Generic Containers -->
<div>Block-level container</div>
<span>Inline container</span>

<!-- Semantic Containers -->
<header>Page or section header</header>
<nav>Navigation links</nav>
<main>Main content</main>
<article>Self-contained content</article>
<section>Thematic grouping</section>
<aside>Sidebar content</aside>
<footer>Page or section footer</footer>
```

---

## HTML Forms

### Basic Form
```html
<form action="/submit" method="POST">
    <!-- Text Input -->
    <label for="name">Name:</label>
    <input type="text" id="name" name="name" required>

    <!-- Email Input -->
    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>

    <!-- Password Input -->
    <label for="password">Password:</label>
    <input type="password" id="password" name="password" required>

    <!-- Number Input -->
    <label for="age">Age:</label>
    <input type="number" id="age" name="age" min="0" max="120">

    <!-- Date Input -->
    <label for="date">Date:</label>
    <input type="date" id="date" name="date">

    <!-- Checkbox -->
    <label>
        <input type="checkbox" name="subscribe" value="yes">
        Subscribe to newsletter
    </label>

    <!-- Radio Buttons -->
    <label>
        <input type="radio" name="gender" value="male">
        Male
    </label>
    <label>
        <input type="radio" name="gender" value="female">
        Female
    </label>

    <!-- Select Dropdown -->
    <label for="country">Country:</label>
    <select id="country" name="country">
        <option value="">Select a country</option>
        <option value="id">Indonesia</option>
        <option value="us">United States</option>
        <option value="uk">United Kingdom</option>
    </select>

    <!-- Textarea -->
    <label for="message">Message:</label>
    <textarea id="message" name="message" rows="4" cols="50"></textarea>

    <!-- Submit Button -->
    <button type="submit">Submit</button>
</form>
```

---

## CSS Basics

### Ways to Add CSS

#### 1. Inline CSS
```html
<p style="color: blue; font-size: 16px;">Styled text</p>
```

#### 2. Internal CSS
```html
<head>
    <style>
        p {
            color: blue;
            font-size: 16px;
        }
    </style>
</head>
```

#### 3. External CSS (Recommended)
```html
<!-- In HTML file -->
<head>
    <link rel="stylesheet" href="styles.css">
</head>
```

```css
/* In styles.css */
p {
    color: blue;
    font-size: 16px;
}
```

### CSS Syntax
```css
selector {
    property: value;
    another-property: value;
}
```
c
### Common Properties
```css
/* Colors */
color: red;                    /* Text color */
background-color: #f0f0f0;     /* Background color */

/* Text */
font-size: 16px;
font-weight: bold;
font-family: Arial, sans-serif;
text-align: center;
text-decoration: underline;
line-height: 1.5;

/* Spacing */
margin: 10px;                  /* Outside spacing */
padding: 20px;                 /* Inside spacing */

/* Border */
border: 1px solid black;
border-radius: 5px;

/* Display */
display: block;
display: inline;
display: none;
```

---

## CSS Selectors

```css
/* Element Selector */
p {
    color: blue;
}

/* Class Selector */
.my-class {
    color: green;
}

/* ID Selector */
#my-id {
    color: red;
}

/* Multiple Selectors */
h1, h2, h3 {
    font-family: Arial;
}

/* Descendant Selector */
div p {
    color: purple;
}

/* Child Selector */
div > p {
    color: orange;
}

/* Pseudo-classes */
a:hover {
    color: red;
}

input:focus {
    border-color: blue;
}

li:first-child {
    font-weight: bold;
}

li:nth-child(2n) {
    background-color: #f0f0f0;
}

/* Attribute Selector */
input[type="text"] {
    border: 1px solid gray;
}
```

---

## CSS Box Model

```css
.box {
    /* Content */
    width: 300px;
    height: 200px;

    /* Padding (space inside border) */
    padding: 20px;
    /* or */
    padding-top: 10px;
    padding-right: 20px;
    padding-bottom: 10px;
    padding-left: 20px;

    /* Border */
    border: 2px solid black;
    border-radius: 10px;

    /* Margin (space outside border) */
    margin: 10px;
    /* or */
    margin: 10px 20px;           /* top/bottom left/right */
    margin: 10px 20px 30px 40px; /* top right bottom left */

    /* Box sizing */
    box-sizing: border-box;      /* Width includes padding and border */
}
```

### Box Model Diagram
```
+---------------------------+
|        Margin             |
|  +---------------------+  |
|  |     Border          |  |
|  |  +---------------+  |  |
|  |  |   Padding     |  |  |
|  |  |  +---------+  |  |  |
|  |  |  | Content |  |  |  |
|  |  |  +---------+  |  |  |
|  |  +---------------+  |  |
|  +---------------------+  |
+---------------------------+
```

---

## CSS Layout

### Display Property
```css
/* Block - Takes full width, starts new line */
.block {
    display: block;
}

/* Inline - Takes only needed width, no line break */
.inline {
    display: inline;
}

/* Inline-block - Like inline but can set width/height */
.inline-block {
    display: inline-block;
    width: 200px;
    height: 100px;
}

/* Hide element */
.hidden {
    display: none;
}
```

### Position Property
```css
/* Static (default) */
.static {
    position: static;
}

/* Relative - Positioned relative to normal position */
.relative {
    position: relative;
    top: 10px;
    left: 20px;
}

/* Absolute - Positioned relative to nearest positioned ancestor */
.absolute {
    position: absolute;
    top: 0;
    right: 0;
}

/* Fixed - Positioned relative to viewport */
.fixed {
    position: fixed;
    bottom: 0;
    right: 0;
}

/* Sticky - Toggles between relative and fixed */
.sticky {
    position: sticky;
    top: 0;
}
```

---

## CSS Flexbox

### Container Properties
```css
.flex-container {
    display: flex;

    /* Direction */
    flex-direction: row;           /* Default */
    flex-direction: column;
    flex-direction: row-reverse;
    flex-direction: column-reverse;

    /* Wrapping */
    flex-wrap: nowrap;             /* Default */
    flex-wrap: wrap;

    /* Horizontal alignment */
    justify-content: flex-start;   /* Default */
    justify-content: center;
    justify-content: flex-end;
    justify-content: space-between;
    justify-content: space-around;
    justify-content: space-evenly;

    /* Vertical alignment */
    align-items: stretch;          /* Default */
    align-items: flex-start;
    align-items: center;
    align-items: flex-end;

    /* Gap between items */
    gap: 10px;
    gap: 10px 20px;                /* row-gap column-gap */
}
```

### Item Properties
```css
.flex-item {
    /* Growth factor */
    flex-grow: 1;

    /* Shrink factor */
    flex-shrink: 1;

    /* Base size */
    flex-basis: 200px;

    /* Shorthand */
    flex: 1;                       /* grow shrink basis */
    flex: 1 0 200px;

    /* Individual alignment */
    align-self: center;

    /* Order */
    order: 2;
}
```

### Example
```html
<div class="flex-container">
    <div class="flex-item">Item 1</div>
    <div class="flex-item">Item 2</div>
    <div class="flex-item">Item 3</div>
</div>
```

```css
.flex-container {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
}

.flex-item {
    flex: 1;
    padding: 20px;
    background-color: #e0e0e0;
}
```

---

## CSS Grid

### Container Properties
```css
.grid-container {
    display: grid;

    /* Define columns */
    grid-template-columns: 200px 200px 200px;
    grid-template-columns: 1fr 1fr 1fr;        /* Equal fractions */
    grid-template-columns: repeat(3, 1fr);     /* Same as above */
    grid-template-columns: 200px auto 1fr;

    /* Define rows */
    grid-template-rows: 100px 200px;
    grid-template-rows: repeat(2, 100px);

    /* Gaps */
    gap: 10px;
    gap: 10px 20px;                            /* row-gap column-gap */

    /* Alignment */
    justify-items: start;                      /* Horizontal */
    align-items: start;                        /* Vertical */
    justify-content: center;                   /* Grid horizontal */
    align-content: center;                     /* Grid vertical */
}
```

### Item Properties
```css
.grid-item {
    /* Column placement */
    grid-column: 1 / 3;                        /* Start / End */
    grid-column: 1 / span 2;                   /* Start / Span */

    /* Row placement */
    grid-row: 1 / 3;
    grid-row: 1 / span 2;

    /* Area placement */
    grid-area: 1 / 1 / 3 / 4;                 /* row-start / col-start / row-end / col-end */

    /* Individual alignment */
    justify-self: center;
    align-self: center;
}
```

### Example
```html
<div class="grid-container">
    <div class="grid-item">1</div>
    <div class="grid-item">2</div>
    <div class="grid-item">3</div>
    <div class="grid-item">4</div>
    <div class="grid-item">5</div>
    <div class="grid-item">6</div>
</div>
```

```css
.grid-container {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.grid-item {
    padding: 20px;
    background-color: #e0e0e0;
    text-align: center;
}
```

---

## Responsive Design

### Media Queries
```css
/* Mobile First Approach */
.container {
    width: 100%;
}

/* Tablet */
@media (min-width: 768px) {
    .container {
        width: 750px;
    }
}

/* Desktop */
@media (min-width: 1024px) {
    .container {
        width: 960px;
    }
}

/* Large Desktop */
@media (min-width: 1200px) {
    .container {
        width: 1140px;
    }
}
```

### Responsive Units
```css
.element {
    /* Relative to font size */
    width: 10em;
    padding: 1rem;

    /* Relative to viewport */
    width: 50vw;                /* 50% of viewport width */
    height: 100vh;              /* 100% of viewport height */
    font-size: 5vmin;           /* 5% of smaller viewport dimension */

    /* Percentage */
    width: 50%;                 /* 50% of parent */
}
```

### Responsive Images
```css
img {
    max-width: 100%;
    height: auto;
}
```

### Responsive Grid
```css
.grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
    gap: 20px;
}
```

---

## Best Practices

1. **Use Semantic HTML** - Use appropriate tags (`<header>`, `<nav>`, `<article>`, etc.)
2. **Mobile First** - Design for mobile, then scale up
3. **Accessibility** - Use alt text, proper labels, semantic elements
4. **External CSS** - Keep styles in separate files
5. **Box-sizing** - Use `box-sizing: border-box` globally
6. **Naming Conventions** - Use clear, descriptive class names
7. **Comments** - Document complex CSS rules
8. **Validate** - Use W3C validators for HTML and CSS

---

## Practice Projects

1. **Personal Portfolio** - Practice layout, flexbox, and responsive design
2. **Product Landing Page** - Practice forms, images, and CSS styling
3. **Blog Layout** - Practice grid, typography, and semantic HTML
4. **Navigation Menu** - Practice flexbox and responsive design
5. **Photo Gallery** - Practice CSS grid and responsive images

---

## Resources

- [MDN Web Docs](https://developer.mozilla.org) - Comprehensive web documentation
- [CSS-Tricks](https://css-tricks.com) - CSS tutorials and guides
- [Can I Use](https://caniuse.com) - Browser compatibility checker
- [W3C Validators](https://validator.w3.org) - HTML/CSS validation tools
- [Flexbox Froggy](https://flexboxfroggy.com) - Learn flexbox through games
- [Grid Garden](https://cssgridgarden.com) - Learn CSS Grid through games
