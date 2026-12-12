| [Previous: Encode Data Safely in URLs](070-encode-data-safely-in-urls.md) | [Next: Describe Pages with Search and Sharing Metadata](072-describe-pages-with-search-and-sharing-metadata.md) |
| --- | ---: |

# 071 - Help HTML Pages Load Efficiently

**Main idea:** A page feels faster when it quickly shows the content people came to see. Use appropriately sized assets, avoid loading offscreen media too early, and let the browser parse HTML without unnecessary blocking work.

**Prerequisites:** Chapters 001 to 070

## What makes a page feel slow?

A browser requests and processes the HTML, stylesheets, scripts, images, fonts, video, and embedded pages needed by a web page. Large files, too many requests, and work that blocks the browser can delay useful content.

Performance work starts by finding the resource or task that causes a real delay. Removing every line break from HTML is rarely as helpful as resizing an oversized image or avoiding an unnecessary video download.

## Start with useful content

Put the page's main text and important content in the HTML. Do not make visitors wait for JavaScript to insert basic information that could already be available in the document.

```html
<main>
    <h1>Community Garden Open Day</h1>
    <p>Visit the garden this Saturday from 10:00 to 16:00.</p>
    <a href="/events/open-day">See event details</a>
</main>
```

The browser can discover this content while it parses the HTML. Keep the initial page focused on what a visitor needs first.

## Use appropriately sized images

Large images often take more time and data to download than small text files. Export an image close to the size it will be displayed, and choose a suitable compressed format.

```html
<img
    src="/images/seedlings.webp"
    alt="Young tomato seedlings growing in trays"
    width="720"
    height="480"
>
```

The `width` and `height` attributes let the browser reserve space before the image arrives. This helps prevent nearby content from jumping when the image is loaded.

Use CSS to let an image shrink on smaller screens while keeping its proportions:

```css
img {
    max-width: 100%;
    height: auto;
}
```

Do not use a huge source image for a tiny thumbnail. Do not make an image file larger than needed and rely on CSS to shrink the display.

## Offer image sizes for different screens

The `srcset` and `sizes` attributes let the browser choose from image files prepared at different widths:

```html
<img
    src="/images/garden-640.jpg"
    srcset="/images/garden-640.jpg 640w, /images/garden-1280.jpg 1280w"
    sizes="(max-width: 700px) 100vw, 700px"
    alt="A path between rows of vegetables"
    width="1280"
    height="853"
>
```

Provide real files that match the widths named in `srcset`. The browser uses the viewport, the `sizes` hint, and the available image candidates to choose an appropriate file.

For simple pages, a single correctly sized image is enough. Add multiple image candidates when they meaningfully reduce downloads on smaller screens.

## Load visible images promptly

Images visible when the page first opens should be available quickly. The browser loads images eagerly by default, so you can leave the `loading` attribute off an important top-of-page image:

```html
<img
    src="/images/open-day-banner.webp"
    alt="Visitors exploring the community garden"
    width="1200"
    height="600"
>
```

Do not set `loading="lazy"` on an image that is immediately visible or is the main image visitors came to see. Lazy loading can delay its request.

## Lazy-load images below the first view

For images farther down a long page, `loading="lazy"` tells the browser it can wait until the visitor is closer to that image:

```html
<section>
    <h2>More garden photos</h2>
    <img
        src="/images/harvest-table.webp"
        alt="A table with freshly harvested vegetables"
        width="800"
        height="533"
        loading="lazy"
    >
</section>
```

Use lazy loading for non-critical, offscreen images. Keep `width` and `height` so the browser can preserve space for them before downloading.

Avoid adding `loading="lazy"` to every image without checking where the images appear. A visitor should not have to wait for an image that is already in the first view.

## Avoid downloading media before it is needed

Video files can be much larger than an image. Use a poster image and ask the browser not to preload video data when playback is not needed immediately:

```html
<video controls preload="none" poster="/images/garden-tour-poster.webp">
    <source src="/media/garden-tour.mp4" type="video/mp4">
    <p>Your browser cannot play this video. Read the <a href="/garden-tour-transcript">transcript</a>.</p>
</video>
```

The `poster` gives visitors an image before they play the video. `preload="none"` is a hint that the browser should not fetch video data in advance. The visitor can start the download by using the controls.

Use `loading="lazy"` for an iframe that is below the first view and not needed immediately:

```html
<iframe
    src="/maps/garden-location"
    title="Map showing the community garden location"
    loading="lazy"
></iframe>
```

Only embed an iframe when its content is useful. Third-party embeds can add their own scripts, styles, images, and network requests.

## Let the browser parse HTML before running scripts

A regular external script without a loading attribute pauses HTML parsing while it downloads and runs:

```html
<script src="/scripts/page-tools.js"></script>
```

For a classic external script that can wait until the HTML has been parsed, use `defer`:

```html
<head>
    <script src="/scripts/page-tools.js" defer></script>
</head>
```

The browser can continue parsing the page while the script downloads. It runs after parsing is complete. Deferred classic scripts run in document order, which is useful when one script depends on another.

Use `async` only for an external script that works independently and does not depend on another script's order:

```html
<script src="/scripts/visitor-counter.js" async></script>
```

An async script runs as soon as it is downloaded, so its execution order is not guaranteed. Do not use `async` for scripts that depend on a library or on another page script having already run.

JavaScript module scripts are deferred by default. Do not add `defer` to a module script expecting it to change its normal timing:

```html
<script type="module" src="/scripts/main.js"></script>
```

## Keep styles and fonts focused

Use stylesheets that the page actually needs. A large stylesheet with rules for unrelated pages can take longer to download and process.

```html
<head>
    <link rel="stylesheet" href="/styles/site.css">
</head>
```

For web fonts, include only the font files and character ranges the design uses. A system font stack can avoid downloading a custom font:

```css
body {
    font-family: system-ui, sans-serif;
}
```

If a custom font is important, format it efficiently and provide a fallback. `font-display: swap` lets fallback text appear while the custom font loads:

```css
@font-face {
    font-family: "Garden Sans";
    src: url("/fonts/garden-sans.woff2") format("woff2");
    font-display: swap;
}
```

## Preload only a clearly important resource

Preloading asks the browser to start fetching a resource early. It can help when a critical resource is discovered late, but unnecessary preloads compete with other page resources.

```html
<head>
    <link rel="preload" as="image" href="/images/open-day-banner.webp">
</head>
```

Only preload a resource that is needed near the beginning of the visit. Do not preload every image or font. First check that the resource is a real bottleneck and that the page uses the same file URL.

## Reduce unnecessary work and requests

Every image, script, stylesheet, font, and embed may require a network request and browser work. Remove files the page does not use, avoid duplicate scripts, and do not add a large third-party widget for a small decorative detail.

```html
<!-- Keep only the scripts this page needs. -->
<script src="/scripts/navigation.js" defer></script>
<script src="/scripts/gallery.js" defer></script>
```

An HTML page does not become meaningfully faster just because every indentation space was removed. Focus first on large assets, unnecessary resources, and work that delays visible content.

## Use caching for repeat visits

Browsers can reuse files they already downloaded when the server allows caching. Caching rules are usually configured by the web server or hosting platform, not by a special HTML tag.

Keep resource URLs stable when their contents have not changed. When a file changes, a site can use a new versioned filename or URL so browsers can fetch the updated resource.

```html
<link rel="stylesheet" href="/styles/site.v2.css">
<script src="/scripts/main.v2.js" defer></script>
```

The version suffix is only an example. The important idea is that caching behavior must match how the site publishes updates.

## Check performance before and after

Use browser developer tools or a performance audit to inspect requests, file sizes, and loading order. Compare the same page before and after a change.

Ask these questions:

- Which files are largest?
- Are important images visible quickly?
- Are below-the-fold images delayed until needed?
- Does a script block HTML parsing?
- Are there embeds or requests the page does not need?
- Did the change improve the page without removing useful content?

Performance can vary with network speed, device capability, cache state, and browser behavior. Test with more than one condition when a change matters.

## Complete example: a lightweight garden page

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Community Garden Open Day</title>
        <link rel="stylesheet" href="/styles/garden.css">
        <script src="/scripts/garden.js" defer></script>
    </head>
    <body>
        <main>
            <h1>Community Garden Open Day</h1>
            <p>Join us this Saturday to explore the garden and meet local growers.</p>

            <img
                src="/images/garden-entry.webp"
                alt="The entrance path to the community garden"
                width="1200"
                height="700"
            >

            <section>
                <h2>More to explore</h2>
                <img
                    src="/images/seedling-table.webp"
                    alt="Seedlings arranged on a greenhouse table"
                    width="800"
                    height="533"
                    loading="lazy"
                >
            </section>

            <video controls preload="none" poster="/images/tour-poster.webp">
                <source src="/media/garden-tour.mp4" type="video/mp4">
                <p><a href="/garden-tour-transcript">Read the garden tour transcript</a>.</p>
            </video>
        </main>
    </body>
</html>
```

The main heading and event details are present in the HTML. The first image is not lazy-loaded because it is important to the initial page. The later image is lazy-loaded and has dimensions. The video does not preload its data before a visitor chooses to play it, and the script is deferred.

## Exercises

1. Explain why resizing an oversized image can improve page loading.
2. Add `width` and `height` attributes to an image and describe how they help the browser.
3. Add `loading="lazy"` to an image that appears far below the first view.
4. Explain why an important image at the top of the page should usually not be lazy-loaded.
5. Write a responsive image example using `srcset` with two image widths.
6. Add a video with controls, a poster image, and `preload="none"`.
7. Add a descriptive `title` and `loading="lazy"` to a below-the-fold iframe.
8. Explain the difference between `async` and `defer` for classic external scripts.
9. Choose whether `async` or `defer` is better for two scripts that must run in order, and explain why.
10. Explain why module scripts are deferred by default.
11. Remove a stylesheet or script from a sample page if the page does not use it.
12. Explain why minifying a tiny HTML file may matter less than reducing a large image.
13. Describe what `font-display: swap` lets a visitor see while a custom font loads.
14. Explain why preloading every image can make performance worse.
15. Use developer tools to find the largest resource on a practice page and suggest one improvement.

## Coding challenges

### Challenge 1 - Fast-loading photo article

Create a photo article with a heading, summary, one important image, and three images farther down the page. Add descriptive alternative text and dimensions to every image. Lazy-load only the images below the first view.

### Challenge 2 - Responsive image choices

Prepare small and large versions of one image. Use `srcset` and `sizes` to let the browser choose an appropriate file for a narrow or wide viewport. Keep the image ratio stable.

### Challenge 3 - Video preview

Create a video section with a poster, controls, `preload="none"`, and a text alternative such as a transcript link. Explain which resource waits until the visitor interacts.

### Challenge 4 - Script loading plan

Create a page that uses two scripts in order and one independent analytics script. Use `defer` for the ordered scripts and `async` for the independent script. Explain why their loading choices differ.

### Challenge 5 - Performance review

Choose a page you have built and inspect its resource list. Identify the largest image, any unnecessary request, and any content-blocking script. Make two improvements and write a short before-and-after note describing what changed.

## Quick review

- Show the most useful content early in the HTML.
- Use image files sized for their display and provide `width` and `height`.
- Keep important first-view images eager and lazy-load non-critical images farther down.
- Use `preload="none"` for video that does not need to download before playback.
- Use `defer` for classic scripts that can wait until HTML parsing is complete.
- Use `async` only for scripts that do not depend on execution order.
- Avoid unnecessary stylesheets, scripts, images, fonts, and third-party embeds.
- Measure the page and address the resource or task that causes the delay.

| [Previous: Encode Data Safely in URLs](070-encode-data-safely-in-urls.md) | [Next: Describe Pages with Search and Sharing Metadata](072-describe-pages-with-search-and-sharing-metadata.md) |
| --- | ---: |

## References

- [Web performance](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Performance)
