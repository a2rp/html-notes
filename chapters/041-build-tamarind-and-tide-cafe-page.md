| [Previous: Pair Terms and Details with Description Lists](040-pair-terms-and-details-with-description-lists.md) | [Next: Create a Personal Hobby Journal](042-create-a-personal-hobby-journal.md) |
| --- | ---: |

# 041 - Build a Coastal Cafe Page for Tamarind and Tide

**Course section:** HTML project

**Prerequisites:** Chapters 001 to 040

**Core idea:** Bring page structure, links, lists, images, and tables together in a complete cafe page with an original menu, illustrated food gallery, opening hours, and visitor information.

## Project brief

Build a one-page website for **Tamarind & Tide**, a fictional coastal cafe with a small menu inspired by sea air, citrus, and South Indian breakfasts. The page should feel like an independent cafe journal, with deep ocean blue, warm sand, soft green, and tangerine details.

The finished page will include:

- A brand header with in-page navigation.
- A welcoming introduction and a link to the menu.
- A three-item menu with prices and short descriptions.
- An original food illustration gallery using inline SVG.
- A table of opening hours.
- A visit section with fictional location and contact details.
- Keyboard focus styles and a layout that adapts to small screens.

The project is one static HTML file. It needs no JavaScript, framework, package installation, external image, or outside service. The SVG drawings are part of the HTML, so the page works offline. You can replace them with local photographs of your own later.

## Choose the visual direction

Tamarind & Tide uses a dark ocean color for its header and hero, a sand-colored page surface for comfortable reading, and tangerine accents inspired by citrus. The illustrations use simple original shapes instead of stock photos.

| Role | Color | Use |
| --- | --- | --- |
| Ocean ink | `#102b3b` | Header, hero, and strong text |
| Deep sea | `#174657` | Hero shading and emphasis |
| Warm sand | `#f5efdf` | Main page surface |
| Sea glass | `#c8ded2` | Soft panels and illustration accents |
| Tangerine | `#e8754c` | Buttons and small highlights |
| Charcoal | `#203038` | Main body text |
| Muted slate | `#64737a` | Supporting text |

The hero artwork and food drawings are inline SVG illustrations. Each drawing has a title and description, and decorative shapes inside it do not need separate descriptions.

## Create the project file

Create a folder named `tamarind-and-tide` and a file inside it named `index.html`:

~~~text
tamarind-and-tide/
|-- index.html
~~~

Copy the complete page from the final section into `index.html`, save it, and open the file in a browser.

## Plan the main page sections

The header links lead to three sections with matching `id` values:

~~~html
<nav aria-label="Main navigation">
    <a href="#menu">Menu</a>
    <a href="#gallery">Food journal</a>
    <a href="#visit">Visit</a>
</nav>

<section id="menu" aria-labelledby="menu-title">
    <h2 id="menu-title">A small menu from the coast</h2>
</section>
~~~

The target `id` must match the fragment after `#` in the link. Use distinct IDs so each navigation link has one clear destination.

## Write a readable menu

Each menu item is an `<article>` because it has its own name, description, and price. The menu is a collection, so a list communicates that the items belong together:

~~~html
<ul class="menu-list">
    <li>
        <article class="menu-item">
            <h3>Coconut cloud appam</h3>
            <p>Soft rice pancakes with a mild coconut and curry-leaf stew.</p>
            <p class="menu-price">₹260</p>
        </article>
    </li>
</ul>
~~~

The example includes just one item. The full page adds two more and keeps each description beside its price.

## Add an image gallery with figure and figcaption

Each SVG illustration is inside a `<figure>`, and its visible caption is in `<figcaption>`:

~~~html
<figure class="food-card">
    <svg viewBox="0 0 360 240" role="img" aria-labelledby="appam-title appam-description">
        <title id="appam-title">Appam and coconut stew</title>
        <desc id="appam-description">A golden rice pancake beside a bowl of coconut stew.</desc>
        <!-- Original illustration shapes go here. -->
    </svg>
    <figcaption>Coconut cloud appam</figcaption>
</figure>
~~~

The `title` and `desc` give the drawing an accessible name and description. The caption appears for all visitors. If you later use a photograph with `<img>`, write `alt` text that tells a person who cannot see it what matters in the image.

## Show opening hours in a table

Opening hours compare days with their times. A table makes those row and column relationships clear:

~~~html
<table>
    <caption>Tamarind &amp; Tide opening hours</caption>
    <thead>
        <tr>
            <th scope="col">Day</th>
            <th scope="col">Hours</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Tuesday to Friday</th>
            <td>8:00 to 17:00</td>
        </tr>
    </tbody>
</table>
~~~

The full table includes the weekend hours and the weekly closing day. Its caption names the table, and the `scope` attributes connect the headings with their row or column values.

## Complete page

Copy this complete HTML document into `tamarind-and-tide/index.html`:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <meta
            name="description"
            content="Tamarind & Tide is a fictional coastal cafe for bright breakfasts and slow afternoons."
        >
        <title>Tamarind &amp; Tide - A little coast in the city</title>
        <style>
            :root {
                color-scheme: light;
                --ocean: #102b3b;
                --deep-sea: #174657;
                --sand: #f5efdf;
                --paper: #fffaf0;
                --sea-glass: #c8ded2;
                --tangerine: #e8754c;
                --charcoal: #203038;
                --slate: #64737a;
                --line: rgba(16, 43, 59, 0.16);
            }

            * {
                box-sizing: border-box;
            }

            html {
                scroll-behavior: smooth;
            }

            body {
                margin: 0;
                background: #dce3dc;
                color: var(--charcoal);
                font-family: Arial, sans-serif;
                line-height: 1.6;
            }

            a {
                color: inherit;
            }

            a:focus-visible {
                outline: 3px solid var(--tangerine);
                outline-offset: 4px;
            }

            .skip-link {
                position: absolute;
                top: 0.75rem;
                left: 0.75rem;
                z-index: 5;
                padding: 0.65rem 0.9rem;
                transform: translateY(-160%);
                background: var(--paper);
                color: var(--ocean);
            }

            .skip-link:focus {
                transform: translateY(0);
            }

            .page-shell {
                width: min(100%, 1440px);
                margin-inline: auto;
                overflow: hidden;
                background: var(--sand);
                box-shadow: 0 1.5rem 5rem rgba(16, 43, 59, 0.14);
            }

            .site-header {
                display: flex;
                min-height: 5.5rem;
                align-items: center;
                justify-content: space-between;
                gap: 1.5rem;
                padding: 1rem clamp(1.25rem, 5vw, 4.5rem);
                background: var(--paper);
                border-bottom: 1px solid var(--line);
            }

            .brand {
                display: inline-flex;
                align-items: center;
                gap: 0.75rem;
                color: var(--ocean);
                font-size: 0.9rem;
                font-weight: 800;
                letter-spacing: 0.09em;
                text-decoration: none;
                text-transform: uppercase;
            }

            .brand-mark {
                display: grid;
                width: 2.5rem;
                aspect-ratio: 1;
                place-items: center;
                border: 1px solid var(--ocean);
                border-radius: 50% 50% 0.5rem 50%;
                background: var(--sea-glass);
                color: var(--ocean);
                font-family: Georgia, serif;
                font-size: 1.2rem;
            }

            .site-nav {
                display: flex;
                flex-wrap: wrap;
                justify-content: flex-end;
                gap: 0.5rem clamp(0.75rem, 2.4vw, 2rem);
            }

            .site-nav a {
                color: var(--ocean);
                font-size: 0.9rem;
                font-weight: 700;
                text-decoration-thickness: 1px;
                text-underline-offset: 0.3rem;
            }

            .site-nav a:hover {
                color: #a5432b;
            }

            .hero {
                position: relative;
                display: grid;
                min-height: 35rem;
                grid-template-columns: minmax(0, 1.05fr) minmax(18rem, 0.95fr);
                align-items: center;
                gap: clamp(2rem, 7vw, 6rem);
                overflow: hidden;
                padding: clamp(3.5rem, 8vw, 7.5rem) clamp(1.5rem, 8vw, 7rem);
                background:
                    radial-gradient(circle, rgba(255, 255, 255, 0.12) 1px, transparent 1.8px) 0 0 / 2rem 2rem,
                    linear-gradient(135deg, var(--ocean), var(--deep-sea));
                color: var(--paper);
            }

            .hero::before {
                position: absolute;
                top: -17rem;
                right: -8rem;
                width: 35rem;
                aspect-ratio: 1;
                border: 1px solid rgba(245, 239, 223, 0.15);
                border-radius: 50%;
                content: "";
                pointer-events: none;
            }

            .hero-copy,
            .hero-art {
                position: relative;
                z-index: 1;
            }

            .eyebrow {
                margin: 0 0 1rem;
                color: var(--tangerine);
                font-size: 0.75rem;
                font-weight: 800;
                letter-spacing: 0.16em;
                text-transform: uppercase;
            }

            .hero h1 {
                max-width: 12ch;
                margin: 0;
                font-family: Georgia, serif;
                font-size: clamp(3rem, 7vw, 6.5rem);
                font-weight: 500;
                letter-spacing: -0.06em;
                line-height: 0.96;
            }

            .hero-description {
                max-width: 34rem;
                margin: 1.5rem 0 0;
                color: #e5ece7;
                font-size: clamp(1rem, 1.6vw, 1.2rem);
            }

            .hero-actions {
                display: flex;
                flex-wrap: wrap;
                gap: 0.75rem;
                margin-top: 2rem;
            }

            .button {
                display: inline-flex;
                min-height: 2.9rem;
                align-items: center;
                justify-content: center;
                padding: 0.7rem 1rem;
                border: 1px solid var(--paper);
                border-radius: 999px;
                font-weight: 700;
                text-decoration: none;
            }

            .button-primary {
                border-color: var(--tangerine);
                background: var(--tangerine);
                color: #142d35;
            }

            .button-secondary {
                color: var(--paper);
            }

            .button:hover {
                transform: translateY(-2px);
            }

            .hero-art {
                width: min(100%, 31rem);
                justify-self: center;
                margin: 0;
                padding: 1rem;
                border: 1px solid rgba(245, 239, 223, 0.28);
                border-radius: 48% 48% 1.5rem 1.5rem;
                background: rgba(245, 239, 223, 0.08);
            }

            .hero-art svg {
                display: block;
                width: 100%;
                height: auto;
            }

            .hero-art figcaption {
                padding: 0.75rem 0.5rem 0.25rem;
                color: #e5ece7;
                font-size: 0.82rem;
                letter-spacing: 0.04em;
                text-align: center;
            }

            .section-shell {
                padding: clamp(3.5rem, 8vw, 7rem) clamp(1.5rem, 8vw, 7rem);
            }

            .section-heading {
                display: flex;
                align-items: end;
                justify-content: space-between;
                gap: 1.5rem;
                margin-bottom: 2rem;
                border-bottom: 1px solid var(--line);
                padding-bottom: 1.25rem;
            }

            .section-heading h2 {
                max-width: 16ch;
                margin: 0;
                color: var(--ocean);
                font-family: Georgia, serif;
                font-size: clamp(2rem, 4vw, 3.5rem);
                font-weight: 500;
                letter-spacing: -0.045em;
                line-height: 1.05;
            }

            .section-heading p {
                max-width: 24rem;
                margin: 0;
                color: var(--slate);
            }

            .menu-section {
                background: var(--sand);
            }

            .menu-list {
                display: grid;
                grid-template-columns: repeat(3, minmax(0, 1fr));
                gap: 1rem;
                margin: 0;
                padding: 0;
                list-style: none;
            }

            .menu-item {
                display: flex;
                min-height: 15rem;
                flex-direction: column;
                padding: clamp(1.25rem, 2.5vw, 2rem);
                border: 1px solid var(--line);
                border-radius: 1.25rem;
                background: var(--paper);
                transition: transform 180ms ease, box-shadow 180ms ease;
            }

            .menu-item:hover {
                transform: translateY(-4px);
                box-shadow: 0 1rem 2rem rgba(16, 43, 59, 0.1);
            }

            .menu-number {
                margin: 0 0 1rem;
                color: #a5432b;
                font-size: 0.72rem;
                font-weight: 800;
                letter-spacing: 0.15em;
                text-transform: uppercase;
            }

            .menu-item h3 {
                margin: 0;
                color: var(--ocean);
                font-family: Georgia, serif;
                font-size: 1.5rem;
                font-weight: 600;
                line-height: 1.15;
            }

            .menu-item p {
                color: var(--slate);
            }

            .menu-price {
                margin: auto 0 0;
                color: var(--ocean) !important;
                font-weight: 800;
            }

            .gallery-section {
                background: var(--sea-glass);
            }

            .food-gallery {
                display: grid;
                grid-template-columns: repeat(3, minmax(0, 1fr));
                gap: 1rem;
                margin: 0;
                padding: 0;
                list-style: none;
            }

            .food-card {
                overflow: hidden;
                margin: 0;
                border: 1px solid rgba(16, 43, 59, 0.16);
                border-radius: 1.25rem;
                background: var(--paper);
            }

            .food-card svg {
                display: block;
                width: 100%;
                height: auto;
                background: #eadfca;
                transition: transform 220ms ease;
            }

            .food-card:hover svg {
                transform: scale(1.025);
            }

            .food-card figcaption {
                padding: 1rem 1.1rem 1.2rem;
                color: var(--ocean);
                font-weight: 700;
            }

            .visit-section {
                display: grid;
                grid-template-columns: minmax(0, 1fr) minmax(18rem, 0.8fr);
                gap: clamp(2rem, 6vw, 5rem);
                background: var(--paper);
            }

            .visit-copy h2 {
                margin: 0 0 1rem;
                color: var(--ocean);
                font-family: Georgia, serif;
                font-size: clamp(2.25rem, 4.5vw, 4rem);
                font-weight: 500;
                letter-spacing: -0.05em;
                line-height: 1;
            }

            .visit-copy p {
                max-width: 38rem;
                color: var(--slate);
            }

            address {
                margin-top: 1.25rem;
                font-style: normal;
            }

            .hours-card {
                align-self: start;
                padding: clamp(1.25rem, 3vw, 2rem);
                border: 1px solid var(--line);
                border-radius: 1.25rem;
                background: var(--sand);
            }

            .hours-card h3 {
                margin: 0 0 0.75rem;
                color: var(--ocean);
                font-family: Georgia, serif;
                font-size: 1.6rem;
            }

            .hours-table {
                width: 100%;
                border-collapse: collapse;
            }

            .hours-table caption {
                margin-bottom: 0.75rem;
                color: var(--slate);
                text-align: left;
            }

            .hours-table th,
            .hours-table td {
                padding: 0.7rem 0;
                border-bottom: 1px solid var(--line);
                text-align: left;
                vertical-align: top;
            }

            .hours-table th {
                padding-right: 1rem;
                color: var(--ocean);
            }

            .hours-table tr:last-child th,
            .hours-table tr:last-child td {
                border-bottom: 0;
            }

            .hours-note {
                margin-bottom: 0;
                color: var(--slate);
                font-size: 0.9rem;
            }

            .visit-link {
                display: inline-flex;
                margin-top: 1rem;
                color: #8b3d29;
                font-weight: 800;
                text-underline-offset: 0.25rem;
            }

            .site-footer {
                display: flex;
                flex-wrap: wrap;
                align-items: center;
                justify-content: space-between;
                gap: 1rem;
                padding: 1.5rem clamp(1.5rem, 8vw, 7rem);
                background: var(--ocean);
                color: var(--paper);
            }

            .site-footer p {
                margin: 0;
            }

            .site-footer a {
                color: var(--paper);
                text-underline-offset: 0.25rem;
            }

            @media (max-width: 800px) {
                .hero {
                    min-height: 0;
                    grid-template-columns: 1fr;
                }

                .hero-art {
                    width: min(100%, 26rem);
                }

                .menu-list,
                .food-gallery {
                    grid-template-columns: 1fr 1fr;
                }

                .visit-section {
                    grid-template-columns: 1fr;
                }
            }

            @media (max-width: 560px) {
                .site-header {
                    align-items: flex-start;
                    flex-direction: column;
                }

                .site-nav {
                    justify-content: flex-start;
                }

                .section-heading {
                    align-items: flex-start;
                    flex-direction: column;
                }

                .menu-list,
                .food-gallery {
                    grid-template-columns: 1fr;
                }

                .menu-item {
                    min-height: 12rem;
                }
            }

            @media (prefers-reduced-motion: reduce) {
                html {
                    scroll-behavior: auto;
                }

                *,
                *::before,
                *::after {
                    scroll-behavior: auto !important;
                    transition-duration: 0.01ms !important;
                }
            }
        </style>
    </head>
    <body>
        <div class="page-shell" id="top">
            <a class="skip-link" href="#main-content">Skip to main content</a>

            <header class="site-header">
                <a class="brand" href="#top" aria-label="Tamarind and Tide home">
                    <span class="brand-mark" aria-hidden="true">T</span>
                    <span>Tamarind &amp; Tide</span>
                </a>

                <nav class="site-nav" aria-label="Main navigation">
                    <a href="#menu">Menu</a>
                    <a href="#gallery">Food journal</a>
                    <a href="#visit">Visit</a>
                </nav>
            </header>

            <main id="main-content">
                <section class="hero" aria-labelledby="page-title">
                    <div class="hero-copy">
                        <p class="eyebrow">A coastal kitchen in the city</p>
                        <h1 id="page-title">Bright mornings. Slow afternoons.</h1>
                        <p class="hero-description">
                            A small, fictional cafe for crisp appam, citrus coolers, and one more story before you go.
                        </p>
                        <div class="hero-actions">
                            <a class="button button-primary" href="#menu">See the menu</a>
                            <a class="button button-secondary" href="#visit">Plan a visit</a>
                        </div>
                    </div>

                    <figure class="hero-art">
                        <svg viewBox="0 0 480 360" role="img" aria-labelledby="hero-art-title hero-art-desc">
                            <title id="hero-art-title">A coastal breakfast illustration</title>
                            <desc id="hero-art-desc">A pale plate with a golden appam, green leaves, and a small bowl of coconut stew.</desc>
                            <circle cx="240" cy="180" r="150" fill="#c8ded2" />
                            <circle cx="240" cy="180" r="122" fill="#fffaf0" />
                            <ellipse cx="230" cy="204" rx="96" ry="68" fill="#d9a95b" />
                            <ellipse cx="230" cy="195" rx="78" ry="51" fill="#f1cc83" />
                            <circle cx="350" cy="217" r="43" fill="#e7e0cc" />
                            <circle cx="350" cy="217" r="31" fill="#f2ead6" />
                            <path d="M326 217c12-17 34-18 48-3-9 21-32 27-48 3Z" fill="#d8b768" />
                            <path d="M95 107c35-33 70-27 83 3-30 25-62 26-83-3Z" fill="#60876d" />
                            <path d="M116 111c18-4 37-1 55 5" fill="none" stroke="#345d49" stroke-width="4" />
                            <path d="M275 92c26-25 58-18 67 6-22 19-48 17-67-6Z" fill="#7f9d70" />
                            <path d="M290 97c16-4 29-2 43 3" fill="none" stroke="#496a4d" stroke-width="3" />
                            <circle cx="147" cy="252" r="13" fill="#e8754c" />
                            <circle cx="171" cy="266" r="9" fill="#e5bd62" />
                        </svg>
                        <figcaption>Made slowly, served while warm.</figcaption>
                    </figure>
                </section>

                <section class="section-shell menu-section" id="menu" aria-labelledby="menu-title">
                    <div class="section-heading">
                        <div>
                            <p class="eyebrow">01 / The kitchen</p>
                            <h2 id="menu-title">A small menu from the coast.</h2>
                        </div>
                        <p>Three bright plates, made in small batches and served all morning.</p>
                    </div>

                    <ul class="menu-list">
                        <li>
                            <article class="menu-item">
                                <p class="menu-number">01 / Breakfast</p>
                                <h3>Coconut cloud appam</h3>
                                <p>Soft rice pancakes with a mild coconut and curry-leaf stew.</p>
                                <p class="menu-price">₹260</p>
                            </article>
                        </li>
                        <li>
                            <article class="menu-item">
                                <p class="menu-number">02 / All day</p>
                                <h3>Charred banana toast</h3>
                                <p>Warm sourdough, roasted banana, pepper honey, and sea salt.</p>
                                <p class="menu-price">₹220</p>
                            </article>
                        </li>
                        <li>
                            <article class="menu-item">
                                <p class="menu-number">03 / From the bar</p>
                                <h3>Ginger lime soda</h3>
                                <p>Fresh lime, gentle ginger, sparkling water, and mint.</p>
                                <p class="menu-price">₹150</p>
                            </article>
                        </li>
                    </ul>
                </section>

                <section class="section-shell gallery-section" id="gallery" aria-labelledby="gallery-title">
                    <div class="section-heading">
                        <div>
                            <p class="eyebrow">02 / From the pass</p>
                            <h2 id="gallery-title">A closer look at the table.</h2>
                        </div>
                        <p>Original vector drawings keep this learning project self-contained.</p>
                    </div>

                    <div class="food-gallery">
                        <figure class="food-card">
                            <svg viewBox="0 0 360 240" role="img" aria-labelledby="appam-title appam-desc">
                                <title id="appam-title">Coconut cloud appam</title>
                                <desc id="appam-desc">A golden pancake beside a small bowl of coconut stew.</desc>
                                <rect width="360" height="240" fill="#e7ddc9" />
                                <circle cx="172" cy="120" r="88" fill="#fffaf0" />
                                <ellipse cx="163" cy="130" rx="57" ry="42" fill="#d59e4c" />
                                <ellipse cx="163" cy="121" rx="43" ry="31" fill="#f2cf88" />
                                <circle cx="258" cy="151" r="28" fill="#f8f2e5" />
                                <circle cx="258" cy="151" r="20" fill="#ddd0ac" />
                                <path d="M238 151c9-12 22-14 39-5-4 15-23 21-39 5Z" fill="#698869" />
                            </svg>
                            <figcaption>Coconut cloud appam</figcaption>
                        </figure>

                        <figure class="food-card">
                            <svg viewBox="0 0 360 240" role="img" aria-labelledby="toast-title toast-desc">
                                <title id="toast-title">Charred banana toast</title>
                                <desc id="toast-desc">A slice of toast topped with banana, honey, and small green leaves.</desc>
                                <rect width="360" height="240" fill="#d8e1d5" />
                                <rect x="78" y="54" width="205" height="137" rx="31" fill="#a8623e" transform="rotate(-7 180 122)" />
                                <rect x="91" y="67" width="179" height="111" rx="23" fill="#e7b86c" transform="rotate(-7 180 122)" />
                                <path d="M119 127c21-37 45-38 66-2s45 34 67-3" fill="none" stroke="#f7e3a6" stroke-width="21" stroke-linecap="round" />
                                <path d="M126 126c21-30 43-29 59 0 20 31 44 27 61-3" fill="none" stroke="#f4cd70" stroke-width="13" stroke-linecap="round" />
                                <path d="M138 88c18-19 40-17 48 1-18 14-37 13-48-1Z" fill="#63805b" />
                                <path d="M195 151c15-16 33-13 38 2-14 12-28 11-38-2Z" fill="#63805b" />
                            </svg>
                            <figcaption>Charred banana toast</figcaption>
                        </figure>

                        <figure class="food-card">
                            <svg viewBox="0 0 360 240" role="img" aria-labelledby="soda-title soda-desc">
                                <title id="soda-title">Ginger lime soda</title>
                                <desc id="soda-desc">A tall glass of pale lime soda with a citrus slice and mint leaves.</desc>
                                <rect width="360" height="240" fill="#efd9c3" />
                                <path d="M121 54h118l-13 143h-92L121 54Z" fill="#f9f5df" stroke="#aac9b0" stroke-width="7" />
                                <path d="M131 111h98l-7 75h-84l-7-75Z" fill="#c8e0b6" />
                                <path d="m174 45 47-28" fill="none" stroke="#e8754c" stroke-width="8" stroke-linecap="round" />
                                <circle cx="236" cy="83" r="28" fill="#edc85d" />
                                <circle cx="236" cy="83" r="17" fill="#f8e59b" />
                                <path d="M210 100c15-19 31-20 47-4" fill="none" stroke="#fff9dd" stroke-width="4" />
                                <path d="M110 147c18-20 35-18 43 2-16 15-32 14-43-2Z" fill="#668766" />
                                <path d="M208 128c12-16 27-15 33 1-12 12-25 12-33-1Z" fill="#779772" />
                                <circle cx="165" cy="129" r="4" fill="#fffaf0" />
                                <circle cx="198" cy="154" r="5" fill="#fffaf0" />
                            </svg>
                            <figcaption>Ginger lime soda</figcaption>
                        </figure>
                    </div>
                </section>

                <section class="section-shell visit-section" id="visit" aria-labelledby="visit-title">
                    <div class="visit-copy">
                        <p class="eyebrow">03 / Find your way</p>
                        <h2 id="visit-title">Come as you are. Stay for the breeze.</h2>
                        <p>
                            Tamarind &amp; Tide is a fictional cafe for this HTML project. The address and contact details below are examples.
                        </p>
                        <address>
                            7 Saltwind Lane<br>
                            Lantern Bay, Kerala
                        </address>
                        <a class="visit-link" href="mailto:hello@tamarindandtide.example">
                            Email the cafe
                        </a>
                    </div>

                    <aside class="hours-card" aria-labelledby="hours-title">
                        <p class="eyebrow">A little planning</p>
                        <h3 id="hours-title">Opening hours</h3>
                        <table class="hours-table">
                            <caption>Tamarind &amp; Tide opening hours</caption>
                            <thead>
                                <tr>
                                    <th scope="col">Day</th>
                                    <th scope="col">Hours</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr>
                                    <th scope="row">Tuesday to Friday</th>
                                    <td>8:00 to 17:00</td>
                                </tr>
                                <tr>
                                    <th scope="row">Saturday and Sunday</th>
                                    <td>8:00 to 18:00</td>
                                </tr>
                                <tr>
                                    <th scope="row">Monday</th>
                                    <td>Closed</td>
                                </tr>
                            </tbody>
                        </table>
                        <p class="hours-note">Example hours for a fictional cafe.</p>
                    </aside>
                </section>
            </main>

            <footer class="site-footer">
                <p>Tamarind &amp; Tide / A fictional HTML learning project.</p>
                <a href="#top">Back to the beginning</a>
            </footer>
        </div>
    </body>
</html>
~~~

## Understand the finished page

- `header` contains the brand and in-page navigation.
- `main` contains the page's unique content.
- The hero has one main heading and links to useful sections.
- Each menu entry is an article inside an unordered list.
- The gallery uses `figure`, `svg`, and `figcaption` for original food artwork.
- The visit section has an `address` element for example contact details.
- The opening hours use a captioned table with row and column headings.
- Each navigation link points to a section with the matching `id`.
- The page uses a skip link, visible keyboard focus, and reduced-motion styles.
- All page artwork is included in the HTML, so it has no external asset dependency.

## Make it your own

- Rename the fictional cafe and update the header, page title, and description together.
- Create a different visual direction with a palette of your choice.
- Replace the three menu items and adjust their prices and descriptions.
- Draw a new food illustration by changing the shapes inside one SVG.
- Replace an SVG with a local photo you have permission to use. Give the image a concise, useful `alt` value.
- Change the opening hours and keep the day labels paired with the correct times.
- Add a new section with an `id` and a matching navigation link.
- Resize the browser and check that the menu, gallery, and visit sections work on a narrow screen.
- Use the Tab key to check every link and confirm that focus is easy to see.

## Project checklist

- The file has a doctype, language, character encoding, viewport, and useful page title.
- The page has one clear `h1` and a sensible heading structure.
- The menu groups related items and keeps each price with its description.
- Each gallery drawing has an accessible name and a visible caption.
- The opening-hours table has a caption and correctly scoped headings.
- Every navigation link points to an existing section ID.
- The fictional cafe and contact details are identified as examples.
- The layout adapts to narrow screens and keyboard focus is visible.
- No outside image, script, package, or service is needed to open the page.

| [Previous: Pair Terms and Details with Description Lists](040-pair-terms-and-details-with-description-lists.md) | [Next: Create a Personal Hobby Journal](042-create-a-personal-hobby-journal.md) |
| --- | ---: |

## References

- [HTML semantic elements](https://developer.mozilla.org/en-US/docs/Glossary/Semantics)
