| [Previous: Add Useful Interactions with HTML Scripts](050-add-useful-interactions-with-html-scripts.md) | [Next: Prepare a Clear Document with HTML Head Elements](052-prepare-a-clear-document-with-html-head-elements.md) |
| --- | ---: |

# 051 - Point to the Right Files with HTML Paths

**Main idea:** Write a file path that tells the browser where to find a page, image, stylesheet, script, or other file in your website.

**Prerequisites:** Chapters 001 to 050

## What is a file path?

A file path describes where a file is located. HTML uses paths in attributes such as `href` and `src` to connect one file to another.

~~~html
<a href="about.html">About the garden</a>
<img src="images/seedlings.jpg" alt="Seedlings growing in a tray">
<link rel="stylesheet" href="styles/site.css">
<script src="scripts/site.js" defer></script>
~~~

The browser starts at the current page, follows the path, and requests the file at that location. A path can be relative to the current page, start from the website root, or use a full URL.

## Picture a small website folder

Suppose a project has this structure:

~~~text
garden-site/
    index.html
    about.html
    pages/
        visit.html
        guides/
            watering.html
    images/
        seedlings.jpg
        garden-map.png
    styles/
        site.css
    scripts/
        site.js
~~~

The path you need depends on where the current file is. For example, `images/seedlings.jpg` works from `index.html`, because the `images` folder is beside it.

## Use a file in the same folder

If two files are in the same folder, use the file name directly.

~~~text
garden-site/
    index.html
    about.html
~~~

From `index.html`, link to `about.html` like this:

~~~html
<a href="about.html">About the garden</a>
~~~

You can also write `./about.html`. The `.` means the current folder.

~~~html
<a href="./about.html">About the garden</a>
~~~

For ordinary paths in the current folder, leaving out `./` is shorter and means the same thing.

## Enter a folder with a relative path

Write a folder name, then a slash, then the file name to point inside that folder.

~~~html
<img src="images/seedlings.jpg" alt="Seedlings growing in a tray">
<link rel="stylesheet" href="styles/site.css">
<script src="scripts/site.js" defer></script>
~~~

These paths start from `index.html` and enter the matching folder. Use a forward slash `/` between folder and file names.

## Move up with `..`

Two dots, `..`, mean the parent folder. Use `../` to move up one folder before continuing to another file.

~~~text
garden-site/
    index.html
    images/
        garden-map.png
    pages/
        visit.html
~~~

From `pages/visit.html`, first move up to `garden-site`, then enter `images`:

~~~html
<img src="../images/garden-map.png" alt="Map of the community garden">
<a href="../index.html">Return to the home page</a>
~~~

The first `..` moves up from `pages` to `garden-site`. The rest of the path starts there.

## Move up more than one folder

Use one `..` for every folder level you need to leave.

~~~text
garden-site/
    index.html
    images/
        garden-map.png
    pages/
        guides/
            watering.html
~~~

From `pages/guides/watering.html`, use `../../` to reach the project folder:

~~~html
<img src="../../images/garden-map.png" alt="Map of the community garden">
<a href="../index.html">Return to the home page</a>
~~~

Read a path from left to right: go up two folders, enter `images`, then open `garden-map.png`.

## Compare common relative paths

Assume the current page is `garden-site/pages/visit.html`:

| Path | Where it points |
| --- | --- |
| `visit-details.html` | A file in the current `pages` folder |
| `../about.html` | `about.html` in the project folder |
| `../images/map.png` | `map.png` in the project `images` folder |
| `guides/watering.html` | A nested guide page inside the current pages folder |
| `../index.html` | One `index.html` at the project folder level, if the current page were one folder deeper |

Trace each folder step instead of counting slashes by sight. Start at the file that contains the link or `src` value, then follow each folder name and `..` in order.

## Point from a nested page to a sibling page

If two pages are in the same folder, they can link to one another by file name.

~~~text
garden-site/
    pages/
        visit.html
        volunteer.html
~~~

From `visit.html` to `volunteer.html`:

~~~html
<a href="volunteer.html">Volunteer with us</a>
~~~

To link from `visit.html` back to `index.html`, move up to the project folder:

~~~html
<a href="../index.html">Garden home</a>
~~~

## Use a root-relative path

A path beginning with `/` starts from the root of the website.

~~~html
<img src="/images/seedlings.jpg" alt="Seedlings growing in a tray">
<a href="/about.html">About the garden</a>
~~~

This can be convenient when pages live in many different folders, because the path does not depend on the current page's folder. On a website hosted inside a project subfolder, a root-relative path still starts from the domain root. That can point outside the project, so test root-relative paths in the same kind of hosting setup where the site will run.

## Use a full URL for another website

A full URL includes a scheme such as `https://` and a domain name.

~~~html
<a href="https://example.com/garden-guide">Open the online garden guide</a>
~~~

Use a full URL when the destination is hosted on another website. Prefer secure `https://` URLs when the destination supports them. A URL to another website is different from a relative path to a file in your own project.

## Add paths to common HTML elements

The same path ideas apply to many elements.

~~~html
<!-- Link to another page in the current folder -->
<a href="about.html">About</a>

<!-- Load an image from a folder beside this page -->
<img src="images/seedlings.jpg" alt="Seedlings growing in a tray">

<!-- Load a stylesheet from a folder beside this page -->
<link rel="stylesheet" href="styles/site.css">

<!-- Load an external JavaScript file from a folder beside this page -->
<script src="scripts/site.js" defer></script>

<!-- Load a local page inside an iframe -->
<iframe src="pages/visit.html" title="Garden visitor information"></iframe>
~~~

For these HTML attributes, relative paths are resolved from the URL of the current HTML document.

## Remember that CSS paths start from the stylesheet

A URL inside a CSS file is resolved from the CSS file's location, not from the HTML page that loaded it.

~~~text
garden-site/
    index.html
    images/
        leaf-pattern.png
    styles/
        site.css
~~~

If `site.css` contains a background image rule, go up from the `styles` folder before entering `images`:

~~~css
.page-header {
    background-image: url("../images/leaf-pattern.png");
}
~~~

The stylesheet is in `styles`, so `../` returns to the project folder. Then `images/leaf-pattern.png` reaches the image.

## Use slashes and exact file names

Use forward slashes in website paths, even if you use Windows on your computer.

~~~html
<!-- Correct website path -->
<img src="images/garden-map.png" alt="Garden map">

<!-- Avoid a local Windows path -->
<img src="D:\garden-site\images\garden-map.png" alt="Garden map">
~~~

The second example points to a location on one computer. It will not work for visitors or on most web servers. Website paths use `/`, not Windows backslashes.

Match every folder, file name, and file extension exactly. A path that works on a computer with case-insensitive file names can fail on a case-sensitive server.

~~~html
<!-- These are different names on a case-sensitive server -->
<img src="images/Garden-Map.png" alt="Garden map">
<img src="images/garden-map.png" alt="Garden map">
~~~

Choose a consistent style such as lowercase names with hyphens, and use it throughout the project.

## Organize files so paths are easier to read

Put related files in clearly named folders. A predictable structure makes it easier to understand and correct paths.

~~~text
community-garden/
    index.html
    pages/
        about.html
        visit.html
    assets/
        images/
            garden-map.png
            seedlings.jpg
    css/
        main.css
    js/
        main.js
~~~

From `index.html`, example paths include:

~~~html
<a href="pages/about.html">About</a>
<img src="assets/images/garden-map.png" alt="Map of the garden">
<link rel="stylesheet" href="css/main.css">
<script src="js/main.js" defer></script>
~~~

From `pages/about.html`, the path to the same map is different because the page is in a different folder:

~~~html
<img src="../assets/images/garden-map.png" alt="Map of the garden">
~~~

The target file has not moved. The starting location changed, so the relative path changed too.

## Debug a path that does not work

When an image, stylesheet, script, or page fails to load, check each part of its path:

1. Start from the file that contains the path.
2. Confirm the current file's folder.
3. Follow each folder name and `..` one step at a time.
4. Check spelling, capitalization, and the file extension.
5. Use forward slashes and remove local computer paths.
6. Open the browser's developer tools and check the failed network request.

For example, if `pages/about.html` needs `assets/logo.png`, this will look in the wrong place:

~~~html
<img src="assets/logo.png" alt="Garden logo">
~~~

The path starts from `pages`, so the corrected path moves up first:

~~~html
<img src="../assets/logo.png" alt="Garden logo">
~~~

## Common mistakes

- Counting `../` from the project root instead of from the current page.
- Forgetting to move up from a nested page before entering a sibling folder.
- Using a Windows disk path in an HTML attribute.
- Using backslashes instead of forward slashes.
- Misspelling a folder or file extension.
- Using different letter capitalization from the real file name.
- Assuming `/images/map.png` starts from the current folder.
- Forgetting that a root-relative path can behave differently on a hosted subpath.
- Writing a CSS `url()` path relative to the HTML file instead of the CSS file.
- Trying to link to a file that is not present in the project.

## Exercises

1. Write a link from `index.html` to `about.html` in the same folder.
2. Link from `index.html` to `images/garden-map.png`.
3. From `pages/visit.html`, write a path to `index.html` in the project folder.
4. From `pages/guides/watering.html`, write a path to `images/seeds.png` in the project folder.
5. Explain what `.` and `..` mean in a relative path.
6. Write a root-relative path to `/images/map.png` and explain where it starts.
7. Write a full URL to an external guide page using `https://`.
8. Add paths to a stylesheet and a JavaScript file stored in separate folders.
9. A CSS file is in `styles/main.css` and a background is in `images/pattern.png`. Write the CSS `url()` value.
10. Correct the Windows path `C:\garden\images\map.png` for a web page where the image folder is next to the HTML file.
11. Find the spelling and capitalization errors in a path to `assets/Garden-Map.png`.
12. Explain why the same relative path can work on one page and fail on another page in a different folder.
13. Choose between a relative path, root-relative path, and full URL for three example destinations.
14. Describe one way to investigate an image that is missing in the browser.

## Coding challenges

### Challenge 1 - Connect a simple site

Create `index.html` and `about.html` in the same folder. Link between them in both directions. Add a working stylesheet link from each page to a shared `styles/site.css` file.

### Challenge 2 - Build an organized asset tree

Make folders for pages, images, styles, and scripts. Add an image and link it from the home page. Add one nested page and link from it back to the image and home page using relative paths.

### Challenge 3 - Repair the broken garden page

Start with a page inside `pages/`. Add one image from `assets/images/`, a stylesheet from `css/`, and a script from `js/`. Write each path relative to the nested page and verify each file loads.

### Challenge 4 - Make a path decision guide

Create a short HTML page with examples that show when to use a same-folder path, a path into a child folder, a path using `../`, a root-relative path, and a full URL. Add a sentence to each example explaining its starting point.

### Challenge 5 - Fix paths in a shared stylesheet

Create a stylesheet in a nested `styles/` folder and place an image in a sibling `images/` folder. Use `url()` to display that image as a background. Explain why its path begins with `../`.

## Quick review

- A relative path starts from the file that contains the path.
- A file in the same folder can be named directly.
- Use folder names to move into a child folder and `../` to move up one level.
- A root-relative path starts from the website root.
- A full URL points to a file hosted at a specific web address.
- Use forward slashes and match the exact spelling and capitalization of file names.
- Paths in CSS `url()` values start from the CSS file.
- Organizing files clearly makes paths easier to follow and repair.

| [Previous: Add Useful Interactions with HTML Scripts](050-add-useful-interactions-with-html-scripts.md) | [Next: Prepare a Clear Document with HTML Head Elements](052-prepare-a-clear-document-with-html-head-elements.md) |
| --- | ---: |

## References

- [HTML links and URLs](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Creating_links)
