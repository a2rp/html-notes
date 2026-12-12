| [Previous: Choose Images for Different Screens](026-choose-images-for-different-screens.md) | [Next: Write Clear Titles for Web Pages](028-write-clear-titles-for-web-pages.md) |
| --- | ---: |

# 027 - Give Your Site a Recognizable Tab Icon

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 026

**Core idea:** A favicon is a small icon associated with a web page. Add a `<link rel="icon">` element inside the page's `<head>` and point it to an image file.

## What you will learn

- Recognize where a favicon can appear in a browser.
- Add a favicon link in the document head.
- Point the link to an icon in the project root or an image folder.
- Identify common icon formats and declare their type and size.
- Offer more than one icon file when useful.
- Troubleshoot a favicon that does not appear.

## What is a favicon?

A favicon is a small image that helps identify a site in browser interfaces. It can appear beside the page title in a tab and in other browser surfaces such as bookmarks or history.

Because it appears very small, use a simple, recognizable design with clear contrast. Tiny text and detailed illustrations are hard to distinguish at icon size.

A favicon is not page content. You do not add it with an `<img>` element in the body. You connect it to the document with a `<link>` element in the `<head>`.

## Add a favicon with a link element

Put a link with `rel="icon"` in the document head. The `href` value points to the icon file:

~~~html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Northstar Garden</title>
    <link rel="icon" href="favicon.ico" type="image/x-icon">
</head>
<body>
    <h1>Northstar Garden</h1>
</body>
</html>
~~~

The `<link>` element describes a relationship between the document and another file. `rel="icon"` tells the browser that the linked file is an icon for this page. `href` gives its path, and `type` describes the file format.

The `<link>` element is an empty element, so it has no closing tag. It belongs inside `<head>`, where page metadata and linked resources are declared.

## Store the icon in a folder

If the file is inside an `images` folder beside `index.html`, use a relative path:

~~~text
garden-site/
|-- index.html
|-- images/
    |-- garden-mark.png
~~~

~~~html
<head>
    <title>Northstar Garden</title>
    <link rel="icon" type="image/png" href="images/garden-mark.png">
</head>
~~~

The path is resolved from the HTML file. If a page lives in another folder, its relative path may need `../` to move to the project root first.

For a site served from its root, a root-relative path can point to a shared icon:

~~~html
<link rel="icon" type="image/png" href="/images/garden-mark.png">
~~~

A root-relative path starts at the website root. If a site is hosted inside a subfolder, check that the path still points to the right place.

## Use a PNG icon

PNG is a common choice for a favicon. Add the icon file's MIME type and, when known, its dimensions:

~~~html
<link
    rel="icon"
    type="image/png"
    sizes="32x32"
    href="images/garden-mark-32.png"
>
~~~

The `sizes` value describes the pixel dimensions represented by that icon file. Make sure it matches the actual file. A crisp square icon with a simple design works well at small sizes.

## Use an SVG icon

An SVG icon can stay sharp at different sizes. It can be offered with a PNG or ICO fallback:

~~~html
<link rel="icon" type="image/svg+xml" href="images/garden-mark.svg" sizes="any">
<link rel="icon" type="image/png" sizes="32x32" href="images/garden-mark-32.png">
~~~

The `sizes="any"` value indicates that the SVG can scale to any size. Browsers may support different icon formats, so a fallback file can help cover more situations.

Keep the SVG file simple and test the actual result in your target browsers. A complicated illustration may not remain clear when displayed as a tiny tab icon.

## Offer icons in more than one size

You can link to separate icon files for different pixel sizes:

~~~html
<link rel="icon" type="image/png" sizes="16x16" href="icons/site-mark-16.png">
<link rel="icon" type="image/png" sizes="32x32" href="icons/site-mark-32.png">
<link rel="icon" type="image/png" sizes="48x48" href="icons/site-mark-48.png">
~~~

Each link uses the same `rel`, while `href` and `sizes` identify a particular file. Use only the files you have created. The browser can choose an icon size that suits its display.

You can also provide an ICO file, which can contain more than one size:

~~~html
<link rel="icon" href="favicon.ico" type="image/x-icon">
~~~

For a small learning project, one correctly linked icon file is a good start. Add other formats and sizes only when your project needs them.

## Add a shared icon to several pages

Each HTML document needs a favicon link in its own `<head>`. A site can reuse the same file across pages:

~~~html
<!-- index.html -->
<head>
    <title>Northstar Garden</title>
    <link rel="icon" href="/images/garden-mark.png" type="image/png">
</head>

<!-- visits/opening-hours.html -->
<head>
    <title>Opening Hours | Northstar Garden</title>
    <link rel="icon" href="/images/garden-mark.png" type="image/png">
</head>
~~~

The root-relative path starts from the site root in both documents. If you use a relative path instead, calculate it from the location of each HTML file.

## Keep the browser tab title too

A favicon and a page title work together. The icon helps people recognize the site, and the `<title>` element gives each page a readable name:

~~~html
<head>
    <title>Opening Hours | Northstar Garden</title>
    <link rel="icon" type="image/png" href="images/garden-mark.png">
</head>
~~~

Do not use the favicon as the only way to identify the page. Keep the title descriptive even if the icon is missing or not shown.

## Check icon paths and browser caching

If a new favicon does not appear immediately, check the basics first:

1. Confirm the file exists inside the project.
2. Compare the `href` path with the location of the HTML file.
3. Check the extension, spelling, and letter case.
4. Make sure the file is a real image in the format named by `type`.
5. Confirm the link element is inside `<head>`.
6. Reload the page or open it in a fresh browser tab because browsers may cache icons.

The browser may keep an older favicon in its cache after the file changes. A correct HTML link can still take time to show the updated image.

## Common favicon mistakes

| Problem | Why it happens | What to check |
| --- | --- | --- |
| Icon does not show | The `href` path is wrong or the file is missing. | Open the icon path and check its location. |
| Icon appears broken | The file contents do not match the extension or type. | Use an actual supported image file and correct `type`. |
| Icon is linked in the wrong place | The `<link>` element is in the body. | Move it into `<head>`. |
| Icon looks unclear | The design has too much small detail. | Use a simple high-contrast symbol. |
| A nested page cannot find the icon | A relative path was copied from another page. | Recalculate the path from this HTML file or use the correct root path. |
| The old icon remains | The browser has a cached version. | Reload, test a fresh tab, and confirm the file URL. |

## Exercises

### Exercise 1 - Add a basic favicon

Write a favicon link for `favicon.ico` with the correct `rel` and `type` values.

### Exercise 2 - Place the link correctly

Should a favicon `<link>` be placed in `<head>` or `<body>`? Write a short example showing its location.

### Exercise 3 - Link to a PNG file

Write a favicon link for `images/river-mark.png` and identify it as a PNG file.

### Exercise 4 - Add an icon size

Add the `sizes` attribute for a PNG favicon that is 32 by 32 pixels.

### Exercise 5 - Find the bad path

`index.html` is in the project root and the icon is at `assets/icons/leaf.png`. Correct the `href` value:

~~~html
<link rel="icon" href="leaf.png" type="image/png">
~~~

### Exercise 6 - Correct the file type

The `href` points to `site-icon.svg`, but the link says `type="image/png"`. Correct the type value.

### Exercise 7 - Describe an SVG icon

Write a favicon link for `icons/brand.svg` using the SVG MIME type and `sizes="any"`.

### Exercise 8 - Add a second size

Write a second link for a 48 by 48 PNG icon, in addition to an existing 16 by 16 PNG icon.

### Exercise 9 - Share an icon across folders

The icon is in `/icons/site.png`. Write a root-relative favicon link that can be reused from `pages/about.html`.

### Exercise 10 - Choose an icon design

Name two qualities that help a favicon remain recognizable at a small size.

### Exercise 11 - Keep the title meaningful

Why should a page keep a descriptive `<title>` even when it has a favicon?

### Exercise 12 - Diagnose a missing icon

List four checks you can make when the browser tab does not display the favicon.

### Exercise 13 - Fix the location

Move this favicon link into the correct part of the HTML document:

~~~html
<body>
    <link rel="icon" href="favicon.ico" type="image/x-icon">
    <h1>River Notes</h1>
</body>
~~~

### Exercise 14 - Choose a fallback

Write an SVG favicon link followed by a 32 by 32 PNG favicon link.

### Exercise 15 - Review a favicon setup

Find and correct at least three problems in this example:

~~~html
<body>
    <title>Garden Guide</title>
    <link rel="icon" type="image/png" href="favicon.ico" sizes="16x16">
</body>
~~~

## Coding challenge - Create the Pinecone Press Site Icon

Create a simple favicon for a fictional reading site called **Pinecone Press**, then connect it to the site's pages.

Include:

- A simple icon design that remains recognizable at a small size.
- At least one favicon image file stored in the project.
- A correct favicon `<link>` inside the `<head>` of `index.html`.
- A descriptive page title beside the favicon link.
- A second HTML page that uses the same icon.
- Correct paths from both HTML files to the icon.
- A second icon format or size if your project includes that file.
- A check in the browser that the file loads and the design is clear in a tab.

Use a small set of shapes and colors. Keep the icon files named clearly, check every path, and reload the pages after adding the favicon. If the browser keeps showing an earlier version, test in a fresh tab after confirming the new file path.

## Quick self-check

1. What is a favicon used for?
2. Which element links a favicon to an HTML document?
3. Which `rel` value identifies a favicon link?
4. Where in the document does the favicon link belong?
5. What does the `href` attribute provide?
6. What does the `type` value describe?
7. What does `sizes` describe?
8. How can one icon be shared by pages in different folders?
9. Why should a favicon design be simple?
10. What can you check if the previous icon continues to appear?

## Summary

- A favicon is a small icon associated with a page and shown in browser interfaces.
- Use a `<link rel="icon">` element inside the document `<head>`.
- Set `href` to the icon file and use a matching `type` value when provided.
- Use `sizes` to identify the dimensions of a specific icon file.
- Relative paths are resolved from each HTML document, while root-relative paths start at the site root.
- A simple, high-contrast icon is easier to recognize at small sizes.
- Keep a descriptive page title and check the file path and browser cache when an icon does not update.

| [Previous: Choose Images for Different Screens](026-choose-images-for-different-screens.md) | [Next: Write Clear Titles for Web Pages](028-write-clear-titles-for-web-pages.md) |
| --- | ---: |

## References

- [Favicon guide](https://developer.mozilla.org/en-US/docs/Glossary/Favicon)
