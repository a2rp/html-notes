| [Previous: Reuse Styles with HTML Classes](044-reuse-styles-with-html-classes.md) | [Next: Build a City Nature Walks Landing Page](046-build-a-city-nature-walks-landing-page.md) |
| --- | ---: |

# 045 - Name Unique Page Destinations with HTML IDs

**Main idea:** Give one HTML element a unique `id` so a link, stylesheet, or script can target that exact element.

**Prerequisites:** Chapters 001 to 044

## What is an `id`?

The `id` attribute gives one element a name that is unique within the page. It can identify a heading, a section, or another element that needs a specific destination.

~~~html
<h2 id="visit-hours">Visit hours</h2>
<p>The garden is open on Saturday morning.</p>
~~~

The heading's ID is `visit-hours`. The `id` value is not shown as text on the page.

## Give IDs unique values

An ID should be used only once in a document. Avoid copying an ID to another element:

~~~html
<!-- Good: each ID is unique. -->
<h2 id="seed-library">Seed Library</h2>
<h2 id="tool-shelf">Tool Shelf</h2>
~~~

~~~html
<!-- Avoid: the same ID appears twice. -->
<h2 id="garden-area">Seed Library</h2>
<h2 id="garden-area">Tool Shelf</h2>
~~~

If two elements need the same style, give them the same class instead. A duplicated ID can make links and scripts target the wrong element.

## Choose a clear ID name

An ID value must not contain spaces. Use a short, clear name that describes the element's purpose. Lowercase words separated by hyphens are easy to read:

~~~html
<section id="planting-guide">
    <h2>Planting guide</h2>
</section>
~~~

~~~html
<!-- Avoid spaces in an ID value. -->
<section id="planting guide">
    <h2>Planting guide</h2>
</section>
~~~

An ID can contain many characters, but simple names that start with a letter are easier to use in CSS, links, and scripts. IDs are case-sensitive, so `planting-guide` and `Planting-Guide` are different values.

## Select an ID in CSS

Use a hash sign before an ID name in a CSS selector. The hash belongs in the CSS, not in the HTML attribute value:

~~~html
<h1 id="page-title">The Neighborhood Garden</h1>
~~~

~~~css
#page-title {
    color: #315b48;
    text-align: center;
}
~~~

The selector `#page-title` selects the one element with `id="page-title"`.

~~~html
<!-- Correct HTML value -->
<p id="today-note">Bring a reusable water bottle.</p>
~~~

~~~css
/* Correct CSS selector */
#today-note {
    background-color: #edf1e8;
}
~~~

~~~html
<!-- Do not include the hash in the id value. -->
<p id="#today-note">Bring a reusable water bottle.</p>
~~~

## Use an ID as a same-page bookmark

A link can jump to an element on the same page. Put the target ID after `#` in the link's `href`:

~~~html
<nav aria-label="Page contents">
    <a href="#seed-library">Seed Library</a>
    <a href="#tool-shelf">Tool Shelf</a>
</nav>

<section id="seed-library">
    <h2>Seed Library</h2>
    <p>Borrow a packet and bring seeds to share.</p>
</section>

<section id="tool-shelf">
    <h2>Tool Shelf</h2>
    <p>Return tools to the shelf after use.</p>
</section>
~~~

When a visitor selects `Seed Library`, the browser moves to the element with `id="seed-library"`. Each link needs an ID that exists on the page.

## Link to an ID on another page

The URL can include a page path followed by an ID fragment. The browser opens the page and moves to the matching element:

~~~html
<a href="garden-guide.html#watering">Read the watering section</a>
~~~

In `garden-guide.html`, the target could be:

~~~html
<section id="watering">
    <h2>Watering</h2>
    <p>Check the soil before adding water.</p>
</section>
~~~

The part before `#` identifies the file. The part after `#` identifies an element within that file.

## Use an ID and a class together

An element can have both an ID and a class. The ID names that one element. The class can be shared with other elements:

~~~html
<section id="open-today" class="garden-panel">
    <h2>Open today</h2>
    <p>Visit from 9:00 to 15:00.</p>
</section>

<section id="volunteer-info" class="garden-panel">
    <h2>Volunteer information</h2>
    <p>Join a cleanup on the first Saturday of the month.</p>
</section>
~~~

~~~css
.garden-panel {
    padding: 1rem;
    border: 1px solid #b9c7b5;
}

#open-today {
    background-color: #edf1e8;
}
~~~

Both sections share the `.garden-panel` style. The `#open-today` rule selects only one section.

## Use an ID for a skip link

A skip link lets keyboard users move directly to the main content instead of tabbing through every navigation link first:

~~~html
<a href="#main-content">Skip to main content</a>

<header>
    <h1>Northstar Makers Club</h1>
    <nav aria-label="Main navigation">
        <a href="activities.html">Activities</a>
        <a href="visit.html">Visit</a>
    </nav>
</header>

<main id="main-content">
    <h2>Make something together</h2>
    <p>Choose a workshop and try a new craft.</p>
</main>
~~~

The ID gives the skip link a target. When the link is activated, the browser jumps to the main content.

## JavaScript can find an element by ID

JavaScript can use `getElementById()` to find the element with a particular ID. The ID value is passed without a hash:

~~~html
<p id="garden-message">The garden is open.</p>
~~~

~~~javascript
const message = document.getElementById("garden-message");
~~~

The returned value refers to the paragraph. You will learn how to update page content with JavaScript in a later chapter.

## ID and class compared

| Detail | ID | Class |
| --- | --- | --- |
| HTML attribute | `id="visit-hours"` | `class="info-panel"` |
| CSS selector | `#visit-hours` | `.info-panel` |
| Reuse | One unique value per page | Can appear on many elements |
| Common purpose | Identify a specific target | Group elements with a shared style or role |
| Link fragment | Can be the destination after `#` | Does not identify a unique destination |

Both attributes can be useful on the same element. Use IDs when an exact target is needed, and classes when elements share a style or purpose.

## Common mistakes

- Reusing one ID on multiple elements in the same document.
- Including `#` inside the HTML ID value instead of only in a CSS selector or link fragment.
- Adding a space to an ID value.
- Using different capitalization in the `id` and the selector or link.
- Linking to an ID that does not exist.
- Using an ID for many elements that should share a style. Use a class for that.
- Assuming an ID creates a visible heading or changes an element's appearance without CSS.
- Treating an ID as a replacement for a heading or other meaningful HTML element.

## Exercises

1. Add the ID `page-title` to the main heading of a page.
2. Add unique IDs to two sections named `activities` and `visit`.
3. Write CSS that selects `id="visit"` and changes its background color.
4. Correct the CSS selector `visit { color: green; }` so it selects an element with `id="visit"`.
5. Correct the HTML value `id="#contact-us"` so the hash is not part of the ID.
6. Add a page contents link to `#activities` and create the matching section ID.
7. Write a link to `about.html` that jumps to the section with ID `team`.
8. Find and fix a duplicate ID in a document with two sections both named `id="details"`.
9. Add the class `content-panel` and a unique ID to the same section. Explain what each name is for.
10. Give an element the ID `PlantList`, then update a CSS selector that currently uses `#plantlist`.
11. Add a skip link that targets the main content of a page.
12. In your own words, explain when you would choose an ID and when you would choose a class.

## Coding challenges

### Challenge 1 - Build a contents menu

Create a page with four sections. Give every section a unique ID and add four links at the top that jump to the matching sections.

### Challenge 2 - Connect two pages with a fragment

Create an `index.html` page with a link to `guide.html#plant-care`. Add a section with the matching ID in `guide.html`. Check that the link includes both the file name and the fragment.

### Challenge 3 - Style one featured section

Add the class `info-panel` to three sections and give one section the ID `featured-panel`. Style the shared class, then add a different background to only the featured section.

### Challenge 4 - Make a skip link

Build a header with at least three navigation links, a skip link before the header, and a main element with a unique ID. Use the skip link to jump past the header.

### Challenge 5 - Add an interactive message target

Create a paragraph with the ID `status-message`. Write a small JavaScript snippet that selects it with `document.getElementById()`. Add a comment that explains which element the variable refers to.

## Quick review

- The `id` attribute gives one element a unique name within the page.
- Use a CSS selector that begins with `#` to select an ID.
- Use a link fragment such as `href="#visit"` to jump to an element with that ID.
- A URL can point to an ID in another page, such as `guide.html#watering`.
- IDs should be unique, contain no spaces, and use consistent letter case.
- Use classes for repeated styles and IDs for specific targets.
- JavaScript can find one element with `document.getElementById()`.

| [Previous: Reuse Styles with HTML Classes](044-reuse-styles-with-html-classes.md) | [Next: Build a City Nature Walks Landing Page](046-build-a-city-nature-walks-landing-page.md) |
| --- | ---: |

## References

- [id global attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/id)
