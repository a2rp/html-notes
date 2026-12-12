| [Previous: Build Color Families with HSL Values](017-build-color-families-with-hsl-values.md) | [Next: Build a Home for Original Words](019-build-a-home-for-original-words.md) |
| --- | ---: |

# 018 - Connect HTML Pages to CSS Stylesheets

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 017

**Core idea:** HTML describes page content and structure. CSS controls how that content looks. You can write CSS inline, inside a page, or in a separate stylesheet linked from the page.

## What you will learn

- Explain what CSS adds to an HTML page.
- Recognize a CSS rule, selector, property, and value.
- Add a quick style with an inline `style` attribute.
- Write page-level styles inside a `<style>` element.
- Connect one or more HTML pages to an external CSS file.
- Use common CSS properties for text, colors, borders, and spacing.
- Choose a useful CSS method for a small example or a growing site.
- Practice with exercises and a coding challenge.

## Why use CSS with HTML?

HTML gives content meaning and structure. CSS changes its appearance, including text color, font, size, borders, spacing, and backgrounds. Keeping these jobs clear makes a page easier to read and update.

This HTML has structure but no custom presentation:

~~~html
<h1>Meadow Journal</h1>
<p>Small observations from the garden.</p>
~~~

CSS can give the heading and paragraph a shared visual style:

~~~css
h1 {
    color: darkgreen;
}

p {
    color: #454545;
}
~~~

The browser matches each selector, such as `h1`, to elements in the page and applies the declarations inside its braces.

## Read a CSS rule

A CSS rule contains a selector and one or more declarations:

~~~css
h1 {
    color: darkgreen;
    font-size: 2rem;
}
~~~

- `h1` is the selector. It targets heading elements.
- `color` and `font-size` are properties.
- `darkgreen` and `2rem` are values.
- Each declaration ends with a semicolon.
- Curly braces group the declarations for that selector.

One rule can contain several declarations. A stylesheet can contain several rules.

~~~css
h1 {
    color: #1f5637;
    font-family: Georgia, serif;
    font-size: 2rem;
}

p {
    color: #343a35;
    font-family: Arial, sans-serif;
    font-size: 1rem;
}
~~~

## Three ways to add CSS

CSS can be written in three common places:

| Method | Where the CSS goes | Useful for |
| --- | --- | --- |
| Inline | A `style` attribute on one element | A tiny one-off demonstration |
| Internal | A `<style>` element in the page's `<head>` | A single page experiment |
| External | A separate `.css` file linked from the page | Most pages and reusable site styles |

External CSS is usually the easiest to maintain as a site grows. Multiple pages can use the same stylesheet, so one edit can update all of them.

## Add an inline style

An inline style puts CSS in the `style` attribute of a specific element:

~~~html
<h1 style="color: #215c3b;">Meadow Journal</h1>
<p style="font-size: 1.1rem;">A notebook for garden discoveries.</p>
~~~

Inline CSS is attached to just that element. It can be useful for seeing a property quickly, but repeating styles across many elements makes the HTML harder to maintain.

~~~html
<p style="color: #3c5144;">First observation.</p>
<p style="color: #3c5144;">Second observation.</p>
<p style="color: #3c5144;">Third observation.</p>
~~~

If the same appearance is needed repeatedly, write one CSS rule instead:

~~~html
<p class="observation">First observation.</p>
<p class="observation">Second observation.</p>
<p class="observation">Third observation.</p>
~~~

~~~css
.observation {
    color: #3c5144;
}
~~~

The dot in `.observation` means this selector targets elements whose `class` is `observation`. Classes are introduced in more detail later. For now, notice how one rule can style several matching elements.

## Add styles inside one HTML page

An internal stylesheet uses a `<style>` element in the document `<head>`. Its rules can target many matching elements on that page.

~~~html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Meadow Journal</title>
        <style>
            body {
                background-color: #f4f1e8;
                color: #26362c;
                font-family: Arial, sans-serif;
            }

            h1 {
                color: #215c3b;
            }

            p {
                font-size: 1.05rem;
            }
        </style>
    </head>
    <body>
        <h1>Meadow Journal</h1>
        <p>Today, tiny white flowers opened beside the path.</p>
        <p>A bee visited the lavender before the rain.</p>
    </body>
</html>
~~~

The rules in `<style>` affect this page. Another HTML file does not automatically receive these styles.

## Link an external stylesheet

An external stylesheet keeps CSS in a separate file. Save CSS in a file ending with `.css`, then add a `<link>` element in the HTML `<head>`.

~~~text
meadow-journal/
|-- index.html
|-- journal.css
~~~

In `index.html`:

~~~html
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Meadow Journal</title>
        <link rel="stylesheet" href="journal.css">
    </head>
    <body>
        <h1>Meadow Journal</h1>
        <p>A notebook for garden discoveries.</p>
    </body>
</html>
~~~

In `journal.css`:

~~~css
body {
    background-color: #f4f1e8;
    color: #26362c;
    font-family: Arial, sans-serif;
}

h1 {
    color: #215c3b;
    font-size: 2rem;
}

p {
    font-size: 1.05rem;
}
~~~

The `href` value is a path from the HTML file to the CSS file. Since both files are in the same folder, `journal.css` is the right path.

If the CSS file is inside a folder named `css`, the structure and path change together:

~~~text
meadow-journal/
|-- index.html
|-- css/
    |-- journal.css
~~~

~~~html
<link rel="stylesheet" href="css/journal.css">
~~~

The browser needs the correct file path to find the stylesheet. A wrong folder name, missing file, or different letter case can cause the page to load without those styles.

## Reuse one stylesheet on multiple pages

Two HTML pages in the same folder can link to one CSS file:

~~~html
<!-- index.html -->
<link rel="stylesheet" href="journal.css">
~~~

~~~html
<!-- observations.html -->
<link rel="stylesheet" href="journal.css">
~~~

Both pages can then share the same colors, fonts, and spacing. If you update `journal.css`, both pages use the updated rules the next time they load.

## Style text and page backgrounds

The `color` property changes text color. The `background-color` property changes an element's background. Use readable combinations so text stands out from its background.

~~~css
body {
    color: #26362c;
    background-color: #f4f1e8;
}

h1 {
    color: #215c3b;
}

.notice {
    color: #583f17;
    background-color: #fff0c2;
}
~~~

~~~html
<p class="notice">Water the seedlings before the afternoon sun.</p>
~~~

The background belongs to the notice, while the `color` value sets the notice text.

## Choose a font and text size

`font-family` chooses a typeface. You can provide a fallback in case the first font is unavailable. `font-size` controls how large text appears.

~~~css
body {
    font-family: Arial, sans-serif;
}

h1 {
    font-family: Georgia, serif;
    font-size: 2rem;
}

.caption {
    font-size: 0.9rem;
}
~~~

~~~html
<h1>Notes from the North Bed</h1>
<p class="caption">Recorded on a cool spring morning.</p>
~~~

The final generic family, such as `serif` or `sans-serif`, gives the browser a reasonable fallback choice.

## Add borders and space

The `border` property draws an outline. `padding` adds space inside the border, between the border and content. `margin` adds space outside the border, between this element and nearby elements.

~~~css
.garden-note {
    border: 2px solid #78917e;
    padding: 1rem;
    margin: 1.5rem 0;
}
~~~

~~~html
<p class="garden-note">A new leaf appeared on the young fig tree.</p>
~~~

You can use these properties separately to see what each one changes:

~~~css
.thin-outline {
    border: 1px solid #6d766f;
}

.roomy-inside {
    padding: 1rem;
}

.space-outside {
    margin: 2rem 0;
}
~~~

## Understand inheritance and the cascade

Some CSS properties, including `color` and `font-family`, can pass from a parent element to its children. In this example, the paragraph inherits the text color from `body`:

~~~css
body {
    color: #26362c;
}
~~~

~~~html
<body>
    <h1>Seed Notes</h1>
    <p>The first sprouts are visible.</p>
</body>
~~~

A more specific rule can give one element a different color:

~~~css
body {
    color: #26362c;
}

h1 {
    color: #215c3b;
}
~~~

The heading uses the `h1` rule, while text without its own color can inherit the body's color. When more than one CSS rule could apply, the browser follows the cascade to decide which value is used. This chapter introduces the idea; selectors and priority rules will be studied more carefully later.

## Choose the right place for CSS

- Use inline CSS to demonstrate one quick style on one element.
- Use internal CSS for a small, single-page experiment.
- Use external CSS for a site, for multiple pages, or whenever you want HTML structure and styling kept separate.
- Avoid repeating the same inline styles many times. A shared rule is easier to adjust.
- Keep the `href` path matched to where the CSS file is saved.

## Exercises

### Exercise 1 - Identify the parts of a rule

In this rule, identify the selector, each property, and each value:

~~~css
h2 {
    color: #365b45;
    font-size: 1.5rem;
}
~~~

### Exercise 2 - Pick a CSS method

Choose inline, internal, or external CSS for each situation and explain your choice:

1. You are quickly testing one color on a heading.
2. You are making a one-page demo with a few style rules.
3. You want the same header style on four pages.

### Exercise 3 - Add an inline style

Write an `h1` with the text `Coastal Field Notes` and an inline color of `#165e75`.

### Exercise 4 - Write an internal stylesheet

Create a complete HTML page with a `<style>` element in the `<head>`. Give the body a light background, make `h1` text dark blue, and set paragraphs to a readable font size.

### Exercise 5 - Link a stylesheet beside the page

Given `index.html` and `main.css` in the same folder, write the `<link>` element that loads `main.css`.

### Exercise 6 - Find a path

The file `styles/shore.css` is inside a `styles` folder next to `index.html`. Write the correct `href` value for the stylesheet link.

### Exercise 7 - Spot the filename mismatch

The HTML links to `css/site.css`, but the actual file is `styles/site.css`. Describe what needs to change so the browser can find it.

### Exercise 8 - Style a note card

Write a `.field-note` CSS rule that adds a border, inside spacing, outside spacing, and a background color. Then create a paragraph that uses the class.

### Exercise 9 - Reuse styles

Imagine `index.html` and `plants.html` share the same `garden.css`. Write the stylesheet link for both pages and name two properties that could be shared.

### Exercise 10 - Explain the inherited color

The `body` has `color: #293b32`, but an `h1` has `color: #164f35`. Which color appears on the heading? Which color appears on a paragraph with no color rule?

### Exercise 11 - Separate HTML and CSS

Move the following inline styling into a CSS rule and update the HTML to use a class:

~~~html
<p style="color: #75431f;">The first acorn has fallen.</p>
~~~

### Exercise 12 - Explain the spacing

For a bordered element, describe where `padding` appears and where `margin` appears. Include a tiny CSS example that uses both.

## Coding challenge - Create a field journal with a shared stylesheet

Create two related HTML pages for an imaginary field journal. Use one external stylesheet for both pages.

Your pages must include:

- A meaningful page title, one `h1`, and at least two `h2` headings per page.
- A shared `journal.css` file linked from both HTML documents.
- A body background and readable text color.
- A distinct heading font or text size.
- At least one bordered note with padding and margin.
- At least one inline style used only as a deliberate one-element experiment, then convert that experiment to a class rule.
- Different page content but a consistent shared appearance.
- Correct relative file paths for the stylesheet.

Suggested page topics include a plant observation, a weather log, a bird list, a seed record, or a garden task plan. Write your own titles, details, and labels. Change one shared CSS value and describe how that change affects both pages.

## Quick self-check

1. What does CSS stand for?
2. What is the role of a selector in a CSS rule?
3. Where does inline CSS appear?
4. Where does an internal stylesheet go?
5. Which HTML element links an external stylesheet?
6. What file extension does a CSS file use?
7. What does `color` change? What does `background-color` change?
8. What is the difference between `padding` and `margin`?
9. Why is an external stylesheet useful for multiple pages?
10. What should you check if the browser does not apply the stylesheet?

## Summary

- HTML describes the structure and meaning of page content. CSS controls presentation.
- A CSS rule combines a selector with property and value declarations.
- Inline CSS goes in a `style` attribute, internal CSS goes in a `<style>` element, and external CSS lives in a separate `.css` file.
- An external stylesheet is linked from the HTML `<head>` with `<link rel="stylesheet" href="...">`.
- The `href` must point to the stylesheet's actual location relative to the HTML file.
- One external stylesheet can provide consistent styles to multiple pages.
- Common properties include `color`, `background-color`, `font-family`, `font-size`, `border`, `padding`, and `margin`.
- Some properties inherit from parent elements. The cascade determines which matching rule supplies a value.

| [Previous: Build Color Families with HSL Values](017-build-color-families-with-hsl-values.md) | [Next: Build a Home for Original Words](019-build-a-home-for-original-words.md) |
| --- | ---: |

## References

- [External stylesheets](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/link)
