| [Previous: Describe Pages with Search and Sharing Metadata](072-describe-pages-with-search-and-sharing-metadata.md) | [Next: Configure Form Submissions with HTML Attributes](074-configure-form-submissions-with-html-attributes.md) |
| --- | ---: |

# 073 - Collect User Input with HTML Forms

**Main idea:** An HTML form groups controls that let a visitor enter or choose information. Labels explain each control, names identify submitted values, and the form's destination and method describe how the browser sends the data.

**Prerequisites:** Chapters 001 to 072

## What a form does

A form gives people a way to enter information, such as a search phrase, a contact message, or an order. HTML provides the controls and describes how they fit together.

A form can send data to a server, but HTML by itself does not save a message, send an email, or create an account. A server or another suitable service must receive and process the submission.

## Make a small form

The `<form>` element wraps the controls that belong to one submission. A label tells people what to enter, and a submit button asks the browser to send the form:

```html
<form action="/search" method="get">
    <label for="site-search">Search articles</label>
    <input id="site-search" name="q" type="text">
    <button type="submit">Search</button>
</form>
```

The `action` attribute names the destination that will receive the data. The `method` attribute tells the browser how to send it. Here, the browser sends a GET request to `/search`.

## Give each control a label

Use a `<label>` so people know what information a control expects. One way is to connect the label's `for` value to the control's `id`:

```html
<label for="full-name">Full name</label>
<input id="full-name" name="fullName" type="text">
```

The `for` and `id` values must match. Each `id` on a page should be unique. Clicking the label focuses its control, and assistive technology can use the label to identify the control.

A label can also wrap its control:

```html
<label>
    Email address
    <input name="email" type="email">
</label>
```

Do not rely on placeholder text as the only label. Placeholder text can disappear as someone types and may not provide a persistent, clear name for the control.

## Understand `id`, `name`, and `value`

These attributes have different jobs:

| Attribute | What it does |
| --- | --- |
| `id` | Identifies one element in the page and can connect it to a label |
| `name` | Supplies the key used for a control's submitted value |
| `value` | Supplies a value, such as a selected option or initial text |

For example:

```html
<label for="city">City</label>
<input id="city" name="city" type="text" value="Bengaluru">
```

The `id` connects the label. The `name` is the key sent with the form. The `value` is the starting text shown in the field. A control generally needs a `name` to contribute its value to the submitted form data.

## Choose an input type

The `type` attribute tells the browser what kind of input the control represents. It can also give the browser a chance to show a useful keyboard or basic format checks:

```html
<label for="name">Name</label>
<input id="name" name="name" type="text">

<label for="email">Email</label>
<input id="email" name="email" type="email">

<label for="phone">Phone</label>
<input id="phone" name="phone" type="tel">
```

Choose a type that matches the information. An email input can help catch a value with an invalid email format, but browser checks do not prove that the address exists. A server should validate important submitted data too.

## Let someone enter more than one line

Use `<textarea>` for a longer message. Unlike an `<input>`, its starting text goes between its opening and closing tags:

```html
<label for="message">Your message</label>
<textarea id="message" name="message" rows="5" cols="35">I would like to ask about...</textarea>
```

To start with an empty message, leave the space between the tags empty:

```html
<textarea id="message" name="message" rows="5" cols="35"></textarea>
```

## Offer a list of choices

Use `<select>` and `<option>` when someone should choose one item from a list:

```html
<label for="topic">Message topic</label>
<select id="topic" name="topic">
    <option value="question">General question</option>
    <option value="feedback">Feedback</option>
    <option value="support">Technical support</option>
</select>
```

The text inside each option is shown in the menu. Its `value` is the value sent for that option. If an option does not have an explicit `value`, its text is used as its value.

## Choose one option with radio buttons

Radio buttons are for one choice from a group. Give the choices in one group the same `name`, and give each choice its own `value`:

```html
<fieldset>
    <legend>Preferred contact method</legend>

    <label>
        <input type="radio" name="contactMethod" value="email">
        Email
    </label>

    <label>
        <input type="radio" name="contactMethod" value="phone">
        Phone
    </label>
</fieldset>
```

The shared name makes these choices one group. The different values tell the receiver which option was selected. `<fieldset>` groups related controls, and `<legend>` gives that group a title.

## Choose any number of options with checkboxes

Checkboxes let someone independently select zero, one, or several options:

```html
<fieldset>
    <legend>Topics you enjoy</legend>

    <label>
        <input type="checkbox" name="interests" value="design">
        Design
    </label>

    <label>
        <input type="checkbox" name="interests" value="coding">
        Coding
    </label>

    <label>
        <input type="checkbox" name="interests" value="writing">
        Writing
    </label>
</fieldset>
```

These checkboxes use the same name because they represent values for one field, `interests`. Only checked boxes contribute a value when the form is submitted.

## Add a submit button

A submit button sends its form when activated:

```html
<button type="submit">Send message</button>
```

Write `type="submit"` explicitly to make the button's purpose clear. A button inside a form can submit the form by default, but an explicit type is easier to understand and maintain.

Use `type="button"` for a button that should not submit the form, such as a control that will later be connected to JavaScript:

```html
<button type="button">Show help</button>
```

An input can also create a submit control, though `<button>` lets you place text or other simple content between its tags:

```html
<input type="submit" value="Send message">
```

## Choose between GET and POST

GET and POST send data in different parts of an HTTP request:

```html
<form action="/search" method="get">
    <label for="query">Search</label>
    <input id="query" name="q" type="search">
    <button type="submit">Find</button>
</form>
```

With GET, the browser puts submitted values in the URL, for example `/search?q=html`. This is useful for searches and other requests that retrieve information. The URL can be bookmarked or shared. Do not put passwords or other private values in a GET form.

```html
<form action="/feedback" method="post">
    <label for="feedback">Your feedback</label>
    <textarea id="feedback" name="feedback" rows="4" cols="35"></textarea>
    <button type="submit">Send feedback</button>
</form>
```

With POST, the browser sends values in the request body instead of adding them to the URL. POST is commonly used when sending information that may change or create data on the server. POST alone does not encrypt data. A real site should use HTTPS and handle submitted data safely on its server.

## Build a complete contact form

This example combines labels, different controls, and a POST destination:

```html
<form action="/contact" method="post">
    <p>
        <label for="contact-name">Your name</label>
        <input id="contact-name" name="name" type="text">
    </p>

    <p>
        <label for="contact-email">Email address</label>
        <input id="contact-email" name="email" type="email">
    </p>

    <p>
        <label for="contact-topic">Topic</label>
        <select id="contact-topic" name="topic">
            <option value="question">Question</option>
            <option value="feedback">Feedback</option>
        </select>
    </p>

    <p>
        <label for="contact-message">Message</label>
        <textarea id="contact-message" name="message" rows="6" cols="40"></textarea>
    </p>

    <button type="submit">Send message</button>
</form>
```

The `/contact` address is an example destination. It only works if a server is set up to receive a POST request there. Opening this HTML file by itself does not create a working contact service.

## Understand what gets submitted

For a control's value to be included in form data, it generally needs a `name`. Disabled controls are not submitted. An unchecked checkbox or radio button is not submitted. A selected radio button or checked checkbox contributes its value.

For example, if the user enters `Mira` and checks the `coding` box in this form:

```html
<form action="/interests" method="get">
    <label for="visitor">Name</label>
    <input id="visitor" name="name" type="text" value="Mira">

    <label>
        <input type="checkbox" name="interest" value="coding" checked>
        Coding
    </label>

    <button type="submit">Continue</button>
</form>
```

The submitted data includes name/value pairs similar to `name=Mira` and `interest=coding`. The browser encodes these pairs for the request. The server decides what to do with them.

## Keep forms easy to use

- Give every control a clear visible label.
- Make every `id` unique and match it with the label's `for` value.
- Give submitted controls meaningful `name` values.
- Group related controls with `<fieldset>` and `<legend>` when that improves clarity.
- Use the correct input type for the information being requested.
- Make button types explicit.
- Tell people what will happen when they submit the form.
- Never treat browser-side checks as a replacement for server-side validation.
- Do not nest one `<form>` inside another `<form>`.

## Common mistakes

### Using `id` but forgetting `name`

An `id` can connect a label to a control, but it is the `name` that supplies the field's key in submitted data. Add both when both jobs are needed.

### Giving every radio button a different name

Radio buttons with different names act like separate groups. Use the same name for options where a person should select only one answer.

### Omitting values from choices

Give radio buttons and checkboxes clear values so the server can tell which option was selected.

### Expecting HTML to store or email a message

The form describes controls and a request. A server or service must receive and process the request.

### Putting private information in a GET URL

GET values appear in the URL. Use an appropriate method and a secure server connection for sensitive data. Remember that POST is not encryption by itself.

## Exercises

1. Write a form that searches for a book using a GET request and a field named `q`.
2. Add a visible label to a text input and connect it with matching `for` and `id` values.
3. Add `id`, `name`, and `value` to a city input. Explain the separate purpose of each attribute.
4. Create name, email, and phone controls with appropriate input types.
5. Add a message field that allows several lines of text.
6. Create a select menu with three course options and clear submitted values.
7. Create a radio group for choosing one delivery option.
8. Create three checkboxes for selecting multiple newsletter topics.
9. Put a group of related radio controls inside a fieldset with a legend.
10. Explain why a label is still needed when an input has placeholder text.
11. Identify which controls in a sample form are missing a `name` and explain the effect.
12. Explain what happens to unchecked checkboxes when a form is submitted.
13. Choose GET or POST for a search form and for a feedback form. Explain your choices.
14. Explain why using POST does not by itself protect private data.
15. Explain why a form with `action="/contact"` may not work when opened as a local file.
16. Find and correct a form that has duplicate `id` values or mismatched label connections.
17. Explain why two forms must not be nested inside each other.

## Coding challenges

### Challenge 1 - Course finder

Build a search form for a learning site. Include a search input with a visible label, a useful `name`, a GET method, an example action, and a clearly named submit button.

### Challenge 2 - Workshop registration

Build a registration form for a weekend workshop. Collect a name and email address, let the visitor choose one session with radio buttons, and let them select any number of interests with checkboxes. Use labels, names, values, a fieldset, and a legend.

### Challenge 3 - Feedback form

Build a feedback form with a name field, an email field, a topic select menu, a multiline message, and a submit button. Use POST and an example server path. Add a short note in the page explaining that the form needs a server to process submissions.

### Challenge 4 - Review the submitted data

Create a small GET form with a text field, two checkboxes, a radio group, and a select menu. For each field, write down the `name` and possible submitted `value`. Predict which name/value pairs appear for one chosen set of answers.

### Challenge 5 - Make a form understandable

Start with a form that uses placeholder text instead of labels and has controls without names. Improve it by adding visible labels, matching unique IDs, meaningful names, appropriate input types, and explicit button types.

## Quick review

- Use `<form>` to group controls that are submitted together.
- Use a visible `<label>` for every control and connect it with `for` and `id`, or wrap the control in the label.
- Use `name` for a submitted field key. `id` and `name` have different purposes.
- Use radio buttons for one choice in a group and checkboxes for independent choices.
- Use `<textarea>` for longer text and `<select>` for a menu of options.
- Use GET for retrieval tasks such as searches, and POST when sending data that may change server state.
- A form needs a server or service to process its submission. POST does not encrypt data.

| [Previous: Describe Pages with Search and Sharing Metadata](072-describe-pages-with-search-and-sharing-metadata.md) | [Next: Configure Form Submissions with HTML Attributes](074-configure-form-submissions-with-html-attributes.md) |
| --- | ---: |

## References

- [HTML forms](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms)
