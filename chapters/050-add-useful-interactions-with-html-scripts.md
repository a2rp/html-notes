| [Previous: Show Another Page with HTML Iframes](049-show-another-page-with-html-iframes.md) | [Next: Point to the Right Files with HTML Paths](051-point-to-the-right-files-with-html-paths.md) |
| --- | ---: |

# 050 - Add Useful Interactions with HTML Scripts

**Main idea:** Use the `<script>` element to add JavaScript to a page, then let that script respond to events and update the page's content or behavior.

**Prerequisites:** Chapters 001 to 049

## What is a script?

HTML describes the page content and structure. JavaScript can respond to actions and update what a visitor sees. The HTML `<script>` element connects JavaScript to an HTML document.

A script can be written inside the HTML file or loaded from a separate JavaScript file.

~~~html
<script>
    document.querySelector("#welcome").textContent = "Welcome to the garden!";
</script>
~~~

This code finds the element with the ID `welcome` and changes its text. The element must exist in the document before the code runs.

## Run a small inline script

An inline script is written between the opening and closing `<script>` tags. Here, the paragraph comes before the script, so JavaScript can find it.

~~~html
<p id="welcome">The garden is ready for visitors.</p>

<script>
    const welcomeMessage = document.querySelector("#welcome");
    welcomeMessage.textContent = "Welcome to our community garden!";
</script>
~~~

JavaScript reads the page and updates the paragraph after the browser has created it. Inline scripts can be useful for a tiny example, but a separate file is easier to organize as a page grows.

## Respond to a button click

JavaScript can wait for an event, such as a button click, and then update the page.

~~~html
<button id="hours-button" type="button">Show today's hours</button>
<p id="hours-message">Choose the button to see today's hours.</p>

<script>
    const hoursButton = document.querySelector("#hours-button");
    const hoursMessage = document.querySelector("#hours-message");

    hoursButton.addEventListener("click", () => {
        hoursMessage.textContent = "The garden is open from 9:00 to 12:00.";
    });
</script>
~~~

The `addEventListener()` method connects the click event to a function. The function runs when the visitor activates the button. The button has `type="button"` so that it will not submit a form if you later place it inside one.

## Keep track of a changing value

A script can remember a value and update the page each time a button is activated.

~~~html
<p>Seeds planted: <span id="seed-count">0</span></p>
<button id="plant-seed" type="button">Plant one seed</button>

<script>
    let seedCount = 0;
    const seedCountText = document.querySelector("#seed-count");
    const plantSeedButton = document.querySelector("#plant-seed");

    plantSeedButton.addEventListener("click", () => {
        seedCount = seedCount + 1;
        seedCountText.textContent = seedCount;
    });
</script>
~~~

`let` declares a value that can change. Each click adds one to `seedCount`, then the page displays the new number.

## Change a style through a class

JavaScript can add or remove a CSS class. This keeps the visual rules in CSS and the interaction in JavaScript.

~~~html
<p id="status-message">The seed table is closed.</p>
<button id="status-button" type="button">Open the seed table</button>

<style>
    .is-open {
        background-color: #e4f0d7;
        border-left: 4px solid #426a35;
        padding: 0.75rem;
    }
</style>

<script>
    const statusMessage = document.querySelector("#status-message");
    const statusButton = document.querySelector("#status-button");

    statusButton.addEventListener("click", () => {
        statusMessage.classList.add("is-open");
        statusMessage.textContent = "The seed table is open.";
    });
</script>
~~~

You can also change a style property directly, but use classes when the visual state has several style rules or should be reusable.

~~~js
statusMessage.style.color = "#426a35";
statusMessage.style.fontWeight = "bold";
~~~

In JavaScript, CSS property names with hyphens use camel case. For example, `background-color` becomes `backgroundColor`.

## Change an element attribute

JavaScript can update an element's attributes. For an image, you could show a different file and update its alternative text at the same time.

~~~html
<img
    id="garden-photo"
    src="images/garden-before.jpg"
    alt="An empty garden bed before planting">
<button id="photo-button" type="button">Show the planted bed</button>

<script>
    const gardenPhoto = document.querySelector("#garden-photo");
    const photoButton = document.querySelector("#photo-button");

    photoButton.addEventListener("click", () => {
        gardenPhoto.src = "images/garden-after.jpg";
        gardenPhoto.alt = "A garden bed filled with young plants";
    });
</script>
~~~

Both image files need to exist at the paths used in the page. Updating the `alt` text helps the description stay accurate when the image changes.

## Put JavaScript in a separate file

An external script is JavaScript stored in a `.js` file. Use the `src` attribute to connect it to the HTML page.

~~~text
garden-page/
    index.html
    scripts/
        garden.js
~~~

In `index.html`, include the script file:

~~~html
<script src="scripts/garden.js" defer></script>
~~~

In `scripts/garden.js`, write the JavaScript without surrounding `<script>` tags:

~~~js
const notice = document.querySelector("#garden-notice");
const noticeButton = document.querySelector("#notice-button");

noticeButton.addEventListener("click", () => {
    notice.textContent = "Bring gloves for today's planting session.";
});
~~~

The `src` path is relative to the HTML file. If `garden.js` is in the wrong folder or has a different spelling, the browser cannot load it.

## Use defer when a script needs page elements

When a browser encounters a normal script in the document head, it may run the script before it has read the page body. A script that looks for an element too early can fail because that element does not exist yet.

~~~html
<head>
    <script src="scripts/garden.js" defer></script>
</head>
~~~

For an external classic script, `defer` tells the browser to download it while reading the HTML and run it after the document has been parsed. Deferred scripts run in document order.

Another simple option is to place a script near the end of the body, after the elements it needs:

~~~html
<body>
    <p id="garden-notice">Check the weather before planting.</p>
    <script src="scripts/garden.js"></script>
</body>
~~~

Choose one placement pattern and make sure the elements are available before the code tries to use them.

## Compare defer and async

Both `defer` and `async` can be used with external scripts. They affect when the browser runs the downloaded file.

| Attribute | When it runs | Useful for |
| --- | --- | --- |
| `defer` | After the HTML is parsed, keeping the order of deferred scripts | Scripts that use page elements or depend on another deferred script |
| `async` | As soon as the file finishes downloading, without preserving the order of async scripts | Independent scripts that do not rely on another script's timing |

~~~html
<script src="scripts/page-controls.js" defer></script>
<script src="scripts/independent-counter.js" async></script>
~~~

Do not use `async` for scripts that need to run in a specific order. An async script may run before or after another script depending on download timing.

## Choose inline or external code

Inline scripts are useful for a short demonstration. External files help keep markup readable and let several pages share the same code.

~~~html
<!-- A short inline example -->
<script>
    console.log("The garden page is ready.");
</script>

<!-- A separate file for page behavior -->
<script src="scripts/garden.js" defer></script>
~~~

When a script element has a `src` attribute, put its code in the external file. Do not expect code between that element's tags to run as a second script.

~~~html
<script src="scripts/garden.js">
    // Put this code in garden.js instead.
    console.log("This inline code will not run here.");
</script>
~~~

For a normal JavaScript script, you do not need to write `type="text/javascript"`. The browser already treats JavaScript as the default script type.

## Provide a message with noscript

The `<noscript>` element contains content for a visitor whose browser has JavaScript disabled or unavailable.

~~~html
<p id="live-message">The garden guide is ready.</p>

<script>
    document.querySelector("#live-message").textContent =
        "Interactive garden guide loaded.";
</script>

<noscript>
    <p>Interactive features need JavaScript. The visitor guide is also available as a regular page.</p>
</noscript>
~~~

Use `noscript` for a clear fallback when a feature depends on JavaScript. If important information can be shown as ordinary HTML, keep it available without a script where possible.

## Keep script content safe

Only load JavaScript you trust. A script can read and change the page, so an unknown script can do more than show a small message.

When displaying text that may come from a visitor, use `textContent` to treat it as text:

~~~js
const visitorNote = document.querySelector("#visitor-note");
visitorNote.textContent = "Thanks for sharing a note.";
~~~

Avoid putting untrusted text into `innerHTML`, because the browser may interpret it as markup. Do not put passwords, private keys, or other secrets in front-end JavaScript. Visitors can inspect code sent to their browser.

## Find common script problems

If an interaction does not work, check the basics:

1. Confirm the browser loaded the correct HTML file.
2. Check that the `src` path and JavaScript filename are spelled correctly.
3. Confirm the ID in `querySelector()` matches an element in the HTML.
4. Make sure the script runs after the element exists or uses `defer`.
5. Open the browser console and read the first error message.
6. Confirm button types and element IDs are not duplicated or mistyped.

~~~html
<!-- These names must match the selectors used in JavaScript. -->
<button id="notice-button" type="button">Show notice</button>
<p id="garden-notice">No notice is shown yet.</p>
~~~

~~~js
const noticeButton = document.querySelector("#notice-button");
const gardenNotice = document.querySelector("#garden-notice");
~~~

## Common mistakes

- Loading a script before the elements it needs, without using `defer`.
- Misspelling the JavaScript file path in `src`.
- Including `<script>` tags inside an external `.js` file.
- Mixing inline JavaScript with a `src` script element.
- Expecting JavaScript to run when a visitor has disabled it.
- Using `async` when two scripts must run in a specific order.
- Looking for an ID that is missing or spelled differently.
- Using an anchor or button ID that appears more than once.
- Using `innerHTML` for text that should not be treated as markup.
- Assuming code in the browser can keep passwords or private keys secret.

## Exercises

1. Write an inline script that changes a paragraph with the ID `garden-message`.
2. Add a button that changes a paragraph only after the button is clicked.
3. Create a counter with a starting value of zero and a button that adds one.
4. Find an element using `document.querySelector()` and store it in a `const` variable.
5. Use `textContent` to update a page message.
6. Add a CSS class to an element after a button click.
7. Change an image's `src` and its `alt` text in the same event handler.
8. Put a JavaScript file in a `scripts` folder and connect it using `src`.
9. Explain why an external script in the head often uses `defer`.
10. Choose `defer` or `async` for two scripts that depend on one another and explain your choice.
11. Add a `noscript` message that points visitors to a non-interactive guide.
12. Find a selector that uses the wrong ID and correct it.
13. Explain why a script with `src` should not also contain inline code.
14. Describe why front-end JavaScript should not contain passwords or private keys.

## Coding challenges

### Challenge 1 - Garden welcome message

Create a heading, a paragraph, and a button. Write JavaScript that replaces the paragraph text when the button is activated. Use a clear button label and `type="button"`.

### Challenge 2 - Planting counter

Build a small counter that starts at zero. Add one button to increase the number and a second button to reset it. Keep the displayed number inside a dedicated HTML element.

### Challenge 3 - Seasonal image switch

Add an image and two buttons named for two seasons. Each button should change the image `src` and `alt` text to match the selected season. Store the image files in your project and use valid paths.

### Challenge 4 - External script cleanup

Start with an HTML page that has a long inline script. Move the JavaScript into `scripts/page-actions.js`, connect it with `defer`, and confirm that the script can still find all required elements.

### Challenge 5 - Accessible garden notice

Create a notice area that begins with helpful static text. Add a button that changes the notice and applies a CSS class. Include a useful `noscript` message and make sure the page still explains where to find the full guide without JavaScript.

## Quick review

- The `<script>` element can contain JavaScript or load it using `src`.
- JavaScript can find elements and update their text, styles, attributes, and behavior.
- Use events such as `click` to run code after a visitor acts.
- Use an external `.js` file as a page grows and use `defer` when it needs parsed page elements.
- `async` scripts run when downloaded and do not preserve their order.
- `<noscript>` can offer an explanation or fallback when scripts are unavailable.
- Use `textContent` for text and only load scripts that you trust.
- Check file paths, selectors, timing, and the browser console when debugging.

| [Previous: Show Another Page with HTML Iframes](049-show-another-page-with-html-iframes.md) | [Next: Point to the Right Files with HTML Paths](051-point-to-the-right-files-with-html-paths.md) |
| --- | ---: |

## References

- [script element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script)
