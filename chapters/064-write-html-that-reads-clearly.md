| [Previous: Reveal Extra Content with Native Disclosures](063-reveal-extra-content-with-native-disclosures.md) | [Next: Show Special Characters with HTML Entities](065-show-special-characters-with-html-entities.md) |
| --- | ---: |

# 064 - Write HTML That Reads Clearly

**Main idea:** HTML can be written in many valid ways, but a consistent style makes documents easier to scan, edit, and debug. Start with a complete document, use lowercase names, quote attribute values, indent related elements, and keep each line focused.

**Prerequisites:** Chapters 001 to 063

## Begin with a complete document

Use a doctype and the main document elements at the start of a page. Browsers can often repair incomplete markup, but relying on automatic repair makes the document harder to understand and can lead to unexpected results.

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>My first page</title>
    </head>
    <body>
        <h1>Welcome</h1>
        <p>This is a complete HTML document.</p>
    </body>
</html>
```

`<!doctype html>` tells the browser to use modern HTML behavior. The `lang` attribute identifies the main language. The character encoding and viewport settings belong near the beginning of `<head>`. The `<title>` describes the page in the browser tab and other browser interfaces.

Write `<html>`, `<head>`, and `<body>` even though browsers can infer them when they are missing. The explicit structure is easier for people and tools to read.

## Use lowercase element and attribute names

HTML element and attribute names are not case-sensitive, but lowercase is a clear convention. Pick one style and keep it throughout the project.

```html
<section class="field-note">
    <h2>Rain after sunset</h2>
    <p>The stone path holds the last warmth of the day.</p>
</section>
```

Avoid mixing cases or using all capitals:

```html
<SECTION CLASS="field-note">
    <H2>Rain after sunset</H2>
</SECTION>
```

The first version is easier to scan and matches common HTML conventions.

## Close elements and nest them correctly

Close elements that have an opening and closing tag. Indent children so their relationship is visible.

```html
<article>
    <h2>Saturday market</h2>
    <p>Local growers arrive before the first buses.</p>
</article>
```

Incorrect nesting can make the browser guess where an element ends:

```html
<article>
    <h2>Saturday market
    <p>Local growers arrive before the first buses.
</article>
```

Some elements can be omitted in limited circumstances, but writing the closing tags makes the document's structure clear. Indentation is a visual aid. It does not repair an element that is missing a closing tag.

## Know which elements are void

Void elements cannot contain child content and do not use closing tags. Common examples include `<img>`, `<br>`, `<hr>`, `<meta>`, `<link>`, and `<input>`.

```html
<img src="market-stall.jpg" alt="A stall of apples and pears" width="720" height="480">
<hr>
<p>Bring a bag<br>and a reusable jar.</p>
```

In HTML, the slash at the end of a void element is optional. A consistent HTML style can simply omit it:

```html
<img src="market-stall.jpg" alt="A stall of apples and pears">
<meta charset="utf-8">
```

Do not write a closing tag such as `</img>`. Also do not use the slash as a substitute for closing a normal element like `<p>` or `<section>`.

## Quote attribute values

Put attribute values in quotes. Quotes make it easier to see exactly where a value begins and ends, and they are required when a value contains spaces.

```html
<a href="walking-routes.html" class="quiet-link">Browse walking routes</a>
```

Unquoted values can be valid when they contain no spaces, but become error-prone as soon as the value changes:

```html
<a href=walking-routes.html class=quiet-link>Browse walking routes</a>
```

The quoted form stays clear when you later change the class or path.

Write the equals sign without extra spaces as a readability convention:

```html
<img src="river-path.jpg" alt="A path following the river">
```

## Use boolean attributes clearly

Some attributes are true when present. These are called boolean attributes. For example, `required`, `disabled`, `checked`, and `open` do not need a value.

```html
<input type="email" name="email" required>
<button type="button" disabled>Unavailable</button>
<details open>
    <summary>Today's notice</summary>
    <p>The garden gate closes at sunset.</p>
</details>
```

Avoid writing a value such as `required="false"` to mean false. The attribute is still present, so it is still enabled. To turn it off, remove the attribute.

## Give images meaningful alternatives and dimensions

Every `<img>` needs an `alt` attribute. Describe the useful information conveyed by the image. If an image is only decoration and adds no information, use an empty value: `alt=""`.

```html
<img src="seed-library.jpg" alt="Small paper seed packets arranged in wooden drawers">

<img src="leaf-divider.svg" alt="" width="80" height="12">
```

When an image's intrinsic dimensions are known, include `width` and `height`. The browser can reserve the right amount of space while the image loads, reducing layout shifts. CSS can still make the image responsive:

```html
<img src="seed-library.jpg" alt="Seed packets arranged in wooden drawers" width="1200" height="800">
```

```css
img {
    max-width: 100%;
    height: auto;
}
```

The `alt` text and the dimensions solve different problems. Alternative text communicates meaning. Dimensions describe the image's shape so the page can plan its layout.

## Break long markup into readable lines

Put one logical piece of content on each line. Break up long elements when they become difficult to scan or edit.

```html
<a
    class="story-link"
    href="stories/river-garden.html"
    aria-label="Read the story about the river garden"
>
    The garden beside the river
</a>
```

Avoid packing many separate elements onto one line:

```html
<h2>River garden</h2><p>Plants grow beside the water.</p><a href="garden.html">Read more</a>
```

Short inline content can stay on one line when that is easier to read. The goal is a clear document, not a rule that every element needs its own exact number of lines.

## Indent to show relationships

Indent nested content consistently. Four spaces are used in the examples in these notes. Your project may choose another amount, but do not mix indentation styles within a file.

```html
<nav aria-label="Main navigation">
    <ul>
        <li><a href="index.html">Home</a></li>
        <li><a href="journal.html">Journal</a></li>
        <li><a href="about.html">About</a></li>
    </ul>
</nav>
```

The indentation makes it easy to see that the list belongs to the navigation and each link belongs to a list item. Blank lines can separate larger parts of a document, but avoid adding empty lines between every element.

## Keep a useful heading structure

Use heading elements to describe sections, not to choose text size. Start with a page heading and use the next level for its sections. Do not skip levels simply to get a smaller font.

```html
<h1>Notes from the estuary</h1>

<section>
    <h2>Walking the salt path</h2>
    <h3>Where the path begins</h3>
    <p>The public entrance is next to the old boat ramp.</p>
</section>
```

Use CSS to change how a heading looks. Keeping heading levels in order helps readers understand the outline and move through the page.

## Use a helpful document title and language

The title should tell a reader what this particular page contains. Avoid titles that are empty, vague, or identical across every page.

```html
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>Walking the Salt Path - Estuary Notes</title>
    </head>
    <body>
        <h1>Walking the salt path</h1>
    </body>
</html>
```

Use a language tag that matches the page's main language, such as `en` for English or `hi` for Hindi. If a short passage uses a different language, mark that passage with its own `lang` attribute:

```html
<p lang="hi">नमस्ते</p>
```

## Add comments only when they help

Comments can explain a non-obvious decision or mark a useful section. They are not shown as page text, but they remain in the HTML source.

```html
<!-- This menu stays short so it fits on a small screen. -->
<nav aria-label="Main navigation">
    <a href="index.html">Home</a>
    <a href="routes.html">Routes</a>
</nav>
```

Keep short comments on one line. For a longer note, make the reason clear and indent its text consistently:

```html
<!--
    The schedule is maintained by the garden team.
    Update these dates before publishing a new season.
-->
```

Do not write comments that only repeat the element name or obvious text. A comment should help someone make a decision or maintain the file.

## Link CSS and JavaScript with simple syntax

The browser already knows the type of a CSS file linked with `rel="stylesheet"` and a JavaScript file loaded with `<script>`. The `type` attribute is unnecessary for these common cases.

```html
<head>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <main>
        <h1>Estuary Notes</h1>
    </main>
    <script src="scripts.js" defer></script>
</body>
```

The `defer` attribute asks the browser to run the external script after the HTML has been parsed. Use a clear, lowercase file name and keep the file path consistent with your folders.

## Choose readable file names

Use lowercase file names and separate words consistently. Simple names are easier to type and are less likely to break when a project is hosted on a case-sensitive server.

```text
index.html
walking-routes.html
styles.css
images/river-path.jpg
```

Avoid creating several spellings for the same file, such as `RiverPath.jpg`, `river path.jpg`, and `river-path.jpg`. Match the spelling in your HTML exactly.

## Put the conventions together

Here is a small page that applies the conventions from this chapter:

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Estuary Notes - A field journal</title>
        <link rel="stylesheet" href="styles.css">
    </head>
    <body>
        <header>
            <h1>Estuary Notes</h1>
            <p>A field journal from the edge of the water.</p>
        </header>

        <main>
            <article>
                <h2>Watch the tide change</h2>
                <p>The mudflats reveal their small paths as the water moves out.</p>
                <img
                    src="images/mudflat-path.jpg"
                    alt="A narrow path across the mudflats at low tide"
                    width="1200"
                    height="800"
                >
            </article>
        </main>

        <footer>
            <p>Written by the Estuary Notes team.</p>
        </footer>
    </body>
</html>
```

Each section is indented according to its place in the document. The image path, alternative text, and dimensions are easy to find. The browser title, language, encoding, and viewport are all included.

## Common mistakes to avoid

- Leaving out the doctype and making the browser guess how to interpret the page.
- Omitting `<html>`, `<head>`, or `<body>` because the browser can infer them.
- Mixing uppercase and lowercase element or attribute names.
- Leaving regular elements unclosed or nesting them incorrectly.
- Adding closing tags to void elements such as `<img>` or `<meta>`.
- Leaving attribute values unquoted, especially after changing a value to include spaces.
- Writing `required="false"` and expecting a boolean attribute to be disabled.
- Giving meaningful images an empty or missing `alt` value.
- Using the file name as image alternative text instead of describing the image.
- Skipping heading levels just to change text size.
- Writing one very long line that is difficult to review.
- Adding comments that only restate the code beside them.
- Using inconsistent file name capitalization or spacing.

## Exercises

1. Write the first five lines of a complete HTML document, including the doctype and language.
2. Rewrite `<BODY><P CLASS=welcome>Hello</P></BODY>` using the conventions in this chapter.
3. Which of these elements are void: `<p>`, `<img>`, `<meta>`, `<section>`, and `<input>`?
4. Explain why `<img src="map.png" />` is allowed in HTML but the slash is not required.
5. Quote the attribute values in `<a href=routes.html class=route link>Routes</a>` and correct its class value.
6. Explain why `required="false"` still turns on the `required` attribute.
7. Write an image element with useful alternative text and known width and height values.
8. Write an image element for a decorative divider that should be ignored by a screen reader.
9. Re-indent a nested navigation list so its parent and child relationships are clear.
10. Choose a useful page title for an article about growing herbs on a balcony.
11. Explain why a page should declare its main language.
12. Add a `lang` attribute to a short Hindi phrase inside an English page.
13. Fix the nesting and missing closing tags in this snippet:

```html
<section>
    <h2>Night walk
    <p>Look for the lights reflected in windows.
    <ul><li>Take a torch</ul>
</section>
```

14. Rewrite this line with one logical element per line:

```html
<h1>Garden journal</h1><p>Notes from the shared plot.</p><a href="seasons.html">Seasons</a>
```

15. Which comments in a file are useful, and which comments can be removed because they repeat obvious code?

## Coding challenges

### Challenge 1 - Clean up a rough page

Start with an HTML page that mixes uppercase tags, unquoted attributes, missing closing tags, and inconsistent indentation. Rewrite it with a complete document structure and a consistent style.

### Challenge 2 - Create a reusable starter file

Create a blank starter document for future projects. Include the doctype, `lang`, character encoding, viewport, a descriptive placeholder title, a stylesheet link, and an empty main region.

### Challenge 3 - Build an image story

Create an article with a heading, two paragraphs, and two images. Give each image appropriate alternative text and intrinsic dimensions. Make the images responsive with CSS.

### Challenge 4 - Review file names and paths

Create a small folder tree with an HTML page, a stylesheet, a script, and an images folder. Use lowercase names with hyphens, then write the correct relative paths in the HTML.

### Challenge 5 - Write a consistent page

Build a one-page field guide using semantic elements. Apply lowercase names, quoted values, explicit closing tags, clear indentation, helpful comments, a meaningful title, and a declared language. Ask another learner to read the source and find each section.

## Quick review

- Start with `<!doctype html>` and include `<html>`, `<head>`, and `<body>`.
- Use lowercase element and attribute names as a consistent convention.
- Close regular elements and nest them in the right order.
- Void elements such as `<img>` and `<meta>` do not have closing tags.
- Quote attribute values and keep equals signs easy to scan.
- Boolean attributes are enabled by being present.
- Give images appropriate `alt` text and dimensions when known.
- Indent nested content consistently and split hard-to-read lines.
- Include a helpful title, language, character encoding, and viewport.
- Use comments and file names that help people maintain the project.

| [Previous: Reveal Extra Content with Native Disclosures](063-reveal-extra-content-with-native-disclosures.md) | [Next: Show Special Characters with HTML Entities](065-show-special-characters-with-html-entities.md) |
| --- | ---: |

## References

- [HTML best practices](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content)
