| [Previous: Write and Preview Your First HTML File](003-write-and-preview-your-first-html-file.md) | [Next: Understand HTML Elements and Nesting](005-understand-html-elements-and-nesting.md) |
| --- | ---: |

# 004 - Build a Useful Page with Basic HTML Elements

**Course section:** HTML foundations  
**Prerequisites:** Chapters 001 to 003  
**Core idea:** Choose HTML elements by the meaning of the content, then use headings, paragraphs, links, and images to build a readable page.

## What you will learn

- Organize a page with a clear heading structure.
- Write paragraphs and control meaningful line breaks.
- Create links with useful text and a destination.
- Add images with a correct file path and text alternative.
- Inspect the HTML source and the browser's current page structure.
- Combine the basic elements into a small complete page.

## Choose elements for meaning

HTML elements tell the browser what kind of content a piece is. A heading introduces a topic. A paragraph contains a block of related text. A link takes a visitor to a destination. An image presents visual content.

Pick the element that matches the content's role. Do not choose a tag only because its default appearance looks right. CSS can change appearance later without changing the meaning described by HTML.

## Headings create an outline

HTML provides six heading levels, from `h1` to `h6`. The number represents the heading's level in the page outline.

~~~html
<h1>Weekend Science Club</h1>

<h2>Upcoming sessions</h2>
<h3>Build a paper bridge</h3>
<p>Test how much weight different bridge designs can hold.</p>

<h3>Explore garden insects</h3>
<p>Look closely at the tiny visitors in the club garden.</p>

<h2>About the club</h2>
<p>We make time to ask questions and try small experiments.</p>
~~~

Read this structure as an outline:

- `h1` names the page's main subject.
- The first `h2` starts a major section.
- Each `h3` names a topic inside that section.
- The next `h2` starts another major section at the same level as the first one.

For a beginner page, write one clear `h1`, then use lower-level headings for sections. Keep heading levels in a sensible order. Do not jump from `h1` to `h4` just to make text appear smaller. If a heading needs a different size, CSS is the right tool.

Headings also help visitors scan a page and let assistive technology move through its outline. A heading should describe the content that follows it.

## Write paragraphs

Use a `p` element for a paragraph. Start a new paragraph when the idea changes:

~~~html
<p>The club meets on Saturday mornings in the community room.</p>
<p>Bring a notebook if you want to record your experiment results.</p>
~~~

Browsers normally collapse repeated spaces and line breaks in HTML source into ordinary spacing in the displayed page. For example, these source lines still form one paragraph:

~~~html
<p>The workshop starts at 10:00.
    Please arrive a few minutes early.</p>
~~~

If you want two separate paragraphs, use two `p` elements. Do not add many spaces or blank lines in the source and expect them to create layout spacing.

## Add a meaningful line break

Use `br` for a line break that belongs inside one piece of text, such as a postal address or a short poem:

~~~html
<p>
    Community Science Room<br>
    18 Willow Lane<br>
    Bengaluru
</p>
~~~

The address is still one paragraph, but its parts should appear on separate lines. Do not use repeated `br` elements to create blank space between sections. Use separate paragraphs for separate ideas, and use CSS for visual spacing.

## Create a link

An anchor element, written as `a`, creates a link. Its `href` attribute gives the destination:

~~~html
<a href="https://example.com/science-club">Read about the science club</a>
~~~

The words between the tags are the link text. Make that text describe the destination. For example, `Read about the science club` is more useful than `Click here`, especially when someone reads a list of links without the surrounding paragraph.

A link can point to another local HTML file in the same folder:

~~~html
<a href="schedule.html">View the club schedule</a>
~~~

It can also point to a section in the same page. Give the destination element an `id`, then use that value after a `#` in the link:

~~~html
<a href="#contact">Find contact details</a>

<h2 id="contact">Contact details</h2>
<p>Send a message to the club organizer.</p>
~~~

When a visitor activates the first link, the browser moves to the element with `id="contact"`.

Use an anchor when the action navigates to a place. A button is for an action such as submitting a form or changing something on the current page. The next chapters will explain more link and button details.

## Add an image

The `img` element displays an image file. The `src` attribute gives the file path, and `alt` provides text that communicates the image's useful information:

~~~html
<img src="images/paper-bridge.jpg" alt="A paper bridge resting between two stacks of books">
~~~

This example expects a file at `images/paper-bridge.jpg` relative to the HTML file. The folder could look like this:

~~~text
science-club/
├── index.html
└── images/
    └── paper-bridge.jpg
~~~

If the file is instead beside `index.html`, the path would be shorter:

~~~html
<img src="paper-bridge.jpg" alt="A paper bridge resting between two stacks of books">
~~~

Write `alt` text based on what the image contributes to the page. Do not use the file name as the description. If the image is purely decorative and adds no information, use an empty value so it can be skipped by assistive technology:

~~~html
<img src="images/colored-dots.png" alt="">
~~~

An image is a void element, so it does not have a closing tag. If the browser shows a missing image symbol, check that the `src` path matches the folder and file name. File names with spaces or different letter casing can also lead to path mistakes when a site is deployed on a case-sensitive system.

## Put the basics together

This page introduces a small community workshop:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Weekend Science Club</title>
    </head>
    <body>
        <main>
            <h1>Weekend Science Club</h1>
            <p>Bring your curiosity and try a hands-on experiment.</p>

            <section>
                <h2>Next session</h2>
                <h3>Can paper hold a book?</h3>
                <p>Fold paper into different shapes and compare their strength.</p>
                <a href="schedule.html">See the full schedule</a>
            </section>

            <section>
                <h2>Where we meet</h2>
                <p>We meet in the community room on Willow Lane.</p>
            </section>
        </main>
    </body>
</html>
~~~

The document uses a title for the browser tab, one main heading, section headings, paragraphs for sentences, and an anchor for navigation. The link will work when a `schedule.html` file exists in the same folder.

To add a photograph, place an image file in the folder and add an `img` element in the section where it supports the content. The page's structure stays readable even before CSS is added.

## View source and inspect an element

You can learn from a page by looking at its HTML, but the browser offers two different views:

| Browser action | What it shows |
| --- | --- |
| View page source | The HTML source that was originally loaded for the page |
| Inspect | The current document elements and the CSS affecting them |

Use the browser's context menu to find **View page source** or **Inspect**. In the source view, look for opening tags, closing tags, attributes, and nested elements. In the inspector, select an element to see where it sits in the page tree and which styles apply to it.

The inspector is useful for learning, but edits made there are temporary. They do not update the HTML file saved on your computer. Change the source in your editor, save it, and refresh the browser to keep the change.

## Practice

### Task 1 - Outline a page

Write one `h1` for a page about a local music class. Add two `h2` section headings and one paragraph under each section.

### Task 2 - Repair heading order

This page jumps from a main heading straight to a fourth-level heading. Add a suitable section heading and decide whether `h4` is necessary:

~~~html
<h1>City Bird Walk</h1>
<h4>Bring binoculars</h4>
~~~

One suitable revision is:

~~~html
<h1>City Bird Walk</h1>
<h2>What to bring</h2>
<p>Bring binoculars if you have them.</p>
~~~

The second version uses a heading for the section and a paragraph for its instruction.

### Task 3 - Improve link text

Replace the vague link text with a description of its destination:

~~~html
<a href="schedule.html">Click here</a>
~~~

For example:

~~~html
<a href="schedule.html">View the workshop schedule</a>
~~~

### Task 4 - Fix an image

Add an alternative text value and correct the path to match this folder structure:

~~~text
art-class/
├── index.html
└── images/
    └── blue-ceramic-bowl.png
~~~

One answer is:

~~~html
<img src="images/blue-ceramic-bowl.png" alt="A blue ceramic bowl on a wooden table">
~~~

### Task 5 - Keep a poem's line breaks

Use `br` inside one paragraph to keep these two lines together:

~~~text
Rain taps on the window.
Warm tea waits on the table.
~~~

One answer is:

~~~html
<p>Rain taps on the window.<br>Warm tea waits on the table.</p>
~~~

## Quick self-check

1. What do the numbers in `h1` through `h6` represent?
2. When should a new `p` element be used?
3. Which attribute stores an anchor's destination?
4. Which two attributes are essential in a useful image example?
5. What should decorative image alternative text contain?
6. How are **View page source** and **Inspect** different?
7. Where should you make a permanent change to your local page?

## Summary

- Headings describe the outline of a page. Use them in a meaningful order.
- Paragraph elements separate blocks of text by idea.
- Use `br` for a meaningful line break inside one piece of content.
- Anchors use `href` to navigate, and link text should describe the destination.
- Images use `src` for a file path and `alt` for a text alternative.
- View source shows loaded markup. Inspect shows the current page structure and styles.
- Make lasting edits in the source file, then save and refresh the browser.

| [Previous: Write and Preview Your First HTML File](003-write-and-preview-your-first-html-file.md) | [Next: Understand HTML Elements and Nesting](005-understand-html-elements-and-nesting.md) |
| --- | ---: |

## References

- [HTML elements reference](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements)
