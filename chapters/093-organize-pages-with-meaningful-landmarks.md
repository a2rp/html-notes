| [Previous: Make Every Control Reachable by Keyboard](092-make-every-control-reachable-by-keyboard.md) | [Next: Skip Repeated Content with Skip Links](094-skip-repeated-content-with-skip-links.md) |
| --- | ---: |

# 093 - Organize Pages with Meaningful Landmarks

**Main idea:** Use semantic HTML regions to show the big parts of a page. Landmarks help assistive technology users jump to the header, navigation, main content, supporting information, and footer.

**Prerequisites:** Chapters 001 to 092

## What a landmark does

A landmark is a named or well-known region of a page that assistive technology can identify. Screen reader users can move between landmarks instead of reading every item from the top. Landmarks also help people understand how a page is organized.

Landmarks work best when they describe the real structure. They do not replace headings, and they do not change the visual layout by themselves. Use semantic elements first, then add a label when two regions of the same kind need to be distinguished.

## Start with the main page regions

These semantic HTML elements create common landmark roles:

| HTML element | Landmark purpose | Common content |
| --- | --- | --- |
| `<header>` at page level | Banner | Site identity, logo, or page-wide tools |
| `<nav>` | Navigation | A group of important navigation links |
| `<main>` | Main | The primary content of the current page |
| `<aside>` | Complementary | Supporting content related to nearby main content |
| `<footer>` at page level | Content information | Shared site details, such as contact or policy links |
| Named `<section>` | Region | A significant part of the page that needs its own landmark |

The role depends on where an element appears. A `<header>` that is part of an article is the article's header, not the page-wide banner. A `<footer>` inside an article belongs to that article, not the page-wide content information region.

## Use one main region for primary content

The `<main>` element identifies the main content of the page. It helps visitors skip repeated page-wide navigation and get to the unique content:

```html
<body>
    <header>
        <a href="index.html">Harbor Learning Room</a>
    </header>

    <nav aria-label="Main navigation">
        <a href="index.html">Home</a>
        <a href="visits.html">Plan a visit</a>
        <a href="guides.html">Coast guides</a>
    </nav>

    <main>
        <h1>Plan a visit</h1>
        <p>Choose a guided walk and prepare for the shoreline.</p>
    </main>

    <footer>
        <p>Harbor Learning Room visitor information</p>
    </footer>
</body>
```

Use a single visible `<main>` region for the main content of a page. Do not put repeated site navigation or unrelated site-wide content inside it.

## Mark page-wide header and footer content

A `<header>` that is a direct page-level area can identify site-wide introductory content, such as a logo, site name, or search form. A page-level `<footer>` can identify common information such as contact details or policy links:

```html
<body>
    <header>
        <a href="index.html">Harbor Learning Room</a>
        <p>Learn about the living shoreline.</p>
    </header>

    <main>
        <h1>Today's shoreline guide</h1>
        <p>Start with the harbor path and tide pool notes.</p>
    </main>

    <footer>
        <address>
            Contact the visitor team at
            <a href="mailto:hello@example.com">hello@example.com</a>.
        </address>
        <p><a href="access.html">Access information</a></p>
    </footer>
</body>
```

The browser and assistive technology infer landmark roles from the semantic elements. You normally do not need to add `role="banner"` to a page-level `<header>` or `role="contentinfo"` to a page-level `<footer>`.

## Add navigation landmarks

Use `<nav>` for a group of important navigation links. A list can organize the links, but the list itself does not replace the navigation landmark:

```html
<nav aria-label="Main navigation">
    <ul>
        <li><a href="index.html">Home</a></li>
        <li><a href="events.html">Events</a></li>
        <li><a href="visit.html">Plan a visit</a></li>
    </ul>
</nav>
```

Do not wrap every isolated link in a `<nav>`. Use it for a significant group of navigation links, not for any link on the page.

## Give repeated landmarks useful names

If a page has more than one navigation area, label each one by purpose:

```html
<nav aria-label="Main navigation">
    <a href="index.html">Home</a>
    <a href="visit.html">Plan a visit</a>
</nav>

<nav aria-label="Related field guides">
    <a href="birds.html">Shore birds</a>
    <a href="tide-pools.html">Tide pools</a>
</nav>
```

The labels distinguish the two navigation regions. Do not repeat the word "navigation" in the label because assistive technology already announces the landmark type. A label such as "Related field guides" is clearer than "Related field guides navigation".

If a page contains only one navigation region, its links may already make its purpose clear. A short label can still help. When repeated landmarks contain identical links for the same purpose, an identical label can be appropriate.

## Use a heading as a section's name

A `<section>` groups a distinct topic. If it is important enough to be a landmark, give it an accessible name that comes from its heading:

```html
<section aria-labelledby="tide-times-title">
    <h2 id="tide-times-title">Today's tide times</h2>
    <p>Low tide is expected at 10:20 am.</p>
</section>

<section aria-labelledby="route-notes-title">
    <h2 id="route-notes-title">Route notes</h2>
    <p>The lower path is steep and can be slippery.</p>
</section>
```

The `aria-labelledby` value must match an existing heading ID. A named section can be exposed as a region landmark. Do not turn every small content group into a landmark. Too many regions make the landmark list harder to scan.

For an ordinary section that is already clear from the heading and its position, a plain `<section>` is often enough:

```html
<section>
    <h2>What to bring</h2>
    <p>Bring water, sun protection, and comfortable shoes.</p>
</section>
```

## Add a complementary region when it helps

Use `<aside>` for supporting content that relates to the main content but is not part of its main flow:

```html
<main>
    <h1>Visit the tide pools</h1>
    <p>Explore the pools at a safe distance from the water.</p>

    <aside aria-labelledby="safety-note-title">
        <h2 id="safety-note-title">Safety note</h2>
        <p>Do not turn your back on the sea near the lower pools.</p>
    </aside>
</main>
```

The aside should be related supporting information, such as a note, tip, or related guide. Do not use `<aside>` just because you want to position something on the side of the screen. CSS controls visual placement.

## Identify a search region

A search area can be labeled as a search landmark. One compatible pattern is a form with `role="search"`:

```html
<form role="search" aria-label="Search the field guides" action="search.html">
    <label for="guide-search">Search field guides</label>
    <input id="guide-search" name="q" type="search">
    <button type="submit">Search</button>
</form>
```

The form label names the input. The landmark label names the purpose of the form region. They answer different questions, so they can be similar but should remain useful. If a page has several search forms, distinguish them by purpose.

## A heading is not the same as a landmark

Headings describe the topic and hierarchy of content. Landmarks describe the larger regions that contain content. A page needs both:

```html
<main>
    <h1>Plan a visit</h1>

    <section aria-labelledby="hours-title">
        <h2 id="hours-title">Opening hours</h2>
        <p>Friday and Saturday, 7:00 pm to 11:00 pm.</p>
    </section>

    <section aria-labelledby="travel-title">
        <h2 id="travel-title">Getting here</h2>
        <p>The observatory is at the end of the hill road.</p>
    </section>
</main>
```

The `<main>` is a landmark. The headings help visitors scan the structure inside it. A heading does not automatically turn every `<div>` around it into a landmark.

## Keep all important content in a meaningful region

Organize the page so visitors can find the content in a landmark. A common page outline has a banner, navigation, main content, optional supporting content, and a footer:

```html
<body>
    <header>
        <a href="index.html">Harbor Learning Room</a>
    </header>

    <nav aria-label="Main navigation">
        <a href="index.html">Home</a>
        <a href="visit.html">Plan a visit</a>
    </nav>

    <main>
        <h1>Coast walk guide</h1>
        <p>Find the route, safety notes, and tide information.</p>

        <aside aria-labelledby="tide-tip-title">
            <h2 id="tide-tip-title">Tide tip</h2>
            <p>Check the tide before walking near the lower rocks.</p>
        </aside>
    </main>

    <footer>
        <a href="access.html">Access information</a>
        <a href="contact.html">Contact</a>
    </footer>
</body>
```

The page-wide header and footer are outside the main content. The aside supports the guide. Each area has a clear meaning from its HTML element.

## Understand nested headers and footers

An article, section, or other content area can have its own header or footer. Those local elements are not the page-wide banner or content information landmark:

```html
<main>
    <article>
        <header>
            <h2>Field note: the northern rocks</h2>
            <p>Recorded on 12 June</p>
        </header>

        <p>Small waves reached the lower ledge after sunset.</p>

        <footer>
            <p>Filed by the evening guide</p>
        </footer>
    </article>
</main>
```

The article header and footer belong to that article. They help organize its content but do not become page-wide banner or content information landmarks.

## Build a complete landmark outline

This example uses a header, two navigation regions, one main region, a named content section, a complementary note, and a footer:

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Plan a Visit - Harbor Learning Room</title>
</head>
<body>
    <header>
        <a href="index.html">Harbor Learning Room</a>
        <p>Learn about the living shoreline.</p>
    </header>

    <nav aria-label="Main navigation">
        <a href="index.html">Home</a>
        <a href="visit.html" aria-current="page">Plan a visit</a>
        <a href="guides.html">Field guides</a>
    </nav>

    <main>
        <h1>Plan a shoreline visit</h1>

        <section aria-labelledby="hours-title">
            <h2 id="hours-title">Opening hours</h2>
            <p>Guided walks begin at 9:30 am and 1:00 pm.</p>
        </section>

        <aside aria-labelledby="access-note-title">
            <h2 id="access-note-title">Path conditions</h2>
            <p>The lower path has steep steps and uneven rocks.</p>
        </aside>
    </main>

    <nav aria-label="Related visitor information">
        <a href="access.html">Access information</a>
        <a href="contact.html">Contact the visitor team</a>
    </nav>

    <footer>
        <p>Harbor Learning Room</p>
        <a href="privacy.html">Privacy information</a>
    </footer>
</body>
</html>
```

The two navigation landmarks have different labels so their purpose is clear. The active page link uses `aria-current="page"`. The named section appears as a region landmark because its heading supplies a name. The page has one primary `<main>` region.

## Common mistakes to avoid

- Using `<div>` for every region when a semantic element fits.
- Using `<nav>` for every single link instead of a significant group of navigation links.
- Adding many named sections that clutter the landmark list.
- Forgetting to label two navigation areas when their purposes differ.
- Repeating the word "navigation" in the `aria-label` for a `<nav>` element.
- Assuming every `<header>` is a banner or every `<footer>` is content information.
- Putting unrelated information in an `<aside>` just to position it visually.
- Using a heading instead of a landmark, or a landmark instead of a heading.
- Adding redundant `role` attributes to semantic HTML.
- Leaving important content outside any meaningful page area.

## Exercises

1. What is a landmark in a web page?
2. How can landmarks help a screen reader user move around a page?
3. Which element identifies the primary content of a page?
4. What page-level content commonly belongs in a `<header>`?
5. What is the purpose of `<nav>`?
6. Should every isolated link be wrapped in a `<nav>`? Explain.
7. What type of content usually belongs in an `<aside>`?
8. When does a `<section>` become a region landmark?
9. Why should a page avoid making every small section a landmark?
10. How can you give two navigation regions different names?
11. Why should a navigation label avoid repeating the word "navigation"?
12. Does a `<header>` inside an `<article>` become the page-wide banner? Explain.
13. Does a `<footer>` inside an `<article>` become the page-wide footer landmark? Explain.
14. What is the difference between a heading and a landmark?
15. Which attribute can mark the current page link in navigation?
16. What is one way to identify a search form as a search region?
17. Should a navigation region's list items be replaced with ARIA roles? Why?
18. Name the common page-wide landmarks in a typical site page.
19. Why should a landmark's label describe its purpose instead of its role?
20. Review a page you know and list its landmarks in the order they appear.

## Coding challenges

### Challenge 1 - Create the page outline

Write a page with a site header, primary navigation, one main region, a supporting aside, and a page footer. Add a meaningful heading inside the main region.

### Challenge 2 - Distinguish two navigation regions

Create a page with a primary navigation area and a related-links navigation area. Give each a distinct, concise label and keep its links in a list.

### Challenge 3 - Name significant sections

Make two named sections. Use a heading ID and `aria-labelledby` for each. Add one plain section that does not need to appear as a separate landmark.

### Challenge 4 - Build a visitor information page

Create a page with opening hours, route details, a search form, supporting access information, and contact links. Use the right landmarks and keep the main heading and section headings in a logical order.

### Challenge 5 - Audit the landmark list

Review one of your pages. Identify any missing, repeated, unlabeled, or unnecessary landmarks. Update the HTML and write down why each region belongs in its chosen element.

## Quick review

- Landmarks identify the broad regions of a page and help assistive technology users navigate.
- Use page-level `<header>`, `<nav>`, `<main>`, `<aside>`, and `<footer>` for their semantic purposes.
- Use one main content region for the page's primary content.
- A `<section>` needs a meaningful accessible name to become a region landmark.
- Give repeated navigation areas distinct labels when they serve different purposes.
- A header or footer inside an article belongs to that article, not the whole page.
- Headings describe content hierarchy; landmarks describe larger page regions.
- Do not add landmarks everywhere or repeat roles that semantic HTML already provides.
- Review the page outline and navigate it with assistive technology when available.

| [Previous: Make Every Control Reachable by Keyboard](092-make-every-control-reachable-by-keyboard.md) | [Next: Skip Repeated Content with Skip Links](094-skip-repeated-content-with-skip-links.md) |
| --- | ---: |

## References

- [ARIA landmark roles](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/landmark_role)
