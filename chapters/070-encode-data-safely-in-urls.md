| [Previous: Describe Language and Text Direction in HTML](069-describe-language-and-text-direction-in-html.md) | [Next: Help HTML Pages Load Efficiently](071-help-html-pages-load-efficiently.md) |
| --- | ---: |

# 070 - Encode Data Safely in URLs

**Main idea:** Percent-encoding represents data inside a URL using percent signs and hexadecimal byte values. Encode a value when it contains characters that could be confused with URL structure, and use UTF-8 for text beyond basic ASCII.

**Prerequisites:** Chapters 001 to 069

## What a URL contains

A URL has parts that perform different jobs. For example:

```text
https://example.test/search?topic=html#results
```

| Part | Example | Purpose |
| --- | --- | --- |
| Scheme | `https` | Describes how the browser connects |
| Host | `example.test` | Identifies the site |
| Path | `/search` | Identifies a resource on the site |
| Query | `?topic=html` | Carries named values to the resource |
| Fragment | `#results` | Identifies a location within the page |

Characters such as `?`, `&`, `=`, and `#` can have structural meaning. If one of these characters is part of a value, encode it so it is read as data instead of as a separator.

## What percent-encoding looks like

A percent-encoded byte is written as `%` followed by two hexadecimal digits. A character can use one or more encoded bytes, depending on how it is represented in UTF-8.

```text
Space       %20
Ampersand   %26
Plus sign   %2B
Question mark %3F
Number sign %23
```

The hexadecimal letters can be uppercase or lowercase. Uppercase is common in examples because it is easy to scan.

## Encode data, not the URL structure

Keep the URL separators that provide the structure, and encode characters that belong to a value:

```text
Search for: red tea & cookies
Query value: red%20tea%20%26%20cookies
URL: https://example.test/search?q=red%20tea%20%26%20cookies&page=2
```

Here, `?` starts the query, `&` separates two query parameters, and `=` separates each parameter name from its value. The ampersand inside the search phrase becomes `%26` so it stays part of `q`.

In HTML markup, write the query separator ampersand as `&amp;` in the source:

```html
<a href="https://example.test/search?q=red%20tea%20%26%20cookies&amp;page=2">
    Search the catalog
</a>
```

The browser interprets `&amp;` as the ampersand character in the URL. The URL parameter separator remains `&`, while the ampersand that is part of the `q` value is encoded as `%26`.

## Common characters in URL values

When these characters appear as data in a URL component, they are commonly percent-encoded:

| Character in the value | Encoded form | Why it can need encoding |
| --- | --- | --- |
| Space | `%20` | Separates visible words but is not used literally in a URL component |
| `&` | `%26` | Separates query parameters |
| `=` | `%3D` | Separates a query name from its value |
| `?` | `%3F` | Starts a query |
| `#` | `%23` | Starts a fragment |
| `%` | `%25` | Starts a percent-encoded byte |
| `+` | `%2B` | Can represent a space in form-style query data |
| `/` | `%2F` | Separates path segments |

Whether a character needs encoding depends on which URL component it is in and whether it is data or structure. Do not encode all separators in a complete URL. Encode the individual value that could otherwise be mistaken for a separator.

## Spaces in URLs and form data

In a general URL component, a space is commonly represented as `%20`:

```text
https://example.test/files/garden%20notes.html
```

Form-style query data commonly represents a space as `+`:

```text
q=red+tea
```

The form-style representation also uses `%2B` for a literal plus sign, so it remains distinct from a space:

```text
Input text: C++ basics
Encoded form value: C%2B%2B+basics
```

Use `%20` when writing a general URL example. A browser-generated form query or `URLSearchParams` may use `+` for spaces.

## Encode non-English text with UTF-8

Text outside basic ASCII is first converted to UTF-8 bytes. Each byte is then written as `%` followed by its hexadecimal value.

For example, `é` is represented by the UTF-8 bytes `C3 A9`, so the word `café` becomes `caf%C3%A9` when percent-encoded:

```text
Readable value: café
UTF-8 bytes for é: C3 A9
Encoded value: caf%C3%A9
```

An emoji can use four UTF-8 bytes:

```text
Readable value: 🚀
Encoded value: %F0%9F%9A%80
```

The decoded value is the original text. Percent-encoding is a way to represent data in a URL. It is not encryption and does not hide sensitive information.

## Encode a path segment

If a file or page name contains spaces or punctuation, encode that name while keeping the actual path separators in place:

```html
<a href="/reading/garden%20notes.html">Open the garden notes</a>
<a href="/events/spring%20open%20day">View the event</a>
```

The `/` characters separate path segments. A space inside a segment is represented as `%20`.

## Encode a query parameter value

Query strings often contain one or more name-value pairs:

```text
?name=value&another-name=another-value
```

Suppose a page searches for `tea & toast`. The ampersand must be part of the `q` value, not a separator for another parameter:

```html
<a href="/search?q=tea%20%26%20toast&amp;sort=recent">
    Search recent posts
</a>
```

When the browser reads this HTML, the URL query contains `q=tea%20%26%20toast&sort=recent`. After decoding the `q` value, the search text is `tea & toast`.

## HTML escaping and URL encoding solve different problems

HTML escaping protects the markup syntax. URL percent-encoding protects the meaning of data inside a URL component. A link can need both:

```html
<a href="/search?q=tea%20%26%20toast&amp;sort=recent">
    Search
</a>
```

In this example:

- `%26` keeps the ampersand inside the search value.
- `&amp;` writes the parameter separator safely in HTML source.

Do not replace `%26` with `&amp;`. They handle different layers of the content.

## Let a form encode submitted values

An HTML form can send values as query parameters with `method="get"`. The browser encodes the form data when the visitor submits it:

```html
<form action="/search" method="get">
    <label for="search-term">Search the library</label>
    <input id="search-term" name="q" type="search">
    <button type="submit">Search</button>
</form>
```

If a visitor enters `café & tea`, the browser submits a query representation that keeps the text inside the `q` value. You do not need to hand-encode each possible input value in the HTML form.

Do not place secrets such as passwords or private tokens in a GET query. Query values can appear in the address bar, browser history, logs, and copied links. Encoding does not make them private.

## Build query strings with browser APIs

When JavaScript needs to add changing values to a URL, use the browser's `URL` and `URLSearchParams` APIs instead of joining strings by hand:

```js
const pageUrl = new URL("https://example.test/search");

pageUrl.searchParams.set("q", "café & tea");
pageUrl.searchParams.set("page", "2");

console.log(pageUrl.href);
```

The URL API handles encoding the parameter values and arranging the query string. A resulting URL may look like:

```text
https://example.test/search?q=caf%C3%A9+%26+tea&page=2
```

The plus sign represents a space in this form-style query serialization. The ampersand within the search text is percent-encoded, while the ampersand between parameters remains a separator.

For a single component in JavaScript, `encodeURIComponent()` can encode a value:

```js
const searchTerm = "café & tea";
const encodedTerm = encodeURIComponent(searchTerm);

console.log(encodedTerm);
```

This produces `caf%C3%A9%20%26%20tea`. Use it for a component value, not for an entire URL with its scheme, slashes, query, and fragment separators.

## Avoid common encoding mistakes

### Do not encode an entire URL as one value

Encoding a complete URL also encodes its structural punctuation. Encode the query value or path segment that needs encoding, and leave the URL's separators in place.

### Do not encode a value twice

If a space is already `%20`, encoding the percent sign again changes it to `%2520`. That represents the literal text `%20`, not a space.

```text
Original value: garden notes
Encoded once: garden%20notes
Encoded twice: garden%2520notes
```

Encode a raw value once at the point where it is added to a URL. Avoid encoding an already encoded value.

### Do not confuse plus with a space in every context

In form-style query data, `+` commonly represents a space. In other URL components, a plus sign can be a literal plus. Encode a literal plus as `%2B` when a form-style query needs to distinguish it from a space.

### Do not treat encoding as validation

Percent-encoding helps data fit in a URL component. It does not check whether the data is allowed or safe for an application. A server still needs to validate and handle received values correctly.

## Complete example: searchable book list

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Search the Reading Room</title>
    </head>
    <body>
        <main>
            <h1>Search the reading room</h1>
            <form action="/books" method="get">
                <label for="book-query">Title, author, or topic</label>
                <input id="book-query" name="q" type="search">
                <button type="submit">Find books</button>
            </form>

            <p>Example search:</p>
            <a href="/books?q=caf%C3%A9%20stories&amp;sort=title">
                Find café stories
            </a>
        </main>
    </body>
</html>
```

The browser encodes values entered into the GET form. The example link uses UTF-8 percent-encoding for `é`, `%20` for spaces, and `&amp;` for the separator in the HTML source.

## Exercises

1. Explain what the percent sign and two hexadecimal digits mean in `%20`.
2. Encode a space as `%20` in a path segment.
3. Explain why the ampersand in a search phrase such as `tea & toast` should become `%26`.
4. Write a link with two query parameters and use `&amp;` between them in HTML source.
5. Encode a literal plus sign as `%2B` in a form-style query value.
6. Explain the difference between `%20` and `+` when representing spaces.
7. Convert `café` into a UTF-8 percent-encoded value using the byte example in this chapter.
8. Explain why `café` becomes `caf%C3%A9` in UTF-8.
9. Describe the difference between HTML escaping and URL percent-encoding.
10. Explain what happens when `garden%20notes` is encoded a second time.
11. Add a GET search form with a label, search input, and submit button.
12. Identify which symbols in `/search?q=tea%20%26%20toast&amp;page=2` are URL separators and which are data.
13. Explain why percent-encoding is not encryption.
14. Use `URLSearchParams` to add a query value containing a space and an ampersand.
15. Explain why `encodeURIComponent()` should receive one component value instead of a complete URL.

## Coding challenges

### Challenge 1 - Encoded file links

Create a small reading list with links to three files whose names contain spaces. Encode the spaces in the path segments and keep the folder separators intact.

### Challenge 2 - Multi-parameter search

Build a search link with a phrase containing spaces and an ampersand, plus a second parameter for sorting. Encode the phrase correctly and write the query separator as `&amp;` in the HTML source.

### Challenge 3 - International search form

Create a GET search form for a library that accepts accented letters and other Unicode text. Include a useful label and explain how the browser submits the value.

### Challenge 4 - Construct a URL with JavaScript

Use `URL` and `URLSearchParams` to build a search URL containing a value with a space, an ampersand, and a non-ASCII character. Display the final URL on the page.

### Challenge 5 - Find and fix encoding mistakes

Create a page with three intentionally incorrect URL examples: an unencoded ampersand inside a value, a double-encoded space, and an entire URL encoded as one value. Rewrite each correctly and explain the fix.

## Quick review

- Percent-encoding writes a byte as `%` followed by two hexadecimal digits.
- Encode data within a URL component while keeping structural separators intact.
- UTF-8 text can use multiple percent-encoded bytes for one character.
- `%20` represents a space in general URL components. Form-style query data commonly serializes spaces as `+`.
- Encode a literal ampersand within a value as `%26`; use `&amp;` for a query separator in HTML source.
- HTML escaping and URL encoding solve different problems.
- Use forms or URL APIs to encode changing values instead of assembling query strings by hand.
- Percent-encoding is not encryption, validation, or a reason to expose secrets in query strings.

| [Previous: Describe Language and Text Direction in HTML](069-describe-language-and-text-direction-in-html.md) | [Next: Help HTML Pages Load Efficiently](071-help-html-pages-load-efficiently.md) |
| --- | ---: |

## References

- [encodeURIComponent](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent)
