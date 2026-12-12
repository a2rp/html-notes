| [Previous: HTML Gives Content Its Structure](001-html-gives-content-its-structure.md) | [Next: Write and Preview Your First HTML File](003-write-and-preview-your-first-html-file.md) |
| --- | --- |

# 002 - Practice Building and Reading an HTML Page

**Course section:** HTML foundations  
**Prerequisites:** Chapter 001 - HTML Gives Content Its Structure  
**Core idea:** You understand HTML better when you can read a document, predict what a browser will show, and repair simple markup.

## What you will practice

- Recognize the parts of a complete HTML document.
- Tell document information apart from visible page content.
- Read opening tags, closing tags, attributes, and nested elements.
- Find and fix common beginner mistakes.
- Explain what a browser will display from a short HTML example.
- Create a small page using the ideas from the first chapter.

Try each task before reading its answer. The answers are included so you can compare your reasoning and understand any mistakes.

## Quick recall

| Part | Job |
| --- | --- |
| `<!doctype html>` | Ask the browser to parse the document using modern HTML rules |
| `<html>` | Contain the whole HTML document |
| `<head>` | Hold document information and resources |
| `<title>` | Set the browser tab title |
| `<body>` | Contain the page content |
| Opening tag | Start an element |
| Closing tag | End most elements |
| Attribute | Add information or a setting to an element |

## Practice 1 - Label a complete document

Read this page:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Weekend Baking Notes</title>
    </head>
    <body>
        <h1>Weekend Baking Notes</h1>
        <p>Today I learned to make soft oat rolls.</p>
    </body>
</html>
~~~

Answer these questions:

1. Which line is the doctype declaration?
2. Which element contains the whole document?
3. What text should appear in the browser tab?
4. Which two elements contain the visible page text?
5. What does `lang="en"` tell the browser and other tools?

### Answer and explanation

1. `<!doctype html>` is the doctype declaration. It is not an HTML element.
2. `<html>` is the root element. The `head` and `body` are inside it.
3. The browser tab uses `Weekend Baking Notes`, which is the content of `title`.
4. The `h1` and `p` elements contain the visible page text.
5. The `lang` attribute says that the main language of the page is English.

## Practice 2 - Decide where each piece belongs

You are making a page about a local library. Decide whether each item belongs in the `head` or the `body`:

- The browser tab text `Riverside Library`.
- A heading that says `Visit the library`.
- A paragraph with today's opening hours.
- The character encoding declaration.
- A link to the library's events page.

### Answer and explanation

- Put the browser tab text in a `title` element inside `head`.
- Put the visible heading in an `h1` element inside `body`.
- Put the opening hours in a paragraph inside `body`.
- Put the character encoding in a `meta` element inside `head`.
- Put the visible link in an `a` element inside `body`.

Example:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Riverside Library</title>
    </head>
    <body>
        <h1>Visit the library</h1>
        <p>Today we are open from 9:00 to 17:00.</p>
        <a href="events.html">See upcoming events</a>
    </body>
</html>
~~~

The `title` is document information. The heading, paragraph, and link are page content.

## Practice 3 - Predict what appears in the browser

~~~html
<title>Trail Notes</title>
<h1>Walk by the river</h1>
<p>The path is quiet in the early morning.</p>
<p>Bring water and a light jacket.</p>
~~~

What should a person see in the page itself? Which text belongs in the browser tab?

### Answer and explanation

The page shows a heading followed by two paragraphs. The browser tab uses `Trail Notes`. In a complete document, the `title` belongs in the `head`, and the visible elements belong in the `body`.

## Practice 4 - Repair missing and mismatched tags

This markup has several mistakes. Rewrite it with properly nested elements:

~~~html
<article>
    <h2>Morning walk<h2>
    <p>The park was <strong>very quiet.</p>
</article>
~~~

### One correct version

~~~html
<article>
    <h2>Morning walk</h2>
    <p>The park was <strong>very quiet</strong>.</p>
</article>
~~~

The heading needs a closing `h2` tag. The `strong` element must close before its parent paragraph closes. A closing tag has a slash before the element name.

## Practice 5 - Identify parent, child, and sibling elements

~~~html
<section>
    <h2>Class schedule</h2>
    <p>Drawing starts at 10:00.</p>
    <p>Painting starts at 13:00.</p>
</section>
~~~

1. What is the parent of the two paragraphs?
2. Which elements are children of `section`?
3. Which elements are siblings?

### Answer and explanation

1. `section` is the parent of both paragraphs.
2. `h2` and both `p` elements are children of `section`.
3. The `h2` and both paragraphs are siblings because they have the same parent.

The browser represents nested HTML as a tree. Thinking in parents and children helps you understand which content belongs together.

## Practice 6 - Complete the attributes

Fill in the missing attribute names:

~~~html
<a ______="https://example.com/menu">View the menu</a>
<img ______="images/soup.jpg" ______="A bowl of vegetable soup">
~~~

### Answer and explanation

~~~html
<a href="https://example.com/menu">View the menu</a>
<img src="images/soup.jpg" alt="A bowl of vegetable soup">
~~~

- `href` gives a link its destination.
- `src` gives an image its file location.
- `alt` provides text that communicates the image's useful information.

Attribute names go in the opening tag. Put attribute values in quotes so their boundaries are clear.

## Practice 7 - Spot the void element

Which line uses a void element correctly?

~~~html
<br></br>
<img src="map.png"></img>
<hr>
~~~

### Answer and explanation

`<hr>` is correct. `br`, `img`, and `hr` are void elements and do not have closing tags. An image should also have useful `alt` text:

~~~html
<img src="map.png" alt="Map showing the walking route">
~~~

## Practice 8 - Choose an element for the meaning

Choose a suitable element for each piece of content:

1. The main heading of a page about a science fair.
2. A short block of ordinary text under the heading.
3. A group of content about the event's location.
4. Text that is an important warning inside a sentence.

### Answer and explanation

~~~html
<h1>Science Fair</h1>
<p>Explore projects made by students in our community.</p>
<section>
    <h2>Location</h2>
    <p>The fair is in the school hall.</p>
</section>
<p><strong>Safety glasses are required</strong> near the demonstration table.</p>
~~~

Use elements to describe the role of content. Do not select a heading just because its default text looks large. CSS can change appearance later.

## Practice 9 - Separate HTML, CSS, and JavaScript jobs

For each change, choose HTML, CSS, or JavaScript:

1. Add a heading that says `Community Garden`.
2. Make the heading green and center it.
3. Change the heading after a visitor selects a garden plot.

### Answer and explanation

1. HTML describes the heading and its text.
2. CSS controls its color and alignment.
3. JavaScript can respond to the visitor's selection and change page content.

The three technologies can work together, but each has a different main job.

## Practice 10 - Build a complete page

Create a page for a weekend photography walk. Include:

- A complete document structure.
- A useful browser tab title.
- One main heading.
- Two paragraphs about the walk.
- A section with a second-level heading for what to bring.
- A link to a page with the meeting location.

### Example answer

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Saturday Photography Walk</title>
    </head>
    <body>
        <main>
            <h1>Saturday Photography Walk</h1>
            <p>Join a relaxed walk through the old market streets.</p>
            <p>We will stop often to look for light, texture, and small details.</p>

            <section>
                <h2>What to bring</h2>
                <p>Bring a camera or phone, comfortable shoes, and some water.</p>
            </section>

            <a href="meeting-place.html">Read about the meeting place</a>
        </main>
    </body>
</html>
~~~

Compare your page with the example. Your wording and subject can be different as long as your document has the requested structure.

## A small debugging checklist

When an HTML page does not look right, check these points:

- Does the document start with `<!doctype html>`?
- Is the visible content inside `body`?
- Does every normal element have a matching closing tag?
- Are nested elements closed in the correct order?
- Are attributes inside the opening tag?
- Are attribute values quoted?
- Did you accidentally give a void element a closing tag?
- Does the browser tab show the text from `title`?

## Quick self-check

Try to answer without looking at the solutions:

1. Which element contains the page's visible content?
2. Which element sets the browser tab text?
3. What does `href` describe?
4. What does `alt` provide for an image?
5. Why should nested tags close in reverse order?
6. What is the difference between a parent and a child element?
7. Which technology describes structure, appearance, and behavior?

## Summary

- A complete HTML page has a clear outer structure and a body for visible content.
- The browser tab title comes from `title`, while the page heading comes from a heading element in `body`.
- Matching opening and closing tags keep the element tree clear.
- Attributes such as `href`, `src`, and `alt` add information to elements.
- Void elements do not have closing tags.
- HTML describes structure, CSS controls appearance, and JavaScript adds behavior.

| [Previous: HTML Gives Content Its Structure](001-html-gives-content-its-structure.md) | [Next: Write and Preview Your First HTML File](003-write-and-preview-your-first-html-file.md) |
| --- | --- |

## References

- [HTML basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website/Creating_the_content)
