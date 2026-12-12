| [Previous: Label Table Data with Clear Headers](032-label-table-data-with-clear-headers.md) | [Next: Span Related Table Cells with Care](034-span-related-table-cells-with-care.md) |
| --- | ---: |

# 033 - Add Space Inside and Between Table Cells

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 032

**Core idea:** Use cell padding to add space between a cell's content and its edges. Use table border spacing to add gaps between separate cell borders.

## What you will learn

- Tell the difference between padding inside a cell and spacing between cells.
- Add equal padding to all sides of a cell.
- Set different padding for vertical and horizontal sides.
- Use the `border-spacing` property on a table.
- Understand why border spacing works with separate borders, not collapsed borders.
- Choose a spacing approach that keeps a table easy to read.

## Start with a small table

The examples use a list of fresh goods at a market:

~~~html
<table class="market-table">
    <caption>Saturday Market Picks</caption>
    <thead>
        <tr>
            <th scope="col">Produce</th>
            <th scope="col">Quantity</th>
            <th scope="col">Price</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">River tomatoes</th>
            <td>6</td>
            <td>$4</td>
        </tr>
        <tr>
            <th scope="row">Sweet basil</th>
            <td>1 bunch</td>
            <td>$3</td>
        </tr>
    </tbody>
</table>
~~~

The HTML gives the table structure and meaning. CSS spacing makes the cells more comfortable to scan.

## Padding is space inside a cell

Cell padding is the distance between a cell's content and its border. Add it to header and data cells with the CSS `padding` property:

~~~css
.market-table th,
.market-table td {
    padding: 0.75rem;
}
~~~

One value applies equal padding on all four sides. Without padding, text can sit close to the cell edge and feel cramped.

Here is a comparison of a tighter and a more comfortable cell:

~~~css
.tight-table th,
.tight-table td {
    padding: 0.2rem;
}

.comfortable-table th,
.comfortable-table td {
    padding: 0.8rem;
}
~~~

Choose enough padding to separate the text from the border, but do not make each row so tall that it is hard to compare many rows at once.

## Set vertical and horizontal padding

Two values set the vertical padding first, then the horizontal padding:

~~~css
.market-table th,
.market-table td {
    padding: 0.6rem 1rem;
}
~~~

This adds `0.6rem` above and below the content, and `1rem` on the left and right.

Four values set the sides in clockwise order, starting at the top:

~~~css
.market-table th,
.market-table td {
    padding: 0.5rem 1rem 0.75rem 1.25rem;
}
~~~

Read the four values in this order:

1. Top
2. Right
3. Bottom
4. Left

Use this form when a cell needs a different amount of space on each side. For ordinary tables, one or two values are usually easier to maintain.

## Set each side separately

You can write a separate rule for each side:

~~~css
.market-table th,
.market-table td {
    padding-top: 0.6rem;
    padding-right: 1rem;
    padding-bottom: 0.8rem;
    padding-left: 1rem;
}
~~~

Side-specific properties are useful when you need to change only one edge:

~~~css
.market-table th {
    padding-bottom: 1rem;
}
~~~

The `padding` shorthand can set all four sides at once. A side-specific declaration can override the corresponding side when it appears later in the stylesheet.

## Give headers and data different padding

Header cells may need a little extra space so the labels stand out:

~~~css
.market-table th {
    padding: 0.9rem 1rem;
}

.market-table td {
    padding: 0.65rem 1rem;
}
~~~

If you only want extra left and right space, use horizontal padding:

~~~css
.market-table th,
.market-table td {
    padding-inline: 1rem;
}
~~~

If you only want more space above and below, use vertical padding:

~~~css
.market-table th,
.market-table td {
    padding-block: 0.8rem;
}
~~~

These logical properties describe the inline and block directions. They are useful when a page may use different writing directions. The regular `padding` shorthand is still a good beginner choice.

## Border spacing is space between cells

Padding adds room inside a cell. `border-spacing` sets the distance between borders of neighboring cells. Set it on the table element:

~~~css
.market-table {
    border-collapse: separate;
    border-spacing: 0.5rem;
}

.market-table th,
.market-table td {
    border: 1px solid #7c8a81;
    padding: 0.65rem;
}
~~~

One value sets both the horizontal and vertical gaps. Separate borders are needed for `border-spacing` to take effect. The gaps can also leave space between the cells and the table's outer edge.

Set horizontal and vertical gaps separately with two values. The first value is horizontal spacing, and the second is vertical spacing:

~~~css
.market-table {
    border-collapse: separate;
    border-spacing: 0.8rem 0.35rem;
}
~~~

This example leaves more room between columns than between rows.

## Compare padding and border spacing

Use padding when text needs room inside its own cell. Use border spacing when neighboring cells need a visible gap:

~~~css
.market-table {
    border-collapse: separate;
    border-spacing: 0.4rem;
}

.market-table th,
.market-table td {
    border: 1px solid #7c8a81;
    padding: 0.7rem 1rem;
}
~~~

Here, padding separates each value from its own border. Border spacing separates the bordered cells from one another.

| CSS property | Where the space appears | Set it on |
| --- | --- | --- |
| `padding` | Between content and the cell's edges. | `th` and `td` cells. |
| `border-spacing` | Between separate cell borders. | The `table`. |

## Understand collapsed borders

When borders are collapsed, neighboring cell borders join into a single line. In that mode, `border-spacing` has no visible effect:

~~~css
.market-table {
    border-collapse: collapse;
    border-spacing: 0.5rem;
}
~~~

The cells still have padding, even though the gap between their borders is collapsed:

~~~css
.market-table {
    border-collapse: collapse;
}

.market-table th,
.market-table td {
    border: 1px solid #7c8a81;
    padding: 0.75rem;
}
~~~

Choose one of these approaches based on the design:

- Use collapsed borders and cell padding for a connected grid with comfortable text spacing.
- Use separate borders, border spacing, and cell padding for distinct cells with gaps between them.

Do not add a large `border-spacing` value to a collapsed table and expect it to separate the cells.

## Style a roomy table

This example combines separate borders, horizontal and vertical gaps, and comfortable cell padding:

~~~html
<style>
    .harvest-table {
        width: 100%;
        border-collapse: separate;
        border-spacing: 0.6rem 0.35rem;
    }

    .harvest-table th,
    .harvest-table td {
        border: 1px solid #8c9b8e;
        padding: 0.8rem 1rem;
        text-align: left;
    }

    .harvest-table th {
        background-color: #e8efe6;
    }
</style>

<table class="harvest-table">
    <caption>Hill Garden Harvest</caption>
    <thead>
        <tr>
            <th scope="col">Crop</th>
            <th scope="col">Picked</th>
            <th scope="col">Destination</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Peas</th>
            <td>3 baskets</td>
            <td>Community kitchen</td>
        </tr>
        <tr>
            <th scope="row">Mint</th>
            <td>2 bundles</td>
            <td>Market stall</td>
        </tr>
    </tbody>
</table>
~~~

The gaps between cells make the page background visible around them. Padding keeps the words away from the cell borders.

## Keep a dense table readable

A table with many rows may be easier to scan with smaller padding and collapsed borders:

~~~css
.ledger-table {
    border-collapse: collapse;
}

.ledger-table th,
.ledger-table td {
    border-bottom: 1px solid #aab3ad;
    padding: 0.45rem 0.7rem;
    text-align: left;
}
~~~

Spacing should support the amount of information. A compact ledger may need less room than a small menu with only a few rows.

## Common spacing problems

| Problem | Why it happens | What to check |
| --- | --- | --- |
| Words touch the cell borders | The cells have too little padding. | Increase padding on `th` and `td`. |
| The table looks too spread out | Cell padding or border spacing is too large. | Reduce one value at a time. |
| Cells do not separate as expected | The table uses collapsed borders. | Use separate borders if you need border gaps. |
| Columns have gaps but rows do not | Only horizontal spacing was set. | Set both border-spacing values. |
| The whole table feels crowded | Only the cells have padding, with no clear row separation. | Add subtle border spacing or row separators. |
| A table with many rows is hard to scan | Every cell has too much padding. | Use compact padding and clear row borders. |

## Exercises

### Exercise 1 - Add equal padding

Give every header and data cell in `.menu` `0.75rem` of padding on all sides.

### Exercise 2 - Set vertical and horizontal space

Set `.menu` cell padding to `0.5rem` above and below, and `1rem` on the left and right.

### Exercise 3 - Read four padding values

For `padding: 1rem 2rem 3rem 4rem`, state the value for each side in order.

### Exercise 4 - Add only top padding

Write a rule that adds `0.8rem` of space above the content in each data cell.

### Exercise 5 - Style header padding

Give header cells `1rem` of vertical padding and `1.25rem` of horizontal padding. Leave data cell padding unchanged.

### Exercise 6 - Set table cell gaps

Set `.menu` to use separate borders with `0.5rem` of border spacing in both directions.

### Exercise 7 - Change two spacing directions

Set horizontal border spacing to `0.9rem` and vertical border spacing to `0.25rem`.

### Exercise 8 - Choose the right property

Which property adds space between a cell's text and its border? Which property adds space between separate cells?

### Exercise 9 - Explain the missing gaps

The table has `border-collapse: collapse` and `border-spacing: 1rem`. Why are the cell borders still touching?

### Exercise 10 - Keep a connected grid comfortable

Write CSS for collapsed table borders with `0.7rem` of padding on each header and data cell.

### Exercise 11 - Make header and body spacing different

Give `.menu th` `0.9rem` of padding and `.menu td` `0.6rem` of padding.

### Exercise 12 - Create card-like cells

Write CSS that gives each cell a thin border, rounded corners, inner padding, and visible gaps between cells.

### Exercise 13 - Tighten a crowded table

The columns are too far apart. Which property would you reduce if cell borders have visible gaps? Which property would you reduce if text is far from its own border?

### Exercise 14 - Repair the spacing rules

Fix the rules so the table has a collapsed grid, cell padding, and no ineffective border spacing:

~~~css
.menu {
    border-collapse: collapse;
    border-spacing: 1rem;
}

.menu th,
.menu td {
    padding: 0;
}
~~~

### Exercise 15 - Improve a dense table

Describe two CSS changes that can make a table with many rows easier to scan without adding large gaps between every cell.

## Coding challenge - Build the Brookstone Market Board

Create a price board for the fictional **Brookstone Sunday Market**. Visitors should be able to compare each product, amount, and price.

Include:

- A page heading and a short introduction.
- A table with a descriptive caption.
- Column headings for product, amount, and price.
- At least six original products.
- Row headers for product names where they identify each row.
- Comfortable padding inside all header and data cells.
- A clear choice between collapsed borders and separate cells with spacing.
- Different padding or alignment for headings when it improves scanning.
- A narrow-screen check so every value remains available.

Use enough space to make each entry easy to read. If you choose separate cell borders, set border spacing on the table. If you choose collapsed borders, use padding to keep text away from the shared lines.

## Quick self-check

1. Where does padding appear in a table cell?
2. Which elements should receive cell padding?
3. What is the order of four values in the `padding` shorthand?
4. Which element receives `border-spacing`?
5. What does one `border-spacing` value control?
6. What does the first of two `border-spacing` values control?
7. Why does border spacing have no visible effect with collapsed borders?
8. Which combination creates a connected grid with comfortable cell content spacing?

## Summary

- Padding adds space between cell content and its border.
- Use `padding` on header and data cells.
- One padding value applies to all sides, two values set vertical and horizontal sides, and four values set top, right, bottom, and left.
- `border-spacing` adds gaps between cells when the table uses separate borders.
- `border-spacing` is set on the table and does not separate collapsed borders.
- Use padding with either border model to keep text away from cell edges.
- Choose compact or roomy spacing to fit the table's amount of information.

| [Previous: Label Table Data with Clear Headers](032-label-table-data-with-clear-headers.md) | [Next: Span Related Table Cells with Care](034-span-related-table-cells-with-care.md) |
| --- | ---: |

## References

- [CSS border-spacing](https://developer.mozilla.org/en-US/docs/Web/CSS/border-spacing)
