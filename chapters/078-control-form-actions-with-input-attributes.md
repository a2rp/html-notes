| [Previous: Set Rules for HTML Input Values](077-set-rules-for-html-input-values.md) | [Next: Check Form Entries Before Submission](079-check-form-entries-before-submission.md) |
| --- | ---: |

# 078 - Control Form Actions with Input Attributes

**Main idea:** Form-related input attributes can associate a control with a form, or let a submit button override where and how that form submits. They make it possible to offer different actions from one form.

**Prerequisites:** Chapters 001 to 077

## What form-related input attributes do

Some attributes on an `<input>` connect it to a form or adjust the submission when a particular submit control is used. These attributes are:

| Attribute | Purpose |
| --- | --- |
| `form` | Associates an input with a form by its `id` |
| `formaction` | Overrides the form's `action` for one submit control |
| `formenctype` | Overrides the form's encoding for one submit control |
| `formmethod` | Overrides the form's method for one submit control |
| `formtarget` | Overrides where the response appears for one submit control |
| `formnovalidate` | Skips browser validation for one submit control |

These attributes configure how the browser submits data. They do not create a server or replace server-side validation.

## Connect an input to a form with `form`

Usually, inputs are placed between a form's opening and closing tags. The `form` attribute also lets an input outside those tags belong to a form. Its value must match the form's `id`:

```html
<form id="profile-form" action="/profile" method="post">
    <label for="profile-name">Name</label>
    <input id="profile-name" name="name" type="text">

    <button type="submit">Save profile</button>
</form>

<label for="profile-email">Email address</label>
<input id="profile-email" name="email" type="email" form="profile-form">
```

Although the email input is outside the `<form>` in the document, `form="profile-form"` associates it with the form whose `id` is `profile-form`. When that form is submitted, the named email value is included.

The label still needs to connect to the input using its own `for` and `id`. The input's `form` attribute associates it with a form, not with its label.

An external submit input can also be associated with the form:

```html
<form id="search-form" action="/search" method="get">
    <label for="search-text">Search</label>
    <input id="search-text" name="q" type="search">
</form>

<input type="submit" value="Find" form="search-form">
```

Use this attribute when page structure requires it. Keep controls and their labels logically close so the form remains easy to understand.

## Send one form to different destinations with `formaction`

The `formaction` attribute can override the form's `action` for a particular submit input. It applies to submit and image input types:

```html
<form action="/articles/publish" method="post">
    <label for="article-title">Article title</label>
    <input id="article-title" name="title" type="text">

    <label for="article-body">Article text</label>
    <textarea id="article-body" name="body" rows="8" cols="45"></textarea>

    <input type="submit" value="Publish article">
    <input type="submit" value="Save as draft" formaction="/articles/draft">
</form>
```

The first submit input uses the form's `/articles/publish` action. The second sends the same form data to `/articles/draft`. Each destination must be handled by the server.

`formaction` changes the destination for the submit control that was activated. It does not change the action for other buttons or permanently change the form element.

## Choose a method for one submit button with `formmethod`

The `formmethod` attribute overrides the form's `method` for one submit input. It can use `get` or `post`:

```html
<form action="/reports" method="post">
    <label for="report-month">Report month</label>
    <input id="report-month" name="month" type="month">

    <input type="submit" value="Save report">
    <input type="submit" value="Preview report" formmethod="get">
</form>
```

The first button sends a POST request because it uses the form's method. The second sends a GET request because its `formmethod` overrides the form method.

Use GET when a submission retrieves information and a URL with the chosen values can be bookmarked or shared. Do not send passwords or private values using GET. Use POST for actions that send or change data. POST does not encrypt a request, so use HTTPS and handle data safely on the server.

The `formmethod` setting affects the activated submit control only. The form's `method` remains unchanged for its other submit controls.

## Choose an encoding for one submit button with `formenctype`

The `formenctype` attribute overrides the form's `enctype` for one submit input. It applies when that submission uses POST:

```html
<form action="/documents" method="post">
    <label for="document-title">Document title</label>
    <input id="document-title" name="title" type="text">

    <label for="document-file">Choose a document</label>
    <input id="document-file" name="document" type="file">

    <input type="submit" value="Send details">
    <input
        type="submit"
        value="Upload document"
        formenctype="multipart/form-data"
    >
</form>
```

The `multipart/form-data` encoding is used for a POST form that sends files. In this example, selecting `Upload document` overrides the form's encoding for that submission. The server must be built to receive and safely process the uploaded file.

The regular form encoding is suitable for many text-only forms. `text/plain` is not a usual choice for production form processing. Match the encoding to what the server expects.

## Open one response in a different place with `formtarget`

The `formtarget` attribute overrides the form's `target` for one submit input:

```html
<form action="/catalog/search" method="get" target="_self">
    <label for="book-search">Search books</label>
    <input id="book-search" name="q" type="search">

    <input type="submit" value="Show results here">
    <input type="submit" value="Open results in a new tab" formtarget="_blank">
</form>
```

The first button shows its response in the current browsing context. The second requests a new tab or window, depending on browser settings. Use a separate tab only when that behavior helps the person understand the result.

## Skip browser checks for one submit with `formnovalidate`

The `formnovalidate` attribute skips the browser's normal form validation when its submit input is used. It overrides the form's validation setting for that submission:

```html
<form action="/application" method="post">
    <label for="applicant-email">Email address</label>
    <input id="applicant-email" name="email" type="email" required>

    <input type="submit" value="Submit application">
    <input type="submit" value="Save incomplete draft" formnovalidate>
</form>
```

The regular submit button runs the browser's checks, including the `required` and email checks. The draft button skips those checks so an incomplete draft can be sent. The server still needs to understand and validate the draft request.

`formnovalidate` only changes browser validation. It does not make an invalid value valid or remove server-side rules.

## Use the attributes together

A form can provide separate buttons for saving a draft and submitting a final version:

```html
<form id="application-form" action="/applications/submit" method="post" target="_self">
    <label for="applicant-name">Name</label>
    <input id="applicant-name" name="name" type="text" required>

    <label for="applicant-email">Email address</label>
    <input id="applicant-email" name="email" type="email" required>

    <label for="supporting-file">Supporting document</label>
    <input id="supporting-file" name="document" type="file">

    <input
        type="submit"
        value="Save draft"
        formaction="/applications/draft"
        formnovalidate
    >
    <input
        type="submit"
        value="Submit application"
        formenctype="multipart/form-data"
    >
</form>
```

The draft button sends to `/applications/draft` and skips browser validation. The final button uses the form action and validates the required fields. It also sends files with `multipart/form-data`. Both paths need server-side behavior that matches the selected action.

## Compare form settings with submit overrides

| Form setting | Input override | Effect when this input submits |
| --- | --- | --- |
| `action` | `formaction` | Sends the request to a different destination |
| `method` | `formmethod` | Uses a different request method |
| `enctype` | `formenctype` | Uses a different POST data encoding |
| `target` | `formtarget` | Displays the response in a different browsing context |
| validation enabled | `formnovalidate` | Skips browser validation for this submit |

These overrides belong on submit inputs. They apply to the submission triggered by that control, not to every future submission from the form.

## Common mistakes

### Pointing `form` at the wrong `id`

The value of `form` must exactly match the `id` of the form. If it does not match, the input will not be associated with the intended form.

### Confusing form association with label association

`form` connects an input to a form. A label still needs a matching `for` and `id`, or it should wrap the control.

### Putting `formaction` on a text input

`formaction` belongs on a submit or image input. It does not change how an ordinary text field is submitted.

### Expecting `formenctype` to work with GET

`formenctype` describes how POST data is encoded. Use POST when submitting uploaded files.

### Skipping validation without handling drafts

`formnovalidate` can send incomplete values. The server must distinguish that action and process it intentionally.

### Assuming a button override changes the form permanently

An override applies to the submit action from that button. Another submit input can still use the form's original attributes.

### Treating POST as encryption

POST places data in a request body, but it does not encrypt it. Use HTTPS for protected transport.

## Exercises

1. Give a form the `id` value `account-form` and associate an input outside the form with it.
2. Add a label to an external input and explain why `form` does not connect its label.
3. Create a form with an external submit input that uses the `form` attribute.
4. Add two submit inputs that send the same fields to two different paths with `formaction`.
5. Explain which destination is used when a submit input has `formaction` and its form has `action`.
6. Create a form that uses POST by default and a preview submit input that overrides it with GET.
7. Explain why a password field should not use a submit control with `formmethod="get"`.
8. Create a file upload submit input with `formenctype="multipart/form-data"`.
9. Explain why `formenctype` is useful with POST and file uploads.
10. Give two submit inputs different `formtarget` values and describe where their responses appear.
11. Add `formnovalidate` to a save-draft submit input beside a normal submit input.
12. Explain which browser checks are skipped by `formnovalidate` and which server checks remain necessary.
13. Identify which of the form-related overrides can be placed on a submit input and which are only for a form association.
14. Find an example where an external input has the wrong `form` value and correct it.
15. Describe what happens if a submit input uses `formaction` but the destination has no server handler.
16. Explain why choosing a new target tab should be a deliberate user experience decision.

## Coding challenges

### Challenge 1 - External search control

Create a GET search form with an `id`. Place its search button outside the form and connect that button using `form`. Keep the search label associated with its input.

### Challenge 2 - Save or publish

Build an article form with two submit inputs. One should send data to a draft path using `formaction`, and the other should use the form's default publish destination. Explain what each server endpoint must do.

### Challenge 3 - Preview or save

Create a form whose default method is POST. Add one submit input that uses `formmethod="get"` and `formtarget="_blank"` for a preview, while the other submits the saved result using the form defaults.

### Challenge 4 - Draft or final application

Build an application form with required fields and an optional file. Add one draft button with `formnovalidate` and a final submit button with `formenctype="multipart/form-data"`. Explain how the server should handle each path.

### Challenge 5 - Review submission behavior

Write a form with `action`, `method`, `target`, and `enctype`. Add submit inputs that override each setting in turn. Make a table describing the final destination, method, encoding, target, and validation behavior for every button.

## Quick review

- `form` associates an input with a form by matching the form's `id`.
- `formaction`, `formmethod`, `formenctype`, `formtarget`, and `formnovalidate` are submit-specific overrides.
- Use `formenctype="multipart/form-data"` with POST when sending files.
- `formnovalidate` skips browser validation for one submit control. The server still validates data.
- POST does not encrypt information. Use HTTPS and process data safely.
- Each destination and submission behavior must be supported by the receiving server.

| [Previous: Set Rules for HTML Input Values](077-set-rules-for-html-input-values.md) | [Next: Check Form Entries Before Submission](079-check-form-entries-before-submission.md) |
| --- | ---: |

## References

- [Form input attributes](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input)
