| [Previous: Span Related Table Cells with Care](034-span-related-table-cells-with-care.md) | [Next: Organize Table Columns with colgroup and col](036-organize-table-columns-with-colgroup-and-col.md) |
| --- | ---: |

# 035 - Style Tables for Clear and Easy Reading

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 034

**Core idea:** Use CSS to help readers scan table headings and data. Subtle row patterns, column highlights, dividers, and pointer feedback can make a table easier to follow without changing its meaning.

## What you will learn

- Add background colors to table rows and cells.
- Create horizontal zebra stripes with `:nth-child()`.
- Highlight selected columns with cell selectors.
- Add horizontal dividers between rows.
- Highlight a row when a pointer moves over it.
- Keep table colors readable and useful on touch screens.

## Begin with a clear table

The examples use a schedule for an outdoor learning center:

~~~html
<table class="program-table">
    <caption>Fernlight Learning Sessions</caption>
    <thead>
        <tr>
            <th scope="col">Session</th>
            <th scope="col">Start</th>
            <th scope="col">Meet at</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Birdsong walk</th>
            <td>09:00</td>
            <td>North gate</td>
        </tr>
        <tr>
            <th scope="row">Build a bug shelter</th>
            <td>11:30</td>
            <td>Workshop lawn</td>
        </tr>
        <tr>
            <th scope="row">Pond life survey</th>
            <td>14:00</td>
            <td>East pond</td>
        </tr>
        <tr>
            <th scope="row">Sketch the canopy</th>
            <td>16:00</td>
            <td>Lookout deck</td>
        </tr>
    </tbody>
</table>
~~~

Keep the table's HTML meaningful. CSS will change how it looks, while `<th>`, `<td>`, and `<caption>` continue to describe its structure.

## Style the whole table

A class lets you apply styles to a specific table without changing every table on a page:

~~~css
.program-table {
    width: 100%;
    border-collapse: collapse;
}

.program-table th,
.program-table td {
    padding: 0.75rem;
    text-align: left;
}
~~~

Use a class that describes the table's purpose, such as `.program-table` or `.inventory-table`. A table class keeps its styles separate from unrelated tables.

You can style the caption and header area too:

~~~css
.program-table caption {
    margin-bottom: 0.6rem;
    font-size: 1.2rem;
    font-weight: 700;
    text-align: left;
}

.program-table thead {
    background-color: #e7eee6;
}
~~~

The caption names the complete table. The header background makes column labels easier to find.

## Add horizontal zebra stripes

Alternating row backgrounds can help readers follow a line across a wide table. Use `:nth-child(even)` or `:nth-child(odd)` on rows inside the table body:

~~~css
.program-table tbody tr:nth-child(even) {
    background-color: #f0f4ef;
}
~~~

This styles the second, fourth, and other even-numbered body rows. The count starts again inside the `<tbody>`, so the heading row does not change which data rows receive the pattern.

To color the first, third, and other odd-numbered body rows instead, use `odd`:

~~~css
.program-table tbody tr:nth-child(odd) {
    background-color: #f0f4ef;
}
~~~

Choose either odd or even based on the rest of the design. If the base rows are already white, coloring only one set keeps the pattern quiet.

## Highlight alternating columns

To shade every other column, select the cells in that position. Include both header and data cells so the highlight lines up from top to bottom:

~~~css
.program-table th:nth-child(even),
.program-table td:nth-child(even) {
    background-color: #edf2ed;
}
~~~

The `nth-child(even)` selector matches the second, fourth, and other even-positioned cells in each row. Use `odd` to highlight the first, third, and other odd-positioned cells:

~~~css
.program-table th:nth-child(odd),
.program-table td:nth-child(odd) {
    background-color: #edf2ed;
}
~~~

Column highlighting is useful when readers compare a particular type of value. Keep the selected column color light enough that text remains easy to read.

This simple selector works best when each row has one cell for each column. A cell that spans columns changes the cell positions, so the same `nth-child()` rule may no longer match the visual columns you expect.

## Combine row and column patterns

You can combine alternating row colors and column highlights. Cell backgrounds are painted over row backgrounds, so use a transparent cell color if you want the row stripe to remain visible beneath the column tint:

~~~css
.program-table tbody tr:nth-child(even) {
    background-color: #eef3ed;
}

.program-table th:nth-child(2),
.program-table td:nth-child(2) {
    background-color: rgba(87, 119, 91, 0.14);
}
~~~

The second column gets a light tint. In even rows, some of that row color shows through because the cell background has transparency. Test combinations together, since colors can look stronger where they overlap.

If the combined pattern looks busy, keep only the row stripes or only the column highlight. The data should remain the focus.

## Add horizontal dividers

Horizontal borders separate rows without adding vertical grid lines:

~~~css
.program-table {
    border-collapse: collapse;
}

.program-table th,
.program-table td {
    border-bottom: 1px solid #c5cec5;
    padding: 0.75rem;
    text-align: left;
}
~~~

Apply the border to the cells so the lines appear consistently across the table. A stronger bottom border can separate the headings from the body:

~~~css
.program-table thead th {
    border-bottom: 2px solid #697b6b;
}
~~~

You can leave the table's outside edge open while still separating its rows. If the table also needs an outer border, set that on the table element.

## Highlight a row on pointer hover

The `:hover` selector applies a style while a pointer is over an element. Use it to lightly highlight a row:

~~~css
.program-table tbody tr:hover {
    background-color: #e4eee2;
}
~~~

This can help a reader keep their place while scanning across a wide row. Hover styling is only a visual aid. People using touch screens may not have hover, so all information must be clear without it.

If rows contain links or buttons, you can also show a similar highlight when one of those controls receives keyboard focus:

~~~css
.program-table tbody tr:hover,
.program-table tbody tr:focus-within {
    background-color: #e4eee2;
}
~~~

`:focus-within` matches a row when an interactive element inside it has focus. This supports keyboard users without making the entire row behave like a button.

## Style the complete example

This example combines a caption, header background, alternating body rows, clear dividers, and a hover highlight:

~~~html
<style>
    .trail-table {
        width: 100%;
        border-collapse: collapse;
    }

    .trail-table caption {
        margin-bottom: 0.6rem;
        font-size: 1.2rem;
        font-weight: 700;
        text-align: left;
    }

    .trail-table th,
    .trail-table td {
        border-bottom: 1px solid #c6d0c8;
        padding: 0.75rem 1rem;
        text-align: left;
    }

    .trail-table thead {
        background-color: #e4eee5;
    }

    .trail-table tbody tr:nth-child(even) {
        background-color: #f1f5f1;
    }

    .trail-table tbody tr:hover,
    .trail-table tbody tr:focus-within {
        background-color: #dfeadd;
    }
</style>

<table class="trail-table">
    <caption>Ridgeway Trail Conditions</caption>
    <thead>
        <tr>
            <th scope="col">Trail</th>
            <th scope="col">Distance</th>
            <th scope="col">Surface</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Willow Loop</th>
            <td>1.4 km</td>
            <td>Gravel</td>
        </tr>
        <tr>
            <th scope="row">Creek Path</th>
            <td>900 m</td>
            <td>Stone</td>
        </tr>
        <tr>
            <th scope="row">Lookout Rise</th>
            <td>2.1 km</td>
            <td>Wood steps</td>
        </tr>
    </tbody>
</table>
~~~

The row highlight does not replace the trail names or headings. It only adds a temporary visual cue for people who use a pointer or keyboard.

## Keep the styling readable

Table styles should help people compare values. Keep these checks in mind:

- Make text and background colors easy to distinguish.
- Use subtle stripes so they do not compete with the data.
- Keep row and column patterns consistent.
- Do not use color as the only way to communicate a status.
- Make sure headings remain distinct from body values.
- Check the table at a narrow screen width.
- Make sure the table is still understandable without hover.

## Common styling problems

| Problem | Why it happens | What to check |
| --- | --- | --- |
| Zebra stripes start on the wrong row | The rule uses `odd` when you want `even`, or the reverse. | Check the pattern and target rows inside `<tbody>`. |
| A vertical highlight skips header cells | The rule only targets `td`. | Add the matching `th` selector. |
| Row stripes disappear under column color | Cell backgrounds cover the row background. | Use a transparent tint or choose one pattern. |
| Hover color stays hard to notice | The color is too close to the row background. | Choose a slightly clearer highlight. |
| The table is hard to read without a pointer | Hover is being used to show needed information. | Keep all labels and values visible by default. |
| Table colors make text difficult to read | The foreground and background are too similar. | Increase their contrast. |

## Exercises

### Exercise 1 - Color every other row

Write a rule that gives even-numbered body rows in `.catalog` a light background color.

### Exercise 2 - Start with odd rows

Change the selector from Exercise 1 so the first, third, and other odd body rows receive the color.

### Exercise 3 - Highlight one column

Shade the third column of `.catalog`, including both header cells and data cells.

### Exercise 4 - Find the selector target

What does `.catalog tbody tr:nth-child(even)` match?

### Exercise 5 - Add horizontal dividers

Write a rule that adds a one-pixel solid bottom border to each header and data cell in `.catalog`.

### Exercise 6 - Emphasize the header line

Give header cells in `.catalog thead` a two-pixel solid bottom border.

### Exercise 7 - Add a hover highlight

Write a rule that changes a body row background when a pointer is over it.

### Exercise 8 - Include keyboard focus

Add `:focus-within` to a row hover rule so a row with a focused link receives the same highlight.

### Exercise 9 - Style a caption

Write CSS that left-aligns the caption of `.catalog` and makes its text bold.

### Exercise 10 - Explain hidden stripes

Why might a background color on a cell cover the background color applied to its row?

### Exercise 11 - Include both cell types

The even-column color appears in `td` cells but not in the heading row. Which selector should be added?

### Exercise 12 - Remove a busy pattern

A table has alternating row stripes and alternating column stripes, and it is hard to scan. Name one styling change that could make it calmer.

### Exercise 13 - Keep the hover optional

Which information must remain visible even when a row hover style is removed?

### Exercise 14 - Limit stripes to the body

The heading should not receive this row pattern. Update the selector to target only even rows inside the table body:

~~~css
.catalog tr:nth-child(even) {
    background-color: #eef4ed;
}
~~~

### Exercise 15 - Combine a row rule and a cell rule

Create a subtle even-row background and a transparent highlight on the second column. Include both `th` and `td` in the column selector.

## Coding challenge - Build the Moonfern Field Guide

Create a field guide table for the fictional **Moonfern Reserve**. Visitors should be able to compare plants by name, habitat, and best observation time.

Include:

- A page heading and a short introduction.
- A table with a descriptive caption.
- Column headings for plant, habitat, and observation time.
- At least six original plants.
- Row headings for plant names where they identify each record.
- Subtle zebra stripes or another clear row pattern.
- A consistent header style and readable row dividers.
- A hover highlight that does not hide or reveal essential information.
- Text and background colors that remain easy to read.
- A narrow-screen check so each value remains available.

Keep the table easy to scan even when no pointer is present. Use color and hover only as visual help, while leaving every heading and value visible.

## Quick self-check

1. Which selector can style every even body row?
2. How can you color every other column?
3. Why should both `th` and `td` be included in a column highlight rule?
4. What is a horizontal row divider useful for?
5. What does `:hover` match?
6. What does `:focus-within` help indicate?
7. Why should a table not depend on hover to explain its content?
8. What should you check when choosing a text and background combination?

## Summary

- Use a table class to keep styles targeted.
- Use `tbody tr:nth-child(even)` or `odd` for horizontal stripes.
- Use matching `th` and `td` selectors to highlight columns.
- Add cell borders for horizontal dividers.
- Use hover and focus styles only as extra visual cues.
- Keep colors readable and the table clear without pointer interactions.

| [Previous: Span Related Table Cells with Care](034-span-related-table-cells-with-care.md) | [Next: Organize Table Columns with colgroup and col](036-organize-table-columns-with-colgroup-and-col.md) |
| --- | ---: |

## References

- [Styling tables](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Tables)
