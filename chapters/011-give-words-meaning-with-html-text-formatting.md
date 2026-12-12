| [Previous: Build a Cafe Homepage for Nila Courtyard](010-build-nila-courtyard-homepage.md) | [Next: Use HTML Elements for Quotes, Credits, and Contact Details](012-mark-quotes-credits-and-contact-details.md) |
| --- | ---: |

# 011 - Give Words Meaning with HTML Text Formatting

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 010

**Core idea:** HTML text-formatting elements can communicate importance, emphasis, edits, highlights, and special notation. Choose an element for what the words mean, not only for how the browser draws them.

## What you will learn

- Tell the difference between bold text and important text.
- Tell the difference between italic text and emphasized text.
- Highlight relevant words with `mark` and add side notes with `small`.
- Show removed and newly inserted text with `del` and `ins`.
- Write subscripts and superscripts with `sub` and `sup`.
- Combine formatting elements while keeping the HTML correctly nested.
- Practice with exercises and a coding challenge.

## Formatting can communicate meaning

Browsers give some text-formatting elements a visible style by default. Bold, italic, underline, and strike-through are only appearances. Some elements also tell people and assistive technology how the text relates to the rest of the content.

For example, these two pieces may both look bold, but they communicate different things:

~~~html
<p>Today's <b>featured</b> soup is roasted pumpkin.</p>
<p><strong>Contains peanuts.</strong> Please tell us about any allergy.</p>
~~~

`b` draws attention to a word without saying it is more important. `strong` marks content as important. Pick the element that matches the message. CSS can control the visual appearance later.

## Make text bold with `b`

Use `b` for a word or phrase that should stand out without adding importance or urgency.

~~~html
<p>The workshop begins in the <b>north studio</b>.</p>
<p>Today's word is <b>photosynthesis</b>.</p>
~~~

The location and vocabulary word receive attention, but the examples do not claim that either phrase is a warning or more important than the sentence around it.

Do not choose `b` just because you want to make an important instruction bold. Use `strong` when the meaning is that the content matters.

## Mark important text with `strong`

Use `strong` for content that has strong importance in its context. Browsers commonly show it in bold, but the meaning is more important than that default style.

~~~html
<p><strong>Entry closes at 6:00 PM.</strong></p>
<p>Keep the receipt until your <strong>return is confirmed</strong>.</p>
~~~

You can place `strong` around a short phrase or a complete sentence. Avoid wrapping an entire section in `strong` when only a small part deserves emphasis.

You can also nest it when a phrase is especially important inside an already important message:

~~~html
<p>
    <strong>Before leaving, <strong>turn off the kiln</strong> and close the studio door.</strong>
</p>
~~~

In ordinary writing, a single `strong` is usually enough. Use nested emphasis only when the extra level is meaningful and helpful.

## Use `i` for an alternate voice or term

Use `i` for text that is set apart from the surrounding prose, such as a technical term, a phrase from another language, a thought, or a title. It is commonly displayed in italics. It does not automatically mean that the words are emphasized.

~~~html
<p>The word <i>fjord</i> describes a long, narrow sea inlet.</p>
<p>The note began with <i>bon appétit</i>.</p>
<p>She thought, <i>I should save a seat for Mira.</i></p>
~~~

The words in `i` have a different voice or context. They are not necessarily more important than nearby words.

## Emphasize a word with `em`

Use `em` when the sentence gives a word or phrase extra stress. Browsers commonly display it in italics. Assistive technology can also convey that emphasis.

~~~html
<p>Please bring <em>your own</em> water bottle.</p>
<p>I said the blue folder, <em>not the green one</em>.</p>
~~~

Moving `em` to a different word can change what the sentence stresses. Compare:

~~~html
<p><em>Leah</em> found the missing key.</p>
<p>Leah found the <em>missing</em> key.</p>
<p>Leah found the missing <em>key</em>.</p>
~~~

Use `em` for spoken-style emphasis in the sentence. Use `i` when the text belongs to another voice or category but is not being stressed.

## Compare the pairs

The pairs below can look similar in a browser. Their purposes differ:

| Element | Main purpose | Example |
| --- | --- | --- |
| `b` | Draw attention without adding importance | A `b` word in a vocabulary list |
| `strong` | Mark important content | A safety instruction |
| `i` | Set apart a term, voice, or phrase | A word from another language |
| `em` | Add stress to part of a sentence | Emphasize which item to bring |

Do not select a tag only by checking whether it appears bold or italic. Read the sentence and decide what the text is meant to communicate.

## Highlight relevant text with `mark`

Use `mark` to identify text that is relevant to the user's current activity or to a highlighted result. It is commonly shown with a colored background.

~~~html
<p>Search results for <mark>native plants</mark> are shown below.</p>
<p>Bring <mark>two clean jars</mark> to the seed exchange.</p>
~~~

The highlight helps readers locate the matching words. It does not replace a heading, an important warning, or emphasis in a sentence.

## Add small print with `small`

Use `small` for side comments, fine print, or other text that is less prominent than the main content. It commonly appears smaller, but it should still be readable.

~~~html
<p>Open daily from 9:00 AM to 5:00 PM.</p>
<p><small>Hours may change on public holidays.</small></p>
~~~

Another use is a short copyright note:

~~~html
<footer>
    <small>© 2026 Meadow Street Library</small>
</footer>
~~~

Do not use `small` to shrink a large block of important content. A note that changes what a person should do may need to be just as easy to read as the main text.

## Show removed and added text with `del` and `ins`

Use `del` to mark text that has been removed from a document. Use `ins` to mark text that has been added. Browsers commonly show deleted text with a line through it and inserted text with an underline.

~~~html
<p>
    The meeting begins at <del>3:00 PM</del> <ins>3:30 PM</ins> on Friday.
</p>
~~~

The change is understandable even if a browser changes those default styles. The elements describe an edit, rather than acting as general-purpose ways to cross out or underline arbitrary text.

Here is another example in a revised announcement:

~~~html
<p>
    We will meet in the <del>main hall</del> <ins>garden room</ins> this week.
</p>
~~~

## Write subscript text with `sub`

Use `sub` for text that belongs below the normal text line, such as the number in a chemical formula.

~~~html
<p>One water molecule is written as H<sub>2</sub>O.</p>
<p>Carbon dioxide is written as CO<sub>2</sub>.</p>
~~~

Only the lowered part belongs inside `sub`. In `H<sub>2</sub>O`, the `H` and `O` remain on the normal line.

## Write superscript text with `sup`

Use `sup` for text that belongs above the normal text line, such as a raised exponent or a footnote marker.

~~~html
<p>Three squared is written as 3<sup>2</sup>.</p>
<p>The trail is 4<sup>th</sup> on the route list.</p>
<p>Read the safety note<sup>1</sup> before starting.</p>
~~~

In a complete page, a footnote marker should connect clearly to its note. Here is a small example:

~~~html
<p>Bring a refillable bottle<sup>1</sup>.</p>
<p><small><sup>1</sup> A water station is available beside the entrance.</small></p>
~~~

Use `sub` and `sup` when the position of the text is part of its notation. Do not use them to make ordinary text look smaller or larger.

## Combine elements with correct nesting

Formatting elements can be combined when each one has a purpose. Keep the opening and closing tags in the correct order.

~~~html
<p>
    <strong>Check the label:</strong>
    this jar contains <mark>sesame</mark>.
</p>
~~~

The word `sesame` is highlighted, and the instruction to check the label is important. Each tag communicates a separate idea.

When one element is inside another, close the inner element first:

~~~html
<p><strong>Please read the <em>entire</em> notice.</strong></p>
~~~

The nesting order is:

1. Open `strong`.
2. Open `em`.
3. Write the word.
4. Close `em`.
5. Close `strong`.

Avoid crossing tags like this:

~~~html
<!-- Incorrect nesting -->
<p><strong>Please read the <em>entire</strong> notice.</em></p>
~~~

Every element should close in the reverse order in which it opened.

## Formatting does not replace page structure

Use headings for section titles, paragraphs for grouped sentences, and lists for collections. A formatting element only changes the meaning or treatment of a small portion of text.

~~~html
<h2>Workshop reminder</h2>
<p><strong>Arrive ten minutes early.</strong></p>
<p>Bring <b>one notebook</b> and a pencil.</p>
~~~

Here, `h2` introduces a section, `strong` marks an important instruction, and `b` draws attention to the item to bring. Formatting elements do not turn a paragraph into a heading.

## A formatted notice

This example combines several elements in a short page. Read the text first, then identify what each element communicates.

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <title>Garden Workshop Notice</title>
    </head>
    <body>
        <main>
            <h1>Garden Workshop</h1>

            <p>
                Search topic: <mark>compost basics</mark>
            </p>

            <p>
                <strong>Bring closed-toe shoes.</strong>
                We will work near the compost beds.
            </p>

            <p>
                The session begins at <del>10:00 AM</del>
                <ins>10:30 AM</ins> on Saturday.
            </p>

            <p>
                You can bring <b>one small notebook</b> to record ideas.
            </p>

            <p>
                Our instructor will explain why plants use CO<sub>2</sub>
                and how a square meter is written as m<sup>2</sup>.
            </p>

            <p>
                Please bring <em>your own</em> gloves if you have them.
            </p>

            <p><small>Tools are provided while supplies last.</small></p>
        </main>
    </body>
</html>
~~~

The example uses `mark` for a search topic, `strong` for a safety instruction, `del` and `ins` for a schedule change, `b` for a featured item, `sub` and `sup` for notation, `em` for sentence stress, and `small` for a secondary note.

## Practice exercises

Try these before reading the answer key. The goal is to choose markup based on meaning.

### Exercise 1 - Identify the purpose

For each situation, choose an element from `b`, `strong`, `i`, `em`, `mark`, `small`, `del`, `ins`, `sub`, or `sup`.

1. A page marks a word that matched the visitor's search.
2. A short safety warning must be treated as important.
3. A sentence stresses the word "only".
4. A change log shows an old date replaced by a new date.
5. A vocabulary page sets apart a technical term without stressing it.
6. A number in a water formula belongs below the text line.
7. A fine-print note follows the main opening hours.
8. A small heading label draws attention without claiming importance.

### Exercise 2 - Choose between `b` and `strong`

Rewrite each description as an HTML paragraph using the better element.

1. The word "special" labels the featured flavor of the day.
2. The instruction "Do not enter the workshop" is a serious safety warning.
3. The phrase "bring a pencil" is the key instruction for a class.

For each answer, explain why you selected `b` or `strong`.

### Exercise 3 - Choose between `i` and `em`

Write HTML for each sentence.

1. Set the foreign phrase "ciao bella" apart from the rest of the sentence.
2. Stress the word "today" in the sentence "Please return the book today."
3. Set the technical word "habitat" apart in a glossary sentence without giving it extra stress.

### Exercise 4 - Mark an edit

The library used to close at 4:00 PM. It now closes at 5:00 PM. Write one sentence with `del` and `ins` to show the change.

### Exercise 5 - Write notation

Write HTML for each item:

1. H2O
2. CO2
3. 5 squared
4. A footnote marker 2 after the word "map"

### Exercise 6 - Fix the nesting

Correct the closing-tag order without changing the words:

~~~html
<p><strong>The <em>final</strong> answer is ready.</em></p>
~~~

### Exercise 7 - Improve the markup

Replace the formatting choices in this example with elements that better match the meaning:

~~~html
<p><b>Wear eye protection before using the saw.</b></p>
<p><i>Remember to bring your membership card.</i></p>
<p>Search results for <small>native flowers</small>.</p>
~~~

### Exercise 8 - Read and explain

Describe the purpose of each formatted phrase:

~~~html
<p><strong>Wash your hands.</strong> Look for the <mark>blue sink</mark>.</p>
<p>The room changed from <del>12</del> to <ins>14</ins>.</p>
~~~

## Coding challenge - Create a clear field-trip notice

Create a short HTML page announcing a fictional field trip. Use an original title and write your own wording. Include all of the following:

- One page heading and at least three paragraphs.
- An important preparation or safety instruction using `strong`.
- A word that gets sentence stress using `em`.
- A featured item or term using `b` or `i`, chosen for the right reason.
- One highlighted search phrase or meeting detail using `mark`.
- A smaller secondary note using `small`.
- A changed time or location shown with `del` and `ins`.
- One formula or measurement using `sub` or `sup`.
- Correct nesting for every element.

After writing the page, list each formatting element you used and explain what it communicates. Then check whether the message would still make sense if the browser removed the default bold, italic, underline, and highlight styles.

## Quick self-check

1. Which element marks importance: `b` or `strong`?
2. Which element adds stress to a word in a sentence: `i` or `em`?
3. Which element highlights text relevant to the current context?
4. Which element is suitable for a short fine-print note?
5. Which two elements show removed and inserted text?
6. Which element places a number below the text line?
7. Which element places a number above the text line?
8. How should nested elements be closed?
9. Should a formatting element be chosen only because of its default appearance?

## Summary

- `b` draws attention without adding importance, while `strong` marks important content.
- `i` sets apart an alternate voice or term, while `em` stresses part of a sentence.
- `mark` highlights text that is relevant in context.
- `small` marks a secondary note or fine print that must remain readable.
- `del` and `ins` identify removed and inserted text.
- `sub` and `sup` position notation below or above the text line.
- Combine formatting elements only when each one has a clear purpose.
- Close nested elements in the reverse order in which they were opened.
- Use headings, paragraphs, and lists for page structure. Formatting elements do not replace them.
- Choose markup for meaning. Use CSS when you only need to change appearance.

| [Previous: Build a Cafe Homepage for Nila Courtyard](010-build-nila-courtyard-homepage.md) | [Next: Use HTML Elements for Quotes, Credits, and Contact Details](012-mark-quotes-credits-and-contact-details.md) |
| --- | ---: |

## References

- [Text-level semantics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Advanced_text_features)
