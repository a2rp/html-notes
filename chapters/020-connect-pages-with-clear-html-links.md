| [Previous: Build a Home for Original Words](019-build-a-home-for-original-words.md) | [Next: Give Links Clear Colors for Every State](021-give-links-clear-colors-for-every-state.md) |
| --- | ---: |

# 020 - Connect Pages with Clear HTML Links

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 019

**Core idea:** Use the anchor element to connect pages, websites, files, and sections. A useful link clearly tells people where it goes and uses the right kind of destination.

## What you will learn

- Create a link with the `<a>` element and its `href` attribute.
- Write link text that describes the destination.
- Tell an absolute URL from a relative path.
- Link between files and folders in a small website.
- Jump to a section using a fragment link and an element ID.
- Open a destination in the current tab or a new tab.
- Make email, phone, image, and download links.
- Style link states while keeping them easy to identify.
- Practice with exercises and a coding challenge.

## What is a link?

A link, also called a hyperlink, takes a visitor to a destination. That destination can be another page, a place lower on the same page, another website, an email address, a phone action, or a file.

The `<a>` element creates a link. Its `href` attribute gives the destination, and the content between the opening and closing tags becomes the link people can activate:

~~~html
<a href="https://parks.example/coastal-walks">Browse coastal walks</a>
~~~

Here, `https://parks.example/coastal-walks` is the destination. `Browse coastal walks` is the visible link text. The `.example` ending is reserved for examples, so replace it with the actual address when you make a real site.

## Write link text that explains the destination

People often scan a page by its links. Link text should make sense when read by itself and should describe what opens after activation.

~~~html
<p>Read the <a href="field-guide.html">complete field guide</a>.</p>
<p><a href="trail-map.pdf">Download the trail map (PDF)</a>.</p>
~~~

Avoid vague text such as `click here`, `read more`, or `this link` when it does not explain the destination:

~~~html
<!-- Vague: the destination is unclear when scanned. -->
<a href="field-guide.html">Click here</a>

<!-- Clear: the words describe what the link opens. -->
<a href="field-guide.html">Read the complete field guide</a>
~~~

If a page contains several links, give each one enough context to tell it apart from the others:

~~~html
<ul>
    <li><a href="walks/salt-marsh-loop.html">Salt Marsh Loop route details</a></li>
    <li><a href="walks/harbor-steps.html">Harbor Steps route details</a></li>
    <li><a href="walks/dune-lookout.html">Dune Lookout route details</a></li>
</ul>
~~~

## Link to another page in your website

When two files are in the same folder, use the other filename as the path:

~~~text
drift-atlas/
|-- index.html
|-- contact.html
~~~

From `index.html`, link to `contact.html` like this:

~~~html
<a href="contact.html">Contact Drift Atlas</a>
~~~

The path is relative because it is written from the location of the current HTML file.

If the destination is in a folder below the current one, include the folder name:

~~~text
drift-atlas/
|-- index.html
|-- walks/
    |-- salt-marsh-loop.html
~~~

From `index.html`, link to the walk page with:

~~~html
<a href="walks/salt-marsh-loop.html">Explore the Salt Marsh Loop</a>
~~~

To travel up one folder level from `walks/salt-marsh-loop.html`, use `../`:

~~~html
<!-- From walks/salt-marsh-loop.html, return to index.html. -->
<a href="../index.html">Return to the Drift Atlas home page</a>
~~~

Each `../` moves up one folder. Two levels up can be written as `../../`. Count the folders from the current file to work out the path.

## Link to another website

An absolute URL includes the scheme and domain, usually starting with `https://`:

~~~html
<a href="https://parks.example/river-observations">Read the river observations</a>
~~~

Use an absolute URL when the destination is on a different website. A relative path is usually easier to maintain for pages and files inside your own site.

## Compare absolute URLs and relative paths

These links point to different kinds of destinations:

~~~html
<!-- Absolute URL: a different website. -->
<a href="https://museum.example/exhibits/tide-lines">Visit the Tide Lines exhibit</a>

<!-- Relative path: another file in this website. -->
<a href="exhibits/tide-lines.html">Read the Tide Lines exhibit page</a>
~~~

A website might have this folder structure:

~~~text
drift-atlas/
|-- index.html
|-- about.html
|-- walks/
    |-- salt-marsh-loop.html
|-- files/
    |-- shore-checklist.pdf
~~~

From `index.html`, the relative paths are:

~~~html
<a href="about.html">About the guide</a>
<a href="walks/salt-marsh-loop.html">Read the Salt Marsh Loop route</a>
<a href="files/shore-checklist.pdf">Open the shore checklist</a>
~~~

From `walks/salt-marsh-loop.html`, the home page is one level up:

~~~html
<a href="../index.html">Drift Atlas home</a>
~~~

In this beginner project, use paths based on where the current file is saved. A path beginning with `/` starts at the website's root on a web server, which can behave differently if you open a file directly from your computer.

## Jump to a section on the same page

Give the destination element a unique `id`. Then set the link's `href` to that ID with a `#` in front:

~~~html
<nav aria-label="On this page">
    <a href="#route">Route</a>
    <a href="#conditions">Conditions</a>
    <a href="#contact">Contact</a>
</nav>

<section id="route">
    <h2>The Salt Marsh Loop</h2>
    <p>A quiet walk beside the upper inlet.</p>
</section>

<section id="conditions">
    <h2>Check the conditions</h2>
    <p>Review the weather and tide before you leave.</p>
</section>

<section id="contact">
    <h2>Contact the guide team</h2>
    <p>Send a question before your visit.</p>
</section>
~~~

The fragment value must match the destination ID exactly. IDs are case-sensitive in fragment matching and should appear only once per page.

The same pattern can link to a section on a different page:

~~~html
<a href="walks/salt-marsh-loop.html#conditions">Check Salt Marsh Loop conditions</a>
~~~

This opens the route page and asks the browser to move to the element whose `id` is `conditions`.

Add an ID to the top of a page to make a back-to-top link:

~~~html
<body id="top">
    <main>
        <h1>Drift Atlas</h1>
        <p>Walk slowly. Leave the shore as you found it.</p>
    </main>

    <a href="#top">Back to the beginning</a>
</body>
~~~

Use an ID that explains the destination, such as `#opening-hours`, rather than a vague name such as `#thing2`.

## Choose whether to use the current tab or a new tab

By default, a link opens its destination in the current browsing context. You can state that default explicitly with `target="_self"`:

~~~html
<a href="about.html" target="_self">About this guide</a>
~~~

Use `target="_blank"` when you intentionally want a destination to open in a new tab or window. Tell people that it opens a new tab, then include `rel="noopener"`:

~~~html
<a
    href="https://parks.example/accessibility"
    target="_blank"
    rel="noopener"
>
    Read the park accessibility guide (opens in a new tab)
</a>
~~~

Do not open every link in a new tab. Keeping the normal behavior lets visitors decide how they want to browse. The values `_parent` and `_top` are mainly useful for pages that use frames, which are outside this beginner chapter.

## Link to an email address

Use `mailto:` in `href` to create a link that starts a new email in a visitor's mail application:

~~~html
<a href="mailto:hello@drift-atlas.example">Email the Drift Atlas team</a>
~~~

You may add a suggested subject. In an HTML attribute, write `&amp;` when separating multiple query values:

~~~html
<a href="mailto:hello@drift-atlas.example?subject=Route%20question">
    Ask a question about a route
</a>
~~~

The `.example` address is a placeholder, not a real contact inbox. A mail link only opens a mail application. It does not send the message by itself.

## Link to a phone number

Use `tel:` to make a phone link. It is especially useful on phones, where a visitor may choose to call the number:

~~~html
<a href="tel:+15550102020">Call the guide desk at +1 555 010 2020</a>
~~~

Keep the destination in a machine-readable form and show a readable number to visitors. The example number is fictional.

## Make an image a link

Put an `img` element inside an anchor when the image itself should activate the link:

~~~html
<a href="walks/salt-marsh-loop.html">
    <img
        src="images/salt-marsh-boardwalk.jpg"
        alt="Wooden boardwalk through the Salt Marsh Loop"
    >
</a>
~~~

The image's `alt` text should describe the image when it provides meaningful information. If the image is purely decorative and the link already has another visible label, use `alt=""` so screen readers do not announce unnecessary text.

For an image and text that form one link, avoid repeating the same words in both the alternative text and visible label:

~~~html
<a href="walks/salt-marsh-loop.html">
    <img src="images/salt-marsh-boardwalk.jpg" alt="">
    <span>Explore the Salt Marsh Loop</span>
</a>
~~~

The visible words name the destination, so the image can be decorative in this example.

## Link to a downloadable file

An anchor can link to a file. Add `download` when the intended action is to save a same-origin file to the visitor's device:

~~~html
<a href="files/shore-checklist.pdf" download="shore-checklist.pdf">
    Download the shore checklist (PDF)
</a>
~~~

The file must exist at the given path. Browsers may handle files differently depending on the server and file type, so label the format when it helps visitors choose.

## Style links without hiding that they are links

CSS can change how links look. Keep an underline or another clear visual cue so visitors can tell link text from ordinary text. Also provide a visible keyboard focus style:

~~~html
<style>
    a {
        color: #174f91;
        text-underline-offset: 0.18em;
    }

    a:visited {
        color: #704276;
    }

    a:hover {
        color: #9a3c20;
    }

    a:focus-visible {
        outline: 3px solid #153d72;
        outline-offset: 3px;
    }

    a:active {
        color: #762c16;
    }
</style>
~~~

- `:link` can select an unvisited link.
- `:visited` can select a link the visitor has visited.
- `:hover` applies while a pointer is over the link.
- `:focus-visible` shows which link has keyboard focus.
- `:active` applies while the link is being activated.

Do not use color as the only sign that text is a link. Keep link text descriptive and use an underline or another shape or style cue.

## Use a link for navigation and a button for an action

An anchor takes the visitor somewhere. A button performs an action on the current page, such as submitting a form or opening a menu:

~~~html
<a href="visit.html">Read visitor information</a>
<button type="button">Open the route filters</button>
~~~

Do not use `href="#"` as a pretend button. It can jump the visitor to the top of the page and does not describe a real destination. Do not put a button inside an anchor or an anchor inside a button.

## Fix a link that does not work

When a link leads to the wrong place or an error page, check the destination:

1. Confirm that the visible `href` value is the path or URL you intended.
2. For a relative path, count folders from the current HTML file.
3. Confirm that the destination file exists and its spelling matches.
4. For a fragment, check that an element has the matching `id`.
5. Check capitalization, file extensions, and folder names.
6. If using a link to another website, include the full `https://` URL.

These two fragment names do not match because their capitalization differs:

~~~html
<a href="#TrailRules">Read the trail rules</a>
<section id="trail-rules">
    <h2>Trail rules</h2>
</section>
~~~

Update the link to `href="#trail-rules"` so it matches the section ID.

## Exercises

### Exercise 1 - Add a basic link

Create a link to `welcome.html` with the visible text `Read the welcome page`.

### Exercise 2 - Improve unclear link text

Rewrite each link so its purpose is clear:

~~~html
<a href="safety.html">Click here</a>
<a href="map.pdf">More</a>
~~~

### Exercise 3 - Identify the URL type

Label each destination as an absolute URL or a relative path:

1. `https://coast.example/visitor-info`
2. `visitor-info.html`
3. `walks/east-dune.html`
4. `../index.html`

### Exercise 4 - Link to a nested page

Given `home.html` beside a `stories` folder containing `shoreline.html`, write the link from `home.html` to `shoreline.html`.

### Exercise 5 - Return to the parent folder

Given `stories/shoreline.html` and `home.html` in the parent folder, write a link from `shoreline.html` to `home.html`.

### Exercise 6 - Jump to a section

Write a link to a section with the ID `packing-list`. Then write the opening tag for the destination section.

### Exercise 7 - Find the fragment mismatch

Explain why this link does not reach its section, then fix it:

~~~html
<a href="#LowTide">Check low tide notes</a>
<h2 id="low-tide">Low tide notes</h2>
~~~

### Exercise 8 - Link to another page section

The page `walks/cliff-path.html` has a section with `id="access"`. Write a link from `index.html` that jumps to it.

### Exercise 9 - Choose a target

Write one link that opens `about.html` in the current tab. Write another that opens an external accessibility guide in a new tab and includes a clear new-tab label and `rel="noopener"`.

### Exercise 10 - Add contact links

Write an email link to `team@harbor-guide.example` and a phone link to the fictional number `+1 555 010 3040`. Make the visible link text understandable.

### Exercise 11 - Make a linked image accessible

Write an image link to `walks/pier-loop.html`. Give the image the alternative text `Pier path at sunset`.

### Exercise 12 - Add a download link

Create a link to `files/visit-checklist.pdf` that downloads the file as `visit-checklist.pdf`. Include the file type in the visible text.

### Exercise 13 - Choose link or button

Choose an anchor or button for each action and explain why:

1. Open the `hours.html` page.
2. Submit a visitor message form.
3. Jump to the page's `#parking` section.
4. Open a menu panel on the current page.

### Exercise 14 - Add helpful link styles

Write CSS that keeps links underlined, changes their color on hover, and displays a clear outline for keyboard focus.

### Exercise 15 - Repair the route list

The project files are:

~~~text
harbor-guide/
|-- index.html
|-- walks/
    |-- pier-loop.html
    |-- marsh-path.html
~~~

Write a list in `index.html` with working links to both route pages. Write a link in `walks/pier-loop.html` that returns to `index.html`.

## Coding challenge - Build the Drift Atlas walk guide

Create a small multi-page guide to three original walks around an imaginary coastline. Use the name **Drift Atlas** and invent your own route details, labels, and descriptions.

Create this folder structure:

~~~text
drift-atlas/
|-- index.html
|-- about.html
|-- walks/
    |-- salt-marsh-loop.html
    |-- lighthouse-steps.html
    |-- pebble-cove.html
|-- files/
    |-- coast-checklist.pdf
~~~

Your pages must include:

- A homepage with working links to all three walk pages.
- A navigation area that links to page sections such as `#walks`, `#about`, and `#contact`.
- A useful link from every walk page back to `../index.html`.
- At least one absolute URL to a relevant external organization. Use a real destination you have checked before publishing your page.
- An email link and a phone link with clear visible text.
- A link to `files/coast-checklist.pdf` that identifies the file type.
- Descriptive link text that makes sense when read outside its paragraph.
- Link styling with a hover state and a clear `:focus-visible` state.
- A clear choice of which links stay in the same tab and whether any link opens in a new tab.

Test every path by opening the pages from your project folder. Check every section link, route link, contact link, and download path. If you choose an image link, write alternative text that fits its purpose. Use original copy and do not use `href="#"` as a placeholder.

## Quick self-check

1. Which element creates a hyperlink?
2. Which attribute sets its destination?
3. What makes a URL absolute?
4. What does `../` mean in a relative path?
5. How do you make a link jump to an element with an ID?
6. What is the default target behavior for a link?
7. Which URL scheme can start an email or phone action?
8. How can an image be made into a link?
9. What should the `alt` text do when an image is the only link content?
10. When should you use a button instead of an anchor?
11. Why should link text explain its destination?
12. What should you verify when a relative link is broken?

## Summary

- The `<a>` element creates a link and `href` gives it a destination.
- Write visible link text that tells visitors where the link goes.
- An absolute URL includes a full web address. A relative path points from the current file to another local file.
- Add `#` and an element ID to link to a page section.
- Links open in the current tab by default. Use `_blank` only when a new tab is intended, and identify that behavior to visitors.
- `mailto:` and `tel:` create email and phone links.
- An image can be placed inside an anchor to make it a link.
- Use a real link for navigation and a button for an action on the current page.
- Keep links identifiable, keyboard accessible, and connected to existing destinations.

| [Previous: Build a Home for Original Words](019-build-a-home-for-original-words.md) | [Next: Give Links Clear Colors for Every State](021-give-links-clear-colors-for-every-state.md) |
| --- | ---: |

## References

- [Anchor element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/a)
