| [Previous: Move Items with HTML Drag and Drop](098-move-items-with-html-drag-and-drop.md) | [Next: Save Small Preferences with Web Storage](100-save-small-preferences-with-web-storage.md) |
| --- | ---: |

# 099 - Show Helpful Content with Native Popovers

**Main idea:** Use the HTML Popover API to show and hide a small content panel with built-in browser behavior and simple HTML attributes.

**Prerequisites:** Chapters 001 to 098

## What a popover is

A popover is a panel of extra content that appears above the page when a visitor activates a control. It can show quick links, short instructions, a status message, or a small set of actions.

The Popover API lets HTML connect a button to a popover. The browser handles basic opening and closing behavior, so a simple popover does not need JavaScript. The popover is non-modal: the rest of the page remains available while it is open.

```text
Button with popovertarget
        ↓
Popover with matching id
        ↓
Browser opens and closes the panel
```

Use a `<dialog>` for a modal interaction that must keep the visitor's attention until they respond. A popover does not block or disable the rest of the page.

## Make a simple popover

Add a unique `id` and the `popover` attribute to the panel. Set the button's `popovertarget` value to that same ID.

```html
<button type="button" popovertarget="trail-info">
    Trail details
</button>

<section id="trail-info" popover aria-labelledby="trail-info-title">
    <h2 id="trail-info-title">Pine Ridge Trail</h2>
    <p>The loop is 3 kilometers and usually takes about an hour.</p>
</section>
```

The panel starts hidden. Activating the button opens it, and activating the button again closes it. The browser connects the control and panel using the matching ID.

## Give the panel a useful name

Add a heading and connect it to the panel with `aria-labelledby`. This makes the panel's purpose easier to understand for people using assistive technology.

```html
<button type="button" popovertarget="hours-panel">
    Opening hours
</button>

<section id="hours-panel" popover aria-labelledby="hours-title">
    <h2 id="hours-title">Visitor center hours</h2>
    <p>Open daily from 9:00 AM to 5:00 PM.</p>
</section>
```

Use a real `<button>` to open a popover. It already supports keyboard activation and has the right behavior for an action. Avoid making a `<div>` look like a button without adding the keyboard and accessibility behavior yourself.

## Understand the default auto behavior

An empty `popover` attribute is equivalent to `popover="auto"`. An auto popover can be light-dismissed: clicking outside it or pressing Escape closes it. Opening another unrelated auto popover normally closes the one that was already open.

```html
<button type="button" popovertarget="help-panel">Help</button>
<aside id="help-panel" popover>
    <h2>Need help?</h2>
    <p>Choose a topic to find the right guide.</p>
</aside>
```

This behavior is useful for brief panels that visitors can dismiss easily. Test the page with a keyboard as well as a pointer. The `popovertarget` relationship helps the browser manage the connection between the button and popover.

## Choose what the button does

By default, a popover control button toggles its panel. The `popovertargetaction` attribute can instead make a button show or hide a panel.

```html
<button type="button" popovertarget="contact-card" popovertargetaction="show">
    Show contact details
</button>

<button type="button" popovertarget="contact-card" popovertargetaction="hide">
    Hide contact details
</button>

<section id="contact-card" popover>
    <h2>Contact the visitor center</h2>
    <p>Call the information desk before your visit.</p>
</section>
```

The supported actions are `show`, `hide`, and `toggle`. Use the default toggle when one button should open and close the same panel. Use separate show and hide actions when that makes the interface clearer.

## Use auto and manual popovers

The `auto` and `manual` values describe how the browser manages dismissal:

| Value | Outside click and Escape | Other popovers |
| --- | --- | --- |
| `popover="auto"` | Can be light-dismissed | Usually closes another unrelated auto popover |
| `popover="manual"` | Stays open until explicitly hidden | Other manual popovers can remain open |

Use `manual` when your interface needs to control exactly when a panel closes. The visitor still needs a clear close control.

```html
<button type="button" popovertarget="saved-message" popovertargetaction="show">
    Show saved message
</button>

<aside id="saved-message" popover="manual" aria-labelledby="saved-title">
    <h2 id="saved-title">Draft saved</h2>
    <p>Your notes are ready for you to continue.</p>
    <button type="button" popovertarget="saved-message" popovertargetaction="hide">
        Close message
    </button>
</aside>
```

Because an outside click does not close a manual popover, the close button is important. Do not use manual mode for a tiny panel if its persistent behavior would surprise visitors.

## Style the panel with CSS

Use the `[popover]` selector for all popover panels and `:popover-open` to style a panel only while it is shown.

```css
[popover] {
    width: min(22rem, calc(100vw - 2rem));
    padding: 1.25rem;
    color: #202124;
    background: #ffffff;
    border: 1px solid #737373;
    border-radius: 0.75rem;
    box-shadow: 0 1rem 2.5rem rgb(0 0 0 / 18%);
}

[popover]::backdrop {
    background: transparent;
}

[popover]:popover-open {
    display: grid;
    gap: 0.75rem;
}
```

A popover is placed in the browser's top layer when shown. This helps it appear above other page content and prevents many ancestor `overflow` rules from clipping it. It does not mean you should ignore layout: check its size and position on narrow screens and near the edges of the viewport.

## Position a popover with CSS

The browser controls whether the panel is open, while CSS controls its appearance and position. A simple panel can use fixed positioning and viewport-friendly offsets:

```html
<div class="account-actions">
    <button type="button" popovertarget="account-panel">Account options</button>
    <nav id="account-panel" popover aria-label="Account options">
        <a href="profile.html">Profile</a>
        <a href="preferences.html">Preferences</a>
        <a href="sign-out.html">Sign out</a>
    </nav>
</div>
```

```css
#account-panel {
    position: fixed;
    inset: auto 1rem 1rem auto;
    margin: 0;
}

#account-panel a {
    display: block;
    padding: 0.65rem;
}

#account-panel a:focus-visible,
#account-panel a:hover {
    background: #edf3fa;
}
```

This example places the panel in the lower-right corner. It does not anchor the panel beside the button. Check the position at different viewport sizes and keep the panel within the visible screen area.

## Open and close a popover with JavaScript

Use the element methods when your code needs to open a panel in response to an event or application state. A popover still needs the `popover` attribute.

```html
<button id="open-notice" type="button">Show notice</button>
<aside id="notice" popover>
    <h2>New guide available</h2>
    <p>The shoreline walk has a new route map.</p>
</aside>
```

```js
const openNotice = document.querySelector("#open-notice");
const notice = document.querySelector("#notice");

openNotice.addEventListener("click", () => {
    if (typeof notice.showPopover === "function") {
        notice.showPopover();
    }
});
```

The API also provides `hidePopover()` and `togglePopover()`. If the HTML attributes already express the interaction, prefer them. Declarative controls need less code and preserve a clear relationship in the markup.

## React to popover state changes

The `toggle` event fires after a popover changes between open and closed. It can update a nearby status message or other page state.

```html
<button type="button" popovertarget="filter-help">Filter help</button>
<aside id="filter-help" popover>
    <p>Choose a season before selecting a route.</p>
</aside>
<p id="panel-status" aria-live="polite"></p>
```

```js
const filterHelp = document.querySelector("#filter-help");
const panelStatus = document.querySelector("#panel-status");

filterHelp.addEventListener("toggle", (event) => {
    panelStatus.textContent =
        event.newState === "open" ? "Filter help opened." : "Filter help closed.";
});
```

Use the event only when another part of your page needs to know the state. Do not add JavaScript that repeats behavior the browser already handles.

## Popovers are not modal dialogs

A popover does not make the rest of the page inert and does not create a modal interaction. Visitors can continue to interact with the surrounding page. This is useful for non-blocking menus, hints, or short extra content.

Use `<dialog>` when the visitor must respond before continuing, such as confirming a destructive action. Dialogs have their own semantics and focus behavior. Do not turn a long form or a required decision into a popover just because it appears above the page.

## Make the content and controls accessible

- Use a button as the popover invoker.
- Give the panel an ID that is unique on the page.
- Make the button's label describe what it opens.
- Give an informative panel a heading or accessible name.
- Keep every interactive control inside the panel keyboard operable.
- Include a close button for manual popovers.
- Keep focus visible and check the reading order when the panel opens.
- Do not use a popover as the only place to put critical content.
- Use a dialog for a modal choice or a blocking task.

When a button uses `popovertarget`, the browser can establish a relationship between the invoker and its popover. Avoid adding ARIA state by guesswork. Test the actual interface with keyboard navigation and a screen reader.

## Check browser support and provide a fallback

The declarative API is supported in modern browsers, but older browsers may not support it. If the content is essential, make sure visitors can still reach it when the popover behavior is unavailable.

```html
<aside id="browser-help" popover>
    <h2>Keyboard help</h2>
    <p>Use Tab to move between controls.</p>
</aside>
<p id="support-message" aria-live="polite"></p>
```

```js
const browserHelp = document.querySelector("#browser-help");
const supportMessage = document.querySelector("#support-message");
const supportsPopover = "popover" in HTMLElement.prototype;

if (!supportsPopover) {
    browserHelp.removeAttribute("popover");
    supportMessage.textContent =
        "This browser does not support popovers, so the help is shown inline.";
}
```

In browsers without popover support, the element is ordinary HTML and remains visible inline. For essential instructions, make sure the fallback is easy to find and usable. Do not hide the only copy of important information in a feature that your audience's browsers may not support.

## Common mistakes

- Forgetting to give the popover an ID that matches `popovertarget`.
- Using `popover` on a panel but not providing a control to open it.
- Choosing `manual` mode without a visible close control.
- Assuming a popover blocks the rest of the page like a modal dialog.
- Putting a required decision in a non-modal popover.
- Giving a panel links or buttons with no visible focus style.
- Trying to position a panel without checking small screens.
- Adding unnecessary JavaScript for a simple declarative toggle.
- Hiding important information with no fallback for unsupported browsers.
- Assuming every popover should use the same auto or manual behavior.

## Exercises

1. What does the `popover` attribute do to an element?
2. Which attribute connects a button to a popover?
3. What must the `popovertarget` value match?
4. What is the default action of a popover control button?
5. What does light-dismiss mean?
6. Name two ways to light-dismiss an auto popover.
7. How does `popover="manual"` behave when a visitor clicks outside?
8. Why should a manual popover have a close button?
9. Which value of `popovertargetaction` opens a panel without toggling it?
10. Which value hides a panel?
11. What does the `:popover-open` CSS selector match?
12. What does the top layer help a shown popover do?
13. Does a popover stop the visitor from using the rest of the page?
14. When would a dialog be a better choice than a popover?
15. Why is a real `<button>` a good popover control?
16. How can you give an informative popover an accessible name?
17. Which JavaScript method can show a popover?
18. Which event can tell your script that a popover toggled?
19. Why should important content have a fallback if browser support is missing?
20. List four things to test when reviewing a popover with a keyboard.

## Coding challenges

### Challenge 1 - Create a trail information popover

Add a button that opens a panel with a trail name, distance, and short description. Use matching IDs, a heading, and a clear button label.

### Challenge 2 - Build an account links panel

Create a popover with three useful account links. Style it for a narrow screen and make sure every link has a visible focus style.

### Challenge 3 - Compare auto and manual behavior

Create one auto popover and one manual popover. Test outside clicks and Escape, then add a close control to the manual panel.

### Challenge 4 - Add a saved status message

Create a button that shows a manual “Draft saved” panel. Add a separate hide button and use a `toggle` event to update an `aria-live` status.

### Challenge 5 - Choose between popover and dialog

Build a page with a quick help panel and a delete confirmation. Use a popover for the non-blocking help and a dialog for the decision that must be confirmed. Explain why each pattern fits its task.

## Quick review

- The `popover` attribute marks an element as popover content.
- A button's `popovertarget` connects it to a popover ID.
- Auto popovers support light dismissal; manual popovers need explicit controls.
- Use `popovertargetaction` to show, hide, or toggle a panel.
- A popover is non-modal, so use a dialog when the rest of the page must be blocked.
- Use headings, real buttons, visible focus, and keyboard testing.
- Keep important information available if a browser does not support the feature.

| [Previous: Move Items with HTML Drag and Drop](098-move-items-with-html-drag-and-drop.md) | [Next: Save Small Preferences with Web Storage](100-save-small-preferences-with-web-storage.md) |
| --- | ---: |

## References

- [popover global attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/popover)
