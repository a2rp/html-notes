| [Previous: Build Reusable HTML Components](104-build-reusable-html-components.md) | [Next: Make Forms Faster and More Helpful](106-make-forms-faster-and-more-helpful.md) |
| --- | ---: |

# 105 - Protect Pages with Practical HTML Security

**Main idea:** Use safer page markup and browser protections, while remembering that important security checks belong on the server too.

**Prerequisites:** Chapters 001 to 104

## Understand the layers of website security

HTML can help browsers handle content and controls more safely, but HTML alone cannot secure an entire website. The server must protect accounts, check permissions, validate submitted data, and control access to private information.

Treat every value from a visitor, URL, file, or external service as untrusted until it has been checked. Browser-side checks improve the experience, but visitors can change page code and send requests without using your form.

```text
Safer website
  Browser protections + careful page code + secure server rules
```

No single attribute or policy solves every security problem. Use several protections that fit the page and the data it handles.

## Use HTTPS for pages and resources

HTTPS protects data while it travels between a browser and a website. It helps prevent people on the network from reading or changing that traffic. HTTPS does not protect a site from every attack, and it does not make a compromised server safe.

Use HTTPS for the page and for resources it loads, such as scripts, images, fonts, and stylesheets. Loading an insecure HTTP resource inside an HTTPS page is called mixed content. Browsers may block insecure resources or warn about them.

```html
<link rel="stylesheet" href="https://static.example.test/site.css">
<script src="https://static.example.test/site.js" defer></script>
<img src="https://static.example.test/forest.jpg" alt="Pine trees around a lake">
```

Prefer same-origin paths for your own files:

```html
<script src="/scripts/site.js" defer></script>
<img src="/images/forest.jpg" alt="Pine trees around a lake">
```

When a live website uses HTTPS, check that every resource it loads also uses HTTPS. Do not assume that a visible lock icon means the website's content or business is trustworthy.

## Display visitor text as text

Cross-site scripting, often called XSS, can happen when untrusted content is interpreted as executable page markup or script. If a visitor enters text, display it as text with `textContent` instead of inserting it with `innerHTML`.

```html
<label for="display-name">Name</label>
<input id="display-name" type="text">
<button id="show-name" type="button">Show name</button>
<p id="greeting"></p>
```

```js
const nameInput = document.querySelector("#display-name");
const greeting = document.querySelector("#greeting");

document.querySelector("#show-name").addEventListener("click", () => {
    greeting.textContent = `Hello, ${nameInput.value}`;
});
```

If someone enters characters that look like HTML tags, `textContent` displays those characters instead of parsing them as elements.

```js
const visitorText = "<strong>Keep this as text</strong>";
greeting.textContent = visitorText;
```

Use `innerHTML` only when the HTML is trusted and intentionally constructed. If your feature truly needs to display user-authored rich HTML, use a reputable HTML sanitizer designed for that job. Do not try to create a sanitizer by removing a few tag names yourself.

## Keep page code separate from user content

Do not build a page by joining untrusted input into a string of HTML or JavaScript. Avoid inline event-handler attributes such as `onclick` and use a JavaScript event listener instead.

```html
<button id="save-button" type="button">Save</button>
<script src="/scripts/save.js" defer></script>
```

```js
document.querySelector("#save-button").addEventListener("click", () => {
    console.log("Save requested");
});
```

Keep behavior in JavaScript files and data in values or attributes. This makes the page easier to maintain and supports restrictive Content Security Policies.

## Open new tabs with a safe relationship

When a link opens a new tab, `rel="noopener"` prevents the opened page from using `window.opener` to control the page that opened it.

```html
<a href="https://example.test/guide" target="_blank" rel="noopener">
    Read the external guide
</a>
```

Modern browsers generally apply `noopener` behavior to `target="_blank"` links automatically, but writing it explicitly documents the intended relationship and supports older browsers. Add `noreferrer` only if you also intend to omit referrer information.

## Restrict an embedded page with sandbox

An `<iframe>` embeds another document. The `sandbox` attribute applies restrictions to the embedded page. An empty `sandbox` is the most restrictive form and disables capabilities such as scripts and form submission inside the frame.

```html
<iframe
    src="https://maps.example.test/embed/trailhead"
    title="Map showing the trailhead"
    sandbox
    loading="lazy"
></iframe>
```

Only add a permission when the embedded content needs it. For example, `sandbox="allow-scripts"` allows scripts but keeps other sandbox restrictions in place.

```html
<iframe
    src="https://demo.example.test/chart"
    title="Interactive trail chart"
    sandbox="allow-scripts"
></iframe>
```

Be especially careful about combining `allow-scripts` and `allow-same-origin` for content from the same origin as the parent page. That combination can let the framed page remove its sandbox restrictions. Sandboxing is not a substitute for hosting untrusted content on a separate origin.

## Add a Content Security Policy

A Content Security Policy, or CSP, tells the browser which sources a page is allowed to use for scripts and other resources. It can reduce the impact of some injection mistakes, but it does not replace safe output handling.

For a small demonstration, a policy can be placed near the start of the document's `<head>`:

```html
<head>
    <meta charset="utf-8">
    <meta
        http-equiv="Content-Security-Policy"
        content="default-src 'self'; script-src 'self'; object-src 'none'; base-uri 'self'"
    >
    <title>Trail guide</title>
    <script src="/scripts/site.js" defer></script>
</head>
```

Here, `'self'` allows resources from the same origin. `object-src 'none'` blocks object and embed resources, and `base-uri 'self'` restricts the page's base URL. The `script-src 'self'` rule blocks inline scripts and inline event-handler attributes, so the page must use permitted script files.

For a production site, configure CSP as an HTTP response header where possible. A header can express policies that a meta element cannot, including important frame controls. Begin with a policy that matches the site's actual resources, test it, and tighten it without breaking required features. Do not add broad exceptions such as `'unsafe-inline'` just to silence policy errors.

## Make forms safer

Use the right input type, a visible label, and an appropriate form method. A password input masks the characters on screen. It does not encrypt the value. HTTPS protects the form request while it travels to the server.

```html
<form action="/account/sign-in" method="post">
    <label for="account-email">Email</label>
    <input
        id="account-email"
        name="email"
        type="email"
        autocomplete="username"
        required
    >

    <label for="account-password">Password</label>
    <input
        id="account-password"
        name="password"
        type="password"
        autocomplete="current-password"
        required
    >

    <button type="submit">Sign in</button>
</form>
```

Using `method="post"` keeps form values out of the URL query string. POST does not encrypt data on its own. Send sensitive forms over HTTPS, and do not put passwords in query parameters.

## Validate form data on the server

HTML validation can help visitors enter data in the expected format. Attributes such as `required`, `minlength`, `max`, and `type="email"` provide useful browser checks. A visitor can bypass these checks, so the server must validate every submitted value again.

```html
<label for="quantity">Number of maps</label>
<input id="quantity" name="quantity" type="number" min="1" max="5" required>
```

The server should check that the quantity is within the allowed range, that the visitor is permitted to request maps, and that the value is safe to use. Never rely on a hidden input, disabled control, or browser validation as proof of permission.

```html
<!-- This hidden value can be changed by the visitor. -->
<input type="hidden" name="is-admin" value="false">
```

Never trust submitted identity, price, role, or permission values just because they came from your own form.

## Keep secrets out of page source

HTML, CSS, and JavaScript sent to a browser can be inspected by visitors. Do not put passwords, private API keys, signing secrets, or database credentials in a page or front-end JavaScript file.

```js
// Do not put a private server key in browser code.
const privateKey = "replace-this-with-a-secret";
```

Keep private credentials on a protected server. The page should request the feature from the server, and the server should verify the requester's identity and permission before using a secret.

## Understand what browser-side checks can do

Browser validation and careful HTML can prevent common mistakes and make forms easier to use. They cannot prove that a request is safe. A visitor can change HTML, edit JavaScript, or send a request directly to your server.

```text
Browser check: Is this field filled in?
Server check: Is this account allowed to change this record?
```

Use both layers for different purposes. Give clear feedback in the page, and enforce security rules on the server.

## Use external scripts with integrity checks when appropriate

If a page loads a library from a third-party CDN, Subresource Integrity can let the browser check that the downloaded file matches an expected hash. The `crossorigin` attribute is also needed for cross-origin integrity checks.

```html
<script
    src="https://cdn.example.test/library.min.js"
    integrity="sha384-REPLACE_WITH_THE_REAL_PUBLISHED_HASH"
    crossorigin="anonymous"
    defer
></script>
```

The hash above is a placeholder and will not validate a real file. Use the exact integrity value published for the specific version of the library. If the file changes, its integrity value must change too. Prefer trusted sources and load only third-party code the page actually needs.

## Common mistakes

- Assuming HTML alone can secure an entire website.
- Displaying visitor text with `innerHTML` when `textContent` is enough.
- Treating a password input as encryption.
- Assuming POST requests are encrypted without HTTPS.
- Sending private credentials in page source or front-end JavaScript.
- Trusting browser validation without checking submitted data on the server.
- Assuming a hidden input cannot be changed.
- Loading scripts, images, or styles over HTTP on an HTTPS page.
- Using `target="_blank"` without considering `noopener`.
- Embedding untrusted pages without iframe sandbox restrictions.
- Adding iframe permissions without a clear need.
- Treating CSP as a replacement for safe input and output handling.
- Copying a CSP policy without checking which resources it blocks.
- Using a fake Subresource Integrity hash.

## Exercises

1. What does HTTPS help protect while data travels between a browser and a site?
2. Does HTTPS guarantee that a website's server is trustworthy?
3. What is mixed content?
4. Which DOM property should display visitor input as plain text?
5. What can happen when untrusted input is assigned to `innerHTML`?
6. What does XSS stand for?
7. What is the purpose of `rel="noopener"` on a new-tab link?
8. What does an empty iframe `sandbox` attribute do?
9. Why should iframe sandbox permissions be added only when needed?
10. What does a Content Security Policy tell the browser?
11. Does CSP replace safe output handling?
12. Why can `script-src 'self'` block an inline script?
13. What does `type="password"` do for a password field?
14. Why use POST for a sensitive form instead of putting its values in a URL?
15. Does POST encrypt the data by itself?
16. Why must the server validate form values even when HTML has `required`?
17. Why should a server not trust a hidden input for user permissions?
18. Where should private API keys and database passwords be stored?
19. What does Subresource Integrity check?
20. Name one browser-side check and one server-side security check.

## Coding challenges

### Challenge 1 - Display a visitor message safely

Create an input and a button that displays a visitor's message. Use `textContent`, handle an empty value, and test the page with text that looks like an HTML tag.

### Challenge 2 - Create a secure external link

Add an external resource link that opens in a new tab. Include `rel="noopener"`, and add a short accessible label that makes the destination clear.

### Challenge 3 - Sandbox an embedded demo

Embed a demonstration page in an iframe with a title and an empty `sandbox` attribute. Add only the minimum permission needed for your chosen demo, then explain what that permission allows.

### Challenge 4 - Build a safer sign-in form

Create a sign-in form with associated labels, an email input, a password input, autocomplete tokens, and POST submission. Explain which protections still need to happen on the server and why HTTPS is required.

### Challenge 5 - Add a basic content policy

Create a page that loads its script from a same-origin file and uses a restrictive CSP for that resource. Check the browser console for blocked content, remove inline script and inline event handlers, and describe why the policy does not replace safe output handling.

## Quick review

- Use HTTPS for the page and the resources it loads.
- Display untrusted text with `textContent` and avoid unsafe HTML injection.
- Use `rel="noopener"` for links opened in a new tab.
- Restrict embedded pages with iframe sandbox permissions chosen for the task.
- Use CSP as one protective layer, not as a replacement for safe code.
- Use password fields and POST forms, but rely on HTTPS for transport protection.
- Validate data and enforce permissions on the server.
- Keep private secrets out of browser-delivered code.

| [Previous: Build Reusable HTML Components](104-build-reusable-html-components.md) | [Next: Make Forms Faster and More Helpful](106-make-forms-faster-and-more-helpful.md) |
| --- | ---: |

## References

- [OWASP HTML5 Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html)
