| [Previous: Connect HTML Pages to CSS Stylesheets](018-connect-html-pages-to-css-stylesheets.md) | [Next: Connect Pages with Clear HTML Links](020-connect-pages-with-clear-html-links.md) |
| --- | ---: |

# 019 - Build a Home for Original Words

**Course section:** HTML project

**Prerequisites:** Chapters 001 to 018

**Core idea:** Combine semantic HTML and CSS in a complete, responsive quote archive. Organize original lines with headings, `blockquote`, `cite`, and working in-page links.

## Project brief

Build a one-page website for **Small Signal**, a fictional collection of short original lines for ordinary days. The page should feel like a small independent print journal: confident cobalt, warm paper, coral details, large editorial type, and plenty of breathing room.

The finished page will include:

- A compact header with working links to page sections.
- A prominent original quote on the hero panel.
- A small archive of four original lines with topic labels.
- A reader-notes section with clearly labeled demo content.
- A call-to-action that returns visitors to the quote archive.
- A footer that identifies the site as a fictional learning project.
- Layout and focus styles that work on phones and with a keyboard.

All quote text in this project is original and written for this example. The page is a static HTML document. It needs no JavaScript, image download, framework, package install, or outside service.

## Choose a visual direction

Small Signal borrows the rhythm of a printed journal, then gives it a bright digital color palette. Cobalt holds the hero together, paper-colored panels keep long text comfortable to read, and coral and yellow add small moments of emphasis.

| Role | Color | Use |
| --- | --- | --- |
| Cobalt | `#2346c7` | Main hero panel and emphasis |
| Deep ink | `#17191e` | Main text and footer |
| Warm paper | `#f6f1e4` | Page and quote cards |
| Coral | `#ff765d` | Brand mark and small accents |
| Soft yellow | `#f6cb62` | Reader-notes section |
| Muted ink | `#666b73` | Supporting text |

The hero uses a large outlined circle and a subtle dot pattern made with CSS gradients. These shapes are decoration, so the HTML marks them as hidden from assistive technology.

## Create the project file

Create a folder named `small-signal` and create one file inside it named `index.html`:

~~~text
small-signal/
|-- index.html
~~~

Put the complete page from the final section into `index.html`, save it, and open the file in a browser. Everything needed for the page is included in this one file.

## Use quotation elements for meaning

The `blockquote` element marks a longer quotation. The `cite` element can identify the title or source of the creative work. A `figure` groups the quotation with its caption:

~~~html
<figure>
    <blockquote>
        <p>Begin with the part you can make honest.</p>
    </blockquote>
    <figcaption><cite>Small Signal Studio, Note 01</cite></figcaption>
</figure>
~~~

This project uses its own fictional studio label for original lines. The `cite` text is part of the page's creative content, not a link to an outside source. A shorter inline quotation can use `q`:

~~~html
<p>The note on the door said, <q>Leave room for a slower morning.</q></p>
~~~

Use `q` when the quotation belongs naturally inside a sentence. Use `blockquote` when the quotation is a standalone passage.

## Build sections that navigation can reach

Each navigation link points to an `id` on a section. For example, `href="#archive"` leads to `id="archive"`:

~~~html
<nav aria-label="Main navigation">
    <a href="#today">Today's line</a>
    <a href="#archive">The archive</a>
    <a href="#reader-notes">Reader notes</a>
</nav>

<section id="archive" aria-labelledby="archive-title">
    <h2 id="archive-title">Lines to return to</h2>
</section>
~~~

The `aria-labelledby` value refers to the ID of the section's visible heading. This makes the section's purpose clearer to assistive technology.

## Keep the page's text original

The full page below uses lines written for this project, such as:

~~~text
You do not have to see the whole road to take a careful first step.
~~~

Write your own lines if you customize the archive. Add your own short topic labels and keep each heading connected to the content below it. The reader notes are marked as demo text so they are not mistaken for real reviews.

## Complete page

Copy this code into `small-signal/index.html`, save the file, and open it in a browser:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <meta
            name="description"
            content="Small Signal is a fictional archive of original lines for ordinary days."
        >
        <title>Small Signal - Words for ordinary days</title>
        <style>
            :root {
                color-scheme: light;
                --paper: #f6f1e4;
                --paper-light: #fffdf7;
                --ink: #17191e;
                --muted: #666b73;
                --blue: #2346c7;
                --blue-deep: #182f92;
                --coral: #ff765d;
                --yellow: #f6cb62;
                --line: rgba(23, 25, 30, 0.16);
            }

            * {
                box-sizing: border-box;
            }

            html {
                scroll-behavior: smooth;
            }

            body {
                margin: 0;
                background: #dedbd2;
                color: var(--ink);
                font-family: Arial, sans-serif;
                line-height: 1.6;
            }

            a {
                color: inherit;
            }

            a:focus-visible {
                outline: 3px solid var(--coral);
                outline-offset: 5px;
            }

            .skip-link {
                position: absolute;
                top: 10px;
                left: 10px;
                z-index: 5;
                padding: 10px 14px;
                transform: translateY(-160%);
                background: var(--paper-light);
                color: var(--ink);
            }

            .skip-link:focus {
                transform: translateY(0);
            }

            .page-shell {
                width: min(100%, 1440px);
                margin-inline: auto;
                overflow: hidden;
                background: var(--paper);
                box-shadow: 0 20px 70px rgba(23, 25, 30, 0.12);
            }

            .site-header {
                display: flex;
                min-height: 84px;
                align-items: center;
                justify-content: space-between;
                gap: 24px;
                padding: 16px clamp(20px, 5vw, 76px);
                border-bottom: 1px solid var(--line);
            }

            .brand {
                display: inline-flex;
                align-items: center;
                gap: 12px;
                color: var(--ink);
                font-size: 0.9rem;
                font-weight: 800;
                letter-spacing: 0.08em;
                text-decoration: none;
                text-transform: uppercase;
            }

            .brand-mark {
                display: grid;
                width: 38px;
                aspect-ratio: 1;
                place-items: center;
                border-radius: 12px 12px 12px 3px;
                background: var(--coral);
                color: var(--ink);
                font-family: Georgia, serif;
                font-size: 1.25rem;
                font-weight: 700;
                letter-spacing: 0;
            }

            .site-nav {
                display: flex;
                flex-wrap: wrap;
                justify-content: flex-end;
                gap: 8px clamp(14px, 2.4vw, 34px);
            }

            .site-nav a {
                color: #42454d;
                font-size: 0.88rem;
                font-weight: 700;
                text-decoration-thickness: 1px;
                text-underline-offset: 5px;
            }

            .site-nav a:hover {
                color: var(--blue);
            }

            .hero {
                position: relative;
                display: grid;
                min-height: 590px;
                grid-template-columns: minmax(0, 1.1fr) minmax(300px, 0.9fr);
                align-items: center;
                gap: clamp(36px, 7vw, 108px);
                overflow: hidden;
                padding: clamp(56px, 9vw, 128px) clamp(24px, 8vw, 118px);
                background:
                    radial-gradient(circle, rgba(255, 255, 255, 0.2) 1px, transparent 1.7px) 0 0 / 28px 28px,
                    linear-gradient(135deg, var(--blue) 0%, var(--blue-deep) 100%);
                color: var(--paper-light);
            }

            .hero::before {
                position: absolute;
                top: -215px;
                right: -95px;
                width: 510px;
                aspect-ratio: 1;
                border: 1px solid rgba(255, 255, 255, 0.19);
                border-radius: 50%;
                content: "";
                pointer-events: none;
            }

            .hero-copy,
            .feature-note {
                position: relative;
                z-index: 1;
            }

            .eyebrow,
            .note-label,
            .card-index {
                margin: 0;
                font-size: 0.7rem;
                font-weight: 800;
                letter-spacing: 0.17em;
                text-transform: uppercase;
            }

            .hero .eyebrow {
                color: #d9e0ff;
            }

            h1,
            h2,
            h3,
            p {
                margin-top: 0;
            }

            h1,
            h2,
            .quote-card blockquote {
                font-family: Georgia, "Times New Roman", serif;
                font-weight: 500;
            }

            h1 {
                max-width: 720px;
                margin-bottom: 22px;
                font-size: clamp(3.2rem, 7.3vw, 7.1rem);
                letter-spacing: -0.075em;
                line-height: 0.98;
            }

            h1 span {
                color: var(--yellow);
                font-style: italic;
            }

            .hero-description {
                max-width: 460px;
                margin-bottom: 28px;
                color: #e2e6ff;
                font-size: clamp(1rem, 1.5vw, 1.15rem);
            }

            .hero-link {
                display: inline-flex;
                min-height: 48px;
                align-items: center;
                justify-content: center;
                padding: 10px 18px;
                border: 1px solid rgba(255, 255, 255, 0.62);
                border-radius: 999px;
                color: white;
                font-size: 0.9rem;
                font-weight: 700;
                text-decoration: none;
                transition:
                    background-color 160ms ease,
                    color 160ms ease,
                    transform 160ms ease;
            }

            .hero-link:hover {
                transform: translateY(-2px);
                background: var(--paper-light);
                color: var(--blue-deep);
            }

            .feature-note {
                width: min(100%, 430px);
                justify-self: end;
                padding: clamp(24px, 4vw, 46px);
                border-radius: 4px 36px 4px 36px;
                background: var(--paper-light);
                box-shadow: 14px 18px 0 rgba(12, 25, 92, 0.32);
                color: var(--ink);
                transition: transform 180ms ease;
            }

            .feature-note:hover {
                transform: translateY(-5px) rotate(0.5deg);
            }

            .feature-note::before {
                display: block;
                height: 72px;
                color: var(--coral);
                content: "“";
                font-family: Georgia, "Times New Roman", serif;
                font-size: 7rem;
                line-height: 1;
            }

            .note-label {
                color: var(--blue);
            }

            .feature-note blockquote {
                margin: 20px 0 28px;
                font-family: Georgia, "Times New Roman", serif;
                font-size: clamp(1.7rem, 3vw, 2.5rem);
                letter-spacing: -0.04em;
                line-height: 1.18;
            }

            .feature-note figcaption {
                padding-top: 16px;
                border-top: 1px solid var(--line);
                color: var(--muted);
                font-size: 0.78rem;
                font-weight: 700;
                letter-spacing: 0.08em;
                text-transform: uppercase;
            }

            .archive-section {
                padding: clamp(64px, 9vw, 118px) clamp(24px, 8vw, 118px);
            }

            .section-heading {
                display: flex;
                align-items: end;
                justify-content: space-between;
                gap: 24px;
                margin-bottom: 30px;
            }

            .section-heading .eyebrow {
                margin-bottom: 10px;
                color: var(--blue);
            }

            h2 {
                margin-bottom: 0;
                font-size: clamp(2.2rem, 4.8vw, 4.4rem);
                letter-spacing: -0.065em;
                line-height: 1.02;
            }

            .section-aside {
                max-width: 260px;
                margin-bottom: 3px;
                color: var(--muted);
                font-size: 0.92rem;
            }

            .quote-grid {
                display: grid;
                grid-template-columns: repeat(2, minmax(0, 1fr));
                gap: 16px;
            }

            .quote-card {
                display: flex;
                min-height: 265px;
                flex-direction: column;
                justify-content: space-between;
                padding: clamp(22px, 3.5vw, 38px);
                border: 1px solid var(--line);
                border-radius: 4px 28px 4px 4px;
                background: var(--paper-light);
                transition:
                    transform 180ms ease,
                    box-shadow 180ms ease;
            }

            .quote-card:hover {
                transform: translateY(-4px);
                box-shadow: 0 14px 28px rgba(23, 25, 30, 0.09);
            }

            .quote-card:nth-child(2) {
                border-color: var(--blue);
                background: var(--blue);
                color: white;
            }

            .quote-card:nth-child(2) .card-index,
            .quote-card:nth-child(2) figcaption {
                color: #e0e5ff;
            }

            .card-index {
                color: var(--blue);
            }

            .quote-card figure {
                margin: 34px 0 0;
            }

            .quote-card blockquote {
                margin: 0 0 24px;
                font-size: clamp(1.6rem, 2.7vw, 2.35rem);
                letter-spacing: -0.045em;
                line-height: 1.17;
            }

            .quote-card figcaption {
                color: var(--muted);
                font-size: 0.75rem;
                font-weight: 700;
                letter-spacing: 0.09em;
                text-transform: uppercase;
            }

            .reader-section {
                display: grid;
                grid-template-columns: minmax(220px, 0.75fr) minmax(0, 1.25fr);
                gap: clamp(30px, 7vw, 96px);
                padding: clamp(52px, 7vw, 94px) clamp(24px, 8vw, 118px);
                background: var(--yellow);
            }

            .reader-section .eyebrow {
                margin-bottom: 12px;
                color: #5b4511;
            }

            .reader-intro h2 {
                margin-bottom: 18px;
            }

            .reader-intro p:last-child {
                max-width: 330px;
                margin-bottom: 0;
                color: #514620;
            }

            .reader-list {
                display: grid;
                gap: 12px;
            }

            .reader-note {
                margin: 0;
                padding: 22px 24px;
                border: 1px solid rgba(23, 25, 30, 0.2);
                border-radius: 3px 20px 3px 3px;
                background: rgba(255, 253, 247, 0.63);
            }

            .reader-note blockquote {
                margin: 0 0 10px;
                font-family: Georgia, "Times New Roman", serif;
                font-size: 1.2rem;
                line-height: 1.35;
            }

            .reader-note figcaption {
                color: #5b4511;
                font-size: 0.73rem;
                font-weight: 800;
                letter-spacing: 0.1em;
                text-transform: uppercase;
            }

            .closing-section {
                display: flex;
                align-items: center;
                justify-content: space-between;
                gap: 28px;
                padding: clamp(48px, 7vw, 86px) clamp(24px, 8vw, 118px);
                background: var(--coral);
            }

            .closing-section .eyebrow {
                margin-bottom: 8px;
                color: #4c2721;
            }

            .closing-section h2 {
                max-width: 690px;
            }

            .closing-link {
                display: inline-flex;
                min-height: 50px;
                flex: 0 0 auto;
                align-items: center;
                justify-content: center;
                padding: 10px 19px;
                border: 1px solid var(--ink);
                border-radius: 999px;
                background: var(--ink);
                color: white;
                font-size: 0.88rem;
                font-weight: 700;
                text-decoration: none;
                transition:
                    background-color 160ms ease,
                    color 160ms ease,
                    transform 160ms ease;
            }

            .closing-link:hover {
                transform: translateY(-2px);
                background: transparent;
                color: var(--ink);
            }

            .site-footer {
                display: flex;
                align-items: center;
                justify-content: space-between;
                gap: 20px;
                padding: 24px clamp(24px, 8vw, 118px);
                background: var(--ink);
                color: #f6f1e4;
                font-size: 0.82rem;
            }

            .site-footer p {
                margin: 0;
            }

            .site-footer a {
                color: #f6cb62;
                text-underline-offset: 4px;
            }

            @media (max-width: 820px) {
                .hero {
                    min-height: 0;
                    grid-template-columns: 1fr;
                    gap: 52px;
                }

                .feature-note {
                    width: min(100%, 560px);
                    justify-self: start;
                }

                .reader-section {
                    grid-template-columns: 1fr;
                }

                .reader-intro p:last-child {
                    max-width: 560px;
                }
            }

            @media (max-width: 600px) {
                .site-header {
                    align-items: flex-start;
                    flex-direction: column;
                    gap: 16px;
                    padding-block: 18px;
                }

                .site-nav {
                    justify-content: flex-start;
                    gap: 8px 18px;
                }

                .hero {
                    padding-block: 68px;
                }

                .hero::before {
                    top: -280px;
                    right: -240px;
                }

                .section-heading,
                .closing-section,
                .site-footer {
                    align-items: flex-start;
                    flex-direction: column;
                }

                .quote-grid {
                    grid-template-columns: 1fr;
                }

                .quote-card {
                    min-height: 225px;
                }

                .section-aside {
                    margin-bottom: 0;
                }
            }

            @media (prefers-reduced-motion: reduce) {
                html {
                    scroll-behavior: auto;
                }

                *,
                *::before,
                *::after {
                    transition-duration: 0.01ms !important;
                }
            }
        </style>
    </head>
    <body>
        <a class="skip-link" href="#main-content">Skip to content</a>

        <div class="page-shell" id="top">
            <header class="site-header">
                <a class="brand" href="#top" aria-label="Small Signal home">
                    <span class="brand-mark" aria-hidden="true">S</span>
                    <span>Small Signal</span>
                </a>

                <nav class="site-nav" aria-label="Main navigation">
                    <a href="#today">Today's line</a>
                    <a href="#archive">The archive</a>
                    <a href="#reader-notes">Reader notes</a>
                </nav>
            </header>

            <main id="main-content">
                <section class="hero" id="today" aria-labelledby="page-title">
                    <div class="hero-copy">
                        <p class="eyebrow">Volume 01 / Notes for ordinary days</p>
                        <h1 id="page-title">A little light for the <span>long way.</span></h1>
                        <p class="hero-description">
                            Small Signal is a pocket-sized archive of original words about beginning,
                            noticing, and carrying on.
                        </p>
                        <a class="hero-link" href="#archive">Find a line to keep</a>
                    </div>

                    <figure class="feature-note">
                        <p class="note-label">Today's small signal / 001</p>
                        <blockquote>
                            You do not have to see the whole road to take a careful first step.
                        </blockquote>
                        <figcaption><cite>Small Signal Studio, First Light</cite></figcaption>
                    </figure>
                </section>

                <section class="archive-section" id="archive" aria-labelledby="archive-title">
                    <div class="section-heading">
                        <div>
                            <p class="eyebrow">01 / The pocket archive</p>
                            <h2 id="archive-title">Lines to return to.</h2>
                        </div>
                        <p class="section-aside">
                            Four original notes, each made to fit a different kind of day.
                        </p>
                    </div>

                    <div class="quote-grid">
                        <article class="quote-card">
                            <p class="card-index">01 / Begin</p>
                            <figure>
                                <blockquote>Start with the part you can make honest.</blockquote>
                                <figcaption><cite>Small Signal Studio, Note 01</cite></figcaption>
                            </figure>
                        </article>

                        <article class="quote-card">
                            <p class="card-index">02 / Keep going</p>
                            <figure>
                                <blockquote>The quiet work still counts.</blockquote>
                                <figcaption><cite>Small Signal Studio, Note 02</cite></figcaption>
                            </figure>
                        </article>

                        <article class="quote-card">
                            <p class="card-index">03 / Notice</p>
                            <figure>
                                <blockquote>Leave room in the day for something to surprise you.</blockquote>
                                <figcaption><cite>Small Signal Studio, Note 03</cite></figcaption>
                            </figure>
                        </article>

                        <article class="quote-card">
                            <p class="card-index">04 / Find your pace</p>
                            <figure>
                                <blockquote>The kindest pace is the one that lets you notice.</blockquote>
                                <figcaption><cite>Small Signal Studio, Note 04</cite></figcaption>
                            </figure>
                        </article>
                    </div>
                </section>

                <section
                    class="reader-section"
                    id="reader-notes"
                    aria-labelledby="reader-title"
                >
                    <div class="reader-intro">
                        <p class="eyebrow">02 / In the margins</p>
                        <h2 id="reader-title">Notes from the reading room.</h2>
                        <p>These sample reader notes are fictional demo content for this project.</p>
                    </div>

                    <div class="reader-list">
                        <figure class="reader-note">
                            <blockquote>
                                I saved one line beside my desk and found myself reading it between tasks.
                            </blockquote>
                            <figcaption>Sample reader / 01</figcaption>
                        </figure>

                        <figure class="reader-note">
                            <blockquote>
                                The archive feels like a small pause I can open whenever the day gets loud.
                            </blockquote>
                            <figcaption>Sample reader / 02</figcaption>
                        </figure>
                    </div>
                </section>

                <section class="closing-section" aria-labelledby="closing-title">
                    <div>
                        <p class="eyebrow">03 / Take one with you</p>
                        <h2 id="closing-title">The next useful sentence might be one scroll away.</h2>
                    </div>
                    <a class="closing-link" href="#archive">Return to the archive</a>
                </section>
            </main>

            <footer class="site-footer">
                <p>Small Signal / A fictional HTML learning project.</p>
                <a href="#top">Back to the beginning</a>
            </footer>
        </div>
    </body>
</html>
~~~

## Make it your own

- Rewrite each line in your own words and update its topic label.
- Add a fifth `article` to the archive. Keep its HTML structure consistent with the other cards.
- Change the colors in `:root` and observe how the page's mood changes.
- Add a new section with a matching navigation link and `id`.
- Replace the demo reader notes with clear sample content of your own, or remove that section if your project does not need it.
- Resize the browser and use the keyboard's Tab key to inspect the small-screen layout and visible focus styles.

## Project checklist

- The page has a useful browser title, description, and language declaration.
- The page has one main `h1` and clear section headings.
- Every navigation link points to an existing page ID.
- Standalone quotes use `blockquote` and each quote has a caption.
- Demo reader notes are clearly identified as fictional examples.
- The skip link, navigation, and calls to action can be used by keyboard.
- The layout rearranges on narrow screens and respects reduced-motion preferences.
- The page uses only original text and needs no external assets to render.

| [Previous: Connect HTML Pages to CSS Stylesheets](018-connect-html-pages-to-css-stylesheets.md) | [Next: All chapters](./) |
| --- | ---: |

## References

- [HTML semantic structure](https://developer.mozilla.org/en-US/docs/Glossary/Semantics)
