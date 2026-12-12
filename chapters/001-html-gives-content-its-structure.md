| [Previous: All chapters](./) | [Next: Practice Building and Reading an HTML Page](002-practice-building-and-reading-an-html-page.md) |
| --- | ---: |

# 001 - HTML Gives Content Its Structure

**Course section:** HTML foundations  
**Prerequisites:** None  
**Core idea:** HTML gives a web page's content a meaningful structure that a browser can read and display.

---

## What you will learn

After this chapter, you should be able to:

- Explain what HTML is used for.
- Tell HTML, CSS, and JavaScript apart.
- Recognize the main parts of a basic HTML document.
- Identify a tag, an element, and an attribute.
- Read simple nesting and understand parent and child elements.
- Explain how a browser uses HTML to build the page you see.
- Write and open a small HTML page of your own.

---

## Start with a web page

A web page can contain a title, paragraphs, links, images, lists, forms, and many other pieces. HTML marks what those pieces are and how they relate to each other. A browser reads that markup and uses it to build the page.

HTML is a **markup language**, not a programming language. It describes content and structure. It does not calculate a result or make a decision by itself.

These three technologies often work together:

| Technology | Main job | Example |
| --- | --- | --- |
| HTML | Describe content and its structure | A heading followed by a paragraph |
| CSS | Control how content looks and is arranged | Make the heading blue and add space below it |
| JavaScript | Add behavior and calculations | Show a message when a button is pressed |

For example, a page might use HTML to say that a piece of text is a heading, CSS to make that heading large, and JavaScript to update it after a user chooses a different topic.

---

## Your first HTML elements

HTML uses marked-up text called **elements**. A heading element can look like this:

~~~html
<h1>Welcome to my garden journal</h1>
~~~

The browser understands that this is a level-one heading. The words between the tags are the heading's content.

A paragraph uses a different element:

~~~html
<p>I write down what I plant and what I learn each week.</p>
~~~

The element tells the browser what role this text has. The browser chooses a default way to display it, and a stylesheet can change its appearance later.

Here is a small page fragment with several kinds of content:

~~~html
<h1>Garden Journal</h1>
<p>Notes from a small city garden.</p>
<h2>This week's plan</h2>
<p>Plant basil, water the seedlings, and check the soil.</p>
~~~

The order matters. The first heading introduces the page, the paragraph describes it, and the next heading introduces a section.

---

## A complete HTML document

An HTML file has a document structure around the content. Start with this example:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Garden Journal</title>
    </head>
    <body>
        <h1>Garden Journal</h1>
        <p>A place for notes about growing food in the city.</p>
    </body>
</html>
~~~

Save it as `index.html`, then open that file in a browser. You should see the heading and paragraph. The browser tab should show **Garden Journal**.

### Read the document from the outside in

- `<!doctype html>` tells the browser to use modern HTML parsing rules. It is a declaration, not an element.
- `<html lang="en">` is the root element. Everything in the document is inside it. The `lang` attribute identifies the main language of the page.
- `<head>` holds information about the document that is not the page's main visible content.
- `<meta charset="UTF-8">` sets the text encoding so a wide range of characters can be represented.
- The viewport `meta` element helps the page use the device's screen width on phones and other narrow screens.
- `<title>` sets the text used for the browser tab and other browser contexts. It is different from the visible heading in the page.
- `<body>` contains the content that belongs in the page itself.
- `<h1>` and `<p>` are examples of content elements placed inside the body.

The indentation makes the parent-and-child structure easier for a person to read. Browsers do not require this exact indentation, but consistent formatting helps you spot mistakes.

### The title and the visible heading are different

The document title lives in the head, while a page heading lives in the body:

~~~html
<head>
    <title>Garden Journal | Notes from the balcony</title>
</head>
<body>
    <h1>What I planted this spring</h1>
</body>
~~~

The browser tab uses the `title` text. The page displays the `h1` text.

---

## Tags and elements

A **tag** is the marked part written between angle brackets. An **element** includes its tags and the content between them.

In this example:

~~~html
<p>Mint grows quickly in a sunny pot.</p>
~~~

- `<p>` is the opening tag.
- `Mint grows quickly in a sunny pot.` is the text content.
- `</p>` is the closing tag.
- The opening tag, content, and closing tag together make a paragraph element.

Many elements follow this pattern:

~~~html
<element-name>Content goes here</element-name>
~~~

For example:

~~~html
<h2>Tools I use</h2>
<p>A small trowel, a watering can, and a pair of gloves.</p>
~~~

The closing tag has a slash before the element name. Closing tags tell the browser where that element's content ends.

---

## Elements inside other elements

HTML content forms a tree. An element can contain other elements, making it their **parent**. The contained elements are its **children**.

~~~html
<section>
    <h2>Today's observation</h2>
    <p>The tomato plant has two new leaves.</p>
</section>
~~~

Here, `section` is the parent of `h2` and `p`. The heading and paragraph are children of the section. They are also siblings because they share the same parent.

Elements can be nested more than one level deep:

~~~html
<article>
    <h2>Seedling update</h2>
    <p>
        The first leaves appeared <strong>three days</strong> after planting.
    </p>
</article>
~~~

`strong` is inside `p`, which is inside `article`. Its text is marked as having strong importance, not merely as text to make bold. CSS controls its visual style.

Close nested elements in the reverse order from which they were opened:

~~~html
<p>Read the <strong>whole instruction</strong> before watering.</p>
~~~

The `strong` element closes before the `p` element. Do not cross the tags like this:

~~~html
<!-- Incorrect nesting: the elements overlap. -->
<p>Read the <strong>whole instruction.</p></strong>
~~~

Browsers try to recover from malformed markup, but the result may not match what you meant. Clear nesting makes the document easier to understand and helps assistive technology interpret it.

---

## Some elements do not have closing tags

Most elements have opening and closing tags. A few elements are **void elements**: they do not wrap text or other elements, so they do not have a closing tag.

~~~html
<p>First row of text.<br>Second row of text.</p>
<hr>
~~~

- `<br>` creates a line break inside text where the break is part of the content, such as a postal address or a poem.
- `<hr>` marks a change of topic or section in the content. Browsers commonly show a horizontal line for it.

An image is another void element:

~~~html
<img src="images/basil-seedling.jpg" alt="A basil seedling growing in a small pot">
~~~

There is no `</img>` closing tag. The `src` attribute gives the image location, and `alt` provides a text alternative describing the image's useful information.

Do not use `<br>` to create space between paragraphs. Use separate paragraphs for separate ideas, and use CSS for visual spacing.

---

## Attributes add information

An **attribute** adds information or settings to an element. It is written in the opening tag, usually as a name and a value:

~~~html
<a href="https://example.com/growing-guide">Read the growing guide</a>
~~~

Here, `href` is the attribute name and the URL is its value. The browser uses it as the link destination. The visible link text is between the opening and closing tags.

More examples:

~~~html
<html lang="en">
<img src="images/seed-packets.jpg" alt="Three labeled seed packets">
<p id="watering-note">Water the soil gently.</p>
~~~

- `lang` tells tools which language is used for the page's content.
- `src` points to an image file.
- `alt` provides replacement text for an image.
- `id` gives one element a unique identifier in that document.

Attribute values are normally placed inside quotes. This is easier to read and avoids errors when a value contains spaces:

~~~html
<p title="A note about the north-facing window">The light is softer here.</p>
~~~

Some attributes are written without a value because their presence turns an option on:

~~~html
<input type="checkbox" checked>
~~~

This example introduces an input element only to show an attribute. Forms and input controls will be covered in a later chapter.

---

## What the browser does with HTML

When you open an HTML file, the browser reads the markup and builds a document tree from it. It uses the elements and their relationships to decide how to present the content. The angle-bracket tags are not normally shown as page text.

For example, this markup:

~~~html
<h1>Balcony garden</h1>
<p>Three pots are ready for planting.</p>
~~~

is displayed as a heading followed by a paragraph. You see the content and its browser styling, rather than the literal `<h1>` and `<p>` tags.

The browser's default appearance is only a starting point. A stylesheet can change colors, size, spacing, and layout while the HTML continues to describe the content's structure.

HTML files can also be viewed as text. In most browsers, right-click the page and choose **View page source** to inspect the markup that was sent to the browser. Developer tools can show the document tree the browser built. The source and the current document tree may differ when scripts change the page, but a plain HTML page starts from its source markup.

---

## Build a small page from the ideas

This example puts the pieces together in a short page for a neighborhood seed swap:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Neighborhood Seed Swap</title>
    </head>
    <body>
        <header>
            <h1>Neighborhood Seed Swap</h1>
            <p>Bring a few seeds. Leave with something new to grow.</p>
        </header>

        <main>
            <section>
                <h2>When to visit</h2>
                <p>Saturday, 18 April, from 10:00 in the morning.</p>
            </section>

            <section>
                <h2>What to bring</h2>
                <p>Label your seeds with the plant name and the year collected.</p>
                <p>Everyone is welcome, even if you do not have seeds to trade.</p>
            </section>
        </main>
    </body>
</html>
~~~

Notice how the elements describe the content:

- `header` groups the introductory heading and sentence.
- `main` marks the page's primary content.
- Each `section` groups information about one subject.
- `h1` introduces the page, and `h2` introduces a section within it.
- Each `p` contains one paragraph.

The page does not need CSS or JavaScript to be valid HTML. Those technologies can be added when you want to change its appearance or behavior.

---

## A short note on HTML's history

HTML has changed over time as browsers and the web gained new needs. Today, web authors generally follow the evolving HTML standard rather than choosing an old version number for each page. The doctype at the top of a modern document is the browser's signal to use standards mode; it is not a version label you need to update for each new feature.

For this course, focus on writing clear documents with elements that describe their content. You do not need to memorize a timeline to create a basic page.

---

## Common beginner mistakes

### Forgetting to close a normal element

~~~html
<!-- Incorrect: the paragraph is left open. -->
<p>Seedlings need regular care.
~~~

~~~html
<!-- Correct. -->
<p>Seedlings need regular care.</p>
~~~

### Putting visible page content in the head

The `head` is for document information such as the title and metadata. Put the content readers should see inside the `body`.

### Using headings only to make text look large

Choose a heading because of its place in the document structure. CSS can change the size and appearance without changing the heading level.

### Using a line break to make a new paragraph

Use a new `<p>` element for a new paragraph. A line break is for a meaningful break within the same piece of text.

### Forgetting useful image text

When an image carries information, write an `alt` value that communicates that information. If an image is purely decorative, its appropriate alternative text is empty: `alt=""`.

---

## Practice

Create a file named `index.html` and make a small page about a subject you enjoy. Use these steps:

1. Add the doctype, root `html` element, language, `head`, character encoding, viewport metadata, and a useful `title`.
2. In the `body`, add one `h1` that names your page.
3. Add two paragraphs that introduce the subject.
4. Add a section with an `h2` and two more paragraphs.
5. Add a link with an `href` that points to a useful page about your subject.
6. Add an image only if you have one available, and give it an accurate `alt` value.
7. Open the file in your browser and compare what you see with the elements you wrote.
8. Change the title but leave the `h1` alone. Check where the new title appears.

### Try identifying the structure

Read this fragment and answer the questions below it:

~~~html
<article>
    <h2>First harvest</h2>
    <p>I picked <strong>four ripe tomatoes</strong> today.</p>
</article>
~~~

1. Which element is the parent of `h2` and `p`?
2. Which element contains the words `four ripe tomatoes`?
3. Which text would appear as the article's heading?
4. How many paragraph elements are present?

---

## Quick self-check

1. What does HTML describe on a web page?
2. Which part of the document contains the page content readers see?
3. What is the difference between a tag and an element?
4. What does an attribute add to an element?
5. Why does an image need `src` and `alt` attributes?
6. What is a void element?
7. What does a browser do with the HTML tags?

## Summary

- HTML marks the content and structure of a web document.
- CSS controls appearance, and JavaScript adds behavior.
- A typical document has a doctype, an `html` root, a `head`, and a `body`.
- Most elements use an opening tag, content, and a closing tag.
- Elements can be nested; their nesting describes parent and child relationships.
- Attributes add information in an element's opening tag.
- Void elements such as `img`, `br`, and `meta` do not have closing tags.
- A browser reads HTML to build and display the page structure.

| [All chapters](./) | [Next: Practice Building and Reading an HTML Page](002-practice-building-and-reading-an-html-page.md) |
| --- | ---: |

## References

- [HTML: HyperText Markup Language](https://developer.mozilla.org/en-US/docs/Web/HTML)
