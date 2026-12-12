| [Previous: Organize a Page with Semantic HTML Layouts](053-organize-a-page-with-semantic-html-layouts.md) | [Next: Arrange Page Content with Flexbox](055-arrange-page-content-with-flexbox.md) |
| --- | ---: |

# 054 - Arrange Content with CSS Floats

**Main idea:** A float moves an element toward the left or right edge of its container so nearby text can flow around it. Floats can also create older multi-column layouts, but Flexbox and Grid are usually easier for modern page structure.

**Prerequisites:** Chapters 001 to 053

## What a float does

The CSS `float` property places an element at the left or right side of its containing block. Text and inline content can then flow around the floated element.

~~~html
<img class="garden-photo" src="images/seedlings.jpg" alt="Young seedlings in a tray">
<p>We started these seedlings indoors while the garden beds were still cold. They will move outside once the weather is steady.</p>
~~~

~~~css
.garden-photo {
    float: left;
    margin: 0 1rem 0.75rem 0;
    width: 12rem;
}
~~~

The image moves to the left edge. The paragraph begins beside it and continues below it when the text becomes longer than the image.

## Float an image to the left

Use `float: left` when you want nearby text to wrap along the right side of an image.

~~~html
<article class="field-note">
    <h1>A morning in the herb garden</h1>
    <img class="field-note__image" src="images/herb-bed.jpg" alt="Rows of herbs in a sunny garden bed">
    <p>The herb bed is quiet early in the morning. We check the soil, remove dry leaves, and pick only what we need.</p>
    <p>Mint grows quickly, so it stays in a pot. Rosemary and thyme share the sunnier edge of the bed.</p>
</article>
~~~

~~~css
.field-note__image {
    float: left;
    margin: 0 1rem 0.75rem 0;
    max-width: 13rem;
    width: 42%;
}
~~~

The right margin creates space between the image and the text. The bottom margin keeps later lines from touching the image.

## Float an image to the right

Change the float direction to place the image on the right. Put the image before the paragraph in the HTML when that order makes sense for reading.

~~~html
<article class="visitor-note">
    <h2>Find the greenhouse</h2>
    <img class="visitor-note__map" src="images/greenhouse-map.png" alt="Map showing the greenhouse beside the north gate">
    <p>Enter through the north gate and follow the stone path. The greenhouse is beside the water barrel.</p>
</article>
~~~

~~~css
.visitor-note__map {
    float: right;
    margin: 0 0 0.75rem 1rem;
    max-width: 10rem;
    width: 35%;
}
~~~

For a right float, the left margin separates the image from the text. Choose the HTML order for a sensible reading sequence instead of relying on the visual float position.

## Understand left, right, and none

The `float` property accepts three common values:

| Value | Result |
| --- | --- |
| `left` | Moves the element toward the left edge and lets inline content flow beside it |
| `right` | Moves the element toward the right edge and lets inline content flow beside it |
| `none` | Keeps the element in normal flow without floating it |

~~~css
.portrait {
    float: left;
}

.quote-image {
    float: right;
}

@media (max-width: 36rem) {
    .portrait,
    .quote-image {
        float: none;
    }
}
~~~

`float: none` is useful when a narrow screen needs the image to take its own line.

## Add space around a floated item

Margins control the space around a floated item. Put the margin on the side where nearby text needs room.

~~~css
.image-on-left {
    float: left;
    margin: 0 1.25rem 1rem 0;
}

.image-on-right {
    float: right;
    margin: 0 0 1rem 1.25rem;
}
~~~

Avoid using a large fixed width that makes an image cover most of the text area. `max-width` can limit the image while `width` lets it shrink with its container.

~~~css
.story-image {
    float: left;
    width: 38%;
    max-width: 14rem;
    height: auto;
    margin: 0 1rem 0.75rem 0;
}
~~~

## Stop later content from wrapping beside a float

Sometimes a heading or a new block should begin below a float rather than sit beside it. The `clear` property moves an element below floats on the chosen side.

~~~html
<img class="tool-photo" src="images/garden-tools.jpg" alt="A small set of hand garden tools">
<p>Keep these tools clean and dry after each use.</p>
<h2 class="next-section">Watering notes</h2>
~~~

~~~css
.tool-photo {
    float: left;
    margin: 0 1rem 1rem 0;
    width: 10rem;
}

.next-section {
    clear: left;
}
~~~

Common `clear` values are:

| Value | Which floated sides it moves below |
| --- | --- |
| `left` | Left floats |
| `right` | Right floats |
| `both` | Both left and right floats |
| `none` | No side is cleared |

Use `clear: both` when the next block must start beneath floats in either direction.

## Contain floats with flow-root

A floated child is taken out of the normal block flow. If a parent contains only floated children, the parent may not grow around them. Its background or border can appear to have no height.

~~~html
<div class="photo-row">
    <img src="images/seed-packets.jpg" alt="Labeled seed packets">
    <img src="images/watering-can.jpg" alt="A metal watering can">
</div>
~~~

~~~css
.photo-row {
    display: flow-root;
    border: 1px solid #777;
    padding: 1rem;
}

.photo-row img {
    float: left;
    margin-right: 1rem;
    width: 8rem;
}
~~~

`display: flow-root` makes the parent contain its floats. It is a clear option when you need a float formatting context without adding a layout-only element.

## Contain floats with a clearfix

Older projects may use a clearfix pseudo-element to make a parent contain floated children.

~~~css
.photo-row::after {
    display: table;
    clear: both;
    content: "";
}
~~~

The generated pseudo-element clears the floats after the children. When maintaining an older page, recognize this pattern. For new work, `display: flow-root` is usually more direct.

## Create a simple two-column float layout

Floats were commonly used to position page columns. Give each column a width and leave room for the gap between them.

~~~html
<main class="garden-columns">
    <section class="garden-columns__main">
        <h1>Garden journal</h1>
        <p>Read updates from the growing beds and volunteer team.</p>
    </section>

    <aside class="garden-columns__aside">
        <h2>Next visit</h2>
        <p>Saturday, 9:00 in the morning.</p>
    </aside>
</main>
~~~

~~~css
.garden-columns {
    display: flow-root;
}

.garden-columns__main {
    float: left;
    width: 68%;
}

.garden-columns__aside {
    float: right;
    width: 28%;
}
~~~

The widths total 96%, leaving space between the columns. If you add padding or borders, use `box-sizing: border-box` so those sizes stay inside the declared widths.

~~~css
*,
*::before,
*::after {
    box-sizing: border-box;
}
~~~

For this kind of page structure, CSS Grid or Flexbox is usually easier to adjust and more predictable. The float example is useful for learning and understanding older layouts.

## Stack float columns on small screens

Two narrow columns can become cramped on a phone. Remove the floats at a breakpoint and let each region use the full available width.

~~~css
.garden-columns {
    display: flow-root;
}

.garden-columns__main {
    float: left;
    width: 68%;
}

.garden-columns__aside {
    float: right;
    width: 28%;
}

@media (max-width: 42rem) {
    .garden-columns__main,
    .garden-columns__aside {
        float: none;
        width: 100%;
    }
}
~~~

Try the page at different widths. A layout should not require horizontal scrolling to read the content.

## Float several navigation links

An older navigation bar may float each list item so the links line up in a row.

~~~html
<nav class="old-nav" aria-label="Garden pages">
    <ul>
        <li><a href="index.html">Home</a></li>
        <li><a href="plants.html">Plants</a></li>
        <li><a href="events.html">Events</a></li>
    </ul>
</nav>
~~~

~~~css
.old-nav ul {
    display: flow-root;
    list-style: none;
    margin: 0;
    padding: 0;
}

.old-nav li {
    float: left;
}

.old-nav a {
    display: block;
    padding: 0.75rem 1rem;
}
~~~

This is a useful pattern to recognize in existing code. For a new navigation row, Flexbox is simpler because it handles spacing, alignment, and wrapping without clearing floated items.

## Compare floats with modern layout tools

| Need | A suitable tool | Why |
| --- | --- | --- |
| Text flowing around a small image | `float` | This is the main content-wrapping behavior of floats |
| Items aligned in one row or column | Flexbox | Spacing, alignment, and wrapping are built into the layout model |
| A page with defined rows and columns | Grid | Both layout directions can be controlled together |
| Understanding an older multi-column page | `float` plus `clear` | These rules explain how many older layouts were assembled |

Do not choose floats only because they can put boxes side by side. First decide whether text should wrap around the element. If the goal is a set of columns, start with Grid or Flexbox.

## Common float problems

- Text touches the image because there is no margin on the text-facing side.
- A following block rises beside the float because it has not been cleared.
- A parent background or border appears too short because its floated children are not contained.
- Column widths and padding add up to more than the container width, causing a column to drop below the other.
- A fixed-width floated image overflows a narrow screen.
- Reading order becomes confusing because the visual float direction was used instead of choosing a sensible HTML order.
- Floats are used for a complete page layout even though Grid or Flexbox would be easier to maintain.

## Exercises

1. Float a small image to the left of two paragraphs and add a useful `alt` description.
2. Change the image to `float: right` and move the margin to the side between the image and text.
3. Use `max-width` and a percentage `width` to keep an image flexible.
4. Add a heading after a floated image and make it start below the image with `clear`.
5. Describe what `clear: left`, `clear: right`, and `clear: both` each do.
6. Add two floated images inside a bordered parent and observe what happens to the parent's height.
7. Make the parent contain its floated images with `display: flow-root`.
8. Replace `flow-root` with a clearfix pseudo-element and compare the two examples.
9. Make a main column and sidebar with floats. Keep the combined widths and gap within the parent.
10. Add `box-sizing: border-box` and explain how it affects the column widths.
11. Write a media query that removes the column floats and stacks the regions on a narrow screen.
12. Create a floated navigation list and then describe how Flexbox would simplify it.
13. Find a case where wrapping text around an image helps the reading experience.
14. Find a case where a floated column would be better represented with Grid or Flexbox.
15. Check that the HTML reading order still makes sense when the floats are removed.

## Coding challenges

### Challenge 1 - Garden story with a floated photo

Create an article with a heading, a photo, and four paragraphs. Float the photo to the left, add comfortable spacing, and make sure the article contains the float.

### Challenge 2 - Visitor tip with a right-side illustration

Create a visitor information article with an illustration floated right. Add a short heading and enough text to flow beside and below it. Make the illustration shrink on narrow screens.

### Challenge 3 - Two-column schedule

Build a main schedule column and a related visit-details aside with floats. Use a parent container that contains both columns. Add a media query so both regions stack on small screens.

### Challenge 4 - Legacy navigation repair

Build a horizontal navigation list using floated list items. Make the parent contain those items, then write a second version using Flexbox. Compare the CSS needed to space and wrap the links.

### Challenge 5 - Float or Grid decision

Build a page with one story image, a set of three content cards, and a sidebar. Use a float only where text should wrap around the story image. Use Grid or Flexbox for the cards and page columns. Add a short explanation of each choice.

## Quick review

- `float: left` and `float: right` move an element to an edge and allow nearby text to flow around it.
- Margins create room between a floated element and the text.
- `clear` moves later content below floats on one or both sides.
- `display: flow-root` lets a parent contain floated children.
- Floats can explain older columns and navigation layouts, but Grid and Flexbox are usually easier for modern page structure.
- Keep flexible widths and stack columns on small screens to avoid horizontal overflow.
- Choose HTML order for a sensible reading sequence, even when CSS changes the visual arrangement.

| [Previous: Organize a Page with Semantic HTML Layouts](053-organize-a-page-with-semantic-html-layouts.md) | [Next: Arrange Page Content with Flexbox](055-arrange-page-content-with-flexbox.md) |
| --- | ---: |

## References

- [CSS float](https://developer.mozilla.org/en-US/docs/Web/CSS/float)
