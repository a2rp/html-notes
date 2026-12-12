| [Previous: Choose the Right HTML Form Elements](075-choose-the-right-html-form-elements.md) | [Next: Set Rules for HTML Input Values](077-set-rules-for-html-input-values.md) |
| --- | ---: |

# 076 - Choose the Right HTML Input Type

**Main idea:** The `type` attribute changes what an `<input>` is for and how a browser presents it. Choose a type that fits the information, label it clearly, and remember that browser checks do not replace server-side validation.

**Prerequisites:** Chapters 001 to 075

## What the input type controls

The `<input>` element can create many kinds of controls. Its `type` attribute tells the browser what kind of value or action the control represents:

```html
<label for="full-name">Full name</label>
<input id="full-name" name="name" type="text">
```

If you leave out `type`, the input behaves as a text input. Writing the type explicitly makes the purpose clearer:

```html
<input id="search" name="q" type="search">
```

An input's type can affect its appearance, keyboard on some devices, available picker, and built-in checks. Browser support and presentation can vary. Keep a visible label so people understand what each control is for.

## Enter ordinary text with `text`

Use `type="text"` for a short, single-line value that is not better described by a more specific type:

```html
<label for="display-name">Display name</label>
<input id="display-name" name="displayName" type="text">
```

Examples include a person's name, a book title, or a short location. For longer writing, use `<textarea>` instead.

## Hide typed characters with `password`

Use `type="password"` when asking someone to type a password:

```html
<label for="account-password">Password</label>
<input id="account-password" name="password" type="password">
```

The browser masks the characters on screen. Masking is not encryption and does not safely store or send the password. Use HTTPS and process passwords securely on the server. Do not put passwords in GET form data.

## Enter an email address with `email`

Use `type="email"` when a field expects an email address:

```html
<label for="email-address">Email address</label>
<input id="email-address" name="email" type="email">
```

The browser can check whether the value looks like an email address when the form is submitted. This does not confirm that the mailbox exists or that the person owns it. A server may need to verify an address.

To allow more than one address in a single control, use the `multiple` attribute where that behavior is appropriate:

```html
<label for="team-emails">Team email addresses</label>
<input id="team-emails" name="emails" type="email" multiple>
```

For most beginner forms, one address per field is easier for people and for the receiving application to handle.

## Enter a web address with `url`

Use `type="url"` when asking for a website address:

```html
<label for="portfolio">Portfolio website</label>
<input id="portfolio" name="portfolio" type="url">
```

The browser can check whether the value follows a URL format. This check does not confirm that the website exists or is safe to visit.

## Enter a phone number with `tel`

Use `type="tel"` for a telephone number:

```html
<label for="phone-number">Phone number</label>
<input id="phone-number" name="phone" type="tel">
```

Phone number formats vary between countries. A telephone field is not automatically restricted to a single format. Do not use `type="number"` for phone numbers because a phone number is an identifier, not a quantity to calculate.

## Search with `search`

Use `type="search"` for a search term:

```html
<form action="/articles" method="get">
    <label for="article-search">Search articles</label>
    <input id="article-search" name="q" type="search">
    <button type="submit">Search</button>
</form>
```

A search input behaves much like a text input. Some browsers show a clear control or use a search-friendly mobile keyboard.

## Choose one option with `radio`

Use radio inputs when a person should select one option from a group:

```html
<fieldset>
    <legend>Choose a delivery speed</legend>

    <label>
        <input type="radio" name="delivery" value="standard">
        Standard
    </label>

    <label>
        <input type="radio" name="delivery" value="express">
        Express
    </label>

    <label>
        <input type="radio" name="delivery" value="pickup">
        Store pickup
    </label>
</fieldset>
```

Radio inputs that belong to the same group share a `name`. Give each option a distinct `value` so the receiving form handler can identify the selected choice. Use different names for separate questions.

To select one option when the form first appears, add `checked` to that input:

```html
<label>
    <input type="radio" name="plan" value="basic" checked>
    Basic plan
</label>
```

Choose a default only when it is a reasonable choice for the person. An accidental default can lead to unintended submissions.

## Choose independent options with `checkbox`

Use checkboxes when each option can be selected independently:

```html
<fieldset>
    <legend>Topics you want to learn</legend>

    <label>
        <input type="checkbox" name="topic" value="forms">
        Forms
    </label>

    <label>
        <input type="checkbox" name="topic" value="tables">
        Tables
    </label>

    <label>
        <input type="checkbox" name="topic" value="images">
        Images
    </label>
</fieldset>
```

Any number of these checkboxes can be selected, including none. Only checked options submit their values. Use `checked` if a box should start selected:

```html
<label>
    <input type="checkbox" name="updates" value="weekly" checked>
    Send a weekly update
</label>
```

## Choose a number with `number`

Use `type="number"` for a value people may need to compare or calculate, such as a quantity or age:

```html
<label for="seats">Number of seats</label>
<input id="seats" name="seats" type="number" min="1" max="8" step="1" value="1">
```

The `min`, `max`, and `step` attributes suggest a valid numeric range and interval. More input attributes are covered in a later chapter. A browser's checks can help with mistakes, but the server must validate submitted values too.

Do not use `number` for values that are identifiers or may contain leading zeroes, spaces, or punctuation. Examples include phone numbers, postal codes, and account numbers. A text input is usually more appropriate for those values.

## Choose an approximate value with `range`

Use `type="range"` for an approximate value on a scale when the exact number is not the main focus:

```html
<label for="volume">Volume</label>
<input id="volume" name="volume" type="range" min="0" max="10" value="5">
```

A range input typically appears as a slider. Add a visible label and explain the scale, especially if the ends are not self-explanatory. If someone needs to enter an exact number, use a number input instead.

## Pick a date or time

Date and time types give the browser a value suited to that kind of choice. The browser may show a picker, but its appearance differs across devices:

```html
<label for="start-date">Start date</label>
<input id="start-date" name="startDate" type="date">
```

```html
<label for="start-time">Start time</label>
<input id="start-time" name="startTime" type="time">
```

```html
<label for="appointment">Appointment date and time</label>
<input id="appointment" name="appointment" type="datetime-local">
```

`datetime-local` represents a local date and time without a time zone. If the event's time zone matters, collect or define that information separately.

Use `month` to choose a month and year:

```html
<label for="billing-month">Billing month</label>
<input id="billing-month" name="billingMonth" type="month">
```

Use `week` to choose a week within a year:

```html
<label for="planning-week">Planning week</label>
<input id="planning-week" name="planningWeek" type="week">
```

Picker support and display can vary. Keep the label understandable even if a device displays the input differently.

## Pick a color with `color`

Use `type="color"` when a person should choose a color:

```html
<label for="accent-color">Choose an accent color</label>
<input id="accent-color" name="accentColor" type="color" value="#336699">
```

The browser usually presents a color picker. The exact picker interface depends on the browser and device. The value is represented as a color string.

## Select a file with `file`

Use `type="file"` when someone should choose a file from their device:

```html
<label for="profile-photo">Profile photo</label>
<input id="profile-photo" name="photo" type="file">
```

Choosing a file does not upload it by itself. To submit a file, the form needs a server endpoint and the appropriate encoding:

```html
<form action="/profile/photo" method="post" enctype="multipart/form-data">
    <label for="photo-upload">Choose a photo</label>
    <input id="photo-upload" name="photo" type="file">
    <button type="submit">Upload photo</button>
</form>
```

The server must receive and safely handle the uploaded file. A filename or file type reported by the browser should not be trusted as proof that a file is safe.

## Include a non-visible value with `hidden`

Use `type="hidden"` for a value that is part of the form submission but is not shown as a normal control:

```html
<form action="/cart/update" method="post">
    <input type="hidden" name="itemId" value="book-204">

    <label for="quantity">Quantity</label>
    <input id="quantity" name="quantity" type="number" value="1">

    <button type="submit">Update cart</button>
</form>
```

Hidden does not mean secret. A visitor can inspect and change hidden values with browser tools. The server must verify that the visitor is allowed to request the action described by a submitted value.

## Create form actions with input buttons

Several input types create buttons:

```html
<input type="submit" value="Save">
<input type="reset" value="Clear form">
<input type="button" value="Show help">
```

- `submit` sends the form to its configured destination.
- `reset` restores controls to their initial values.
- `button` does not submit or reset the form by itself. It needs scripting to perform an action.

For many designs, `<button>` is more flexible because its label is written between the tags. If you use an input button, its visible text comes from `value`.

An image input can also act as a submit control:

```html
<input type="image" src="send-icon.png" alt="Send form" width="32" height="32">
```

Use a meaningful `alt` description for the image control. Prefer a regular submit button for most forms because its action is clearer and easier to style consistently.

## Compare common input types

| Type | Use it for |
| --- | --- |
| `text` | A short, single-line text value |
| `password` | A password entry field with masked characters |
| `email` | An email address |
| `url` | A website address |
| `tel` | A telephone number |
| `search` | A search phrase |
| `radio` | One choice from a group |
| `checkbox` | Independent on/off choices |
| `number` | A numeric value used as a quantity |
| `range` | An approximate value on a scale |
| `date`, `time` | A date or time choice |
| `datetime-local` | A local date and time without a time zone |
| `month`, `week` | A month or week choice |
| `color` | A color value |
| `file` | A file selection |
| `hidden` | A submitted value without a visible control |
| `submit`, `reset`, `button` | Form actions |
| `image` | An image used as a submit control |

## Build a compact registration form

This example combines several input types in one form:

```html
<form action="/events/register" method="post">
    <p>
        <label for="attendee">Name</label>
        <input id="attendee" name="name" type="text">
    </p>

    <p>
        <label for="attendee-email">Email</label>
        <input id="attendee-email" name="email" type="email">
    </p>

    <p>
        <label for="event-date">Preferred date</label>
        <input id="event-date" name="date" type="date">
    </p>

    <fieldset>
        <legend>Attendance</legend>

        <label>
            <input type="radio" name="attendance" value="in-person">
            In person
        </label>

        <label>
            <input type="radio" name="attendance" value="online">
            Online
        </label>
    </fieldset>

    <button type="submit">Register</button>
</form>
```

The `/events/register` destination is an example path. It must be handled by a server or service for the form to complete a registration.

## Avoid common input type mistakes

### Using `number` for a phone or postal code

Numbers are quantities. A phone or postal code is an identifier that may contain leading zeroes or symbols. Use a text-like type such as `tel` or `text` instead.

### Treating a masked password as protected data

Masking changes what is visible on screen. It does not encrypt or safely store a password.

### Treating email and URL checks as proof

The browser can check basic formats. It cannot prove that an address exists, a user owns it, or a site is trustworthy.

### Using radio buttons with different names in one question

Options for one question need the same name so they form one exclusive choice group.

### Forgetting that unchecked choices are not submitted

Unchecked radio buttons and checkboxes do not submit their values. Plan for that when the server processes the form.

### Treating hidden values as trusted

Hidden input values can be inspected and changed. Verify important values and permissions on the server.

### Expecting a file input to upload on its own

A file input selects a file. A form, a suitable encoding, and a server that accepts and handles the upload are also needed.

## Exercises

1. Create a labeled text input for a person's preferred name.
2. Create a password field and explain what masking does and does not protect.
3. Create email, URL, and telephone fields. Give a realistic example for each.
4. Change a regular text field into a search field and put it in a GET search form.
5. Create a group of three radio inputs for selecting a delivery method.
6. Create four checkboxes for independent newsletter topics.
7. Choose between `number` and `text` for entering a postal code. Explain your answer.
8. Create a number input for a quantity and set an initial value.
9. Create a range input for an approximate satisfaction score and describe its scale.
10. Create inputs for a date, a time, and a local date and time.
11. Explain what information is missing from a `datetime-local` value when a time zone matters.
12. Create month and week inputs for planning a schedule.
13. Create a color input with a starting color value.
14. Add a file input to a POST form and include the encoding needed for file submission.
15. Explain why a hidden input is not a security control.
16. Add submit, reset, and regular buttons using input types, then describe what each does.
17. Create an image submit control and add useful alternative text.
18. Explain why a valid-looking email value does not prove mailbox ownership.
19. Review a form and choose a better type for any fields that use `text` for a specialized value.
20. Identify which values are not sent when all radio buttons are unchecked and all checkboxes are clear.

## Coding challenges

### Challenge 1 - Account details

Create a form that collects a display name, email address, website, and phone number. Use the most suitable type for each field, connect labels, and add a submit button.

### Challenge 2 - Event booking

Build a booking form with a date, a time, a quantity, a radio group for attendance type, and checkboxes for optional extras. Use meaningful names and values.

### Challenge 3 - Theme preference

Create a form with a color picker and a range input for contrast strength. Add visible labels and short text that describes the range scale.

### Challenge 4 - Safe file upload interface

Build a file selection form with POST and `multipart/form-data`. Add a label, a clear submit button, and a note that the server must check the uploaded file.

### Challenge 5 - Repair input choices

Review a sample account form that uses a number input for a phone, a text input for an email, separate names for radio choices, and a hidden field treated as trusted. Replace each with a more suitable type or explanation.

## Quick review

- `type` selects the input's purpose and browser behavior. If omitted, it defaults to text.
- Choose a type that matches the information, and provide a visible label.
- Use radio inputs for one choice in a group and checkboxes for independent choices.
- Use `number` for quantities, not identifiers such as phone numbers or postal codes.
- Browser format checks do not prove that an email address or website is real.
- A password input masks characters but does not encrypt them.
- Hidden values can be inspected and changed, so verify them on the server.
- File selection needs a suitable form encoding and a server that handles the upload.

| [Previous: Choose the Right HTML Form Elements](075-choose-the-right-html-form-elements.md) | [Next: Set Rules for HTML Input Values](077-set-rules-for-html-input-values.md) |
| --- | ---: |

## References

- [input element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input)
