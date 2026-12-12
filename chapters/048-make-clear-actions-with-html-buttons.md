| [Previous: Set Shared Behavior with HTML Global Attributes](047-set-shared-behavior-with-html-global-attributes.md) | [Next: Show Another Page with HTML Iframes](049-show-another-page-with-html-iframes.md) |
| --- | ---: |

# 048 - Make Clear Actions with HTML Buttons

**Main idea:** Use a button for an action a visitor can trigger, and choose its type so it behaves correctly inside or outside a form.

**Prerequisites:** Chapters 001 to 047

## What does a button do?

The `<button>` element creates a control that a visitor can activate with a pointer, keyboard, or other input device. A button can submit a form, reset form controls, or run an action that you add with JavaScript.

~~~html
<button type="button">Check today's garden hours</button>
~~~

This is a real button, but it does not show the hours by itself. HTML creates the control. CSS can change its appearance, and JavaScript can add an action.

## Write useful button text

Button text should tell the visitor what will happen. A short, specific label is easier to understand than a vague label.

~~~html
<button type="button">Show plant details</button>
<button type="button">Add a note</button>
<button type="button">Join the garden list</button>
~~~

A button can contain text and other phrasing content, such as a small icon with visible text:

~~~html
<button type="button">
    <span aria-hidden="true">+</span>
    Add a plant
</button>
~~~

Do not put another button or link inside a button. Interactive controls should not be nested inside one another. If a button only contains an icon, give it an accessible name, for example with visible text or an `aria-label` that describes its action.

## Choose the right button type

The `type` attribute determines what a button does when activated. The three common types are:

| Type | Purpose |
| --- | --- |
| `button` | A general button for an action you provide |
| `submit` | Sends the form that owns the button |
| `reset` | Restores the form controls to their starting values |

~~~html
<button type="button">Open the plant guide</button>
<button type="submit">Send the message</button>
<button type="reset">Restore the form</button>
~~~

Inside a form, a button without a `type` usually acts as a submit button. State the type explicitly so the button does not submit the form by accident.

~~~html
<form action="/search" method="get">
    <label for="plant-search">Search for a plant</label>
    <input id="plant-search" name="q" type="search">

    <button type="submit">Search</button>
    <button type="reset">Clear search</button>
</form>
~~~

The submit button sends the named form value to the form's destination. This example uses a GET request, so a filled search field is included in the URL. The destination must be able to receive or handle that request for a real search to happen.

## Use a form button to submit information

A submit button belongs to a form. The form groups related controls and describes where their values should go.

~~~html
<form action="/garden-signup" method="post">
    <label for="visitor-name">Your name</label>
    <input id="visitor-name" name="visitorName" type="text" required>

    <label for="visitor-email">Email address</label>
    <input id="visitor-email" name="email" type="email" required>

    <button type="submit">Request a garden tour</button>
</form>
~~~

Each input needs a `name` for its value to be included in a form submission. The `action` path must be connected to a server for the form to be processed. A button cannot send information to a working service if that service does not exist.

## Reset a form to its starting values

A reset button restores form controls to their initial values. It does not always make every field blank.

~~~html
<form>
    <label for="display-name">Display name</label>
    <input id="display-name" name="displayName" value="Garden visitor">

    <label for="visitor-note">Your note</label>
    <textarea id="visitor-note" name="note">I can help on Saturday.</textarea>

    <button type="submit">Save note</button>
    <button type="reset">Restore starting values</button>
</form>
~~~

After someone edits the fields, the reset button returns the input to `Garden visitor` and the textarea to its original sentence. Ask for confirmation before using a reset button on a long or important form, because reset clears the visitor's latest edits.

## Use a normal button for a custom action

Use `type="button"` when JavaScript will perform an action that is not a form submission or reset. For example, a button can update a message on the page.

~~~html
<button id="hours-button" type="button">Show today's hours</button>
<p id="hours-message">The garden hours are not open yet.</p>

<script>
    const hoursButton = document.querySelector("#hours-button");
    const hoursMessage = document.querySelector("#hours-message");

    hoursButton.addEventListener("click", () => {
        hoursMessage.textContent = "The garden is open from 9:00 to 12:00.";
    });
</script>
~~~

The button has an explicit `type="button"`, so it will not submit a form if it is later moved inside one. The event listener tells the browser what to do after activation. JavaScript is covered in a later chapter.

## Disable an unavailable action

The `disabled` attribute makes a button unavailable for interaction. It is a Boolean attribute, so its presence turns the disabled state on.

~~~html
<button type="button" disabled>Registration is closed</button>
~~~

Do not write `disabled="false"` to enable a button. Remove the `disabled` attribute instead. A disabled button cannot be activated and is not submitted as a form value. Make the reason for the disabled state clear with nearby text or a clear label.

## Style buttons with CSS

Buttons have a browser default appearance. CSS can give them a consistent size and look while preserving the built-in button behavior.

~~~html
<button class="primary-action" type="button">Explore the garden</button>
<button class="quiet-action" type="button">Read visitor notes</button>
~~~

~~~css
.primary-action,
.quiet-action {
    border: 2px solid #34503a;
    border-radius: 0.5rem;
    cursor: pointer;
    font: inherit;
    padding: 0.7rem 1rem;
}

.primary-action {
    background-color: #34503a;
    color: #ffffff;
}

.quiet-action {
    background-color: #ffffff;
    color: #26372a;
}

.primary-action:hover,
.quiet-action:hover {
    transform: translateY(-2px);
}

.primary-action:focus-visible,
.quiet-action:focus-visible {
    outline: 3px solid #d17436;
    outline-offset: 3px;
}

.primary-action:disabled,
.quiet-action:disabled {
    cursor: not-allowed;
    opacity: 0.55;
}
~~~

The `cursor` and hover styles are visual hints only. A hover style is not a button action. Keep a visible keyboard focus style so someone navigating with a keyboard can see which control is selected.

## Use a link when the action is navigation

Buttons and links can both look clickable, but they have different jobs. Use a link to move to another page or section. Use a button to perform an action on the current page or submit a form.

~~~html
<a href="visit.html">Read the visitor guide</a>
<button type="button">Show the weather note</button>
~~~

Do not use a button with a fake `href` to navigate, and do not use a link with `href="#"` as a button. The correct element gives visitors and assistive technology the expected behavior.

## Give a button to a form with form

The `form` attribute can associate a button with a form by its ID, even when the button is outside the form element. This can be useful in a layout where the action sits in a separate footer.

~~~html
<form id="tour-request" action="/garden-tour" method="get">
    <label for="tour-date">Preferred date</label>
    <input id="tour-date" name="date" type="date">
</form>

<footer>
    <button type="submit" form="tour-request">Request this date</button>
</footer>
~~~

The value of `form` must match the ID of a form in the same document. The explicit `type="submit"` makes its job clear.

## Common mistakes

- Leaving out `type` on a button inside a form and submitting by mistake.
- Using a button for navigation instead of a link.
- Assuming a plain button has an action without JavaScript or form behavior.
- Using `type="reset"` when the visitor's edits should be preserved.
- Writing `disabled="false"` and expecting the button to be enabled.
- Using a button label such as "Click here" that does not describe the result.
- Relying only on a hover style to show keyboard focus.
- Placing a link or another button inside a button.
- Forgetting `name` on form inputs whose values need to be submitted.
- Assuming a form destination works without a server route to handle it.

## Exercises

1. Create a button with the label `Read the garden plan` and set its type explicitly.
2. Add a submit button and a reset button to a form with a text field.
3. Explain what happens when a button inside a form has no `type` attribute.
4. Write a form with a label, an email input, a `name` attribute, and a submit button.
5. Add a default value to an input, edit it, and describe what a reset button restores.
6. Write a JavaScript button that changes the text of a paragraph after it is clicked.
7. Disable a button while signups are closed and add nearby text that explains why.
8. Fix a button that uses `disabled="false"` so it is enabled.
9. Write a link for opening `schedule.html` and a button for showing a schedule message.
10. Add a visible keyboard focus style to a button in CSS.
11. Rewrite the label `Click here` so it explains what the button does.
12. Add a button outside a form and connect it to the form using the form's ID.
13. Find and correct a link nested inside a button.
14. Name two reasons a visible text label is useful on a button that also has an icon.

## Coding challenges

### Challenge 1 - Garden welcome controls

Create a small welcome page with a clear heading, a short paragraph, a link to a visitor guide, and a button that changes a message on the page. Use a link for navigation and a button for the page action.

### Challenge 2 - Visitor signup form

Build a form that asks for a visitor name, email address, and preferred visit day. Add labels and `name` values. Add a submit button with a clear label. Use a form destination that you could connect to a server later.

### Challenge 3 - Restore a draft note

Create a form with a text input that has a starting value and a textarea with a starting message. Add a submit button and a reset button. Edit both fields, reset them, and confirm they return to their original values.

### Challenge 4 - Style a small button set

Create primary, secondary, and disabled buttons. Style their default, hover, keyboard focus, and disabled states. Keep text readable and do not remove the browser focus indicator without adding a clear replacement.

### Challenge 5 - One form, two locations

Create a form with a date field and a submit button associated with it. Place the submit button outside the form and connect it using the `form` attribute. Add another independent button that does not submit the form.

## Quick review

- Use `<button>` for an action a visitor can activate.
- Set `type="button"`, `type="submit"`, or `type="reset"` explicitly.
- A submit button sends its form, while a reset button restores starting values.
- A normal button needs JavaScript or another behavior to perform a custom action.
- Use a link for navigation and a button for actions.
- Disabled buttons cannot be activated and are not sent as form values.
- Write specific button labels and keep keyboard focus visible.
- CSS changes appearance, while the button element supplies the control's behavior and semantics.

| [Previous: Set Shared Behavior with HTML Global Attributes](047-set-shared-behavior-with-html-global-attributes.md) | [Next: Show Another Page with HTML Iframes](049-show-another-page-with-html-iframes.md) |
| --- | ---: |

## References

- [button element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button)
