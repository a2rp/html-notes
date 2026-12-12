| [Previous: Style Tables for Clear and Easy Reading](035-style-tables-for-clear-and-easy-reading.md) | [Next: Group Related Information into Clear HTML Lists](037-group-related-information-into-clear-html-lists.md) |
| --- | ---: |

# 036 - Organize Table Columns with colgroup and col

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 035

**Core idea:** Use `<colgroup>` and `<col>` to describe and style table columns as groups. They make it easier to give related columns shared widths or background colors, while the table's header and data cells continue to hold all of its content.

## What you will learn

- Place `<colgroup>` and `<col>` in the correct part of a table.
- Use one `<col>` for each column you want to style separately.
- Use `span` to cover several consecutive columns.
- Group columns with more than one `<colgroup>`.
- Apply column widths and background colors with CSS.
- Recognize which styles belong on table cells instead.
- Keep a table understandable when column styling is removed.

## Start with a table grid

Imagine a small table that tracks supplies. It has three columns: supply, quantity, and storage area.

~~~html
<table>
    <caption>Workshop supplies</caption>
    <thead>
        <tr>
            <th scope="col">Supply</th>
            <th scope="col">Quantity</th>
            <th scope="col">Storage area</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Cotton cord</th>
            <td>18 rolls</td>
            <td>Cabinet A</td>
        </tr>
        <tr>
            <th scope="row">Clay blocks</th>
            <td>32 blocks</td>
            <td>Wall shelf</td>
        </tr>
    </tbody>
</table>
~~~

Each row has three cells, so the table has three columns. The cells contain the labels and values. A column group does not create extra cells or change the number of columns.

## Where column groups go

Place `<colgroup>` after the optional `<caption>` and before the table's row groups, such as `<thead>`, `<tbody>`, or `<tfoot>`:

~~~html
<table>
    <caption>Workshop supplies</caption>
    <colgroup>
        <col>
        <col>
        <col>
    </colgroup>
    <thead>
        <!-- Column headings go here. -->
    </thead>
    <tbody>
        <!-- Data rows go here. -->
    </tbody>
</table>
~~~

The first `<col>` lines up with the first table column, the second with the second column, and the third with the third. A `<col>` is a void element, so it has no closing tag and contains no text or other elements.

The order matters. Do not put a `<colgroup>` inside `<thead>`, `<tbody>`, a `<tr>`, or between data cells. It belongs directly inside `<table>`.

## Give each column a class

Add a class to each `<col>` when you want to style columns individually. The class name describes the column's purpose:

~~~html
<table class="supply-table">
    <caption>Workshop supplies</caption>
    <colgroup>
        <col class="supply-column">
        <col class="quantity-column">
        <col class="storage-column">
    </colgroup>
    <thead>
        <tr>
            <th scope="col">Supply</th>
            <th scope="col">Quantity</th>
            <th scope="col">Storage area</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Cotton cord</th>
            <td>18 rolls</td>
            <td>Cabinet A</td>
        </tr>
        <tr>
            <th scope="row">Clay blocks</th>
            <td>32 blocks</td>
            <td>Wall shelf</td>
        </tr>
    </tbody>
</table>
~~~

CSS can use those classes to set widths or column backgrounds:

~~~css
.supply-table {
    width: 100%;
    border-collapse: collapse;
}

.supply-column {
    width: 45%;
}

.quantity-column {
    width: 20%;
    background-color: #edf3e8;
}

.storage-column {
    width: 35%;
}
~~~

The widths add up to 100 percent in this example. A width on a column is a sizing suggestion. Long content or the table's layout can still make a column wider than expected, so check the finished table with real values.

## Use span on a col

Sometimes several neighboring columns share the same style. Put `span` on a `<col>` to make that one element cover multiple consecutive columns:

~~~html
<table class="weekly-table">
    <caption>Weekly garden checks</caption>
    <colgroup>
        <col class="task-column">
        <col class="day-column" span="3">
    </colgroup>
    <thead>
        <tr>
            <th scope="col">Task</th>
            <th scope="col">Monday</th>
            <th scope="col">Wednesday</th>
            <th scope="col">Friday</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Water seedlings</th>
            <td>Done</td>
            <td>Due</td>
            <td>Due</td>
        </tr>
    </tbody>
</table>
~~~

Here, the first `<col>` covers the task column. The second `<col>` has `span="3"`, so it covers the three day columns. Its class can be used for a shared background or width:

~~~css
.weekly-table .day-column {
    background-color: #f1f5ed;
}
~~~

The `span` value is a count of columns. It is not a percentage, a CSS length, or a row count.

## Group columns with colgroup

Use multiple `<colgroup>` elements when columns belong to larger groups. For example, the first column can identify a reading, while the next two columns can hold measurements:

~~~html
<table class="weather-table">
    <caption>Creekside weather readings</caption>
    <colgroup class="reading-group">
        <col>
    </colgroup>
    <colgroup class="measurement-group">
        <col>
        <col>
    </colgroup>
    <thead>
        <tr>
            <th scope="col">Reading</th>
            <th scope="col">Morning</th>
            <th scope="col">Afternoon</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Temperature</th>
            <td>16 °C</td>
            <td>21 °C</td>
        </tr>
        <tr>
            <th scope="row">Rainfall</th>
            <td>2 mm</td>
            <td>0 mm</td>
        </tr>
    </tbody>
</table>
~~~

The first group contains one column. The second group contains two. A group can contain one or more `<col>` elements, and the groups together must match the table's columns from left to right.

You can style a group as a whole. A background color on a group can cover all of its columns:

~~~css
.weather-table .measurement-group {
    background-color: #eef4f7;
}
~~~

Use a class on each `<col>` when columns inside the group need separate widths or styles. Use a class on `<colgroup>` when the same style should apply across the group.

## Use span on colgroup

If a set of adjacent columns all shares one style, a `<colgroup>` can use `span` without child `<col>` elements:

~~~html
<table class="classroom-table">
    <caption>Classroom equipment check</caption>
    <colgroup class="item-group" span="1"></colgroup>
    <colgroup class="condition-group" span="2"></colgroup>
    <thead>
        <tr>
            <th scope="col">Item</th>
            <th scope="col">Morning condition</th>
            <th scope="col">Afternoon condition</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Drawing boards</th>
            <td>Ready</td>
            <td>Ready</td>
        </tr>
    </tbody>
</table>
~~~

The first group covers one column. The second group covers two. When a `<colgroup>` has a `span` attribute, it must not also contain `<col>` elements. Choose one of these patterns:

- Put one or more `<col>` elements inside `<colgroup>` to describe columns one by one.
- Put `span` on an empty `<colgroup>` to describe a run of columns.

Do not use both patterns on the same `<colgroup>`. This does not work as intended:

~~~html
<colgroup span="2">
    <col class="morning-column">
    <col class="afternoon-column">
</colgroup>
~~~

For separate styles, remove `span` and keep the two `<col>` children. For one shared style, keep `span="2"` and remove the children.

## Keep the groups aligned with the cells

Column definitions follow the visual column order from left to right. The total number of columns described by the `<col>` elements and their `span` values should match the number of columns in the table.

In this example, one column is followed by a group of two, for three columns total:

~~~html
<colgroup>
    <col class="name-column">
    <col class="score-column" span="2">
</colgroup>
~~~

If the table has four columns, add a definition for the fourth column or extend an existing span so it covers the correct number. A mismatch can make it unclear which visual column a style is intended to affect.

Cells with `colspan` can make a table grid more complex. The column definitions still describe the table's underlying columns, not the number of visible cells in each row. Count the complete grid, including positions covered by cells that span across columns.

## Know what to style on a column

Column definitions are useful for properties that apply to a column, such as a suggested `width` or a `background-color`:

~~~css
.classroom-table .condition-group {
    background-color: #f3f6ed;
}

.classroom-table .condition-group {
    width: 14rem;
}
~~~

Column elements do not behave like cells. To set text alignment, padding, borders, or font styles, select the actual `<th>` and `<td>` cells:

~~~css
.classroom-table th,
.classroom-table td {
    padding: 0.7rem;
    text-align: left;
}

.classroom-table td:nth-child(2),
.classroom-table td:nth-child(3) {
    text-align: center;
}
~~~

The column group describes which columns should share a column-level style. The cells remain the right place for styling how their text is displayed.

## Understand column background layers

A background on a column is painted behind backgrounds on rows and cells. If an opaque background is added to a cell or its row, it can cover the column's background color.

This cell background can cover the green column background:

~~~css
.supply-table .quantity-column {
    background-color: #edf3e8;
}

.supply-table tbody tr {
    background-color: white;
}
~~~

To see the column color, remove the row background or let the relevant cells stay transparent. You can also use a subtle transparent color on a cell if you want part of the column shade to show through. Check the table in a browser, because layered row, cell, and column backgrounds can interact.

Do not use a background color as the only way to explain a value. Keep meaningful labels and statuses in the table cells.

## A complete example

The following table groups four columns into two sections: item details and stock counts. Each column has an appropriate width, and the two stock columns share a light background.

~~~html
<style>
    .supply-ledger {
        width: 100%;
        border-collapse: collapse;
    }

    .supply-ledger .details-group {
        background-color: #f4f1e9;
    }

    .supply-ledger .stock-group {
        background-color: #eaf2ec;
    }

    .supply-ledger th,
    .supply-ledger td {
        border-bottom: 1px solid #c9d0c9;
        padding: 0.75rem;
        text-align: left;
    }

    .supply-ledger thead th {
        border-bottom: 2px solid #69796d;
    }

    .supply-ledger .count-cell {
        text-align: right;
    }
</style>

<table class="supply-ledger">
    <caption>Riverside Workshop Stock</caption>
    <colgroup class="details-group">
        <col class="item-column">
        <col class="location-column">
    </colgroup>
    <colgroup class="stock-group">
        <col class="available-column">
        <col class="reserved-column">
    </colgroup>
    <thead>
        <tr>
            <th scope="col">Item</th>
            <th scope="col">Location</th>
            <th scope="col">Available</th>
            <th scope="col">Reserved</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Garden twine</th>
            <td>Tool cabinet</td>
            <td class="count-cell">24 spools</td>
            <td class="count-cell">6 spools</td>
        </tr>
        <tr>
            <th scope="row">Seed trays</th>
            <td>Greenhouse rack</td>
            <td class="count-cell">17 trays</td>
            <td class="count-cell">4 trays</td>
        </tr>
        <tr>
            <th scope="row">Hand trowels</th>
            <td>Entry shelf</td>
            <td class="count-cell">12 tools</td>
            <td class="count-cell">3 tools</td>
        </tr>
    </tbody>
</table>
~~~

The column groups do not replace the table headings. A reader can still understand each value from the visible heading at the top of its column.

## Common mistakes

| Mistake | Why it causes trouble | Better approach |
| --- | --- | --- |
| Put `<colgroup>` inside `<thead>` | The element is in the wrong part of the table. | Place it after `<caption>` and before the row groups. |
| Add text inside `<col>` | A column element does not contain table content. | Put all labels and values in `<th>` or `<td>`. |
| Give a `<colgroup>` both `span` and child `<col>` elements | The two ways of describing the group's columns are mixed. | Choose child columns or an empty group with `span`. |
| Define fewer columns than the table has | Later columns have no matching definition. | Count the full table grid and adjust the definitions. |
| Expect padding on `<col>` to move cell text | Padding belongs on cells. | Set padding on the relevant `<th>` and `<td>` elements. |
| Expect a column background to show through an opaque cell | Cell backgrounds are painted in front of column backgrounds. | Remove the covering background or use transparency. |
| Use color to carry a status by itself | Some readers may not distinguish the color. | Include a visible word or symbol with the status. |

## Exercises

### Exercise 1 - Add a column group

Add a `<colgroup>` with three `<col>` elements to a table that has the columns Name, Role, and Shift. Place it in the correct position.

### Exercise 2 - Find the right order

Where should `<colgroup>` go in this sequence: `<caption>`, `<thead>`, `<tbody>`, `<colgroup>`?

### Exercise 3 - Name the columns

Add the classes `name-column`, `role-column`, and `shift-column` to three `<col>` elements in the correct left-to-right order.

### Exercise 4 - Set a suggested width

Write a CSS rule that gives `.shift-column` a width of `12rem`.

### Exercise 5 - Shade one column

Add a light background color to `.role-column`.

### Exercise 6 - Cover two columns with one col

A table starts with one label column followed by Monday, Tuesday, Wednesday, and Thursday. Write a `<colgroup>` that uses one `<col>` for the label and a second `<col>` with `span` for the four days.

### Exercise 7 - Describe a group with span

Write an empty `<colgroup>` that covers three consecutive columns and has the class `measurement-group`.

### Exercise 8 - Spot the invalid pattern

What should be changed here?

~~~html
<colgroup span="2">
    <col class="first-column">
    <col class="second-column">
</colgroup>
~~~

### Exercise 9 - Count the grid

A table has five columns. Its first `<col>` covers one column and its second `<col>` has `span="3"`. How many columns are still undescribed?

### Exercise 10 - Style the cell text

Which elements should receive `text-align: center` if the values in the `quantity-column` need centered text: the `<col>`, or the `<th>` and `<td>` cells?

### Exercise 11 - Fix the padding rule

Move this padding rule to the correct elements:

~~~css
.schedule-table .time-column {
    padding: 0.5rem;
}
~~~

### Exercise 12 - Explain a hidden background

A column's light green color is not visible after a white background is added to every body row. Why can this happen?

### Exercise 13 - Choose a grouping pattern

Three adjacent score columns all need the same background. Would you use a `<colgroup>` containing three `<col>` elements, or an empty `<colgroup span="3">`? Explain one reason for your choice.

### Exercise 14 - Align multiple groups

A table has six columns. Write two adjacent groups: the first covers two item-detail columns, and the second covers four score columns. Give them the classes `item-group` and `score-group`.

### Exercise 15 - Keep the table understandable

A table uses a blue column background to mean that a shipment is delayed. Name one way to make the status understandable without relying on that color.

## Coding challenge - Create the Lantern Bay Equipment Ledger

Build a clear stock table for the fictional **Lantern Bay Makerspace**. Organize its columns into equipment details and stock counts.

Include:

- A page heading and a brief introduction.
- A table with a descriptive caption.
- Four columns: equipment, storage area, available, and reserved.
- Visible column headings and at least six original equipment rows.
- Row headings for the equipment names.
- Two `<colgroup>` elements, one for the equipment details and one for the stock counts.
- A class on each `<col>` so you can adjust the column widths.
- A background color that distinguishes the stock columns.
- Cell padding, readable alignment, and row dividers applied to the actual table cells.
- Text labels and values that remain understandable if all color styling is removed.

Check that the column definitions line up with all four table columns. Try a long storage-area name and a narrow screen, then adjust the suggested widths if the content becomes hard to read.

## Quick self-check

1. Where does `<colgroup>` belong inside a table?
2. Does `<col>` contain the visible label or value for a column?
3. What does `span="3"` on a `<col>` describe?
4. Can a `<colgroup>` with `span` also contain child `<col>` elements?
5. Which cell elements should receive padding and text alignment?
6. Why might a row background cover a column background?
7. What should you count to keep column definitions aligned with the table?
8. Why should table meaning remain clear without color?

## Summary

- Put `<colgroup>` after `<caption>` and before the table's row groups.
- Use `<col>` elements to define columns individually or with `span` to cover consecutive columns.
- Use an empty `<colgroup span="...">` when a run of columns shares one group style.
- Keep the number and order of column definitions aligned with the table grid.
- Use column rules for suitable column styles, such as widths and backgrounds.
- Apply padding, text alignment, borders, and font styles to the `<th>` and `<td>` cells.
- Keep labels and values clear without color or other visual styling.

| [Previous: Style Tables for Clear and Easy Reading](035-style-tables-for-clear-and-easy-reading.md) | [Next: Group Related Information into Clear HTML Lists](037-group-related-information-into-clear-html-lists.md) |
| --- | ---: |

## References

- [colgroup element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/colgroup)
