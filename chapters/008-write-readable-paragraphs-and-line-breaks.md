| [Previous: Build a Clear Page Outline with Headings](007-build-a-clear-page-outline-with-headings.md) | [Next: Add Simple Styles to HTML Elements](009-add-simple-styles-to-html-elements.md) |
| --- | ---: |

# 008 - Write Readable Paragraphs and Line Breaks

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 007

**Core idea:** Use paragraphs to group complete ideas, line breaks for meaningful new lines inside one piece of text, and thematic breaks when the topic changes.

## What you will learn

- Write a paragraph with the `p` element.
- Split a long passage into paragraphs by idea.
- Understand how browsers display spaces and line breaks in normal text.
- Choose between a paragraph and a line break.
- Use `hr` for a thematic change.
- Preserve intentional spacing with `pre` when it is part of the content.
- Keep HTML readable without using whitespace for layout.
- Practice with exercises and coding challenges.

## Write a paragraph

The `p` element marks a paragraph of text. It has a start tag, text content, and an end tag:

~~~html
<p>The seed library opens every Saturday morning.</p>
~~~

The browser normally displays each paragraph as a separate block, with some space around it. Exact spacing and appearance can vary by browser and stylesheet.

Use another paragraph when the next sentence starts a separate idea:

~~~html
<p>Visitors can borrow seeds for vegetables, herbs, and flowers.</p>
<p>Return a small sample after the plants have grown.</p>
~~~

This gives each idea its own meaningful element. Do not add many empty paragraphs just to make visual space. CSS is the right place to control layout and spacing.

## Put one related idea in each paragraph

A paragraph should be long enough to explain one thought and short enough to read comfortably. There is no fixed number of sentences required.

A short introduction could be one paragraph:

~~~html
<p>Riverbend Library is a small neighborhood library beside the public garden.</p>
~~~

A longer explanation can still be one paragraph when all of its sentences support the same idea:

~~~html
<p>The library began with a shelf of donated books. Neighbors added more titles over time, and volunteers now help visitors find stories, guides, and local history.</p>
~~~

When the idea changes, start a new paragraph:

~~~html
<p>The library began with a shelf of donated books. Neighbors added more titles over time.</p>
<p>Volunteers now lead a reading circle on the first Sunday of each month.</p>
~~~

The HTML structure should reflect the content, even if CSS later changes how it looks.

## Format source code for people

You can put each paragraph on its own source line to make the file easier to scan:

~~~html
<p>Morning light reaches the eastern path first.</p>
<p>By noon, the shade from the tall trees covers the benches.</p>
~~~

Indentation and blank lines in your source help people read the file. They do not create paragraph spacing in the browser by themselves.

## Know what happens to spaces and source line breaks

In ordinary HTML text, browsers usually collapse runs of spaces and line breaks into a single visible space. These examples display as a normal sentence:

~~~html
<p>The workshop begins at 10:00.
    Bring a notebook if you want to take notes.</p>
~~~

Adding extra spaces between words in the source does not create a wide gap:

~~~html
<p>Bring        water and        a sun hat.</p>
~~~

The browser normally shows one space between `Bring`, `water`, `and`, and `a sun hat.` If you need a special layout, use CSS instead of adding spaces to the text.

The amount of space available also changes across screens. A sentence that fits on one line on a wide monitor may wrap onto several lines on a phone. Do not use source line breaks to decide where every visible line must end.

## Use a new paragraph for a new thought

Separate paragraphs are a good way to distinguish a description from an instruction:

~~~html
<p>The workshop explores how compost turns plant scraps into soil.</p>
<p>Bring a clean container for taking home a small sample.</p>
~~~

They can also separate pieces of a short update:

~~~html
<p>The west trail is open again after repairs.</p>
<p>Please stay on the marked path while the new plants take root.</p>
~~~

Avoid placing a heading or another major section element inside a paragraph. Use the paragraph for prose and put the next heading or section after its closing tag:

~~~html
<h2>Before you arrive</h2>
<p>Check the weather and choose shoes that can get muddy.</p>

<h2>At the entrance</h2>
<p>Meet the group beside the welcome board.</p>
~~~

## Use `br` for a meaningful line break

The `br` element starts a new line without starting a new paragraph. It is useful when the line breaks belong to the content, such as in an address:

~~~html
<p>
    Riverbend Seed Library<br>
    24 Willow Lane<br>
    Bengaluru
</p>
~~~

The address is one unit of information, so it can stay inside one paragraph. Each `br` creates a line break between its parts.

A short poem or song line can also need intentional breaks:

~~~html
<p>
    Rain taps softly on the leaves,<br>
    Silver drops along the eaves,<br>
    Clouds move on and gardens breathe.
</p>
~~~

Use `br` only when a line break is meaningful. Do not stack many `br` elements to push content down the page. Do not use them instead of separate paragraphs when the ideas are separate.

`br` is a void element. It has no closing tag:

~~~html
<p>First line<br>Second line</p>
~~~

## Compare paragraphs and line breaks

Choose a paragraph when you are beginning a separate thought:

~~~html
<p>The community room opens at nine.</p>
<p>Ask at the front desk to borrow a key.</p>
~~~

Choose a line break when the pieces belong together and should remain one block:

~~~html
<p>
    Community Room<br>
    24 Willow Lane<br>
    Bengaluru
</p>
~~~

Do not make a sentence wrap at a specific place with `br` just because it looks good on your screen. The line may become too short or too wide on another screen.

## Use `hr` when the topic changes

The `hr` element represents a thematic break between parts of a page. Browsers commonly display it as a horizontal line, but its meaning is a change in topic or scene.

~~~html
<h2>Before the walk</h2>
<p>Meet beside the visitor center at eight.</p>

<hr>

<h2>After the walk</h2>
<p>Return borrowed maps to the desk.</p>
~~~

Use `hr` when the content shifts to a different subject. Do not add it only because you want a decorative line or more space. A stylesheet can control a visual divider when that is the goal.

`hr` is a void element, so it does not have an end tag:

~~~html
<hr>
~~~

It can also communicate a change inside a longer article:

~~~html
<article>
    <h1>One Garden, Two Seasons</h1>
    <p>In spring, the beds are ready for planting.</p>

    <hr>

    <p>By autumn, the same beds hold late flowers and saved seeds.</p>
</article>
~~~

## Preserve spaces with `pre`

The `pre` element displays preformatted text. Browsers preserve the spaces and line breaks written inside it, and usually display the content in a fixed-width font.

~~~html
<pre>
     seed
    /    \
   /      \
  growing
</pre>
~~~

Here the spaces help draw a small text picture, so preserving them is useful. A `pre` block can also represent an exact text sample:

~~~html
<pre>
Morning observation
    sky: cloudy
    wind: light
</pre>
~~~

Do not use `pre` as a general layout tool. Use it when the spaces and line breaks are part of the content, such as a poem with deliberate indentation or a text-based diagram. If you only want paragraphs to have more space, use CSS.

## Add inline meaning inside a paragraph

Paragraph text can contain inline elements. For example, use `strong` when a phrase is especially important:

~~~html
<p>Stay on the marked path to protect the <strong>new seedlings</strong>.</p>
~~~

Use `em` when a word or phrase needs emphasis:

~~~html
<p>Please arrive <em>before</em> the group leaves the entrance.</p>
~~~

A paragraph can also contain a link:

~~~html
<p>Read the <a href="pages/garden-rules.html">garden visitor rules</a> before your first visit.</p>
~~~

These elements add meaning to part of the sentence. They do not replace the paragraph element that groups the complete thought.

## Put paragraphs together in a complete page

This page uses headings to name sections and paragraphs to explain them:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Notes from the Community Garden</title>
    </head>
    <body>
        <main>
            <h1>Notes from the Community Garden</h1>
            <p>Neighbors share what they are growing and learning.</p>

            <h2>This week's update</h2>
            <p>The first tomato flowers have opened near the south fence.</p>
            <p>Water the new seedlings gently while the soil is still damp.</p>

            <h2>Where to meet</h2>
            <p>
                Garden welcome board<br>
                24 Willow Lane<br>
                Bengaluru
            </p>

            <hr>

            <p>Bring a notebook if you would like to record an observation.</p>
        </main>
    </body>
</html>
~~~

The two update paragraphs present separate details. The address uses line breaks because its lines belong together. The thematic break separates the location information from a final reminder.

## Common mistakes

- Putting several separate thoughts into one very long paragraph.
- Making a new paragraph with repeated spaces or source line breaks alone.
- Using `br` to create blank space between sections.
- Using `br` when a new paragraph would better represent a new thought.
- Using an empty paragraph as a spacer.
- Adding `</br>` or `</hr>` even though both are void elements.
- Using `hr` only as decoration instead of marking a thematic change.
- Using `pre` for ordinary page layout.
- Putting a heading inside a paragraph instead of closing the paragraph first.

## Exercises

### Exercise 1 - Complete the paragraph

Add the missing end tag:

~~~html
<p>The reading room closes at six.
~~~

**Answer:**

~~~html
<p>The reading room closes at six.</p>
~~~

### Exercise 2 - Separate two ideas

Rewrite the sentence as two paragraphs. The first sentence describes the club. The second gives its meeting day.

~~~html
The photography club explores the city. It meets every Thursday.
~~~

**Answer:**

~~~html
<p>The photography club explores the city.</p>
<p>It meets every Thursday.</p>
~~~

### Exercise 3 - Predict the display

Will this source show a large gap between `Bring` and `a camera`?

~~~html
<p>Bring          a camera.</p>
~~~

**Answer:** No. A browser normally collapses the run of spaces into one visible space.

### Exercise 4 - Source lines or visible lines?

Will each source line here necessarily appear on a separate line in the browser?

~~~html
<p>
    The museum opens
    at nine in the morning.
</p>
~~~

**Answer:** No. In ordinary paragraph text, source line breaks are normally collapsed into spaces. The browser chooses how the text wraps for the available width.

### Exercise 5 - Choose `p` or `br`

Choose an element for each case:

1. A second, separate thought about the club's schedule.
2. The street and city lines of one postal address.

**Answer:** Use a new `p` for the separate thought. Use `br` between the lines of one address, usually inside a `p`.

### Exercise 6 - Remove layout breaks

This markup uses line breaks to make a large blank gap. Rewrite it with two paragraphs and no empty break lines:

~~~html
<p>The pond is open to visitors.<br><br><br><br>Keep the gate closed.</p>
~~~

**Answer:**

~~~html
<p>The pond is open to visitors.</p>
<p>Keep the gate closed.</p>
~~~

### Exercise 7 - Mark a thematic change

Add an `hr` between the garden's morning and evening notes:

~~~html
<p>Morning: the air is cool and still.</p>
<p>Evening: the path is busy with visitors.</p>
~~~

**Answer:**

~~~html
<p>Morning: the air is cool and still.</p>
<hr>
<p>Evening: the path is busy with visitors.</p>
~~~

Use the divider when the shift in time also represents a meaningful change of section.

### Exercise 8 - Decide when to use `pre`

Which element is a better choice for preserving the indentation in a small text diagram, `p` or `pre`?

**Answer:** Use `pre` because the spaces and line breaks are part of the diagram.

### Exercise 9 - Keep inline meaning in a paragraph

Make the phrase `wear closed shoes` important within the paragraph:

~~~html
<p>For the workshop, wear closed shoes.</p>
~~~

**Answer:**

~~~html
<p>For the workshop, <strong>wear closed shoes</strong>.</p>
~~~

### Exercise 10 - Fix the empty spacer

Remove the empty paragraph and keep the two pieces of content as separate paragraphs:

~~~html
<p>The first train leaves at eight.</p>
<p> </p>
<p>Buy a ticket before boarding.</p>
~~~

**Answer:**

~~~html
<p>The first train leaves at eight.</p>
<p>Buy a ticket before boarding.</p>
~~~

### Exercise 11 - Identify the void elements

Which elements below do not use end tags: `p`, `br`, `hr`, `pre`?

**Answer:** `br` and `hr` are void elements. `p` and `pre` have closing tags.

## Coding challenge 1 - Write a visitor information page

Create a complete HTML page for a neighborhood museum. Include:

- A document title and one visible `h1`.
- An introductory paragraph.
- An `h2` section called `Opening hours` with two separate paragraphs.
- An `h2` section called `Find us` with one paragraph containing an address separated by `br` elements.
- An `hr` before a final visit reminder, to show a thematic change.
- A link inside the reminder paragraph to `pages/visit-guide.html`.

One possible solution is:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Visit the Neighborhood Museum</title>
    </head>
    <body>
        <main>
            <h1>Neighborhood Museum</h1>
            <p>Discover objects and stories from the people who shaped our town.</p>

            <h2>Opening hours</h2>
            <p>Tuesday to Friday: 10:00 to 17:00.</p>
            <p>Saturday: 10:00 to 14:00.</p>

            <h2>Find us</h2>
            <p>
                8 Market Square<br>
                Old Town<br>
                Bengaluru
            </p>

            <hr>

            <p>Read the <a href="pages/visit-guide.html">visitor guide</a> before your trip.</p>
        </main>
    </body>
</html>
~~~

## Coding challenge 2 - Repair a field journal

Fix the markup so it uses separate paragraphs for separate thoughts, keeps the address together with meaningful line breaks, and does not use empty paragraphs for spacing:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Field Journal</title>
    </head>
    <body>
        <h1>Field Journal</h1>
        <p>The trail was quiet this morning.
        Small birds gathered by the stream.</p>
        <p> </p>
        <p>Meet the group at:
        6 Lake Road
        Bengaluru</p>
        <p></p>
        <p>Bring a notebook.</p>
    </body>
</html>
~~~

One possible solution is:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Field Journal</title>
    </head>
    <body>
        <main>
            <h1>Field Journal</h1>
            <p>The trail was quiet this morning.</p>
            <p>Small birds gathered by the stream.</p>
            <p>
                Meet the group at:<br>
                6 Lake Road<br>
                Bengaluru
            </p>
            <p>Bring a notebook.</p>
        </main>
    </body>
</html>
~~~

The source line breaks in the first two sentences do not guarantee separate visible lines. Separate `p` elements make them separate thoughts. The address uses `br` because its lines form one unit of information.

## Quick self-check

1. What does the `p` element represent?
2. What normally happens to repeated spaces in a paragraph?
3. When should you choose `br` instead of starting another paragraph?
4. What kind of content change can `hr` represent?
5. Which element preserves the spaces and line breaks in its content?
6. Why should you avoid empty paragraphs and repeated line breaks for spacing?
7. Which two elements in this chapter are void elements?

## Summary

- Use `p` to group a paragraph of related text.
- Start a new paragraph when the idea changes.
- Browsers normally collapse extra spaces and source line breaks in ordinary text.
- Use `br` for meaningful line breaks inside one piece of content, such as an address.
- Use `hr` for a thematic change, not as an empty spacer.
- Use `pre` when the spaces and line breaks themselves matter.
- Keep inline elements such as `strong`, `em`, and `a` inside a paragraph when they add meaning to its text.
- Use CSS for visual spacing and layout.

| [Previous: Build a Clear Page Outline with Headings](007-build-a-clear-page-outline-with-headings.md) | [Next: Add Simple Styles to HTML Elements](009-add-simple-styles-to-html-elements.md) |
| --- | ---: |

## References

- [Paragraphs and headings](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/p)
