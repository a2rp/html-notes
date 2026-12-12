| [Previous: Add Simple Styles to HTML Elements](009-add-simple-styles-to-html-elements.md) | [Next: Give Words Meaning with HTML Text Formatting](011-give-words-meaning-with-html-text-formatting.md) |
| --- | ---: |

# 010 - Build a Cafe Homepage for Nila Courtyard

**Course section:** First HTML project

**Prerequisites:** Chapters 001 to 009

**Core idea:** Bring document structure, headings, paragraphs, links, attributes, and styles together in one original cafe homepage.

## Project brief

Build a one-page website for **Nila Courtyard**, a fictional South Bengaluru cafe for filter coffee, relaxed breakfasts, and unhurried conversations. The page should feel like a small design-led cafe, not a generic restaurant template.

The page will have:

- A compact brand header with links to page sections.
- A large editorial introduction with two clear actions.
- An original courtyard illustration made from CSS shapes, so the page needs no stock image.
- A short story about the cafe.
- Three featured menu items.
- A visit section with hours and a contact link.
- A layout that adapts to narrow screens.

The finished project is a static page. It needs no JavaScript, framework, package install, image download, or outside service.

## Choose a visual direction

Nila Courtyard uses a warm paper background, deep leaf green, muted clay, and a pale lime accent. A large serif heading gives the page an editorial feel. Rounded artwork and quiet spacing make the page feel welcoming.

| Role | Color | Use |
| --- | --- | --- |
| Deep green | `#183f38` | Main brand color and buttons |
| Paper | `#f5f0e5` | Page surface |
| Deep clay | `#85402e` | Small text accents and highlight details |
| Soft clay | `#c16b4b` | Decorative color inside the illustration |
| Pale lime | `#dce8a8` | The illustrated morning sun |
| Ink | `#1f2c28` | Main text |

The artwork is drawn with CSS gradients and simple shapes. This keeps the project self-contained and gives it a recognizable visual detail.

## Create the project file

Create a folder named `nila-courtyard` and create one file inside it named `index.html`:

~~~text
nila-courtyard/
|-- index.html
~~~

Open `index.html` in your code editor. Paste the complete page from the final section into that file, save it, and open it in a browser. A local HTML file is enough to view this project.

## Start with a complete HTML document

Every page needs a document structure, a language, character encoding, and a title for the browser tab:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <title>Nila Courtyard - Slow mornings in Bengaluru</title>
    </head>
    <body>
        <!-- Page content goes here. -->
    </body>
</html>
~~~

The `title` element labels the browser tab. The `viewport` metadata helps the page use the device width on phones. The comment is only a temporary reminder and will be replaced by the page content.

## Add a small header and working section links

The header contains the brand name and links to sections below. Each link uses an `href` value that matches an `id` on its destination section.

~~~html
<header class="site-header">
    <a class="brand" href="#top" aria-label="Nila Courtyard home">
        <span class="brand-mark" aria-hidden="true">N</span>
        <span>Nila Courtyard</span>
    </a>

    <nav aria-label="Main navigation">
        <a href="#story">Our story</a>
        <a href="#menu">The menu</a>
        <a href="#visit">Visit</a>
    </nav>
</header>
~~~

The header and navigation labels give the page's top area a clear purpose. The `aria-label` values describe the brand link and navigation to assistive technology. Each navigation link will work once the page has sections with matching IDs.

## Introduce the cafe

The hero section introduces the main idea. It has one page heading, a short description, and links to useful places on the page:

~~~html
<main id="top">
    <section class="hero" aria-labelledby="page-title">
        <div class="hero-copy">
            <p class="eyebrow">A courtyard cafe in Bengaluru</p>
            <h1 id="page-title">A slower cup in the middle of the city.</h1>
            <p class="hero-description">
                South Indian filter coffee, thoughtful breakfasts, and a little room to breathe.
            </p>
            <a class="button button-primary" href="#menu">Explore the menu</a>
            <a class="button button-secondary" href="#visit">Plan your visit</a>
        </div>
    </section>
</main>
~~~

The `h1` names the page's main subject. The action labels explain where each link goes. They are more useful than labels such as `Click here`.

## Make the illustration part of the design

The CSS illustration uses ordinary HTML spans as decorative parts. The containing element has an accessible description. Its individual shapes are hidden from assistive technology because they do not carry separate information.

~~~html
<div
    class="courtyard-art"
    role="img"
    aria-label="An abstract illustration of a cafe arch, leafy courtyard, and morning sun"
>
    <span class="art-sun" aria-hidden="true"></span>
    <span class="art-arch" aria-hidden="true"></span>
    <span class="art-door" aria-hidden="true"></span>
    <span class="art-vine" aria-hidden="true"></span>
    <span class="art-label" aria-hidden="true">TABLE No. 04</span>
    <span class="art-caption" aria-hidden="true">Coffee, then everything else</span>
</div>
~~~

This is a designed illustration, not a photograph. If the page later uses a real photo, use an `img` element with a suitable `src` and `alt` instead.

## Add a story, menu, and visit information

Use headings to organize sections, paragraphs for descriptions, and links for actions. Each menu item is an `article` because it is a small piece of content that can stand on its own.

~~~html
<section id="story" aria-labelledby="story-title">
    <p class="eyebrow">01 / A place to pause</p>
    <h2 id="story-title">A little shade. A slower cup.</h2>
    <p>
        Nila Courtyard is a fictional neighborhood cafe inspired by quiet mornings,
        garden corners, and the familiar sound of coffee being poured.
    </p>
</section>

<section id="menu" aria-labelledby="menu-title">
    <p class="eyebrow">02 / From our small kitchen</p>
    <h2 id="menu-title">Made for the unhurried hours.</h2>

    <article class="menu-card">
        <p class="menu-number">01</p>
        <h3>Courtyard filter coffee</h3>
        <p>Slow-brewed coffee with a deep roast and a soft, warm finish.</p>
        <p class="price">₹85</p>
    </article>
</section>

<section id="visit" aria-labelledby="visit-title">
    <p class="eyebrow">03 / Come by</p>
    <h2 id="visit-title">Find your corner.</h2>
    <p>South Bengaluru, India</p>
    <p><a href="mailto:hello@nilacourtyard.example">hello@nilacourtyard.example</a></p>
</section>
~~~

The `.example` email domain is reserved for examples. It is not a real cafe contact address. The finished project will use fictional details throughout.

## Keep repeated design rules in one style block

The previous chapter used the `style` attribute for a small number of quick examples. This page has many repeated styles, so put CSS rules in a `style` element inside `head`. A class on an element lets one rule style it, and lets several elements share the same rule.

~~~html
<head>
    <meta charset="UTF-8">
    <title>Nila Courtyard - Slow mornings in Bengaluru</title>
    <style>
        body {
            margin: 0;
            background: #102d2a;
            color: #1f2c28;
            font-family: Arial, sans-serif;
        }

        .page-frame {
            width: min(1180px, calc(100% - 36px));
            margin: 20px auto;
            background: #f5f0e5;
        }
    </style>
</head>
~~~

The HTML still describes the page content. CSS rules add the visual design. The complete version below includes the color palette, typography, page layout, menu cards, artwork, focus styles, and small-screen adjustments.

## Complete page

Copy this code into `nila-courtyard/index.html`, save the file, and open it in a browser:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <meta
            name="description"
            content="Nila Courtyard is a fictional cafe for filter coffee, thoughtful breakfasts, and slower mornings in Bengaluru."
        >
        <title>Nila Courtyard - Slow mornings in Bengaluru</title>
        <style>
            :root {
                color-scheme: light;
                --forest: #183f38;
                --forest-deep: #102d2a;
                --paper: #f5f0e5;
                --ink: #1f2c28;
                --muted: #58665c;
                --clay: #85402e;
                --lime: #dce8a8;
                --line: rgba(24, 63, 56, 0.16);
            }

            * {
                box-sizing: border-box;
            }

            html {
                scroll-behavior: smooth;
            }

            body {
                margin: 0;
                background: var(--forest-deep);
                color: var(--ink);
                font-family: Arial, sans-serif;
            }

            a {
                color: inherit;
            }

            a:focus-visible {
                outline: 3px solid var(--clay);
                outline-offset: 4px;
            }

            .skip-link {
                position: absolute;
                top: 8px;
                left: 8px;
                z-index: 5;
                padding: 10px 14px;
                transform: translateY(-150%);
                background: var(--paper);
                color: var(--forest-deep);
            }

            .skip-link:focus {
                transform: translateY(0);
            }

            .page-frame {
                width: min(1180px, calc(100% - 36px));
                margin: 20px auto;
                overflow: hidden;
                border-radius: 22px;
                background: var(--paper);
            }

            .site-header {
                display: flex;
                align-items: center;
                justify-content: space-between;
                gap: 24px;
                padding: 20px clamp(20px, 5vw, 58px);
                border-bottom: 1px solid var(--line);
            }

            .brand {
                display: inline-flex;
                align-items: center;
                gap: 11px;
                color: var(--forest-deep);
                font-size: 14px;
                font-weight: 700;
                letter-spacing: 0.04em;
                text-decoration: none;
                white-space: nowrap;
            }

            .brand-mark {
                display: grid;
                width: 38px;
                height: 38px;
                place-items: center;
                border-radius: 50%;
                background: var(--forest);
                color: var(--lime);
                font-family: Georgia, serif;
                font-size: 22px;
            }

            nav {
                display: flex;
                flex-wrap: wrap;
                gap: clamp(14px, 2.5vw, 30px);
            }

            nav a {
                color: var(--muted);
                font-size: 13px;
                text-decoration: none;
            }

            nav a:hover {
                color: var(--clay);
            }

            .header-visit {
                padding: 10px 15px;
                border: 1px solid var(--forest);
                border-radius: 999px;
                color: var(--forest);
                font-size: 12px;
                font-weight: 700;
                text-decoration: none;
                white-space: nowrap;
            }

            .header-visit:hover {
                background: var(--forest);
                color: var(--paper);
            }

            main {
                display: block;
            }

            .hero {
                display: grid;
                grid-template-columns: minmax(0, 1.02fr) minmax(300px, 0.98fr);
                align-items: center;
                gap: clamp(36px, 7vw, 84px);
                padding: clamp(52px, 8vw, 100px) clamp(22px, 7vw, 82px);
            }

            .eyebrow {
                margin: 0 0 18px;
                color: var(--clay);
                font-size: 10px;
                font-weight: 700;
                letter-spacing: 0.18em;
                line-height: 1.6;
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
                color: var(--forest-deep);
                font-family: Georgia, "Times New Roman", serif;
                font-weight: 400;
            }

            h1 {
                max-width: 610px;
                margin-bottom: 22px;
                font-size: clamp(48px, 7.4vw, 88px);
                letter-spacing: -0.065em;
                line-height: 0.98;
            }

            .hero-description {
                max-width: 440px;
                margin-bottom: 28px;
                color: var(--muted);
                font-size: 16px;
                line-height: 1.8;
            }

            .hero-actions {
                display: flex;
                flex-wrap: wrap;
                gap: 10px;
            }

            .button {
                display: inline-flex;
                min-height: 44px;
                align-items: center;
                justify-content: center;
                padding: 0 17px;
                border: 1px solid var(--forest);
                border-radius: 999px;
                font-size: 12px;
                font-weight: 700;
                text-decoration: none;
                transition: background-color 160ms ease, color 160ms ease, transform 160ms ease;
            }

            .button:hover {
                transform: translateY(-2px);
            }

            .button-primary {
                background: var(--forest);
                color: var(--paper);
            }

            .button-primary:hover {
                background: var(--forest-deep);
            }

            .button-secondary {
                color: var(--forest);
            }

            .button-secondary:hover {
                background: rgba(24, 63, 56, 0.08);
            }

            .open-note {
                display: flex;
                align-items: center;
                gap: 9px;
                margin: 28px 0 0;
                color: var(--muted);
                font-size: 12px;
            }

            .open-dot {
                width: 8px;
                height: 8px;
                border-radius: 50%;
                background: #68864f;
                box-shadow: 0 0 0 4px rgba(104, 134, 79, 0.15);
            }

            .courtyard-art {
                position: relative;
                min-height: 455px;
                overflow: hidden;
                border-radius: 48% 48% 18px 18px;
                background:
                    linear-gradient(145deg, transparent 0 63%, rgba(193, 107, 75, 0.92) 63% 100%),
                    linear-gradient(160deg, #2c6555, #183f38 64%, #14342f);
                box-shadow: 0 22px 50px rgba(16, 45, 42, 0.16);
            }

            .courtyard-art::before {
                position: absolute;
                right: -10%;
                bottom: -12%;
                width: 66%;
                height: 48%;
                border-radius: 50% 0 0;
                background: rgba(220, 232, 168, 0.12);
                content: "";
                transform: rotate(-16deg);
            }

            .art-sun {
                position: absolute;
                top: 13%;
                right: 15%;
                width: 82px;
                height: 82px;
                border-radius: 50%;
                background: var(--lime);
                box-shadow: 0 0 0 15px rgba(220, 232, 168, 0.1);
            }

            .art-arch {
                position: absolute;
                bottom: -4%;
                left: 17%;
                width: 66%;
                height: 72%;
                border: 1px solid rgba(245, 240, 229, 0.54);
                border-radius: 50% 50% 0 0;
                background: linear-gradient(160deg, #d4bd96, #a96e55);
            }

            .art-door {
                position: absolute;
                right: 18%;
                bottom: 0;
                left: 18%;
                height: 63%;
                border: 1px solid rgba(245, 240, 229, 0.45);
                border-bottom: 0;
                border-radius: 48% 48% 0 0;
                background: linear-gradient(160deg, #245147, #153932);
            }

            .art-vine {
                position: absolute;
                right: 13%;
                bottom: 12%;
                width: 3px;
                height: 124px;
                border-radius: 3px;
                background: var(--lime);
                transform: rotate(18deg);
            }

            .art-vine::before,
            .art-vine::after {
                position: absolute;
                width: 29px;
                height: 15px;
                border-radius: 100% 0 100% 0;
                background: var(--lime);
                content: "";
            }

            .art-vine::before {
                top: 28px;
                left: -25px;
                transform: rotate(-28deg);
            }

            .art-vine::after {
                top: 66px;
                left: 0;
                transform: rotate(34deg) scaleX(-1);
            }

            .art-label,
            .art-caption {
                position: absolute;
                z-index: 1;
                color: var(--paper);
                font-size: 9px;
                font-weight: 700;
                letter-spacing: 0.16em;
                text-transform: uppercase;
            }

            .art-label {
                top: 25px;
                left: 25px;
            }

            .art-caption {
                right: 22px;
                bottom: 22px;
                left: 22px;
                text-align: center;
            }

            .ticker {
                overflow: hidden;
                padding: 15px 20px;
                background: var(--forest);
                color: var(--paper);
                font-size: 10px;
                font-weight: 700;
                letter-spacing: 0.2em;
                text-align: center;
                text-transform: uppercase;
            }

            .content-section {
                padding: clamp(54px, 8vw, 94px) clamp(22px, 7vw, 82px);
                border-bottom: 1px solid var(--line);
            }

            .story-grid {
                display: grid;
                grid-template-columns: minmax(0, 1fr) minmax(260px, 0.82fr);
                gap: clamp(28px, 7vw, 90px);
                align-items: start;
            }

            h2 {
                max-width: 620px;
                margin-bottom: 20px;
                font-size: clamp(36px, 5vw, 58px);
                letter-spacing: -0.045em;
                line-height: 1.04;
            }

            .story-copy {
                color: var(--muted);
                font-size: 15px;
                line-height: 1.9;
            }

            .story-copy p:last-child {
                margin-bottom: 0;
            }

            .details-grid {
                display: grid;
                grid-template-columns: repeat(3, minmax(0, 1fr));
                gap: 12px;
                margin: 44px 0 0;
            }

            .detail-card {
                padding: 18px;
                border: 1px solid var(--line);
                border-radius: 14px;
            }

            .detail-card dt {
                margin-bottom: 7px;
                color: var(--muted);
                font-size: 10px;
                letter-spacing: 0.12em;
                text-transform: uppercase;
            }

            .detail-card dd {
                margin: 0;
                color: var(--forest-deep);
                font-family: Georgia, "Times New Roman", serif;
                font-size: 20px;
            }

            .menu-heading {
                display: flex;
                align-items: end;
                justify-content: space-between;
                gap: 24px;
                margin-bottom: 30px;
            }

            .menu-heading h2 {
                margin-bottom: 0;
            }

            .menu-heading-note {
                max-width: 220px;
                margin-bottom: 5px;
                color: var(--muted);
                font-size: 13px;
                line-height: 1.7;
            }

            .menu-grid {
                display: grid;
                grid-template-columns: repeat(3, minmax(0, 1fr));
                gap: 14px;
            }

            .menu-card {
                display: flex;
                min-height: 245px;
                flex-direction: column;
                align-items: flex-start;
                padding: 22px;
                border: 1px solid var(--line);
                border-radius: 16px;
                background: rgba(255, 255, 255, 0.35);
                transition: transform 160ms ease, background-color 160ms ease;
            }

            .menu-card:hover {
                transform: translateY(-4px);
                background: #fffaf0;
            }

            .menu-number {
                display: grid;
                width: 32px;
                height: 32px;
                place-items: center;
                margin: 0 0 28px;
                border-radius: 50%;
                background: var(--lime);
                color: var(--forest-deep);
                font-size: 10px;
                font-weight: 700;
            }

            h3 {
                margin-bottom: 10px;
                font-size: 23px;
                letter-spacing: -0.025em;
            }

            .menu-card-description {
                margin-bottom: 20px;
                color: var(--muted);
                font-size: 13px;
                line-height: 1.7;
            }

            .price {
                margin: auto 0 0;
                color: var(--clay);
                font-size: 13px;
                font-weight: 700;
            }

            .visit-section {
                display: grid;
                grid-template-columns: minmax(0, 1fr) minmax(280px, 0.82fr);
                gap: clamp(28px, 7vw, 90px);
                align-items: center;
            }

            .visit-copy {
                color: var(--muted);
                font-size: 14px;
                line-height: 1.8;
            }

            address {
                margin: 20px 0;
                color: var(--forest-deep);
                font-size: 15px;
                font-style: normal;
                line-height: 1.8;
            }

            .visit-card {
                padding: 26px;
                border-radius: 17px;
                background: var(--forest);
                color: var(--paper);
            }

            .visit-card h3 {
                margin-bottom: 18px;
                color: var(--lime);
            }

            .visit-card .eyebrow {
                color: var(--lime);
            }

            .hours-row {
                display: flex;
                justify-content: space-between;
                gap: 18px;
                padding: 12px 0;
                border-bottom: 1px solid rgba(245, 240, 229, 0.2);
                font-size: 12px;
            }

            .hours-row:last-of-type {
                border-bottom: 0;
            }

            .hours-row span:last-child {
                color: var(--lime);
                text-align: right;
            }

            .visit-card a {
                display: inline-block;
                margin-top: 20px;
                color: var(--paper);
                font-size: 12px;
                font-weight: 700;
                text-underline-offset: 4px;
            }

            .site-footer {
                display: flex;
                align-items: center;
                justify-content: space-between;
                gap: 18px;
                padding: 22px clamp(22px, 7vw, 82px);
                color: var(--muted);
                font-size: 11px;
            }

            .site-footer p {
                margin: 0;
            }

            .footer-brand {
                color: var(--forest);
                font-weight: 700;
            }

            @media (max-width: 760px) {
                .site-header {
                    flex-wrap: wrap;
                }

                nav {
                    order: 3;
                    width: 100%;
                    justify-content: space-between;
                }

                .hero,
                .story-grid,
                .visit-section {
                    grid-template-columns: 1fr;
                }

                .hero {
                    gap: 38px;
                }

                .courtyard-art {
                    min-height: 390px;
                }

                .menu-grid {
                    grid-template-columns: 1fr;
                }

                .menu-card {
                    min-height: 205px;
                }
            }

            @media (max-width: 480px) {
                .page-frame {
                    width: calc(100% - 20px);
                    margin: 10px auto;
                    border-radius: 16px;
                }

                .site-header {
                    gap: 14px;
                    padding: 16px;
                }

                .brand {
                    gap: 8px;
                    font-size: 12px;
                }

                .brand-mark {
                    width: 34px;
                    height: 34px;
                }

                .header-visit {
                    padding: 9px 11px;
                    font-size: 11px;
                }

                nav {
                    gap: 10px;
                }

                nav a {
                    font-size: 11px;
                }

                .hero {
                    padding: 52px 20px 30px;
                }

                h1 {
                    font-size: clamp(44px, 14vw, 64px);
                }

                .courtyard-art {
                    min-height: 330px;
                }

                .content-section {
                    padding: 56px 20px;
                }

                .details-grid {
                    grid-template-columns: 1fr;
                    margin-top: 28px;
                }

                .menu-heading {
                    align-items: flex-start;
                    flex-direction: column;
                    gap: 12px;
                }

                .site-footer {
                    align-items: flex-start;
                    flex-direction: column;
                    padding: 20px;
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

        <div class="page-frame">
            <header class="site-header">
                <a class="brand" href="#top" aria-label="Nila Courtyard home">
                    <span class="brand-mark" aria-hidden="true">N</span>
                    <span>Nila Courtyard</span>
                </a>

                <nav aria-label="Main navigation">
                    <a href="#story">Our story</a>
                    <a href="#menu">The menu</a>
                    <a href="#visit">Visit</a>
                </nav>

                <a class="header-visit" href="#visit">Find your table</a>
            </header>

            <main id="main-content">
                <section class="hero" id="top" aria-labelledby="page-title">
                    <div class="hero-copy">
                        <p class="eyebrow">A courtyard cafe in Bengaluru</p>
                        <h1 id="page-title">A slower cup in the middle of the city.</h1>
                        <p class="hero-description">
                            South Indian filter coffee, thoughtful breakfasts, and a little room to breathe.
                        </p>
                        <div class="hero-actions">
                            <a class="button button-primary" href="#menu">Explore the menu</a>
                            <a class="button button-secondary" href="#story">Meet Nila Courtyard</a>
                        </div>
                        <p class="open-note">
                            <span class="open-dot" aria-hidden="true"></span>
                            Fictional cafe concept, open Tuesday to Sunday
                        </p>
                    </div>

                    <div
                        class="courtyard-art"
                        role="img"
                        aria-label="An abstract illustration of a cafe arch, leafy courtyard, and morning sun"
                    >
                        <span class="art-sun" aria-hidden="true"></span>
                        <span class="art-arch" aria-hidden="true"></span>
                        <span class="art-door" aria-hidden="true"></span>
                        <span class="art-vine" aria-hidden="true"></span>
                        <span class="art-label" aria-hidden="true">NILA / No. 01</span>
                        <span class="art-caption" aria-hidden="true">Coffee, then everything else</span>
                    </div>
                </section>

                <div class="ticker" aria-hidden="true">
                    Freshly poured / Slowly made / Happily shared
                </div>

                <section class="content-section" id="story" aria-labelledby="story-title">
                    <p class="eyebrow">01 / A place to pause</p>
                    <div class="story-grid">
                        <h2 id="story-title">A little shade. A slower cup.</h2>
                        <div class="story-copy">
                            <p>
                                Nila Courtyard is a fictional neighborhood cafe inspired by quiet mornings,
                                garden corners, and the familiar sound of coffee being poured.
                            </p>
                            <p>
                                Come for a strong filter coffee, stay for a second conversation, and leave
                                with nowhere else you need to be just yet.
                            </p>
                        </div>
                    </div>

                    <dl class="details-grid">
                        <div class="detail-card">
                            <dt>Rooted in</dt>
                            <dd>South Bengaluru</dd>
                        </div>
                        <div class="detail-card">
                            <dt>Made with</dt>
                            <dd>Local goodness</dd>
                        </div>
                        <div class="detail-card">
                            <dt>Best enjoyed</dt>
                            <dd>Unhurried</dd>
                        </div>
                    </dl>
                </section>

                <section class="content-section" id="menu" aria-labelledby="menu-title">
                    <p class="eyebrow">02 / From our small kitchen</p>
                    <div class="menu-heading">
                        <h2 id="menu-title">Made for the unhurried hours.</h2>
                        <p class="menu-heading-note">
                            A few house favorites to make a morning feel like yours.
                        </p>
                    </div>

                    <div class="menu-grid">
                        <article class="menu-card">
                            <p class="menu-number">01</p>
                            <h3>Courtyard filter coffee</h3>
                            <p class="menu-card-description">
                                Slow-brewed coffee with a deep roast and a soft, warm finish.
                            </p>
                            <p class="price">₹85</p>
                        </article>

                        <article class="menu-card">
                            <p class="menu-number">02</p>
                            <h3>Ragi banana pancakes</h3>
                            <p class="menu-card-description">
                                Warm ragi pancakes, ripe banana, and a little jaggery sweetness.
                            </p>
                            <p class="price">₹160</p>
                        </article>

                        <article class="menu-card">
                            <p class="menu-number">03</p>
                            <h3>Pepper lemon toast</h3>
                            <p class="menu-card-description">
                                Crisp sourdough with garden greens, lemon, and cracked pepper.
                            </p>
                            <p class="price">₹145</p>
                        </article>
                    </div>
                </section>

                <section class="content-section visit-section" id="visit" aria-labelledby="visit-title">
                    <div>
                        <p class="eyebrow">03 / Come by</p>
                        <h2 id="visit-title">Find your corner.</h2>
                        <div class="visit-copy">
                            <p>
                                Nila Courtyard is a fictional cafe concept for this learning project.
                                The location and contact details are examples only.
                            </p>
                            <address>
                                South Bengaluru<br>
                                Karnataka, India
                            </address>
                            <p>
                                <a href="mailto:hello@nilacourtyard.example">hello@nilacourtyard.example</a>
                            </p>
                        </div>
                    </div>

                    <aside class="visit-card" aria-label="Example cafe opening hours">
                        <p class="eyebrow">A little planning</p>
                        <h3>Opening hours</h3>
                        <div class="hours-row">
                            <span>Tuesday to Friday</span>
                            <span>08:00 - 18:00</span>
                        </div>
                        <div class="hours-row">
                            <span>Saturday and Sunday</span>
                            <span>08:00 - 19:00</span>
                        </div>
                        <div class="hours-row">
                            <span>Monday</span>
                            <span>Rest day</span>
                        </div>
                        <a href="mailto:hello@nilacourtyard.example">Send us a note</a>
                    </aside>
                </section>
            </main>

            <footer class="site-footer">
                <p class="footer-brand">Nila Courtyard</p>
                <p>A fictional cafe for slow mornings and good company.</p>
                <a href="#top">Back to the top</a>
            </footer>
        </div>
    </body>
</html>
~~~

## Understand the page structure

- `header` contains the brand and the primary navigation.
- `main` contains the unique content of the page.
- The `h1` introduces the cafe. Each `h2` introduces one major section.
- `article` makes each menu card an independent item in the menu section.
- `address` groups the example location details.
- `footer` closes the page with a short brand line and a return link.
- The illustration uses an accessible label and decorative shapes that are hidden from assistive technology.
- The menu and visit links point to sections whose `id` values match their `href` fragments.

## Practice tasks

1. Change the cafe story while keeping its two-paragraph structure.
2. Replace one menu item with a breakfast item of your own and write a short description.
3. Change one color in the `:root` palette and notice which parts of the page use it.
4. Update the opening hours and keep the weekday labels aligned with their times.
5. Resize the browser and check that the menu cards and hero stack into a single column on a narrow screen.
6. Change the project name in the visible brand, page title, and description so all three agree.
7. Add a useful image you own. Replace the CSS illustration with an `img` and write alternative text that describes the image.

## Coding challenge - Make the cafe feel like yours

Create a new version of the Nila Courtyard page with a different original cafe identity. Keep the same overall page structure, but choose your own:

- Cafe name and one-line idea.
- Four-color palette with readable text contrast.
- Hero headline and description.
- Three menu items and descriptions.
- Example opening schedule and a contact link using an `.example` email address.
- CSS illustration or a local image you have permission to use.

Keep one `h1`, write descriptive link text, keep the mobile layout, and make clear that any invented business details are fictional.

## Final checklist

- The page has a doctype, language, character encoding, viewport, and useful tab title.
- The header, main content, sections, and footer use clear HTML elements.
- Each navigation link points to an existing section ID.
- The page uses one clear `h1` and a sensible heading order.
- The palette has readable text and background combinations.
- The CSS illustration has an accessible description and needs no downloaded asset.
- The responsive layout works at both wide and narrow widths.
- There is no JavaScript or package setup for this static project.
- The cafe and contact details are identified as fictional examples.

| [Previous: Add Simple Styles to HTML Elements](009-add-simple-styles-to-html-elements.md) | [Next: Give Words Meaning with HTML Text Formatting](011-give-words-meaning-with-html-text-formatting.md) |
| --- | ---: |

## References

- [HTML structure guide](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
