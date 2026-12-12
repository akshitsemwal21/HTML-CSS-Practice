# HTML & CSS Practice

A practice repository for learning HTML5 structure and core CSS styling concepts (selectors, colors, RGB values, class vs. ID styling, and basic page layout)[span_0](start_span)[span_0](end_span)[span_1](start_span)[span_1](end_span).

## What's Inside

- `index.html` — Practice markup with headings, paragraphs, text blocks, an alert notice (`.alert-text`), and a title section (`#title`) linked to `styles.css`[span_2](start_span)[span_2](end_span)[span_3](start_span)[span_3](end_span).
- `styles.css` — Styling rules using element selectors (`div`, `p`), class selector (`.alert-text`), ID selector (`#title`), named colors, and `rgb()` color values[span_4](start_span)[span_4](end_span)[span_5](start_span)[span_5](end_span).

## Topics Practiced

- HTML5 document structure and semantic/text elements[span_6](start_span)[span_6](end_span)
- Linking external stylesheets (`<link rel="stylesheet" href="styles.css">`)[span_7](start_span)[span_7](end_span)
- Type, class, and ID selectors in CSS[span_8](start_span)[span_8](end_span)
- Working with `rgb()` and named color properties[span_9](start_span)[span_9](end_span)

## How to Run Locally

1. Clone or download the repository.
2. Open `index.html` in any web browser (or run it with Live Server in VS Code)[span_10](start_span)[span_10](end_span).
3.


<!<<<New Work>>>


The grouping selector
chaning selector
1- Descendant combinator
Introduction to CSS

1. What is CSS?

CSS (Cascading Style Sheets) is used to style HTML elements and make web pages look attractive.

HTML provides the structure of a webpage, while CSS controls its appearance, such as colors, fonts, sizes, backgrounds and layouts.

2. Ways to Add CSS to HTML

There are three ways to add CSS:

- External CSS: CSS is written in a separate ".css" file and linked using the "<link>" tag inside the "<head>" section.
- Internal CSS: CSS is written inside "<style>" tags in the HTML file.
- Inline CSS: CSS is written directly inside an HTML element using the "style" attribute.

External CSS is the most commonly used method because it keeps HTML and CSS separate and makes code easier to manage.

3. Basic CSS Syntax

CSS consists of selectors and declarations.

selector {
  property: value;
}

- Selector: Selects the HTML element.
- Property: Defines what style to change.
- Value: Defines how the style should look.

4. CSS Selectors

- Universal Selector ("*"): Selects all HTML elements.
- Type Selector ("div", "p"): Selects all elements of a particular type.
- Class Selector (".class"): Selects elements with a specific class.
- ID Selector ("#id"): Selects an element with a specific ID.
- Grouping Selector (","): Applies the same CSS rules to multiple selectors.
- Chaining Selectors: Selects an element having multiple classes or a class and ID together.
- Descendant Combinator (space): Selects elements nested inside another element.

5. Class and ID Attributes

Class:

- Can be used on multiple HTML elements.
- An element can have multiple classes.
- Selected using a dot (".") in CSS.

ID:

- Should be unique on a page.
- An element should have only one ID.
- Selected using a hash ("#") in CSS.

6. Important CSS Properties

Property| Purpose
"color"| Changes text color
"background-color"| Changes background color
"font-family"| Changes font style
"font-size"| Changes text size
"font-weight"| Changes text boldness
"text-align"| Aligns text
"height"| Sets element height
"width"| Sets element width

7. Image Height and Width

CSS can control the dimensions of images.

img {
  height: auto;
  width: 500px;
}

Using "height: auto" helps maintain the original aspect ratio of an image when changing its width.

8. Important Points

- HTML is used for structure, CSS is used for styling.
- External CSS is preferred for most projects.
- Classes can be reused on multiple elements.
- IDs should be unique on a page.
- CSS rules are written using selectors and declarations.
- Grouping selectors helps avoid unnecessary repetition.

Conclusion

CSS makes HTML webpages visually attractive and user-friendly. Learning selectors, properties, classes and IDs provides a strong foundation for web development.
