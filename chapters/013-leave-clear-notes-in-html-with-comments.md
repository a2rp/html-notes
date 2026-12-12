| [Previous: Use HTML Elements for Quotes, Credits, and Contact Details](012-mark-quotes-credits-and-contact-details.md) | [Next: Choose Colors for Text, Backgrounds, and Borders](014-choose-colors-for-text-backgrounds-and-borders.md) |
| --- | ---: |

# 013 - Leave Clear Notes in HTML with Comments

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 012

**Core idea:** HTML comments leave notes in the source code that the browser does not show as page content. Use them to clarify a decision or temporarily hide markup while working, and remember that comments remain visible in the source.

## What you will learn

- Recognize the opening and closing markers of an HTML comment.
- Write single-line and multi-line comments.
- Add useful notes between page elements or around a small piece of text.
- Temporarily comment out HTML while testing a page.
- Avoid nesting comments and putting sensitive information in them.
- Distinguish HTML comments from CSS and JavaScript comments.
- Practice with exercises and a coding challenge.

## What is an HTML comment?

An HTML comment is a note in the source code. The browser does not display its contents as visible page text.

~~~html
<!-- This is a note for someone reading the HTML source. -->
<p>The community garden opens on Saturday.</p>
~~~

The sentence appears on the page. The note does not. A person can still inspect the source code and read the comment.

## Learn the comment markers

An HTML comment starts with `<!--` and ends with `-->`:

~~~html
<!-- Write the note here. -->
~~~

The opening marker contains an exclamation point. The closing marker does not. The text between the markers is the comment.

Here is the same pattern around a reminder:

~~~html
<!-- Replace this sample schedule with confirmed opening hours. -->
~~~

The comment has no special visible style because it is not page content.

## Add a note before an element

Place a comment before the part of the page it describes:

~~~html
<!-- The main heading introduces the garden's volunteer page. -->
<h1>Volunteer at the Garden</h1>
~~~

You can also describe a group of related elements:

~~~html
<!-- Volunteer meeting information -->
<h2>Next meeting</h2>
<p>Join us by the greenhouse at 9:00 AM.</p>
~~~

The browser displays the heading and paragraph, but not the comment.

Comments are most useful when they explain something a future editor may not understand from the code alone. Avoid comments that only repeat the next line:

~~~html
<!-- This is a paragraph. -->
<p>Bring gloves for the planting session.</p>
~~~

The `p` element already makes it clear that this is a paragraph. A note about why the text is written this way would be more useful.

## Write a multi-line comment

A comment can span more than one line. The same opening and closing markers surround all of its text:

~~~html
<!--
    Keep the dates in chronological order.
    Confirm the location before publishing this schedule.
-->
<ul>
    <li>April 12 - Seed swap</li>
    <li>April 19 - Garden clean-up</li>
</ul>
~~~

Indent the note to make its relationship to the nearby code easy to see. The browser still hides all of the text between the comment markers.

Do not put two hyphens next to each other inside the comment text. Avoid comment content that can be confused with an opening or closing marker.

## Place a comment between elements

A comment can separate two parts of your source without adding a visible gap to the page:

~~~html
<h1>Seed Library</h1>
<!-- Opening details -->
<p>Open every Saturday from 10:00 AM to noon.</p>
~~~

Use comments to label distinct sections when that helps another person navigate the source:

~~~html
<!-- Page introduction -->
<section>
    <h2>Welcome</h2>
    <p>Borrow seeds and share what you grow.</p>
</section>

<!-- How the library works -->
<section>
    <h2>Borrow and return</h2>
    <p>Take a small packet and return some seeds after harvest.</p>
</section>
~~~

The comments help organize the source. The `section` and heading elements organize the actual page content.

## Put a comment beside inline content

A comment can appear in the middle of markup. The comment itself is removed from the rendered text:

~~~html
<p>Meet us <!-- use the east gate, not the parking entrance --> at the courtyard.</p>
~~~

The visitor sees: "Meet us at the courtyard." The instruction between the markers remains in the source for the page editor.

Use inline comments carefully. A reader looking at the HTML may not expect an instruction to interrupt a sentence. For a note about the entire sentence, placing the comment before the paragraph is often clearer:

~~~html
<!-- Confirm that visitors should use the east gate. -->
<p>Meet us at the courtyard.</p>
~~~

## Temporarily comment out an element

You can temporarily hide an element from the rendered page by putting it inside a comment:

~~~html
<h1>Open studio</h1>
<!-- <p>Register by Friday to save a place.</p> -->
<p>Visitors are welcome from 1:00 PM to 4:00 PM.</p>
~~~

The registration paragraph is not rendered while it is inside the comment. To show it again, remove the comment markers around it.

You can temporarily hide a few related elements too:

~~~html
<!--
<section>
    <h2>Next month's workshop</h2>
    <p>Workshop details are still being planned.</p>
</section>
-->
~~~

Commenting out code is useful for a short experiment. It is not the same as deleting the code. The commented markup stays in the source and can still be seen by anyone who inspects the page.

## Use comments while debugging

When a page has a problem, you can temporarily comment out a small piece of markup to check whether it affects the result:

~~~html
<main>
    <h1>Workshop notes</h1>

    <!-- Temporarily disabled while checking the page layout.
    <div>
        <p>Extra workshop details appear here.</p>
    </div>
    -->

    <p>The next session begins at 2:00 PM.</p>
</main>
~~~

If the issue changes, inspect the markup you commented out. Restore the needed content after testing, then remove any temporary notes that no longer help.

Comment out one small area at a time. If you comment out a large container, you may also hide many elements inside it, which can make it harder to find the cause of a problem.

## Comments are not a place for private information

Comments are hidden from the normal page view, but they are not secret. Visitors can inspect a page's source and find comments, including temporarily hidden markup.

Never put passwords, private contact details, access keys, unpublished personal information, or other secrets in an HTML comment. Do not use comments as a security method or as a way to restrict access to content.

For example, this is unsafe even though it is not shown on the page:

~~~html
<!-- Private preview password: garden-123 -->
~~~

Keep notes limited to information that is appropriate to include in the page source.

## Do not nest HTML comments

HTML comments do not support nesting. A closing marker ends the current comment, even if another comment-like sequence appears inside it.

Do not write a comment inside another comment like this:

~~~html
<!-- Outer note <!-- inner note --> still part of the file -->
~~~

The first `-->` closes the outer comment. The remaining text may then be treated as page content or malformed markup.

Use one comment with a clear explanation instead:

~~~html
<!-- Keep this section hidden until the workshop date is confirmed. -->
~~~

## Keep comment text valid and useful

A clear comment is short enough to scan and specific enough to help. Say what needs attention or why the surrounding code has a special rule.

~~~html
<!-- Keep the two contact methods together so visitors can choose either one. -->
<address>
    <p><a href="mailto:hello@example.com">hello@example.com</a></p>
    <p><a href="tel:+15550102020">+1 555 010 2020</a></p>
</address>
~~~

Here are more examples of helpful notes:

~~~html
<!-- This list follows the order in which visitors complete the activity. -->
<ol>
    <li>Choose a seed packet.</li>
    <li>Write your name on the label.</li>
    <li>Record the return date.</li>
</ol>
~~~

~~~html
<!-- Replace the sample email after the club chooses its public contact address. -->
<p>Email: <a href="mailto:club@example.com">club@example.com</a></p>
~~~

Avoid vague comments such as `<!-- fix this -->` when you can be more exact. If the code is obvious, a comment may not be needed.

## HTML comments are different from CSS comments

HTML comments are for HTML source. A CSS stylesheet uses a different comment pattern:

~~~css
/* This is a note in a CSS stylesheet. */
body {
    color: #24352d;
}
~~~

Do not paste the HTML comment markers into a CSS declaration. Use the syntax that belongs to the file you are editing.

JavaScript also has its own comment syntax. For example, a single-line JavaScript note starts with `//`:

~~~javascript
// This is a note in JavaScript source.
const message = "Welcome to the garden";
~~~

The examples above belong to different types of source files. In an HTML file, use `<!-- ... -->` for an HTML comment.

## Read a commented page

What appears in the browser when this page is opened?

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <title>Community Seed Shelf</title>
    </head>
    <body>
        <!-- This page shares seeds with local gardeners. -->
        <h1>Community Seed Shelf</h1>

        <p>Choose a packet and write down what you planted.</p>

        <!-- <p>Return the packet tomorrow.</p> -->

        <p>Bring back seeds after your plants have grown.</p>
    </body>
</html>
~~~

The heading and two visible paragraphs appear. The comments do not appear, and the commented-out paragraph is not rendered.

## Practice exercises

Try these tasks in a small HTML file.

### Exercise 1 - Complete the markers

Fill in the missing characters to make a valid HTML comment:

~~~text
[opening comment marker] The next section contains the opening hours. [closing comment marker]
~~~

### Exercise 2 - Add a useful note

Write an HTML comment above a paragraph that says visitors should use the north entrance on rainy days. Explain where the note should appear in the source.

### Exercise 3 - Predict what appears

List the visible text from this example in order:

~~~html
<h1>Printmaking room</h1>
<!-- Ask the teacher before using the press. -->
<p>Aprons are on the lower shelf.</p>
<!-- <p>Bring a metal ruler.</p> -->
<p>Clean your table before leaving.</p>
~~~

### Exercise 4 - Comment out one paragraph

Temporarily hide this paragraph without deleting it:

~~~html
<p>The exhibition opens next Thursday.</p>
~~~

Then show the steps you would take to restore it.

### Exercise 5 - Write a multi-line note

Create a multi-line comment with two reminders for editing a fictional event schedule:

1. Keep each event in date order.
2. Confirm the room name before publishing.

### Exercise 6 - Find the mistake

Explain why this comment does not work as a nested comment, then rewrite it as one valid note:

~~~html
<!-- Check the room <!-- the room is still being booked --> before publishing. -->
~~~

### Exercise 7 - Choose the right comment syntax

Match each file type to the comment shown:

1. An HTML page with `<!-- note -->`
2. A CSS file with `/* note */`
3. A JavaScript file with `// note`

### Exercise 8 - Improve the comment

Replace each vague comment with a precise one, or remove it if it adds no useful information:

~~~html
<!-- heading -->
<h1>River Walk Cleanup</h1>

<!-- fix this -->
<p>Meet at the blue bridge at 8:00 AM.</p>
~~~

### Exercise 9 - Check for a secret

Why should a password not be stored in a comment, even if the browser does not show it?

## Coding challenge - Make an annotated event page

Create an HTML page for a fictional neighborhood event. Include:

- A page title, one main heading, two section headings, and at least three paragraphs.
- A useful HTML comment before the introduction that explains the page's purpose.
- A multi-line comment with two clear editing reminders near the event details.
- One paragraph temporarily commented out, followed by a sentence explaining how to restore it.
- A comment that labels a distinct section without repeating an obvious element name.
- No nested comments, secrets, or personal information in comments.
- Correct CSS or JavaScript comment examples only if you also create those separate files.

Open the page in a browser and confirm which content appears. Then inspect the source to confirm that the comments are still present there. Rewrite any note that does not give a useful instruction or explanation.

## Quick self-check

1. What marks the beginning of an HTML comment?
2. What marks its end?
3. Does a comment appear as visible page text?
4. Can a visitor still read a comment in the page source?
5. Does commenting out markup delete it from the file?
6. Can HTML comments be nested?
7. Should a password be placed in a comment?
8. Which comment syntax belongs in a CSS stylesheet?

## Summary

- Start an HTML comment with `<!--` and end it with `-->`.
- Comment text is not displayed as page content, but it remains in the source.
- Use comments for concise explanations, reminders, and short debugging tasks.
- Commented-out markup is still in the file and can be inspected.
- HTML comments cannot be nested. Use one clear comment instead.
- Keep private information and secrets out of comments.
- Use HTML, CSS, or JavaScript comment syntax in the matching source file.
- Remove temporary comments and hidden markup when they are no longer useful.

| [Previous: Use HTML Elements for Quotes, Credits, and Contact Details](012-mark-quotes-credits-and-contact-details.md) | [Next: Choose Colors for Text, Backgrounds, and Borders](014-choose-colors-for-text-backgrounds-and-borders.md) |
| --- | ---: |

## References

- [HTML comments](https://developer.mozilla.org/en-US/docs/Web/HTML/Guides/Comments)
