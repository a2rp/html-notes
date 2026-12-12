| [Previous: Give Links Clear Colors for Every State](021-give-links-clear-colors-for-every-state.md) | [Next: Show Images with Care and Clarity](023-show-images-with-care-and-clarity.md) |
| --- | ---: |

# 022 - Jump to the Right Place with Page Bookmarks

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 021

**Core idea:** Give an HTML element a unique `id`, then link to that ID with a URL fragment such as `#schedule`. The browser can move directly to that place in the same page or in another page.

## What you will learn

- Give a page section a bookmark using the `id` attribute.
- Link to a bookmark on the current page with `href="#id-value"`.
- Link to a bookmark in another page with a path followed by `#id-value`.
- Build a table of contents and a return-to-top link.
- Choose useful IDs and fix common fragment-link mistakes.

## A page bookmark is a place in a document

In this chapter, a page bookmark means a named place inside an HTML document. It is different from saving a page in a browser's personal bookmarks or favorites.

An element becomes a possible destination when it has an `id`:

~~~html
<h2 id="opening-hours">Opening hours</h2>
~~~

The value `opening-hours` names this destination. An `id` belongs to one element and must be unique within that page. If two elements share the same ID, a link to that name cannot clearly identify which one you mean.

An ID does not create a visible link by itself. It names the destination so that a link can point to it.

## Link to a bookmark on the same page

Put a `#` and the destination ID in the link's `href`:

~~~html
<a href="#opening-hours">See opening hours</a>

<h2 id="opening-hours">Opening hours</h2>
<p>The visitor desk is open from 9:00 to 17:00.</p>
~~~

When a visitor activates the link, the browser looks for the element whose ID is `opening-hours` and moves it into view. The `#` starts a URL fragment. It is written in the link destination, not in the `id` value.

This is the matching pair:

~~~html
<a href="#map">Find the map</a>
<h2 id="map">Trail map</h2>
~~~

The fragment after `#` and the ID must use the same spelling. `#map` points to `id="map"`. It does not point to `id="maps"` or `id="Map"`.

## Make a contents list

A contents list can help visitors move around a long page. Use clear link text and IDs that describe each destination:

~~~html
<nav aria-label="On this page">
    <h2>On this page</h2>
    <ul>
        <li><a href="#getting-here">Getting here</a></li>
        <li><a href="#what-to-bring">What to bring</a></li>
        <li><a href="#safety">Safety notes</a></li>
    </ul>
</nav>

<main>
    <section aria-labelledby="getting-here">
        <h2 id="getting-here">Getting here</h2>
        <p>Start at the north entrance beside the visitor desk.</p>
    </section>

    <section aria-labelledby="what-to-bring">
        <h2 id="what-to-bring">What to bring</h2>
        <p>Pack water, a light jacket, and a small rubbish bag.</p>
    </section>

    <section aria-labelledby="safety">
        <h2 id="safety">Safety notes</h2>
        <p>Stay on marked paths and check the weather before leaving.</p>
    </section>
</main>
~~~

The `nav` element identifies a group of navigation links. Its `aria-label` tells assistive technology what this particular navigation is for. Each section heading has an ID, and each contents link uses that exact ID.

The `aria-labelledby` attribute connects a section to its heading. The heading's existing ID provides its accessible name.

## Add a return-to-top link

Give a top element an ID, then link to it from lower on the page:

~~~html
<header id="page-top">
    <h1>Field Guide</h1>
</header>

<main>
    <section>
        <h2>Route details</h2>
        <p>Follow the signs along the boardwalk.</p>
        <a href="#page-top">Return to the top</a>
    </section>
</main>
~~~

You can also choose the short ID `top`, as long as no other element on the page already uses it. Write the full destination as `href="#top"` and the matching target as `id="top"`.

## Link to a bookmark on another page

Add the page path before the fragment. The destination page must contain the matching ID:

~~~html
<a href="visit-guide.html#parking">Read the parking directions</a>
~~~

In `visit-guide.html`:

~~~html
<h2 id="parking">Parking and arrival</h2>
<p>Bicycle racks are beside the east gate.</p>
~~~

The link can also point into a page in a folder. If `index.html` links to `pages/visit-guide.html`, write:

~~~html
<a href="pages/visit-guide.html#parking">Read the parking directions</a>
~~~

The path is resolved from the file containing the link. If the link is written in a page inside a folder, the relative path may need `../` to move up one folder first.

## Understand the full URL

A URL with a fragment has a page path and a fragment name:

~~~text
visit-guide.html#parking
~~~~~~~~~~~~~~~ ~~~~~~~
page path       fragment
~~~

The fragment starts with `#`. It identifies a place in the destination page. A URL can have only one fragment destination at a time. Put the page path before the `#` and the ID after it.

## Choose helpful IDs

IDs are easiest to read when they are short, descriptive, and written consistently:

~~~html
<h2 id="cafe-menu">Cafe menu</h2>
<h2 id="contact-details">Contact details</h2>
~~~

Use letters, numbers, and hyphens for simple IDs. Avoid spaces and punctuation that may need URL encoding. Most importantly, use the exact same value in the `href` fragment and the `id`.

These values do not match:

~~~html
<a href="#visitor-info">Visitor information</a>
<h2 id="visitor-information">Visitor information</h2>
~~~

Correct the mismatch by making both values identical:

~~~html
<a href="#visitor-info">Visitor information</a>
<h2 id="visitor-info">Visitor information</h2>
~~~

## Make bookmark links comfortable to use

Bookmark links are still ordinary links. Give them clear text, preserve a visible keyboard focus style, and leave enough space above a destination if a fixed header might cover it:

~~~html
<style>
    html {
        scroll-behavior: smooth;
    }

    :target {
        scroll-margin-top: 1.5rem;
    }

    a:focus-visible {
        outline: 3px solid #245b8f;
        outline-offset: 3px;
    }
</style>
~~~

`scroll-behavior: smooth` asks the browser to animate fragment navigation. `:target` selects the element currently named by the URL fragment. `scroll-margin-top` adds breathing room before that element in the scroll position. Smooth scrolling is optional. The link should still work without it.

If a fixed header covers a destination, `scroll-margin-top` can make the target easier to see. Choose a value that fits the header's height.

## Common bookmark-link problems

| Problem | Why it happens | What to check |
| --- | --- | --- |
| Nothing happens | The target ID does not exist on the page. | Add the ID to the intended destination. |
| The page moves to the wrong place | The same ID appears more than once. | Make every ID unique. |
| The link opens the page but not the section | The path is correct but the fragment is missing or misspelled. | Compare the fragment after `#` with the target ID. |
| A link to another page is broken | Its relative path starts from a different folder than expected. | Work out the path from the file containing the link. |
| A heading is hidden behind the header | A fixed header covers the top of the destination. | Add suitable `scroll-margin-top` to the target. |
| The link text gives no clue | Labels such as "click here" do not identify the destination. | Name the section or action in the link text. |

## Exercises

### Exercise 1 - Name the destination

Add the ID `supplies` to this heading:

~~~html
<h2>Supplies to pack</h2>
~~~

### Exercise 2 - Link to a destination

Write an anchor that links to the element with `id="directions"`. Give the link clear text.

### Exercise 3 - Spot the mismatch

Explain why the link below does not match the heading. Rewrite one value so they match.

~~~html
<a href="#arrival-times">View arrival times</a>
<h2 id="arrival">Arrival times</h2>
~~~

### Exercise 4 - Find the missing hash

Fix the link so it jumps to the `id="gallery"` destination:

~~~html
<a href="gallery">See the gallery</a>
~~~

### Exercise 5 - Build two contents links

Write a `nav` element with links to sections called `food` and `trails`. Add matching headings with those IDs.

### Exercise 6 - Create a return link

Add an ID called `top` to a page heading. Then write a link near the bottom that returns to it.

### Exercise 7 - Make a cross-page bookmark

Write a link from `index.html` to the `id="admission"` heading in `visit.html`.

### Exercise 8 - Use a nested page path

The target is in `pages/schedule.html` and has the ID `today`. Write a link to it from `index.html`.

### Exercise 9 - Repair a duplicate ID

Two headings both use `id="details"`. Choose a different descriptive ID for the second heading and write a link to it.

### Exercise 10 - Improve the link label

Replace `Click here` with link text that clearly names the destination with ID `water-station`.

### Exercise 11 - Decide where IDs belong

For a contents link named `#contact`, identify which element needs the `id="contact"` attribute.

### Exercise 12 - Fix the relative path

`index.html` is in the main folder. The target page is `pages/help.html`, and its destination ID is `lost-items`. Write the complete relative link.

### Exercise 13 - Add target spacing

Write a CSS rule that gives the element matched by `:target` a `scroll-margin-top` of `2rem`.

### Exercise 14 - Explain the fragment

In `guide.html#packing`, identify the page path and the fragment. What must the destination page contain?

### Exercise 15 - Check a bookmark set

Review this code. Identify every issue and correct it:

~~~html
<a href="#Safety">Read safety</a>
<h2 id="safety">Safety</h2>
<h2 id="safety">Emergency contacts</h2>
~~~

## Coding challenge - Build the Northstar Visitor Guide

Create an original one-page guide for a fictional place called **Northstar Garden**. Visitors should be able to jump to the information they need without reading the whole page from top to bottom.

Your page must include:

- A page title and an original introduction.
- A contents navigation with links to at least five sections.
- Five matching section IDs with unique, descriptive names.
- A link near the bottom that returns to the page title.
- Clear link text that describes each destination.
- A visible focus style for keyboard users.
- Optional target spacing so a fixed header does not cover a section heading.
- At least one example of a link to a section in a second local HTML page.

Use original section names such as garden map, quiet hours, plant care, accessible paths, and visitor help. Make sure every link has a matching destination. Test each contents link, the return-to-top link, and the link to the second page.

## Quick self-check

1. What does an `id` name?
2. Where does the `#` appear in a fragment link?
3. Does the `id` value itself start with `#`?
4. Why should each ID be unique on a page?
5. How do you link to a section in another local page?
6. From which file is a relative path resolved?
7. What does `:target` select?
8. How can `scroll-margin-top` help with a fixed header?
9. What should you compare when a fragment link does not work?
10. Why should link text describe its destination?

## Summary

- An element's `id` names a destination within a page.
- A fragment link uses `href="#id-value"` and the matching element uses `id="id-value"`.
- Use a page path before the fragment to link to a destination in another page.
- IDs should be unique, descriptive, and spelled exactly like the link fragment.
- A contents navigation and a return-to-top link can make long pages easier to explore.
- Use clear link text, preserve keyboard focus, and consider target spacing when a fixed header covers a section.

| [Previous: Give Links Clear Colors for Every State](021-give-links-clear-colors-for-every-state.md) | [Next: Show Images with Care and Clarity](023-show-images-with-care-and-clarity.md) |
| --- | ---: |

## References

- [URL fragments](https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Fragment)
