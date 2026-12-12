| [Previous: Organize Pages with Meaningful Landmarks](093-organize-pages-with-meaningful-landmarks.md) | [Next: Check Color Contrast for Readable Content](095-check-color-contrast-for-readable-content.md) |
| --- | ---: |

# 094 - Skip Repeated Content with Skip Links

**Main idea:** Add a link near the start of a page that lets keyboard visitors bypass repeated content and go directly to the main content or another useful section.

**Prerequisites:** Chapters 001 to 093

## Why skip links help

Many pages repeat the same site header, navigation links, search form, and other controls. A visitor who uses a keyboard may need to move through those controls each time they open a new page. A skip link gives them a faster route to the content they came to read.

A skip link is an ordinary in-page link. It points to an element with a matching `id`. When activated, the browser moves to that target. A skip link is useful for keyboard users, screen reader users, people using screen magnification, and anyone who wants a quicker route through a long page.

## Make a link to the main content

Place the link near the beginning of the page, before repeated navigation. Give it a clear label and point it to the main content:

```html
<body>
    <a href="#main-content">Skip to main content</a>

    <header>
        <a href="index.html">Harbor Learning Room</a>
    </header>

    <nav aria-label="Main navigation">
        <a href="index.html">Home</a>
        <a href="visits.html">Plan a visit</a>
        <a href="guides.html">Field guides</a>
    </nav>

    <main id="main-content" tabindex="-1">
        <h1>Explore the tide pools</h1>
        <p>Begin with the guide to the lower shoreline.</p>
    </main>
</body>
```

The `href` fragment `#main-content` must match the target's `id`. The target uses `tabindex="-1"` so it can receive focus when the link is activated, without adding the main region as another Tab stop. The browser scrolls to the target and moves focus there.

## Keep the link visible when it receives focus

A skip link can remain visible all the time. This makes it easy for visitors to discover. Another common choice is to place it just above the visible screen until it receives keyboard focus:

```html
<a class="skip-link" href="#main-content">Skip to main content</a>
```

```css
.skip-link {
    position: absolute;
    top: -4rem;
    left: 1rem;
    z-index: 1000;
    padding: 0.75rem 1rem;
    background: white;
    color: black;
}

.skip-link:focus {
    top: 1rem;
}
```

The link is still the first focusable item. When a keyboard visitor presses Tab, it moves into view. Do not hide it with `display: none` or `visibility: hidden`, because then it cannot receive focus.

Make sure the focused link is not covered by a sticky header. Give it a strong visual style and test it against the page background.

## Show focus at the destination

When a visitor activates the skip link, the target should be obvious. You can add a focus outline to the main region:

```css
#main-content:focus {
    outline: 3px solid #1769d2;
    outline-offset: 4px;
}
```

If the site has a sticky header, add a scroll offset so the target does not land underneath it:

```css
#main-content {
    scroll-margin-top: 5rem;
}
```

Adjust the offset to match the actual header height. Do not add a large fixed margin without checking it at different screen sizes.

## Add a skip link to a long result page

Skip links do not have to point only to `<main>`. They can bypass a repeated block inside one page, such as a long filter list before search results:

```html
<a href="#search-results">Skip filters and go to results</a>

<main>
    <h1>Coast guide search</h1>

    <form aria-label="Filter coast guides">
        <fieldset>
            <legend>Filter by topic</legend>
            <label><input type="checkbox" name="topic" value="tides"> Tides</label>
            <label><input type="checkbox" name="topic" value="birds"> Birds</label>
            <label><input type="checkbox" name="topic" value="safety"> Safety</label>
        </fieldset>
        <button type="submit">Apply filters</button>
    </form>

    <section id="search-results" tabindex="-1" aria-labelledby="results-title">
        <h2 id="results-title">Search results</h2>
        <ul>
            <li><a href="tide-pool-guide.html">A beginner's tide pool guide</a></li>
            <li><a href="shore-bird-guide.html">Birds along the harbor path</a></li>
        </ul>
    </section>
</main>
```

Here the link bypasses the filter controls and goes to the results section. The target has a matching ID and can receive focus. Give the link text enough detail to explain where it goes.

## Offer more than one shortcut when useful

A very long page can have links to more than one useful destination:

```html
<div class="skip-links">
    <a href="#main-content">Skip to main content</a>
    <a href="#event-list">Skip to the event list</a>
</div>
```

Each destination needs a unique ID:

```html
<main id="main-content" tabindex="-1">
    <h1>Night-sky events</h1>

    <section id="event-list" tabindex="-1" aria-labelledby="event-list-title">
        <h2 id="event-list-title">Upcoming events</h2>
        <p>Choose an event to read its details.</p>
    </section>
</main>
```

Only add shortcuts that solve a real navigation problem. A long row of skip links can become another repeated block people must pass. Keep the choices short and meaningful.

## Check the target and fragment

Every skip link should point to an existing, unique ID:

```html
<a href="#contact-details">Skip to contact details</a>

<section id="contact-details" tabindex="-1">
    <h2>Contact details</h2>
    <p>Email the visitor team for help.</p>
</section>
```

Common mistakes include a typo in the fragment, an ID that appears more than once, or a target that is hidden. An element with `display: none`, `hidden`, or `visibility: hidden` cannot serve as a visible destination for the visitor.

Do not use a link without a real destination:

```html
<!-- This has no valid target. -->
<a href="#main">Skip ahead</a>

<!-- The target ID must exist exactly once. -->
<main id="main">...</main>
```

## Understand the relationship to landmarks

Landmarks such as `<main>` give assistive technology a way to navigate the page structure. A skip link provides a visible, direct shortcut that works as a regular link. They complement each other:

```html
<a class="skip-link" href="#main-content">Skip to main content</a>

<nav aria-label="Main navigation">
    <a href="index.html">Home</a>
    <a href="visit.html">Visit</a>
</nav>

<main id="main-content" tabindex="-1">
    <h1>Visitor guide</h1>
</main>
```

Do not treat a skip link as a replacement for semantic HTML, or assume that a landmark makes a visible shortcut unnecessary for every visitor. The best choice depends on the page and its repeated content.

## Make a reusable page pattern

Use the same pattern across pages that share a long header or navigation area:

```html
<body>
    <a class="skip-link" href="#main-content">Skip to main content</a>

    <header>
        <a href="index.html">Harbor Learning Room</a>
    </header>

    <nav aria-label="Main navigation">
        <a href="index.html">Home</a>
        <a href="visit.html">Plan a visit</a>
        <a href="guides.html">Guides</a>
    </nav>

    <main id="main-content" tabindex="-1">
        <h1>Today's guide</h1>
        <p>Read the tide and path notes before you leave.</p>
    </main>

    <footer>
        <a href="access.html">Access information</a>
    </footer>
</body>
```

Put the skip link in the same early position on every page. That way, keyboard visitors can learn where to find it. Each page can use the same target ID as long as that ID occurs only once on that page.

## Test a skip link

Use a keyboard to test the complete interaction:

1. Reload the page so focus starts at the beginning.
2. Press Tab and confirm the skip link is the first focusable control.
3. Confirm that the link becomes visible when focused.
4. Press Enter and check that the main content scrolls into view.
5. Check that keyboard focus is at the target, not left behind on the link.
6. Press Tab again and confirm the next control is in the main content.
7. Repeat at narrow screen sizes and with any sticky header visible.

Also check that the target ID exists once, the link text is clear, and the target is not hidden or covered.

## Common mistakes to avoid

- Placing the skip link after a long row of repeated navigation controls.
- Hiding the link so it cannot receive keyboard focus.
- Using vague text such as "Skip" without saying what is being skipped or where the link goes.
- Pointing the link to an ID that does not exist or is duplicated.
- Forgetting to make the destination focusable when needed.
- Letting a sticky header cover the focused target.
- Adding many skip links without considering whether the shortcuts help.
- Assuming the link works without testing its focus destination and next Tab action.
- Treating a skip link as a replacement for landmarks and meaningful page structure.

## Exercises

1. What repeated content can a skip link help a visitor bypass?
2. Where should a skip-to-main link appear in the page's focus order?
3. Which attribute on the link identifies its in-page target?
4. What must match the fragment in `href="#main-content"`?
5. Why might a target use `tabindex="-1"`?
6. Does `tabindex="-1"` add the target to the normal Tab order?
7. Why should a skip link not use `display: none` when it is meant for keyboard users?
8. Name one way to make a skip link visible only when needed.
9. What is one problem a sticky header can cause after activating a skip link?
10. How can CSS help prevent a target from landing under a sticky header?
11. Can a skip link target a search result section instead of the main element? Explain.
12. Why should the target ID be unique on a page?
13. What could happen if the target is hidden with `visibility: hidden`?
14. How do skip links complement landmarks?
15. What should happen when a visitor presses Tab after activating the skip link?
16. Why should a skip link label identify its destination?
17. Give an example of a long page where more than one shortcut could help.
18. What should you check after pressing Enter on a skip link?
19. Why should the same skip link appear in a consistent place across related pages?
20. List three problems you might find while testing a skip link.

## Coding challenges

### Challenge 1 - Add a skip-to-main link

Create a page with a skip link before the page header and navigation. Connect it to a `<main>` element with a unique ID and `tabindex="-1"`. Test the destination with the keyboard.

### Challenge 2 - Style a focus-only shortcut

Keep a skip link outside the visible page area until it receives focus. On focus, move it into view with a high-contrast style. Make sure a sticky header does not cover it.

### Challenge 3 - Skip a long filter list

Build a results page with a long filter form and a link that jumps to the results section. Make the results target unique, visible, and focusable.

### Challenge 4 - Add multiple useful destinations

Create a long event page with links to the main content and event schedule. Place the links before repeated navigation. Make each destination ID unique and give each link a clear label.

### Challenge 5 - Audit the shortcut behavior

Review a page that has a broken skip link, an off-screen link that never appears on focus, and a target hidden behind a sticky header. Correct all three issues and describe your keyboard test.

## Quick review

- Skip links let visitors bypass repeated content and reach a useful page area quickly.
- Put the link early, before repeated navigation, and describe its destination.
- Point the fragment to a unique, visible target ID.
- Use `tabindex="-1"` when the target needs to receive focus without becoming a normal Tab stop.
- Keep the link visible at all times or make it visible when focused.
- Make sure sticky headers do not cover the focused destination.
- Test focus after activation and check where the next Tab press goes.
- Skip links complement semantic landmarks and page structure.

| [Previous: Organize Pages with Meaningful Landmarks](093-organize-pages-with-meaningful-landmarks.md) | [Next: Check Color Contrast for Readable Content](095-check-color-contrast-for-readable-content.md) |
| --- | ---: |

## References

- [Skip navigation links](https://developer.mozilla.org/en-US/docs/Web/Accessibility/Guides/Understanding_WCAG/Keyboard)
