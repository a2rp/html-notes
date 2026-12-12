| [Previous: Build a City Nature Walks Landing Page](046-build-a-city-nature-walks-landing-page.md) | [Next: Make Clear Actions with HTML Buttons](048-make-clear-actions-with-html-buttons.md) |
| --- | ---: |

# 047 - Set Shared Behavior with HTML Global Attributes

**Main idea:** Use global attributes to give HTML elements shared names, extra information, visibility rules, text direction, and simple editing behavior.

**Prerequisites:** Chapters 001 to 046

## What is a global attribute?

An attribute adds information or behavior to an HTML element. Some attributes are made for particular elements. For example, `href` belongs on a link and `src` belongs on an image.

A global attribute can be written on many different HTML elements. Its effect depends on the attribute and the element.

~~~html
<h1 class="page-title">Garden Notes</h1>
<p class="page-title">A shared class name can label different elements.</p>
~~~

Both elements can have a `class`. The browser does not display the attribute name or value as page text. CSS or JavaScript can use the value later.

## Use class to label related elements

Use `class` when multiple elements belong to the same group. Separate multiple class names with spaces.

~~~html
<article class="note-card featured">
    <h2 class="note-title">Plant in the morning</h2>
    <p class="note-copy featured">Cool soil helps new plants settle in.</p>
</article>
~~~

CSS can select one class or a combination of classes:

~~~css
.note-card {
    border: 1px solid #9aab8c;
    padding: 1rem;
}

.featured {
    background-color: #eef4e7;
}

.note-card.featured {
    border-width: 3px;
}
~~~

Class values can be reused. A class is not a secret and does not create a visual style by itself.

## Use id to name one element

Use `id` when one element needs a unique name on the page. An ID can identify a section for a link or let CSS or JavaScript find one specific element.

~~~html
<nav aria-label="Page contents">
    <a href="#watering">Watering</a>
    <a href="#sunlight">Sunlight</a>
</nav>

<section id="watering">
    <h2>Watering</h2>
    <p>Check the soil before adding water.</p>
</section>

<section id="sunlight">
    <h2>Sunlight</h2>
    <p>Notice how much direct sun reaches the bed.</p>
</section>
~~~

An ID should be unique in the document. Do not put `#` in the attribute value. The `#` is used in a link or CSS selector:

~~~html
<p id="visit-note">Bring a reusable water bottle.</p>
<a href="#visit-note">Read the visit note</a>
~~~

~~~css
#visit-note {
    font-weight: bold;
}
~~~

Use a class for a group of elements and an ID for one unique target.

## Add a short description with title

The `title` attribute can provide extra advisory information. A browser may show it in a small tooltip when a pointer rests over an element.

~~~html
<abbr title="HyperText Markup Language">HTML</abbr>
<p title="This note was updated on Monday">Latest garden note</p>
~~~

Do not put essential instructions only in a `title`. Touchscreen users may not see a tooltip, and keyboard or screen reader support can vary. Put important information in visible page text.

## Set the language with lang

The `lang` attribute identifies the language of text. Set the main page language on the `html` element so browsers and assistive technology can interpret the page more accurately.

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>Garden Notes</title>
    </head>
    <body>
        <p>Welcome to the community garden.</p>
        <p lang="es">Bienvenidos al jardín comunitario.</p>
    </body>
</html>
~~~

The second paragraph has its own language because it is written in Spanish. Use the correct language tag for the text instead of guessing from the reader's location.

## Choose a text direction with dir

Most English text runs from left to right. Some languages are written from right to left. The `dir` attribute accepts `ltr`, `rtl`, or `auto`.

~~~html
<p dir="ltr">This sentence begins on the left.</p>
<p dir="rtl" lang="ar">مرحبا بكم في حديقة المجتمع</p>
<p dir="auto">Let the browser choose a direction for this text.</p>
~~~

Apply direction to the smallest appropriate piece of content. Do not use `dir="rtl"` just to move a box or align a decorative icon. CSS controls layout and alignment.

## Hide content with hidden

`hidden` is a Boolean attribute. When it is present, the browser normally does not show the element.

~~~html
<p>The garden opens at 9:00.</p>
<p hidden>This reminder is not currently shown.</p>
~~~

Boolean attributes are turned on by their presence. These examples both mean the element is hidden:

~~~html
<p hidden>Hidden message</p>
<p hidden="hidden">Hidden message</p>
~~~

Writing `hidden="false"` does not turn it off. Remove the attribute to show the element. Hidden content still exists in the source, so never use `hidden` to protect passwords, private notes, or other sensitive information. A stylesheet can also change how a hidden element is displayed, so avoid overriding the browser's hidden behavior by accident.

## Store custom values with data attributes

An attribute whose name starts with `data-` can store a small custom value on an element. Use lowercase names with hyphens to make them easy to read.

~~~html
<button data-plant-name="Mint" data-bed-number="3">Show plant details</button>
<p id="plant-result">Choose the button to see the plant details.</p>
~~~

JavaScript can read those values using the element's `dataset` property. A hyphenated name becomes camel case:

~~~html
<script>
    const button = document.querySelector("button[data-plant-name]");
    const result = document.querySelector("#plant-result");

    button.addEventListener("click", () => {
        const plantName = button.dataset.plantName;
        const bedNumber = button.dataset.bedNumber;
        result.textContent = `${plantName} grows in bed ${bedNumber}.`;
    });
</script>
~~~

Here, `data-plant-name` is read as `dataset.plantName`, and `data-bed-number` is read as `dataset.bedNumber`. Data attributes do not create a visible label or behavior on their own. They are not a safe place for private data.

## Let a visitor edit text with contenteditable

`contenteditable` lets a visitor edit the content of an element in the current browser page.

~~~html
<p contenteditable="true">Click this sentence and try changing it.</p>
<p contenteditable="false">This sentence is not editable.</p>
~~~

The edits are temporary. Reloading the page normally restores the original HTML unless a script saves the changes somewhere. Do not present this as a saved document unless you build a separate saving feature.

## Set a spelling preference with spellcheck

`spellcheck` hints whether the browser should check text that a visitor can edit or enter. Browser behavior can vary.

~~~html
<label for="garden-message">Message for the garden team</label>
<textarea id="garden-message" spellcheck="true">Please water the seedlings.</textarea>

<label for="plant-code">Plant code</label>
<input id="plant-code" type="text" spellcheck="false" value="MX-204">
~~~

Use spelling checks for ordinary writing. A code, username, or short identifier may not be a word, so checking it can create distracting suggestions.

## Keep selected text unchanged with translate

Translation tools may translate page text. Set `translate="no"` on a name, product label, or code that should stay the same.

~~~html
<p>Our garden project is called <span translate="no">Wayside Atlas</span>.</p>
<p>Type the command <code translate="no">git status</code> exactly as shown.</p>
~~~

Use `translate="yes"` when a piece of text should be translated, including inside a part of the page marked not to translate. This attribute is a hint to translation tools, not a guarantee that every tool will behave identically.

~~~html
<section translate="no">
    <h2>Wayside Atlas</h2>
    <p translate="yes">A place to learn the names of local plants.</p>
</section>
~~~

## Add keyboard focus with tabindex

Most links, buttons, and form controls can already receive keyboard focus. `tabindex="0"` can add an element to the normal keyboard tab order when there is a good reason.

~~~html
<section tabindex="0" aria-label="Garden schedule">
    <h2>This schedule section can receive focus</h2>
    <p>Use the Tab key to move to it.</p>
</section>
~~~

`tabindex="-1"` allows an element to receive focus through a script or link without adding it to the normal Tab sequence. Avoid positive values such as `tabindex="1"`. They create a custom order that can become confusing when the page changes. Do not make plain text focusable unless keyboard users gain a clear benefit.

## Mark draggable content with draggable

The `draggable` attribute can tell the browser that an element may be dragged with a pointer. It accepts `true` or `false` and does not build a complete drag-and-drop feature by itself.

~~~html
<p draggable="true">This garden label can be dragged.</p>
<p draggable="false">Keep this instruction in place.</p>
~~~

A useful drag-and-drop interaction also needs code to handle the drag and drop events. It should have an accessible keyboard alternative too. Native HTML links and images may already have browser drag behavior, so set this attribute only when you need a deliberate interaction.

## Compare global and element-specific attributes

Global attributes can be shared across many elements. An element-specific attribute only makes sense on certain elements.

~~~html
<h2 id="opening-hours" class="section-title" title="Updated this week">Opening hours</h2>
<a href="#opening-hours" class="text-link">Jump to opening hours</a>
<img src="garden-map.png" alt="A map of the garden" class="map-image">
~~~

Here, `id`, `class`, and `title` can be used on many elements. `href` belongs on a link, while `src` and `alt` belong on an image. An attribute being global does not mean every value is useful on every element.

## Common mistakes

- Repeating the same ID on multiple elements.
- Putting `#` inside an ID value instead of only in the link fragment or CSS selector.
- Writing `hidden="false"` and expecting the element to appear.
- Treating a `data-*` value as private or as visible page content.
- Expecting `contenteditable` changes to remain after reloading.
- Using `title` as the only place for important instructions.
- Adding positive `tabindex` values to rearrange the keyboard order.
- Assuming `draggable="true"` creates a full drag-and-drop feature by itself.
- Using `dir` to control page layout instead of language direction.

## Exercises

1. Add the class `garden-card` to three different elements in a page.
2. Give the main heading the ID `page-heading` and write a link that jumps to it.
3. Fix two sections that incorrectly share the same ID by giving each a unique value.
4. Add a `title` to an abbreviation, then write the same explanation as visible text nearby.
5. Set the page language to English and mark one Spanish paragraph with its own language.
6. Add an Arabic greeting with the correct text direction.
7. Hide a reminder with `hidden`, then explain why `hidden="false"` still hides it.
8. Add `data-room="north-bed"` to a button and identify the matching `dataset` property name.
9. Make one paragraph editable and another paragraph non-editable.
10. Turn spelling checks on for a message field and off for a short plant code.
11. Mark a product name as not to be translated.
12. Explain why a normal button should not need a custom `tabindex` value.
13. Add a draggable label and describe what extra work is needed for a complete drag-and-drop interaction.
14. Identify which attributes in a sample page are global and which belong to a specific element.

## Coding challenges

### Challenge 1 - Garden information board

Create a page with three garden sections. Give each section a reusable class and a unique ID. Add a contents menu with a link to each section. Include one visible `title` example, but keep all important instructions in the page text.

### Challenge 2 - Language-aware welcome page

Set the document language on the `html` element. Add an English welcome, a Spanish translation, and a right-to-left greeting in its own paragraph. Add a short visible label that tells readers which language each greeting uses.

### Challenge 3 - Reveal a plant detail

Create a button with `data-plant-name` and `data-location` attributes. Add an empty result paragraph with a unique ID. Write JavaScript that reads the values from `dataset` and displays a sentence with `textContent` after the button is clicked.

### Challenge 4 - Editable event note

Add an editable paragraph for a temporary event note, a non-editable paragraph for a fixed notice, and a message field with spelling checks enabled. Write a note below them that explains these edits are not saved after a page reload.

### Challenge 5 - Accessible attribute review

Build a small page with a heading, two links, a form field, and one informational section. Use classes for repeated styling, IDs for unique link destinations, and natural keyboard focus. Review the page and remove any unnecessary positive `tabindex`, hidden instructions, or duplicate IDs.

## Quick review

- A global attribute can be used on many different HTML elements.
- `class` labels a reusable group, while `id` names one unique element.
- `title` adds advisory information and should not hold essential instructions.
- `lang` identifies language and `dir` identifies text direction.
- `hidden` hides content while it remains in the HTML source.
- `data-*` stores custom values that JavaScript can read through `dataset`.
- `contenteditable` allows temporary editing in the browser.
- `spellcheck` and `translate` provide hints to browsers and related tools.
- Use `tabindex` carefully and do not create a confusing keyboard order.
- `draggable` enables pointer dragging but does not implement a full interaction.

| [Previous: Build a City Nature Walks Landing Page](046-build-a-city-nature-walks-landing-page.md) | [Next: Make Clear Actions with HTML Buttons](048-make-clear-actions-with-html-buttons.md) |
| --- | ---: |

## References

- [Global attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes)
