| [Previous: Add Space Inside and Between Table Cells](033-add-space-inside-and-between-table-cells.md) | [Next: Style Tables for Clear and Easy Reading](035-style-tables-for-clear-and-easy-reading.md) |
| --- | ---: |

# 034 - Span Related Table Cells with Care

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 033

**Core idea:** Use `colspan` when a cell belongs across multiple columns and `rowspan` when it belongs across multiple rows. Count the table grid so every value stays under the heading it belongs to.

## What you will learn

- Use `colspan` to make a cell cover more than one column.
- Use `rowspan` to make a cell cover more than one row.
- Understand why a spanning cell replaces empty slots in later rows.
- Build grouped headings and summary rows.
- Check a table's grid after adding spans.
- Avoid spans that make a table's information harder to follow.

## How a table grid works

A table is organized into rows and columns. In a simple table, each row has one cell for every column. A spanning cell takes up more than one position in that grid:

- `colspan` says how many columns the cell covers.
- `rowspan` says how many rows the cell covers.

The attributes go on a `<th>` or `<td>` element. Their values are whole-number counts:

~~~html
<th colspan="2">Contact details</th>
<td rowspan="3">Available all day</td>
~~~

`colspan="2"` uses two adjacent columns. `rowspan="3"` uses the same column position across three rows.

## Span a heading across columns

A group heading can cover several related columns. This example groups email and phone under one heading:

~~~html
<table>
    <caption>Workshop Contacts</caption>
    <colgroup></colgroup>
    <colgroup span="2"></colgroup>
    <colgroup></colgroup>
    <thead>
        <tr>
            <th scope="col" rowspan="2">Workshop</th>
            <th scope="colgroup" colspan="2">Contact details</th>
            <th scope="col" rowspan="2">Room</th>
        </tr>
        <tr>
            <th scope="col">Email</th>
            <th scope="col">Phone</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Pressed Leaf Prints</th>
            <td>leaves@example.test</td>
            <td>555-0142</td>
            <td>North Hall</td>
        </tr>
        <tr>
            <th scope="row">Clay Garden Pots</th>
            <td>clay@example.test</td>
            <td>555-0187</td>
            <td>Studio 2</td>
        </tr>
    </tbody>
</table>
~~~

The first header row describes four columns. `Contact details` covers the email and phone columns. The next row names those two columns individually. The `colgroup` elements describe the matching groups of columns.

`rowspan="2"` makes `Workshop` and `Room` cover both header rows. The second header row only needs cells for the columns that were not already occupied by those spanning headings.

## Span a data cell across columns

Spanning is also useful for a note or total that belongs across several columns. In this order table, the final label covers the first two columns:

~~~html
<table>
    <caption>Creekside Supply Order</caption>
    <thead>
        <tr>
            <th scope="col">Supply</th>
            <th scope="col">Quantity</th>
            <th scope="col">Cost</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Seed trays</th>
            <td>4</td>
            <td>$12</td>
        </tr>
        <tr>
            <th scope="row">Hand trowels</th>
            <td>2</td>
            <td>$10</td>
        </tr>
    </tbody>
    <tfoot>
        <tr>
            <th scope="row" colspan="2">Order total</th>
            <td>$22</td>
        </tr>
    </tfoot>
</table>
~~~

The total row still occupies three columns. Its first cell uses two of them, and the cost cell uses the last one. Do not add an extra empty cell for a column already covered by a span.

## Span a cell across rows

Use `rowspan` when the same label or value applies to multiple neighboring rows:

~~~html
<table>
    <caption>Canopy Crew Assignments</caption>
    <thead>
        <tr>
            <th scope="col">Crew</th>
            <th scope="col">Member</th>
            <th scope="col">Role</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="rowgroup" rowspan="2">Canopy crew</th>
            <td>Mira</td>
            <td>Trail guide</td>
        </tr>
        <tr>
            <td>Dev</td>
            <td>First aid lead</td>
        </tr>
        <tr>
            <th scope="rowgroup" rowspan="2">River crew</th>
            <td>Jo</td>
            <td>Water monitor</td>
        </tr>
        <tr>
            <td>Sam</td>
            <td>Equipment lead</td>
        </tr>
    </tbody>
</table>
~~~

Each crew name appears once and covers its two member rows. The next row begins with the member and role because the first column is already occupied by the spanning crew cell.

`scope="rowgroup"` indicates that the heading applies to a group of rows. Here the rows are inside one `<tbody>` group. For a table with just one row label, use `scope="row"` instead.

## Combine column and row spans

You can use both attributes in the same table, but each cell should have one clear job. This event schedule uses a row span for a shared date and a column span for a break across the schedule:

~~~html
<table>
    <caption>Harbor Skills Day</caption>
    <thead>
        <tr>
            <th scope="col">Date</th>
            <th scope="col">Time</th>
            <th scope="col">Session</th>
            <th scope="col">Location</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="rowgroup" rowspan="3">June 14</th>
            <th scope="row">09:00</th>
            <td>Map reading</td>
            <td>East lawn</td>
        </tr>
        <tr>
            <th scope="row">10:30</th>
            <td colspan="2">Refreshment break</td>
        </tr>
        <tr>
            <th scope="row">11:00</th>
            <td>Plant identification</td>
            <td>Glasshouse</td>
        </tr>
    </tbody>
</table>
~~~

The break cell uses the Session and Location columns, so that row has one fewer cell in its markup. The date cell takes the first column for all three rows, so later rows do not repeat it.

Use a combined example only when the data really shares those values. A table with fewer, simpler spans is easier for people to scan and easier to update.

## Count the occupied columns

Spans change the number of cells you write in a row, but they do not change the number of grid positions that the row uses. For each row, count the positions covered by each cell:

| Cell markup | Grid positions used |
| --- | ---: |
| `<td>Value</td>` | 1 column in 1 row. |
| `<td colspan="2">Value</td>` | 2 columns in 1 row. |
| `<td rowspan="2">Value</td>` | 1 column in 2 rows. |
| `<td colspan="2" rowspan="2">Value</td>` | 2 columns in each of 2 rows. |

This row has three grid positions even though it contains only two cells:

~~~html
<tr>
    <th scope="row" colspan="2">Subtotal</th>
    <td>$48</td>
</tr>
~~~

The first cell covers columns one and two. The second cell occupies column three. Adding another empty cell would create an extra grid position and misalign the row.

## Check the table after adding a span

Before writing the next row, check what positions are already occupied:

1. Start at the first column of the row.
2. Place the next cell in the first unoccupied position.
3. Count the columns or rows covered by its span.
4. Continue in the next available position.
5. Check that each row fits the same table grid.

If a cell spans two rows, the next row begins after that occupied position. Do not add an empty cell to represent the position taken by the span.

Here is a small grid sketch. The merged date cell occupies the first column in both rows:

| Date | Event | Place |
| --- | --- | --- |
| June 14, spanning rows 1 and 2 | Map reading | East lawn |
| already occupied by June 14 | Plant walk | North path |

The phrase `already occupied` describes a visual grid position. It is not extra HTML cell content.

## Style spans without changing their meaning

CSS can style cells with or without spans. For example, a total row can stand out with a top border and a little padding:

~~~css
.order-table tfoot th,
.order-table tfoot td {
    border-top: 2px solid #586a60;
    padding: 0.75rem;
}
~~~

The `colspan` and `rowspan` attributes change the table structure. CSS changes only how that structure looks. Do not use empty cells or spans to position unrelated page content.

## Common span mistakes

| Problem | Why it happens | What to check |
| --- | --- | --- |
| Cells shift under the wrong headings | A row covers too many or too few grid positions. | Add the span values when counting the row. |
| A later row has a blank cell after a row span | An empty cell was added where the spanning cell already exists. | Start the next row at the first open column. |
| A total row has one cell too many | A cell spans columns and an extra cell was still added. | Count the positions covered by each cell. |
| A group heading does not match the columns below | Its `colspan` value does not match the group size. | Set the span to the exact number of columns. |
| A merged cell is hard to understand | It combines values that do not share a relationship. | Simplify the table or repeat the value in each row. |
| A span crosses an unrelated section | The markup groups different information together. | Keep spans within a meaningful header or data group. |

## Exercises

### Exercise 1 - Span two columns

Write a table header cell labeled `Contact` that covers two columns.

### Exercise 2 - Span three columns

Create a data cell labeled `Closed for maintenance` that covers three columns.

### Exercise 3 - Span two rows

Write a row header for `Telephone` that covers two adjacent rows.

### Exercise 4 - Count a colspan row

A row contains a heading with `colspan="3"` followed by one data cell. How many columns does the row occupy?

### Exercise 5 - Find an extra cell

A row has four columns. Its first cell uses `colspan="2"`, followed by three ordinary data cells. How many positions does the row occupy? Remove or change the extra cell so the count is correct.

### Exercise 6 - Build a two-level header

Create a header called `Contact details` that spans the `Email` and `Phone` columns. Use a second header row for those two labels.

### Exercise 7 - Keep a row aligned

A table has a first-column cell that spans two rows. How many cells should the next row include if the table has three columns total?

### Exercise 8 - Add a spanning total label

Write a three-column total row where `Grand total` spans the first two columns and `$64` fills the last column.

### Exercise 9 - Group two rows

Write two body rows for the same crew. Add the crew name once with `rowspan="2"` and keep the remaining cells aligned.

### Exercise 10 - Choose a scope

Which `scope` value fits a heading that labels one row? Which value can label a heading that applies to a full group of rows?

### Exercise 11 - Fix the row span

The first cell in row one has `rowspan="2"`. Row two still begins with an empty `<td>`. Explain what is wrong and how to fix the markup.

### Exercise 12 - Match a group width

A group heading covers four detail columns. What value should its `colspan` use?

### Exercise 13 - Repair a total row

This table has three columns. Fix the total row so it uses all three grid positions without adding an extra cell:

~~~html
<tr>
    <th scope="row" colspan="2">Total</th>
    <td>$30</td>
    <td>Paid</td>
</tr>
~~~

### Exercise 14 - Plan the grid

Sketch a four-column table where the first heading spans two rows and the second and third headings share a grouped label. Mark how many grid positions each row occupies.

### Exercise 15 - Decide whether to span

A schedule repeats the same room value in three rows. Should you span one room cell across all three rows or repeat the room in each row? Explain which choice makes the information easier to follow.

## Coding challenge - Build the Lantern Pier Program

Create a one-day program for the fictional **Lantern Pier Learning Festival**. Visitors should be able to see which sessions are happening, when they start, and where to go.

Include:

- A page heading and a short introduction.
- A table with a descriptive caption.
- A header row with time, session, and location columns.
- At least five original schedule entries.
- One meaningful grouped heading that uses `colspan`.
- One meaningful repeated value that uses `rowspan`.
- A summary or break row if it fits the program.
- Correct row and column header cells.
- Matching grid positions in every table row.
- Styling that makes spanning cells easy to distinguish.

Draw the table grid before writing the final rows. For every row, count occupied positions instead of counting only the HTML elements.

## Quick self-check

1. What does `colspan` count?
2. What does `rowspan` count?
3. Which elements can use these attributes?
4. If a cell covers two columns, should you add another cell for the second position?
5. Why might the next row contain fewer cells after a `rowspan`?
6. What should a group heading's `colspan` match?
7. How can you check that a table remains aligned after adding spans?
8. When should you avoid merging cells?

## Summary

- Use `colspan` to make a table cell cover multiple columns.
- Use `rowspan` to make a table cell cover multiple rows.
- A spanning cell occupies grid positions that later cells cannot use.
- Count occupied positions, not just the number of cell elements.
- Make group headings match the columns beneath them.
- Use spans only when the data shares a clear relationship.
- Keep simple tables simple when merging cells would make them harder to read.

| [Previous: Add Space Inside and Between Table Cells](033-add-space-inside-and-between-table-cells.md) | [Next: Style Tables for Clear and Easy Reading](035-style-tables-for-clear-and-easy-reading.md) |
| --- | ---: |

## References

- [Table cells and spans](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/td)
