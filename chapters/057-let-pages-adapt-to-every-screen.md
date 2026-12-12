| [Previous: Build Page Grids with CSS Grid](056-build-page-grids-with-css-grid.md) | [Next: Build the Afterlight Observatory Homepage](058-build-the-afterlight-observatory-homepage.md) |
| --- | ---: |

# 057 - Let Pages Adapt to Every Screen

**Main idea:** A responsive page adjusts its content to the available space. Use a correct viewport setting, flexible layouts and media, and media queries when the content needs a different arrangement.

**Prerequisites:** Chapters 001 to 056

## What responsive design means

A responsive page remains useful across different viewport widths. Text should be readable, images should fit, and content should not require sideways scrolling on a phone.

Responsive design is not one special CSS property. It comes from combining flexible measurements, adaptable layout tools, and changes for screens where the content needs them.

## Set the viewport in the document head

Add a viewport meta element inside the `<head>` of each page. It tells a mobile browser to use the device's actual layout width instead of pretending the page is a wide desktop page.

~~~html
<!doctype html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Wayside Garden Journal</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <h1>Wayside Garden Journal</h1>
</body>
</html>
~~~

`width=device-width` matches the layout viewport to the device width. `initial-scale=1` starts at the page's normal zoom level. Do not disable zoom with a restrictive maximum scale because visitors may need to enlarge text.

## Let the page fit the viewport

Avoid giving the whole page a fixed width that is wider than a phone. A centered container can have a maximum width while still shrinking to fit smaller screens.

~~~css
* {
    box-sizing: border-box;
}

.page-content {
    width: min(100% - 2rem, 72rem);
    margin-inline: auto;
}
~~~

The page keeps a one-rem gutter on each side until it reaches the maximum width. `box-sizing: border-box` includes padding and borders in declared sizes, which makes sizing easier to reason about.

~~~css
.text-column {
    width: min(100%, 42rem);
    margin-inline: auto;
    padding-inline: 1rem;
}
~~~

Limiting a reading column keeps long lines from stretching across a very wide screen.

## Use flexible measurements

Percentages, `rem`, `min()`, `max()`, and `clamp()` can size content relative to its container or the reader's text settings.

~~~css
.page-layout {
    display: grid;
    grid-template-columns: minmax(0, 2fr) minmax(14rem, 1fr);
    gap: 1.5rem;
}
~~~

The grid gives the main region more flexible space than the side region. The `minmax(0, ...)` track can shrink without being forced wider by long content.

~~~css
.card-list {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 16rem), 1fr));
    gap: 1rem;
}
~~~

This grid creates as many columns as fit, then gives each card a flexible share of the row. The minimum track can shrink to fit a narrow container.

## Make images fit their containers

An image with a fixed width can spill out of a small column. A general image rule allows it to shrink while preserving its proportions.

~~~css
img {
    display: block;
    max-width: 100%;
    height: auto;
}
~~~

`max-width: 100%` stops the image from becoming wider than its container. `height: auto` keeps the image's aspect ratio.

Use a class when only some images should follow the rule:

~~~html
<figure class="article-image">
    <img src="images/seedlings.jpg" alt="Young seedlings growing in a tray">
    <figcaption>Seedlings are ready for the sunny window.</figcaption>
</figure>
~~~

~~~css
.article-image {
    max-width: 34rem;
    margin: 1.5rem auto;
}

.article-image img {
    display: block;
    width: 100%;
    height: auto;
}
~~~

The figure can shrink with its parent and stops growing at its maximum width.

## Choose a different crop with picture

The `<picture>` element can provide different image crops for different conditions. Put one or more `<source>` elements before the fallback `<img>`.

~~~html
<picture>
    <source
        media="(max-width: 40rem)"
        srcset="images/garden-narrow.jpg">
    <source
        media="(min-width: 40.01rem)"
        srcset="images/garden-wide.jpg">
    <img
        src="images/garden-wide.jpg"
        alt="A path through the community garden">
</picture>
~~~

The browser uses a matching source when possible and falls back to the `<img>` element. Keep the alternative text on the `<img>` so it describes the image for assistive technology.

Use `<picture>` when a different crop or format is useful. For ordinary scaling of the same image, the flexible image rule is often enough.

## Offer image sizes with srcset

The `srcset` and `sizes` attributes can offer images with different pixel widths. The browser can choose a source that fits the rendered size and screen density.

~~~html
<img
    src="images/seedling-640.jpg"
    srcset="images/seedling-320.jpg 320w,
            images/seedling-640.jpg 640w,
            images/seedling-960.jpg 960w"
    sizes="(max-width: 40rem) 100vw, 40rem"
    alt="A row of young seedlings">
~~~

The width descriptors tell the browser the pixel width of each file. The `sizes` value estimates how wide the image will appear in the layout. Make sure the described widths match the actual image files.

## Let text stay readable

Viewport units such as `vw` change with the width of the viewport. They can be useful for fluid text, but text sized only with `vw` may become too small on a phone or too large on a wide screen.

~~~css
.page-title {
    font-size: clamp(2rem, 5vw, 4rem);
}
~~~

`clamp()` has a minimum, a flexible preferred size, and a maximum. This title grows with the viewport but stays within readable limits.

~~~css
.article-copy {
    font-size: 1rem;
    line-height: 1.7;
}
~~~

Use relative text units such as `rem` for body copy so the page respects a visitor's text-size preferences.

## Use a media query when content needs a change

A media query applies CSS only when a condition is true. A common condition tests the viewport width.

~~~css
.article-layout {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 16rem;
    gap: 1.5rem;
}

@media (max-width: 48rem) {
    .article-layout {
        grid-template-columns: minmax(0, 1fr);
    }
}
~~~

On a wide viewport, the article and related links sit in separate columns. At or below `48rem`, they stack in one column.

The number in a media query is a breakpoint. Choose it when the content or layout stops fitting well, not just because a particular device has a common width.

## Start with the small layout

In a mobile-first style, write the simple narrow layout first, then add columns when more space is available.

~~~css
.event-layout {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    gap: 1rem;
}

@media (min-width: 48rem) {
    .event-layout {
        grid-template-columns: minmax(0, 2fr) minmax(14rem, 1fr);
        gap: 2rem;
    }
}
~~~

The base rule works on small screens. The media query adds a second column when the viewport is wide enough.

## Use Flexbox for rows that can wrap

Navigation links and action buttons often need a row on wide screens and room to wrap when space is limited.

~~~html
<nav class="garden-nav" aria-label="Main navigation">
    <a href="index.html">Home</a>
    <a href="plants.html">Plants</a>
    <a href="events.html">Events</a>
    <a href="visit.html">Plan a visit</a>
</nav>
~~~

~~~css
.garden-nav {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem 1rem;
}

.garden-nav a {
    padding: 0.5rem;
}
~~~

Flexbox wraps links onto another line when needed. It is usually more comfortable than shrinking each link until its label becomes difficult to read.

## Build a responsive page layout

Use semantic HTML for the page areas, then change the grid tracks at a breakpoint.

~~~html
<div class="journal">
    <header class="journal__header">
        <a href="index.html">Wayside Garden Journal</a>
        <nav aria-label="Main navigation">
            <a href="stories.html">Stories</a>
            <a href="events.html">Events</a>
        </nav>
    </header>

    <main class="journal__main">
        <h1>Notes from the garden</h1>
        <p>Read seasonal growing notes from our volunteers.</p>
    </main>

    <aside class="journal__aside">
        <h2>Coming up</h2>
        <p>Join us for a seed swap this weekend.</p>
    </aside>

    <footer class="journal__footer">Wayside Garden Journal</footer>
</div>
~~~

~~~css
.journal {
    display: grid;
    grid-template-columns: minmax(0, 1fr);
    grid-template-areas:
        "header"
        "main"
        "aside"
        "footer";
    gap: 1rem;
}

.journal__header {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    grid-area: header;
}

.journal__main {
    grid-area: main;
}

.journal__aside {
    grid-area: aside;
}

.journal__footer {
    grid-area: footer;
}

@media (min-width: 50rem) {
    .journal {
        grid-template-columns: minmax(0, 2fr) minmax(14rem, 1fr);
        grid-template-areas:
            "header header"
            "main aside"
            "footer footer";
        gap: 1.5rem;
    }
}
~~~

The default layout stacks all regions. At a wider size, Grid places the main content and aside in two columns. Flexbox lets the header links wrap independently.

## Keep tables and wide content usable

Some content, such as a data table, may need more width than a small screen provides. Keep the rest of the page flexible and allow that one region to scroll when needed.

~~~html
<div class="table-scroll" role="region" aria-label="Monthly garden schedule" tabindex="0">
    <table>
        <thead>
            <tr><th>Month</th><th>Planting</th><th>Harvest</th></tr>
        </thead>
        <tbody>
            <tr><td>April</td><td>Peas</td><td>Spinach</td></tr>
            <tr><td>May</td><td>Beans</td><td>Lettuce</td></tr>
        </tbody>
    </table>
</div>
~~~

~~~css
.table-scroll {
    max-width: 100%;
    overflow-x: auto;
}

.table-scroll table {
    min-width: 32rem;
    border-collapse: collapse;
}
~~~

The table can scroll inside its own region rather than widening the entire document. The focusable labeled region makes that scrolling area easier to reach and identify with a keyboard.

## Avoid common responsive layout problems

- A fixed page width causes horizontal scrolling on narrow screens.
- An image without a maximum width can spill out of its column.
- Text sized only with viewport units can become too small or too large.
- Hiding important links or content on small screens makes the page harder to use.
- A breakpoint chosen for a device instead of the content may leave awkward intermediate widths.
- A layout changed visually may no longer match its HTML reading order.
- A table can widen the whole page unless it has a planned narrow-screen behavior.
- A media query cannot fix an element whose content has an unbreakable width unless that element can shrink, wrap, or scroll.

## Test at more than one width

Check the page at a narrow width, a medium width, and a wide width. Also test with browser zoom and larger text settings. Look for:

- Text that is too small or clipped.
- Images that overflow or lose their subject in a crop.
- Navigation that collides or becomes hard to tap.
- Cards that become too narrow to read.
- Horizontal scrolling on the whole page.
- Content that appears in a confusing keyboard or reading order.

Resize the browser gradually around each breakpoint. A design should remain usable between common phone, tablet, and desktop widths too.

## Exercises

1. Add the viewport meta element to a document head.
2. Create a centered content wrapper that shrinks to fit a phone and stops growing on a wide screen.
3. Make all article images scale down without losing their aspect ratio.
4. Create a page title with `clamp()` and body text sized with `rem`.
5. Build a two-column layout that stacks below a content-based breakpoint.
6. Rewrite a desktop-first layout as a mobile-first layout.
7. Create a navigation row that wraps instead of overflowing.
8. Add a `picture` element with a narrow image crop and a fallback image.
9. Add several image widths with `srcset` and describe what `sizes` tells the browser.
10. Keep a wide table inside a scrollable region without adding page-wide overflow.
11. Resize a page gradually and note the width at which the layout first feels cramped.
12. Test a layout with browser zoom and explain what changed.
13. Find and fix an element that has an unbreakable width on a small screen.
14. Check that a responsive visual arrangement follows a sensible HTML reading order.
15. Explain why important content should not simply be hidden on a phone.

## Coding challenges

### Challenge 1 - Responsive garden journal

Build a page with a header, navigation, article, related aside, and footer. Stack the regions on a small screen and use two columns for the article and aside when there is enough room.

### Challenge 2 - Adaptive plant gallery

Create six plant cards with a Grid layout that changes the number of columns automatically. Keep card text readable and make sure no card causes horizontal page scrolling.

### Challenge 3 - Responsive image story

Create an image story with a flexible image, a useful `alt` description, and a `<picture>` element that uses a different crop at a narrow viewport. Keep the image from growing beyond its content column.

### Challenge 4 - Community events page

Build an events page with a responsive title, wrapping navigation, event cards, and a schedule table. Use a narrow-screen rule for the cards and a scrollable wrapper for the table.

### Challenge 5 - Responsive review pass

Take a page you have already built and test it at narrow, medium, and wide widths. Fix fixed-width overflow, text sizing, image sizing, and any confusing visual order. Write down the changes you made and why.

## Quick review

- Responsive pages adjust to available space instead of requiring one fixed screen size.
- The viewport meta element helps mobile browsers use the device width correctly.
- Flexible wrappers, Grid, and Flexbox help content adapt without fixed page widths.
- `max-width: 100%` and `height: auto` keep images inside their containers.
- `<picture>` can select a different image crop, while `srcset` can offer image files at different widths.
- Use `clamp()` for bounded fluid text and relative units for comfortable reading.
- Media queries should respond when the content needs a different layout.
- Test in between breakpoints, with zoom, and with keyboard navigation.

| [Previous: Build Page Grids with CSS Grid](056-build-page-grids-with-css-grid.md) | [Next: Build the Afterlight Observatory Homepage](058-build-the-afterlight-observatory-homepage.md) |
| --- | ---: |

## References

- [Responsive design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)
