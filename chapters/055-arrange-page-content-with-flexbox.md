| [Previous: Arrange Content with CSS Floats](054-arrange-content-with-css-floats.md) | [Next: Build Page Grids with CSS Grid](056-build-page-grids-with-css-grid.md) |
| --- | ---: |

# 055 - Arrange Page Content with Flexbox

**Main idea:** Flexbox arranges items in one main direction at a time. Use it to align and space navigation links, buttons, cards, and simple page columns that need to adapt to different screen sizes.

**Prerequisites:** Chapters 001 to 054

## Turn a container into a flex container

Set `display: flex` on a parent. Its direct children become flex items and are arranged in a row by default.

~~~html
<nav class="site-nav" aria-label="Main navigation">
    <a href="index.html">Home</a>
    <a href="plants.html">Plants</a>
    <a href="visits.html">Visit</a>
</nav>
~~~

~~~css
.site-nav {
    display: flex;
    gap: 1rem;
}
~~~

The links sit beside one another with space between them. Flexbox arranges the direct children of `.site-nav`; it does not automatically arrange every nested element inside those children.

## Identify the flex container and flex items

The parent with `display: flex` is the flex container. Its direct children are flex items.

~~~html
<div class="toolbar">
    <strong class="toolbar__title">Garden journal</strong>
    <a href="archive.html">Archive</a>
    <button type="button">Subscribe</button>
</div>
~~~

~~~css
.toolbar {
    display: flex;
    align-items: center;
    gap: 1rem;
}
~~~

Here `.toolbar` is the container. The title, link, and button are its flex items. The children can be aligned or sized as a group.

## Understand the main axis and cross axis

Every flex container has two axes:

| Axis | Meaning |
| --- | --- |
| Main axis | The direction in which the flex items are laid out |
| Cross axis | The direction at a right angle to the main axis |

With the default `flex-direction: row`, the main axis runs across the row and the cross axis runs from top to bottom. With `flex-direction: column`, the main axis runs from top to bottom and the cross axis runs across the container.

Use `justify-content` to distribute items along the main axis. Use `align-items` to align items along the cross axis. Their visual directions change when you change `flex-direction`.

## Choose a flex direction

`flex-direction` sets the main axis direction.

~~~css
.row-layout {
    display: flex;
    flex-direction: row;
}

.column-layout {
    display: flex;
    flex-direction: column;
}
~~~

The common values are `row`, `row-reverse`, `column`, and `column-reverse`. Reverse values can make the visual order disagree with the HTML order, so use them with care. The source order should still make sense when styles are unavailable and when someone navigates by keyboard or assistive technology.

## Align items along the main axis

`justify-content` distributes flex items and any free space along the main axis.

~~~css
.nav-start {
    justify-content: flex-start;
}

.nav-center {
    justify-content: center;
}

.nav-end {
    justify-content: flex-end;
}

.nav-spread {
    justify-content: space-between;
}
~~~

Other useful values include `space-around`, `space-evenly`, and `center`. Try them with a container wider than its items so there is free space to distribute.

~~~html
<div class="action-row">
    <button type="button">Save draft</button>
    <button type="button">Publish</button>
</div>
~~~

~~~css
.action-row {
    display: flex;
    justify-content: flex-end;
    gap: 0.75rem;
}
~~~

The buttons move to the end of the row, with a consistent gap between them.

## Align items along the cross axis

`align-items` aligns every flex item along the cross axis.

~~~css
.toolbar {
    display: flex;
    align-items: center;
    gap: 1rem;
}
~~~

Common values include `stretch`, `flex-start`, `center`, `flex-end`, and `baseline`. The initial value is `stretch`, which can make items fill the container's cross-axis size when their own size does not prevent it.

~~~html
<section class="profile-row">
    <img src="images/garden-lead.jpg" alt="Garden coordinator Maya">
    <div>
        <h2>Maya Patel</h2>
        <p>Volunteer coordinator</p>
    </div>
</section>
~~~

~~~css
.profile-row {
    display: flex;
    align-items: center;
    gap: 1rem;
}

.profile-row img {
    width: 4rem;
    height: 4rem;
    border-radius: 50%;
    object-fit: cover;
}
~~~

Center alignment keeps the image and text together even if the text takes more than one line.

## Center an item in both directions

Use `justify-content` and `align-items` together to center an item in a flex container.

~~~html
<main class="welcome-panel">
    <section>
        <h1>Welcome to the garden</h1>
        <p>Explore growing notes from our community.</p>
        <a href="plants.html">Browse the plants</a>
    </section>
</main>
~~~

~~~css
.welcome-panel {
    display: flex;
    min-height: 24rem;
    justify-content: center;
    align-items: center;
    padding: 2rem;
    text-align: center;
}
~~~

The main axis and cross axis are both centered. The panel needs a height or minimum height for vertical centering to have visible space to work with.

## Add space between flex items

The `gap` property sets space between items without adding space around the outside of the group.

~~~css
.link-list {
    display: flex;
    gap: 0.5rem 1.25rem;
}
~~~

When items wrap, the first `gap` value is the row gap and the second is the column gap. A single value sets the same gap in both directions.

~~~html
<ul class="topic-list">
    <li><a href="soil.html">Soil</a></li>
    <li><a href="seeds.html">Seeds</a></li>
    <li><a href="watering.html">Watering</a></li>
    <li><a href="compost.html">Compost</a></li>
</ul>
~~~

~~~css
.topic-list {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    list-style: none;
    margin: 0;
    padding: 0;
}
~~~

The links can wrap when necessary, and `gap` keeps the spacing predictable.

## Let items wrap onto more lines

Flex items stay on one line by default. Set `flex-wrap: wrap` to let them move onto additional lines when the container becomes too narrow.

~~~html
<section class="tool-list" aria-label="Garden tools">
    <article class="tool-card"><h2>Trowel</h2><p>For small planting holes.</p></article>
    <article class="tool-card"><h2>Pruners</h2><p>For trimming stems.</p></article>
    <article class="tool-card"><h2>Gloves</h2><p>For protecting your hands.</p></article>
</section>
~~~

~~~css
.tool-list {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
}

.tool-card {
    flex: 1 1 14rem;
    padding: 1rem;
    border: 1px solid #9a9a9a;
    border-radius: 0.75rem;
}
~~~

Each card can grow, can shrink, and starts from a preferred base size of `14rem`. As the container narrows, cards move to another line instead of forcing the page to scroll sideways.

The shorthand `flex-flow` combines direction and wrapping:

~~~css
.tool-list {
    display: flex;
    flex-flow: row wrap;
    gap: 1rem;
}
~~~

## Give items flexible sizes

The `flex` shorthand combines `flex-grow`, `flex-shrink`, and `flex-basis`.

| Property | What it controls |
| --- | --- |
| `flex-grow` | Whether an item can take a share of extra space |
| `flex-shrink` | Whether an item can become smaller when space is limited |
| `flex-basis` | The starting size used before extra space is distributed |

~~~html
<div class="split-row">
    <main class="split-row__content">Main notes</main>
    <aside class="split-row__related">Related links</aside>
</div>
~~~

~~~css
.split-row {
    display: flex;
    gap: 1.5rem;
}

.split-row__content {
    flex: 1;
}

.split-row__related {
    flex: 0 0 14rem;
}
~~~

The main region can grow and shrink to use available room. The related region keeps a base width of `14rem` and does not grow or shrink in this example.

For items that should share a row evenly, try `flex: 1` on each item:

~~~css
.equal-item {
    flex: 1;
}
~~~

Add `min-width: 0` when a flex item contains long text that should wrap instead of forcing the item wider than its container.

~~~css
.split-row__content {
    flex: 1;
    min-width: 0;
}
~~~

## Make a simple page layout with Flexbox

Flexbox can arrange a page's main area and a related aside in one direction. Keep the semantic content order logical in the HTML.

~~~html
<div class="journal-page">
    <header class="journal-page__header">
        <a href="index.html">Wayside Garden Journal</a>
        <nav aria-label="Main navigation">
            <a href="plants.html">Plants</a>
            <a href="visits.html">Visits</a>
        </nav>
    </header>

    <main class="journal-page__main">
        <article>
            <h1>Notes from this week</h1>
            <p>Our volunteers prepared the north bed for new seedlings.</p>
        </article>
        <aside>
            <h2>Next work day</h2>
            <p>Saturday morning</p>
        </aside>
    </main>

    <footer class="journal-page__footer">Wayside Garden Journal</footer>
</div>
~~~

~~~css
.journal-page {
    display: flex;
    min-height: 100vh;
    flex-direction: column;
}

.journal-page__header,
.journal-page__main {
    display: flex;
    gap: 1.5rem;
}

.journal-page__header {
    align-items: center;
    justify-content: space-between;
}

.journal-page__main {
    align-items: flex-start;
    flex: 1;
    padding-block: 2rem;
}

.journal-page__main article {
    flex: 1;
    min-width: 0;
}

.journal-page__main aside {
    flex: 0 0 14rem;
}

@media (max-width: 42rem) {
    .journal-page__header,
    .journal-page__main {
        align-items: stretch;
        flex-direction: column;
    }

    .journal-page__main aside {
        flex-basis: auto;
    }
}
~~~

The outer container stacks the header, main region, and footer. The main region arranges its article and aside in a row on a wide screen, then stacks them on a narrow screen.

## Use auto margin to separate one item

An auto margin can use available space to move one flex item away from the others.

~~~html
<nav class="account-nav" aria-label="Account navigation">
    <a href="index.html">Garden Home</a>
    <a href="updates.html">Updates</a>
    <a class="account-nav__sign-in" href="sign-in.html">Sign in</a>
</nav>
~~~

~~~css
.account-nav {
    display: flex;
    align-items: center;
    gap: 1rem;
}

.account-nav__sign-in {
    margin-left: auto;
}
~~~

The auto margin takes up the unused space before the sign-in link and pushes it to the far end of the row.

## Align one item differently

`align-self` changes the cross-axis alignment of one flex item without changing the alignment of its siblings.

~~~css
.event-card {
    display: flex;
    min-height: 12rem;
    flex-direction: column;
}

.event-card a {
    align-self: flex-start;
    margin-top: auto;
}
~~~

Here the link sits at the bottom of the column and aligns to its start edge. The container needs extra height for `margin-top: auto` to create visible space.

## Understand order and accessibility

The `order` property changes the visual order of flex items. It does not change their order in the HTML source.

~~~css
.featured-event {
    order: -1;
}
~~~

Avoid changing the visual order if that makes keyboard navigation or screen reader reading order confusing. Put content in the HTML in the order people should read and use CSS for visual arrangement.

## Compare Flexbox and Grid

| Layout need | A good starting tool | Reason |
| --- | --- | --- |
| Navigation links in a row | Flexbox | Items can align, space, and wrap in one direction |
| A row of action buttons | Flexbox | Main-axis alignment and `gap` are straightforward |
| Cards that wrap as space changes | Flexbox or Grid | Flexbox fits flowing rows; Grid fits consistent rows and columns |
| A full page with named rows and columns | Grid | Both layout directions can be controlled together |
| A main region and a sidebar that stack on small screens | Flexbox or Grid | Either tool can create and adapt the two-region layout |

Flexbox is one-dimensional. When several rows and columns must line up together, Grid may be easier to reason about. It is fine to use Grid for the page and Flexbox inside a toolbar or card.

## Common mistakes

- Setting `display: flex` on a child instead of the parent whose direct children should align.
- Using `justify-content` when you mean to align items on the cross axis.
- Forgetting that the axes change when `flex-direction` changes.
- Expecting wrapped Flexbox rows to line up like a strict grid.
- Using fixed widths that make items overflow a narrow container.
- Forgetting `min-width: 0` when long content prevents a flex item from shrinking.
- Using `order` or reverse directions in a way that makes visual order disagree with reading order.
- Using Flexbox for a two-dimensional layout where Grid would be clearer.

## Exercises

1. Turn a set of three navigation links into a flex row.
2. Add `gap` between the links without adding margin to each link.
3. Use `justify-content` to place a pair of buttons at the end of a row.
4. Vertically center a profile picture beside a name and short description.
5. Change a row layout into a column layout and identify how the main and cross axes changed.
6. Center a message horizontally and vertically inside a panel with a minimum height.
7. Create four topic links that wrap when the screen is narrow.
8. Create three cards with `flex: 1 1 14rem` and observe how they grow, shrink, and wrap.
9. Make a main article flexible and a related aside a fixed starting size.
10. Add `min-width: 0` to a flex item and test it with a long unbroken word.
11. Use an auto margin to push one navigation item to the far edge.
12. Use `align-self` to align one action link at the start of a card.
13. Change a page layout to stack its header and content on a narrow screen.
14. Compare a wrapped card row with a Grid layout and describe when each is useful.
15. Review an example using `order` and make sure its reading order stays understandable.

## Coding challenges

### Challenge 1 - Responsive garden navigation

Build a navigation row with a home link, three section links, and a sign-in link. Use Flexbox, `gap`, and an auto margin to separate sign-in. Let the links wrap or stack on a small screen.

### Challenge 2 - Volunteer profile row

Create a volunteer profile with a portrait, name, role, and contact link. Align the items neatly on wide screens and stack them on narrow screens.

### Challenge 3 - Flexible garden cards

Create at least four cards for garden activities. Let each card start at a readable base width, grow when space is available, and wrap onto another row when the container narrows.

### Challenge 4 - Journal page columns

Create a page with a header, main article, related aside, and footer. Use Flexbox to make the main region fill available space. Stack the article and aside at a small-screen breakpoint.

### Challenge 5 - Choose Flexbox or Grid

Build a page with a navigation bar, a card collection, and a two-column content area. Use Flexbox for the navigation and choose Flexbox or Grid for the other regions. Add a brief note that explains your choices.

## Quick review

- `display: flex` turns a parent into a flex container and arranges its direct children.
- `flex-direction` sets the main axis direction.
- `justify-content` distributes items on the main axis and `align-items` aligns them on the cross axis.
- `gap` adds space between items, and `flex-wrap` allows items to move onto additional lines.
- `flex` controls how an item grows, shrinks, and starts sizing.
- Use media queries to change a row into a column when the available width is small.
- Keep source order meaningful when using visual alignment or the `order` property.
- Use Grid when a layout needs precise control over rows and columns together.

| [Previous: Arrange Content with CSS Floats](054-arrange-content-with-css-floats.md) | [Next: Build Page Grids with CSS Grid](056-build-page-grids-with-css-grid.md) |
| --- | ---: |

## References

- [CSS Flexbox](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Flexbox)
