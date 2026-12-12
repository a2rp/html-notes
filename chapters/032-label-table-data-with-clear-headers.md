| [Previous: Set Comfortable Sizes for HTML Tables](031-set-comfortable-sizes-for-html-tables.md) | [Next: Add Space Inside and Between Table Cells](033-add-space-inside-and-between-table-cells.md) |
| --- | ---: |

# 032 - Label Table Data with Clear Headers

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 031

**Core idea:** Use table header cells to explain the data in each column or row. Clear header relationships help every reader understand what a cell means.

## What you will learn

- Tell a header cell apart from a regular data cell.
- Create column headings with `<th>` and `scope="col"`.
- Create row headings with `<th>` and `scope="row"`.
- Use a caption to name the whole table.
- Align header text with CSS.
- Group column headings when a table compares related sets of values.

## Why tables need clear headers

A number such as `18` does not explain itself. It could be a price, a temperature, a distance, or a count. A useful heading tells readers what each value represents:

~~~html
<table>
    <caption>Workshop Places Remaining</caption>
    <thead>
        <tr>
            <th scope="col">Workshop</th>
            <th scope="col">Places</th>
            <th scope="col">Room</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Clay Garden Pots</td>
            <td>18</td>
            <td>Studio 2</td>
        </tr>
        <tr>
            <td>Pressed Leaf Prints</td>
            <td>6</td>
            <td>North Hall</td>
        </tr>
    </tbody>
</table>
~~~

The headings make the values understandable without asking readers to guess what each column means.

## Use `<th>` for a header cell

Use `<th>` when a cell labels other cells. Use `<td>` for an ordinary data value:

| Element | Use it for |
| --- | --- |
| `<th>` | A heading that labels a row or a column. |
| `<td>` | A value that belongs to the table's data. |

Browsers commonly display header cells in bold and centered by default. That appearance is a browser style. The important difference is that `<th>` means the cell is a heading, while `<td>` means the cell contains data.

This table uses column headings:

~~~html
<tr>
    <th scope="col">Trail</th>
    <th scope="col">Distance</th>
    <th scope="col">Surface</th>
</tr>
~~~

Marking the heading with `<td>` may look similar after CSS is added, but it does not communicate that the cell labels a column.

## Identify column headers with `scope="col"`

The `scope` attribute describes which cells a header applies to. Use `scope="col"` for a heading at the top of a column:

~~~html
<table>
    <caption>Community Garden Tasks</caption>
    <thead>
        <tr>
            <th scope="col">Task</th>
            <th scope="col">Volunteer</th>
            <th scope="col">Due date</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Water the seedlings</td>
            <td>Leena</td>
            <td>Tuesday</td>
        </tr>
        <tr>
            <td>Label the herb beds</td>
            <td>Omar</td>
            <td>Friday</td>
        </tr>
    </tbody>
</table>
~~~

Each column heading describes the values below it. A screen reader can announce the heading along with a data cell as a person moves through the table.

## Identify row headers with `scope="row"`

Some tables are easiest to read when each row starts with a label. Use `<th scope="row">` for that label:

~~~html
<table>
    <caption>Daily Greenhouse Checks</caption>
    <thead>
        <tr>
            <th scope="col">Area</th>
            <th scope="col">Moisture</th>
            <th scope="col">Action</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Fern bench</th>
            <td>Low</td>
            <td>Water lightly</td>
        </tr>
        <tr>
            <th scope="row">Cactus shelf</th>
            <td>Good</td>
            <td>No action</td>
        </tr>
    </tbody>
</table>
~~~

`Fern bench` identifies the row. `Moisture` and `Action` identify the other columns. A table can use both column headers and row headers when both relationships are useful.

Use row headers for values that name or identify each row, such as a product, place, date, or category. Do not turn every first cell into a heading if it is just another piece of data.

## Choose the right header direction

Ask what a reader needs to know when reading each cell:

- If a heading describes values below it, it is a column header and can use `scope="col"`.
- If a heading describes values beside it in the same row, it is a row header and can use `scope="row"`.
- If the first row and first column both label the table, use the appropriate row and column headers together.

Here is a small example with a row label and two column headings:

~~~html
<table>
    <caption>Opening Hours</caption>
    <thead>
        <tr>
            <th scope="col">Day</th>
            <th scope="col">Opens</th>
            <th scope="col">Closes</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Saturday</th>
            <td>09:00</td>
            <td>17:00</td>
        </tr>
    </tbody>
</table>
~~~

`Saturday` is a row heading. `Opens` and `Closes` are column headings. All of the times remain connected to the day and the type of time they describe.

## Name the table with `<caption>`

A caption gives the whole table a short, descriptive name. Put it immediately after the opening `<table>` tag:

~~~html
<table>
    <caption>Monthly Rainfall at Pine Hill</caption>
    <thead>
        <tr>
            <th scope="col">Month</th>
            <th scope="col">Rainfall</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">April</th>
            <td>42 mm</td>
        </tr>
        <tr>
            <th scope="row">May</th>
            <td>58 mm</td>
        </tr>
    </tbody>
</table>
~~~

The caption tells readers what the complete table covers. `Month` and `Rainfall` still label the individual columns. A nearby page heading can introduce the table, but the caption stays with the table when it is encountered on its own.

## Align header text with CSS

Header text is often centered by the browser's default style. Use the CSS `text-align` property when left alignment is easier to read:

~~~css
th {
    text-align: left;
}
~~~

You can align a table's row labels and numeric values differently:

~~~css
.hours-table th {
    text-align: left;
}

.hours-table td:nth-child(2) {
    text-align: right;
}
~~~

This example makes header labels easier to scan and lines up values in the second column. Use CSS for visual alignment. Do not add spacing characters to imitate columns.

You can also emphasize a heading row with CSS while keeping the HTML meaning clear:

~~~css
.hours-table thead {
    background-color: #e8f0eb;
}

.hours-table th {
    font-weight: 700;
    text-align: left;
}
~~~

Visual styling can make headings stand out, but color and bold text do not replace the semantic `<th>` element.

## Group related column headers

A table can have a heading that groups several related columns. Use `colspan` on a header cell when it should cover more than one column:

~~~html
<table>
    <caption>Two Garden Stations</caption>
    <colgroup></colgroup>
    <colgroup span="2"></colgroup>
    <colgroup span="2"></colgroup>
    <thead>
        <tr>
            <th scope="col" rowspan="2">Reading time</th>
            <th scope="colgroup" colspan="2">East Station</th>
            <th scope="colgroup" colspan="2">West Station</th>
        </tr>
        <tr>
            <th scope="col">Temperature</th>
            <th scope="col">Humidity</th>
            <th scope="col">Temperature</th>
            <th scope="col">Humidity</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Morning</th>
            <td>16 °C</td>
            <td>62%</td>
            <td>15 °C</td>
            <td>68%</td>
        </tr>
    </tbody>
</table>
~~~

This structure uses a row-spanning heading and grouped column headings. `colspan` and `rowspan` change how many columns and rows a cell occupies. Count the table grid carefully so every data row lines up beneath the correct headings. A later chapter will focus on spanning cells in more detail.

For a simple table, one header row is usually easier to read and maintain. Grouped headings are useful when the data truly compares sections with the same subcolumns.

## Common header mistakes

| Problem | Why it happens | What to check |
| --- | --- | --- |
| Column labels look like ordinary data | The cells were marked with `<td>`. | Use `<th scope="col">` for column headings. |
| The first cell should label a row but does not | It was marked as an ordinary data cell. | Use `<th scope="row">` when it names the row. |
| A table's purpose is unclear | It has no caption or useful introduction. | Add a short, descriptive `<caption>`. |
| Headings are centered but should be left aligned | Browser defaults are being used. | Set `text-align` in CSS. |
| A group heading does not align with its data | Its span does not match the columns below. | Count the grid cells in each row. |
| Every first cell is bold even when it is data | All first-column cells were changed into headers. | Use row headers only when a cell labels the row. |

## Exercises

### Exercise 1 - Mark column headings

Create a header row for `Plant`, `Watering day`, and `Garden bed`. Use column header cells with the correct `scope` value.

### Exercise 2 - Choose `<th>` or `<td>`

Choose an element for each cell: a heading that labels a column, a plant name that identifies a row, and a measurement value.

### Exercise 3 - Add a row heading

Write a table row where `North Pond` identifies the row, `Clear` is its water condition, and `18 °C` is its temperature.

### Exercise 4 - Add a caption

Add the caption `Weekly Tool Checkout` to a table. Put it in the correct place relative to `<table>`.

### Exercise 5 - Connect the headings

Write a two-column table whose headings are `Bird` and `Nest count`. Give both headings the correct `scope` value.

### Exercise 6 - Use row and column headers

Create a two-row table with column headings `Day` and `Visitors`. Make each day name a row heading.

### Exercise 7 - Align the header labels

Write CSS to left-align all header cells in `.garden-table`.

### Exercise 8 - Align one data column

Write CSS to right-align values in the third column of `.garden-table`.

### Exercise 9 - Find the wrong element

The first row contains `Product`, `Price`, and `Stock`, but all three cells use `<td>`. What should change and why?

### Exercise 10 - Pick a caption

Write a descriptive caption for a table listing three community classes and their meeting rooms. Avoid a vague caption such as `Information`.

### Exercise 11 - Check a row label

In a table of cities and their temperatures, should a city name be a row header or a regular data cell? Explain the relationship.

### Exercise 12 - Group two columns

Create a heading called `Afternoon` that spans two columns labeled `Start` and `Finish`. Use a table header cell and the correct spanning attribute.

### Exercise 13 - Count the grid

A table has one heading cell with `colspan="3"` and one normal heading cell in its first row. How many columns does that row describe?

### Exercise 14 - Repair the table meaning

This table uses only data cells. Change the elements so its column and row labels are clear:

~~~html
<table>
    <tr>
        <td>Trail</td>
        <td>Length</td>
    </tr>
    <tr>
        <td>River Bend</td>
        <td>2 km</td>
    </tr>
</table>
~~~

### Exercise 15 - Repair the grouped heading

The first heading below spans one column, but the label describes two following columns. Correct the header row so `Morning` groups `Temperature` and `Humidity`:

~~~html
<tr>
    <th>Morning</th>
    <th>Temperature</th>
    <th>Humidity</th>
</tr>
~~~

## Coding challenge - Build the Fernlight Field Log

Create a field log for the fictional **Fernlight Nature Reserve**. The table should help a guide compare observations from two trails.

Include:

- A page heading and a short introduction.
- A table with a descriptive caption.
- Column headings for trail, observation time, weather, and wildlife count.
- At least five original observation rows.
- Row headings for trail names where they identify each record.
- `scope="col"` and `scope="row"` where each relationship applies.
- A grouped heading if you compare more than one related set of values.
- Header alignment rules in CSS so the labels are easy to scan.
- A narrow-screen check so every value remains available.

Make sure every number has a clear heading. Read each row from left to right and check that the row and column headings explain every value.

## Quick self-check

1. What does `<th>` communicate that `<td>` does not?
2. When should a heading use `scope="col"`?
3. When should a heading use `scope="row"`?
4. Where does the `<caption>` go?
5. What is the difference between a caption and a column heading?
6. Which CSS property aligns text inside header cells?
7. What does `colspan` change about a header cell?
8. Why should grouped headings match the number of data columns?

## Summary

- Use `<th>` for cells that label rows or columns and `<td>` for data values.
- Use `scope="col"` for column headings and `scope="row"` for row headings.
- Add a concise `<caption>` to name the whole table.
- Use CSS such as `text-align` to control the visual alignment of headings.
- Group columns only when the data has a clear relationship.
- Count rows and columns carefully when a header spans multiple cells.

| [Previous: Set Comfortable Sizes for HTML Tables](031-set-comfortable-sizes-for-html-tables.md) | [Next: Add Space Inside and Between Table Cells](033-add-space-inside-and-between-table-cells.md) |
| --- | ---: |

## References

- [Table headers](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/th)
