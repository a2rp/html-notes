| [Previous: Write HTML That Reads Clearly](064-write-html-that-reads-clearly.md) | [Next: Add Useful Symbols to HTML Text](066-add-useful-symbols-to-html-text.md) |
| --- | ---: |

# 065 - Show Special Characters with HTML Entities

**Main idea:** HTML character references let you show characters that could be mistaken for markup, along with useful symbols and spaces. A reference can use a readable name or a numeric Unicode value.

**Prerequisites:** Chapters 001 to 064

## Why character references exist

HTML uses some characters as part of its syntax. For example, `<` begins a tag and `&` begins a character reference. If you want these characters to appear as normal text, write a character reference.

```html
<p>In HTML, write &lt;h1&gt; to show the opening tag for a heading.</p>
<p>Use &amp; to show an ampersand.</p>
```

The browser displays the characters represented by the references. It does not treat `&lt;h1&gt;` as an actual heading element because the less-than and greater-than characters are text in that context.

## Learn the basic shape

A named character reference begins with `&`, uses a name, and ends with a semicolon:

```html
&copy;
&euro;
&lt;
```

A numeric reference begins with `&#`, uses a decimal number, and ends with a semicolon:

```html
&#169;
&#8364;
&#60;
```

A hexadecimal reference begins with `&#x` or `&#X`, uses a hexadecimal number, and ends with a semicolon:

```html
&#xA9;
&#x20AC;
&#x3C;
```

All three styles can represent the same character. The name is usually easiest to recognize. Numeric forms are useful when you know a character's Unicode code point but do not know a named reference.

## Display markup characters as text

Use references when you want to show HTML syntax in a lesson, code sample, or explanation.

| Character to show | Named form | Decimal form | Hexadecimal form |
| --- | --- | --- | --- |
| Less than `<` | `&lt;` | `&#60;` | `&#x3C;` |
| Greater than `>` | `&gt;` | `&#62;` | `&#x3E;` |
| Ampersand `&` | `&amp;` | `&#38;` | `&#x26;` |
| Double quote `"` | `&quot;` | `&#34;` | `&#x22;` |
| Apostrophe `'` | `&apos;` | `&#39;` | `&#x27;` |

Example:

```html
<p>The expression 4 &lt; 9 is true.</p>
<p>Use &quot;double quotes&quot; around an attribute value.</p>
<p>Tom&apos;s notebook is on the desk.</p>
```

In ordinary text, `&lt;` and `&amp;` are the most important ones to recognize. Quotes inside quoted attribute values should be represented safely too:

```html
<p title="The sign says &quot;Open&quot;">Read the sign.</p>
```

## Write code examples that display as text

When teaching HTML, you often want the browser to show markup without interpreting it. Encode the angle brackets and any ampersands in the sample.

```html
<pre><code>&lt;article&gt;
    &lt;h2&gt;Morning observations&lt;/h2&gt;
    &lt;p&gt;The birds arrive before sunrise.&lt;/p&gt;
&lt;/article&gt;</code></pre>
```

The page displays the tags as code. Without the character references, the browser would treat the tags as elements and render the article instead of showing its source.

## Show common symbols

Named references can make familiar symbols easy to read in the source file.

| Display | Named reference | Example use |
| --- | --- | --- |
| `©` | `&copy;` | Copyright notice |
| `®` | `&reg;` | Registered mark |
| `™` | `&trade;` | Trademark mark |
| `€` | `&euro;` | Euro price |
| `£` | `&pound;` | Pound price |
| `¥` | `&yen;` | Yen price |
| `¢` | `&cent;` | Cent amount |
| `°` | `&deg;` | Temperature or angle |
| `×` | `&times;` | Multiplication sign |
| `÷` | `&divide;` | Division sign |
| `±` | `&plusmn;` | Plus or minus |
| `…` | `&hellip;` | Ellipsis |

```html
<p>Copyright &copy; 2026 North Window Press.</p>
<p>A cup of tea costs &pound;3.50.</p>
<p>The afternoon reached 24&deg;C.</p>
<p>Multiply 6 &times; 7 to get 42.</p>
```

Use a symbol only when it is clear to the reader. For instructions, write words when a symbol could be ambiguous.

## Use non-breaking spaces carefully

HTML normally collapses repeated spaces in text. Several spaces in the source usually appear as one space in the browser:

```html
<p>North     window     press</p>
```

The `&nbsp;` reference creates a non-breaking space. A browser will not use that space as a line-break opportunity.

```html
<p>Read chapter&nbsp;4 before the workshop.</p>
<p>The train leaves at 8&nbsp;PM.</p>
<p>The room is 12&nbsp;km from the station.</p>
```

This can keep a short pair together, such as a number and unit. Do not use many non-breaking spaces to indent text, make columns, or push content around. Use CSS for layout and spacing.

## Write accented letters and other languages

Modern HTML documents use Unicode. If the page has a UTF-8 character encoding, you can usually type accented letters and many other characters directly:

```html
<p>Café on the corner</p>
<p>Crème brûlée</p>
<p>नमस्ते, दुनिया!</p>
```

You can also write a character using a numeric reference. For example, `&#233;` represents `é`:

```html
<p>Caf&#233; on the corner</p>
```

An accented character can sometimes be made from a base letter and a combining mark. The acute accent has the Unicode value U+0301, which can be written as `&#x301;`:

```html
<p>a&#x301; la carte</p>
```

This combines `a` with an acute accent. The result can look slightly different from the single precomposed character `á`, depending on fonts and text processing. For ordinary writing, type the intended character directly in a UTF-8 file when practical.

## Keep ampersands clear in links

An ampersand in an HTML text node should be written as `&amp;`. This also applies to query separators inside an HTML attribute.

```html
<a href="search.html?place=harbor&amp;sort=recent">Recent harbor notes</a>
```

The browser interprets `&amp;` in the source as a regular `&` in the URL. It separates the two query parameters when it follows the link.

In a normal URL outside HTML source, the separator is written as `&`. In HTML markup, escape it as `&amp;` so the document source is unambiguous.

## Finish named references with a semicolon

Write the semicolon at the end of a character reference:

```html
<p>Use &copy; 2026 for this copyright line.</p>
<p>Show the tag &lt;main&gt; in the lesson.</p>
```

Some references can be recognized without a semicolon in limited contexts, but relying on that can make text confusing or change how the next characters are read. Include the semicolon consistently.

Named references are case-sensitive. For example, `&copy;` is the common copyright reference. Do not change letter case unless you know the exact name you intend to use.

## Choose named or numeric references

Both forms represent characters, but they are useful in different situations.

| Form | Example | When it helps |
| --- | --- | --- |
| Named | `&copy;` | The name is familiar and makes the source easy to read |
| Decimal | `&#169;` | You know the decimal Unicode code point |
| Hexadecimal | `&#xA9;` | You know the code point in hexadecimal notation |

Use the named form for common symbols when it improves readability. Use a numeric form for a character that has no convenient named form or when working from a Unicode value. Avoid using numeric references for every accented letter when direct UTF-8 text is easier to maintain.

## Character references are not a layout tool

Entities describe characters. They should not be used to create visual alignment or page layout.

Avoid this:

```html
<p>Item one&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Price: 5</p>
<p>Item two&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Price: 8</p>
```

Use a list or a table for structured information, then use CSS to control its spacing:

```html
<ul class="price-list">
    <li><span>Item one</span><span>5 credits</span></li>
    <li><span>Item two</span><span>8 credits</span></li>
</ul>
```

```css
.price-list {
    display: grid;
    gap: 0.5rem;
    max-width: 24rem;
    padding: 0;
    list-style: none;
}

.price-list li {
    display: flex;
    justify-content: space-between;
    gap: 1rem;
}
```

## Understand character references and safe text

Character references help the HTML parser display markup characters as text. They are not a general replacement for safe handling of untrusted data in every programming context.

For example, when JavaScript needs to put plain text into an element, use `textContent`:

```js
const message = document.querySelector("#message");
message.textContent = userProvidedText;
```

Do not build HTML by joining untrusted text into a string and assigning it to `innerHTML`. The browser would parse that string as markup. Learn the right safe method for the specific context where data is used.

## Quick reference table

| Character | Named form | Decimal form |
| --- | --- | --- |
| `&` | `&amp;` | `&#38;` |
| `<` | `&lt;` | `&#60;` |
| `>` | `&gt;` | `&#62;` |
| `"` | `&quot;` | `&#34;` |
| `'` | `&apos;` | `&#39;` |
| Non-breaking space | `&nbsp;` | `&#160;` |
| Copyright | `&copy;` | `&#169;` |
| Registered mark | `&reg;` | `&#174;` |
| Degree | `&deg;` | `&#176;` |
| Euro | `&euro;` | `&#8364;` |

## Exercises

1. What is a character reference, and why does HTML use one for some characters?
2. Write the named, decimal, and hexadecimal forms for the less-than character.
3. Change this paragraph so it displays the tag instead of creating an element: `<p>Use <strong> for importance.</p>`.
4. Write the named references for an ampersand, copyright sign, and degree sign.
5. Write decimal references for `<`, `>`, `&`, and `©`.
6. What is the difference between a named reference and a numeric reference?
7. Why should a character reference normally end with a semicolon?
8. Explain why entity names should not be changed to uppercase without checking the exact name.
9. Correct the ampersand in this link: `<a href="search.html?topic=html&sort=new">Search</a>`.
10. Use a non-breaking space to keep the number 12 beside the unit km.
11. Why should `&nbsp;` not be used to create columns?
12. Write "Café" once with a directly typed accented character and once with a numeric character reference.
13. Write an HTML code sample that displays `<h1>Hello</h1>` as text.
14. Explain why `textContent` is a better fit than `innerHTML` when showing user-provided plain text.
15. Decide whether the copyright mark in a footer should be typed directly or written as `&copy;`. Explain why both can display the same character in a UTF-8 page.
16. Find every ampersand in a sample HTML page and decide whether it starts an intentional character reference or should be encoded.

## Coding challenges

### Challenge 1 - HTML syntax card

Create a small page that teaches a beginner three HTML tags. Show each tag as text inside `<code>` and use the necessary references so the browser does not render the tags.

### Challenge 2 - Price and temperature board

Make a compact notice with prices in two currencies, a temperature, and one multiplication expression. Use named references where they make the HTML source clear.

### Challenge 3 - Accessible international menu

Create a menu with at least six foods that use accented letters or words from another language. Use a UTF-8 document and write meaningful text directly where possible. Add an appropriate language attribute to any passage that uses a different language.

### Challenge 4 - Query link review

Add a link with at least three query parameters. Write the ampersands correctly in the HTML source, then explain how the browser interprets the URL after the link is activated.

### Challenge 5 - Entity and layout cleanup

Review a page that uses repeated `&nbsp;` references for spacing. Replace the visual alignment with semantic structure and CSS, while keeping non-breaking spaces only where two short pieces of text should stay together.

## Quick review

- Character references let HTML display special characters as text.
- Named references look like `&copy;`; numeric references look like `&#169;` or `&#xA9;`.
- Use `&lt;`, `&gt;`, and `&amp;` to show markup characters safely in text.
- Include a semicolon and preserve the exact case of a named reference.
- Use `&nbsp;` sparingly to keep related text together, not to build layout.
- UTF-8 lets you type many characters directly without numeric references.
- Escape ampersands in HTML attribute values, including query strings.
- Use CSS for layout and safe DOM methods for untrusted text.

| [Previous: Write HTML That Reads Clearly](064-write-html-that-reads-clearly.md) | [Next: Add Useful Symbols to HTML Text](066-add-useful-symbols-to-html-text.md) |
| --- | ---: |

## References

- [HTML character references](https://developer.mozilla.org/en-US/docs/Glossary/Character_reference)
