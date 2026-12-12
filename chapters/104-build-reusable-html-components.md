| [Previous: Explore and Update the DOM Tree](103-explore-and-update-the-dom-tree.md) | [Next: Protect Pages with Practical HTML Security](105-protect-pages-with-practical-html-security.md) |
| --- | ---: |

# 104 - Build Reusable HTML Components

**Main idea:** Combine custom elements, templates, slots, and Shadow DOM to make reusable parts of a web page.

**Prerequisites:** Chapters 001 to 103

## What a web component is

A web component is a reusable browser feature made from web platform tools. It can package markup, behavior, and styles so a page can use the same interface in several places.

Web Components commonly bring together three features:

- Custom elements let you define your own HTML tag and behavior.
- Shadow DOM gives an element an encapsulated internal tree and styles.
- The `<template>` and `<slot>` elements help prepare and fill reusable markup.

You can use one feature at a time, but they work well together. A custom element provides the tag, a template can provide its starting markup, and a shadow root can hold its internal structure and styles.

```html
<route-card>
    <strong slot="name">Cedar Loop</strong>
    <span slot="distance">4.2 km</span>
</route-card>
```

The page author uses a meaningful tag instead of copying the full internal markup for every route card.

## Create a custom element

An autonomous custom element is a class that extends `HTMLElement`. Register the class with `customElements.define()` and use its tag in HTML. The tag name must contain a hyphen so it cannot be confused with a built-in HTML element.

```js
class GreetingCard extends HTMLElement {
    connectedCallback() {
        this.textContent = "Welcome to the trail journal.";
    }
}

customElements.define("greeting-card", GreetingCard);
```

```html
<greeting-card></greeting-card>
```

The class must be registered before the browser can use it as a custom element. Put the class in a JavaScript module, or make sure a classic script runs after the markup has been parsed.

## Use the custom element lifecycle

The browser calls lifecycle callbacks at important times. `connectedCallback()` runs when an element is connected to the document. `disconnectedCallback()` runs when it is removed. These callbacks let a component set up or clean up behavior.

```js
class VisitNotice extends HTMLElement {
    connectedCallback() {
        this.textContent = "Welcome back to the visitor center.";
    }

    disconnectedCallback() {
        console.log("The visit notice was removed.");
    }
}

customElements.define("visit-notice", VisitNotice);
```

A connected callback can run again if the same element is removed and later reinserted. Avoid adding duplicate event listeners or repeating setup without checking whether it has already happened.

## Add a shadow root

`attachShadow()` creates a shadow root where a component can keep its internal markup. With `mode: "open"`, page JavaScript can inspect it through the element's `shadowRoot` property.

```js
class StatusBadge extends HTMLElement {
    constructor() {
        super();

        const shadow = this.attachShadow({ mode: "open" });
        shadow.innerHTML = `
            <style>
                span {
                    border: 1px solid currentColor;
                    border-radius: 999px;
                    padding: 0.2rem 0.6rem;
                }
            </style>
            <span><slot></slot></span>
        `;
    }
}

customElements.define("status-badge", StatusBadge);
```

```html
<status-badge>Open</status-badge>
```

The style in the shadow root applies to the component's internal `span`, not every `span` in the page. Static markup written by your own component code can be placed in `innerHTML`. Do not put untrusted user content into an HTML string.

## Learn what Shadow DOM does and does not do

The shadow tree separates a component's internal markup and style rules from the page's ordinary DOM and CSS. This can reduce accidental style conflicts. The host element remains part of the page's normal DOM.

Shadow DOM is not a security boundary. An open shadow root can be inspected and changed by page JavaScript, and users can inspect page content in browser tools. Do not put secrets in a component's markup or assume its internal data is private.

```js
const badge = document.querySelector("status-badge");
console.log(badge.shadowRoot); // The root is visible because mode is open
```

A `closed` shadow root prevents ordinary access through the host's `shadowRoot` property. It should not be treated as a way to protect sensitive information.

## Use a template for the internal markup

The `<template>` element holds markup that is not displayed while it remains inside the template. JavaScript can access its `content`, clone the nodes, and insert them when a custom element is created.

```html
<template id="notice-template">
    <style>
        article {
            border-left: 4px solid #28745a;
            padding: 1rem;
        }
    </style>
    <article>
        <h2><slot name="title">Trail notice</slot></h2>
        <p><slot>More information will appear here.</slot></p>
    </article>
</template>
```

Clone the template content into the component's shadow root:

```js
class TrailNotice extends HTMLElement {
    constructor() {
        super();

        const template = document.querySelector("#notice-template");
        const shadow = this.attachShadow({ mode: "open" });
        shadow.append(template.content.cloneNode(true));
    }
}

customElements.define("trail-notice", TrailNotice);
```

Then provide content in the page:

```html
<trail-notice>
    <span slot="title">Path closed</span>
    Check the eastern entrance before you leave.
</trail-notice>
```

The title content goes into the named slot. The sentence without a `slot` attribute goes into the default slot.

## Understand default and named slots

A `<slot>` marks a place where the component can display content supplied between its custom element tags. A slot with a `name` accepts child content whose `slot` attribute has the same value. A slot without a name is the default slot.

```html
<article>
    <h2><slot name="heading">Untitled card</slot></h2>
    <div><slot></slot></div>
    <footer><slot name="actions"></slot></footer>
</article>
```

```html
<info-card>
    <span slot="heading">Water station</span>
    <p>Refill bottles beside the north gate.</p>
    <a slot="actions" href="/map.html">View map</a>
</info-card>
```

Fallback text inside a slot appears when no matching content was supplied. The slot does not copy the supplied content. It displays the child nodes in the chosen place.

## Build a complete reusable card

This example combines a custom element, a shadow root, a slot, and a small internal style. The component's user supplies the heading and description.

```html
<template id="route-card-template">
    <style>
        article {
            border: 1px solid #82928a;
            border-radius: 0.75rem;
            padding: 1rem;
        }

        h2 {
            margin-top: 0;
        }
    </style>
    <article>
        <h2><slot name="title">Unnamed route</slot></h2>
        <p><slot>Route details are not available.</slot></p>
    </article>
</template>

<route-card>
    <span slot="title">Cedar Loop</span>
    A shaded path beside the creek.
</route-card>
```

```js
class RouteCard extends HTMLElement {
    constructor() {
        super();

        const template = document.querySelector("#route-card-template");
        const shadow = this.attachShadow({ mode: "open" });
        shadow.append(template.content.cloneNode(true));
    }
}

customElements.define("route-card", RouteCard);
```

In a real file, put the template in the document before the module that defines the class, or use a deferred/module script so it is available before the component is constructed.

## Read attributes from a component

Attributes let the page configure an element using HTML. The component can read attributes with `getAttribute()` and respond when selected attributes change.

```html
<trail-meter value="6" label="Water stops"></trail-meter>
```

```js
class TrailMeter extends HTMLElement {
    connectedCallback() {
        const value = this.getAttribute("value") ?? "0";
        const label = this.getAttribute("label") ?? "Progress";
        this.textContent = `${label}: ${value}`;
    }
}

customElements.define("trail-meter", TrailMeter);
```

Attribute values are text. Convert them before doing numeric calculations, and validate the result.

```js
const rawValue = this.getAttribute("value");
const value = Number(rawValue);

if (Number.isFinite(value)) {
    console.log(value + 1);
}
```

## React to attribute changes

List observed attribute names in `observedAttributes`. The browser calls `attributeChangedCallback()` when one of those attributes is added, changed, or removed.

The following is the complete updated `TrailMeter` definition. Use it in place of the shorter definition from the previous section. Do not register two definitions with the same tag name in one page.

```js
class TrailMeter extends HTMLElement {
    static get observedAttributes() {
        return ["value", "label"];
    }

    constructor() {
        super();
        this.attachShadow({ mode: "open" });
    }

    connectedCallback() {
        this.render();
    }

    attributeChangedCallback() {
        this.render();
    }

    render() {
        const label = this.getAttribute("label") ?? "Progress";
        const value = this.getAttribute("value") ?? "0";
        this.shadowRoot.textContent = `${label}: ${value}`;
    }
}

customElements.define("trail-meter", TrailMeter);
```

The constructor prepares the element. Keep attribute-dependent rendering in `render()` so both initial setup and later attribute changes can use it.

```js
const meter = document.querySelector("trail-meter");
meter.setAttribute("value", "7"); // Causes an observed attribute update
```

Do not set observed attributes in the constructor. Attributes may not yet be available there. Use lifecycle callbacks to respond after the browser creates or connects the element.

## Emit an event from a component

A component can communicate with the page by dispatching a custom event. Put useful event details in the `detail` property, and let the page listen on the custom element.

```js
class FavoriteButton extends HTMLElement {
    connectedCallback() {
        if (this.button) {
            return;
        }

        this.button = document.createElement("button");
        this.button.type = "button";
        this.button.textContent = "Save route";

        this.button.addEventListener("click", () => {
            this.dispatchEvent(new CustomEvent("route-favorite", {
                bubbles: true,
                detail: { routeId: this.getAttribute("route-id") },
            }));
        });

        this.append(this.button);
    }
}

customElements.define("favorite-button", FavoriteButton);
```

```html
<favorite-button route-id="cedar-loop"></favorite-button>
```

```js
document.addEventListener("route-favorite", (event) => {
    console.log(`Saved route: ${event.detail.routeId}`);
});
```

This simple example uses the regular DOM inside the custom element. A component with a shadow root can dispatch a custom event from its host element so page code has a clear event to listen for.

## Use a slot change event

The `slotchange` event runs when the assigned content of a slot changes. It can help a component respond when its supplied content is updated.

```html
<template id="tag-list-template">
    <ul><slot></slot></ul>
</template>
```

```js
class TagList extends HTMLElement {
    constructor() {
        super();
        const template = document.querySelector("#tag-list-template");
        const shadow = this.attachShadow({ mode: "open" });
        shadow.append(template.content.cloneNode(true));

        shadow.querySelector("slot").addEventListener("slotchange", (event) => {
            console.log("Assigned content changed", event.target.assignedElements());
        });
    }
}

customElements.define("tag-list", TagList);
```

Use this only when a component needs to react to supplied content changes. Simple display does not need a slot event listener.

## Understand custom element names and registration

Custom element names must contain a hyphen, such as `<route-card>` or `<trail-notice>`. Names that do not include a hyphen are reserved for built-in HTML elements. Each custom element name can be registered only once in a page's custom element registry.

```js
customElements.define("route-card", RouteCard);

if (!customElements.get("route-card")) {
    customElements.define("route-card", RouteCard);
}
```

The check is useful when separate scripts might try to register the same component. In a small page with one definition, a single `define()` call is enough.

## Keep component behavior accessible

A custom element should still use semantic HTML and accessible names. A custom tag does not automatically act like a button, heading, or form control. Use the correct built-in elements inside it, provide labels, and make interactive controls keyboard operable.

```html
<template id="expandable-template">
    <section>
        <h2><slot name="title">Details</slot></h2>
        <button type="button" aria-expanded="false">Show details</button>
        <div hidden><slot></slot></div>
    </section>
</template>
```

Do not use a custom tag as a shortcut for correct semantics. Custom elements can contain native controls, but their behavior and accessible interaction still need to be designed deliberately.

## Know when to make a component

Make a custom element when an interface has a clear reusable purpose and benefits from a consistent tag, behavior, or encapsulated style. A small page with one simple paragraph may not need a custom element.

```text
Useful component: a route card reused across several pages
Possibly too much: a custom element used once for one short sentence
```

Start with the smallest useful component. Add attributes, slots, events, and a shadow root only when the interface benefits from them.

## Common mistakes

- Defining a custom element name without a hyphen.
- Forgetting to register a class with `customElements.define()`.
- Registering the same custom element name more than once.
- Expecting a custom element to have built-in button or heading behavior.
- Forgetting to clone `template.content` before inserting it.
- Putting a named child in a slot without matching its `slot` value.
- Expecting page CSS to select internal shadow tree elements normally.
- Treating Shadow DOM as a place to store secret values.
- Reading an attribute as a number without converting and validating it.
- Updating attributes without listing them in `observedAttributes` when a callback is needed.
- Adding duplicate listeners when a component reconnects.
- Assuming custom elements are automatically accessible.

## Exercises

1. What problem can reusable web components help solve?
2. Name the three main technologies commonly used to build web components.
3. Why does a custom element name need a hyphen?
4. Which class should an autonomous custom element extend?
5. Which method registers a custom element with the browser?
6. When does `connectedCallback()` run?
7. What is a shadow root used for?
8. What does `mode: "open"` allow page JavaScript to do?
9. Does Shadow DOM protect secret data from visitors?
10. Does a `<template>` display its contents before they are cloned and inserted?
11. What is the purpose of a `<slot>`?
12. How does a named slot match child content?
13. Where does child content without a `slot` attribute go?
14. What kind of value does `getAttribute()` return?
15. Why should an attribute value be validated before using it as a number?
16. What does `observedAttributes` list?
17. Which callback runs when an observed attribute changes?
18. How can a custom element send a custom event to the page?
19. What does the `slotchange` event tell a component?
20. Why should a custom component still use semantic HTML and accessible controls?

## Coding challenges

### Challenge 1 - Create a welcome component

Define a `<welcome-panel>` custom element that displays a heading and a short message. Use `connectedCallback()` and register the element once. Place it twice on a page with different supplied text.

### Challenge 2 - Build a slotted route card

Create a `<route-card>` with a shadow root and internal styles. Add named slots for a title and action, plus a default slot for the description. Supply different route content from HTML.

### Challenge 3 - Make a configurable status badge

Create a `<status-badge>` that reads a `label` attribute and updates when the attribute changes. List the attribute in `observedAttributes`, provide a fallback label, and use text rather than parsing user values as markup.

### Challenge 4 - Dispatch a component event

Create a `<save-control>` with a native button inside. When clicked, dispatch a bubbling `saved-item` custom event with an item ID in `detail`. Listen for it from a parent element and display the saved ID.

### Challenge 5 - Render a card from a template

Create a template for a small trail card. Define a custom element that clones the template into a shadow root. Use slots for visitor-supplied content and add a fallback title and description.

## Quick review

- Web components combine browser APIs for reusable custom interface parts.
- Custom elements use a class, a hyphenated tag name, and `customElements.define()`.
- Lifecycle callbacks let an element respond to connection and attribute changes.
- Shadow DOM can scope internal structure and styles, but it is not a security boundary.
- Templates hold reusable markup, and slots place content supplied by the page.
- Use semantic HTML and accessible controls inside custom components.
- Add only the features a component needs.

| [Previous: Explore and Update the DOM Tree](103-explore-and-update-the-dom-tree.md) | [Next: Protect Pages with Practical HTML Security](105-protect-pages-with-practical-html-security.md) |
| --- | ---: |

## References

- [Web Components](https://developer.mozilla.org/en-US/docs/Web/API/Web_components)
