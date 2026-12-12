| [Previous: Add Information to Elements with Attributes](006-add-information-to-elements-with-attributes.md) | [Next: Write Readable Paragraphs and Line Breaks](008-write-readable-paragraphs-and-line-breaks.md) |
| --- | ---: |

# 007 - Build a Clear Page Outline with Headings

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 006

**Core idea:** HTML headings give page content a readable structure. Choose a heading level for its place in the outline, then use CSS separately when you want to change its appearance.

## What you will learn

- Use the six heading elements from `h1` to `h6`.
- Give a page one clear main heading.
- Organize sections and subsections in a logical order.
- Tell heading meaning apart from heading appearance.
- Write useful, descriptive heading text.
- Build and review a page outline.
- Practice with exercises and coding challenges.

## What does a heading do?

A heading names the topic that follows it. Headings let readers scan a page and understand how its ideas are grouped. Browsers, assistive technology, and other tools can also use heading structure to help people move through the page.

HTML provides six heading elements. Each one has an opening tag and a closing tag:

~~~html
<h1>Backyard Bird Journal</h1>
<h2>Birds seen this month</h2>
<h3>House sparrow</h3>
<h4>Where it appeared</h4>
<h5>Morning visits</h5>
<h6>Notes from Tuesday</h6>
~~~

The number describes the heading's rank in the page outline. `h1` is the top-level heading. `h6` is the lowest heading level available. Browsers also give these elements different default visual sizes and spacing, but those default styles are not what gives them meaning.

## Start with the page's main topic

For a beginner page, use one clear `h1` to name the page's main subject. Add `h2` headings for its main sections.

~~~html
<h1>Backyard Bird Journal</h1>

<h2>Recent sightings</h2>
<p>We have seen several birds near the feeder this week.</p>

<h2>About this journal</h2>
<p>Neighbors record what they notice in the shared garden.</p>
~~~

Think of `h1` as the name on the cover and `h2` as the names of the large sections inside. This beginner convention gives a page one easy-to-find main topic. A heading is not required for every paragraph, and a page does not need to use all six heading levels.

## Add subsections in order

Use a lower-level heading when a topic belongs inside the section above it. A heading at the same level starts another section alongside its sibling sections.

~~~html
<h1>Backyard Bird Journal</h1>

<h2>Recent sightings</h2>
<p>These are a few observations from the last week.</p>

<h3>House sparrow</h3>
<p>A small group visited the feeder shortly after sunrise.</p>

<h3>Common myna</h3>
<p>One bird searched for insects beside the path.</p>

<h2>How to contribute</h2>
<p>Write down the date, place, and details you noticed.</p>
~~~

The outline reads like this:

- `h1` - Backyard Bird Journal
  - `h2` - Recent sightings
    - `h3` - House sparrow
    - `h3` - Common myna
  - `h2` - How to contribute

The two `h3` elements are at the same level because they are both topics inside `Recent sightings`. `How to contribute` is another main section, so it uses `h2` again.

## See all six levels in a longer outline

Most short pages only need a few heading levels. The lower levels are useful when a long document truly has several layers of topics.

~~~html
<h1>Community Food Garden Guide</h1>
<h2>Plan the garden</h2>
<h3>Choose a location</h3>
<h4>Check the sunlight</h4>
<h5>Record morning light</h5>
<h6>Repeat the check in winter</h6>
~~~

Read each level as a narrowing topic:

1. The page is about the community food garden guide.
2. One main section explains how to plan it.
3. A subsection covers choosing a location.
4. A smaller topic is checking sunlight.
5. One detail is recording morning light.
6. A further detail is repeating the check in winter.

Do not add extra levels just because the tags are available. If a document's outline becomes difficult to follow, consider whether the topic should be split into smaller sections or whether some headings are unnecessary.

## Keep the outline in a sensible order

When a new section begins under an `h2`, its subsections normally begin with `h3`. Avoid jumping from an `h2` directly to an `h4` because the skipped level can make the outline harder to follow.

Hard to follow:

~~~html
<h1>Trail Safety</h1>
<h2>Before you leave</h2>
<h4>Pack water</h4>
~~~

Clearer outline:

~~~html
<h1>Trail Safety</h1>
<h2>Before you leave</h2>
<h3>Pack water</h3>
~~~

Use the heading rank that matches the content's relationship to the surrounding sections. Do not pick a rank only because its default text looks like the size you want.

## Headings are not just large text

The browser's default styles make headings look different from paragraphs. That can make it tempting to choose a heading tag for its size or weight. Choose the tag for the structure instead.

~~~html
<h2>Ways to save water</h2>
<p>Collect rainwater for plants that do not need drinking water.</p>
~~~

The topic name is a heading, and its explanation is a paragraph. If a paragraph needs a larger font or a heading needs a smaller font, CSS can change its appearance without changing its meaning.

For a tiny demonstration, an inline style can change the size:

~~~html
<h2 style="font-size: 1.4rem;">Ways to save water</h2>
~~~

On a real page, put visual rules in a stylesheet so they can be reused and updated in one place. A heading remains an `h2` even when its font size changes.

## Write clear heading text

Useful headings tell a reader what a section contains. Keep the wording short enough to scan, but specific enough to distinguish it from other sections.

Vague labels:

~~~html
<h2>More</h2>
<h2>Other things</h2>
<h2>Stuff</h2>
~~~

More helpful labels:

~~~html
<h2>Watering the seedlings</h2>
<h2>Tools to bring</h2>
<h2>Volunteer schedule</h2>
~~~

Use sentence case or another consistent capitalization style. Do not add repeated punctuation or decorative symbols to make a heading seem more important.

## Keep the document title and main heading distinct

The `title` element in the `head` and the `h1` element in the `body` have different jobs. The title is used for the browser tab and other page labels. The `h1` is visible in the page content.

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Community Garden | Volunteer Guide</title>
    </head>
    <body>
        <main>
            <h1>Volunteer at the Community Garden</h1>
            <p>Help care for shared growing spaces in your neighborhood.</p>
        </main>
    </body>
</html>
~~~

The tab title can include helpful context, while the main heading introduces the visible page. They can use related wording without needing to be identical.

## Build a page and read its outline

This page introduces a weekend nature club. Read the heading tags from top to bottom and check how each section relates to the main topic.

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Weekend Nature Club</title>
    </head>
    <body>
        <main>
            <h1>Weekend Nature Club</h1>
            <p>We explore local parks and learn by observing.</p>

            <h2>Upcoming walks</h2>
            <h3>Creekside walk</h3>
            <p>Look for signs of wildlife along the water.</p>
            <h3>Hilltop walk</h3>
            <p>Notice how the plants change as the path gets higher.</p>

            <h2>What to bring</h2>
            <p>Bring a water bottle, a notebook, and comfortable shoes.</p>
        </main>
    </body>
</html>
~~~

Its outline is:

- `h1` - Weekend Nature Club
  - `h2` - Upcoming walks
    - `h3` - Creekside walk
    - `h3` - Hilltop walk
  - `h2` - What to bring

The paragraphs provide details under the closest heading. The page title in the `head` names the browser tab, while the `h1` introduces the visible content.

## Common mistakes

- Using `h1` through `h6` for their default font sizes instead of their outline levels.
- Making every heading an `h1` or choosing levels without considering section relationships.
- Skipping a level, such as moving from `h2` to `h4`, when the missing level would clarify the outline.
- Using a heading when a paragraph or another element better matches the content.
- Writing headings such as `More` that do not identify the topic.
- Adding headings for every small block even when the page becomes noisy.
- Confusing the browser tab title with the visible page's `h1`.
- Assuming a page must use all six heading levels.

## Exercises

### Exercise 1 - Choose the main heading

Which element should name the main subject of a beginner page: `h1`, `h3`, or `h6`?

**Answer:** Use `h1` for the page's main subject.

### Exercise 2 - Add a section heading

The page title is `Neighborhood Garden`. Add an `h2` heading for a main section called `Monthly activities`.

**Answer:**

~~~html
<h2>Monthly activities</h2>
~~~

### Exercise 3 - Add subsections

Choose a heading level for `Compost workshop` and `Seed swap` when both are subsections of `Upcoming events`, which is an `h2`.

**Answer:** Use `h3` for both. They are sibling topics within the `Upcoming events` section.

~~~html
<h2>Upcoming events</h2>
<h3>Compost workshop</h3>
<h3>Seed swap</h3>
~~~

### Exercise 4 - Repair the skipped level

Change the last heading so the outline proceeds clearly from the main section:

~~~html
<h1>Home Energy Guide</h1>
<h2>Save electricity</h2>
<h4>Unplug unused devices</h4>
~~~

**Answer:**

~~~html
<h1>Home Energy Guide</h1>
<h2>Save electricity</h2>
<h3>Unplug unused devices</h3>
~~~

### Exercise 5 - Pick the right element for the job

You want to show the sentence `Turn off the lights when you leave.` below a section heading. Should it be an `h3` or a `p`?

**Answer:** Use a `p`. It is explanatory text, not the name of a subsection.

~~~html
<h2>Save electricity</h2>
<p>Turn off the lights when you leave.</p>
~~~

### Exercise 6 - Improve vague headings

Replace `Things` with a heading that tells a visitor what they will find in this section. The section contains the opening hours of a small library.

**One answer:**

~~~html
<h2>Library opening hours</h2>
~~~

### Exercise 7 - Read the outline

Write the heading levels in order and identify which headings are siblings:

~~~html
<h1>Lake Field Notes</h1>
<h2>Water observations</h2>
<h3>Temperature</h3>
<h3>Clarity</h3>
<h2>Nearby plants</h2>
~~~

**Answer:** The levels are `h1`, `h2`, `h3`, `h3`, `h2`. `Temperature` and `Clarity` are sibling subsections under `Water observations`. `Nearby plants` is another main section beside `Water observations`.

### Exercise 8 - Distinguish page titles

Which element names the browser tab, and which element is the main visible heading?

~~~html
<head>
    <title>River Cleanup | Volunteer Guide</title>
</head>
<body>
    <h1>Join the River Cleanup</h1>
</body>
~~~

**Answer:** `title` names the browser tab. `h1` is the main heading visible in the page.

### Exercise 9 - Decide whether a heading is needed

Should a one-sentence note that gives the date below `h2 Upcoming sessions` be an `h3` or a paragraph?

**Answer:** Use a paragraph if the sentence is a detail rather than the name of a subsection.

## Coding challenge 1 - Create a local history page

Build a complete page about a neighborhood history club. Include:

- A document title in the `head` and one `h1` in the `body`.
- Two `h2` sections called `Old photographs` and `Oral histories`.
- Two `h3` subsections under `Old photographs`.
- A paragraph under every `h2` and `h3` heading.
- Heading levels that describe the outline rather than text size.

One possible solution is:

~~~html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="UTF-8">
        <title>Neighborhood History Club</title>
    </head>
    <body>
        <main>
            <h1>Neighborhood History Club</h1>

            <h2>Old photographs</h2>
            <p>Members bring pictures that show how the area has changed.</p>

            <h3>Street scenes</h3>
            <p>Compare familiar roads with their earlier appearance.</p>

            <h3>Community events</h3>
            <p>Find celebrations and gatherings in the photo collection.</p>

            <h2>Oral histories</h2>
            <p>Listen to residents share memories in their own words.</p>
        </main>
    </body>
</html>
~~~

## Coding challenge 2 - Reorganize a page outline

The following content has headings at the wrong levels. Rewrite it so the page has one main heading, two main sections, and two sibling subsections under `Garden beds`:

~~~html
<h2>Raised bed</h2>
<h1>Growing Vegetables at Home</h1>
<h4>Choose a sunny place</h4>
<h2>Watering</h2>
<h3>Prepare the soil</h3>
~~~

One corrected outline is:

~~~html
<h1>Growing Vegetables at Home</h1>
<h2>Garden beds</h2>
<p>Choose a sunny place for the garden beds.</p>
<h3>Raised bed</h3>
<p>A raised bed makes a small growing area easier to reach.</p>
<h3>Prepare the soil</h3>
<p>Loosen the soil and remove weeds before planting.</p>
<h2>Watering</h2>
<p>Water the plants when the soil begins to feel dry.</p>
~~~

The `h1` introduces the page. `Garden beds` and `Watering` are peer sections, so both use `h2`. `Raised bed` and `Prepare the soil` are sibling subsections inside `Garden beds`, so both use `h3`. The sentence about choosing a sunny place is useful content, but it does not need to be a heading.

## Quick self-check

1. What does the number in `h1` through `h6` describe?
2. Which heading level names the page's main subject in these beginner notes?
3. What level would you normally use for a subsection of an `h2` section?
4. Why should you not choose `h4` only because it looks smaller than `h2`?
5. What is the difference between `title` and `h1`?
6. Should every page use all six heading levels?
7. What kind of content belongs in a paragraph rather than a heading?

## Summary

- Headings name topics and make the page outline easier to scan.
- HTML provides six heading elements, from `h1` to `h6`.
- Use one clear `h1` for the main page subject in these beginner pages.
- Use `h2` for main sections and lower levels for their subsections.
- Choose heading levels by structure, not by default font size.
- Use CSS to change appearance without changing a heading's meaning.
- Keep heading text useful, concise, and descriptive.
- The `title` element labels the browser tab, while `h1` introduces the visible page content.

| [Previous: Add Information to Elements with Attributes](006-add-information-to-elements-with-attributes.md) | [Next: Write Readable Paragraphs and Line Breaks](008-write-readable-paragraphs-and-line-breaks.md) |
| --- | ---: |

## References

- [HTML headings](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/Heading_Elements)
