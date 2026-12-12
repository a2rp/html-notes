| [Previous: Build a Coastal Cafe Page for Tamarind and Tide](041-build-tamarind-and-tide-cafe-page.md) | [Next: Group Related Content with HTML Div Containers](043-group-related-content-with-html-div-containers.md) |
| --- | ---: |

# 042 - Create a Personal Hobby Journal

**Course section:** HTML project

**Prerequisites:** Chapters 001 to 041

**Core idea:** Combine headings, paragraphs, links, and ordered, unordered, and description lists to make a personal page about hobbies.

## Project brief

Create **Weekend Field Notes**, a small journal page for someone who enjoys sketching, growing herbs, and taking long walks. The page introduces the journal, gives each hobby its own section, and ends with a simple weekend plan and a list of useful supplies.

The sample person and hobby details are fictional. Replace them with your own name, interests, and plans as you work.

The finished page will include:

- A compact site title and links to sections on the same page.
- A clear introduction with one main heading.
- Three hobby cards with descriptions and unordered lists.
- An ordered list for a weekend routine.
- A description list for supplies and how they are used.
- A contact link and a return-to-top link.
- A warm paper-inspired design with a responsive layout.

This project uses one HTML file with CSS in a `<style>` element. It needs no JavaScript, package installation, external images, or network connection.

## Choose the visual direction

Weekend Field Notes looks like a page from a well-used sketchbook. The background is a soft warm white, the text is a deep green-black, and muted leaf and clay tones distinguish the hobby cards.

| Role | Color | Use |
| --- | --- | --- |
| Paper | `#f4f0e6` | Page background |
| Ink | `#202820` | Main text and headings |
| Forest | `#315b48` | Navigation and buttons |
| Sage | `#dce5d7` | Sketching card |
| Apricot | `#f1dfcf` | Gardening card |
| Pale blue | `#dce7e9` | Walking card |
| Muted ink | `#626b60` | Supporting text |

## Create the project file

Create a folder named `weekend-field-notes` and a file inside it named `index.html`:

~~~text
weekend-field-notes/
|-- index.html
~~~

Write the page in `index.html`, save it, and open the file in a browser.

## Plan the page sections

Use a small set of sections that match the information on the page. Each link in the navigation points to an `id` on a section:

~~~html
<nav aria-label="Page sections">
    <a href="#hobbies">Hobbies</a>
    <a href="#weekend-plan">Weekend plan</a>
    <a href="#field-kit">Field kit</a>
</nav>

<section id="hobbies" aria-labelledby="hobbies-title">
    <h2 id="hobbies-title">Things I make time for</h2>
</section>
~~~

The value after `#` must match the section's `id`. IDs should be unique on the page.

## Give each hobby a clear heading and list

Each hobby is a separate `<article>` because it can stand on its own. An unordered list works well for ideas that do not need a fixed order:

~~~html
<article>
    <h3>Small-page sketching</h3>
    <p>I draw one ordinary detail from the day in a pocket notebook.</p>
    <ul>
        <li>Notice a shape or shadow.</li>
        <li>Draw it with a few simple lines.</li>
        <li>Add the date and one sentence.</li>
    </ul>
</article>
~~~

The complete page has three hobby articles. Give each one a short description and a list of practical activities.

## Put a weekend routine in order

Use an ordered list when a reader should follow steps in sequence:

~~~html
<ol>
    <li>Choose a notebook and a pencil.</li>
    <li>Walk to the garden before lunch.</li>
    <li>Write down one thing to try next week.</li>
</ol>
~~~

The browser numbers the items for you. Add or remove an `<li>` when the routine changes.

## Describe the field kit

A description list pairs a term with its explanation. Use `<dt>` for the item and `<dd>` for its purpose:

~~~html
<dl>
    <dt>Pocket notebook</dt>
    <dd>Holds quick sketches, plant notes, and walk observations.</dd>

    <dt>Reusable water bottle</dt>
    <dd>Keeps water nearby during a longer walk.</dd>
</dl>
~~~

Use one `<dd>` or several `<dd>` elements for each term, depending on how much detail is useful.

## Add useful links

Section links keep the page easy to browse. A mail link can open the visitor's email app:

~~~html
<a href="#hobbies">Explore the hobbies</a>
<a href="mailto:hello@example.com">Send a note</a>
~~~

Replace the sample email address with an address you are comfortable sharing, or change the link to another useful destination.

## Exercises

1. Change the journal title and the short introduction to describe a person you invent or yourself.
2. Replace one hobby with a different interest and write a two-sentence description for it.
3. Add a fourth activity to one of the unordered lists.
4. Add one step to the weekend routine and place it where it belongs in the sequence.
5. Add a new field-kit term with a useful explanation.
6. Add a navigation link to the new section you created and check that it jumps to the correct place.
7. Find every example value, including the email address, and decide whether it should be changed.

## Coding challenges

### Challenge 1 - Add a fourth hobby

Create another hobby article with a heading, a short description, and at least three unordered-list items. Give it a distinct card color in the CSS.

### Challenge 2 - Make a monthly goal list

Add a section with an ordered list of three small goals. Add a navigation link to it and choose goals that can be completed in one month.

### Challenge 3 - Add a favorite resource

Add a link to a book, walking route, or tutorial that relates to one hobby. Use descriptive link text so the destination is clear before it is opened.

### Challenge 4 - Personalize the field kit

Add three supplies you actually use. Pair every term with a clear explanation and remove the sample items that do not fit your page.

## Complete page

Copy the full example into `index.html`. Then edit the title, hobby details, routine, field kit, and email link to make the journal your own.

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <meta name="description" content="A small journal for creative hobbies and slow weekends.">
        <title>Weekend Field Notes</title>
        <style>
            :root {
                color-scheme: light;
                font-family: Georgia, "Times New Roman", serif;
                color: #202820;
                background: #f4f0e6;
            }

            * {
                box-sizing: border-box;
            }

            body {
                max-width: 1100px;
                margin: 0 auto;
                padding: 24px;
            }

            a {
                color: #315b48;
            }

            a:focus-visible {
                outline: 3px solid #b75d39;
                outline-offset: 4px;
            }

            .site-header,
            .site-footer {
                display: flex;
                align-items: center;
                justify-content: space-between;
                gap: 20px;
                border-bottom: 1px solid #c8c9b9;
                padding: 18px 0;
            }

            .site-title {
                margin: 0;
                color: #315b48;
                font-size: 1.1rem;
                letter-spacing: 0.08em;
                text-transform: uppercase;
            }

            nav {
                display: flex;
                flex-wrap: wrap;
                gap: 16px;
            }

            .hero {
                display: grid;
                grid-template-columns: 1.4fr 0.6fr;
                align-items: center;
                gap: 32px;
                padding: 76px 0 64px;
            }

            .eyebrow {
                color: #626b60;
                font-size: 0.8rem;
                letter-spacing: 0.14em;
                text-transform: uppercase;
            }

            h1,
            h2,
            h3,
            p {
                margin-top: 0;
            }

            h1 {
                max-width: 12ch;
                margin-bottom: 18px;
                font-size: clamp(2.8rem, 8vw, 6rem);
                line-height: 0.98;
            }

            h2 {
                margin-bottom: 12px;
                font-size: clamp(1.7rem, 4vw, 2.5rem);
            }

            h3 {
                margin-bottom: 10px;
                font-size: 1.35rem;
            }

            p,
            li,
            dd {
                line-height: 1.7;
            }

            .hero-copy {
                max-width: 620px;
                color: #626b60;
                font-family: Arial, sans-serif;
                font-size: 1.1rem;
            }

            .stamp {
                display: grid;
                width: min(100%, 230px);
                aspect-ratio: 1;
                place-items: center;
                justify-self: center;
                border: 1px solid #315b48;
                border-radius: 50%;
                color: #315b48;
                font-size: 4rem;
                transform: rotate(8deg);
            }

            .section-intro {
                max-width: 620px;
                color: #626b60;
                font-family: Arial, sans-serif;
            }

            .hobby-grid {
                display: grid;
                grid-template-columns: repeat(3, minmax(0, 1fr));
                gap: 16px;
                margin-top: 28px;
            }

            .hobby-card {
                min-width: 0;
                padding: 24px;
                border: 1px solid #c8c9b9;
                border-radius: 4px 24px 4px 24px;
            }

            .hobby-card:nth-child(1) {
                background: #dce5d7;
            }

            .hobby-card:nth-child(2) {
                background: #f1dfcf;
            }

            .hobby-card:nth-child(3) {
                background: #dce7e9;
            }

            .hobby-card p,
            .hobby-card ul {
                font-family: Arial, sans-serif;
            }

            .hobby-card ul {
                padding-left: 20px;
            }

            .two-column {
                display: grid;
                grid-template-columns: repeat(2, minmax(0, 1fr));
                gap: 44px;
                margin-top: 72px;
                padding-top: 32px;
                border-top: 1px solid #c8c9b9;
            }

            .two-column ol,
            .two-column dl {
                font-family: Arial, sans-serif;
            }

            dt {
                margin-top: 16px;
                color: #315b48;
                font-weight: bold;
            }

            dd {
                margin-left: 0;
                color: #626b60;
            }

            .contact-note {
                margin-top: 64px;
                padding: 28px;
                background: #202820;
                color: #f4f0e6;
            }

            .contact-note a {
                color: #f1c59f;
            }

            .site-footer {
                margin-top: 48px;
                border-top: 1px solid #c8c9b9;
                border-bottom: 0;
                color: #626b60;
                font-family: Arial, sans-serif;
            }

            @media (max-width: 720px) {
                body {
                    padding: 16px;
                }

                .site-header,
                .site-footer {
                    align-items: flex-start;
                    flex-direction: column;
                }

                .hero {
                    grid-template-columns: 1fr;
                    padding: 56px 0 44px;
                }

                .stamp {
                    width: 130px;
                    justify-self: start;
                    font-size: 2.6rem;
                }

                .hobby-grid,
                .two-column {
                    grid-template-columns: 1fr;
                }

                .two-column {
                    gap: 28px;
                    margin-top: 48px;
                }
            }
        </style>
    </head>
    <body>
        <header class="site-header" id="top">
            <p class="site-title">Weekend Field Notes</p>
            <nav aria-label="Page sections">
                <a href="#hobbies">Hobbies</a>
                <a href="#weekend-plan">Weekend plan</a>
                <a href="#field-kit">Field kit</a>
            </nav>
        </header>

        <main>
            <section class="hero" aria-labelledby="page-title">
                <div>
                    <p class="eyebrow">A small journal for making time</p>
                    <h1 id="page-title">Good days have room to wander.</h1>
                    <p class="hero-copy">A place to collect the little rituals that make a weekend feel like your own.</p>
                </div>
                <div class="stamp" aria-hidden="true">✳</div>
            </section>

            <section id="hobbies" aria-labelledby="hobbies-title">
                <p class="eyebrow">01 / Favorite ways to spend an hour</p>
                <h2 id="hobbies-title">Things I make time for</h2>
                <p class="section-intro">These are slow hobbies. There is no score to keep and no perfect result to reach.</p>

                <div class="hobby-grid">
                    <article class="hobby-card">
                        <h3>Small-page sketching</h3>
                        <p>I draw one ordinary detail from the day in a pocket notebook.</p>
                        <ul>
                            <li>Notice a shape or shadow.</li>
                            <li>Draw it with a few simple lines.</li>
                            <li>Add the date and one sentence.</li>
                        </ul>
                    </article>

                    <article class="hobby-card">
                        <h3>Window herbs</h3>
                        <p>A few pots of mint and basil make the kitchen feel more alive.</p>
                        <ul>
                            <li>Check the soil before watering.</li>
                            <li>Trim a handful for lunch.</li>
                            <li>Write down new leaves to notice.</li>
                        </ul>
                    </article>

                    <article class="hobby-card">
                        <h3>Long-way walks</h3>
                        <p>I leave room for a side street, a park bench, or a new view.</p>
                        <ul>
                            <li>Pick a new route.</li>
                            <li>Take water and a light jacket.</li>
                            <li>Save one interesting place for later.</li>
                        </ul>
                    </article>
                </div>
            </section>

            <div class="two-column">
                <section id="weekend-plan" aria-labelledby="plan-title">
                    <p class="eyebrow">02 / A loose plan</p>
                    <h2 id="plan-title">Saturday, at an easy pace</h2>
                    <ol>
                        <li>Make tea and choose a notebook page.</li>
                        <li>Water the herbs and sketch one new leaf.</li>
                        <li>Walk to the riverside before the afternoon gets warm.</li>
                        <li>Write down a small idea for next weekend.</li>
                    </ol>
                </section>

                <section id="field-kit" aria-labelledby="kit-title">
                    <p class="eyebrow">03 / Useful little things</p>
                    <h2 id="kit-title">The field kit</h2>
                    <dl>
                        <dt>Pocket notebook</dt>
                        <dd>Holds quick sketches, plant notes, and walk observations.</dd>

                        <dt>Soft pencil</dt>
                        <dd>Makes light marks that are easy to change.</dd>

                        <dt>Reusable water bottle</dt>
                        <dd>Keeps water close during a longer walk.</dd>
                    </dl>
                </section>
            </div>

            <aside class="contact-note" aria-labelledby="note-title">
                <p class="eyebrow">A note to a fellow wanderer</p>
                <h2 id="note-title">What do you like making time for?</h2>
                <p>Trade a small idea for a quiet weekend.</p>
                <a href="mailto:hello@example.com">Send a note</a>
            </aside>
        </main>

        <footer class="site-footer">
            <p>Weekend Field Notes / Written for slow days</p>
            <a href="#top">Back to the beginning</a>
        </footer>
    </body>
</html>
~~~

## Understand the finished page

- The page has one `<h1>` and each main area begins with an `<h2>`.
- Each hobby is an `<article>` with its own heading, description, and unordered list.
- The weekend plan uses an ordered list because its steps have a sequence.
- The field kit uses a description list to pair each item with its purpose.
- The navigation links use fragment identifiers to jump to page sections.
- The decorative stamp is hidden from screen readers because it adds no information.
- The CSS media query stacks the layout on narrower screens.

## Make it your own

- Replace the project title with a name that fits your interests.
- Write about hobbies you really enjoy or invent a fictional journal owner.
- Change each list so it contains useful details instead of generic filler.
- Adjust the colors and choose a different visual direction.
- Add a hobby section and a matching in-page navigation link.
- Replace the sample email address or remove the contact section.
- Resize the browser and check that every section remains readable.
- Use the Tab key to move through every link and confirm that focus is visible.

## Project checklist

- The document has a doctype, language, character encoding, viewport, and useful page title.
- The page has one clear `<h1>` and headings in a sensible order.
- Every navigation link points to an existing, unique section ID.
- Hobby activities use unordered lists, and routine steps use an ordered list.
- Every description-list term has a useful explanation.
- The page uses original text and clearly identifies sample details that need replacing.
- The layout adapts to a narrow screen and links are keyboard accessible.
- The page opens without an external image, script, package, or service.

| [Previous: Build a Coastal Cafe Page for Tamarind and Tide](041-build-tamarind-and-tide-cafe-page.md) | [Next: Group Related Content with HTML Div Containers](043-group-related-content-with-html-div-containers.md) |
| --- | ---: |

## References

- [HTML structure](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
