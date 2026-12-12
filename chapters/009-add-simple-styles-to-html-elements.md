| [Previous: Write Readable Paragraphs and Line Breaks](008-write-readable-paragraphs-and-line-breaks.md) | [Next: Build a Cafe Homepage for Nila Courtyard](010-build-nila-courtyard-homepage.md) |
| --- | ---: |

# 009 - Add Simple Styles to HTML Elements

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 008

**Core idea:** HTML describes page content, while CSS describes how that content looks. The `style` attribute lets you try a CSS declaration directly on one HTML element.

## What you will learn

- Recognize the `style` attribute in an HTML start tag.
- Write a CSS declaration using a property and a value.
- Set background and text colors.
- Choose a font family and text size.
- Align text inside an element.
- Combine multiple declarations in one `style` attribute.
- Keep visual changes separate from the meaning of the HTML.
- Practice with exercises and coding challenges.

## HTML describes content, CSS describes appearance

HTML gives content its structure and meaning. CSS controls its visual presentation, such as color, font, size, and alignment.

~~~html
<h1>Community Garden</h1>
<p>Neighbors grow food and flowers together.</p>
~~~

These elements describe a heading and a paragraph. A style can change how they look without changing what they mean:

~~~html
<h1 style="color: darkgreen;">Community Garden</h1>
<p>Neighbors grow food and flowers together.</p>
~~~

The heading is still an `h1`. Its text color changed, but its role in the page did not.

## Add a style with the `style` attribute

The `style` attribute goes inside an element's start tag. Its value contains one or more CSS declarations.

~~~html
<p style="color: darkgreen;">New leaves are appearing.</p>
~~~

Inside the value, `color` is the CSS property and `darkgreen` is its value. The colon separates the property from its value. A semicolon ends the declaration.

The general pattern is:

~~~html
<element-name style="property: value;">Content</element-name>
~~~

Write the attribute value in quotes. Put CSS property names in lowercase and use a hyphen between words in a property such as `background-color` or `font-size`.

## Apply more than one declaration

Separate multiple CSS declarations with semicolons:

~~~html
<p style="color: darkgreen; background-color: #eef4e8;">
    New leaves are appearing.
</p>
~~~

This paragraph has a dark green text color and a pale background. Each declaration has its own property and value.

You may place the tag on multiple source lines to make a long value easier to read:

~~~html
<p style="
    color: darkgreen;
    background-color: #eef4e8;
">
    New leaves are appearing.
</p>
~~~

The line breaks and indentation inside the quoted value are only for readability. The declarations still belong to one `style` attribute.

## Set a background color

The `background-color` property sets the background behind an element's content and padding.

~~~html
<p style="background-color: lightyellow;">Bring a notebook to the workshop.</p>
~~~

You can style the whole page by placing a background style on `body`:

~~~html
<body style="background-color: #f3f7ef;">
    <h1>Seed Swap Saturday</h1>
    <p>Bring seeds to share with your neighbors.</p>
</body>
~~~

You can also style only a heading or another specific element:

~~~html
<h2 style="background-color: #e2efd9;">What to bring</h2>
~~~

Use colors with enough contrast so text is easy to read. A background color by itself does not guarantee readable text.

## Change text color

The `color` property changes the foreground color of text:

~~~html
<h1 style="color: navy;">Explore the Coast</h1>
<p style="color: #34495e;">Watch the tide from the marked path.</p>
~~~

CSS accepts named colors and other color values. These examples use a color name and a hexadecimal color value. You will study color values in more detail later.

A text color can be combined with a background color:

~~~html
<p style="color: white; background-color: #18352a;">
    The greenhouse is open until five.
</p>
~~~

Check that the foreground and background remain easy to distinguish. Avoid choosing colors that make the words hard to read.

## Choose a font family

The `font-family` property chooses the typeface used for text:

~~~html
<p style="font-family: Arial, sans-serif;">
    This paragraph uses a simple sans-serif font.
</p>
~~~

You can give the browser more than one font choice. It tries them in order and uses a suitable available font. A general family such as `sans-serif` provides a fallback if a named font is not installed.

Font names that contain spaces should be quoted inside the CSS value. When that value contains double quotes, use single quotes around the HTML attribute:

~~~html
<p style='font-family: "Trebuchet MS", sans-serif;'>A note from the garden team.</p>
~~~

When a font family name has no spaces, it can be written without quotes. A fallback family is still useful:

~~~html
<p style="font-family: Georgia, serif;">Stories from the old orchard.</p>
~~~

## Set a text size

The `font-size` property changes the size of text. A pixel value is one simple way to try a fixed size:

~~~html
<p style="font-size: 18px;">This paragraph uses 18 pixel text.</p>
~~~

A percentage scales the size relative to the surrounding text:

~~~html
<p style="font-size: 120%;">This paragraph is larger than its surrounding text.</p>
~~~

The `rem` unit is based on the root font size and is useful for sizes that scale with the page's base text:

~~~html
<h1 style="font-size: 2rem;">A Larger Page Heading</h1>
~~~

Choose sizes that are comfortable to read. Do not select a heading level based on the size you want. Keep the correct heading element for the outline, then adjust appearance with CSS.

## Align text

The `text-align` property controls the horizontal alignment of inline content inside an element:

~~~html
<h1 style="text-align: center;">Garden Open Day</h1>
<p style="text-align: left;">Meet the volunteers at the main entrance.</p>
~~~

Common values include `left`, `center`, `right`, and `justify`:

~~~html
<p style="text-align: right;">Updated every Friday</p>
<p style="text-align: justify;">This longer paragraph has its lines aligned along both edges of the text area.</p>
~~~

Centered text can work well for a short title. Long centered paragraphs are harder to follow, so keep longer reading text aligned in a way that makes it easy to scan.

## Combine the properties

Several CSS properties can style the same element:

~~~html
<h1 style="
    color: #173b2b;
    background-color: #e8f1df;
    font-family: Arial, sans-serif;
    font-size: 2rem;
    text-align: center;
">
    Garden Open Day
</h1>
~~~

Each declaration changes one visual detail. The element remains a page heading, and the text remains the same.

Here is a small page with styles on different elements:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Garden Open Day</title>
    </head>
    <body style="background-color: #f5f7f1;">
        <main>
            <h1 style="color: #173b2b; text-align: center;">Garden Open Day</h1>
            <p style="font-family: Arial, sans-serif;">
                Meet the people who care for the neighborhood garden.
            </p>
            <p style="color: #435447; font-size: 18px;">
                Saturday, from ten in the morning until two in the afternoon.
            </p>
        </main>
    </body>
</html>
~~~

## Understand what inline styles are good for

An inline style is attached directly to one element. It can be handy for a small experiment or a single special case:

~~~html
<p style="color: teal;">This one note needs a different text color.</p>
~~~

If many elements repeat the same styles, changing each `style` value becomes difficult. Larger pages are easier to maintain with CSS rules kept separately from the HTML. This chapter uses inline styles to introduce CSS properties and values. A later lesson can show how to create a stylesheet.

HTML still needs to describe content clearly. Do not use a color or font style as a replacement for a meaningful heading, paragraph, or other element.

## Common mistakes

- Writing `style` outside the opening tag.
- Using `=` between a CSS property and value instead of a colon.
- Forgetting a semicolon between declarations.
- Misspelling a CSS property such as `font-size`.
- Putting CSS declaration punctuation outside the quoted attribute value.
- Choosing text and background colors that are difficult to read together.
- Using a heading element only because its default text size looks right.
- Repeating the same long inline style across many elements.
- Using centered alignment for every long paragraph.

## Exercises

### Exercise 1 - Add a text color

Set this paragraph's text color to `darkblue`:

~~~html
<p>The planetarium opens at noon.</p>
~~~

**Answer:**

~~~html
<p style="color: darkblue;">The planetarium opens at noon.</p>
~~~

### Exercise 2 - Set a background

Give the `body` a light gray background using the color value `#f2f2f2`:

~~~html
<body>
    <h1>Local History Room</h1>
</body>
~~~

**Answer:**

~~~html
<body style="background-color: #f2f2f2;">
    <h1>Local History Room</h1>
</body>
~~~

### Exercise 3 - Fix the declaration

Correct the syntax so the paragraph text is green:

~~~html
<p style="color=green">The seedlings are ready.</p>
~~~

**Answer:**

~~~html
<p style="color: green;">The seedlings are ready.</p>
~~~

### Exercise 4 - Choose a readable font stack

Set the font family to `Georgia` with a `serif` fallback:

~~~html
<p>The orchard was planted many years ago.</p>
~~~

**Answer:**

~~~html
<p style="font-family: Georgia, serif;">The orchard was planted many years ago.</p>
~~~

### Exercise 5 - Change text size

Set the paragraph's font size to `20px`:

~~~html
<p>Today's walking route is four kilometers long.</p>
~~~

**Answer:**

~~~html
<p style="font-size: 20px;">Today's walking route is four kilometers long.</p>
~~~

### Exercise 6 - Center a short heading

Center the text of this heading:

~~~html
<h1>Open Studio</h1>
~~~

**Answer:**

~~~html
<h1 style="text-align: center;">Open Studio</h1>
~~~

### Exercise 7 - Use multiple declarations

Give the heading a dark green text color and center its text:

~~~html
<h2>Volunteer Day</h2>
~~~

**Answer:**

~~~html
<h2 style="color: darkgreen; text-align: center;">Volunteer Day</h2>
~~~

### Exercise 8 - Find the HTML and CSS parts

In this tag, name the HTML attribute, the CSS property, and the CSS value:

~~~html
<p style="background-color: lightyellow;">Workshop notes</p>
~~~

**Answer:** `style` is the HTML attribute, `background-color` is the CSS property, and `lightyellow` is its value.

### Exercise 9 - Keep meaning and appearance separate

You want a sentence to be visually large, but it is still ordinary supporting text. Should you make it an `h1`, or keep it as a paragraph and style its size?

**Answer:** Keep it as a paragraph and change its appearance with `font-size`. Choose an `h1` only when the content is the page's main heading.

### Exercise 10 - Repair multiple declarations

Fix the missing colon and missing separator so both styles apply:

~~~html
<p style="color green background-color: lightyellow">
    Bring a notebook.
</p>
~~~

**Answer:**

~~~html
<p style="color: green; background-color: lightyellow;">
    Bring a notebook.
</p>
~~~

## Coding challenge 1 - Style a workshop announcement

Create a complete page for a weekend pottery workshop. Include:

- A page title and one visible `h1`.
- A pale background color on the `body`.
- A centered heading with a readable text color.
- Two paragraphs with different text styles.
- One paragraph with a font family and a fallback family.
- One paragraph with an appropriate text size.
- Styles that keep the text readable against their backgrounds.

One possible solution is:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Weekend Pottery Workshop</title>
    </head>
    <body style="background-color: #f5f0e8;">
        <main>
            <h1 style="color: #493323; text-align: center;">
                Weekend Pottery Workshop
            </h1>
            <p style="font-family: Arial, sans-serif;">
                Try shaping a small bowl with help from a local potter.
            </p>
            <p style="color: #493323; font-size: 18px;">
                Saturday at the Riverside Arts Room.
            </p>
        </main>
    </body>
</html>
~~~

## Coding challenge 2 - Repair the style values

Fix each style so the page has a pale blue background, a dark text color, a readable font size, and a centered heading:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Science Club</title>
    </head>
    <body style="background: color lightblue;">
        <h1 style="color=navy text-align center">Science Club</h1>
        <p style="font-size=large;">We meet after school on Fridays.</p>
    </body>
</html>
~~~

One corrected version is:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Science Club</title>
    </head>
    <body style="background-color: lightblue; color: #14243a;">
        <main>
            <h1 style="color: navy; text-align: center;">Science Club</h1>
            <p style="font-size: 1.125rem;">We meet after school on Fridays.</p>
        </main>
    </body>
</html>
~~~

The CSS property and value use a colon, and separate declarations use semicolons. The text uses a dark color for contrast with the pale background.

## Quick self-check

1. What does the HTML `style` attribute contain?
2. Which character separates a CSS property from its value?
3. How do you separate two declarations in one style value?
4. Which property changes text color?
5. Which property changes the background color?
6. Which property chooses a font family?
7. Which property changes the size of text?
8. Which property aligns text horizontally?
9. Does changing an element's style change its HTML meaning?

## Summary

- HTML gives content structure, and CSS controls its appearance.
- The `style` attribute contains CSS declarations on an individual element.
- A declaration uses a property, a colon, and a value.
- Use semicolons to separate declarations.
- `background-color` sets an element's background color, and `color` sets text color.
- `font-family` chooses typefaces, and `font-size` changes text size.
- `text-align` sets horizontal text alignment.
- Keep text readable by choosing suitable foreground and background colors.
- Use HTML elements for their meaning, not only for their default appearance.
- Inline styles are useful for small examples; repeated styling is easier to manage in a stylesheet.

| [Previous: Write Readable Paragraphs and Line Breaks](008-write-readable-paragraphs-and-line-breaks.md) | [Next: Build a Cafe Homepage for Nila Courtyard](010-build-nila-courtyard-homepage.md) |
| --- | ---: |

## References

- [CSS first steps](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Getting_started)
