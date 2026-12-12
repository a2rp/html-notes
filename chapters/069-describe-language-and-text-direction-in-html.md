| [Previous: Choose a Character Encoding for HTML](068-choose-a-character-encoding-for-html.md) | [Next: Encode Data Safely in URLs](070-encode-data-safely-in-urls.md) |
| --- | ---: |

# 069 - Describe Language and Text Direction in HTML

**Main idea:** Use the `lang` attribute to identify the language of a page or a section of text. Use the `dir` attribute to describe whether text runs left to right or right to left. These attributes help browsers, assistive technology, and other tools interpret multilingual content.

**Prerequisites:** Chapters 001 to 068

## Language and direction are different

Language tells readers and software which language a piece of text uses. Direction tells the browser how text flows across a line. English is usually left to right. Arabic is usually right to left. A page can contain more than one language and more than one direction.

HTML has separate attributes for these ideas:

```html
<p lang="ar" dir="rtl">أهلاً وسهلاً بكم في صفحتنا.</p>
```

Here, `lang="ar"` identifies Arabic, and `dir="rtl"` sets right-to-left text direction. The `lang` attribute does not automatically set text direction, and `dir` does not identify a language.

## Set the main page language

Add a `lang` attribute to the root `<html>` element. Its value should be a language tag that matches the page's primary content:

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>Neighborhood Garden</title>
    </head>
    <body>
        <h1>Welcome to the neighborhood garden</h1>
        <p>Find planting notes, event dates, and garden updates.</p>
    </body>
</html>
```

The `lang` value describes the content. It does not translate the words or change which words appear on the page.

## Choose a language tag

Language tags commonly start with a short language subtag. A second subtag can describe a regional variety or another language distinction when needed.

```html
<html lang="en">
<html lang="en-GB">
<html lang="en-US">
<html lang="fr-CA">
<html lang="pt-BR">
<html lang="zh-Hant">
```

For example, `en` identifies English in general, while `en-GB` identifies British English and `en-US` identifies American English. `fr-CA` identifies Canadian French. Use a valid language tag for the actual text, and use a regional subtag only when it adds useful detail.

Language tags are commonly written with a lowercase language subtag and uppercase region subtag, such as `en-GB`. Tag matching is case-insensitive, but this casing makes tags easier to read.

## Mark language changes within a page

The language of an element applies to its contents and is inherited by its descendants. If a phrase or section changes language, mark the element that contains that text:

```html
<html lang="en">
    <body>
        <p>In French, good morning is <span lang="fr">bonjour</span>.</p>
        <p lang="es">La biblioteca abre a las nueve.</p>
        <blockquote lang="ja">
            <p>今日はよく晴れています。</p>
        </blockquote>
    </body>
</html>
```

Use the smallest meaningful element that contains the language change. You do not need to repeat the `lang` value on every nested element if it remains the same.

The language applies to text in attributes too. For example, if an `alt` description is written in a different language from the surrounding page, put the appropriate `lang` value on the element containing that text.

## Why language information helps

Declaring language gives software useful context. It can help:

- Screen readers choose pronunciation rules and voices.
- Browsers and other tools apply language-aware text behavior.
- Search and translation tools identify the language of content.
- Readers understand which language a phrase or quotation uses.

Correct language metadata does not guarantee that every tool will behave the same way. It gives the tool information it would otherwise have to guess.

## Set text direction with `dir`

The `dir` global attribute describes the base direction of text. Its common values are:

| Value | Meaning | Example use |
| --- | --- | --- |
| `ltr` | Left to right | English, Spanish, or Japanese written horizontally |
| `rtl` | Right to left | Arabic, Hebrew, or Persian text |
| `auto` | Determine direction from the content | User-entered text when its direction is not known in advance |

Use the attribute on the element whose content needs that direction:

```html
<p lang="en" dir="ltr">The reading group meets on Thursday.</p>
<p lang="ar" dir="rtl">سيبدأ الاجتماع في الساعة السادسة.</p>
<p lang="he" dir="rtl">הספרייה נפתחת בשעה תשע.</p>
```

Most pages use left-to-right direction by default. Add `dir="ltr"` when the direction should be explicit, such as on a full English page embedded in a right-to-left interface.

## Set the direction for a whole page

For a page whose primary language is written right to left, declare both the language and direction on `<html>`:

```html
<!doctype html>
<html lang="ar" dir="rtl">
    <head>
        <meta charset="utf-8">
        <title>ملاحظات الحديقة</title>
    </head>
    <body>
        <main>
            <h1>ملاحظات الحديقة</h1>
            <p>تبدأ الجولة عند الساعة الخامسة.</p>
        </main>
    </body>
</html>
```

Direction is inherited by child elements unless a more specific element sets a different direction. A page can therefore have an overall direction and a few sections with another direction.

## Use `dir="auto"` when the direction is unknown

When text comes from a user and its direction is not known in advance, `dir="auto"` lets the browser determine a direction from the text:

```html
<label for="visitor-note">Visitor note</label>
<textarea id="visitor-note" name="visitor-note" dir="auto"></textarea>

<p dir="auto">The visitor wrote: مرحباً بكم في الحديقة</p>
```

The browser uses the first strong directional character to choose a base direction. This is a useful fallback for genuinely unknown text, but it is not a translation or a perfect language detector. If you know the text's direction, set `ltr` or `rtl` directly.

## Keep unknown-direction text isolated with `<bdi>`

Mixed-direction text can cause nearby punctuation or numbers to appear in an unexpected order. Use `<bdi>` to isolate a short piece of text whose direction is unknown, such as a username:

```html
<ul>
    <li>User <bdi>samira</bdi> has 4 new posts.</li>
    <li>User <bdi>ليلى</bdi> has 7 new posts.</li>
    <li>User <bdi>renée42</bdi> has 2 new posts.</li>
</ul>
```

The browser determines the isolated text's direction without letting it disrupt the surrounding sentence. `<bdi>` is helpful for names, search terms, product names, or other content that can be entered in different scripts.

For text where you already know the language and direction, use `lang` and `dir` on an ordinary element:

```html
<p>Arabic greeting: <span lang="ar" dir="rtl">أهلاً</span></p>
```

## Link to another language version

If a website has separate translated pages, `hreflang` can describe the language of a linked page:

```html
<nav aria-label="Available languages">
    <a href="/en/" hreflang="en">English</a>
    <a href="/fr/" hreflang="fr">Français</a>
    <a href="/ar/" hreflang="ar" lang="ar" dir="rtl">العربية</a>
</nav>
```

The `hreflang` value describes the destination page. It does not translate the current page, and it does not replace `lang` on the current document. The link text should also make sense to the people using that language option.

For an alternate version in the document head, a site can use a link element:

```html
<head>
    <link rel="alternate" hreflang="en" href="/en/">
    <link rel="alternate" hreflang="fr" href="/fr/">
</head>
```

Only add language links that point to real pages. A language label without a matching translation can confuse visitors.

## Do not use direction to fake layout

Use `dir` to describe the actual direction of text. Do not use it as a shortcut for placing unrelated buttons or columns on one side of the screen. Use CSS layout properties for visual arrangement.

```html
<p lang="ar" dir="rtl">هذا نص عربي يقرأ من اليمين إلى اليسار.</p>
```

```css
.toolbar {
    display: flex;
    justify-content: space-between;
}
```

The markup describes the text. CSS controls the toolbar layout.

## Complete example: a multilingual event page

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Garden Open Day</title>
    </head>
    <body>
        <header>
            <h1>Garden Open Day</h1>
            <nav aria-label="Available languages">
                <a href="/en/" hreflang="en">English</a>
                <a href="/es/" hreflang="es">Español</a>
                <a href="/ar/" hreflang="ar" lang="ar" dir="rtl">العربية</a>
            </nav>
        </header>

        <main>
            <p>Saturday, 14 June, from 10:00 to 16:00.</p>
            <p lang="es">La entrada es gratuita para todas las edades.</p>
            <p lang="ar" dir="rtl">الدخول مجاني لجميع الأعمار.</p>
            <p>Questions from visitors:</p>
            <ul>
                <li><bdi>Diego</bdi>: Can I bring a picnic?</li>
                <li><bdi>نور</bdi>: هل توجد جولة صباحية؟</li>
            </ul>
        </main>
    </body>
</html>
```

The English page language is declared on `<html>`. Spanish and Arabic passages identify their own language, while the Arabic passage also declares its right-to-left direction. The visitor names are isolated because their scripts may have different directions from the surrounding sentences.

## Exercises

1. Add `lang="en"` to the root `<html>` element of a page.
2. Explain what the `lang` attribute tells a browser and what it does not do.
3. Mark a French phrase inside an English paragraph with `lang="fr"`.
4. Add a Spanish paragraph and identify its language on the paragraph element.
5. Give a page the language tag `en-GB` and explain what the regional subtag communicates.
6. Add an Arabic sentence with both `lang="ar"` and `dir="rtl"`.
7. Explain why `lang="ar"` alone does not set text direction.
8. Add a Hebrew section to a left-to-right page and set its direction correctly.
9. Use `dir="auto"` on a text area where visitors can enter a note in any writing system.
10. Explain why `dir="auto"` is useful for unknown text but is not a language detector.
11. Add `<bdi>` around a username in a sentence that also contains punctuation and a number.
12. Add a link to a French page and use `hreflang="fr"` to describe its destination.
13. Explain the difference between `lang`, `dir`, and `hreflang`.
14. Inspect a multilingual page and find one place where the language changes inside the page.
15. Create a short page with English as its main language, plus one French phrase and one Arabic sentence.

## Coding challenges

### Challenge 1 - Language-aware welcome page

Create a complete HTML page for a community center. Set the main page language and add three greetings in different languages. Mark each greeting with the correct `lang` value.

### Challenge 2 - Right-to-left announcement

Create a short Arabic or Hebrew announcement. Mark its language and direction. Add an English title and make sure its direction remains easy to read.

### Challenge 3 - Visitor message board

Build a list of visitor comments with usernames. Use `<bdi>` around each username so names in different scripts do not disrupt punctuation or numbers in the surrounding text.

### Challenge 4 - Language switcher

Create a navigation area with links to existing English, Spanish, and French pages. Add `hreflang` to describe each destination. Make the visible link text understandable to someone selecting that language.

### Challenge 5 - Multilingual event announcement

Create a full event page with one main document language, at least two sections in other languages, a right-to-left passage, and one unknown-direction visitor comment. Use `lang`, `dir`, `dir="auto"`, and `<bdi>` only where each is appropriate.

## Quick review

- Set `lang` on the root `<html>` element to identify the page's main language.
- Add `lang` to an element when its text changes language.
- A language tag describes content. It does not translate text or set direction.
- Use `dir="rtl"` for known right-to-left content and `dir="ltr"` for known left-to-right content.
- Use `dir="auto"` when text direction is genuinely unknown.
- Use `<bdi>` to isolate short text with an unknown direction inside surrounding text.
- Use `hreflang` to describe the language of a linked page, not the current page.
- Use CSS for visual layout and `dir` for text direction.

| [Previous: Choose a Character Encoding for HTML](068-choose-a-character-encoding-for-html.md) | [Next: Encode Data Safely in URLs](070-encode-data-safely-in-urls.md) |
| --- | ---: |

## References

- [lang global attribute](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/lang)
