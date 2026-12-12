| [Previous: Name Unique Page Destinations with HTML IDs](045-name-unique-page-destinations-with-html-ids.md) | [Next: Set Shared Behavior with HTML Global Attributes](047-set-shared-behavior-with-html-global-attributes.md) |
| --- | ---: |

# 046 - Build a City Nature Walks Landing Page

**Course section:** HTML project

**Prerequisites:** Chapters 001 to 045

**Core idea:** Combine a clear hero, reusable cards, category tags, in-page links, classes, and an external stylesheet to introduce a small city nature-walk club.

## Project brief

Build a landing page for **Wayside Atlas**, a fictional walking club that helps people notice nature in overlooked city places. The page has a confident editorial look with oversized serif lettering, bright chartreuse, cobalt blue, warm paper, and a custom CSS illustration.

The finished page will include:

- A compact brand header with links to page sections.
- A hero section with a clear invitation and one primary link.
- Three walk cards with reusable classes and category tags.
- A short introduction to the walking club.
- An original decorative illustration made only with CSS.
- A separate stylesheet, responsive layout, and visible keyboard focus.

The project uses two local files. It has no external font, image, script, package, or network dependency.

## Choose the visual direction

Wayside Atlas treats city nature like a field guide. The page uses a warm paper background, deep green-black text, sharp cobalt links, chartreuse highlights, and a rust-colored accent. Large serif headings contrast with compact uppercase labels.

| Role | Color | Use |
| --- | --- | --- |
| Field paper | `#f4f1e7` | Main background |
| Night green | `#172b25` | Text and illustration |
| Cobalt | `#465bdd` | Links and small details |
| New-leaf chartreuse | `#d7ed69` | Illustration and highlights |
| Clay | `#d86b4c` | Accent shapes and tags |
| Soft stone | `#e4e4d9` | Card borders and surfaces |

## Create the project files

Create a folder named `wayside-atlas` with an HTML file and a CSS file:

~~~text
wayside-atlas/
|-- index.html
|-- styles.css
~~~

The HTML file contains the page structure. The stylesheet contains the appearance and responsive layout.

## Connect the stylesheet

Place a `<link>` element inside `<head>`. The `href` value is relative to `index.html`:

~~~html
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Wayside Atlas - City Nature Walks</title>
    <link rel="stylesheet" href="styles.css">
</head>
~~~

Keep the spelling of `styles.css` the same in the folder name and the `href` value.

## Add the header and hero

The header links use fragment identifiers to jump to sections below. The hero has one main heading and a link that leads to the available walks:

~~~html
<header class="site-header">
    <a class="brand" href="#top">Wayside Atlas</a>
    <nav aria-label="Main navigation">
        <a href="#walks">Walks</a>
        <a href="#about">About</a>
    </nav>
</header>

<main id="top">
    <section class="hero" aria-labelledby="hero-title">
        <div class="hero-copy">
            <p class="eyebrow">A walking club for the curious</p>
            <h1 id="hero-title">Find the wild side of the city.</h1>
            <p>Small walks, sharp eyes, and fresh air close to home.</p>
            <a class="primary-link" href="#walks">Choose a walk</a>
        </div>
    </section>
</main>
~~~

The visible heading belongs to the page's main content. The other labels are shorter supporting text.

## Build reusable walk cards

Each walk is an `<article>` with its own heading, details, and link. The shared `walk-card` class gives all cards a common base style. Extra classes change each card's accent and tag color:

~~~html
<article class="walk-card walk-card-plant">
    <p class="walk-tag">Plants / 90 minutes</p>
    <h3>Follow the rain gardens</h3>
    <p>Trace small planted basins that hold water after a storm.</p>
    <a href="#about">Why we walk</a>
</article>
~~~

Create two more cards with different content and their own modifier classes. Keep the same structure so the set feels connected.

## Give category tags a shared style

The tag uses one class for its common shape and a second class for its color:

~~~html
<p class="walk-tag tag-green">Plants / 90 minutes</p>
<p class="walk-tag tag-blue">Birds / 60 minutes</p>
<p class="walk-tag tag-orange">After dark / 75 minutes</p>
~~~

~~~css
.walk-tag {
    display: inline-block;
    padding: 0.4rem 0.65rem;
    border-radius: 999px;
}

.tag-green {
    background-color: #d7ed69;
}

.tag-blue {
    background-color: #dce0ff;
}

.tag-orange {
    background-color: #f4d4c8;
}
~~~

Each tag reuses the shared shape and gets a separate color class. Multiple classes are separated by spaces in the HTML attribute.

## Make the hero illustration with CSS

The hero artwork is decorative, so it does not need to be announced by a screen reader. CSS draws its background, sun, and route shape:

~~~html
<div class="hero-art" aria-hidden="true">
    <span class="art-sun"></span>
    <span class="art-route"></span>
    <span class="art-label">FIELD NOTE 08</span>
</div>
~~~

The CSS illustration stays in the local stylesheet. No image file needs to be downloaded.

## Add a small-screen layout

Use CSS Grid for the cards, then change the number of columns on a narrow screen:

~~~css
.walk-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 1rem;
}

@media (max-width: 760px) {
    .walk-grid {
        grid-template-columns: 1fr;
    }
}
~~~

This keeps the card text readable when the available width is limited.

## Complete `index.html`

Copy the full page into `wayside-atlas/index.html`:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <meta name="description" content="Small guided walks for noticing nature in the city.">
        <title>Wayside Atlas - City Nature Walks</title>
        <link rel="stylesheet" href="styles.css">
    </head>
    <body>
        <div class="page-shell" id="top">
            <header class="site-header">
                <a class="brand" href="#top" aria-label="Wayside Atlas home">
                    <span class="brand-mark" aria-hidden="true">W</span>
                    <span>Wayside Atlas</span>
                </a>
                <nav aria-label="Main navigation">
                    <a href="#walks">Walks</a>
                    <a href="#about">About</a>
                </nav>
            </header>

            <main>
                <section class="hero" aria-labelledby="hero-title">
                    <div class="hero-copy">
                        <p class="eyebrow">A walking club for the curious</p>
                        <h1 id="hero-title">Find the wild side of the city.</h1>
                        <p class="hero-description">Small walks, sharp eyes, and fresh air close to home.</p>
                        <a class="primary-link" href="#walks">Choose a walk</a>
                    </div>

                    <div class="hero-art" aria-hidden="true">
                        <span class="art-sun"></span>
                        <span class="art-route"></span>
                        <span class="art-label">ROUTE STUDY / 08</span>
                        <span class="art-coordinate">NORTH LOOP<br>ROUTE 02</span>
                    </div>
                    <p class="hero-caption">Notice what grows between the usual stops.</p>
                </section>

                <section class="walk-section" id="walks" aria-labelledby="walks-title">
                    <div class="section-heading">
                        <div>
                            <p class="eyebrow">01 / Pick a path</p>
                            <h2 id="walks-title">Upcoming field walks</h2>
                        </div>
                        <p>Short routes. New points of view.</p>
                    </div>

                    <div class="walk-grid">
                        <article class="walk-card walk-card-plant">
                            <p class="walk-tag tag-green">Plants / 90 minutes</p>
                            <h3>Follow the rain gardens</h3>
                            <p>Trace small planted basins that hold water after a storm.</p>
                            <p class="walk-detail">Riverside path / Easy pace</p>
                            <a class="card-link" href="#about">Why we walk</a>
                        </article>

                        <article class="walk-card walk-card-bird">
                            <p class="walk-tag tag-blue">Birds / 60 minutes</p>
                            <h3>Quiet hour by the canal</h3>
                            <p>Look for movement above the water and listen between bridges.</p>
                            <p class="walk-detail">North canal / Bring binoculars</p>
                            <a class="card-link" href="#about">Why we walk</a>
                        </article>

                        <article class="walk-card walk-card-night">
                            <p class="walk-tag tag-orange">After dark / 75 minutes</p>
                            <h3>Moths around the old lamps</h3>
                            <p>Meet the small night visitors gathering around warm lights.</p>
                            <p class="walk-detail">Foundry lane / Bring a torch</p>
                            <a class="card-link" href="#about">Why we walk</a>
                        </article>
                    </div>
                </section>

                <section class="about-section" id="about" aria-labelledby="about-title">
                    <p class="eyebrow">02 / A little more attention</p>
                    <div class="about-content">
                        <h2 id="about-title">The city is a habitat, too.</h2>
                        <div>
                            <p>Wayside Atlas makes relaxed walking routes for people who want to notice the small living things around them. We follow planted corners, canal edges, quiet courtyards, and the spaces between buildings.</p>
                            <a class="text-link" href="mailto:hello@waysideatlas.example">Ask about the next walk</a>
                        </div>
                    </div>
                </section>
            </main>

            <footer class="site-footer">
                <a class="brand brand-footer" href="#top">Wayside Atlas</a>
                <p>Walk slowly. Look closely.</p>
                <a href="#top">Back to top</a>
            </footer>
        </div>
    </body>
</html>
~~~

## Complete `styles.css`

Copy the stylesheet into `wayside-atlas/styles.css`:

~~~css
:root {
    font-family: Arial, Helvetica, sans-serif;
    color: #172b25;
    background: #f4f1e7;
    font-synthesis: none;
    text-rendering: optimizeLegibility;
}

* {
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    margin: 0;
}

a {
    color: inherit;
}

a:focus-visible {
    outline: 3px solid #465bdd;
    outline-offset: 4px;
}

.page-shell {
    width: min(100% - 2rem, 1200px);
    margin: 0 auto;
}

.site-header,
.site-footer {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1.5rem;
    padding: 1.25rem 0;
    border-bottom: 1px solid #bfc4b7;
}

.brand {
    display: inline-flex;
    align-items: center;
    gap: 0.7rem;
    color: #172b25;
    font-size: 0.9rem;
    font-weight: 800;
    letter-spacing: 0.04em;
    text-decoration: none;
    text-transform: uppercase;
}

.brand-mark {
    display: grid;
    width: 2rem;
    aspect-ratio: 1;
    place-items: center;
    background: #d7ed69;
    font-family: Georgia, "Times New Roman", serif;
    font-size: 1.2rem;
}

nav {
    display: flex;
    flex-wrap: wrap;
    gap: 1.25rem;
    font-size: 0.9rem;
}

nav a,
.text-link,
.card-link {
    text-decoration-thickness: 1px;
    text-underline-offset: 0.25em;
}

.hero {
    display: grid;
    grid-template-columns: minmax(0, 1.1fr) minmax(250px, 0.9fr);
    align-items: center;
    gap: clamp(2rem, 6vw, 5rem);
    padding: clamp(4rem, 10vw, 8rem) 0 clamp(3rem, 7vw, 6rem);
}

.hero-copy {
    position: relative;
    z-index: 1;
}

.eyebrow {
    margin: 0 0 1rem;
    color: #465bdd;
    font-size: 0.72rem;
    font-weight: 800;
    letter-spacing: 0.16em;
    text-transform: uppercase;
}

h1,
h2,
h3,
p {
    margin-top: 0;
}

h1,
h2,
h3 {
    font-family: Georgia, "Times New Roman", serif;
}

h1 {
    max-width: 9ch;
    margin-bottom: 1.25rem;
    font-size: clamp(3.4rem, 8vw, 7rem);
    font-weight: 500;
    letter-spacing: -0.07em;
    line-height: 0.9;
}

.hero-description {
    max-width: 28rem;
    color: #58625b;
    font-size: 1.1rem;
    line-height: 1.6;
}

.primary-link {
    display: inline-flex;
    align-items: center;
    gap: 1.5rem;
    margin-top: 1rem;
    padding: 0.9rem 1.1rem;
    background: #465bdd;
    color: #fff;
    font-size: 0.9rem;
    font-weight: 700;
    text-decoration: none;
}

.primary-link:hover {
    background: #3547c5;
}

.hero-art {
    position: relative;
    display: grid;
    min-height: 390px;
    overflow: hidden;
    place-items: center;
    background:
        radial-gradient(ellipse at 50% 110%, #d7ed69 0 38%, transparent 38.4%),
        linear-gradient(155deg, #263d34 0%, #172b25 100%);
}

.hero-art::before {
    position: absolute;
    top: 12%;
    right: 13%;
    width: 6rem;
    aspect-ratio: 1;
    border-radius: 50%;
    background: #d86b4c;
    content: "";
}

.hero-art::after {
    position: absolute;
    right: -9%;
    bottom: 14%;
    left: -8%;
    height: 26%;
    border: 2px solid rgba(244, 241, 231, 0.7);
    border-right-color: transparent;
    border-bottom-color: transparent;
    border-radius: 50%;
    transform: rotate(-12deg);
    content: "";
}

.art-sun {
    position: absolute;
    top: 21%;
    left: 20%;
    width: 2rem;
    aspect-ratio: 1;
    border: 1px solid #f4f1e7;
    border-radius: 50%;
}

.art-route {
    position: absolute;
    top: 29%;
    left: 25%;
    width: 48%;
    height: 44%;
    border: 2px dashed #f4f1e7;
    border-top-color: transparent;
    border-right-color: transparent;
    border-radius: 48% 0 48% 48%;
    transform: rotate(-23deg);
}

.art-label,
.art-coordinate {
    position: absolute;
    color: #f4f1e7;
    font-size: 0.66rem;
    font-weight: 700;
    letter-spacing: 0.14em;
}

.art-label {
    top: 1rem;
    left: 1rem;
}

.art-coordinate {
    right: 1rem;
    bottom: 1rem;
    line-height: 1.6;
    text-align: right;
}

.hero-caption {
    grid-column: 2;
    justify-self: end;
    margin: -3.5rem 1rem 0 0;
    color: #f4f1e7;
    font-size: 0.78rem;
    position: relative;
    z-index: 1;
}

.walk-section {
    padding: 2.5rem 0 5rem;
    border-top: 1px solid #bfc4b7;
}

.section-heading {
    display: flex;
    align-items: end;
    justify-content: space-between;
    gap: 2rem;
    margin-bottom: 1.5rem;
}

.section-heading h2,
.about-content h2 {
    margin-bottom: 0;
    font-size: clamp(2rem, 4vw, 3.5rem);
    font-weight: 500;
    letter-spacing: -0.05em;
}

.section-heading > p {
    margin-bottom: 0.35rem;
    color: #58625b;
    font-size: 0.9rem;
}

.walk-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 1rem;
}

.walk-card {
    display: flex;
    min-height: 330px;
    flex-direction: column;
    align-items: flex-start;
    padding: 1.25rem;
    border: 1px solid #bfc4b7;
    background: #faf8f0;
}

.walk-card-plant {
    border-top: 6px solid #9bb634;
}

.walk-card-bird {
    border-top: 6px solid #465bdd;
}

.walk-card-night {
    border-top: 6px solid #d86b4c;
}

.walk-tag {
    margin-bottom: 1.5rem;
    padding: 0.4rem 0.65rem;
    border-radius: 999px;
    color: #172b25;
    font-size: 0.68rem;
    font-weight: 800;
    letter-spacing: 0.08em;
    text-transform: uppercase;
}

.tag-green {
    background: #d7ed69;
}

.tag-blue {
    background: #dce0ff;
}

.tag-orange {
    background: #f4d4c8;
}

.walk-card h3 {
    max-width: 12ch;
    margin-bottom: 0.6rem;
    font-size: 1.7rem;
    font-weight: 500;
    letter-spacing: -0.04em;
    line-height: 1.05;
}

.walk-card > p:not(.walk-tag) {
    color: #58625b;
    font-size: 0.92rem;
    line-height: 1.6;
}

.walk-card .walk-detail {
    margin-top: auto;
    color: #172b25;
    font-size: 0.72rem;
    font-weight: 700;
    letter-spacing: 0.04em;
    text-transform: uppercase;
}

.card-link {
    color: #3547c5;
    font-size: 0.85rem;
    font-weight: 700;
}

.about-section {
    padding: 3rem 0 5rem;
    border-top: 1px solid #bfc4b7;
}

.about-content {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(250px, 0.8fr);
    gap: 3rem;
    align-items: start;
}

.about-content > div {
    max-width: 34rem;
    color: #58625b;
    line-height: 1.7;
}

.text-link {
    color: #3547c5;
    font-weight: 700;
}

.site-footer {
    border-top: 1px solid #bfc4b7;
    border-bottom: 0;
    color: #58625b;
    font-size: 0.8rem;
}

.site-footer p {
    margin-bottom: 0;
}

.brand-footer {
    color: #172b25;
}

@media (max-width: 760px) {
    .hero {
        grid-template-columns: 1fr;
        gap: 2rem;
        padding-top: 4rem;
    }

    .hero-art {
        min-height: 300px;
    }

    .hero-caption {
        grid-column: 1;
        justify-self: start;
        margin: -3rem 0 0 1rem;
    }

    .walk-grid,
    .about-content {
        grid-template-columns: 1fr;
    }

    .section-heading {
        align-items: flex-start;
        flex-direction: column;
        gap: 0.75rem;
    }
}

@media (max-width: 480px) {
    .page-shell {
        width: min(100% - 1.25rem, 1200px);
    }

    .site-header,
    .site-footer {
        align-items: flex-start;
        flex-direction: column;
    }

    h1 {
        font-size: clamp(3rem, 17vw, 4.5rem);
    }
}
~~~

## Understand the page

- The header and footer sit outside the main content area.
- The hero section uses one main heading and a clear link to the walk cards.
- Each walk is an `<article>` with a heading, details, and a link.
- Repeated card and tag styles use classes. Modifier classes add each walk's accent color.
- The navigation links use IDs to move to the walk and about sections.
- The decorative CSS artwork is hidden from assistive technology.
- The stylesheet changes the grid into a single column on smaller screens.
- Keyboard focus remains visible on links.

## Make it your own

- Rename the walking club and update the page title, visible brand, and description together.
- Replace the sample routes with real or fictional walks you would like to take.
- Change the tags, distances, and route notes so they fit the walks.
- Try a different color palette while keeping text easy to read.
- Change the CSS illustration by adjusting its colors, curves, and shapes.
- Add a fourth walk card and reuse the existing card classes.
- Add a new page section with an ID and a matching navigation link.
- Replace the sample email address before sharing the page, or remove the contact link.
- Resize the browser and use the Tab key to test the responsive layout and focus styles.

## Project checklist

- The folder contains `index.html` and `styles.css` with matching names in the stylesheet link.
- The page has a doctype, language, character encoding, viewport, description, and useful title.
- The main content has one clear `<h1>` and sensible section headings.
- Every in-page navigation link points to an existing ID.
- Walk cards share a reusable class and have distinct, readable tags.
- The illustration is decorative and does not rely on an external file.
- The layout works on a narrow screen and visible keyboard focus is present.
- The project opens without external assets, scripts, packages, or services.

| [Previous: Name Unique Page Destinations with HTML IDs](045-name-unique-page-destinations-with-html-ids.md) | [Next: Set Shared Behavior with HTML Global Attributes](047-set-shared-behavior-with-html-global-attributes.md) |
| --- | ---: |

## References

- [HTML semantic elements](https://developer.mozilla.org/en-US/docs/Glossary/Semantics)
