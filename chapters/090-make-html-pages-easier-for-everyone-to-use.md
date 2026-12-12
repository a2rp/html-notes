| [Previous: Build the Afterdark Observatory Media Guide](089-build-the-afterdark-observatory-media-guide.md) | [Next: Add Helpful ARIA to HTML Interfaces](091-add-helpful-aria-to-html-interfaces.md) |
| --- | ---: |

# 090 - Make HTML Pages Easier for Everyone to Use

**Main idea:** Build HTML pages that work for people with different ways of seeing, hearing, moving, reading, and interacting. Use meaningful HTML, clear labels, text alternatives, and keyboard-friendly controls.

**Prerequisites:** Chapters 001 to 089

## What web accessibility means

Web accessibility means making websites and tools usable by as many people as possible, including people with disabilities. A page may be used with a screen reader, keyboard, voice input, zoom, captions, a small screen, or a combination of tools. Temporary situations matter too: a person might have a broken mouse, a noisy room, or a slow connection.

HTML can make information and controls understandable to browsers and assistive technologies. For example, a real button has built-in keyboard behavior, while a styled paragraph does not. Accessible pages also benefit people who do not use assistive technology because clear structure and labels help everyone understand what to do.

Accessibility is not one attribute to add at the end. It is a way to make content, structure, and interaction choices throughout a page.

## Start with a useful document structure

Use elements for their meaning. A page can have a header, navigation, main content, and footer:

```html
<body>
    <header>
        <a href="index.html">Harbor Learning Room</a>
        <nav aria-label="Main navigation">
            <a href="visits.html">Plan a visit</a>
            <a href="learn.html">Learn about the coast</a>
        </nav>
    </header>

    <main>
        <h1>Explore the living shoreline</h1>
        <p>Find practical details for your visit.</p>
    </main>

    <footer>
        <p>Harbor Learning Room</p>
    </footer>
</body>
```

`<header>`, `<nav>`, `<main>`, and `<footer>` communicate the broad purpose of page areas. A page should have one main content area. If there are multiple navigation areas, give them different labels so people can tell them apart.

Use native elements before adding ARIA roles. For example, use `<nav>` for navigation and `<button>` for an action. Native elements come with expected behavior that generic elements do not.

## Give the page a title and language

The document title tells visitors what page is open. The `lang` attribute identifies the main language of the page:

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Plan a Visit - Harbor Learning Room</title>
</head>
<body>
    <h1>Plan a visit</h1>
</body>
</html>
```

Use the appropriate language code for the page. If a short phrase inside an English page switches to another language, identify the language on that phrase when you know it:

```html
<p>The guide welcomes visitors with <span lang="es">bienvenidas</span>.</p>
```

The title and language help people orient themselves, especially when they move between several pages or listen to the page with speech output.

## Keep headings in a meaningful order

Headings describe the structure of a page. Start with a main `<h1>`, then use `<h2>` for major sections and `<h3>` for a subsection inside an `<h2>` section:

```html
<h1>Explore the living shoreline</h1>

<section>
    <h2>Before your visit</h2>
    <h3>What to bring</h3>
    <p>Bring water, a sun hat, and comfortable shoes.</p>
</section>

<section>
    <h2>What you can discover</h2>
    <p>Look for small crabs, seaweed, and tide pools.</p>
</section>
```

Choose a heading level based on its place in the content, not its default font size. CSS can change how a heading looks. Do not choose a heading only because it appears larger or smaller.

Avoid skipping levels when it would make the structure confusing. A heading is not just bold text; it helps visitors scan and navigate the page.

## Write links that make sense out of context

People may navigate by reading a list of links without the surrounding paragraph. Make the link text describe its destination or action:

```html
<p>Read the <a href="tide-pool-guide.html">tide pool safety guide</a>.</p>
```

Avoid a long list of repeated links that only say "click here" or "read more". If a short link label needs more detail, add context near the link or use an accessible name that clearly identifies its purpose.

For an image link, the image's alternative text should describe the link's destination or action:

```html
<a href="visit-booking.html">
    <img src="images/calendar-icon.png" alt="Book a visit">
</a>
```

If a link opens a new tab, tell visitors when that matters. Do not use an empty link or a `href` that points nowhere as a substitute for a button.

## Choose helpful alternative text for images

The `alt` value depends on why the image is on the page. Write alternative text that serves the same purpose as the image in its context.

### Informative image

If the image adds information, describe the important information briefly:

```html
<img
    src="images/tide-pool-zones.png"
    alt="Diagram showing the high, middle, and low tide pool zones">
```

Do not add "image of" by default. The image element already communicates that it is an image.

### Decorative image

If an image is purely decorative and adds no information, use an empty `alt` value so assistive technology can skip it:

```html
<img src="images/wave-divider.svg" alt="">
```

Do not omit the `alt` attribute. An absent value can cause a screen reader to announce a file name instead.

### Functional image

If an image is the only content of a button or link, describe what it does or where it goes:

```html
<a href="map.html">
    <img src="images/map-pin.svg" alt="Open the shoreline map">
</a>
```

### Complex image

For a detailed chart or map, a short `alt` value may not carry all the information. Give it a short name and include the essential details in nearby text:

```html
<figure>
    <img
        src="images/tide-calendar.png"
        alt="Tide calendar for May">
    <figcaption>
        The lowest tides occur on May 6, 7, 20, and 21. The full table below
        lists the time and height for each day.
    </figcaption>
</figure>
```

Avoid putting long paragraphs into `alt`. The text alternative should be concise, while detailed information can be provided in the page itself.

## Label every form control

Give each input a visible label. Connect a `<label>` to its control by matching the label's `for` value to the input's `id`:

```html
<label for="visitor-name">Your name</label>
<input id="visitor-name" name="visitorName" type="text">
```

Clicking the label can focus or activate its control. The label also helps assistive technology announce what information belongs in the field.

A placeholder is an example or brief hint. It disappears when the visitor types, so it should not replace a label:

```html
<label for="visitor-email">Email address</label>
<input
    id="visitor-email"
    name="email"
    type="email"
    autocomplete="email"
    placeholder="you@example.com">
```

Group related controls with `<fieldset>` and explain the group with `<legend>`:

```html
<fieldset>
    <legend>Choose a visit time</legend>

    <input id="morning" name="visitTime" type="radio" value="morning">
    <label for="morning">Morning</label>

    <input id="afternoon" name="visitTime" type="radio" value="afternoon">
    <label for="afternoon">Afternoon</label>
</fieldset>
```

For a required field, show that it is required in text and use the `required` attribute. Do not rely on color alone to communicate a requirement or an error:

```html
<label for="contact-email">Email address (required)</label>
<input id="contact-email" name="email" type="email" required>
```

## Use buttons for actions

Use `<button>` when a visitor performs an action, such as submitting a form. Use `<a>` when they go to another page or location:

```html
<a href="visit-details.html">Read visit details</a>

<button type="submit">Send visit request</button>
```

Native buttons can be reached and activated with a keyboard. A `<div>` with a click handler is not automatically a keyboard-accessible button. If you are learning HTML, choose the native element instead of recreating its behavior.

Buttons inside a form submit the form by default. Set the `type` attribute to make the intention clear:

```html
<button type="submit">Send</button>
<button type="reset">Clear form</button>
<button type="button">Show directions</button>
```

## Make keyboard navigation possible

Some people use a keyboard instead of a mouse. Native links, buttons, and form controls can be reached with the Tab key and activated with their standard keys. Keep focus visible so visitors can tell which item is active.

```html
<a href="#main-content" class="skip-link">Skip to main content</a>

<header>
    <nav aria-label="Main navigation">
        <a href="index.html">Home</a>
        <a href="visit.html">Visit</a>
    </nav>
</header>

<main id="main-content">
    <h1>Plan a shoreline visit</h1>
</main>
```

The link needs to point to the main element's `id`. A skip link lets keyboard visitors bypass repeated navigation. It can be visually hidden until focused, but its focus state must remain visible.

```css
.skip-link {
    position: absolute;
    top: 0;
    left: -10000px;
}

.skip-link:focus {
    left: 1rem;
    top: 1rem;
    z-index: 1;
    padding: 0.75rem;
    background: white;
    color: black;
}

a:focus-visible,
button:focus-visible,
input:focus-visible,
select:focus-visible,
textarea:focus-visible {
    outline: 3px solid currentColor;
    outline-offset: 3px;
}
```

Do not remove the focus outline unless you provide another clear focus indicator. Try the whole page using only Tab, Shift+Tab, Enter, Space, and arrow keys where appropriate.

## Make information available without color alone

Color can support meaning, but it should not be the only way to tell information apart. Add a text label, icon with a text alternative, or another visible cue:

```html
<p><strong>Closed:</strong> The north path is closed today.</p>
<p><strong>Open:</strong> The harbor loop is available.</p>
```

For CSS, choose text and background colors with enough contrast to read. Also check that text can be enlarged and the page can reflow on narrow screens without losing content. These visual checks complement the meaningful HTML structure.

## Structure data tables with headers

Use a table for data, not for page layout. Give it a caption and mark header cells with `<th>`:

```html
<table>
    <caption>Today's guided shoreline walks</caption>
    <thead>
        <tr>
            <th scope="col">Start time</th>
            <th scope="col">Route</th>
            <th scope="col">Places left</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>9:30 am</td>
            <td>Harbor loop</td>
            <td>4</td>
        </tr>
        <tr>
            <td>1:00 pm</td>
            <td>Tide pool path</td>
            <td>2</td>
        </tr>
    </tbody>
</table>
```

`scope="col"` indicates that a header applies to cells in its column. A caption tells visitors what the table contains. Add row headers with `scope="row"` when each row has a heading:

```html
<tr>
    <th scope="row">Harbor loop</th>
    <td>1.2 km</td>
    <td>Mostly level</td>
</tr>
```

## Add captions and transcripts to media

Captions provide synchronized text for video speech and important sounds. A transcript provides the words in a separate text form. For an audio-only recording, provide a transcript or an accurate sound description where that information matters.

```html
<video controls>
    <source src="media/tide-pool-tour.mp4" type="video/mp4">
    <track
        src="media/tide-pool-tour-en.vtt"
        kind="captions"
        srclang="en"
        label="English captions">
</video>

<h2>Transcript</h2>
<p>The guide points to a sea star beside the lower pool...</p>
```

Make sure the VTT file exists, uses valid cues, and matches the clip. Do not assume automatic captions are accurate without reviewing them. If the video communicates important visual details that are not spoken, describe them in the page or provide an audio description.

## Use ARIA only when native HTML is not enough

ARIA can add information about a control or region, but it does not give a generic element the full behavior of a native control. Prefer `<button>`, `<label>`, `<nav>`, and other semantic HTML first.

For example, `aria-label` can give an otherwise unlabeled landmark a name:

```html
<nav aria-label="Main navigation">
    <a href="index.html">Home</a>
    <a href="visit.html">Plan a visit</a>
</nav>
```

If the page has a second navigation area, give it a different label:

```html
<nav aria-label="Related guides">
    <a href="tide-pools.html">Tide pool guide</a>
    <a href="shore-birds.html">Shore bird guide</a>
</nav>
```

Do not add ARIA attributes just to make markup look more accessible. An incorrect accessible name or state can make a control harder to use. Do not apply `aria-hidden="true"` to content that contains a focusable link, button, or input.

## A small accessible page example

This example brings together a language, title, landmarks, heading order, a labeled form, and a descriptive link:

```html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Ask a Shore Guide - Harbor Learning Room</title>
</head>
<body>
    <a href="#main-content">Skip to main content</a>

    <header>
        <p>Harbor Learning Room</p>
        <nav aria-label="Main navigation">
            <a href="index.html">Home</a>
            <a href="visit.html">Plan a visit</a>
        </nav>
    </header>

    <main id="main-content">
        <h1>Ask a shore guide</h1>
        <p>Send a question about the shoreline or your visit.</p>

        <form action="/questions" method="post">
            <p>
                <label for="question-email">Your email address</label>
                <input
                    id="question-email"
                    name="email"
                    type="email"
                    autocomplete="email"
                    required>
            </p>

            <p>
                <label for="question-message">Your question</label>
                <textarea
                    id="question-message"
                    name="message"
                    rows="5"
                    required></textarea>
            </p>

            <button type="submit">Send your question</button>
        </form>

        <p>
            Read the <a href="visit-access.html">access details for your visit</a>.
        </p>
    </main>

    <footer>
        <p>Harbor Learning Room</p>
    </footer>
</body>
</html>
```

The form action in this example needs a real server route before it can send a question. Good HTML labels improve the form, but they do not create a working backend.

## Test with more than one method

No single check finds every accessibility issue. Use several small checks while building:

1. Navigate using only the keyboard. Check focus order and visible focus.
2. Zoom in and make the window narrow. Check that content remains available.
3. Read the page headings and links out of context. Check that their purpose is clear.
4. Check that every input has a label and every required field is explained.
5. Check image alternatives, captions, transcripts, and table headings.
6. Use a screen reader or accessibility inspection tool when available.
7. Run an automated checker, then manually review its findings.

Automated tools can find some coding problems, but they cannot decide whether an image description is useful or whether instructions make sense. Human review and testing with different ways of interacting are still important.

## Common mistakes to avoid

- Using headings for visual size instead of content structure.
- Skipping meaningful labels because a placeholder is visible.
- Writing `alt="photo"` for every image or repeating a nearby caption word for word.
- Omitting `alt` instead of using `alt=""` for a decorative image.
- Using color as the only way to identify status or errors.
- Removing keyboard focus outlines without adding a visible replacement.
- Building a clickable `<div>` when a native link or button fits.
- Giving two different navigation regions the same unclear name.
- Adding ARIA that conflicts with the element's actual purpose.
- Assuming an automated checker proves a page is accessible.
- Publishing audio or video without appropriate captions, transcripts, or descriptions.

## Exercises

1. In your own words, what does web accessibility help people do?
2. Name three different ways a person might interact with a web page.
3. What is the purpose of the `lang` attribute on the `<html>` element?
4. Write a useful page title and main heading for a tide pool safety page.
5. Why should heading levels describe structure instead of visual size?
6. Rewrite the link text "click here" so its destination is clear for a link to a visit guide.
7. When should an image use `alt=""`?
8. Write alternative text for an image that shows three tide pool zones.
9. What should alternative text do when an image is the only content in a link?
10. Why is a placeholder not a replacement for a form label?
11. Connect a label called "Visit date" to a date input with an `id`.
12. Which elements can group related radio buttons and name the group?
13. Which is better for an action: a `<button>` or a clickable `<div>`? Why?
14. What does a skip link allow a keyboard visitor to do?
15. Name three keys a visitor might use to navigate and activate native controls.
16. Give an example of information that should not be communicated by color alone.
17. What do `<caption>` and `<th scope="col">` add to a data table?
18. What is one difference between captions and a transcript?
19. Why should you be careful with `aria-hidden="true"` around interactive content?
20. Name two things automated accessibility tools cannot reliably judge about page content.

## Coding challenges

### Challenge 1 - Repair the page outline

Create a page with one `<h1>`, two major `<h2>` sections, and nested `<h3>` headings where needed. Add a useful title, language, header, navigation, main content, and footer.

### Challenge 2 - Describe an image collection

Make a three-image page with one informative image, one decorative image, and one image link. Give each the right alternative text for its purpose. Add a caption or nearby details for one complex image.

### Challenge 3 - Build a labeled visit form

Create a visit request form with a name, email, date, radio group for visit time, and message. Associate every label, group the radio options with a fieldset and legend, and identify required fields in text.

### Challenge 4 - Make a keyboard-friendly guide

Build a page with a skip link, navigation, useful links, and two buttons. Navigate through it without a mouse. Add CSS so keyboard focus is always visible.

### Challenge 5 - Accessibility review pass

Review one of your earlier HTML pages. Check its language, title, headings, links, images, form labels, keyboard path, color-only messages, and media alternatives. Fix at least five issues and write a short note describing each change.

## Quick review

- Accessibility helps people with different abilities and tools use a page.
- Use semantic HTML, a clear heading structure, useful page titles, and a document language.
- Write descriptive links and choose image alternatives based on the image's purpose.
- Associate visible labels with every form control and group related choices.
- Use native links and buttons, preserve visible keyboard focus, and provide a skip link on long repeated navigation.
- Do not rely on color alone. Use captions, transcripts, and descriptions for media where needed.
- Use tables for data and identify their captions and headers.
- Prefer native HTML before adding ARIA.
- Combine automated checks with keyboard, zoom, and human review.

| [Previous: Build the Afterdark Observatory Media Guide](089-build-the-afterdark-observatory-media-guide.md) | [Next: Add Helpful ARIA to HTML Interfaces](091-add-helpful-aria-to-html-interfaces.md) |
| --- | ---: |

## References

- [Web accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility)
