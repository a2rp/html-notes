| [Previous: Make Forms Faster and More Helpful](106-make-forms-faster-and-more-helpful.md) | [Next: All chapters](./) |
| --- | ---: |

# 107 - Write HTML with XML Rules

**Main idea:** HTML and XHTML can describe similar page content, but XHTML follows XML parsing rules that require strictly well-formed markup.

**Prerequisites:** Chapters 001 to 106

## HTML and XHTML describe page structure

HTML is the markup language used to structure most web pages. XHTML is HTML expressed using XML syntax. The key practical difference is how the browser parses the document.

When a page is served as `text/html`, the browser uses the HTML parser. It can recover from some markup mistakes. When a page is served as `application/xhtml+xml`, the browser uses an XML parser. The document must be well formed, or parsing can stop with an error.

This chapter introduces the syntax differences. Most new websites should use modern HTML served as `text/html`. XHTML syntax is useful to understand when reading older material or working with a system that specifically requires XML.

## Start with a complete document

A modern HTML document begins with the HTML doctype and includes the main document elements. The doctype tells browsers to use standards mode.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>Field Notes</title>
    </head>
    <body>
        <h1>Field Notes</h1>
        <p>A page starts with a clear document structure.</p>
    </body>
</html>
```

HTML permits some start or end tags to be omitted in specific contexts, but writing the complete structure makes a document easier to read and maintain.

## Keep elements properly nested

An element opened inside another element must be closed before its parent closes. This is called proper nesting.

```html
<p><strong>Pack a snack</strong> before the trail walk.</p>
```

The `<strong>` element starts and ends inside the paragraph. This order is not properly nested:

```html
<p><strong>Pack a snack</p></strong>
```

Browsers may repair some malformed HTML, but the repair can produce a structure different from what you intended. Correct nesting is required for XML-based XHTML.

## Close elements that have content

Elements with content need both a start tag and an end tag.

```html
<h2>Supplies</h2>
<p>Bring water and a light jacket.</p>
```

Do not rely on a browser to guess where an unclosed paragraph or heading should end. Explicit closing tags keep the structure clear.

## Understand void elements

HTML has void elements, which cannot contain child content and do not have closing tags. Examples include `<img>`, `<br>`, `<hr>`, `<input>`, `<meta>`, and `<link>`.

In HTML, write a void element like this:

```html
<img src="trail-map.png" alt="Map of the walking trail">
<br>
```

XML syntax requires an empty element to be self-closed. XHTML examples therefore often use a space followed by a slash:

```html
<img src="trail-map.png" alt="Map of the walking trail" />
<br />
```

In a page parsed as `text/html`, the slash is unnecessary. Also, a slash does not make an ordinary HTML element empty. For example, `<section />` is not a reliable way to close a section in HTML syntax. Use an explicit closing tag:

```html
<section>
    <p>Meet at the north entrance.</p>
</section>
```

## Use lowercase names and quoted values

HTML tag and attribute names are not case-sensitive, but lowercase is the normal convention. XHTML requires lowercase element and attribute names. Quoted attribute values are also required in XHTML and make HTML easier to scan.

```html
<a href="schedule.html" title="View the event schedule">Schedule</a>
```

Avoid mixed-case names and unquoted values:

```html
<!-- Avoid this style -->
<A HREF=schedule.html>Schedule</A>
```

Quote values that contain spaces, and use quotes consistently even where HTML might allow an unquoted value.

## Write boolean attributes clearly

In HTML, a boolean attribute is true when it is present. Its value does not need to repeat the attribute name.

```html
<input type="checkbox" name="newsletter" checked>
<button type="button" disabled>Unavailable</button>
```

XML syntax requires an explicit attribute value. XHTML commonly writes boolean attributes this way:

```html
<input type="checkbox" name="newsletter" checked="checked" />
<button type="button" disabled="disabled">Unavailable</button>
```

For ordinary HTML, prefer the concise HTML form. Do not add XML-style rules unless the document is actually being handled as XHTML.

## Compare HTML and XHTML syntax

This table shows common differences. The right column is XML-style syntax, not a requirement for a regular `text/html` page.

| Feature | HTML syntax | XHTML style |
| --- | --- | --- |
| Element name | `<p>Text</p>` | `<p>Text</p>` |
| Attribute value | `<input type="text">` | `<input type="text" />` |
| Empty element | `<br>` | `<br />` |
| Boolean attribute | `<input checked>` | `<input checked="checked" />` |
| Element nesting | Must follow HTML structure | Must be strictly well formed |

Both styles use lowercase names and quoted values in these examples. The important distinction is the parsing mode and the stricter XML well-formedness rules.

## Know what XHTML needs

An XHTML document is XML. It needs a root `<html>` element, properly nested and closed elements, quoted attribute values, and XML-compatible syntax. Its root element uses the XHTML namespace. A server or platform must also deliver it with the correct XML media type, commonly `application/xhtml+xml`, for the browser to parse it as XHTML.

Here is a small XHTML-shaped document for recognizing the syntax:

```html
<?xml version="1.0" encoding="UTF-8"?>
<html xmlns="http://www.w3.org/1999/xhtml" lang="en">
    <head>
        <title>Field Notes</title>
    </head>
    <body>
        <p>XML parsing expects well-formed markup.</p>
        <hr />
    </body>
</html>
```

The declaration and namespace alone do not make a normal HTML page an XHTML document. The actual response media type and XML-compatible document syntax matter too. Do not change a site's response type casually, because XML parsing errors can prevent the page from rendering.

## Avoid common misconceptions

- A `<!doctype html>` declaration is the modern HTML doctype. XHTML 1.0 and XHTML 1.1 used their own doctypes, but those legacy declarations are not needed for an ordinary modern HTML page.
- Adding a slash to every tag does not turn a `text/html` page into XHTML.
- HTML parsers and XML parsers handle malformed markup differently.
- XHTML is not a separate visual design system. It describes document syntax and parsing expectations.
- Valid-looking XHTML markup can still fail if it is served or configured incorrectly.
- XML well-formedness does not replace accessible structure, meaningful text, or good HTML semantics.

## Exercises

1. What does HTML stand for?
2. What does XHTML stand for?
3. What is the practical difference between parsing a page as `text/html` and `application/xhtml+xml`?
4. What does it mean for elements to be properly nested?
5. Fix the nesting in `<p><em>Good walk</p></em>`.
6. Why should a paragraph have an explicit closing tag in clear HTML?
7. What is a void element?
8. Name four HTML void elements.
9. How should an image element be written in ordinary HTML?
10. How is an empty image element commonly written in XHTML style?
11. Does `<section />` reliably close a section in HTML syntax?
12. Why are lowercase element and attribute names a good habit?
13. Why should attribute values be quoted?
14. What makes a boolean attribute true in HTML?
15. How can a boolean attribute be written in XML-style syntax?
16. Does adding `xmlns` to an HTML element alone make a page XHTML?
17. Which media type is commonly used to serve XHTML?
18. What can happen when an XML parser finds malformed markup?
19. Is XHTML a visual design system or a document syntax?
20. Which document style should a beginner normally use for a new website?

## Coding challenges

### Challenge 1 - Repair a nested article

Correct the element nesting in a short article containing a paragraph, emphasis, and a link. Keep every element's content inside its parent.

### Challenge 2 - Convert a snippet to clear HTML

Rewrite a snippet that uses uppercase tags, unquoted values, and omitted closing tags. Use lowercase names, quoted values, and explicit closing tags where needed.

### Challenge 3 - Identify void elements

Create a small page with an image, line break, input, and horizontal rule. Write them using normal HTML syntax and explain why none needs a separate closing tag.

### Challenge 4 - Compare boolean attributes

Write a checkbox and disabled button in regular HTML. Then show how their boolean attributes are expressed in XML-style syntax. Explain which version you would use in a `text/html` page.

### Challenge 5 - Inspect parsing requirements

Prepare one well-formed XML-style document and one intentionally malformed version. Describe the kinds of problems an XML parser could report, and explain why changing a site's media type requires care.

## Quick review

- HTML is normally parsed as `text/html`; XHTML is XML-based syntax commonly parsed as `application/xhtml+xml`.
- XHTML must be well formed, with correctly nested and closed elements.
- Lowercase names, quoted values, and clear structure are good habits in HTML too.
- HTML void elements do not have closing tags. XML syntax self-closes empty elements.
- An HTML slash does not close ordinary non-void elements.
- Use modern HTML for a typical new website unless a project specifically requires XHTML.

| [Previous: Make Forms Faster and More Helpful](106-make-forms-faster-and-more-helpful.md) | [Next: All chapters](./) |
| --- | ---: |

## References

- [XHTML](https://developer.mozilla.org/en-US/docs/Glossary/XHTML)
