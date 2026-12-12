| [Previous: Help HTML Pages Load Efficiently](071-help-html-pages-load-efficiently.md) | [Next: Collect User Input with HTML Forms](073-collect-user-input-with-html-forms.md) |
| --- | ---: |

# 072 - Describe Pages with Search and Sharing Metadata

**Main idea:** Metadata in the document head describes a page to browsers, search engines, and social sharing tools. Write a useful title and description, use indexing directives only when needed, and provide accurate sharing information.

**Prerequisites:** Chapters 001 to 071

## What metadata does

Metadata is information about a page. Much of it lives in the `<head>` element, so it is not displayed as ordinary page content. Browsers, search systems, and link preview tools can use it to understand or represent a page.

Metadata can help describe a page, but it cannot make a page useful by itself. Write clear page content, use meaningful headings, and make links and images understandable too.

## Write a useful page title

The `<title>` element names the document. Browsers commonly show it in the tab, and search systems may use it when creating a result title:

```html
<head>
    <title>Beginner Guide to Balcony Herbs | Green Corner</title>
</head>
```

Write a title that is specific to the page and matches its main content. Avoid repeating the same vague title on every page:

```html
<!-- Too vague -->
<title>Home</title>

<!-- More descriptive -->
<title>Balcony Herb Garden for Beginners | Green Corner</title>
```

The title should accurately describe the page in natural language. Search engines may choose a different title for a result if another part of the page seems more useful for a particular search.

## Add a page description

The description meta element gives a short summary of a page:

```html
<meta
    name="description"
    content="Learn how to choose pots, soil, and easy herbs for a sunny balcony garden."
>
```

Write a description that is accurate, readable, and specific to this page. A search engine may use it as a result snippet when it describes the page better than text from the page itself. It may also create a snippet from the page content instead.

There is no fixed description length that guarantees a particular display. Search result layouts vary, and a snippet may be shortened to fit.

Compare these examples:

```html
<!-- Too vague -->
<meta name="description" content="Welcome to our website. Learn more here.">

<!-- More useful -->
<meta
    name="description"
    content="Compare three easy herbs for a sunny balcony, then learn how to plant and water them."
>
```

Avoid repeating a list of search phrases. A short summary should help a person decide whether the page answers their question.

## Make metadata match the visible page

The title, description, main heading, and actual content should all describe the same subject:

```html
<title>How to Grow Basil in a Pot | Green Corner</title>
<meta
    name="description"
    content="Choose a pot, prepare the soil, and care for a healthy basil plant at home."
>
```

```html
<main>
    <h1>How to Grow Basil in a Pot</h1>
    <p>Follow these steps to plant and care for basil in a container.</p>
</main>
```

Do not promise a guide, product, or answer in the metadata if the page does not actually provide it.

## Keep titles and descriptions unique

Each important page should have a title and description that fit its own content. If several pages use the same summary, people and search systems have less information to distinguish them.

```html
<!-- Page about planting -->
<title>Plant Basil in a Container | Green Corner</title>
<meta name="description" content="Prepare a container and plant basil seeds or a starter plant.">

<!-- Page about caring -->
<title>Water and Care for Potted Basil | Green Corner</title>
<meta name="description" content="Learn when to water potted basil and how to keep its leaves healthy.">
```

For a small site, write each description by hand. Larger sites can create descriptions from page-specific information, as long as each result stays useful and readable.

## Do not depend on the keywords meta tag

You may find older examples that use this element:

```html
<meta name="keywords" content="basil, herbs, balcony, gardening">
```

Google Search does not use the keywords meta tag for ranking. Repeating words in this tag does not replace clear titles or helpful page content. For a new page, leave it out.

## Set crawler rules only when necessary

Search crawlers can generally index a page and follow its links unless you specify a restriction. A `robots` meta element can set page-level instructions:

```html
<meta name="robots" content="noindex">
```

`noindex` asks supporting search engines not to show the page in search results. Use it only when that is the intended behavior, such as for a temporary confirmation page that should not appear in search results.

To request that crawlers do not index the page or follow its links, a page can use:

```html
<meta name="robots" content="noindex, nofollow">
```

Do not add `noindex` to ordinary public pages that you want people to find. If a crawler is blocked from visiting a page, it may not be able to read the `noindex` instruction. This metadata is not a way to protect private information. Use access controls for private content.

For a normal public page, you usually do not need to write `index, follow`. Indexing and following are the default behavior for search engines that support these rules.

## Use a canonical link for duplicate or similar URLs

One page can sometimes be reached through multiple URLs, such as a clean address and a version with tracking or sorting parameters. A canonical link can identify the preferred address:

```html
<link rel="canonical" href="https://greencorner.example/guides/basil">
```

Use the real, preferred public URL for the page. Search engines treat the canonical URL as a signal, not a guaranteed command. They can select a different canonical URL if other evidence suggests that is a better choice.

Do not point unrelated pages to one canonical address. Separate translated pages should normally identify their own preferred URLs rather than all pointing to one language version.

If there is no duplicate or alternate URL to resolve, a canonical link may not be necessary for a small site. When you do use one, make sure it names the intended page and is consistent with links and sitemaps on the site.

## Add a social sharing preview

Open Graph metadata can describe the title, summary, image, and URL shown when a page is shared in a social app:

```html
<meta property="og:title" content="A Small Balcony Herb Garden">
<meta property="og:description" content="A practical starter guide to growing herbs in pots.">
<meta property="og:image" content="https://greencorner.example/images/balcony-herbs-share.jpg">
<meta property="og:image:alt" content="Pots of basil and mint on a sunny balcony">
<meta property="og:url" content="https://greencorner.example/guides/balcony-herbs">
<meta property="og:type" content="article">
<meta property="og:site_name" content="Green Corner">
```

Open Graph tags use `property` and `content` attributes. The image and page URL should be full public URLs that sharing services can access. The image alt description should explain what the image shows.

Sharing services may cache a preview. If you update the image or text, an old preview can remain until that service refreshes its cached copy.

The Open Graph title and description can be written for sharing, while the page title and search description stay focused on the page. Keep all of them accurate and consistent.

## Build a complete metadata head

Here is a document head with common metadata for a public article:

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">
        <meta name="viewport" content="width=device-width, initial-scale=1">

        <title>A Small Balcony Herb Garden | Green Corner</title>
        <meta
            name="description"
            content="Choose herbs for a sunny balcony, prepare their pots, and care for them through the season."
        >
        <link
            rel="canonical"
            href="https://greencorner.example/guides/balcony-herbs"
        >

        <meta property="og:type" content="article">
        <meta property="og:site_name" content="Green Corner">
        <meta property="og:title" content="A Small Balcony Herb Garden">
        <meta
            property="og:description"
            content="A practical guide to choosing and caring for herbs in balcony pots."
        >
        <meta
            property="og:image"
            content="https://greencorner.example/images/balcony-herbs-share.jpg"
        >
        <meta
            property="og:image:alt"
            content="Basil, mint, and thyme growing in pots on a balcony"
        >
        <meta
            property="og:url"
            content="https://greencorner.example/guides/balcony-herbs"
        >
    </head>
    <body>
        <main>
            <article>
                <h1>A Small Balcony Herb Garden</h1>
                <p>Learn how to choose herbs and grow them in containers.</p>
            </article>
        </main>
    </body>
</html>
```

The `.example` domain is reserved for demonstrations. Replace it with the real public domain and real image URL when creating a live page. Do not publish placeholder canonical or sharing URLs.

## Understand what each item is for

| Item | Where it belongs | Main purpose |
| --- | --- | --- |
| `<title>` | `<head>` | Names the document and may inform a search result title |
| `meta name="description"` | `<head>` | Offers a concise summary that may be used for a result snippet |
| `meta name="robots"` | `<head>` | Sets page-level crawling or indexing preferences |
| `link rel="canonical"` | `<head>` | Signals the preferred URL among duplicates or similar URLs |
| `og:*` properties | `<head>` | Describe a page preview for social sharing tools |
| `<h1>` and page text | `<body>` | Show the actual subject and information to visitors |

Metadata does not replace useful visible content. A clear page should still make sense when someone reads it directly without seeing a search result or social preview.

## Common mistakes

### Reusing the home page title everywhere

Give each page a title that names its own subject. A descriptive title is more useful than a repeated site name alone.

### Writing a description as a word list

Summarize the page in a natural sentence. A row of repeated keywords is not a helpful preview for a person.

### Assuming a search engine must use your metadata

Search engines create their own result titles and snippets. They can use page headings, visible content, and other signals instead of your supplied text.

### Adding `noindex` without noticing

An accidental `noindex` directive can keep a public page out of search results. Check crawler instructions when a page should be discoverable.

### Using canonical as a redirect

A canonical link signals a preferred URL. It does not send a visitor to another URL. Use a redirect when visitors should be sent elsewhere.

### Publishing placeholder social images

An Open Graph image should exist at a publicly accessible URL and match the content. A made-up path such as `/share-image.png` will not produce a preview if no image exists there.

## Exercises

1. Add a distinct `<title>` to a page about growing tomatoes in containers.
2. Write a one-sentence meta description that accurately summarizes that tomato page.
3. Explain why a search engine might display text from the page instead of your meta description.
4. Improve the title `Home` so that it describes a page about a local pottery workshop.
5. Write two different descriptions for two pages on the same gardening site.
6. Explain why a list of repeated search phrases is a poor page description.
7. Find the `meta name="keywords"` element in a sample page and explain why a new page can leave it out.
8. Add `noindex` to a temporary thank-you page and explain what it requests.
9. Explain why `noindex` is not a privacy or password feature.
10. Add a canonical link for a page with two alternate URLs and identify the preferred address.
11. Explain why a canonical link is a signal and not a redirect.
12. Add Open Graph title, description, image, URL, and type properties to a page head.
13. Explain why an Open Graph image URL should be publicly accessible.
14. Compare a page's `<title>` with its visible `<h1>` and check that they describe the same subject.
15. Identify which metadata from this chapter belongs in `<head>` and which content belongs in `<body>`.

## Coding challenges

### Challenge 1 - Search-ready recipe page

Create a recipe page with a useful document title, a concise description, a matching visible heading, and clear recipe content. Make each description detail true on the page.

### Challenge 2 - Public and private page review

Create a public article head that does not block indexing. Then write a separate example for a temporary confirmation page using `noindex`. Explain why neither example protects private data.

### Challenge 3 - Duplicate URL decision

Imagine one article is available at `/articles/seed-saving` and `/articles/seed-saving?source=newsletter`. Write a canonical link for the preferred public address. Explain why the canonical element does not redirect visitors.

### Challenge 4 - Share preview card

Create Open Graph metadata for an article with a real title, short summary, full image URL, image description, page URL, and content type. Keep the metadata consistent with the article body.

### Challenge 5 - Review a complete page head

Build a complete HTML page head for a local event. Include charset, viewport, a unique title, an accurate description, a canonical link, and Open Graph properties. Then check that the visible page content matches every description and that no placeholder URLs remain.

## Quick review

- Put page metadata in the document head and write visible page content in the body.
- Give each page a specific title and an accurate description.
- Search engines may create their own result title or snippet instead of using your metadata.
- Google Search does not use the keywords meta tag for ranking.
- Use `noindex` only when a page should not appear in search results. It does not protect private content.
- Use a canonical link to signal a preferred address for duplicate or similar URLs. It is not a redirect.
- Use Open Graph properties to describe social previews, with real public image and page URLs.
- Helpful content and clear HTML structure matter beyond meta tags.

| [Previous: Help HTML Pages Load Efficiently](071-help-html-pages-load-efficiently.md) | [Next: Collect User Input with HTML Forms](073-collect-user-input-with-html-forms.md) |
| --- | ---: |

## References

- [Meta element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/meta)
