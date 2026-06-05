# Html_and_css

# HTML & CSS Assignments Answers

## Q1. The HTML Skeleton
- `<!DOCTYPE html>` tells the browser to use HTML5 standards mode.
- `<html lang="en">` is the root element and declares the page language.
- `<head>` contains metadata and resources.
- `<meta charset="UTF-8">` enables Unicode characters.
- `<meta name="viewport"...>` makes the page responsive.
- `<title>` sets the browser tab title.
- `<body>` contains visible page content.

If `<!DOCTYPE html>` is removed, browsers may enter quirks mode, causing inconsistent rendering.

## Q2. Head vs Body
### Head Elements
- title
- meta
- link
- style
- script

### Body Elements
- h1
- p
- img
- form
- div

Rule: Metadata goes in `head`; visible content goes in `body`.

## Q3. Block vs Inline Elements
Block elements start on a new line and take full width.
Examples: div, p, h1.

Inline elements stay within text flow.
Examples: span, a, strong.

## Q4. Attributes Deep Dive
Attributes provide extra information about elements.

Example:
```html
<img src="photo.jpg" alt="Profile Photo" width="300">
```

Required: `src`
Optional: `width`, `height`, `loading`.

Without `alt`, accessibility suffers and screen readers lose descriptive text.

## Q5. Hyperlinks & Paths
Absolute URL:
```html
<a href="https://www.google.com">Google</a>
```

Relative URL:
```html
<a href="about.html">About</a>
```

Use absolute URLs for external sites and relative URLs for pages within the same project.

## Q6. What Is Semantic HTML?
Semantic HTML uses meaningful tags that describe content.

```html
<div class="header"></div>
<header></header>
```

They look the same visually, but semantic tags improve accessibility, SEO, and code readability.

## Q7. Sectioning Elements
- header: Introductory content
- nav: Navigation links
- main: Main page content
- section: Related content group
- article: Self-contained content
- aside: Sidebar content
- footer: Closing information

```text
+----------------+
| Header         |
+----------------+
| Navigation     |
+----------------+
| Main           |
|  Section       |
|  Article       |
|  Aside         |
+----------------+
| Footer         |
+----------------+
```

## Q8. section vs article vs div
- section: Related content grouping
- article: Independent content
- div: Generic container

Example:
```html
<section>
  <h2>Blog</h2>
  <article>
    <h3>Post Title</h3>
    <div class="post-meta">June 2026</div>
  </article>
</section>
```

## Q9. Heading Hierarchy
Skipping heading levels confuses screen readers and weakens structure.

Correct version:
```html
<h1>My Blog</h1>
<h2>Latest Posts</h2>
<h3>Post Title Here</h3>
```

## Q10. Lists
- ul: Unordered list
- ol: Ordered list
- dl: Description list

Examples:
```html
<ul><li>Milk</li></ul>
<ol><li>Step 1</li></ol>
<dl><dt>HTML</dt><dd>Markup Language</dd></dl>
```

Lists should represent actual list content, not indentation.

## Q11. Anatomy of a Form
`action` specifies where data is sent.
`method` specifies how data is sent.

GET:
- Data appears in URL
- Used for searches

POST:
- Data sent in request body
- Used for login and form submissions

## Q12. Input Types
- text
- email
- password
- number
- date
- tel
- checkbox
- radio

Each type provides specialized input behavior and validation.

## Q13. Labels & Accessibility
Method 1:
```html
<label for="email">Email</label>
<input id="email">
```

Method 2:
```html
<label>Email
<input type="email">
</label>
```

Labels improve accessibility and enlarge clickable areas.

## Q14. select, textarea and button
```html
<form>
<select>
<option>Nigeria</option>
<option>Ghana</option>
</select>

<textarea></textarea>

<button type="submit">Send</button>
</form>
```

## Q15. Validation Attributes
- required
- minlength
- maxlength
- min
- max
- pattern

Example:
```html
<input type="text"
required
minlength="3"
maxlength="20">
```

## Q16. How CSS Connects to HTML
1. Inline CSS
2. Internal CSS
3. External CSS

External CSS is preferred because it is reusable and easier to maintain.

## Q17. CSS Selectors
```css
p {}
.card {}
#hero {}
```

Specificity determines which rule wins.
ID > Class > Element.

## Q18. Combinators
```css
div p {}
div > p {}
h2 + p {}
h2 ~ p {}
```

## Q19. Box Model
```text
Margin
 Border
  Padding
   Content
```

`box-sizing:border-box` includes padding and border within width calculations.

## Q20. Cascade & Inheritance
The cascade determines which rule wins based on specificity, importance, and source order.

Inherited examples:
- color
- font-family

Not inherited:
- margin
- padding
- border

## Q21. Flexbox Core Concepts
Flexbox is a one-dimensional layout system.

- Flex Container: Parent element
- Flex Item: Child element

Main axis direction is controlled by `flex-direction`.

## Q22. justify-content vs align-items
- justify-content aligns along main axis.
- align-items aligns along cross axis.

Changing `flex-direction` changes which axis each property controls.

## Q23. Responsive Design
Responsive design adapts layouts to different screen sizes.

```css
.container {
  font-size: 14px;
}

@media (min-width: 768px) {
  .container {
    font-size: 16px;
  }
}
```

## Q24. CSS Units
- px: fixed sizes
- %: relative to parent
- em: relative to parent font size
- rem: relative to root font size
- vw: viewport width
- vh: viewport height

## Q25. Common Flexbox Layouts
### Navigation
```css
nav {
 display:flex;
 justify-content:space-evenly;
}
```

### Card Grid
```css
.cards{
 display:flex;
 flex-wrap:wrap;
}
```

### Footer
```css
footer{
 display:flex;
 justify-content:space-between;
}
```

