| [Previous: Receive Live Updates from a Server](102-receive-live-updates-from-a-server.md) | [Next: Build Reusable HTML Components](104-build-reusable-html-components.md) |
| --- | ---: |

# 103 - Explore and Update the DOM Tree

**Main idea:** Use the Document Object Model to find, inspect, create, and update the parts of a web page with JavaScript.

**Prerequisites:** Chapters 001 to 102

## What the DOM represents

When a browser reads an HTML document, it builds an in-memory model of the page called the Document Object Model, or DOM. JavaScript uses the DOM API to inspect and change that model. The browser then reflects changes in the rendered page.

The DOM is not the HTML language and is not JavaScript itself. HTML describes the starting document. The DOM is the browser's object model for that document. JavaScript is one language that can use the DOM API.

```html
<main>
    <h1>Trail journal</h1>
    <p>Notes from the weekend walk.</p>
</main>
```

The browser represents these tags as objects connected in a tree. The `main` element is a parent of the heading and paragraph. The heading and paragraph are its children and siblings of each other.

```text
document
└── html
    ├── head
    └── body
        └── main
            ├── h1
            │   └── text: Trail journal
            └── p
                └── text: Notes from the weekend walk.
```

## Understand elements, nodes, and text

Every element is a node, but a DOM tree can contain other kinds of nodes too. Text between tags is represented by text nodes. HTML comments can be represented by comment nodes. Whitespace between elements may also create text nodes.

```html
<section>
    <!-- This comment is also represented in the DOM. -->
    <h2>Weather</h2>
</section>
```

Use `children` when you want only child elements. Use `childNodes` when you need all child nodes, including text and comment nodes. Because formatting whitespace can be a text node, `childNodes[0]` is not always the first element you intended to select.

```js
const section = document.querySelector("section");

console.log(section.children); // Child elements only
console.log(section.childNodes); // Elements, text nodes, and comments
```

## Start from the document object

The global `document` object represents the loaded page. It can find existing elements, create new ones, and provide information about the document.

```js
console.log(document.title);
console.log(document.URL);
console.log(document.body);
console.log(document.documentElement); // The html element
```

Use `document` as the starting point for selecting content anywhere in the page. Use an element as the starting point when you only want to search inside one part of the page.

## Select one matching element

`querySelector()` returns the first element that matches a CSS selector. It returns `null` if there is no match, so check the result before using it.

```html
<h1 id="page-title">Field notes</h1>
<p class="summary">Three walks recorded.</p>
```

```js
const title = document.querySelector("#page-title");
const summary = document.querySelector(".summary");
const missing = document.querySelector("#does-not-exist");

if (title) {
    console.log(title.textContent);
}

console.log(missing); // null
```

CSS selector syntax works here, including element names, classes, IDs, attributes, and combinations.

```js
const emailInput = document.querySelector('input[type="email"]');
const firstCardTitle = document.querySelector(".card h2");
const checkedOption = document.querySelector('input[name="plan"]:checked');
```

## Select several matching elements

`querySelectorAll()` returns a static `NodeList` containing all matches that existed when the method ran. It does not automatically add elements inserted later.

```html
<ul>
    <li class="route">Cedar Loop</li>
    <li class="route">Lake Path</li>
    <li class="route">Ridge Walk</li>
</ul>
```

```js
const routes = document.querySelectorAll(".route");

routes.forEach((route) => {
    console.log(route.textContent);
});
```

You can access items by index and check the number of results with `length`.

```js
console.log(routes.length); // 3
console.log(routes[0].textContent); // Cedar Loop
```

If a method you need is not available on a collection, convert it to an array:

```js
const routeArray = Array.from(routes);
const routeNames = routeArray.map((route) => route.textContent.trim());
console.log(routeNames);
```

## Compare query methods and collections

Older methods such as `getElementById()` and `getElementsByClassName()` are still available. They behave differently from selector methods, so choose a method whose result behavior you understand.

```js
const title = document.getElementById("page-title");
const routeCollection = document.getElementsByClassName("route");
const routeList = document.querySelectorAll(".route");
```

| Method | What it returns | Updates after matching elements change? |
| --- | --- | --- |
| `querySelector()` | First matching element or `null` | A new call can find the changed document |
| `querySelectorAll()` | Static `NodeList` of matches | No, it keeps its original matches |
| `getElementById()` | Element with that ID or `null` | A new call can find the changed document |
| `getElementsByClassName()` | Live `HTMLCollection` of matches | Yes, it reflects matching changes |

A live collection changes as the DOM changes. Be careful when adding or removing elements while looping over a live collection because its contents can shift during the loop.

```js
const liveRoutes = document.getElementsByClassName("route");
console.log(liveRoutes.length);

const staticRoutes = document.querySelectorAll(".route");
console.log(staticRoutes.length);
```

For most new code, `querySelector()` and `querySelectorAll()` are convenient and familiar. Use other methods when their behavior helps you.

## Move through parent and child relationships

Elements provide properties for moving around the DOM tree. The `parentElement` property gives the containing element. `children` gives child elements. `nextElementSibling` and `previousElementSibling` move between elements at the same level.

```html
<article class="entry">
    <h2 class="entry-title">Morning walk</h2>
    <p class="entry-note">Cool air near the lake.</p>
</article>
```

```js
const note = document.querySelector(".entry-note");

console.log(note.parentElement.className); // entry
console.log(note.previousElementSibling.textContent); // Morning walk
console.log(note.parentElement.children.length); // 2
```

Other useful element relationships include `firstElementChild`, `lastElementChild`, and `closest()`.

```js
const title = document.querySelector(".entry-title");

console.log(title.parentElement); // The article
console.log(title.closest("article")); // The nearest matching ancestor
console.log(title.parentElement.firstElementChild === title); // true
```

Use element-specific relationships when you mean to work with tags. `firstChild` and `nextSibling` may instead point to whitespace text nodes or comments.

## Inspect node type and content

The `nodeType` property identifies a node kind. Common values are `1` for an element, `3` for text, and `8` for a comment. Most page tasks can use element properties directly, but node types help explain why `childNodes` contains more than tags.

```js
const heading = document.querySelector("h1");

console.log(heading.nodeType); // 1, an element node
console.log(heading.nodeName); // H1
console.log(heading.textContent); // Text inside the heading
```

`textContent` reads or replaces all text inside an element, including text in descendants. It does not parse an assigned string as HTML.

```js
const status = document.querySelector("#status");
status.textContent = "Saved successfully.";
```

## Read and update attributes

Attributes describe elements in HTML, such as `href`, `alt`, `id`, and `data-*` values. Use `getAttribute()` to read an attribute, `setAttribute()` to set one, and `removeAttribute()` to remove one.

```html
<a id="map-link" href="/map.html" target="_self">Open the map</a>
```

```js
const mapLink = document.querySelector("#map-link");

console.log(mapLink.getAttribute("href")); // /map.html
mapLink.setAttribute("href", "/routes/map.html");
mapLink.setAttribute("aria-label", "Open the route map");
mapLink.removeAttribute("target");
```

Many common attributes also have corresponding element properties, such as `link.href`. Property values can be normalized by the browser. `getAttribute("href")` reads the attribute text, while `link.href` usually gives the resolved URL.

```js
console.log(mapLink.getAttribute("href")); // Relative text from the attribute
console.log(mapLink.href); // Resolved absolute URL
```

## Work with data attributes

Custom `data-*` attributes can store small pieces of information associated with an element. JavaScript can read them through the element's `dataset` property.

```html
<button class="route-button" data-route-id="cedar-loop" data-distance-km="4.2">
    View route
</button>
```

```js
const routeButton = document.querySelector(".route-button");

console.log(routeButton.dataset.routeId); // cedar-loop
console.log(routeButton.dataset.distanceKm); // "4.2"
```

Dataset values are strings. Convert a value when a calculation needs a number.

```js
const distance = Number(routeButton.dataset.distanceKm);
console.log(distance + 1); // 5.2
```

Use data attributes for small UI-related values, not as a place to hide sensitive information. Anything in a page can be inspected by a visitor.

## Change classes and inline styles

Use `classList` to add, remove, toggle, or check CSS classes. This keeps presentation rules in CSS instead of building large style strings in JavaScript.

```js
const notice = document.querySelector(".notice");

notice.classList.add("is-visible");
notice.classList.remove("is-hidden");
notice.classList.toggle("is-highlighted");
console.log(notice.classList.contains("is-visible"));
```

The second argument to `toggle()` can set the class state explicitly.

```js
const shouldShow = true;
notice.classList.toggle("is-visible", shouldShow);
```

The `style` property changes inline CSS. Property names that contain hyphens use camelCase in JavaScript.

```js
notice.style.backgroundColor = "#e8f3ff";
notice.style.borderColor = "#2764a5";
```

Prefer adding or removing a class for reusable designs. Use inline styles when a value is genuinely dynamic, such as a progress percentage.

## Create a new element

Use `document.createElement()` to make an element that is not yet in the document. Add content and attributes, then attach it to a parent.

```js
const list = document.querySelector("#route-list");
const item = document.createElement("li");

item.textContent = "Pine Ridge";
item.classList.add("route");
list.appendChild(item);
```

`append()` can add one or more nodes or text values. `prepend()` inserts content before the existing children.

```js
list.append("More routes:");
list.prepend(document.createElement("hr"));
```

You can also add an element next to another element with `before()` or `after()`.

```js
const heading = document.querySelector("#routes-heading");
const tip = document.createElement("p");

tip.textContent = "Choose a route to see its details.";
heading.after(tip);
```

## Insert elements at a chosen position

`insertBefore()` adds a node before a reference child of a parent. The reference can be `null` to add the node at the end.

```js
const list = document.querySelector("#route-list");
const firstRoute = list.firstElementChild;
const newRoute = document.createElement("li");

newRoute.textContent = "River Bend";
list.insertBefore(newRoute, firstRoute);
```

`insertAdjacentElement()` inserts an element relative to another element using one of four positions.

```js
const card = document.querySelector(".route-card");
const badge = document.createElement("span");
badge.textContent = "New";

card.insertAdjacentElement("afterbegin", badge);
```

The positions are `beforebegin`, `afterbegin`, `beforeend`, and `afterend`. The element receiving the insertion must be attached to a parent for the outside positions to make sense.

## Remove, replace, and move elements

Call `remove()` on an element to take it out of the document. Call `replaceWith()` to replace it with another node or text.

```js
const oldMessage = document.querySelector(".old-message");
oldMessage.remove();

const currentMessage = document.querySelector(".current-message");
const replacement = document.createElement("p");
replacement.textContent = "Your changes are saved.";
currentMessage.replaceWith(replacement);
```

Appending an element that is already in the DOM moves it to the new position. It does not create a second copy.

```js
const list = document.querySelector("#route-list");
const lastRoute = list.lastElementChild;
list.prepend(lastRoute); // Move the last item to the top
```

## Clone a node when you need a copy

`cloneNode()` makes a copy of a node. Pass `true` to copy its descendants too. The clone is not added to the document until you insert it.

```js
const originalCard = document.querySelector(".route-card");
const cardCopy = originalCard.cloneNode(true);

cardCopy.querySelector("h2").textContent = "New route";
document.querySelector("#card-list").append(cardCopy);
```

Cloning copies attributes, including IDs. If you insert a clone, change any IDs that would otherwise be duplicated. Event listeners added with `addEventListener()` are not copied by `cloneNode()`.

## Build several nodes with a document fragment

A `DocumentFragment` is a temporary container for nodes. Build a group inside it, then append the fragment to the page.

```js
const list = document.querySelector("#route-list");
const fragment = document.createDocumentFragment();
const routeNames = ["Cedar Loop", "Lake Path", "Ridge Walk"];

for (const name of routeNames) {
    const item = document.createElement("li");
    item.textContent = name;
    fragment.append(item);
}

list.append(fragment);
```

Appending a fragment moves its children into the page. The fragment itself does not become an extra visible wrapper element.

## Use a template for repeated markup

The `<template>` element stores HTML that is not displayed until JavaScript clones and inserts its contents. It can be convenient when repeated content has several elements.

```html
<template id="route-template">
    <article class="route-card">
        <h2></h2>
        <p></p>
    </article>
</template>

<div id="route-cards"></div>
```

```js
const template = document.querySelector("#route-template");
const container = document.querySelector("#route-cards");
const route = { name: "Cedar Loop", detail: "A shaded 4 km path." };
const card = template.content.cloneNode(true);

card.querySelector("h2").textContent = route.name;
card.querySelector("p").textContent = route.detail;
container.append(card);
```

Use `textContent` for values that come from users or other untrusted sources. Avoid putting untrusted text into `innerHTML`, which parses the string as markup and can create a security risk.

## Check whether an element is inside another

`contains()` checks whether an element is the same as or a descendant of another node. `closest()` finds the nearest ancestor, including the element itself, that matches a selector.

```js
const card = document.querySelector(".route-card");
const clickedElement = document.querySelector(".route-card button");

console.log(card.contains(clickedElement)); // true
console.log(clickedElement.closest(".route-card") === card); // true
```

These methods are useful when events happen on nested elements and the code needs to find their containing component.

## Understand when a script can find the DOM

If a script runs before its target HTML has been parsed, a selector may return `null`. One simple option is to put a classic script near the end of the body. Another is to use the `defer` attribute on an external script in the head.

```html
<head>
    <script src="main.js" defer></script>
</head>
```

`defer` lets the browser parse the document before running the external script. You can also listen for `DOMContentLoaded` when code needs to wait for the initial HTML document to be parsed.

```js
document.addEventListener("DOMContentLoaded", () => {
    const title = document.querySelector("h1");
    console.log(title?.textContent);
});
```

Do not add waiting code automatically if the script is already deferred or runs after its target elements exist.

## Avoid unsafe and fragile DOM updates

Use DOM properties and methods deliberately. `textContent` treats a string as text. `innerHTML` parses a string as HTML, which can be unsafe if that string contains untrusted content.

```js
const message = document.querySelector("#message");
const visitorText = "<img src=x onerror=alert('unsafe')>";

message.textContent = visitorText; // Displays the characters as text
```

Avoid selecting the same element repeatedly in a tight loop when storing it in a variable would be clearer. Check a selection before using it, avoid duplicate IDs, and prefer classes for elements that appear more than once.

## Common mistakes

- Thinking the DOM is the same thing as the original HTML source.
- Assuming every node is an element.
- Using `childNodes` when only child elements are needed.
- Forgetting that `querySelector()` can return `null`.
- Expecting a static `NodeList` to include elements added later.
- Changing the document while looping over a live collection without accounting for shifting items.
- Assuming `getAttribute()` and an element property always return identical values.
- Using `innerHTML` for untrusted text.
- Appending an existing element and expecting a copy instead of a move.
- Cloning elements without changing duplicate IDs.
- Expecting `cloneNode()` to copy listeners registered with `addEventListener()`.
- Running a script before its target elements exist.

## Exercises

1. What does DOM stand for?
2. What does the browser create from an HTML document?
3. How is a DOM element related to a node?
4. What is one difference between `children` and `childNodes`?
5. What does `querySelector()` return when nothing matches?
6. What does `querySelectorAll()` return?
7. Is the `NodeList` from `querySelectorAll()` live or static?
8. Which method returns a live collection by class name?
9. What does `parentElement` refer to?
10. When might `nextSibling` point to a text node instead of an element?
11. What does `textContent` do when assigned a string?
12. Which method can set an element attribute?
13. How do you read a `data-route-id` value through `dataset`?
14. Name two operations available on `classList`.
15. Which method creates a new HTML element?
16. What does `remove()` do to an element?
17. What is the difference between moving an existing node and cloning it?
18. What does `cloneNode(true)` include in its copy?
19. Why should you avoid putting untrusted text into `innerHTML`?
20. How can `defer` help a script find elements in the page?

## Coding challenges

### Challenge 1 - Create a live route list

Start with an empty list and an array of route names. Create an `li` for each route, add it with a document fragment, and display the total number of routes. Use text content for each name.

### Challenge 2 - Build a filterable card collection

Create several cards with `data-category` attributes. Add category buttons that show matching cards and hide the others by changing a CSS class. Use `querySelectorAll()` and check for missing elements before updating them.

### Challenge 3 - Make an add and remove list

Create a form that adds a user-entered item to a list and a button on each item that removes it. Add items with `createElement()` and `textContent`, and prevent the form's normal page submission.

### Challenge 4 - Render cards from a template

Create a `<template>` for a profile card. Use an array of objects to create multiple cards, fill each card's title and description, and append the completed cards to a container. Do not create duplicate IDs.

### Challenge 5 - Inspect a DOM tree

Create a nested page section with a heading, paragraph, list, and comment. Use the console to compare `children` and `childNodes`, find the nearest section with `closest()`, and report the parent and sibling elements of a selected list item.

## Quick review

- The DOM is the browser's object model of a document, organized as a tree.
- Nodes can be elements, text, or comments.
- Use selectors to find elements, and check for `null` before using a selection.
- `querySelectorAll()` returns a static list, while some older methods return live collections.
- Traverse with element properties, create with `createElement()`, and insert with methods such as `append()`.
- Use `textContent` for text and avoid inserting untrusted values with `innerHTML`.
- Use `cloneNode()` for copies and update copied IDs when needed.

| [Previous: Receive Live Updates from a Server](102-receive-live-updates-from-a-server.md) | [Next: Build Reusable HTML Components](104-build-reusable-html-components.md) |
| --- | ---: |

## References

- [Document Object Model](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)
