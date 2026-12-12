| [Previous: Check Color Contrast for Readable Content](095-check-color-contrast-for-readable-content.md) | [Next: Request a Location with Care](097-request-a-location-with-care.md) |
| --- | ---: |

# 096 - Use Browser APIs to Add Web Features

**Main idea:** A browser API is a set of features that JavaScript can use to work with the browser, the current page, or selected device capabilities.

**Prerequisites:** Chapters 001 to 095

## What an API is

API means Application Programming Interface. Think of it as a clear set of controls that one piece of software offers to another. You use the controls that are documented for you instead of needing to know how the software works internally.

A Web API is an interface for using a web feature. The browser provides many APIs, and JavaScript calls them. HTML supplies the page structure and controls, while CSS styles those controls.

```text
HTML        describes the page and its controls
CSS         styles the page
JavaScript  responds to visitors and calls APIs
Browser API gives JavaScript access to a browser feature
```

For example, HTML can provide a button, JavaScript can listen for its click, and the Geolocation API can ask the browser for the visitor's location after they choose to request it.

## A tiny API example

The DOM API lets JavaScript find and update elements in the current document. The document object represents the loaded page. Its `querySelector()` method finds an element, and the element's `textContent` property contains its text.

```html
<p id="message">The page is ready.</p>
<button id="change-message" type="button">Show a message</button>

<script>
    const message = document.querySelector("#message");
    const button = document.querySelector("#change-message");

    button.addEventListener("click", () => {
        message.textContent = "The button called the DOM API.";
    });
</script>
```

In this example:

- `document` is an object provided by the browser.
- `querySelector()` and `addEventListener()` are methods.
- `textContent` is a property.
- The click event tells the browser when the visitor activates the button.

The DOM API is one browser API. The browser has many other APIs for storage, network requests, graphics, media, location, and more.

## JavaScript is not the same thing as a browser API

JavaScript is the programming language. Browser APIs are extra features that browsers expose to JavaScript. You can use JavaScript without touching a browser API, such as when you add two numbers. You call a browser API when you use `document`, `localStorage`, `fetch()`, or another browser-provided feature.

```js
// JavaScript language feature
const total = 4 + 6;

// Browser API call
const heading = document.querySelector("h1");
```

The `document` object is available in a browser page, but it is not a built-in part of the JavaScript language itself. Other JavaScript environments may not have a web page or a `document` object.

## Browser APIs and third-party APIs

Browser APIs are provided by the browser. Examples include the DOM, Fetch, Web Storage, Geolocation, Canvas, and media APIs. You can often access them from a page's JavaScript, subject to browser support, security rules, and user permissions.

A third-party API is provided by a separate service. A weather service, a map provider, or a video platform might let your application request its data. These APIs can require an account, a network request, a key, or user sign-in. Follow the provider's setup and terms.

```text
Browser API:
    Your page -> Browser feature

Third-party API:
    Your page -> Internet request -> Another service
```

Do not put private server secrets in frontend JavaScript. Code sent to a browser can be inspected by visitors. A private API key belongs on a protected server, not in an HTML file or public script.

## Common parts of an API

An API often provides objects, properties, methods, events, and data:

| Part | What it represents | Example |
| --- | --- | --- |
| Object | A feature or item you can work with | `document` |
| Property | A value belonging to an object | `element.textContent` |
| Method | An action an object can perform | `document.querySelector()` |
| Event | Something that happened | `click`, `input`, or `load` |
| Callback | A function to run later | A click handler |
| Result | Data returned by an operation | A response from `fetch()` |

Not every API looks exactly alike. Some return a value immediately, some report an event later, and others return a Promise that eventually succeeds or fails.

## APIs can work asynchronously

Some browser operations take time. A request may need to reach a server, or the browser may need to ask for location. If JavaScript waited synchronously for every slow task, the page could stop responding. Asynchronous APIs let the page continue working while the operation is in progress.

The Fetch API returns a Promise. The `async` and `await` syntax lets you write Promise-based code in a readable order:

```js
async function loadNotice() {
    const message = document.querySelector("#message");

    try {
        const response = await fetch("/notices/today.json");

        if (!response.ok) {
            throw new Error("The notice could not be loaded.");
        }

        const notice = await response.json();
        message.textContent = notice.text;
    } catch (error) {
        message.textContent = "The notice is unavailable right now.";
    }
}

loadNotice();
```

This request expects your site to provide `/notices/today.json`. A real service may use a different address and response format. Always handle network errors and unsuccessful responses.

## Save a small preference with Web Storage

The Web Storage API provides `localStorage` and `sessionStorage`. Both store strings as key-value pairs for the current site origin. `localStorage` normally stays after the browser is closed. `sessionStorage` is limited to a browsing tab and is cleared when that tab's page session ends.

Use `setItem()`, `getItem()`, and `removeItem()` to work with stored values:

```html
<label>
    <input id="quiet-mode" type="checkbox">
    Use quiet mode
</label>
<p id="preference-status" aria-live="polite"></p>

<script>
    const quietMode = document.querySelector("#quiet-mode");
    const status = document.querySelector("#preference-status");
    const savedPreference = localStorage.getItem("quiet-mode");

    quietMode.checked = savedPreference === "yes";

    quietMode.addEventListener("change", () => {
        const value = quietMode.checked ? "yes" : "no";
        localStorage.setItem("quiet-mode", value);
        status.textContent = "Your preference was saved in this browser.";
    });
</script>
```

Storage can be unavailable or restricted in some situations. Do not put passwords, payment data, or other secrets in `localStorage`. Stored values are not automatically trusted when you read them back.

## Request a location only after a visitor chooses

The Geolocation API can request the device's location. Location is sensitive information, so explain why it is needed and let the visitor start the request. The browser may ask for permission. Geolocation generally requires a secure context such as HTTPS, with localhost available for local development.

```html
<button id="find-location" type="button">Show my coordinates</button>
<p id="location-result" aria-live="polite">
    Your coordinates will appear here after you request them.
</p>

<script>
    const locationButton = document.querySelector("#find-location");
    const locationResult = document.querySelector("#location-result");

    locationButton.addEventListener("click", () => {
        if (!navigator.geolocation) {
            locationResult.textContent = "Location is not available in this browser.";
            return;
        }

        locationResult.textContent = "Waiting for location permission...";

        navigator.geolocation.getCurrentPosition(
            (position) => {
                const { latitude, longitude } = position.coords;
                locationResult.textContent =
                    `Latitude: ${latitude}, longitude: ${longitude}`;
            },
            () => {
                locationResult.textContent =
                    "Location was not shared or could not be found.";
            },
            { timeout: 10000 },
        );
    });
</script>
```

The browser might deny the request, the visitor might decline, or a device might not return a location. Give a helpful message for each failure and do not repeatedly ask without a clear reason.

## Draw with the Canvas API

HTML creates a canvas area. JavaScript uses the Canvas API to draw inside it. Add text fallback inside the element for browsers or situations where the drawing cannot be used.

```html
<canvas id="weather-mark" width="180" height="100">
    A yellow sun appears above a blue horizon.
</canvas>

<script>
    const canvas = document.querySelector("#weather-mark");
    const context = canvas.getContext("2d");

    if (context) {
        context.fillStyle = "#1769aa";
        context.fillRect(0, 60, 180, 40);

        context.beginPath();
        context.arc(90, 42, 22, 0, Math.PI * 2);
        context.fillStyle = "#f4bd32";
        context.fill();
    }
</script>
```

The HTML `width` and `height` attributes set the drawing surface dimensions. CSS can resize the canvas on screen, but the drawing surface and displayed size are different settings.

## Use events to connect a page with an API

Many APIs use events. The event handler runs when something happens, such as a visitor clicking a button or a media element reaching the end of a video.

```html
<video id="lesson-video" controls>
    <source src="lesson.mp4" type="video/mp4">
    Your browser cannot play this video.
</video>
<p id="video-status" aria-live="polite">The lesson has not finished.</p>

<script>
    const video = document.querySelector("#lesson-video");
    const status = document.querySelector("#video-status");

    video.addEventListener("ended", () => {
        status.textContent = "The lesson has finished.";
    });
</script>
```

The `<video>` element is HTML. Its playback features are exposed to JavaScript through browser APIs. A video event lets the page respond when playback ends.

## Know that APIs have limits

An API may not exist in every browser, may need permission, or may be blocked by the page's security settings. It can also fail because a device is offline, a server is unavailable, or the visitor cancels an action.

Check that an optional feature exists before calling it:

```js
if ("geolocation" in navigator) {
    // The browser exposes the Geolocation API.
} else {
    // Offer a manual way to enter a location.
}
```

Feature detection checks for the capability your code needs. It is usually more useful than guessing which browser someone uses. Still handle errors after the check because an available API can fail during use.

## Use APIs respectfully and safely

- Ask for sensitive permissions only when the feature needs them.
- Explain what data a feature will use and why.
- Keep a manual alternative when a feature is unavailable or declined.
- Handle errors and show a useful message instead of leaving a blank page.
- Avoid collecting more data than the feature needs.
- Do not expose private keys or secrets in frontend code.
- Check that an API is supported in the browsers your visitors use.
- Use secure connections for APIs that require a secure context.
- Make important results available as text, not only as a drawing, sound, or color.

## Common mistakes

- Calling a browser API an HTML tag. An API is a programming interface, not an element.
- Thinking browser APIs are part of the JavaScript language itself.
- Assuming every browser supports every API in the same way.
- Calling a sensitive feature before explaining it to the visitor.
- Assuming a permission prompt means the visitor must agree.
- Skipping error handling because a feature worked on one computer.
- Treating `localStorage` as secure storage for secrets.
- Putting a private third-party service key in a public JavaScript file.
- Forgetting a fallback when a browser feature is missing.
- Displaying important canvas information only as pixels with no text alternative.

## Exercises

1. Expand the letters in API.
2. In your own words, explain what a Web API lets JavaScript do.
3. Which language calls browser APIs in the examples in this chapter?
4. Is `document.querySelector()` an HTML element or a browser API method?
5. Name two common parts of an API and give one example of each.
6. What is one difference between a browser API and a third-party API?
7. Which API can save a small preference in the browser?
8. Which browser storage option normally remains after a browser is closed?
9. Why should a page check for `navigator.geolocation` before using it?
10. Why should a location request start after the visitor activates a control?
11. Give two reasons a location request might not return coordinates.
12. What does the Canvas API use an HTML `<canvas>` element for?
13. Why should a canvas drawing have a text alternative when its information matters?
14. What does an event handler do?
15. Why might a network request use `async` and `await`?
16. What should a page do if a feature is not supported by the browser?
17. Why should API code include error handling?
18. Why is `localStorage` not a suitable place for a password?
19. Should a private service key be placed in client-side JavaScript? Explain.
20. Name three ways to make an API-powered feature more respectful of visitors.

## Coding challenges

### Challenge 1 - Create a browser capability card

Build a page with three feature cards for location, local storage, and canvas drawing. Use HTML for the structure and JavaScript feature checks to show whether each capability is available. Include a useful fallback message.

### Challenge 2 - Save a display preference

Add a checkbox that switches a page between two display modes. Save the selected mode with `localStorage`, restore it when the page loads, and handle a storage error with a visible message.

### Challenge 3 - Make a permission-aware location button

Create a button that requests location only after activation. Check browser support, display coordinates when provided, and show a clear message when permission is declined or the request fails.

### Challenge 4 - Draw a simple status graphic

Create a `<canvas>` and draw a simple progress bar with JavaScript. Add text inside the canvas as fallback content and show the same progress in normal HTML text.

### Challenge 5 - Compare browser and service APIs

Create a short HTML page that explains one browser API and one third-party API you might use in a real site. For each, list the data it handles, a possible failure, and a fallback. Do not include a real secret key.

## Quick review

- API means Application Programming Interface.
- Browser APIs provide features that JavaScript can use in a browser.
- HTML structures controls, CSS styles them, and JavaScript can call APIs in response to events.
- APIs expose objects, properties, methods, events, and results.
- Browser APIs and third-party service APIs have different providers and setup needs.
- Check for support, handle errors, and provide a fallback.
- Explain sensitive features and request permission only when needed.
- Keep private keys and sensitive data out of public frontend code.

| [Previous: Check Color Contrast for Readable Content](095-check-color-contrast-for-readable-content.md) | [Next: Request a Location with Care](097-request-a-location-with-care.md) |
| --- | ---: |

## References

- [Web APIs](https://developer.mozilla.org/en-US/docs/Web/API)
