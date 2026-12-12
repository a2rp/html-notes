| [Previous: Protect Pages with Practical HTML Security](105-protect-pages-with-practical-html-security.md) | [Next: Write HTML with XML Rules](107-write-html-with-xml-rules.md) |
| --- | ---: |

# 106 - Make Forms Faster and More Helpful

**Main idea:** Use browser autofill hints, mobile keyboard hints, result outputs, grouped controls, and `FormData` to improve form experiences.

**Prerequisites:** Chapters 001 to 105

## Make form completion easier

Forms can help visitors complete common tasks, such as signing up, contacting a team, or choosing an appointment. Small browser hints can reduce typing and make the form more comfortable to use.

This chapter covers four useful tools:

- `autocomplete` gives the browser a hint about what information a field expects.
- `inputmode` and `enterkeyhint` can suggest a useful mobile keyboard and action key.
- `<output>` can show the result of a calculation.
- `<fieldset>` and `FormData` help organize and work with form controls.

These tools improve convenience. They do not replace clear labels, good validation, or server-side handling.

## Help browsers autofill fields

The `autocomplete` attribute describes the kind of information expected in a field. A browser may use the hint to offer saved information. Autofill behavior is controlled by the browser and visitor, so the page should still work when no suggestion appears.

```html
<form action="/profile" method="post">
    <label for="full-name">Full name</label>
    <input
        id="full-name"
        name="fullName"
        type="text"
        autocomplete="name"
    >

    <label for="email-address">Email address</label>
    <input
        id="email-address"
        name="email"
        type="email"
        autocomplete="email"
    >

    <label for="phone-number">Phone number</label>
    <input
        id="phone-number"
        name="phone"
        type="tel"
        autocomplete="tel"
    >

    <button type="submit">Save profile</button>
</form>
```

Use a token that matches the field's purpose. A wrong hint may cause the browser to suggest the wrong saved value.

## Choose useful autocomplete tokens

Common tokens make the intended value more specific. Use the appropriate token on each control.

| Token | Information expected |
| --- | --- |
| `name` | Full name |
| `given-name` | First or given name |
| `family-name` | Family name |
| `email` | Email address |
| `tel` | Phone number |
| `street-address` | Street address |
| `address-level2` | City or locality |
| `postal-code` | Postal code |
| `country-name` | Country name |
| `username` | Account username |
| `current-password` | Existing password |
| `new-password` | New password |

For example, account creation and sign-in forms have different password purposes:

```html
<label for="new-password">Choose a password</label>
<input id="new-password" name="password" type="password" autocomplete="new-password">

<label for="current-password">Current password</label>
<input id="current-password" name="password" type="password" autocomplete="current-password">
```

The `autocomplete` value is a hint, not a command to reveal or save sensitive information. Browsers and password managers make their own decisions.

## Use autocomplete sections for repeated details

A form may ask for more than one address, such as a shipping and billing address. Add a section prefix so the browser can tell which group a value belongs to.

```html
<label for="ship-name">Shipping name</label>
<input id="ship-name" name="shippingName" autocomplete="section-shipping name">

<label for="ship-postal">Shipping postal code</label>
<input id="ship-postal" name="shippingPostal" autocomplete="section-shipping postal-code">

<label for="bill-name">Billing name</label>
<input id="bill-name" name="billingName" autocomplete="section-billing name">

<label for="bill-postal">Billing postal code</label>
<input id="bill-postal" name="billingPostal" autocomplete="section-billing postal-code">
```

The section name is a grouping hint. Use the same prefix for controls that belong together and a different prefix for another group.

## Suggest a mobile keyboard with inputmode

The `inputmode` attribute hints which virtual keyboard may be useful on a touchscreen device. It does not validate the entered value and does not change the control's data type.

```html
<label for="access-code">Access code</label>
<input id="access-code" name="accessCode" type="text" inputmode="numeric">
```

This is useful for numeric-looking values that are identifiers, not quantities. A postal code, access code, or account number may contain leading zeroes and should often remain text.

```html
<label for="postal-code">Postal code</label>
<input id="postal-code" name="postalCode" type="text" inputmode="numeric" autocomplete="postal-code">

<label for="price">Price</label>
<input id="price" name="price" type="number" min="0" step="0.01" inputmode="decimal">
```

Use `type="number"` when the value is a number that should support numeric rules. Use `inputmode` to hint at a keyboard when the value itself should stay text.

## Suggest the Enter key action

The `enterkeyhint` attribute suggests the label shown on a virtual keyboard's Enter key. Values include `enter`, `done`, `next`, `go`, `search`, and `send`.

```html
<label for="site-search">Search routes</label>
<input id="site-search" name="q" type="search" enterkeyhint="search">

<label for="one-time-code">One-time code</label>
<input id="one-time-code" name="code" inputmode="numeric" enterkeyhint="done">
```

The hint can make the next action clearer on a phone or tablet. It does not submit the form by itself and may be displayed differently by different devices.

## Calculate and show a result with output

The `<output>` element represents the result of a calculation or user action. Use its `for` attribute to identify the controls that contributed to the result.

```html
<form id="distance-form">
    <label for="morning-km">Morning distance in km</label>
    <input id="morning-km" name="morning" type="number" value="5" min="0" step="0.1">

    <label for="evening-km">Evening distance in km</label>
    <input id="evening-km" name="evening" type="number" value="3" min="0" step="0.1">

    <p>Total: <output id="distance-total" name="total" for="morning-km evening-km">8</output> km</p>
</form>
```

Use JavaScript to recalculate whenever a value changes:

```js
const distanceForm = document.querySelector("#distance-form");
const morningInput = document.querySelector("#morning-km");
const eveningInput = document.querySelector("#evening-km");
const totalOutput = document.querySelector("#distance-total");

function updateDistanceTotal() {
    const morning = Number(morningInput.value) || 0;
    const evening = Number(eveningInput.value) || 0;
    totalOutput.value = String(morning + evening);
}

distanceForm.addEventListener("input", updateDistanceTotal);
updateDistanceTotal();
```

The `input` event runs as the visitor changes a control. `Number()` converts the input's string value for addition. The output is useful feedback, but any submitted value that matters should still be recalculated or checked by the server.

## Group and disable related controls

Use `<fieldset>` to group related controls and `<legend>` to name the group. Adding `disabled` to a fieldset disables its form controls.

```html
<label>
    <input id="gift-option" type="checkbox" name="isGift">
    This order is a gift
</label>

<fieldset id="gift-details" disabled>
    <legend>Gift details</legend>

    <label for="recipient">Recipient name</label>
    <input id="recipient" name="recipient" autocomplete="name">

    <label for="gift-message">Gift message</label>
    <textarea id="gift-message" name="giftMessage"></textarea>
</fieldset>
```

Enable the fields when the checkbox is selected:

```js
const giftOption = document.querySelector("#gift-option");
const giftDetails = document.querySelector("#gift-details");

giftOption.addEventListener("change", () => {
    giftDetails.disabled = !giftOption.checked;
});
```

Disabled controls are not submitted with the form. If a field should be visible and submitted but not editable, `readonly` may be more appropriate for supported text controls. Read-only values are still not trustworthy for security decisions.

## Read form values with FormData

The `FormData` constructor collects the submitted form controls that have names. Use `get()` to read one value by its `name`, not its `id`.

```html
<form id="contact-card" action="/contact-preview" method="post">
    <label for="contact-name">Name</label>
    <input id="contact-name" name="name" value="Mina">

    <label for="contact-city">City</label>
    <input id="contact-city" name="city" value="Pune">

    <button type="submit">Preview</button>
</form>

<p id="preview"></p>
```

```js
const contactForm = document.querySelector("#contact-card");
const preview = document.querySelector("#preview");

contactForm.addEventListener("submit", (event) => {
    event.preventDefault();

    const formData = new FormData(contactForm);
    const name = formData.get("name");
    const city = formData.get("city");

    preview.textContent = `Hello ${name} from ${city}.`;
});
```

This example prevents the normal submission because it only shows a local preview. For a real form that should go to a server, keep a valid `action` and `method` and allow the browser to submit it unless JavaScript is intentionally handling the request.

## Remember the name attribute

The `name` attribute is the key used when form values are submitted and when `FormData` reads a value. An `id` connects a label to a control and is useful for selecting the control, but it does not replace `name`.

```html
<label for="favorite-trail">Favorite trail</label>
<input id="favorite-trail" name="trail" value="Cedar Loop">
```

```js
const data = new FormData(document.querySelector("form"));
console.log(data.get("trail")); // Cedar Loop
console.log(data.get("favorite-trail")); // null, because this is the id
```

Controls without a `name` are not included as named form entries. Disabled controls and unchecked checkboxes or radio buttons are also omitted from the submitted entry list.

## Read multiple values with getAll

Several controls may share a name, such as a group of checkboxes. `get()` returns one value. `getAll()` returns every value associated with that name.

```html
<form id="interests-form">
    <label><input type="checkbox" name="interests" value="birds"> Birds</label>
    <label><input type="checkbox" name="interests" value="plants"> Plants</label>
    <label><input type="checkbox" name="interests" value="maps"> Maps</label>
</form>
```

```js
const selectedInterests = new FormData(document.querySelector("#interests-form"))
    .getAll("interests");

console.log(selectedInterests); // For example: ["birds", "maps"]
```

Use `getAll()` when a name can have more than one selected value. Use a radio group when the visitor should choose at most one option.

## Read every form entry

You can loop through the key and value pairs in a `FormData` object. This can help create a preview or inspect the values before sending them.

```js
const formData = new FormData(contactForm);

for (const [name, value] of formData.entries()) {
    console.log(name, value);
}
```

For a file control, the value is a `File` object rather than a plain text string. Do not assume every `FormData` value can be displayed or concatenated as text.

```html
<form id="upload-form">
    <label for="photo">Choose a photo</label>
    <input id="photo" name="photo" type="file" accept="image/*">
</form>
```

```js
const uploadForm = document.querySelector("#upload-form");
const uploadData = new FormData(uploadForm);
const selectedFile = uploadData.get("photo");

if (selectedFile instanceof File) {
    console.log(selectedFile.name, selectedFile.size);
}
```

## Send FormData with fetch

When JavaScript intentionally submits a form, it can pass the `FormData` object to `fetch()`. The browser creates the correct multipart request body, including its boundary. Do not manually set the `Content-Type` header for a `FormData` body.

```html
<form id="contact-form" action="/api/contact" method="post">
    <label for="message">Message</label>
    <textarea id="message" name="message" required></textarea>
    <button type="submit">Send message</button>
</form>
<p id="submission-status" aria-live="polite"></p>
```

```js
const submissionForm = document.querySelector("#contact-form");
const submissionStatus = document.querySelector("#submission-status");

submissionForm.addEventListener("submit", async (event) => {
    event.preventDefault();

    const formData = new FormData(submissionForm);
    submissionStatus.textContent = "Sending...";

    try {
        const response = await fetch(submissionForm.action, {
            method: submissionForm.method,
            body: formData,
        });

        if (!response.ok) {
            submissionStatus.textContent = "The form could not be saved.";
            return;
        }

        submissionStatus.textContent = "Your details were saved.";
    } catch (error) {
        submissionStatus.textContent = "A network error prevented the form from being sent.";
        console.error(error);
    }
});
```

This pattern requires a server endpoint that accepts the form's request format. Handle network errors, validate all values on the server, and do not expose private credentials in the page.

## Keep progressive behavior in mind

Basic HTML forms should remain understandable without extra JavaScript. A page can still show labels and submit its form normally if a calculation preview or custom enhancement does not run.

Use JavaScript for enhancements such as a live estimate or local preview. Keep the form's `action`, `method`, labels, and useful browser behavior in the markup when a server submission is required.

## Common mistakes

- Assuming autocomplete suggestions will always appear.
- Using an autocomplete token that does not match the field's purpose.
- Treating `inputmode` as validation or as a data type.
- Using `type="number"` for a code where leading zeroes matter.
- Expecting `enterkeyhint` to submit a form by itself.
- Updating an output once but not when the inputs change.
- Joining numeric input strings without converting them to numbers.
- Assuming disabled controls are included in form submission.
- Using `id` instead of `name` when reading with `FormData`.
- Using `get()` when several checkboxes can share a name.
- Forgetting that unchecked checkboxes are omitted from form data.
- Preventing normal form submission without sending or saving the data another way.
- Setting a manual multipart `Content-Type` header for a `FormData` request.
- Assuming a form preview is a server-side validation or save.

## Exercises

1. What is the purpose of the `autocomplete` attribute?
2. Does autocomplete guarantee that a browser will fill a field?
3. Which autocomplete token is suitable for an email address?
4. Which token describes a newly chosen password?
5. What can an autocomplete section prefix help distinguish?
6. What does `inputmode` suggest to a browser?
7. Does `inputmode="numeric"` validate that the value contains only digits?
8. Why might a postal code be text instead of a number?
9. What does `enterkeyhint` suggest on a virtual keyboard?
10. What is the purpose of the `<output>` element?
11. Which event can update a result as form fields change?
12. Why should numeric input values be converted before addition?
13. What do `<fieldset>` and `<legend>` provide?
14. Are disabled controls included in the submitted form data?
15. What key does `FormData.get()` use to find a value?
16. What is the difference between `get()` and `getAll()`?
17. Why does a control need a `name` to appear as a named form entry?
18. What kind of value can `FormData` return for a file control?
19. Why should code not set multipart `Content-Type` manually for a FormData request?
20. When is it appropriate to call `event.preventDefault()` on form submission?

## Coding challenges

### Challenge 1 - Make a helpful contact form

Build a contact form with name, email, phone, and address fields. Add matching autocomplete tokens, correctly associated labels, and a normal server submission action.

### Challenge 2 - Improve a mobile code field

Create a form for a one-time numeric code that may begin with zeroes. Use text input, a numeric input mode, a useful Enter key hint, and a suitable autocomplete token. Explain why the value should not be treated as a number.

### Challenge 3 - Calculate an order estimate

Create quantity and price controls and an `<output>` that displays their product. Update the result on input, handle empty or invalid values, and explain why the server must calculate the final amount again.

### Challenge 4 - Add optional gift details

Make a checkbox that enables or disables a fieldset containing recipient and message fields. Use a legend, labels, and JavaScript. Check which fields are included in `FormData` before and after enabling them.

### Challenge 5 - Preview selected interests

Create a form with several checkboxes that share one name. Read all chosen values with `FormData.getAll()`, display a safe text preview, and handle the case when no box is checked.

## Quick review

- `autocomplete` hints at the kind of saved information a control expects.
- `inputmode` and `enterkeyhint` can improve mobile keyboard usability.
- `<output>` can display a calculation result.
- `<fieldset disabled>` disables every form control in that group.
- `FormData` reads named controls, and `getAll()` reads repeated values.
- Form controls need `name` values to be included as named entries.
- Use JavaScript to enhance a form without removing its useful HTML behavior.

| [Previous: Protect Pages with Practical HTML Security](105-protect-pages-with-practical-html-security.md) | [Next: Write HTML with XML Rules](107-write-html-with-xml-rules.md) |
| --- | ---: |

## References

- [HTML form validation](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Form_validation)
