| [Previous: Collect User Input with HTML Forms](073-collect-user-input-with-html-forms.md) | [Next: Choose the Right HTML Form Elements](075-choose-the-right-html-form-elements.md) |
| --- | ---: |

# 074 - Configure Form Submissions with HTML Attributes

**Main idea:** Attributes on `<form>` control where submitted data goes, how it is sent, where the response appears, whether browsers can suggest saved values, and whether built-in validation runs.

**Prerequisites:** Chapters 001 to 073

## What form attributes configure

The `<form>` element can use attributes to describe how a browser should submit its controls. These attributes configure the browser's request. They do not create the server that receives the request or decide how that server processes it.

This chapter focuses on `action`, `target`, `method`, `autocomplete`, and `novalidate`.

## Choose where data goes with `action`

The `action` attribute gives the destination that receives the form submission:

```html
<form action="/feedback" method="post">
    <label for="feedback">Your feedback</label>
    <textarea id="feedback" name="feedback" rows="4" cols="35"></textarea>
    <button type="submit">Send feedback</button>
</form>
```

Here, the browser sends the form to `/feedback`. A server must be available at that path and know how to handle the request. The attribute alone does not create a feedback service.

The action can be a path on the current website or a full URL:

```html
<!-- A path on the current website -->
<form action="/account/update" method="post">
    <!-- controls go here -->
</form>

<!-- A full destination URL -->
<form action="https://forms.example/submit" method="post">
    <!-- controls go here -->
</form>
```

The `.example` address is only a placeholder. Replace it with a real endpoint that is intended to receive the data.

If `action` is omitted, the browser submits to the current page address. For learning and maintenance, an explicit action often makes the intended destination easier to see:

```html
<form action="/search" method="get">
    <label for="term">Search</label>
    <input id="term" name="q" type="search">
    <button type="submit">Search</button>
</form>
```

## Select the request method with `method`

The `method` attribute tells the browser which HTTP method to use. HTML forms commonly use `get` or `post`:

```html
<form action="/search" method="get">
    <label for="search-term">Search books</label>
    <input id="search-term" name="q" type="search">
    <button type="submit">Find books</button>
</form>
```

GET places named values in the URL, such as `/search?q=poetry`. It suits searches and other requests that retrieve information. The resulting URL can be bookmarked or shared. Do not put passwords or private values in a GET request.

```html
<form action="/profile" method="post">
    <label for="display-name">Display name</label>
    <input id="display-name" name="displayName" type="text">
    <button type="submit">Save profile</button>
</form>
```

POST sends the values in the request body instead of adding them to the URL. It is commonly used when a request may create or change information on a server. POST does not encrypt data. Use HTTPS and handle submitted values safely on the server.

If `method` is omitted, the form uses GET. Writing the method explicitly helps readers understand the form's behavior:

```html
<form action="/catalog" method="get">
    <!-- search controls -->
</form>
```

Use lowercase `get` or `post` for clarity. The method value describes a request; the server still needs to support the request and perform the intended work.

## Choose where the response appears with `target`

The `target` attribute tells the browser where to display the response after submission:

| Value | Where the response appears |
| --- | --- |
| `_self` | The current browsing context. This is the default. |
| `_blank` | A new tab or window, depending on browser settings. |
| `_parent` | The parent browsing context when the form is inside a frame. |
| `_top` | The full top-level browsing context when inside a frame. |

For most forms, the default `_self` is appropriate:

```html
<form action="/search" method="get" target="_self">
    <label for="place">Find a place</label>
    <input id="place" name="q" type="search">
    <button type="submit">Search</button>
</form>
```

Use `_blank` when there is a clear reason to keep the original page open while displaying the response separately:

```html
<form action="/preview" method="get" target="_blank">
    <label for="draft-title">Preview title</label>
    <input id="draft-title" name="title" type="text">
    <button type="submit">Open preview</button>
</form>
```

The destination must return a response for the browser to display. A new tab does not make a missing server endpoint work.

## Let browsers suggest saved values with `autocomplete`

The `autocomplete` attribute gives the browser a hint about whether it may suggest previously entered values for controls in a form:

```html
<form action="/profile" method="post" autocomplete="on">
    <label for="profile-name">Name</label>
    <input id="profile-name" name="name" type="text">

    <label for="profile-email">Email</label>
    <input id="profile-email" name="email" type="email">

    <button type="submit">Save</button>
</form>
```

`autocomplete="on"` permits browser suggestions where the browser supports them. It does not force the browser to fill every field. Browser settings and each control's purpose can affect suggestions.

You can set the form's hint to `off`:

```html
<form action="/temporary-filter" method="get" autocomplete="off">
    <label for="temporary-code">Temporary filter</label>
    <input id="temporary-code" name="filter" type="text">
    <button type="submit">Apply</button>
</form>
```

Autocomplete is a convenience setting, not a security feature. Do not rely on `autocomplete="off"` to protect sensitive values or control browser password management.

## Control built-in checks with `novalidate`

Some controls use built-in browser validation. For example, an email input can be checked for a basic email format, and a required control must have a value before the browser submits the form:

```html
<form action="/join" method="post">
    <label for="member-email">Email address</label>
    <input id="member-email" name="email" type="email" required>
    <button type="submit">Join</button>
</form>
```

The boolean `novalidate` attribute tells the browser not to run its normal form validation before submitting:

```html
<form action="/test-submission" method="post" novalidate>
    <label for="test-email">Email address</label>
    <input id="test-email" name="email" type="email" required>
    <button type="submit">Test submit</button>
</form>
```

With `novalidate` present, the browser skips its built-in checks for this submission, even though the control has `required`. The attribute does not make invalid data correct. A server must validate any data it relies on.

Because validation helps people correct mistakes before submitting, do not add `novalidate` to an ordinary form without a specific reason. It can be useful for testing or when an application deliberately handles validation another way.

## Combine the attributes

Attributes can be used together to describe one form:

```html
<form
    action="/applications"
    method="post"
    target="_self"
    autocomplete="on"
>
    <p>
        <label for="applicant-name">Name</label>
        <input id="applicant-name" name="name" type="text" required>
    </p>

    <p>
        <label for="applicant-email">Email</label>
        <input id="applicant-email" name="email" type="email" required>
    </p>

    <button type="submit">Submit application</button>
</form>
```

This form sends a POST request to `/applications`, uses the current page context for the response, permits browser autocomplete suggestions, and runs the browser's normal checks for its required controls. The server at `/applications` must still receive and process the request.

## Compare common form setups

| Form purpose | Typical method | Why |
| --- | --- | --- |
| Search a catalog | `get` | Search terms can appear in a shareable URL |
| Filter a list | `get` | The request retrieves information using chosen filters |
| Send a contact message | `post` | The request sends information for server processing |
| Update a profile | `post` | The request may change stored information |

These are common choices, not substitutes for understanding the server's behavior. Choose an action and method that match the endpoint you are using.

## Common mistakes

### Pointing `action` at a page that cannot receive submissions

An action path is only a destination. Confirm that a server or service is configured to accept the request there.

### Using GET for private values

GET values appear in the URL and may be stored in browser history or shared. Do not place passwords or other private values in a GET form.

### Assuming POST encrypts the request

POST places values in the request body, but it does not provide encryption. Use HTTPS for transport security and process data safely on the server.

### Opening every response in a new tab

`target="_blank"` changes where the response appears. Use it only when a separate browsing context helps the user.

### Treating autocomplete as a privacy control

Autocomplete hints do not replace account security or careful data handling. Browsers can also make their own decisions about suggestions.

### Disabling validation and assuming the data is valid

`novalidate` skips browser checks. It does not verify the submitted values. The server must validate values before using them.

## Exercises

1. Add an `action` to a search form that sends requests to `/search`.
2. Write a form with an explicit GET method and explain where its values appear.
3. Change a search form to POST and explain why that method may not fit a bookmarkable search.
4. Give a profile update form a POST action at `/profile/update`.
5. Explain what a form does when its `action` attribute is omitted.
6. Add `target="_self"` to a form and explain why this matches the default behavior.
7. Add `target="_blank"` to a preview form and describe where its response opens.
8. Identify a case where opening a form response in a new tab could confuse a visitor.
9. Add `autocomplete="on"` to a profile form and explain what the hint means.
10. Add `autocomplete="off"` to a temporary filter form and explain why it is not a security feature.
11. Add `novalidate` to a test form that contains a required email field. Predict what browser check is skipped.
12. Explain why a server must still validate values from a form that has no `novalidate` attribute.
13. Explain why POST does not encrypt form values.
14. Choose a method for a product search and an account update. Give a reason for each choice.
15. Find the action, method, target, autocomplete, and novalidate settings in a sample form and describe their effect.

## Coding challenges

### Challenge 1 - Search page form

Build a form for searching a library catalog. Send it to `/library/search` with GET, use the current tab for the result, and include a labeled search control and submit button.

### Challenge 2 - Profile update form

Build a form for changing a member's display name and email address. Use a POST action at `/members/update`, set autocomplete to `on`, and include the browser's required and email checks.

### Challenge 3 - Preview in another tab

Create a form that sends an article title and category to `/article-preview` with GET. Set the response target to `_blank`. Add a short visible instruction that explains a preview will open separately.

### Challenge 4 - Validation test

Create two otherwise similar forms with a required email field. Leave normal validation enabled on one. Add `novalidate` to the other. Describe the difference when each form is submitted with an empty or malformed email value.

### Challenge 5 - Fix the configuration

Review a sample form that sends a password using GET, opens the response in a new tab without a reason, disables validation, and points to a missing destination. Rewrite its attributes for a suitable account update form and list what the server must provide.

## Quick review

- `action` names the destination that receives a form request.
- `method="get"` puts values in the URL and suits retrieval tasks such as searches.
- `method="post"` puts values in the request body, but it does not encrypt them.
- `target` chooses where the response appears. `_self` is the usual default; `_blank` opens another tab or window.
- `autocomplete` gives the browser a suggestion hint. It is not a security control.
- `novalidate` skips browser form validation. It does not make submitted values valid.
- A server must receive the request, validate data, and perform any required work.

| [Previous: Collect User Input with HTML Forms](073-collect-user-input-with-html-forms.md) | [Next: Choose the Right HTML Form Elements](075-choose-the-right-html-form-elements.md) |
| --- | ---: |

## References

- [Form element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/form)
