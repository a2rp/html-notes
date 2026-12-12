| [Previous: Write Clear Titles for Web Pages](028-write-clear-titles-for-web-pages.md) | [Next: Give HTML Tables Clear Borders](030-give-html-tables-clear-borders.md) |
| --- | ---: |

# 029 - Organize Information in HTML Tables

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 028

**Core idea:** Use an HTML table to present related information in rows and columns. Build it with a `<table>`, rows with `<tr>`, header cells with `<th>`, and data cells with `<td>`.

## What you will learn

- Recognize rows, columns, header cells, and data cells.
- Build a simple table with matching rows and columns.
- Use `<caption>` to describe a table.
- Group header, body, and summary rows with table section elements.
- Use row and column headers to explain cell values.
- Know when a data table is useful and when it is the wrong tool.
- Add simple CSS so a table is easier to read.

## When to use a table

A table is useful when information belongs in related rows and columns. Examples include a class schedule, a menu with prices, a list of event times, or a small comparison of options.

Use headings, paragraphs, and lists for ordinary page layout and reading order. Do not use a table just to position a logo, sidebar, or page footer. A data table should describe information that has a real row and column relationship.

## The basic table elements

An HTML table is built from a few elements:

| Element | Purpose |
| --- | --- |
| `<table>` | Contains the complete table. |
| `<tr>` | Creates a table row. |
| `<th>` | Creates a header cell that describes a row or column. |
| `<td>` | Creates a regular data cell. |

Here is a small table about three garden paths:

~~~html
<table>
    <tr>
        <th>Path</th>
        <th>Length</th>
        <th>Surface</th>
    </tr>
    <tr>
        <td>Fern Loop</td>
        <td>1.2 km</td>
        <td>Wood chips</td>
    </tr>
    <tr>
        <td>Creek Walk</td>
        <td>800 m</td>
        <td>Stone</td>
    </tr>
</table>
~~~

The first row contains column headings. Each following row describes one path. The values in each row line up beneath the heading they belong to.

## Build rows and cells

Every row starts with `<tr>` and ends with `</tr>`. Put a header cell or data cell inside it:

~~~html
<tr>
    <td>Creek Walk</td>
    <td>800 m</td>
    <td>Stone</td>
</tr>
~~~

This row has three cells, so it belongs in a table with three columns. In a simple table without combined cells, give each row the same number of cells. Later chapters cover ways to make cells span across rows or columns.

Cells can contain text and other useful HTML, such as a link:

~~~html
<td><a href="walks/creek-walk.html">View Creek Walk details</a></td>
~~~

Keep the content related to the table's topic. A cell can contain longer content, but a clear table is easier to understand when each cell has a focused value.

## Use header cells

Use `<th>` for a cell that names or describes other cells. Use `<td>` for the data itself:

~~~html
<tr>
    <th scope="col">Activity</th>
    <th scope="col">Start time</th>
    <th scope="col">Meeting place</th>
</tr>
~~~

The `scope="col"` value identifies each header as a column header. Screen readers can use header relationships to help explain table data.

A row can also begin with a header cell that identifies the row:

~~~html
<tr>
    <th scope="row">Creek Walk</th>
    <td>800 m</td>
    <td>Stone</td>
</tr>
~~~

Here, `Creek Walk` names the row. The cells after it provide details about that path.

## Add a table caption

A `<caption>` gives the table a short name or description. Put it immediately after the opening `<table>` tag:

~~~html
<table>
    <caption>Weekly Garden Walks</caption>
    <tr>
        <th scope="col">Day</th>
        <th scope="col">Walk</th>
    </tr>
    <tr>
        <td>Tuesday</td>
        <td>Fern Loop</td>
    </tr>
</table>
~~~

A caption helps everyone understand what the table is about. It is different from a column heading. The caption names the complete table, while headings name individual rows or columns.

## Group table sections

HTML provides elements for grouping different parts of a table:

| Element | Typical contents |
| --- | --- |
| `<thead>` | The row or rows with column headings. |
| `<tbody>` | The main rows of data. |
| `<tfoot>` | A summary or total row. |

Here is a table with a header, data rows, and a total:

~~~html
<table>
    <caption>Garden Shop Order</caption>
    <thead>
        <tr>
            <th scope="col">Item</th>
            <th scope="col">Quantity</th>
            <th scope="col">Price</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Seed packet</th>
            <td>2</td>
            <td>$4</td>
        </tr>
        <tr>
            <th scope="row">Clay pot</th>
            <td>1</td>
            <td>$8</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <th scope="row" colspan="2">Total</th>
            <td>$12</td>
        </tr>
    </tfoot>
</table>
~~~

The footer row uses `colspan="2"` so its `Total` cell takes the space of two columns. Cell spanning is useful, but it changes the number of cells in a row. For now, notice how it works here. A later chapter will focus on `colspan` and `rowspan`.

The browser can also render a table without section elements. Adding `<thead>`, `<tbody>`, and `<tfoot>` makes the parts clearer to people reading the source and helps identify the table structure.

## Style a table with CSS

Browsers usually show table text without visible borders. Add CSS to separate cells and make the content easier to scan:

~~~html
<style>
    table {
        width: 100%;
        border-collapse: collapse;
    }

    th,
    td {
        border: 1px solid #7b858c;
        padding: 0.6rem;
        text-align: left;
    }

    caption {
        margin-bottom: 0.5rem;
        font-weight: bold;
        text-align: left;
    }
</style>
~~~

`border-collapse: collapse` lets adjacent borders appear as one line. Padding adds space inside cells. These styles are a basic starting point. Later table chapters can explore borders, dimensions, spacing, and other table design choices in more detail.

## Read a table row by row

When writing a table, make sure each value belongs beneath a clear heading. For example, a schedule can place the activity name in the first column, then show its time and location in the next columns:

~~~html
<table>
    <caption>Saturday Workshop Schedule</caption>
    <thead>
        <tr>
            <th scope="col">Workshop</th>
            <th scope="col">Time</th>
            <th scope="col">Room</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Sketching Leaves</th>
            <td>10:00</td>
            <td>Studio A</td>
        </tr>
        <tr>
            <th scope="row">Build a Bird Feeder</th>
            <td>13:30</td>
            <td>Workshop Shed</td>
        </tr>
    </tbody>
</table>
~~~

Each row represents one workshop. Reading across the row reveals its time and room. If a table is hard to understand when read by rows, reconsider its headings and organization.

## Keep tables usable on narrow screens

Tables with many columns may be wider than a phone screen. One basic option is to allow the table area to scroll horizontally:

~~~html
<style>
    .table-scroll {
        max-width: 100%;
        overflow-x: auto;
    }

    table {
        min-width: 34rem;
    }
</style>

<div class="table-scroll">
    <table>
        <!-- Table rows go here. -->
    </table>
</div>
~~~

For small tables, reducing unnecessary columns and keeping labels short may be enough. Always check the real page at a narrow width so information remains available.

## Common table mistakes

| Problem | Why it happens | What to check |
| --- | --- | --- |
| Cells appear in unexpected columns | A row has a different number of cells. | Count its header and data cells. |
| Data is difficult to interpret | A column has no meaningful heading. | Add a `<th>` that describes the column. |
| The table has no clear name | It lacks a caption or nearby heading. | Add a useful `<caption>` or an explanatory heading. |
| A data cell looks like a heading | `<td>` was used where `<th>` belongs. | Use a header cell for row or column labels. |
| A page layout is difficult to change | A table is being used to position page sections. | Use normal HTML structure and CSS layout instead. |
| The table overflows on a phone | It has more columns than the screen can show. | Simplify the table or provide a scrollable wrapper. |

## Exercises

### Exercise 1 - Create a table

Write a table with one row containing three data cells: `Fern Loop`, `1.2 km`, and `Wood chips`.

### Exercise 2 - Add a heading row

Add a header row to Exercise 1 with the column names `Path`, `Length`, and `Surface`.

### Exercise 3 - Count the cells

How many cells are in a table with four columns and three body rows, if it also has one header row?

### Exercise 4 - Fix the uneven row

The first row has three cells, but the next row has only two. Add a suitable missing cell so the row has data for `Activity`, `Time`, and `Room`.

### Exercise 5 - Choose `th` or `td`

Choose the correct element for each item: a column heading, a product name that labels a row, and a price value.

### Exercise 6 - Add a caption

Add a caption called `Sunday Market Opening Times` to a table.

### Exercise 7 - Mark column headers

Write a table header row for `Book`, `Author`, and `Year`. Mark each as a column header with `scope`.

### Exercise 8 - Mark a row header

Write a row for `Creek Walk`, with length `800 m` and surface `Stone`. Make the path name a row header.

### Exercise 9 - Group the table parts

Place one header row inside `<thead>` and two data rows inside `<tbody>`.

### Exercise 10 - Add a summary row

Add a `<tfoot>` row to a two-column table. Show `Total hours` in the first cell and `6` in the second cell.

### Exercise 11 - Improve a table name

Replace the caption `Data` with a more useful caption for a table listing three garden workshops and their start times.

### Exercise 12 - Choose a table or a list

Should a table or an unordered list show three unrelated favorite books? Explain your choice. What if each book needs a title, author, and publication year?

### Exercise 13 - Add simple borders

Write a CSS rule that gives `th` and `td` a one-pixel solid gray border and `0.5rem` of padding.

### Exercise 14 - Make a wide table usable

Name one basic way to keep a table with many columns usable on a narrow screen.

### Exercise 15 - Repair the table

Identify and correct at least three problems in this example:

~~~html
<table>
    <tr>
        <td>Day</td>
        <td>Activity</td>
    </tr>
    <tr>
        <th>Monday</th>
        <td>Garden walk</td>
        <td>10:00</td>
    </tr>
</table>
~~~

## Coding challenge - Build the Mosslight Workshop Schedule

Create a schedule for the fictional **Mosslight Nature Center**. Visitors should be able to scan the table and find each workshop's day, time, and meeting place.

Include:

- A page heading and a short introduction.
- A table with a descriptive caption.
- Column headings for day, workshop, start time, and meeting place.
- At least five original workshop rows.
- Row headers for the day or workshop name where they help identify the row.
- A `<thead>` and a `<tbody>`.
- Simple CSS borders, padding, and alignment that make the table readable.
- A narrow-screen check so all table information remains reachable.
- No table used as a page layout tool.

Use clear labels and keep each value under the heading it belongs to. Read each row from left to right to make sure visitors can match an activity with its time and location.

## Quick self-check

1. What does `<table>` contain?
2. What does `<tr>` create?
3. How is `<th>` different from `<td>`?
4. What does a `<caption>` describe?
5. What is the purpose of `scope="col"`?
6. What is the purpose of `scope="row"`?
7. What kind of content belongs inside `<tbody>`?
8. When might a `<tfoot>` be useful?
9. Why should tables not be used for page layout?
10. What can you do if a table is wider than a phone screen?

## Summary

- Use a table for related information arranged in rows and columns.
- Build the table with `<table>`, rows with `<tr>`, headings with `<th>`, and data with `<td>`.
- Use `<caption>` to describe the complete table.
- Use `scope` to make row and column headings clear.
- Group table headings, body rows, and summary rows with `<thead>`, `<tbody>`, and `<tfoot>`.
- Use CSS for table appearance and do not use tables to arrange page layout.
- Check wide tables on narrow screens and make all information reachable.

| [Previous: Write Clear Titles for Web Pages](028-write-clear-titles-for-web-pages.md) | [Next: Give HTML Tables Clear Borders](030-give-html-tables-clear-borders.md) |
| --- | ---: |

## References

- [HTML table element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/table)
