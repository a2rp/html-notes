| [Previous: Give Page Content Clear Meaning with Semantic HTML](060-give-page-content-clear-meaning-with-semantic-html.md) | [Next: Open Focused Dialogs with HTML](062-open-focused-dialogs-with-html.md) |
| --- | ---: |

# 061 - Build a Thoughtful Blog with Semantic HTML

**Project:** Sidewalk Atlas - an independent journal for curious city walkers.

**Main idea:** Build a complete blog homepage with a clear visual identity, a featured story, more articles, an about panel, and a working FAQ. Use semantic HTML for structure and CSS for the design.

**Prerequisites:** Chapters 001 to 060

## What you will build

Sidewalk Atlas is a small editorial blog about noticing the details of city life. The design pairs warm paper colors with ink blue, bright coral, large type, thin rules, and a map-like decorative pattern made with CSS. It does not need a framework, JavaScript, a remote font, or image downloads.

The finished page includes:

- A skip link, site header, and labelled navigation.
- A distinct introduction and featured story.
- A semantic article with an author line, date, illustration, and article sections.
- A responsive list of additional stories.
- An aside with publication information.
- An FAQ built with native `<details>` and `<summary>` elements.
- A footer with contact and copyright information.

## Create the project files

Make a folder named `sidewalk-atlas-blog`. Inside it, create these two files:

```text
sidewalk-atlas-blog/
|-- index.html
`-- styles.css
```

Keep both files in the same folder. The stylesheet link in the HTML expects this file structure.

## Add the page structure

Put this complete HTML in `index.html`:

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <meta name="description" content="Sidewalk Atlas is an independent journal about noticing the small details of city life.">
        <title>Sidewalk Atlas - A journal for curious walkers</title>
        <link rel="stylesheet" href="styles.css">
    </head>
    <body>
        <a class="skip-link" href="#main-content">Skip to the stories</a>

        <header class="site-header">
            <a class="brand" href="#top" aria-label="Sidewalk Atlas home">
                <span class="brand-mark" aria-hidden="true">SA</span>
                <span class="brand-name">Sidewalk<br>Atlas</span>
            </a>

            <nav class="site-nav" aria-label="Main navigation">
                <a href="#stories">Stories</a>
                <a href="#about">About</a>
                <a class="nav-pill" href="#faq">Reader questions <span aria-hidden="true">↘</span></a>
            </nav>
        </header>

        <main id="main-content">
            <section class="intro" id="top" aria-labelledby="intro-title">
                <p class="eyebrow"><span class="status-dot" aria-hidden="true"></span> An independent city journal</p>
                <h1 id="intro-title">Take the <span>long way</span> home.</h1>
                <div class="intro-bottom">
                    <p>Notes on hidden gardens, corner shops, and the little things that make a place feel like yours.</p>
                    <a class="text-link" href="#stories">Browse the latest stories <span aria-hidden="true">↓</span></a>
                </div>
                <div class="route-art" aria-hidden="true">
                    <span class="route-label route-label-start">START ANYWHERE</span>
                    <span class="route-line"></span>
                    <span class="route-pin"></span>
                    <span class="route-label route-label-end">LOOK CLOSER</span>
                </div>
            </section>

            <section class="content-grid" id="stories" aria-labelledby="stories-title">
                <div class="story-column">
                    <div class="section-heading">
                        <div>
                            <p class="eyebrow">Issue 04 <span aria-hidden="true">/</span> The everyday wild</p>
                            <h2 id="stories-title">Field notes</h2>
                        </div>
                        <p class="section-count">01 - 03</p>
                    </div>

                    <article class="featured-story">
                        <header class="story-header">
                            <p class="story-category">Featured story <span aria-hidden="true">·</span> 6 min read</p>
                            <h3><a href="#featured-story">The secret gardens between buildings</a></h3>
                            <p class="story-summary">Behind a row of brick walls, neighbors have made a small patch of the city bloom.</p>
                            <p class="byline">Words by <a href="#about">Nora Bell</a> <span aria-hidden="true">·</span> <time datetime="2026-05-14">May 14, 2026</time></p>
                        </header>

                        <figure class="garden-figure" aria-labelledby="garden-caption">
                            <div class="garden-art" role="img" aria-label="An abstract illustration of a small garden tucked between city buildings">
                                <span class="building building-left" aria-hidden="true"></span>
                                <span class="building building-right" aria-hidden="true"></span>
                                <span class="sun-shape" aria-hidden="true"></span>
                                <span class="garden-bed" aria-hidden="true"></span>
                                <span class="plant plant-one" aria-hidden="true"></span>
                                <span class="plant plant-two" aria-hidden="true"></span>
                                <span class="plant plant-three" aria-hidden="true"></span>
                                <span class="garden-stamp" aria-hidden="true">A SMALL<br>PLACE TO<br>GROW</span>
                            </div>
                            <figcaption id="garden-caption">A shared garden on a block that once had no green space.</figcaption>
                        </figure>

                        <div class="article-body" id="featured-story">
                            <p class="article-lede">The first clue is a watering can. It waits on the pavement beside a blue door, bright enough to catch your eye even when you are hurrying past.</p>

                            <p>Follow the can through the narrow opening and the street changes. A line of pots fills the steps. Beans climb a borrowed trellis. Someone has painted a little sign that says <em>take what you need</em>, and a bowl of mint sits beside it.</p>

                            <h4>A garden made from small yeses</h4>
                            <p>No single person planned the whole garden. One neighbor brought seeds. Another saved a broken shelf for plant pots. A child painted labels for the herbs. The space grew because people kept making room for one more small idea.</p>

                            <blockquote>
                                <p>“We did not need a grand plan. We needed a place to put the first pot.”</p>
                                <cite>- Imani, neighbor and weekend gardener</cite>
                            </blockquote>

                            <h4>Notice what is already here</h4>
                            <p>On your next walk, look for a patch of green at the edge of a wall, a plant traded between windows, or a bench with a view of someone's tomatoes. A city can feel different when you learn where people care for it.</p>

                            <p class="story-prompt">Try this: take one unfamiliar street and write down three details you would usually miss.</p>
                        </div>

                        <footer class="story-footer">
                            <p>Filed under <a href="#more-stories">Urban nature</a> <span aria-hidden="true">/</span> Neighborhoods</p>
                            <a class="text-link" href="#more-stories">Read another story <span aria-hidden="true">↗</span></a>
                        </footer>
                    </article>

                    <section class="more-stories" id="more-stories" aria-labelledby="more-stories-title">
                        <div class="section-heading compact-heading">
                            <div>
                                <p class="eyebrow">Keep wandering</p>
                                <h2 id="more-stories-title">More from the map</h2>
                            </div>
                        </div>

                        <div class="story-list">
                            <article class="story-card story-card-coral">
                                <p class="card-index">02 <span aria-hidden="true">/</span> Small rituals</p>
                                <h3>The bakery that remembers your order</h3>
                                <p>A morning queue, a paper bag, and the comfort of being recognized.</p>
                                <p class="card-meta"><time datetime="2026-05-08">May 8, 2026</time> <span aria-hidden="true">·</span> 4 min read</p>
                            </article>

                            <article class="story-card story-card-blue">
                                <p class="card-index">03 <span aria-hidden="true">/</span> After dark</p>
                                <h3>A quieter route across town</h3>
                                <p>Finding the streets where the evening slows down.</p>
                                <p class="card-meta"><time datetime="2026-04-29">April 29, 2026</time> <span aria-hidden="true">·</span> 5 min read</p>
                            </article>
                        </div>
                    </section>
                </div>

                <aside class="sidebar" id="about" aria-labelledby="about-title">
                    <section class="about-card">
                        <p class="eyebrow">A note from the editor</p>
                        <div class="editor-mark" aria-hidden="true">NB</div>
                        <h2 id="about-title">Hello, I'm Nora.</h2>
                        <p>I collect the overlooked details that make a neighborhood more than a place on a map.</p>
                        <address><a href="mailto:hello@sidewalkatlas.example">Write me a note <span aria-hidden="true">↗</span></a></address>
                    </section>

                    <section class="subscribe-card" aria-labelledby="subscribe-title">
                        <p class="eyebrow">A letter, now and then</p>
                        <h2 id="subscribe-title">Good things arrive slowly.</h2>
                        <p>Get one small story in your inbox each month. This sample link opens your email app.</p>
                        <a class="button-link" href="mailto:hello@sidewalkatlas.example?subject=Sidewalk%20Atlas%20newsletter">Join the reading list <span aria-hidden="true">↗</span></a>
                    </section>

                    <section class="faq" id="faq" aria-labelledby="faq-title">
                        <p class="eyebrow">Before you go</p>
                        <h2 id="faq-title">Reader questions</h2>

                        <details>
                            <summary>What is Sidewalk Atlas?</summary>
                            <p>An independent journal about city walks, neighborhood life, and details worth noticing.</p>
                        </details>

                        <details>
                            <summary>Can I suggest a story?</summary>
                            <p>Yes. Send a short note about a place, person, or everyday detail you think deserves a closer look.</p>
                        </details>

                        <details>
                            <summary>How often do new stories appear?</summary>
                            <p>New field notes arrive a few times each month. The pace stays thoughtful on purpose.</p>
                        </details>
                    </section>
                </aside>
            </section>
        </main>

        <footer class="site-footer">
            <a class="brand footer-brand" href="#top">
                <span class="brand-mark" aria-hidden="true">SA</span>
                <span class="brand-name">Sidewalk<br>Atlas</span>
            </a>
            <p>For the curious route home.</p>
            <nav aria-label="Footer navigation">
                <a href="#stories">Stories</a>
                <a href="#about">About</a>
                <a href="#faq">Questions</a>
            </nav>
            <small>Copyright 2026 Sidewalk Atlas</small>
        </footer>
    </body>
</html>
```

## Style the blog

Put this complete CSS in `styles.css`:

```css
:root {
    color-scheme: light;
    font-family: "Trebuchet MS", Arial, sans-serif;
    color: #172b32;
    background: #f4f1e8;
    font-synthesis: none;
    text-rendering: optimizeLegibility;
    --paper: #f4f1e8;
    --paper-deep: #e8e3d7;
    --ink: #172b32;
    --muted: #627174;
    --line: #c9c8bd;
    --coral: #e96f52;
    --blue: #9bbdca;
    --green: #c8d59d;
    --serif: Georgia, "Times New Roman", serif;
}

*,
*::before,
*::after {
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    min-width: 320px;
    margin: 0;
    background:
        radial-gradient(circle at 12% 28%, rgba(23, 43, 50, 0.055) 0 1px, transparent 1.5px) 0 0 / 18px 18px,
        var(--paper);
}

a {
    color: inherit;
}

a:focus-visible,
summary:focus-visible {
    outline: 3px solid var(--coral);
    outline-offset: 4px;
}

.skip-link {
    position: fixed;
    z-index: 10;
    top: 1rem;
    left: 1rem;
    padding: 0.8rem 1rem;
    transform: translateY(-160%);
    border: 2px solid var(--ink);
    background: var(--paper);
    font-weight: 700;
}

.skip-link:focus {
    transform: translateY(0);
}

.site-header,
main,
.site-footer {
    width: min(100% - 3rem, 76rem);
    margin-inline: auto;
}

.site-header {
    display: flex;
    min-height: 6.5rem;
    align-items: center;
    justify-content: space-between;
    gap: 2rem;
    border-bottom: 1px solid var(--line);
}

.brand {
    display: inline-flex;
    align-items: center;
    gap: 0.7rem;
    color: var(--ink);
    text-decoration: none;
}

.brand-mark {
    display: grid;
    width: 2.65rem;
    aspect-ratio: 1;
    place-items: center;
    border-radius: 50%;
    background: var(--ink);
    color: var(--paper);
    font-family: var(--serif);
    font-size: 0.8rem;
    font-weight: 700;
    letter-spacing: -0.08em;
}

.brand-name {
    font-family: var(--serif);
    font-size: 1.05rem;
    font-weight: 700;
    line-height: 0.96;
}

.site-nav,
.site-footer nav {
    display: flex;
    align-items: center;
    gap: clamp(1rem, 3vw, 2.5rem);
}

.site-nav a,
.site-footer nav a {
    font-size: 0.84rem;
    font-weight: 700;
    text-decoration: none;
}

.site-nav a:hover,
.site-footer nav a:hover,
.text-link:hover {
    color: #a6432d;
}

.site-nav .nav-pill {
    padding: 0.72rem 1rem;
    border: 1px solid var(--ink);
    border-radius: 99px;
}

.intro {
    position: relative;
    overflow: hidden;
    padding: clamp(4rem, 9vw, 8rem) 0 3rem;
    border-bottom: 1px solid var(--ink);
}

.eyebrow,
.story-category,
.card-index,
.section-count {
    margin: 0;
    color: var(--muted);
    font-size: 0.68rem;
    font-weight: 700;
    letter-spacing: 0.13em;
    line-height: 1.5;
    text-transform: uppercase;
}

.status-dot {
    display: inline-block;
    width: 0.55rem;
    aspect-ratio: 1;
    margin-right: 0.35rem;
    border-radius: 50%;
    background: var(--coral);
    vertical-align: 0.02rem;
}

.intro h1 {
    max-width: 58rem;
    margin: 1.5rem 0 2rem;
    font-family: var(--serif);
    font-size: clamp(4rem, 10vw, 9.5rem);
    font-weight: 400;
    letter-spacing: -0.085em;
    line-height: 0.83;
}

.intro h1 span {
    color: var(--coral);
    font-style: italic;
}

.intro-bottom {
    display: flex;
    max-width: 48rem;
    align-items: end;
    justify-content: space-between;
    gap: 2rem;
}

.intro-bottom p {
    max-width: 26rem;
    margin: 0;
    color: #43565b;
    font-size: 1.05rem;
    line-height: 1.7;
}

.text-link {
    display: inline-flex;
    align-items: center;
    gap: 0.55rem;
    font-size: 0.82rem;
    font-weight: 700;
    text-decoration-thickness: 1px;
    text-underline-offset: 0.25em;
}

.route-art {
    position: absolute;
    right: 3%;
    bottom: 3.8rem;
    display: flex;
    width: 14rem;
    height: 5rem;
    align-items: center;
    color: var(--muted);
    transform: rotate(-12deg);
}

.route-line {
    position: absolute;
    top: 2.5rem;
    right: 0.5rem;
    left: 0.5rem;
    height: 1px;
    background: var(--ink);
}

.route-pin {
    position: absolute;
    z-index: 1;
    top: 1.9rem;
    left: 55%;
    width: 1.15rem;
    aspect-ratio: 1;
    border: 3px solid var(--paper);
    border-radius: 50% 50% 50% 0;
    background: var(--coral);
    box-shadow: 0 0 0 1px var(--coral);
    transform: rotate(-45deg);
}

.route-label {
    position: absolute;
    top: 0.6rem;
    font-size: 0.55rem;
    font-weight: 700;
    letter-spacing: 0.12em;
}

.route-label-start {
    left: 0;
}

.route-label-end {
    right: 0;
    top: 3.25rem;
}

.content-grid {
    display: grid;
    grid-template-columns: minmax(0, 1.7fr) minmax(15rem, 0.72fr);
    gap: clamp(2.5rem, 6vw, 6rem);
    padding: clamp(3rem, 7vw, 6rem) 0;
}

.section-heading {
    display: flex;
    align-items: end;
    justify-content: space-between;
    gap: 1rem;
    padding-bottom: 1rem;
    border-bottom: 1px solid var(--ink);
}

.section-heading h2,
.about-card h2,
.subscribe-card h2,
.faq h2 {
    margin: 0.45rem 0 0;
    font-family: var(--serif);
    font-size: clamp(2rem, 4vw, 3rem);
    font-weight: 400;
    letter-spacing: -0.055em;
    line-height: 1;
}

.section-count {
    padding-bottom: 0.35rem;
}

.featured-story {
    padding-top: 1.6rem;
}

.story-category span,
.byline span,
.story-footer span,
.card-meta span {
    padding-inline: 0.25rem;
    color: var(--coral);
}

.story-header h3 {
    max-width: 46rem;
    margin: 0.85rem 0 0.8rem;
    font-family: var(--serif);
    font-size: clamp(2.4rem, 5.3vw, 5rem);
    font-weight: 400;
    letter-spacing: -0.065em;
    line-height: 0.98;
}

.story-header h3 a {
    text-decoration: none;
}

.story-header h3 a:hover {
    color: #a6432d;
}

.story-summary {
    max-width: 38rem;
    margin: 0;
    color: #43565b;
    font-family: var(--serif);
    font-size: 1.2rem;
    line-height: 1.55;
}

.byline {
    margin: 1.2rem 0 0;
    color: var(--muted);
    font-size: 0.78rem;
}

.byline a {
    color: var(--ink);
    font-weight: 700;
}

.garden-figure {
    margin: 2rem 0 0;
}

.garden-art {
    position: relative;
    display: block;
    overflow: hidden;
    min-height: 23rem;
    background:
        linear-gradient(180deg, transparent 0 67%, rgba(23, 43, 50, 0.14) 67%),
        radial-gradient(circle at 75% 24%, #edb75f 0 3rem, transparent 3.05rem),
        linear-gradient(145deg, #bad0c4, #e8cda0 62%, #d77b59);
}

.building {
    position: absolute;
    bottom: 27%;
    width: 27%;
    height: 51%;
    border: 1px solid rgba(23, 43, 50, 0.45);
    background: repeating-linear-gradient(90deg, transparent 0 2.3rem, rgba(23, 43, 50, 0.28) 2.35rem 2.45rem), #dfd6bd;
}

.building-left {
    left: 8%;
    transform: skewY(-5deg);
}

.building-right {
    right: 9%;
    width: 22%;
    height: 61%;
    background: repeating-linear-gradient(90deg, transparent 0 2rem, rgba(23, 43, 50, 0.3) 2.05rem 2.15rem), #bb9382;
    transform: skewY(4deg);
}

.sun-shape {
    position: absolute;
    top: 17%;
    left: 44%;
    width: 6rem;
    aspect-ratio: 1;
    border: 1px solid rgba(23, 43, 50, 0.5);
    border-radius: 50%;
    background: rgba(244, 241, 232, 0.32);
}

.garden-bed {
    position: absolute;
    z-index: 2;
    right: 21%;
    bottom: 19%;
    left: 22%;
    height: 17%;
    border: 1px solid var(--ink);
    background: #775b43;
    transform: perspective(9rem) rotateX(12deg);
}

.plant {
    position: absolute;
    z-index: 3;
    bottom: 33%;
    width: 0.9rem;
    height: 5rem;
    border-left: 3px solid #385c47;
}

.plant::before,
.plant::after {
    position: absolute;
    width: 1.7rem;
    height: 0.8rem;
    border-radius: 100% 0 100% 0;
    background: #5c8055;
    content: "";
}

.plant::before {
    top: 1rem;
    left: -1.4rem;
    transform: rotate(18deg);
}

.plant::after {
    top: 2rem;
    left: -0.1rem;
    transform: rotate(80deg);
}

.plant-one {
    left: 34%;
    transform: rotate(-7deg);
}

.plant-two {
    left: 50%;
    height: 6rem;
}

.plant-three {
    left: 64%;
    height: 4.5rem;
    transform: rotate(9deg);
}

.garden-stamp {
    position: absolute;
    z-index: 4;
    top: 1rem;
    left: 1rem;
    display: grid;
    width: 5.8rem;
    aspect-ratio: 1;
    place-items: center;
    border: 1px solid var(--ink);
    border-radius: 50%;
    background: var(--paper);
    font-family: var(--serif);
    font-size: 0.67rem;
    line-height: 1.15;
    text-align: center;
    transform: rotate(-10deg);
}

.garden-figure figcaption {
    padding-top: 0.65rem;
    color: var(--muted);
    font-size: 0.72rem;
}

.article-body {
    max-width: 42rem;
    margin: 2.4rem auto 0;
    font-family: var(--serif);
    font-size: 1.08rem;
    line-height: 1.85;
}

.article-body p {
    margin: 0 0 1.35rem;
}

.article-body .article-lede {
    font-size: 1.35rem;
    line-height: 1.6;
}

.article-body h4 {
    margin: 2.2rem 0 0.7rem;
    font-family: "Trebuchet MS", Arial, sans-serif;
    font-size: 1.1rem;
    letter-spacing: -0.02em;
}

.article-body blockquote {
    margin: 2rem 0;
    padding: 0.3rem 0 0.3rem 1.5rem;
    border-left: 3px solid var(--coral);
    font-size: 1.5rem;
    line-height: 1.45;
}

.article-body blockquote p {
    margin-bottom: 0.5rem;
}

.article-body cite {
    color: var(--muted);
    font-family: "Trebuchet MS", Arial, sans-serif;
    font-size: 0.72rem;
    font-style: normal;
}

.article-body .story-prompt {
    padding: 1rem 1.2rem;
    border: 1px solid var(--line);
    background: rgba(255, 255, 255, 0.35);
    font-family: "Trebuchet MS", Arial, sans-serif;
    font-size: 0.88rem;
}

.story-footer {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    margin-top: 2rem;
    padding: 1rem 0;
    border-top: 1px solid var(--line);
    border-bottom: 1px solid var(--line);
}

.story-footer p {
    margin: 0;
    color: var(--muted);
    font-size: 0.72rem;
}

.story-footer a:not(.text-link) {
    color: var(--ink);
    font-weight: 700;
}

.more-stories {
    margin-top: 4rem;
}

.compact-heading h2 {
    font-size: clamp(1.8rem, 3vw, 2.5rem);
}

.story-list {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
    padding-top: 1rem;
}

.story-card {
    display: flex;
    min-height: 17rem;
    flex-direction: column;
    padding: clamp(1.2rem, 3vw, 1.8rem);
    border: 1px solid var(--ink);
}

.story-card-coral {
    background: #f1c5ae;
}

.story-card-blue {
    background: #c2d5d6;
}

.card-index {
    color: #40565a;
}

.story-card h3 {
    margin: 2rem 0 0.6rem;
    font-family: var(--serif);
    font-size: clamp(1.5rem, 2.6vw, 2.2rem);
    font-weight: 400;
    letter-spacing: -0.04em;
    line-height: 1.05;
}

.story-card h3 a {
    text-decoration-thickness: 1px;
    text-underline-offset: 0.15em;
}

.story-card > p:not(.card-index, .card-meta) {
    margin: 0;
    color: #40565a;
    font-family: var(--serif);
    line-height: 1.5;
}

.story-card .card-meta {
    margin: auto 0 0;
    padding-top: 2rem;
    color: #40565a;
    font-size: 0.68rem;
}

.sidebar {
    display: flex;
    flex-direction: column;
    gap: 1.4rem;
}

.about-card,
.subscribe-card {
    padding: 1.5rem;
    border: 1px solid var(--ink);
}

.about-card {
    background: var(--paper-deep);
}

.editor-mark {
    display: grid;
    width: 4.5rem;
    aspect-ratio: 1;
    margin: 2rem 0 1.2rem;
    place-items: center;
    border-radius: 50%;
    background: var(--coral);
    color: var(--ink);
    font-family: var(--serif);
    font-size: 1.3rem;
    font-style: italic;
}

.about-card h2,
.subscribe-card h2,
.faq h2 {
    font-size: 2rem;
}

.about-card > p:not(.eyebrow),
.subscribe-card > p:not(.eyebrow) {
    color: #43565b;
    font-size: 0.9rem;
    line-height: 1.7;
}

.about-card address {
    margin-top: 1.5rem;
    font-size: 0.8rem;
    font-style: normal;
    font-weight: 700;
}

.about-card address a {
    text-underline-offset: 0.2em;
}

.subscribe-card {
    background: var(--ink);
    color: var(--paper);
}

.subscribe-card .eyebrow,
.subscribe-card > p:not(.eyebrow) {
    color: #c3d0ca;
}

.subscribe-card h2 {
    max-width: 13rem;
}

.button-link {
    display: flex;
    min-height: 2.9rem;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
    margin-top: 1.2rem;
    padding: 0.65rem 0.85rem;
    background: var(--green);
    color: var(--ink);
    font-size: 0.77rem;
    font-weight: 700;
    text-decoration: none;
}

.button-link:hover {
    background: #e3eba9;
}

.faq {
    padding-top: 1.4rem;
}

.faq h2 {
    margin-bottom: 1rem;
}

.faq details {
    border-top: 1px solid var(--line);
}

.faq details:last-child {
    border-bottom: 1px solid var(--line);
}

.faq summary {
    padding: 1rem 1.5rem 1rem 0;
    cursor: pointer;
    font-size: 0.84rem;
    font-weight: 700;
    line-height: 1.4;
    list-style: none;
}

.faq summary::-webkit-details-marker {
    display: none;
}

.faq summary::after {
    float: right;
    color: var(--coral);
    content: "+";
    font-size: 1.2rem;
    line-height: 1;
}

.faq details[open] summary::after {
    content: "-";
}

.faq details p {
    margin: -0.25rem 0 1rem;
    color: var(--muted);
    font-size: 0.8rem;
    line-height: 1.65;
}

.site-footer {
    display: grid;
    grid-template-columns: auto 1fr auto;
    align-items: center;
    gap: 1rem 2rem;
    padding: 1.5rem 0 2rem;
    border-top: 1px solid var(--ink);
}

.footer-brand .brand-mark {
    width: 2.2rem;
}

.footer-brand .brand-name {
    font-size: 0.9rem;
}

.site-footer > p {
    margin: 0;
    color: var(--muted);
    font-family: var(--serif);
    font-style: italic;
}

.site-footer nav {
    justify-content: end;
}

.site-footer small {
    grid-column: 1 / -1;
    color: var(--muted);
    font-size: 0.68rem;
}

@media (max-width: 760px) {
    .site-header,
    main,
    .site-footer {
        width: min(100% - 2rem, 42rem);
    }

    .site-header {
        min-height: 5.5rem;
    }

    .site-nav {
        gap: 1rem;
    }

    .site-nav a {
        font-size: 0.75rem;
    }

    .site-nav .nav-pill {
        padding: 0.6rem 0.7rem;
    }

    .intro {
        padding-top: 5rem;
    }

    .intro h1 {
        max-width: 40rem;
        font-size: clamp(4rem, 14vw, 7rem);
    }

    .route-art {
        right: 0;
        bottom: 1.6rem;
        width: 10rem;
        transform: rotate(-12deg) scale(0.75);
        transform-origin: right center;
    }

    .intro-bottom {
        align-items: start;
        flex-direction: column;
        gap: 1.2rem;
    }

    .content-grid {
        grid-template-columns: 1fr;
        gap: 3rem;
    }

    .sidebar {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        align-items: start;
    }

    .faq {
        grid-column: 1 / -1;
    }

    .site-footer {
        grid-template-columns: 1fr auto;
    }

    .site-footer > p {
        display: none;
    }

    .site-footer nav {
        gap: 1rem;
    }
}

@media (max-width: 500px) {
    .site-header,
    main,
    .site-footer {
        width: min(100% - 1.25rem, 32rem);
    }

    .brand {
        gap: 0.45rem;
    }

    .brand-mark {
        width: 2.25rem;
    }

    .brand-name {
        font-size: 0.88rem;
    }

    .site-nav {
        gap: 0.7rem;
    }

    .site-nav a {
        font-size: 0.68rem;
    }

    .site-nav .nav-pill {
        padding: 0.5rem 0.6rem;
    }

    .site-nav .nav-pill span {
        display: none;
    }

    .intro {
        padding-top: 4rem;
        padding-bottom: 2rem;
    }

    .intro h1 {
        margin-top: 1.2rem;
        font-size: clamp(3.7rem, 16vw, 5rem);
    }

    .intro-bottom p {
        font-size: 0.95rem;
    }

    .route-art {
        display: none;
    }

    .section-heading h2 {
        font-size: 2.3rem;
    }

    .story-header h3 {
        font-size: 2.8rem;
    }

    .garden-art {
        min-height: 17rem;
    }

    .story-list,
    .sidebar {
        grid-template-columns: 1fr;
    }

    .story-card {
        min-height: 14rem;
    }

    .faq {
        grid-column: auto;
    }

    .story-footer {
        align-items: start;
        flex-direction: column;
    }

    .site-footer {
        grid-template-columns: 1fr;
    }

    .site-footer nav {
        justify-content: start;
    }

    .site-footer small {
        grid-column: auto;
    }
}

@media (prefers-reduced-motion: reduce) {
    html {
        scroll-behavior: auto;
    }
}
```

## How the project is put together

### The page has a meaningful outline

The document has one `<main>` for the page's unique content. The featured story is an `<article>` because it can be read and shared independently. The topic list is a `<section>` with a heading. The editor and FAQ are related supporting regions in an `<aside>`.

The featured story's `<header>` contains its title and byline. Its `<footer>` contains topic information and a link to continue reading. These are article regions, not extra page headers or footers.

### The controls work without JavaScript

The navigation and calls to action are regular links to page sections or an email address. The questions use `<details>` and `<summary>`, so the browser provides their open and close behavior. The plus and minus symbols are added with CSS, while the summary remains the actual control label.

### The illustration is part of the stylesheet

The garden scene uses CSS shapes instead of a downloaded image. The `role="img"` and `aria-label` provide a short description for assistive technology. The visible caption is kept in `<figcaption>` and explains the scene for everyone.

### The layout adapts to small screens

The two-column article and sidebar layout becomes one column below 760 pixels. The story cards become one column on narrow screens. The navigation and footer spacing also shrink to avoid horizontal scrolling.

### The colors and type create a recognizable voice

The CSS custom properties near the top hold the paper, ink, coral, and green colors. Change those values to restyle the whole page consistently. Georgia gives the headlines an editorial feel, while the system sans-serif font keeps navigation and supporting details easy to scan.

## Make it your own

1. Change the journal name and the browser title.
2. Rewrite the introduction so it describes a subject you care about.
3. Replace the featured story with an original story of your own.
4. Change the CSS color variables and make sure small text remains readable.
5. Add a new article card with a unique heading, summary, date, and reading time.
6. Add a new FAQ item using a `<details>` and `<summary>` pair.
7. Change the footer links so each one points to a real section on your page.
8. Resize the browser and check that the page does not develop horizontal scrolling.

## Exercises

1. Identify the page header, main navigation, main content, sidebar, and page footer.
2. Explain why the featured story uses `<article>` while the list of stories uses `<section>`.
3. Find the two `<header>` elements in the project and describe what each one introduces.
4. Find the two `<footer>` elements and explain how their content differs.
5. Describe what happens when a reader activates one of the FAQ summaries.
6. Explain why the email link uses `mailto:` and what a visitor needs in order for it to open an email draft.
7. Identify the skip link destination and the `id` that makes the link work.
8. Find the `<time>` values and explain the purpose of the `datetime` attribute.
9. Describe how the CSS grid changes at the 760-pixel and 500-pixel breakpoints.
10. Find one decorative element hidden from assistive technology and explain why it is hidden.
11. Change the featured story's date and update both its visible text and its `datetime` value.
12. Change one color variable and identify all the parts of the page that use it.

## Coding challenges

### Challenge 1 - Publish a new field note

Add a complete article about a place in your town. Include a heading, category, author, `<time>` element, two subheadings, and a short pull quote. Keep the article readable on a phone.

### Challenge 2 - Add a topic filter area

Add a section with at least four topic links, such as food, architecture, parks, or public transport. Give the navigation an accessible name and make each link lead to an existing section or article.

### Challenge 3 - Build a reader guide

Add a new FAQ group with at least four details disclosures. Write summaries that make sense without opening them and answers that are short and useful.

### Challenge 4 - Create a second page

Create an `about.html` page using the same stylesheet. Add a link to it in the main navigation, then add a working link from the new page back to `index.html`.

### Challenge 5 - Make the editorial layout yours

Choose a different subject for the journal and create a consistent design system with four color variables, a display typeface stack, a body typeface stack, and at least two reusable card styles. Keep the semantic structure and keyboard focus styles.

## Project checklist

- The browser title and description match the blog.
- The navigation links lead to real destinations.
- The page has one visible `<main>` element and a clear heading order.
- Each story has a useful title, date, summary, and complete article content.
- The illustration has an accessible description and a visible caption.
- The FAQ opens and closes with keyboard and pointer input.
- Links and summaries show a visible keyboard focus style.
- The content fits a narrow screen without horizontal scrolling.
- All text and examples are original to this project.

| [Previous: Give Page Content Clear Meaning with Semantic HTML](060-give-page-content-clear-meaning-with-semantic-html.md) | [Next: Open Focused Dialogs with HTML](062-open-focused-dialogs-with-html.md) |
| --- | ---: |

## References

- [Structuring content with HTML](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
