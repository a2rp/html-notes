| [Previous: Let Pages Adapt to Every Screen](057-let-pages-adapt-to-every-screen.md) | [Next: Present Code and Computer Input Clearly](059-present-code-and-computer-input-clearly.md) |
| --- | ---: |

# 058 - Build the Afterlight Observatory Homepage

**Course section:** HTML project

**Prerequisites:** Chapters 001 to 057

**Core idea:** Combine semantic HTML, CSS Grid, Flexbox, responsive sizing, and an original CSS illustration to build a complete homepage for a neighborhood astronomy club.

## Project brief

Build a homepage for **Afterlight Observatory**, a fictional community group that hosts relaxed skywatching sessions. The design should feel like a printed star atlas: deep indigo surfaces, warm paper, electric chartreuse details, a large lunar illustration, and an asymmetric event layout.

The finished page includes:

- An announcement strip and a compact header with section links.
- A large hero message with two clear actions.
- A decorative moon and orbit illustration made with CSS.
- A small facts row for the club.
- Three skywatching event cards arranged in an asymmetric grid.
- An about section and a visit information panel.
- Responsive layouts, visible keyboard focus, and no external asset or library dependency.

## Choose the visual direction

Afterlight Observatory uses a night-sky palette with a warm paper surface. The artwork is CSS only, so the project works offline and needs no downloaded images.

| Role | Color | Use |
| --- | --- | --- |
| Night ink | `#171525` | Hero, text, and dark cards |
| Deep violet | `#3d356e` | Illustration and event panels |
| Electric lime | `#d9f56a` | Announcement strip and small highlights |
| Moon cream | `#f2eddf` | Page background and light text |
| Orbit blue | `#aeb8ff` | Secondary highlights and links |
| Coral flare | `#ff896f` | Small warm accents |

The project uses two local files:

~~~text
afterlight-observatory/
|-- index.html
|-- styles.css
~~~

## Create the document structure

The page uses landmarks for its main areas. Fragment links in the header move to sections on the same page.

~~~html
<a class="skip-link" href="#main-content">Skip to content</a>

<div class="page-shell" id="top">
    <div class="notice-bar">
        <p>Next public sky session: Friday after sunset</p>
        <a href="#sessions">See the schedule</a>
    </div>

    <header class="site-header">
        <a class="brand" href="#top">Afterlight Observatory</a>
        <nav aria-label="Main navigation">
            <a href="#sessions">Sessions</a>
            <a href="#about">About</a>
            <a href="#visit">Visit</a>
        </nav>
    </header>

    <main id="main-content">
        <section class="hero" aria-labelledby="hero-title">
            <div class="hero-copy">
                <p class="eyebrow">A neighborhood astronomy club</p>
                <h1 id="hero-title">The night is closer than you think.</h1>
                <p>Look through a telescope, learn the sky, and spend an evening with curious people.</p>
                <a class="button-link" href="#sessions">Find a sky session</a>
            </div>
            <div class="sky-art" aria-hidden="true">
                <span class="sky-art__moon"></span>
                <span class="sky-art__orbit"></span>
                <span class="sky-art__star sky-art__star-one"></span>
                <span class="sky-art__star sky-art__star-two"></span>
                <span class="sky-art__caption">FIELD OBSERVATION / 07</span>
            </div>
        </section>
    </main>
</div>
~~~

The skip link gives keyboard users a direct route to the main content. The illustration is decorative, so its container is hidden from assistive technology.

## Build the event grid

The feature event spans two columns and two rows. Two smaller events fill the right side of the grid.

~~~html
<section class="sessions" id="sessions" aria-labelledby="sessions-title">
    <div class="section-heading">
        <div>
            <p class="eyebrow">01 / Look up together</p>
            <h2 id="sessions-title">Upcoming sky sessions</h2>
        </div>
        <p>Bring your questions. We have the telescopes.</p>
    </div>

    <div class="event-grid">
        <article class="event-card event-card--feature">
            <p class="event-label">Featured / Friday, 8:30 pm</p>
            <h3>Saturn at the edge of summer</h3>
            <p>Follow the rings through a neighborhood telescope and learn how to find the planet again on your own.</p>
            <a href="#visit">Plan your first visit</a>
        </article>

        <article class="event-card event-card--moon">
            <p class="event-label">Beginner friendly / Sunday</p>
            <h3>Moon map for first timers</h3>
            <p>Learn three lunar landmarks and sketch what you see.</p>
            <a href="#visit">Session details</a>
        </article>

        <article class="event-card event-card--meteor">
            <p class="event-label">Late session / Next week</p>
            <h3>Wait for the meteor trail</h3>
            <p>Bring a blanket, settle in, and watch the darker part of the sky.</p>
            <a href="#visit">Session details</a>
        </article>
    </div>
</section>
~~~

Every event is an `<article>` because each one can stand on its own. The shared `event-card` class sets the base design, and modifier classes set individual colors and accents.

## Add the about and visit sections

Each section has a heading and a matching ID for direct navigation.

~~~html
<section class="about" id="about" aria-labelledby="about-title">
    <p class="eyebrow">02 / A little context</p>
    <div class="about-layout">
        <h2 id="about-title">The sky belongs to everyone.</h2>
        <div>
            <p>Afterlight is a volunteer-run observatory club. We share simple guides, lend our telescopes, and make room for people who have never looked through an eyepiece before.</p>
            <p>No special equipment or astronomy knowledge is needed. Come curious and we will take it from there.</p>
        </div>
    </div>
</section>

<section class="visit-panel" id="visit" aria-labelledby="visit-title">
    <div>
        <p class="eyebrow">03 / Come by</p>
        <h2 id="visit-title">Your first night is easy.</h2>
        <p>Meet us on the west terrace. If clouds roll in, we move inside for a sky map session.</p>
    </div>
    <dl class="visit-details">
        <div>
            <dt>Where</dt>
            <dd>West terrace, Meridian Hall</dd>
        </div>
        <div>
            <dt>When</dt>
            <dd>Friday evenings, weather permitting</dd>
        </div>
        <div>
            <dt>Contact</dt>
            <dd><a href="mailto:hello@afterlight.example">hello@afterlight.example</a></dd>
        </div>
    </dl>
</section>
~~~

The `<dl>` element pairs each visit detail with its label. The email uses a `mailto:` link so a visitor can contact the club from their email application.

## Complete `index.html`

Create `afterlight-observatory/index.html` and copy the complete page below:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <meta name="description" content="Join Afterlight Observatory for welcoming neighborhood skywatching sessions.">
        <title>Afterlight Observatory - Public Sky Sessions</title>
        <link rel="stylesheet" href="styles.css">
    </head>
    <body>
        <a class="skip-link" href="#main-content">Skip to content</a>

        <div class="page-shell" id="top">
            <div class="notice-bar">
                <p>Next public sky session: Friday after sunset</p>
                <a href="#sessions">See the schedule <span aria-hidden="true">↗</span></a>
            </div>

            <header class="site-header">
                <a class="brand" href="#top" aria-label="Afterlight Observatory home">
                    <span class="brand-mark" aria-hidden="true"><span></span></span>
                    <span>Afterlight <strong>Observatory</strong></span>
                </a>

                <nav aria-label="Main navigation">
                    <a href="#sessions">Sessions</a>
                    <a href="#about">About</a>
                    <a href="#visit">Visit</a>
                </nav>
            </header>

            <main id="main-content">
                <section class="hero" aria-labelledby="hero-title">
                    <div class="hero-copy">
                        <p class="eyebrow">A neighborhood astronomy club</p>
                        <h1 id="hero-title">The night is closer than you think.</h1>
                        <p class="hero-intro">Look through a telescope, learn the sky, and spend an evening with curious people.</p>
                        <div class="hero-actions">
                            <a class="button-link" href="#sessions">Find a sky session <span aria-hidden="true">↗</span></a>
                            <a class="quiet-link" href="#about">Meet the club</a>
                        </div>
                        <p class="hero-note"><span aria-hidden="true">✳</span> No experience or equipment needed.</p>
                    </div>

                    <div class="sky-art" aria-hidden="true">
                        <span class="sky-art__label">FIELD OBSERVATION / 07</span>
                        <span class="sky-art__moon"></span>
                        <span class="sky-art__orbit"></span>
                        <span class="sky-art__star sky-art__star-one"></span>
                        <span class="sky-art__star sky-art__star-two"></span>
                        <span class="sky-art__star sky-art__star-three"></span>
                        <span class="sky-art__caption">NORTH TERRACE<br>35° 41' N</span>
                    </div>
                </section>

                <section class="facts" aria-label="About the club">
                    <div><strong>01</strong><span>Open to everyone</span></div>
                    <div><strong>04</strong><span>Shared telescopes</span></div>
                    <div><strong>00</strong><span>Experience required</span></div>
                </section>

                <section class="sessions" id="sessions" aria-labelledby="sessions-title">
                    <div class="section-heading">
                        <div>
                            <p class="eyebrow">01 / Look up together</p>
                            <h2 id="sessions-title">Upcoming sky sessions</h2>
                        </div>
                        <p>Bring your questions. We have the telescopes.</p>
                    </div>

                    <div class="event-grid">
                        <article class="event-card event-card--feature">
                            <p class="event-label">Featured / Friday, 8:30 pm</p>
                            <span class="event-symbol" aria-hidden="true">S</span>
                            <h3>Saturn at the edge of summer</h3>
                            <p>Follow the rings through a neighborhood telescope and learn how to find the planet again on your own.</p>
                            <a href="#visit">Plan your first visit <span aria-hidden="true">↗</span></a>
                        </article>

                        <article class="event-card event-card--moon">
                            <p class="event-label">Beginner friendly / Sunday</p>
                            <h3>Moon map for first timers</h3>
                            <p>Learn three lunar landmarks and sketch what you see.</p>
                            <a href="#visit">Session details <span aria-hidden="true">↗</span></a>
                        </article>

                        <article class="event-card event-card--meteor">
                            <p class="event-label">Late session / Next week</p>
                            <h3>Wait for the meteor trail</h3>
                            <p>Bring a blanket, settle in, and watch the darker part of the sky.</p>
                            <a href="#visit">Session details <span aria-hidden="true">↗</span></a>
                        </article>
                    </div>
                </section>

                <section class="about" id="about" aria-labelledby="about-title">
                    <p class="eyebrow">02 / A little context</p>
                    <div class="about-layout">
                        <h2 id="about-title">The sky belongs to everyone.</h2>
                        <div>
                            <p>Afterlight is a volunteer-run observatory club. We share simple guides, lend our telescopes, and make room for people who have never looked through an eyepiece before.</p>
                            <p>No special equipment or astronomy knowledge is needed. Come curious and we will take it from there.</p>
                        </div>
                    </div>
                </section>

                <section class="visit-panel" id="visit" aria-labelledby="visit-title">
                    <div class="visit-copy">
                        <p class="eyebrow">03 / Come by</p>
                        <h2 id="visit-title">Your first night is easy.</h2>
                        <p>Meet us on the west terrace. If clouds roll in, we move inside for a sky map session.</p>
                    </div>
                    <dl class="visit-details">
                        <div>
                            <dt>Where</dt>
                            <dd>West terrace, Meridian Hall</dd>
                        </div>
                        <div>
                            <dt>When</dt>
                            <dd>Friday evenings, weather permitting</dd>
                        </div>
                        <div>
                            <dt>Contact</dt>
                            <dd><a href="mailto:hello@afterlight.example">hello@afterlight.example</a></dd>
                        </div>
                    </dl>
                </section>
            </main>

            <footer class="site-footer">
                <a class="footer-brand" href="#top">Afterlight Observatory</a>
                <p>Stay curious after dark.</p>
                <a href="#top">Back to the top <span aria-hidden="true">↑</span></a>
            </footer>
        </div>
    </body>
</html>
~~~

## Complete `styles.css`

Create `afterlight-observatory/styles.css` and copy the complete stylesheet below:

~~~css
:root {
    font-family: Arial, Helvetica, sans-serif;
    color: #171525;
    background: #f2eddf;
    font-synthesis: none;
    text-rendering: optimizeLegibility;
    scroll-behavior: smooth;
    --night: #171525;
    --violet: #3d356e;
    --lime: #d9f56a;
    --paper: #f2eddf;
    --blue: #aeb8ff;
    --coral: #ff896f;
    --muted: #656273;
}

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    background: var(--paper);
}

a {
    color: inherit;
}

a:focus-visible {
    outline: 3px solid var(--coral);
    outline-offset: 4px;
}

.skip-link {
    position: absolute;
    z-index: 5;
    top: 0.5rem;
    left: 0.5rem;
    padding: 0.75rem 1rem;
    transform: translateY(-160%);
    background: var(--lime);
    color: var(--night);
    font-weight: 700;
}

.skip-link:focus {
    transform: translateY(0);
}

.page-shell {
    width: min(100% - 2rem, 78rem);
    margin-inline: auto;
}

.notice-bar {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 0.75rem;
    padding: 0.65rem 1rem;
    background: var(--lime);
    color: var(--night);
    font-size: 0.76rem;
    font-weight: 700;
    text-align: center;
}

.notice-bar p {
    margin: 0;
}

.notice-bar a {
    text-decoration-thickness: 1px;
    text-underline-offset: 0.2em;
}

.site-header,
.site-footer {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1.5rem;
    padding-block: 1.25rem;
    border-bottom: 1px solid rgba(23, 21, 37, 0.2);
}

.brand {
    display: inline-flex;
    min-width: 0;
    align-items: center;
    gap: 0.75rem;
    color: var(--night);
    font-size: 0.82rem;
    font-weight: 700;
    letter-spacing: 0.04em;
    text-decoration: none;
    text-transform: uppercase;
}

.brand strong {
    color: var(--violet);
}

.brand-mark {
    display: grid;
    width: 2.5rem;
    aspect-ratio: 1;
    flex: 0 0 auto;
    place-items: center;
    border: 1px solid var(--violet);
    border-radius: 50%;
}

.brand-mark span {
    width: 0.8rem;
    aspect-ratio: 1;
    border-radius: 50%;
    background: var(--coral);
    box-shadow: 0 0 0 0.45rem rgba(61, 53, 110, 0.16);
}

.site-header nav {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: clamp(0.75rem, 2.5vw, 2rem);
    font-size: 0.84rem;
}

.site-header nav a {
    text-decoration: none;
}

.site-header nav a:hover,
.site-footer a:hover {
    color: var(--violet);
    text-decoration: underline;
    text-underline-offset: 0.25em;
}

.hero {
    display: grid;
    min-height: 37rem;
    grid-template-columns: minmax(0, 1.05fr) minmax(18rem, 0.95fr);
    margin-block: 1.5rem 4rem;
    background: var(--night);
    color: var(--paper);
}

.hero-copy {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    justify-content: center;
    padding: clamp(2rem, 6vw, 5.5rem);
}

.eyebrow {
    margin: 0 0 1rem;
    color: var(--violet);
    font-size: 0.68rem;
    font-weight: 800;
    letter-spacing: 0.16em;
    line-height: 1.5;
    text-transform: uppercase;
}

.hero .eyebrow,
.event-card--feature .event-label,
.visit-panel .eyebrow {
    color: var(--lime);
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

.hero h1 {
    max-width: 9ch;
    margin-bottom: 1.25rem;
    font-size: clamp(3.5rem, 7.5vw, 7rem);
    font-weight: 400;
    letter-spacing: -0.075em;
    line-height: 0.88;
}

.hero-intro {
    max-width: 28rem;
    margin-bottom: 1.5rem;
    color: #d3d0dc;
    font-size: 1.05rem;
    line-height: 1.7;
}

.hero-actions {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 1rem 1.5rem;
}

.button-link {
    display: inline-flex;
    min-height: 3rem;
    align-items: center;
    justify-content: center;
    gap: 1rem;
    padding: 0.8rem 1rem;
    background: var(--lime);
    color: var(--night);
    font-size: 0.82rem;
    font-weight: 800;
    text-decoration: none;
}

.button-link:hover {
    background: var(--coral);
}

.quiet-link {
    color: var(--paper);
    font-size: 0.82rem;
    text-decoration-thickness: 1px;
    text-underline-offset: 0.3em;
}

.hero-note {
    margin: 2.5rem 0 0;
    color: #bcb8cb;
    font-size: 0.76rem;
}

.hero-note span {
    margin-right: 0.4rem;
    color: var(--coral);
}

.sky-art {
    position: relative;
    display: grid;
    min-height: 100%;
    overflow: hidden;
    place-items: center;
    background:
        radial-gradient(ellipse at 50% 108%, rgba(217, 245, 106, 0.18), transparent 55%),
        radial-gradient(circle at 24% 22%, rgba(255, 255, 255, 0.15) 1px, transparent 2px),
        radial-gradient(circle at 73% 68%, rgba(255, 255, 255, 0.18) 1px, transparent 2px),
        linear-gradient(145deg, #5d518e, #292541 74%);
    background-size: auto, 8rem 8rem, 11rem 11rem, auto;
}

.sky-art::before,
.sky-art::after {
    position: absolute;
    width: 78%;
    aspect-ratio: 1.5;
    border: 1px solid rgba(242, 237, 223, 0.34);
    border-radius: 50%;
    content: "";
}

.sky-art::before {
    transform: rotate(-32deg);
}

.sky-art::after {
    width: 100%;
    aspect-ratio: 1.8;
    border-color: rgba(217, 245, 106, 0.4);
    transform: rotate(48deg);
}

.sky-art__moon {
    position: relative;
    z-index: 1;
    display: block;
    width: clamp(13rem, 27vw, 22rem);
    aspect-ratio: 1;
    border-radius: 50%;
    background:
        radial-gradient(circle at 34% 28%, rgba(61, 53, 110, 0.2) 0 5%, transparent 5.5%),
        radial-gradient(circle at 68% 40%, rgba(61, 53, 110, 0.18) 0 8%, transparent 8.5%),
        radial-gradient(circle at 42% 70%, rgba(61, 53, 110, 0.16) 0 7%, transparent 7.5%),
        radial-gradient(circle at 35% 30%, #fff7dc, #d9d0b8 70%, #a69bb4);
    box-shadow: 0 0 5rem rgba(217, 245, 106, 0.18);
}

.sky-art__orbit {
    position: absolute;
    z-index: 2;
    width: 120%;
    height: 31%;
    border: 2px solid var(--lime);
    border-right-color: transparent;
    border-bottom-color: transparent;
    border-radius: 50%;
    transform: rotate(-27deg);
}

.sky-art__star {
    position: absolute;
    z-index: 2;
    width: 0.65rem;
    aspect-ratio: 1;
    border-radius: 50%;
    background: var(--coral);
    box-shadow: 0 0 1.2rem var(--coral);
}

.sky-art__star-one {
    top: 24%;
    right: 22%;
}

.sky-art__star-two {
    bottom: 26%;
    left: 18%;
    width: 0.4rem;
    background: var(--lime);
    box-shadow: 0 0 1rem var(--lime);
}

.sky-art__star-three {
    top: 18%;
    left: 24%;
    width: 0.3rem;
    background: var(--blue);
    box-shadow: 0 0 0.9rem var(--blue);
}

.sky-art__label,
.sky-art__caption {
    position: absolute;
    z-index: 3;
    color: var(--paper);
    font-size: 0.62rem;
    font-weight: 700;
    letter-spacing: 0.15em;
}

.sky-art__label {
    top: 1.25rem;
    left: 1.25rem;
}

.sky-art__caption {
    right: 1.25rem;
    bottom: 1.25rem;
    color: var(--lime);
    line-height: 1.7;
    text-align: right;
}

.facts {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    border-block: 1px solid rgba(23, 21, 37, 0.2);
}

.facts div {
    display: flex;
    align-items: center;
    gap: 0.8rem;
    padding: 1rem;
}

.facts div + div {
    border-left: 1px solid rgba(23, 21, 37, 0.2);
}

.facts strong {
    color: var(--violet);
    font-family: Georgia, "Times New Roman", serif;
    font-size: 1.6rem;
    font-weight: 400;
}

.facts span {
    color: var(--muted);
    font-size: 0.75rem;
}

.sessions,
.about {
    padding-block: clamp(3.5rem, 8vw, 6rem);
}

.section-heading {
    display: flex;
    align-items: end;
    justify-content: space-between;
    gap: 2rem;
    margin-bottom: 1.5rem;
}

.section-heading h2,
.about h2,
.visit-panel h2 {
    max-width: 16ch;
    margin-bottom: 0;
    font-size: clamp(2.3rem, 5vw, 4.5rem);
    font-weight: 400;
    letter-spacing: -0.065em;
    line-height: 0.98;
}

.section-heading > p {
    max-width: 16rem;
    margin-bottom: 0.35rem;
    color: var(--muted);
    font-size: 0.85rem;
    line-height: 1.6;
}

.event-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    grid-template-rows: repeat(2, minmax(15rem, auto));
    grid-template-areas:
        "feature feature moon"
        "feature feature meteor";
    gap: 1rem;
}

.event-card {
    display: flex;
    min-width: 0;
    flex-direction: column;
    align-items: flex-start;
    padding: clamp(1.25rem, 3vw, 2rem);
}

.event-card--feature {
    position: relative;
    grid-area: feature;
    overflow: hidden;
    background:
        radial-gradient(circle at 88% 14%, rgba(174, 184, 255, 0.25), transparent 24%),
        var(--violet);
    color: var(--paper);
}

.event-card--feature::after {
    position: absolute;
    right: -3rem;
    bottom: -7rem;
    width: 16rem;
    aspect-ratio: 1;
    border: 1px solid rgba(217, 245, 106, 0.5);
    border-radius: 50%;
    box-shadow: 0 0 0 1.5rem rgba(217, 245, 106, 0.05), 0 0 0 3rem rgba(217, 245, 106, 0.04);
    content: "";
}

.event-card--moon {
    grid-area: moon;
    background: var(--blue);
    color: var(--night);
}

.event-card--meteor {
    grid-area: meteor;
    background: var(--lime);
    color: var(--night);
}

.event-label {
    position: relative;
    z-index: 1;
    margin-bottom: auto;
    font-size: 0.62rem;
    font-weight: 800;
    letter-spacing: 0.13em;
    line-height: 1.6;
    text-transform: uppercase;
}

.event-symbol {
    position: absolute;
    top: 2.5rem;
    right: 2rem;
    color: rgba(217, 245, 106, 0.8);
    font-family: Georgia, "Times New Roman", serif;
    font-size: clamp(5rem, 11vw, 10rem);
    line-height: 1;
}

.event-card h3 {
    position: relative;
    z-index: 1;
    max-width: 12ch;
    margin: 2rem 0 0.8rem;
    font-size: clamp(1.6rem, 3.1vw, 2.7rem);
    font-weight: 400;
    letter-spacing: -0.05em;
    line-height: 1;
}

.event-card--feature h3 {
    max-width: 10ch;
    font-size: clamp(2.4rem, 5vw, 5rem);
}

.event-card > p:not(.event-label) {
    position: relative;
    z-index: 1;
    max-width: 30rem;
    margin-bottom: 1.5rem;
    font-size: 0.87rem;
    line-height: 1.65;
}

.event-card a {
    position: relative;
    z-index: 1;
    margin-top: auto;
    font-size: 0.76rem;
    font-weight: 800;
    text-decoration-thickness: 1px;
    text-underline-offset: 0.25em;
}

.about {
    border-top: 1px solid rgba(23, 21, 37, 0.2);
}

.about-layout {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(18rem, 0.8fr);
    align-items: start;
    gap: clamp(2rem, 8vw, 7rem);
}

.about-layout > div {
    max-width: 34rem;
    color: var(--muted);
    font-size: 0.95rem;
    line-height: 1.8;
}

.visit-panel {
    display: grid;
    grid-template-columns: minmax(0, 1fr) minmax(18rem, 0.8fr);
    gap: 2rem;
    padding: clamp(2rem, 5vw, 4rem);
    background: var(--night);
    color: var(--paper);
}

.visit-panel .visit-copy > p:last-child {
    max-width: 28rem;
    margin-top: 1.25rem;
    color: #c7c3d2;
    font-size: 0.9rem;
    line-height: 1.7;
}

.visit-details {
    display: grid;
    align-content: center;
    gap: 0;
    margin: 0;
}

.visit-details div {
    display: grid;
    grid-template-columns: 5.5rem minmax(0, 1fr);
    gap: 1rem;
    padding-block: 0.9rem;
    border-bottom: 1px solid rgba(242, 237, 223, 0.22);
}

.visit-details dt {
    color: var(--lime);
    font-size: 0.7rem;
    font-weight: 800;
    letter-spacing: 0.1em;
    text-transform: uppercase;
}

.visit-details dd {
    margin: 0;
    color: #e2deeb;
    font-size: 0.82rem;
    line-height: 1.5;
    overflow-wrap: anywhere;
}

.site-footer {
    margin-top: 2rem;
    border-top: 1px solid rgba(23, 21, 37, 0.2);
    border-bottom: 0;
    color: var(--muted);
    font-size: 0.74rem;
}

.site-footer p {
    margin-bottom: 0;
}

.footer-brand {
    color: var(--night);
    font-weight: 800;
    letter-spacing: 0.05em;
    text-decoration: none;
    text-transform: uppercase;
}

@media (max-width: 58rem) {
    .hero {
        min-height: 32rem;
        grid-template-columns: minmax(0, 1fr) minmax(15rem, 0.85fr);
    }

    .hero-copy {
        padding: 2rem;
    }

    .event-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
        grid-template-rows: minmax(22rem, auto) minmax(17rem, auto);
        grid-template-areas:
            "feature feature"
            "moon meteor";
    }
}

@media (max-width: 42rem) {
    .page-shell {
        width: min(100% - 1.25rem, 78rem);
    }

    .notice-bar {
        flex-wrap: wrap;
        gap: 0.25rem 0.65rem;
        font-size: 0.68rem;
    }

    .site-header {
        align-items: flex-start;
        flex-direction: column;
        gap: 1rem;
    }

    .site-header nav {
        width: 100%;
        justify-content: space-between;
        gap: 0.5rem;
    }

    .hero {
        grid-template-columns: minmax(0, 1fr);
        margin-top: 0.75rem;
    }

    .hero-copy {
        padding: 2.25rem 1.5rem;
    }

    .hero h1 {
        font-size: clamp(3.4rem, 16vw, 5.5rem);
    }

    .sky-art {
        min-height: 22rem;
    }

    .sky-art__moon {
        width: min(65vw, 17rem);
    }

    .facts {
        grid-template-columns: minmax(0, 1fr);
    }

    .facts div + div {
        border-top: 1px solid rgba(23, 21, 37, 0.2);
        border-left: 0;
    }

    .section-heading {
        align-items: flex-start;
        flex-direction: column;
        gap: 0.75rem;
    }

    .event-grid {
        grid-template-columns: minmax(0, 1fr);
        grid-template-rows: auto;
        grid-template-areas:
            "feature"
            "moon"
            "meteor";
    }

    .event-card--feature {
        min-height: 27rem;
    }

    .event-card--moon,
    .event-card--meteor {
        min-height: 19rem;
    }

    .about-layout,
    .visit-panel {
        grid-template-columns: minmax(0, 1fr);
    }

    .visit-panel {
        padding: 2rem 1.5rem;
    }

    .site-footer {
        align-items: flex-start;
        flex-direction: column;
        gap: 0.75rem;
    }
}

@media (prefers-reduced-motion: reduce) {
    :root {
        scroll-behavior: auto;
    }
}
~~~

## Understand the layout

- The page shell keeps the content centered and limits its maximum width.
- Flexbox aligns the header, navigation, and footer content.
- CSS Grid places the hero content beside its illustration on wide screens.
- The event grid uses named areas to create an asymmetric card composition.
- Media queries redraw the hero, event cards, facts, and information panels at smaller widths.
- The lunar art uses CSS gradients, circles, and borders rather than an image asset.
- The skip link and focus styles support keyboard navigation.
- Every section link points to an ID on the page.

## Make it your own

- Change the observatory name and update the page title, brand, and footer together.
- Replace the sample events with skywatching sessions you would like to host.
- Adjust the palette while preserving strong text contrast.
- Change the moon size, orbit angle, and star positions in the CSS illustration.
- Add another session card and decide where it belongs in the grid.
- Change the visit details and replace the sample email before sharing the page.
- Resize the page around both media query breakpoints and check that each section remains easy to use.

## Project checklist

- The folder contains `index.html` and `styles.css` with matching names in the stylesheet link.
- The document includes a language, character encoding, viewport, description, and useful title.
- The page has one clear `<h1>` and a logical sequence of section headings.
- The header links point to existing section IDs.
- The event cards use reusable classes and meaningful article headings.
- The CSS illustration is decorative and hidden from assistive technology.
- Layouts adapt at narrow and wide widths without page-wide horizontal scrolling.
- Keyboard users can skip to main content and see focus on links.
- The page works without an external image, font, script, package, or framework.

| [Previous: Let Pages Adapt to Every Screen](057-let-pages-adapt-to-every-screen.md) | [Next: Present Code and Computer Input Clearly](059-present-code-and-computer-input-clearly.md) |
| --- | ---: |

## References

- [HTML structure](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
