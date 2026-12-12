| [Previous: Add Useful Symbols to HTML Text](066-add-useful-symbols-to-html-text.md) | [Next: Choose a Character Encoding for HTML](068-choose-a-character-encoding-for-html.md) |
| --- | ---: |

# 067 - Add Emoji to HTML Pages

**Main idea:** Emoji are Unicode characters and sequences of characters. You can type them directly into a UTF-8 HTML document or write them with numeric character references. Their appearance varies by device and font, so use nearby text whenever an emoji communicates important information.

**Prerequisites:** Chapters 001 to 066

## What is an emoji?

Emoji may look like small pictures, but in a web page they are text characters. Browsers display them using fonts available on the reader's device. The same emoji can look different on different computers and phones.

```html
<p>Good morning ☀️</p>
<p>The garden is growing 🌱</p>
<p>See you soon 👋</p>
```

Emoji are part of Unicode. They can be copied, searched, selected, and styled like other text. They are not a replacement for image files when you need precise artwork or a design that looks exactly the same everywhere.

## Use a UTF-8 document

Save the HTML file using UTF-8 and declare the character encoding near the start of `<head>`:

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Garden Journal</title>
    </head>
    <body>
        <h1>Garden Journal 🌿</h1>
        <p>New leaves appeared this morning.</p>
    </body>
</html>
```

If a file uses the wrong character encoding, emoji and other non-ASCII characters may appear as replacement symbols or unreadable text. UTF-8 is the usual choice for modern HTML pages.

## Type emoji directly

If your keyboard or editor can enter an emoji, you can type it directly into text:

```html
<p>Today's plan: walk, sketch, and have tea ☕</p>
<p>Pack water 💧, a notebook 📓, and a light jacket 🧥.</p>
```

Direct Unicode is often the easiest form to read and edit. You do not have to convert every emoji into a number.

## Use numeric character references

If it is difficult to type an emoji, write its Unicode code point as a numeric character reference. A decimal reference starts with `&#` and ends with a semicolon. A hexadecimal reference starts with `&#x` and also ends with a semicolon.

```html
<p>Smile: &#128512;</p>
<p>Seedling: &#127793;</p>
<p>Globe: &#x1F30D;</p>
```

The browser displays these as 😀, 🌱, and 🌍. The direct character and its numeric reference represent the same character.

| Emoji | Decimal reference | Hexadecimal reference |
| --- | --- | --- |
| `😀` | `&#128512;` | `&#x1F600;` |
| `😊` | `&#128522;` | `&#x1F60A;` |
| `🌱` | `&#127793;` | `&#x1F331;` |
| `🌍` | `&#127757;` | `&#x1F30D;` |
| `☕` | `&#9749;` | `&#x2615;` |

## Browse emoji by topic

Emoji include many categories. These examples show a few ways to use them in ordinary page text.

```html
<p>People: 😀 😊 👋</p>
<p>Nature: 🌱 🌳 🌧️</p>
<p>Food: 🍎 🍞 ☕</p>
<p>Travel: 🚲 🚆 🗺️</p>
<p>Celebration: 🎈 🎂 ✨</p>
<p>Activities: ⚽ 🎨 🎵</p>
```

Choose emoji that fit the sentence. A long row of unrelated emoji can make content harder to read and may be announced as a long list by assistive technology.

## Understand emoji sequences

Some emoji on screen are made from more than one Unicode code point. A sequence may include a base symbol, a variation selector, a skin-tone modifier, a regional indicator, or a zero-width joiner.

### Emoji presentation selector

Some characters can appear as a plain text symbol or as a colorful emoji. The variation selector U+FE0F requests emoji presentation when it is supported by the character and font.

```html
<p>Sun symbol: &#x2600;</p>
<p>Sun emoji presentation: &#x2600;&#xFE0F;</p>
```

The exact appearance still depends on the device and its fonts.

### Skin-tone modifiers

Some hand and person emoji can be followed by a skin-tone modifier. The base emoji and modifier form a sequence:

```html
<p>Wave: 👋</p>
<p>Wave with a modifier: 👋🏽</p>
<p>Numeric sequence: &#x1F44B;&#x1F3FD;</p>
```

Use a modifier only when it is intentional and appropriate for the person or character being represented.

### Joined emoji

A zero-width joiner can connect several emoji into one displayed sequence. For example, a family sequence can be written as a person, a joiner, another person, another joiner, and a child:

```html
<p>Family: 👨‍👩‍👧</p>
<p>Numeric sequence: &#x1F468;&#x200D;&#x1F469;&#x200D;&#x1F467;</p>
```

On a device that supports the sequence, the browser may show it as one combined emoji. On another device, it might show separate people or fallback symbols. If exact representation matters, add a written explanation.

### Regional indicator flags

Many flag emoji are built from two regional indicator characters. A country flag is not a single indivisible character.

```html
<p>India: 🇮🇳</p>
<p>India as numeric references: &#x1F1EE;&#x1F1F3;</p>
```

Flag rendering can vary, and some platforms may not support every flag sequence. Add the country name when the flag's identity matters.

## Change emoji size with CSS

Emoji are text, so CSS font properties can make them larger or smaller:

```html
<p class="weather-line"><span aria-hidden="true">🌦️</span> Light showers expected</p>
```

```css
.weather-line span {
    font-size: 2rem;
    vertical-align: -0.15em;
}
```

An emoji generally follows the font family and font size of its surrounding text. You can also choose a system emoji font as a fallback, but the artwork may still differ from one device to another:

```css
.emoji-text {
    font-family: "Apple Color Emoji", "Segoe UI Emoji", "Noto Color Emoji", sans-serif;
    font-size: 1.5em;
}
```

Do not rely on an emoji font to force a single visual style across all platforms. Use an image or a carefully selected icon asset when a consistent brand illustration is required.

## Give emoji an accessible context

Assistive technologies may announce emoji by their names, and that announcement can vary. Do not make an emoji the only way to understand an instruction, status, or action.

Pair the emoji with words:

```html
<p><span aria-hidden="true">✅</span> Your booking is confirmed.</p>
<p><span aria-hidden="true">⚠️</span> The north trail is closed today.</p>
```

Here, the words carry the full meaning, so the emoji can be hidden from assistive technology with `aria-hidden="true"`.

If a button uses only an emoji visually, give the button a clear accessible name:

```html
<button type="button" aria-label="Add this place to favorites">
    <span aria-hidden="true">⭐</span>
</button>
```

Whenever possible, include a visible text label too:

```html
<button type="button">
    <span aria-hidden="true">⭐</span>
    Save place
</button>
```

Do not add a second spoken label that simply repeats the emoji name. Decide whether the emoji adds meaning or is only decoration, then mark it accordingly.

## Choose emoji with care

- Use emoji as a small addition to text, not as a replacement for clear wording.
- Check that an emoji does not change the meaning or tone of a message.
- Remember that color, detail, and shape vary by platform.
- Do not use emoji alone to identify a status, category, or button action.
- Use text alternatives when a flag, skin tone, joined sequence, or other emoji is important.
- Avoid using emoji as repeated spacing or page layout. Use CSS instead.
- If a design needs the exact same icon everywhere, use a consistent image or vector asset.

## Complete example: a weekend garden note

This page uses a few emoji to add warmth while keeping every important message clear in text.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Weekend Garden Note</title>
        <style>
            body {
                max-width: 42rem;
                margin: 0 auto;
                padding: 2rem 1rem;
                background: #f2f4ec;
                color: #24372e;
                font-family: Arial, sans-serif;
                line-height: 1.6;
            }

            main {
                padding: clamp(1.25rem, 5vw, 2.5rem);
                border: 1px solid #b9c9ae;
                border-radius: 1rem;
                background: #fffef9;
            }

            h1 {
                font-family: Georgia, "Times New Roman", serif;
                line-height: 1.1;
            }

            .weather {
                display: flex;
                align-items: center;
                gap: 0.75rem;
                padding: 0.8rem 1rem;
                border-radius: 0.7rem;
                background: #eaf2dc;
            }

            .weather-icon {
                font-size: 2rem;
            }

            .checklist {
                padding-left: 1.25rem;
            }

            .checklist li {
                margin-block: 0.5rem;
            }

            .save-button {
                padding: 0.7rem 1rem;
                border: 0;
                border-radius: 999px;
                background: #294b39;
                color: white;
                font: inherit;
                cursor: pointer;
            }

            .save-button:focus-visible {
                outline: 3px solid #dd6f4d;
                outline-offset: 3px;
            }
        </style>
    </head>
    <body>
        <main>
            <p>FIELD NOTE <span aria-hidden="true">/</span> SATURDAY</p>
            <h1>A few hours in the garden 🌿</h1>
            <p>Bring a notebook, check the new seedlings, and leave time for tea.</p>

            <p class="weather">
                <span class="weather-icon" aria-hidden="true">🌤️</span>
                Mild weather expected, with a little sun in the afternoon.
            </p>

            <h2>Bring along</h2>
            <ul class="checklist">
                <li>Water bottle</li>
                <li>Small pair of gloves</li>
                <li>Notebook for plant names</li>
            </ul>

            <button class="save-button" type="button">
                <span aria-hidden="true">⭐</span>
                Save this note
            </button>
        </main>
    </body>
</html>
```

The emoji are hidden from assistive technology because the nearby words explain the weather, garden, and button action. The page still makes sense if emoji look different or cannot be displayed.

## Exercises

1. Explain why an emoji is text even when it looks like a small picture.
2. Write a document head with UTF-8 character encoding.
3. Write the smile emoji as direct text, a decimal reference, and a hexadecimal reference.
4. Convert the seedling reference `&#127793;` into its hexadecimal form `&#x1F331;` and identify the displayed emoji.
5. Explain why an emoji can look different on two phones.
6. Write an example where an emoji is decorative and the adjacent text explains the message.
7. Give an emoji-only button an accessible name and explain why it needs one.
8. What does the variation selector U+FE0F request for some characters?
9. Explain why the waving hand with a skin-tone modifier is a sequence of more than one code point.
10. What does a zero-width joiner do in a joined emoji sequence?
11. Why should a country name accompany a flag when the identity is important?
12. Write CSS that increases the size of an emoji next to a weather description.
13. Choose whether an emoji should be hidden from assistive technology in a status line that already says "Payment complete". Explain your choice.
14. When should a designer use an image instead of an emoji?
15. Rewrite a message that uses only emoji so a reader can understand it without seeing the emoji.

## Coding challenges

### Challenge 1 - Emoji field journal

Create a journal entry with a heading, a short paragraph, and three emoji. Make sure every emoji adds to the tone without carrying essential information by itself.

### Challenge 2 - Numeric emoji card

Build a small reference card with at least five emoji. Show each one as a direct character and as a numeric reference. Include a plain-language label for each.

### Challenge 3 - Accessible status panel

Create success, warning, and information messages. Use an emoji in each message, but make the text understandable if all emoji are removed. Hide decorative emoji from assistive technology.

### Challenge 4 - Responsive celebration notice

Make a celebration notice with a few emoji and CSS that sizes them appropriately on a narrow screen. Keep text readable and avoid horizontal scrolling.

### Challenge 5 - Sequence exploration

Create a page that shows a skin-tone sequence, a flag, and a joined family sequence. Include a written label for each and test how they render in more than one browser or device if available.

## Quick review

- Emoji are Unicode characters or sequences, not image files.
- Save the document as UTF-8 and declare its character encoding.
- Type emoji directly or use decimal and hexadecimal character references.
- Some emoji combine several code points using selectors, modifiers, regional indicators, or joiners.
- Emoji appearance varies across fonts, devices, and operating systems.
- Pair important messages and actions with clear text.
- Hide an emoji from assistive technology only when nearby text already communicates its meaning.
- Use CSS to size text emoji and use image assets when consistent artwork is required.

| [Previous: Add Useful Symbols to HTML Text](066-add-useful-symbols-to-html-text.md) | [Next: Choose a Character Encoding for HTML](068-choose-a-character-encoding-for-html.md) |
| --- | ---: |

## References

- [Emoji and Unicode](https://developer.mozilla.org/en-US/docs/Glossary/Emoji)
