| [Previous: Give Words Meaning with HTML Text Formatting](011-give-words-meaning-with-html-text-formatting.md) | [Next: Leave Clear Notes in HTML with Comments](013-leave-clear-notes-in-html-with-comments.md) |
| --- | ---: |

# 012 - Use HTML Elements for Quotes, Credits, and Contact Details

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 011

**Core idea:** HTML has elements for quoted passages, short quotations, abbreviations, creative work titles, author contact details, and text direction. Choosing the element that matches the content makes a page easier to understand.

## What you will learn

- Choose between a long quotation and a short quotation.
- Use a citation URL as quote metadata and show a readable attribution.
- Mark abbreviations and acronyms with their expanded meaning.
- Use `address` for the contact details of a page or article author.
- Use `cite` for the title of a creative work.
- Understand when `bdo` changes the direction of text.
- Practice with exercises and a coding challenge.

## Give quoted words a clear role

A quote repeats words spoken or written by someone. HTML has two elements for different quote shapes:

- `blockquote` marks a longer quoted section that stands apart from the surrounding text.
- `q` marks a short quotation inside a sentence.

These elements describe quoted content. Their default visual appearance can vary between browsers and stylesheets.

## Mark a longer quotation with `blockquote`

Use `blockquote` when the quoted material forms its own section. Put the quoted paragraphs inside it.

~~~html
<p>In her garden journal, Mira wrote:</p>

<blockquote>
    <p>A quiet garden gives every visitor room to notice something new.</p>
</blockquote>
~~~

The introduction identifies that the following words are quoted. The quote itself is a separate block.

A longer passage can contain more than one paragraph:

~~~html
<blockquote>
    <p>The first seeds were planted beside the old stone wall.</p>
    <p>By summer, neighbors had added herbs, beans, and sunflowers.</p>
</blockquote>
~~~

Do not use `blockquote` just to indent ordinary text. Use it when the content is a quotation.

### Add a source URL with `cite`

The `cite` attribute can store the address of the source for a quotation. It belongs on `blockquote` or `q`. It is metadata and does not normally appear as a visible link.

~~~html
<blockquote cite="https://stories.example/garden-journal">
    <p>A quiet garden gives every visitor room to notice something new.</p>
</blockquote>
~~~

Readers still need a visible attribution when knowing who said the words matters. Add it as normal text near the quotation:

~~~html
<blockquote cite="https://stories.example/garden-journal">
    <p>A quiet garden gives every visitor room to notice something new.</p>
</blockquote>
<p>From <cite>Notes from the Courtyard</cite> by Mira Sen.</p>
~~~

The URL in the `cite` attribute does not replace the visible credit. The `.example` address above is fictional and is only used to show the attribute's shape.

## Mark a short quotation with `q`

Use `q` for a short quote that fits naturally inside a sentence. Browsers commonly add quotation marks around its contents.

~~~html
<p>The guide describes the reading room as <q>a bright place for slow afternoons</q>.</p>
~~~

Avoid typing another set of quotation marks around the words inside `q`, because the browser may already show them. The exact quotation mark style can depend on the language and browser.

Another short quote can be part of dialogue or a report:

~~~html
<p>Our host said, <q>Please leave muddy boots by the entrance.</q></p>
~~~

Use `q` for a short inline quote. Use `blockquote` when the quoted content is a standalone passage.

## Add visible attribution with `cite`

The `cite` element marks the title of a creative work, such as a book, poem, film, song, painting, or article. It is not a general tag for a person's name or every web address.

~~~html
<p>I borrowed the idea from <cite>The Pocket Garden</cite>, a book by Mira Sen.</p>
<p>The poster displays <cite>Morning Path</cite>, a painting by Ishan Rao.</p>
~~~

The author's name remains ordinary text. The work title is the part inside `cite`.

~~~html
<p>
    <cite>Small Places, Wild Gardens</cite> was written by Asha Dev.
</p>
~~~

You may use `cite` in an attribution below a `blockquote`:

~~~html
<blockquote>
    <p>Every path begins with the first careful step.</p>
</blockquote>
<p>From <cite>Walking the Greenway</cite> by Asha Dev.</p>
~~~

The quotation element marks the quoted words. The citation element marks the title of the named work.

## Explain an abbreviation with `abbr`

Use `abbr` around an abbreviation or acronym. Its `title` attribute can contain the expanded form.

~~~html
<p>
    <abbr title="Cascading Style Sheets">CSS</abbr> controls how a web page looks.
</p>
~~~

Here, the letters `CSS` are the visible abbreviation. The `title` value explains the full name. Some browsers may show that value as a tooltip when a pointer rests over the text.

For a helpful first mention, include the expanded words in the sentence too. Do not rely only on a hover tooltip, because it may not be available to every reader or device.

~~~html
<p>
    Cascading Style Sheets (<abbr title="Cascading Style Sheets">CSS</abbr>)
    controls the visual design of a web page.
</p>
~~~

More examples:

~~~html
<p><abbr title="HyperText Markup Language">HTML</abbr> describes page content.</p>
<p><abbr title="Estimated time of arrival">ETA</abbr>: 4:15 PM.</p>
<p>Ask <abbr title="Doctor">Dr.</abbr> Rao about the workshop schedule.</p>
~~~

Use an abbreviation only when it helps the reader. If a term appears just once and is unfamiliar, writing it in full may be clearer.

## Mark author contact details with `address`

Use `address` for contact information about the author or owner of the nearest page or article. It can contain a person's or organization's name, email address, phone number, website, or postal contact details.

~~~html
<address>
    Written by Mira Sen.<br>
    Email: <a href="mailto:mira@example.com">mira@example.com</a>
</address>
~~~

The `.example` email address is fictional. The `mailto:` link lets a visitor open an email program when one is configured.

Contact details can be grouped with paragraphs and links:

~~~html
<address>
    <p>Courtyard Notes</p>
    <p><a href="mailto:hello@example.com">hello@example.com</a></p>
    <p><a href="tel:+15550102020">+1 555 010 2020</a></p>
</address>
~~~

Inside an article, `address` can identify how to contact that article's author:

~~~html
<article>
    <h2>How We Started a Seed Shelf</h2>
    <p>Neighbors began sharing seeds from a small shelf near the gate.</p>

    <address>
        Article by Mira Sen:
        <a href="mailto:mira@example.com">mira@example.com</a>
    </address>
</article>
~~~

An address printed in a story is not automatically contact information for the page author. For example, use a paragraph for the location of a meeting place. Use `address` when the information is for contacting the page or article's author or owner.

## Set text direction with `bdo`

`bdo` means bidirectional override. It forces the text inside it to display in a chosen direction. Its `dir` attribute is required and accepts `ltr` or `rtl`.

~~~html
<p>Normal order: ABC 123</p>
<p>Forced right-to-left order: <bdo dir="rtl">ABC 123</bdo></p>
~~~

The second example deliberately overrides the normal direction. The result can look surprising because letters, numbers, and punctuation follow bidirectional text rules.

For text that should naturally follow a right-to-left language direction, set the direction on its containing element instead of reversing the text with `bdo`:

~~~html
<p dir="rtl" lang="ar">اكتب النص باللغة المناسبة هنا.</p>
~~~

Use `bdo` only when you truly need to override the direction of a particular piece of text. It is not a layout tool and should not be used to flip ordinary English words for decoration.

## Keep quotation parts clear

For a quote, keep the quoted words, source detail, and visible attribution understandable as separate pieces.

~~~html
<figure>
    <blockquote cite="https://stories.example/river-walk">
        <p>The river changes its sound after the rain.</p>
    </blockquote>
    <figcaption>
        From <cite>River Walk Journal</cite> by Neel Kapoor.
    </figcaption>
</figure>
~~~

This example uses `figure` and `figcaption` to group the quote with its caption. The source URL is stored as quote metadata. The caption gives readers a visible work title and author.

You do not need `figure` for every quotation. A `blockquote` with a nearby attribution is enough for many pages.

## A complete excerpt page

This small page combines quotations, a creative work title, abbreviations, author contact details, and text direction.

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Courtyard Reading Notes</title>
    </head>
    <body>
        <main>
            <article>
                <h1>Courtyard Reading Notes</h1>

                <p>
                    In <cite>Small Places, Wild Gardens</cite>, Asha Dev
                    writes about finding room for nature in a busy neighborhood.
                </p>

                <blockquote cite="https://books.example/small-places">
                    <p>A window box can make a home feel connected to the seasons.</p>
                </blockquote>

                <p>
                    One reader called the book <q>a gentle invitation to begin</q>.
                </p>

                <p>
                    The guide uses <abbr title="Native Plant Society">NPS</abbr>
                    as an abbreviation for its community group.
                </p>

                <address>
                    Note by Mira Sen.<br>
                    <a href="mailto:mira@example.com">mira@example.com</a>
                </address>
            </article>
        </main>
    </body>
</html>
~~~

The page uses original sample names and wording. The example domains and contact details are placeholders, not real recommendations or contact addresses.

## Practice exercises

Try each task before checking your page in a browser.

### Exercise 1 - Pick the quotation element

Choose `blockquote` or `q` for each situation.

1. A long passage from a fictional travel diary stands in its own section.
2. A speaker's three-word phrase appears inside a sentence.
3. A full paragraph from a fictional interview is shown below its introduction.
4. A short line from a visitor appears in a review sentence.

### Exercise 2 - Mark the quote and attribution

Write HTML for a two-sentence introduction followed by a standalone quote from the fictional book *Lanterns at Dawn*, written by Rohan Vale. Give the quote the source URL `https://library.example/lanterns` in its `cite` attribute and show a visible attribution below it.

### Exercise 3 - Use `q` in a sentence

Write one sentence that includes this short quote: "The gate opens at sunrise." Do not add duplicate quotation marks if the browser already adds them for `q`.

### Exercise 4 - Add a useful abbreviation

Write a sentence that introduces the full term "Accessible Rich Internet Applications" and then gives the abbreviation "ARIA". Mark the abbreviation and include its expanded name in the `title` attribute.

### Exercise 5 - Choose what belongs in `cite`

For each example, identify the part that should be wrapped in `cite`:

1. *A Field Guide to Quiet Rivers* by Sana Noor.
2. The mural *First Light* was painted by Dev Shah.
3. The poem *Under the Neem Tree* was written by Tara Iyer.

### Exercise 6 - Use `address` correctly

An article was written by Noor Ali. The author can be reached at `noor@example.com`. Mark the author's contact details with `address` and make the email a `mailto:` link.

Then write a separate paragraph for the article's event location: "Meadow Hall, 18 Lake Road." Decide whether the venue paragraph should be inside `address` and explain your choice.

### Exercise 7 - Inspect direction

1. Write a short Latin-letter sample inside `bdo` with `dir="rtl"`.
2. Write a paragraph with `dir="rtl"` and a suitable `lang` value for right-to-left text.
3. Explain why `bdo` is not the right tool for aligning a page layout.

### Exercise 8 - Repair the markup

Fix the elements so each one matches the content and the page has a visible attribution:

~~~html
<p><blockquote>The hill path is quiet in the morning.</blockquote></p>
<p><cite>Ravi Sen</cite> wrote <q>Walk slowly and listen.</q></p>
<p><abbr>JS</abbr> helps add behavior to a page.</p>
~~~

## Coding challenge - Publish a short interview excerpt

Create an original HTML page for a fictional interview with a local maker. Include:

- A document title, one `h1`, and two section headings.
- One standalone quotation in `blockquote` with a short paragraph inside.
- A visible attribution that includes the title of a fictional interview or publication inside `cite` and the maker's name as ordinary text.
- One short inline quotation using `q`.
- One abbreviation introduced with its full words and marked with `abbr` plus a helpful `title` value.
- An `address` section for the interview writer's contact details, using a fictional `.example` email address.
- A paragraph describing the maker's studio location, separate from the author's contact details.
- One brief `bdo` example that demonstrates an intentional direction override.

Use your own names and sentences. Check that each element describes the content it wraps, then read the page once without relying on italics, indentation, quotation marks, or tooltips to understand the structure.

## Quick self-check

1. When should a long quotation use `blockquote`?
2. When should a short inline quotation use `q`?
3. What does the `cite` attribute on a quotation store?
4. Does the `cite` attribute automatically display a visible attribution?
5. What kind of title should be marked with the `cite` element?
6. Why should an abbreviation's meaning also be clear in the sentence?
7. Whose contact information belongs in `address`?
8. What does `bdo` override?
9. Which `dir` values can be used with `bdo`?

## Summary

- Use `blockquote` for a standalone quoted section and `q` for a short inline quote.
- A quotation's `cite` attribute can hold a source URL as metadata.
- Add visible attribution as readable text when readers need to know who or what the quote comes from.
- Use the `cite` element for a creative work's title, not for an author's name.
- Use `abbr` with a helpful `title`, and make the expanded meaning available in the sentence too.
- Use `address` for contact details of the page or article author or owner.
- Use `bdo` only when you intentionally need to override a piece of text's direction.
- Prefer the natural text direction for right-to-left writing instead of reversing it.
- Choose each element for the role of its content, not just for its default appearance.

| [Previous: Give Words Meaning with HTML Text Formatting](011-give-words-meaning-with-html-text-formatting.md) | [Next: Leave Clear Notes in HTML with Comments](013-leave-clear-notes-in-html-with-comments.md) |
| --- | ---: |

## References

- [Block quotation element](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/blockquote)
