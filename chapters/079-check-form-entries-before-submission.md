| [Previous: Control Form Actions with Input Attributes](078-control-form-actions-with-input-attributes.md) | [Next: Show Task Progress and Measurements](080-show-task-progress-and-measurements.md) |
| --- | ---: |

# 079 - Check Form Entries Before Submission

**Main idea:** HTML can ask for required values and check some formats or ranges before a form is submitted. These browser checks help people fix mistakes, but a server must validate submitted data again before using it.

**Prerequisites:** Chapters 001 to 078

## What validation means

Form validation checks whether entered values follow rules that the form describes. For example, a required name should not be empty, a number may need to stay inside a range, and a product code may need a particular format.

HTML provides built-in checks through input types and attributes. When a person tries to submit a form with an invalid value, the browser can stop the submission, focus the problem control, and show a message. The message wording and appearance depend on the browser and its language settings.

Basic built-in validation does not need JavaScript:

```html
<form action="/register" method="post">
    <label for="visitor-name">Name</label>
    <input id="visitor-name" name="name" type="text" required>

    <label for="visitor-email">Email address</label>
    <input id="visitor-email" name="email" type="email" required>

    <button type="submit">Create account</button>
</form>
```

The browser checks that both required fields have values and that the email value matches a basic email format. A server must still receive the request and check the values before creating an account.

## Make a field required

Add the boolean `required` attribute when a field must have a value:

```html
<label for="full-name">Full name</label>
<input id="full-name" name="name" type="text" required>
```

If someone submits the form without entering a name, a supporting browser prevents a normal submission and asks them to complete the field.

Required checkboxes must be selected:

```html
<label>
    <input type="checkbox" name="agreement" value="accepted" required>
    I agree to the terms
</label>
```

For a radio group, making one option required means the person needs to choose an option in that group:

```html
<fieldset>
    <legend>Preferred session</legend>

    <label>
        <input type="radio" name="session" value="morning" required>
        Morning
    </label>

    <label>
        <input type="radio" name="session" value="afternoon">
        Afternoon
    </label>
</fieldset>
```

Explain which fields are required in visible text. The browser's validation message may not explain why a value is needed.

## Use input types that check a basic format

Some input types validate that a value has a basic shape when submitted:

```html
<label for="email">Email address</label>
<input id="email" name="email" type="email" required>

<label for="website">Website address</label>
<input id="website" name="website" type="url">

<label for="quantity">Quantity</label>
<input id="quantity" name="quantity" type="number">
```

An email input checks a basic email format. A URL input checks a basic URL format. A number input expects a numeric value. These checks do not confirm that an email inbox exists, that someone owns it, that a website is safe, or that a number makes sense for your application.

An optional email field can be empty unless it is also marked `required`. If a person enters a value, the browser checks its format:

```html
<label for="optional-email">Email address, if you want a reply</label>
<input id="optional-email" name="email" type="email">
```

Use a visible label that explains whether the field is optional or required.

## Set numeric and date boundaries with `min` and `max`

Use `min` and `max` to describe the lowest and highest allowed values for supported types such as `number`, `date`, and `time`:

```html
<label for="age">Age</label>
<input id="age" name="age" type="number" min="18" max="120" required>
```

The browser can stop a normal submission when the value is below `18` or above `120`.

For a date field, use a date value in year-month-day form:

```html
<label for="event-date">Event date</label>
<input id="event-date" name="eventDate" type="date" min="2027-04-01" max="2027-09-30" required>
```

For a time field, use hour and minute values:

```html
<label for="opening-time">Opening time</label>
<input id="opening-time" name="openingTime" type="time" min="08:00" max="18:00" required>
```

Choose boundaries that match the real task. Server code should repeat important checks because a browser does not control every request sent to the server.

## Control number intervals with `step`

The `step` attribute defines the allowed interval for number, range, date, and time inputs where supported:

```html
<label for="portion-size">Portion size in grams</label>
<input id="portion-size" name="portionSize" type="number" min="50" max="500" step="50" value="100">
```

This example describes values in steps of `50`, starting from the minimum. Values such as `100` and `150` follow the interval. A value such as `125` does not.

Use a step that makes sense for the question. For a half-point rating:

```html
<label for="rating">Rating</label>
<input id="rating" name="rating" type="number" min="0" max="5" step="0.5" value="3">
```

## Limit text length

Use `minlength` and `maxlength` to describe a permitted text length:

```html
<label for="username">Username</label>
<input id="username" name="username" type="text" minlength="4" maxlength="16" required>
```

The value must have at least four characters and no more than sixteen. `maxlength` also limits how much a person can type into the control. A minimum length is checked when a person has entered a value. Use `required` as well when an empty value is not allowed.

The same length attributes can be used with a textarea:

```html
<label for="short-review">Review</label>
<textarea id="short-review" name="review" minlength="10" maxlength="300" rows="5" cols="40" required></textarea>
```

Explain the limit so people know how much detail to provide. If the server has a limit too, make the browser and server rules agree.

## Require a text format with `pattern`

The `pattern` attribute describes a required format for supported text-like inputs. It uses a regular expression:

```html
<label for="product-code">Product code</label>
<input
    id="product-code"
    name="productCode"
    type="text"
    pattern="[A-Z]{3}[0-9]{3}"
    title="Use three capital letters followed by three digits, such as ABC123."
    required
>
```

The pattern describes three uppercase letters followed by three digits. A value such as `ABC123` matches. A value such as `abc123` does not.

Show the expected format in visible instructions too. The `title` can help explain a browser message, but it should not be the only place where the rule is described.

`pattern` checks a non-empty value's shape. Add `required` separately if the field cannot be empty. Use patterns carefully. A rule that is stricter than the real requirement can reject valid entries.

## Combine several validation rules

Attributes can work together on one input:

```html
<label for="seats">Number of seats, from 1 to 8</label>
<input
    id="seats"
    name="seats"
    type="number"
    min="1"
    max="8"
    step="1"
    value="1"
    required
>
```

This control must have a value, and that value must be a whole number between `1` and `8`.

A text code can combine a pattern, a length range, and a required rule:

```html
<label for="room-code">Room code, such as R4B7</label>
<input
    id="room-code"
    name="roomCode"
    type="text"
    minlength="4"
    maxlength="4"
    pattern="[A-Z][0-9][A-Z][0-9]"
    title="Enter a capital letter, a digit, a capital letter, and a digit."
    required
>
```

All the rules should describe the same format. Test both values that should pass and values that should fail.

## Style fields after a person interacts

CSS can show whether a control has a valid or invalid value. The `:user-valid` and `:user-invalid` pseudo-classes apply after user interaction in supporting browsers:

```css
input:user-invalid,
textarea:user-invalid,
select:user-invalid {
    border: 2px solid #b42318;
}

input:user-valid,
textarea:user-valid,
select:user-valid {
    border: 2px solid #18794e;
}
```

Avoid using color alone to communicate an error or success. Add clear text near the field, an icon with an accessible name, or another visible indicator. Browser support for styling states can vary, so the form's meaning and native behavior must remain clear without these styles.

The `:valid` and `:invalid` pseudo-classes can also match controls based on their current values, even before someone tries to submit. This can make a required form appear full of errors as soon as it loads. The user-specific pseudo-classes can avoid that early styling in supporting browsers.

## Turn off browser validation with `novalidate`

The `novalidate` attribute on a form skips its built-in browser checks when submitted:

```html
<form action="/custom-checks" method="post" novalidate>
    <label for="custom-email">Email address</label>
    <input id="custom-email" name="email" type="email" required>

    <button type="submit">Continue</button>
</form>
```

With `novalidate`, the browser does not block this submission for an empty or malformed email. This can be useful when an application implements its own client-side feedback. That custom behavior must be deliberately built; HTML does not create it automatically.

Use `novalidate` only when there is a clear reason. It does not turn invalid data into valid data, and it does not disable server-side checks.

## Always validate on the server

Browser validation is a convenience for visitors. It can prevent common mistakes and explain what needs attention. It is not a security boundary.

A person can edit page markup, disable browser checks, or send a request without using the form. The server must check submitted values before saving them, displaying them, or using them to make decisions.

For example, a browser may require an age between 18 and 120, but server code must check the received value too:

```html
<label for="member-age">Age</label>
<input id="member-age" name="age" type="number" min="18" max="120" required>
```

The HTML rule improves the form experience. The server rule protects the application's data and behavior.

## A complete validated form

This example combines required controls, type checks, a text length, and a numeric range:

```html
<form action="/workshop-registration" method="post">
    <p>
        <label for="attendee-name">Name, at least 2 characters</label>
        <input id="attendee-name" name="name" type="text" minlength="2" maxlength="60" required>
    </p>

    <p>
        <label for="attendee-email">Email address</label>
        <input id="attendee-email" name="email" type="email" required>
    </p>

    <p>
        <label for="attendee-count">Number of attendees, from 1 to 4</label>
        <input id="attendee-count" name="count" type="number" min="1" max="4" step="1" value="1" required>
    </p>

    <label>
        <input type="checkbox" name="terms" value="accepted" required>
        I agree to the registration terms
    </label>

    <button type="submit">Register</button>
</form>
```

The browser helps check the entries before submission. The `/workshop-registration` endpoint must still validate and process the submitted values.

## Common validation mistakes

### Assuming a valid format proves a value is real

An email value can match a basic pattern without its mailbox existing. A URL can look correct without its website being reachable or trustworthy.

### Using only `minlength` for a required field

Use `required` when empty input is not allowed. A minimum length is a separate rule.

### Writing a complicated pattern without instructions

People need to know what the pattern expects. Provide a clear example and test values that should pass and fail.

### Making rules stricter than the real requirement

Patterns and length limits can reject valid names, addresses, or codes if the rules assume only one format. Set only rules that the application actually needs.

### Relying only on the browser

Browser rules can be skipped. Validate important values again on the server.

### Using color as the only error signal

Not everyone can distinguish the same colors. Include an error message or another clear indicator.

### Disabling validation without replacing it

`novalidate` skips browser checks. If custom validation is needed, implement clear feedback and keep server validation in place.

## Exercises

1. Make a name field required and describe what the browser does when it is empty.
2. Make one checkbox required and explain what the person must do before submitting.
3. Create an optional email field and explain when its format is checked.
4. Add a required URL field and describe what the browser can and cannot verify.
5. Create a number input that allows values from 1 to 12.
6. Add a date range for an event and use year-month-day values.
7. Add a time range for appointments between 09:00 and 17:00.
8. Require a username between 5 and 15 characters.
9. Explain the difference between `minlength` and `maxlength`.
10. Write a pattern for a code with two capital letters followed by four digits.
11. Add visible instructions and a title for the code format from the previous exercise.
12. Explain why a pattern should be paired with `required` when the field cannot be empty.
13. Create a rating input that accepts half-point increments from 0 to 5.
14. Style invalid fields after user interaction without using color as the only indicator.
15. Explain how `novalidate` changes browser behavior and what it does not change.
16. List two ways a request can reach a server without passing browser validation.
17. Review a form and decide which checks belong in HTML and which must also happen on the server.
18. Test a pattern with at least three values that should pass and three that should fail.

## Coding challenges

### Challenge 1 - Account registration

Build a registration form with a required name, email, and password. Add reasonable text length limits, visible labels, and short instructions for each rule. Explain what the server must validate again.

### Challenge 2 - Appointment request

Create a form with a required date and time inside business hours, a required email address, and a message with a maximum length. Make the limits understandable to the visitor.

### Challenge 3 - Product code checker

Create a required product code field that accepts three uppercase letters followed by three digits. Add a pattern, an explanatory title, and visible example text. Test passing and failing values.

### Challenge 4 - Accessible validation cues

Style valid and invalid fields after user interaction. Include a visible text area in the design where an error could be explained, and make sure the design does not depend on color alone.

### Challenge 5 - Server validation plan

Create an HTML order form with required fields and a quantity range. Then write a checklist of the same values and rules that the server must verify before it accepts the order.

## Quick review

- Browser validation can help people correct entries before submission.
- `required` makes a field mandatory. Input types such as `email`, `url`, and `number` check basic value formats.
- `min`, `max`, and `step` describe allowed numeric or date/time values.
- `minlength`, `maxlength`, and `pattern` describe text rules.
- Explain patterns and required fields with visible instructions.
- `novalidate` skips browser checks. It does not replace custom or server-side validation.
- The server must validate data before trusting or using it.
- Use text and other clear indicators alongside color to explain errors.

| [Previous: Control Form Actions with Input Attributes](078-control-form-actions-with-input-attributes.md) | [Next: Show Task Progress and Measurements](080-show-task-progress-and-measurements.md) |
| --- | ---: |

## References

- [Constraint validation](https://developer.mozilla.org/en-US/docs/Web/HTML/Constraint_validation)
