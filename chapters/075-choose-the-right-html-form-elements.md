| [Previous: Configure Form Submissions with HTML Attributes](074-configure-form-submissions-with-html-attributes.md) | [Next: Choose the Right HTML Input Type](076-choose-the-right-html-input-type.md) |
| --- | ---: |

# 075 - Choose the Right HTML Form Elements

**Main idea:** HTML forms use different elements for different jobs. Choose controls for the kind of information a person needs to enter, label each control, and group related choices so the form is clear and usable.

**Prerequisites:** Chapters 001 to 074

## A form is made from several elements

The `<form>` element wraps controls that belong to one submission. Inside it, use elements such as `<input>`, `<label>`, `<select>`, `<textarea>`, and `<button>` to build the parts a person can interact with.

Related controls can be grouped with `<fieldset>` and named with `<legend>`. A `<datalist>` can suggest values for an input. An `<output>` can show a calculated result.

Each element has a specific role. Use the element that matches the task instead of choosing an element only because it looks a certain way in the browser.

## Use `<form>` to group controls

The `<form>` element identifies the controls that are submitted together:

```html
<form action="/newsletter" method="post">
    <label for="newsletter-email">Email address</label>
    <input id="newsletter-email" name="email" type="email">
    <button type="submit">Subscribe</button>
</form>
```

The action and method describe where and how the browser sends the data. A server or form service must receive and process the submission. A form does not save or email information on its own.

Do not place one `<form>` inside another. If a page needs two independent submissions, place two separate forms next to each other in the document.

## Use `<input>` for compact controls

The `<input>` element creates a control. Its `type` attribute determines what kind of control appears:

```html
<label for="nickname">Nickname</label>
<input id="nickname" name="nickname" type="text">
```

```html
<label for="contact-email">Email address</label>
<input id="contact-email" name="email" type="email">
```

```html
<label>
    <input type="checkbox" name="updates" value="weekly">
    Send me a weekly update
</label>
```

Each input has its own purpose and behavior. This chapter uses a few common types to show how the elements fit together. More input types are covered separately.

## Connect text with `<label>`

A `<label>` gives a control a clear name. Connect a label with `for` and `id`:

```html
<label for="member-name">Your name</label>
<input id="member-name" name="name" type="text">
```

The `for` value must match the control's `id`. An `id` must be unique in the page. Clicking the label moves focus to its control. When a label describes a checkbox or radio button, clicking its text also toggles that control.

You can also wrap a control in its label:

```html
<label>
    <input type="radio" name="delivery" value="pickup">
    Pick up in store
</label>
```

Do not use a placeholder as the only label. Keep a visible label so the purpose stays clear while someone types.

## Make a menu with `<select>` and `<option>`

Use `<select>` when a person chooses from a set of options:

```html
<label for="course">Choose a course</label>
<select id="course" name="course">
    <option value="html">HTML foundations</option>
    <option value="css">CSS foundations</option>
    <option value="javascript">JavaScript basics</option>
</select>
```

Each `<option>` is one choice. The visible text helps the person decide, and the `value` is the value associated with that choice when submitted. If no option is marked `selected`, the first option is selected by default.

Choose a meaningful initial option:

```html
<label for="size">Choose a size</label>
<select id="size" name="size">
    <option value="small">Small</option>
    <option value="medium" selected>Medium</option>
    <option value="large">Large</option>
</select>
```

Use `<optgroup>` to organize a long menu into named groups:

```html
<label for="workshop">Choose a workshop</label>
<select id="workshop" name="workshop">
    <optgroup label="Design">
        <option value="color">Color basics</option>
        <option value="layout">Page layout</option>
    </optgroup>
    <optgroup label="Development">
        <option value="html">HTML foundations</option>
        <option value="css">CSS foundations</option>
    </optgroup>
</select>
```

Use groups to make related choices easier to scan, not to add unnecessary layers to a short menu.

## Allow multiple choices in a select menu

By default, a select menu lets a person choose one option. Add `multiple` to permit more than one selection:

```html
<label for="languages">Languages you want to study</label>
<select id="languages" name="languages" multiple size="4">
    <option value="html">HTML</option>
    <option value="css">CSS</option>
    <option value="javascript">JavaScript</option>
    <option value="python">Python</option>
</select>
```

The `size` attribute controls how many options are visible at once. The browser and operating system can affect how multiple selection works. Add a short instruction when the selection method might not be obvious.

For a few independently selectable options, checkboxes may be easier to understand than a multiple select menu:

```html
<fieldset>
    <legend>Pick topics</legend>

    <label>
        <input type="checkbox" name="topic" value="markup">
        Markup
    </label>

    <label>
        <input type="checkbox" name="topic" value="styling">
        Styling
    </label>
</fieldset>
```

## Let someone type more than one line with `<textarea>`

Use `<textarea>` for a comment, description, or message that may need more than one line:

```html
<label for="review">Your review</label>
<textarea id="review" name="review" rows="5" cols="40"></textarea>
```

The `rows` and `cols` attributes suggest a starting visible height and width. CSS can control the final appearance on a styled page.

Starting text goes between the opening and closing tags:

```html
<label for="question">Your question</label>
<textarea id="question" name="question" rows="4" cols="35">I would like to know more about...</textarea>
```

Unlike an input's `value` attribute, the initial text for a textarea is written inside the element.

## Group related controls with `<fieldset>` and `<legend>`

Use `<fieldset>` to group related form controls. Its `<legend>` gives the group a title:

```html
<fieldset>
    <legend>Preferred contact method</legend>

    <label>
        <input type="radio" name="contact" value="email">
        Email
    </label>

    <label>
        <input type="radio" name="contact" value="phone">
        Phone
    </label>
</fieldset>
```

The shared `name` makes the radio buttons one choice group. The fieldset and legend describe the group so its choices make sense together.

Fieldsets can also group related text controls:

```html
<fieldset>
    <legend>Delivery address</legend>

    <label for="street">Street</label>
    <input id="street" name="street" type="text">

    <label for="postal-code">Postal code</label>
    <input id="postal-code" name="postalCode" type="text">
</fieldset>
```

Use a fieldset when the controls form a meaningful group. A fieldset is not a general-purpose layout container.

## Provide suggestions with `<datalist>`

A `<datalist>` connects a set of suggestions to an input using the input's `list` attribute and the datalist's `id`:

```html
<label for="favorite-browser">Favorite browser</label>
<input id="favorite-browser" name="browser" list="browser-options">

<datalist id="browser-options">
    <option value="Firefox">
    <option value="Chrome">
    <option value="Safari">
    <option value="Edge">
</datalist>
```

The `list` value must match the datalist `id`. Suggestions can help someone enter a value, but the input remains editable. A person can usually type a value that is not in the suggestion list.

Compare a datalist with a select menu:

| Element | How the person chooses |
| --- | --- |
| `<select>` | Chooses from the listed options |
| `<input list="...">` with `<datalist>` | Can choose a suggestion or type another value |

Use a select menu when the person must choose from a defined set. Use a datalist when suggestions are helpful but other text should remain possible.

## Show a calculated result with `<output>`

The `<output>` element displays the result of a calculation or an action. It does not work out the result by itself. A script or another calculation mechanism must update its contents.

Here is a small live total that updates when either number changes:

```html
<form oninput="total.value = Number(first.value) + Number(second.value)">
    <label for="first-number">First number</label>
    <input id="first-number" name="first" type="number" value="2">

    <label for="second-number">Second number</label>
    <input id="second-number" name="second" type="number" value="3">

    <p>Total: <output name="total" for="first-number second-number">5</output></p>
</form>
```

The `oninput` code is JavaScript. It reads the two input values and updates the output. The `for` attribute on `<output>` associates it with the controls that contribute to the result.

Keep this distinction in mind: HTML provides the output element, but code must calculate and update a changing result. A displayed result should not be treated as trusted data by a server.

## Add buttons with an explicit type

Use `<button>` for an action a person can activate. Inside a form, make its type explicit:

```html
<button type="submit">Send message</button>
<button type="reset">Clear entered values</button>
<button type="button">Show help</button>
```

- `type="submit"` submits the form.
- `type="reset"` restores controls to their initial values.
- `type="button"` does not submit or reset the form by itself.

The button's visible content names its action. Do not rely on a browser's default button type when you can state the intent directly.

## Combine several elements in one form

This example combines a select menu, grouped checkboxes, a textarea, and an explicit submit button:

```html
<form action="/workshop-interest" method="post">
    <p>
        <label for="workshop-choice">Workshop</label>
        <select id="workshop-choice" name="workshop">
            <option value="html">HTML foundations</option>
            <option value="css">CSS foundations</option>
        </select>
    </p>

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
    </fieldset>

    <p>
        <label for="attendee-note">Anything else we should know?</label>
        <textarea id="attendee-note" name="note" rows="4" cols="35"></textarea>
    </p>

    <button type="submit">Send interest</button>
</form>
```

The `/workshop-interest` path is an example. A working site needs a server or service at that address to receive the submitted values.

## Choose an element for the task

| Element | Use it for |
| --- | --- |
| `<form>` | Grouping controls for one submission |
| `<input>` | A compact control whose behavior depends on its type |
| `<label>` | Naming a control and connecting text to it |
| `<select>` and `<option>` | Choosing from a defined menu |
| `<optgroup>` | Giving related options a shared heading |
| `<textarea>` | Entering longer, multi-line text |
| `<fieldset>` and `<legend>` | Grouping related controls and naming the group |
| `<datalist>` | Offering suggestions while allowing typed values |
| `<output>` | Displaying a result updated by code |
| `<button>` | Activating a submit, reset, or scripted action |

## Common mistakes

### Using a select menu when typed values should be allowed

A select menu asks the user to choose from its options. If other values should be accepted, use an input with a datalist or another suitable control.

### Using a datalist when the choice must be restricted

Datalist suggestions do not force someone to choose a listed value. Use a select menu when the set of valid choices is fixed.

### Forgetting `<option>` values

Use clear `value` attributes when the server needs a stable value that may differ from the visible wording.

### Grouping controls without a legend

A fieldset should have a helpful legend when it groups related questions. The legend tells people what the group means.

### Expecting `<output>` to calculate by itself

The output element displays a result. Add code that calculates and updates it if the value should change.

### Leaving a button's type unclear

State `submit`, `reset`, or `button` explicitly so the button's behavior is clear.

## Exercises

1. Create a form with a text input, a label, and a submit button.
2. Connect a label to an input using matching `for` and `id` values.
3. Add a select menu with four options and a meaningful `value` for each one.
4. Mark one option as initially selected and explain what `selected` does.
5. Group six menu options using two `<optgroup>` elements.
6. Create a multiple-line comment field and set its initial visible rows and columns.
7. Add starting text to a textarea and explain where that text belongs in the markup.
8. Group three radio buttons with a fieldset and a legend.
9. Group three checkboxes with a fieldset and a legend.
10. Connect an input to a datalist. Explain what the matching `list` and `id` values do.
11. Explain the difference between suggestions from a datalist and options in a select menu.
12. Create a number input and an output element for a calculated result. Identify what must update the result.
13. Create one submit button, one reset button, and one regular button with explicit types.
14. Explain why an output value should not be trusted by a server.
15. Choose a suitable form element for a long message, a fixed list of countries, optional interests, and a changing total.
16. Find an example that nests forms and rewrite it with separate, valid forms.

## Coding challenges

### Challenge 1 - Event registration

Build a registration form with a name input, an email input, a select menu for session time, a fieldset with radio buttons for attendance mode, and a submit button. Give every control a visible label and a submitted name.

### Challenge 2 - Workshop preferences

Create a form that uses a select menu to choose one course, checkboxes to choose several topics, and a textarea for additional notes. Use fieldsets and legends to group related choices.

### Challenge 3 - Suggested city input

Create a city input with a datalist containing at least five suggestions. Add a paragraph explaining why a datalist is different from a select menu.

### Challenge 4 - Simple total calculator

Create two number inputs and an `<output>` that displays their total. Update the result when either input changes. Label both controls and explain which code updates the output.

### Challenge 5 - Repair a confusing form

Start with a form that has unlabeled controls, an ungrouped set of radio buttons, an unexplained reset button, and a select menu used for free-form text. Replace or improve each element so the choices and actions are understandable.

## Quick review

- `<form>` groups controls that are submitted together.
- `<label>` gives a control an understandable name.
- `<input>`, `<select>`, `<textarea>`, and `<button>` provide different kinds of interaction.
- `<fieldset>` and `<legend>` group related controls and describe the group.
- `<option>` defines a select choice, and `<optgroup>` organizes related choices.
- `<datalist>` suggests values but does not restrict the input to those suggestions.
- `<output>` displays a result that code must calculate or update.
- Give buttons an explicit `type` so their actions are clear.

| [Previous: Configure Form Submissions with HTML Attributes](074-configure-form-submissions-with-html-attributes.md) | [Next: Choose the Right HTML Input Type](076-choose-the-right-html-input-type.md) |
| --- | ---: |

## References

- [Form controls](https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Your_first_form)
