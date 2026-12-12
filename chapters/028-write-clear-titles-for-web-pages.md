| [Previous: Give Your Site a Recognizable Tab Icon](027-add-a-favicon-to-your-page.md) | [Next: Organize Information in HTML Tables](029-organize-information-in-html-tables.md) |
| --- | ---: |

# 028 - Write Clear Titles for Web Pages

**Course section:** HTML foundations

**Prerequisites:** Chapters 001 to 027

**Core idea:** The `<title>` element names an HTML document. Put one clear, page-specific title inside the document's `<head>` so visitors can identify the page in browser tabs, bookmarks, and search results.

## What you will learn

- Add a title with the `<title>` element.
- Place the title in the correct part of an HTML document.
- Tell the document title apart from a visible heading.
- Write a useful and distinct title for each page in a site.
- Use punctuation and special characters in title text.
- Check how titles appear in browser tabs and other page lists.

## What is a page title?

The page title is the document's name. Browsers can show it in a tab or window title, and may use it when the page is saved as a bookmark. Search services may also use it as the title link in a result.

A title should describe what the specific page is about. A visitor scanning several open tabs should be able to tell which one contains the page they want.

## Add a `<title>` element

Write the title inside the `<head>` element:

~~~html
<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Northstar Garden | Visitor Guide</title>
</head>
<body>
    <h1>Welcome to Northstar Garden</h1>
    <p>Find a path for a quiet afternoon.</p>
</body>
</html>
~~~

The text `Northstar Garden | Visitor Guide` is the document title. It is not shown as a heading inside the page body. The visible `<h1>` introduces the page content to visitors reading the page.

Use one `<title>` element for each HTML document. Place it in `<head>`, not in `<body>`.

## Title and heading do different jobs

The title names the document outside its main content area. The `<h1>` is a visible heading in the page content. They can be similar, but they do not have to be identical:

~~~html
<head>
    <title>Fern Loop Trail | Northstar Garden</title>
</head>
<body>
    <main>
        <h1>Explore the Fern Loop</h1>
        <p>A gentle walk through the shaded garden.</p>
    </main>
</body>
~~~

The title identifies the specific page and site. The heading gives the page visitor a clear start to the visible content.

An HTML `title` attribute is something different. For example, `title="More details"` on a link is an attribute on that element. It does not set the document title.

## Write a useful title

A clear title is specific, accurate, and easy to scan. Put the most important description near the beginning:

~~~html
<title>Opening Hours | Northstar Garden</title>
~~~

The title tells a visitor what the page contains and which site it belongs to. A separator such as `|` or `:` can divide the page name from the site name.

Avoid vague or repeated titles:

~~~html
<title>Home</title>
<title>Page 2</title>
<title>Welcome to my website</title>
~~~

Those titles do not tell a visitor what makes each page different. Prefer specific names:

~~~html
<title>Garden Map | Northstar Garden</title>
<title>Opening Hours | Northstar Garden</title>
<title>Fern Loop Trail | Northstar Garden</title>
~~~

## Give every page its own title

Each HTML file can have a title that matches its own content:

~~~html
<!-- index.html -->
<title>Northstar Garden | Visitor Guide</title>

<!-- hours.html -->
<title>Opening Hours | Northstar Garden</title>

<!-- fern-loop.html -->
<title>Fern Loop Trail | Northstar Garden</title>
~~~

When several pages use the same title, people may not know which tab or saved bookmark contains the information they need. Keep the site name if it helps identify the source, but make the page-specific part clear.

## Keep titles concise and readable

There is no single display length that works in every browser or search result. Long titles may be shortened to fit a tab or screen. Put the page's main subject first and remove words that do not help identify it.

Too long:

~~~html
<title>Welcome to the Official Northstar Garden Visitor Information Website and Online Guide</title>
~~~

More direct:

~~~html
<title>Northstar Garden Visitor Guide</title>
~~~

Avoid stuffing a title with repeated keywords or a long list of unrelated phrases. Write for a person choosing which page to open.

## Use characters safely

Title text is plain text, not a place for HTML elements. If the title needs an ampersand, use the HTML character reference `&amp;`:

~~~html
<title>Food &amp; Gardens | Northstar Garden</title>
~~~

The browser displays the ampersand character. Do not place a heading or other HTML element inside `<title>`:

~~~html
<!-- Do not write markup inside title text. -->
<title><strong>Northstar Garden</strong></title>
~~~

Keep the title text understandable when read aloud or shown without the rest of the page.

## Use a title with a favicon

A favicon and a page title work together in a browser tab. The icon is a small visual mark, and the title identifies the page with words:

~~~html
<head>
    <title>Garden Map | Northstar Garden</title>
    <link rel="icon" href="images/garden-mark.png" type="image/png">
</head>
~~~

Keep the text title even when the favicon is available. Some browser surfaces may not show the icon, and an icon alone cannot tell visitors which page they opened.

## Titles and search results

Search services may use the document title when presenting a page in search results. They can also choose other text from the page, so the title does not guarantee a particular search position or exact displayed wording.

Write a title that accurately describes the page. Do not promise something the page does not contain or repeat words just to attract attention.

## Check your page title

After adding a title, open the page in a browser and check its tab. Also try saving the page as a bookmark if you want to see the name a visitor may encounter there.

When checking a page, ask:

1. Does the title say what this page contains?
2. Is it different from the titles on the other pages in this site?
3. Is the most useful part near the beginning?
4. Does it still make sense without the visible page heading?
5. Is the title inside `<head>` and written as plain text?

## Common title problems

| Problem | Why it happens | What to check |
| --- | --- | --- |
| The tab shows an unhelpful name | The title is vague or missing. | Add a specific `<title>` in the document head. |
| The title appears inside the page body | A heading was used instead of the document title. | Keep `<title>` in `<head>` and use a heading in `<body>`. |
| Several pages have the same title | A template was copied without changing its page-specific text. | Give every HTML file an accurate title. |
| The title text is cut off in a tab | It is too long for the available space. | Move the main page description earlier and shorten the wording. |
| The ampersand displays incorrectly | It was written as markup text. | Use `&amp;` in the HTML source. |
| Search results show different wording | The search service chose another page description. | Keep the title accurate and understand that the displayed result can vary. |

## Exercises

### Exercise 1 - Add a title

Write a `<title>` element for a page about a neighborhood bakery called **Maple Oven**.

### Exercise 2 - Place the title

Should the `<title>` element go in `<head>` or `<body>`? Write a small document fragment showing where it belongs.

### Exercise 3 - Tell title and heading apart

In your own words, explain the difference between `<title>` and `<h1>`.

### Exercise 4 - Improve a vague title

Replace `<title>Page 3</title>` with a clear title for a page listing the hours of a public library called **Harbor Library**.

### Exercise 5 - Make titles distinct

Write separate titles for a site's homepage, its contact page, and its events page. The site is called **Lantern Hall**.

### Exercise 6 - Fix the location

Move this title into the correct part of the document:

~~~html
<body>
    <title>Coast Walks</title>
    <h1>Walks Along the Coast</h1>
</body>
~~~

### Exercise 7 - Shorten the title

Rewrite this title so it is easier to scan while keeping the page and site clear:

~~~html
<title>Welcome to Our Complete Online Guide to All of the Garden's Opening Hours</title>
~~~

### Exercise 8 - Add an ampersand

Write a title for a page about food and music at **Riverside Days**. Use `&amp;` in the source.

### Exercise 9 - Identify invalid title content

What is wrong with this title element?

~~~html
<title><em>Maple Oven Menu</em></title>
~~~

### Exercise 10 - Choose the more useful title

Which title better identifies a page that lists the garden's walking routes, and why?

1. `Northstar Garden`
2. `Walking Routes | Northstar Garden`

### Exercise 11 - Title a detail page

Write a title for a page about a trail named **Moss Loop** on the **Silver Ridge Reserve** site.

### Exercise 12 - Separate a title attribute

Does this set the document title? Explain your answer and show the element that does:

~~~html
<a href="map.html" title="Open the site map">Map</a>
~~~

### Exercise 13 - Review repeated titles

Three pages named `index.html`, `hours.html`, and `map.html` all use `<title>Northstar Garden</title>`. Suggest a distinct title for each one.

### Exercise 14 - Explain search wording

Why might a search result display wording that differs from the page's `<title>`?

### Exercise 15 - Repair a full head section

Correct the title placement and wording in this example:

~~~html
<head>
    <title>Page</title>
</head>
<body>
    <title>Fern Loop</title>
    <h1>Walk the Fern Loop</h1>
</body>
~~~

## Coding challenge - Name the Lantern Hall Pages

Create three HTML pages for a fictional community venue called **Lantern Hall**. Make each page easy to identify in browser tabs and bookmarks.

Create these files:

~~~text
lantern-hall/
|-- index.html
|-- events.html
|-- visit.html
~~~

Include:

- A distinct `<title>` in the `<head>` of every page.
- A title that names the page subject and, where useful, the site.
- A visible `<h1>` on each page that introduces its content.
- A homepage with an original welcome message.
- An events page with a short list of original events.
- A visit page with original arrival information.
- Navigation links between all three pages.
- A title that stays concise enough to scan in a tab.
- A check in the browser that each tab shows the correct title.

Keep the title and visible heading related, but do not assume they have to use exactly the same words. Confirm that no two pages accidentally share a vague title.

## Quick self-check

1. What does the `<title>` element name?
2. Where does the `<title>` element belong?
3. Where does a visitor usually see the title?
4. How is a document title different from an `<h1>`?
5. How is an HTML `title` attribute different from `<title>`?
6. Why should pages in one site have distinct titles?
7. How should an ampersand be written in a title?
8. Why should the key subject appear early in a long title?
9. Can a search service display text other than the document title?
10. How can you check a title in a browser?

## Summary

- `<title>` gives an HTML document its name and belongs inside `<head>`.
- The title can appear in browser tabs, bookmarks, and search results.
- `<title>` is different from the visible `<h1>` and an element's `title` attribute.
- Write a concise, accurate title that identifies the page's subject.
- Give every page in a site its own useful title.
- Use `&amp;` for an ampersand in HTML title text.
- Search results may display wording that differs from the page title.

| [Previous: Give Your Site a Recognizable Tab Icon](027-add-a-favicon-to-your-page.md) | [Next: Organize Information in HTML Tables](029-organize-information-in-html-tables.md) |
| --- | ---: |

## References

- [title element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title)
