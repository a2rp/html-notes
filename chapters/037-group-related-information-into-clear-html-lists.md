| [Previous: Organize Table Columns with colgroup and col](036-organize-table-columns-with-colgroup-and-col.md) | [Next: Present Collections with Clear Unordered Lists](038-present-collections-with-clear-unordered-lists.md) |
| --- | ---: |

# 037 - Group Related Information into Clear HTML Lists

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 036

**Core idea:** Choose a list element that matches the relationship between its items. Use an unordered list when order does not matter, an ordered list when sequence matters, and a description list when terms are paired with their descriptions or values.

## What you will learn

- Build unordered lists with `<ul>` and `<li>`.
- Build ordered lists with `<ol>` and `<li>`.
- Decide whether item order changes the meaning.
- Nest a list inside one of its parent list items.
- Use ordered-list attributes to start or reverse a sequence.
- Group terms and their explanations with `<dl>`, `<dt>`, and `<dd>`.
- Use the right list structure for links, steps, and related details.
- Avoid using list markup only to change a page's appearance.

## Choose a list for its meaning

HTML has three common list structures. Ask what relationship connects the items before choosing one:

| List type | Elements | Use it when |
| --- | --- | --- |
| Unordered list | `<ul>` and `<li>` | The items are related, but their order does not change the meaning. |
| Ordered list | `<ol>` and `<li>` | The items follow a sequence, ranking, or count that matters. |
| Description list | `<dl>`, `<dt>`, and `<dd>` | Each term or label has one or more related descriptions or values. |

For a collection of ingredients, swapping two items usually does not change the meaning, so an unordered list fits. For directions to assemble a chair, changing the order could cause a problem, so an ordered list fits. For an event's date and location, a description list can pair each label with its value.

Choose by meaning, not by the marker you want to see. CSS can change how list markers look without changing the list's meaning.

## Make an unordered list

Start an unordered list with `<ul>`. Put each item inside its own `<li>` element:

~~~html
<h2>Pack for a garden visit</h2>

<ul>
    <li>Water bottle</li>
    <li>Sun hat</li>
    <li>Small notebook</li>
    <li>Reusable gloves</li>
</ul>
~~~

Browsers normally show a marker before each item. The marker is a visual cue. The actual item text is the content between its opening and closing `<li>` tags.

Use an unordered list when the items belong together but do not need a particular sequence:

~~~html
<h2>Available workshop materials</h2>

<ul>
    <li>Reclaimed wood</li>
    <li>Paper cord</li>
    <li>Water-based paint</li>
</ul>
~~~

The browser's bullet shape and spacing are not part of the item's meaning. Keep the labels clear even if the list is displayed without its usual markers.

## Make an ordered list

Start an ordered list with `<ol>`. Use one `<li>` for each step or position in the sequence:

~~~html
<h2>Prepare a seed tray</h2>

<ol>
    <li>Fill the tray with seed-starting mix.</li>
    <li>Moisten the mix until it is damp.</li>
    <li>Place one seed in each marked space.</li>
    <li>Cover the seeds with a thin layer of mix.</li>
</ol>
~~~

Browsers normally number the items. The sequence matters here: each step depends on what happened before it.

Use an ordered list for a route, a recipe, a ranking, or instructions. Do not choose `<ol>` just because you prefer numbers to bullets. If the item order can change without affecting meaning, use `<ul>` instead.

### Choose by testing the order

Try swapping two items. If the change would alter the meaning or result, an ordered list is likely appropriate. If the items still make sense in any order, an unordered list is usually a better fit.

For example, these labels describe a sequence:

~~~html
<ol>
    <li>Check the weather.</li>
    <li>Choose a trail.</li>
    <li>Tell a friend where you are going.</li>
</ol>
~~~

These names are a collection, not a sequence:

~~~html
<ul>
    <li>Willow Loop</li>
    <li>Creek Path</li>
    <li>Lookout Rise</li>
</ul>
~~~

## Start an ordered list at a different number

The `start` attribute sets the first number for an ordered list. It takes an integer:

~~~html
<ol start="4">
    <li>Review the map.</li>
    <li>Fill the water bottle.</li>
    <li>Leave a note at the desk.</li>
</ol>
~~~

The visible markers begin at 4 and continue from there. This is useful when a list continues after an introduction or another section.

The `start` value is numeric even when the markers are letters or Roman numerals. For example, `start="3"` with `type="A"` begins at the third letter:

~~~html
<ol type="A" start="3">
    <li>North entrance</li>
    <li>Creek crossing</li>
    <li>Lookout shelter</li>
</ol>
~~~

This list starts with C, then continues with D and E.

## Use a deliberate marker style

An ordered list normally uses decimal numbers. Its `type` attribute can use a number, letter, or Roman numeral sequence:

~~~html
<h2>Three review stages</h2>

<ol type="A">
    <li>Draft</li>
    <li>Review</li>
    <li>Publish</li>
</ol>
~~~

Common values for `type` are:

| Value | Marker style |
| --- | --- |
| `1` | Decimal numbers, such as 1, 2, 3 |
| `A` | Uppercase letters, such as A, B, C |
| `a` | Lowercase letters, such as a, b, c |
| `I` | Uppercase Roman numerals, such as I, II, III |
| `i` | Lowercase Roman numerals, such as i, ii, iii |

Use `type` when the letter or number is part of how the content is identified, for example, when the text refers to “Option B.” If you only want a different visual design, use CSS instead of changing the HTML structure.

## Count an ordered list backwards

The `reversed` attribute makes an ordered list count down. It is a Boolean attribute, so its presence turns the behavior on:

~~~html
<h2>Launch countdown</h2>

<ol reversed>
    <li>Confirm the room is ready.</li>
    <li>Open the doors.</li>
    <li>Welcome the visitors.</li>
</ol>
~~~

With three items and no explicit starting value, the count begins at the number of items and moves down. Add `start` when the countdown should begin at a particular number:

~~~html
<ol start="5" reversed>
    <li>Check the lights.</li>
    <li>Test the microphone.</li>
    <li>Open the stage.</li>
</ol>
~~~

This list counts from 5 downward. Use a reversed list when a descending count helps explain the sequence, not just to make the markers look different.

## Set a number on an individual list item

Inside an ordered list, the `value` attribute on `<li>` sets that item's number. Following items continue from the new value:

~~~html
<ol>
    <li>Plan the display.</li>
    <li>Gather the supplies.</li>
    <li value="5">Install the labels.</li>
    <li>Review the finished display.</li>
</ol>
~~~

The first two items are numbered 1 and 2. The third item is numbered 5, and the next one continues at 6. This can help when a list omits steps that are explained elsewhere, though it is usually clearer to include all steps or start a new list.

Do not use `value` on an unordered-list item. It controls the numbering of an item in an ordered list.

## Nest a list inside a list item

A nested list is a list inside one of its parent list items. Put the inner `<ul>` or `<ol>` before the parent `<li>` closes:

~~~html
<h2>Plan a weekend workshop</h2>

<ul>
    <li>
        Materials
        <ul>
            <li>Paper sheets</li>
            <li>Recycled card</li>
            <li>Child-safe scissors</li>
        </ul>
    </li>
    <li>
        Activities
        <ul>
            <li>Fold a paper model</li>
            <li>Decorate a card</li>
        </ul>
    </li>
</ul>
~~~

Each nested list belongs to its parent item. This relationship is clear in the HTML indentation and in the rendered page.

Do not place the nested list beside the parent `<li>` as a separate child of `<ul>`:

~~~html
<!-- Incorrect structure -->
<ul>
    <li>Materials</li>
    <ul>
        <li>Paper sheets</li>
    </ul>
</ul>
~~~

Move the inner `<ul>` inside the `<li>` it describes. A list item belongs directly to a list, and a nested list belongs inside the item that introduces it.

### Mix ordered and unordered lists

Nested lists can use different list types when each level has a different relationship:

~~~html
<ol>
    <li>
        Prepare the room
        <ul>
            <li>Arrange the chairs.</li>
            <li>Set out name cards.</li>
        </ul>
    </li>
    <li>Welcome the group.</li>
    <li>Explain the activity.</li>
</ol>
~~~

The outer steps must happen in order, so they use `<ol>`. The two room tasks are related but can be done in either order, so they use `<ul>`.

Nested lists can be several levels deep, but too many levels can be difficult to follow. If the structure becomes hard to scan, split it into separate sections with headings.

## Build a description list

A description list pairs terms with their descriptions or values. Use `<dl>` as the container, `<dt>` for each term, and `<dd>` for its description:

~~~html
<h2>Visitor information</h2>

<dl>
    <dt>Opening hours</dt>
    <dd>Tuesday to Sunday, 9:00 to 17:00</dd>

    <dt>Quiet day</dt>
    <dd>Wednesday</dd>

    <dt>Meeting point</dt>
    <dd>At the wooden notice board near the south gate</dd>
</dl>
~~~

The browser usually displays the description with indentation. That appearance is a default style, while the HTML expresses the relationship between each label and its information.

Description lists are not limited to dictionary definitions. They can organize a set of labels and values, for example, a speaker's name and role, a product's properties, or an event's date and location.

### Give a term more than one description

One `<dt>` can be followed by more than one `<dd>` when a term has several related descriptions:

~~~html
<dl>
    <dt>Workshop pass</dt>
    <dd>Includes one afternoon session.</dd>
    <dd>Bring your own water bottle and notebook.</dd>
</dl>
~~~

Both descriptions belong to the same term because they appear before the next `<dt>`.

### Give several terms a shared description

Several `<dt>` terms can share a description when they refer to the same information:

~~~html
<dl>
    <dt>Help desk</dt>
    <dt>Welcome desk</dt>
    <dd>Located beside the main entrance.</dd>
</dl>
~~~

The shared `<dd>` follows both terms. Use this structure only when the description truly applies to each term.

## Put links in a list

Use a list when links are a set of related navigation choices. Put each link inside an `<li>`:

~~~html
<h2>Explore the nature center</h2>

<ul>
    <li><a href="trails.html">Trail guide</a></li>
    <li><a href="events.html">Upcoming events</a></li>
    <li><a href="contact.html">Contact the center</a></li>
</ul>
~~~

The list groups the links, and each anchor provides the destination. Write link text that tells a visitor where the link leads.

A numbered list can be suitable for a set of links when the order itself communicates ranking or priority:

~~~html
<h2>Most visited exhibits</h2>

<ol>
    <li><a href="pond-life.html">Pond life</a></li>
    <li><a href="forest-floor.html">Forest floor</a></li>
    <li><a href="night-sky.html">Night sky</a></li>
</ol>
~~~

Use an ordered list only when that ranking or order matters. A list of ordinary navigation links usually does not need numbers.

## Add paragraphs or other content to a list item

An `<li>` can contain more than a short line of text. Use a paragraph when an item needs a longer explanation:

~~~html
<ul>
    <li>
        <strong>Bring a notebook</strong>
        <p>Use it to sketch plants and record what you notice during the walk.</p>
    </li>
    <li>
        <strong>Stay on the marked path</strong>
        <p>This protects small plants growing beside the trail.</p>
    </li>
</ul>
~~~

The paragraph remains part of its list item. Do not create an extra `<li>` just to hold the item's supporting sentence.

## Keep list structure clean

Follow these structure checks when writing lists:

- Put each item in an `<li>` when using `<ul>` or `<ol>`.
- Put a nested list inside the `<li>` that introduces it.
- Use `<dt>` for a term or label and `<dd>` for its related description or value.
- Close each list and list item where it belongs.
- Keep labels and explanations in the HTML, not only in the marker shape.
- Use headings to name sections that contain lists.
- Keep each list focused on one related set of information.

Indentation makes nested relationships easier to see while you edit. Browsers do not require a specific number of spaces, but consistent indentation helps people review the structure.

## Complete example - A day at Pineglass Garden

This example combines an unordered list, a nested list, an ordered sequence, and a description list:

~~~html
<main>
    <h1>A Day at Pineglass Garden</h1>
    <p>Use this guide to prepare for a relaxed visit.</p>

    <section>
        <h2>What to bring</h2>
        <ul>
            <li>Water bottle</li>
            <li>Weather-appropriate clothing</li>
            <li>
                A small activity kit
                <ul>
                    <li>Notebook</li>
                    <li>Colored pencils</li>
                </ul>
            </li>
        </ul>
    </section>

    <section>
        <h2>Suggested visit order</h2>
        <ol>
            <li>Meet at the glasshouse entrance.</li>
            <li>Walk the fern path.</li>
            <li>Take a break at the pond deck.</li>
            <li>Visit the seed library before leaving.</li>
        </ol>
    </section>

    <section>
        <h2>Visit details</h2>
        <dl>
            <dt>Opening time</dt>
            <dd>9:30 in the morning</dd>

            <dt>Last entry</dt>
            <dd>4:00 in the afternoon</dd>

            <dt>Rest area</dt>
            <dd>Covered tables beside the pond deck</dd>
        </dl>
    </section>
</main>
~~~

Each section uses a structure that matches its information. The items to bring have no required order, the suggested route has a sequence, and the visit details pair labels with values.

## Common list mistakes

| Mistake | Why it causes trouble | Better approach |
| --- | --- | --- |
| Use `<ol>` for a collection with no meaningful sequence | Numbering can suggest a ranking or order that does not exist. | Choose `<ul>` if item order does not matter. |
| Use `<ul>` for steps that must happen in order | The structure does not express the sequence. | Choose `<ol>` for meaningful steps. |
| Put text directly inside `<ul>` without an `<li>` | The list's items are not marked as list items. | Wrap each item in `<li>`. |
| Put a nested list after the parent item closes | The inner list is no longer grouped with its parent. | Keep the nested list inside the parent `<li>`. |
| Use `<dl>` as a generic way to indent text | Its term and description relationship is lost. | Use it for pairs or groups of terms and their descriptions. |
| Use heading tags as list items | Headings and list items describe different structures. | Put a heading before the list, then add `<li>` items. |
| Use markers to communicate the only status information | Marker shapes may be changed or unavailable. | Include the status as words in the item text. |
| Add several empty list items to create space | Empty items have no useful content and can confuse readers. | Use CSS for spacing, or remove the empty items. |

## Exercises

### Exercise 1 - Choose a list type

You are listing six art materials that can be used in any order. Should the list use `<ul>` or `<ol>`? Explain your choice.

### Exercise 2 - Mark up an unordered list

Create an unordered list with three items: sketchbook, pencil, and eraser.

### Exercise 3 - Mark up a sequence

Create an ordered list of three steps for watering a plant. Make sure the order matters.

### Exercise 4 - Repair missing list items

Fix the structure so each piece of text is a list item:

~~~html
<ul>
    <li>Blue glaze</li>
    Green glaze
    <li>Clear glaze</li>
</ul>
~~~

### Exercise 5 - Start at a later number

Write an ordered list of three remaining tasks that begins counting at 6.

### Exercise 6 - Use letter markers

Make an ordered list of three options with uppercase letter markers. Begin at the third letter.

### Exercise 7 - Count down

Write an ordered list with three visitor reminders that counts downward from 3.

### Exercise 8 - Reset one item number

In a four-item ordered list, make the third item display as number 8. What number should the fourth item display?

### Exercise 9 - Nest a list correctly

Add two supply items under a parent item named `For painting`. Place the inner list inside the correct parent element.

### Exercise 10 - Mix list types

Write an ordered list of two setup stages. In the first stage, add an unordered list of two tasks that can happen in either order.

### Exercise 11 - Build a description list

Create a description list with the terms `Meeting time` and `Meeting place`, each followed by a useful value.

### Exercise 12 - Share one description

Use two `<dt>` terms, `Information desk` and `Welcome desk`, with one `<dd>` that describes their shared location.

### Exercise 13 - Give one term two descriptions

Add two `<dd>` descriptions to the term `Workshop ticket`. Both details should belong to that one term.

### Exercise 14 - Choose the better structure

A page lists four trails alphabetically, but the trails are not ranked and visitors can choose any of them. Which list type should you use? Why?

### Exercise 15 - Improve unclear labels

This list uses only symbols to communicate the status of three tasks: check mark, warning triangle, and circle. Rewrite each item so its status is understandable from words, even if the symbol is removed.

## Coding challenge - Create the Cloudberry Field Trip Guide

Build a beginner-friendly guide for a fictional school trip to **Cloudberry Nature Park**. Organize the visit details with all three HTML list types.

Include:

- A page heading and a short introduction.
- An unordered list with at least five things to bring.
- One nested unordered list inside a parent list item to group items in a kit.
- An ordered list with at least five steps for the visit.
- A description list with at least three labels and values, such as meeting time, meeting point, and return time.
- Clear item text that makes sense even if list markers are hidden.
- Headings that introduce each group of information.
- Properly nested and closed list elements.
- Original details about the park and trip.

Before finishing, check that the item order matters only in the ordered list, the nested list stays inside its parent item, and every description belongs to a clear term.

## Quick self-check

1. When should you choose `<ul>`?
2. When does an ordered list better express meaning?
3. Which element contains each item in an unordered or ordered list?
4. Where does a nested list belong?
5. What does `start` change on an ordered list?
6. What happens when an ordered list has the `reversed` attribute?
7. Which elements form a description list?
8. Can one term have multiple descriptions?
9. Can multiple terms share one description?
10. Why should list meaning remain clear without marker shapes?

## Summary

- Use `<ul>` for related items whose order does not matter.
- Use `<ol>` when sequence, rank, or count matters.
- Put every list item inside `<li>`.
- Nest a child list inside the parent `<li>` it belongs to.
- Use `start`, `reversed`, and `type` on ordered lists when the numbering convention carries meaning.
- Use `<dl>`, `<dt>`, and `<dd>` to pair terms or labels with descriptions or values.
- Keep the list structure meaningful and its text clear without visual markers.

| [Previous: Organize Table Columns with colgroup and col](036-organize-table-columns-with-colgroup-and-col.md) | [Next: Present Collections with Clear Unordered Lists](038-present-collections-with-clear-unordered-lists.md) |
| --- | ---: |

## References

- [HTML lists](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/ul)
