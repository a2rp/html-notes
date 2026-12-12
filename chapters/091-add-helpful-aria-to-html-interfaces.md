| [Previous: Make HTML Pages Easier for Everyone to Use](090-make-html-pages-easier-for-everyone-to-use.md) | [Next: Make Every Control Reachable by Keyboard](092-make-every-control-reachable-by-keyboard.md) |
| --- | ---: |

# 091 - Add Helpful ARIA to HTML Interfaces

**Main idea:** Use ARIA attributes to add an accessible name, description, role, or state when HTML does not already provide the needed meaning. Keep native HTML behavior and make every ARIA state match what visitors can see and do.

**Prerequisites:** Chapters 001 to 090

## What ARIA adds

ARIA means Accessible Rich Internet Applications. ARIA attributes add information about an element's role, name, description, or state for assistive technologies. They do not add visual styling or make a non-interactive element behave like a button by themselves.

For example, `aria-expanded="false"` can tell assistive technology that a controlled section is closed. It does not hide the section, open it when clicked, or add keyboard behavior. The page must implement those behaviors and keep the ARIA value accurate.

## Start with native HTML

The first choice should be an HTML element that already has the needed meaning and behavior:

```html
<button type="button">Save changes</button>
```

A button already has a button role and standard keyboard behavior. This generic element only adds a role description:

```html
<div role="button">Save changes</div>
```

The `role` does not turn the `div` into a real button. It does not make it focusable or make Enter and Space activate it. Use a native `<button>` instead. A role is a promise to provide the expected behavior when a native element is not suitable.

Use ARIA when native HTML alone cannot express a needed name, relationship, state, or live update. Incorrect ARIA can replace correct built-in meaning with misleading information.

## Give an icon-only control a name

An icon button without visible text needs an accessible name that says what the button does. `aria-label` can provide that name:

```html
<button type="button" aria-label="Close dialog">
    <span aria-hidden="true">×</span>
</button>
```

The icon is hidden from assistive technology because the button already has a clear name. The button itself remains available to assistive technology and keyboard users.

If a button already has useful visible text, do not add a different `aria-label` that overrides it:

```html
<!-- The visible text already names the button. -->
<button type="button">Close dialog</button>
```

Keep labels short and specific. A label like "Button" or "Click here" does not explain the action.

## Reuse a visible label with `aria-labelledby`

`aria-labelledby` uses the text of another element as the accessible name. The value points to one or more existing `id` values:

```html
<h2 id="visit-options-title">Choose a visit</h2>
<div role="group" aria-labelledby="visit-options-title">
    <button type="button">Morning</button>
    <button type="button">Afternoon</button>
</div>
```

Use a native grouping element when it fits. For related form choices, `<fieldset>` and `<legend>` often provide the grouping without ARIA:

```html
<fieldset>
    <legend>Choose a visit</legend>
    <label><input type="radio" name="time" value="morning"> Morning</label>
    <label><input type="radio" name="time" value="afternoon"> Afternoon</label>
</fieldset>
```

The referenced ID must exist and identify text that makes sense as the name. Avoid adding `aria-labelledby` if it points to missing or unrelated text.

## Add instructions with `aria-describedby`

`aria-describedby` points to text that gives extra instructions. The accessible name should identify the control, while the description can explain a format or requirement:

```html
<label for="booking-code">Booking code</label>
<input
    id="booking-code"
    name="bookingCode"
    aria-describedby="booking-code-help">
<p id="booking-code-help">Enter the 8-character code in your confirmation email.</p>
```

The label says what the input is for. The help text explains how to fill it in. The referenced help text remains visible on the page.

Multiple IDs can be separated by spaces:

```html
<label for="guest-count">Number of people</label>
<input
    id="guest-count"
    name="guestCount"
    type="number"
    aria-describedby="guest-count-help guest-count-limit">
<p id="guest-count-help">Enter the number of people in your group.</p>
<p id="guest-count-limit">A booking can include up to six people.</p>
```

## Describe landmarks only when useful

Landmark elements such as `<nav>`, `<main>`, and `<aside>` already communicate their purpose. ARIA labels can distinguish multiple landmarks of the same kind:

```html
<nav aria-label="Main navigation">
    <a href="index.html">Home</a>
    <a href="visits.html">Visits</a>
</nav>

<nav aria-label="Related guides">
    <a href="tide-pools.html">Tide pool guide</a>
    <a href="shore-birds.html">Shore bird guide</a>
</nav>
```

Do not add a redundant role to a semantic landmark:

```html
<!-- The nav element already has navigation meaning. -->
<nav aria-label="Main navigation">...</nav>
```

Instead of applying `role="navigation"` to a list, use a `<nav>` around the navigation links. Preserve the list if the links are a list.

## Mark the current page or step

`aria-current` marks the item that represents the current page or step:

```html
<nav aria-label="Main navigation">
    <a href="index.html">Home</a>
    <a href="access.html" aria-current="page">Access information</a>
    <a href="visits.html">Plan a visit</a>
</nav>
```

Use it on the current item, not every item. A multi-step form can use `aria-current="step"` for the active step. The attribute communicates state; it does not add a visual highlight, so use CSS as well if the current item needs to look different.

## Keep disclosure state accurate with `aria-expanded`

`aria-expanded` communicates whether a control opens or closes another part of the page. The control can point to that part with `aria-controls`:

```html
<button
    type="button"
    id="hours-button"
    aria-expanded="false"
    aria-controls="hours-panel">
    Observatory hours
</button>

<div id="hours-panel" hidden>
    <p>Open Friday and Saturday, 7:00 pm to 11:00 pm.</p>
</div>
```

This markup describes the initial closed state. It does not implement toggling. When a user opens the panel, JavaScript must remove `hidden` and update `aria-expanded` to `true`. When the panel closes, JavaScript must hide it and update the value to `false`.

```js
const hoursButton = document.querySelector("#hours-button");
const hoursPanel = document.querySelector("#hours-panel");

hoursButton.addEventListener("click", () => {
    const isExpanded = hoursButton.getAttribute("aria-expanded") === "true";

    hoursButton.setAttribute("aria-expanded", String(!isExpanded));
    hoursPanel.hidden = isExpanded;
});
```

If you do not need a custom control, native `<details>` and `<summary>` can provide a disclosure without writing this JavaScript:

```html
<details>
    <summary>Observatory hours</summary>
    <p>Open Friday and Saturday, 7:00 pm to 11:00 pm.</p>
</details>
```

Prefer the native version for a simple disclosure. It already exposes its open or closed state.

## Announce a message with a live region

When a page updates content without reloading, a screen reader may not notice the change. A live region can announce an update without moving focus. Put the empty region in the page before changing its text:

```html
<p id="booking-status" role="status"></p>
```

Later, JavaScript can add a message:

```js
const bookingStatus = document.querySelector("#booking-status");
bookingStatus.textContent = "Your visit request has been saved.";
```

`polite` usually waits for the current speech to finish. Use `assertive` only when an update is urgent and interruption is necessary. Do not make every changing number or decoration a live region, because too many announcements become noisy.

For an urgent error, `role="alert"` can announce the message promptly:

```html
<p role="alert">The booking could not be saved. Check the required fields.</p>
```

Use alerts sparingly. A live announcement does not replace visible feedback, and it does not automatically move keyboard focus to an error.

## Connect an input error to its field

`aria-invalid="true"` tells assistive technology that a value currently fails validation. `aria-describedby` can connect the field to visible help and error text:

```html
<label for="contact-email">Email address</label>
<input
    id="contact-email"
    name="email"
    type="email"
    required
    aria-invalid="true"
    aria-describedby="email-help email-error">
<p id="email-help">We will use this address to confirm your visit.</p>
<p id="email-error">Enter an email address in the usual format.</p>
```

Only set `aria-invalid="true"` when the field is actually invalid. Update or remove the state when the value is corrected. Keep the error in visible text, not only in an ARIA attribute or a red border.

## Hide decorative details from assistive technology

`aria-hidden="true"` removes an element and its descendants from the accessibility tree. It can be useful for a decorative symbol next to text that already explains the meaning:

```html
<p><span aria-hidden="true">✓</span> Booking confirmed</p>
```

Do not put `aria-hidden="true"` on a link, button, input, or a parent that contains an interactive control. A keyboard user could still reach something that assistive technology cannot perceive.

If the information matters, do not hide it. If the symbol is the only content of a control, name the control instead of hiding the only useful text:

```html
<button type="button" aria-label="Remove ticket">
    <span aria-hidden="true">×</span>
</button>
```

## Know common ARIA roles

Many HTML elements already have a built-in role. Only add an explicit role when it supplies a needed meaning that the chosen element does not already have.

| Role | Meaning | Beginner example |
| --- | --- | --- |
| `status` | A non-urgent update | A saved confirmation |
| `alert` | An urgent message | A serious submission error |
| `group` | Related items treated as one group | A labeled set of controls when native grouping does not fit |
| `img` | Several pieces that together represent one image | A custom chart made from multiple elements |

For common page areas, use semantic HTML such as `<main>`, `<nav>`, and `<aside>` rather than adding their equivalent roles. Do not change a table to a different role if visitors still need it to work as a table.

## Avoid common ARIA mistakes

- Adding `role="button"` to a `<div>` and assuming it now works like a button.
- Adding an `aria-label` that conflicts with visible button text.
- Pointing `aria-labelledby` or `aria-describedby` to an ID that does not exist.
- Setting `aria-expanded="true"` while the controlled panel is hidden.
- Setting `aria-invalid="true"` before a field is invalid or leaving it after correction.
- Hiding a focusable control inside an `aria-hidden="true"` parent.
- Using `role="alert"` for ordinary updates that are not urgent.
- Adding roles to semantic HTML without a reason.
- Treating ARIA as a replacement for visible labels, messages, keyboard behavior, or styling.

## A small ARIA-enabled booking form

This example uses native form controls, a visible field label, extra instructions, and an error state. The IDs referenced by ARIA attributes exist in the markup:

```html
<form action="/visit-request" method="post">
    <h2 id="request-title">Request an observatory visit</h2>

    <p>
        <label for="group-size">Group size</label>
        <input
            id="group-size"
            name="groupSize"
            type="number"
            min="1"
            max="6"
            required
            aria-describedby="group-size-help group-size-error"
            aria-invalid="true">
        <span id="group-size-help">Choose from one to six people.</span>
        <span id="group-size-error">Enter a number from 1 to 6.</span>
    </p>

    <button type="submit">Send visit request</button>
    <p id="request-status" role="status"></p>
</form>
```

This shows the invalid state for teaching. In a working page, only set it after validation finds an error, update it when the value changes, and clear it when the value becomes valid. A server or application must still process the form submission.

## Check your ARIA

Before publishing, ask these questions:

1. Is there a native HTML element that already provides the needed behavior?
2. Does each `aria-label` communicate a concise, useful name?
3. Does each referenced ID exist and contain relevant text?
4. Does each state match the visible and interactive state?
5. Can keyboard users still reach and operate the controls?
6. Are updates visible as well as announced when needed?
7. Have you tested with a screen reader or accessibility inspection tool?

ARIA support can vary across browser and assistive technology combinations. Test the interaction you build. Correct ARIA is helpful, but it cannot repair a control that does not work.

## Exercises

1. Expand the abbreviation ARIA.
2. Does ARIA change the visual appearance of a page by itself?
3. Why is a native `<button>` preferable to `<div role="button">`?
4. Write an icon-only button with the accessible name "Open menu".
5. When should you consider `aria-labelledby` instead of writing a new label?
6. What is the difference between `aria-labelledby` and `aria-describedby`?
7. What must be true about an ID referenced by an ARIA relationship?
8. Why might two navigation elements need different `aria-label` values?
9. What does `aria-current="page"` indicate?
10. Which attribute can report whether a disclosure control's panel is open?
11. What other attribute can associate a disclosure control with its panel?
12. When must JavaScript update `aria-expanded`?
13. What does `role="status"` communicate?
14. When should an `assertive` live region be used?
15. Why should a live region exist before its text changes?
16. What does `aria-invalid="true"` communicate about a form field?
17. What is the risk of putting a button inside an `aria-hidden="true"` container?
18. Name two semantic HTML elements that usually do not need equivalent explicit roles.
19. Why should error information be visible as text as well as described by ARIA?
20. List three questions to ask before adding an ARIA attribute.

## Coding challenges

### Challenge 1 - Name icon controls

Create icon-only buttons for opening a menu, closing a dialog, and removing an item. Give each one a concise accessible name. Hide decorative icon characters from assistive technology.

### Challenge 2 - Connect a help message

Make a labeled email input and connect a visible instruction to it with `aria-describedby`. Add a second help message and reference both IDs in the correct order.

### Challenge 3 - Build a working disclosure

Create a button that controls a hidden information panel. Initialize `aria-expanded` and `hidden` consistently, then write JavaScript that updates both when the button is activated. Also compare your solution with native `<details>` and `<summary>`.

### Challenge 4 - Announce a save result

Create an empty status region in the initial HTML. Write a short JavaScript example that updates it after a form is saved. Keep the message visible and use a polite announcement for this ordinary update.

### Challenge 5 - Repair the ARIA audit

Inspect a sample page containing a mismatched `aria-expanded` value, a missing description ID, an unlabeled icon button, and a `div` pretending to be a button. Correct each issue with native HTML where possible and write how you would test the result.

## Quick review

- ARIA adds accessible names, relationships, roles, and states; it does not add visual styling or native keyboard behavior.
- Prefer native HTML such as `<button>`, `<label>`, `<nav>`, and `<details>`.
- Use `aria-label` for a control without a visible name and `aria-labelledby` to reuse existing text.
- Use `aria-describedby` to connect relevant instructions or error messages.
- `aria-current`, `aria-expanded`, and `aria-invalid` must match the current page or control state.
- Use live regions for meaningful dynamic updates, and reserve urgent announcements for urgent messages.
- Keep referenced IDs valid and do not hide focusable content with `aria-hidden="true"`.
- Test keyboard behavior and assistive technology output. Good ARIA cannot fix broken interaction.

| [Previous: Make HTML Pages Easier for Everyone to Use](090-make-html-pages-easier-for-everyone-to-use.md) | [Next: Make Every Control Reachable by Keyboard](092-make-every-control-reachable-by-keyboard.md) |
| --- | ---: |

## References

- [ARIA](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA)
