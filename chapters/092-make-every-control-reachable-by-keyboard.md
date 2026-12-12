| [Previous: Add Helpful ARIA to HTML Interfaces](091-add-helpful-aria-to-html-interfaces.md) | [Next: Organize Pages with Meaningful Landmarks](093-organize-pages-with-meaningful-landmarks.md) |
| --- | ---: |

# 092 - Make Every Control Reachable by Keyboard

**Main idea:** Make page links, buttons, forms, and other actions work without a mouse. Use native controls, keep the Tab order logical, and make keyboard focus easy to see.

**Prerequisites:** Chapters 001 to 091

## Why keyboard access matters

Some people use a keyboard because they cannot use a mouse or touch screen. Others use speech input, a switch, or an alternate device that sends keyboard commands. Keyboard access also helps when a mouse is unavailable or difficult to use.

A page is keyboard accessible when visitors can reach and operate its important controls using the keyboard. A visible focus indicator shows which control will respond to the next key press.

## Move through a page with the keyboard

Common keys include:

| Key | Typical action |
| --- | --- |
| `Tab` | Move to the next keyboard-focusable item |
| `Shift` + `Tab` | Move to the previous focusable item |
| `Enter` | Open a focused link or activate many buttons |
| `Space` | Activate a focused button or toggle a checkbox |
| Arrow keys | Move within controls such as radio groups or menus that support arrow navigation |
| `Escape` | Close or leave some popups and dialogs |

Exact behavior depends on the type of control and browser. Native HTML controls already follow familiar keyboard behavior. Use the keyboard yourself to discover how the controls on a page work.

## Use native interactive elements

Links, buttons, and form controls can receive keyboard focus without extra attributes:

```html
<a href="visit-details.html">Read visit details</a>

<button type="button">Show today's schedule</button>

<label for="visitor-name">Your name</label>
<input id="visitor-name" name="visitorName">
```

Use an anchor when the action goes to a page or location. Use a button when the action changes something on the current page. Use the correct form element for entering or choosing information.

A clickable `<div>` is not automatically focusable or keyboard-operable:

```html
<!-- Avoid: this does not behave like a native button. -->
<div onclick="saveVisit()">Save visit</div>

<!-- Prefer a button. -->
<button type="button" onclick="saveVisit()">Save visit</button>
```

Adding `tabindex="0"` or `role="button"` to a `<div>` does not give it button behavior. Prefer the native control. If you are building a custom widget, you must supply its focus, keyboard behavior, and state changes too.

## Keep the focus order logical

By default, the Tab order follows the order of focusable elements in the HTML. Write the document in the same order people read and use it:

```html
<main>
    <h1>Plan a night-sky visit</h1>

    <p>Choose a time and send a request.</p>

    <form>
        <label for="visit-time">Visit time</label>
        <select id="visit-time" name="visitTime">
            <option value="evening">Evening</option>
            <option value="late">Late night</option>
        </select>

        <button type="submit">Send request</button>
    </form>
</main>
```

Do not use CSS to make the visual order very different from the keyboard order. Reordering content with grid, flexbox, or positioning can make someone hear or focus items in an unexpected sequence.

## Understand `tabindex`

The `tabindex` attribute can affect whether an element receives focus:

| Value | Keyboard behavior | Typical use |
| --- | --- | --- |
| `tabindex="0"` | Adds the element to the normal Tab order | Rarely, a custom widget that also has keyboard behavior |
| `tabindex="-1"` | Allows focus by script, but not by Tab | A heading or region that receives focus after an action |
| `tabindex="1"` or higher | Moves the element ahead in a custom order | Avoid; it can make Tab order confusing |

`tabindex` does not add the behavior of a link, button, or input. If a thing is clickable, choose the correct native element instead of making a generic element focusable.

```html
<!-- This custom region can be focused by script, but not reached with Tab. -->
<section id="search-results" tabindex="-1">
    <h2>Search results</h2>
</section>
```

Use `tabindex="-1"` only when code needs to move focus to the region, for example after updating search results. Do not add it to every heading or paragraph.

## Keep keyboard focus visible

When a link, button, or input receives focus, show a clear visual indicator. Do not remove the browser's focus outline unless you replace it with a visible style:

```css
a:focus-visible,
button:focus-visible,
input:focus-visible,
select:focus-visible,
textarea:focus-visible {
    outline: 3px solid #1769d2;
    outline-offset: 3px;
}
```

`:focus-visible` commonly shows focus styles when a person navigates with a keyboard. The browser decides when to show it, so keep the visual result easy to notice against the surrounding page.

Avoid this:

```css
/* Do not remove the focus indicator without a replacement. */
button:focus {
    outline: none;
}
```

You can style hover and keyboard focus in a similar way so the same hint is available to mouse and keyboard visitors:

```css
.action-link:hover,
.action-link:focus-visible {
    text-decoration-thickness: 3px;
}
```

Hover alone is not enough because a keyboard user cannot hover with a pointer.

## Add a skip link

Repeated navigation can take many Tab presses to pass. A skip link lets a visitor jump to the main content:

```html
<a class="skip-link" href="#main-content">Skip to main content</a>

<header>
    <nav aria-label="Main navigation">
        <a href="index.html">Home</a>
        <a href="events.html">Events</a>
        <a href="visit.html">Plan a visit</a>
    </nav>
</header>

<main id="main-content">
    <h1>Tonight at the observatory</h1>
</main>
```

The link is available at the start of the page. You can visually hide it until it receives focus, but it must become visible for keyboard users:

```css
.skip-link {
    position: absolute;
    top: 0.5rem;
    left: -10000px;
    z-index: 1;
    padding: 0.75rem 1rem;
    background: white;
    color: black;
}

.skip-link:focus {
    left: 0.5rem;
}
```

The fragment `#main-content` must match the `id` on the `<main>` element. The skip link itself is a normal link, so Enter activates it.

## Make keyboard controls work with expected keys

Native controls provide behavior without you writing keyboard handlers:

```html
<button type="button">Open the star chart</button>

<label>
    <input type="checkbox" name="updates">
    Email me event updates
</label>
```

A focused button can usually be activated with Enter or Space. A link is usually activated with Enter. A checkbox toggles with Space. Radio buttons and select controls use their expected arrow-key behavior.

Do not add a keyboard handler that blocks the browser's normal behavior. For a custom control, follow the familiar keyboard pattern for that type of widget and test it with different browsers.

## Make hover-only actions available to keyboard users

If content or actions appear only when a pointer hovers, keyboard users may never see them. Provide a focus equivalent:

```html
<a class="event-card" href="meteor-watch.html">
    <span class="event-card__title">Meteor watch</span>
    <span class="event-card__details">View event details</span>
</a>
```

```css
.event-card__details {
    opacity: 0;
}

.event-card:hover .event-card__details,
.event-card:focus-visible .event-card__details {
    opacity: 1;
}
```

This only works as a keyboard interaction because the card is a real link that can receive focus. For essential information, do not hide it until hover or focus. Keep it visible in the page whenever possible.

## Avoid keyboard traps

A keyboard trap happens when focus enters a part of a page and the visitor cannot move away using the keyboard. Visitors should be able to move through and away from page content with familiar keys.

For a modal dialog, it can be expected that focus stays inside the open dialog while it is active. The dialog should still have a clear way to close, respond to Escape when appropriate, and return focus to the control that opened it. Do not create a custom popup that traps focus without a working exit.

Native `<dialog>` can provide useful built-in behavior when opened as a modal with JavaScript. The dialog still needs an accessible heading, a visible close button, and testing:

```html
<button type="button" id="open-info">Open visit information</button>

<dialog id="visit-info" aria-labelledby="visit-info-title">
    <h2 id="visit-info-title">Visit information</h2>
    <p>The upper path has several steps and uneven stones.</p>
    <button type="button" id="close-info">Close information</button>
</dialog>
```

```js
const infoDialog = document.querySelector("#visit-info");

document.querySelector("#open-info").addEventListener("click", () => {
    infoDialog.showModal();
});

document.querySelector("#close-info").addEventListener("click", () => {
    infoDialog.close();
});
```

When the dialog opens, the browser moves focus into it. The close button provides an explicit exit, and Escape can close a modal dialog. Verify that focus returns to the opener in the browser you support.

## Test the page without a mouse

Try this sequence on your page:

1. Reload the page and press `Tab` once. Check whether the first focus target is useful.
2. Press `Tab` repeatedly and follow the focus indicator.
3. Press `Shift` + `Tab` to move backward.
4. Activate links with `Enter` and test buttons with `Enter` and `Space`.
5. Operate checkboxes, radio groups, and select controls with their standard keys.
6. Open each popup or disclosure and check how to close it and leave it.
7. Confirm that focus never disappears behind content or gets stuck.

Also test at different screen sizes. If the focused control is below a sticky header or clipped by a container, a keyboard visitor may not be able to tell where focus went.

## Common mistakes to avoid

- Making a `<div>` clickable and assuming a mouse click is enough.
- Adding `tabindex="0"` to controls but not adding their keyboard behavior.
- Using positive `tabindex` values to manually sort focus targets.
- Removing focus outlines without a visible replacement.
- Using CSS to move visual content far from its source order.
- Revealing important information on hover without a focus equivalent.
- Putting keyboard focus on many non-interactive items without a reason.
- Creating a popup with no keyboard exit.
- Forgetting that keyboard focus can be hidden behind fixed or sticky content.
- Checking only whether Tab works once instead of testing the full interaction.

## Exercises

1. What does keyboard focus identify on a page?
2. Which key moves to the next focusable item?
3. Which key combination moves backward through the focus order?
4. Name three HTML controls that are normally focusable without `tabindex`.
5. Why is a clickable `<div>` usually a poor replacement for a button?
6. What does `tabindex="0"` do?
7. What does `tabindex="-1"` allow a script to do?
8. Why should positive `tabindex` values usually be avoided?
9. What should you use if a generic clickable element really performs an action?
10. Why should the DOM order match the reading and visual order?
11. What does `:focus-visible` help a visitor see?
12. Why should a page not remove focus outlines without a replacement?
13. What does a skip link let a visitor bypass?
14. Which `id` must match the fragment in `href="#main-content"`?
15. Why is a hover-only menu or detail not usable by every keyboard visitor?
16. What is a keyboard trap?
17. How can someone usually activate a focused native button?
18. What is one useful keyboard behavior of a native checkbox?
19. What should a modal dialog provide so a visitor can leave it?
20. List four actions to test during a keyboard-only page review.

## Coding challenges

### Challenge 1 - Repair the focus order

Create a page with a header, navigation, main content, form, and footer. Arrange the HTML so Tab follows the same order as the content. Remove any positive `tabindex` values.

### Challenge 2 - Add a visible skip link

Add a skip link before the header that targets the main content. Hide it off-screen until it receives keyboard focus, then style it so it is easy to see.

### Challenge 3 - Replace mouse-only controls

Find a clickable `<div>` or `<span>` in a sample page and replace it with the correct native link or button. Test activation with the keyboard.

### Challenge 4 - Pair hover and focus

Create an event link whose extra details respond to pointer hover and keyboard focus. Keep the important event name visible all the time.

### Challenge 5 - Review a dialog with the keyboard

Build a modal visit-information dialog with an opener and a close button. Open it, move through it with Tab, close it with its button and Escape, then verify that focus returns to the opener.

## Quick review

- Keyboard access lets visitors reach and operate page controls without a mouse.
- Native links, buttons, and form controls provide familiar keyboard behavior.
- The Tab order should follow the logical document order.
- `tabindex="0"` adds an item to the normal order; `tabindex="-1"` allows script focus without adding a Tab stop.
- Avoid positive `tabindex` and do not use tabindex as a substitute for native controls.
- Keep focus visible with a clear `:focus-visible` style.
- Provide a skip link and a keyboard equivalent for hover interactions.
- Popups need a clear keyboard path in and out. Avoid keyboard traps.
- Test the complete page with only a keyboard.

| [Previous: Add Helpful ARIA to HTML Interfaces](091-add-helpful-aria-to-html-interfaces.md) | [Next: Organize Pages with Meaningful Landmarks](093-organize-pages-with-meaningful-landmarks.md) |
| --- | ---: |

## References

- [Keyboard accessibility](https://developer.mozilla.org/en-US/docs/Web/Accessibility/Guides/Understanding_WCAG/Keyboard)
