| [Previous: Number Steps with Meaningful Ordered Lists](039-number-steps-with-meaningful-ordered-lists.md) | [Next: Build a Coastal Cafe Page for Tamarind and Tide](041-build-tamarind-and-tide-cafe-page.md) |
| --- | ---: |

# 040 - Pair Terms and Details with Description Lists

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 039

**Core idea:** Use a description list when each term or label is connected to one or more descriptions or values. The `<dl>` element groups the information, `<dt>` names a term, and `<dd>` provides its associated details.

## What you will learn

- Recognize information that fits a description list.
- Use `<dl>`, `<dt>`, and `<dd>` to express label and value relationships.
- Pair one term with one or several descriptions.
- Share one description between related terms.
- Group term and description sets for styling.
- Use paragraphs, links, and nested lists inside descriptions.
- Style a description list without changing its meaning.
- Choose a description list instead of a table or a bullet list when appropriate.

## When a description list fits

A description list groups terms, labels, or names with related details. It can be useful for:

- A glossary of words and meanings.
- Event details such as date, location, and contact.
- A product's name and attributes.
- A person's name and role.
- Questions paired with their answers.
- Metadata about a project, book, exhibit, or place.

Choose a description list when each label is directly connected to one or more values or explanations. If you are listing unrelated items, use `<ul>`. If you are describing a sequence of steps, use `<ol>`. If you are comparing records across columns and rows, consider a table.

## The three description-list elements

The structure has three main elements:

| Element | Purpose |
| --- | --- |
| `<dl>` | Wraps the complete description list. |
| `<dt>` | Names a term or label. |
| `<dd>` | Provides a description, definition, or value for the related term. |

The elements describe how the information is related. The browser's default indentation is only a visual style and can be changed with CSS.

## Make a basic description list

Place each label in `<dt>` and its detail in `<dd>`, all inside a `<dl>`:

~~~html
<h2>Studio visit details</h2>

<dl>
    <dt>Open days</dt>
    <dd>Thursday through Sunday</dd>

    <dt>Entry time</dt>
    <dd>10:00 in the morning</dd>

    <dt>Location</dt>
    <dd>18 Willow Lane, beside the old mill</dd>
</dl>
~~~

The first term is `Open days`, and its value is `Thursday through Sunday`. The next term and value form a separate pair.

Use a description list for this kind of label and value relationship. Do not write the labels as plain text outside the list, because the HTML would no longer connect each label with its details.

## Write clear terms and descriptions

A term should identify the information that follows. A description should provide the value or explanation:

~~~html
<dl>
    <dt>Maximum group size</dt>
    <dd>Eight visitors per guide</dd>

    <dt>Recommended age</dt>
    <dd>Visitors aged 10 and older</dd>
</dl>
~~~

Specific labels help readers scan the list. Prefer `Recommended age` over an unclear term such as `Other`.

Do not make the term depend on its visual position. It should still make sense when the list is displayed differently or read aloud.

## Give one term multiple descriptions

One `<dt>` can be followed by more than one `<dd>` when several details belong to the same term:

~~~html
<dl>
    <dt>Member pass</dt>
    <dd>Valid for one calendar year.</dd>
    <dd>Includes entry to the monthly evening tour.</dd>
    <dd>May be used by one named visitor.</dd>
</dl>
~~~

All three descriptions provide details about `Member pass`. A new `<dt>` starts another term and its related information.

This pattern works for one item with several independent facts. If the details are a sequence of steps, use an ordered list inside a description instead.

## Give several terms a shared description

Several `<dt>` elements can share the next `<dd>` when the same value applies to each term:

~~~html
<dl>
    <dt>Studio entrance</dt>
    <dt>Workshop entrance</dt>
    <dd>Use the blue door on the east side of the building.</dd>
</dl>
~~~

The one description applies to both terms because it follows both of them and comes before another term. Use this pattern only when the shared detail truly belongs to each label.

If each term has a different value, give each term its own `<dd>` instead:

~~~html
<dl>
    <dt>Studio entrance</dt>
    <dd>Use the blue door on the east side.</dd>

    <dt>Workshop entrance</dt>
    <dd>Use the covered door beside the loading area.</dd>
</dl>
~~~

## Use several details for one label

A label can have more than one value when each value is useful on its own:

~~~html
<dl>
    <dt>Contact the garden office</dt>
    <dd><a href="tel:+15550102700">Call the visitor desk</a></dd>
    <dd><a href="mailto:hello@briarhollow.example">Email the garden team</a></dd>
</dl>
~~~

Both contact methods belong to the same term. The link text describes what each link does.

## Include richer content inside a description

A `<dd>` can contain more than a short phrase. It can include paragraphs, links, images, or a list when the detail needs that structure:

~~~html
<dl>
    <dt>Trail conditions</dt>
    <dd>
        <p>The lower loop is open after the recent rain.</p>
        <p>Wear shoes with a good grip near the creek.</p>
    </dd>

    <dt>What to bring</dt>
    <dd>
        <ul>
            <li>Water bottle</li>
            <li>Weather layer</li>
            <li>Small notebook</li>
        </ul>
    </dd>
</dl>
~~~

The paragraphs and unordered list remain inside the descriptions they explain. Use another list only when the values themselves form a collection.

## Group pairs for styling

You can place related `<dt>` and `<dd>` elements in a `<div>` inside `<dl>`. This makes it easier to style each pair as a unit:

~~~html
<dl class="event-details">
    <div>
        <dt>Date</dt>
        <dd>Saturday, 18 April</dd>
    </div>
    <div>
        <dt>Start time</dt>
        <dd>2:30 in the afternoon</dd>
    </div>
    <div>
        <dt>Meeting place</dt>
        <dd>Under the clock at the south entrance</dd>
    </div>
</dl>
~~~

The `<div>` groups each term with its value. It does not replace `<dt>` or `<dd>` and does not add a new description-list meaning by itself.

Only add grouping elements when they help with styling or organization. A short list with simple term and description pairs can remain directly inside `<dl>` without extra wrappers.

## Style the list without changing its structure

CSS can make labels and values easier to scan. A grid can place labels in one column and descriptions in another:

~~~css
.event-details {
    display: grid;
    grid-template-columns: minmax(8rem, 12rem) 1fr;
    gap: 0.75rem 1.25rem;
}

.event-details dt {
    font-weight: 700;
}

.event-details dd {
    margin: 0;
}
~~~

The grouped `<div>` elements need to participate as grid rows. Use `display: contents` on them so their `<dt>` and `<dd>` children take part in the grid:

~~~css
.event-details > div {
    display: contents;
}
~~~

For small screens, stack each label and its value:

~~~css
@media (max-width: 36rem) {
    .event-details {
        grid-template-columns: 1fr;
        gap: 0.25rem;
    }

    .event-details dd {
        margin-bottom: 0.75rem;
    }
}
~~~

The CSS changes the layout, not the relationship expressed by the HTML. Keep each label and its value associated as the layout changes.

You can style a simpler description list without group wrappers too:

~~~css
.glossary dt {
    font-weight: 700;
    margin-top: 1rem;
}

.glossary dd {
    margin-inline-start: 1.25rem;
}
~~~

Use logical properties such as `margin-inline-start` when possible. They describe the start side of the text direction instead of assuming that all pages read left to right.

## Decide between a description list and a table

A description list works well for a small set of named details about one item or event:

~~~html
<dl>
    <dt>Exhibit</dt>
    <dd>Night Garden</dd>

    <dt>Room</dt>
    <dd>Glasshouse 2</dd>

    <dt>Duration</dt>
    <dd>About 25 minutes</dd>
</dl>
~~~

A table is a better fit when several records share column headings and readers need to compare values across rows:

~~~html
<table>
    <caption>Today's tour times</caption>
    <thead>
        <tr>
            <th scope="col">Tour</th>
            <th scope="col">Guide</th>
            <th scope="col">Start</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row">Fern walk</th>
            <td>Rina</td>
            <td>10:30</td>
        </tr>
        <tr>
            <th scope="row">Pond walk</th>
            <td>Mateo</td>
            <td>13:00</td>
        </tr>
    </tbody>
</table>
~~~

Do not use a description list as a substitute for every table. Use the structure that best expresses how the information relates.

## Common description-list mistakes

| Mistake | Why it causes trouble | Better approach |
| --- | --- | --- |
| Put `<dt>` or `<dd>` outside `<dl>` | The terms and details are no longer inside their list container. | Place them inside `<dl>`. |
| Use `<dd>` for unrelated text | The text has no clear term or label. | Use a paragraph or the list type that matches the content. |
| Use `<dl>` for every set of bullets | A description list expresses term and detail relationships. | Use `<ul>` for a general collection. |
| Forget which terms share a description | The relationship can become ambiguous. | Keep related terms and their descriptions next to each other. |
| Put steps in several `<dd>` elements | Separate descriptions do not clearly express a sequence. | Put an ordered list inside the relevant description. |
| Add a `<div>` around every item without a reason | Extra wrappers make simple markup harder to scan. | Add grouping only when it helps style or organize the pairs. |
| Choose a description list only because it indents text | The HTML implies label and value relationships. | Use CSS for spacing and choose a meaningful HTML structure. |
| Style labels only by their position | Layout changes can make the connection unclear. | Keep each term and its description associated in the markup. |

## Exercises

### Exercise 1 - Identify the relationship

A page shows the labels `Length`, `Width`, and `Material` with a value for each. Which list structure can express these label and value pairs?

### Exercise 2 - Create a basic pair

Write a description list with the term `Workshop date` and the value `Sunday, 12 July`.

### Exercise 3 - Add another group

Add a `Meeting place` term and a value to the list from Exercise 2.

### Exercise 4 - One term, two details

Write one term named `Day pass` and two descriptions: what the pass includes and when it expires.

### Exercise 5 - Shared detail

Write two related terms, `East entrance` and `Garden entrance`, followed by one description that applies to both.

### Exercise 6 - Add a link value

Create a term named `Bookings` followed by a description containing a link with the text `Reserve a place`.

### Exercise 7 - Add a collection inside a description

Create a `What to bring` term and an `<dd>` containing an unordered list with three items.

### Exercise 8 - Group pairs for layout

Create a `<dl>` with class `profile-details`. Wrap a `Name` term and its value in one `<div>`, and a `Role` term and its value in another.

### Exercise 9 - Style labels

Write a CSS rule that makes terms inside `.profile-details` bold.

### Exercise 10 - Remove default description spacing

Write a CSS rule that sets the margin of `.profile-details dd` to zero.

### Exercise 11 - Choose a table or a description list

A page compares the start time and guide for five different tours. Should the information be a table or a description list? Explain how the records relate.

### Exercise 12 - Choose a description list or unordered list

A page shows six related paint colors, with no labels or descriptions. Which list structure fits better?

### Exercise 13 - Repair the missing container

Move the elements into a description-list container:

~~~html
<dt>Studio</dt>
<dd>Room 4</dd>
~~~

### Exercise 14 - Choose the correct list for steps

A term's detail is a sequence of four actions. Which element should contain the actions, and where should that list go?

### Exercise 15 - Improve the labels

Replace the vague terms `Thing one` and `Thing two` with clear labels for a fictional event's date and location. Add a matching value for each.

## Coding challenge - Build the Frostwillow Exhibit Fact Sheet

Create a fact sheet for the fictional **Frostwillow Conservatory**. Use a description list to organize useful details about one exhibit.

Include:

- A page heading and a short introduction to the exhibit.
- A description list with at least six clear terms and values.
- A date, location, duration, access note, and contact method.
- One term with multiple descriptions, such as two contact options.
- One description that contains a short unordered list of visitor reminders.
- `<div>` wrappers around term and value pairs for a grid layout.
- CSS that presents labels and values in two columns on wide screens.
- A narrow-screen layout that stacks each term above its details.
- Clear labels that remain understandable if the CSS is removed.
- Original details that make the exhibit feel complete.

Check that every value belongs to the correct term and that your page still reads naturally in document order.

## Quick self-check

1. What does `<dl>` wrap?
2. What belongs in `<dt>`?
3. What belongs in `<dd>`?
4. Can one term have several descriptions?
5. Can several terms share one description?
6. Why might you group pairs in `<div>` elements?
7. When is a table a better choice than a description list?
8. Why should `<dd>` not be used just to indent text?
9. How can a description contain several related items?
10. What should you check when changing the layout for a narrow screen?

## Summary

- Use `<dl>` for a group of terms or labels and their related details.
- Put each term in `<dt>` and each description or value in `<dd>`.
- A term can have multiple details, and related terms can share a description.
- Use `<div>` groups when they help style pairs as units.
- Put a nested list inside `<dd>` when a description contains a collection or sequence.
- Use a table when comparing records across rows and columns.
- Keep term and detail relationships clear in both the HTML and the visual layout.

| [Previous: Number Steps with Meaningful Ordered Lists](039-number-steps-with-meaningful-ordered-lists.md) | [Next: Build a Coastal Cafe Page for Tamarind and Tide](041-build-tamarind-and-tide-cafe-page.md) |
| --- | ---: |

## References

- [Description list](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/dl)
