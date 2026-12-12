| [Previous: Group Related Information into Clear HTML Lists](037-group-related-information-into-clear-html-lists.md) | [Next: Number Steps with Meaningful Ordered Lists](039-number-steps-with-meaningful-ordered-lists.md) |
| --- | ---: |

# 038 - Present Collections with Clear Unordered Lists

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 037

**Core idea:** Use `<ul>` to group related items when their order does not affect the meaning. Put each item in an `<li>`, then use CSS to adjust markers or arrange a list horizontally when the design calls for it.

## What you will learn

- Build an unordered list with `<ul>` and `<li>`.
- Choose unordered lists for collections that have no required sequence.
- Put links and richer content inside list items.
- Nest one unordered list inside a related parent item.
- Change a bullet marker with `list-style-type`.
- Remove markers safely when the design needs a marker-free list.
- Arrange a list horizontally with flexible, wrapping CSS.
- Keep the list's content clear without relying on its bullet shape.

## When an unordered list fits

An unordered list groups items that belong together but do not follow a meaningful order. Examples include:

- Materials in a supply kit.
- Features of a product.
- Names of available trails.
- Related links in a navigation area.
- Topics covered in a workshop.

If moving an item to a different position would not change the meaning, an unordered list is often a good fit. If the list contains steps that must happen in sequence, use an ordered list instead.

## Make a basic unordered list

Use `<ul>` as the list container and `<li>` around each item:

~~~html
<h2>Pack for a sketch walk</h2>

<ul>
    <li>Sketchbook</li>
    <li>Soft pencil</li>
    <li>Water bottle</li>
    <li>Light jacket</li>
</ul>
~~~

The browser usually displays a bullet before each item. The bullet is a marker added by the browser. The words inside each `<li>` are the actual content.

Every direct item in a `<ul>` should be an `<li>`. Do not put plain text, a paragraph, or a heading directly between the opening and closing `<ul>` tags.

~~~html
<!-- Incorrect structure -->
<ul>
    Sketchbook
    <li>Soft pencil</li>
</ul>
~~~

Wrap each item in `<li>`:

~~~html
<ul>
    <li>Sketchbook</li>
    <li>Soft pencil</li>
</ul>
~~~

## Keep each list focused

Group items that share a clear purpose. A heading can name the group before the list:

~~~html
<section>
    <h2>Choose a garden activity</h2>
    <ul>
        <li>Water the herb beds</li>
        <li>Label the seed trays</li>
        <li>Sketch a leaf shape</li>
    </ul>
</section>
~~~

The heading introduces the collection. It is not itself a list item. If a page has several collections, use a separate heading and list for each one.

Avoid combining unrelated content in one list just because the items are short. For example, opening hours, visitor rules, and links may be easier to understand as three named groups.

## Put links in list items

An unordered list works well for a collection of related links. Each anchor belongs inside its own list item:

~~~html
<nav aria-label="Garden information">
    <ul>
        <li><a href="plants.html">Plants</a></li>
        <li><a href="workshops.html">Workshops</a></li>
        <li><a href="visit.html">Plan a visit</a></li>
    </ul>
</nav>
~~~

The `<nav>` element identifies a navigation area, the `<ul>` groups its choices, and each `<a>` links to a destination. The visible link text should tell people what they can open.

Use a useful label on `<nav>` when a page has more than one navigation area, such as `aria-label="Garden information"` and `aria-label="Account"`. That gives each navigation area a distinct name for assistive technology.

## Add more than text to an item

An `<li>` can contain other HTML elements. Add a paragraph or a link when an item needs supporting information:

~~~html
<ul>
    <li>
        <strong>Fern path</strong>
        <p>A shaded walk beside the small greenhouse.</p>
    </li>
    <li>
        <strong>Pond deck</strong>
        <p>A quiet place to watch dragonflies near the water.</p>
    </li>
</ul>
~~~

The paragraph stays inside the item it explains. This keeps the description connected to its trail instead of making it look like a separate item.

A link can also be part of a longer item:

~~~html
<ul>
    <li>
        <a href="seed-library.html">Visit the seed library</a>
        <p>Browse seeds collected by local gardeners.</p>
    </li>
</ul>
~~~

Keep the item structure readable. If each item becomes a long block of content, consider using separate sections instead of one large list.

## Nest an unordered list

Use a nested unordered list when a parent item has a smaller related collection. Put the nested `<ul>` inside its parent `<li>`:

~~~html
<h2>Prepare a picnic basket</h2>

<ul>
    <li>Food
        <ul>
            <li>Apple slices</li>
            <li>Cheese rolls</li>
            <li>Oat biscuits</li>
        </ul>
    </li>
    <li>Useful extras
        <ul>
            <li>Cloth napkins</li>
            <li>Reusable cups</li>
        </ul>
    </li>
</ul>
~~~

The first-level items name categories. Their child lists contain the items in each category. The nested list does not create a new top-level item.

Keep nesting shallow enough to scan. A collection with many levels may need separate headings or sections so people can find each group quickly.

### Put a paragraph before a nested list

When a parent item needs a full sentence, use a paragraph and then the nested list inside the same `<li>`:

~~~html
<ul>
    <li>
        <p>Choose one of these quiet places for a short break:</p>
        <ul>
            <li>Glasshouse bench</li>
            <li>Willow shelter</li>
            <li>North lawn</li>
        </ul>
    </li>
</ul>
~~~

The nested list belongs to the list item, even though a paragraph comes before it.

## Choose a bullet marker with CSS

The `list-style-type` CSS property changes the marker. Common values include `disc`, `circle`, `square`, and `none`:

~~~html
<ul class="material-list">
    <li>Seed paper</li>
    <li>Natural twine</li>
    <li>Plant labels</li>
</ul>
~~~

~~~css
.material-list {
    list-style-type: square;
}
~~~

Use a class to style one list without changing every unordered list on the page. Other marker choices include:

~~~css
.round-list {
    list-style-type: circle;
}

.default-list {
    list-style-type: disc;
}
~~~

`disc` is the common default. A browser's default marker can vary with its built-in styles, so choose a specific value only when the design needs it.

### Remove markers while keeping a list

Set `list-style-type: none` to hide the bullet marker:

~~~html
<ul class="contact-list">
    <li><a href="tel:+15550101010">Call the visitor desk</a></li>
    <li><a href="mailto:hello@pineglass.example">Email the garden team</a></li>
</ul>
~~~

~~~css
.contact-list {
    list-style-type: none;
    padding-inline-start: 0;
}
~~~

The HTML still groups the contact choices as a list. The CSS changes how it is presented. Make sure the items remain visually separated and understandable when the marker is hidden.

Do not use `none` if the bullet is the only clue that the lines are separate items. Add spacing, borders, or another clear visual pattern when needed.

## Change where markers sit

The `list-style-position` property controls whether a marker sits outside the item's text block or lines up inside it:

~~~css
.outside-list {
    list-style-position: outside;
}

.inside-list {
    list-style-position: inside;
}
~~~

With `outside`, wrapped lines usually line up with the item's text. With `inside`, wrapped lines can begin below the marker. Try both with a long item to see how the text aligns, then choose the version that is easiest to read.

The property affects presentation only. It does not change which items belong to the list.

## Make a horizontal list

A horizontal list can work for a short row of related links. Keep the list semantic and use CSS Flexbox for layout:

~~~html
<nav aria-label="Pineglass pages">
    <ul class="page-links">
        <li><a href="index.html">Home</a></li>
        <li><a href="plants.html">Plants</a></li>
        <li><a href="visit.html">Visit</a></li>
        <li><a href="events.html">Events</a></li>
    </ul>
</nav>
~~~

~~~css
.page-links {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    list-style-type: none;
    margin: 0;
    padding: 0;
}

.page-links a {
    display: inline-block;
    padding: 0.5rem 0.75rem;
}
~~~

`display: flex` places the items in a row. `flex-wrap: wrap` lets them move onto another line when the available space is narrow. `gap` adds space between items without using empty list items.

The links remain ordinary links that work with a keyboard. Use clear focus styles if you add custom link styles:

~~~css
.page-links a:focus-visible {
    outline: 2px solid currentColor;
    outline-offset: 3px;
}
~~~

Avoid making essential information available only when a pointer hovers over a link.

## Style nested levels separately

Classes can style one top-level list and its nested lists differently:

~~~html
<ul class="collection-list">
    <li>Herbs
        <ul>
            <li>Mint</li>
            <li>Thyme</li>
        </ul>
    </li>
    <li>Flowers
        <ul>
            <li>Calendula</li>
            <li>Sweet pea</li>
        </ul>
    </li>
</ul>
~~~

~~~css
.collection-list {
    list-style-type: square;
}

.collection-list ul {
    list-style-type: circle;
}
~~~

The nested selector targets unordered lists inside `.collection-list`. This lets the visual levels look different while the HTML still expresses the parent and child relationship.

Avoid depending on the browser to use a different marker for every nested level. Set the marker styles explicitly if the levels need a consistent appearance.

## Build a complete example

This example groups visitor options, nested amenities, and related pages:

~~~html
<main>
    <h1>Visit the Lantern Grove</h1>
    <p>Choose a path, take your time, and enjoy the garden.</p>

    <section>
        <h2>Places to explore</h2>
        <ul class="explore-list">
            <li>
                Fern house
                <ul>
                    <li>Tropical plants</li>
                    <li>Butterfly window</li>
                </ul>
            </li>
            <li>
                Pond walk
                <ul>
                    <li>Reed lookout</li>
                    <li>Water lily deck</li>
                </ul>
            </li>
            <li>Herb court</li>
        </ul>
    </section>

    <section>
        <h2>Useful pages</h2>
        <nav aria-label="Visitor pages">
            <ul class="visitor-links">
                <li><a href="hours.html">Opening hours</a></li>
                <li><a href="access.html">Access information</a></li>
                <li><a href="events.html">Garden events</a></li>
            </ul>
        </nav>
    </section>
</main>
~~~

~~~css
.explore-list {
    list-style-type: disc;
}

.explore-list ul {
    list-style-type: circle;
}

.visitor-links {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
    list-style-type: none;
    margin: 0;
    padding: 0;
}

.visitor-links a:focus-visible {
    outline: 2px solid currentColor;
    outline-offset: 3px;
}
~~~

The first list shows places and their smaller areas. The second list groups related links and wraps onto another line if needed. Neither list implies an order among its items.

## Common unordered-list mistakes

| Mistake | Why it causes trouble | Better approach |
| --- | --- | --- |
| Put text directly inside `<ul>` | A direct item is missing its list-item element. | Wrap each item in `<li>`. |
| Put a nested `<ul>` beside the parent `<li>` | The child list is not connected to its parent item. | Place the child list before the parent `</li>`. |
| Use an unordered list for ordered instructions | The markup does not express the required sequence. | Use `<ol>` for meaningful order. |
| Use a list only to indent arbitrary text | The markup suggests a collection that does not exist. | Use paragraphs and CSS for layout. |
| Remove markers without separating the items | The collection may look like a run-on paragraph. | Add spacing or another clear visual separation. |
| Use empty list items to create gaps | Empty items add confusing, meaningless entries. | Use CSS margin or gap for spacing. |
| Use float to create a modern menu row | Items can be harder to wrap and align. | Use Flexbox with `flex-wrap` and `gap`. |
| Make link feedback depend on hover | Touch and keyboard users may not see it. | Keep links clear and provide a visible focus style. |

## Exercises

### Exercise 1 - Choose an unordered list

You need to list five fruit choices. A visitor may choose any one, and the order does not matter. Which list element should contain the items?

### Exercise 2 - Write the basic structure

Write an unordered list with the items `map`, `compass`, and `snack`.

### Exercise 3 - Repair the missing list item

Fix the list so every item uses the correct element:

~~~html
<ul>
    <li>Canvas</li>
    Brushes
    <li>Water cup</li>
</ul>
~~~

### Exercise 4 - Add a heading

Add a heading named `Workshop supplies` before a list of three supplies. Keep the heading outside the `<ul>`.

### Exercise 5 - Add a link list

Create a navigation area with a named `<nav>` and three list items. Put an anchor in each item with useful link text.

### Exercise 6 - Add a paragraph to an item

Create one list item for `Pond path` and add a sentence below it describing where the path leads. Keep the sentence inside the same `<li>`.

### Exercise 7 - Build a nested list

Make a parent item called `Tool kit` with an inner unordered list containing `gloves` and `trowel`.

### Exercise 8 - Repair the nesting

Move the nested list so it belongs to `Garden bed`:

~~~html
<ul>
    <li>Garden bed</li>
    <ul>
        <li>Tomatoes</li>
    </ul>
</ul>
~~~

### Exercise 9 - Choose a marker

Write a CSS rule that changes `.supply-list` markers to squares.

### Exercise 10 - Remove a marker

Write a CSS rule that hides the markers from `.footer-links` and removes its default inline-start padding.

### Exercise 11 - Change marker position

Set `.long-items` to use markers inside the item text block. What might happen to wrapped lines?

### Exercise 12 - Make links horizontal

Write a CSS rule for `.top-links` that uses Flexbox, adds a gap, removes bullets, and lets items wrap onto another row.

### Exercise 13 - Style nested markers

Make the outer `.topic-list` use square markers and its nested lists use circle markers.

### Exercise 14 - Use spacing instead of empty items

This list contains an empty `<li>` between every real item. Describe how you would add the same visual space with CSS instead.

### Exercise 15 - Explain the list choice

The steps for setting up a tent must happen in order. Explain why an unordered list is not the best choice for those steps.

## Coding challenge - Design the Briar Hollow Visitor Guide

Create a small visitor guide for the fictional **Briar Hollow Nature Center** using unordered lists for its collections.

Include:

- A page heading and a short introduction.
- A list of at least five places to explore.
- A nested list under at least two places, with two or more details under each.
- A list of at least four items visitors may want to bring.
- A navigation area with at least three useful links in a list.
- A CSS class that gives one list a custom marker style.
- A marker-free horizontal link list that wraps on narrow screens.
- A visible keyboard focus style for the navigation links.
- Clear spacing between items when bullets are removed.
- Headings that identify each collection.

Check that no list implies a sequence or ranking. Keep each nested list inside its parent `<li>`, and make the page understandable without relying only on bullet shape or color.

## Quick self-check

1. What relationship does `<ul>` express?
2. Which element contains each direct item in an unordered list?
3. Where must a nested unordered list go?
4. Which CSS property changes bullet markers?
5. What values can `list-style-type` use for common bullet styles?
6. What does `list-style-position` change?
7. Which layout can place list items in a horizontal row and allow wrapping?
8. Why should empty `<li>` elements not be used for spacing?
9. What should remain clear if list markers are hidden?
10. When should you use an ordered list instead?

## Summary

- Use `<ul>` to group related items with no required order.
- Put every item inside `<li>`.
- Put a nested list inside the parent `<li>` it belongs to.
- Use CSS `list-style-type` to choose a marker or hide it.
- Use `list-style-position` to adjust marker placement.
- Use Flexbox for a horizontal list that can wrap on small screens.
- Keep the items readable and visually distinct without relying on bullet markers.

| [Previous: Group Related Information into Clear HTML Lists](037-group-related-information-into-clear-html-lists.md) | [Next: Number Steps with Meaningful Ordered Lists](039-number-steps-with-meaningful-ordered-lists.md) |
| --- | ---: |

## References

- [Unordered list](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/ul)
