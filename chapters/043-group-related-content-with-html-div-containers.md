| [Previous: Create a Personal Hobby Journal](042-create-a-personal-hobby-journal.md) | [Next: Reuse Styles with HTML Classes](044-reuse-styles-with-html-classes.md) |
| --- | ---: |

# 043 - Group Related Content with HTML Div Containers

**Main idea:** Use a `<div>` to group related HTML elements when the group needs a container but does not need its own semantic meaning.

**Prerequisites:** Chapters 001 to 042

## What is a `<div>`?

`<div>` is short for division. It is a generic container that can hold other HTML elements. By itself, it does not tell the browser what the content means.

~~~html
<div>
    <h2>Community Garden</h2>
    <p>Neighbors meet here to grow vegetables and share seeds.</p>
</div>
~~~

The heading and paragraph are grouped inside one container. The `<div>` does not add a heading, paragraph, border, color, or special meaning by itself.

## A `<div>` is block-level by default

A `<div>` starts on a new line and normally uses the available width of its parent. Two sibling `<div>` elements therefore appear one above the other in the normal page flow:

~~~html
<p>The first studio is open today.</p>

<div>
    <h2>Print room</h2>
    <p>Try a small paper-printing activity.</p>
</div>

<div>
    <h2>Clay room</h2>
    <p>Shape a small bowl from soft clay.</p>
</div>

<p>Ask at the front desk for today's schedule.</p>
~~~

The paragraphs and containers each begin on their own line. The `<div>` elements do not push the final paragraph inside either studio.

## Group content that belongs together

Put elements inside the same `<div>` when you want to treat them as one group. For example, a class can give a group a shared style:

~~~html
<div class="event-card">
    <p class="event-date">Saturday, 10:00</p>
    <h2>Make a paper lantern</h2>
    <p>Fold and decorate a lantern to take home.</p>
    <a href="lantern-workshop.html">See workshop details</a>
</div>
~~~

In CSS, `.event-card` selects the whole group. The HTML elements inside remain the heading, paragraphs, and link they were before:

~~~css
.event-card {
    padding: 1rem;
    border: 1px solid #b7c6b3;
    background-color: #f2f6ed;
}
~~~

## Create several containers

Each item in a collection can have its own container. Give repeated items the same class so one CSS rule can style them:

~~~html
<div class="workshop-list">
    <div class="workshop-card">
        <h2>Paper lanterns</h2>
        <p>Fold, cut, and decorate colored paper.</p>
    </div>

    <div class="workshop-card">
        <h2>Seed bookmarks</h2>
        <p>Make a bookmark and choose a packet of seeds.</p>
    </div>

    <div class="workshop-card">
        <h2>Clay charms</h2>
        <p>Press a small pattern into a piece of clay.</p>
    </div>
</div>
~~~

The outside `<div>` groups the collection. Each inside `<div>` groups one workshop. Reusing the name `workshop-card` is useful because all three cards share the same purpose.

## Nest containers for smaller groups

A container can hold other containers. This is called nesting. Keep each level easy to understand:

~~~html
<div class="day-plan">
    <h2>Saturday</h2>

    <div class="plan-item">
        <h3>Morning</h3>
        <p>Water the garden and pick a few herbs.</p>
    </div>

    <div class="plan-item">
        <h3>Afternoon</h3>
        <p>Visit the neighborhood print studio.</p>
    </div>
</div>
~~~

Here, `.day-plan` groups the whole schedule. Each `.plan-item` groups one part of the day. Close each opening `<div>` after all the elements that belong inside it.

## Use `class` and `id` to identify a container

A `<div>` does not require attributes. A `class` or `id` can help CSS and links target a particular container.

Use a class when multiple elements may share a style or role:

~~~html
<div class="notice">Bring a reusable cup.</div>
<div class="notice">The garden closes at sunset.</div>
~~~

Use an `id` when one unique element needs a name, such as the destination of a link:

~~~html
<a href="#visit">Visit details</a>

<div id="visit">
    <h2>Visit the studio</h2>
    <p>Open Saturdays from 9:00 to 15:00.</p>
</div>
~~~

An `id` value should appear only once on a page. A class can be reused on many elements.

## Center a container with CSS

A `<div>` does not center itself. CSS can give it a maximum width and equal left and right margins:

~~~html
<div class="reading-column">
    <h2>Notes from the garden</h2>
    <p>Short lines are easier to read on a wide screen.</p>
</div>
~~~

~~~css
.reading-column {
    width: 80%;
    max-width: 44rem;
    margin: 0 auto;
}
~~~

The width leaves room on each side. `margin: 0 auto` shares the remaining horizontal space evenly and centers the container.

## Arrange containers side by side with Flexbox

By default, `<div>` elements stack vertically. CSS Flexbox can arrange their children in a row:

~~~html
<div class="studio-row">
    <div class="studio-card">
        <h2>Print room</h2>
        <p>Explore simple patterns on paper.</p>
    </div>

    <div class="studio-card">
        <h2>Clay room</h2>
        <p>Try shaping a small object by hand.</p>
    </div>
</div>
~~~

~~~css
.studio-row {
    display: flex;
    gap: 1rem;
}

.studio-card {
    flex: 1;
    padding: 1rem;
    background-color: #edf1e8;
}
~~~

The outside `<div>` is the flex container. Its direct children become flex items. The `gap` adds space between them, and `flex: 1` lets them share the available width.

For a small screen, let the cards wrap when they no longer fit:

~~~css
.studio-row {
    display: flex;
    flex-wrap: wrap;
    gap: 1rem;
}

.studio-card {
    flex: 1 1 14rem;
}
~~~

The cards can move onto another row when the screen is narrow. The `14rem` base size helps keep each card readable.

## Arrange containers in columns with CSS Grid

CSS Grid is useful when a group should have rows and columns. The `<div>` provides the group, and CSS defines its grid:

~~~html
<div class="supply-grid">
    <div class="supply-card">
        <h2>Paper</h2>
        <p>For drawing and folding.</p>
    </div>

    <div class="supply-card">
        <h2>String</h2>
        <p>For hanging a finished lantern.</p>
    </div>

    <div class="supply-card">
        <h2>Seeds</h2>
        <p>For a small windowsill pot.</p>
    </div>
</div>
~~~

~~~css
.supply-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 1rem;
}

.supply-card {
    padding: 1rem;
    border: 1px solid #aab8a6;
}
~~~

`repeat(3, 1fr)` creates three equal columns. A simple media query can change the grid to one column on a narrow screen:

~~~css
@media (max-width: 600px) {
    .supply-grid {
        grid-template-columns: 1fr;
    }
}
~~~

## Choose a semantic element when one fits

Use a `<div>` when you need a generic container and no more specific element describes the content. If the content has a clear role, use an element that communicates that role:

~~~html
<header>
    <h1>Northstar Makers Club</h1>
</header>

<main>
    <section>
        <h2>Today's workshops</h2>
        <p>Choose a short activity to try.</p>
    </section>
</main>

<footer>
    <p>Open Saturdays in the neighborhood hall.</p>
</footer>
~~~

These elements tell readers and browser tools what each area is for. A `<div>` could group their contents, but it would not give the group a role of its own.

## Common mistakes

- Expecting a `<div>` to create a border, background, spacing, or columns without CSS.
- Using a `<div>` for every part of a page when a paragraph, list, heading, or semantic element is more suitable.
- Forgetting a closing `</div>` and accidentally placing later content inside the wrong container.
- Reusing the same `id` for more than one element.
- Putting a block container inside a paragraph. Keep block containers outside `<p>` elements.
- Assuming Flexbox or Grid comes from HTML. The elements provide the content structure, while CSS provides the layout.

## Exercises

1. Add one `<div>` around a heading and paragraph that belong together.
2. Create two sibling containers for two activities and give each a heading and a paragraph.
3. Add the same class to both activity containers.
4. Give a container a unique `id` and add a link that jumps to it.
5. Add a parent container around three related cards, then identify the parent and child containers.
6. Add a CSS rule that gives a class a background color and padding.
7. Set a maximum width on a container and center it with automatic left and right margins.
8. Change a vertical group of cards into a Flexbox row with space between cards.
9. Change a three-item group into a CSS Grid with three equal columns.
10. Replace one generic container with a semantic element if its purpose is clear.

## Coding challenges

### Challenge 1 - Build a class schedule

Create a parent `<div>` for a one-day schedule. Add three child containers for morning, afternoon, and evening. Give each child a heading and a short activity description.

### Challenge 2 - Make a responsive card row

Create three topic cards inside a flex container. Add a gap, allow the cards to wrap, and choose a base card width that keeps the text comfortable to read.

### Challenge 3 - Center a reading panel

Create one container for a title, paragraph, and link. Give it a maximum width and center it. Add padding and a border with CSS.

### Challenge 4 - Build a small resource grid

Create four resource containers inside a grid. Use two columns on a narrow screen and four columns on a wide screen. Give every resource a clear heading and description.

### Challenge 5 - Reduce unnecessary containers

Review a page you made earlier. Remove any `<div>` that has no grouping or styling purpose, and use an appropriate semantic element when one fits better.

## Quick review

- `<div>` groups content without adding semantic meaning.
- A `<div>` is block-level by default, so it starts on a new line in normal flow.
- Use classes for reusable groups and unique IDs for one specific target.
- CSS controls container appearance and layout.
- Flexbox arranges children along a row or column, while Grid arranges them in rows and columns.
- Prefer a semantic HTML element when it clearly describes the content.

| [Previous: Create a Personal Hobby Journal](042-create-a-personal-hobby-journal.md) | [Next: Reuse Styles with HTML Classes](044-reuse-styles-with-html-classes.md) |
| --- | ---: |

## References

- [div element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/div)
