| [Previous: Build a Useful Page with Basic HTML Elements](004-build-a-useful-page-with-basic-html-elements.md) | [Next: Add Information to Elements with Attributes](006-add-information-to-elements-with-attributes.md) |
| --- | ---: |

# 005 - Understand HTML Elements and Nesting

**Course section:** HTML foundations  
**Prerequisites:** Chapters 001 to 004  
**Core idea:** An HTML element is a complete piece of document structure. Its tags and its place inside other elements determine where it begins, where it ends, and what it contains.

## What you will learn

- Tell an HTML tag apart from a complete element.
- Find an element's start tag, content, and end tag.
- Read nested elements as a parent and child tree.
- Close elements in the right order.
- Recognize void elements that have no end tag.
- Write tag names consistently in lowercase.
- Practice the ideas with exercises and coding challenges.

## A tag is one part of an element

Most HTML elements have an opening tag, content, and a closing tag. Together, these parts form one complete element:

~~~html
<p>Our robotics club meets after school.</p>
~~~

- `<p>` is the opening tag.
- `Our robotics club meets after school.` is the content.
- `</p>` is the closing tag.
- All three parts together are the paragraph element.

The closing tag uses a slash before the element name. A heading follows the same pattern:

~~~html
<h2>Build a paper tower</h2>
~~~

Here, `<h2>` is the opening tag, `Build a paper tower` is the content, and `</h2>` is the closing tag. The complete sequence is an `h2` element.

When people say "tag" in casual conversation, they may mean an element. When reading code carefully, remember that a tag is a marker and an element is the complete structure.

## Elements can contain other elements

Elements are commonly placed inside other elements. The outer element is the **parent**. The elements inside it are its **children**.

~~~html
<article>
    <h1>Growing herbs at home</h1>
    <p>Mint grows well in a container near a bright window.</p>
</article>
~~~

In this example:

- `article` is the parent element.
- `h1` and `p` are children of `article`.
- `h1` and `p` are siblings because they share the same parent.
- There are three complete elements in this fragment.

Nesting can have more than two levels:

~~~html
<section>
    <h2>Today's observation</h2>
    <p>The clouds look <strong>dark and heavy</strong> over the hills.</p>
</section>
~~~

The `strong` element is inside `p`, and `p` is inside `section`. The `strong` element's parent is `p`. The `section` is an ancestor of all three elements inside it.

Indent nested HTML so the relationships are easy to see. Indentation does not create the nesting, but it helps people read and maintain the structure.

## Close nested elements in reverse order

When elements are nested, close the most recently opened element first. This is the same last-in, first-out order used when stacking boxes.

~~~html
<p>Pack a <strong>full water bottle</strong> before the hike.</p>
~~~

The `strong` element opens after `p`, so it closes first. The paragraph closes last.

This example crosses the closing tags and is incorrect:

~~~html
<p>Pack a <strong>full water bottle.</p></strong>
~~~

The paragraph ends while the `strong` element is still open. Browsers try to recover from many markup mistakes, but their repair may not match what you intended. Write complete, correctly nested elements instead of relying on browser recovery.

## Do not leave out end tags

Some browsers may appear to display a page even when a closing tag is missing. That does not make the markup clear or reliable.

~~~html
<p>The first note is unfinished.
<p>The second note starts here.
~~~

The browser has to guess where the first paragraph ends. Write both elements completely:

~~~html
<p>The first note is complete.</p>
<p>The second note starts here.</p>
~~~

Always close elements that require an end tag. This makes the document easier to understand and reduces unexpected results when you add more content.

## Void elements do not have end tags

Some elements cannot wrap text or child elements. These are called **void elements**. Beginner material may also call them empty elements. A void element has no closing tag.

~~~html
<p>North entrance<br>Open from 8:00 to 18:00</p>
<hr>
<img src="images/reading-room.jpg" alt="A quiet room with shelves and reading tables">
~~~

In this example:

- `br` creates a line break inside the paragraph.
- `hr` marks a change of topic.
- `img` displays an image using its attributes.

There is no `</br>`, `</hr>`, or `</img>`. Do not add closing tags to void elements. A slash before the final bracket, as in `<br />`, is allowed in HTML syntax, but it does not create a closing tag. The simpler `<br>` form is common in HTML.

Other void elements you may meet include `meta`, `input`, `link`, `source`, and `wbr`. Each has a specific purpose. Do not use a void element when you need an element that wraps content.

Compare a void `img` with a normal paragraph:

~~~html
<img src="images/mountain.jpg" alt="A trail leading toward a mountain">
<p>The path is steep near the top.</p>
~~~

The image has no content between tags. The paragraph contains text and therefore has an opening and closing tag.

## Use lowercase tag names

HTML tag names are parsed without regard to letter case, so these two fragments are interpreted as the same paragraph:

~~~html
<p>Bring a notebook.</p>
<P>Bring a notebook.</P>
~~~

Even though both work in HTML, write tag names in lowercase:

~~~html
<p>Bring a notebook.</p>
~~~

Lowercase tags are easier to scan and keep your files consistent. This advice is about HTML tag spelling. It does not mean every value in an attribute or every file path can be changed to any letter case without consequences.

## Elements make a tree

The browser reads how elements are nested and builds a document tree. Consider this page fragment:

~~~html
<main>
    <h1>Community kitchen</h1>
    <section>
        <h2>Today's menu</h2>
        <p>Vegetable soup with <strong>fresh bread</strong>.</p>
    </section>
</main>
~~~

Its element relationships can be pictured like this:

~~~text
main
├── h1
└── section
    ├── h2
    └── p
        └── strong
~~~

There are six elements in the fragment: `main`, `h1`, `section`, `h2`, `p`, and `strong`. The text is content inside those elements, not a separate HTML element.

The tree view helps answer questions such as:

- Which elements belong to the main page area?
- Which heading belongs to a particular section?
- Which words have strong importance inside a paragraph?
- Which tag should close first?

## Read a complete document

This small document contains both normal and void elements:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Community Kitchen</title>
    </head>
    <body>
        <main>
            <h1>Community Kitchen</h1>
            <p>Share a meal and learn a recipe.</p>
            <img src="images/shared-table.jpg" alt="Neighbors sharing food around a table">
        </main>
    </body>
</html>
~~~

The `html`, `head`, `title`, `body`, `main`, `h1`, and `p` elements have opening and closing tags. The `meta` and `img` elements are void. The doctype is a declaration, not an element.

## Exercises

Try the question first, then check the answer.

### Exercise 1 - Find the parts of an element

In this line, identify the opening tag, content, closing tag, and complete element:

~~~html
<p>Keep the lab door closed.</p>
~~~

**Answer:** The opening tag is `<p>`, the content is `Keep the lab door closed.`, the closing tag is `</p>`, and the whole line is the element.

### Exercise 2 - Count the elements

How many elements are in this fragment?

~~~html
<article>
    <h2>Night sky</h2>
    <p>We saw <em>three bright stars</em>.</p>
</article>
~~~

**Answer:** There are four elements: `article`, `h2`, `p`, and `em`. The text is content inside these elements.

### Exercise 3 - Name the parent and children

~~~html
<section>
    <h2>Workshop plan</h2>
    <p>Measure, draw, and build.</p>
</section>
~~~

Which element is the parent? Which two elements are its children?

**Answer:** `section` is the parent. `h2` and `p` are its children and are siblings.

### Exercise 4 - Repair the nesting

Rewrite this fragment so the elements close in the correct order:

~~~html
<p>Remember to <strong>label each sample.</p></strong>
~~~

**Answer:**

~~~html
<p>Remember to <strong>label each sample.</strong></p>
~~~

### Exercise 5 - Fix missing end tags

Add the missing end tags:

~~~html
<h2>Equipment list
<p>Bring a ruler and a pencil.
~~~

**Answer:**

~~~html
<h2>Equipment list</h2>
<p>Bring a ruler and a pencil.</p>
~~~

### Exercise 6 - Identify the void elements

Which of these elements have no closing tag: `section`, `br`, `img`, `p`, `meta`, `hr`?

**Answer:** `br`, `img`, `meta`, and `hr` are void elements. `section` and `p` are normal elements that use closing tags.

### Exercise 7 - Make the tags consistent

Rewrite the tags in lowercase:

~~~html
<SECTION>
    <H2>City trees</H2>
    <P>Look for new leaves.</P>
</SECTION>
~~~

**Answer:**

~~~html
<section>
    <h2>City trees</h2>
    <p>Look for new leaves.</p>
</section>
~~~

### Exercise 8 - Distinguish a tag from an element

In `<strong>Handle with care</strong>`, which part is the start tag and what is the complete element?

**Answer:** `<strong>` is the start tag. The start tag, the words `Handle with care`, and `</strong>` together make the complete element.

## Coding challenge 1 - Create a field journal entry

Create a complete HTML document about one observation you made outdoors. Include:

- A doctype and an `html` root element.
- A `head` with character encoding and a useful title.
- A `body` with one `main` element.
- One `h1`, one `section`, one `h2`, and two paragraphs.
- A `strong` element nested inside one paragraph.
- Correct closing tags for every normal element.

One possible solution is:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Field Journal - First Rain</title>
    </head>
    <body>
        <main>
            <h1>Field Journal</h1>
            <section>
                <h2>First rain</h2>
                <p>The garden smelled <strong>fresh and earthy</strong> after the shower.</p>
                <p>Small drops remained on the leaves until noon.</p>
            </section>
        </main>
    </body>
</html>
~~~

## Coding challenge 2 - Repair a broken page

Fix the tag names, add the missing end tags, and remove the closing tag from the void image element:

~~~html
<!doctype html>
<HTML>
    <body>
        <h1>Model Railway Club
        <p>We build <strong>small working trains.</p></strong>
        <img src="images/train.jpg"></img>
    </body>
</HTML>
~~~

One corrected version is:

~~~html
<!doctype html>
<html lang="en">
    <body>
        <h1>Model Railway Club</h1>
        <p>We build <strong>small working trains.</strong></p>
        <img src="images/train.jpg" alt="A model train on a miniature track">
    </body>
</html>
~~~

The `html`, `h1`, `p`, and `strong` elements now have matching tags. The `img` element has useful alternative text and no closing tag. A complete production page should also include a `head` with a title and metadata, as shown in the earlier chapters.

## Quick self-check

1. What parts make up a normal HTML element?
2. How can you tell a tag from a complete element?
3. What does it mean for one element to be a child of another?
4. In what order should nested elements be closed?
5. Why should you not rely on the browser to repair missing end tags?
6. Name three void elements.
7. Why do these notes write tag names in lowercase?

## Summary

- A normal element has an opening tag, content, and a closing tag.
- Nested elements form parent, child, and sibling relationships.
- Close nested elements in reverse order from which they opened.
- Void elements such as `br`, `img`, and `meta` do not have closing tags.
- Browsers may recover from mistakes, but authors should write complete markup.
- HTML tag names are case-insensitive, and lowercase is the clearest convention.
- The browser turns the nested element structure into a document tree.

| [Previous: Build a Useful Page with Basic HTML Elements](004-build-a-useful-page-with-basic-html-elements.md) | [Next: Add Information to Elements with Attributes](006-add-information-to-elements-with-attributes.md) |
| --- | ---: |

## References

- [HTML elements](https://developer.mozilla.org/en-US/docs/Glossary/Element)
