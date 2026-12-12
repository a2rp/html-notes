| [Previous: Group Related Content with HTML Div Containers](043-group-related-content-with-html-div-containers.md) | [Next: Name Unique Page Destinations with HTML IDs](045-name-unique-page-destinations-with-html-ids.md) |
| --- | ---: |

# 044 - Reuse Styles with HTML Classes

**Main idea:** Give HTML elements class names so CSS can find and style related elements, even when they use different HTML tags.

**Prerequisites:** Chapters 001 to 043

## What is a class?

The `class` attribute gives an HTML element one or more names. CSS can use those names to select elements and apply styles.

~~~html
<p class="intro">Welcome to the neighborhood garden.</p>
~~~

Here, `intro` is the class name. In CSS, write a dot before the name:

~~~css
.intro {
    color: #315b48;
    font-size: 1.25rem;
}
~~~

The dot belongs in the CSS selector. Do not put the dot inside the HTML attribute value.

~~~html
<!-- Correct -->
<p class="intro">A note for visitors.</p>

<!-- Incorrect for this class name -->
<p class=".intro">A note for visitors.</p>
~~~

The browser does not display class names as page text. They label elements for CSS and scripts.

## Add a class to different kinds of elements

The same class can be used on a heading, paragraph, link, or other HTML element. The class describes the shared purpose or style, not the tag name:

~~~html
<h2 class="garden-note">A place to grow</h2>
<p class="garden-note">Visitors can take home a packet of seeds.</p>
<a class="garden-note" href="visit.html">Plan a visit</a>
~~~

~~~css
.garden-note {
    color: #315b48;
}
~~~

All three elements receive the text color. They keep their own HTML roles: the first is a heading, the second a paragraph, and the third a link.

## Reuse one class on many elements

Use the same class on each element that should share a style. For example, a directory can use one reusable class for all of its location cards:

~~~html
<div class="place-card">
    <h2>Seed Library</h2>
    <p>Borrow seeds and share what you grow.</p>
</div>

<div class="place-card">
    <h2>Tool Shelf</h2>
    <p>Find a hand trowel for your garden bed.</p>
</div>

<div class="place-card">
    <h2>Water Station</h2>
    <p>Fill a watering can before you start.</p>
</div>
~~~

~~~css
.place-card {
    padding: 1rem;
    border: 1px solid #b9c7b5;
    background-color: #f1f5ed;
}
~~~

One CSS rule styles every element with `class="place-card"`. Change the rule once and all three cards update together.

## Use one class for one shared detail

Classes can style a small part of a sentence too. For example, a class can call attention to a word without changing the paragraph around it:

~~~html
<p>Bring a <span class="reminder">clean jar</span> for the seed swap.</p>
<p>Check the <span class="reminder">weather first</span> before planting.</p>
~~~

~~~css
.reminder {
    color: #9b442b;
    font-weight: bold;
}
~~~

`<span>` groups a short run of inline text. The `reminder` class applies the same style to each selected phrase.

## Give one element more than one class

Separate class names with spaces when one element needs several reusable styles:

~~~html
<article class="place-card featured">
    <h2>Seed Library</h2>
    <p>Borrow seeds and share what you grow.</p>
</article>
~~~

~~~css
.place-card {
    padding: 1rem;
    border: 1px solid #b9c7b5;
}

.featured {
    border-color: #9b442b;
    background-color: #fff2e7;
}
~~~

The article receives the styles from both classes. It keeps the shared card styling and adds the featured appearance.

~~~html
<!-- Three class names on the same element -->
<p class="event-note featured text-large">Today: seed sorting at 11:00.</p>
~~~

Each class can describe one reusable styling job. Avoid creating one enormous class name for a long list of unrelated changes.

## Select elements that have two classes

CSS can target an element only when it has both of two classes. Write the selectors together with no space:

~~~html
<p class="event-note featured">Seed sorting starts at 11:00.</p>
<p class="event-note">Bring a small envelope.</p>
~~~

~~~css
.event-note {
    padding: 0.75rem;
}

.event-note.featured {
    border-left: 4px solid #9b442b;
}
~~~

`.event-note.featured` selects elements that have both classes. A selector with a space, such as `.event-note .featured`, instead looks for an element with class `featured` inside an element with class `event-note`.

## Use clear, reusable class names

Choose names that describe what an element is or what a style does. Lowercase words joined with hyphens are easy to scan:

~~~html
<p class="opening-hours">Open Saturday from 9:00 to 15:00.</p>
<p class="visit-tip">Bring a reusable water bottle.</p>
~~~

~~~css
.opening-hours {
    font-weight: bold;
}

.visit-tip {
    color: #526052;
}
~~~

These class names explain the content or purpose. Names like `green`, `big`, or `style2` can become confusing if the design changes. A name like `visit-tip` can still make sense after its color or size changes.

Class names are case-sensitive. These are different names:

~~~html
<p class="visit-tip">Check the gate before entering.</p>
~~~

~~~css
/* This selector matches visit-tip. */
.visit-tip {
    color: #315b48;
}

/* This selector does not match visit-tip. */
.Visit-Tip {
    color: #9b442b;
}
~~~

Use consistent spelling and letter case in HTML and CSS.

## Put class styles in a stylesheet

For a quick example, a `<style>` element can hold CSS in the document's `<head>`:

~~~html
<head>
    <style>
        .page-title {
            color: #315b48;
        }
    </style>
</head>
<body>
    <h1 class="page-title">The Neighborhood Garden</h1>
</body>
~~~

For a project with a separate CSS file, put the class rule in that stylesheet and connect it from the `<head>`:

~~~html
<head>
    <link rel="stylesheet" href="styles.css">
</head>
~~~

~~~css
/* styles.css */
.page-title {
    color: #315b48;
}
~~~

The class name in the HTML and the selector in the stylesheet must match.

## Class versus element selector

An element selector applies to every element of that type. A class selector applies only to elements that have that class:

~~~css
/* Every paragraph gets this color. */
p {
    color: #30382f;
}

/* Only paragraphs with this class get this extra spacing. */
.garden-caption {
    margin-top: 0.25rem;
}
~~~

~~~html
<p class="garden-caption">A note beside the seed shelf.</p>
<p>This paragraph has no garden-caption class.</p>
~~~

Both paragraphs receive the `p` rule, but only the first receives the `.garden-caption` rule.

## Class versus ID

Use a class when a style or role can be shared by several elements. Use an `id` when one unique element needs a name, often as a link destination:

~~~html
<a href="#hours">See opening hours</a>

<section id="hours" class="garden-section">
    <h2>Opening hours</h2>
    <p>Saturday, 9:00 to 15:00.</p>
</section>

<section class="garden-section">
    <h2>How to help</h2>
    <p>Join a weekend cleanup.</p>
</section>
~~~

Both sections share the `garden-section` class. Only the first section has the `hours` ID, so the link has one clear destination.

## Classes can also help scripts find elements

CSS is a common use for classes. JavaScript can also select elements with a matching class and respond to them. You will learn the scripting details later. For now, notice that the same class labels the related elements:

~~~html
<p class="plant-card">Mint prefers regular watering.</p>
<p class="plant-card">Rosemary likes bright light.</p>
~~~

~~~javascript
const plantCards = document.querySelectorAll(".plant-card");
~~~

The selector starts with a dot because it is looking for the class named `plant-card`.

## Common mistakes

- Writing `class=".notice"` instead of `class="notice"`.
- Forgetting the dot in the CSS class selector: `.notice` selects the class, while `notice` selects an element named `<notice>`.
- Using a comma between class names in HTML. Separate class names with spaces.
- Typing different spelling or letter case in the HTML and CSS.
- Expecting a class name to appear as visible text on the page.
- Giving unrelated elements the same class just because they look similar today.
- Creating new class names for every repeated card instead of reusing one class.
- Putting styles directly in every element when one class rule can style them together.

## Exercises

1. Add the class `page-title` to a heading and write a CSS rule that changes its color.
2. Give three paragraph elements the class `garden-note` and apply the same text style to all of them.
3. Use the same class on a heading, a paragraph, and a link. Confirm that all three match the selector.
4. Add a class to a `<span>` inside a sentence and style only those words.
5. Give one article two classes, `place-card` and `featured`, then write a rule for each class.
6. Write a selector that applies only when an element has both `notice` and `urgent` classes.
7. Correct the mismatch between `class="visitTip"` and the `.visit-tip` CSS selector.
8. Add a class to a section and an `id` to only one section. Link to the ID from the page navigation.
9. Which selector changes every paragraph: `p` or `.garden-note`? Which selector changes only elements with a matching class?
10. Rename `green-text` to a class name that describes the text's role instead of its color.

## Coding challenges

### Challenge 1 - Build a reusable notice set

Create three notices for a community garden. Give them all the class `notice`. Add a second class to one urgent notice and style that combination separately.

### Challenge 2 - Create a mixed-element theme

Apply one class named `garden-accent` to a heading, a paragraph, and a link. Give all three a shared accent color, then add a separate class to the link for extra padding.

### Challenge 3 - Make a small class library

Create reusable classes named `card`, `muted-text`, `highlight`, and `page-heading`. Use each class on at least two suitable elements. Keep the class names lowercase and descriptive.

### Challenge 4 - Repair a stylesheet

Start with this HTML and CSS. Find why the class style does not apply, correct it, and add a second class for the highlighted message:

~~~html
<p class="garden-note">The seed table is beside the entrance.</p>
~~~

~~~css
garden-note {
    color: #315b48;
}
~~~

### Challenge 5 - Separate shared and unique styles

Create two sections that share a class called `information-panel`. Give the second section a unique class called `important-panel`. Put shared styles in one CSS rule and the extra style in another.

### Challenge 6 - Class-based reading card

Build a reading card with a heading, description, and link. Use one shared card class, a class for supporting text, and a class for the action link. Reuse the card class on a second card.

## Quick review

- Add a class name in HTML with the `class` attribute.
- Start a CSS class selector with a dot, such as `.garden-note`.
- Reuse a class on as many suitable elements as needed.
- Put multiple class names in one attribute, separated by spaces.
- Class names are case-sensitive, so match their spelling in HTML and CSS.
- Use a class for shared styles and an ID for one unique target.
- JavaScript can also select elements by class, but CSS is the focus of this chapter.

| [Previous: Group Related Content with HTML Div Containers](043-group-related-content-with-html-div-containers.md) | [Next: Name Unique Page Destinations with HTML IDs](045-name-unique-page-destinations-with-html-ids.md) |
| --- | ---: |

## References

- [class global attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/class)
