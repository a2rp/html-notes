| [Previous: Arrange Page Content with Flexbox](055-arrange-page-content-with-flexbox.md) | [Next: Let Pages Adapt to Every Screen](057-let-pages-adapt-to-every-screen.md) |
| --- | ---: |

# 056 - Build Page Grids with CSS Grid

**Main idea:** CSS Grid arranges content in rows and columns. Use it for page regions, galleries, and card collections that need control in two directions.

**Prerequisites:** Chapters 001 to 055

## Turn a container into a grid

Set `display: grid` on a parent. Its direct children become grid items. Without any row or column rules, the browser places them in one column, creating rows as needed.

~~~html
<div class="garden-grid">
    <article>Seed planning</article>
    <article>Soil care</article>
    <article>Watering schedule</article>
</div>
~~~

~~~css
.garden-grid {
    display: grid;
    gap: 1rem;
}
~~~

The `gap` property adds space between rows and columns. It does not add extra space around the outside of the grid.

## Define columns with grid-template-columns

Use `grid-template-columns` to define the columns in an explicit grid.

~~~css
.two-column-grid {
    display: grid;
    grid-template-columns: 12rem 1fr;
    gap: 1rem;
}
~~~

The first column is `12rem` wide. The second uses `1fr`, which takes a share of the remaining available space.

~~~html
<div class="two-column-grid">
    <nav aria-label="Garden topics">Topics and links</nav>
    <main>Articles about growing plants</main>
</div>
~~~

The column tracks are defined by CSS, while the HTML children fill those tracks in source order.

## Share space with the fr unit

The `fr` unit distributes a share of the available space among grid tracks.

~~~css
.uneven-columns {
    display: grid;
    grid-template-columns: 2fr 1fr;
    gap: 1rem;
}
~~~

The first track gets twice the share of the remaining space as the second track. Use `1fr 1fr` for two equally sized flexible columns.

~~~css
.equal-columns {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
}
~~~

An `fr` track shares space after fixed track sizes and gaps have been accounted for. It does not mean a fixed percentage of the entire page.

## Repeat a track pattern

Use `repeat()` when multiple columns use the same size rule.

~~~css
.three-columns {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1rem;
}
~~~

This is a shorter way to write `1fr 1fr 1fr`. You can also repeat fixed or minimum track sizes.

~~~css
.topic-columns {
    display: grid;
    grid-template-columns: repeat(4, 12rem);
    gap: 1rem;
}
~~~

Fixed tracks are easy to understand but may not fit small screens. Flexible tracks are often better when content must adapt.

## Build flexible cards with minmax

`minmax()` gives a track a minimum and maximum size. Combined with `repeat()` and `auto-fit`, it can create as many columns as fit the available width.

~~~html
<section class="plant-cards" aria-label="Featured plants">
    <article class="plant-card">
        <h2>Calendula</h2>
        <p>A bright flower for a sunny garden bed.</p>
    </article>
    <article class="plant-card">
        <h2>Mint</h2>
        <p>A fragrant herb that grows quickly in a pot.</p>
    </article>
    <article class="plant-card">
        <h2>Thyme</h2>
        <p>A low-growing herb for a warm border.</p>
    </article>
</section>
~~~

~~~css
.plant-cards {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 15rem), 1fr));
    gap: 1rem;
}

.plant-card {
    padding: 1rem;
    border: 1px solid #8f9b85;
    border-radius: 0.75rem;
}
~~~

`auto-fit` fits as many columns as possible. `minmax()` gives each one a flexible maximum and a minimum that can shrink to the container width. This keeps the card row from causing horizontal overflow in a narrow parent.

Use `auto-fill` when you want the browser to keep empty tracks for columns that could fit, even when there are not enough items to fill them. Use `auto-fit` when the available tracks should expand to use the row.

## Set row sizes

Use `grid-template-rows` to set explicit row tracks. The `auto` value lets a row size itself to its content.

~~~css
.schedule-grid {
    display: grid;
    grid-template-columns: 8rem 1fr;
    grid-template-rows: auto auto auto;
    gap: 0.75rem;
}
~~~

You can also use flexible row sizes when the container has a defined height.

~~~css
.equal-height-rows {
    display: grid;
    min-height: 20rem;
    grid-template-rows: 1fr 1fr;
    gap: 1rem;
}
~~~

If you place more items than fit the explicitly defined rows, Grid creates implicit rows. `grid-auto-rows` sets a size rule for those automatically created rows.

~~~css
.activity-list {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    grid-auto-rows: minmax(8rem, auto);
    gap: 1rem;
}
~~~

Each implicit row is at least `8rem` high and can grow to fit its content.

## Place items on grid lines

Grid items can span more than one track. Lines are the boundaries around grid tracks, and line numbering starts at one.

~~~html
<section class="garden-board">
    <article class="board-feature">Seasonal garden guide</article>
    <article>Prepare the beds</article>
    <article>Choose seeds</article>
    <article>Plan watering</article>
</section>
~~~

~~~css
.garden-board {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1rem;
}

.board-feature {
    grid-column: 1 / 3;
}
~~~

The featured item starts at column line 1 and ends at line 3, so it spans the first two columns.

The `span` keyword describes a number of tracks to cover:

~~~css
.wide-card {
    grid-column: span 2;
}

.tall-card {
    grid-row: span 2;
}
~~~

Check that a spanning item can fit at small widths. A responsive grid may need a different placement or no spanning rule on a narrow screen.

## Name page regions with grid-template-areas

`grid-template-areas` lets you sketch named regions in CSS. Assign each child to an area with `grid-area`.

~~~html
<div class="community-page">
    <header class="community-header">
        <a href="index.html">Wayside Garden</a>
    </header>
    <nav class="community-nav" aria-label="Main navigation">
        <a href="plants.html">Plants</a>
        <a href="events.html">Events</a>
    </nav>
    <main class="community-main">
        <h1>News from the garden</h1>
        <p>Read the latest growing notes from our volunteers.</p>
    </main>
    <aside class="community-aside">
        <h2>Upcoming event</h2>
        <p>Seed swap on Saturday.</p>
    </aside>
    <footer class="community-footer">Visit the community garden</footer>
</div>
~~~

~~~css
.community-page {
    display: grid;
    grid-template-columns: minmax(0, 2fr) minmax(12rem, 1fr);
    grid-template-areas:
        "header header"
        "nav nav"
        "main aside"
        "footer footer";
    gap: 1rem;
}

.community-header {
    grid-area: header;
}

.community-nav {
    grid-area: nav;
}

.community-main {
    grid-area: main;
}

.community-aside {
    grid-area: aside;
}

.community-footer {
    grid-area: footer;
}
~~~

Each text row in `grid-template-areas` describes one grid row. Repeating a name makes an area extend across multiple tracks. A period (`.`) represents an empty cell.

## Adapt named areas for small screens

Change the area map in a media query to stack the page regions on a narrow screen.

~~~css
@media (max-width: 42rem) {
    .community-page {
        grid-template-columns: minmax(0, 1fr);
        grid-template-areas:
            "header"
            "nav"
            "main"
            "aside"
            "footer";
    }
}
~~~

The HTML content order remains unchanged. The CSS changes the tracks and visual arrangement for the available width.

## Align items inside grid cells

Grid has properties for aligning items inside their cells and for aligning the whole grid within its container.

~~~css
.centered-cells {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    justify-items: center;
    align-items: center;
    gap: 1rem;
}
~~~

`justify-items` aligns content along the inline direction of each cell. `align-items` aligns it along the block direction. `place-items` is a shorthand for both.

~~~css
.centered-cells {
    place-items: center;
}
~~~

To align the grid tracks within a container that has extra space, use `justify-content` and `align-content`. To align one grid item differently from the rest, use `justify-self`, `align-self`, or the `place-self` shorthand.

~~~css
.special-cell {
    place-self: end;
}
~~~

These properties can be easier to see when the grid container has a set or minimum size and the tracks do not already fill it.

## Prevent long content from stretching a track

Long words, wide images, or embedded content can make a grid track wider than expected. Use `minmax(0, 1fr)` for flexible tracks and allow the item to shrink.

~~~css
.article-layout {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 16rem;
    gap: 1rem;
}

.article-layout__main {
    min-width: 0;
}

.article-layout img {
    max-width: 100%;
}
~~~

The zero minimum lets the first track shrink below its content's automatic minimum size. The image rule keeps an image inside its item.

## Combine Grid and Flexbox

Use Grid for a page's rows and columns, then use Flexbox for a small one-direction group inside a region.

~~~html
<div class="story-page">
    <header class="story-page__header">
        <a href="index.html">Garden Stories</a>
        <nav class="story-page__nav" aria-label="Main navigation">
            <a href="stories.html">Stories</a>
            <a href="about.html">About</a>
        </nav>
    </header>
    <main class="story-page__main">Latest garden story</main>
    <aside class="story-page__aside">Related stories</aside>
    <footer class="story-page__footer">Garden Stories</footer>
</div>
~~~

~~~css
.story-page {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 16rem;
    grid-template-areas:
        "header header"
        "main aside"
        "footer footer";
    gap: 1rem;
}

.story-page__header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    grid-area: header;
}

.story-page__main {
    grid-area: main;
}

.story-page__aside {
    grid-area: aside;
}

.story-page__footer {
    grid-area: footer;
}

.story-page__nav {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
}

@media (max-width: 42rem) {
    .story-page {
        grid-template-columns: minmax(0, 1fr);
        grid-template-areas:
            "header"
            "main"
            "aside"
            "footer";
    }
}
~~~

Grid controls the page regions. Flexbox handles the navigation links inside the header.

## Compare Grid with Flexbox

| Layout need | A good starting tool | Reason |
| --- | --- | --- |
| Page with header, navigation, main, aside, and footer | Grid | Regions can be defined across rows and columns |
| Gallery or card collection | Grid | Tracks can line up in both directions |
| Navigation links in one row that can wrap | Flexbox | Items flow along one direction |
| Toolbar with buttons aligned to opposite ends | Flexbox | Main-axis spacing is simple |
| Page grid with a small navigation row inside it | Both | Use Grid outside and Flexbox for the row |

Grid is two-dimensional. Flexbox is one-dimensional. Choose based on the relationship between the items, and combine them when useful.

## Keep visual and source order understandable

Grid placement can visually move an item to another cell, but its HTML source position stays the same. People using keyboards or screen readers often follow the source order.

~~~html
<main class="reading-grid">
    <h1>Plan a garden visit</h1>
    <section>
        <h2>Opening hours</h2>
        <p>Saturday from 9:00 to 12:00.</p>
    </section>
    <aside>
        <h2>Getting here</h2>
        <p>Use the gate beside the north path.</p>
    </aside>
</main>
~~~

~~~css
.reading-grid {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 15rem;
    grid-template-areas:
        "title title"
        "hours location";
    gap: 1rem;
}

.reading-grid h1 {
    grid-area: title;
}

.reading-grid section {
    grid-area: hours;
}

.reading-grid aside {
    grid-area: location;
}
~~~

Keep the HTML in a sensible reading sequence. Do not rely on a visual arrangement that makes the logical order jump around.

## Common mistakes

- Setting `display: grid` on an item instead of the parent whose children should become grid items.
- Defining fixed-width columns that do not fit on smaller screens.
- Expecting `fr` to behave exactly like a percentage of the entire container.
- Forgetting that a grid item can span more than one track and collide with other placement rules.
- Using `auto-fit` or `auto-fill` without a sensible minimum track size.
- Letting a long word or wide image force a flexible track to overflow.
- Using Grid for a simple row of links when Flexbox would be easier.
- Rearranging the visual grid so it no longer follows a useful HTML reading order.
- Expecting grid alignment to be visible when the tracks already fill the container.

## Exercises

1. Turn a list of three articles into a grid with one column.
2. Create two equal columns with `grid-template-columns` and `1fr`.
3. Change the columns to `2fr 1fr` and describe the difference in width.
4. Use `repeat()` to create four equal columns.
5. Add a `gap` between rows and columns.
6. Create a card grid with `repeat(auto-fit, minmax(...))` that adapts without a media query.
7. Use `grid-template-rows` to define two explicit rows.
8. Set `grid-auto-rows` and add enough items to create an implicit row.
9. Make one card span two columns and verify that it fits at narrow widths.
10. Build a page layout with named areas for header, navigation, main, aside, and footer.
11. Change the named area map to stack regions inside a media query.
12. Center items inside their cells with `place-items`.
13. Use `place-self` to align one item differently from its siblings.
14. Add long text and a wide image to a grid item, then prevent the track from overflowing.
15. Combine Grid for the page with Flexbox for a row of links.

## Coding challenges

### Challenge 1 - Responsive plant gallery

Build a page with at least six plant cards. Use Grid tracks that automatically fit the container, keep a readable minimum card width, and do not create horizontal overflow on a phone.

### Challenge 2 - Community garden page

Create semantic header, navigation, main, aside, and footer elements. Arrange them with named grid areas on a wide screen and stack them in a logical order on a narrow screen.

### Challenge 3 - Featured story board

Create a grid with one featured story spanning two columns and at least four smaller stories. Add a responsive rule so the featured item returns to one column on a narrow viewport.

### Challenge 4 - Weekly schedule

Build a schedule using a time column and a flexible activity column. Add explicit rows for the first events and allow additional rows to be created automatically.

### Challenge 5 - Grid and Flexbox together

Build a page with a two-column main layout, a responsive card gallery, and a navigation row. Use Grid where items need row and column alignment and Flexbox where items need one-direction alignment. Explain the choice for each area.

## Quick review

- `display: grid` creates a grid container and makes its direct children grid items.
- `grid-template-columns` and `grid-template-rows` define explicit tracks.
- `fr` shares available space, `repeat()` repeats track definitions, and `minmax()` sets track size limits.
- `gap` adds space between tracks.
- `grid-template-areas` names regions and makes page layouts easier to read.
- `auto-fit` and `minmax()` can create responsive card grids with fewer media queries.
- Use media queries to redraw a page grid when its structure needs to change on small screens.
- Keep the HTML reading order meaningful even when the visual grid changes.
- Use Grid for two-dimensional layouts and Flexbox for one-direction groups.

| [Previous: Arrange Page Content with Flexbox](055-arrange-page-content-with-flexbox.md) | [Next: Let Pages Adapt to Every Screen](057-let-pages-adapt-to-every-screen.md) |
| --- | ---: |

## References

- [CSS Grid layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout)
