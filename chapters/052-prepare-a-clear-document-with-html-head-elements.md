| [Previous: Point to the Right Files with HTML Paths](051-point-to-the-right-files-with-html-paths.md) | [Next: Organize a Page with Semantic HTML Layouts](053-organize-a-page-with-semantic-html-layouts.md) |
| --- | ---: |

# 052 - Prepare a Clear Document with HTML Head Elements

**Main idea:** Use the `<head>` element to describe a document, connect its styles and scripts, and provide information that browsers and other tools need.

**Prerequisites:** Chapters 001 to 051

## What is the head?

The `<head>` is part of the basic HTML document structure. It holds document information and links to resources. Most of its contents are not shown as page content.

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>Community Garden</title>
    </head>
    <body>
        <h1>Community Garden</h1>
        <p>Welcome to our shared growing space.</p>
    </body>
</html>
~~~

The `<head>` goes inside `<html>` and before `<body>`. Do not confuse `<head>` with `<header>`. The head stores document information. A header is visible page content that belongs inside the body.

~~~html
<head>
    <title>Garden Visit</title>
</head>
<body>
    <header>
        <h1>Plan a Garden Visit</h1>
    </header>
</body>
~~~

## Set the browser tab title

The `<title>` element gives the document a short text title. Browsers use it for the tab or window label, bookmarks, and other page lists.

~~~html
<head>
    <title>Garden Visit - Wayside Garden</title>
</head>
~~~

The title should describe the page. Use plain text inside it. Do not put a heading element or other HTML tags inside `<title>`.

~~~html
<!-- A useful title -->
<title>Volunteer at the Garden - Wayside Garden</title>

<!-- A page heading is separate and belongs in the body -->
<h1>Volunteer at the Garden</h1>
~~~

The browser tab title and the page's `<h1>` serve different places. You can make their text similar, but one does not replace the other.

## Describe the document with meta

The `<meta>` element provides information about the document. It is an empty element, so it does not need a closing tag.

~~~html
<meta name="description" content="Plan a visit to the Wayside community garden.">
<meta name="author" content="Wayside Garden team">
~~~

The description is a short summary for browsers and services that process page information. A service may choose how or whether to display it. The author value can identify who created the page.

## Declare the character set

Add a character set declaration so the browser can interpret text consistently. For modern HTML pages, UTF-8 is the usual choice.

~~~html
<head>
    <meta charset="utf-8">
    <title>Garden Visit</title>
</head>
~~~

Put the character set declaration near the beginning of the head. UTF-8 supports a wide range of characters, including many writing systems and symbols.

## Set the viewport for different screens

The viewport meta element helps a browser size the page for the device screen. It is part of a basic responsive page setup.

~~~html
<meta name="viewport" content="width=device-width, initial-scale=1">
~~~

`width=device-width` tells the browser to use the device's screen width as the page width. `initial-scale=1` sets the initial zoom level.

Without a viewport setting, a mobile browser may lay out a page as if it were much wider than the phone, then shrink it to fit. Add the viewport element to pages that should work on small screens.

## Connect an external stylesheet with link

The `<link>` element connects the document to an external resource. It is often used to load a CSS file.

~~~text
garden-site/
    index.html
    styles/
        main.css
~~~

Add the stylesheet link inside the head:

~~~html
<link rel="stylesheet" href="styles/main.css">
~~~

The path is relative to the HTML file. Keep the CSS in a separate file when several pages share it or when the stylesheet is large.

## Add a favicon

A favicon is a small icon associated with a website. A `<link>` element can point to its image file.

~~~html
<link rel="icon" href="images/garden-mark.png" type="image/png">
~~~

The `href` value must match a real file path. Browsers may cache favicons, so a changed icon might not appear immediately after you update the file.

## Add a small page-specific stylesheet with style

The `<style>` element contains CSS for the current document. It belongs in the head when a page uses a small amount of page-specific CSS.

~~~html
<head>
    <title>Garden Visit</title>
    <style>
        body {
            font-family: sans-serif;
        }

        .visit-note {
            border-left: 4px solid #567047;
            padding: 1rem;
        }
    </style>
</head>
~~~

For a larger site or a stylesheet shared by several pages, an external CSS file is usually easier to organize. Avoid copying the same long `<style>` block into many pages.

## Load a script from the head

A page can load a JavaScript file from its head. Use `defer` when the script needs to find elements in the body.

~~~html
<head>
    <title>Garden Visit</title>
    <script src="scripts/visit.js" defer></script>
</head>
~~~

With `defer`, the browser can download the file while reading the HTML and run it after the document has been parsed. The script can then find the page elements it needs.

An inline `<script>` can also appear in the head, but it runs when the browser reaches it. If it tries to select a body element before that element has been parsed, the selection will not find it. For introductory pages, put a short inline script after its target or use an external deferred script.

## Understand the base element

The `<base>` element can set a starting URL for relative links and other relative URLs in the document. A document can have only one base element, and it must be in the head.

~~~html
<head>
    <base href="https://example.com/garden/">
    <title>Garden Guide</title>
</head>
<body>
    <a href="visit.html">Visit information</a>
</body>
~~~

With this base URL, the relative link points under `https://example.com/garden/`. A base element changes how relative paths throughout the page are resolved, including paths for images and scripts. Most small sites do not need one. Avoid adding it unless you understand the effect on every relative path in the document.

A base element can also set a default target for links. This changes where links open across the page, so use it only when that behavior is intentional.

## Add social preview details

Some services read extra metadata when a page is shared. Open Graph properties are one common way to provide a title, summary, and preview image.

~~~html
<meta property="og:title" content="A Morning at Wayside Garden">
<meta property="og:description" content="Meet the volunteers and explore the garden beds.">
<meta property="og:type" content="website">
<meta property="og:image" content="https://example.com/images/garden-preview.jpg">
~~~

The preview image path should be a complete URL that sharing services can reach. Different services may show previews differently, and they can cache an earlier version of a page.

## Build a complete head

This example combines common head elements for one page.

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <meta name="description" content="Find visitor details for the Wayside community garden.">
        <meta name="author" content="Wayside Garden team">

        <title>Visit Wayside Garden</title>

        <link rel="icon" href="images/garden-mark.png" type="image/png">
        <link rel="stylesheet" href="styles/main.css">
        <script src="scripts/main.js" defer></script>
    </head>
    <body>
        <header>
            <h1>Visit Wayside Garden</h1>
        </header>
        <main>
            <p>Find the map, opening hours, and visitor information.</p>
        </main>
    </body>
</html>
~~~

Each element has a separate job. The metadata describes the document, the title names the page, and the links connect the icon and stylesheet. The deferred script loads page behavior.

## Know which elements belong in head

Common elements inside `<head>` include:

| Element | Purpose |
| --- | --- |
| `<title>` | Names the document in browser tabs and bookmarks |
| `<meta>` | Provides metadata such as character set and description |
| `<link>` | Connects external resources such as stylesheets and icons |
| `<style>` | Holds CSS for the current document |
| `<script>` | Loads or contains JavaScript |
| `<base>` | Changes the base URL or default target for relative links |

Visible page content such as headings, paragraphs, images, and navigation belongs in the body. A page header is written with `<header>` inside the body, not with `<head>`.

## Common mistakes

- Putting visible page headings and paragraphs inside `<head>`.
- Confusing `<head>` with the visible `<header>` element.
- Forgetting a meaningful `<title>`.
- Putting HTML tags inside the title text.
- Placing the stylesheet link in the body instead of the head.
- Forgetting `defer` when a head script needs body elements.
- Using a file path that does not match the real icon or stylesheet location.
- Adding a `<base>` element without checking how it changes every relative URL.
- Assuming a meta description or social preview will display exactly the same on every service.
- Repeating a long internal style block on multiple pages when one external stylesheet would be easier to maintain.

## Exercises

1. Create a complete HTML document with a head and a body.
2. Add a useful title for a page about visiting a neighborhood garden.
3. Add a UTF-8 character set declaration near the start of the head.
4. Add a viewport meta element for a responsive page.
5. Write a description meta element that summarizes a plant care page.
6. Add a stylesheet link that points to `styles/main.css` from `index.html`.
7. Add a favicon link that points to `images/site-icon.png`.
8. Write a short style block for one page-specific class.
9. Load `scripts/main.js` from the head and explain why `defer` can help.
10. Explain the difference between the `<head>` element and a `<header>` element.
11. Move a visible `<h1>` out of the head and into the body.
12. Add social preview title, description, and image metadata to a sample page.
13. Predict where `href="visit.html"` points when the page contains a base URL.
14. Find an incorrect relative stylesheet path and fix it.
15. Describe which head elements add visible text and which provide page information or resources.

## Coding challenges

### Challenge 1 - Create a complete document setup

Build a page for a local nature club. Add a language, character set, viewport, meaningful title, page description, favicon, external stylesheet, and deferred script. Put a heading and welcome paragraph in the body.

### Challenge 2 - Prepare three page heads

Create `index.html`, `visit.html`, and `plants.html`. Give each a distinct title and description. Connect the same stylesheet and favicon from all three pages using correct paths.

### Challenge 3 - Make a page share preview

Add social preview title, description, type, and image metadata to a page. Use a complete image URL and write visible body content that matches the preview information.

### Challenge 4 - Find and repair head mistakes

Start with a page that puts its heading inside `<head>`, has a missing title, loads CSS from a wrong path, and runs a script before its target exists. Correct the document structure and explain each repair.

### Challenge 5 - Evaluate a base URL

Create a small example with a base URL and three relative links. Write the full destination for each link. Then remove the base element and explain how the destinations change.

## Quick review

- `<head>` stores document information and resource links before `<body>`.
- `<header>` is visible content and belongs inside the body.
- `<title>` names the document in browser tabs and bookmarks.
- `<meta>` can describe the page, its character set, and viewport.
- `<link>` connects resources such as a stylesheet or favicon.
- `<style>` holds page-specific CSS, and `<script>` connects JavaScript.
- Use `defer` when a head script needs the parsed page.
- `<base>` changes how relative URLs are resolved and is rarely needed in a small site.
- Put visible content such as headings and paragraphs in the body.

| [Previous: Point to the Right Files with HTML Paths](051-point-to-the-right-files-with-html-paths.md) | [Next: Organize a Page with Semantic HTML Layouts](053-organize-a-page-with-semantic-html-layouts.md) |
| --- | ---: |

## References

- [Head element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/head)
