| [Previous: Understand HTML Elements and Nesting](005-understand-html-elements-and-nesting.md) | [Next: Build a Clear Page Outline with Headings](007-build-a-clear-page-outline-with-headings.md) |
| --- | ---: |

# 006 - Add Information to Elements with Attributes

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 005

**Core idea:** Attributes add settings and extra information to an HTML element. They are written in the start tag and help elements point to resources, describe content, and behave as intended.

## What you will learn

- Find an attribute and its value in a start tag.
- Add more than one attribute to an element.
- Write attribute names in lowercase and values in quotes.
- Use `href` to set a link destination.
- Use `src`, `alt`, `width`, and `height` to describe an image.
- Set the page language with `lang`.
- Recognize the `title` and `style` attributes.
- Understand simple boolean attributes.
- Practice by building and repairing pages.

## What is an attribute?

An HTML element describes a piece of page structure. An attribute adds information or a setting to that element. Attributes appear inside the element's start tag, after the element name.

~~~html
<p class="notice">The garden opens at nine.</p>
~~~

Here, `class` is the attribute name and `notice` is its value. The paragraph element begins at `<p` and its attribute is part of that opening tag.

A common attribute pattern is:

~~~html
<element-name attribute-name="attribute value">Content</element-name>
~~~

The name tells the browser what kind of information follows. The value supplies that information. Different elements can use different attributes, and some attributes are useful on many kinds of elements.

## Put attributes in the start tag

Write attributes before the closing `>` of a start tag. Do not put them in the end tag or in the text content.

~~~html
<h1 title="A short page introduction">Our Community Garden</h1>
~~~

The `title` attribute belongs in `<h1 ...>`. The words `Our Community Garden` are the visible text content.

An element can have several attributes. Separate them with spaces:

~~~html
<img src="images/seedlings.jpg" alt="Rows of young seedlings" width="640" height="420">
~~~

The order of these attributes does not change their meaning. Keeping a predictable order makes a tag easier to scan. This chapter puts the source and descriptive text first, followed by dimensions.

## Use lowercase names and quoted values

HTML can understand attribute names written with different letter casing, but lowercase names are easier to read consistently. Write values inside double quotes, including values with spaces.

~~~html
<a href="pages/garden-rules.html" title="Read the visitor rules">Garden rules</a>
~~~

Quotes keep the full value together. Without quotes, a value containing spaces can be interpreted incorrectly. Use double quotes throughout these notes so the style stays consistent.

The quote characters inside a value may need a different quote type around the whole value:

~~~html
<p title='The sign says "Please close the gate"'>Visitor reminder</p>
~~~

Most of the time, ordinary double quotes are the clearest choice. Use the alternate quote type only when the value itself contains a quote that needs to remain visible.

## Use `href` for a link destination

An anchor element, `a`, uses `href` to tell the browser where its link should go. The link text is what visitors read and activate.

~~~html
<a href="https://example.com">Visit the community garden site</a>
~~~

An `href` value can point to an external website or to another file in your own site. A relative path is useful for a page kept in the same project:

~~~html
<a href="pages/visiting.html">Plan your visit</a>
~~~

The visible text should explain the destination. A label such as `Click here` gives little information when read by itself.

## Use `src` to choose an image file

An `img` element uses `src` to identify the image file the browser should load. A path can point to a file stored with the website:

~~~html
<img src="images/seedlings.jpg" alt="Young tomato plants in small pots">
~~~

The browser looks for `images/seedlings.jpg` relative to the HTML file. The folders and file name must match the real project path, including the file extension.

An image address can also point to a location outside the site, but that remote file may change or disappear. For a page you maintain, a local image that you are allowed to use is often more dependable.

## Describe images with `alt`

The `alt` attribute provides a text alternative for an image. It helps when an image cannot load and gives assistive technology a useful description when the image carries information.

~~~html
<img src="images/seedlings.jpg" alt="Young tomato plants in small pots">
~~~

Describe what matters in the image and keep the description focused. Do not use the file name as the description.

If an image is purely decorative and adds no information, an empty alternative text value tells assistive technology that it can be skipped:

~~~html
<img src="images/leaf-divider.png" alt="">
~~~

The `alt` attribute still appears in the markup. Leaving it out entirely can cause a screen reader to announce an unhelpful file path instead.

## Set image dimensions with `width` and `height`

The `width` and `height` attributes give an image's dimensions in pixels. Their values are numbers without a `px` suffix.

~~~html
<img
    src="images/seedlings.jpg"
    alt="Young tomato plants in small pots"
    width="640"
    height="420"
>
~~~

Use the image's real proportions. Incorrect dimensions can make a photo appear stretched. CSS can be used later for responsive sizing and visual presentation.

## Set the page language with `lang`

Put a `lang` attribute on the `html` element to describe the main language of the page. Browsers and assistive technology can use that information when presenting text.

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Community Garden</title>
    </head>
    <body>
        <h1>Community Garden</h1>
    </body>
</html>
~~~

Use the language code that matches the page. If a short part of the page is in a different language, a `lang` attribute can also be placed on that element:

~~~html
<p lang="es">Bienvenidos al jardín comunitario.</p>
~~~

## Add a short hint with `title`

The `title` attribute can provide extra information about an element. Some browsers show its value as a small tooltip when a pointer rests over the element.

~~~html
<p title="The garden is closed during heavy rain.">Check the weather before visiting.</p>
~~~

Do not put essential instructions only in `title`. A tooltip may not appear on a touch screen and can be difficult to discover with a keyboard. Put important information in the visible page text.

## Try a simple inline style

The `style` attribute accepts CSS declarations for a quick experiment:

~~~html
<p style="color: darkgreen;">New leaves are appearing.</p>
~~~

Multiple declarations are separated with semicolons:

~~~html
<p style="color: darkgreen; background-color: #eef7e8;">New leaves are appearing.</p>
~~~

This is useful for seeing that an attribute can pass a setting to an element. Larger pages are easier to maintain when their visual styles are kept in a stylesheet, which is covered separately.

## Recognize boolean attributes

Some attributes work by their presence rather than by a text value. These are called boolean attributes. For example, `disabled` prevents a button from being activated:

~~~html
<button type="button" disabled>Registration is closed</button>
~~~

If `disabled` is present, the button is disabled. To make the button active, remove the attribute:

~~~html
<button type="button">Register</button>
~~~

Writing `disabled="false"` does not turn it off. The attribute is still present, so the button remains disabled. This presence-based behavior is different from a regular name-and-value attribute such as `title="Read more"`.

## Read attributes in a complete page

This example combines the attributes from the chapter in a small page:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Visit the Community Garden</title>
    </head>
    <body>
        <main>
            <h1 title="A place to learn and grow">Community Garden</h1>
            <p>Visit us to learn how food grows.</p>
            <img
                src="images/garden-beds.jpg"
                alt="Raised garden beds with leafy plants"
                width="720"
                height="480"
            >
            <p><a href="pages/visiting.html">Read visitor information</a></p>
            <button type="button" disabled>Booking opens next week</button>
        </main>
    </body>
</html>
~~~

Look at each start tag and ask what each attribute tells the browser. The `lang` value describes the page language, the image attributes identify and describe the image, and the anchor's `href` gives its destination.

## Common mistakes

- Putting an attribute after the `>` of the start tag.
- Forgetting to put quotes around an attribute value.
- Using a file path in `alt` instead of describing the image.
- Giving a link vague text that does not describe its destination.
- Adding `px` to the numeric `width` or `height` attribute value.
- Assuming `disabled="false"` makes a control active.
- Using `title` for information that visitors must not miss.
- Typing a path that does not match the location and spelling of the actual file.

## Exercises

### Exercise 1 - Find the attribute parts

In this element, name the attribute, its value, and the visible text:

~~~html
<a href="pages/contact.html">Contact the garden team</a>
~~~

**Answer:** The attribute is `href`, its value is `pages/contact.html`, and the visible text is `Contact the garden team`.

### Exercise 2 - Add a link destination

Complete the anchor so it links to `pages/events.html`:

~~~html
<a ______="__________________">See upcoming events</a>
~~~

**Answer:**

~~~html
<a href="pages/events.html">See upcoming events</a>
~~~

### Exercise 3 - Add image information

Add a source, useful alternative text, and dimensions of 600 by 400 to this image:

~~~html
<img>
~~~

**One answer:**

~~~html
<img src="images/sunflowers.jpg" alt="Sunflowers growing beside the garden fence" width="600" height="400">
~~~

### Exercise 4 - Improve the alternative text

Replace the file name used as alternative text with a useful description:

~~~html
<img src="images/compost-bin.jpg" alt="compost-bin-final-2.jpg">
~~~

**One answer:**

~~~html
<img src="images/compost-bin.jpg" alt="A wooden compost bin beside the garden shed">
~~~

The answer should describe the visible content that matters, not repeat the file name.

### Exercise 5 - Quote a value with spaces

Fix the `title` attribute so its full value is `Weekly planting schedule`:

~~~html
<h2 title=Weekly planting schedule>What we are planting</h2>
~~~

**Answer:**

~~~html
<h2 title="Weekly planting schedule">What we are planting</h2>
~~~

### Exercise 6 - Set the page language

Add an English language attribute to the `html` start tag:

~~~html
<html>
~~~

**Answer:**

~~~html
<html lang="en">
~~~

### Exercise 7 - Use more than one attribute

Add the text `A guide for first-time visitors` as a title, and set the language of this paragraph to English:

~~~html
<p>Start at the welcome desk.</p>
~~~

**Answer:**

~~~html
<p lang="en" title="A guide for first-time visitors">Start at the welcome desk.</p>
~~~

The order can be changed, as long as both attributes stay inside the start tag.

### Exercise 8 - Understand a boolean attribute

Will this button be enabled or disabled? Explain why.

~~~html
<button disabled="false">Join the workshop</button>
~~~

**Answer:** It is disabled because the `disabled` attribute is present. Remove the attribute to enable the button.

### Exercise 9 - Choose the right attribute

Choose `href`, `src`, or `alt` for each job:

1. Give an image the path to its file.
2. Describe an informative image in text.
3. Give a link its destination.

**Answer:** 1. `src`, 2. `alt`, 3. `href`.

## Coding challenge 1 - Make a garden visit card

Create a complete HTML page for a garden visit card. Include:

- An `html` element with an English `lang` attribute.
- A `head` with a character encoding declaration and a useful page title.
- A `main` element with one `h1` and two paragraphs.
- An image with a local `src`, meaningful `alt`, and numeric `width` and `height` values.
- A link to `pages/visit-details.html` with descriptive link text.
- A disabled button that says registration opens soon.
- Lowercase attribute names and quoted text values.

One possible solution is:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Plan a Garden Visit</title>
    </head>
    <body>
        <main>
            <h1>Visit Green Corner Garden</h1>
            <p>Explore the vegetable beds and meet the volunteer gardeners.</p>
            <img
                src="images/green-corner.jpg"
                alt="Visitors walking between vegetable garden beds"
                width="720"
                height="480"
            >
            <p><a href="pages/visit-details.html">Read the visit details</a></p>
            <button type="button" disabled>Registration opens soon</button>
        </main>
    </body>
</html>
~~~

## Coding challenge 2 - Repair an event page

Correct the misplaced or incomplete attributes. Give the image a useful alternative text and give the link a working relative destination:

~~~html
<!doctype html>
<html>
    <head>
        <meta charset="UTF-8">
        <title>Seed Swap</title>
    </head>
    <body>
        <h1 lang=English>Neighborhood Seed Swap</h1>
        <img src images/seeds.jpg alt=seeds>
        <p>Bring seeds to share with a neighbor.</p>
        <a>Read the event details</a href=pages/seed-swap.html>
        <button disabled="false">Reserve a table</button>
    </body>
</html>
~~~

One corrected version is:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Seed Swap</title>
    </head>
    <body>
        <main>
            <h1>Neighborhood Seed Swap</h1>
            <img src="images/seeds.jpg" alt="Packets of vegetable seeds ready to share">
            <p>Bring seeds to share with a neighbor.</p>
            <a href="pages/seed-swap.html">Read the event details</a>
            <button type="button">Reserve a table</button>
        </main>
    </body>
</html>
~~~

The page language belongs on the `html` element. Each attribute belongs inside its element's start tag, and values with words are quoted. The `disabled` attribute was removed so the button is enabled.

## Quick self-check

1. Where does an attribute go in an HTML element?
2. What do the name and value in `href="pages/about.html"` represent?
3. Which attribute gives an image its file path?
4. What should useful `alt` text describe?
5. What does the `lang` attribute on `html` describe?
6. Why should important instructions not appear only in a `title` tooltip?
7. What happens when a boolean attribute such as `disabled` is present?

## Summary

- Attributes add information or settings to an element.
- Attributes belong inside a start tag and can be combined with spaces.
- Use lowercase names and quote attribute values consistently.
- `href` gives a link its destination, while `src` gives an image its file path.
- `alt` provides a text alternative for an image.
- `width` and `height` give image dimensions in pixels as numbers.
- `lang` identifies the language of a page or part of a page.
- `title` can provide a hint, but essential information should be visible in the page.
- A boolean attribute takes effect when it is present.

| [Previous: Understand HTML Elements and Nesting](005-understand-html-elements-and-nesting.md) | [Next: Build a Clear Page Outline with Headings](007-build-a-clear-page-outline-with-headings.md) |
| --- | ---: |

## References

- [HTML attributes](https://developer.mozilla.org/en-US/docs/Glossary/Attribute)
