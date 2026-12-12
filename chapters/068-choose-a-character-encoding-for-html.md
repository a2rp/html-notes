| [Previous: Add Emoji to HTML Pages](067-add-emoji-to-html-pages.md) | [Next: Describe Language and Text Direction in HTML](069-describe-language-and-text-direction-in-html.md) |
| --- | ---: |

# 068 - Choose a Character Encoding for HTML

**Main idea:** A character encoding tells a browser how to turn the bytes in an HTML file into readable characters. Declare UTF-8 in the document and save the file as UTF-8 so letters, punctuation, symbols, and emoji display as intended.

**Prerequisites:** Chapters 001 to 067

## What a character encoding does

An HTML file is stored as bytes. The browser needs an encoding rule to interpret those bytes as text. If the file is saved with one encoding but read as another, the browser can display strange characters in place of the intended text.

For example, a page might be meant to say:

```text
Café, déjà vu, and €5
```

If its bytes are decoded incorrectly, the page can show garbled text such as `CafÃ©`. The content did not change into different words. The browser interpreted the stored bytes using the wrong encoding.

## Character sets and encodings

A character set is a collection of characters. An encoding defines how characters are represented as bytes when text is stored or sent.

Unicode assigns a code point to characters from many writing systems, symbols, and emoji. UTF-8 is an encoding that represents Unicode text as bytes. It can represent a very broad range of characters while keeping ordinary English text compact.

```text
Character: A
Unicode code point: U+0041
UTF-8 bytes: 41

Character: é
Unicode code point: U+00E9
UTF-8 bytes: C3 A9
```

The code points and byte values above are different kinds of values. You do not normally need to calculate the bytes yourself. Set the file to UTF-8 and let your editor and browser handle the conversion.

## Declare UTF-8 in an HTML page

Put a character encoding declaration near the beginning of the `<head>` element:

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>Character Encoding Practice</title>
    </head>
    <body>
        <h1>Welcome</h1>
    </body>
</html>
```

The `charset` attribute tells the browser which encoding to use for the document. For modern HTML pages, use `utf-8`.

Place this declaration early in `<head>`, before text or markup that might be interpreted using an unknown encoding. Keep the complete declaration within the first 1,024 bytes of the HTML file, and use only one `meta charset` declaration per page. A clear document head usually starts with the doctype, the `<html>` element, then `<head>` and its metadata.

## Save the file using the same encoding

The declaration and the actual file encoding must agree. Adding `<meta charset="utf-8">` does not convert a file that was saved using a different encoding.

In your code editor, choose UTF-8 as the file encoding when creating or saving the document. Then keep the UTF-8 declaration in the HTML:

```html
<head>
    <meta charset="utf-8">
    <title>My Page</title>
</head>
```

When a page shows garbled text, check both places:

1. Confirm the file is saved as UTF-8 in the editor.
2. Confirm the page declares `<meta charset="utf-8">` near the start of `<head>`.
3. Reload the page after correcting the file and declaration.

Changing only the meta element can make a mismatch worse. The bytes on disk and the encoding used to read them must match.

## Write text from different languages

UTF-8 lets one page include text from many languages. The browser can display the characters when the document and its declaration both use UTF-8 and suitable fonts are available.

```html
<p>English: Good morning</p>
<p>French: Bonjour, déjà vu</p>
<p>Spanish: Buenos días, niño</p>
<p>Hindi: नमस्ते</p>
<p>Japanese: こんにちは</p>
<p>Greek: Καλημέρα</p>
<p>Arabic: مرحبًا</p>
```

Set the page language for the main content with the `lang` attribute. Use a language tag on a particular section when it differs from the surrounding page:

```html
<html lang="en">
    <body>
        <p>The sign says <span lang="fr">sortie</span>.</p>
    </body>
</html>
```

Character encoding and language are different settings. UTF-8 controls how text bytes are interpreted. `lang` describes the language of the content and helps browsers and assistive technology handle it appropriately.

## Include punctuation and symbols

You can type UTF-8 characters directly into HTML text:

```html
<p>Price: €12.50</p>
<p>Temperature: 18°C</p>
<p>Direction: north → east</p>
<p>Math: π is about 3.14159</p>
<p>Music starts at 8:00 ♪</p>
```

For characters that are awkward to type or that might be read as HTML syntax, use a character reference:

```html
<p>Copyright: &copy; 2026</p>
<p>Less than: &lt;</p>
<p>Euro sign: &#8364;</p>
<p>Smiling face: &#x1F642;</p>
```

Character references are a way to write a character in HTML source. They do not replace the need to save the document in the declared encoding.

## UTF-8 and older encodings

Older documents may use encodings such as ASCII, Windows-1252, or ISO-8859-1. These encodings cover smaller or different sets of characters. A file written with one of them can be misread if a browser assumes UTF-8, or the other way around.

For a new HTML document, use UTF-8 consistently:

```html
<meta charset="utf-8">
```

Do not copy an old encoding declaration into a new page without a specific reason. If you maintain an older site, identify how its files are actually saved before changing its encoding declaration. A declaration by itself does not rewrite or convert the stored file.

## Common encoding problems

### The page shows replacement diamonds or question marks

The selected encoding may not be able to decode the stored bytes, or the editor may have converted the file incorrectly. Check the file encoding and the declaration together.

### Accented letters look like several unrelated characters

This can happen when UTF-8 bytes are interpreted as a legacy encoding. For example, `é` may appear as `Ã©`. Reopen or convert the file using the correct encoding, save it as UTF-8, and declare UTF-8 in the page.

### An emoji appears as an empty box

The file encoding may be correct, but the current font or device may not include that emoji. Encoding makes the character available to the browser. It cannot guarantee that every device has a font that draws every character.

### The file looks correct in the editor but wrong in the browser

The editor might be displaying the file using its own detection rule. Verify the saved encoding and inspect the HTML declaration. If the page is served by a web server, its HTTP response should also be configured consistently with UTF-8.

## A complete multilingual example

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>World Greeting Board</title>
    </head>
    <body>
        <main>
            <h1>World Greeting Board 🌍</h1>
            <p lang="en">Hello, everyone!</p>
            <p lang="fr">Bonjour à toutes et à tous !</p>
            <p lang="es">¡Hola a todas y a todos!</p>
            <p lang="hi">सभी को नमस्ते!</p>
            <p lang="ja">みなさん、こんにちは！</p>
            <p>Next meetup: 18:30 · Bring a notebook ✍️</p>
        </main>
    </body>
</html>
```

Save this file as UTF-8. The `meta` element declares the encoding, and the `lang` attributes describe the language of each greeting. The punctuation, accented letters, Devanagari, Japanese text, and emoji are ordinary text in the document.

## Exercises

1. In your own words, explain why a browser needs to know a document's encoding.
2. Add `<meta charset="utf-8">` near the beginning of an HTML document's `<head>`.
3. Name the two places that must agree when a page uses UTF-8.
4. Write a paragraph containing `café`, `naïve`, `€`, and `°C` directly in HTML.
5. Add one greeting in a language that uses a writing system different from English.
6. Set `lang="en"` on the root `<html>` element.
7. Mark a French phrase inside an English page with `lang="fr"`.
8. Write the euro sign once directly and once with the numeric reference `&#8364;`.
9. Explain the difference between a Unicode code point and a UTF-8 byte sequence.
10. A page shows `Ã©` where you expected `é`. Describe what you would check.
11. Explain why adding a UTF-8 meta declaration does not convert an old file.
12. Describe one difference between character encoding and the `lang` attribute.
13. Add an emoji to a paragraph and explain why it might display differently on another device.
14. Find the character encoding setting in your editor and confirm that a practice file is saved as UTF-8.
15. Create a short page that mixes English, Hindi, and Japanese text, then view it in a browser.

## Coding challenges

### Challenge 1 - Multilingual welcome card

Create a complete HTML document with a UTF-8 declaration and a heading. Add at least four greetings written in different languages. Add a `lang` attribute to each greeting.

### Challenge 2 - Encoding troubleshooting note

Create a troubleshooting page that shows the intended text `Crème brûlée costs €6`. Add a short checklist that tells another beginner how to check the editor's file encoding and the HTML declaration.

### Challenge 3 - Symbols and references

Build a small information page that uses an accented word, a temperature, a currency sign, an arrow, and one emoji. Include one numeric character reference and explain in a visible paragraph which character it represents.

### Challenge 4 - Character encoding comparison

Write a page that explains the difference between a character, a Unicode code point, and UTF-8 bytes. Use `A` and `é` as examples. Keep the explanation in your own words and make clear that the displayed byte values are not the characters themselves.

### Challenge 5 - Review a page head

Create an HTML page with a correct doctype, a root language, a UTF-8 declaration near the start of `<head>`, a viewport declaration, and a useful title. Add a multilingual paragraph in the body and check that the file is saved as UTF-8.

## Quick review

- The browser decodes stored bytes into characters using an encoding.
- Unicode provides code points for characters; UTF-8 encodes Unicode text as bytes.
- New HTML pages should be saved as UTF-8 and declare `<meta charset="utf-8">` early in `<head>`.
- A meta declaration does not convert the file. The declaration and saved encoding need to match.
- UTF-8 supports text from many languages, punctuation, symbols, and emoji.
- The `lang` attribute describes content language. It does not select the file encoding.
- Fonts and devices can affect how a valid character is drawn.

| [Previous: Add Emoji to HTML Pages](067-add-emoji-to-html-pages.md) | [Next: Describe Language and Text Direction in HTML](069-describe-language-and-text-direction-in-html.md) |
| --- | ---: |

## References

- [HTML character encoding](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/meta)
