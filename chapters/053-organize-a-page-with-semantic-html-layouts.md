| [Previous: Prepare a Clear Document with HTML Head Elements](052-prepare-a-clear-document-with-html-head-elements.md) | [Next: Arrange Content with CSS Floats](054-arrange-content-with-css-floats.md) |
| --- | ---: |

# 053 - Organize a Page with Semantic HTML Layouts

**Main idea:** Use meaningful HTML elements to describe the parts of a page, then use CSS layout tools to arrange those parts for different screens.

**Prerequisites:** Chapters 001 to 052

## Separate page meaning from page layout

HTML describes what the content is. CSS controls how it is arranged and styled. A layout is the arrangement of content areas, such as a header, navigation, main content, sidebar, and footer.

~~~html
<header>
    <h1>Wayside Garden Journal</h1>
</header>

<main>
    <h2>Notes from the garden</h2>
    <p>Recent observations from our shared growing space.</p>
</main>

<footer>
    <p>Wayside Garden Journal</p>
</footer>
~~~

The browser places these blocks in normal document order by default. CSS can change their spacing, alignment, columns, and appearance without changing what the elements mean.

## Choose semantic elements for page regions

Semantic elements describe the purpose of a region. They help readers, browsers, and assistive technology understand how page content is organized.

| Element | Typical purpose |
| --- | --- |
| `<header>` | Introductory content for a page or a section |
| `<nav>` | A group of important navigation links |
| `<main>` | The main content of the page |
| `<section>` | A thematic group of content, usually with a heading |
| `<article>` | Independent content that could stand on its own |
| `<aside>` | Related supporting content, such as a sidebar note |
| `<footer>` | Closing or related information for a page or section |
| `<div>` | A general container when no semantic element fits |

Use an element because it describes the content, not just because its name sounds useful for a visual style.

## Build a simple semantic page

This page has a site header, navigation, main area, a section of stories, a related aside, and a footer.

~~~html
<body>
    <header class="site-header">
        <a href="index.html">Wayside Garden Journal</a>
    </header>

    <nav aria-label="Main navigation">
        <a href="index.html">Home</a>
        <a href="plants.html">Plants</a>
        <a href="visits.html">Visits</a>
    </nav>

    <main>
        <section aria-labelledby="stories-heading">
            <h1 id="stories-heading">Recent garden stories</h1>

            <article>
                <h2>New seeds for the west bed</h2>
                <p>Volunteers planted a row of early greens this morning.</p>
            </article>
        </section>

        <aside aria-labelledby="notice-heading">
            <h2 id="notice-heading">Visitor note</h2>
            <p>Please close the gate when you leave.</p>
        </aside>
    </main>

    <footer>
        <p>Wayside Garden Journal</p>
    </footer>
</body>
~~~

This markup describes the content relationships. CSS can later arrange the section and aside side by side without turning them into unrelated elements.

## Understand header and footer placement

A page can have one site header and footer, and an individual article or section can also have its own header or footer.

~~~html
<article>
    <header>
        <h2>How we saved the seedlings</h2>
        <p>Written by Mina on Saturday</p>
    </header>

    <p>The greenhouse stayed warm through the cold night.</p>

    <footer>
        <p>Filed under: Plant care</p>
    </footer>
</article>
~~~

The article header and footer belong to that article. They are not the same as the page-wide header and footer. These elements do not automatically create a visual header bar or footer bar. CSS handles that appearance.

## Use nav for important navigation

The `<nav>` element groups a major set of navigation links. A page may have more than one navigation region, so a label can help distinguish them.

~~~html
<nav aria-label="Main navigation">
    <a href="index.html">Home</a>
    <a href="garden.html">The garden</a>
    <a href="events.html">Events</a>
</nav>

<nav aria-label="Page contents">
    <a href="#opening-hours">Opening hours</a>
    <a href="#access">Accessibility</a>
</nav>
~~~

Not every group of links needs to be inside `<nav>`. A single related link in a paragraph can stay in that paragraph.

## Group related content with section

Use `<section>` for a thematic group of content. A section usually has a heading that describes its topic.

~~~html
<section>
    <h2>Upcoming work days</h2>
    <p>Our next volunteer session is on the first Saturday of the month.</p>
</section>

<section>
    <h2>What to bring</h2>
    <p>Bring water, gloves, and a sun hat.</p>
</section>
~~~

Do not use `<section>` only to create a box or column. If the group has no distinct topic and no heading, a `<div>` may be a better neutral container.

## Use article for independent content

An `<article>` is a self-contained piece that could make sense on its own, such as a post, news item, review, or event announcement.

~~~html
<article>
    <h2>Compost workshop this weekend</h2>
    <p>Learn how our team turns garden scraps into healthy soil.</p>
    <a href="compost-workshop.html">Read workshop details</a>
</article>
~~~

Several articles can appear inside one section. The article element does not add a card style by itself.

~~~html
<section aria-labelledby="updates-heading">
    <h2 id="updates-heading">Garden updates</h2>

    <article>
        <h3>New path signs</h3>
        <p>Visitors can now find the herb bed more easily.</p>
    </article>

    <article>
        <h3>Seed swap table</h3>
        <p>Bring labeled seeds to trade with a neighbor.</p>
    </article>
</section>
~~~

## Add related information with aside

Use `<aside>` for content that supports the nearby content but is not part of its main flow.

~~~html
<article>
    <h2>Growing basil in a pot</h2>
    <p>Basil grows well in bright light and evenly moist soil.</p>

    <aside>
        <h3>Quick tip</h3>
        <p>Pinch off flower buds to encourage leafy growth.</p>
    </aside>
</article>
~~~

An aside can look like a sidebar on a wide screen, but it can move below the main content on a narrow screen. The element's meaning does not depend on its visual position.

## Make a two-column layout with Flexbox

Flexbox arranges items along one main direction, either a row or a column. It works well for navigation bars, toolbars, and simple layouts with one main axis.

~~~html
<nav class="garden-nav" aria-label="Main navigation">
    <a href="index.html">Home</a>
    <a href="plants.html">Plants</a>
    <a href="visits.html">Visits</a>
</nav>
~~~

~~~css
.garden-nav {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 1rem;
}
~~~

The links sit in a row when space allows and can wrap onto another line when needed. Use `gap` to set space between them.

Flexbox can also place a main region and a related aside in a row:

~~~html
<div class="content-layout">
    <main class="main-content">
        <h1>Garden notes</h1>
        <p>Stories from this week's work.</p>
    </main>
    <aside class="side-note">
        <h2>Next event</h2>
        <p>Saturday planting session</p>
    </aside>
</div>
~~~

~~~css
.content-layout {
    display: flex;
    align-items: flex-start;
    gap: 2rem;
}

.main-content {
    flex: 1;
}

.side-note {
    flex: 0 0 16rem;
}

@media (max-width: 44rem) {
    .content-layout {
        flex-direction: column;
    }

    .side-note {
        flex-basis: auto;
    }
}
~~~

The media query changes the row into a column on a narrow screen. The content remains in a logical reading order in the HTML.

## Make rows and columns with CSS Grid

CSS Grid arranges items in rows and columns. It works well when a layout needs control in two directions.

~~~html
<div class="garden-dashboard">
    <header class="dashboard-header">Wayside Garden</header>
    <nav class="dashboard-nav" aria-label="Garden sections">Garden menu</nav>
    <main class="dashboard-main">Today's garden notes</main>
    <aside class="dashboard-aside">Weather and visitor tips</aside>
    <footer class="dashboard-footer">Visit Wayside Garden</footer>
</div>
~~~

~~~css
.garden-dashboard {
    display: grid;
    grid-template-columns: minmax(0, 2fr) minmax(14rem, 1fr);
    grid-template-areas:
        "header header"
        "nav nav"
        "main aside"
        "footer footer";
    gap: 1rem;
}

.dashboard-header {
    grid-area: header;
}

.dashboard-nav {
    grid-area: nav;
}

.dashboard-main {
    grid-area: main;
}

.dashboard-aside {
    grid-area: aside;
}

.dashboard-footer {
    grid-area: footer;
}
~~~

Grid areas make the visual arrangement explicit. Keep the HTML reading order sensible so people using a keyboard or screen reader can follow the page.

Change the grid to one column on a narrow screen:

~~~css
@media (max-width: 44rem) {
    .garden-dashboard {
        grid-template-columns: 1fr;
        grid-template-areas:
            "header"
            "nav"
            "main"
            "aside"
            "footer";
    }
}
~~~

## Create a responsive card grid

Grid can make a set of cards wrap automatically as the container changes size.

~~~html
<section class="plant-grid" aria-label="Featured plants">
    <article class="plant-card">
        <h2>Mint</h2>
        <p>A fragrant herb that grows quickly.</p>
    </article>
    <article class="plant-card">
        <h2>Calendula</h2>
        <p>A bright flower that welcomes pollinators.</p>
    </article>
    <article class="plant-card">
        <h2>Thyme</h2>
        <p>A small herb for sunny garden edges.</p>
    </article>
</section>
~~~

~~~css
.plant-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(min(100%, 15rem), 1fr));
    gap: 1rem;
}

.plant-card {
    border: 1px solid #9aaa8d;
    border-radius: 0.75rem;
    padding: 1rem;
}
~~~

`auto-fit` creates as many columns as can fit. `minmax()` gives each card a minimum and flexible maximum size. The `min(100%, 15rem)` part keeps a card from overflowing a very narrow container.

## Know when float is useful

The CSS `float` property lets text flow around an element. It is useful for a small image beside a paragraph, but it is usually not the best tool for a full page of columns.

~~~html
<article class="plant-story">
    <img class="story-image" src="images/mint.jpg" alt="Mint leaves growing in a pot">
    <h2>A mint corner</h2>
    <p>Mint spreads quickly, so our volunteers grow it in a container. The leaves are easy to gather for tea.</p>
</article>
~~~

~~~css
.plant-story {
    display: flow-root;
}

.story-image {
    float: left;
    margin: 0 1rem 0.75rem 0;
    max-width: 12rem;
    width: 40%;
}
~~~

The paragraph flows beside the floated image and continues below it when needed. `display: flow-root` makes the article contain its floated image. Prefer Flexbox or Grid for navigation bars and main page columns.

## Compare layout tools

| Tool | A good fit for | Keep in mind |
| --- | --- | --- |
| Normal flow | Simple pages and content stacked in reading order | This is the browser's natural starting layout |
| Flexbox | Items arranged in a row or column, such as navigation | It primarily controls one direction at a time |
| Grid | Page regions and collections of cards in rows and columns | Define columns and rows for the space available |
| Float | Text wrapping around a small image or illustration | It was not designed for full page layout |
| CSS framework | Projects that need a prepared set of reusable layout styles | Learn the underlying HTML and CSS so you can adapt it |

Start with the simplest layout tool that matches the content. You can combine Grid and Flexbox on the same page when each one solves a different layout problem.

## Use details for optional information

`<details>` creates a disclosure that a visitor can open and close. Put its label in a `<summary>` element.

~~~html
<details>
    <summary>What should I bring to a volunteer day?</summary>
    <p>Bring water, gloves, and shoes that can get muddy.</p>
</details>
~~~

The browser provides the basic open and closed behavior. Use this for optional supporting information, not for hiding a required page heading or main instructions.

## Keep the document order meaningful

CSS can make areas appear side by side, but the HTML order still matters. Keyboard users and screen readers often move through the document in its source order.

~~~html
<main>
    <h1>Plan a garden visit</h1>
    <section>
        <h2>Opening hours</h2>
        <p>Open on Saturday from 9:00 to 12:00.</p>
    </section>
    <aside>
        <h2>Getting here</h2>
        <p>The entrance is beside the north gate.</p>
    </aside>
</main>
~~~

If the aside appears to the right on a large screen, it should still make sense after the main content when the screen reader reads the HTML from top to bottom. Avoid visual layouts that make the reading order jump around.

## Common mistakes

- Using `<div>` for every region when a meaningful element describes the content better.
- Choosing `<section>` only because a border or background is needed.
- Using `<aside>` for unrelated content instead of supporting content.
- Adding several page-level `<main>` regions that compete as the primary content.
- Treating `<header>` and `<head>` as the same element.
- Using floats to build an entire multi-column page.
- Setting fixed widths that cause horizontal scrolling on small screens.
- Reordering content visually so it no longer matches the document reading order.
- Expecting semantic elements to create a visual layout without CSS.
- Adding a framework before understanding the structure it is styling.

## Exercises

1. Mark the page title and introductory links with a site header and navigation region.
2. Add one `<main>` element around the primary content of a page.
3. Create two sections with headings that describe their topics.
4. Decide whether a garden update should be an article, a section, or a div, and explain why.
5. Add an aside containing a visitor tip related to the main article.
6. Create a page footer with a short contact or copyright note.
7. Build a navigation row with Flexbox and let it wrap on a narrow screen.
8. Make a content area with a main column and an aside using Flexbox.
9. Create a card collection with CSS Grid and at least three cards.
10. Write a media query that changes a two-column grid into one column.
11. Add a floated image to an article and let a paragraph wrap around it.
12. Explain why float is useful for text wrapping but a poor choice for a full page grid.
13. Build a disclosure with `<details>` and a useful `<summary>` label.
14. Identify a layout where Grid is a better fit than Flexbox and explain why.
15. Review a page where visual order differs from HTML order and correct the structure or layout.

## Coding challenges

### Challenge 1 - Community garden home page

Build a page with a site header, primary navigation, one main region, two content sections, a related aside, and a footer. Give every section a useful heading and keep the source order logical.

### Challenge 2 - Responsive garden journal

Create a journal page with one main story and a related sidebar. Arrange them in two columns with Grid or Flexbox on wide screens, then stack them on narrow screens. Do not use a fixed page width that causes overflow.

### Challenge 3 - Plant card collection

Create at least four plant articles inside a section. Use CSS Grid with flexible columns so the cards adapt to the container. Add a gap and a border or background to each card.

### Challenge 4 - Article with a floated image

Build an article with one image and enough text to wrap beside it. Use `float` for the image and make sure the article container includes the floated content. Keep the image from becoming too wide on large screens.

### Challenge 5 - Layout tool comparison

Create a page with a navigation row, a main and aside layout, and a card collection. Use Flexbox for the navigation, Grid or Flexbox for the main layout, and Grid for the cards. Add a short note explaining why each tool fits its job.

## Quick review

- HTML elements describe regions and content, while CSS arranges them visually.
- Use header, nav, main, section, article, aside, and footer for their actual meanings.
- Use Flexbox for a row or column of items and Grid for rows and columns together.
- Use float when text should wrap around an image, not for a full page layout.
- Use media queries and flexible tracks to adapt layouts to small screens.
- Keep the visual order consistent with the HTML reading order.
- Use details and summary for optional content visitors can open and close.
- A CSS framework can help with prepared styles, but it does not replace understanding layout.

| [Previous: Prepare a Clear Document with HTML Head Elements](052-prepare-a-clear-document-with-html-head-elements.md) | [Next: Arrange Content with CSS Floats](054-arrange-content-with-css-floats.md) |
| --- | ---: |

## References

- [HTML semantic elements](https://developer.mozilla.org/en-US/docs/Glossary/Semantics)
