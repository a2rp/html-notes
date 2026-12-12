| [Previous: Present Collections with Clear Unordered Lists](038-present-collections-with-clear-unordered-lists.md) | [Next: Pair Terms and Details with Description Lists](040-pair-terms-and-details-with-description-lists.md) |
| --- | ---: |

# 039 - Number Steps with Meaningful Ordered Lists

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 038

**Core idea:** Use `<ol>` when item order carries meaning, such as instructions, rankings, and a sequence of events. Put each item in `<li>`, and use ordered-list attributes only when the numbering itself helps explain the content.

## What you will learn

- Decide when an ordered list is the right structure.
- Create ordered lists with `<ol>` and `<li>`.
- Begin a list with a chosen number using `start`.
- Use `reversed` for a meaningful countdown.
- Choose number, letter, or Roman numeral markers.
- Change a single item's number with `value`.
- Continue a sequence across separate lists.
- Nest a list inside an ordered-list item.
- Style list markers with CSS while keeping the sequence clear.

## When order matters

An ordered list is for items whose positions communicate meaning. Use it when the items form:

- Steps that should be completed in sequence.
- A ranking from first to last.
- A set of events in chronological order.
- A numbered procedure that readers may refer to by step number.
- A count that moves forward or backward.

Ask what happens if two items switch places. If the meaning or result changes, an ordered list is likely appropriate. If the items are simply a collection, use an unordered list instead.

~~~html
<h2>Prepare a canvas for painting</h2>

<ol>
    <li>Cover the work surface.</li>
    <li>Attach the canvas to its board.</li>
    <li>Apply a thin primer coat.</li>
    <li>Wait for the primer to dry.</li>
</ol>
~~~

Changing these steps could affect the result, so the order is useful information.

## Build the basic structure

Use `<ol>` as the ordered-list container. Put each item inside `<li>`:

~~~html
<ol>
    <li>Open the field notebook.</li>
    <li>Write down the date.</li>
    <li>Record the weather.</li>
</ol>
~~~

The browser creates the visible numbers. You do not need to type `1.`, `2.`, and `3.` into the text:

~~~html
<!-- Avoid typing the numbers into each item. -->
<ol>
    <li>1. Open the field notebook.</li>
    <li>2. Write down the date.</li>
    <li>3. Record the weather.</li>
</ol>
~~~

Typing numbers manually duplicates the markers and makes the list harder to maintain. The browser updates its generated markers when items are added or moved.

## Create clear numbered instructions

Write list items that tell readers what to do. Start each step with a clear action:

~~~html
<h2>Make a pressed-leaf bookmark</h2>

<ol>
    <li>Choose a dry leaf with a clear shape.</li>
    <li>Place the leaf between two sheets of paper.</li>
    <li>Press the paper inside a heavy book.</li>
    <li>Leave it undisturbed for several days.</li>
    <li>Attach the pressed leaf to a card strip.</li>
</ol>
~~~

Keep each step in its own `<li>`. If a step needs an explanation, include a paragraph inside that item's element:

~~~html
<ol>
    <li>
        <strong>Choose a dry leaf.</strong>
        <p>A damp leaf may change color while it is being pressed.</p>
    </li>
    <li>Place it between two clean sheets of paper.</li>
</ol>
~~~

The paragraph remains part of the first step. It does not become another step.

## Start numbering somewhere else

Use the `start` attribute when a list continues from an earlier section or begins at a specific step number:

~~~html
<h2>Remaining setup tasks</h2>

<ol start="4">
    <li>Place the signs beside the path.</li>
    <li>Check the water station.</li>
    <li>Open the visitor gate.</li>
</ol>
~~~

This sequence begins at 4 and continues with 5 and 6. The attribute takes an integer.

### Continue a list after an interruption

If a paragraph or heading separates two parts of the same procedure, set the next list's starting number explicitly:

~~~html
<ol>
    <li>Collect the field kit.</li>
    <li>Meet the group at the entrance.</li>
</ol>

<p>At the end of the walk, complete the final checks:</p>

<ol start="3">
    <li>Return the kit to its shelf.</li>
    <li>Sign out at the welcome desk.</li>
</ol>
~~~

The second ordered list continues at 3 instead of restarting at 1. Use a new list only when the separation helps organize the page.

## Choose a marker convention

An ordered list can use decimal numbers, letters, or Roman numerals with the `type` attribute:

~~~html
<h2>Review categories</h2>

<ol type="A">
    <li>Layout</li>
    <li>Content</li>
    <li>Accessibility</li>
</ol>
~~~

Common `type` values are:

| Value | Marker sequence |
| --- | --- |
| `1` | 1, 2, 3 |
| `A` | A, B, C |
| `a` | a, b, c |
| `I` | I, II, III |
| `i` | i, ii, iii |

The default is decimal numbering. Use another sequence when the letter or numeral is meaningful to the way the content is read, for example, when a document refers to “Part B.” For a visual change only, use CSS.

### Combine a marker type and a starting number

The `start` attribute is an integer even when the marker type uses letters or Roman numerals:

~~~html
<ol type="i" start="4">
    <li>Check the entrance.</li>
    <li>Test the lights.</li>
    <li>Unlock the display case.</li>
</ol>
~~~

This begins with the fourth lowercase Roman numeral, then continues. For uppercase letters, `type="A" start="3"` begins with C.

## Count down with reversed

The `reversed` attribute makes an ordered list count from high to low:

~~~html
<h2>Before the doors open</h2>

<ol reversed>
    <li>Turn on the welcome lights.</li>
    <li>Unlock the front door.</li>
    <li>Welcome the first visitors.</li>
</ol>
~~~

When `reversed` is present and no `start` value is supplied, the count is based on the number of list items. Three items count as 3, 2, 1.

Set `start` if the countdown begins at a known value:

~~~html
<ol start="5" reversed>
    <li>Final room check.</li>
    <li>Unlock the entrance.</li>
    <li>Welcome visitors.</li>
</ol>
~~~

This sequence begins at 5 and moves down. `reversed` is a Boolean attribute. Write the attribute by itself to enable it.

Use a countdown only when descending order helps readers understand the content, such as a launch countdown or a ranked list from last to first.

## Change one item's number

The `value` attribute on `<li>` sets the number for that item in an ordered list. Following items continue from that number:

~~~html
<ol>
    <li>Prepare the room.</li>
    <li>Place the materials.</li>
    <li value="5">Test the projector.</li>
    <li>Open the doors.</li>
</ol>
~~~

The displayed sequence is 1, 2, 5, 6. This can represent a procedure where earlier steps were covered elsewhere, but a continuous list is usually easier to follow. If numbering skips unexpectedly, check for a `value` attribute on one of the items.

The `value` attribute belongs on an `<li>` inside an ordered list. It does not number an unordered list.

## Nest an ordered list

Put a nested list inside the `<li>` that introduces it. A nested ordered list represents substeps:

~~~html
<h2>Set up a portable display</h2>

<ol>
    <li>
        Prepare the frame
        <ol>
            <li>Unfold both side supports.</li>
            <li>Lock the top bar in place.</li>
        </ol>
    </li>
    <li>Hang the display panels.</li>
    <li>Check that the feet are level.</li>
</ol>
~~~

The inner `<ol>` is part of the first outer step. Its numbering is separate from the outer sequence.

Do not put the inner list after the parent `</li>`. Keep the nested list within the item it explains:

~~~html
<!-- Incorrect nesting -->
<ol>
    <li>Prepare the frame</li>
    <ol>
        <li>Unfold the supports.</li>
    </ol>
</ol>
~~~

The correct structure places the inner `<ol>` before the first outer `</li>`.

### Mix an ordered step with unordered details

The main steps may need a sequence while their details do not. Choose the list type that matches each level:

~~~html
<ol>
    <li>
        Pack the observation bag
        <ul>
            <li>Notebook</li>
            <li>Binoculars</li>
            <li>Water bottle</li>
        </ul>
    </li>
    <li>Meet at the north gate.</li>
    <li>Follow the guide to the marsh.</li>
</ol>
~~~

The visit steps are ordered. The items in the bag are a collection, so they use an unordered list.

## Style the marker with CSS

CSS can change the marker style without changing the order expressed by `<ol>`:

~~~html
<ol class="roman-checklist">
    <li>Review the route.</li>
    <li>Check the first-aid kit.</li>
    <li>Confirm the group count.</li>
</ol>
~~~

~~~css
.roman-checklist {
    list-style-type: upper-roman;
}
~~~

Other useful values include `decimal`, `lower-alpha`, `upper-alpha`, `lower-roman`, and `upper-roman`. You can also set a list's font, spacing, or marker position with CSS.

Use the HTML `type` attribute when the numbering convention itself is part of the content. Use CSS when you only want to change how the markers look. Do not add typed numbers to the text just to style the list.

## Keep the numbering understandable

Generated numbers can update when items are inserted, deleted, or moved. This is useful for ordinary steps, but it means a list number is not a permanent identifier.

For example, avoid writing “See step 4” in a separate paragraph if the list may change often. A step can be renamed or linked directly if you need a stable way to refer to it.

If a sequence is broken into multiple lists, choose one clear approach:

- Use `start` on the later list to continue numbering.
- Start over at 1 when the later items form a separate procedure.
- Add a heading to explain how the new list relates to the previous one.

Do not manually type numbering that duplicates the generated markers.

## Complete example - Prepare the Moonrise Reading Room

This example uses one ordered procedure, a nested unordered collection, and a short countdown:

~~~html
<main>
    <h1>Prepare the Moonrise Reading Room</h1>
    <p>Complete the setup before the evening reading begins.</p>

    <section>
        <h2>Setup steps</h2>
        <ol>
            <li>Open the side windows for fresh air.</li>
            <li>
                Arrange the reading table
                <ul>
                    <li>Place the sign-in sheet.</li>
                    <li>Set out pencils.</li>
                    <li>Leave space for books.</li>
                </ul>
            </li>
            <li>Arrange chairs in a wide circle.</li>
            <li>Test the reading lamp.</li>
        </ol>
    </section>

    <section>
        <h2>Opening countdown</h2>
        <ol start="3" reversed>
            <li>Turn on the entrance light.</li>
            <li>Open the welcome desk.</li>
            <li>Greet the first reader.</li>
        </ol>
    </section>
</main>
~~~

~~~css
.setup-steps {
    line-height: 1.6;
    padding-inline-start: 1.5rem;
}

.setup-steps > li {
    margin-block: 0.75rem;
}
~~~

If you use the CSS, add `class="setup-steps"` to the first ordered list. Its marker remains generated by the browser while the spacing improves readability.

The first list uses numbers because its setup actions have a useful sequence. The items in the table kit can be gathered in any order, so they form an unordered list. The second ordered list counts down toward opening time.

## Common ordered-list mistakes

| Mistake | Why it causes trouble | Better approach |
| --- | --- | --- |
| Type numbers into each item | The text duplicates the generated markers. | Let `<ol>` provide the numbering. |
| Use `<ol>` for an unordered collection | Numbering can imply a sequence or rank that is not intended. | Use `<ul>` when item order does not matter. |
| Place a nested list outside its parent item | The substeps no longer belong to the parent step. | Put the inner list inside the parent `<li>`. |
| Forget to set `start` on a continued list | The new list begins again at 1. | Set `start` to the next number. |
| Use `reversed="false"` to turn off reversing | Boolean attributes are enabled by their presence. | Remove the `reversed` attribute. |
| Use `type` only to change a visual theme | The HTML attribute changes the numbering convention. | Use CSS for a visual-only marker style. |
| Refer to an item only by a number that may change | Inserting an item can shift later numbers. | Use a stable label or link when a permanent reference is needed. |

## Exercises

### Exercise 1 - Choose an ordered list

A recipe has six actions that must be completed in order. Which list element should contain them, and why?

### Exercise 2 - Create three steps

Write an ordered list with three steps for preparing a desk before a meeting.

### Exercise 3 - Remove typed markers

Rewrite the first list so the numbers are generated by HTML:

~~~html
<ol>
    <li>1. Check the map.</li>
    <li>2. Pack water.</li>
    <li>3. Meet the group.</li>
</ol>
~~~

### Exercise 4 - Continue from number 5

Write an ordered list of three remaining tasks that starts at 5.

### Exercise 5 - Start at a letter

Create an ordered list with uppercase letter markers that begins at the third letter.

### Exercise 6 - Use Roman numerals

Set up an ordered list with lowercase Roman numeral markers.

### Exercise 7 - Make a countdown

Write an ordered list of four pre-event checks that counts from 4 down to 1.

### Exercise 8 - Combine start and reversed

Write a three-item countdown that begins at 7 and moves down.

### Exercise 9 - Reset one item's number

In a four-item ordered list, make the third item display as 8. What number will the fourth item display?

### Exercise 10 - Nest substeps

Add a nested ordered list with two substeps inside the first item of a two-step parent procedure.

### Exercise 11 - Mix ordered and unordered lists

Create an ordered packing procedure with a nested unordered list of three items to pack in its first step.

### Exercise 12 - Continue after a paragraph

Write a two-item ordered list. Add a paragraph, then write a second ordered list beginning with the next number.

### Exercise 13 - Style markers with CSS

Write a CSS rule that gives `.review-steps` uppercase Roman numeral markers.

### Exercise 14 - Repair boolean attribute usage

This list should count upward. What should you change?

~~~html
<ol reversed="false">
    <li>Open the studio.</li>
    <li>Welcome the artists.</li>
</ol>
~~~

### Exercise 15 - Explain a numbered reference

A paragraph says “See step 6” after a list that is frequently edited. Explain why this can become confusing, and suggest one stable alternative.

## Coding challenge - Write the Starling Observatory Opening Checklist

Create a clear checklist for opening the fictional **Starling Observatory** before visitors arrive.

Include:

- A page heading and a short introduction.
- An ordered list with at least six setup steps.
- One nested unordered list inside a step for equipment to gather.
- A later ordered list that continues numbering with the `start` attribute.
- A short opening countdown using `reversed` and an explicit starting number.
- A meaningful marker style for one list, using either `type` or CSS.
- Clear item text and headings for the separate sections.
- Correct nesting and no manually typed numbers.
- A check that changing list items updates the generated numbering as expected.

Make sure the setup order is meaningful, the equipment can be gathered in any order, and the final countdown reads from high to low.

## Quick self-check

1. What makes `<ol>` different from `<ul>`?
2. Which element contains each ordered-list item?
3. What does `start` change?
4. What does `reversed` do?
5. How does `value` on an `<li>` affect following items?
6. What type of value does `start` use with letter markers?
7. Where should a nested list go?
8. When should you use CSS instead of the `type` attribute?
9. Why can manually typed numbers become inaccurate?
10. When should a later list restart at 1?

## Summary

- Use `<ol>` when order, ranking, or a count matters.
- Use `<li>` for every item and let the browser generate the marker.
- Set `start` to begin or continue at a chosen number.
- Add `reversed` for a meaningful descending sequence.
- Use `type` for a numbering convention that matters to the content.
- Use `value` on an `<li>` when one item needs a specific number.
- Nest a list inside the ordered-list item it explains.
- Use CSS for visual-only marker changes and keep the sequence clear.

| [Previous: Present Collections with Clear Unordered Lists](038-present-collections-with-clear-unordered-lists.md) | [Next: Pair Terms and Details with Description Lists](040-pair-terms-and-details-with-description-lists.md) |
| --- | ---: |

## References

- [Ordered list](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/ol)
