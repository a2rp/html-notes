| [Previous: Organize Information in HTML Tables](029-organize-information-in-html-tables.md) | [Next: Set Comfortable Sizes for HTML Tables](031-set-comfortable-sizes-for-html-tables.md) |
| --- | ---: |

# 030 - Give HTML Tables Clear Borders

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 029

**Core idea:** Use CSS borders to separate table cells and make data easier to scan. Choose a border width, style, and color that support the information without making the table difficult to read.

## What you will learn

- Add borders to a table, its header cells, and its data cells.
- Understand why neighboring table borders can look doubled.
- Use `border-collapse` to join cell borders.
- Set border styles and colors with CSS.
- Give cells rounded corners when separate borders are used.
- Choose clear borders that work with the page background and text.

## Start with a simple table

This chapter styles the table structure from the previous chapter. Here is a small inventory table to use in the examples:

~~~html
<table>
    <caption>Seed Shelf Inventory</caption>
    <thead>
        <tr>
            <th scope="col">Seed</th>
            <th scope="col">Packets</th>
            <th scope="col">Shelf</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Sunflower</th>
            <td>12</td>
            <td>A</td>
        </tr>
        <tr>
            <th scope="row">Basil</th>
            <td>8</td>
            <td>B</td>
        </tr>
    </tbody>
</table>
~~~

The HTML explains what each value means. CSS will add the visual lines around the table and its cells.

## Add a border to the table and cells

The CSS `border` property draws an edge around an element. Add a border to the table, header cells, and data cells:

~~~css
table,
th,
td {
    border: 1px solid #52616b;
}
~~~

The shorthand has three parts:

- `1px` is the border width.
- `solid` is the border style.
- `#52616b` is the border color.

A border needs a visible style such as `solid` or `dotted`. Setting only its width and color does not make a visible border because the default style is `none`.

This page-level example includes a little space inside each cell:

~~~html
<style>
    table,
    th,
    td {
        border: 1px solid #52616b;
    }

    th,
    td {
        padding: 0.65rem;
        text-align: left;
    }
</style>
~~~

When each neighboring element has its own border, the shared edge can appear as two lines. That is the default separate-border behavior for tables.

## Join neighboring borders

Use `border-collapse: collapse` when you want adjacent table and cell borders to meet as one line:

~~~css
table {
    border-collapse: collapse;
}

table,
th,
td {
    border: 1px solid #52616b;
}
~~~

The `border-collapse` property is set on the table. It affects how the table's border and its cell borders meet.

Here is a complete compact example:

~~~html
<style>
    table {
        border-collapse: collapse;
        width: 100%;
    }

    table,
    th,
    td {
        border: 1px solid #52616b;
    }

    th,
    td {
        padding: 0.65rem;
    }
</style>

<table>
    <caption>Seed Shelf Inventory</caption>
    <tr>
        <th scope="col">Seed</th>
        <th scope="col">Packets</th>
    </tr>
    <tr>
        <th scope="row">Sunflower</th>
        <td>12</td>
    </tr>
</table>
~~~

The visible grid uses one line at each shared edge. Collapsing borders does not remove the need for cell padding. A little padding keeps the words away from the lines.

## Keep separate borders with space

Sometimes separate cells fit the design better. Use `border-collapse: separate` and `border-spacing` to keep a gap between their borders:

~~~css
table {
    border-collapse: separate;
    border-spacing: 0.4rem;
}

th,
td {
    border: 1px solid #52616b;
    padding: 0.65rem;
}
~~~

`border-spacing` sets the distance between cells when borders are separate. It accepts one value for horizontal and vertical spacing, or two values for horizontal then vertical spacing:

~~~css
table {
    border-spacing: 0.75rem 0.4rem;
}
~~~

The first value is the horizontal gap. The second value is the vertical gap. `border-spacing` has no effect when borders are collapsed.

## Choose a border style

The `border-style` property controls the pattern of a border. Common choices include:

| Value | Appearance |
| --- | --- |
| `solid` | One continuous line. |
| `dashed` | A line made of dashes. |
| `dotted` | A line made of dots. |
| `double` | Two parallel lines. |
| `none` | No border is drawn. |

For example, use a solid outline around the table and a dotted line beneath each body row:

~~~css
table {
    border: 2px solid #52616b;
    border-collapse: collapse;
}

th,
td {
    border-bottom: 1px dotted #87949c;
    padding: 0.65rem;
}
~~~

The `border` shorthand can also be set on a single side:

~~~css
th,
td {
    border-bottom: 1px solid #87949c;
}
~~~

Related properties include `border-top`, `border-right`, `border-bottom`, and `border-left`. Use the side properties when only certain edges should be visible.

## Set border color and width

The full `border` shorthand is convenient when all three values are known:

~~~css
td {
    border: 2px solid #4a6572;
}
~~~

You can also set the parts separately:

~~~css
td {
    border-width: 2px;
    border-style: solid;
    border-color: #4a6572;
}
~~~

Separate properties are helpful when a style already exists and you only want to change its color or width. Use a color that remains easy to see against the cell background. Do not rely on color alone to tell readers what a row means. Keep the table headings and text clear as well.

## Style the outside and inside differently

The table itself and its cells can have different borders. This example gives the complete table a stronger outline and uses lighter lines between cells:

~~~css
table {
    width: 100%;
    border: 2px solid #36434a;
    border-collapse: collapse;
}

th,
td {
    border: 1px solid #98a5aa;
    padding: 0.65rem;
}

th {
    background-color: #e8eff1;
}
~~~

If you do not want a border around the outside of the table, leave `table` out of the cell selector:

~~~css
th,
td {
    border: 1px solid #98a5aa;
}
~~~

This leaves out a separately declared border on the table element. The outermost cell borders still form an outline, and collapsed cell borders meet into one continuous edge.

## Give separate cells rounded corners

The `border-radius` property rounds an element's corners. It is easiest to see on individual cells when borders are separate and a small gap is left between them:

~~~css
table {
    border-collapse: separate;
    border-spacing: 0.35rem;
}

th,
td {
    border: 1px solid #52616b;
    border-radius: 0.45rem;
    padding: 0.65rem;
}
~~~

If the cells touch or their borders are collapsed, the rounded corners may be difficult to see. Use rounded cell borders only when they help the table's appearance and preserve a clear grid.

## Put the border rules together

This example styles a complete reading list with collapsed borders, a stronger table outline, and a different background on its heading row:

~~~html
<style>
    table {
        width: 100%;
        border: 2px solid #34464e;
        border-collapse: collapse;
    }

    th,
    td {
        border: 1px solid #82949b;
        padding: 0.7rem;
        text-align: left;
    }

    thead {
        background-color: #e4eef0;
    }
</style>

<table>
    <caption>Harbor Reading Shelf</caption>
    <thead>
        <tr>
            <th scope="col">Book</th>
            <th scope="col">Reader</th>
            <th scope="col">Return day</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">The Quiet Lighthouse</th>
            <td>Mina</td>
            <td>Monday</td>
        </tr>
        <tr>
            <th scope="row">Maps of the Coast</th>
            <td>Ravi</td>
            <td>Thursday</td>
        </tr>
    </tbody>
</table>
~~~

The table remains understandable if its CSS is removed because the HTML still contains the caption, column headings, row headings, and values.

## Common border problems

| Problem | Why it happens | What to check |
| --- | --- | --- |
| No border appears | The style is missing or set to `none`. | Add a visible style such as `solid`. |
| Shared edges look doubled | Each table cell draws its own border. | Set `border-collapse: collapse` on the table. |
| Cell text touches the line | The cells have no inner spacing. | Add `padding` to `th` and `td`. |
| Dotted borders look solid | The rule targets a different element or is overridden. | Check the selector and the computed style. |
| A border is hard to see | Its color is too close to the page or cell background. | Choose a color with enough contrast. |
| Rounded corners are hard to notice | Cells touch or borders are collapsed. | Use separate borders with a small `border-spacing` value. |

## Exercises

### Exercise 1 - Add a basic border

Write a CSS rule that gives a table, its header cells, and its data cells a one-pixel solid gray border.

### Exercise 2 - Identify the shorthand parts

In `border: 3px dashed teal`, identify the width, style, and color.

### Exercise 3 - Make one grid line

Add the CSS property that makes neighboring table borders meet as a single line.

### Exercise 4 - Fix a missing border

This rule does not draw a visible border. Add the missing value:

~~~css
td {
    border: 1px #52616b;
}
~~~

### Exercise 5 - Add space inside cells

Write a rule that adds `0.75rem` of padding to both `th` and `td`.

### Exercise 6 - Add a dotted line

Give each data cell a one-pixel dotted bottom border in a medium gray color.

### Exercise 7 - Add only a lower edge

Write a rule that gives header cells a two-pixel solid bottom border.

### Exercise 8 - Keep cells apart

Use separate borders and add `0.5rem` of space between neighboring cells.

### Exercise 9 - Set two spacing values

Write a `border-spacing` declaration with `0.8rem` horizontally and `0.3rem` vertically.

### Exercise 10 - Change only the color

Write a declaration that changes an existing border color to `#607d8b`.

### Exercise 11 - Give each cell rounded corners

Write CSS that uses separate cell borders, a small gap, and a `0.5rem` radius on each header and data cell.

### Exercise 12 - Diagnose doubled lines

A table's inner grid looks like two lines beside every cell. What property can simplify those shared edges, and which element should receive it?

### Exercise 13 - Remove the outside outline

You want borders around cells but no separately declared border on the table element. Which selector should you use for the cell rule?

### Exercise 14 - Improve contrast

A pale gray border is nearly invisible on a white background. Describe one CSS change that can make it easier to see without changing the table content.

### Exercise 15 - Repair the rules

Find and correct at least three issues in these styles:

~~~css
table {
    border-collapse: collapse;
    border: 1px;
}

td,
th {
    border: 0 dotted #71808a;
    padding: 0;
}
~~~

## Coding challenge - Build the Tideglass Ferry Timetable

Create a readable timetable for the fictional **Tideglass Ferry Dock**. Visitors need to compare each ferry route, departure time, and boarding pier.

Include:

- A page heading and a short introduction.
- A table with a descriptive caption.
- Column headings for route, departure, and pier.
- At least five original ferry departures.
- Row headings where they help identify a route.
- A `<thead>` and a `<tbody>`.
- A visible outside border and clear cell borders.
- One consistent border approach: collapsed grid lines or separated rounded cells.
- Enough cell padding to keep text away from each border.
- Border colors that remain visible against the cell backgrounds.
- A narrow-screen check so every schedule value remains reachable.

Keep the HTML meaningful before styling it. Then adjust border width, style, color, and spacing until each row and column is easy to follow.

## Quick self-check

1. Which CSS property draws an element's border?
2. What three values commonly appear in the `border` shorthand?
3. What does `border-collapse: collapse` do to neighboring borders?
4. When does `border-spacing` have an effect?
5. What can you add so text does not touch a cell border?
6. Name two values for `border-style`.
7. Which property rounds an element's corners?
8. Why should border colors be visible against the table background?

## Summary

- Use CSS to add borders to a table and its cells.
- Include a visible `border-style` such as `solid`, `dotted`, or `dashed`.
- Use `border-collapse: collapse` to join neighboring edges into one line.
- Use separate borders and `border-spacing` when you want gaps between cells.
- Set border width and color to create a clear grid.
- Add cell padding so text has room around it.
- Use rounded cell borders only when their corners can be seen clearly.

| [Previous: Organize Information in HTML Tables](029-organize-information-in-html-tables.md) | [Next: Set Comfortable Sizes for HTML Tables](031-set-comfortable-sizes-for-html-tables.md) |
| --- | ---: |

## References

- [CSS border property](https://developer.mozilla.org/en-US/docs/Web/CSS/border)
