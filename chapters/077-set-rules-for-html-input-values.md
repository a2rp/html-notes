| [Previous: Choose the Right HTML Input Type](076-choose-the-right-html-input-type.md) | [Next: Control Form Actions with Input Attributes](078-control-form-actions-with-input-attributes.md) |
| --- | ---: |

# 077 - Set Rules for HTML Input Values

**Main idea:** Input attributes can set starting values, offer hints, limit or validate entries, and control whether a value can be changed. Use them to guide people, while remembering that important data still needs server-side validation.

**Prerequisites:** Chapters 001 to 076

## What input attributes do

An `<input>` element can have attributes that affect its value or behavior. The useful attributes depend on its `type`:

```html
<label for="seats">Number of seats</label>
<input id="seats" name="seats" type="number" min="1" max="6" value="1">
```

This number input starts at `1` and describes a range from `1` to `6`. Other attributes can set the number interval, show a hint, limit text length, or mark the field as required.

Browser checks help people catch some mistakes before submitting. They do not prove that submitted data is valid or allowed. A server must validate data before relying on it.

## Start with a value using `value`

The `value` attribute provides an initial value for many input types:

```html
<label for="given-name">Given name</label>
<input id="given-name" name="givenName" type="text" value="Asha">
```

For checkboxes and radio buttons, `value` is the value sent if the control is selected:

```html
<label>
    <input type="checkbox" name="interest" value="gardening">
    Gardening
</label>
```

Here the visible text is `Gardening`, while the submitted value is `gardening`. The `value` is not a label, so keep visible text beside the control.

## Suggest an example with `placeholder`

The `placeholder` attribute shows a short hint inside an empty input:

```html
<label for="order-code">Order code</label>
<input id="order-code" name="orderCode" type="text" placeholder="For example, AB-204">
```

Placeholder text disappears when someone enters a value. Use it for an example or extra hint, not as the only label. A visible label should still identify the control:

```html
<!-- The visible label tells what to enter. The placeholder gives an example. -->
<label for="postal-code">Postal code</label>
<input id="postal-code" name="postalCode" type="text" placeholder="For example, 560001">
```

## Require a value with `required`

The boolean `required` attribute asks the browser to prevent submission while a required control is empty:

```html
<label for="reply-email">Email address</label>
<input id="reply-email" name="email" type="email" required>
```

The browser can display a message and focus the control when the form is submitted without a value. Tell people which fields are required, and do not rely on the browser alone. A request can be sent without using your page, so the server must check required values too.

Checkboxes can also be required. A required checkbox must be checked before the browser allows normal submission:

```html
<label>
    <input type="checkbox" name="termsAccepted" value="yes" required>
    I agree to the terms
</label>
```

## Limit the amount of text with `maxlength` and `minlength`

Use `maxlength` to limit the number of characters someone can enter:

```html
<label for="short-bio">Short bio</label>
<input id="short-bio" name="bio" type="text" maxlength="80">
```

Use `minlength` to describe a minimum number of characters:

```html
<label for="screen-name">Screen name</label>
<input id="screen-name" name="screenName" type="text" minlength="3" maxlength="20">
```

These attributes are most useful with text-like inputs. A server should repeat important length checks because a visitor can submit data without using the page's controls.

## Show a text input size with `size`

The `size` attribute gives a text-like input a suggested visible width measured in characters:

```html
<label for="reference-code">Reference code</label>
<input id="reference-code" name="referenceCode" type="text" size="12">
```

`size` changes how wide the control appears. It does not limit how much text can be entered. Use `maxlength` for an entry limit. CSS is usually better for precise page layout.

## Set number and date boundaries with `min` and `max`

For number and date-like inputs, `min` and `max` describe the lowest and highest permitted values:

```html
<label for="tickets">Tickets</label>
<input id="tickets" name="tickets" type="number" min="1" max="8">
```

```html
<label for="trip-start">Trip start date</label>
<input id="trip-start" name="tripStart" type="date" min="2027-01-01" max="2027-12-31">
```

For a time field, use time values:

```html
<label for="meeting-time">Meeting time</label>
<input id="meeting-time" name="meetingTime" type="time" min="09:00" max="17:00">
```

The browser may show that a value falls outside the stated range. The server must still check important limits.

## Control numeric steps with `step`

The `step` attribute describes the allowed interval for number, range, date, and time inputs where supported:

```html
<label for="temperature">Temperature adjustment</label>
<input id="temperature" name="temperature" type="number" min="-5" max="5" step="0.5" value="0">
```

This permits increments such as `-0.5`, `0`, and `0.5` within the range. A step can also represent whole number increments:

```html
<label for="guests">Guests</label>
<input id="guests" name="guests" type="number" min="1" max="20" step="1" value="1">
```

If a value does not match the step, browser validation may prevent a normal submission. Choose a step that makes sense for the question.

## Combine boundaries and steps

For a rating from zero to five that moves in half-point steps:

```html
<label for="rating">Rating</label>
<input id="rating" name="rating" type="number" min="0" max="5" step="0.5" value="3">
```

For a range control that represents a volume percentage:

```html
<label for="sound-level">Sound level</label>
<input id="sound-level" name="soundLevel" type="range" min="0" max="100" step="10" value="50">
```

Here, the input starts at `50` and advances in steps of `10` between `0` and `100`.

## Match text with `pattern`

The `pattern` attribute gives a regular expression that a text-like value must match for browser validation:

```html
<label for="member-code">Member code</label>
<input
    id="member-code"
    name="memberCode"
    type="text"
    pattern="[A-Z]{2}[0-9]{4}"
    title="Use two capital letters followed by four digits, such as AB1234."
>
```

This pattern describes exactly two uppercase letters followed by four digits. The `title` provides a useful explanation if the pattern does not match. Give people a visible description too, especially when the required format is not obvious.

Patterns are easy to make too strict. Use them only when a format is genuinely required, and make the expected format clear. Pattern checks in the browser do not replace server validation.

## Prevent editing with `readonly`

The boolean `readonly` attribute makes a supported input's value uneditable by the visitor:

```html
<label for="invoice-id">Invoice number</label>
<input id="invoice-id" name="invoiceId" type="text" value="INV-204" readonly>
```

A readonly value can still be focused and is generally included in form submission if it has a name. Readonly is not a security control. A submitted value can be changed outside the page, so verify it on the server.

## Disable a control with `disabled`

The boolean `disabled` attribute makes a control unavailable for interaction:

```html
<label for="closed-date">Registration closes</label>
<input id="closed-date" name="closedDate" type="date" value="2027-03-15" disabled>
```

A disabled control is not submitted with the form. Disabled controls also do not participate in normal browser validation. Use this when a control truly cannot be used, and do not use it only to make information look read-only.

| Attribute | Can the visitor edit it? | Is its value submitted? |
| --- | --- | --- |
| `readonly` | No | Usually yes, when it has a name |
| `disabled` | No | No |

## Connect suggestions with `list`

The `list` attribute connects an input to a `<datalist>` whose `id` has the same value:

```html
<label for="favorite-tool">Favorite tool</label>
<input id="favorite-tool" name="tool" type="text" list="tool-options">

<datalist id="tool-options">
    <option value="Code editor">
    <option value="Browser developer tools">
    <option value="Terminal">
</datalist>
```

The browser can suggest the listed values while the person types. Suggestions do not limit the field to those values. Use a select menu when the user must choose from a fixed list.

## Allow several values with `multiple`

The `multiple` attribute enables more than one value for input types that support it, such as email and file:

```html
<label for="notification-emails">Email recipients</label>
<input id="notification-emails" name="recipients" type="email" multiple>
```

For an email input, a person can enter multiple email addresses separated by commas. A file input with `multiple` allows selecting more than one file:

```html
<label for="attachments">Attachments</label>
<input id="attachments" name="attachments" type="file" multiple>
```

Only use `multiple` when the receiving application is ready to handle more than one value or file.

## Set the first radio or checkbox choice with `checked`

Use `checked` to make a radio input or checkbox start selected:

```html
<fieldset>
    <legend>Preferred contact method</legend>

    <label>
        <input type="radio" name="contactMethod" value="email" checked>
        Email
    </label>

    <label>
        <input type="radio" name="contactMethod" value="phone">
        Phone
    </label>
</fieldset>
```

For one radio question, use `checked` on at most one option. For checkboxes, any number may start checked. Only preselect options when the default is reasonable and clear to the person.

## Compare useful input attributes

| Attribute | What it does |
| --- | --- |
| `value` | Provides an initial value or a choice's submitted value |
| `placeholder` | Shows a short hint inside an empty text field |
| `required` | Asks the browser to require a value before normal submission |
| `minlength`, `maxlength` | Describe text length boundaries |
| `size` | Suggests the visible width of a text-like input |
| `min`, `max`, `step` | Describe numeric or date/time boundaries and intervals |
| `pattern` | Describes a text format with a regular expression |
| `readonly` | Prevents editing while generally keeping the value submittable |
| `disabled` | Disables interaction and excludes the value from submission |
| `list` | Connects an input to suggestions in a datalist |
| `multiple` | Allows multiple values for supported input types |
| `checked` | Selects a checkbox or radio input initially |

## Build a form with useful input rules

This form combines labels with starting values, a hint, a required email, and a numeric range:

```html
<form action="/workshop-registration" method="post">
    <p>
        <label for="participant-name">Name</label>
        <input id="participant-name" name="name" type="text" required minlength="2" maxlength="60">
    </p>

    <p>
        <label for="participant-email">Email</label>
        <input id="participant-email" name="email" type="email" required placeholder="name@example.com">
    </p>

    <p>
        <label for="participant-count">Number of participants</label>
        <input id="participant-count" name="participants" type="number" min="1" max="5" step="1" value="1">
    </p>

    <button type="submit">Register</button>
</form>
```

These attributes guide the browser and visitor. A server at `/workshop-registration` must still check the values and process the registration.

## Common mistakes

### Using placeholder text instead of a label

Placeholder text disappears when someone types. Keep a visible label and use a placeholder only for a short example or hint.

### Confusing `size` with `maxlength`

`size` affects visible width. `maxlength` limits the number of characters a person can enter into a text-like control.

### Treating browser validation as security

People and programs can submit requests without using your page. Validate important values on the server.

### Applying numeric rules to the wrong type

`min`, `max`, and `step` are useful for numbers, dates, and times. Use text length rules for text. Select attributes that apply to the input type.

### Using `disabled` when the value must be submitted

A disabled control is omitted from the form submission. If a value should be sent but not edited, readonly may be appropriate, but the server must still verify it.

### Assuming `readonly` protects a value

Readonly only affects the page control. It does not prevent a visitor from changing a request before it reaches the server.

### Writing an unclear pattern

A pattern that people cannot understand causes avoidable errors. Explain the expected format in visible text and test the pattern with examples.

## Exercises

1. Set an initial text value for a display name.
2. Add a placeholder example to an order code field while keeping a visible label.
3. Make an email input required and explain what the browser checks.
4. Require a checkbox for confirming a policy.
5. Limit a short message to 120 characters.
6. Add a minimum and maximum text length to a username field.
7. Set the visible width of a text input and explain why that does not limit its length.
8. Set a number input range from 2 to 12 in steps of 2.
9. Set the minimum and maximum dates for an event registration form.
10. Add a time input that describes opening hours from 09:00 to 18:00.
11. Write a pattern for a code with three uppercase letters and two digits. Explain the format in a title and visible hint.
12. Make an invoice number readonly and explain whether it can be changed outside the page.
13. Disable a control and explain whether its value will be submitted.
14. Connect a text input to a datalist with three suggestions.
15. Enable multiple file selection and describe what the server must be able to handle.
16. Mark one option in a radio group as checked by default.
17. Explain why placeholder text should not replace a label.
18. Find a form that relies on browser validation only and describe the server-side checks it needs.

## Coding challenges

### Challenge 1 - Account sign-up

Build a sign-up form with a required name, required email, and password field. Add useful length limits to the name. Keep labels visible and explain that the server still validates the data.

### Challenge 2 - Event booking limits

Create an event booking form with a required date inside a stated date range, a quantity from 1 to 6, and an optional note limited to 200 characters.

### Challenge 3 - Member code format

Create a member code field that accepts two capital letters followed by four digits. Add a pattern, visible format instructions, and an explanatory title. Test examples that should pass and fail.

### Challenge 4 - Contact preferences

Create a radio group with one preselected contact option, two independently selectable topic checkboxes, and a required agreement checkbox. Use clear values for every choice.

### Challenge 5 - File attachments

Create a form where someone can select several attachments and submit them to an example endpoint. Use the correct form encoding and explain that the server must check each uploaded file.

## Quick review

- Attributes such as `required`, `min`, `max`, `step`, and `pattern` can guide browser input and validation.
- Use `value` for a starting value or a choice's submitted value.
- Use placeholders as hints, never as the only label.
- `size` affects visible width, while `maxlength` limits text entry.
- `readonly` values can be submitted. `disabled` controls are not submitted.
- `list` connects suggestions, and `multiple` allows several values for supported input types.
- Browser checks help visitors but do not replace server-side validation.

| [Previous: Choose the Right HTML Input Type](076-choose-the-right-html-input-type.md) | [Next: Control Form Actions with Input Attributes](078-control-form-actions-with-input-attributes.md) |
| --- | ---: |

## References

- [Constraint validation](https://developer.mozilla.org/en-US/docs/Web/HTML/Constraint_validation)
