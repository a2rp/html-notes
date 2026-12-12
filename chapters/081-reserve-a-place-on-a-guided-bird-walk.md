| [Previous: Show Task Progress and Measurements](080-show-task-progress-and-measurements.md) | [Next: Draw Pictures with HTML Canvas](082-draw-pictures-with-html-canvas.md) |
| --- | ---: |

# 081 - Reserve a Place on a Guided Bird Walk

**Main idea:** Build a complete HTML registration page for a small guided bird-watching walk. Use meaningful page structure, labels, fieldsets, appropriate input types, and clear instructions.

**Prerequisites:** Chapters 001 to 080

## Project brief

Create a registration page for **Nightjar Field Walks**, a fictional local nature group. A visitor should be able to read what the walk involves and enter the information needed to request a place.

The project focuses on HTML. The form will not actually send a booking because a working submission needs a server endpoint. This page practices the structure and controls a real booking form would need.

### What the page needs

- A clear title and a short description of the walk.
- A form with a participant's name and contact email.
- A choice of walk date and preferred start time.
- A participant count with a sensible range.
- A choice of experience level.
- An optional note about access needs or equipment.
- A required agreement checkbox and a submit button.
- Helpful labels and instructions that do not depend on placeholder text.

## Start with the page structure

Use landmarks so the page has a clear outline. The header identifies the group, the main area contains the project, and the footer can give a small contact note:

```html
<body>
    <header>
        <p>Nightjar Field Walks</p>
    </header>

    <main>
        <h1>Reserve a place on a guided bird walk</h1>
        <p>Tell us who is coming and which walk works for you.</p>

        <!-- Add the reservation form here. -->
    </main>

    <footer>
        <p>Small groups help us keep the walk calm and welcoming.</p>
    </footer>
</body>
```

The comment marks the place where the next part will go. Replace it with the form rather than leaving the comment in the finished page.

## Add a form and identify its destination

Every form begins with a `<form>` element. The `action` names a server URL, and `method` describes how the browser sends the submitted values. For this learning page, use a placeholder action and explain that it must be replaced by a real endpoint before accepting registrations:

```html
<form action="/walk-reservations" method="post">
    <!-- Add labeled form controls here. -->
</form>
```

The URL `/walk-reservations` is an example destination, not a working service. Without a server route at that address, this page cannot save a reservation. Do not put private information in a URL by using a query string.

## Collect contact details

Give each control a visible label. The label's `for` value must match the control's `id`:

```html
<label for="visitor-name">Your name</label>
<input id="visitor-name" name="name" type="text" autocomplete="name" required>

<label for="visitor-email">Email address</label>
<input id="visitor-email" name="email" type="email" autocomplete="email" required>
```

The `name` attribute is the key used for the submitted value. An `id` connects a label to its control. `required` asks the browser to prevent an empty submission, and `type="email"` checks for a basic email shape. Browser checks are helpful but do not replace server validation.

Placeholders can show an example, but they should not replace labels. Labels remain available after someone starts typing:

```html
<label for="visitor-name">Your name</label>
<input id="visitor-name" name="name" type="text" placeholder="For example, Mira Patel" required>
```

## Ask for a date, time, and group size

Choose input types that match the information:

```html
<label for="walk-date">Preferred walk date</label>
<input id="walk-date" name="walk-date" type="date" required>

<label for="start-time">Preferred start time</label>
<input id="start-time" name="start-time" type="time" required>

<label for="guest-count">Number of participants</label>
<input id="guest-count" name="guest-count" type="number" min="1" max="6" value="1" required>
<p>Choose between 1 and 6 participants.</p>
```

The browser can provide suitable date and time controls. The number input's range makes the allowed group size clear to the browser. Keep a written instruction beside unusual limits so the visitor knows what to enter.

## Group related choices with fieldsets

Use `<fieldset>` to group related controls and `<legend>` to give that group a name. Radio buttons with the same `name` form one choice group:

```html
<fieldset>
    <legend>How familiar are you with bird-watching?</legend>

    <label>
        <input type="radio" name="experience" value="new" required>
        I am new to it
    </label>

    <label>
        <input type="radio" name="experience" value="some-experience">
        I have joined a few walks
    </label>

    <label>
        <input type="radio" name="experience" value="experienced">
        I go bird-watching regularly
    </label>
</fieldset>
```

Only one option in a radio group can be selected. Each option shares the same `name` but has a different `value`. The visible label describes what selecting that value means.

Checkboxes are for choices that can be selected independently. For example, a visitor might bring several useful items:

```html
<fieldset>
    <legend>What might you bring?</legend>

    <label>
        <input type="checkbox" name="equipment" value="binoculars">
        Binoculars
    </label>

    <label>
        <input type="checkbox" name="equipment" value="notebook">
        A notebook
    </label>
</fieldset>
```

Unlike the radio group, a visitor can check both boxes, one, or neither.

## Let visitors add a note

Use `<textarea>` when someone may need to write more than a short value:

```html
<label for="walk-note">Access needs or a question</label>
<textarea id="walk-note"
          name="note"
          rows="4"
          maxlength="500"
          placeholder="Share anything that would help us prepare"></textarea>
<p>This is optional. Please do not include sensitive medical details.</p>
```

The text between the opening and closing `<textarea>` tags would be its initial value. A placeholder is only a hint, so the visible label still tells the visitor what the field is for. Keep requests focused on information the organizer actually needs.

## Add consent and a submit button

Make an important agreement explicit and connect its wording to the checkbox:

```html
<label>
    <input type="checkbox" name="walk-guidelines" value="accepted" required>
    I agree to follow the walk leader's safety guidance.
</label>

<button type="submit">Request a place</button>
```

An unchecked required checkbox prevents normal submission in a supporting browser. A submit button sends the form to the action URL. It cannot create a saved booking unless the server handles the request.

## Complete project page

Combine the parts into one HTML document. This version includes document metadata, page landmarks, labels, related control groups, and a clear note about the request:

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Reserve a Nightjar Field Walk</title>
    </head>
    <body>
        <header>
            <p>Nightjar Field Walks</p>
            <p>Slow walks for curious neighbors</p>
        </header>

        <main>
            <h1>Reserve a place on a guided bird walk</h1>
            <p>
                Join a small morning group to notice local birds, learn their
                calls, and explore the paths at an unhurried pace.
            </p>

            <section aria-labelledby="walk-details-title">
                <h2 id="walk-details-title">Before you request a place</h2>
                <ul>
                    <li>Walks last about 90 minutes.</li>
                    <li>Groups have space for up to 6 participants.</li>
                    <li>Bring comfortable shoes and water.</li>
                </ul>
            </section>

            <section aria-labelledby="reservation-title">
                <h2 id="reservation-title">Your reservation request</h2>
                <p>Fields marked as required must be completed.</p>

                <form action="/walk-reservations" method="post">
                    <div>
                        <label for="visitor-name">Your name</label>
                        <input id="visitor-name"
                               name="name"
                               type="text"
                               autocomplete="name"
                               required>
                    </div>

                    <div>
                        <label for="visitor-email">Email address</label>
                        <input id="visitor-email"
                               name="email"
                               type="email"
                               autocomplete="email"
                               required>
                    </div>

                    <div>
                        <label for="walk-date">Preferred walk date</label>
                        <input id="walk-date"
                               name="walk-date"
                               type="date"
                               required>
                    </div>

                    <div>
                        <label for="start-time">Preferred start time</label>
                        <select id="start-time" name="start-time" required>
                            <option value="">Choose a time</option>
                            <option value="07:00">7:00 AM</option>
                            <option value="08:30">8:30 AM</option>
                            <option value="10:00">10:00 AM</option>
                        </select>
                    </div>

                    <div>
                        <label for="guest-count">Number of participants</label>
                        <input id="guest-count"
                               name="guest-count"
                               type="number"
                               min="1"
                               max="6"
                               value="1"
                               required>
                        <p>Choose between 1 and 6 participants.</p>
                    </div>

                    <fieldset>
                        <legend>Your bird-watching experience</legend>

                        <label>
                            <input type="radio" name="experience" value="new" required>
                            I am new to it
                        </label>

                        <label>
                            <input type="radio" name="experience" value="some-experience">
                            I have joined a few walks
                        </label>

                        <label>
                            <input type="radio" name="experience" value="experienced">
                            I go bird-watching regularly
                        </label>
                    </fieldset>

                    <fieldset>
                        <legend>What might you bring?</legend>

                        <label>
                            <input type="checkbox" name="equipment" value="binoculars">
                            Binoculars
                        </label>

                        <label>
                            <input type="checkbox" name="equipment" value="notebook">
                            A notebook
                        </label>
                    </fieldset>

                    <div>
                        <label for="walk-note">Access needs or a question</label>
                        <textarea id="walk-note"
                                  name="note"
                                  rows="4"
                                  maxlength="500"></textarea>
                        <p>This is optional. Please do not include sensitive medical details.</p>
                    </div>

                    <div>
                        <label>
                            <input type="checkbox" name="walk-guidelines" value="accepted" required>
                            I agree to follow the walk leader's safety guidance.
                        </label>
                    </div>

                    <button type="submit">Request a place</button>
                </form>
            </section>
        </main>

        <footer>
            <p>Nightjar Field Walks - leave only footprints and keep a little wonder.</p>
        </footer>
    </body>
</html>
```

The markup gives the page an original theme and a complete registration flow. The form action is still a sample endpoint. A server needs to receive the request, validate every submitted value, and confirm the reservation before this becomes a real booking service.

## Inspect the form data

The browser submits successful controls that have a `name`. Labels and IDs help people use the form, while names identify submitted values. For example:

```html
<input id="visitor-email" name="email" type="email">
```

The submitted field is named `email`. If a control has no `name`, its value is not included in the form submission. Disabled controls are not submitted either. A checked checkbox is submitted; an unchecked checkbox is not.

For repeated checkbox choices, each control can use the same name and a distinct value:

```html
<input type="checkbox" name="equipment" value="binoculars">
<input type="checkbox" name="equipment" value="notebook">
```

If both are checked, the form sends two `equipment` values. A server must be prepared to receive multiple values for that name.

## Common mistakes

- Using placeholder text instead of a visible label.
- Giving a label's `for` attribute a value that does not match the control's `id`.
- Forgetting `name`, so a control's value is not submitted.
- Giving radio options in one group different names, which prevents them from acting as one choice.
- Using radio buttons when a visitor may select several independent options.
- Using checkboxes when exactly one option must be chosen.
- Placing related radio buttons or checkboxes in a group without a `<fieldset>` and `<legend>`.
- Treating browser validation as a substitute for validation on the server.
- Believing the example endpoint saves a reservation even though no server route exists.
- Asking visitors for personal information that the organizer does not need.

## Exercises

1. Describe the purpose of the Nightjar Field Walk registration page in one sentence.
2. Identify the `header`, `main`, and `footer` in the finished page.
3. Explain why the form has both `id` and `name` on its controls.
4. Add a phone number field using an appropriate input type and label.
5. Add a second select option for a different walk time.
6. Change the participant limit to a maximum of 4 and update the visible instruction.
7. Add a radio choice for someone who has never joined a guided nature walk.
8. Add an optional checkbox for receiving future walk announcements.
9. Explain why all radio buttons for experience share the same `name`.
10. Explain why the equipment checkboxes share a name but have different values.
11. Remove the `name` from one control and describe what happens to its value on submission.
12. Write a useful placeholder for the notes field, then explain why it does not replace the label.
13. Add a `maxlength` of 300 to the note field and update its instruction.
14. Explain what the `required` attribute does for the email input and what it cannot guarantee.
15. Identify which values should be checked again by the server before accepting a request.
16. Explain why the example endpoint does not create a real reservation on its own.
17. Add a fieldset and legend for choosing a preferred walking pace.
18. Add a second required agreement checkbox about staying on marked paths.

## Coding challenges

### Challenge 1 - Add a walk location

Add a labeled select control for choosing between three fictional meeting points. Include an initial prompt option with an empty value and make the choice required.

### Challenge 2 - Make a family request

Extend the participant section so visitors can request a place for a group of up to 6. Keep the numeric range and visible instruction consistent. Add a field for the group contact's email.

### Challenge 3 - Ask about interests

Add a fieldset with checkboxes for bird calls, migration, local habitats, and photography. Allow more than one interest and use a different submitted value for each choice.

### Challenge 4 - Improve the confirmation wording

Add a short note before the submit button explaining that this form sends a request and that the organizer will confirm availability by email. Do not claim the booking is confirmed immediately.

### Challenge 5 - Review the complete form

Inspect every control. Confirm it has a visible label, a useful `name`, a suitable input type, and an appropriate required or optional status. Check that each label connects to its control and that related choices have a fieldset and legend.

## Quick review

- Use landmarks and headings to give the page a clear structure.
- A form's `action` points to a server endpoint and `method` controls how values are sent.
- A visible label should identify every form control.
- `id` connects a label to a control; `name` identifies a submitted value.
- Use radio buttons for one choice from a group and checkboxes for independent choices.
- Group related controls with `<fieldset>` and `<legend>`.
- Use input types and attributes that match the information being collected.
- Browser validation helps visitors, but the server must validate submitted data too.
- A form is not a working booking service until a server handles and confirms its request.

| [Previous: Show Task Progress and Measurements](080-show-task-progress-and-measurements.md) | [Next: Draw Pictures with HTML Canvas](082-draw-pictures-with-html-canvas.md) |
| --- | ---: |

## References

- [HTML forms](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms)
