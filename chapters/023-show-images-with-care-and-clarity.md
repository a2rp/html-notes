| [Previous: Jump to the Right Place with Page Bookmarks](022-jump-to-the-right-place-with-page-bookmarks.md) | [Next: Make Parts of an Image Clickable](024-make-parts-of-an-image-clickable.md) |
| --- | ---: |

# 023 - Show Images with Care and Clarity

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 022

**Core idea:** Use the `<img>` element to place an image in a page, `src` to point to its file, and `alt` to provide a useful text alternative. Give images sensible dimensions and choose files that fit the page's purpose.

## What you will learn

- Add an image with the `<img>` element.
- Point `src` to an image in the same folder, a subfolder, or a full web address.
- Write useful alternative text with `alt`.
- Give an image dimensions and make it fit smaller screens.
- Use a figure, a caption, an animated image, or an image link.
- Recognize common image file formats and avoid broken or oversized images.

## Add an image with `<img>`

The `<img>` element tells the browser to display an image file in the page:

~~~html
<img src="images/river-path.jpg" alt="A wooden path beside a quiet river">
~~~

The `src` attribute gives the path to the image. The `alt` attribute gives text that can stand in for the image. The element has no closing tag because it cannot contain text or child elements.

The browser loads the image file separately from the HTML file. The path must match the file's real location and spelling.

## Point `src` to the right file

The value of `src` is a path. A relative path is worked out from the location of the HTML file that contains the image.

If the HTML file and image are in the same folder:

~~~text
field-notes/
|-- index.html
|-- river-path.jpg
~~~

Write:

~~~html
<img src="river-path.jpg" alt="A narrow path beside the river">
~~~

If the image is in a subfolder:

~~~text
field-notes/
|-- index.html
|-- images/
    |-- river-path.jpg
~~~

Write:

~~~html
<img src="images/river-path.jpg" alt="A narrow path beside the river">
~~~

If the HTML file is inside a folder and the image is one folder above it, use `..` to move up:

~~~html
<img src="../images/river-path.jpg" alt="A narrow path beside the river">
~~~

A site-root path begins at the website's root folder:

~~~html
<img src="/images/river-path.jpg" alt="A narrow path beside the river">
~~~

Use a root path only when the site is served from the expected root. A project hosted inside a subpath may need a different path.

## Write useful alternative text

Alternative text helps when an image cannot be loaded and gives screen reader users a text description. Describe the information the image adds to the page:

~~~html
<img
    src="images/red-kite.jpg"
    alt="A red kite gliding above the open marsh"
>
~~~

Keep the description focused. You usually do not need to start with "image of" because assistive technology can identify the element as an image.

The right description depends on the image's purpose. The same photograph can need different alternative text in different pages:

~~~html
<!-- In a bird guide, identify the animal. -->
<img src="images/red-kite.jpg" alt="Red kite with forked tail and rust-colored wings">

<!-- In a trip report, describe the moment. -->
<img src="images/red-kite.jpg" alt="A red kite circles above the marsh at sunset">
~~~

### Mark a decorative image as decorative

If an image adds no information and nearby text already communicates its purpose, use an empty `alt` value:

~~~html
<img src="images/leaf-divider.png" alt="">
~~~

The empty value tells assistive technology it can skip this decoration. Do not leave the `alt` attribute out. A missing attribute and an empty attribute do not mean the same thing.

### Alternative text is not a caption

Alternative text is an image's text replacement. A caption is visible to everyone and can add context, credit, or a date. Use a caption when the page needs one, not as a substitute for `alt`.

~~~html
<figure>
    <img
        src="images/stone-bridge.jpg"
        alt="A low stone bridge crossing a narrow stream"
    >
    <figcaption>The old bridge on the east garden path.</figcaption>
</figure>
~~~

`figure` groups the image and its caption. `figcaption` supplies the visible caption.

## Give an image dimensions

The `width` and `height` attributes describe the image's display dimensions in CSS pixels. Use the image's natural proportions so it does not look stretched:

~~~html
<img
    src="images/garden-gate.jpg"
    alt="The green entrance gate to Northstar Garden"
    width="1200"
    height="800"
>
~~~

Providing dimensions lets the browser reserve space while the image loads. This reduces unexpected page movement. The numbers should match the image's aspect ratio, even if CSS later displays it at a smaller size.

Avoid setting unrelated width and height values that distort the image. For example, if an image is twice as wide as it is tall, choose dimensions with that same 2-to-1 proportion.

## Make images fit different screens

CSS can shrink an image so it does not overflow its container:

~~~html
<style>
    .page-image {
        display: block;
        max-width: 100%;
        height: auto;
    }
</style>

<img
    class="page-image"
    src="images/garden-gate.jpg"
    alt="The green entrance gate to Northstar Garden"
    width="1200"
    height="800"
>
~~~

`max-width: 100%` lets the image shrink to fit its container. `height: auto` keeps its proportions. The HTML dimensions still provide the browser with the image's original proportions before CSS is applied.

If a page needs a small thumbnail, a display width can be set in CSS:

~~~css
.trail-thumbnail {
    width: 12rem;
    height: auto;
}
~~~

Choose a file that is not much larger than needed. CSS can shrink a large image on screen, but the browser may still need to download the large file.

## Choose a format that fits the image

Different file types work well for different kinds of images:

| Format | Common use | Useful detail |
| --- | --- | --- |
| JPEG or JPG | Photographs | Often stores photographs in a compact file. |
| PNG | Graphics, screenshots, and transparent artwork | Keeps sharp edges and can include transparency. |
| GIF | Small animations or simple graphics | Can contain animation and a limited range of colors. |
| SVG | Logos, icons, and other vector artwork | Describes shapes and can stay sharp at different sizes. |
| WebP | Photographs and web graphics | Supports compressed images and transparency. |

Use a format supported by the tools and browsers for your project. Use original or properly licensed files and keep them in your project when you need dependable paths. A remote image can move, become unavailable, or require permission to use.

## Display an animated image

An animated GIF uses the same `<img>` element as a still image:

~~~html
<img
    src="images/windmill-turning.gif"
    alt="The windmill blades turning slowly"
    width="320"
    height="240"
>
~~~

The animation is part of the image file. HTML does not need a special animation element. Choose motion carefully, especially when it repeats or distracts from nearby content.

## Make an image a link

Place the image inside an anchor when activating the image should navigate somewhere:

~~~html
<a href="walks/fern-loop.html">
    <img
        src="images/fern-loop-preview.jpg"
        alt="Open the Fern Loop trail guide"
        width="640"
        height="400"
    >
</a>
~~~

When an image is the only content in a link, its alternative text should explain the link's destination or action. If visible link text already explains the destination, the image can be decorative:

~~~html
<a href="walks/fern-loop.html">
    <img src="images/fern-loop-preview.jpg" alt="">
    Read the Fern Loop trail guide
</a>
~~~

## Let text wrap beside an image

CSS `float` can place an image on one side while nearby text wraps around it:

~~~html
<style>
    .story-image {
        float: right;
        width: 10rem;
        height: auto;
        margin: 0 0 1rem 1rem;
    }
</style>

<article>
    <h2>The first garden path</h2>
    <img
        class="story-image"
        src="images/first-path.jpg"
        alt="A curved path leading between garden beds"
        width="640"
        height="480"
    >
    <p>The path starts beside the old greenhouse and bends toward the pond.</p>
</article>
~~~

Float is useful when text should flow around an image. For general page layout, use layout tools such as Flexbox or Grid in a CSS chapter instead.

## Tell an image problem from an HTML problem

If an image does not appear, check these details:

1. Confirm the file is inside the project and the browser can access it.
2. Compare the `src` path with the HTML file's location.
3. Check the file name, extension, and letter case.
4. Confirm the file format matches the actual file.
5. Open the image path directly in the browser to see whether it loads.
6. Keep useful `alt` text so the purpose is still clear if the file fails.

An `alt` value does not repair a broken path. It gives a text alternative when the image cannot be displayed.

## Exercises

### Exercise 1 - Add a basic image

Write an image element for `images/mountain-lake.jpg`. Give it alternative text that describes a mountain lake at sunrise.

### Exercise 2 - Find the path

`index.html` and an `images` folder are next to each other. The image is named `camp.jpg` inside `images`. Write the `src` value.

### Exercise 3 - Move up one folder

The current page is `pages/route.html`. The image is at `images/bridge.jpg` beside the `pages` folder. Write the relative `src` value.

### Exercise 4 - Improve the alternative text

Replace `alt="photo"` with useful alternative text for an image that shows a yellow canoe tied beside a wooden dock.

### Exercise 5 - Mark decoration

Write an image element for a decorative blue divider named `images/blue-divider.png`. The divider adds no information.

### Exercise 6 - Repair a missing attribute

Explain why this image is incomplete, then add the missing attribute:

~~~html
<img src="images/fox.jpg">
~~~

### Exercise 7 - Add dimensions

An image is 900 pixels wide and 600 pixels tall. Add HTML width and height attributes to an image of a garden pond.

### Exercise 8 - Preserve proportions

An image is 1600 pixels wide and 900 pixels tall. Which pair preserves its proportions: `width="800" height="450"` or `width="800" height="600"`? Explain why.

### Exercise 9 - Make an image responsive

Write a CSS rule for `.article-image` that lets it shrink within its container and keeps its height proportional.

### Exercise 10 - Add a caption

Use `figure` and `figcaption` to show `images/old-oak.jpg`, describe the oak tree in its `alt` value, and add a visible caption saying it stands beside the north gate.

### Exercise 11 - Link an image

Make `images/waterfall-preview.jpg` a link to `waterfall.html`. Write alternative text that makes the destination clear.

### Exercise 12 - Choose an image format

Choose a likely format for each item and explain your choice: a photograph, an icon with transparency, a simple repeating animation, and a scalable logo.

### Exercise 13 - Find the broken path

The HTML file is `journal/index.html`. The image is `journal/assets/fern.png`. Correct this image element:

~~~html
<img src="fern.png" alt="A fern beside the path">
~~~

### Exercise 14 - Wrap text around an image

Write a CSS rule that floats `.profile-image` to the left and adds space between the image and the text.

### Exercise 15 - Choose meaningful or empty alternative text

Choose a useful `alt` value or an empty `alt` value for each case, and explain the decision:

1. A chart image is the only place where a page gives tomorrow's temperature.
2. A small flourish beside a heading repeats the heading's meaning.
3. A photo links to a page with a full gallery of that location.

## Coding challenge - Build the Lantern Coast Image Journal

Create an original page for a fictional travel journal called **Lantern Coast**. Use images to help visitors understand the places in the story, and make sure the page still communicates when an image cannot load.

Include:

- A page title and a short introduction to the coast.
- At least four images with paths that match your folder structure.
- Useful alternative text for informative images.
- An empty `alt` value for any purely decorative image.
- Width and height attributes that match each image's proportions.
- Responsive CSS that prevents images from overflowing the page.
- A `figure` with a visible caption.
- One image wrapped in a link to a local detail page.
- One short article where text wraps beside a floated image.
- A note in your own words about which file format you chose for each image.

You can organize the files like this:

~~~text
lantern-coast/
|-- index.html
|-- coast-walk.html
|-- styles.css
|-- images/
    |-- lighthouse.jpg
    |-- tide-pools.jpg
    |-- coast-map.png
~~~

Use image files that you are allowed to use. Check every image path in the browser, then review the page at a narrow screen width. If an image is unavailable, confirm that its alternative text still makes the page understandable.

## Quick self-check

1. What does the `src` attribute tell the browser?
2. Why does an image need useful alternative text?
3. How is `alt=""` different from leaving the `alt` attribute out?
4. From which file is a relative image path resolved?
5. Why should width and height keep the image's original proportions?
6. How can CSS keep an image inside a narrow container?
7. When is a figure caption useful?
8. What should alternative text say when an image is the only content of a link?
9. What does CSS `float` do to nearby text?
10. What should you check when an image does not load?

## Summary

- Use `<img>` with a working `src` path to display an image.
- Write useful `alt` text for informative images and an empty value for decoration.
- Use `figure` and `figcaption` when an image needs a visible caption.
- Set width and height values that preserve the image's proportions.
- Use responsive CSS so images can shrink within their containers.
- Choose an image format that suits the content and keep dependable image files with the project.
- An image inside an anchor can act as a link. Its alternative text should make the destination clear when needed.
- Check paths, filenames, and formats when an image fails to load.

| [Previous: Jump to the Right Place with Page Bookmarks](022-jump-to-the-right-place-with-page-bookmarks.md) | [Next: Make Parts of an Image Clickable](024-make-parts-of-an-image-clickable.md) |
| --- | ---: |

## References

- [Image element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/img)
