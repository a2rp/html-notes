| [Previous: Present Code and Computer Input Clearly](059-present-code-and-computer-input-clearly.md) | [Next: Build a Thoughtful Blog with Semantic HTML](061-build-a-thoughtful-blog-with-semantic-html.md) |
| --- | ---: |

# 060 - Give Page Content Clear Meaning with Semantic HTML

**Main idea:** Semantic HTML uses elements whose names describe the role of their content. A clear structure helps browsers, assistive technology, search tools, and other developers understand how a page is organized.

**Prerequisites:** Chapters 001 to 059

## What semantic HTML means

An element is semantic when its name communicates what its content is for. For example, `<nav>` identifies a group of important navigation links, while `<main>` identifies the page's primary content.

Compare a generic structure with a meaningful one:

```html
<div class="top-area">...</div>
<div class="links">...</div>
<div class="content">...</div>
<div class="bottom-area">...</div>
```

```html
<header>...</header>
<nav>...</nav>
<main>...</main>
<footer>...</footer>
```

Both examples can be styled to look identical. The second gives each region a clear role without relying on class names. Semantic elements do not automatically create a design or add every interaction a page may need. Their main purpose is to describe structure and meaning.

## Build a page from meaningful regions

Many pages have a header, navigation, main content, and footer. Put the primary content in `<main>`. Use `<header>` and `<footer>` for introductory and closing content, and use `<nav>` for a major group of navigation links.

```html
<body>
    <header>
        <h1>Field Notes</h1>
        <p>Small observations from the coast.</p>
    </header>

    <nav aria-label="Main navigation">
        <ul>
            <li><a href="index.html">Home</a></li>
            <li><a href="journal.html">Journal</a></li>
            <li><a href="about.html">About</a></li>
        </ul>
    </nav>

    <main>
        <h2>Latest entry</h2>
        <p>The morning tide left a line of shells along the sand.</p>
    </main>

    <footer>
        <p>Field Notes, 2026</p>
    </footer>
</body>
```

The `<head>` element is different from `<header>`. `<head>` contains document information such as the title and stylesheet links. `<header>` is visible page or section content.

## Use `<header>` and `<footer>` for a page or a section

`<header>` introduces a page or a section. It often contains a heading, a logo, a short introduction, or navigation. `<footer>` closes a page or a section and often contains authorship, related links, or other closing information.

These elements are not limited to the top and bottom of the entire page. An article can have its own header and footer:

```html
<article>
    <header>
        <h2>Why the garden attracts bees</h2>
        <p>Written by Mira on <time datetime="2026-04-18">April 18, 2026</time></p>
    </header>

    <p>Native flowers provide food throughout the warmer months.</p>

    <footer>
        <p>Filed under: Community garden</p>
    </footer>
</article>
```

## Put primary content in `<main>`

`<main>` contains the central content that is unique to the current page. A site logo and repeated navigation usually belong outside it. A document should normally have one visible `<main>` element.

```html
<a href="#main-content">Skip to main content</a>

<header>
    <h1>Northstar Museum</h1>
</header>

<nav aria-label="Main navigation">
    <a href="exhibits.html">Exhibits</a>
    <a href="visit.html">Plan a visit</a>
</nav>

<main id="main-content">
    <h2>Exhibit: Maps of the night sky</h2>
    <p>Explore how astronomers recorded the stars across centuries.</p>
</main>
```

The skip link lets a keyboard user move past repeated content. Its `href` points to the `id` on the main region.

## Group important navigation with `<nav>`

Use `<nav>` for a major set of links that helps people move around a site or a page. A page may have more than one navigation region. Give each one a different accessible name when that helps distinguish them.

```html
<nav aria-label="Main navigation">
    <a href="index.html">Home</a>
    <a href="trails.html">Trails</a>
    <a href="safety.html">Safety</a>
</nav>

<footer>
    <nav aria-label="Legal links">
        <a href="privacy.html">Privacy</a>
        <a href="terms.html">Terms</a>
    </nav>
</footer>
```

Not every group of links needs `<nav>`. A few links inside a sentence or a small list of related resources can remain ordinary content.

## Choose between `<article>`, `<section>`, and `<div>`

These elements group content in different ways:

| Element | Choose it when | A useful question |
| --- | --- | --- |
| `<article>` | The content could make sense on its own or be shared independently | Could this item stand by itself in a feed or collection? |
| `<section>` | The content forms a named topic within a larger page | Does this group have one main subject and a heading? |
| `<div>` | You need a generic container for styling or layout | Is there no more specific meaning for this wrapper? |

An article can contain sections, and a section can contain articles when their meaning calls for it. Choose based on the content, not on which element is easiest to style.

```html
<main>
    <section>
        <h2>Community stories</h2>

        <article>
            <h3>A new reading room opens</h3>
            <p>Neighbors turned an empty shop into a shared library.</p>
        </article>

        <article>
            <h3>Saturday's repair workshop</h3>
            <p>Volunteers helped visitors fix lamps and small radios.</p>
        </article>
    </section>
</main>
```

Use a `<section>` when its contents form a topic that can be introduced by a heading. If you only need a wrapper to apply CSS, use `<div>` instead of giving the content a meaning it does not have.

## Add related supporting content with `<aside>`

`<aside>` holds content related to the surrounding content but not part of its main flow. It can be a glossary note, a related reading list, or a fact connected to an article. A visual sidebar is not automatically an aside; decide by meaning.

```html
<article>
    <h2>How the city measures rainfall</h2>
    <p>Observers record the water collected in a standard gauge each morning.</p>

    <aside>
        <h3>Rainfall units</h3>
        <p>One millimetre of rain is one litre of water over each square metre.</p>
    </aside>
</article>
```

## Describe illustrations with `<figure>` and `<figcaption>`

Use `<figure>` to group content such as an image, diagram, chart, or code example with an optional caption. `<figcaption>` provides that caption. The figure should be understandable as a unit, even if it is moved away from its nearby paragraph.

```html
<figure>
    <img src="river-levels.png" alt="A line chart showing the river rising after three days of rain">
    <figcaption>River level recorded during the spring storm.</figcaption>
</figure>
```

A figure can contain text or code as well as images:

```html
<figure>
    <pre><code>water plants
check the soil
record new leaves</code></pre>
    <figcaption>A three-step routine for the classroom herb garden.</figcaption>
</figure>
```

## Mark dates and times with `<time>`

The visible text inside `<time>` is for people. The optional `datetime` value gives software a consistent value to read. Use a machine-readable value for dates and times when you provide one.

```html
<p>The workshop is on <time datetime="2026-09-12">September 12, 2026</time>.</p>
<p>Doors open at <time datetime="18:30">6:30 p.m.</time>.</p>
<p>The garden has been open for <time datetime="P3Y">three years</time>.</p>
```

The visible date can be formatted for readers while `datetime` keeps the underlying value clear. Do not add `datetime` values that do not match the displayed information.

## Emphasize contextually relevant text with `<mark>`

`<mark>` indicates text that is especially relevant in the current context, such as a matching search term. It is not a replacement for `<strong>` or `<em>`, and it should not be selected only because its default color looks useful.

```html
<p>Search result for "harbor": The <mark>harbor</mark> is quiet before sunrise.</p>
```

Use `<strong>` for importance and `<em>` for stress or emphasis. Use CSS when you only want a visual highlight and the text has no special contextual meaning.

## Create a disclosure with `<details>` and `<summary>`

`<details>` creates a built-in disclosure that a reader can open and close. Its first child should be `<summary>`, which names the control. The remaining content is shown when the disclosure is open. This simple interaction does not require JavaScript.

```html
<details>
    <summary>What should I bring to the workshop?</summary>
    <p>Bring the item you want to repair and any parts you already have.</p>
</details>
```

The `open` attribute makes the disclosure start open:

```html
<details open>
    <summary>Today's opening hours</summary>
    <p>The workshop is open from 10 a.m. to 4 p.m.</p>
</details>
```

Use the visible summary to describe the content that will appear. Do not hide essential instructions inside a disclosure without making it clear where to find them.

## Use `<address>` for contact information

`<address>` identifies contact information for the nearest article or for the whole page. It can contain a person's or organization's contact details. It is not a general-purpose element for every physical address.

```html
<address>
    Questions about this article? Contact <a href="mailto:editor@example.test">the editor</a>.
</address>
```

## A complete semantic page

This example combines the elements in a small page. Read the content roles first, then imagine styling the regions with CSS.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Harbor Journal</title>
    </head>
    <body>
        <header>
            <h1>Harbor Journal</h1>
            <p>Stories from the edge of the water.</p>
        </header>

        <nav aria-label="Main navigation">
            <a href="#latest">Latest story</a>
            <a href="#field-guide">Field guide</a>
        </nav>

        <main>
            <section id="latest">
                <h2>Latest story</h2>
                <article>
                    <header>
                        <h3>The lighthouse keeper's garden</h3>
                        <p>Published <time datetime="2026-05-02">May 2, 2026</time></p>
                    </header>

                    <p>Wind-shaped herbs grow behind the old stone wall.</p>

                    <figure>
                        <img src="lighthouse-garden.jpg" alt="A small garden beside a white lighthouse">
                        <figcaption>The garden sheltered from the strongest sea wind.</figcaption>
                    </figure>

                    <aside>
                        <h4>Field note</h4>
                        <p>Sea kale grows naturally along parts of this coast.</p>
                    </aside>
                </article>
            </section>

            <section id="field-guide">
                <h2>Field guide</h2>
                <details>
                    <summary>How can I identify sea kale?</summary>
                    <p>Look for thick blue-green leaves and clusters of pale flowers.</p>
                </details>
            </section>
        </main>

        <footer>
            <address>Send notes to <a href="mailto:hello@example.test">Harbor Journal</a>.</address>
            <p>Copyright 2026 Harbor Journal</p>
        </footer>
    </body>
</html>
```

## Common mistakes to avoid

- Using `<div>` for every region when an element already describes the content's role.
- Choosing `<section>` only to get a CSS wrapper. Use `<div>` when the group has no topic of its own.
- Creating a `<section>` without a heading or a clear subject.
- Using `<article>` for any card-shaped box, even when its content cannot stand independently.
- Putting repeated site navigation or a logo inside `<main>` when it is not the page's primary content.
- Wrapping every set of links in `<nav>`, including small groups that are ordinary content.
- Choosing `<aside>` because a block happens to appear at the side of the screen.
- Confusing document `<head>` metadata with the visible `<header>` region.
- Expecting semantic elements to add visual styling or application behavior automatically.
- Using `<mark>` only to get a colored background, or `<address>` for any street address.

## Exercises

1. In your own words, explain what makes an HTML element semantic.
2. List four benefits of describing page regions with meaningful elements.
3. Identify which parts of a page belong in `<head>` and which may belong in `<header>`.
4. Explain the purpose of `<main>` and why a page normally has one visible main region.
5. Decide whether a set of links to the site's main pages should be inside `<nav>` and explain why.
6. For a page of independently shareable news stories, choose between `<article>`, `<section>`, and `<div>` for the page group and for each story.
7. Give an example of related information that belongs in an `<aside>`.
8. Write a `<figure>` containing an image and a useful `<figcaption>`.
9. Add a visible date and a matching `datetime` value to a `<time>` element.
10. Describe one situation where `<mark>` is useful and one where it is not.
11. Write a `<details>` element with a clear `<summary>` and a short answer.
12. Explain whose contact information an `<address>` element describes.
13. Find a page you know and sketch its header, navigation, main content, and footer using semantic element names.
14. Review the complete page example and explain the role of each semantic element it uses.
15. Replace the unnecessary semantic element in this snippet with a generic container, and explain your choice:

```html
<section class="layout-row">
    <span>Left column</span>
    <span>Right column</span>
</section>
```

## Coding challenges

### Challenge 1 - Community notice page

Create a page for a neighborhood event. Include a page header, a main navigation region, one main region, a section with a heading, and a footer. Use headings in a sensible order.

### Challenge 2 - Independent story cards

Create a page with a section titled "Local stories" and at least three article elements. Each article should have its own heading, short text, and publication date using `<time datetime="...">`.

### Challenge 3 - Illustrated field guide

Create a field guide entry with an article, a figure containing an image and caption, and an aside with a related identification tip. Write useful alternative text for the image.

### Challenge 4 - Accessible help page

Create a help page with a skip link to `<main>`, a main navigation region with an accessible name, and three questions implemented with `<details>` and `<summary>`.

### Challenge 5 - Semantic structure review

Take a page you have already made. Replace generic wrappers only where a semantic element accurately describes the content. Keep generic containers where they are only needed for styling. Add a short comment in your own notes explaining each choice.

## Quick review

- Semantic elements describe the role of their content.
- Use `<header>`, `<nav>`, `<main>`, and `<footer>` to identify major page regions.
- Use `<article>` for self-contained content and `<section>` for a themed group with a heading.
- Use `<div>` when a generic wrapper is all that is needed.
- Use `<aside>` for related supporting content.
- Pair `<figure>` with an optional `<figcaption>` for grouped illustrations or examples.
- Use `<time datetime="...">` to pair a readable date or time with a machine-readable value.
- Use `<mark>` for contextually relevant text, and `<details>` with `<summary>` for a native disclosure.
- Semantic HTML describes meaning; CSS controls appearance.

| [Previous: Present Code and Computer Input Clearly](059-present-code-and-computer-input-clearly.md) | [Next: Build a Thoughtful Blog with Semantic HTML](061-build-a-thoughtful-blog-with-semantic-html.md) |
| --- | ---: |

## References

- [HTML semantic elements](https://developer.mozilla.org/en-US/docs/Glossary/Semantics)
