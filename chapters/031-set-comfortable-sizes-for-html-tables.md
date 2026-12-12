| [Previous: Give HTML Tables Clear Borders](030-give-html-tables-clear-borders.md) | [Next: Label Table Data with Clear Headers](032-label-table-data-with-clear-headers.md) |
| --- | ---: |

# 031 - Set Comfortable Sizes for HTML Tables

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 030

**Core idea:** Use CSS to size a table and its columns so the information is easy to read. Let the table respond to its available space, and avoid forcing rows to stay shorter than their content.

## What you will learn

- Set a table's width and height with CSS.
- Understand how percentage sizes relate to a containing element.
- Set a useful width for one or more columns.
- Give rows enough room for their content.
- Choose between automatic and fixed table layout.
- Keep a wide table usable on a narrow screen.

## Start with a table

The examples in this chapter use a table of readings from a small weather station:

~~~html
<table class="readings">
    <caption>Hilltop Weather Readings</caption>
    <thead>
        <tr>
            <th scope="col">Time</th>
            <th scope="col">Condition</th>
            <th scope="col">Temperature</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">08:00</th>
            <td>Light clouds</td>
            <td>14 °C</td>
        </tr>
        <tr>
            <th scope="row">12:00</th>
            <td>Bright sunshine</td>
            <td>21 °C</td>
        </tr>
    </tbody>
</table>
~~~

The HTML supplies the data and its meaning. CSS controls how much space the table uses.

## Size the whole table

Set the `width` property on the table to control how wide it can be:

~~~css
.readings {
    width: 100%;
}
~~~

A percentage width is measured against the table's containing block. If the table is inside a narrow section, `width: 100%` fills that section, not the entire screen.

You can limit the space available to the table with a wrapper:

~~~html
<div class="readings-panel">
    <table class="readings">
        <!-- Add the table caption, rows, and cells here. -->
    </table>
</div>
~~~

~~~css
.readings-panel {
    width: 100%;
    max-width: 56rem;
}

.readings {
    width: 100%;
}
~~~

The wrapper stops the table from growing beyond its maximum width on a large screen. On a smaller screen, the wrapper can shrink and the table can use that available width.

Pixels and `rem` units can also set a width:

~~~css
.readings {
    width: 48rem;
}
~~~

A fixed width can be useful for a table that must keep a known layout, but it can overflow a narrow screen. For flexible pages, start with a percentage width inside a sensible container.

## Choose useful column widths

Browsers usually size columns based on the table width and the content. You can guide a column's size by setting a width on its cells. For example, give the first column 20% of the table:

~~~css
.readings th:first-child,
.readings td:first-child {
    width: 20%;
}
~~~

The `:first-child` selector matches the first cell in each row. `:nth-child(2)` matches the second cell, and so on:

~~~css
.readings th:nth-child(2),
.readings td:nth-child(2) {
    width: 50%;
}
~~~

You can give columns different proportions. The widths do not need to add up to exactly 100%, but clear percentages make your intention easier to understand:

~~~css
.readings th:first-child,
.readings td:first-child {
    width: 20%;
}

.readings th:nth-child(2),
.readings td:nth-child(2) {
    width: 50%;
}

.readings th:nth-child(3),
.readings td:nth-child(3) {
    width: 30%;
}
~~~

Column widths are shared by cells in the same column. Avoid giving different widths to the heading cell and the data cells beneath it.

For a short column, a fixed value can be a better fit:

~~~css
.readings th:first-child,
.readings td:first-child {
    width: 7rem;
}
~~~

The browser may still need more room if the content cannot fit. A long word, a link, or a large value can affect the final table size.

## Understand automatic and fixed layout

Tables use automatic layout by default. The browser considers cell content when deciding how much room each column needs. This often works well when the table has different kinds of content:

~~~css
.readings {
    width: 100%;
    table-layout: auto;
}
~~~

Use `table-layout: fixed` when you want the table to follow its declared width and column proportions instead of measuring every cell's content first:

~~~css
.readings {
    width: 100%;
    table-layout: fixed;
}
~~~

With fixed layout, give the table a width. The browser uses width values from the first row to size its columns. The examples style matching cells in every row so the column rules stay consistent. Text that does not fit may wrap or overflow depending on the other CSS rules.

This example sets three column proportions and lets longer labels wrap onto another line:

~~~css
.readings {
    width: 100%;
    table-layout: fixed;
}

.readings th:first-child,
.readings td:first-child {
    width: 20%;
}

.readings th:nth-child(2),
.readings td:nth-child(2) {
    width: 50%;
}

.readings th:nth-child(3),
.readings td:nth-child(3) {
    width: 30%;
}

.readings th,
.readings td {
    overflow-wrap: anywhere;
}
~~~

Choose automatic layout when content should influence the columns. Choose fixed layout when you need predictable column proportions. Check the result with real content before deciding.

## Give rows enough height

The height of a row is affected by its cells, font size, line height, and padding. Add vertical padding to make short rows more comfortable:

~~~css
.readings th,
.readings td {
    padding-block: 0.75rem;
}
~~~

You can request a row height with CSS:

~~~css
.readings tbody tr {
    height: 3.5rem;
}
~~~

Treat this as a minimum target. If a cell has more text than fits, the browser can make the row taller so the content remains available. Do not use a small fixed height to hide or crop information.

For table cells, vertical padding is a more reliable way to create breathing room than `min-height`:

~~~css
.readings th,
.readings td {
    padding-block: 1rem;
}
~~~

Table cells follow table layout rules, so some sizing properties behave differently than they do on ordinary block elements. For predictable row spacing, use vertical padding and let the row grow with its content.

## Set a table height carefully

CSS can set a height on the table:

~~~css
.readings {
    width: 100%;
    height: 18rem;
}
~~~

The table may need to grow beyond that value to fit all of its rows. A fixed table height can also distribute extra space in a way you did not expect. Most data tables should grow naturally with their content instead of being forced to a specific height.

If the goal is to make table rows easier to read, use cell padding or line height rather than making the entire table tall:

~~~css
.readings th,
.readings td {
    padding: 0.8rem 0.65rem;
    line-height: 1.4;
}
~~~

## Keep wide tables usable on small screens

Some tables need a minimum width so their columns remain readable. Put the table in a wrapper that can scroll horizontally:

~~~html
<div class="table-scroll">
    <table class="readings">
        <!-- Add the table caption, rows, and cells here. -->
    </table>
</div>
~~~

~~~css
.table-scroll {
    max-width: 100%;
    overflow-x: auto;
}

.readings {
    width: 100%;
    min-width: 34rem;
}
~~~

The wrapper stays within the page while the table can be moved sideways when needed. Use this for genuinely wide data. For a small table, let it fit naturally and allow longer text to wrap.

## Put the sizing rules together

This example limits the table on large screens, fills its wrapper, and gives each column a clear share of the available width:

~~~html
<style>
    .station-panel {
        width: 100%;
        max-width: 56rem;
    }

    .station-table {
        width: 100%;
        table-layout: fixed;
    }

    .station-table th:first-child,
    .station-table td:first-child {
        width: 22%;
    }

    .station-table th:nth-child(2),
    .station-table td:nth-child(2) {
        width: 48%;
    }

    .station-table th:nth-child(3),
    .station-table td:nth-child(3) {
        width: 30%;
    }

    .station-table th,
    .station-table td {
        padding: 0.7rem;
        overflow-wrap: anywhere;
    }
</style>

<div class="station-panel">
    <table class="station-table">
        <caption>Coastal Weather Station</caption>
        <thead>
            <tr>
                <th scope="col">Time</th>
                <th scope="col">Observation</th>
                <th scope="col">Wind speed</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <th scope="row">09:00</th>
                <td>Clear sky near the north pier</td>
                <td>8 km/h</td>
            </tr>
            <tr>
                <th scope="row">13:00</th>
                <td>Light rain moving inland</td>
                <td>14 km/h</td>
            </tr>
        </tbody>
    </table>
</div>
~~~

The width of the panel controls the table's maximum size. The table fills the panel, and its columns use the proportions described in the CSS.

## Common sizing problems

| Problem | Why it happens | What to check |
| --- | --- | --- |
| Table is wider than its section | It has a fixed width or long unbroken content. | Use a flexible width and check the cell text. |
| Every column has the same width | The browser is distributing space evenly or no widths are set. | Set widths for the columns that need them. |
| A column ignores its requested width | The content needs more space or automatic layout adjusts the columns. | Try fixed layout, shorter content, or wrapping. |
| Text is squeezed into a column | Its width is too small for the content. | Give it more room or allow the text to wrap. |
| Rows are taller than expected | Text wraps or the cells have generous padding. | Check the content, width, font, and padding. |
| Part of a table is unreachable on a phone | A wide table overflows its container. | Add a horizontal scroll wrapper or simplify the columns. |

## Exercises

### Exercise 1 - Fill the container

Write a CSS rule that makes a table fill the width of its containing element.

### Exercise 2 - Limit a table's maximum width

Give a table wrapper a maximum width of `52rem` while allowing it to shrink to fit its parent.

### Exercise 3 - Explain a percentage

If a table has `width: 75%`, what is that percentage measured against?

### Exercise 4 - Size the first column

Write a selector and declaration that set the first column of `.schedule` to `8rem` wide for both header and data cells.

### Exercise 5 - Size the second column

Set the second column in `.schedule` to use 45% of the table width.

### Exercise 6 - Divide three columns

Give the three columns of `.schedule` proportions of 20%, 50%, and 30%.

### Exercise 7 - Choose a layout mode

Which table layout mode considers cell content when sizing columns by default?

### Exercise 8 - Make column sizes predictable

Write CSS that makes `.schedule` fill its container and use fixed table layout.

### Exercise 9 - Add room to each row

Add `0.8rem` of vertical padding to every header and data cell in `.schedule`.

### Exercise 10 - Handle long text

Write a CSS declaration that allows long words in `.schedule` cells to wrap when necessary.

### Exercise 11 - Set a row height

Set body rows in `.schedule` to a requested height of `4rem`. Explain why a row may still become taller.

### Exercise 12 - Make a wide table scrollable

Write CSS for a `.table-scroll` wrapper that stays within its parent and allows horizontal scrolling when needed.

### Exercise 13 - Fix an overflowing table

The table has `width: 720px` and is inside a `320px` wide phone screen. Name two changes that could keep its content reachable.

### Exercise 14 - Diagnose cramped rows

Every row feels too tight, but the content fits. Which simple cell property can add space around the text?

### Exercise 15 - Repair the layout

Find and fix at least three sizing problems in these rules:

~~~css
.schedule-panel {
    width: 900px;
}

.schedule {
    width: 720px;
    table-layout: fixed;
}

.schedule td {
    height: 1rem;
    white-space: nowrap;
}
~~~

Make the panel able to shrink, let the table use its container's width, and let cell content wrap instead of forcing it onto one line.

## Coding challenge - Build the Cloudline Weather Log

Create a weather log for the fictional **Cloudline Ridge Station**. Readers should be able to scan each observation's time, sky condition, temperature, and wind speed.

Include:

- A page heading and a short introduction.
- A table with a descriptive caption.
- Column headings for time, condition, temperature, and wind speed.
- At least six original observations.
- A `<thead>` and a `<tbody>`.
- A wrapper that limits the table's width on large screens.
- Column widths that give useful space to each kind of information.
- Enough cell padding for comfortable reading.
- Text wrapping for longer observations.
- A narrow-screen check so every value remains reachable.

Let the table grow with its data. If you use a fixed table layout, make sure the column proportions still work with the longest observation.

## Quick self-check

1. What does `width: 100%` mean for a table inside a wrapper?
2. What can limit a table's width on a large screen?
3. Which selector matches the second cell in every row?
4. How does automatic table layout choose column widths?
5. What should be declared for fixed table layout to use a predictable overall width?
6. Why should a row be allowed to grow when it contains more text?
7. What can add comfortable space inside table cells?
8. How can a wide table stay reachable on a small screen?

## Summary

- Use percentage widths to let a table fit its containing element.
- Use a wrapper and `max-width` to limit table size on large screens.
- Set consistent widths for cells in the same column.
- Use automatic layout for content-led sizing and fixed layout for predictable proportions.
- Use cell padding to add room without forcing rows to crop their content.
- Let rows grow when text needs more space.
- Put genuinely wide tables in a horizontal scroll wrapper on narrow screens.

| [Previous: Give HTML Tables Clear Borders](030-give-html-tables-clear-borders.md) | [Next: Label Table Data with Clear Headers](032-label-table-data-with-clear-headers.md) |
| --- | ---: |

## References

- [CSS table layout](https://developer.mozilla.org/en-US/docs/Web/CSS/table-layout)
